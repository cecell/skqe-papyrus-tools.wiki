# pex refs

**Lists every FormID scripts pass to GetFormFromFile, with its plugin; with options but no input, the installed game's.**

Lists every FormID that scripts pass to `GetFormFromFile` (and `GetForm`, `GetFormEx`, any
call that takes an integer then a `"Plugin.esp"` string, and names you add with `--callee`), with
the plugin string it is paired with and how the number got there: a literal, a value propagated
from an assignment, a property default, or dynamic (computed at run time). This is what you need
before renumbering a plugin's FormIDs, for example to turn it into an ESL.

## Usage

```text
  refs [<input>] [--csv] [--callee Name,...] [--plugin Name.esp] [--out <folder>]
                               `pex refs` alone prints this help. With options
                               but no input (or with --out or --load-order),
                               the installed game: only the copy of each script
                               it would load, with a copyHash of its contents;
                               --out leaves out that folder's own files,
                               installed or not. With an
                               input named by hand, every copy in it. Lists
                               every integer that reaches a FormID-taking
                               call (GetFormFromFile, GetForm, GetFormEx, any
                               call passing an int then a "x.esp" string, plus
                               --callee names), with its plugin string and
                               whether it is a literal, propagated from an
                               assignment, a property default, or dynamic.
                               --plugin keeps the call sites whose plugin string
                               equals the name (any case; computed strings never
                               match) and prints the count to stderr: call sites,
                               scripts, loose and in archives
```

## Examples

```text
pex refs Data --plugin MyMod.esp --csv
pex refs --plugin MyMod.esp
```

## Notes

- `--plugin Name.esp` keeps only the call sites that name that plugin (any case) and prints a
  count to standard error.
- `pex refs` with nothing after it prints its help. Given options but no input, it reads the
  installed game: only the copy of each script the game would load, with a hash of it.
- `--csv` for a spreadsheet.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex refs --help` (add `--json` for JSON).

## See also

[[ESL Compaction Workflow|ESL-Compaction-Workflow]], [[pex patch|pex-patch]], [[pex winners|pex-winners]]
