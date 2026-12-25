# Object schemas

What a vault object holds, and the files a client writes for a person to keep.
This page is the map; the definitions are three JSON Schema bundles in the
server repository, generated from the Rust and checked in:

| Bundle | `$id` | Describes | Generated from |
| --- | --- | --- | --- |
| `crates/sealbook-protocol/schema/wire.json` | `urn:sealbook:schema:wire` | Every request and response body of `sealbook-v2` | The wire structs, through `schemars` |
| `crates/sealbook-protocol/schema/payloads.json` | `urn:sealbook:schema:payloads` | The plaintext of each content type | The owned-key lists in `sealbook-core` |
| `crates/sealbook-protocol/schema/files.json` | `urn:sealbook:schema:files` | The account, notes, tasks and bookmarks export files | `sealbook-core` |

Where this page and a bundle disagree, the bundle is right. For the requests
themselves see [Protocol flows](Protocol-Flows).

```mermaid
flowchart LR
    subgraph rust["sealbook (Rust)"]
        wt["Wire structs<br/>sealbook-protocol"]
        keys["*_KEYS lists + writers<br/>sealbook-core"]
        files["Export writers<br/>sealbook-core"]
    end
    wt -->|schemars| wire["wire.json"]
    keys -->|schema.rs| pay["payloads.json"]
    files --> fj["files.json"]

    wire -.->|validates| fx1["Wire fixtures"]
    pay -.->|validates| fx2["Every written<br/>fixture payload"]

    classDef g fill:#0d47a115,stroke:#1565c0;
    class wire,pay,fj g
```

Each bundle has a test that fails when the checked-in copy is stale
(`REGENERATE_SCHEMA=1 cargo test -p sealbook-protocol -p sealbook-core --
--ignored schema` rewrites them).

## The sealed envelope

The server stores every object under one content type,
`application/vnd.sealbook.sealed`, and refuses any other. The real type travels
inside the encryption:

```mermaid
flowchart LR
    subgraph plain["Plaintext, before padding"]
        direction LR
        v["version<br/>u8 = 1"] --- f["flags<br/>u8"] --- tl["type_len<br/>u16 BE"] --- ct["content type<br/>UTF-8"] --- p["payload<br/>JSON"]
    end
    plain --> pad["u32 BE length prefix,<br/>pad to 256 B ... 32 KiB buckets,<br/>then powers of two up to 8 MiB"]
    pad --> aead["XChaCha20-Poly1305<br/>AAD binds object id + collection"]
```

A reader dispatches on the inner content type. **A type it does not know is
skipped, left stored and sealed**, never rendered as a default type: an object
shown as the wrong kind is one a user can edit or delete. An envelope version
above 1 is refused per object.

## Content types and containers

```mermaid
flowchart TD
    settings["AccountSettings<br/>id …0004"]
    label["DeviceLabel<br/>one per device"]

    ab["AddressBook<br/>default …0001"] --> card["Card"]
    nb["Notebook<br/>default …0002"] --> note["Note"]
    cal["Calendar<br/>default …0003"] --> ev["CalendarEvent"]
    bc["BookmarkCollection<br/>default …0005"] --> bm["Bookmark"]
    tl["TaskList<br/>default …0006"] --> task["Task"]
    df["DriveFolder<br/>root …0007"] --> file["DriveFile"]
    cc["ChatCollection<br/>default …0008"] --> conv["ChatConversation"]
    conv --> part["ChatPart"]

    nb -->|parentId| nb
    note -->|parentId| note
    bc -->|parentId| bc
    tl -->|parentId| tl
    task -->|parentId| task
    df -->|parentId| df
    cc -->|parentId| cc
    file -.->|"file, preview"| att
    part -.->|"transcript, media"| att

    note -.->|attachments| att["Attachment refs"]
    card -.->|"sealbook:attachments"| att
    ev -.->|recurrence| rr["Recurrence"]
    task -.->|recurrence| rr
    card -.->|"sealbook:profile"| prof["SealbookProfile"]
```

