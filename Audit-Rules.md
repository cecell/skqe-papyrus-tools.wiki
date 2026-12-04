# Audit Rules

[[pex audit|pex-audit]] reads compiled scripts (no source needed) and reports places where they can
misbehave at run time. Each finding has a **severity**:

- **error**: wrong whenever it runs (a loop that cannot end, an array used before it exists).
- **warning**: wrong in ordinary situations (a call on a value that is often None, a timer that never stops).
- **info**: worth a look, often deliberate.

`pex audit --rules` prints this list from pex itself. The rules come from what actually goes wrong in
play: they are grounded in thousands of community save games (stuck and piled-up script threads) and
Papyrus logs, and checked against all 14,026 vanilla scripts so they stay quiet on code that is fine.

Rules recognise patterns in the code, never particular scripts or mods by name.

## Threads that never end or pile up

Papyrus runs every event on its own thread, and a save keeps every thread that is still running. A
loop that cannot end, or an event that fires for hundreds of objects at once, piles up threads, slows
every script in the game, and bloats saves.

| Rule | Severity | Finds |
|---|---|---|
| `loop-no-exit` | error | a `While` whose condition nothing in the body can change, with no `Return` out of it |
| `loop-polls-without-wait` | warning | a `While` that waits for state another thread must change, with no call (no `Wait`) in its body: it spins and burns the script engine's time |
| `loop-polls-unbounded` | warning | a `While` that waits with `Utility.Wait` for state outside the function, with no attempt limit (info on script types with one instance) |
| `update-never-unregistered` | warning | `RegisterForUpdate` / `RegisterForUpdateGameTime` with no matching `Unregister` anywhere in the script |
| `onupdate-reregisters-unconditionally` | info | `OnUpdate` re-registers itself outside any `If`, in a script that never leaves the state or unregisters |
| `update-interval-too-short` | warning | `RegisterForUpdate` / `RegisterForSingleUpdate` with a literal interval under 0.1 s |
| `wait-in-onupdate` | info | `Utility.Wait` (or `WaitMenuMode` / `WaitGameTime`) inside `OnUpdate` |
| `latent-call-in-init-event` | info | a latent call (`Wait`, `SetStage`, `MoveTo`, `Enable`, …) in `OnInit` / `OnLoad` / `OnCellAttach` of a script type attached to many objects |
| `cell-event-calls-linked-ref` | info | `OnCellAttach` / `OnLoad` calling into a linked reference: every reference in the cell calls the same object at once |
| `inventory-event-unfiltered` | warning | `OnItemAdded` / `OnItemRemoved` that does work, in a script that never calls `AddInventoryEventFilter`: one thread per item moved |
| `event-calls-quest-per-actor` | info | a per-item or per-actor event (`OnItemAdded`, `OnDeath`, `OnHit`, …) calling into a quest script: every instance queues on the quest's lock |
| `recursion-unconditional` | error | a function that calls itself outside any `If` or `While` |
| `recursion` | info | a function that calls itself |

Example, `inventory-event-unfiltered`:

```papyrus
Event OnItemAdded(Form akBaseItem, int aiItemCount, ObjectReference akItemReference, ObjectReference akSourceContainer)
    If akBaseItem == MyNote        ; runs for EVERY item the player picks up, buys or crafts
        MyQuest.SetStage(20)
    EndIf
EndEvent
```

Calling `AddInventoryEventFilter(MyNote)` once (in `OnInit`, say) makes the game send only that item's
events, and the threads disappear.

## Wrong results

