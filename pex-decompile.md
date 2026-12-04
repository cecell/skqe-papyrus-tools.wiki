# pex decompile

**Turns compiled scripts back into Papyrus source.**

Turns compiled scripts back into Papyrus source: `If`/`ElseIf`/`Else`, `While`,
`&&`/`||`, compiler temporaries folded away, implicit casts and default arguments restored, locals
declared in their scopes, events told from functions. It works on a single `.pex`, a folder, or
straight out of archives. A function that cannot be structured comes out as a stub with its
assembly in a comment, so one bad function never takes the file with it.

## Usage

```text
  decompile <input> [--out <path>] [--resolve <dir|bsa>] [--comments]
            [--keep-generated] [--optional-objects]
                               Papyrus source; functions that cannot be
                               structured are reported and emitted as stubs.
                               The decompiler consults the other scripts of
                               the input and of --resolve (usually the Data
                               folder) for parent chains and declarations.
                               --optional-objects declares object parameters
                               "= None" (for import sets that must compile
                               against each other)

  pex.exe <file.pex> alone (Explorer's "Open with", or a file dragged onto the
  exe; on Linux `pex <file.pex>` or a file manager's Open With) decompiles it to
  <name>.psc in the same folder and asks before overwriting an existing one.
```

## Examples

```text
pex decompile "Data\Scripts\MyScript.pex" --out MyScript.psc --resolve Data
pex decompile "Data\MyMod.bsa" --out Source --resolve Data
```

## Notes

- `--resolve <Data>` lets it consult the other scripts (parent chains and declarations), which
  makes the source closer to the original: events of a parent script are recognised, calls get
  their types.
- **Open with.** Opening a `.pex` with `pex.exe` (right-click, Open with, or dragging the file onto
  the exe) decompiles it next to itself as `<name>.psc`, and asks before overwriting one. On Linux,
  `pex <file.pex>` does the same.
- The quality is measured, not claimed: decompiled vanilla scripts compiled again with Bethesda's
  compiler come back identical for 14,024 of 14,026 (see [[Quality and Measurements]]).

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex decompile --help` (add `--json` for JSON).

## See also

[[pex compile|pex-compile]], [[pex asm|pex-asm]], [[pex diff|pex-diff]]
