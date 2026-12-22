# AGENTS.md

Oberon-2 binding to zlib, compiled with poc, the Peaseblossom Oberon
Compiler. It binds zlib's standard API (deflate and inflate in the
zlib, gzip and raw formats, Adler-32 and CRC-32), so it works with
zlib itself and with zlib-ng's compatible library alike. It was made
for polout (its decision 13), whose PDF
back end compresses with it, but is a library of its own. PLAN.md is
the design; this file is operational notes.

Its form is polibfyaml's: a thin module
with a part in C, a thick module with the ownership and error policy,
`Check`-style tests, halt tests, examples, valgrind with the
collector's suppressions, and `make install` into `POCLIBDIR`. Read
polibfyaml's AGENTS.md before changing any of that.

## Reference material

| What | Where |
|---|---|
| zlib's API | `/usr/include/zlib.h` (Fedora: zlib-ng-compat-devel 2.3.3, `ZLIB_VERSION` "1.3.1.zlib-ng"); zlib's manual, <https://zlib.net/manual.html> |
| zlib source (1.4, unused by the build) | the `zlib` directory of Lout 3.41 (2023-06-19) |
| poc | `/usr/bin/poc` (0.15.0 on 2026-11-23); Peaseblossom's `doc/` |
| The model binding | <https://github.com/tkurtbond/polibfyaml> |

## Build

`GNUmakefile`, so `make` on Fedora and `gmake` on the BSDs:

```sh
make            # test programs, halt tests and the example, into build/
make test       # run them all
make valgrind   # the test programs under valgrind
make install    # the library polibz (-OC, with and without -g) into POCLIBDIR
make uninstall
make clean
```

The library is built in `build/lib` and the tests take it from there.
`src/ZlibThin.c`, beside `ZlibThin.Mod`, is compiled by poc with clang
as ZlibThin's part in C. `-link -lz` is recorded in the library, so a
program using it passes no flags for zlib. `ZLIB_LIBS` and
`ZLIB_CFLAGS` are for a zlib outside the compiler's search paths;
there is no pkg-config, as OpenBSD's base zlib has no `.pc` file.

Size model: **`-OC` only**, as polibfyaml and polout. In `ZlibThin`
every C-boundary type has an explicit size (`SYSTEM.INT32` for an
`int`, `SYSTEM.INT64` for a count or `uLong`, `SYSTEM.ADDRESS` for a
pointer); `Zlib` uses `INTEGER` and `LONGINT`.

## Test

- Test programs (`test/Test*.Mod`, listed in `TESTS`) print
  `ok   - `/`FAIL - ` through `test/Check.Mod`; `test/Hex.Mod` has the
  shared data (bytes from hex, the test text, a sample generator).
- Halt tests (`test/Halt*.Mod`, `HALTTESTS` as `name:code`): poc's
  `ASSERT(x, n)` prints `assertion failed (n)` and exits with 10, and
  `make test` checks both.
- `examples/ExampleRoundTrip` must print exactly its `.expected`.
- **Compressed bytes differ between zlib and zlib-ng** (and between
  zlib versions), so no test compares what a Deflater makes with fixed
  bytes. Tests check that it decompresses to the input, and fixed
  vectors (made with Python's zlib) are read by the Inflater only.
  The example prints nothing that depends on the library.
- `make valgrind` must show 0 errors and nothing lost, and
  `test/vg-reachable.sh` requires every still-reachable block to be
  the collector's: a zlib stream never freed is reachable from the
  Oberon heap, so it shows as still reachable, not lost. Cap the run
  (`systemd-run --user --scope -p MemoryMax=8G -p MemorySwapMax=0`);
  it needs well under 1 GB.

On the BSD hosts (polout's AGENTS.md lists them): copy the tree to
a new directory, `gmake test`, judge by the exit status and by counting
`FAIL` and `assertion failed` lines, then remove it. Use a `git archive` of
HEAD, so what is tested is what is committed. polibz needs no other po*
library. All six passed and have it installed (PLAN.md, "State").

## Layout

- `src/ZlibThin.Mod`, `src/ZlibThin.c`: zlib's calls, constants and
  the `z_stream` (allocated and read in C, so no Oberon record mirrors
  its layout). No policy.
- `src/Zlib.Mod`: `Sink`, `Buffer`, `Deflater`, `Inflater`, `Error`,
  `Compress`, `Uncompress`, `Adler32`, `Crc32`, `Version`.
- `test/`, `examples/`: as above.

## Halt codes

The po* libraries share the range 61 to 99. polibz has 66 to 69:

| Code | Name | Meaning |
|---|---|---|
| 66 | `AssertClosed` | the stream has been closed |
| 67 | `AssertRange` | an argument out of range, or a NIL sink |
| 68 | `AssertZlib` | zlib refused: out of memory, a mismatched library, or a bug in the binding |
| 69 | `AssertOrder` | a call at the wrong point in the stream's life |

68 has no halt test: a correct binding can't trigger it.

## Conventions

- **Claim only what has been verified**, with the date and versions.
- Programmer errors halt; bad compressed data is an `Error` result.
- Comments explain why.
- Throwaway work goes outside the repository, removed when done.
- Commit only when asked.

## Making a release

A release is a signed tag, `vx.y.z`, and a GitHub release with the
source tarball, `polibz-x.y.z.tar.gz` (HEAD's tracked files and `COMMIT`),
`SHA256SUMS` (its SHA-256 sum) and `SHA256SUMS.asc` (that file signed
with gpg by the user). The version is `VERSION` in the `GNUmakefile`;
`NEWS.md` has a section for each release, `## x.y.z (yyyy-mm-dd)`,
newest first. `dist.mk` has the targets. To release:

1. Write its section in `NEWS.md`, headed `(unreleased)` until the day it
   is released, which `make dist` refuses; then `make set-version
   NEW=x.y.z` sets `VERSION` and gives the section the version and date.
2. `make test` here and on the BSD hosts.
3. Commit ("polibz x.y.z") and push, when the user agrees.
4. `make distcheck`: it makes the tarball and tests it unpacked. The
   same commit gives the same tarball.
5. The user signs: `GPG_TTY=$(tty) make dist-sign`, then `git tag -s
   vx.y.z -m "polibz x.y.z"` and `git push origin vx.y.z`.
6. Publish, when the user agrees: `gh release create vx.y.z
   build/dist/{polibz-x.y.z.tar.gz,SHA256SUMS,SHA256SUMS.asc} --title
   "polibz x.y.z" --notes-file <notes>`, the notes being `NEWS.md`'s
   section and how to verify (README.md's "Releases").
