# Sealbook

Documentation for [Sealbook](https://github.com/silent-sphinx/sealbook), a fully
end-to-end encrypted, self-hosted vault for contacts, calendars, notes,
bookmarks, tasks, files and archived messages. Your data is encrypted on your device, and the server only ever
stores ciphertext.

> [!WARNING]
> Sealbook is in early development. Do not let it be the only copy of anything
> you would be upset to lose.

## Start here

- **[Getting started](Getting-Started)** if you have a server to connect to and
  want to set up your account.
- **[Threat model](Threat-Model)** if you are deciding whether to trust Sealbook
  with your data. Read this before you do.
- **[Protocol overview](Protocol-Overview)** if you want the shape of how it all
  fits together, in diagrams, before the detailed reference pages.
- **[Deployment and configuration](Deployment-and-Configuration)** if you are
  the one running the server.

## Using Sealbook

- [Clients](Clients) covers the desktop app, the Android app and the CLI: what
  each one can do, and how to point it at
  your server. [Feature matrix](Feature-Matrix) is the full comparison.
- [Contacts, calendars, notes and bookmarks](Contacts-Calendars-Notes-and-Bookmarks)
  covers what you can store, how it is organised, and how to import and export
  it.
- [Drive](Drive) covers files and folders.
- [Messages](Messages) covers importing chats from WhatsApp, Telegram, Instagram
  and SMS backups, and keeping them.
- [Offline editing](Offline-Editing) covers what works without a connection,
  when changes are sent, and what happens when two devices changed the same
  thing.
- [Devices and pairing](Devices-and-Pairing) covers adding a device, why your
  password alone cannot do it, and what removing one costs.
- [Recovery and passwords](Recovery-and-Passwords) covers your password, your 24
  recovery words, and what to do when one of them is lost.
- [CLI reference](CLI) is the command-line client, command by command.

## Running a server

- [Deployment and configuration](Deployment-and-Configuration) covers Docker,
  TLS, environment variables, storage limits, reverse proxies, backups and
  running from source.
- [Self-hosting Sealbook](Self‐Hosting-Sealbook) covers putting Sealbook behind
  Tailscale, including why it has to be `tailscale serve --tcp`.
- [Protocol versions and upgrades](Protocol-Versions-and-Upgrades) covers what
  happens when a client and a server are different ages, and what changes when
  the protocol does.
- [Client architecture](Client-Architecture) covers how the clients share one
  implementation, how
  the clients are tested against each other, and how to change what is stored.
- [Protocol flows](Protocol-Flows) is every request in order, as sequence
  diagrams: sign-in, pairing, recovery, writes, reads, rotation, attachments.
- [Object schemas](Object-Schemas) is the map of the schema bundles: the
  sealed envelope, content types, reserved ids, payload keys and export files.

## When something breaks

- [Troubleshooting](Troubleshooting), organised by what you are seeing.

## Two things worth knowing early

**Your 24 recovery words are the whole account.** They can reset your password,
add a device, and decrypt everything you have. They are shown once, when your
account is created. Write them on paper. If you lose them and your password, no
one can recover your data, including whoever runs the server.

**Your password alone cannot get you onto a new device.** A new device needs the
key that opens your vault, and the server has no usable copy to hand over. You
add a device either from a device you already have, or with your recovery
phrase. There is no third way.
