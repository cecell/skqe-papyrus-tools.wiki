# skqe Papyrus Tools

**pex** reads, decompiles, compiles, checks and patches Skyrim's compiled Papyrus scripts (`.pex`),
on Windows, Linux and macOS, with no Creation Kit. It works on single scripts, folders, and straight out of
`.bsa` archives. Behind it is a C++17 library you can build into your own tools.

Free and open source (GPL-3.0). Download from
[Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198554) or the
[releases page](https://github.com/cecell/skqe-papyrus-tools/releases).

## What you can do with it

| You want to… | Use |
|---|---|
| Read a script whose source you don't have | [[pex decompile|pex-decompile]], or open the `.pex` with `pex.exe` |
| Compile Papyrus without the Creation Kit | [[pex compile|pex-compile]] |
| Find bugs and run-time risks in scripts (endless loops, calls on None, dead code, unfilled properties) | [[pex audit|pex-audit]], [[Audit Rules]] |
| See what changed between two versions of a script, in plain English | [[pex diff|pex-diff]] |
| Renumber FormIDs in scripts, for example to make a plugin an ESL | [[ESL Compaction Workflow]], [[pex refs|pex-refs]], [[pex patch|pex-patch]] |
| Know which copy of a script the game really loads | [[pex winners|pex-winners]] |
| Check a script has everything it needs before compiling | [[pex closure|pex-closure]], [[pex deps|pex-deps]] |
| Remove your account and machine name from compiled scripts | [[pex recompile|pex-recompile]] |
| Look inside a script at the instruction level | [[pex asm|pex-asm]], [[pex json|pex-json]], [[pex info|pex-info]] |

## Start here

- [[Installation]]: Windows, Linux and macOS, and how to check a download.
- [[Getting Started]]: the first commands, step by step.
- [[Command Line Basics]]: inputs, options every command takes, exit codes.
- [[Command Reference]]: every command, with its full help and examples.

## How good is it?

Everything is measured against Bethesda's own tools over every script of a modded install, and
anyone can repeat the checks with [[pex check|pex-check]]. In short: every readable script is
written back byte for byte, 14,024 of the 14,026 vanilla scripts survive decompiling and recompiling
with Bethesda's compiler unchanged, and pex's compiler matches Bethesda's on every vanilla script
that compiler can build. Details: [[Quality and Measurements]].

## More

- [[Linux and Steam Deck]]
- [[macOS]]
- [[Troubleshooting]]
- [[Releases and Verification]]
- [[Building from Source]]
- [[Library API]]
