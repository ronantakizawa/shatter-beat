# Shatter — Breakcore Beat

A breakcore beat built around chopped amen breaks, reese bass, and layered atmosphere.

## Config

| Parameter | Value |
|-----------|-------|
| Key | D minor |
| BPM | 170 |
| Bars | 72 (~1:43) |
| Target LUFS | -12 |
| Chord Progression | Dm (i) → Bb (VI), 2-bar loop |

## Song Structure

| Section | Bars | Description |
|---------|------|-------------|
| Intro | 0-7 | Organ pad + ghost hats + arp + noise |
| Build | 8-15 | Standard amen loop enters, bass creeps in, riser |
| Drop 1 | 16-31 | Chopped amen, reese bass, melody, vocal chops |
| Break | 32-39 | Pad + ambient vocal, downlifter, breathing room |
| Drop 2 | 40-55 | Different amen rearrangement, more stutters, vocal chops |
| Outro | 56-71 | Amen fades to kick+snare only, pad swells, fadeout |

## Sound Layers (10 stems)

| # | Layer | Source | Sections Active |
|---|-------|--------|-----------------|
| 1 | Amen breaks | Pre-chopped 170bpm slices (JSON slice map) | All (varies) |
| 2 | Reese bass | FAUST (2x detuned saws + LPF + distortion) | Build, Drop 1, Drop 2 |
| 3 | Sub sine | FAUST (pure sine, LPF 120Hz) | Build, Drop 1, Drop 2 |
| 4 | Organ pad | FAUST (additive sine harmonics, rotary LFO) | All |
| 5 | FM bell arp | FAUST (FM synthesis, short decay) | Intro, Build, Break, Outro |
| 6 | Melody | Sample-based (SampleSelector, D minor) | Drop 1, Drop 2 |
| 7 | Vocal chops | La La Vox loop + Yah chant stabs + Uncertain Vox | Drops + Break |
| 8 | Atmosphere | White noise + risers + impacts + downlifter | All (varies) |
| 9 | Texture drone | Endjinn soundscape loop | All |
| 10 | Transition FX | Reverse amen tails + accelerating snare rolls | Before drops |

## Mix Profile

| Stem | Coefficient | Stereo |
|------|-------------|--------|
| Amen breaks | 0.70 | Widen 16ms |
| Reese bass | 0.50 | Center |
| Sub sine | 0.30 | Center |
| Organ pad | 0.25 | Widen 22ms |
| FM bell arp | 0.20 | Widen 18ms |
| Melody | 0.18 | Widen 14ms |
| Vocal chops | 0.22 | Widen 16ms |
| Atmosphere | 0.15 | Widen 24ms |
| Texture drone | 0.12 | Widen 26ms |
| Transition FX | 0.45 | Center |

Master chain: HPF 28Hz, LPF 18kHz, compression, saturation (drive 3dB), LUFS normalization to -12, fade out bars 56-71.

## Amen Break Chopping

Drums are **not** MIDI-sequenced. The compose script generates `Shatter_slices.json` — a per-bar map of which amen slice to play, at what beat position, with optional stutter/reverse/pitch-shift. The render script reads this JSON and assembles the break track from 12 pre-chopped WAV slices.

Slice mapping:
- 0-1: Kicks
- 2, 6: Snares
- 3, 4, 7: Hat shuffles
- 5: Shuffle kick
- 8-11: Pitch-shifted snares (+1 to +4 semitones)

## How to Run

```bash
# Requires sample library at /Users/ronantakizawa/Documents/instruments/
cd /Users/ronantakizawa/Documents/instruments

# 1. Compose (generates MIDI stems + slice map JSON)
python compose_shatter.py

# 2. Render (assembles audio from slices + FAUST synths + samples)
python render_shatter.py
# Output: ~/Documents/Shatter_Beat/Shatter_v{N}.mp3
```

## Files

- `Shatter_FULL.mid` — full arrangement (bass + pad + melody + arp)
- `Shatter_bass.mid` — reese bass stem
- `Shatter_pad.mid` — organ pad stem
- `Shatter_melody.mid` — melody stem
- `Shatter_arp.mid` — FM bell arp stem
- `Shatter_slices.json` — amen break slice map (72 bars)

## Dependencies

See `requirements.txt`. Compose scripts and render scripts live in the [beat-production-pipeline](https://github.com/ronantakizawa/beat-production-pipeline) repo.
