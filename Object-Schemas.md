# Object schemas

Every kind of thing a vault can hold, the label it travels under, and the keys
its payload carries. This is the reference a new client implementation needs;
for what the features do, see
[Contacts, calendars, notes and bookmarks](Contacts-Calendars-Notes-and-Bookmarks).

The authoritative copy of the constants on this page is
`crates/sealbook-protocol/src/lib.rs` in the server repository. The payload
keys, and the rules for writing and reading each payload, live in
`crates/sealbook-core`, which every client calls rather than reimplements; see
[Client architecture](Client-Architecture). Some clients still mirror the
constants by hand for their own convenience, and a test pins each mirror to the
Rust value.

## How an object is typed

The server stores every object under one content type,
`application/vnd.sealbook.sealed`, and refuses any other. It therefore cannot
tell a contact from a note, or learn what kind of thing was deleted.

The real type travels inside the encryption, in the sealed envelope:

```
[version u8][flags u8][type_len u16 big endian][content type][payload]
```

A client dispatches on that inner content type. A payload also names itself with
an `@type` key, which is what lets a reader recognise an object whose envelope
predates a content type it knows.

**A client that meets a type it does not know must skip the object**, leaving it
stored and sealed. It must not fall through to a default type: an object
rendered as the wrong kind of thing is an object a user can edit or delete,
which destroys data a newer client wrote.

## Content types

| Kind | Content type | `@type` |
| --- | --- | --- |
| Contact | `application/jscontact+json` | `Card` |
| Address book | `application/sealbook.addressbook+json` | `AddressBook` |
| Calendar event | `application/sealbook.calendar-event+json` | `CalendarEvent` |
| Calendar | `application/sealbook.calendar+json` | `Calendar` |
| Note | `application/sealbook.note+json` | `Note` |
| Notebook | `application/sealbook.notebook+json` | `Notebook` |
| Bookmark | `application/sealbook.bookmark+json` | `Bookmark` |
| Bookmark collection | `application/sealbook.bookmark-collection+json` | `BookmarkCollection` |
| Task | `application/sealbook.task+json` | `Task` |
| Task list | `application/sealbook.task-list+json` | `TaskList` |
| Account settings | `application/sealbook.settings+json` | `AccountSettings` |

## Reserved object ids

A container every client has to agree on sits at a fixed id, so two devices
creating it independently create one object rather than two.

| Id | Object |
| --- | --- |
| `…-000000000001` | Default address book |
| `…-000000000002` | Default notebook |
| `…-000000000003` | Default calendar |
| `…-000000000004` | Account settings |
| `…-000000000005` | Default bookmark collection |
| `…-000000000006` | Default task list |

Written in full, id 6 is `00000000-0000-0000-0000-000000000006`.

**A new feature takes the next free number.** Never reuse one, even for an
object only a single client writes. The account settings object sat on id 3
before the default calendar existed, and the two writers then took turns
overwriting one object.

## Payload keys

Every payload carries `@type` and `version`. `version` is the payload schema
version, described in
[Protocol versions and upgrades](Protocol-Versions-and-Upgrades).

Keys not listed here may appear: a client preserves any key it does not own, so
a field written by a newer build survives an edit made by an older one. This
holds inside lists too: an unknown key on a contact's email, phone, work entry,
date or social account, or on a repeat rule, is carried through a save.

An absent optional value is omitted, never written as `null`.

### Note

| Key | Notes |
| --- | --- |
| `title`, `body` | Body is Markdown |
| `notebookId` | Absent means the default notebook |
| `parentId` | The note this one sits under; absent at the top level |
| `pinned` | Boolean |
| `attachments` | References to photos: id, filename and the key that opens them. The bytes are stored outside the sealed-object set |
| `createdAt`, `updatedAt` | RFC 3339; client-generated, as the server keeps no user timestamps |

### Notebook, address book, calendar

| Key | Notes |
| --- | --- |
| `name` | Falls back to "Untitled" |
| `color` | Calendars only |
| `archived`, `favorite` | Calendars only |

### Bookmark

| Key | Notes |
| --- | --- |
| `url` | Normalised to carry a scheme; never fetched by any client |
| `title` | Falls back to the address |
| `notes` | The user's own note, not the page's text; omitted when empty |
| `tags` | Array of strings; omitted when empty |
| `collectionId` | Absent means the default collection |
| `createdAt`, `updatedAt` | As a note's |

### Bookmark collection

| Key | Notes |
| --- | --- |
| `name` | Falls back to "Untitled" |
| `parentId` | The collection this one sits inside; absent at the top level |

Collections nest, so a client must resolve `parentId` defensively. A pointer
that is missing, names the collection itself, or sits on a cycle is read as
absent. Two devices editing offline can each make the other's collection the
parent, and nothing validates the pointers at write time.

### Task

| Key | Notes |
| --- | --- |
| `title`, `notes` | A task with no stored title is listed as "Untitled task"; the fallback is never written back |
| `done`, `completedAt` | Omitted on an open task; `completedAt` only on a done one |
| `dueDate` | `YYYY-MM-DD` for a task due on a day, which must be a real day, or a date and time. A value naming no real moment is dropped |
| `priority` | Integer, 0 for none to 3 for high, so a value from a newer build still sorts |
| `tags` | Array of strings; omitted when empty |
| `taskListId` | Absent means the default task list |
| `parentId` | The task this one sits under; absent at the top level |
| `recurrence`, `recurrenceAnchor` | The same rule object a calendar event uses. The anchor is fixed when the task is created and is not moved when the task rolls forward |
| `completions` | Completion times of a repeating task, newest first, at most 50 |
| `createdAt`, `updatedAt` | As a note's |

A repeating task is one object that rolls forward in place. A repeat rule with a
frequency this build does not know is kept exactly as stored and written back on
the next save.

### Task list

| Key | Notes |
| --- | --- |
| `name` | Falls back to "Untitled" |
| `parentId` | The list this one sits inside; absent at the top level. Resolve it defensively, as for bookmark collections |
| `color` | Optional |

### Account settings

| Key | Notes |
| --- | --- |
| `features` | One boolean per feature; a missing flag means enabled |
| `contactMode` | `basic` or `detailed` |
| `accent` | Accent colour key |

`features` is a single key, so the usual preservation rule does not reach inside
it. A client must carry through flags for features it does not know, or it will
turn a newer client's disabled feature back on the next time it saves.

## Adding a kind of thing

1. Add the content type and, if it has a default container, the next reserved
   id, to `crates/sealbook-protocol/src/lib.rs`, with a test pinning the id.
2. In `sealbook-core`, give the payload an owned-key list, a record type and a
   draft type, and write it through `write_payload` so unknown keys survive and
   a stored later minor version is kept.
3. Add a case table under `crates/sealbook-protocol/fixtures/payloads/` and an
   entry for it in `corpus.json`. Every client's runner picks it up.
4. Add a dispatch arm in each client. A missing arm means the objects are stored
   but invisible.
5. Nothing is needed on the server: no table, no column, no route, no schema
   version bump.

[Client architecture](Client-Architecture#adding-a-field-or-a-kind-of-thing)
shows the same sequence as a diagram.
