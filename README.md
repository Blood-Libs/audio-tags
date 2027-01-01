# `audio_tags` (`Blood-Libs/audio-tags`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/audio-tags/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/audio-tags/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/audio-tags@v0.1.0 --name audio_tags`
> **Docs & Benchmarks:** [blood-libs.github.io/audio-tags/](https://blood-libs.github.io/audio-tags/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.245 ms | 0.712 ms | **Blood 2.91× faster** |
| WASM32 `Oz` gz | 18.7 KiB | 55.6 KiB | -66% |
| Native ELF / RSS | 191.1 KiB / 1848 KiB | 508.0 KiB / 2488 KiB | -62% ELF |
| LLVM Tests | 26/26 passed (1.49s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) zero-copy parser and encoder for audio file metadata across **ID3v1/v1.1/v1+**, **ID3v2.2/v2.3/v2.4**, **Vorbis Comments**, **FLAC metadata blocks**, **Ogg Opus & Ogg Vorbis**, **MP4/M4A iTunes `ilst` atoms**, and **APEv2**.

- **100% Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), operates purely over `[u8]` slices with no disk or network I/O.
- **Target Portability:** Native LLVM (`x86_64`, `aarch64`), Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Performance-First Architecture:** Zero-copy slice scanning, SIMD-accelerated NUL and `0xFF` unsync scanning (`std.bytes.find_byte`), SWAR/SIMD ASCII fast-path Latin-1 decoding into Blood's 23-byte inline SSO `str`, stack-allocated ASCII UTF-16 SSO fast path, single-register `u32` ID3v2 frame ID dispatch, and configurable anti-DoS `ParseLimits`.

## Installation

Add `audio_tags` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "audio_tags", git: "https://github.com/Blood-Libs/audio-tags", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Examples

### Auto-detect & Read Any Format (`read_metadata`)

```blood
let meta: audio_tags.AudioMetadata = audio_tags.read_metadata(file_bytes)?
let title: Option<str> = meta.title
let artist: Option<str> = meta.artist
let track: Option<u32> = meta.track
```

### Build, Encode & Parse an ID3v2.4 Tag

```blood
let tag: audio_tags.Id3v2Tag = audio_tags.Id3v2Tag.new(.V24)
tag.set_text("TIT2", "Starlight Horizon")
tag.set_text("TPE1", "Nova Pulse")
tag.set_text("TALB", "Neon Dreams")
tag.set_text("TRCK", "3/12")
tag.set_text("TCON", "(147)Retrowave")

let bytes: Vec<u8> = audio_tags.encode_id3v2(tag, .V24)?
let parsed: audio_tags.Id3v2Tag = audio_tags.parse_id3v2(bytes.view_of())?
assert parsed.title() == .Some("Starlight Horizon")
assert parsed.genre_parsed() == .Some("SynthPop Retrowave")
assert parsed.track() == .Some(3u32)
assert parsed.total_tracks() == .Some(12u32)
```

### Parse FLAC, Ogg Opus, MP4/M4A, or APEv2 Directly

```blood
let flac: audio_tags.FlacMetadata = audio_tags.parse_flac(flac_bytes)?
let ogg: audio_tags.OggMetadata = audio_tags.parse_ogg_tags(opus_bytes)?
let mp4: audio_tags.Mp4Tags = audio_tags.parse_mp4_tags(m4a_bytes)?
let ape: audio_tags.ApeTag = audio_tags.parse_apev2(ape_bytes)?
let v1: audio_tags.Id3v1Tag = audio_tags.parse_id3v1(mp3_bytes)?
```

## Coverage & Parity Matrix

