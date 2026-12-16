# Qingkong Trap

[简体中文](README.md) | **English**

A Ghibli-inspired side-scrolling platformer. **Eight bagua-themed stages, two boss fights, an inverted escape sequence and multiple endings** — all in pure front-end code. No install, no network required.

## Preview

![游戏画面预览](docs/preview.gif)

| Title screen | Gameplay |
| --- | --- |
| ![画面](docs/screenshot-1.webp) | ![画面](docs/screenshot-2.webp) |


## How to Run

Double-click `index.html` and open it in Edge or Chrome.

> **`index.html` must stay in the same folder as `assets`**, otherwise images and audio will not load.

To play on a phone: host the whole folder on any static web server (GitHub Pages works well) and open it in a mobile browser. Opening `index.html` directly from local storage on a phone may not be able to read `assets`.

## Controls

**Keyboard**

| Action | Keys |
| --- | --- |
| Move | ← → or A / D |
| Jump | Space / Z / K (hold for a higher jump) |
| Dash | X / J / Shift (one dash in mid-air) |
| Interact / enter door | ↑ or W |
| Confirm | Enter / Space |
| Pause | Esc / P |
| Mute | M |

**Touch**

- Bottom-left round stick: horizontal only, vertical swipes are ignored; the touch area extends beyond the visible pad
- Bottom-right "Jump" and "Dash" buttons
- In the labyrinth, "Jump" becomes "Enter" — press it at a door to go through
- During the ending, "Dash" becomes "Back to Title"
- Tap anywhere to skip cutscenes
- Volume is under "Notebook → Settings"

## Save Data

Progress is stored automatically in browser `localStorage` under the key `qingkong-trap-save-v1`. Clearing site data wipes the save; saves do not sync across browsers or machines.

## Tips

- The in-game Manual and Notebook contain the bagua clues, the hidden-ending password, and the hint about the 07:00–07:03 blue chest
- On the first playthrough, opening the blue chest at the Cloud Sea finish line between **07:00 and 07:03** yields the golden key; at any other time it yields a red key. From the second playthrough onward the blue chest always gives a red key
- Red keys are collectibles for now — they are not consumed and do not open extra doors; the red chest at the ending can be opened directly
- Some cutscenes are keyframe stills (not all videos were generated), which does not affect completion

## Technical Notes

- **Single-file core**: `index.html` inlines all HTML / CSS / JS, plus subsetted base64-embedded fonts (Ma Shan Zheng / Noto Serif SC). Zero external requests — fully playable offline
- Assets live in `assets/`: `img` for images, `audio` for m4a audio, `vid` for mp4 cutscene videos (H.264)
- Mobile support: iOS uses `apple-*` meta tags for fullscreen; Android uses the Fullscreen API plus a web manifest. Page dragging, rubber-band scrolling, long-press menus and double-tap zoom are all disabled

## Project Structure

```
qingkong-trap/
├── index.html       Game core (HTML + CSS + JS + embedded fonts)
├── README.txt       Original notes and full changelog (Chinese)
└── assets/
    ├── img/         118 image assets (scenes, characters, UI, icons)
    ├── audio/       10 audio tracks (BGM, boss themes, ending song)
    └── vid/         2 cutscene videos
```

## Changelog

Full history is in [README.txt](README.txt) (Chinese). Recent versions:

- **v1.16** (2026-12-14) Normalized all boss-room BGM loudness to about -18.5 LUFS; the moss-stone golem theme was lowered an extra 3 dB
- **v1.15** (2026-12-13) Moved the mobile secret-code input into the Notebook's "Endings" page
- **v1.14** (2026-12-13) Reaching the Ruins ending now unlocks New Game+ immediately; mobile secret code switched to typed input
- **v1.13** (2026-12-13) Raised portrait-mode buttons; fixed BGM not playing after cutscenes on iPhone
- **v1.10** (2026-12-13) Fonts fully local; asset size reduced from 40.9 MB to 25.3 MB

## License

Source code is released under the MIT License — see [LICENSE](LICENSE). Art, audio and video assets are AI-generated and included with the project.
