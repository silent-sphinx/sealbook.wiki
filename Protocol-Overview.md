# Protocol overview

How the pieces of the Sealbook protocol fit together, in diagrams. This is the
map to read before the detailed pages: [Protocol flows](Protocol-Flows) for every
request in order, [Object schemas](Object-Schemas) for the stored formats, [Devices and pairing](Devices-and-Pairing) and
[Recovery and passwords](Recovery-and-Passwords) for the account flows, and
[Protocol versions and upgrades](Protocol-Versions-and-Upgrades) for what moves
when a version does.

The authoritative copy of everything drawn here is the server repository:
`crates/sealbook-protocol` for the wire types, `crates/sealbook-crypto` for the
cryptography, and `crates/sealbook-core` for the client side of every flow. Core
is the one implementation all the clients call; [Client architecture](Client-Architecture)
shows how it is shared and tested.

## Where the trust lives

Everything meaningful happens on the client. The server stores and orders
ciphertext, enforces quotas, and checks signatures it cannot forge, but it never
holds a key that opens anything.

```mermaid
flowchart LR
    subgraph client["Your device (plaintext)"]
        pw["Password"]
        phrase["24 recovery words"]
        ck["Collection key<br/>(XChaCha20-Poly1305)"]
        obj["Objects: contacts, calendars,<br/>notes, bookmarks, tasks,<br/>Drive, Messages"]
        att["Attachment keys"]
    end

    subgraph server["Server (ciphertext only)"]
        store["Sealed objects<br/>(one content type)"]
        wraps["Wrapped collection keys"]
        chunks["Attachment chunks"]
        man["Signed manifests + rosters"]
    end

    pw -->|OPAQUE login| server
    phrase -.->|recovers| ck
    ck -->|seals| obj
    obj -->|"encrypt + pad"| store
    ck -->|"HPKE-wrapped per recipient"| wraps
    att -->|"encrypt chunks"| chunks
    client -->|"sign"| man

    classDef c fill:#1b5e2010,stroke:#2e7d32;
    classDef s fill:#b71c1c10,stroke:#c62828;
    class client c
    class server s
```

The server only ever sees one content type,
`application/vnd.sealbook.sealed`, so it cannot tell a contact from a note or
learn what kind of object was deleted. It also sees a coarse `padded_size`
(rounded to a power of two, or for an attachment padded with Padmé) and revision numbers, and nothing else about a
payload.

## The key hierarchy

One **collection key** encrypts every object in a vault. Nobody signs in with
it; instead it is wrapped separately for each party that is allowed to reach it,
and each party unwraps its own copy. The device wraps use X-Wing, a
hybrid post-quantum HPKE. The phrase wrap is symmetric: HKDF from the phrase's
256 bits of entropy, then XChaCha20-Poly1305. No wrap is sealed under the
password, so the server holds nothing a password guess could open.

```mermaid
flowchart TD
    ck["Collection key<br/>32 bytes"]

    ck --> dw["Device wrap<br/>X-Wing HPKE"]
    ck --> pw["Phrase wrap<br/>HKDF + XChaCha20-Poly1305"]

    dw --> dsk["Device HPKE secret<br/>(never leaves the device)"]
    pw --> pk["Phrase key from<br/>24 words"]

    dsk --> use1["Everyday use on an<br/>enrolled device"]
    pk --> use2["Add a device /<br/>recover without password"]

    classDef key fill:#0d47a115,stroke:#1565c0;
    class ck key
```

The two paths exist because they fail independently. Lose a device and the
others still hold their own wraps; lose every device and the recovery words still
reach the key. Changing the password re-wraps nothing, because no wrap depends on
it. See [Recovery and passwords](Recovery-and-Passwords) for why the
password alone can never add a device.

## Sealing an object

An object's real type travels *inside* the encryption, in a sealed envelope, so
the server's single content type leaks nothing. The envelope is padded to a
power-of-two bucket before encryption, then bound to its own id and collection
with the AEAD's associated data.

```mermaid
flowchart LR
    payload["JSON payload<br/>(@type, version, fields)"]
    env["Sealed envelope<br/>[ver][flags][type_len][type][payload]"]
    pad["Pad to power-of-two bucket"]
    enc["XChaCha20-Poly1305<br/>AAD = object_id ‖ collection_id"]
    out["nonce + ciphertext + padded_size"]

    payload --> env --> pad --> enc --> out

    classDef step fill:#4a148c12,stroke:#6a1b9a;
    class env,pad,enc step
```

A reader dispatches on the inner content type. If it does not recognise the
type, it leaves the object stored and sealed rather than rendering it as
something else. See [Object schemas](Object-Schemas) for the envelope layout and
the type table.

## Who runs each step

Each flow below is decided by core and carried out by the client. The client
moves bytes; core builds each request and judges each response.

