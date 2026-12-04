# pex recompile

**Changes the user, computer and source names stored in compiled scripts, and nothing else.**

Changes the user, computer and source names stored in compiled scripts, and nothing else.
Bethesda's compiler writes your Windows account and machine name, and the full path of the source,
into every script it compiles; `recompile` replaces them in scripts that already exist, yours or
anyone's, without touching a single other byte.

## Usage

```text
  recompile <input> [--user <name>] [--computer <name>] [--source-filename] [--out <dir>]
            [--dry-run]
                               rewrites the header fields that say who built a
                               script and from where, in every script of the
                               input: --user and --computer replace those two
                               fields, --source-filename cuts the source field to
                               its file name. Nothing else in the file changes.
                               Loose files are rewritten in place (refused while
                               the game runs) or, with --out, copied there changed;
                               scripts inside archives only with --out. Reads
                               every written file back
```

## Examples

```text
pex recompile "Data\Scripts" --user "Mod Author" --computer "Build Box" --source-filename
```

## Notes

- `--source-filename` cuts the stored source path down to the file name.
- Loose files are changed in place (not while the game runs); scripts inside an archive are written
  to `--out`. `--dry-run` shows what would change.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex recompile --help` (add `--json` for JSON).

## See also

[[pex compile|pex-compile]]
