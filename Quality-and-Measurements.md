# Quality and Measurements

pex's quality is measured against Bethesda's own tools, not claimed. Each number below comes from a
[[pex check|pex-check]] run over every compiled script of a modded Skyrim Special Edition install
(about 77,000 scripts, loose and in archives) or the 14,026 vanilla scripts in `Skyrim - Misc.bsa`.
You can repeat any of them on your own install.

## Reading and writing: byte-exact

A `.pex` becomes a typed model (header, string table, debug information, user flags, objects with
variables, properties, states, functions and instructions) and is written back **byte for byte**:
77,064 of 77,066 files of the modded install. The other two are a truncated backup and a file that
isn't a script at all; damaged files are refused with a sentence naming what was wrong and at which
byte. File order is kept and nothing is sorted, which is what makes patching safe.

`pex check --rewrite <input>`

## Assembly: 14,026 of 14,026

Every vanilla script, listed as Papyrus assembly by `pex asm`, assembles back to the identical model
through Bethesda's `PapyrusAssembler.exe` and through pex's own assembler, and the two agree on all
14,026. pex's assembler takes 0.2 s for the lot.

`pex check --asm`, `pex check --assemble`

## Decompiler: 14,024 of 14,026 come back identical

Every one of the 26,657 vanilla functions is structured (`If`/`ElseIf`/`Else`, `While`, `&&`/`||`),
and 156,994 of 156,995 in the modded install. The score that matters is the **round trip**: decompile,
compile the source with Bethesda's `PapyrusCompiler.exe`, and compare with the original at model level.

| Set | Identical after the round trip |
|---|---|
| Vanilla (`Skyrim - Misc.bsa`) | **14,024 of 14,026** (99.99%) |
| Whole modded install | **75,125 of 76,593** (98.08%; 99.0% of those whose dependencies exist at all) |

Most of the rest compile to a different but equivalent shape, or come from other compilers, or from
mods whose own dependencies are missing or mismatched.

`pex check --roundtrip`

## Compiler: matches Bethesda's on every script it can build

Compiling every vanilla source with `pex compile` and comparing with the shipped compiled scripts:
**13,711 of 13,975** (98.1%) come back identical, in under 3.5 s for the lot. The rest is not a
compiler difference: the shipped sources have drifted from the shipped scripts for 131, and 133 lack
a dependency's source. Compiled with Bethesda's compiler, those differ in the same way. **None differs
from what Bethesda's compiler produces.** The same holds over two large mod source folders (6,101 of
6,883 and 9,373 of 10,168 identical, none differing from Bethesda's compiler).

`pex check --compile`

## Audit

The 23 rules ([[Audit Rules]]) were checked against all vanilla scripts. The condition and dead-code
rules found 8 real mistakes in Bethesda's own scripts, all confirmed in the sources: two dead
`ElseIf`s in the Companions' reward code, an always-true angle test in `SlowdownStrikeScript`, and
code after a `Return` in four scripts.

## Every platform agrees

On the same game data the Linux and Windows builds give identical output for `decompile` (all
14,026 vanilla scripts), `info`, `audit`, `audit --fills` (about 2,800 plugins), `winners` (about
70,000 scripts), `refs`, `deps`, `closure`, `check --rewrite` and `help`.

For 0.98 the Windows, Linux x64, Linux ARM64 and macOS builds were compared over 18,386 scripts (the
vanilla ones, 80 mods' archives and 3,221 loose scripts): `info`, `audit`, `audit --fills`, `winners`,
`refs`, `deps`, `patch --out`, the `asm` and `json` listings, the decompiled sources, and 14,300 sources
compiled with `pex compile`. Results were the same on all four, apart from times and paths, and one
source that two scripts in one archive both claim to be (`decompile` keeps either).

## Speed

On a 32-thread desktop:

| Task | Time |
|---|---|
| Decompile 67,937 scripts of a mod collection, loose and archived | 27 s |
| Decompile the 14,026 vanilla scripts to files | 6.8 s (about 1 ms per script, single-threaded) |
| `check --compile` over the 13,975 vanilla sources | 3.2 s |
| Compile 21,463 sources to disk | 57 s |
| `refs` over 77,000 scripts | 3.4 s |
| Byte-exact rewrite check, 77,000 scripts | 1.3 s |
| Audit 77,047 script files (321,124 functions) | 1.1 s |
| Audit with `--fills` over a 2,400-plugin load order | about 9 s |
| `diff` of 1,420 vanilla scripts against a patched version | 0.1 s |

The checks that run Bethesda's compiler are much slower, because each script is a separate compiler
run. Nothing in normal use calls a compiler.
