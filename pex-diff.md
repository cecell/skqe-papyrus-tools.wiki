# pex diff

**Says in plain English what changed between two versions of a script.**

Says in plain English what changed between two versions of a script: declarations first (a
property added, a parameter lost, a return type changed), then each function's statements aligned
and described with the new version's source line. Where it can, it names the meaning: a literal,
FormID or plugin name that changed, a condition that gained a term, a call or registration added,
an `If` wrapped around existing code, a local that was only renamed. No AI is involved; it compares
the decompiled trees.

## Usage

```text
  diff <old> <new> [--resolve <dir|bsa>] [--json] [--quiet]
                               what changed between two versions of a script,
                               in plain English: declarations (properties,
                               variables, functions, states, signatures),
                               then each function's statements aligned
                               (added, removed, changed, with the new
                               version's source line), with the meaning
                               named where it can be (a literal, FormID or
                               plugin name that changed, a condition that
                               gained a term, a call or registration added
                               or removed, a local renamed). <old> and <new>
                               are two .pex files, or two directories or
                               archives whose scripts are matched by name
                               (loose beats archive on each side).
                               Byte-identical and canonically equal files
                               say so in one line. --json: one object per
                               script per line. --quiet: the status line of
                               each script only
```

## Examples

```text
pex diff old\MyScript.pex new\MyScript.pex
pex diff "Skyrim - Misc.bsa" "unofficial skyrim special edition patch.bsa" --quiet
```

## Notes

- Give two files, or two folders or archives: scripts are matched by name.
- `--quiet` for one line per script, `--json` for tools.
- Handy to see what a patch or an update really changes, for example what an unofficial patch
  changes in a vanilla script.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex diff --help` (add `--json` for JSON).

## See also

[[pex decompile|pex-decompile]], [[pex audit|pex-audit]]
