# Drive

Drive keeps any file or image in a tree of folders, sealed on your device like
everything else. It is on Android and the desktop app.

## Using it

- Upload files, or a whole folder, which recreates its sub-folders and fills any
  that are there already. On desktop you can also drop files and folders onto the
  window. macOS sidecar files (`._name`, `.DS_Store`) are left out, and a notice
  says so when anything else could not be read.
- Uploading a file that its folder already holds, with the same name and
  contents, is skipped rather than stored twice.
- A file that arrives where its name is taken is kept beside the other with a
  number, as `notes (2).txt`. Nothing is replaced. This covers uploads, moves
  and restores, and folders too. Renaming an item, or making a new folder, under
  a name that is taken is refused instead.
- Browse as a list or a grid of image previews. Sort by name, date, size or kind,
  in either direction. Search the whole drive or only the current folder and
  those inside it.
- Narrow a search by type, by date last changed and by size, or use those filters
  with no search text to find files anywhere in the drive. Opening a folder clears
  them.
- Give a top-level folder a colour, which everything inside it shows, and see an
  item's properties: its size, where it is and when it changed, or what a folder
  holds in all.
- An uploaded file keeps the date its contents last changed, on Android when the
  app it was picked from gives one. Both apps show, sort and filter by that date,
  and a copy desktop saves has it too. Files stored without one go by when they
  were last renamed or moved, or else uploaded.
- Rename, move and trash files and folders. Trash works like the rest of Sealbook:
  a folder takes what is inside it, and restoring brings it back.
- Select several items to move or trash them together, or to see their total size.
  On Android, hold an item to start selecting. A move or a trip to the trash can be
  undone from the message that reports it.
- Download a whole folder, or everything selected, to a folder you choose. It keeps
  its sub-folders, and a file that fails does not stop the rest.
- On desktop, drag items between folders.
- Folders and file names sync to every device. File contents download when you open
  them, so a phone does not fill up with a large library.
- Files may be up to 4 GiB. Uploads go up in 4 MiB pieces and can resume after a
  dropped connection. Up to three files are sent at once, of which one may be
  larger than 4 MiB. Both apps show a summary of uploads in progress, with a way
  to cancel them all. An upload or download that fails stays in the list to be
  retried; a retried download goes to the place first chosen for it.

## What the server can and cannot see

It cannot see names, folders, file types or contents. Each file is sealed under its
own key, and that key sits inside your encrypted vault.

It can see:

- **How many files and folders you have**, since each is one object.
- **Roughly how big each file is**, to within a few percent for large files.
- **When files are fetched.**
- **Which files probably are images.** A small blob stored just after a large one is
  the preview.

A device you revoke keeps the keys of files it already synced. Revoking stops it
fetching more, but it does not re-encrypt files already stored.

## Viewing and opening files

Both apps show pictures and text files inside Sealbook, and go from one to the next
in the list. On Android, swipe between them. The desktop app also
plays audio and video, and its Overview has a card of recent files.

Anything else is opened in another app. "Open" decrypts a copy into a private
folder and hands it over. That app may keep its own copy outside Sealbook's
control, and macOS Quick Look and Spotlight may index it. The copy is deleted when
you lock, quit or start the app. Sealbook checks the whole file against its hash
first, and a file that does not match is never opened. On macOS a downloaded or
opened copy is marked as coming from the internet, so Gatekeeper checks it as it
would a download.

Names come from other devices, so they are cleaned before being written to disk, and
right-to-left override characters are shown instead of applied. Opening a program
(for example `.apk`, `.sh` or `.exe`) asks first.

## Opening files offline

Both apps keep the files you open or download, still encrypted, so they can open
them again without the server. A green arrow in a circle marks these files in the
list and the grid, and Properties shows **Offline: Available**.

Desktop keeps up to 1 GiB and Android up to 512 MiB. The files used longest ago are
dropped first, so a mark can go away. A file you uploaded is marked once you have
opened it on this device. On Android, locking the app keeps these files and signing
out deletes them.

## Messages media

When [Messages](Messages) is on, Drive also shows a read-only **Messages** folder
holding the pictures and files of imported conversations, one sub-folder per
conversation. It is a view, not a copy: it takes no space, and **Copy to Drive**
makes an ordinary Drive file of one item.

## What is not there yet

Background transfers on Android that survive closing the app, and audio and
video playback on Android.

See [Object schemas](Object-Schemas#drivefile) for the format and
[Protocol flows](Protocol-Flows#attachments) for the transfer.