```mermaid
flowchart LR
    ui["Client UI"] --> host["Host: transport,<br/>storage"]
    host -->|"request bytes"| srv["Server"]
    srv -->|"response bytes"| host
    host <-->|"what to send /<br/>is this acceptable"| core["sealbook-core<br/>keys, signatures,<br/>manifest and roster checks,<br/>payload rules"]

    classDef c fill:#0d47a115,stroke:#1565c0;
    class core c
```

## Writing, and proving the server did not cheat

Every write presents a **manifest**: a device-signed statement of what the whole
collection contains once this write lands. The server recomputes the manifest
from its own tables and rejects anything that does not match, so a stored
manifest is always a signed commitment to the server's real state. A reader
re-derives the digest from what it was served and compares, which is what catches
a withheld, rolled-back, or substituted object.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: GET manifest (bucket digests + next revision)
    Note over C: Seal object, build next manifest,<br/>sign it (ML-DSA-65 + Ed25519)
    C->>S: PUT object { ciphertext, revision, manifest }
    Note over S: revision == latest + 1 ?<br/>recompute digest from own rows,<br/>verify device signature
    alt matches and in sequence
        S-->>C: 200 { revision }
    else another device wrote first
        S-->>C: 409 conflict
    end
```

The manifest sequence number is monotonic per collection and a write must
present exactly the next one, which serialises concurrent writers: two devices
writing at once collide and one retries. Signatures are always dual,
ML-DSA-65 alongside Ed25519, so a vault stays verifiable even if one scheme is
broken.

## Syncing and rotating

A client pulls changes incrementally from the revision log. When its watermark
has aged out, the server answers with a full snapshot (`resync`) instead, and the
client replaces its local state rather than merging. Rotation replaces the
collection key and re-encrypts the whole vault, which is the one operation that
revokes access.

```mermaid
flowchart TD
    sync["GET /changes?after=rev"]
    sync -->|in the log| inc["Incremental page<br/>(follow has_more)"]
    sync -->|too old| resync["Snapshot walk<br/>(replace local state)"]

    rotate["POST /v2/.../rotate"]
    rotate --> newkey["New collection key + epoch"]
    newkey --> rewrap["Re-wrap for each<br/>remaining device + new phrase"]
    newkey --> reenc["Re-encrypt every object"]
    rotate --> reason["Triggered by: revoke devices,<br/>change the phrase, finish a recovery,<br/>migrate an account to v2"]

    classDef r fill:#e6511012,stroke:#ef6c00;
    class rotate,newkey r
```

Rotation is client work: only a device that holds the old key can re-encrypt the
objects, so the server never does it. See
[Devices and pairing](Devices-and-Pairing) for what revoking a device costs.

## Attachments take a separate path

Photos on notes and contacts, the files in Drive, and the transcripts and media
of imported chats are large and binary, so they sit outside the sealed-object set
entirely. Each attachment has its own key, stored inside the plaintext of the
object that owns it, and is sliced into independently sealed chunks. Attachments are never
committed to a manifest, never re-encrypted on rotation, and never pulled by the
eager change feed.

```mermaid
flowchart LR
    note["Owning payload (note, card,<br/>Drive file, chat part)<br/>holds attachment key + hash"]
    create["POST /attachments<br/>(reserve quota)"]
    upload["PUT chunk[i]<br/>4 MiB, sealed, AAD binds id+index+count"]
    commit["POST /commit"]
    download["GET chunks + verify hash"]

    note --> create --> upload --> commit
    commit --> download
    download -->|reorder or truncation| fail["Hash mismatch: refuse"]

    classDef a fill:#00695c12,stroke:#00897b;
    class create,upload,commit,download a
```

### How the server stores them

The database keeps each attachment's shape and quota. The chunks themselves are
files, one per chunk, under random names that say nothing about the account,
the attachment or the order of its chunks. A client never sends or sees a file
name.

Each file is sealed a second time, by the server, under a random key for that
attachment (XChaCha20-Poly1305, with the account, collection, attachment, chunk
index and file name bound in). That key is stored in the database, wrapped under
a storage master key kept in a separate file.

- Deleting an attachment deletes its key in the same transaction, so its files
  are unreadable at once. They are unlinked 48 hours later, or after two
  snapshot intervals if longer, so that a backup in progress stays complete.
- The blob directory or the database alone opens nothing.
- The layer is tied to ids and the master key only. A key rotation, revocation
  or recovery never rewrites a file or its wrapped key.

This layer protects deletion and metadata. Confidentiality of the contents rests
on the client's encryption alone, because the running server holds the master
key.

A Drive file is a small sealed object (name, folder, key and hash) that points at one
of these blobs, so the server sees the same thing as for a photo. Up to 4 GiB per
file is allowed, against 200 MiB for a note or card. An imported conversation
works the same way: each part of it is a small object naming a transcript blob
and the media blobs its messages refer to; see [Messages](Messages).

Because the server is content-blind it cannot know which attachments an object
still references, so orphan cleanup is driven entirely by the client
cross-referencing attachment ids against its decrypted objects.
