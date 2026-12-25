# Feature matrix

Every feature, on every client, with the reason when a client does not have it.
[Clients](Clients) is the short version for choosing one; this page is the
complete one. A gap is either a decision (the reason says why) or work not yet
done (the last column says what closes it).

"Yes" means the client has it and writes the same data as the others. A client
that lacks a kind of item leaves those items alone rather than hiding or
rewriting them.

## Items

| Feature | Desktop | Android | CLI | Reason or what closes the gap |
| --- | --- | --- | --- | --- |
| Contacts and address books | Yes | Yes | Yes, bar socials, dates other than anniversary and photo | CLI sets name, email, phones, address, job, nickname, anniversary and profile text, and keeps the rest of the card as stored |
| Contact search | Yes | Yes | Yes | One index in core, used by all of them |
| Find and merge duplicate contacts | Yes | Yes | No | Core finds the pairs and joins them; you choose which to merge |
| Reminders for contact dates | Yes | Yes | No | Set on each device. Only the apps that run on the device can post them |
| Copy contacts to the phone's Contacts app | No | Yes | No | Read-only copies of the address books you pick. Android only, as it is the phone's own contact list |
| Calendars and events | Yes | Yes | Yes, bar making repeats | CLI can add, edit, delete, rename and export, and lists repeats by date range |
| Repeating events | Yes | Yes | No | CLI: kept when imported from `.ics`, but `calendar add` cannot make one |
| Event reminders | Edit and post | Edit and post | Edit | Every client edits them; only the apps that run on the device can post them. The CLI uses `calendar alerts` |
| Notes and notebooks | Yes | Yes | Yes | |
| Find and replace in a note | Yes | Yes | No | |
| Bookmarks and collections | Yes | Yes | Yes | |
| Tasks and task lists | Yes, bar setting "nth weekday" repeats | Yes | Yes, bar setting "nth weekday" repeats | All call core for what a tick, a move or a delete writes, so a repeating task rolls forward and reopens its subtasks the same way on each. The desktop and the CLI keep an "nth weekday" rule but cannot set one |
| Drive (files and folders) | Yes | Yes | No | Streamed in 4 MiB chunks, up to 4 GiB a file. Both apps preview pictures and text; the desktop also plays audio and video and takes dropped files. Android keeps transfers going after the app is closed, until it locks, and carries unfinished uploads on at the next unlock. The CLI finds files by name in `search`, and its sweep keeps their files |
| Messages (imported chats) | Yes | No | Found by search | Import, read, search and export are desktop only so far. See [Messages](Messages). The CLI finds conversations by title or person in `search`, and its sweep keeps their files |
| Search across the vault | Yes | Yes | Yes | One index in core ranks notes, tasks, bookmarks, events and contacts the same way on each, and Drive file names and conversations where the client has them. Each leaves out finished tasks, archived items and the contents of archived containers, the trash, and any feature switched off. Hidden containers stay searchable |
| Attachments (contact files, note photos) | Yes | Yes | Yes, bar previews | Chunking, sealing and the hash check are core's. The CLI puts the `![name](attachment:id)` line in a note's body when it adds a photo, because the other clients drop a photo its note does not show. It records no thumbnail or image size |
| Clean up orphaned attachments | Yes | Yes | Yes | The same core rule, including the grace period for uploads in progress. The CLI runs it with `attach sweep` |
| Switch features on and off | Yes | Yes | Yes, bar display preferences | `settings feature` uses the same rule: the last feature on stays on, and flags a newer app wrote are kept. The CLI shows the name, contact mode and accent but does not change them. A command for a feature that is off warns and still runs |
| Edit while offline | Yes | Yes | No | Changes wait on the device and are merged with other devices' changes when sent; see [Offline editing](Offline-Editing). The CLI needs a connection |

## Account and devices

| Feature | Desktop | Android | CLI | Reason or what closes the gap |
| --- | --- | --- | --- | --- |
| Sign in and create an account | Yes | Yes | Yes | |
| Pair a new device | Yes | Yes | Yes | One core pairing flow on every client |
| Approve a pairing | Yes | Yes | Yes | Each takes the new device's eight-word code, typed or scanned from its QR code (`pair --code` on the CLI), shows what the device says it is and asks before approving. All run the same core pairing |
| Recover with the phrase | Yes | Yes | Yes | |
| Rotate the vault key and revoke a device | Yes | Yes | Yes | |
| Change the account name | Yes | Yes | Yes | All ask for the password and sign in with it first |
| Change the password | Yes | Yes | Yes | All sign in with the current password first |
| Delete the account | Yes | Yes | Yes | All ask for the account name typed out and the password; the CLI has no flag to skip either |

## Import and export

| Feature | Desktop | Android | CLI | Reason or what closes the gap |
| --- | --- | --- | --- | --- |
| Contacts (vCard, CSV) | Yes | Yes | Yes | |
| Calendars (`.ics`) | Yes | Yes | Yes (import and export) | |
| Notes | Yes, including a folder of notes | Yes | Yes (import and export) | The desktop imports a folder of Markdown and text files, with its sub-folders as notebooks |
| Tasks | Yes | Yes | Yes (import and export) | One task file, read and written by core |
| Bookmarks (Sealbook JSON) | Yes | Yes | Yes (import and export) | Every client imports through core. Android still writes the export with its own copy of the format; the desktop and the CLI use core's |
| Bookmarks (browser HTML) | Yes (import and export) | Import | Yes (import and export) | The Netscape file Firefox, Chrome, Safari and Edge export. Core reads and writes it and plans how its folders become collections, so the folder options are the same everywhere |
| Messages | Import; export as text, CSV or JSON | No | No | WhatsApp, Telegram, Instagram, SMS Backup & Restore and CSV. See [Messages](Messages) |
| Whole-account export | Yes | Yes | Yes | Holds every object, but not attachment files: photos, Drive files and message transcripts |
| Restore a whole-account export | Yes | Yes | Yes | Each keeps an item already in the vault unless asked to replace it, and writes in the batches core sizes |

## What is shared

The rules in the table are written once, in core, and every client that has the
feature calls them: ordering of lists, contact search, the sentences shown for a
refusal, fallback names for an unnamed item, which days a repeating event lands
on, what ticking, moving or deleting a task writes, how a chat export is read and
merged, and the import and export formats. What differs between clients is the
screen, not the rule. [Client architecture](Client-Architecture) lists the few
things still written separately in each client, and why.
