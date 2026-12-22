# polibz's news

What changed in each release, newest first.

## 0.1.0 (unreleased)

The first release. It is tested with poc 0.21.0, and a library works
only with the poc that built it. An interface may still change before
1.0.0, and this file will say when one does.

A binding to zlib, or to zlib-ng's compatible library, under `-OC`:

- `Zlib`: deflate streams in the zlib, gzip and raw formats, whole or a
  piece at a time, with Adler-32 and CRC-32. Bad data is a result, not a
  halt.
- `ZlibThin`: the thin layer over zlib that it is built on.
