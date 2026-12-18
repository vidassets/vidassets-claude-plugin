# VidAssets for Claude

Search and download human-made, royalty-free music and sound effects from [VidAssets](https://www.vidassets.io) without leaving Claude. This plugin connects Claude to the VidAssets server at `https://www.vidassets.io/mcp` and adds skills that teach Claude good workflows: finding music from a description of your video, pulling stems that fit a key and tempo, doing a sound-effects pass over an edit, and keeping downloads organised in your project.

## What you need

A paid VidAssets plan (Creator, Pro, Team or a lifetime plan) or a purchased pack, Lifetime sound effects or Lifetime music. Free accounts can't download through this connection. Plans are described at [vidassets.io/ai](https://www.vidassets.io/ai).

## Install

In Claude Code:

```
/plugin marketplace add tilenrojko/vidassets-claude-plugin
/plugin install vidassets@vidassets
```

In Claude (web, desktop) and Cowork, install it from the plugin directory once it's listed.

## Sign in

- **Claude Code:** run `/mcp`, choose `vidassets` and sign in with your VidAssets account in the browser window that opens, then press Allow.
- **Claude and Cowork:** open the plugin page, go to Connectors and connect VidAssets.

## What's inside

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
