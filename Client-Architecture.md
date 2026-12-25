# Client architecture

How the clients share one implementation of the protocol, what is still written
per client, and how the shared parts are tested. Read this if you are changing a
client, writing a new one, or deciding how far to trust that the desktop app,
the Android app and the CLI treat your data identically.

For the wire formats themselves see [Object schemas](Object-Schemas); for the
cryptography and message flow see [Protocol overview](Protocol-Overview).

## One implementation of the decisions

Every decision that determines what is sent to the server, and what is accepted
back from it, lives in one Rust crate, `sealbook-core`. That covers signing in,
pairing, recovery, the manifest and roster checks, the change-feed walk,
rotation, attachment chunking, and how each kind of object is written and read.

The clients keep only what core deliberately does not do: network transport,
storage, and the user interface.

```mermaid
flowchart TD
    subgraph shared["Shared Rust"]
        crypto["sealbook-crypto<br/>keys, AEAD, HPKE, signatures"]
        proto["sealbook-protocol<br/>wire types, constants, envelope"]
        core["sealbook-core<br/>every client decision<br/>(no I/O, no clock)"]
    end

    crypto --> core
    proto --> core

    core -->|"plain Rust"| client["sealbook-client<br/>(reqwest)"]
    client --> vault["sealbook-vault<br/>(offline copy, outbox,<br/>transfers)"]
    core -->|"uniffi"| android["sealbook-android<br/>(native library)"]

    client --> cli["CLI"]
    vault --> desk["Desktop app"]
    android --> app["Android app"]

    proto --> server["sealbook-server"]
    crypto --> server

    classDef s fill:#0d47a115,stroke:#1565c0;
    classDef h fill:#2e7d3215,stroke:#2e7d32;
    class core s
    class cli,desk,app h
```

The desktop app is Rust, so it links core directly. Between it and the client
sits `sealbook-vault`, the engine for a host that keeps its own copy of the vault:
the sealed on-disk store, the offline queue and the sync loop, Drive transfers
and the Messages import. Its rules are still core's; the vault is the storage,
the scheduling and the file handling around them.

The password strength check sits behind core's `strength` feature, so a host
that never sets a password does not carry its dictionaries. The desktop app,
Android and the CLI all call that one check.

The server uses the same protocol and crypto crates, so the constants and the
manifest digest a client computes are the ones the server recomputes. It does
not use core: it never holds a key, so it has no client decisions to make.

The practical effect is that two clients disagreeing about a rule is no longer
something review has to catch. Where a rule lives in core, there is one copy.

## Core does no I/O

Core has no network, no clock and no storage. It is a set of pure functions: it
is handed bytes and a timestamp, and it returns bytes and a verdict. The one
exception is randomness, confined to the few functions that create keys and
nonces, which return what they drew so the host can persist it.

A multi-round flow is a loop the host drives. Core says what to send; the host
sends it and hands back whatever the server answered; core decides whether that
answer is acceptable and what comes next.

```mermaid
sequenceDiagram
    participant H as Host (desktop, Android, CLI)
    participant C as sealbook-core
    participant S as Server

    H->>C: login_start_request(username, password)
    C-->>H: Send { request, state }
    H->>S: request (host adds base URL and TLS)
    S-->>H: response
    H->>C: login_accept(state, response)
    alt acceptable
        C-->>H: Done { session, device keys }
    else refused
        C-->>H: typed refusal (revoked device, wrong collection, ...)
    end
    Note over H,C: The host never inspects the response itself.<br/>It cannot skip a check it does not know exists.
```

The same shape covers the change-feed walk. A page of the feed cannot be checked
alone, because the manifest commits to the whole collection. Core tells the host
when to follow the next page, when the collection moved mid-walk and the walk
must restart, and when the set is complete enough to verify. Only a page header
crosses the boundary per page; the host keeps the rows.

## What is shared and what is not

