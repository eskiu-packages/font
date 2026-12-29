# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). The notes of versions up to 0.1.2 are in the
[releases](https://github.com/eskiu-packages/font/releases).

## [Unreleased]

### Fixed

- Glyphs whose parts are placed by matching points (some accented letters), or by an offset in the
  part's own scale, are drawn in their place.
- `Font_draw` over a transparent image blends with its alpha; the edges of the text came out dark.
- Text that is not valid UTF-8 (overlong sequences, surrogates) gives U+FFFD.
- One damaged glyph no longer makes the whole `Font_atlas` fail, and an atlas is at most 16384 pixels
  a side.
- Errors of several threads are no longer mixed.
