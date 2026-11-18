This page explains how Sora checks a login: accounts and their addresses, the password schemes it understands, the bcrypt cost, master users, and the rate limiter that slows down and blocks password guessing. It is for operators who create accounts, run proxies, or need to know what a user or an attacker sees when a login fails. The full reference, with every reply and log line, is [AUTHENTICATION.md](https://github.com/migadu/sora/blob/main/docs/AUTHENTICATION.md). The keys are listed with their defaults on [Authentication and Limits configuration](Config-Authentication-and-Limits).

## How a login is checked

Two kinds of Sora listeners take logins:

- A **backend** (`imap`, `pop3`, `managesieve`) holds the mail. It checks the password against the `credentials` table in PostgreSQL.
- A **proxy** (`imap_proxy`, `pop3_proxy`, `managesieve_proxy`) sits in front of backends. It checks the password itself, with a remote lookup service or with PostgreSQL. Then it picks a backend and logs in there for the user with a shared secret, the **master SASL** credentials. The backend never sees the user's password.

```mermaid
flowchart LR
    C[Mail client] -->|password| P[Sora proxy]
    P -->|check| DB[(PostgreSQL or lookup API)]
    P -->|master SASL login as the user| B[Sora backend]
```

LMTP, the protocol your mail transfer agent uses to hand messages to Sora, has no login. Sora decides who may deliver by network address (see [Security Features](Security-Features)).

The HTTP Admin API uses an API key, and the User API trades a password for a token. See [Admin API](Admin-API) and [User API](User-API).

How a proxy chooses the backend is on [Proxy and Routing](Proxy-and-Routing).

## Accounts, aliases and plus addressing

An **account** owns the mailboxes and messages. A **credential** is an address that can log in to it. Each credential has its own password.

- Every account has one **primary** credential and any number of others (aliases).
- A user can log in with any of the account's addresses and that address's password. Inside the session the user is always the primary address.
- Every credential address also receives mail for the account.
- Sora will not delete the primary credential, or the last credential of an account.

Create them with [sora-admin](Admin-Tool):

```sh
sora-admin --config /etc/sora/config.toml accounts create \
  --email user@example.com --password 'a-long-passphrase'

sora-admin --config /etc/sora/config.toml credentials add \
  --primary user@example.com --email alias@example.com --password 'another-passphrase'
```

**How Sora reads a login name.** Before it looks anything up, Sora:

1. removes spaces around the name, and refuses a name with spaces inside;
2. lower-cases the address, and converts an international domain to its `xn--` form;
3. drops a `+tag`: `user+lists@example.com` logs in as `user@example.com`;
4. treats anything after a **second** `@` as a suffix: `user@example.com@support`. A suffix that matches your master username makes it a master login (below). Through a proxy with remote lookup, the lookup service may use the suffix as a token. Anywhere else the suffix is ignored.

A name that cannot be read this way fails like a wrong password, with the same reply, and counts as a failed login.

## Password schemes

Sora reads the scheme from the start of the stored hash:

| Stored hash starts with | Scheme |
|---|---|
| `$2a$`, `$2b$`, `$2y$`, `{BLF-CRYPT}`, `{CRYPT}` with a bcrypt hash | bcrypt |
| `{SSHA512}`, `{SSHA512.b64}`, `{SSHA512.HEX}` | SHA-512 with salt |
| `{SHA512}`, `{SHA512.b64}`, `{SHA512.HEX}` | SHA-512 without salt |

These are the Dovecot names, and as in Dovecot they are not case-sensitive, so hashes moved from Dovecot keep working. Other schemes, such as `{SHA512-CRYPT}`, `$6$...` or Argon2, are not supported. A login for such a hash gets a temporary failure ("try again later"), is not counted by the rate limiter, and Sora logs `Password hash cannot be verified` at ERROR.

When you set a password, Sora writes **bcrypt** by default (`{BLF-CRYPT}$2a$12$...`). `--hash ssha512` on `sora-admin accounts create`, `accounts update` or `credentials add` writes salted SHA-512. bcrypt uses at most 72 bytes, so a longer password is refused. You can also store a hash you computed elsewhere with `--password-hash`; Sora checks that it is one of the schemes above and refuses it otherwise.

Prefer bcrypt. A SHA-512 hash costs one quick computation to check, so a stolen database can be guessed against fast. Sora never turns an SHA-512 hash into bcrypt by itself. To move an account to bcrypt, set its password again:

```sh
sora-admin --config /etc/sora/config.toml accounts update \
  --email user@example.com --password 'a-new-passphrase'
```

## The bcrypt cost

```toml
bcrypt_cost = 12
```

`bcrypt_cost` is a top-level key. The default is 12, and Sora keeps it between 10 and 14 (a smaller value becomes 10, a larger one 14). Each step up doubles the CPU time of every bcrypt login, so raise it only if your nodes have CPU to spare when every client logs in at once after a restart. Sora reads it at startup only.

When a user logs in and their bcrypt hash has a different cost, Sora rehashes the password at the configured cost in the background. This happens for logins checked against PostgreSQL, on backends and proxies. It does not happen for SHA-512 hashes, master logins, logins answered by a cache or a remote lookup, or User API logins.

`sora-admin` reads the same `bcrypt_cost` and writes new passwords at that cost.

## Master users

Master credentials let one secret log in as any user. There are two kinds.

**Master username, for people.** Support staff log in as a user by adding `@` and the master username to the user's address, with the master password:

```toml
[[server]]
type = "imap_proxy"
name = "imap-proxy"
addr = ":993"
tls = true
master_username = "support"
master_password = "a-long-random-secret"
```

```
a1 LOGIN user@example.com@support a-long-random-secret
```

This works for IMAP, POP3 and ManageSieve, on backends and on proxies. The suffix must match exactly, including case. On a backend, `master_sasl_allowed_networks` (below) limits this form too.

**Master SASL, for proxies.** A proxy logs in to a backend with SASL PLAIN: its own `master_sasl_username` and `master_sasl_password` as the credentials, and the user's address as the "authorization identity" (the user to act as). Give every backend behind a proxy the same pair:

```toml
# on the proxy and on each backend
master_sasl_username = "proxyuser"
master_sasl_password = "another-long-random-secret"

# on each backend only: who may use it
master_sasl_allowed_networks = ["10.20.0.5", "10.20.0.6"]
```

`master_sasl_allowed_networks` limits master logins of both kinds on that backend, master SASL and the master username form, to those source addresses. Sora checks the real TCP peer, which nobody can fake with a PROXY header or forwarded address, so list your proxy hosts. When it is empty, any host that knows the secret can use it, and Sora warns at startup. Proxies do not read this key.

Good to know:

- Sora refuses to start if a master username or master SASL username is set with an empty password.
- A failed master login gets the same reply as a wrong password, and takes as long, so an attacker cannot confirm a guessed master username or password. The reason is logged at WARN, for example `master username authentication failed (invalid master password)`.
- The rate limiter counts master attempts against the master credential, never against the user it names. A wrong master password cannot lock out a user.
- Clients cannot use master SASL through a proxy. It is for the proxy's own logins.
- The master SASL keys and `master_sasl_allowed_networks` reload on SIGHUP; `master_username` and `master_password` need a restart.

## Rate limiting: slowing down password guessing

The rate limiter is **off** until you turn it on per server block. Turn it on where clients log in: on the proxies if you have them, on the backends otherwise.

```toml
[[server]]
type = "imap_proxy"
name = "imap-proxy"
addr = ":993"
tls = true

[server.auth_rate_limit]
enabled = true
```

With `enabled = true` alone, all other settings take their defaults. It works on `imap`, `pop3`, `managesieve`, their proxies, the HTTP User API and the User API proxy. Behind a User API proxy, turn it on on the proxy and leave it off on the User API backends.

### What it counts

Every failed login is counted twice:

- **Tier 1, per IP and login name.** After 5 failures of one name from one IP, that name is blocked from that IP for 15 minutes. Other people behind the same IP, such as an office gateway, can still log in.
- **Tier 2, per IP.** After 50 failures from one IP, whatever the names, the whole IP is blocked for 30 minutes. This catches one address trying many accounts.

A count is forgotten after a quiet period without failures: 10 minutes for Tier 1, 30 minutes for Tier 2. A successful login from an IP clears that IP's counts. While an IP is blocked, every login from it is refused, even one a cache could answer.

The name in the count is the cleaned-up address, so `User@Example.com` and `user+x@example.com` count as `user@example.com`. Sora also counts failures per name across all IPs, for statistics only. It never blocks by name alone, because then anyone could lock out any user.

### Delays before blocks

Before a block, Sora slows down an IP that keeps failing. From the second failure, each login from that IP waits before Sora handles it:

| Failures from the IP so far | Wait |
|---|---|
| 0 or 1 | none |
| 2 | 1 s |
| 3 | 2 s |
| 4 | 4 s |
| 5 | 8 s |
| 6 | 16 s |
| 7 or more | 30 s |

The wait also applies to a correct password from that IP, until a success clears the count. At most 10 logins from one IP may wait at the same time on a node; the 11th is refused at once.

### What an attacker sees

On the **backends**, a blocked login gets exactly the reply of a wrong password, for example `NO [AUTHENTICATIONFAILED] Invalid address or password` on IMAP. An attacker cannot tell that they are blocked. The IMAP backend also closes new connections from a blocked IP before the greeting.

On the **proxies**, a blocked login ends the connection. The IMAP proxy says so: `* BYE [ALERT] Too many failed authentication attempts. Please try again later.` The POP3 and ManageSieve proxies send the wrong-password reply and close.

### Exempt hosts

Your own webmail, for example, logs in for many users from one address and should not be blocked:

```toml
[server.auth_rate_limit]
enabled = true
exempt_networks = ["10.20.0.30/32"]
```

Without `exempt_networks`, the hosts in `[servers] trusted_networks` are exempt. `exempt_networks = []` exempts nobody.

### Scope

Each server block keeps its own counts in memory. Failures on IMAP do not count on POP3, and a restart forgets everything. In [cluster mode](Clustering#password-guessing-protection), the IMAP, POP3 and ManageSieve proxies share their IP blocks and IP counts with the proxies of the same protocol on every node, so an attacker cannot move to another node or port for a fresh start.

To see current blocks on a node:

```sh
sora-admin --config /etc/sora/config.toml stats blocked
sora-admin --config /etc/sora/config.toml stats blocked --protocol imap_proxy
```

There is no command to lift a block early; restarting the node clears them all.

The full table of settings is on [Authentication and Limits configuration](Config-Authentication-and-Limits#authentication-rate-limiting).

## Trusted networks

`[servers] trusted_networks` lists the hosts that may tell Sora a client's real address: a load balancer using the PROXY protocol, or a Sora proxy forwarding it with IMAP ID or POP3 XCLIENT. The rate limiter then counts the real client, not the proxy. These hosts are also exempt from rate limiting, unless `exempt_networks` is set. It is empty by default. Keep it to your own proxies; [Security Features](Security-Features#who-may-tell-sora-a-clients-address) explains all its effects.

## Password changes and caches

Sora caches recent logins to spare the database: each backend and proxy listener in memory, and the proxies also on disk (`[auth_cache]`, SQLite). When a password changes, the old one must stop working everywhere.

Sora does this with a **credential change feed** in PostgreSQL. Database triggers record every changed password or address, every removed address, and every account that is deleted or taken out of service, however the change was made (`sora-admin`, the Admin API, or SQL by hand). Every node reads the feed every 5 seconds and:

1. drops the account's cached logins;
2. if the account was deleted or taken out of service, ends its open sessions on that node. A password change alone leaves open sessions alone.

So a changed password stops working on every node within about 5 seconds.

Good to know:

- A node uses no login cache until it has read the feed, at startup and after any failed read. Logins then go to the database: they still work, only without the cache.
- A node that could not read the feed for 7 days or more empties all its caches and ends all its sessions before it uses the caches again.
- The User API has no login cache. A token refresh fails after a password change, but a token already issued stays valid until it expires.
- Credentials owned by a remote lookup service are not in the feed; their cache follows the lookup cache's lifetimes.
- After restoring PostgreSQL from a backup, delete the auth cache file on every proxy node before letting logins in.

Details: [AUTHENTICATION.md, section 12](https://github.com/migadu/sora/blob/main/docs/AUTHENTICATION.md#12-cached-logins-and-password-changes).

## Watching logins

Useful log lines (INFO level):

- `authentication successful` with `method` (`main_db`, `cache`, `master` or `remotelookup`);
- `authentication failed` with `reason` (`user_not_found`, `invalid_password`, `transient_error`);
- WARN `authentication unavailable`: the password could not be checked (database down, or a stored hash Sora cannot read), so the client was told to try later;
- `Auth rate limiter: IP+username blocked (Tier 1)` and `Auth rate limiter: IP blocked (Tier 2)`;
- `Rehash: Successfully rehashed and updated password`;
- `Slow password verification`, for any hash check over 100 ms. bcrypt at the default cost often takes that long, so this line is common.

Useful metrics: `sora_authentication_attempts_total`, `sora_password_verification_attempts_total` (by hash scheme), `sora_auth_rate_limiter_blocked_ips`. See [Monitoring](Monitoring).

## Common problems

**A user cannot log in although the password is right.**
They, or someone behind the same address, may be blocked. Look for `rate limit exceeded` lines with their address, or run `sora-admin stats blocked`. Backends answer a blocked login like a wrong password. Wait for the block to end (15 or 30 minutes by default), or restart the node.

**Many users behind one office address are slow to log in.**
Someone at that address keeps failing, and every login from it waits. A correct login from the address clears the count. If the address is your own webmail or relay, add it to `exempt_networks`.

**Logins through the proxy fail with "Backend server temporarily unavailable" or a backend error.**
The backend refused the proxy's master SASL login. Check that both sides have the same `master_sasl_username` and `master_sasl_password`, and that the proxy's address is in the backend's `master_sasl_allowed_networks`. The backend logs `master SASL credentials valid but source not in master_sasl_allowed_networks; rejecting` for the second case.

**An account moved from Dovecot cannot log in.**
Its hash may use a scheme Sora does not support, such as `{SHA512-CRYPT}`. The client is told to try again later, and the log shows `Password hash cannot be verified`. Set a new password, or import a bcrypt or SSHA512 hash.

**The old password still works after a change.**
See [Password changes and caches](#password-changes-and-caches).
