# Linux and Steam Deck

pex has a native Linux build. It isn't a Wine port: the same program, built for Linux, giving the same
output as the Windows version.

## Requirements

- x86-64 or ARM64 (aarch64) Linux with **glibc 2.38 or newer**. Check with `ldd --version`. Ubuntu 24.04, Arch and other
  current distributions have it.
- Nothing else: the C++ runtime is built into the binary.

It is built and tested on Ubuntu 24.04, on both processors; the x86-64 build has also been run on Arch. **It has not been tried on a Steam Deck
yet.** SteamOS is Arch-based, but follows Arch with a delay; if your SteamOS has glibc 2.38 or newer,
it should run in desktop mode. Reports are welcome.

## Install

```bash
unzip pex-<version>-linux-x64.zip        # ARM64: pex-<version>-linux-arm64.zip
cd pex-<version>-linux-x64
./pex help
```

GitHub also has each as a `.tar.gz` with the same files. Copy `pex` into a folder on your `PATH` (for example `~/.local/bin`) to run it from anywhere.

## Where pex finds the game

Commands that need the load order (`winners`, `patch --out`, `audit --fills`, `refs` with options but
no input) look for Skyrim Special Edition (Steam app 489830) in Steam's libraries:

- `~/.steam/steam`, `~/.steam/root`, `~/.local/share/Steam`;
- the Flatpak Steam, `~/.var/app/com.valvesoftware.Steam/.local/share/Steam`;
- and every library listed in their `steamapps/libraryfolders.vdf`.

The game runs under Proton, so `plugins.txt` and the INI files are inside the game's Proton prefix:

```text
<library>/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim Special Edition/plugins.txt
<library>/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My Games/Skyrim Special Edition/
```

pex reads them from there. It also checks Linux's process list to refuse patching while the game runs
(Proton's `SkyrimSE.exe` shows up there).

A game somewhere else (GOG through Heroic or Lutris, or a copy) works too: give the Data folder as the
input and `--load-order <plugins.txt>`.

## Case in file names

Linux file systems are case-sensitive; Skyrim isn't. Mods and `plugins.txt` spell the same file in
different ways (`Scripts` and `scripts`, `MyMod.esp` and `mymod.esp`). pex matches Data file names in
any case, as the game does under Proton.

## What doesn't work on Linux

The `check` modes that run Bethesda's own `PapyrusCompiler.exe` and `PapyrusAssembler.exe`
(`--asm`, `--roundtrip`, and `--compile`/`--assemble` with `--tools`). Those are Windows programs.
pex's own compiler, assembler and every other command work.

## Open With on Linux

`pex <file.pex>` with nothing else decompiles the script to `<name>.psc` beside it and asks before
overwriting one, like Windows' Open With. File managers can use it as the "Open with" command for
`.pex` files.
