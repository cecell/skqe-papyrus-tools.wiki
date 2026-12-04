# pex json

**Writes a compiled script's whole model as JSON.**

Writes a compiled script's whole model as JSON: the header, the string table, debug
information, user flags, and every object with its variables, properties, states, functions and
instructions, with operands resolved. Nothing is left out, so the JSON is a faithful, readable
picture of the `.pex` for your own tools.

## Usage

```text
  json <input> [--out <path>]  the whole model as JSON

  For json and asm, --out is a file for one script and a directory for many
  (one <name>.json / <name>.pas each); without it one script goes to stdout.
```

## Examples

```text
pex json MyScript.pex --out MyScript.json
```

## Notes

- For one script `--out` is a file; for many (a folder or an archive) it is a folder with one
  `<name>.json` each. Without `--out`, one script goes to standard output.
- The JSON describes the file as it is: file order is kept, nothing is sorted.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex json --help` (add `--json` for JSON).

## See also

[[pex info|pex-info]], [[pex asm|pex-asm]], [[Library API|Library-API]]
