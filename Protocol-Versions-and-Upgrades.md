# Protocol versions and upgrades

Sealbook declares four versions, and they move independently. This page is for
anyone running a server alongside clients they did not update at the same moment,
and for anyone changing the protocol later.

Everything is currently at version 1.

## What is versioned

| What | Where it lives | Current |
| --- | --- | --- |
| Wire protocol | Reported by `GET /health/crypto`, checked by every client | `sealbook-v1` |
| Sealed envelope | The first byte of every object's decrypted plaintext | `1` |
| Payload schema | The `version` field inside each object's JSON | `1.0` |
| Server database | SQLite's `user_version` header | `1` |

They are separate on purpose. The envelope framing can change without the HTTP
routes changing; a payload can gain a field without either. A reader needs to
know which of the four it is looking at, so each says so in its own place.

## Version mismatches, and what you will see

**A client against a server speaking another wire protocol.** The client checks
`GET /health/crypto` before it sends anything: before a username, a device key
or an OPAQUE exchange. You get a message naming both versions and asking you to
update whichever is older. Nothing has left the device at that point.

This check is the reason a mismatch is legible. Without it, the two builds get as
far as some field one of them encodes differently, and you see a decode error
about that field instead of the real problem.

**A client against a newer database.** The server refuses to start, naming the
version it found and the version it understands. It does not attempt to open or
migrate a database from a future build, because a partial downgrade is worse than
a refusal. Run the newer server, or restore a backup from before the upgrade.

**A client reading a payload from a newer client.** Readable, as long as the major
version matches. Clients accept any minor version within their own major, because
a minor bump may only add a field an older reader can safely leave alone.

**An object sealed in a newer envelope.** Refused, per object, with an error. It
is never read under the content type the server reports: the type inside the
envelope is the authenticated one, and preferring the server's label would let
the server choose how a payload is parsed.

## Fields a client does not recognise

Clients preserve them. When you edit a contact, note, calendar, task or setting,
the save merges your changes onto the payload as it was stored, so a field
written by a newer client survives an edit made on an older one.

This reaches inside lists. A key a newer client added to one email address, one
phone number, one work entry, one date, one social account, one photo entry or
one repeat rule (its `nthWeekday` included) is carried through a save too, and so is a feature flag in the account settings
that this build has no switch for.

This matters more than it sounds. Without it, opening a note on an older client
and saving it would silently drop whatever the newer one had added. That is not
an error anyone would see, just data quietly gone. If you run clients of
different ages against one vault, this is the behaviour that makes it safe.

A save also keeps the schema version honest. If the stored payload declares a
later minor version than the one the editing client writes, the stored version
is kept rather than being stamped back down, because the payload still carries
the keys that version added.

What is *not* preserved is a field the editing client owns and you have just
cleared. Clearing a nickname removes it, rather than the old value merging back
in.

## Running a mixed set of clients

Within one major payload version and one wire protocol, any mix is fine: the web
client, the Firefox extension, the Android app and the CLI all write the same
envelope and the same payload schema, from one shared implementation rather
than four. See [Client architecture](Client-Architecture).

Across a wire protocol bump, update the server first. Clients refuse a server
they do not understand, so the alternative order leaves every client erroring
until it is updated.

## Changing the protocol

Each version has one bump procedure.

**Wire protocol.** Add the old string to `SUPPORTED_PROTOCOL_VERSIONS` for as
long as older clients should keep working, and mount the new routes under their
own `/vN` prefix beside the existing ones. Both live in
`crates/sealbook-protocol/src/version.rs`. `schema/wire.json` describes one
protocol, so regenerate it, and the web's `wire.gen.ts`, with the bump.

**Sealed envelope.** Add a reader for the new leading byte in `open_envelope`
and keep the old one. Objects carry the version they were written under until
something rewrites them, so the old reader stays until a key rotation has touched
every collection. Only then is it safe to delete.

**Payload schema.** Bump the minor for a field an older reader can ignore. Bump
the major only for a change that would make an older reader misread something it
already understands, which means a field changing meaning or type, not a field
being added. Add new keys to the owning type's key list in `sealbook-core` in the
same commit, or a save will treat them as someone else's and both write and
preserve them. Regenerate `schema/payloads.json` and add a fixture case for the
new key, so every client is checked against it.

**Database schema.** Raise `SCHEMA_VERSION` and add a step to `migrate` in
`crates/sealbook-server/src/db.rs`. The version is stored in SQLite's
`user_version`, which is transactional, so a migration and the bump that records
it commit together or not at all.

## Cryptographic algorithms

Not versioned by number, but prepared for change. Every key-derivation and
signing transcript carries a labelled domain separator ending in `-v1`, so a
changed transcript takes a new label and old signatures cannot be confused with
new ones. Scheme and ciphersuite identifiers are strings stored per record, so a
stored record says which algorithm made it rather than relying on whatever the
current build prefers.

Swapping an algorithm therefore means adding the new identifier alongside the
old, not reinterpreting existing records.
