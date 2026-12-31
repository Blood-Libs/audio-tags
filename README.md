# `audio_tags` (`Blood-Libs/audio-tags`)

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

## License & Credits

Licensed under the MIT License ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream credits (`polyfloyd/rust-id3`, MIT) and open specifications.
