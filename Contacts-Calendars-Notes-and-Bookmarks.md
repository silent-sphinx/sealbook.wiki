# Contacts, calendars, notes and bookmarks

What you can keep in Sealbook, how it is organised, and how to bring data in and
take it out again.

## One vault, five kinds of thing

Everything lives in a single encrypted vault. Your contacts, your calendar
events, your notes, your bookmarks and your tasks are all sealed with the same key and sit
side by side.

The server cannot tell them apart. Every item is stored under one label that
says nothing but "a sealed Sealbook object", and what kind of thing it really is
travels inside the encryption. So the server does not learn that you have 400
contacts and two notes, and when you delete something it does not learn what
kind of thing you deleted.

Items are grouped into containers: **address books** for contacts, **calendars**
for events, **notebooks** for notes, **collections** for bookmarks, **task lists**
for tasks. A new account gets one of each, and you can make more at any time.

Files and imported chats live in the same vault, sealed the same way, and have
pages of their own: [Drive](Drive) and [Messages](Messages).

## The trash

Deleting anything, from any client, moves it to the trash rather than removing
it. Each tab has its own **Trash** (in the sidebar on the desktop, in the menu on
Android, and `sealbook trash` in the CLI), listing what was
deleted from it, newest first.

- **Containers go in whole.** Deleting a notebook, address book, calendar,
  collection, task list or Drive folder takes everything in it along, and so does deleting a
  note or task with others under it. The trash lists the container once, with a
  count of what it holds.
- **Restore** puts an item back where it was. If the container or parent it
  came from is still in the trash, it comes back at the top level, or in the
  default container, rather than bringing that container back too.
- **Delete forever** and **Empty trash** remove items, and everything inside
  them, from every device. This cannot be undone.
- Items are **deleted for good after 30 days**. The server cannot read what is
  in the trash, so a client does this, once a day, when it is next opened.
- The default container of each kind cannot be deleted.

To the server, putting something in the trash is an ordinary edit: it still
does not learn what kind of thing you deleted. Something in the trash still
counts towards your storage until it is deleted for good. Older clients that
predate the trash show trashed items as if they were not deleted; update every
client you use.

## Contacts

A contact can hold what you would expect: names, phone numbers, email
addresses, postal addresses, organisations and notes.

Dates such as birthdays can be partial. If you know someone's birthday but not
the year, you can say so, rather than inventing a year and remembering that you
invented it.

The desktop app and the Android app can also attach a photo, which is
resized on your device before it is encrypted.

### Duplicates

**Find duplicates**, in the desktop app and the Android app, shows pairs of
contacts that look like the same person. Nothing is merged unless you say so:
two people can share a phone number. Merging joins their details on the contact
you keep and moves the other to the trash, where you can restore it.

### Date reminders

The desktop app and the Android app can remind you of birthdays, anniversaries and
other dates on contacts. Turn it on in Settings, and choose how early and at what
time of day. The choice is kept on that device. While Sealbook is locked, the
reminder does not say who it is for. Archived contacts and contacts in the trash
are left out.

### Contacts on your phone

The Android app can copy the address books you choose into the phone's own
Contacts app, so calls and messages show who they are from. Turn it on under
**Settings > Contacts**, where you also pick which details to include.

The copies are read-only, and follow changes made in Sealbook at the next sync.
Turning sync off removes them from the phone and changes nothing in your vault.

> [!CAUTION]
> The copies are outside the vault. Any app you have allowed to read your contacts
> can read them.

### Address books

Use more than one when you want a real separation, for example work and
personal. Contacts belong to one book, and you can list or export a single book
on its own.

### Richer profiles

The desktop app and the Android app can keep much more than
contact details, if you want it to: how
you met, interests, music and food, pets, career history, family and friends,
relationships, and a timeline of life events.

This is optional, and the setup flow asks whether you want it when you first
sign in. If you choose not to, contacts stay simple. You can change your mind
later.

The CLI prints the whole profile with `contacts show`, and can set how you met,
interests and music. Editing a contact with the CLI keeps every section it has
no flag for.

