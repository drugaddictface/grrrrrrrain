# Grrrrrrain (v. 0.1)

A browser-based granular synthesizer built with the Web Audio API.
No build step, no dependencies — one HTML file.

## Live Demo

https://<your-username>.github.io/<your-repo>/

## Features

- Granular engine: grain size, density, position, jitter, pitch, pan, window shape, overlap, direction, spawn mode, grain count, freeze
- Playback: auto-scan, scrubbing on waveform, time stretch, playback rate
- Effects: filter, reverb, delay, chorus, distortion, 3-band EQ, compressor, limiter, stereo width
- Modulation: LFO (position, pitch, pan, density, grain size, cutoff), random modulation, master ADSR
- Output: master gain, stereo/mono, offline WAV export (16/24-bit, 44.1/48/96 kHz)
- Presets: save/load in localStorage, export/import JSON, randomize, A/B compare
- MIDI Learn: Web MIDI (Chrome/Edge)
- Built-in documentation page

## Quick Start

1. Download `index.html` (or clone the repo).
2. Open it in Chrome or Edge.
3. Drop an audio file onto the drop zone, or click to browse.
4. Press **Play** and adjust parameters.
5. Use **Export WAV** for offline render.

No installation, no server required. Everything runs locally in the browser.

## Supported Audio Formats

- WAV (8/16/24/32-bit PCM, 32-bit float, 1–8 channels)
- MP3, M4A, OGG, FLAC — whatever the browser can decode

WAV files with non-standard sample rates are resampled to at least 8 kHz automatically.

## Interface

The UI is split into pages:

| Page | Purpose |
|---|---|
| Core | File loading, waveform, granular core parameters |
| Playback | Transport, auto-scan, time stretch, playback rate |
| Effects | Filter, reverb, delay, chorus, distortion, EQ, compressor, limiter, stereo width |
| Modulation | LFO, random modulation, master envelope |
| Output | Master gain, output mode, WAV export, MIDI |
| Presets | Save/load presets, JSON import/export, randomize, A/B |
| Docs | Built-in documentation |

## Parameters

### Granular Core

| Parameter | Range | Description |
|---|---|---|
| Grain Size | 5–200 ms | Length of one grain window |
| Density | 1–120 /s | Grains per second |
| Position | 0–100% | Playhead position in the buffer |
| Position Jitter | 0–50% | Random offset per grain |
| Pitch | -24..+24 st | Transposition in semitones |
| Pitch Jitter | 0–12 st | Random pitch spread per grain |
| Pan | -1..+1 | Stereo position |
| Window Shape | Linear / Hann / Triangular | Grain envelope |
| Overlap | 0.25–4 x | Grain overlap multiplier |
| Direction | Forward / Reverse / Random | Grain read direction |
| Spawn Mode | Regular / Random / Poisson | Grain scheduling |
| Grain Count | 4–256 | Max active grains |
| Freeze | on/off | Hold position, grains continue |
| Buffer Loop | on/off | Loop the buffer |

### Playback

| Parameter | Range | Description |
|---|---|---|
| Time Stretch | 0.25–4 x | Grain timing scale |
| Playback Rate | 0.25–4 x | Read speed (affects pitch) |
| Auto-Scan | on/off | Slowly move position across the file |
| Scan Speed | 1–60 s | Seconds per full pass |

### Effects

| Parameter | Range | Description |
|---|---|---|
| Filter Type | Lowpass / Highpass / Bandpass | Filter mode |
| Cutoff | 100–20000 Hz | Filter cutoff |
| Resonance | 0.1–20 | Filter Q |
| Reverb Mix | 0–100% | Wet/dry mix |
| Reverb Size | 0.2–6 s | Impulse length |
| Pre-delay | 0–150 ms | Delay before reverb |
| Delay Mix | 0–100% | Delay wet level |
| Delay Time | 20–1000 ms | Delay time |
| Delay Feedback | 0–90% | Delay feedback |
| Chorus Mix / Rate / Depth | 0–100% / 0.1–10 Hz / 0.1–20 ms | Chorus parameters |
| Distortion Mix / Drive | 0–100% / 0.1–50 | Waveshaper distortion |
| EQ Low / Mid / High | -12..+12 dB | 3-band EQ |
| Compressor | Threshold / Ratio / Attack / Release | Dynamics |
| Limiter | on/off | Peak limiter |
| Stereo Width | 0–200% | Stereo image width |

