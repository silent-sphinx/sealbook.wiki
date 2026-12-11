# Protocol flows

Every request a client makes, in the order it makes them. Body shapes are in
`crates/sealbook-protocol/schema/wire.json` (see [Object schemas](Object-Schemas));
this page is the sequencing and what each side checks. In every diagram, "Core"
is `sealbook-core` inside the client: it builds each request and judges each
response, and the host only moves bytes.

## Routes

```mermaid
flowchart LR
    subgraph small["Small body, short timeout"]
        h["GET /health/crypto"]
        reg["POST /v2/opaque/register/{start,finish}"]
        login["POST /v2/opaque/login/{challenge,start,finish}"]
        rd["GET /v2/collections/{id}/changes<br/>GET …/keys<br/>GET …/manifest<br/>GET …/manifest/buckets<br/>GET …/roster"]
        pair["POST /v2/pair/join<br/>GET /v2/pair/{id}<br/>POST /v2/pair/{id}/{respond,confirm,approve,cancel}"]
        rec["POST /v2/recover/{start,finish}"]
        acct["POST /v2/account/challenge<br/>POST /v2/account/username<br/>POST /v2/account/password/start<br/>POST /v2/account/password<br/>DELETE /v2/account<br/>DELETE /v2/session"]
    end
    subgraph obj["Object body limit"]
        put["PUT …/objects<br/>PUT …/objects/batch"]
    end
    subgraph rot["Operator body limit, concurrency capped"]
        rotate["POST …/rotate"]
    end
    subgraph att["Chunk body limit"]
        a["POST, GET …/attachments<br/>GET, DELETE …/attachments/{aid}<br/>POST …/{aid}/commit<br/>PUT, GET …/{aid}/chunks/{i}"]
    end
```

**Before anything else**, a client reads `GET /health/crypto` and refuses a
`protocol` it does not support. Nothing identifying has been sent at that point.

## Keys and who holds them

```mermaid
flowchart TD
    ck["Collection key (epoch N)"]
    ck --> dw["Wrap per device<br/>kind device, X-Wing HPKE"]
    ck --> pw["Phrase wrap<br/>kind phrase, HKDF + XChaCha20-Poly1305"]

    roster["Roster seq S, epoch N<br/>devices + phrase verification keys"]
    roster -->|"signed by a member of S-1<br/>(or the phrase key)"| sig["ML-DSA-65 + Ed25519"]
    roster -->|MAC| ck

    man["Manifest seq M<br/>root over 256 buckets"] -->|"signed by a device<br/>in the roster"| sig
```

A client pins the newest roster it has verified and only moves the pin by a
signed step (`GET …/roster?from=pin`). Device lists, manifests and pairing
codes are always checked against that pin, never against what the server says.

## Register

```mermaid
sequenceDiagram
    participant D as New device (Core)
    participant S as Server
    Note over D: Generate device keys, collection id,<br/>collection key, 24-word phrase
    D->>S: register/start { username, OPAQUE request }
    S-->>D: { OPAQUE response }
    Note over D: Build OPAQUE upload. Wrap the key for<br/>the device and the phrase.<br/>Sign genesis roster (self only) and the<br/>manifest of the empty collection.
    D->>S: register/finish { upload, device, enrollment_signature,<br/>key_wraps, phrase_recovery, roster, manifest, collection_id }
    S-->>D: { account_id, collection_id }
    Note over D: Check the echoed collection is the one<br/>the genesis roster was signed over
```

An account has a signed manifest from its first moment, so no client ever
accepts an unsigned "your vault is empty". A duplicate `collection_id` is a 409.

## Sign in

Three rounds. Device possession is proved **before** the server releases any
OPAQUE material, so nobody can harvest an OPRF evaluation to attack a password
offline.

```mermaid
sequenceDiagram
    participant D as Device (Core)
    participant S as Server
    D->>S: login/challenge { username, device_id }
    S-->>D: { challenge_id, challenge_ct, challenge_enc }
    Note over S: Unknown user or device gets a<br/>challenge sealed to a dummy key
    Note over D: Open challenge with the device HPKE key
    D->>S: login/start { challenge, device_signature, OPAQUE KE1 }
    S-->>D: { login_id, OPAQUE KE2 }
    D->>S: login/finish { login_id, KE3, device_signature }
    S-->>D: { session_token, account_id, collection_id,<br/>key_epoch, key_wraps, rotation_owed? }
    Note over D: Open own device wrap, then verify<br/>the roster from the pin
    alt rotation_owed
        Note over D: recovery or upgrade:<br/>must rotate before any write
    end
```

