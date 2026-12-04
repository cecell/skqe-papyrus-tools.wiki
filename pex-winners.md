# pex winners

**Lists which copy of each script the game loads; alone it reads the installed game.**

Lists, as CSV, which copy of each script the game actually loads: a loose file in
`Data\Scripts`, or the archive that loads last among those that hold it. It follows the game's
rules: the five Bethesda masters, `Skyrim.ccc`, `plugins.txt`, each plugin's own archives, and the
archive lists in the game's INI files.

## Usage

```text
  winners [<Data>] [--load-order <plugins.txt>] [--all-plugins] [--ini-dir <dir>]
                               lists the copy of each script the game loads,
                               as CSV: script, kind, source
```

## Examples

```text
pex winners > winners.csv
```

## Notes

- With no argument it finds the installed game (see [[Troubleshooting]] if it cannot).
- `--load-order <plugins.txt>` and `--all-plugins` as for `patch --out`.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex winners --help` (add `--json` for JSON).

## See also

[[pex patch|pex-patch]], [[pex refs|pex-refs]]