| `@type` | Content type | Container key |
| --- | --- | --- |
| `Card` | `application/jscontact+json` | `sealbook:addressBookId` |
| `AddressBook` | `application/sealbook.addressbook+json` | |
| `CalendarEvent` | `application/sealbook.calendar-event+json` | `calendarId` |
| `Calendar` | `application/sealbook.calendar+json` | |
| `Note` | `application/sealbook.note+json` | `notebookId` |
| `Notebook` | `application/sealbook.notebook+json` | |
| `Bookmark` | `application/sealbook.bookmark+json` | `collectionId` |
| `BookmarkCollection` | `application/sealbook.bookmark-collection+json` | |
| `Task` | `application/sealbook.task+json` | `taskListId` |
| `TaskList` | `application/sealbook.task-list+json` | |
| `DriveFile` | `application/sealbook.drive-file+json` | `folderId` |
| `DriveFolder` | `application/sealbook.drive-folder+json` | |
| `ChatConversation` | `application/sealbook.chat+json` | `collectionId` |
| `ChatPart` | `application/sealbook.chat-part+json` | `conversationId` |
| `ChatCollection` | `application/sealbook.chat-collection+json` | |
| `AccountSettings` | `application/sealbook.settings+json` | |
| `DeviceLabel` | `application/sealbook.device+json` | |

**Reserved ids.** A default container sits at a fixed id
(`00000000-0000-0000-0000-00000000000N`) so two devices creating it create one
object. A new kind takes the next free number and never reuses one: account
settings once sat on id 3, and two writers took turns overwriting it.

**Container keys** are always written. A reader resolves a missing or blank one
to the default container, and carries a value that is not a UUID as stored.

**Parent pointers** are never validated at write time; two offline edits can
make a cycle. Every reader resolves `parentId` defensively: missing, self, or on
a cycle reads as top level.

## Rules every payload follows

These are the bundle's `x-sealbook-rules`, and what `write_payload` enforces.

```mermaid
flowchart TD
    draft["Draft from the host"] --> filt["Keep only the type's owned keys"]
    stored["Stored payload"] --> check{"Stored major<br/>readable?"}
    check -->|no| refuse["Refuse the write<br/>(PayloadSchema)"]
    check -->|yes| keep["Carry every key<br/>this type does not own"]
    filt --> merge["Merge"]
    keep --> merge
    merge --> ver{"Stored minor<br/>later than ours?"}
    ver -->|yes| sv["Keep stored version"]
    ver -->|no| ov["Write 1.1"]
    sv --> out["Absent optionals omitted,<br/>never null"]
    ov --> out
```

- The rules table below is the bundle's `x-sealbook-rules`, generated rather
  than copied.
- A payload declaring `1.0` or no version is read as `1.1`: an event with no
  calendar is in the default one, and a Card's legacy keys are read under their
  canonical ones. A write stores `1.1`.
- Readers are lenient: a field of the wrong type reads as absent, and a payload
  that is not an object still lists under a fallback title. A fallback shown is
  never written back.
- Unknown keys survive an edit at every level: inside a card's maps, a photo
  entry, a repeat rule and its `nthWeekday`, a profile section, and the settings
  `features` object.
- JSContact map keys (`e1`, `e2`, …) are read in natural order, so `e2`
  precedes `e10`.
- `format` is annotation only: core writes the timestamps and ids it is given.

## Payloads

Required keys are marked `*`; all are always written by core. Timestamps are
RFC 3339 and client-generated, since the server keeps none. An object written
before payload 1.1 may lack `createdAt` and `updatedAt`: a reader treats absent as
unknown, a date sort puts unknown last, and nothing invents a time.

| Group | Keys | Rule |
| --- | --- | --- |
| Header | `@type`, `version` | Required on every payload. A Card's `version` is RFC 9553's, always `1.0`; its schema version is `sealbook:version` |
| Metadata | `createdAt`, `updatedAt` | Written by every write from 1.1; may be absent on older objects |
| Trash | `trashedAt` | Optional; owned only by core's `trash` module |
| Container link | per type (see above) | Required on every item |
| Flags | `archived`, `hideFromAll`, `pinned`, `done`, `favorite` | Written only when true; absent is false |
| Nesting | `parentId` | Optional; missing, self or a cycle reads as top level |

### Note

