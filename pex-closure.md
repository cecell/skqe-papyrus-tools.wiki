# pex closure

**Checks that every script a script depends on exists and declares what it uses.**

Checks that every script a script depends on exists, and that each one declares what the
script uses from it: it walks the parent chain and every type the script names, recursively, and
for each dependency says whether it was found as source, only as a compiled script, or not at all.
Then it checks every call and property access against the declarations it found. Use it before
compiling: a script whose closure is incomplete cannot compile anywhere.

## Usage

```text
  closure <script.pex> --data <Data> [--import <dir;dir>] [--emit <dir>] [--json]
                               walks every script the script needs, through
                               compiled files in --data; reports each as
                               pex / source (a .psc in --import) / missing,
                               and members the chains do not declare. The
                               closure is what a compiler needs: the script's
                               own types, then what each dependency's
                               declarations name. --emit writes declaration
                               stubs (empty bodies) for the pex ones
```

## Examples

```text
pex closure MyScript.pex --data Data
```

## Notes

- `--emit <dir>` writes declaration-only sources for the whole closure, generated from the
  compiled scripts where no source exists, so a compile has a complete and consistent set of imports.
- A missing dependency usually means a mod requirement that is not installed; a member "not
  declared" usually means an outdated copy of a script (for example an old vanilla source hiding a
  script extender's additions).

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex closure --help` (add `--json` for JSON).

## See also

[[pex compile|pex-compile]], [[pex deps|pex-deps]]