### Modulation

| Parameter | Range | Description |
|---|---|---|
| LFO Enable | on/off | Enable LFO |
| LFO Target | Position / Pitch / Pan / Density / Grain Size / Cutoff | Modulation target |
| LFO Waveform | Sine / Triangle / Saw / Square | LFO shape |
| LFO Rate | 0.05–20 Hz | LFO frequency |
| LFO Depth | 0–100% | Modulation depth |
| Random Modulation | Enable / Amount / Rate | Random parameter modulation |
| Envelope | Attack / Decay / Sustain / Release | Master ADSR |

### Output

| Parameter | Range | Description |
|---|---|---|
| Master Gain | 0–100% | Output level |
| Output Mode | Stereo / Mono | Channel mode |
| Sample Rate | 44.1 / 48 / 96 kHz | WAV export rate |
| Bit Depth | 16 / 24-bit | WAV export depth |
| Duration | 1–30 s | Offline render length |
| Export WAV | button | Offline render to WAV |
| MIDI Learn | on/off | Web MIDI (Chrome/Edge) |

## Keyboard & Mouse

- **Click / drag waveform** — scrub position
- **Play / Stop** — transport
- **Export WAV** — offline render
- **MIDI Learn** — CC1 = Position, CC2 = Pitch, CC3 = Density, CC4 = Cutoff (Chrome/Edge)

## WAV Export

The export uses `OfflineAudioContext` — it renders faster than realtime.
The current parameter state is used. Output is standard PCM WAV (16 or 24-bit, 44.1/48/96 kHz, stereo or mono).

## Presets

- **Save Preset** — stores current parameters in `localStorage`
- **Export JSON** — downloads a `.json` preset file
- **Import JSON** — loads a preset from a file
- **Randomize** — randomizes all parameters
- **Store A / B** — stores two parameter sets for comparison
- **Reset All** — resets to defaults

Presets are stored under the key `granular.presets.v1` in `localStorage`.

## Browser Support

| Browser | Status |
|---|---|
| Chrome / Edge | Full support (including Web MIDI) |
| Safari | Audio works; Web MIDI not supported |
| Firefox | Audio works; Web MIDI partial |

## Known Limitations

- Chorus parameters are present in the UI but the chorus audio chain is not connected yet.
- Master ADSR parameters are present but not wired into the master gain.
- Random Modulation parameters are present but not wired into the audio engine.
- Time Stretch currently scales `playbackRate` together with Playback Rate (not independent).
- Buffer Loop toggle does not change behavior (position is already bounded).
- Reverse direction uses negative `playbackRate` (works in Chrome, may be unstable in Safari).
- Stereo Width uses simple channel scaling, not true mid/side.
- MIDI Learn uses fixed CC mappings (CC1–CC4), not per-parameter learn.
- Reverb Pre-delay is not connected to the audio chain.
- LFO with target "Filter Cutoff" does not affect the filter.

## Troubleshooting

### "Decode failed" on WAV

The app tries `decodeAudioData` first. If it fails and the file is a WAV, a manual WAV parser is used (8/16/24/32-bit PCM, 32-bit float, 1–8 channels). If the error persists, the alert shows a specific reason, e.g.:

- `WAV: unsupported format 2` — ADPCM or other compressed WAV
- `WAV: unsupported bit depth` — unsupported bit depth
- `Not a WAV file` — file is not RIFF/WAVE

For compressed WAV, convert to PCM first:

```bash
ffmpeg -i input.wav -ar 44100 -ac 2 -sample_fmt s16 output.wav
