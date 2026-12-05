# Threat model

What Sealbook protects, what it does not, and what you are trusting when you run
it. Written for someone deciding whether to host this for themselves or for a
household, and for anyone who wants to check the claims in the
[README](https://github.com/silent-sphinx/sealbook) against what the code
actually does.

The short version: the server stores ciphertext it cannot read, and it cannot
add a device, forge a write or quietly drop an object without a client noticing.
It can see how much you store and when, it can stop answering, and it can serve
you a stale but genuine view of your own vault. Your recovery phrase is a
complete credential for your account. Your password never protects a copy of your
collection key, because the server holds no such copy.

## What the server never sees

Objects are encrypted on the device before they are sent. The collection key
that opens them is never uploaded in usable form.

- **Contents.** Contacts, calendar events, notes, bookmarks, tasks and the
  address books, calendars, notebooks, collections and task lists holding them
  are sealed with
  XChaCha20-Poly1305 under a per-collection key. A bookmark's address is part of
  its payload, so the server does not learn which sites you save.
- **What kind of thing each object is.** Every row is stored under one content
  type, `application/vnd.sealbook.sealed`, and the real type travels inside the
  encrypted envelope. The server refuses a write that labels itself anything
  else, so it cannot learn that one row is a contact and another a note, and a
  deletion does not reveal what kind of thing was deleted.
- **Exact sizes.** Plaintext is padded up to a power of two between 256 bytes
  and 8 MiB before encryption, so the server sees a size bucket rather than a
  length. Attachments are padded with Padmé, so the server learns an
  attachment's size to within a few percent, never exactly.
- **Your password.** Authentication is OPAQUE, an asymmetric password-authenticated
  key exchange: the password never leaves the device, not even hashed.
- **Which sites you bookmark.** No client fetches a saved address, for a page
  title, a favicon, a preview or anything else. A request like that would tell
  the site, and anyone watching the connection, that this account holds that
  address, and no encryption on the Sealbook side would help.

## What the server necessarily knows

Encryption does not hide the shape of the traffic, and some of this is what
makes synchronisation work at all.

- Your username, and that an account exists.
- How many objects you have, their size buckets (and an attachment's size to
  within a few percent, since Padmé padding hides the exact length), and the revision number and
  timestamp of every write. A busy Tuesday is visible as a busy Tuesday.
- How many devices you have, their public keys, and the signed history of that
  list changing.
- The IP addresses your devices connect from. The rate limiter needs them.
- That a recovery happened, and that a key rotation happened.
- Which object is your account settings, and how often it changes. The default
  address book, notebook, calendar, bookmark collection and task list, and the
  settings object, are stored under fixed ids, so the server can tell them from
  the rest even though it cannot read them.
- Which usernames exist. Registration and a username change answer "username
  taken", so anyone who can reach the port can test whether a name is in use.
  Login does not leak this: an unknown name and a wrong proof both get a decoy
  of the same shape. If the names on your server are sensitive, set
  `SEALBOOK_DISABLE_REGISTRATION=1` once your accounts exist, which stops the
  check from being asked.

If hiding the *pattern* of your use from the person running the server matters
to you, Sealbook does not do that. The person running the server is normally
you, which is the case this is designed for.

## What the server can do, and what you would notice

The server is not trusted with your data, but it is trusted to be available and
to be honest about what is current. The protocol turns the dishonesty it can
still attempt into something a client refuses rather than something it believes.

| The server tries to | Result |
| --- | --- |
| Read or modify an object | Cannot. Any change breaks the AEAD tag and the object fails to open. |
| Withhold, drop or roll back an object | Detected. Every write carries a manifest, signed by the writing device, over the id, revision, tombstone flag and ciphertext digest of every object in the collection. A reader re-derives that digest from what it was served and refuses if it disagrees. |
| Forge a write | Cannot. A write is stored only if its manifest carries a valid dual signature from an enrolled device, and the server holds those devices' public keys only. |
| Add a device of its own | Cannot. The device roster is signed by a device already in the previous roster and carries a MAC under the collection key, which the server does not have. Clients take the device list from the signed roster, never from the server's word. |
| Replay an old roster or manifest | Detected. Clients pin the highest roster and manifest sequence they have accepted and refuse to go backwards. |
| Freeze you at a real past state | **Not detected.** A server can keep serving the latest manifest it holds, for ever. It is a genuine, signed state of your vault; it is just not the current one. Noticing means noticing that your other device's changes never arrive. |
| Delete everything | Can. Nothing in the protocol prevents this. Keep backups. |
| Refuse to answer | Can. This is a self-hosted server; availability is yours to manage. |

The honest summary of that table: **the server is trusted for freshness and for
nothing else.**

## Attachment files at rest

Attachment chunks are encrypted by the client and then again by the server, in
files whose keys live in the database under a storage master key held elsewhere.
See [How the server stores them](Protocol-Overview#how-the-server-stores-them).
These risks remain:

- **A compromised server.** The running process holds the master key. An
  attacker inside it gets client ciphertext, metadata, and the power to delete or
  withhold files. They do not get contents, and the native clients are not served
  by the server, so they cannot push code to them.
- **Deleted files in backups.** A backup taken before a deletion still holds the
  file and its key for as long as you keep that backup. Opening the contents also
  needs the master key and the client's keys.
- **Deletion on flash storage.** Removing a key overwrites its database page, but
  SSDs and copy-on-write file systems can keep old blocks. Keeping the master key
  off that disk is what stops a leftover wrapped key being useful.
- **Keys a device has already seen.** A revoked device, or someone holding an old
  recovery phrase, knows the attachment keys it could read, and attachments are
  not re-encrypted. Using them now also requires the file, which the server
  refuses to serve them and which a stolen disk without the master key does not
  yield.
- **File size.** The last chunk shows an attachment's padded size, within about
  12 percent. That can suggest whether it is a photo or a video, or match a
  well-known file. It does not reveal private content.
- **Timing.** File names and modification times say nothing, but the file
  system's change time still shows roughly when a file was written.
- **Attachments stored before this layer.** Backups and disk blocks from before
  the upgrade can hold their client ciphertext without the second layer.

## The three credentials, and what each one is worth

### Your recovery phrase is a complete credential

The 24-word phrase is not a backup hint or a second factor. It carries 256 bits
of entropy and, on its own, it can:

- reset your account password without knowing the old one,
- enrol a new device on your account,
- and decrypt everything in your vault, because the server holds a copy of your
  collection key wrapped to a key derived from the phrase.

One limit applies to a recovery. A device recovering with the phrase has no
roster or manifest it already trusts, so nothing vouches for the ones the server
shows it. A hostile server can show a recovering device a stale or doctored view
of the vault. The rotation that follows the recovery signs a new roster and
manifest from what the device sees, so recover from a device and a server you
trust.

Anyone who has the phrase has the account. Treat it the way you would treat a
hardware wallet seed: on paper, somewhere physical, not in a password manager
synced to a service you do not control, and never typed into anything but a
Sealbook client.

Because the phrase opens the vault, a recovery leaves the account owing a key
rotation: the phrase that was just used, and every copy of it, still works until
that rotation replaces the collection key and issues a new phrase. The server
refuses writes until it is done, and the client does it immediately. If a
recovery is interrupted before that, finish it.

### Your password protects no copy of your collection key

The server holds no copy of the collection key wrapped under your password. The
only wraps it stores are one per enrolled device, to that device's X-Wing key,
and the phrase wrap. A device that has been revoked or has lost its record gets
back in by pairing or by the phrase, never by the password alone.

The password still matters in two places, and **someone who steals the database
or a device can attack it offline** in both. Argon2id makes each guess expensive,
but a guessable password is guessable:

- the OPAQUE record the server stores for your account, and
- on the web client and the Firefox extension, the device's at-rest record,
  which is sealed under a key derived from the password. The Android app keeps
  its record under a key in the Android keystore, and the CLI under one in the
  operating system's keychain, so neither depends on the password.

Use a long password. The strength rule (a zxcvbn score of at least 3) is enforced
by the client only. The server never sees the password, so it cannot check it, and
a modified client can set a weak one.

A session token is weaker than the password, deliberately:

- A token alone can read ciphertext and metadata. It cannot decrypt anything.
- A token alone cannot write, because a write needs a manifest signed by a
  device's private keys, which live only on that device. Creating, committing
  or deleting an attachment needs a device signature too, and uploading a chunk
  needs the secret that only a signed create is given.
- A token more than five minutes old cannot rotate the key, change the password
  or username, revoke a device, or delete the account. Those need a fresh login.

### A device holds the key, so losing one matters

Every enrolled device holds the collection key, wrapped to its own X-Wing key
pair. The wrap is bound to the account, the device and the key epoch, so the
server cannot move one device's wrap to another. Revoking a device rotates the collection key and re-encrypts the whole
vault under a new one, so the revoked device cannot read anything written after
that point. It keeps whatever it had already synced; nothing can take that back.

The password-authentication step is the one classical piece of the login: OPAQUE
is not post-quantum. A quantum computer that captured one credential response
could recover the server's OPRF key from it and then guess the password offline,
at Argon2id cost. Getting such a response needs an enrolled device's signing key,
because the server checks the device's hybrid signature before it answers a login
start, and a device that has that key already exposes its at-rest records. So
this adds nothing an attacker holding a device did not already have. It will be
revisited when the CFRG has a post-quantum OPRF or OPAQUE profile.

Pairing a new device requires both devices at once. The code the new device
shows is the password for a PAKE bound to its keys, and the server only ever
sees the first three of its eight words, so it cannot stand in the middle of a
pairing: it gets one guess at the other five per attempt, and a wrong guess
fails the pairing visibly. What a PAKE cannot stop is a user typing in a code
someone else sent them, which is why the approving device shows what is joining
and asks before adding it, and why only the new device ever shows a code.

### The migration window

An account made before v2 owes one rotation, which the first client to sign in
performs. Until it lands, the roster is unmigrated, and a device signing in fresh
can be served a forged collection key for reading. That key opens nothing the
manifest lists, so the device sees a refusal rather than wrong data, and the
rotation replaces the key. The server refuses writes in the meantime. Sign in
from a device you already use and finish the migration promptly.

## Transport, and who the certificate authority is

Sealbook requires TLS 1.3 and refuses any key exchange but the hybrid
post-quantum one, X25519MLKEM768, in both directions: the client rejects a
server that offers only classical X25519, so a TLS-terminating proxy cannot
quietly downgrade the connection.

In `self-signed` mode, which is the shipped default, **you are the certificate
authority.** Clients pin the certificate your server generated. That is safe
once a client has the right certificate, and trust-on-first-use before that: a
client that accepts whatever it is handed on its first connection would accept
an interceptor's certificate just as readily. Compare the SHA-256 fingerprint
the server logs at startup against what your client reports, over some channel
other than the connection you are checking.

In `provided` mode a public CA vouches for the name instead. In `proxy` mode
your reverse proxy holds the certificate clients check, and the hop from the
proxy to Sealbook is secured separately; everything the proxy terminates, the
proxy can see at the TLS layer, though not your plaintext, which is encrypted
beneath it.

## The pre-auth preflight

Before a client sends anything that identifies you or your account, it reads the
server's self-described crypto profile from `GET /health/crypto` and refuses a
server it cannot safely use. The profile names the protocol generation, the
transport and key exchange the server expects, the signature and AEAD suites, the
password KDF, and whether the server withholds the OPAQUE response until a device
has proved possession. The client checks each field against what this build
requires.

A mismatch is either a hard stop or a warning. A protocol this build does not
speak, an object cipher, signature suite, key wrap or password KDF it cannot
interoperate with, or (on the native clients) a server reporting that it does not
require the post-quantum key exchange, all stop the flow before anything is sent.
A looser sign-in policy, an unfamiliar recovery method, or a field the server left
out is surfaced as a warning instead, so a legitimately different self-hosted
server is not mistaken for a dangerous one.

The profile is self-reported over TLS and carries no signature, so a dishonest
server can lie about every field in it. It is worth checking anyway, because it
catches an honestly misconfigured server before you trust it. The guarantees a
hostile server cannot fake are the ones above: the TLS handshake, the pinned
certificate, and the roster and manifest checks.

The native clients, the CLI and Android, run the TLS handshake themselves, so they
require X25519MLKEM768 at the handshake and refuse a server that does not
negotiate it. The web app and the Firefox extension hand TLS to the browser, which
does not let a page require a key exchange or read the certificate. There the
preflight asserts the advertised profile and otherwise relies on the browser's own
certificate validation and on the roster and manifest checks, so a server
reporting that it does not require the post-quantum key exchange is a warning
there rather than a refusal.

## Post-quantum posture

The concern is harvest-now-decrypt-later: traffic captured today and decrypted
by a quantum computer later.

- **Transport:** X25519MLKEM768, required rather than preferred.
- **Key wrapping:** X-Wing, a hybrid of X25519 and ML-KEM-768, for every copy of
  the collection key handed to a device. The phrase wrap is symmetric: a key
  derived by HKDF from the phrase's 256 bits, with XChaCha20-Poly1305.
- **Signatures:** every device signature is a dual signature, ML-DSA-65 and
  Ed25519, and both must verify.
- **Symmetric:** XChaCha20-Poly1305, which needs no replacement. The server's
  attachment storage layer uses only this and HMAC-SHA256, with 256-bit keys.

Three classical pieces remain, each contained:

- **OPAQUE** authenticates the password. Login start checks the device's hybrid
  signature first, and the exchange runs inside the post-quantum TLS session, so
  recording the traffic does not yield a response to attack. See the device
  section above for what a quantum attacker holding a device could do.
- **CPace pairing** authenticates the pairing run and nothing more. The
  collection key does not travel through it: it is sent as an X-Wing wrap. Against
  a quantum attacker the code is quantum-annoying rather than broken, since each
  guess at the 55-bit secret needs a live run.
- **The self-signed certificate's signature**, ECDSA P-256. Breaking it takes an
  active attack at connection time, not a recording made now and opened later,
  which is why those certificates expire after a year rather than lasting
  indefinitely.

The classical halves of the hybrids are still there on purpose: a break in the post-quantum
scheme should not be a break in Sealbook.

## Out of scope

Things Sealbook does not and cannot defend against:

- **A compromised device.** It holds the collection key. Malware on your laptop
  reads your vault, and no server-side property changes that.
- **A compromised client build.** If the code running on your device is not the
  code in these repositories, none of the above holds.
- **Where the web app comes from.** Whoever serves the web app's JavaScript can
  change it to read the vault of anyone who loads it. A server that hosts its own
  web client is therefore trusted with more than the table above says, for the
  people who use that client. Host the web client apart from the server, or accept
  that a compromised host compromises web users. The native clients and the
  extension are not served this way.
- **Losing every enrolled device and your phrase.** There is no third path. The
  server cannot help; it has no form of your key that it can open, and the
  password alone opens nothing.
- **Traffic analysis.** See what the server necessarily knows, above.
- **Denial of service.** Rate limits and quotas bound what one account can cost
  the server, but a determined attacker who can reach the port can make it
  unavailable.
- **Someone reading over your shoulder.** Still a thing.

## If you are running this for other people

- Close registration once their accounts exist: `SEALBOOK_DISABLE_REGISTRATION=1`.
  Until you do, anyone who can reach the port can create an account.
- Give them the certificate fingerprint out of band, if you are using
  `self-signed`.
- Tell them the phrase is the account. Someone who treats it as a throwaway
  hint has no recovery path, and someone who leaves it lying around has no
  account security.
- Keep backups, and check that they restore. Nothing in the protocol protects
  you from the server losing data.
