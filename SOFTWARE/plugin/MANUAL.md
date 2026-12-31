# M462B Parametric EQ — plugin manual

The Ward-Beck M462B (1974|7) is a 1.6 inch wide console equaliser module on the RTO-144 edge connector: a unity-gain
preamp, four summing amplifiers and 4-112 filter networks, with an INSERT switch that bypasses the equaliser. This
plugin is the M462B as a VST3 / CLAP plugin (and a standalone program) with its front panel: four sweepable bands,
the two mids with Q, into a class-A output driver. The signal path is ported from the WBS VST suite; the panel
follows the M462B photo.

## Install

Free. No key, no activation.

| Format | Linux | Windows | macOS |
|---|---|---|---|
| VST3 | `~/.vst3` | `C:\Program Files\Common Files\VST3` | `/Library/Audio/Plug-Ins/VST3` or `~/Library/Audio/Plug-Ins/VST3` |
| CLAP | `~/.clap` | `C:\Program Files\Common Files\CLAP` | `/Library/Audio/Plug-Ins/CLAP` or `~/Library/Audio/Plug-Ins/CLAP` |

Copy `wbs-m462b.vst3` and/or `wbs-m462b.clap` from the [releases](https://github.com/WardBeckSystems/MODULES.FILTERS.M462B-Equalizer-Module/releases/latest) into the folder, then rescan in the host.

Standalone: `wbs-m462b-standalone` opens the panel without a DAW. With no backend given it tries JACK first.
`--backend dummy` runs with no audio device at all; `--help` lists the backends, sample rate, period size and devices.

Build from source:

```bash
cargo xtask bundle wbs-m462b --release       # target/bundled/wbs-m462b.vst3 and wbs-m462b.clap
cargo run --release --features standalone --bin wbs-m462b-standalone
```

## The panel

![M462B panel, numbered](manual/panel.png)

The panel stands upright as in the console: WBS badge and model at the top, HF, HMF, LMF, LF downward (frequency
left, gain right), EQ IN at the foot. The WBS logo bottom right opens ward-beck.ca.

## Controls

| # | Control | Range | Default | What it does |
|---|---|---|---|---|
| 1 | HF FREQ | 3 … 16 kHz | 10.0 kHz | Turnover of the high shelf (slope 1). |
| 2 | HF GAIN | −14 … +14 dB | 0.0 dB | High shelf boost / cut. At 0 dB the band is switched out of the path. |
| 3 | HMF FREQ | 800 Hz … 8 kHz | 3.0 kHz | Centre of the upper mid bell: presence, edge, sibilance. |
| 4 | HMF GAIN | −14 … +14 dB | 0.0 dB | Upper mid boost / cut. |
| 5 | HMF Q | 0.5 … 3.00 | 1.20 | Upper mid bandwidth: 0.5 broad, 3 narrow. |
| 6 | LMF FREQ | 150 Hz … 2 kHz | 500 Hz | Centre of the lower mid bell: box, honk, body. |
| 7 | LMF GAIN | −14 … +14 dB | 0.0 dB | Lower mid boost / cut. |
| 8 | LMF Q | 0.5 … 3.00 | 1.20 | Lower mid bandwidth. |
| 9 | LF FREQ | 30 … 400 Hz | 80 Hz | Turnover of the low shelf (slope 1). |
| 10 | LF GAIN | −14 … +14 dB | 0.0 dB | Low shelf boost / cut. |
| 11 | EQ IN | in / out | in | Out = straight through, sample for sample. In = the four bands and the output driver. |

## Signal flow

```mermaid
flowchart LR
  IN[input] --> EQ{EQ IN?}
  EQ -- out --> OUT[output]
  EQ -- in --> LF[LF shelf<br/>30 … 400 Hz] --> LMF[LMF bell<br/>150 Hz … 2 kHz, Q 0.5 … 3] --> HMF[HMF bell<br/>800 Hz … 8 kHz, Q 0.5 … 3] --> HF[HF shelf<br/>3 … 16 kHz] --> DRV[class-A output driver<br/>fixed light saturation] --> OUT
```

Each band is a biquad per channel. A band at 0 dB is skipped; the output driver is not.

## Operating tips

- Knobs: drag up / down to turn, Shift while dragging for fine, scroll for 1 % steps, double-click for the default.
- EQ IN latches: a click toggles. Pressed in = on; the cap sits lower and darker. It is in by default.
- The engraved frequency figures are a guide only: the knobs' taper does not match them, and the pointer standing on
  a figure means a lower frequency than printed. Read the exact value in the host's parameter view.
- The output driver rounds peaks a little whenever EQ IN is in, even with every gain at 0 dB. Leave headroom on hot
  material, or switch EQ IN out when you want the signal untouched.
- The two mid ranges overlap from 800 Hz to 2 kHz: two narrow cuts close together, or a broad lift plus a narrow cut
  inside it.

## In the Ward-Beck Audio Tap

The same DSP (`wbs-m462b` with `default-features = false`) runs as an insert in Ward-Beck-Plugin-Core's `inserts`
crate, id `M462B`. The Tap's `/api/inserts` and the XTM's FILTERS rack (two M462Bs fill the second rack) set it by
name: `eq_in`, `lf_hz`, `lf_gain_db`, `lmf_hz`, `lmf_q`, `lmf_gain_db`, `hmf_hz`, `hmf_q`, `hmf_gain_db`, `hf_hz`,
`hf_gain_db`, each checked against the panel's range. Switching the insert off bypasses it. It has no meters.

Each running instance checks in with a Ward-Beck Audio Tap on the same computer, so that the Tap can list it: every
30 seconds it posts to `http://127.0.0.1:8467/api/daw` the module, its name, the program that loaded it, the plugin format,
the version and an instance identifier (process number, a counter and the start time). The request goes to this computer
only; with no Tap running it is ignored. This is not in the 26.12.22 release.

## Specifications

| | |
|---|---|
| Latency | 0 samples |
| Sample rates | any the host runs; filters recomputed on a rate change |
| Channels | stereo in / out, or mono in / out (the DSP itself takes up to 16) |
| Parameters | 11 (4 frequency, 4 gain, 2 Q, EQ IN) |
| Smoothing | none: coefficients change at the start of the next block |
| Formats | VST3, CLAP, standalone |
| Version | 26.12.30 |

## Troubleshooting

- **Sound changes with all gains at 0 dB.** That is the fixed output driver saturation; it has no control. Switch EQ IN out for a clean path.
- **No change in sound.** Check EQ IN is in, and that a gain knob is off 0 dB: a band at 0 dB does nothing.
- **The host does not list it.** Check the bundle is in the VST3 / CLAP folder above, then rescan.
- **Standalone will not start on Linux.** Without a JACK server, run `wbs-m462b-standalone --backend dummy` (no audio) or pick another backend from `--help`.
- **Clicks while sweeping.** Parameters are not smoothed; sweep with the material stopped, or automate slowly.

Anthony Peter Kuzub — Ward-Beck Systems is a trademark (Ward-Beck.com - Ward-Beck.ca). Licensed under the Apache License 2.0; maintainer: i@like.audio