## Calendars and events

Events have a title, a start, an optional end, a location, participants and
notes, and belong to a calendar. Calendars have a name and a colour.

An event is either **timed** or **all day**, and the distinction is handled
properly rather than fudged:

- A **timed** event remembers the time zone it was created in, so a 9am meeting
  stays at 9am when the clocks change and when you travel.
- An **all day** event is stored as plain dates with no time zone, and its end
  date is included in the event. A two-day event ends on the second day, not
  the morning of the third.

### Repeating events

The desktop app and the Android app handle repeating events: daily, weekly,
monthly by date or by position in the month such as the third Thursday, and
yearly. You can set an interval, for example every two weeks, and either an end
date or a number of occurrences.

The CLI does not create repeating events. It keeps them when it imports or
edits an event, and lists each occurrence in a date range.

Sealbook stores a repeat rule as a short, explicit description rather than as
the free-form rule string that calendar files use. The upside is that every
client agrees exactly what a series means. The tradeoff shows up on import, and
it is deliberate: if a calendar file contains a repeat rule too unusual to
express this way, the rule is dropped and the first event is kept, rather than
being approximated. An approximation would put appointments on days the file
never mentioned, which is worse than an obviously missing repeat.

## Notes and notebooks

Notes are Markdown. Each has a title and a body, and lives in a notebook.

Within a notebook, notes form a **tree**: a note can sit underneath another one,
so you can keep a topic and its sub-topics together instead of in one long flat
list. Notebooks nest too: a notebook can sit inside another one.

The desktop app and the Android app have a proper editor with the usual
formatting, lists, links, code blocks and tables. Tables can have merged cells, background shading and set row
heights. Those extras are stored in a way other tools ignore cleanly, so a note
with a formatted table still renders as an ordinary table in anything else that
reads Markdown, without visible clutter.

Both apps can find text in the open note, and replace one match or all of them.

Notes are supported by every client.

## Bookmarks and collections

A bookmark is a saved web address, with a title, your own notes about why you
saved it, and tags.

Bookmarks live in **collections**, and collections nest: a collection can sit
inside another one, so you can keep "Work / Rust / Async"
without inventing a naming scheme. Selecting a collection shows everything in it
including the collections beneath it.

