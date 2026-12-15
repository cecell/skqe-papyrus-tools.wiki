# Getting Started

These examples use Windows paths; on Linux and macOS use `./pex` and forward slashes. `Data` stands for your
game's Data folder, for example
`"C:\Program Files (x86)\Steam\steamapps\common\Skyrim Special Edition\Data"`; put quotes around
paths with spaces.

## 1. See what's there

```text
pex info "Data\Scripts\MyScript.pex"
pex info "Data\MyMod.bsa" --quiet
```

`info` lists each script with its version, debug information and size, loose or inside the archive.

## 2. Decompile

One script, to a file next to you:

```text
pex decompile "Data\Scripts\MyScript.pex" --out MyScript.psc --resolve Data
```

Every script of a mod's archive, to a folder:

```text
pex decompile "Data\MyMod.bsa" --out MyModSource --resolve Data
```

`--resolve Data` lets pex read the other scripts (parents, declarations), which gives cleaner source.
Or just open the `.pex` with `pex.exe` (see [[Installation]]).

## 3. Audit a mod's scripts

```text
pex audit "Data\MyMod.bsa" --resolve Data
```

Each finding names the script, function, source line, rule and what to do about it; a summary by
rule ends the output. Add `--fills` to also check that the plugins fill the properties the scripts
read. What each rule means: [[Audit Rules]].

## 4. Compile

```text
pex compile MyScript.psc --flags "Data\Source\Scripts\TESV_Papyrus_Flags.flg" --import "Data\Source\Scripts" --out "Data\Scripts"
```

`--import` lists the folders with the sources of the scripts yours uses (vanilla, SKSE, other mods),
separated by `;`. If the compile fails because a dependency is missing, [[pex closure|pex-closure]]
tells you exactly which one.

## 5. Compare two versions

```text
pex diff old\MyScript.pex new\MyScript.pex
```

One plain-English sentence per change.

## Getting help

- `pex help`: every command with one sentence.
- `pex <command> --help`: one command in full, with examples.
- [[Command Reference]] and [[Troubleshooting]] on this wiki.
