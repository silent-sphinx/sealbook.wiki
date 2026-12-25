# Getting started

This page takes you from nothing to a working vault with your contacts,
calendars and notes in it. It assumes someone has already put a Sealbook server
somewhere you can reach. If that someone is you, start with
[Deployment and configuration](Deployment-and-Configuration) and come back here.

Before you put anything real in Sealbook, read the
[Threat model](Threat-Model). It is short, and it tells you what you are
trusting.

## What you need

Two things:

1. **A server.** One server holds everyone's vaults. It stores encrypted data
   and nothing else, so it never needs to be told what your contacts are.
2. **A client.** This is the part you actually use. There is a desktop app, an
   Android app and a command-line tool.
   See [Clients](Clients) for what each one can do and how to point it at your
   server.

Sealbook always uses TLS, and on a home network or VPN the server makes its own
certificate. Your client has to be given a copy of that certificate before it
will connect. [Clients](Clients) covers how, per client.

## Create your account

Open your client, point it at your server address, and register with a username
and a password.

Two things about the password, because they are easy to get wrong and expensive
to get wrong:

- It never leaves your device, not even as a hash. The server cannot tell you
  what it is, reset it, or check it for you.
- It guards your sign-in, and on the desktop app it also seals what the
  device keeps on disk. Someone who walks off with the server's
  database, or with a laptop you use the desktop app on, can guess it offline, at
  their leisure. A guess from the database alone does not open your vault, because no
  key is wrapped under the password, but a long password is still the single
  most useful thing you can do here. Clients refuse a weak one.

Registration is open until the person running the server closes it. If you get
turned away, ask them to let you in.

## Write down your recovery phrase

The moment your account is created you are shown 24 words. **They are shown
once.** Write them down on paper before you click past them.

Those words are not a hint and not a second factor. Anyone holding them can
reset your password, add their own device to your account, and read everything
in your vault. Treat them the way you would treat the backup phrase for a
crypto wallet: on paper, somewhere physical, not in a password manager that
syncs to a service you do not control.

They are also the only way back in if you forget your password. There is no
other path, and the server genuinely cannot help. See
[Recovery and passwords](Recovery-and-Passwords).

## Put your data in

New accounts start with one address book, one calendar, one notebook, one
bookmark collection and one task list, so you can begin adding things straight
away. The desktop app also adds a collection for imported messages. You can make more of any of them later.

If you already keep contacts or calendars somewhere else, you can bring them
over instead of retyping them. Every client
imports vCard and CSV contact files and `.ics` calendar files, which is what Apple
Contacts, Google Contacts, Outlook, Thunderbird and most spreadsheets will
export. See [Contacts, calendars, notes and bookmarks](Contacts-Calendars-Notes-and-Bookmarks).
Chat history from WhatsApp, Telegram, Instagram or an SMS backup can come in
too, on the desktop app; see [Messages](Messages).

## Add your other devices

Your phone and your laptop each need to be added to the account. You cannot do
this by typing your password into the new device on its own, because a device
needs a copy of the key that opens your vault and only a device that already has
it can hand it over.

So pairing uses both devices at once. The new device shows an eight-word code,
which you type or scan on a device you already have. Most of that code never
reaches the server, which is what stops it standing in the middle of the
process. Only ever enter a code shown on the device you are adding. Full
instructions are in
[Devices and pairing](Devices-and-Pairing).

## Choose what Sealbook calls you

Setup asks for your name when you create an account in the desktop or Android
app. It is optional. If you give one, the app greets you with it on every device.
You can add, change or remove it later under **Settings > Your name**. The name is
encrypted with the rest of your vault, so the server cannot read it, and it does
not change the username you sign in with.

Your initials in the app come from the name too. The lock screen shows your
username, because it cannot read the vault. To see your name there instead, turn
on the lock screen switch on the same page. That keeps a copy of the name on that
device, where anyone holding it can read it, and it is off until you choose it.
Turning it off or signing out deletes the copy.

## Close registration

If the server is yours, this is the last setup step. Once everyone who needs an
account has one, set `SEALBOOK_DISABLE_REGISTRATION: 1` in `docker-compose.yml` and
run `docker compose up -d`. Until you do, anyone who can reach the port can sign up.

Existing accounts and device pairing carry on working normally.

## Where to go next

- [Clients](Clients) for setting up the desktop app, the Android app or the CLI.
- [Contacts, calendars, notes and bookmarks](Contacts-Calendars-Notes-and-Bookmarks) for what you can
  store and how to import and export it.
- [Devices and pairing](Devices-and-Pairing) for adding and removing devices.
- [Recovery and passwords](Recovery-and-Passwords) for the recovery phrase,
  password changes and what to do if something is lost.
- [Troubleshooting](Troubleshooting) when something will not connect.
