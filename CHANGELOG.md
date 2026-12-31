# Changelog

All notable changes to `audio_tags` (`Blood-Libs/audio-tags`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core codecs (`encoding.blood`, `error.blood`):**
  - 28-bit ID3v2 synchsafe `u32` encoder and strict validator.
  - SIMD-scanned unsynchronisation detector (`has_unsync_sequences`), decoder (`decode_unsync`), and encoder (`encode_unsync`).
  - Fast Latin-1 (SWAR/SIMD ASCII SSO fast path), UTF-8, UTF-16 BOM (LE/BE with stack SSO fast path and surrogate-pair validation), and UTF-16BE codecs.
  - Zero-allocation `TagError` diagnostics and configurable anti-DoS `ParseLimits`.
- **ID3v1 / ID3v1.1 / ID3v1+ (`id3v1.blood`):**
  - Complete 192-genre ID3v1 + Winamp 5.6 lookup table (`0..=191`) with case-insensitive reverse lookup.
  - Parser supporting trailing 128-byte `TAG`, ID3v1.1 track numbers, and 227-byte `TAG+` extended headers, plus exact 128-byte `encode_id3v1`.
- **ID3v2.2 / v2.3 / v2.4 (`id3v2.blood`):**
  - Zero-copy slice parser with single-register 4-byte ID dispatch, extended headers, v2.4 footers (`3DI`), tag-level and per-frame unsynchronisation, 62 v2.2 3-char ID mappings, and `TCON` genre expansion (`parse_tcon`).
  - Full structured decoding and round-trip encoding for text frames (`TIT2`, `TPE1`, `TALB`, `TRCK`, `TPOS`, `TCON`, `TYER`/`TDRC`, `TBPM`, `TSSE`, `TENC`, `TPE2`, `TCOM`, `TPUB`, etc.), `TXXX`, `COMM`, `USLT`, `WXXX`, `W*`, `APIC`/`PIC`, `POPM`, `PRIV`, `UFID`, `CHAP`, `CTOC`, and `Unknown`.
- **Vorbis Comments, FLAC & Ogg (`vorbis.blood`):**
  - Case-insensitive `VorbisComment` parser and encoder.
  - FLAC `fLaC` metadata block parser and encoder (`STREAMINFO`, `PADDING`, `SEEKTABLE`, `VORBIS_COMMENT`, `CUESHEET`, `PICTURE`).
  - Multi-page Ogg container packet reassembler and CRC-32 encoder for Ogg Opus (`OpusHead`/`OpusTags`) and Ogg Vorbis (`\x01vorbis`/`\x03vorbis`).
- **MP4 / M4A iTunes `ilst` (`mp4_tags.blood`):**
  - Defensive ISOBMFF box navigator supporting 32-bit, 64-bit `largesize`, and size-0 boxes (`ftyp` -> `moov` -> `udta` -> `meta` -> `ilst`) covering standard text atoms, `gnre`, `trkn`, `disk`, `tmpo`, `cpil`, `covr` (JPEG/PNG), and `----` freeform atoms, plus minimal container encoder.
- **APEv2 (`apev2.blood`):**
  - `APETAGEX` header/footer parser (including footer immediately preceding trailing ID3v1 `TAG`) and key-validated encoder across UTF-8, Binary, and External Locator item types.
- **Unified API (`unified.blood`):**
  - `detect_format` and `read_metadata` auto-detecting all 7 supported audio metadata formats.
- **Verification:**
  - Full unit, round-trip, zero-allocation `@budget(max_heap_allocs: 0)`, and `std.Tape` property/fuzz test suites.
