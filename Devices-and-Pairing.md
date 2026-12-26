# Devices and pairing

Every device you use Sealbook from has to be added to your account
individually. This page covers how, and what happens when you remove one.

## Why your password is not enough

On most services, your password is the whole account: type it anywhere and you
are in. Sealbook does not work that way, and it is worth understanding why
before you are stuck in front of a new phone.

Reading your vault needs the key that opens it, and the server does not have a
usable copy. Only your own devices do. So a brand new device cannot simply be
told a password and get to work. It has to be handed the key by something that
already holds it.

There are exactly two things that can do that:

- **Another device you already have.** This is pairing, and it is the normal way.
- **Your recovery phrase.** This is the fallback for when you have no working
  device left. See [Recovery and passwords](Recovery-and-Passwords).

There is no third way, and no amount of knowing your own password substitutes
for either.

## Pairing a new device

You need both devices in front of you. The new one asks to join, the existing
one approves.

### On the new device

Choose the option to add this device to an existing account and enter your
username. It shows an eight-word **pairing code**, and the same code as a QR
code, then waits.

### On the device you already have

Choose **Add device**, then scan the QR code or type the eight words. You can
type just the first four letters of each word. The desktop app can scan with the
computer's camera or read the QR code from a picture.

Once the new device answers, you are shown what it says it is, such as
**Sealbook for desktop on macos** or **Google Pixel 8a**, and asked whether to approve it.
**Only approve a device you are holding and set up yourself.** Approving gives
it the key to your vault, so it asks for your password.

There is nothing to compare by eye. The code is not just an address: only the
first three words are sent to the server, and the other five prove to each
device that the other one has the same code. If the server tried to put a
device of its own in the middle, or the code was mistyped, the pairing fails
instead of going through.

### If it fails

A code works for one attempt. If you mistype it, or the pairing is refused,
start again on the new device for a fresh code. Never type in a code someone
sent you: a code only ever comes from the screen of the device you are adding.

### Time limit

A pairing attempt lasts **three minutes**. If you run out of time, nothing is
harmed: start again on the new device for a fresh code.

Once approved, the new device asks for your password once to finish, and you can
sign in on it from then on. The approval carries a sealed pin of the approving
device's view of the vault: the roster sequence, the manifest sequence and a
transcript. The new device starts from that pin, so it refuses a server that
shows it anything older.

## Pairing with the CLI

The same flow, spelled out. On the new machine:

```bash
sealbook --server https://sealbook.lan:8443 pair-join --username alice
```

It prints the eight words, and the code as a QR in the terminal for a phone to
scan, then waits. On a machine already enrolled:

```bash
sealbook --server https://sealbook.lan:8443 pair --code "<the eight words>"
```

That asks for your password, waits for the new machine to answer, shows what it
says it is, and asks before approving.

The new machine prints `approved` and can then run `sealbook login`.

## Seeing your devices

Every client can list the devices on your account. In the desktop app and the
Android app this is in Settings. With the CLI:

```bash
sealbook devices list
```

Each device has a name, generated the first time it opens your vault, such as
**Quiet Otter**. Next to it is the kind of device and a coarse description of
it:

| Kind | Example |
| --- | --- |
| Desktop app | macOS |
| Android device | Google Pixel 8a |
| CLI | Linux |

A desktop app that predates its own kind reports only its operating system, so
it reads just **Device**, as in **Device · macOS**, until it is updated.

Any device can rename any other, from the same list (`sealbook devices rename`
on the CLI). Your own device's name is shown on the Android account screen.

A device that has not opened your vault since names were added shows **Device
type not reported yet**, under a name generated from its id. If you do not
recognise it, it is probably one you stopped using.

The names and descriptions are stored encrypted in your vault, like the rest
of your data, so the server cannot read them. They are only labels: which
devices are on your account is still decided by the signed list described
below, never by a name.

That list does not come from the server's word for it. It comes from a record
your own devices sign each time the list changes, so a server cannot add a
device of its own and have your clients believe in it.

An account can hold **16 devices** at once. Pairing is refused at the limit,
so revoke an old device first. A recovery is never refused, so the limit cannot
lock you out of your own account.

## Revoking a device

Revoke a device when you have lost it, sold it, or simply stopped using it.

In the desktop app or the Android app, revoke from the device
list in Settings.
With the CLI:

```bash
sealbook devices revoke --device-id <uuid>
```

Repeat `--device-id` to revoke several devices in one rotation. The other
clients let you tick several, or revoke every other device at once,
which is the quick answer to "I do not know which of these is mine".

### What revoking actually does

Removing a device from the list on its own would achieve very little, because
that device already holds the key to your vault. So revoking does more:

1. A brand new vault key is made.
2. Everything in your vault is re-encrypted under it.
3. A new recovery phrase is issued, because the old one unwrapped the old key.
   You are shown it and asked to type back a few of its words before anything
   is sent, so a rotation you abandon at that point changes nothing.

The practical results are worth knowing in advance:

- **Write the new recovery phrase down.** It is shown once, and the old one
  stops working. This surprises people who expected to revoke a device and move
  on.
- **The revoked device keeps what it already had.** It cannot read anything
  written after the revocation, but whatever it had already synced is on it, and
  nothing can reach out and take that back. If the device is in someone else's
  hands, assume they have what was on it.
- **It takes a moment on a large vault**, because everything is being
  re-encrypted and sent back.

### Very large vaults

The re-encrypted vault goes to the server in a single request, so a vault that
cannot fit in one request cannot be rotated. In practice this only matters if
someone has raised the storage limits well above the defaults without raising
the request limit to match. If you run the server, see
[Storage limits](Deployment-and-Configuration#storage-limits). The limits that
ship are consistent with each other.

## If you lose a device

Act in this order:

1. **Revoke it** from another device you still have. That rotates the key and
   cuts the lost device off from everything written afterwards.
2. **Write down the new recovery phrase** you are given.
3. If the lost device was your only one, you cannot revoke from anywhere. Use
   your recovery phrase to get onto a new device first, which also rotates the
   key, then revoke the lost device from there.

If you have lost your only device **and** your recovery phrase, the data is
gone. The server holds no form of your key that it can open. This is the
tradeoff you accepted when you chose a vault the server cannot read.
