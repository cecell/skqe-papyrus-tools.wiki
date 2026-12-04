# pex compile

**Compiles Papyrus source (.psc) to .pex, with no Creation Kit needed.**

Compiles Papyrus source (`.psc`) to `.pex` with pex's own compiler, no Creation Kit
needed. Over the vanilla sources it produces the same compiled script as Bethesda's compiler for
every script that compiler can build from them (see [[Quality and Measurements]]). It needs the
flags file (`TESV_Papyrus_Flags.flg`) and the folders that hold the sources of the scripts yours
uses (`--import`).

## Usage

```text
  compile <psc|dir> [--import <dir;dir>] [--flags <flg>] [--out <dir>] [--declarations]
            [--resolve <dir|bsa>] [--user <name>] [--computer <name>]
                               our compiler: .psc to .pex (--import folders are
                               searched first, as PapyrusCompiler's -i list, then
                               the source's own folder; a dependency without
                               source is taken from its compiled file in
                               --resolve); with --declarations every function
                               body is left empty. --user and --computer set the
                               header's user and computer fields, which Bethesda's
                               compiler fills with the Windows account and machine
                               name; the defaults are "skqe" and "papyrus". The
                               header's source field is the file name alone, never
                               the path given
```

## Examples

```text
pex compile MyScript.psc --flags "Data\Source\Scripts\TESV_Papyrus_Flags.flg" --import "Data\Source\Scripts" --out Scripts
pex compile MyScript.psc --flags TESV_Papyrus_Flags.flg --user "Mod Author" --computer "Build Box"
```

## Notes

- **Header fields.** A compiled script's header names its source file, a user and a computer.
  Bethesda's compiler writes the full path it was given and your Windows account and machine name.
  `pex compile` writes the file name alone and `skqe` / `papyrus`, or what `--user` and `--computer`
  say, so nothing personal ends up in a script you publish.
- `--resolve <Data>` lets it read the compiled scripts in a Data folder for declarations whose
  source is not in the import folders.
- A folder compiles every `.psc` in it.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex compile --help` (add `--json` for JSON).

## See also

[[pex recompile|pex-recompile]], [[pex closure|pex-closure]], [[pex decompile|pex-decompile]]