`rotation_owed` is `recovery` after a recovery that has not yet rotated, and
`upgrade` for an account made before v2 whose migration rotation has not landed.
The server answers every write with 409 while one is owed, and a client refuses
to write until it has rotated. A device whose roster is not yet a migrated one
owes the rotation whatever the server says, so a server cannot talk a client out
of it.

## Pairing a device

The password alone can never enroll a device: the new device needs a wrap of
the collection key, which only an enrolled device or the phrase can make.

The joining device makes an eight-word code. The first three words are a
**nameplate** the server sees, to put the two devices in touch. The other five
never leave the devices: they are the password for a
[CPace](https://datatracker.ietf.org/doc/draft-irtf-cfrg-cpace/) run (a PAKE)
relayed through the server, whose associated data is the joining device's public
keys.

```mermaid
sequenceDiagram
    participant J as Joining device
    participant S as Server
    participant A as Approving device
    Note over J: Make the code: nameplate + 5 secret words.<br/>Show the words and a QR code.
    J->>S: pair/join { username, device keys, enrollment_signature, nameplate, sid, share }
    S-->>J: { pair_id }
    Note over A: User types or scans the code
    A->>S: GET pair/{nameplate} (session on the account)
    S-->>A: { device keys, sid, joiner share }
    Note over A: Refuse if the key rotated or the device is enrolled.<br/>Finish CPace over the secret words and those keys.
    A->>S: pair/{nameplate}/respond { share }
    J->>S: GET pair/{pair_id}
    S-->>J: responded { approver share }
    Note over J: Finish CPace over its own keys
    J->>S: pair/{pair_id}/confirm { hello sealed under the run's key }
    A->>S: GET pair/{nameplate}
    S-->>A: confirmed { hello }
    Note over A: Open hello. If it does not open, the code was<br/>wrong or the keys were swapped: cancel.<br/>Otherwise show what the device says it is.
    Note over A: User approves
    A->>S: pair/{nameplate}/approve { wrap, grant, roster + new device, sealed pin }
    J->>S: GET pair/{pair_id}
    S-->>J: ready { sealed pin }
    Note over J: Open the pin (roster seq, manifest seq,<br/>transcript) and trust from it. Sign in with the password.
```

The two runs only produce the same key if both devices hold the same secret
words **and** the approving device is looking at the keys the joining device
actually has, so a server that swaps keys cannot get a reply that opens. It
never sees the secret words and cannot test guesses offline: it gets one guess
per pairing, and a wrong guess makes the pairing fail where the user sees it.
The joining device's first roster pin also arrives sealed under the run's key,
so the server cannot choose it either.

Each step happens once: a pairing is answered by one device, which is then the
only one that may approve it, and the joining device replies once. The join
answer is a pair id and nothing else, so it says nothing about whether the
username has an account.

## Recovery

Recovery replaces a lost password and enrolls the recovering device, then forces
a rotation so the phrase just typed stops working. The recovering device is
shown a roster and manifest nothing yet vouches for, which is why the rotation
signs fresh ones and the user confirms the new phrase before anything is posted.

```mermaid
sequenceDiagram
    participant D as Recovering device
    participant S as Server
    Note over D: Derive phrase key and lookup_id from 24 words
    D->>S: recover/start { username, lookup_id, OPAQUE registration request,<br/>phrase_proof }
    S-->>D: { recovery_id, phrase wrap, roster, collection_id,<br/>OPAQUE response, challenge }
    Note over S: No match, or a proof that does not verify,<br/>returns a decoy of the same shape
    Note over D: Open phrase wrap, check the roster<br/>with the collection key it holds
    D->>S: recover/finish { new device, enrollment_signature,<br/>OPAQUE upload, roster + this device<br/>(phrase-signed), wrap for this device,<br/>phrase_proof }
    S-->>D: { account_id, collection_id }
    D->>S: Sign in
    S-->>D: rotation_owed = recovery
    D->>S: POST rotate (new key, new phrase,<br/>revoke_device_ids)
```

The OPAQUE response in `recover/start` is evaluated under the OPRF key the
current password is registered under, so it would let anyone test password
guesses. The server evaluates it under the username only when `phrase_proof`
verifies against the account's phrase key. Any other start is evaluated under
a name no account can hold.

## Account changes

A bearer token alone cannot change the password, rename or delete the account.
Each needs a device signature over a fresh server challenge.

```mermaid
sequenceDiagram
    participant D as Device
    participant S as Server
    alt rename or delete
        D->>S: account/challenge
        S-->>D: { challenge_id, challenge }
        D->>S: account/username or DELETE account { challenge, signature, … }
    else change password
        D->>S: account/password/start { OPAQUE registration request }
        S-->>D: { password_change_id, OPAQUE response, challenge }
        Note over D: Nothing is re-wrapped or re-encrypted:<br/>no wrap depends on the password.
        D->>S: account/password { upload, challenge, signature }
    end
```

The password start doubles as the challenge, so a password change is two round
trips. A rename also carries a new OPAQUE upload.

## Writing

```mermaid
sequenceDiagram
    participant D as Device (Core)
    participant S as Server
    D->>S: GET manifest/buckets?buckets=031f… (two hex digits per object)
    S-->>D: { manifest, 256 bucket digests, entries of served buckets }
    Note over D: Served entries hash to their bucket digests.<br/>Digests + count give the signed root.<br/>Signer is in the verified roster.
    Note over D: Seal each object. New entries, new root,<br/>manifest_seq + 1, revisions from latest + 1. Sign.
    D->>S: PUT objects/batch { objects[], manifest }
    alt seq and revisions are next, recomputed root matches
        S-->>D: { first_revision, latest_revision }
    else another device wrote first
        S-->>D: 409, re-plan against what was written
    end
```

```mermaid
flowchart LR
    e["Manifest entry<br/>id, revision, tombstone,<br/>SHA-256(nonce ‖ ciphertext)"] --> b["Bucket = id byte 0<br/>bucket digest over<br/>its entries sorted by id"]
    b --> r["Root = SHA-256(label,<br/>object_count, 256 digests)"]
    r --> m["ManifestBody<br/>signed ML-DSA-65 + Ed25519"]
```

`write_batches` in core splits a bulk write: a batch closes at 256 objects or
before its padded bytes pass 8 MiB, and a larger single object goes alone. A
single write uses `PUT …/objects`. Deletes are writes with `tombstone: true`.

## Reading

```mermaid
stateDiagram-v2
    [*] --> Page: GET changes?after=cursor
    Page --> Page: has_more, same manifest_seq<br/>(keep rows, advance cursor)
    Page --> Snapshot: resync<br/>(watermark aged out)
    Snapshot --> Snapshot: has_more, snapshot=true
    Page --> Restart: manifest_seq changed mid-walk
    Snapshot --> Restart: manifest_seq changed mid-walk
    Restart --> Page: drop rows, at most 3 times
    Restart --> Busy: 4th time
    Page --> Verify: no more pages
    Snapshot --> Verify: no more pages
    Verify --> [*]: digest matches signed manifest
    Verify --> Tamper: mismatch
```

Each row then opens to an object, a delete (row flag or sealed tombstone), or an
unreadable row with a reason: `Stored`, `Key` (a newer `key_epoch`, so fetch
`GET …/keys`), `Envelope`, or `Payload`. Unreadable rows are reported, never
silently dropped. A walk from nothing, or one that resynced, replaces the local
cache rather than merging.

## Rotation

The only write that touches every row, and the only way to revoke access.
Triggered by revoking devices, changing the phrase, finishing a recovery, or
the migration every pre-v2 account owes once.

```mermaid
sequenceDiagram
    participant D as Rotating device (Core)
    participant S as Server
    D->>S: Full verified read (walk + manifest)
    D->>S: GET roster
    Note over D: Plan: rows to re-seal and their revisions,<br/>tombstones kept, tombstones under the floor<br/>retired, devices that keep access.<br/>Refuse if any row cannot be re-sealed.
    Note over D: New key, epoch + 1, new phrase.<br/>Wrap for remaining devices and the phrase.<br/>Roster at new epoch, new manifest.
    D->>S: rotate { key_epoch, key_wraps, objects, manifest, roster,<br/>phrase_recovery, rotation_signature,<br/>revoke_device_ids, drop_tombstones }
    S-->>D: { key_epoch, latest_revision }
```

`revoke_device_ids` lists any number of devices, strictly ascending, so one
rotation can revoke several. The new phrase is shown and checked by the user
before the request is sent, and abandoning at that point posts nothing.

### The migration

An account made on protocol v1 owes a rotation of kind `upgrade`. The first v2
client to sign in performs it, and the user can revoke other devices in the same
step. Besides what any rotation does, it re-seals every object into payload
schema 1.1 (see [Protocol versions and upgrades](Protocol-Versions-and-Upgrades)),
leaves nothing wrapped under the password (the server dropped those wraps and salts at upgrade), and signs a roster
that marks the account migrated. Nothing else changes for the user: the same
devices, the same password, a new phrase.

A rotation refuses on a row it cannot re-seal, where an ordinary read counts it
and carries on: re-sealing a vault without it would delete it.

## Attachments

Photo, file and message-archive bytes never join the sealed-object set. Each
attachment has its own key (`adk`), stored in the plaintext of the object that
owns it (a note, card, Drive file or chat part), so rotation never touches a
chunk and the change feed never pulls one.

```mermaid
sequenceDiagram
    participant D as Device (Core)
    participant S as Server
    Note over D: Plan chunks of 4 MiB (200 MiB for a note or<br/>card, 4 GiB for a Drive file), the<br/>last one zero-padded (Padmé) to its<br/>padded size. Seal chunk i with adk,<br/>AAD = attachment id ‖ collection ‖ i ‖ count
    D->>S: POST /v2/attachments/challenge
    D->>S: POST attachments { attachment_id, chunk_count, chunk_size, auth }
    S-->>D: { state, upload_secret }
    Note over S: Reserve quota or refuse now.<br/>Re-declaring a pending id resumes<br/>and issues a new upload secret.
    loop each chunk
        D->>S: PUT …/chunks/{i}, nonce in x-sealbook-nonce,<br/>secret in x-sealbook-upload
    end
    D->>S: POST /v2/attachments/challenge
    D->>S: POST …/commit { auth }
    D->>S: Write the object holding adk + contentHash
    Note over D: Later, on read
    D->>S: GET …/chunks/{i}
    Note over D: Roll per-chunk SHA-256 with the count.<br/>Must equal contentHash or the download is refused,<br/>then truncate to the real byte size.
```

Create, commit and delete each carry a device signature (`auth`) over a fresh
single-use challenge, the same scheme as account changes. The signature covers
the operation, the collection and the attachment, and for a create the declared
chunking. A bearer token alone cannot create, commit or delete an attachment.
Nor can it upload a chunk: each chunk PUT must carry the upload secret that the
signed create returned. The server keeps only its hash, and drops that at
commit.

Both are rate limited per account: 3,000 challenges in any five minutes, and
6,000 attachment requests a minute. A file costs two challenges, and two more for
its preview. A client that is told it is rate limited waits and tries again,
with a new challenge each time, since a challenge is single use.

A large upload can be interrupted and resumed. Re-declaring a pending id issues a new
upload secret, and `GET …/attachments/{id}` lists the chunks the server already holds,
so the client sends only the rest. Each chunk PUT counts as activity, and a pending
upload expires 24 hours after its last one rather than its creation. An account may
hold 16 pending uploads at once. A failed or cancelled upload is deleted only by an
explicit cancel. `GET …/attachments/usage` returns the stored bytes and count, the
limits if any, and the per-file ceiling.

A download streams one chunk at a time. Each chunk is authentic when it arrives, but
only the whole is known to be the file, so a client keeps the result only after the
rolled-up hash matches. A partial read (a preview) must never be treated as complete.

The server cannot know which attachments are still referenced. A client sweeps
orphans itself: `GET …/attachments` lists ids and ages, and an id no decrypted
object references, older than 48 hours, is deleted.

**Sweep floor.** An older client's sweep knows nothing about Drive objects and would
delete their files. The server therefore keeps a per-account floor. A Drive-aware
client sends `x-sealbook-sweep: 2` on attachment create and list; either raises the
floor, and it never goes down. A list without the header on a raised account is
refused with a 409 `sweep-outdated`. Older clients treat a failed list as "skip the
sweep", so they delete nothing. The floor is per account, so the server does not
learn which files are Drive files.

## Application flow: a task action

The same shape covers every task action core plans (tick, delete, move, relist).

```mermaid
flowchart TD
    act["User ticks a task"] --> plan["Core task_complete(task, tasks, local clock)"]
    plan --> rep{"Repeating, with a<br/>later occurrence?"}
    rep -->|yes| roll["Stay open, move dueDate to next,<br/>prepend to completions (max 50),<br/>reopen done subtasks"]
    rep -->|no| done["done, completedAt"]
    roll --> p["Plan { writes, deletes, refusal }"]
    done --> p
    p -->|refusal| show["Show core's sentence, write nothing"]
    p -->|writes| w["Host writes each draft in order<br/>(Writing, above)"]
```

Core has no clock or zone database. The host passes local wall-clock values and
converts a rolled timed due date back to UTC.
