<p align="center"><img src="https://www.vidassets.io/images/ai/banner.webp" alt="VidAssets for Claude: ask for the sound, get the files." width="100%"></p>

# VidAssets for Claude

Search and download human-made, royalty-free music and sound effects from [VidAssets](https://www.vidassets.io) without leaving Claude. Describe what your video needs in plain words: Claude searches the library by genre, mood, BPM, key and more, gives you preview links to listen to, and saves only the files you pick into your project, down to single stems.

This plugin connects Claude to the VidAssets server at `https://www.vidassets.io/mcp` and adds skills that teach Claude good workflows for video work.

<p align="center"><img src="https://www.vidassets.io/images/ai/music.webp" alt="Ask for cinematic tracks with stems in A minor, listen to the previews, and the stems are saved into your project." width="100%"></p>

## What it does

**Stems, filtered by part.** Every stem of a track comes as its own file, all starting at the same point. Ask for "just the strings and the bass" and get exactly those.

<p align="center"><img src="https://www.vidassets.io/images/ai/stems.webp" alt="A track's seven stems, with the strings and bass picked for download." width="100%"></p>

**Music that mixes with what you have.** Name a key and a tempo range, and Claude finds tracks, loops and tonal sounds in that key, its relative major or minor, and its neighbours on the circle of fifths.

<p align="center"><img src="https://www.vidassets.io/images/ai/keys.webp" alt="A key wheel with A minor selected and C major, E minor and D minor marked as compatible." width="100%"></p>

**Sound effects for every cut.** Search by type, length, intensity and character, pick alternative mixes (dark, distant and so on) by name, and hear them before anything is downloaded.

<p align="center"><img src="https://www.vidassets.io/images/ai/sfx.webp" alt="Three short whoosh sound effects with previews." width="100%"></p>

**Files ready for the edit.** Every file comes with its role (full mix, version, stem, variant), label, BPM, key and length, and a suggested folder, so Claude Code can save it into your project and place it on the timeline.

## Install

Install VidAssets from the plugin directory in Claude, Cowork or Claude Code. Setup steps for each app are at [vidassets.io/ai](https://www.vidassets.io/ai).

## Sign in

- **Claude Code:** run `/mcp`, choose `vidassets` and sign in with your VidAssets account in the browser window that opens, then press Allow.
- **Claude and Cowork:** open the plugin page, go to Connectors and connect VidAssets.

You need a VidAssets account; every plan works, the free one too.

- **Free plan:** 1 music track and 5 sound effects or musical elements a month, with a credit to VidAssets in your video.
- **Free trial:** a set number of downloads until the first payment.
- **Paid plans** (Creator, Pro, Team and the lifetime plans): the whole library, with no monthly limit.
- **Single purchases:** Lifetime music, Lifetime sound effects and sound packs include what they cover.

Ask Claude "how many downloads do I have left?" to see your allowance. Plans are described at [vidassets.io/ai](https://www.vidassets.io/ai).

## Skills

| Skill | Use it for |
|---|---|
| `find-music-for-a-video` | "Find calm acoustic music for a 45-second travel reel with a voiceover." |
| `stems-in-key` | "Get drums and bass stems from tracks that fit A minor around 90 BPM." |
| `sound-effects-pass` | "I need whooshes for 6 transitions and a deep impact on the title card." |
| `organise-downloads` | "Save what we picked into the project and write an index." |

You can also ask in your own words; Claude picks the skill that fits.

## What it sends and stores

The plugin itself runs no code. It adds the VidAssets connection and skill instructions. Claude sends your search filters and download requests to `https://www.vidassets.io/mcp`, signed in as your VidAssets account; nothing goes to any other service. **Downloads are recorded on your VidAssets account**, the same as downloads on the website. Files are saved only where you or Claude choose in your project. See the [privacy policy](https://www.vidassets.io/privacy-policy).

## Licence

Files you download are licensed to the account holder for use inside their own videos and projects. They may not be resold, shared as standalone files or used to train AI models. Full terms: [vidassets.io/license-terms](https://www.vidassets.io/license-terms).

The plugin's own files are under the MIT licence (see `LICENSE`).

## Support

hello@vidassets.io
