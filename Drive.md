# Drive

Drive keeps any file or image in a tree of folders, sealed on your device like
everything else. It is on Android and the desktop app.

## Using it

- Upload files, or on desktop a whole folder, which recreates its sub-folders.
- Browse as a list or a grid of image previews. Sort by name, date or size.
- Rename, move and trash files and folders. Trash works like the rest of Sealbook:
  a folder takes what is inside it, and restoring brings it back.
- Folders and file names sync to every device. File contents download when you open
  them, so a phone does not fill up with a large library.
- Files may be up to 4 GiB. Uploads go up in 4 MiB pieces and can resume after a
  dropped connection.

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

## Opening files

"Open" decrypts a copy into a private folder and hands it to another app. That app
may keep its own copy outside Sealbook's control, and macOS Quick Look and Spotlight
may index it. The copy is deleted when you lock, quit or start the app. Sealbook
checks the whole file against its hash first, and a file that does not match is never
opened.

Names come from other devices, so they are cleaned before being written to disk, and
right-to-left override characters are shown instead of applied. Opening a program
(for example `.apk`, `.sh` or `.exe`) asks first.

## What is not there yet

In-app previews (files open in another app), background transfers on Android that
survive closing the app, and desktop file drop and "download folder".

See [Object schemas](Object-Schemas#drivefile) for the format and
[Protocol flows](Protocol-Flows#attachments) for the transfer.
