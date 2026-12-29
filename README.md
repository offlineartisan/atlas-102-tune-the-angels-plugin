# atlas-102-tune-the-angels-plugin

**Chapel voices** · Stack four vowel registers into a choir.

![Atlas 102 Chapel voices Deco Cabinet CLAP editor with Vowel, Blend, Scatter and Room controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [mtyas/tune-the-angels-plugin](https://github.com/mtyas/tune-the-angels-plugin) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Deco Cabinet UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Physically modeled 4-voice SATB choir that sings typed lyrics & vowels from MIDI with zero samples

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-102-tune-the-angels-plugin/releases) page:

- **Linux (`x86_64`)**: `atlas-102-tune-the-angels-plugin-linux-x86_64.clap.tar.gz` — extract `atlas-102-tune-the-angels-plugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-102-tune-the-angels-plugin-macos-arm64.clap.tar.gz` — extract `atlas-102-tune-the-angels-plugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Deco Cabinet** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
