# Library API

Everything `pex` does is in a C++17 library you can link into your own tools: CMake target
`skqe::papyrus`, namespace `papyrus::pex` (the compiler is in `papyrus::psc`). The library has **no
dependencies** and **never throws**: functions return a status, and say what went wrong in a string.

## Add it to your project

```cmake
include(FetchContent)
FetchContent_Declare(skqe_papyrus
    GIT_REPOSITORY https://github.com/cecell/skqe-papyrus-tools.git
    GIT_TAG <commit>)        # pin a commit or a release tag
FetchContent_MakeAvailable(skqe_papyrus)
target_link_libraries(your_target PRIVATE skqe::papyrus)
```

As a dependency it builds the library only: the `pex` tool and the tests are off unless the project
is built on its own.

## Read, edit, write

```cpp
#include "papyrus/pex.hpp"
using namespace papyrus::pex;

Script s;
std::string err;
if (read_file("Foo.pex", s, &err) != Status::Ok) { /* err says what and at which byte */ }

// ... look at or change s: header, strings, objects, variables, properties, states, functions, code

if (write_file(s, "Foo.pex", &err) != Status::Ok) { /* ... */ }   // byte-exact apart from your edits
```

`read` / `write` work on memory buffers too. `to_json(s)` and `to_asm(s)` give the JSON and the
Papyrus assembly `pex json` and `pex asm` print. `papyrus/assemble.hpp` has `assemble(listing, s)`.

## Decompile

```cpp
#include "papyrus/decompile.hpp"

DecompileResult d = decompile(s);       // DecompileOptions: a resolver for other scripts, and more
std::string source = d.source;          // the .psc text
bool clean = d.all_ok();                // d.functions: one report per function (status, reason)
```

## FormIDs: find and renumber

```cpp
#include "papyrus/analysis.hpp"

for (const FormRef& r : find_form_refs(s))      // GetFormFromFile and friends
    printf("%s %08X %s %s\n", r.callee.c_str(), r.formId, r.plugin.c_str(), to_string(r.kind));

FormIdMap map;
load_formid_map(mapText, map);                  // EslMapLib format
PatchResult p = apply_formid_map(s, map);       // edits the model: literals, propagated values,
                                                // property defaults; dynamic ones are reported
```

`find_dependencies` and `compute_closure` give what `pex deps` and `pex closure` print.

## Audit and diff

```cpp
#include "papyrus/audit.hpp"
#include "papyrus/diff.hpp"

AuditResult a = audit(s);                       // a.findings: object, function, line, severity, rule, message
for (const AuditRule& rule : audit_rules()) { /* the rule list */ }

DiffResult dr = diff(oldScript, newScript);
std::string text = diff_text(dr);               // the plain-English sentences
```

For rules that look across scripts (unused properties, unreachable states, unfilled properties),
build an `AuditIndex` with `index_script` over the set and pass it in `AuditOptions`.

## Compile

```cpp
#include "papyrus/compile.hpp"
using namespace papyrus;

psc::CompileOptions opt;
psc::load_flags(flagsText, opt.flags);          // TESV_Papyrus_Flags.flg
opt.resolver = &myResolver;                     // finds imported and parent sources by name
pex::Script out;
std::vector<psc::Diagnostic> diags;
bool ok = psc::compile({"MyScript", "MyScript.psc", sourceText}, opt, out, diags);
```

`opt.userName` and `opt.computerName` set the header fields (defaults `skqe` and `papyrus`).

## Threads

The functions keep no global state: use one `Script` per thread, as `pex` does to spread work over
every core.

The headers in `include/papyrus/` document every type and function in comments.
