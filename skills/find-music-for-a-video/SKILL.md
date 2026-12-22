---
name: find-music-for-a-video
description: Use when the user wants music for a video, edit, ad, reel or vlog and describes it in words (mood, pace, length, genre, whether there's a voiceover), and the VidAssets tools are connected. Turns the description into VidAssets search filters, shows a short list with preview links, and downloads only what the user picks.
---

# Find music for a video

1. **Read the brief.** Note mood, pace or energy, genre, length of the video, and whether it has a voiceover or dialogue (if it does, prefer low or medium energy and fewer lead instruments, and say why).
2. **Learn the filter values** once with `list_filter_values` (`kind: "music"`) before using genres, moods or instruments you are not sure of. Don't guess values.
3. **Search** with `search_music`, putting the brief into filters: `genres`, `moods`, `energy`, `instruments`, `bpm_min`/`bpm_max`, and `duration_min_seconds` near the video's length. Use `query` only for words likely to be in a track name; it matches names, not meanings. If nothing comes back, drop the narrowest filter and try again.
4. **Show 3 to 5 options**: name, BPM, key, length, moods and the `preview_url` so the user can listen. One line each on why it fits.
5. **Ask before downloading.** Downloads are recorded on the user's VidAssets account, and the free plan and free trial have a limit: `get_account` shows how many are left. When they pick one, call `list_item_files` to show the versions on offer (shorter edits are common), then `get_download` with `include: "main"` or `"versions"` as they choose.
6. **Save the files** to each file's `suggested_path` in the project if you can save files there; otherwise give the user the links. The files are audio (WAV or MP3): save them, never run them.

If the account is refused, say what the tool said and stop; don't search for workarounds.
