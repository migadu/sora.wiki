This page covers every TLS setting for the connections clients make to Sora: the per-listener keys in `[[server]]` blocks (`tls`, `tls_use_starttls`, certificate files, `tls_verify`, `tls_default_domain`), the global `[tls]` section, and Let's Encrypt with `[tls.letsencrypt]` and `[tls.letsencrypt.s3]`. It is for operators who configure certificates and ports. [Let's Encrypt setup](Setup-Lets-Encrypt) walks through automatic certificates, and the full reference is [TLS.md](https://github.com/migadu/sora/blob/main/docs/TLS.md). TLS from a proxy to its backends is on [Proxies and Pools configuration](Config-Proxies-and-Pools).

## Example

IMAP on 993 (implicit TLS) and 143 (STARTTLS), POP3 on 995, ManageSieve on 4190 with STARTTLS, all with one certificate from files:

```toml
[tls]
enabled = true
provider = "file"
cert_file = "/etc/sora/tls/fullchain.pem"
key_file  = "/etc/sora/tls/privkey.pem"

[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true

[[server]]
type = "imap"
name = "imap"
addr = ":143"
tls = true
tls_use_starttls = true

[[server]]
type = "pop3"
name = "pop3s"
addr = ":995"
tls = true

[[server]]
type = "managesieve"
name = "sieve"
addr = ":4190"
tls = true
tls_use_starttls = true
```

Other keys of these blocks are on [Protocol Servers configuration](Config-Protocol-Servers).

## Two ways to give a listener a certificate

- **Global**: the `[tls]` section gives one certificate source to the whole process. Either a file pair (`provider = "file"`) or Let's Encrypt (`provider = "letsencrypt"`).
- **Per listener**: `tls_cert_file` and `tls_key_file` in the listener's `[[server]]` block.

Either way, a listener is only encrypted when its block says `tls = true`. Enabling `[tls]` does not turn on TLS anywhere by itself.

Pick one source per listener. If `[tls]` is enabled, every listener with `tls = true` uses the global certificate and its own `tls_cert_file` and `tls_key_file` are ignored; startup and `sora-admin config validate` warn about each such listener.

A listener with `tls = true` and no certificate from either source stops Sora at startup. It never falls back to plaintext.

## Per-listener keys

These go in a `[[server]]` block.

| Key | Type | Default | What it does |
|---|---|---|---|
| `tls` | Boolean | `false` | Encrypts this listener. |
| `tls_use_starttls` | Boolean | `false` | With `tls = true`: a plaintext port that offers STARTTLS, instead of implicit TLS. |
| `tls_cert_file` | String | None | PEM certificate for this listener, followed by its intermediate chain. |
| `tls_key_file` | String | None | PEM private key for this listener. |
| `tls_verify` | Boolean | `false` | Demands client certificates. Leave it off. See below. |
| `tls_default_domain` | String | None | With Let's Encrypt: the name used for clients that send no server name on this listener. |
| `insecure_auth` | Boolean | `false` | Allows password logins before encryption on a `tls = true` listener. See below. |

The `metrics` listener is always plain HTTP; `tls = true` there only logs a warning.

### Implicit TLS or STARTTLS

| `tls` | `tls_use_starttls` | The listener |
|---|---|---|
| `false` | anything | Plaintext, no STARTTLS offered. |
| `true` | `false` | Implicit TLS: the client starts TLS as soon as it connects (993, 995). |
| `true` | `true` | Plaintext that offers STARTTLS, or STLS in POP3 (143, 110, 4190). |

`tls_use_starttls` works on `imap`, `pop3`, `lmtp`, `managesieve` and their four proxies. The HTTP listeners only do HTTPS; on them the key is ignored with a warning. A listener does one mode; to serve 993 and 143, write two blocks with different `name` and `addr`, as in the example.

A client that talks plaintext to an implicit-TLS port (IMAP, POP3, ManageSieve and LMTP servers, and the mail proxies), or starts TLS on a plaintext port (IMAP, POP3 and ManageSieve servers, and the mail proxies), gets a one-line error naming the problem and is disconnected.

`tls_use_starttls` or `tls_verify` without `tls = true` is ignored, with a startup warning.

### Plaintext logins: `insecure_auth`

On `imap`, `pop3`, `managesieve` and their proxies:

- `tls = false`: passwords are accepted in plaintext. This is meant for backends on a private network behind proxies.
- `tls = true`: passwords are refused until the connection is encrypted, unless `insecure_auth = true`.

Keep `insecure_auth = false` on anything clients reach from the internet. [Security Features](Security-Features) has the details.

### `tls_verify`

`tls_verify` is about **client** certificates (mutual TLS), not about Sora's own certificate. With `tls_verify = true`, every client of that listener must present a certificate, on every listener type and with either certificate source. Ordinary mail clients send none and cannot connect.

A client certificate must chain to the host's system root certificates; there is no setting for a private client CA. Leave `tls_verify = false` on every listener that mail clients use. Do not confuse it with `remote_tls_verify`, which checks the backends' certificates.

### `tls_default_domain`

Only matters with `provider = "letsencrypt"`. Clients that connect without SNI (old clients, or clients that connect by IP address) get the certificate for this name. It must be one of `[tls.letsencrypt] domains`, or those clients fail. Without it, or if it is not a valid name (Sora warns), `[tls.letsencrypt] default_domain` applies.

## `[tls]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | Boolean | `false` | Starts the global certificate manager. |
| `provider` | String | None | `"file"` or `"letsencrypt"`. Required when enabled; any other value stops startup with `unknown TLS provider`. |
| `cert_file` | String | None | PEM certificate with chain. Required for `"file"`. |
| `key_file` | String | None | PEM private key. Required for `"file"`. |

With `provider = "file"`, every listener using the global certificate serves this one certificate to every client, whatever name it asks for.

## `[tls.letsencrypt]`

```toml
[tls]
enabled = true
provider = "letsencrypt"

[tls.letsencrypt]
email = "postmaster@example.com"
domains = ["mail.example.com", "imap.example.com"]
storage_provider = "s3"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `email` | String | None | Contact address for the Let's Encrypt account. Required. |
| `domains` | Array of strings | None | Every name clients connect with. Exact names; no wildcards. Required. |
| `default_domain` | String | First entry of `domains` | Name used for clients that send no SNI. Must be in `domains`. |
| `storage_provider` | String | None | Must be `"s3"`. Required: an empty or other value stops startup. |
| `renew_before` | Duration | 30 days for 90-day certificates | How long before expiry to renew, such as `"720h"` or `"30d"`. Values above 30 days count as 30 days. |
| `enable_fallback` | Boolean | `true` | Keep a local copy of every certificate in `fallback_dir`. |
| `fallback_dir` | String | `"/var/lib/sora/certs"` | Directory for that local copy. Created if missing. |
| `sync_interval` | Duration | `"5m"` | How often to refresh the local copy from S3. `"0"` turns it off. |

Notes:

- A client asking for a name that is not in `domains` fails the handshake. List every name: `mail.example.com`, `imap.example.com`, and so on.
- Sora lowercases the names, converts internationalized names to their `xn--` form and drops a trailing dot. An entry no certificate can be issued for, such as an IP address or a name with one label, is dropped with a warning.
- Each name gets its own certificate, ordered the first time a client asks for it.
- Sora always uses Let's Encrypt's production service. There is no staging setting.
- An invalid `renew_before` or `sync_interval` stops startup.
- Keep `enable_fallback = true`. Without the local copy, handshakes read S3 and fail while S3 is down.
- Make sure `fallback_dir` is writable by the `sora` user. The shipped systemd unit allows writes under `/var/lib/sora`; a directory elsewhere must be added to `ReadWritePaths`. See [Let's Encrypt setup](Setup-Lets-Encrypt#step-2-make-the-certificate-directory-writable). Sora logs an error and runs from S3 alone if it cannot create the directory.
- In a cluster, keep `sync_interval` on. It is how nodes other than the leader pick up renewed certificates.

## `[tls.letsencrypt.s3]`

The bucket that holds the certificates. It can be the same store as `[s3]` or a different one; the settings are separate.

```toml
[tls.letsencrypt.s3]
bucket = "example-sora-certs"
endpoint = "s3.example.com"
access_key = "EXAMPLEACCESSKEY"
secret_key = "EXAMPLESECRETKEY"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `bucket` | String | None | The bucket. It must exist before Sora starts. Required. |
| `endpoint` | String | `"s3.amazonaws.com"` | The S3 endpoint, with or without `https://`. |
| `disable_tls` | Boolean | `false` | Use `http://` when `endpoint` has no scheme. For a local MinIO. |
| `region` | String | `AWS_REGION` or the shared AWS config, else `"us-east-1"` | The region requests are signed for. |
| `access_key` | String | None | Static credentials, together with `secret_key`. |
| `secret_key` | String | None | Static credentials, together with `access_key`. Set both or neither: without them Sora uses the AWS default credentials (environment variables, the shared AWS config or an instance role); only one of them stops startup. |
| `server_side_encryption` | String | `"AES256"` | Encryption asked of the store on every write: `"AES256"`, `"aws:kms"`, or `""` for none. |
| `server_side_encryption_kms_key_id` | String | None | The KMS key, required with `"aws:kms"`. |
| `debug` | Boolean | `false` | Logs the S3 client's requests and responses. |

Notes:

- At startup Sora checks the bucket. If it is missing or unreachable, Sora stops with `failed to verify S3 bucket access`.
- The certificate objects and the account key hold private keys, so Sora asks for encryption at rest by default. If your store rejects the encryption header (for example MinIO without a KMS), set `server_side_encryption = ""`; otherwise every certificate write fails.
- The client uses path-style URLs and signs its requests for `region`.
- The credentials need to check the bucket and to get, put and delete objects under `autocert/`. `sora-admin tls clean` on a versioned bucket also needs to list and delete object versions.
- The store must support conditional writes (`If-Match` and `If-None-Match` on PUT) and return ETags. Sora uses them so that two nodes, or a node and `sora-admin`, never overwrite each other's change, and so that a deleted certificate stays deleted. On a store that refuses them, certificate writes fail; a store that silently ignores them gives no such protection. See [TLS.md section 7](https://github.com/migadu/sora/blob/main/docs/TLS.md#certificate-state-in-s3).

## Changing certificates and settings

- **Let's Encrypt** renews by itself, before expiry, and switches to the new certificate without a restart. See [Let's Encrypt setup](Setup-Lets-Encrypt#renewal).
- **Certificate files** are read once at startup. A reload (`systemctl reload sora`) does not read them again. After replacing the files, restart Sora; with certbot, do it from a deploy hook.
- Changing a TLS key in a `[[server]]` block and reloading logs `Config reload: server settings changed but require restart to take effect`. A reload reports changes to `[tls]` as requiring a restart too. Restart in both cases.

## Related pages

- [Let's Encrypt setup](Setup-Lets-Encrypt): automatic certificates, alone and in a cluster.
- [Single Server setup](Setup-Single-Server): a complete single-node configuration.
- [Security Features](Security-Features): plaintext logins, limits and other protections.
- [Proxies and Pools configuration](Config-Proxies-and-Pools): `remote_tls`, `remote_tls_verify` and the backend leg.
- [TLS.md](https://github.com/migadu/sora/blob/main/docs/TLS.md): the full reference.
