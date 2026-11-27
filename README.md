# Producer Companion

**[▶ Open the app](https://shoogaze.github.io/producer-companion/)**  ·  works in the browser, installs to the Home Screen

**Producer Companion** &nbsp;·&nbsp; [Sequential Companion](https://github.com/SHOOGAZE/sequential-companion) &nbsp;·&nbsp; [Patch Companion](https://github.com/SHOOGAZE/patch-companion) &nbsp;·&nbsp; [Chord Companion](https://github.com/SHOOGAZE/chord-companion)

A single-file mobile web app for electronic music producers, styled after Braun notebooks and vintage measuring instruments: monochrome, one orange lamp, IBM Plex type, a radio-dial boot screen.

<!-- Demo: in the GitHub editor, drag extras/demo.mp4 here; it is uploaded and plays inline. -->

## Features

- **Vibe**: genre, tempo, emotions and aesthetic → a track concept with harmony, structure, instruments and mixing parameters
- **Names**: stage aliases and tracklists in nine styles (Human, Clean, Factory, Ether, Bureau, Cosmos, Tape, Kaomoji, Glyphs), as a word, a pair or a code, in RU, EN, ES, DE, FR, JA, ZH or a mix of them
- **Concept**: conceptual and industrial album ideas, each line can be rolled again on its own
- **Locks**: pin the harmony, the instruments or the title in a Vibe result and regenerate the rest
- **Share and print**: every result (vibe, names, tracklist, concept) exports as a **PNG picture** (on a phone it opens the system Share sheet, on a desktop it downloads) and prints as a clean one-page A4 sheet
- **Saved**: keep any result on the device (bookmark button in the header), copy or delete it later
- **Fidget**: triple-tap the logo for one metal wheel that finds names. Spin it, the old text dissolves into signs, and the new one forms after the wheel stops; stop it with a finger and it stays half formed. Tap the window to save, hold to copy, turn back to walk the history. The centre button picks Any / Artist / Track / Album, texts come in the six interface languages
- **Installable**: add to the Home Screen and it works offline (PWA)

28 genres · interface in RU / EN / ES / DE / FR / JA · light, grey and dark skins · radio-dial boot screen with Web Audio sounds · phone, tablet and desktop layouts.

Keys: `1` `2` `3` switch modules, `G` generate, `M` toggle sound. In the fidget: `Space` spin, `←` `→` history, `C` category, `Esc` close.

## Screenshots

<p align="center">
  <img src="screenshots/01-boot.png" alt="Boot" width="23%">
  <img src="screenshots/02-vibe-result.png" alt="Vibe" width="23%">
  <img src="screenshots/03-vibe-mix.png" alt="Mix" width="23%">
  <img src="screenshots/04-names.png" alt="Names" width="23%">
</p>
<p align="center"><sub>Boot &nbsp;·&nbsp; Vibe &nbsp;·&nbsp; Mix &nbsp;·&nbsp; Names</sub></p>

<p align="center">
  <img src="screenshots/05-concept.png" alt="Concept" width="23%">
  <img src="screenshots/06-dark-dubstep.png" alt="Dark skin" width="23%">
  <img src="screenshots/07-vibe-locks.png" alt="Locks" width="23%">
  <img src="screenshots/11-fidget.png" alt="Fidget" width="23%">
</p>
<p align="center"><sub>Concept &nbsp;·&nbsp; Dark skin &nbsp;·&nbsp; Locks &nbsp;·&nbsp; Fidget</sub></p>

### Share as a picture, print on A4

<p align="center">
  <img src="screenshots/09-share-png.png" alt="Shared PNG" width="24%">
  <img src="screenshots/10-print-a4.png" alt="A4 print" width="40%">
</p>

### Desktop and tablet

<p align="center">
  <img src="screenshots/08-desktop-vibe.png" alt="Desktop" width="65%">
  <img src="screenshots/12-tablet.png" alt="Tablet" width="29%">
</p>

## The Companion family

Four single-file apps in one design language. Each answers one question about a track and works on its own.

| App | Question | What it does | Live |
|---|---|---|---|
| **Producer Companion** (this one) | What is the track? | genre, tempo and mood → concept, structure, names | [open](https://shoogaze.github.io/producer-companion/) |
| [Sequential Companion](https://github.com/SHOOGAZE/sequential-companion) | What is the beat? | pattern cards for 16-step sequencers | [open](https://shoogaze.github.io/sequential-companion/) |
| [Patch Companion](https://github.com/SHOOGAZE/patch-companion) | What is the sound? | knob-position cards for 50 hardware synths | [open](https://shoogaze.github.io/patch-companion/) |
| [Chord Companion](https://github.com/SHOOGAZE/chord-companion) | What are the chords? | chord and harmony teacher to keep next to a synth | [open](https://shoogaze.github.io/chord-companion/) |

### How they link

Every app has a row at the bottom, `PRODUCER · SEQUENTIAL · PATCH · CHORD`. Following it carries the current choice along:

| From | To Producer | To Sequential | To Patch | To Chord |
|---|---|---|---|---|
| **Producer** | — | genre | mood, sound type | genre, tempo, key, mode |
| **Sequential** | genre, tempo | — | mood, sound type | genre, tempo |
| **Patch** | — | — | — | sound type |
| **Chord** | progression's genre, tempo | progression's genre | mood or sound type | — |

Chord sends this from its Harmony screen (the sound type from the Synthesis lab). A dash means the app simply opens.

## Run

Live build: https://shoogaze.github.io/producer-companion/

Open `index.html` in a browser. No build step. For GitHub Pages: Settings → Pages → deploy from branch `main`, root.

**Install on iPhone:** open the site in Safari → Share → Add to Home Screen. It then runs full-screen and offline. Keep `manifest.webmanifest`, `sw.js` and the `icons/` folder next to `index.html`.

## License

[MIT](LICENSE) © 2026 Kirill Kinderhart
