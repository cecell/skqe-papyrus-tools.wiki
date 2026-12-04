# pex check

**Measures pex against Bethesda's own tools over many scripts at once.**

Measures pex against Bethesda's own tools over many scripts at once. These are the checks
behind the numbers in [[Quality and Measurements]], and anyone can run them on their own install.

## Usage

```text
  check --rewrite <input>      read + write every script, compare byte for byte
  check --asm <input> --tools <dir>
                               assemble our listing with PapyrusAssembler.exe
                               from <dir> (the game's "Papyrus Compiler"
                               folder) and compare the result with the
                               original at model level
  check --parse <SourceDir>    parse every .psc below the folder with the compiler
                               front end; lists the files it cannot parse
  check --compile <SourceDir> --pex <input> [--import <dir;dir>] [--flags <flg>]
            [--declarations] [--tools <dir>]
                               compile every source that has a compiled
                               counterpart in <input> with our compiler and
                               compare with it at model level; prints the share
                               identical (--declarations: declarations only).
                               With --tools, a source whose result differs from
                               the shipped file is also compiled with
                               PapyrusCompiler.exe: "source drift" when ours
                               equals Bethesda's result, "differs from
                               PapyrusCompiler" when not
  check --assemble <input> [--tools <dir>]
                               assemble our listing with our own assembler
                               and compare with the original at model level,
                               and the listing of the result with the
                               listing; with --tools also with what
                               PapyrusAssembler.exe makes of the listing
  check --roundtrip <input> --tools <dir> [--import <dir;dir>] [--flags <flg>]
            [--resolve <dir|bsa>] [--per-script-imports]
                               decompile every script, compile the result
                               with PapyrusCompiler.exe (the decompiled set
                               is its own import folder, then --import) and
                               compare with the original at model level;
                               prints the share that comes back identical.
                               --per-script-imports gives every script its
                               own import folder holding exactly its
                               dependency closure, each dependency taken from
                               the script's own archive first; needed for a
                               mixed set (mods), where one shared folder
                               inherits other mods' overrides and name
                               clashes. Reports incomplete closures before
                               compiling and compiles byte-identical
                               duplicates once.
```

## Examples

```text
pex check --rewrite Data
```

## Notes

- `--rewrite`: read every script and write it back; the bytes must match. Needs nothing but pex.
- `--asm`: list each script as assembly, assemble it with Bethesda's `PapyrusAssembler.exe`,
  compare the models.
- `--assemble`: the same with pex's own assembler (and with Bethesda's when `--tools` is given).
- `--compile`: compile the shipped sources with pex and compare with the shipped compiled scripts.
- `--roundtrip`: decompile, compile with Bethesda's `PapyrusCompiler.exe`, compare with the original.
- The modes that run Bethesda's tools need the game's `Papyrus Compiler` folder (`--tools`) and run
  on Windows only.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex check --help` (add `--json` for JSON).

## See also

[[Quality and Measurements|Quality-and-Measurements]], [[pex assemble|pex-assemble]], [[pex compile|pex-compile]]
