---
name: sound-effects-pass
description: Use when the user wants sound effects for an edit, such as whooshes for transitions, impacts on cuts, risers, UI clicks, ambience or foley for a list of moments, and the VidAssets tools are connected. Picks VidAssets sound effects by type and length for each moment, offers variants by label, and downloads them into one folder.
---

# Sound effects pass

1. **List the moments.** Get or write a short list: timecode (if known), what happens (cut, title in, impact, transition, ambience) and how long the sound should be.
2. **Learn the types** once with `list_filter_values` (`kind: "sound_effect"`).
3. **Search per moment** with `search_sound_effects`: `types` for the kind of sound, `length` (short, medium, long), and where it helps `intensity`, `timbres`, `materials` or `dynamics`. Use `query` for plain words likely in a name ("whoosh", "riser", "camera shutter").
   For a themed set, `list_collections` with `kind: "sound_effect_playlist"` and `get_collection` can be quicker.
4. **Show one or two picks per moment** with the `preview_url`. Mention when a sound has variants (`has_variants`); `list_item_files` shows them by label (dark, distant, ...).
5. **Confirm, then download** the chosen sounds in one `get_download` call (up to 10 items per call; use more calls for more). Use `include: "versions"` only when the user wants the variants too. Downloads are recorded on the user's account. The free plan and free trial have a limit: check `get_account` first, and if the list is longer than what is left, say so and let the user choose which sounds matter most.
6. **Save** every file to its `suggested_path` so they all land under one folder, and give the user the list of moment → file.
