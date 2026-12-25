# Messages

Messages keeps an archive of conversations exported from other apps, such as
WhatsApp, Telegram, Instagram or your phone's SMS, sealed on your device like
everything else. It is a read-only archive: you bring history in, read it,
search it and export it again, but you do not send messages from Sealbook.

It is in the desktop app. The CLI finds conversations by title or participant in
`sealbook search`. Other clients leave them alone.

## Importing

Choose **Import messages** and pick an export file or folder. Sealbook reads:

| From | What to pick |
| --- | --- |
| WhatsApp | The `.txt` chat export, or the `.zip` with media |
| Telegram | `result.json`, its folder, or a zip of it (Telegram Desktop's JSON export) |
| Instagram | The download of your information, as a zip or folder, or one thread's `message_N.json` or `message_N.html`. Choose JSON when you can (see below) |
| SMS Backup & Restore | The `.xml` backup, including MMS pictures |
| Anything else | A `.csv` file, with a step to say which column holds the time, sender and text |

Before anything is stored you see what was found: the conversations, how many
messages, and how many of the files the messages mention are in the export. You
can then:

- pick which conversations to bring in, and which collection to file them in;
- say which app they came from, from a list or typed;
- answer whether dates are written day first or month first, when nothing in the
  file says;
- say which time zone times without one are in.

The file is read on your device and never sent anywhere readable. An export is
treated as untrusted: a file name inside it can only pick a file from the same
zip or folder, nothing is unpacked to disk, and every read has a size limit.

An import runs as a transfer, like a Drive upload. It shows progress, survives
the app being closed and resumes where it stopped, and can be cancelled. A
conversation appears only once all of it is stored.

**Importing the same chat again** adds only what is new. Sealbook recognises the
thread by its identity in the app it came from, skips messages it already has,
and adds anyone new to the people list. A message that comes back longer or
edited is shown in place of the original rather than twice.

**Instagram in JSON or HTML.** Both can be imported, but JSON says more. The HTML
has times only to the minute and in no stated time zone, so you are asked for
one, and it must have been exported in English for its dates to be read. Reactions
are not imported from either. Keep to one format for a thread: importing it from
HTML and again from JSON can add its messages twice, because their times are
written differently. If a download holds both, the JSON is used.

Limits: an export of up to 256 MiB, or 64 MiB for a CSV, is read whole (SMS backups are read as a
stream, so they can be larger), with at most a million messages and 1,000 people
per conversation. A message longer than 64 KiB is cut short, and says so.

## Reading and organising

- A conversation opens as a thread, and more of it loads as you scroll.
  Pictures show inline, and voice notes and videos play in the app.
- **Collections** hold conversations and can nest, like bookmark collections.
  Drag conversations and collections onto a collection to move them.
- **Archive** puts a collection away, with everything in it, out of the main
  list. Single conversations are not archived; file them in a collection that
  is.
- Each person in a conversation can be given a name of your own and linked to a
  contact.
- **Search** finds message text in the open conversation, or across every
  conversation this device has downloaded. Turn on **Keep message history on this
  device** to download every conversation, so that search covers all of them.
- Delete moves a conversation or collection to the [trash](Contacts-Calendars-Notes-and-Bookmarks#the-trash),
  with the same 30-day rule as everything else.

### Media in Drive

Drive shows a read-only **Messages** folder with a sub-folder for each
conversation that has pictures, videos or other files. Nothing is copied to show
it, so it takes no space and no item slots. **Copy to Drive** makes an ordinary
Drive file of one.

## Merging threads

One person often ends up in several threads: WhatsApp and SMS, a chat renamed in
its app, or the same chat imported from two kinds of export. Tick two or more
conversations and choose **Merge…**, or open one and choose **Merge with…** in
Details. You then pick:

- which thread to keep. The merged one has its name, colour, collection, app and
  time zone;
- who is who. Each person in the other threads is either one of the kept
  thread's people or someone else. Sealbook suggests an answer from names, phone
  numbers, addresses and linked contacts.

The threads then read as one: one row in the list, messages in time order, one
folder in Drive and one export. Where they come from different apps, each message
says which. Renaming a person or linking a contact applies to every thread behind
them.

**Repeats** are hidden when two merged threads from the same app hold a message
with the same time to the minute, sender and text. The same words sent by
WhatsApp and by SMS are two messages and both show. Repeat hiding needs the right
time zone and the right person pairing, and two copies whose text differs, as a
JSON and an HTML export of one thread can, show twice. The message count includes
hidden repeats.

**Merging changes no messages.** Nothing is rewritten or uploaded again, so it
works offline. **Unmerge**, beside a thread under Merged from in Details, takes
it back out as it was. Importing one of the chats again still adds to the
thread it came from. A version of Sealbook from before merging shows the threads
separately.

Deleting a merged thread moves all of it to the trash. A merged export writes
times in UTC.

## Exporting

Export writes a conversation into a new folder you choose, as plain text, CSV or
JSON, with its files beside it. A text cell that a spreadsheet would run as a
formula is written so that it will not.

**Export a conversation you want to keep a copy of.** The whole-account export
holds every object in the vault, but not the stored files those objects point at,
and the messages themselves are stored as files (see below). The export is
unencrypted, like any other.

## How it is stored

A conversation is one small object: its title, the people in it, where it came
from, and counts. The messages are not in objects. They are written in parts of
up to 5,000 messages, 4 MiB of text or 400 files, whichever comes first, and each
part is one more object that names two kinds of sealed file:

- a **transcript**, the messages of that part as JSON;
- the **media** its messages refer to, each with a small preview for pictures.

A part is written once and never changed. A later import adds new parts. So an
archive of any size costs a handful of objects, and the per-account item limit is
no obstacle.

What the server can see is what it sees for any [Drive](Drive) file: how many
objects and files there are, roughly how large each file is, and when files are
fetched. It cannot see names, people, text or which app a chat came from. The
files are attachments, so they count against the attachment limits rather than
the vault's 64 MiB; see [Storage limits](Deployment-and-Configuration#storage-limits).

See [Object schemas](Object-Schemas#chatconversation) for the format.
