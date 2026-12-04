# pex deps

**Shows what a script needs: parents, types, calls and script extenders.**

Shows what a script needs: its parent chain, the types it uses, the calls it makes on each
type, the mod events it sends or listens for, and which calls need a script extender (SKSE or a
plugin that adds native functions). `--vanilla` names the calls vanilla scripts make, so what is
left over is what a mod adds.

## Usage

```text
  deps <input> [--resolve <dir|bsa>] [--vanilla <dir|bsa>] [--json]
                               parent chain, types, calls per type, mod
                               events; with --vanilla, the calls vanilla does
                               not declare (what the script needs an extender
                               for)
```

## Examples

```text
pex deps MyScript.pex --resolve Data --vanilla "Data\Skyrim - Misc.bsa"
```

## Notes

- Use it to see why a script needs SKSE, PapyrusUtil or another extender, or what a mod's
  scripts depend on before you move or merge them.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex deps --help` (add `--json` for JSON).

## See also

[[pex closure|pex-closure]], [[pex refs|pex-refs]]
