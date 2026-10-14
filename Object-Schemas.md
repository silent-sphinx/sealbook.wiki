# Object schemas

Every kind of thing a vault can hold, the label it travels under, and the keys
its payload carries. This is the reference a new client implementation needs;
for what the features do, see
[Contacts, calendars, notes and bookmarks](Contacts-Calendars-Notes-and-Bookmarks).

The authoritative copy of the constants on this page is
`crates/sealbook-protocol/src/lib.rs` in the server repository. There is no code
generation between that file and the clients, so each client mirrors it by hand
and pins the pairing with a test.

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

Written in full, id 5 is `00000000-0000-0000-0000-000000000005`.

**A new feature takes the next free number.** Never reuse one, even for an
object only a single client writes. The account settings object sat on id 3
before the default calendar existed, and the two writers then took turns
overwriting one object.

## Payload keys

Every payload carries `@type` and `version`. `version` is the payload schema
version, described in
[Protocol versions and upgrades](Protocol-Versions-and-Upgrades).

Keys not listed here may appear: a client preserves any key it does not own, so
a field written by a newer build survives an edit made by an older one.

### Note

| Key | Notes |
| --- | --- |
| `title`, `body` | Body is Markdown |
| `notebookId` | Absent means the default notebook |
| `parentId` | The note this one sits under; absent at the top level |
| `pinned` | Boolean |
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
2. Mirror both in each client, with a test pinning the pairing.
3. Give the payload an owned-key list, and write it through the merge helper
   (`merge_payload` in Rust, `mergePayload` in the web client) so unknown keys
   survive.
4. Add a dispatch arm in each client. A missing arm means the objects are stored
   but invisible.
5. Nothing is needed on the server: no table, no column, no route, no schema
   version bump.
