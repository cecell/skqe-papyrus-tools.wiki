# pex asm

**Writes a compiled script as Papyrus assembly.**

Writes a compiled script as Papyrus assembly, the text form Bethesda's
`PapyrusAssembler.exe` reads (`.pas`). Every instruction, label, local, property and state is there,
so it shows exactly what the game will run: useful when the decompiled source hides a detail, or to
study what the compiler made of a construct.

## Usage

```text
  asm <input> [--out <path>]   Papyrus assembly, as PapyrusAssembler reads it

  For json and asm, --out is a file for one script and a directory for many
  (one <name>.json / <name>.pas each); without it one script goes to stdout.
```

## Examples

```text
pex asm MyScript.pex --out MyScript.pas
```

## Notes

- `pex assemble` turns the listing back into a `.pex`, so `asm` then `assemble` is a round trip
  you can edit in between.
- For many scripts `--out` is a folder with one `<name>.pas` each.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex asm --help` (add `--json` for JSON).

## See also

[[pex assemble|pex-assemble]], [[pex decompile|pex-decompile]]