| Rule | Severity | Finds |
|---|---|---|
| `none-deref-unchecked` | warning | a call or property access on the result of a function that returns None in ordinary situations, with no check before it (info when another form from the same plugin, or the same call, was tested first) |
| `array-none` | error | an array indexed before anything creates it |
| `array-index-off-by-one` | error | a loop that indexes an array up to and including its `Length` |
| `gotostate-unknown` | error | `GotoState` to a state neither the script nor its ancestors declare |
| `condition-impossible` | warning | an `If`, `ElseIf` or `While` whose condition can never be true (`x == 1 && x == 2`, `x > 5 && x < 3`, an `ElseIf` an earlier test already covers) |
| `condition-always-true` | warning | an `If` or `While` whose condition is always true (`x != 1 \|\| x != 2`, `x == x`) |
| `code-unreachable` | warning | statements after a `Return` (or after a `While True`), or an `Else` the tests before it leave no value for |
| `property-unfilled` | warning | an object or array property the script reads that no plugin attaching the script fills and nothing assigns (needs `--fills`) |
| `property-unused` | info | a property no script of the audited set reads or writes |
| `state-unreachable` | info | a state no `GotoState` in the audited set enters, that is not the auto state |

### Calls on None

Calling a function on `None` doesn't stop the script: the game writes `Cannot call X() on a None
object` to the Papyrus log, the call returns nothing (None, false or 0), and the script carries on,
often down the wrong branch. The rule knows the functions that return None in ordinary play and why:

| Function | Returns None when |
|---|---|
| `Game.GetFormFromFile` | the plugin is not loaded |
| `GetCurrentLocation` | the reference is nowhere in particular |
| `GetWorldSpace` | the reference is in an interior |
| `GetCombatTarget` | the actor is not in combat |
| `GetEquippedWeapon` / `Shield` / `Object` / `ArmorInSlot` | nothing is equipped there |
| `GetFurnitureReference` | the actor is not using furniture |
| `GetCurrentScene`, `GetCurrentPackage` | none is running |
| `FindClosestReferenceOfType…`, `FindClosestActor…`, `FindRandom…` | nothing is within the radius |

A value counts as checked when a condition tests it before the use (`If q`, `q != None`,
`q && q.IsRunning()`). The rule also recognises code that cannot get None:

- `GetFormFromFile` on `Skyrim.esm`, `Update.esm`, `Dawnguard.esm`, `HearthFires.esm` or
  `Dragonborn.esm`: Special Edition always loads them.
- `GetFormFromFile` on the plugin whose archive the script was read from: the game loads an archive
  only with its plugin. (A loose script gets no such exception: pex cannot tell which plugin it belongs to.)
- `Game.GetModByName` or `Game.IsPluginInstalled` asked about the plugin first.

And reports as **info** rather than a warning:

- another form from the same plugin was tested for None first (the plugin is loaded; only an older
  version of it could lack this form);
- the same call was tested for None and is then made again (`If X() != None` … `X().Foo()`): keep
  the first result in a variable instead.

Comparing with something else is not a test: `If GetCurrentLocation() != someLocation` says nothing
about None.

### Conditions and dead code

```papyrus
If level < 20
    reward = 100
ElseIf level < 20      ; condition-impossible: the first test already took every level under 20
    reward = 200
EndIf
```

These rules work out which values each test leaves for the next one, for integers, floats, booleans
and strings (case-insensitively, as Papyrus compares them), across `If`/`ElseIf` chains.

### Unfilled properties (`--fills`)

With `--fills`, pex reads the script data of every active plugin in your load order and lists object
properties a script reads that no plugin attaching that script fills and the script never assigns
itself. Such a property is None when read: the usual cause is a plugin edited without filling a new
property, or a script attached by a plugin that is not loaded.

## Reading the output

One line per finding: where (file, `Script.Function`, source line), the severity (`[E]`, `[W]`,
`[I]`), the rule and the advice. A real one, from a vanilla script:

```text
Skyrim - Misc.bsa:scripts\mq203questscript.pex  MQ203QuestScript.OnUpdate  line 70  [W] none-deref-unchecked  currentLoc comes from GetCurrentLocation(), which returns None when the reference is nowhere in particular; test it before calling HasKeyword() on it.
```

The summary at the end groups the rules, with the number of findings and of scripts for each:

```text
 wrong results, log errors:
  none-deref-unchecked                   warning       40      24
  gotostate-unknown                      error         17      14
  condition-impossible                   warning        3       2
```

`--csv` and `--json` give the same fields (file, object, state, function, instruction, source line,
severity, rule, message) for spreadsheets and tools; `--quiet` prints only the summary.
