# Troubleshooting

pex's messages say what was wrong and what it did instead; nothing is changed when a command
refuses. Common cases:

## "Cannot find the game's Data folder"

`winners`, `patch --out`, `audit --fills` and `refs` with options but no input look for the
installed game:

- **Windows:** Bethesda's and Steam's registry entries for Skyrim Special Edition, else GOG's.
- **Linux:** Steam's libraries and app 489830's manifest (see [[Linux and Steam Deck]]).
- **macOS:** the game has no macOS version, so pex won't find it: give the folder (see [[macOS]]).

The message lists where it looked. Fix it by giving the Data folder yourself, as the first argument
(or `--data` for `audit --fills`):

```text
pex winners "D:\Games\Skyrim Special Edition\Data"
```

If it says it found **two installs**, it won't guess between them: give the one you mean.

## "Cannot find plugins.txt"

The load order decides which copy of a script wins, so pex won't guess. It reads `plugins.txt` from
where the game keeps it:

- Windows: `%LOCALAPPDATA%\Skyrim Special Edition\plugins.txt` (`Skyrim Special Edition GOG` for GOG);
- Linux: inside the game's Proton prefix;
- macOS: inside the Wine bottle the game runs in; always give it with `--load-order`.

Has the game (or your mod manager) been run once on this account? If your manager keeps a
`plugins.txt` elsewhere (MO2 profiles do), give it: `--load-order "<path>\plugins.txt"`.

## "the game is running"

`patch`, `patch --undo` and `recompile` (in place) refuse to write while Skyrim or its script
extender loader runs, with no override. The game holds the files open, and changing scripts under a
running game corrupts saves. Close the game and run it again.

## A dependency is missing or "not declared"

From `compile` or `closure`: a script the code uses isn't in your import folders, or the copy there
is older than the one it was written against. Common causes:

- an old vanilla `Source\Scripts` hiding a script extender's additions (put the extender's sources
  first in `--import`);
- a requirement of the mod that isn't installed.

`pex closure <script.pex> --data Data` names each missing script and member.

## Decompiled source looks rougher than expected

Give `--resolve Data`. With the other scripts available, pex can tell inherited events from
functions, know the types of calls, and restore default arguments. A function the decompiler can't
structure comes out as a stub with its assembly in a comment; `pex asm` shows the whole script at
the instruction level.

## My antivirus flags pex

See [[Releases and Verification]]: check the hash against the release notes, look at the VirusTotal
report, and report a false positive to the vendor.

## macOS won't open pex

"Apple could not verify" or a similar message: pex isn't signed by Apple. Allow it once as described on
[[macOS]].

## Linux: "version `GLIBC_2.38' not found"

Your system's C library is older than pex needs. Use a newer distribution, or build pex yourself
([[Building from Source]]).

## Something else

Open an issue on [GitHub](https://github.com/cecell/skqe-papyrus-tools/issues) with the command, its
full output and `pex --version`.
