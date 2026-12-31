# M462B Parametric EQ: plugin

The Ward-Beck M462B Parametric EQ (1974|7) as a **VST3 / CLAP plugin** with its front panel, and as the
DSP the **Ward-Beck Audio Tap** runs as an insert.

Manual: [MANUAL.md](MANUAL.md) — the panel, every control, signal flow. Tests: [TEST.md](TEST.md).

**Download** the VST3 / CLAP for Windows, macOS and Linux from this repo's [releases](https://github.com/WardBeckSystems/MODULES.FILTERS.M462B-Equalizer-Module/releases/latest). All Ward-Beck plugins: [Ward-Beck Plugin Core](https://github.com/WardBeckSystems/Ward-Beck-Plugin-Core#plugins).

Each running instance checks in with a Ward-Beck Audio Tap on the same computer, so that the Tap can list it: every
30 seconds it posts to `http://127.0.0.1:8467/api/daw` the module, its name, the program that loaded it, the plugin format,
the version and an instance identifier (process number, a counter and the start time). The request goes to this computer
only; with no Tap running it is ignored. This is not in the 26.12.22 release.

| Band | Frequency | Gain | Q |
|---|---|---|---|
| HF (red) | 3 … 16 kHz shelf | ±14 dB | |
| HMF (amber) | 800 Hz … 8 kHz bell | ±14 dB | 0.5 … 3 |
| LMF (yellow) | 150 Hz … 2 kHz bell | ±14 dB | 0.5 … 3 |
| LF (green) | 30 … 400 Hz shelf | ±14 dB | |

EQ IN at the foot (out = straight through). The class-A output driver adds a light, fixed saturation.

```bash
cargo xtask bundle wbs-m462b --release
cargo run --release --features standalone --bin wbs-m462b-standalone
cargo test --locked --no-default-features    # the DSP's tests, as the release runs them (all tests: TEST.md)
```

**Sources.** Signal path ported from the WBS VST suite (`M462B_Parametric_EQ`); panel positions from the suite's
layout, which follows the M462B photo (M462B.jpg).

Copyright (c) 2016 Tony Kuzub, contributor and maintainer (i@like.audio). Licensed under the Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0). Ward-Beck Systems is a trademark (Ward-Beck.com - Ward-Beck.ca).
