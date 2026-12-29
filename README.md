# atlas-045-delayarchitect

**Tap blueprint** · Position and level individual delay taps.

![Atlas 045 Tap blueprint CLAP editor with Span, Spread, Regen and Blend controls](docs/screenshot.png)

[More in Delay and echo](https://github.com/offlineartisan/gedk-atlas#delay-and-echo) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jpcima/DelayArchitect](https://github.com/jpcima/DelayArchitect) (BSD-2-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Visual musical editor for multi-tap delays

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-045-delayarchitect/releases) page:

- **Linux (`x86_64`)**: `atlas-045-delayarchitect-linux-x86_64.clap.tar.gz` — extract `atlas-045-delayarchitect.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-045-delayarchitect-macos-arm64.clap.tar.gz` — extract `atlas-045-delayarchitect.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=45 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_045_delayarchitect.so` to `atlas-045-delayarchitect.clap`.
On macOS, package `target/release/libatlas_045_delayarchitect.dylib` into `atlas-045-delayarchitect.clap/Contents/MacOS/atlas-045-delayarchitect`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
