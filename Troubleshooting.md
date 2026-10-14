# Troubleshooting

Organised by what you are seeing. If your problem is that the server will not
start, that belongs in
[Deployment and configuration](Deployment-and-Configuration) instead.

## Nothing connects at all

Work through these in order, because the first two cause the great majority of
it.

### Is the server reachable?

From the machine you are using, not from the server itself:

```bash
curl -k https://sealbook.lan:8443/health
```

`ok` means the server is up and you can reach it. Anything else is a network,
port or firewall problem rather than a Sealbook problem. The `-k` skips the
certificate check, which is exactly what you are not allowed to skip in a real
client, so this only tells you the port is answering.

### Does the certificate cover the address you are using?

This is the most common cause, and it looks like a mysterious refusal rather
than a helpful message.

A self-signed Sealbook certificate only covers the names and addresses listed
in `SEALBOOK_TLS_SANS`. If clients reach the server as `sealbook.lan` but that
name is not in the list, every one of them will refuse to connect, even though
the server is clearly right there.

Fix it by adding the address to `SEALBOOK_TLS_SANS` and restarting. The
certificate is regenerated, which means every client has to be given the new
copy. See [Certificates](Deployment-and-Configuration#certificates).

### Is your browser recent enough?

Sealbook requires a post-quantum TLS handshake, and an older browser cannot do
it. You need Chrome or Edge 131+, Firefox 132+, or Safari 26+.

An unsupported browser fails as a bare connection error with nothing useful in
it, so check the version before looking any further.

```bash
curl https://sealbook.lan:8443/health/crypto
```

That shows what the server requires.

### Is something terminating TLS in the middle?

A reverse proxy or tunnel that terminates TLS and opens a new connection to
Sealbook will not work. Sealbook checks the handshake from both ends on purpose,
so that nothing in the middle can quietly weaken it.

Whatever sits in front of it has to pass the connection through untouched. For
Tailscale specifically, that means `tailscale serve --tcp` and not `--https`;
see [Self-hosting Sealbook](Self‐Hosting-Sealbook).

## Certificate errors

### In a browser

Visit the server's own address once, for example
`https://sealbook.lan:8443/health`, and accept the certificate there. The web
client can talk to it afterwards.

Before you accept it, compare the fingerprint the browser shows against the one
the server printed when it started. Check it over some other channel, such as
reading it off the server's own console, rather than over the connection you are
checking. The first connection is the one an interceptor would want.

### On Android

```text
SSLHandshakeException: java.security.cert.CertPathValidatorException:
Trust anchor for certification path not found.
```

The phone does not trust the server's certificate. That message means the
certificate is wrong or unknown, not that the handshake is unsupported.

Release builds of the app trust only the certificates the phone already trusts,
so a self-signed Sealbook certificate will never work with one. For a phone you
actually carry, get a certificate from a public CA or from Tailscale. Debug
builds can be given one extra certificate, which the app's README covers.

### In the CLI

The CLI needs the certificate as a file, and looks for `cert.pem` in the current
directory unless told otherwise:

```bash
docker compose cp sealbook:/data/tls/cert.pem ./cert.pem
sealbook --tls-ca ./cert.pem --server https://sealbook.lan:8443 login
```

If the certificate was regenerated, your old copy is stale. Copy it again.

## Signing in and accounts

### `registration is closed on this server`

The server has `SEALBOOK_DISABLE_REGISTRATION` set, which is the correct state
for a server that already has its accounts. Ask whoever runs it to let you in.

### `username taken`

Someone already has that name. Pick another.

### `recent login required`

Some actions need a sign-in less than five minutes old: changing your password
or username, revoking a device, replacing your recovery phrase and deleting your
account.

Sign in again and retry. That is the whole fix.

### `expired token` or `missing token`

Your session has run out. Sessions last 24 hours. Sign in again.

### I know my password but a new device will not let me in

This is working as intended, and it is the thing about Sealbook that most
surprises people.

Your password alone cannot get a new device onto your account, because a device
needs the key that opens your vault and the server has no usable copy to give
it. You need either an existing device, by pairing, or your recovery phrase.

See [Devices and pairing](Devices-and-Pairing).

### `rate limited`

Too many attempts from your address in a short time. Wait, then try again.

If you are behind a proxy and everyone shares one apparent address, the server
needs `SEALBOOK_TRUSTED_PROXIES` set so it can see who is actually who. If you
are scripting, slow the script down.

## Pairing

### `expired`

A pairing attempt lasts three minutes. Nothing is harmed. Start again on the new
device for a fresh code.

### `pair confirmation`

The confirmation code you typed did not match the one the other device showed.
Usually a typo, so try again. Spaces and capitalisation are ignored, so those
are not the problem.

If it keeps happening with a code you are certain you copied correctly, stop
pairing. That mismatch is the signal that something is interfering with the
connection between your devices and the server, which is the one thing the code
exists to catch.

### I have 16 devices

That is the limit. Revoke a device you no longer use, then pair the new one.
Remember that revoking rotates your vault key and issues a new recovery phrase,
so have a pen ready. See [Devices and pairing](Devices-and-Pairing).

## Using a client

### `set SEALBOOK_PASSWORD to unwrap the collection key`

The CLI's data commands take your password from the environment rather than
prompting:

```bash
read -rs SEALBOOK_PASSWORD && export SEALBOOK_PASSWORD
```

See [Passwords](CLI#passwords).

### `account storage quota exceeded`

You have hit the limit on how much this account may store, 64 MiB by default, or
50,000 items. If the server is yours, see
[Storage limits](Deployment-and-Configuration#storage-limits). If it is not, ask
whoever runs it.

### A write was refused and mentions a rotation

Your account owes a key rotation, which happens after a recovery or a device
revocation that did not finish. The server holds writes until it is done.

Sign in again. Your client picks the rotation up, completes it, and prints the
replacement recovery phrase. Write it down.

### Changes I made on my other device are not here

First the ordinary explanations: the other device had not finished syncing when
you last had it open, or this one has not synced since. Open both and give them
a moment.

If one device keeps showing a state the other has moved past, for a long time,
take it more seriously. A server cannot tamper with your data or forge a change,
but it can keep serving a real, older state of your vault instead of the current
one, and that is the one dishonesty your clients cannot detect for you. The way
it shows up is exactly this: changes that never arrive. If the server is not
yours and this persists, be suspicious of it.

### A client says the data it was served was not signed properly

Wording varies between clients. The meaning is that the server returned
something none of your devices vouched for.

This is not a transient network error and retrying will not clear it. Either
the server's data has been damaged, for instance by a restore from a bad backup,
or something is interfering with it. If the server is yours, check its logs and
restore from a backup you have verified. Do not dismiss it as a glitch.

### The CLI deleted fields from my contact or note

`contacts update` and `notes update` rebuild the record from the flags you
passed, so anything the CLI has no flag for is removed. Phone numbers,
addresses, birthdays, photos, richer profile sections, a note's place in its
tree and its pinned status all go.

This cannot be undone from the client. Restore from an export if you have one,
and edit those records in the web client from now on. See
[Editing with the CLI](Contacts-Calendars-Notes-and-Bookmarks#editing-with-the-cli).

### An imported repeating event lost its repeat

Deliberate. If a calendar file's repeat rule is too unusual for Sealbook to
express exactly, the rule is dropped and the single event is kept, rather than
being approximated into something that would put appointments on days the file
never mentioned. Recreate the repeat in the client.

### The web client loads but cannot reach the server

If the web client is served from a different address than the Sealbook server,
the server has to allow that address in `SEALBOOK_CORS_ORIGINS` or the browser
blocks its requests. The browser console will say so explicitly.

## Checking the server

| | |
| --- | --- |
| `GET /health` | Returns `ok` if the server is running. |
| `GET /health/crypto` | What the server requires of a connection. |
| `docker compose logs -f sealbook` | Startup details, certificate fingerprint and expiry, warnings. |

The startup log is worth reading when something is unexplained. It prints the
certificate fingerprint, the names it covers, when it expires, and the limits in
force.

## Still stuck

Open an issue on [the repository](https://github.com/silent-sphinx/sealbook),
with your client, the server's startup log, and what you were doing.

Do not paste your recovery phrase, your password, or the contents of a state
file into an issue. Nothing anyone needs in order to help you requires any of
them.
