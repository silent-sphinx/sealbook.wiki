# Offline editing

The web client and the Android app keep working when the server cannot be
reached. Changes you make are kept on the device and sent once the connection is
back. If another device changed the same item in the meantime, both changes are
kept: merged when they touch different things, and as a separate copy when they
do not.

The CLI and the Firefox extension need a connection for everything.

## What works offline

| Works offline | Needs a connection |
| --- | --- |
| Creating, editing and deleting contacts, events, notes, bookmarks, tasks and their containers | Adding photos to a note or a contact (web), and deleting them |
| Account preferences: which features are on, the accent, the contact mode | Pairing, approving or removing a device |
| Reading everything this device last saw | Changing your password or account name, new recovery words |
| | Importing, exporting, and deleting the account |

Opening the vault offline needs one earlier visit online on this device, which
leaves a copy behind. The default address book, calendar, notebook, collection
and task list are only created online, so an account set up elsewhere does not
get a second one.

## When changes are sent

Both clients send queued changes:

- straight away, when the server can be reached;
- when the device comes back online;
- every minute while anything is waiting;
- when you unlock.

The web client shows "N changes waiting to sync" under the header, and Android
shows it under the screen title. Opening the vault while the server cannot be
reached opens this device's copy instead of failing.

An Android app opened offline signs in again by itself once the network
returns. To do that it keeps your password in memory, and only until that
sign-in succeeds or you lock.

## When another device changed the same item

Each queued change remembers the version it was made from, so the client can
tell what you changed from what the other device changed.

| What happened | Result |
| --- | --- |
| You changed one field, the other device changed another | Both kept |
| Both changed a note's body (or the notes on a task, bookmark, event or contact) on different lines | Merged line by line. A table is one unit, so an edit to the same table on both sides counts as overlapping |
| Both changed the same field | The other device's version stays. Yours is saved as a new item titled "*title* (conflict, *date*)", without its attachments, and you are told |
| Both changed the same field of an address book, calendar, notebook, collection, task list or your preferences | Your change wins, and you are told. These are never copied |
| You edited an item that was deleted elsewhere | Your edit brings it back, and you are told |
| You deleted an item that was edited elsewhere | The edit is kept and your delete is dropped, and you are told |
| Both deleted it | Nothing to do |

The "last edited" time takes the later of the two, so it never moves backwards.

## Changes that could not be sent

A change the server refuses outright, such as one larger than it accepts, is
not retried. It is listed under "couldn't sync", where you can try it again or
discard it; the web client can also export it as an account export file.

Signing out with changes still waiting warns you first: they exist only on this
device, and signing out deletes them.

## Where the waiting changes are kept

Changes wait on the device as they were typed, encrypted at rest, and are only
sealed with the vault key when they are sent.

- **Web:** in the browser's IndexedDB, encrypted under a key derived from your
  password, as the device's own keys are. A password change on this device
  re-encrypts them. If the password is changed on another device while this one
  holds waiting changes, they are kept but cannot be opened with the new
  password yet.
- **Android:** in two files encrypted under a key in the Android keystore, as
  the device's own keys are, so a password change does not affect them.

## How a change is sent

This part is for anyone working on a client.

```mermaid
sequenceDiagram
    participant Q as Queue (device)
    participant C as Core
    participant S as Server
    Q->>C: flush_plan(queue, vault copy, date)
    C-->>Q: writes (merged, or copy + original), drops, notices
    Q->>S: GET manifest/buckets for the batch's ids
    S-->>Q: signed bucket entries
    Q->>C: write_guard(batch, entries, attempt)
    alt an object moved since the copy
        C-->>Q: moved
        Q->>S: GET changes after the copy's revision
        Note over Q: fold into the copy, plan again
    else nothing moved
        Q->>S: PUT objects, signed at manifest_seq + 1
        S-->>Q: written, or 409 if anything was written between
        Note over Q: record in the copy, settle the queue entry
    end
```

The check and the write are one step: the write is signed at the next manifest
sequence, so anything another device wrote in between makes it a 409, and the
round starts again. Every rule above lives in `sealbook-core` (`offline.rs`,
`merge.rs`, `flush.rs`); the clients store the queue and move the bytes. The
cases are in `fixtures/offline/offline.json`, which every client runs through
the [conformance corpus](Client-Architecture#proving-the-clients-agree-the-conformance-corpus).
