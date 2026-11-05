# CLI reference

`sealbook` is the command-line client. It ships in the main
[sealbook](https://github.com/silent-sphinx/sealbook) repository alongside the
server.

It is good at creating things, listing them and reading them, which makes it
useful for scripting and for checking what is really in your vault. It is a
thinner tool than the web client, and there are two places where that matters:
it cannot make a repeating calendar event itself, only import one, and editing a
contact or a note with it can throw away fields it does not know about. Both are
covered below.

## Running it

With Rust 1.88 or newer:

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

**Account commands prompt you.** `register`, `login`, `pair`, `phrase` and
`devices` ask for your password on the terminal and do not echo it.

**Data commands do not prompt.** `contacts`, `book`, `calendar`, `notes` and
`notebook` require the password in the environment, and stop with this if it is
missing:

```text
set SEALBOOK_PASSWORD to unwrap the collection key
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
recovery phrase during `recover`.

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

It prints a pairing code and a confirmation code, then waits. On a machine
already enrolled:

```bash
sealbook pair --code <pairing-code>
```

That prints a confirmation code and waits for you to type the one the new
machine shows. **Check that they match before you approve.** A pairing attempt
expires after three minutes. See [Devices and pairing](Devices-and-Pairing).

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
```

`list` shows each device's name, what kind of device it is and its id, with
this one first. `rename` without `--device-id` renames this machine; an empty
`--name ""` puts back the generated name.

Revoking rotates the vault key, re-encrypts your whole vault and issues a new
recovery phrase, so expect it to take a moment and to leave you with words to
write down.

## Contacts

Address books first:

```bash
sealbook book list
sealbook book create --name Work
```

Then contacts. `--book` takes a book name or id, and defaults to your first
book:

```bash
sealbook contacts put --name "Ada Lovelace" --email ada@example.com
sealbook contacts put --name "Grace Hopper" --book Work
sealbook contacts list
sealbook contacts list --book Work
sealbook contacts delete --id <uuid>
```

`put` prints the new contact's id, which is what the other commands want.

`contacts update` sets the name, and the email if you pass one, and keeps the
rest of the card as stored. The email replaces the card's first address and
leaves any others:

```bash
sealbook contacts update --id <uuid> --name "Ada Lovelace"
```

Import and export use the same vCard and CSV code as the web client and the
Android app. An import reports each entry it skipped and why. `--book` on an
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
sealbook calendar list
```

`--start` and `--end` are timestamps. `--calendar` takes a calendar id and
defaults to your first calendar.

`calendar add` cannot create a repeating event, and it does not set a time zone
on one. Use the web client or the Android app for those. Repeating events made
elsewhere are listed here as the single underlying event.

`calendar import` reads an `.ics` file with the same code as the web client and
the Android app, repeat rules and time zones included:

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
sealbook notebook delete --id <uuid>
```

Then notes. The body comes from `--body`, from `--file`, or from standard input:

```bash
sealbook notes add --title "Shopping" --body "Milk, bread, coffee"
sealbook notes add --title "Meeting" --file ./meeting.md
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
client, or the JSON notes export, with the same code as the web client and the
Android app. Every note goes into `--notebook`, or the default notebook, and
keeps its creation time and whether it is pinned. A note too large for one vault
object is reported as skipped:

```bash
sealbook notes import --file notes-export.md
sealbook notes import --file notes.json --notebook <uuid>
```

`notes update` replaces the title and body. Everything else the note carries,
including its place in the tree and whether it is pinned, is left alone: the CLI
writes only the keys it owns and merges them onto the stored note.

## Bookmarks

Collections first. They nest, so a collection can sit inside another one:

```bash
sealbook collection list
sealbook collection create --name "Reading list"
sealbook collection rename --id <uuid> --name Recipes
sealbook collection delete --id <uuid>
```

`collection rename` changes the name only. Where the collection sits in the tree
is set from the web client, and a rename made here leaves it where it was.

Then bookmarks. The title is optional and defaults to the address:

```bash
sealbook bookmarks add --url https://doc.rust-lang.org/book/ --title "The Book"
sealbook bookmarks add --url example.com/page
sealbook bookmarks add --url https://example.com/ --collection <uuid>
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

`bookmarks update` replaces the address and title. The notes and tags a bookmark
carries are the web client's, and an update made here leaves them as they were.

## Backing up the whole account

`export` writes everything this device can read to one JSON file, the same
format the web client and the Android app export. `import` writes such a file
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

A worked example. Add every row of a CSV as a contact:

```bash
read -rs SEALBOOK_PASSWORD && export SEALBOOK_PASSWORD
export SEALBOOK_SERVER=https://sealbook.lan:8443

tail -n +2 contacts.csv | while IFS=, read -r name email; do
  sealbook --server "$SEALBOOK_SERVER" contacts put --name "$name" --email "$email"
done
```

Worth knowing before you build on this:

- **Run commands one after another, not in parallel.** Each one writes the state
  file when it finishes, and two at once will tread on each other.
- **Every command signs in separately**, so a loop of a thousand contacts is a
  thousand sign-ins. For a bulk import, put them in a file and use
  `contacts import`, `calendar import` or `notes import`, which sign in once.
- **Output is plain text, not JSON.** `list` prints an id and then the record. If
  you are parsing it, parse the id and be prepared for the format to change.
- Commands exit non-zero on failure, so `set -e` behaves as you would expect.

## When something fails

See [Troubleshooting](Troubleshooting). The two most common are a certificate
the client cannot verify and a server address the certificate does not cover.
