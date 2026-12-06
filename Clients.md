# Clients

The server stores your vault but gives you no way to read it. Everything you
actually do happens in a client, which is where your data is encrypted and
decrypted. This page covers the four that exist and how to connect each one.

## Which one to use

| | Web | Android | CLI | Firefox extension |
| --- | --- | --- | --- | --- |
| Contacts and address books | Yes | Yes | Yes, bar socials, photo and most dates | No |
| Calendars and events | Yes | Yes | Yes | No |
| Repeating events | Yes | Yes | Imported, kept and listed, not created | No |
| Notes and notebooks | Yes | Yes | Yes | No |
| Bookmarks and collections | Yes | Yes | Yes | Save the current page |
| Drive (files and folders) | No | Yes | No | No |
| Tasks and task lists | Yes | Yes | Yes | No |
| Import and export | Contacts, calendars, notes, tasks, bookmarks, whole account | Contacts, calendars, notes, tasks, bookmarks, whole account | Contacts, calendars, notes, tasks, bookmarks, whole account | No |
| Pair a new device | Yes | Yes | Yes | Yes |
| Recover an account | Yes | Yes | Yes | No |
| Where it runs | Any current browser | Android | macOS, Linux, Windows | Firefox |

[Feature matrix](Feature-Matrix) lists every feature on every client, with the reason
when one is missing.

The web client is the most complete. The CLI covers every kind of item and is
useful for scripting and for checking what is really in the vault, but it is a
terse tool rather than a comfortable one: it has no flags for a contact's social
accounts, photo or most dates, and it cannot make repeating events. Editing a
record with it keeps the parts it has no flag for, as stored.

All four write the same data, so a contact you add on your phone opens in the
browser and in the CLI unchanged. They do this because they share one
implementation of the protocol and of how each kind of item is stored, rather
than four that are kept in step by hand. [Client architecture](Client-Architecture)
explains how, and what is still written separately in each.

A client that does not support a kind of item leaves those items alone rather
than hiding or rewriting them.

## Pointing a client at your server

Every client needs the server's address, for example
`https://sealbook.lan:8443`. The address has to be one the server's certificate
covers, which for a self-signed certificate means it has to appear in
`SEALBOOK_TLS_SANS`. Connecting by an address that is not listed will be
refused, even if it reaches the right machine.

Sealbook requires TLS 1.3 with a post-quantum key exchange and will not accept
anything less, in either direction. That is deliberate, and it has one practical
consequence: anything sitting between your client and the server has to pass the
connection through untouched rather than terminating it. If you are putting
Sealbook behind Tailscale, see
[Self-hosting Sealbook](Self‐Hosting-Sealbook), which covers exactly this.

## The web client

The web client runs entirely in your browser. It is served as static files, and
the server it is served from does not have to be the Sealbook server.

### Browser requirements

Your browser must support the hybrid post-quantum TLS handshake:

- Chrome or Edge 131 and later
- Firefox 132 and later
- Safari 26 and later

Older browsers cannot connect at all. This shows up as a connection failure
rather than a useful message, so it is worth checking first if nothing is
working.

### Running it

The [sealbook-web](https://github.com/silent-sphinx/sealbook-web) repository has
a Docker image:

```bash
docker compose up --build
```

Then open `http://localhost:8080` and set your server address in the connection
settings. The repository's README covers building from source.

### Certificates

If your server uses a self-signed certificate, your browser will not trust it
until you tell it to. Visit the server's own address once, for example
`https://sealbook.lan:8443/health`, and accept the certificate there. After
that the web client can talk to it.

Compare the certificate fingerprint your browser shows against the one the
server prints when it starts. Do that over some other channel, not over the
connection you are checking.

If the web client is served from a different address than the Sealbook server,
add that address to `SEALBOOK_CORS_ORIGINS` on the server or its requests will
be blocked.

## The Android app

[sealbook-android](https://github.com/silent-sphinx/sealbook-android) is built
with Jetpack Compose. It covers contacts and address books, richer contact
profiles, calendars and events including repeating ones, notes and notebooks,
bookmarks, and tasks and task lists. It imports and exports contact files, `.ics`
calendars, notes and task files, and can export and restore the whole account as
one JSON file.

Set the server address from the gear icon on the login screen.

The app trusts the certificates your phone already trusts. For a server with a
self-signed certificate, or one issued by your own certificate authority, use
**Add CA certificate** in the same server settings and pick a copy of that
certificate. Compare its fingerprint with the one the server logs before you add
it. A certificate from a public CA, or from Tailscale, needs no setup.

Device secrets are kept in Android's secure storage.

## The Firefox extension

[sealbook-firefox](https://github.com/silent-sphinx/sealbook-firefox) puts one
button in the toolbar that saves the page you are on as a bookmark: a short form
for the title, collection, tags and a note.

It is not a view onto the web client's session. It pairs as its own device, with
its own keys, so it shows up in your device list and can be revoked without
touching anything else. It shares the web client's protocol layer, so it needs a
sibling checkout of both `sealbook` and `sealbook-web` to build. Its README has
the steps.

## The CLI

The CLI ships in the main [sealbook](https://github.com/silent-sphinx/sealbook)
repository. You need Rust 1.88 or newer:

```bash
cargo run -p sealbook-cli -- --help
```

It needs three things to find your account:

- `--server`, the server address. Defaults to `https://127.0.0.1:8443`.
- `--tls-ca`, a copy of the server's certificate. Defaults to `cert.pem` in the
  current directory.
- `--state`, the file holding this device's keys. Defaults to
  `.sealbook-state.json` in the current directory.

Copy the certificate out of a Docker deployment with:

```bash
docker compose cp sealbook:/data/tls/cert.pem ./cert.pem
```

The state file is this device's identity. It is encrypted, and losing it means
losing this device, not your account: pair again, or recover with your phrase.
Do not copy it to another machine to save pairing. Two machines sharing one
device identity is not a configuration the protocol expects.

See [CLI reference](CLI) for the commands.

## Using more than one client

Nothing special is needed. Pair each one, and they all read and write the same
vault. Changes show up on the other devices the next time they sync. The web
client and the Android app also keep working offline; if two devices change the
same item, both changes are kept. See [Offline editing](Offline-Editing).

An account can have 16 devices enrolled at once. The web client in a given
browser counts as one, and so does each CLI state file. Clearing your browser
storage destroys that device, and getting back in means pairing again or using
your recovery phrase, which takes a new slot either way. Pairing is refused at
the limit, so revoke the devices you no longer use; see
[Devices and pairing](Devices-and-Pairing). A recovery is never refused, so the
limit cannot lock you out.
