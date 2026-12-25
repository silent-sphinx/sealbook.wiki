# CLI reference

`sealbook` is the command-line client. It ships in the main
[sealbook](https://github.com/silent-sphinx/sealbook) repository alongside the
server.

It covers every kind of item except Drive files and Messages, which makes it
useful for scripting and for checking what is really in your vault. It is terser
than the desktop app: it
cannot make a repeating calendar event itself, only import one, and it has no
flags for a contact's social accounts, photo or most dates. An edit keeps
whatever it has no flag for, as stored.

## Running it

With Rust 1.89 or newer:

```bash
cargo run -p sealbook-cli -- --help
```

To install it as a command:

```bash
cargo install --path crates/sealbook-cli
```

The examples below assume it is on your path as `sealbook`.

## Global options

These go before the command.

| Option | Default | What it is |
| --- | --- | --- |
| `--server <url>` | `https://127.0.0.1:8443` | Your server's address. |
| `--tls-ca <path>` | `cert.pem` | A copy of the server's certificate. |
| `--state <path>` | `.sealbook-state.json` | This device's keys. |

```bash
sealbook --server https://sealbook.lan:8443 --tls-ca ~/sealbook/cert.pem contacts list
```

Get the certificate out of a Docker deployment with:

```bash
docker compose cp sealbook:/data/tls/cert.pem ./cert.pem
```

### The state file

The state file is this machine's device identity, and it is encrypted. Keep it
somewhere you will not lose it and will not accidentally commit it.

Losing it loses this device, not your account. Pair again, or recover with your
phrase. Do not copy it to a second machine as a shortcut around pairing: two
machines sharing one identity is not something the protocol expects to see.

## Passwords

Two different behaviours here, and the difference is worth knowing because one
of them looks like a bug when you first meet it.

**Account commands and whole-file ones prompt you.** `register`, `login`, `pair`,
`recover`, `phrase`, `account`, `devices`, `export`, `import`, `contacts import`
and `contacts export` ask for your password on the terminal and do not echo it.
They use `SEALBOOK_PASSWORD` instead if it is set.

**Other data commands do not prompt.** The rest, from `contacts list` and `tasks`
to `search`, sign in with the password from the environment, and stop with this
if it is missing:

```text
set SEALBOOK_PASSWORD to sign in
```

So for interactive use, set it once for the shell session:

```bash
read -rs SEALBOOK_PASSWORD && export SEALBOOK_PASSWORD
sealbook contacts list
```

`read -rs` keeps the password off your screen and out of your shell history,
which `export SEALBOOK_PASSWORD=...` would not. Remember that an exported
variable is readable by everything else you run in that shell.

`SEALBOOK_PASSWORD` also satisfies the commands that would otherwise prompt,
which is what makes scripting possible. `SEALBOOK_PHRASE` does the same for the
recovery phrase during `recover`. `account password` also reads the new
password from `SEALBOOK_NEW_PASSWORD`.

## Account commands

### Create an account

```bash
sealbook register --username alice
```

Prompts for a password, then prints your 24 recovery words. **They are shown
once.** Write them down. See
[Recovery and passwords](Recovery-and-Passwords).

### Sign in

```bash
sealbook login
```

Needs an existing state file. A session lasts 24 hours.

If a previous recovery was left unfinished, this finishes it and prints the
replacement recovery phrase.

### Add this machine to an existing account

On the new machine:

```bash
sealbook pair-join --username alice
```

It prints an eight-word pairing code, and the same code as a QR for a phone to
scan, then waits. On a machine already enrolled:

```bash
sealbook pair --code "<the eight words>"
```

That waits for the new machine to answer, shows what it says it is, and asks
before approving. A mistyped code is refused and cannot be retried: start again
on the new machine. A pairing attempt expires after three minutes. See
[Devices and pairing](Devices-and-Pairing).

### Recover an account

```bash
sealbook recover --username alice
```

Asks for your 24 words and then for a new password, twice. Your old password
stops working. You are given a new recovery phrase; write it down.

### Replace your recovery phrase

```bash
sealbook phrase
```

Issues new words and rotates your vault key onto them. The old words stop
working.

### Devices

```bash
sealbook devices list
sealbook devices rename --name "Build box"
sealbook devices rename --device-id <uuid> --name "Old phone"
sealbook devices revoke --device-id <uuid>
sealbook devices prune
```

`list` shows each device's name, what kind of device it is and its id, with
this one first. `rename` without `--device-id` renames this machine; an empty
`--name ""` puts back the generated name.

Revoking rotates the vault key, re-encrypts your whole vault and issues a new
recovery phrase, so expect it to take a moment and to leave you with words to
write down.

`prune` removes the names left behind by revoked devices, and says how many it
removed.

### Change your password, rename or delete the account

```bash
sealbook account password
sealbook account rename --username <new name>
sealbook account delete
```

`password` asks for the current password, then the new one twice. Your vault is
not re-encrypted. Other devices stay enrolled, but their sessions end and
they sign in with the new password. Only this machine's state file is rewritten, and it is protected by a
key in your keychain, not by the password, so nothing else needs re-wrapping.

`rename` asks for your password, because it is registered again under the new
name.

`delete` removes the account and everything in it, on every device, and cannot
be undone. It asks you to type the account name back and then for the password;
there is no `--yes`. Afterwards this machine's state file and its keychain entry
are removed.

Each of these commands signs in once. The server allows 5 sign-ins a minute for
one account name from one address, 30 per account name in any five minutes, and
10 account changes per account in any five minutes, so a script that runs many in
a row can be told it is rate limited.

## Contacts

Address books first:

```bash
sealbook book list
sealbook book create --name Work
sealbook book rename --id <uuid> --name Clients --color "#3b82f6"
sealbook book delete --id <uuid>
sealbook book delete --id <uuid> --move-to Work
sealbook book delete --id <uuid> --forever --delete-contacts
```

`book delete` moves the book to the [trash](#the-trash) with the contacts in it;
`--move-to` first writes them into another book, so they stay out. With
`--forever` the book is deleted for good, and if it holds contacts you must
give `--move-to` or `--delete-contacts`, or it stops and changes nothing. The
default book cannot be deleted. `book
rename` changes the name and colour you give and keeps the rest.

Then contacts. `--book` takes a book name or id, and defaults to your first
book:

```bash
sealbook contacts put --name "Ada Lovelace" --email ada@example.com
sealbook contacts put --name "Grace Hopper" --book Work
sealbook contacts list
sealbook contacts list --book Work
sealbook contacts search lovelace
sealbook contacts search "+44 20" --book Work
sealbook contacts delete --id <uuid>
```

`contacts search` uses the same search as the other clients, over names,
numbers, emails and the rest of the card, and prints the best match first.
`list` prints in the shared name order.

`put` prints the new contact's id, which is what the other commands want.

`contacts update` sets the name, and the email if you pass one, and keeps the
rest of the card as stored. The email replaces the card's first address and
leaves any others:

```bash
sealbook contacts update --id <uuid> --name "Ada Lovelace"
```

Left out, `--book` keeps the card in its book. (It used to send the card to the
default book.)

`put` and `update` also take `--phone`, `--org`, `--title`, `--nickname` and
`--anniversary`. Each replaces its field when given and keeps it when left out,
and has a `--clear-` form (`--clear-phones`, `--clear-work`, `--clear-nickname`,
`--clear-anniversary`). `--phone` is a bare number or
`value=+44 20 7946 0000;kind=work` and can repeat. `--org` and `--title` set the
card's first job entry. `--anniversary` is `YYYY`, `YYYY-MM` or `YYYY-MM-DD`.

`--address` adds a postal address as `key=value` pairs split by `;`, with the
keys `kind`, `street1`, `street2`, `city`, `region`, `postcode` and `country`, and
can repeat. On `update`, giving it replaces the card's addresses, leaving it out
keeps them, and `--clear-addresses` removes them:

```bash
sealbook contacts update --id <uuid> --name "Ada Lovelace" --address "kind=home;street1=12 St James's Square;city=London;country=GB"
```

```bash
sealbook contacts update --id <uuid> --name "Ada Lovelace" --phone "+44 20 7946 0000" --org "Analytical Engines" --title Founder
sealbook contacts show --id <uuid>
```

`contacts show` prints the whole card as readable lines. The profile has its
own commands. Text is stored whole, however long:

```bash
sealbook contacts profile show --id <uuid>
sealbook contacts profile set --id <uuid> --field howWeMet="At a lecture" --field interests="chess, maths"
```

Profile fields are `howWeMet`, `interests` and `music`; lists are comma
separated, and an empty value clears the field.

Import and export use the same vCard and CSV code as the other clients. An import reports each entry it skipped and why. `--book` on an
import is where rows go unless a CSV row names its own book; on an export it
limits the file to that book:

```bash
sealbook contacts import --file contacts.vcf
sealbook contacts import --file contacts.csv --book Work
sealbook contacts export --format vcf --out contacts.vcf
sealbook contacts export --format csv --book Work --out work.csv
```

An exported file is plaintext and is written readable only by you. Without
`--file` or `--out`, they read stdin and write stdout.

## Calendars

```bash
sealbook calendar create --name Family --color "#3b82f6"
sealbook calendar list-calendars
sealbook calendar add --title Dentist --start 2026-11-02T09:00:00Z --end 2026-11-02T09:30:00Z
sealbook calendar add --title Standup --start 2026-11-02T09:00:00Z --calendar <uuid>
sealbook calendar add --title Birthday --start 2026-11-07 --alert 1d@09:00 --alert 0d@09:00
sealbook calendar list
sealbook calendar list --calendar <uuid> --from 2026-11-01 --to 2026-11-30
sealbook calendar update --id <uuid> --title "Dentist (moved)" --start 2026-11-03T09:00:00Z
sealbook calendar delete --id <uuid>
sealbook calendar rename --id <uuid> --name Work --color "#3b82f6"
sealbook calendar remove --id <uuid> --yes
sealbook calendar export --calendar <uuid> --out family.ics
sealbook calendar alerts <uuid>
sealbook calendar alerts <uuid> --alert 15m --alert 1d
sealbook calendar alerts <uuid> --clear
```

`--start` and `--end` are timestamps. `--calendar` takes a calendar id and
defaults to your first calendar.

`calendar update` changes only the flags you give and keeps everything else the
event has, including its repeat rule, location, guests and any fields a newer
client added. `--clear-end` and `--clear-notes` remove those two. Giving
`--alert` replaces the reminders.

`--alert` sets a reminder, a time before the start: `15m`, `2h`, `1d` or `1w`.
For an all-day event add a time of day, as in `1d@09:00` for the day before at
nine, or `0d@09:00` for the day itself. Repeat it for more than one, up to 10.
`calendar alerts` with an event id shows its reminders; with `--alert` it
replaces them all, and `--clear` removes them. The CLI stores reminders but does
not post them; the desktop app and the Android app do.

`calendar list` with `--from` and `--to` (both, as dates) shows the events in
that window, and a repeating event appears once for each day it falls on there.
Without them it lists each stored event once.

`calendar remove` moves the calendar **and every event in it** to
[the trash](#the-trash), as the other clients do, on every device. With
`--forever` it deletes them for good, and refuses unless you also pass `--yes`.
`calendar export` writes an `.ics` file for one calendar, or for every event if you leave
out `--calendar`, with the same code the other clients use. Without `--out` it
prints to stdout.

`calendar add` cannot create a repeating event, and it does not set a time zone
on one. Use the desktop app or the Android app for those. Repeating events made
elsewhere are kept intact by `calendar update`.

`calendar import` reads an `.ics` file with the same code as the other clients,
repeat rules and time zones included:

```bash
sealbook calendar import --file family.ics
sealbook calendar import --file work.ics --calendar <uuid> --timezone Europe/London
```

A time the file gives without a zone, or with a zone name this machine does not
know, is read in `--timezone`, which defaults to this machine's zone. The import
reports each event it skipped and why, and how many repeating events came in as
one-off events because their repeat rule is one Sealbook cannot store.

## Notes

Notebooks first:

```bash
sealbook notebook list
sealbook notebook create --name Journal
sealbook notebook rename --id <uuid> --name Diary --color "#3b82f6"
sealbook notebook delete --id <uuid>
```

Then notes. The body comes from `--body`, from `--file`, or from standard input:

```bash
sealbook notes add --title "Shopping" --body "Milk, bread, coffee"
sealbook notes add --title "Meeting" --file ./meeting.md
sealbook notes add --title "Agenda" --parent <uuid> --pin
pandoc -t markdown report.docx | sealbook notes add --title Report --file -
```

Reading them back:

```bash
sealbook notes list
sealbook notes list --notebook <uuid>
sealbook notes show --id <uuid>
sealbook notes delete --id <uuid>
```

`list` prints titles only, because a note body can be megabytes. `show` prints
one body to standard output exactly as stored, so it pipes cleanly:

```bash
sealbook notes show --id <uuid> > note.md
```

`notes import` reads a Markdown file, a Markdown bundle exported by another
client, or the JSON notes export, with the same code as the other clients. Every note goes into `--notebook`, or the default notebook, and
keeps its creation time and whether it is pinned. A note too large for one vault
object is reported as skipped:

```bash
sealbook notes import --file notes-export.md
sealbook notes import --file notes.json --notebook <uuid>
```

`notes export` writes the notes as one Markdown file or a JSON backup, with the
same code as the other clients. `--notebook` limits it to one notebook, and
without `--out` it prints to stdout. The file is plaintext and is written
readable only by you:

```bash
sealbook notes export --out notes.md
sealbook notes export --format json --notebook <uuid> --out journal.json
```

`notes update` replaces the title and body. Everything else the note carries is
left alone unless you ask: `--parent <uuid>` moves it under another note,
`--clear-parent` moves it to the notebook's top level, and `--pin` or `--unpin`
changes whether it is pinned. A parent that does not exist, or that sits under
the note being moved, is refused, by the same rule tasks use. The CLI writes
only the keys it owns and merges them onto the stored note.

`notes list` prints pinned notes first, then the most recently edited, which is
the order the other clients show.

## Bookmarks

Collections first. They nest, so a collection can sit inside another one:

```bash
sealbook collection list
sealbook collection create --name "Reading list"
sealbook collection create --name Recipes --parent <uuid>
sealbook collection create --name Work --color "#3b82f6"
sealbook collection rename --id <uuid> --name Cooking
sealbook collection rename --id <uuid> --parent <uuid>
sealbook collection rename --id <uuid> --clear-parent
sealbook collection delete --id <uuid>
```

`collection rename` changes only what you pass and leaves the rest where it was.
`--parent` and `--clear-parent` move a collection in the tree. A parent that
would put a collection under itself or one of its own children is refused, and
the default collection stays at the top. Only a top-level collection carries a
colour, so `--color` with a parent is refused.

Then bookmarks. The title is optional and defaults to the address:

```bash
sealbook bookmarks add --url https://doc.rust-lang.org/book/ --title "The Book"
sealbook bookmarks add --url example.com/page
sealbook bookmarks add --url https://example.com/ --collection <uuid>
sealbook bookmarks add --url example.com --note "for the report" --tag rust --tag reading
```

A bare host is given an `https://` scheme. Nothing is fetched: Sealbook never
opens a saved address, so the site is not told you have saved it.

Reading them back:

```bash
sealbook bookmarks list
sealbook bookmarks list --collection <uuid>
sealbook bookmarks show --id <uuid>
sealbook bookmarks delete --id <uuid>
```

`list` prints one line per bookmark with its collection, title and address.
`show` prints the address alone, so it pipes into a browser or a downloader.

`bookmarks update` replaces the address and title. A note or tags you leave out
stay as they were. `--note` sets the note and `--clear-note` removes it; `--tag`
(repeat for more) replaces the tags and `--clear-tags` removes them. Tags are
trimmed and a repeat that differs only in case is dropped, as in the other
clients. `list` prints the most recently edited first.

### Importing and exporting bookmarks

```bash
sealbook bookmarks export --out bookmarks.json
sealbook bookmarks export --format html --out bookmarks.html
sealbook bookmarks export --collection <uuid>
sealbook bookmarks import --file bookmarks.json
sealbook bookmarks import --file firefox-bookmarks.html --keep-folders
sealbook bookmarks import --file firefox-bookmarks.html --folder-depth 1
sealbook bookmarks import --file firefox-bookmarks.html --keep-folders --skip-folder "Bookmarks Toolbar/Old"
sealbook bookmarks import --file bookmarks.json --new-collection "From the old app"
```

Two formats, both read and written by core so every client agrees on them:

- **Sealbook JSON** is the file the other clients export. A plain JSON array of
  bookmarks is read too.
- **Browser HTML** is the file Firefox, Chrome, Safari and Edge export and
  import. Folders, tags, notes, and the date a bookmark was added are kept.
  Entries that are not web pages, such as Firefox's saved searches and
  bookmarklets, are skipped and counted.

`import` picks the format from the file. Every bookmark is new, with a new id.
They go into `--collection`, or the default collection. With `--keep-folders`
the folders in the file become collections, nested under `--collection` if you
give one; a folder whose name matches a collection that is already there (same
parent, any case) is reused, so importing the same file twice does not double
your collections. `--folder-depth N` keeps only the first N levels of folders
(`1` makes a collection for each top-level folder), and what is deeper goes in
the folder above. `--skip-folder` leaves a folder, and everything in it, out;
`--merge-folder` files a folder's bookmarks in the folder above. Both take the
folder's path with its names joined by `/`, and can be repeated. `export --collection` writes that collection and the ones
nested in it. Without `--out`, `export` prints the file.

## Tasks

Task lists first. They nest, and every account has a default list:

```bash
sealbook tasklist list
sealbook tasklist create --name Work --color "#3b82f6"
sealbook tasklist create --name Errands --parent Work
sealbook tasklist rename --id Work --name Job
sealbook tasklist move --id Errands --top
sealbook tasklist delete --id Errands
```

A list is given by id or by name. `tasklist list` shows how many open tasks each
holds. Deleting a list moves it to the [trash](#the-trash) with its tasks and
sub-lists; the default list cannot be deleted. These are the same rules the other
clients apply, because core decides them.

Then tasks:

```bash
sealbook tasks add --title "Pay rent" --due 2026-11-20 --priority high --tag home
sealbook tasks add --title "Call back" --list Work --due 2026-11-12T09:00
sealbook tasks add --title "Check the meter" --parent <uuid>
sealbook tasks add --title "Stand-up" --due 2026-11-12T09:00 --repeat "weekly;on=thu"
sealbook tasks update --id <uuid> --priority low --clear-notes
sealbook tasks done --id <uuid>
sealbook tasks reopen --id <uuid>
sealbook tasks move --id <uuid> --parent <uuid>
sealbook tasks move --id <uuid> --top
sealbook tasks move --id <uuid> --to-list Work
sealbook tasks delete --id <uuid>
```

`--due` takes `YYYY-MM-DD`, `today`, `tomorrow`, or a time as
`YYYY-MM-DDTHH:MM`. A time is read in this machine's time zone (add `Z` or an
offset to give another) and stored as UTC, so every client shows it in its own.
`--priority` is `low`, `medium`, `high` or a number from 1.

`--repeat` starts with `daily`, `weekly`, `monthly` or `yearly`, then any of
`;every=N`, `;on=mon,thu` (weekly), `;day=15` (monthly), `;until=YYYY-MM-DD` or
`;count=N`. A repeating task needs a due date. Rules that name "the second
Friday" can be read and kept but not set from here.

`update` changes only what you pass. `--clear-notes`, `--clear-due`,
`--clear-priority`, `--clear-tags` and `--clear-repeat` remove a field; `--tag`
(repeat for more) replaces the tags. Fields this build does not know are kept.
Moving a task to another list takes its subtasks along and takes it out from
under its parent.

`done` does what ticking does in the other clients. A repeating task stays open
and moves to its next date, reopening any subtasks it had finished; anything
else is marked done. `delete` moves a task to the [trash](#the-trash) with its
subtasks. A move that would put a task inside itself is refused.

Reading them back:

```bash
sealbook tasks list
sealbook tasks list --list Work --all
sealbook tasks show --id <uuid>
sealbook tasks agenda
```

`list` shows open tasks, soonest due first, then highest priority, with each
subtask under its parent; a finished parent is kept while it has open subtasks.
`--all` adds done tasks. `agenda` groups open tasks into overdue, today,
tomorrow, the next five days, later and no date, plus what was finished today.

Import and export use the same task file as the other clients:

```bash
sealbook tasks export --out tasks.json
sealbook tasks export --list Work
sealbook tasks import --file tasks.json
sealbook tasks import --file tasks.json --list Work
sealbook tasks import --file tasks.json --new-list "From the old app"
```

An import writes new tasks, with new ids, into one list, keeping subtasks under
their parents. It also reads a plain JSON array of tasks. Entries with no title
are skipped and counted.

## The trash

Every `delete` (and `calendar remove`) moves the item to the trash, with
everything inside it, rather than removing it. Add `--forever` to delete for
good instead; `calendar remove --forever` also needs `--yes`.

```bash
sealbook trash list
sealbook trash restore --id <uuid>
sealbook trash purge --id <uuid>
sealbook trash empty --yes
sealbook trash expire
```

`list` shows what is in the trash, newest first, with how many items each one
took with it and how many days are left. `restore` brings an item back, into
the default container if the one it came from is still in the trash. `purge`
and `empty` delete for good, everything inside included. `expire` deletes what
has been in the trash for more than 30 days, which the other clients also do
once a day. Search leaves out everything in the trash.

## Search

```bash
sealbook search basil
sealbook search "pine nuts" --kind note --kind task
sealbook search lovelace --limit 3
```

One query looks across contacts, events, notes, bookmarks and tasks, and also
Drive files by name and Messages conversations by title or person. `--kind`
takes `contact`, `event`, `note`, `bookmark`, `task`, `file` or `chat`. Every word
must be found, case and accents are ignored, and a hit in a title ranks before
one in a tag or address, which ranks before one in the body. Each hit prints its
kind, id and title, with the notebook, list or collection in brackets and, for a
body hit, the text around it. `--limit` is per kind and defaults to 5.

It searches what the other clients' search does. Finished tasks, archived
contacts, and anything in an archived address book, calendar, notebook, task
list or collection are left out, as are the trash and any feature you have
switched off. A container hidden from the overviews still has its contents
searched.

## Attachments

Files go on a contact (any file) or a note (photos only, as in the other clients):

```bash
sealbook attach add --to <contact-or-note-id> --file scan.pdf
sealbook attach list
sealbook attach list --to <id>
sealbook attach get --id <attachment-id> --out scan.pdf
sealbook attach get --id <attachment-id> --out -   # to stdout
sealbook attach rm --id <attachment-id>
sealbook attach sweep --dry-run
sealbook attach sweep
```

The file is cut into chunks, each sealed on this machine before it is sent, so
the server holds only ciphertext. The key and hash stay inside the note or
contact, which is itself sealed. `get` checks what came back against that hash
and refuses a file that does not match.

- **Notes.** `add` also puts `![name](attachment:id)` at the end of the body.
  That line is how a note shows a photo, and the other clients drop a photo whose
  line is gone. `rm` takes the line out again. A file that is not an image is
  refused for a note; put it on a contact.
- **`add --name`** stores the file under a name other than its own.
- **`get` without `--out`** writes the attachment's name in the current
  directory and refuses to replace a file that is already there.
- **`rm`** updates the note or contact first and deletes the stored file after,
  so a failure leaves an orphan rather than a dangling reference.
- **`sweep`** deletes stored attachments that nothing in the vault refers to,
  and that are older than the server's grace period, so an upload in progress is
  safe. `--dry-run` lists them without deleting.
- Size is limited by the protocol; `add` says so before uploading anything.

## Settings

```bash
sealbook settings show
sealbook settings feature tasks off
sealbook settings feature tasks on
```

`feature` takes `contacts`, `calendar`, `notes`, `bookmarks`, `tasks`, `drive` or
`chats` (Messages). Switching one off hides it in the other clients; nothing is
deleted. The last
feature left on cannot be switched off. Settings written by a newer app, and the
name, contact mode and accent colour, are kept as they were.

The CLI does not hide a feature that is off. A command for it prints a note on
stderr and runs anyway, because the data is yours either way.

## Backing up the whole account

`export` writes everything this device can read to one JSON file, the same
format the other clients export. `import` writes such a file
back:

```bash
sealbook export --out sealbook-backup.json
sealbook import --file sealbook-backup.json
sealbook import --file sealbook-backup.json --overwrite
```

The file is plaintext: everything the vault protects is readable in it. It is
written readable only by you, and belongs somewhere encrypted. If this device
cannot read some objects, `export` says how many are missing from the file.

Ids come from the file, so importing into the account it came from restores
rather than duplicates. An object the vault already holds is left alone unless
you pass `--overwrite`, and `import` says how many it left.

## Scripting

A worked example. Add every contact in a CSV, then list them:

```bash
read -rs SEALBOOK_PASSWORD && export SEALBOOK_PASSWORD
export SEALBOOK_SERVER=https://sealbook.lan:8443

sealbook --server "$SEALBOOK_SERVER" contacts import --file contacts.csv
sealbook --server "$SEALBOOK_SERVER" contacts list
```

Worth knowing before you build on this:

- **Run commands one after another, not in parallel.** Each one writes the state
  file when it finishes, and two at once will tread on each other.
- **Every command signs in separately**, and the server allows 5 sign-ins a minute
  for one account from one address. A loop that runs `contacts put` for each row
  is refused after the fifth. Put the rows in a file and use `contacts import`,
  `calendar import` or `notes import`, which sign in once.
- **Output is plain text, not JSON.** `list` prints an id and then the record. If
  you are parsing it, parse the id and be prepared for the format to change.
- Commands exit non-zero on failure, so `set -e` behaves as you would expect.

## When something fails

See [Troubleshooting](Troubleshooting). The two most common are a certificate
the client cannot verify and a server address the certificate does not cover.
