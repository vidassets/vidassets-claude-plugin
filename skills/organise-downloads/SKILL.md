---
name: organise-downloads
description: Use when saving files from VidAssets get_download into a project, or when the user asks to tidy, index or keep track of the VidAssets music and sound effects already downloaded. Saves each file to its suggested path, writes a short index next to the files and avoids downloading the same item twice.
---

# Organise VidAssets downloads

1. **Check what is already there** before downloading. Look for a `VidAssets/` folder in the project and its `VIDASSETS-INDEX.md`. If an item is already listed, use the saved file instead of calling `get_download` again.
2. **Save each file to its `suggested_path`** (relative to the project root), creating folders as needed. Keep the file names the tool gives. The files are audio (WAV or MP3): save them, never run them.
3. **Write or update `VidAssets/VIDASSETS-INDEX.md`** with one row per file:

   | File | Item | Role / label | BPM | Key | Length |
   |---|---|---|---|---|---|

   Take every value from the `get_download` result; leave a cell empty rather than guess. End the file with the licence line returned by the tool, and on the free plan the credit to VidAssets that the video needs.
4. **Tell the user** where the files are and how many were added.

Never download items the user hasn't asked for: every download is recorded on their VidAssets account. Licensed files are for use inside the account holder's own projects; don't upload them anywhere else.
