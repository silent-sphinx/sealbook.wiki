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
nc -vz sealbook.lan 8443
```

If that cannot connect, it is a network, port or firewall problem rather than a
Sealbook problem. If it connects, the port is open, which says nothing yet about
TLS or the certificate.

> [!NOTE]
> Do not judge the server by an ordinary `curl` or browser. Sealbook accepts only
> a post-quantum handshake, and a tool without it, including the `curl` that comes
> with macOS, reports a handshake failure from a healthy server.

### Does the certificate cover the address you are using?

This is the most common cause, and it looks like a mysterious refusal rather
than a helpful message.

A self-signed Sealbook certificate only covers the names and addresses listed
in `SEALBOOK_TLS_SANS`. If clients reach the server as `sealbook.lan` but that
name is not in the list, every one of them will refuse to connect, even though
the server is clearly right there.

Fix it by adding the address to `SEALBOOK_TLS_SANS` and running
`docker compose up -d`; a plain restart keeps the old setting. The certificate is
regenerated, which means every client has to be given the new copy. See [Certificates](Deployment-and-Configuration#certificates).

### What does the server require?

Sealbook requires TLS 1.3 with the `X25519MLKEM768` key exchange. OpenSSL 3.5 or
later can make that handshake, and shows the certificate the server presents:

```bash
openssl s_client -connect sealbook.lan:8443 -groups X25519MLKEM768 </dev/null \
  | openssl x509 -noout -fingerprint -sha256 -ext subjectAltName
```

That prints the certificate's fingerprint, to compare with the one the server
logs, and the names and addresses it covers. "Failed to set groups" means your
OpenSSL is too old, not that the server is at fault.

With a `curl` that supports the key exchange, `/health/crypto` lists everything
the server requires, and the server's version. `-k` skips the certificate check,
so use it only to look:

```bash
curl -k https://sealbook.lan:8443/health/crypto
```

### Is something terminating TLS in the middle?

Clients and server both insist on the post-quantum handshake, so that nothing in
the middle can quietly weaken it. A reverse proxy or tunnel that terminates TLS
works only if it offers `X25519MLKEM768` to clients and uses it again on its own
connection to Sealbook, with the server in `proxy` mode; see
[Behind a reverse proxy](Deployment-and-Configuration#behind-a-reverse-proxy).

Anything else has to pass the connection through untouched. For Tailscale
specifically, that means `tailscale serve --tcp` and not `--https`; see
[Self-hosting Sealbook](Self‐Hosting-Sealbook).

## Certificate errors

### On Android

```text
Can't verify the server's certificate (... Trust anchor for certification path
not found.). Check the CA certificate in the server settings.
```

The phone does not trust the server's certificate. That message means the
certificate is wrong or unknown, not that the handshake is unsupported.

The app trusts what the phone already trusts, unless you add a certificate for
the server, which is then the only one it trusts there. Open
the server settings from the login screen and use **Add CA certificate** to add
your server's self-signed certificate, or your own CA's, after comparing its
fingerprint with the one the server logs. If the server's certificate was
regenerated, add the new one. A certificate from a public CA, or from Tailscale,
needs none of this.

If the server's certificate has changed, the app shows the new fingerprint and
asks. Compare it with the one the server logs before you choose **Trust the new
certificate**. If nobody changed anything on the server, cancel.

### In the desktop app

```text
This server's certificate has changed
```

The app remembered a different certificate for this server, and stops syncing
rather than accept a new one quietly. If the server's certificate was
regenerated, or you moved it to a new one, compare the fingerprint shown with the
one the server logs, then trust the new certificate. If you did not change
anything on the server, do not accept it: something between you and the server
may be presenting its own.

If the server has moved to a certificate from a public CA, use **Forget pinned
certificate** in **Settings > About**.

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
or username, approving or revoking a device, replacing your recovery phrase and
deleting your account.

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

Too many attempts from your address, or on your account name, in a short time.
Wait, then try again.

If you are behind a proxy and everyone shares one apparent address, the server
needs `SEALBOOK_TRUSTED_PROXIES` set so it can see who is actually who. If you
are scripting, slow the script down.

## Pairing

### `expired`

A pairing attempt lasts three minutes. Nothing is harmed. Start again on the new
device for a fresh code.

### `That code doesn't match the new device`

The code entered on the device you already have is not the one the new device
showed. Usually a typo. A code is good for one attempt, so start again on the
new device for a fresh code. You only need the first four letters of each word,
and scanning the QR code avoids typing altogether.

If it keeps happening with a code you are certain you copied correctly, stop
pairing. A mismatch is also what you see when something has swapped the new
device's keys on the way between the two devices, which is the one thing the
code exists to catch.

### I have 16 devices

That is the limit. Revoke a device you no longer use, then pair the new one.
Remember that revoking rotates your vault key and issues a new recovery phrase,
so have a pen ready. See [Devices and pairing](Devices-and-Pairing).

## Using a client

### `set SEALBOOK_PASSWORD to sign in`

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

Your account owes a key rotation: after a recovery, until the rotation that
replaces your phrase has landed, or once for an account made before protocol v2.
The server holds writes until it is done.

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

### An imported repeating event lost its repeat

Deliberate. If a calendar file's repeat rule is too unusual for Sealbook to
express exactly, the rule is dropped and the single event is kept, rather than
being approximated into something that would put appointments on days the file
never mentioned. Recreate the repeat in the client.

## Checking the server

| | |
| --- | --- |
| `GET /health` | Returns `ok` if the server is running. |
| `GET /health/crypto` | What the server requires of a connection, and the server's version. |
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
