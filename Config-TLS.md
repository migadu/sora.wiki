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

Pick one source per listener. If you set both, listener types disagree on which wins:

| Listener type | Serves |
|---|---|
| `imap`, `pop3` | The global certificate. The files are ignored, with a warning. |
| `http_user_api` | The global certificate. The files are ignored, without a warning. |
| `lmtp`, `managesieve`, and all proxies (`imap_proxy`, `pop3_proxy`, `managesieve_proxy`, `lmtp_proxy`, `user_api_proxy`) | The listener's own files. |
| `http_admin_api` | With `provider = "file"`, its own files. With Let's Encrypt, the Let's Encrypt certificate for clients that send a server name and its own files for those that do not. |

A listener with `tls = true` and no certificate from either source stops Sora at startup. It never falls back to plaintext.

## Per-listener keys

These go in a `[[server]]` block.

| Key | Type | Default | What it does |
|---|---|---|---|
| `tls` | Boolean | `false` | Encrypts this listener. |
| `tls_use_starttls` | Boolean | `false` | With `tls = true`: a plaintext port that offers STARTTLS, instead of implicit TLS. |
| `tls_cert_file` | String | None | PEM certificate for this listener, followed by its intermediate chain. |
| `tls_key_file` | String | None | PEM private key for this listener. |
| `tls_verify` | Boolean | `false` | Demands client certificates on some listener types. Leave it off. See below. |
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

On the IMAP, POP3 and ManageSieve servers and on the mail proxies, a client that talks plaintext to an implicit-TLS port, or starts TLS on a plaintext port, gets a one-line error naming the problem and is disconnected.

### Plaintext logins: `insecure_auth`

On `imap`, `pop3`, `managesieve` and their proxies:

- `tls = false`: passwords are accepted in plaintext. This is meant for backends on a private network behind proxies.
- `tls = true`: passwords are refused until the connection is encrypted, unless `insecure_auth = true`.

Keep `insecure_auth = false` on anything clients reach from the internet. [Security Features](Security-Features) has the details.

### `tls_verify`

`tls_verify` is about **client** certificates (mutual TLS), not about Sora's own certificate. What it does depends on the listener:

| Listener | `tls_verify = true` |
|---|---|
| `imap`, `pop3`, `lmtp`, `managesieve` | Nothing. |
| Proxies with their own `tls_cert_file`/`tls_key_file` | Every client must present a certificate. Ordinary mail clients cannot connect. |
| Proxies using the global `[tls]` certificate | Nothing. |
| `http_admin_api`, `http_user_api` | Every client must present a certificate. |

A client certificate must chain to the host's system root certificates; there is no setting for a private client CA. Leave `tls_verify = false` on every listener that mail clients use. Do not confuse it with `remote_tls_verify`, which checks the backends' certificates.

### `tls_default_domain`

Only matters with `provider = "letsencrypt"`. Clients that connect without SNI (old clients, or clients that connect by IP address) get the certificate for this name. It must be one of `[tls.letsencrypt] domains`, or those clients fail. Without it, `[tls.letsencrypt] default_domain` applies.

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
| `renew_before` | Duration | 30 days for 90-day certificates | How long before expiry to renew. Use hours: `"720h"`. Days (`"30d"`) are not accepted here. Values above 30 days count as 30 days. |
| `enable_fallback` | Boolean | `true` | Keep a local copy of every certificate in `fallback_dir`. |
| `fallback_dir` | String | `"/var/lib/sora/certs"` | Directory for that local copy. Created if missing. |
| `sync_interval` | Duration | `"5m"` | How often to refresh the local copy from S3. `"0"` turns it off. Use Go units (`"5m"`, `"1h"`). |

Notes:

- A client asking for a name that is not in `domains` fails the handshake. List every name: `mail.example.com`, `imap.example.com`, and so on.
- Each name gets its own certificate, ordered the first time a client asks for it.
- Sora always uses Let's Encrypt's production service. There is no staging setting.
- An invalid `renew_before` or `sync_interval` stops startup.
- Keep `enable_fallback = true`. Without the local copy, handshakes read S3 and fail while S3 is down.
- Make sure `fallback_dir` is writable. With the shipped systemd unit it is not, unless you add it to `ReadWritePaths`; see [Let's Encrypt setup](Setup-Lets-Encrypt#step-2-make-the-certificate-directory-writable). Sora logs an error and runs from S3 alone if it cannot create the directory.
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
| `access_key` | String | None | Static credentials. Used only if `secret_key` is set too. |
| `secret_key` | String | None | Static credentials. Set both keys: without them Sora sends unsigned requests, and it does not read environment variables, the shared AWS config or an instance role. |
| `server_side_encryption` | String | `"AES256"` | Encryption asked of the store on every write: `"AES256"`, `"aws:kms"`, or `""` for none. |
| `server_side_encryption_kms_key_id` | String | None | The KMS key, required with `"aws:kms"`. |
| `debug` | Boolean | `false` | Has no visible effect. |

Notes:

- At startup Sora checks the bucket. If it is missing or unreachable, Sora stops with `failed to verify S3 bucket access`.
- Every object holds a private key, so Sora asks for encryption at rest by default. If your store rejects the encryption header (for example MinIO without a KMS), set `server_side_encryption = ""`; otherwise every certificate write fails.
- The client signs requests for region `us-east-1` and uses path-style URLs. There is no `region` key. A store that checks the region in the signature refuses other regions; on AWS, put the bucket in `us-east-1`.
- The credentials need to check the bucket and to get, put and delete objects under `autocert/`.

## Changing certificates and settings

- **Let's Encrypt** renews by itself, before expiry, and switches to the new certificate without a restart. See [Let's Encrypt setup](Setup-Lets-Encrypt#renewal).
- **Certificate files** are read once at startup. A reload (`systemctl reload sora`) does not read them again. After replacing the files, restart Sora; with certbot, do it from a deploy hook.
- Changing a TLS key in a `[[server]]` block and reloading logs `Config reload: server settings changed but require restart to take effect`. Changes to `[tls]` are neither applied nor reported by a reload. Restart in both cases.

## Related pages

- [Let's Encrypt setup](Setup-Lets-Encrypt): automatic certificates, alone and in a cluster.
- [Single Server setup](Setup-Single-Server): a complete single-node configuration.
- [Security Features](Security-Features): plaintext logins, limits and other protections.
- [Proxies and Pools configuration](Config-Proxies-and-Pools): `remote_tls`, `remote_tls_verify` and the backend leg.
- [TLS.md](https://github.com/migadu/sora/blob/main/docs/TLS.md): the full reference.
