# atlas-117-k5000rs

**Moving ranks** · Move a formant contour over 64 harmonics.

![Atlas 117 Moving ranks CLAP editor with Formant, Sweep, Rate and Tilt controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [zerosize-audio/k5000rs](https://github.com/zerosize-audio/k5000rs) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Kawai K5000R additive synthesizer emulator running the original hardware OS in Rust

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-117-k5000rs/releases) page:

- **Linux (`x86_64`)**: `atlas-117-k5000rs-linux-x86_64.clap.tar.gz` — extract `atlas-117-k5000rs.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-117-k5000rs-macos-arm64.clap.tar.gz` — extract `atlas-117-k5000rs.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=117 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_117_k5000rs.so` to `atlas-117-k5000rs.clap`.
On macOS, package `target/release/libatlas_117_k5000rs.dylib` into `atlas-117-k5000rs.clap/Contents/MacOS/atlas-117-k5000rs`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
