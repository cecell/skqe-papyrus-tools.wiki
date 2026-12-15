# Installation

pex is one program with nothing to install: no installer, no runtime, no Creation Kit, no Python.

## Windows

1. Download `pex-<version>.zip` from [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198554)
   or the [releases page](https://github.com/cecell/skqe-papyrus-tools/releases).
2. Unzip it anywhere, for example `C:\Tools\pex`.
3. Open a command prompt (or PowerShell, or Windows Terminal) in that folder and run `pex help`.

To run it from any folder, add the folder to your `PATH`
(Settings → System → About → Advanced system settings → Environment Variables).

### Decompile with a double-click

Right-click a `.pex` file → **Open with** → choose `pex.exe` (tick "Always use this app" if you
like). The source lands next to the script as `<name>.psc`. If one is already there, pex asks before
overwriting it. Dragging a `.pex` onto `pex.exe` does the same.

## Linux

1. Download `pex-<version>-linux-x64.zip` from the same places, or `pex-<version>-linux-arm64.zip`
   for an ARM64 (aarch64) machine. GitHub also has each as a `.tar.gz`.
2. Unpack it: `unzip pex-<version>-linux-x64.zip`
3. Run it from a terminal: `./pex-<version>-linux-x64/pex help`

It is one file with its C++ runtime built in and needs only the system C library, glibc 2.38 or
newer (`ldd --version` shows yours; Ubuntu 24.04 and Arch have it). More, including how it finds a
Proton install of the game: [[Linux and Steam Deck]].

## macOS

For Apple silicon and macOS 14 or newer:

1. Download `pex-<version>-macos-arm64.zip` from the same places.
2. Unpack it, then allow it once in Terminal, because it isn't signed by Apple:
   `xattr -dr com.apple.quarantine pex-<version>-macos-arm64`
3. Run it: `./pex-<version>-macos-arm64/pex help`

The other way to allow it, and what is different on a Mac: [[macOS]].

## Check your download

Every release lists the SHA-256 of each file in `SHA256SUMS.txt` and in its notes, links each
file's VirusTotal report, and carries a signed build provenance that proves which commit and which
GitHub run built it. How to check all three: [[Releases and Verification]].

## Updating

Replace the old `pex.exe` (or `pex`) with the new one. pex keeps no settings and no state of its
own; the only files it writes are the ones you ask for (and the undo journals of
[[pex patch|pex-patch]]).
