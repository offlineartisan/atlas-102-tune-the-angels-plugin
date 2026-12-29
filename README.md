# atlas-102-tune-the-angels-plugin

**Chapel voices** · Stack four vowel registers into a choir.

![Atlas 102 Chapel voices CLAP editor with Vowel, Blend, Scatter and Room controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [mtyas/tune-the-angels-plugin](https://github.com/mtyas/tune-the-angels-plugin) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Physically modeled 4-voice SATB choir that sings typed lyrics & vowels from MIDI with zero samples

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-102-tune-the-angels-plugin/releases) page:

- **Linux (`x86_64`)**: `atlas-102-tune-the-angels-plugin-linux-x86_64.clap.tar.gz` — extract `atlas-102-tune-the-angels-plugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-102-tune-the-angels-plugin-macos-arm64.clap.tar.gz` — extract `atlas-102-tune-the-angels-plugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=102 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_102_tune_the_angels_plugin.so` to `atlas-102-tune-the-angels-plugin.clap`.
On macOS, package `target/release/libatlas_102_tune_the_angels_plugin.dylib` into `atlas-102-tune-the-angels-plugin.clap/Contents/MacOS/atlas-102-tune-the-angels-plugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