| Key | |
| --- | --- |
| `title`\*, `body`\* | Body is Markdown, whitespace as typed |
| `notebookId`\* | |
| `parentId` | The note this one sits under |
| `pinned` | Owned only by a write that manages pinning; any other write carries it |
| `attachments` | Array of [Attachment](#attachment) |
| `createdAt`\*, `updatedAt`\* | |

### Card (JSContact)

| Key | |
| --- | --- |
| `name`\*, `created`\*, `updated`\* | |
| `sealbook:version`\* | The Sealbook schema version. `version` stays `1.0`, the JSContact version |
| `emails`, `phones`, `addresses`, `organizations`, `titles`, `anniversaries`, `onlineServices`, `nickNames`, `notes`, `media`, `speakToAs` | JSContact maps keyed `e1`, `e2`, … |
| `sealbook:addressBookId`\* | |
| `sealbook:archived` | Written only when true |
| `sealbook:trashedAt` | RFC 3339 time it went into the trash; see below |
| `sealbook:attachments` | Array of [Attachment](#attachment) |
| `sealbook:profile` | [SealbookProfile](#sealbookprofile) |

Read from older cards and cleared on the next write, never written:
`fullName`, `displayName`, `nicknames`, `pronouns`, `photo`, `photos`,
`avatar`, `createdAt`, `updatedAt`.

### SealbookProfile

`@type: SealbookProfile`, its own `version`, then sections, each at most 64
entries: `career`, `colleagues`, `family`, `friends`, `relationships`, `pets`,
`food` (`polarity`: `like` or `dislike`), `timeline`, `custom`, `interests`,
`music`, and the string `howWeMet`. People entries may link a card through
`contactId`. A section a later build adds rides through under its own key.

### CalendarEvent

| Key | |
| --- | --- |
| `title`\*, `start`\* | `start` is `YYYY-MM-DD` for all day, or a date and time with `T` |
| `calendarId`\*, `createdAt`\*, `updatedAt`\* | An upgraded event with no calendar goes in the default one |
| `end`, `timezone` | `timezone` is an IANA name |
| `location`, `notes`, `participants` | |
| `recurrence` | [Recurrence](#recurrence) |
| `alerts` | Reminders, at most 10: `[{ "minutesBefore": 15 }]` |

`minutesBefore` counts back from a timed start, or from local midnight on an
all-day event's first day, so `-540` is 09:00 on the day. It runs from `-1439`
to `40320` (four weeks). Every client edits reminders. Android and the desktop
app post them, each from a schedule kept on the device; the desktop keeps the
coming week's in memory, so they still fire while the vault is locked. **An entry this build cannot read is
written back exactly as stored.**

### Task

| Key | |
| --- | --- |
| `title`\*, `taskListId`\*, `createdAt`\*, `updatedAt`\* | |
| `notes`, `tags` | `tags` at most 32 |
| `done`, `completedAt` | `done` written only when true |
| `dueDate` | `YYYY-MM-DD`, or with `T` and a time for a moment; must name a real day |
| `priority` | 1 low, 2 medium, 3 high; absent is none. A larger value is kept and sorts above |
| `parentId` | The task this one sits under |
| `recurrence`, `recurrenceAnchor` | The anchor is fixed at creation and does not move as the task rolls |
| `completions` | Completion times of a repeating task, newest first, at most 50 |

### Bookmark

`url`\*, `title`\*, `collectionId`\*, `createdAt`\*, `updatedAt`\*, `notes`,
`tags` (at most 32). `url` is never fetched by any client.

### DriveFile

`name`\*, `folderId`\*, `file`\*, `createdAt`\*, `updatedAt`\*, `preview` and
`modifiedAt`. `file` is an
[Attachment](#attachment) record for the content; `preview` is a second one for a
small JPEG shown in grid views (about 320 px, no EXIF), kept as a blob of its own so
the object stays small. `modifiedAt` is when the content last changed on the device it
came from, where `updatedAt` also moves with a rename; it is absent when that was not
known. It belongs to the content as `preview` does: a rename keeps it, and new content
without a date removes it. Two files in one folder may share a name, because two devices
can upload offline. A `folderId` that is missing or points at a purged folder reads as
the top of the drive. The root folder, id `…0007`, is never shown, renamed, moved or
trashed.

### ChatConversation

One imported conversation; see [Messages](Messages). Its messages are not in the
payload but in the transcripts its parts name.

| Key | |
| --- | --- |
| `title`\*, `createdAt`\*, `updatedAt`\* | |
| `source`\* | `{ format, key, importedAt[] }`. `format` is `whatsapp`, `telegram`, `instagram`, `sms-backup` or `csv`; `key` is the thread's identity in that app, which is how a later import of the same thread finds it |
| `participants`\* | Array of `{ id, name, alias, addresses, contactId, isSelf, sameAs }`. `id` is unique within the conversation and is what a message's `from` names; `name` is as the export gave it, `alias` what you call them; `contactId` links a Card. `sameAs` is `<conversationId>/<participantId>`, who this person is in a merged thread; absent means someone else. Unknown keys in an entry ride through |
| `collectionId` | The ChatCollection it is filed in. Missing reads as the default, `…0008` |
| `mergedInto` | Id of the conversation this one is merged into, set on the one being merged in and never on the one kept, so two devices merging into one thread cannot collide. See [Merged threads](#merged-threads) |
| `platform` | The app it came from, when you said: a known key (`whatsapp`, `signal`, `telegram`, `sms`, `imessage`, `messenger`, `instagram`, `discord`, `slack`, `email`) or a name you typed, at most 40 characters |
| `timeZone` | IANA zone that message times without an offset are in |
| `messageCount`, `mediaCount`, `firstAt`, `lastAt` | Summaries, so a list needs no transcript |
| `lastPreview` | At most 120 characters of the last message |
| `color` | |

#### Merged threads

A merged thread is computed on read; no part or transcript changes. Readers use
core's `chat_thread` functions:

- `mergedInto` is followed transitively. A loop or a missing target reads as
  unmerged.
- Title, colour, collection, platform and `timeZone` come from the kept
  conversation. Counts are summed, and `firstAt`, `lastAt` and `lastPreview` come
  from all of them.
- `seq`, `replyTo` and `replaces` are unique only within one conversation, so each
  is read as `source << 40 | seq`, where the kept conversation is source 0 and the
  rest follow in id order.
- A host must convert every `at` to an instant, using that conversation's own
  `timeZone`, before comparing messages from two sources.
- Messages are hidden as repeats only between sources from the same app, matched
  on minute, person, kind and text, one for one.

### ChatPart

`conversationId`\*, `index`\*, `transcript`\*, `createdAt`\*, `updatedAt`\*,
`firstAt`, `lastAt`, `messageCount` and `media`. A part is written once and never
edited. It closes at 5,000 messages, 4 MiB of transcript or 400 media files,
whichever comes first, which keeps the payload under the 256 KiB padding bucket.

`transcript` is an [Attachment](#attachment) record for the messages. `media` is an
array of `{ file, preview }`, each an Attachment record, for the files the
messages refer to; `preview` is a small JPEG of a picture. Parts are read in
order of their first message. A later import of older history can make parts
whose times overlap, and those are read together.

The transcript blob's plaintext is JSON: `{ "v": 1, "messages": [...] }`. Each
message has `seq` (unique in the conversation, increasing), `at` (RFC 3339, or
a local time in the conversation's `timeZone` when the export gave no offset),
`from` (a participant id; absent on a system message), `kind` (`text`, `media`,
`system`, `call` or `deleted`; a kind a later build adds reads as `text`), `text`,
`media` (attachment ids from the same part), `replyTo`, `edited` and `replaces`.
`replaces` names the `seq` of an archived message this one is a fuller or later
version of, since a part cannot be changed. A reader refuses a transcript whose
`v` is not one it reads, rather than showing half of it.

### Containers

Every container carries `name`\*, `createdAt`\* and `updatedAt`\*, and may carry
`color` (an accent key or CSS) and `trashedAt`. All but `DriveFolder` may carry
`archived`, and all but `DriveFolder` and `ChatCollection` may carry
`hideFromAll`, each written only when true. Beyond that:

| Type | Also |
| --- | --- |
| `AddressBook` | |
| `Calendar` | `favorite` (only when true) |
| `Notebook`, `BookmarkCollection`, `TaskList`, `DriveFolder` | `parentId` |
| `ChatCollection` | `parentId`. Archiving a collection hides what is in it; a single conversation is not archived |

### AccountSettings

| Key | |
| --- | --- |
| `features`\* | One boolean per feature: `contacts`, `calendar`, `notes`, `bookmarks`, `tasks`, `drive`, `chats`. At least one on. A flag from a later build rides through |
| `contactMode`\* | `basic` or `detailed` |
| `accent`\* | `blue`, `cyan`, `green`, `amber`, `rose`, `purple` |
| `displayName` | What the apps call the person when greeting them, 1 to 64 characters. Absent until they choose one |

### DeviceLabel

`@type: DeviceLabel`, `deviceId`\* (the roster device it describes), `name`\* (1 to
40 characters), `kind` (`android`, `cli` or `desktop`; a kind a retired client wrote still
reads as that client, and a later kind reads as unknown) and `platform` (coarse:
the OS, or the phone model, never a version or a hostname, at most 60
characters). The desktop app writes `desktop` with its OS, such as `macOS`, and
is listed as "Desktop app · macOS". The roster holds only keys, so
the label is what makes a device list readable. It is sealed like any object and
the server cannot read it.

### Recurrence

| Key | |
| --- | --- |
| `frequency`\* | `daily`, `weekly`, `monthly`, `yearly` |
| `interval` | 2 or more; absent is every period |
| `weekdays` | 0 to 6 |
| `dayOfMonth` | 1 to 31 |
| `nthWeekday` | Object |
| `count`, `until` | |

A writer stores only the parts a reader keeps, so an out-of-range weekday or day
is dropped on write. **A rule with a frequency this build cannot read is written
back exactly as stored.**

### Attachment

`id`, `filename`, `mimeType`, `byteSize`, `chunkSize`, `chunkCount`, `adk`
(attachment data key, base64url) and `contentHash` (base64url) are required;
`width`, `height`, `displayWidth` and `thumbnail` (a data URI) are optional. The
bytes live outside the sealed-object set; see
[Protocol flows](Protocol-Flows#attachments). Any object may carry one: readers
find attachment records by their shape (`id`, `adk` and `chunkCount`) wherever
they sit, so the orphan sweep keeps the files of a kind it does not know.

## Export files

```mermaid
flowchart TD
    ae["AccountExport<br/>@type SealbookAccountExport, version 1.1"]
    ae --> acc["account: server, username,<br/>accountId, collectionId, deviceId"]
    ae --> objs["objects[] sorted by contentType, id"]
    ae --> un["unreadable (only when > 0)"]
    objs --> eo{"plaintext parses<br/>as non-null JSON?"}
    eo -->|yes| pl["{ id, contentType, payload }"]
    eo -->|no| tx["{ id, contentType, text }"]

    ne["NotesExport<br/>@type SealbookNotesExport, version 1.1"] --> nn["notebooks[] { id, name }"]
    ne --> nt["notes[] { title, body, notebook,<br/>notebookId, pinned, createdAt, updatedAt }"]

    te["TasksExport<br/>@type SealbookTasksExport, version 1.1"] --> tls["lists[] { id, name, color, parentId }"]
    te --> tks["tasks[] stored Task keys +<br/>id, listName, parentId in this file"]

    be["BookmarksExport<br/>@type SealbookBookmarksExport, version 1.1"] --> bms["bookmarks[] { url, title, notes, tags,<br/>collectionId, collectionName,<br/>createdAt, updatedAt }"]
    be --> bcs["collections[] { id, name, parentId, color }"]
```

- **Account export** is the restore format. Keys are sorted, so an unchanged
  vault exports to the same bytes from any client. A reader refuses another
  major and accepts a later minor. An object whose id is not a UUID is left out
  and counted in `unreadable`, which an import reports as an incomplete restore.
  It carries each attachment record (the key and hash) but not the attachment's
  bytes, so photos, Drive files and message transcripts are not in it.
- **Notes, tasks and bookmarks exports** are for people. Bookmarks have their own
  `SealbookBookmarksExport`, version 1.1. Files tagged with the old tags
  (including `sealbook-task-export` with a numeric version) still import. An import also accepts a bare
  array of notes or tasks, does not read `version`, and reads each entry as a
  stored payload. A task without a title is skipped; a subtask whose parent is
  missing or on a cycle lands at the top level.

## Adding a kind of thing

```mermaid
flowchart TD
    a["sealbook-protocol: content type,<br/>next reserved id if it has a default container"]
    b["sealbook-core: *_KEYS, record and draft types,<br/>writer through write_payload"]
    c["schema.rs entry, then regenerate<br/>payloads.json with REGENERATE_SCHEMA=1"]
    d["Case table in fixtures/payloads/<br/>and an entry in corpus.json"]
    e["Rebuild the uniffi bindings"]
    f["A dispatch arm in each client"]
    a --> b --> c --> d --> e --> f
```

The server needs nothing: no table, route or database version. A client missing
the dispatch arm stores the objects but never shows them.

## The trash stamp

Every user item (Card, AddressBook, Calendar, CalendarEvent, Notebook, Note,
TaskList, Task, BookmarkCollection, Bookmark, DriveFolder, DriveFile,
ChatCollection, ChatConversation, ChatPart) may carry `trashedAt`
(`sealbook:trashedAt` on a Card), the RFC 3339 time it was moved to the trash.
No type writer owns it: an ordinary edit carries it through, and only core's
`trash_write` and `trash_restore_write` set or clear it. An item is hidden
while it, an item it sits under (`parentId`), or its container is stamped. A
conversation's collection counts as its parent, so restoring a conversation
whose collection is still in the trash brings it back at the top level. A merged
conversation's parent is the one it is merged into, in place of its collection,
so it is hidden and purged with it; restoring it while that one stays in the
trash removes `mergedInto`.
The rules are core's `trash` module, and `payloads/trash.json` holds every
client to them.

