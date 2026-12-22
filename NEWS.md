# polibz's news

What changed in each release, newest first.

## 0.1.0 (unreleased)

The first release. polibz lets Oberon-2 programs built with poc, the
Peaseblossom Oberon Compiler, compress and decompress data with zlib,
or with zlib-ng's compatible library.

- `Zlib`: the zlib, gzip and raw deflate formats. `Compress` and
  `Uncompress` do a whole block in one call; a `Deflater` or an
  `Inflater` takes data a piece at a time and passes its output to a
  `Sink`, which a program can extend to write where it likes. It also has
  preset dictionaries, Adler-32 and CRC-32. Bad compressed data is an
  error returned, not a halt.
- `ZlibThin`: the thin layer over zlib's C interface underneath.

It works under poc's `-OC` size model only, and needs zlib's header and
library: `zlib-ng-compat-devel` on Fedora, and the base system's on the
BSDs. A program using it needs no flags for zlib. It is tested with poc
0.21.0 on Linux, FreeBSD, NetBSD and OpenBSD.
`make install` puts it in `~/.local/lib/poc`; a library works only
with the poc that built it, so install it again after upgrading poc.
Interfaces may still change.
