# pex audit

**Finds script mistakes and run-time risks: endless loops, calls on None, dead code, unfilled properties.**

Reads compiled scripts and reports mistakes and run-time risks for script authors, each with
the file, function, source line, rule and a sentence of advice, then a summary by rule. The rules
come in two groups: threads that never end or pile up, and wrong results. See [[Audit Rules]] for
all of them with examples.

## Usage

```text
  audit <input> [--resolve <dir|bsa>] [--json|--csv] [--rules] [--all-copies]
            [--fills [--data <Data>] [--load-order <plugins.txt>]]
                               static risks for script authors: loops that
                               cannot end or spin without Wait, update timers
                               never unregistered or re-armed without a stop,
                               calls on results that can be None, recursion,
                               off-by-one array loops, GotoState to a state
                               that does not exist, arrays used before they
                               exist, conditions that can never be true or are
                               always true (an ElseIf an earlier test covers),
                               code after a Return, properties nothing uses,
                               states nothing enters. --fills also reads the
                               load order's plugins (the game found as for
                               patch --out, or --data / --load-order) and reports
                               object properties a script reads that no plugin
                               attaching it fills. One line per finding
                               with file, function, source line, rule and
                               advice; a summary by rule at the end (--quiet:
                               the summary alone). --rules lists the rules.
                               --resolve supplies the other scripts
                               (inherited states, declared types). Audits the
                               copy the game loads of each script (loose
                               beats archive); --all-copies audits every file.
```

## Examples

```text
pex audit MyScript.pex --resolve Data
pex audit Data --resolve Data --fills --csv
```

## Notes

- `--resolve <Data>` supplies the other scripts, for inherited states and declared types. Give it
  whenever you audit scripts that extend other scripts.
- `--fills` also reads every active plugin's script data and reports object properties a script
  reads that no plugin attaching it fills. It finds the game like `patch --out`, or takes `--data`
  and `--load-order`.
- `--csv` or `--json` for tools; `--quiet` for the summary alone; `--rules` lists the rules.
- It audits the copy of each script the game loads (a loose file beats an archive);
  `--all-copies` audits every file.

Options that every command takes, and the exit codes, are on [[Command Line Basics]].
The same text is in pex itself: `pex audit --help` (add `--json` for JSON).

## See also

[[Audit Rules|Audit-Rules]], [[pex diff|pex-diff]], [[pex decompile|pex-decompile]]
