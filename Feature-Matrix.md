# Feature matrix

Every feature, on every client, with the reason when a client does not have it.
[Clients](Clients) is the short version for choosing one; this page is the
complete one. A gap is either a decision (the reason says why) or work not yet
done (the last column says what closes it).

"Yes" means the client has it and writes the same data as the others. A client
that lacks a kind of item leaves those items alone rather than hiding or
rewriting them.

## Items

| Feature | Web | Android | CLI | Firefox | Reason or what closes the gap |
| --- | --- | --- | --- | --- | --- |
| Contacts and address books | Yes | Yes | Yes, bar socials, dates other than anniversary and photo | No | CLI sets name, email, phones, address, job, nickname, anniversary and profile text, and keeps the rest of the card as stored. Firefox is a one-button bookmark saver |
| Contact search | Yes | Yes | Yes | No | One index in core, used by all three. Firefox has no contacts |
| Calendars and events | Yes | Yes | Yes, bar making repeats | No | CLI can add, edit, delete, rename and export, and lists repeats by date range. Firefox has no calendars |
| Repeating events | Yes | Yes | No | No | CLI: kept when imported from `.ics`, but `calendar add` cannot make one. Firefox has no calendars |
| Notes and notebooks | Yes | Yes | Yes | No | Firefox is a one-button bookmark saver |
| Bookmarks and collections | Yes | Yes | Yes | Save the current page | Firefox saves into a collection and leaves the rest to the other clients |
| Tasks and task lists | Yes | Yes | Yes, bar setting "nth weekday" repeats | No | All three call core for what a tick, a move or a delete writes, so a repeating task rolls forward and reopens its subtasks the same way on each. The CLI can read and keep an "nth weekday" rule but not set one. Firefox has no tasks |
| Drive (files and folders) | No | Yes | No | No | Web is retired. Desktop has it too. Files are opened in another app on Android, and streamed in 4 MiB chunks up to 4 GiB. No in-app previews yet. The CLI and Firefox do not show Drive items but leave them alone, and the CLI sweep keeps their files |
| Search across the vault | Yes | Yes | Yes | No | One index in core ranks notes, tasks, bookmarks, events and contacts the same way on each. The CLI leaves out what the web's search leaves out: finished tasks, archived items and the contents of archived containers, the trash, and any feature switched off. Hidden containers stay searchable. Firefox has no search |
| Attachments (contact files, note photos) | Yes | Yes | Yes, bar previews | No | Chunking, sealing and the hash check are core's. The CLI puts the `![name](attachment:id)` line in a note's body when it adds a photo, because the web drops a photo its note does not show. It records no thumbnail or image size. Firefox has no attachments |
| Clean up orphaned attachments | Yes | Yes | Yes | No | `attach sweep`, with `--dry-run`. The same core rule, including the grace period for uploads in progress |
| Switch features on and off | Yes | Yes | Yes, bar display preferences | No | `settings feature` uses the same rule: the last feature on stays on, and flags a newer app wrote are kept. The CLI shows contact mode and accent but does not change them. A command for a feature that is off warns and still runs |
| Edit while offline | Yes | Yes | No | No | Changes wait on the device and are merged with other devices' changes when sent; see [Offline editing](Offline-Editing). The CLI and Firefox need a connection |

## Account and devices

| Feature | Web | Android | CLI | Firefox | Reason or what closes the gap |
| --- | --- | --- | --- | --- | --- |
| Sign in and create an account | Yes | Yes | Yes | No | Firefox only pairs |
| Pair a new device | Yes | Yes | Yes | Yes | One core pairing flow on every client |
| Approve a pairing | Yes | Yes | Yes | No | Each takes the new device's eight-word code, typed or scanned from its QR code (`pair --code` on the CLI), shows what the device says it is and asks before approving. All run the same core pairing. Firefox only pairs itself |
| Recover with the phrase | Yes | Yes | Yes | No | Firefox only pairs |
| Rotate the vault key and revoke a device | Yes | Yes | Yes | No | Firefox only pairs |
| Change the account name | Yes | Yes | Yes | No | All ask for the password and sign in with it first. Firefox only pairs |
| Change the password | Yes | Yes | Yes | No | All sign in with the current password first. Firefox only pairs |
| Delete the account | Yes | Yes | Yes | No | All ask for the account name typed out and the password; the CLI has no flag to skip either. Firefox only pairs |

## Import and export

| Feature | Web | Android | CLI | Firefox | Reason or what closes the gap |
| --- | --- | --- | --- | --- | --- |
| Contacts (vCard, CSV) | Yes | Yes | Yes | No | Firefox has no contacts |
| Calendars (`.ics`) | Yes | Yes | Yes (import and export) | No | Firefox has no calendars |
| Notes | Yes | Yes | Yes (import and export) | No | Firefox has no notes |
| Tasks | Yes | Yes | Yes (import and export) | No | One task file, read and written by core. Firefox has no tasks |
| Bookmarks (Sealbook JSON) | Yes | Yes | Yes (import and export) | No | Every client imports through core. The web and Android still write the export with their own copy of the format until they switch to core's. Firefox has no bookmark files |
| Bookmarks (browser HTML) | Import | Import | Yes (import and export) | No | The Netscape file Firefox, Chrome, Safari and Edge export. Core reads and writes it and plans how its folders become collections, so the folder options are the same everywhere. Only the CLI exports it so far |
| Whole-account export | Yes | Yes | Yes | No | Firefox only pairs |
| Restore a whole-account export | Yes | Yes | Yes | No | Each keeps an item already in the vault unless asked to replace it, and writes in the batches core sizes. Firefox only pairs |

## What is shared

The rules in the table are written once, in core, and every client that has the
feature calls them: ordering of lists, contact search, the sentences shown for a
refusal, fallback names for an unnamed item, which days a repeating event lands
on, what ticking, moving or deleting a task writes, and the import and export
formats. What differs between clients is the
screen, not the rule. [Client architecture](Client-Architecture) lists the few
things still written separately in each client, and why.
