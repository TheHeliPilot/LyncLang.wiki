# Compiler reference

Internals of `lync.exe`. Useful for plugin authors, contributors,
and anyone debugging the toolchain.

## Pipeline

```
source.lync
   |
   v
[1] Lexer       -> tokens
[2] Parser      -> AST (Program with structs, defs, externs, imports)
[3] Templates   -> drain pending instantiations into prog->functions / prog->structs
[4] Analyzer    -> type-check, ownership-check, resolve calls + field accesses
[5] Optimizer   -> minor passes (constant folding, dead code)
[6] Codegen     -> emit C99 source
[7] C compiler  -> link to native binary
```

Each stage runs to completion before the next. The lexer and parser
are independent of templates/analyzer; the template engine runs
between parse and analyze so analysis sees concrete instantiations.

## Source files (one binary)

```
src/
  lexer.c       lexer.h
  parser.c      parser.h
  template.c
  analyzer.c    analyzer.h
  codegen.c     codegen.h
  optimizer.c   optimizer.h
  error.c       error.h
  file_loader.c file_loader.h
  plugin_dl.c   plugin.c plugin.h lync_plugin.h
  main.c
  common.h
```

## Lexer

`tokenize(char* code, int* out_count, const char* filename)` produces
a flat array of `Token`. Each token carries its type, literal value
(for INT_LIT_T / STR_LIT_T / etc.), source line, column, and
filename.

Keywords are matched as identifiers and then promoted by `strcmp`.
Reserved words: `int`, `usize`, `bool`, `char`, `float`, `double`,
`string`, `void`, `ptr`, `def`, `struct`, `if`, `else`, `while`,
`do`, `for`, `to`, `return`, `match`, `some`, `null`, `own`, `ref`,
`alloc`, `free`, `const`, `extern`, `include`, `fn`.

## Parser

Hand-written recursive descent, no parser-generator. Produces a
`Program*` containing:

- `structs[]`        -- `StructDecl` (templated and concrete).
- `functions[]`      -- `Func` (templated and concrete).
- `externBlocks[]`   -- `ExternBlock` (one per `extern <header.h>`).
- `imports`          -- include statements.
- `pending[]`        -- queued template instantiations.

The parser eagerly mangles template uses at parse time
(`List<int>` -> `List__int`) and queues a pending instantiation.

## Templates

`tpl_drain_pending(Program*, bool strict)` walks `pending[]` and
instantiates each entry. For struct templates, this also eagerly
instantiates every function template named `<StructBase><Method>`
against the same args (this is what makes `xs.Push(7)` find
`ListPush__int` automatically -- see [[Functions]]).

Substitution walks embedded mangled names, so a nested
`def fn<T>(l: ref List<T>)` correctly substitutes the inner
`List__T` to `List__int` at instantiation.

## Analyzer

`analyze_program(Program*)` runs:

1. Register externs (deduplicated by name).
2. Register concrete struct decls.
3. For each function, declare in the function table; analyse body.
4. Type-check expressions, check ownership, resolve overloads,
   apply receiver-type method dispatch.

The function table holds every callable signature. Overload
resolution iterates candidates by name + arity, then narrows by
exact param-type match, falling back to numeric coercion.

The `g_analyzer_program` global is set for the duration of one
analyze pass so the receiver-type method dispatch can re-enter the
template engine if needed.

## Codegen

`emit_program(Program*, FILE*)` writes a single C99 source.

Output structure:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>
#include <string.h>
// ... user-extern headers (deduped against the auto-included list)

// struct typedefs
typedef struct { ... } Foo;
typedef struct { ... } List__int;

// extern forward decls (skips any header in k_auto_headers[])
extern int snprintf(...);

// function forward decls
int Foo_int_int(int a, int b);

// function bodies
int Foo_int_int(int a, int b) {
    return a + b;
}

int main(int argc, char** argv) {
    return user_main();
}
```

### Mangling

`get_mangled_name(FuncSign*)` produces the C symbol name as
`<lync_name>_<retType>_<paramType1>_<paramType2>_...`. This
distinguishes overloads. Templates already have their type-args in
the name (`ListPush__int`), so the mangler appends signature info
on top of that.

### Type emission

- Primitives map via `type_to_c_type`.
- Structs (`VAR_T` with name) emit the typedef name directly.
- `usize` -> `size_t`.
- `ptr` -> `void*`.
- `string` -> `char*`.
- `own T` and `ref T` parameters / fields add a trailing `*` (the
  pointer is the C representation of the borrow / ownership).

### Pseudo-functions

`sizeof(T)` and `addr_of(x)` are not real Lync function calls; the
parser builds dedicated `SIZEOF_E` / `ADDR_OF_E` AST nodes and
codegen emits `sizeof(T)` / `&(x)`.

## Optimizer

A small pass over the AST: constant folding for arithmetic on
literals, dead-code elimination for unreachable branches after a
proven-true `if`, and a few inlining heuristics. Off-by-default for
unstable releases; on by default for `--target=exe`.

## Plugins

`--plugin=<dll>` loads a shared library that exports a
`plugin_register(PluginAPI*)` symbol. The plugin can:

- Inject extra `extern` decls into the parsed program.
- Append text to the codegen output (per-component ECS glue, etc.).
- Inspect or transform the AST after parse but before analyze.

The Zues engine's `zues_lync_plugin.dll` uses this to emit
component-registration boilerplate (Add__T / Get__T / Each__T /
Has__T / Remove__T) for every `[Component]`-tagged struct.

## Error stages

Errors are tagged by stage so the IDE can route them:

| Stage         | Source files                              |
| ------------- | ----------------------------------------- |
| `STAGE_LEXER` | lexer.c                                   |
| `STAGE_PARSER`| parser.c, template.c                      |
| `STAGE_ANALYZER` | analyzer.c                             |
| `STAGE_CODEGEN`  | codegen.c                              |

See [[Diagnostics]] for the user-facing message format.

## Related

- [[CLI Usage]] -- flag reference for `lync.exe`
- [[Architecture]] -- high-level component map
- [[Diagnostics]] -- error message reference
