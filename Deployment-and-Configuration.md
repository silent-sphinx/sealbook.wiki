# Deployment and configuration

This page covers running the Sealbook server. Read the [Threat Model](Threat-Model)
before deciding what to store in it.

## Deploy with Docker

A `docker-compose.yml` is available in the repository:

```bash
git clone https://github.com/silent-sphinx/sealbook.git
cd sealbook
docker build -t sealbook:local .
```

Sealbook always uses TLS. The shipped `SEALBOOK_TLS_MODE: self-signed` is suitable
for a home network, a VPN, or access by bare IP. Set `SEALBOOK_TLS_SANS` to every
hostname or IP address clients will use. For a public domain or a reverse proxy,
choose another mode below.

Then start the server:

```bash
docker compose up -d
docker compose logs -f
```

Before the first `up`, create the [storage key](#the-storage-key); the compose
file mounts it as a secret.

You should see a line like:

```text
sealbook listening on https://0.0.0.0:8443 (TLS 1.3, X25519MLKEM768 preferred)
```

Point a client at `https://your-host:8443` and register an account. The host must
be covered by `SEALBOOK_TLS_SANS`, or the client will reject the certificate.

> [!IMPORTANT]
> Registration is open until you close it. Once the required accounts have signed
> up, set `SEALBOOK_DISABLE_REGISTRATION: 1` and run `docker compose up -d`.
> Existing accounts and device pairing continue to work.

After any change to `docker-compose.yml`, apply it with `docker compose up -d`.
`docker compose restart` keeps the settings the container was created with.

Your data lives in the `sealbook-data` Docker volume. See [Backups](#backups)
before relying on it.

## Certificates

Set `SEALBOOK_TLS_MODE` in `docker-compose.yml`:

| Mode | Use it when | Certificate checked by clients |
| --- | --- | --- |
| `self-signed` | Home network, VPN, or bare IP | Sealbook, pinned by clients |
| `provided` | You have a public domain name | Your CA or Let's Encrypt |
| `proxy` | Another service terminates client TLS | Your reverse proxy |

Sealbook looks for `cert.pem` and `key.pem` in the `tls` subdirectory of its data
directory (`/data/tls/` by default).

### `self-signed`

This is the shipped default. Tell it which addresses clients will use:

```yaml
environment:
  SEALBOOK_TLS_MODE: self-signed
  SEALBOOK_TLS_SANS: sealbook.lan,10.88.42.134
```

Use a comma-separated list of hostnames and IP addresses, without a scheme, port,
or prefix length. `localhost`, `127.0.0.1`, `0.0.0.0`, and `10.0.2.2` are always
included. Changing the list regenerates the certificate on the next start, so
clients must pin the new certificate.

The startup log prints the certificate fingerprint and names it covers. To copy
the certificate to a client:

```bash
docker compose cp sealbook:/data/tls/cert.pem ./cert.pem
```

A generated certificate expires after a year and is then replaced; see
[Lifetime and renewal](#lifetime-and-renewal).

### `provided`

Bind-mount a certificate and key into the data directory:

```yaml
environment:
  SEALBOOK_TLS_MODE: provided
volumes:
  - sealbook-data:/data
  - /etc/letsencrypt/live/sealbook.example.com/fullchain.pem:/data/tls/cert.pem:ro
  - /etc/letsencrypt/live/sealbook.example.com/privkey.pem:/data/tls/key.pem:ro
```

The server refuses to start if other users can read or change the key file, so
give it mode `600`, `400` or `440`. This mode never generates certificates. Restart Sealbook after renewal:

```bash
docker compose restart sealbook
```

### `proxy`

The proxy holds the certificate clients check. Sealbook still uses TLS between
the proxy and the server:

```yaml
environment:
  SEALBOOK_TLS_MODE: proxy
  SEALBOOK_TRUSTED_PROXIES: "10.0.0.2"   # your proxy's own address
```

See [Behind a reverse proxy](#behind-a-reverse-proxy) for what to list.

### Lifetime and renewal

A certificate Sealbook generates is valid for 365 days. The expiry date is
recorded in `cert-not-after` beside it, and the startup log prints it along with
the days remaining. From 30 days out the log warns on every start, and once a day
while the server runs.

What happens at the end of that year depends on who checks the certificate:

- In `proxy` mode nothing pins it, so it is replaced 30 days before it expires.
  The proxy-to-server hop never breaks, and no action is needed.
- In `self-signed` mode clients pin it, so it is kept until it actually expires
  and is replaced then. Every client needs the new copy before it can connect
  again, which is the same cost as letting the certificate lapse, so the
  replacement is not brought forward to a date nobody chose.

Replacement does not need a restart: a running server reloads the new certificate
itself and logs the new fingerprint. In `self-signed` mode, copy the certificate
to each client again and re-pin it.

To re-pin at a time of your choosing rather than on the expiry date, delete the
`tls` directory and restart. That generates a new certificate immediately:

```bash
docker compose exec sealbook rm -rf /data/tls
docker compose restart sealbook
```

In `provided` mode Sealbook does not read the expiry date, so nothing is logged
and nothing is renewed; that is your CA's job and the server only needs a restart
afterwards.

The proxy must support Sealbook's `X25519MLKEM768` TLS handshake. See [Behind a
reverse proxy](#behind-a-reverse-proxy) for rate-limiting configuration.

## Configuration

Everything is set through environment variables in `docker-compose.yml`.

### Common settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `SEALBOOK_ENV` | `development` | Set to `production` for a real deployment. |
| `SEALBOOK_TLS_MODE` | `provided` in production, otherwise `self-signed` | Certificate source. |
| `SEALBOOK_TLS_SANS` | localhost addresses | Names and IPs covered by a generated certificate. |
| `SEALBOOK_DISABLE_REGISTRATION` | unset | Set to `1` after account creation. |
| `SEALBOOK_DATA_DIR` | `/data` | Directory containing the database, attachment files and TLS material. |
| `SEALBOOK_STORAGE_KEY_FILE` | `<data dir>/keys/storage.key` | Key attachment files are sealed under. The compose file points it at a secret outside the data volume. |
| `SEALBOOK_BIND` | `0.0.0.0:8443` in the container image, otherwise `127.0.0.1:8443` | Address and port to listen on. |

### Advanced settings

The server refuses to start on a value it cannot read and names the setting. Write
sizes as plain byte counts (`53687091200`, not `50G`), and leave a
`SEALBOOK_MAX_*` limit unset for its default: `0` is refused.

| Variable | Default | Purpose |
| --- | --- | --- |
| `SEALBOOK_TLS_DIR` | `<data dir>/tls` | Certificate directory. |
| `SEALBOOK_DB` | `<data dir>/sealbook.db` | Database file. |
| `SEALBOOK_BLOB_DIR` | `<data dir>/blobs` | Attachment files. Must be mode `0700` and owned by the server's user. |
| `SEALBOOK_MIN_FREE_BYTES` | `1073741824` | An attachment is refused (507) when the blob volume would have less than this free after its reservation. |
| `SEALBOOK_SNAPSHOT_INTERVAL` | `86400` | Seconds between database snapshots for backups. `0` disables them. |
| `SEALBOOK_STORAGE_KEY_COLOCATED` | unset | Set to `1` to let production keep the storage key inside the data directory. |
| `SEALBOOK_CERT_EXPORT` | unset | Export a copy of the certificate on start. |
| `SEALBOOK_TRUSTED_PROXIES` | unset | Proxies whose `X-Forwarded-For` header is trusted: addresses or CIDR blocks, separated by commas. List only the proxies. |
| `SEALBOOK_MAX_OBJECTS` | `50000` | Maximum objects per account. |
| `SEALBOOK_MAX_BYTES` | `67108864` | Maximum stored bytes per account. |
| `SEALBOOK_MAX_ROTATION_BODY` | `134217728` | Largest key-rotation request. |
| `SEALBOOK_MAX_CONCURRENT_ROTATIONS` | `1` | Rotations allowed in flight. |
| `SEALBOOK_MAX_ATTACHMENT_BYTES` | unlimited | Maximum attachment bytes per account. |
| `SEALBOOK_MAX_ATTACHMENT_COUNT` | unlimited | Maximum attachments per account. |
| `SEALBOOK_REVISION_RETENTION_DAYS` | `30` | How long older versions of changed objects stay in the change log. A device away for longer downloads the whole vault again. |
| `SEALBOOK_FULL_INTEGRITY_CHECK` | unset | Set to `1` for an exhaustive SQLite check at startup. |
| `RUST_LOG` | `sealbook_server=info` | Log level. |

## The storage key

Attachment files are encrypted under keys that are themselves wrapped by one
storage key: 64 hexadecimal characters in a file of its own. Create it once:

```bash
mkdir -p secrets && (umask 077 && openssl rand -hex 32 > secrets/storage.key)
chmod 400 secrets/storage.key && sudo chown 10001 secrets/storage.key
```

> [!CAUTION]
> Keep a copy somewhere safe, such as a password manager (`sudo cat
> secrets/storage.key` shows it). Without this key no
> attachment can be recovered, from the server or from any backup.

The server does not start if other users can read or change the key file, or if
its group can change it. Mode `0400` or `0600` is best; `0440` also works, for a
key owned by root and shared with the server through its group. Docker Swarm and
Kubernetes make secrets readable by everyone by default, so set the mode where
the secret is defined.

In production the server refuses a key kept inside the data directory, because a
copy of that volume would carry the key with the files. It never replaces a
missing key once attachments exist.

Outside production, and without `SEALBOOK_STORAGE_KEY_FILE`, one is generated
inside the data directory on first start.

### Upgrading from a version that kept attachments in the database

Create the key, take a copy of the data volume with the server stopped, then
start the new version. It moves every attachment into files before it accepts
connections, then rewrites the database so the old copies are gone from it. It
needs free space at least equal to the attachments being moved, and refuses to
start if there is not enough. An interrupted move continues at the next start.

Older builds cannot open the upgraded database. To go back, restore the copy.
Clients must be updated too: an older one cannot upload attachments, though it
can still read them.

## Storage limits

Revoking a device re-encrypts the whole vault under a new collection key. The
re-encrypted vault is sent as one request, so `SEALBOOK_MAX_ROTATION_BODY` is the
practical ceiling: a vault that cannot fit in that request cannot be safely
rotated after device revocation.

If you increase `SEALBOOK_MAX_BYTES`, increase `SEALBOOK_MAX_ROTATION_BODY` too,
and raise the container's memory limit to match:

```yaml
mem_limit: 1280m
environment:
  SEALBOOK_MAX_BYTES: 134217728
  SEALBOOK_MAX_ROTATION_BODY: 268435456
```

The compose file sets `mem_limit: 768m`, so that running out of memory restarts
the container rather than taking down the host. That suits the default limits: the
server peaks at about 350 MB while rotating a full vault, and about 600 MB if it is
busy at the same time. Too low a limit can stop a rotation part way, and with it
the revocation of a device. `SEALBOOK_MAX_CONCURRENT_ROTATIONS` multiplies the
memory rotations need, so raise the limit before raising that too.

The server logs the effective vault ceiling at startup, and `rotation_peak_bytes`,
an estimate of the memory the whole server needs during a rotation of the largest
size allowed. Other requests at the same time need more, so set the memory limit
well above it.

A single object is capped at 8 MiB of padded plaintext. An account may have 16
devices enrolled at once.

Attachments, the photos and files on notes and contacts, the files in Drive and
the messages and media of imported chats, have their own limits,
`SEALBOOK_MAX_ATTACHMENT_BYTES` and `SEALBOOK_MAX_ATTACHMENT_COUNT`. They are
stored on disk and never re-encrypted by a rotation, so they cost no memory and
can be raised on their own.

**There is no per-account attachment quota by default.** Drive files may be up to
4 GiB each, so the only early stop is the free-disk guard: a reservation is refused
with 507 when it would leave less than `SEALBOOK_MIN_FREE_BYTES` free. That protects
the server process but not other accounts, since one account can fill a shared disk.
**On a server with more than one account, set `SEALBOOK_MAX_ATTACHMENT_BYTES`** (and
usually the count). The server logs a warning at start when it is unlimited and has
more than one account. Each account may also hold at most 16 unfinished uploads, and
an unfinished upload is deleted 24 hours after its last chunk.

Deleting an attachment frees its quota at once, but the server keeps the file for
at least 48 hours. With `SEALBOOK_MAX_ATTACHMENT_BYTES` set, an account's stored
and recently deleted files together may take up to twice the limit. Past that, an
upload is refused with 507 and "recently deleted files still take up space" until
the old files are removed. Allow for this when you size the disk.

**Upgrading.** The database schema moves to version 8 and cannot be moved back. Take
a backup first.

## Behind a reverse proxy

Sealbook can face the internet directly, but a proxy must speak Sealbook's TLS
to the backend. Do not forward plaintext HTTP. The proxy also needs to be listed
so rate limiting can use the originating client address:

```yaml
SEALBOOK_TRUSTED_PROXIES: "10.0.0.2, 2001:db8::2"
```

List the address of each proxy, not the network it is on. If a container proxy
has no fixed address, give it one, or put it and Sealbook on a network of their
own and list only that network's subnet.

> [!CAUTION]
> Anyone whose own address is covered by an entry can claim any other address and
> so avoid rate limits. A wide block such as `10.0.0.0/8` hands that to every
> device on your network, and `0.0.0.0/0` to every IPv4 caller. Leave the setting
> unset for direct connections.

## Backups

Any file-level backup tool, such as Duplicati, can back up the data volume while
the server runs, as long as it takes the snapshot and not the live database:

| Back up | Exclude |
| --- | --- |
| `/data/snapshot/`, `/data/blobs/`, `/data/tls/` | `/data/sealbook.db*`, `/data/blobs/tmp/` |

`/data/snapshot/sealbook.db` is a consistent copy the server writes once a day
(see `SEALBOOK_SNAPSHOT_INTERVAL`). Attachment files never change once written,
and a deleted one stays for at least 48 hours, so a run any time before the next
snapshot is complete. Include the `blobs/store-id` file: the server uses it to
refuse attachment files that belong to another database.

The files are mode `0600` and owned by uid `10001`, so the backup tool must run
as that user or as root. Mount the volume read-only.

The storage key is not in this list. Keep it separately.

> [!IMPORTANT]
> A backup holds the server's OPAQUE setup and its TLS private key as well as
> your ciphertext. Turn on the backup tool's encryption.

> [!WARNING]
> Do not back up the live `sealbook.db` while the server is running. SQLite may
> have newer committed pages in its `-wal` file.

### Restoring

1. Stop the server.
2. Put back `blobs/` and `tls/`, and copy `snapshot/sealbook.db` to
   `sealbook.db`. Remove any `sealbook.db-wal` and `sealbook.db-shm` left over.
3. Restore ownership and modes, which backup tools do not always keep:
   `chown -R 10001 /data` and `find /data/blobs -type d -exec chmod 700 {} +`.
   Recreate `blobs/tmp/` with mode `700` if it is missing.
4. Provide the storage key and start the server. The log reports any attachment
   whose file is missing.

To test a restore without touching the live server:

```bash
./scripts/sealbook-verify-backup.sh /path/to/restored /path/to/storage.key
```

It opens every attachment file with the key, then starts a real server against
the copy. `sealbook-server --verify-storage` runs the first half on its own. The
key file must be readable by whoever runs the script, so give it a temporary copy
from your password manager and delete that afterwards.

## Running from source

For development, install Rust 1.89 or newer, which is the minimum the crates
declare, and run:

```bash
cargo run -p sealbook-server
```

The server listens on `https://127.0.0.1:8443`, creates `sealbook.db`, `tls/`,
`blobs/`, `keys/` and `snapshot/`, and generates a local certificate and storage
key. This mode is for development, not production.

Building the whole workspace needs 1.91, which the Android bindings' own
dependencies require. The server, the CLI and `sealbook-vault`, which the
desktop app uses, build on 1.89.
