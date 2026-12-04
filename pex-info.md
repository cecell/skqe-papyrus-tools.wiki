# pex info

**Shows the header facts and counts of compiled scripts.**

Prints one line per compiled script: its name, the format version, whether it carries
debug information, how many functions and instructions it has, and where it came from (a loose
file, or `Archive.bsa:scripts\name.pex`). It reads the header and the tables only, so it is the
quickest way to see what a folder or archive holds.

## Usage

```text
  info <input>                 header facts and counts (--json)
```

## Examples

```text
pex info "Data\Scripts\MyScript.pex"
```

## Notes

- `--json` prints the same facts as JSON, one object per script.
- `--quiet` prints the summary alone.
- Use it to count scripts in an archive, to spot scripts compiled without debug information, or as
  the list for a script to loop over: `pex info Data --quiet`.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex info --help` (add `--json` for JSON).

## See also

[[pex json|pex-json]], [[pex asm|pex-asm]]
