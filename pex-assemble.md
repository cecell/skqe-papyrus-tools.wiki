# pex assemble

**Turns Papyrus assembly back into a compiled script.**

Turns Papyrus assembly (`.pas`) back into a compiled script, with pex's own assembler: no
Creation Kit and no Bethesda tool needed. It accepts the syntax `PapyrusAssembler.exe` reads and
`pex asm` writes. Every one of the 14,026 vanilla scripts listed with `pex asm` assembles back to
the identical model.

## Usage

```text
  assemble <listing.pas|dir> [--out <path>]
                               our assembler: the listing (the form asm writes
                               and PapyrusCompiler -keepasm writes) becomes a
                               .pex, <name>.pex next to the listing or at --out
                               (a directory when there are several)
```

## Examples

```text
pex assemble MyScript.pas --out MyScript.pex
```

## Notes

- Hand-edit a listing to make a change the source cannot express, or to patch a script whose
  source is lost, then assemble it.
- A folder of listings assembles in one run.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex assemble --help` (add `--json` for JSON).

## See also

[[pex asm|pex-asm]], [[pex compile|pex-compile]]