| Format / Feature | `audio_tags` (`v0.1.0`) | `polyfloyd/rust-id3` (`1.16.3`) |
|---|---|---|
| ID3v1 / ID3v1.1 + `TAG+` extended | Parse + Encode, full 192 Winamp genres | Parse (148 genres) |
| ID3v2.2 / v2.3 / v2.4 headers & synchsafe | Parse + Encode (extended header, footer) | Parse + Encode |
| Unsynchronisation (`0xFF 0x00`) | Tag-level (v2.2/v2.3) + per-frame (v2.4), zero-copy fast path | Tag-level + per-frame |
| Encodings (Latin-1, UTF-16 BOM LE/BE, UTF-16BE, UTF-8) | All 4 with surrogate validation + SSO fast path | All 4 |
| Text frames + v2.2 3-char mapping + v2.4 NUL multi-value + `TCON` | Full (62 v2.2 mappings + `parse_tcon`) | Full |
| `TXXX`, `COMM`, `USLT`, `WXXX`, `W*`, `APIC`/`PIC`, `POPM`, `PRIV`, `UFID`, `CHAP`, `CTOC`, `Unknown` | Parse + Encode | Parse + Encode |
| Compressed ID3v2 frames (`zlib`) / `GEOB` / `SYLT` / `MLLT` / `IPLS` | Returns `UnsupportedFeature` / `Unknown` | Supported (`flate2`) |
| WAV / AIFF RIFF chunk wrappers | Not yet (Phase 2) | Supported |
| Vorbis Comments (`KEY=VALUE` case-insensitive) | Parse + Encode | N/A |
| FLAC (`STREAMINFO`, `VORBIS_COMMENT`, `PICTURE`, `SEEKTABLE`, `CUESHEET`, `PADDING`) | Parse + Encode | N/A |
| Ogg Opus (`OpusHead`/`OpusTags`) & Ogg Vorbis (`\x01vorbis`/`\x03vorbis`) | Multi-page Parse + Encode (with Ogg CRC-32) | N/A |
| MP4 / M4A ISOBMFF `ilst` (`©nam`, `©ART`, `aART`, `©alb`, `©day`, `©gen`, `gnre`, `©cmt`, `trkn`, `disk`, `tmpo`, `covr`, `----`) | Parse + Encode (32-bit, 64-bit `largesize`, size-0) | N/A |
| APEv2 (`APETAGEX` header/footer, UTF-8/Binary/External, pre-ID3v1) | Parse + Encode | N/A |
| Unified auto-detecting `read_metadata` | Yes (all 7 formats) | ID3v1+ID3v2 only |

## Known Limitations

- Zlib-compressed ID3v2 frames (`flags & COMPRESSION`) and encrypted/grouped ID3v2 frames return `TagError.UnsupportedFeature` so the core stays dependency-free and fast.
- Specialized ID3v2 frames `GEOB`, `SYLT`, `MLLT`, and `IPLS`/`TIPL`/`TMCL` are preserved lossless as `FrameContent.Unknown(Vec<u8>)` in `v0.1.0`.
- WAV (`RIFF`/`WAVE`) and AIFF (`FORM`/`AIFF`) embedded `id3 ` chunks are planned for `v0.2.0`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `id3` 1.16.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`13871704256716642612`), ABBA interleaving, and `5×` liveness gates. Full harness and all 116 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 111-audio-tags Benchmark Workload (ID3v2.3 & ID3v2.4 Audio Metadata Parsing Across All Encodings & Frame Types)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.245 ms/call | 0.712 ms/call | **Blood 2.91× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1848 KiB | 2488 KiB | -26% |
| **Native ELF binary** (stripped release) | 191.1 KiB | 508.0 KiB | -62% |
| **Release build time** (cold) | 2.1s | 6.4s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.355 ms/call | 0.859 ms/call | **Blood 2.42× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 61.8 KiB / **22.0 KiB** | 230.4 KiB / 72.9 KiB | -70% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 41.7 KiB / **18.7 KiB** | 164.9 KiB / 55.6 KiB | -66% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (1.49s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.91× faster natively** (`0.245 ms` vs `0.712 ms`) and **Blood is 2.42× faster in WASM32** (-66% `Oz` gz), with `0 unsafe`, `caps: []`, -62% native ELF, and -26% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the MIT License ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream credits (`polyfloyd/rust-id3`, MIT) and open specifications.
