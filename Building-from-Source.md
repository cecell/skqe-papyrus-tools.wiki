# Building from Source

The source is at [github.com/cecell/skqe-papyrus-tools](https://github.com/cecell/skqe-papyrus-tools).
C++17, CMake 3.21 or newer, Ninja. The library has no dependencies. The `pex` tool fetches two, at
pinned commits: [bsa-reader](https://github.com/cecell/bsa-reader) (scripts inside archives) and the
library of [Skyrim Query Engine](https://github.com/cecell/skyrim-query-engine) (load order, archive
order, plugins' script data). Nothing comes from the system beyond the compiler and its C library.

## Windows

The release compiler is **MSVC 14.44** (Visual Studio 2022's v143 toolset, `cl` 19.44.x). CMake
stops on another MSVC unless you pass `-DSKQE_PAPYRUS_ANY_COMPILER=ON` (fine for your own builds).

From a "x64 Native Tools" prompt set to 14.44 (`vcvars64.bat -vcvars_ver=14.44`):

```text
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

`build.cmd [Debug|Release]` in the repository does the same, including the toolset. The resulting
`build\pex.exe` needs no runtime (static CRT).

## Linux

The release builds use Ubuntu 24.04's gcc 13, on x86-64 and on ARM64:

```bash
sudo apt install build-essential cmake ninja-build git
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

The `pex` binary links its C++ runtime statically, so it runs on any distribution with the same or a
newer glibc. CI checks that it needs nothing beyond the C library.

## macOS

Apple silicon, with Apple clang from the Command Line Tools (`xcode-select --install`), and CMake and
Ninja from [Homebrew](https://brew.sh) (`brew install cmake ninja`):

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_DEPLOYMENT_TARGET=14.0
cmake --build build
ctest --test-dir build --output-on-failure
```

The deployment target makes the binary run on macOS 14 or newer; without it, it needs the version it
was built on. Only the system's own libraries are linked. An Intel Mac is not tested.

## Options

| Option | Default | Effect |
|---|---|---|
| `SKQE_PAPYRUS_BUILD_TOOLS` | ON when top-level | build `pex` |
| `SKQE_PAPYRUS_BUILD_TESTS` | ON when top-level | build and register the unit tests |
| `SKQE_PAPYRUS_EMBED_SKQE_DATA` | ON | build skqe's plugin catalog into `pex`; off, pex reads `patterns.json` from `SKQE_DATA` or beside the exe |
| `SKQE_PAPYRUS_ANY_COMPILER` | OFF | allow an MSVC other than 14.44 |
| `SKQE_PAPYRUS_FUZZ` | OFF | the libFuzzer target `pex_fuzz` (separate build folder) |

## Tests

The unit tests build synthetic scripts (valid and damaged) and check the reader, writer, assembler,
compiler, decompiler, analyses, audit rules, archive patching, journals and undo. They need no game
data and run in CI on Windows, Ubuntu (x86-64 and ARM64) and macOS for every push.

The corpus checks need the game: see [[pex check|pex-check]] and [[Quality and Measurements]].

## Layout

```text
include/papyrus/   the public headers (model, comparison, assembler, compiler, decompiler, analyses, audit)
src/               reader, writer, JSON, assembly, comparison, analyses, audit rules,
                   decompile/ (lift, structure, source writer), compile/ (lexer, parser, lowering, codegen)
tools/             the pex command line and its operating system calls (platform*): archive patching and undo, --out folders and the load
                   order, inputs, the round-trip harness
tests/             unit tests, fuzz target
```
