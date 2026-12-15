# pex patch

**Renumbers FormIDs inside compiled scripts, loose or in BSAs, with an undo journal.**

Renumbers FormIDs inside compiled scripts, loose or inside archives, without recompiling:
only the 4 bytes of each FormID literal paired with the plugin change. Every write is journaled
first and read back, and `--undo` restores the original bytes. It is the script half of compacting
a plugin's FormIDs (for example to make it an ESL): see [[ESL Compaction Workflow]].

## Usage

```text
  patch <input> --plugin <Name.esp> --formid OLD:NEW[,OLD:NEW] [--formid ...]
            [--formids <file>] [--log <file>] [--callee Name,...] [--dry-run] [--backup]
  patch <input> --map <FormIDMap> [--log <file>] [--callee Name,...] [--dry-run] [--backup]
                               scans the input (a file, a folder, an archive)
                               and renumbers FormID literals paired with the
                               plugin, loose and inside archives alike. A
                               FormID is 0x plus 1 to 8 hex digits (0x801 =
                               0x000801), or decimal;
                               the low 24 bits count, each literal keeps its
                               high byte. --formids: one OLD:NEW per line. --map
                               is the same as an EslMapLib file, and renames the
                               plugin string when it says so. Only FormIDs
                               changing: 4 bytes per literal are overwritten,
                               journaled first (<archive>.pexpatch.journal,
                               <folder>\pexpatch.journal), read back, rolled
                               back if that fails. A compressed member is
                               extracted, patched, to Scripts\ beside its archive;
                               a loose copy already there is patched instead and
                               the archive left alone; a different copy in another
                               archive there refuses it. An archive member is also
                               refused, with the reason, for a rename or a data
                               block shared with another member. Refuses to write
                               while the game runs, with no override. --backup
                               copies loose files only. --log writes a report by
                               archive and folder; --formid writes one by default
                               next to the input, unless --dry-run
  patch --out <folder> --plugin Name.esp --formid OLD:NEW [--formid ...]
            [<Data>] [--load-order <plugins.txt>] [--all-plugins] [--ini-dir <dir>]
            [--map <FormIDMap> instead of --plugin and --formid]
            [--update] [--log <file>] [--callee Name,...] [--dry-run]
                               --update overwrites a copy in <folder> whose source
                               is no longer the winner, or removes it if the new
                               winner has nothing for the plugin to change.
                               The game is found through
                               the registry, Steam's install, else GOG's, and
                               plugins.txt in %LOCALAPPDATA%\Skyrim Special Edition,
                               or that name plus GOG; on Linux, through Steam's
                               libraries and the game's Proton prefix; on macOS,
                               give <Data> and --load-order. If either
                               cannot be found it refuses and says why. Changes nothing in Data. For each script the game
                               would load, the one winning copy gets the changes
                               and is written to <folder>\scripts\, to package
                               and install as a mod. A copy already in <folder>
                               wins, then the loose file in Data\Scripts, then
                               the loaded archive that loads last. Only active
                               plugins count; --all-plugins counts inactive ones
                               too, in plugins.txt order. A plugin plugins.txt
                               does not list never counts, and its archives do
                               not load. Renames work. A rerun with the same
                               pairs changes nothing. The log goes beside
                               <folder> and lists the losing copies. Refuses
                               while the game runs, with no override
  patch --undo <journal> [--dry-run]
                               restores every byte the journal's patches
                               changed and deletes the files they extracted;
                               refuses if a file holds anything the journal does
                               not account for, or while the game runs; run once
                               per JOURNAL line of the patch
```

## Examples

```text
pex patch Data --plugin MyMod.esp --formid 0x801:0x802 --dry-run
pex patch --out "C:\Mods\MyMod Script Patch" --plugin MyMod.esp --formid 0x801:0x802
```

## Notes

- **Two modes.** In place, on a file, folder or archive you name. Or `--out <folder>`, which
  changes nothing in Data: for each script the game would load, the winning copy gets the changes
  and is written to `<folder>\scripts\`, to install as a mod.
- A FormID is `0x` plus 1 to 8 hex digits (`0x801` is `0x000801`) or decimal; the low 24 bits
  count and each literal keeps its high byte. `--formids` takes one `OLD:NEW` per line, `--map` an
  EslMapLib map file.
- It refuses to write while the game runs, with no override. `--dry-run` shows what would change.
- A compressed archive member is extracted, patched, to `Scripts\` beside its archive.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex patch --help` (add `--json` for JSON).

## See also

[[ESL Compaction Workflow|ESL-Compaction-Workflow]], [[pex refs|pex-refs]], [[pex winners|pex-winners]]
