---
name: stems-in-key
description: Use when the user wants VidAssets music or loops that fit a given musical key and tempo, wants separate stems (drums, bass, melody, vocals) of a track, or wants to build a music bed from parts that mix together. Finds key-compatible tracks or musical elements, lists their stems and downloads only the parts asked for.
---

# Stems and parts in key

1. **Pin down key and tempo.** Ask for them if missing, or take them from a track the user already has (`list_item_files` returns an item's BPM and key).
2. **Search for parts that mix.**
   - Whole tracks with stems: `search_music` with `compatible_with_key`, `bpm_min`/`bpm_max` a few BPM either side, and `has_stems: true`.
   - Loops and one-shots: `search_musical_elements` with `compatible_with_key`, the BPM range and `element_types` (Chords, Bass, Percussion, ...).
   `compatible_with_key` also returns the relative major/minor and neighbouring keys; say which key each result is in.
3. **Show the options** with BPM, key and `preview_url`, and let the user choose.
4. **List the stems** of a chosen track with `list_item_files` (`kind: "music"`), and show their names before downloading.
5. **Download only the parts asked for**: `get_download` with `include: "stems"` and `stems: ["drums", "bass"]` (names are matched by "contains"). If none match, the tool lists the track's real stem names; offer those.
6. **Place them together.** All stems of one track start at the same point: stack them from the same timeline position, never offset one stem on its own. Save each file to its `suggested_path` if you can save files there; otherwise give the user the links.

Downloads are recorded on the user's account, so confirm the selection before calling `get_download`. The free plan and free trial have a limit; `get_account` shows how many downloads are left.
