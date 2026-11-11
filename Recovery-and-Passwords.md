# Recovery and passwords

Your account has two secrets that matter: a password you use every day and a
recovery phrase you should never need. This page explains what each one is
worth, and what to do when one of them is lost.

## Your password

Your password never leaves your device. Not in plain text, and not as a hash.
The server proves you know it without ever learning it, so there is nothing for
it to look up, reset, or hand to anyone who asks.

That has two consequences.

The good one: nobody who breaks into the server walks away with your password.

The one that asks something of you: if somebody steals a copy of the server's
database, they can sit at home and guess your password as fast as their hardware
allows, with no rate limit in the way. Each guess is made deliberately expensive
to compute, which buys you a great deal if your password is long and buys you
almost nothing if it is `summer2026`.

So use a long password. A passphrase of several unrelated words is easier to
type on a phone than a short tangle of symbols and far harder to guess. This is
the most load-bearing decision you make as a user of Sealbook.

### Changing it

Any client can change your password from its settings. You need your current
password to do it.

Changing your password does not re-encrypt your vault and does not affect your
devices. They carry on working.

In the CLI:

```bash
sealbook account password
```

It asks for the current password, then the new one twice. Your other devices
stay enrolled; their sessions end, so each asks for the new password the next
time it signs in.

### Changing your username

Also possible from the same place, and equally uneventful. Your data is tied to
your account, not to the name on it. In the CLI: `sealbook account rename
--username <new name>`.

## Your recovery phrase

When your account is created you are shown 24 words, once.

**Those 24 words are the whole account.** Not a hint, not a backup question, not
a second factor. Whoever has them can:

- set a new password without knowing the old one,
- add their own device to your account,
- and read everything in your vault.

The server keeps a copy of your vault key wrapped up so that those words, and
only those words, can unwrap it. That is what makes them able to rescue you, and
it is exactly why they are dangerous.

### Where to keep it

Treat the phrase the way you would treat the backup phrase for a hardware
wallet:

- **On paper.** Written out, somewhere physical, somewhere you will still be
  able to find it in two years.
- **Not in a password manager that syncs to a service you do not control.**
  Putting it there hands your vault to whoever can get into that service, which
  defeats the point of self-hosting.
- **Never typed into anything but a Sealbook client.** Nothing else has any
  reason to ask for it. Anything that does is trying to take your account.

Two copies in two places is reasonable. Zero copies is the common mistake, and
it is unrecoverable.

## Recovering your account

Use this when you have forgotten your password, or when you have no working
device left. You will need your username and the 24 words.

Choose the recovery option in any client, enter the phrase and set a new
password. In the CLI:

```bash
sealbook --server https://sealbook.lan:8443 recover --username alice
```

When it finishes:

- **Your old password no longer works.** The one you just set replaces it. That
  is the point: the phrase exists for the case where the password is what was
  lost.
- **The device you recovered on is now enrolled**, so you can use it
  immediately.
- **You are given a new recovery phrase. Write it down.** It is shown once, and
  the old words stop working.

### Why you get a new phrase

Because the phrase you just used still opens the vault, and so does every other
copy of it that exists anywhere. Handing you the same words back would mean that
a phrase you may have just read aloud over the phone, or found on a scrap of
paper of uncertain history, carries on working for ever.

So a recovery makes a new vault key, re-encrypts your vault under it, and issues
new words for it. Your client does this straight away, and the server will not
accept writes until it is done.

If a recovery is interrupted part way through, before the new phrase appears,
this is not a disaster but it is unfinished. Sign in again. Your client picks up
where it left off and prints the replacement phrase. Do not stop until you have
words written down.

## Getting a fresh phrase on purpose

If you think your phrase has been seen by someone, or you simply do not know
where that piece of paper went, replace it:

```bash
sealbook phrase
```

The web client and the Android app offer the same thing in settings. As with a
recovery, this rotates the vault key and gives you new words, and the old ones
stop working.

Replacing the words without rotating the key would be theatre: anyone who had
seen the old phrase could still unwrap the key, because the key would not have
changed.

## Staying signed in

A signed-in session lasts **24 hours**, then you sign in again.

A session on its own is deliberately weak. It can fetch your encrypted data, but
it cannot decrypt anything, because the key for that is on your device and not
in the session. It cannot write anything either, since a write has to be signed
by the device making it.

Some actions need more than a session. Changing your password or username,
revoking a device, replacing your phrase and deleting your account all require a
sign-in **less than five minutes old**. If you have been signed in a while and
one of these is refused, sign in again and retry. That is the whole fix.

## If you have lost both

If you have no working device and no recovery phrase, your data cannot be
recovered. Not by you, not by whoever runs the server, not by anyone.

The server holds only a copy of your vault key wrapped to secrets it does not
have. There is no master key, no reset, and no support channel that can change
that. It is the direct cost of a vault that the server cannot read, and the
reason the phrase is worth a few minutes with a pen.

Keep your own backups of anything you would be upset to lose. See
[Backups](Deployment-and-Configuration#backups) if the server is yours.
