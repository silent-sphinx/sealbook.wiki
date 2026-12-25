# Clients

The server stores your vault but gives you no way to read it. Everything you
actually do happens in a client, which is where your data is encrypted and
decrypted. This page covers the three that exist and how to connect each one.

## Which one to use

| | Desktop | Android | CLI |
| --- | --- | --- | --- |
| Contacts and address books | Yes | Yes | Yes, bar socials, photo and most dates |
| Calendars and events | Yes | Yes | Yes |
| Repeating events | Yes | Yes | Imported, kept and listed, not created |
| Notes and notebooks | Yes | Yes | Yes |
| Bookmarks and collections | Yes | Yes | Yes |
| Tasks and task lists | Yes | Yes | Yes |
| Drive (files and folders) | Yes | Yes | No |
| Messages (imported chats) | Yes | No | Found by search |
| Import and export | Contacts, calendars, notes, tasks, bookmarks, messages, whole account | Contacts, calendars, notes, tasks, bookmarks, whole account | Contacts, calendars, notes, tasks, bookmarks, whole account |
| Pair a new device | Yes | Yes | Yes |
| Recover an account | Yes | Yes | Yes |
| Where it runs | macOS (Windows and Linux builds are untested) | Android | macOS, Linux, Windows |

[Feature matrix](Feature-Matrix) lists every feature on every client, with the reason
when one is missing.

The desktop app and the Android app are the clients to use day to day, and the
desktop app is the most complete.

The CLI covers every kind of item except Drive and Messages and is
useful for scripting and for checking what is really in the vault, but it is a
terse tool rather than a comfortable one: it has no flags for a contact's social
accounts, photo or most dates, and it cannot make repeating events. Editing a
record with it keeps the parts it has no flag for, as stored.

All three write the same data, so a contact you add on your phone opens on your
computer and in the CLI unchanged. They do this because they share one
implementation of the protocol and of how each kind of item is stored, rather
than three that are kept in step by hand. [Client architecture](Client-Architecture)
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
consequence: anything sitting between your client and the server either passes the
connection through untouched, or is a reverse proxy that speaks the same
post-quantum TLS on both sides, as described in
[Behind a reverse proxy](Deployment-and-Configuration#behind-a-reverse-proxy).
For Tailscale, see [Self-hosting Sealbook](Self‐Hosting-Sealbook).

## The desktop app

[sealbook-desktop](https://github.com/silent-sphinx/sealbook-desktop) is a native
app written in Rust. It is in beta, built and tested on macOS; Windows and Linux
builds exist but are untested and lack some features. Download it from the
repository's releases, or build it from source as its README describes.

It covers every kind of item, Drive and Messages included, and keeps working
offline. It also posts calendar reminders, can unlock with Touch ID on a Mac
that has it, and locks itself after a stretch without input, or on macOS when
the computer sleeps or the screen locks.

Enter the server address on the sign-in screen. A server whose certificate comes
from a public CA, or from Tailscale, needs nothing more. For a self-signed
certificate the app asks, on the first connection, whether to trust it, and
shows its fingerprint: compare that with the one the server logs before you say
yes. The app remembers the certificate for that server, and if the server later
presents a different one it stops syncing and asks again rather than accepting
it quietly. **Settings > About** can forget a remembered certificate.

The device's keys and its copy of the vault are kept in files sealed under a key
derived from your password.

## The Android app

[sealbook-android](https://github.com/silent-sphinx/sealbook-android) is built
with Jetpack Compose. It covers contacts and address books, richer contact
profiles, calendars and events including repeating ones, notes and notebooks,
bookmarks, tasks and task lists, and Drive. It imports and exports contact
files, `.ics` calendars, notes, task and bookmark files, and can export and
restore the whole account as one JSON file. It posts calendar reminders.

Set the server address from the gear icon on the login screen.

The app trusts the certificates your phone already trusts. For a server with a
self-signed certificate, or one issued by your own certificate authority, use
**Add CA certificate** in the same server settings and pick a copy of that
certificate. Compare its fingerprint with the one the server logs before you add
it. From then on that certificate is the only one the app trusts for that server,
in place of the ones the phone trusts. A certificate from a public CA, or from
Tailscale, needs no setup.

If the server later presents a different certificate, the app shows the new
fingerprint and asks before it trusts it.

Device secrets are kept in Android's secure storage.

## The CLI

The CLI ships in the main [sealbook](https://github.com/silent-sphinx/sealbook)
repository. You need Rust 1.89 or newer:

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
vault. Changes show up on the other devices the next time they sync. The desktop
app and the Android app also keep working offline; if two devices change the
same item, both changes are kept. See [Offline editing](Offline-Editing).

An account can have 16 devices enrolled at once. Each desktop app sign-in, phone
and CLI state file counts as one. Deleting a device's stored keys, by clearing the
app's data or removing a state file, destroys that device, and getting back in means pairing again or using
your recovery phrase, which takes a new slot either way. Pairing is refused at
the limit, so revoke the devices you no longer use; see
[Devices and pairing](Devices-and-Pairing). A recovery is never refused, so the
limit cannot lock you out.
