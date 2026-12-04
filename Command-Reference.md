# Command Reference

`pex help` lists these with one sentence each; `pex <op> --help` prints one in full. Each page
here has the same help text plus notes and examples.

## Inspect

| Command | What it does |
|---|---|
| [[pex info|pex-info]] | Shows the header facts and counts of compiled scripts. |
| [[pex json|pex-json]] | Writes a compiled script's whole model as JSON. |
| [[pex asm|pex-asm]] | Writes a compiled script as Papyrus assembly. |
| [[pex decompile|pex-decompile]] | Turns compiled scripts back into Papyrus source. |

## Build

| Command | What it does |
|---|---|
| [[pex assemble|pex-assemble]] | Turns Papyrus assembly back into a compiled script. |
| [[pex compile|pex-compile]] | Compiles Papyrus source (.psc) to .pex, with no Creation Kit needed. |
| [[pex closure|pex-closure]] | Checks that every script a script depends on exists and declares what it uses. |
| [[pex recompile|pex-recompile]] | Changes the user, computer and source names stored in compiled scripts, and nothing else. |

## Check

| Command | What it does |
|---|---|
| [[pex audit|pex-audit]] | Finds script mistakes and run-time risks: endless loops, calls on None, dead code, unfilled properties. |
| [[pex diff|pex-diff]] | Says in plain English what changed between two versions of a script. |
| [[pex check|pex-check]] | Measures pex against Bethesda's own tools over many scripts at once. |

## Load order and ESL

| Command | What it does |
|---|---|
| [[pex refs|pex-refs]] | Lists every FormID scripts pass to GetFormFromFile, with its plugin; with options but no input, the installed game's. |
| [[pex deps|pex-deps]] | Shows what a script needs: parents, types, calls and script extenders. |
| [[pex patch|pex-patch]] | Renumbers FormIDs inside compiled scripts, loose or in BSAs, with an undo journal. |
| [[pex winners|pex-winners]] | Lists which copy of each script the game loads; alone it reads the installed game. |

`pex help [<op>] [--all] [--json]` prints help: the list of commands, one command, every command
(`--all`), or any of them as one line of JSON for tools.
