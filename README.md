# Random Music Generator

A single-file, browser-based procedural music generator. Pick a musical style, tweak the settings, and generate a randomized track — then export it as WAV audio or as a Standard MIDI File.

**Author:** KimiNoNamida

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [How to Use](#how-to-use)
- [Exported Files & Licensing](#exported-files--licensing)
- [License](#license)
- [Contributing / Code Permissions](#contributing--code-permissions)

---

## Overview

`index.html` is a self-contained application — no build step, no dependencies, no server required. Open it in any modern browser and you get:

- **12 built-in musical styles** (chiptune, space ambient, retro synth, dungeon synth, happy major pop, eerie whole-tone, synthwave, trance, lo-fi chill, epic orchestral, funk, meditative drone)
- **12 scales / modes** (minor & major pentatonic, dorian, phrygian, lydian, natural minor, harmonic minor, natural major, whole tone, blues, mixolydian, locrian)
- **Editable parameters**: BPM, bar count, root note, lead/bass waveform, lead octave, note density, percussion, ambient pad layer, vibrato
- **Audio playback** via the Web Audio API
- **WAV export** (16-bit PCM, rendered offline)
- **MIDI export** (Standard MIDI File, Type 1, 4 tracks)

Everything runs locally in the browser. No data is sent anywhere.

---

## How It Works

### 1. Track generation

When you press **Random**, the generator builds a note structure using the selected style as a template and your overrides as parameters:

- **Timing** — The track is divided into 16th-note steps (`stepDur = beatDur / 4`), with `16` steps per bar. Total length is `bars × 16` steps.
- **Melody** — A random walk through the chosen scale. The generator tracks a *scale degree* and moves it by −2…+2 degrees each step, clamping to the scale range. At the start of each bar there is a 50% chance to reset to the tonic. Each step fires a note with probability equal to **Lead density**, and there is a 12% chance of an octave jump.
- **Bass** — A simpler pattern. On bar starts it plays the root (with probability **Bass density**). Styles with `bassRootOnly` add quarter-note root hits; other styles add eighth-note movement with occasional scale-degree variation. Bar-start notes are held longer (~3.5 steps) than passing notes (~1.8 steps).
- **Percussion** — A 16-step grid per bar:
  - *Kick* on steps 0 and 8 (plus an occasional ghost on step 6)
  - *Snare* on steps 4 and 12
  - *Hi-hat* on every even step with 85% probability
- **Pad layer** (optional) — A slow-attack sine drone on the 1st, 3rd and 5th scale degrees, faded in and out over the whole track.
- **Randomization** — After reading your settings, the generator applies a small random root-note offset (±2 semitones, 50% chance) and a small BPM offset (±4, 30% chance) so repeated presses produce different results.

### 2. Audio rendering

Rather than scheduling live playback, the generator renders the whole track **offline** with `OfflineAudioContext`:

- Each note gets its own `OscillatorNode` with the chosen waveform and an ADSR envelope (`attack → decay → sustain → release`) taken from the style definition.
- Vibrato is an LFO (4–6 Hz) modulating the lead oscillator's frequency by ~0.8%.
- A master low-pass filter (6–8 kHz) tames the mix, and an optional feedback delay is applied to the lead when the pad layer is enabled.
- Drums are synthesized from a white-noise buffer (snare = band-passed noise, hat = high-passed noise) and a pitch-swept sine for the kick.

The result is an `AudioBuffer` that is played back immediately and kept in memory for WAV export.

### 3. WAV export

The rendered `AudioBuffer` is encoded to a 16-bit PCM WAV file directly in JavaScript (RIFF header + interleaved samples), then offered as a download. No external libraries are used.

### 4. MIDI export

The same note structure that drove the audio render is written as a **Standard MIDI File (Type 1)** with 4 tracks:

| Track | Channel | Program | Content |
|-------|---------|---------|---------|
| 0 | — | — | Tempo + 4/4 time signature (conductor track) |
| 1 | 1 | 81 (Lead 2 sawtooth) | Melody |
| 2 | 2 | 38 (Synth Bass 1) | Bass |
| 3 | 10 (GM percussion) | — | Kick (36), Snare (38), Closed Hat (42) |

Timing uses 480 PPQ with 16th-note steps mapped to 120 ticks. The writer implements variable-length quantities by hand and emits delta-time events per track.

---

## How to Use

1. **Open `index.html`** in a modern browser (Chrome, Firefox, Edge, Safari). No installation needed.
2. **Choose a style** from the *Musical style* dropdown. The settings panel is auto-filled with that style's defaults.
3. *(Optional)* Expand **Settings** to customize:
   - **BPM** — tempo (40–220)
   - **Bars** — track length (2–32); a duration hint is shown below
   - **Scale / character** — the mode used for melody and bass
   - **Root note (MIDI)** — 36–72; 60 = middle C
   - **Lead wave / Bass wave** — square, sine, sawtooth, or triangle
   - **Lead octave** — 0–4 octaves above the root
   - **Lead density / Bass density** — probability of a note firing on each step (0.1–1.0)
   - **Percussion** — enable/disable the drum layer
   - **Ambient pad layer** — adds a slow drone and a delay effect on the lead
   - **Vibrato on lead** — adds LFO pitch modulation
4. Press **Random** to generate and play a track. The status line shows what's happening.
5. Press **Download WAV** to save the rendered audio, or **Save MIDI** to export the note data for use in a DAW.

> Tip: Pressing **Random** again re-rolls the melody, bass, and small root/BPM offsets — the same settings will never produce the exact same track twice.

---

## Exported Files & Licensing

**WAV and MIDI files produced by this generator are released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)** — you can use them for anything, including commercial projects, without attribution.

This applies **only to the generated output**, not to the generator's source code (see below).

---

## License

This project uses a **custom license**:

- ✅ **You may** use, modify, and redistribute **WAV and MIDI files created with the generator** — these are CC0.
- ❌ **You may not** use, copy, or redistribute **the source code of the program itself** (the HTML/CSS/JavaScript in `index.html`) without explicit permission.
- 📩 **Code permission requests** — if you want to use the code (in whole or in part), please open an **issue** on the repository and describe your intended use.

Copyright © KimiNoNamida. All rights reserved for the source code.

---

## Contributing / Code Permissions

Found a bug, or want to request permission to use the code? Please **open an issue** on the repository. Bug reports, style suggestions, and feature ideas are welcome — but note that any contribution to the source code remains subject to the custom license above.

---

*Made by KimiNoNamida.*