Deleting a collection moves it to the [trash](#the-trash) with the bookmarks
and collections inside it, and restoring it brings them all back together.

**Sealbook never opens a bookmark.** It does not fetch the page to fill in a
title, and it does not download a favicon. Doing either would tell the site in
question that this account holds that address, which is exactly the thing the
vault exists to prevent. The title is whatever you type, defaulting to the
address itself.

Bookmarks are supported by the desktop app, the Android app and the CLI. Because
every client ignores object types it does not recognise, a client that predates
bookmarks syncs the rest of the vault normally and leaves them alone.

## Tasks and task lists

A task has a title, notes, an optional due date (a day, or a day and a time),
a priority, tags, and an optional repeat rule. A task can sit under another one
as a subtask, as deep as you like.

Tasks live in **task lists**, which nest the way bookmark collections do.
Deleting a list moves it to the [trash](#the-trash) with its tasks and the lists
inside it, and deleting a task takes its subtasks with it.

Ticking off a **repeating task** does not mark it done. It stays open and moves
to its next date, counted from the day it was first due, and any subtasks you
had ticked are reopened, so a checklist starts fresh each time. A repeat that has
run its course is marked done instead. The desktop app and the Android app offer an
undo straight afterwards.

Tasks are supported by every client. All of them
call the same code for what a tick, a move or a delete writes, so they cannot
disagree.

## Importing your existing data

The desktop app and the Android app both import:

- **Contacts** from vCard (`.vcf`), which is what Apple Contacts, Google
  Contacts, Outlook and Android export, and from CSV, which is what
  spreadsheets and Thunderbird export.
  Apple's custom labels and dates are kept. A phone, email or address labelled
  "Cottage" keeps that label, and a birthday saved without a year stays
  without one. A vCard line with no place in a Sealbook contact, such as a web
  address or a category, is not imported, and the import does not say so yet.
- **Calendars** from `.ics`, which almost every calendar application exports.
- **Notes** from Markdown, plain text, and its own JSON format. The desktop app
  also takes a whole folder, and its sub-folders become notebooks.
- **Tasks** from a Sealbook task file, or a JSON list of tasks, into one list
  you choose. Subtasks stay under their parents.
- **Bookmarks** from the HTML file every major browser exports, or a Sealbook
  bookmark file, with a choice of which of the browser's folders become
  collections.

Chat history comes in through [Messages](Messages), on the desktop app.

The CLI imports the same files through the same code, with
`sealbook contacts import`, `calendar import`, `notes import`, `tasks import`
and `bookmarks import`.

Import happens in your client. The file is read, encrypted, and uploaded. It is
never sent anywhere in readable form.

Pasted content gets some latitude on the way in. A table that a strict Markdown
reader would reject, for instance, is repaired rather than mangled, on the
principle that nothing in something you paste should be silently destroyed.

## Exporting

From the desktop app and the Android app you can export:

- Contacts as vCard, CSV or JSON.
- Calendars as `.ics` or JSON.
- Notes as Markdown or JSON.
- Tasks as a Sealbook task file.
- Bookmarks as a Sealbook bookmark file. The desktop app and the CLI can also
  write the HTML file browsers import.
- A conversation from [Messages](Messages), on the desktop app, as text, CSV or
  JSON with its files.

For contacts and notes, **JSON is the complete one.** vCard, CSV, `.ics` and
Markdown are readable by other software, which also means they can only carry
what that format has a place for. Richer contact profiles and note tree
structure survive a JSON export and not a vCard or Markdown one.

So if you are exporting in order to read your data elsewhere, use the portable
format. If you are exporting to keep a copy of your vault, use JSON.

An export is written in plain text, unencrypted, wherever you put it. That is
the point of an export, but it does mean the file deserves the same care as the
data in it.

## Editing with the CLI

When the CLI edits a contact, a note, an event, a task or a bookmark, it changes
only what you passed on the command line and keeps everything else the record
holds, including fields a newer client added. A flag you leave out keeps its
value, and a field that can be removed has a `--clear-` form.

```bash
# Changes the name. Phones, addresses, dates, photos and the profile stay.
sealbook contacts update --id <uuid> --name "Ada Lovelace"
```

What the CLI cannot do is set everything: it has no flags for a contact's social
accounts, photo or most dates, and it cannot make a repeating event. Use the
desktop app or the Android app for those. See the [CLI reference](CLI).

## Limits

| | Default |
| --- | --- |
| Size of one item | 8 MiB |
| Items per account | 50,000 |
| Total stored per account | 64 MiB |
| Devices per account | 16 |
| One attached file | 200 MiB on a note or contact, 4 GiB in Drive |

The per-account figures are set by whoever runs the server and can be raised;
see [Storage limits](Deployment-and-Configuration#storage-limits). The 8 MiB
per item and the file sizes are fixed. Attached files, Drive files and message
history do not count towards the 64 MiB; they have limits of their own, unlimited
unless the server sets them.

Sizes are rounded up before encryption, so the server sees roughly how large
something is but not exactly. A small contact and a slightly larger one look
identical to it.

## Keeping your own backups

Sealbook is in early development, and the usual advice applies: do not let it
be the only copy of anything you care about.

Two different things are worth backing up, and they protect against different
problems:

- **An export from your client** protects you from losing your account, your
  phrase, or your trust in the software. You can read it without Sealbook. The
  whole-account export does not include attached files, Drive files or message
  history, so keep copies of those yourself: download them, or export a
  conversation from Messages.
- **A server backup** protects the server's data from disk failure. It is
  encrypted, so it is only useful to someone who still has their credentials.
  See [Backups](Deployment-and-Configuration#backups).

Having one does not give you the other.
