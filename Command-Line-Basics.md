# Command Line Basics

## Inputs

Most commands take an `<input>`, which can be:

| Input | Means |
|---|---|
| `MyScript.pex` | one compiled script |
| a folder | every `.pex` below it, loose **and inside every `.bsa`** in it |
| `MyMod.bsa` | every script in that archive |

So `pex audit Data` reads every script of the game, loose and archived, in one run. A script inside an
archive is named `Archive.bsa:scripts\name.pex` in the output.

Work is spread over all CPU cores; `--threads N` limits it.

## Options every command takes

| Option | Effect |
|---|---|
| `--threads N` | worker threads (default: all cores) |
| `--quiet` | only the summary (for checks and audits) |
| `--work <dir>` | scratch folder for checks that run Bethesda's tools |
| `--keep` | keep those scratch files |
| `--help` | this command's help, with examples (`--json` for JSON) |

## Exit codes

| Code | Means |
|---|---|
| 0 | done, nothing wrong |
| 1 | an input could not be read, or a check found problems |
| 2 | bad arguments (the message says which) |

Scripts and batch files can rely on these.

## Help

- `pex` or `pex help`: the list of commands, each with its usage and one sentence.
- `pex <command>` alone, for a command that needs an input, prints that command's help.
- `pex <command> --help` or `pex help <command>`: that command's full help and examples.
- `pex help --all`: the full help of every command.
- `--json` on any of them: one line of JSON (summary, examples, usage forms, notes, common options,
  exit codes), for tools and AI assistants.

## The game's folders

Commands that need the load order (`winners`, `patch --out`, `audit --fills`, `refs` with options but
no input) find the installed game by themselves: through the registry and `%LOCALAPPDATA%` on
Windows, through Steam's libraries and the Proton prefix on Linux. On [[macOS]] you give them. You can always point them at a
Data folder and a `plugins.txt` instead:
`pex winners "D:\Games\Skyrim\Data" --load-order "D:\path\to\plugins.txt"`.
If pex cannot find the game, it says where it looked: see [[Troubleshooting]].

## File names

Skyrim's file names are case-insensitive. pex matches them in any case on every system, so
`Scripts\MyScript.pex`, `scripts\myscript.PEX` and the archive and plugin names in `plugins.txt` and
the INIs all work on Linux and macOS too.
