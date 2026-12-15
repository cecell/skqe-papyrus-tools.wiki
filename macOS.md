# macOS

pex has a native build for Macs with Apple silicon. It is the same program as on Windows and Linux and
gives the same output.

## Requirements

- A Mac with Apple silicon (M1 or later). There is no Intel version.
- macOS 14 (Sonoma) or newer. Nothing else to install.

## Install

Download `pex-<version>-macos-arm64.zip` from
[Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198554) or the
[releases page](https://github.com/cecell/skqe-papyrus-tools/releases) (GitHub also has a `.tar.gz`
with the same files), and in Terminal:

```bash
unzip pex-<version>-macos-arm64.zip
xattr -dr com.apple.quarantine pex-<version>-macos-arm64
cd pex-<version>-macos-arm64
./pex help
```

The `xattr` line is needed because **pex isn't signed or notarized** by Apple: without it, macOS stops
the program the first time. It takes the "downloaded from the internet" mark off that one folder. To do
it without that command, run `./pex` once, then open **System Settings > Privacy & Security**, scroll to
the message about `pex` and click **Open Anyway**. To check the download first, see
[[Releases and Verification]].

## The game's folders

Skyrim Special Edition has no macOS version, and macOS has no Proton. Where the game runs on a Mac, it
is inside a Wine bottle (CrossOver, Whisky), which can be anywhere, so pex doesn't look for it. Commands
that need the load order take the folders from you:

```bash
./pex winners "<bottle>/drive_c/.../Skyrim Special Edition/Data" \
  --load-order "<bottle>/drive_c/users/<user>/AppData/Local/Skyrim Special Edition/plugins.txt"
```

- `winners` and `patch --out` also take `--ini-dir <folder>` for the folder holding `Skyrim.ini`, which
  can change the list of archives that load. Without it pex uses the game's standard lists.
- `audit --fills` takes the Data folder as `--data`.
- A copy of a Data folder from another computer works the same way.

Commands that only read or write scripts (`decompile`, `compile`, `diff`, `asm`, `json` and the rest)
need none of this.

Before it changes scripts, pex checks macOS's process list and refuses while the game runs. That check
has been tested with stand-in programs, not with the game running in a bottle.

## File names

macOS volumes normally ignore case in file names, as the game does; pex shows names as the volume
stores them. On a volume formatted as case-sensitive, pex matches names in any case, as on Linux.

## What doesn't work on macOS

The `check` modes that run Bethesda's own `PapyrusCompiler.exe` and `PapyrusAssembler.exe`, as on
Linux. pex's own compiler, assembler and every other command work.
