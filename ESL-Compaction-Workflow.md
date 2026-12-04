# ESL Compaction Workflow

Turning a plugin into an ESL (or merging plugins) usually means **renumbering its FormIDs** so they
fit the light-plugin range. Records are renumbered by your plugin tool. But scripts often refer to
the plugin's forms by number, `Game.GetFormFromFile(0x0012AB, "MyMod.esp")`, and those numbers live
inside the compiled scripts. If they aren't renumbered too, the scripts silently get the wrong form,
or None.

The usual fix has been: find the source, edit it, recompile. That fails when the source is missing,
out of date, or needs dependencies you don't have. pex does it on the compiled scripts directly,
changing only the 4 bytes of each number, so nothing else in the script can change.

## 1. Find the numbers

```text
pex refs Data --plugin MyMod.esp --csv > refs.csv
```

Every call site whose plugin string is `MyMod.esp` (any case), loose and inside archives, with the
FormID, the function and how the number got there:

- **literal**: written in the call; `patch` can change it.
- **propagated**: assigned to a variable first, then passed; `patch` can change it.
- **property default**: a property's default value; `patch` can change it.
- **dynamic**: computed at run time, for example `base + i`. No tool can renumber this safely; such
  scripts need a source change, and `refs` names them.

Run `pex refs --plugin MyMod.esp` (no input) to look at **only the copy of each script the game
actually loads**, with a hash of each.

## 2. Renumber

Give pairs of old and new FormIDs. In place, on the files you name:

```text
pex patch Data --plugin MyMod.esp --formid 0x801:0x802 --formid 0x9A3:0x803 --dry-run
pex patch Data --plugin MyMod.esp --formid 0x801:0x802 --formid 0x9A3:0x803
```

Or many pairs from a file (`--formids pairs.txt`, one `OLD:NEW` per line), or an EslMapLib map file
(`--map`), which can also rename the plugin string.

What it guarantees:

- Only the literals paired with that plugin change; each keeps its high byte (load-order index).
- Every write is **journaled first** (`<archive>.pexpatch.journal`, `<folder>\pexpatch.journal`), then
  read back and rolled back if anything differs.
- Inside an archive the bytes are overwritten in place. A compressed member is extracted, patched,
  to `Scripts\` beside its archive, which overrides the archive copy as the game expects.
- It refuses to write while the game is running, with no override.
- A log, by archive and folder, says what changed and what was skipped and why.

## 2b. Or: write a patch mod and leave Data alone

```text
pex patch --out "C:\Mods\MyMod Script Patch" --plugin MyMod.esp --formid 0x801:0x802
```

With `--out`, pex finds the copy of each script **the game would load** (a copy already in the output
folder wins, then a loose file in `Data\Scripts`, then the archive that loads last) and writes only
those, patched, to `<folder>\scripts\`. Install the folder as a mod, after everything else. Nothing in
Data changes. `--update` refreshes the folder after your load order changes. The log lists the
losing copies too, so you know which archives hold old versions.

## 3. Check

```text
pex refs Data --plugin MyMod.esp
pex diff original\myscript.pex Data\Scripts\myscript.pex
```

The new numbers should show, and `diff` should name nothing but the FormIDs.

## Undo

```text
pex patch --undo "Data\MyMod.bsa.pexpatch.journal"
```

This restores every byte the journal's patches changed and deletes what they extracted. Run it once
per journal the patch reported. It refuses if a file now holds anything the journal does not account
for, so it never overwrites changes made since.

## Tips

- `--callee Name,...` adds your own functions that take an integer then a plugin name, if a mod wraps
  `GetFormFromFile` in its own helper.
- [[pex winners|pex-winners]] lists which copy of every script the game loads.
- Run with `--dry-run` first; it prints everything a real run would do.