| Shared in core | Still per client |
| --- | --- |
| Sign-in, registration, recovery, pairing, password and username changes | HTTP transport and TLS pinning |
| Password strength | Storage: the desktop's sealed files, Android secure storage, CLI state file |
| Manifest and roster signing and verification | The user interface |
| Change-feed walk and the restart rule | Markdown rendering and the note-document tree |
| Rotation planning, and how a bulk write is split into batches | Which items to hand to search, which follows what each screen lists |
| Attachment chunking, hashing, sealing and orphan sweeps | Attaching a time of day and zone to the days a repeat rule lands on |
| Writing and reading every payload type, including which keys a client owns | Writing the Sealbook bookmark file, on Android |
| Import and export files: vCard, CSV, `.ics`, notes, tasks, bookmarks (Sealbook and browser HTML), the account export | Reading a chat export's files from a zip or folder, and writing a conversation's export (in `sealbook-vault`) |
| Chat exports: reading WhatsApp, Telegram, Instagram, SMS backup and CSV, merging a later export, cutting into parts | |
| Planning a bookmark import's folders into collections | |
| Repeat rules: which days a rule lands on | |
| Vault search: one index that ranks contacts, notes, tasks, bookmarks, events, Drive files and conversations | |
| The trash: what a delete hides, restoring, and the 30-day purge | |
| List ordering, contact search, refusal sentences and fallback names | |
| Tasks: due-date validation, ticking a repeating task, and what moving or deleting tasks and lists writes | |

The right-hand column is the honest limit of the sharing. Those pieces are kept
in step by tests rather than by being one piece of code, and the gaps are where
a mismatch is most likely to turn up. Markdown is the clearest case: the desktop and
Android renderers are separate programs that are checked against the same
sample documents in `fixtures/notes/`.

## Reading payloads leniently, writing them strictly

Core is the layer that decides what a note, a contact or a task looks like as
stored. Two rules apply to every kind of object.

**A write keeps what it does not own.** A save takes the previously stored
payload, replaces the keys this build owns, and carries every other key through
untouched. That includes keys nested inside lists, such as an extra field on one
phone number, an email, a work entry, a social account or a repeat rule. A field
a newer client added survives an edit on an older one.

**A write does not lower the version.** If the stored payload declares a later
minor version of the same major than the one the writing build stamps, the
stored one is kept, so a save cannot claim an older schema than the keys it is
carrying. See [Protocol versions and upgrades](Protocol-Versions-and-Upgrades).

Reading is lenient in the other direction. A payload from a newer major, or one
that is not JSON at all, comes back as something a person can find and delete,
rather than failing a whole list. A client never writes back a fallback it
displayed: an untitled note is listed as "Untitled" without "Untitled" being
stored as its title.

An absent optional value is omitted from the stored payload, never written as
`null`, so an older reader sees the shape it expects.

## The schema bundles

Three JSON Schema files in `crates/sealbook-protocol/schema/` describe what
crosses each boundary, for a client that cannot link the Rust:
`wire.json` (request and response bodies), `payloads.json` (sealed plaintext)
and `files.json` (export files). They are generated, never hand-edited, and each
generator has a test that fails when the checked-in copy is stale.

```mermaid
flowchart LR
    src["Rust types and<br/>owned-key lists"] -->|"REGENERATE_SCHEMA=1"| bundles["wire.json<br/>payloads.json<br/>files.json"]
    bundles -->|"validate every"| fx["Fixture bodies,<br/>written payloads,<br/>export files"]
```

