# Third-Party Notices and Audio Metadata Specification References

`audio_tags` (`github:Blood-Libs/audio-tags`) is an independent implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk/network I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `polyfloyd/rust-id3` (`id3` crate)
- **Repository:** <https://github.com/polyfloyd/rust-id3> (subsequently moved to <https://codeberg.org/polyfloyd/rust-id3>)
- **Exact Commit Studied:** `852b353b67eff71d26c41049a66180ebf27e400e` (`Cargo.toml` version `1.16.3`)
- **Original License:** MIT License
- **Original Copyright:** Copyright (c) 2014–2017 James Hurst; Copyright (c) 2017 polyfloyd
- **Note:** `audio_tags` is a clean, independent port and multi-format extension in Blood, preserving semantic parity with `rust-id3` for ID3v1/v1.1 and ID3v2.2/v2.3/v2.4 parsing, text encodings, `TCON` expansion, synchsafe integers, unsynchronisation, and structured frame decoding.

## Open Audio Metadata Specifications Implemented

1. **ID3v1 / ID3v1.1 / ID3v1+ (`TAG` / `TAG+`)**
   - Original ID3v1 specification (Eric Kemp, 1996), ID3v1.1 track-number extension (Michael Mutschler, 1997), Enhanced TAG+ 227-byte header extension, and the complete 192-genre ID3v1 + Winamp 5.6 genre table (`0..=191`).
2. **ID3v2.2, ID3v2.3, and ID3v2.4**
   - Martin Nilsson et al., *ID3 tag version 2.2.0* (`id3v2-00`), *ID3 tag version 2.3.0* (`id3v2.3.0`), *ID3 tag version 2.4.0 — Main Structure & Native Frames* (`id3v2.4.0-structure`, `id3v2.4.0-frames`), and *ID3v2 Chapter Frame Addendum* (`CHAP` / `CTOC`).
3. **Vorbis Comments, FLAC Metadata Blocks, Ogg Vorbis & Ogg Opus**
   - Xiph.Org Foundation: *Vorbis I Specification — Comment Field and Header Specification*, *FLAC Format Specification* (RFC 9639 — `STREAMINFO`, `PADDING`, `SEEKTABLE`, `VORBIS_COMMENT`, `CUESHEET`, `PICTURE`), *The Ogg Encapsulation Format Version 0* (RFC 3533), and *Ogg Encapsulation for the Opus Audio Codec* (RFC 7845 — `OpusHead` & `OpusTags`).
4. **MP4 / M4A ISOBMFF & iTunes `ilst` Metadata Atoms**
   - ISO/IEC 14496-12 (*ISO Base Media File Format* — 32-bit, 64-bit `largesize`, and open-ended `size == 0` boxes) and Apple QuickTime / iTunes `moov -> udta -> meta -> ilst` metadata atoms (`©nam`, `©ART`, `aART`, `©alb`, `©day`, `©gen`, `gnre`, `©cmt`, `©wrt`, `©too`, `©lyr`, `cprt`, `trkn`, `disk`, `tmpo`, `cpil`, `covr`, and `----` freeform atoms).
5. **APEv2 Tags (`APETAGEX`)**
   - Hydrogenaudio / Matthew T. Ashland, *APEv2 Tag Specification* (header/footer preambles, UTF-8 / Binary / External Locator item flags, and pre-ID3v1 trailer placement).

## License

This library is licensed under the MIT License — see [LICENSE](LICENSE).
