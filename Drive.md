# Drive

Drive keeps any file or image in a tree of folders, sealed on your device like
everything else. It is on Android and the desktop app.

## Using it

- Upload files, or on desktop a whole folder, which recreates its sub-folders.
  On desktop you can also drop files and folders onto the window. macOS sidecar
  files (`._name`, `.DS_Store`) are left out.
- Uploading a file that its folder already holds, with the same name and
  contents, is skipped rather than stored twice.
- Browse as a list or a grid of image previews. Sort by name, date or size. On
  desktop, search the whole drive or only the current folder.
- Rename, move and trash files and folders. Trash works like the rest of Sealbook:
  a folder takes what is inside it, and restoring brings it back.
- On desktop, select several items to move or trash them together, drag them
  between folders, give a folder a colour, see an item's properties, and
  download a whole folder.
- Folders and file names sync to every device. File contents download when you open
  them, so a phone does not fill up with a large library.
- Files may be up to 4 GiB. Uploads go up in 4 MiB pieces and can resume after a
  dropped connection. The desktop shows a summary of uploads in progress, with
  a way to cancel them all.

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

Both apps show pictures and text files inside Sealbook. The desktop app also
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