The bundles describe what writers produce; readers stay lenient (see
[Object schemas](Object-Schemas#rules-every-payload-follows)).

## Proving the clients agree: the conformance corpus

Shared code covers the clients that call it. The corpus covers the rest, and it
is also what would let a new client prove itself.

The fixtures live in `crates/sealbook-protocol/fixtures/`. A fixture is a
document every client must agree on, and each one is run by the Rust tests and
the Android tests against the same bytes. The desktop app and the
CLI call core directly, so the Rust run covers them.

```mermaid
flowchart LR
    manifest["corpus.json<br/>which tables, which operation,<br/>which fields are inputs"]
    tables["payloads/*.json<br/>case tables: input and<br/>expected output"]
    scen["Scenario fixtures<br/>auth, pairing, rosters,<br/>manifests, changes,<br/>rotation, attachments"]

    manifest --> tables

    tables --> rust["Rust runner<br/>sealbook-core tests"]
    tables --> kt["Android runner<br/>CorpusTest.kt"]
    scen --> rust
    scen --> kt

    rust --> same{"Same output,<br/>byte for byte?"}
    kt --> same
    same -->|no| fail["Build fails"]
    same -->|yes| ok["Merge"]

    classDef f fill:#4a148c12,stroke:#6a1b9a;
    class manifest,tables,scen f
```

There are two kinds of fixture.

**Case tables** cover the payload types: tasks, bookmarks, notes, calendars,
contacts, settings, chats, Drive and the trash, and the offline queue and merge rules in
`offline/offline.json`. Each table pairs an input (a draft to write, or a stored
payload to read) with the expected output. A manifest, `corpus.json`, names every
table, the operation it exercises, and which fields are the inputs. Each client
has one generic runner that reads the manifest, so a new table with a manifest
entry is picked up by every runner without a new test being written for each.

**Scenario fixtures** cover the flows that involve keys and signatures: one
signed-in account, a roster chain with a revoked device, a signed manifest
served whole and in buckets, a paged change walk, a rotation plan, a pairing
handshake, and an attachment. These are generated from fixed seeds. Because the
signatures and wraps carry fresh randomness, the checks compare decisions,
paths and refusals rather than raw request bytes.

A few fixtures are not generated: the output of a released client that can no
longer be rebuilt, such as the v1.0.0 account export. They pin that every object
a released client could have written is still read and written back unchanged.

The corpus deliberately includes the forward-compatibility cases, where
independent implementations drift first: unknown keys at every level, a newer
minor, a newer major.

Not everything is table-driven yet. Refusals, settings toggles, recurrence, the
account export and the scenario fixtures are still hand-written tests in each
client.

## Reproducible builds

Every client is built from core rather than linking it at run time, so each one
records exactly which commit it was built from. The desktop app keeps the commit
in `.sealbook-ref`, and its release builds check out exactly that commit.

```mermaid
flowchart LR
    core["sealbook<br/>(core, protocol, crypto)"]
    app["sealbook-android<br/>sealbook.pin"]
    desk["sealbook-desktop<br/>.sealbook-ref"]

    core -->|"Rust crates"| desk
    core -->|"native library +<br/>generated Kotlin"| app

    app -.->|"build fails if checkout<br/>differs from pin"| core
```

The Android app commits its compiled native libraries and the generated Kotlin,
so its pin is the only record of what produced them. A verification script
rebuilds them from the pinned commit and fails on any difference. When changing
the shared code, commit it first and move the pins afterwards, in dependency
order: core first, then the desktop app and Android.

## Adding a field or a kind of thing

A change to what is stored starts in core, with a fixture, and the clients
follow.

```mermaid
flowchart TD
    a["Add the key to the type's owned-key list in core,<br/>and to its record and draft types"]
    b["Add a case to the type's fixture:<br/>a write, a read, and a stored payload<br/>that already has the key"]
    c["Regenerate payloads.json, run the Rust tests,<br/>regenerate the uniffi bindings"]
    d["Desktop, Android and CLI compile against the new type"]
    e["Each client's runner passes the same fixture"]
    f["UI work, per client"]

    a --> b --> c --> d --> e --> f

    classDef core fill:#0d47a115,stroke:#1565c0;
    class a,b,c core
```

A new kind of thing also needs a content type and, if it has a default
container, the next free reserved id, both in `sealbook-protocol`. The server
needs nothing: no table, no route, no schema change. The steps are spelled out
in [Object schemas](Object-Schemas#adding-a-kind-of-thing).

## What a new client has to do

A new client in Rust links core directly, as the desktop app and the CLI do, and
can take `sealbook-vault` for storage and sync. One in another language gets
bindings the same way Android does (uniffi), and then
only has to supply transport, storage and a UI. It is finished when it passes
every fixture in the corpus, which is the contract: there is no separate
specification to read, and the fixtures are the definition of correct.
