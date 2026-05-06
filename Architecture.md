# Architecture

A short tour of how the Lync compiler is built. For day-to-day use
see [[Compiler Reference]] and [[CLI Usage]]; this page is for
contributors and plugin authors.

## Design tenets

- **One binary.** `lync.exe` is the entire toolchain. No build
  system layer; the C compiler is invoked directly from `main.c`.
- **C as the IR.** Output is C99 you can read. No LLVM, no internal
  IR, no register allocator -- the C compiler does all of that.
- **No runtime.** No allocator, no GC, no runtime type info. What
  you write is what's emitted (plus standard libc).
- **Compile-time everything.** Templates monomorphise at compile;
  ownership tracked at compile; overload resolution at compile.
  Programs run at the speed of plain C.
- **Incremental development.** Each stage is independent and
  recoverable; plugins can hook between stages.

## High-level pipeline

```
.lync source
   |
   +--> [Lexer]       tokens
   +--> [Parser]      AST + pending instantiations
   +--> [Templates]   drain pending; clone bodies; substitute T
   +--> [Analyzer]    type-check, ownership-check, resolve overloads
   +--> [Optimizer]   small AST passes
   +--> [Codegen]     emit C99 source
   |
   v
   .c (intermediate)
   |
   v
   System C compiler (gcc / clang / cl)
   |
   v
   Native binary
```

## Source layout

```
src/
  lexer.c   lexer.h       -- token stream
  parser.c  parser.h      -- recursive-descent parser, AST types
  template.c              -- template engine: mangling, drain, substitute
  analyzer.c analyzer.h   -- type/ownership analysis
  optimizer.c optimizer.h -- AST cleanup
  codegen.c codegen.h     -- C emission
  codegen_asm.c           -- experimental direct-asm path (not main flow)
  error.c   error.h       -- diagnostic plumbing
  file_loader.c file_loader.h -- include resolver, --stdlib search
  plugin.c plugin.h       -- plugin host glue
  plugin_dl.c             -- dynamic-load wrappers (Windows + POSIX)
  lync_plugin.h           -- plugin API exported to .dll loaders
  main.c                  -- CLI entry, stage dispatcher
  common.h                -- shared types, macros
```

## Stage details

### Lexer

Single-pass scan over the source, producing a flat `Token` array.
No lookahead; recovers from malformed tokens by skipping until a
known boundary.

Files: `lexer.c`, `lexer.h`.

### Parser

Recursive descent. Builds a `Program` containing structs, defs,
externs, includes, plus a queue of pending template instantiations.

Templates encountered in source are eagerly mangled into
`Base__arg1_arg2` form and pushed to `pending[]` so the template
engine can realise them later.

Files: `parser.c`, `parser.h`.

### Templates

`tpl_drain_pending(prog, strict)` is the entry point. Walks
`pending[]`:

1. Pop one entry.
2. Skip if already instantiated.
3. Look up the template by base name (function or struct).
4. Clone the body, substituting `T -> int` (etc.) at every
   type-position, including embedded mangled names like `List__T`.
5. Push the substituted instance into `prog->functions` /
   `prog->structs`.
6. Eagerly instantiate every function template named
   `<StructBase><Method>` against the same args (this powers UFCS
   method dispatch).

The substitution walker also queues newly-discovered template uses
discovered during cloning, so the drain is iterative until fixed
point.

Files: `template.c`.

### Analyzer

Three sub-passes:

1. **Register types and externs.** Build the funcTable and the
   typeTable.
2. **Per-function analysis.** For each function body: declare
   parameters, walk statements, type-check expressions, track
   ownership state (LIVE / MOVED / FREED), resolve overloads + UFCS
   method dispatch.
3. **Cleanup checks.** End-of-function: warn on leaked owns
   (planned), reject any unresolved nullable uses.

The analyzer attaches resolved info to AST nodes (`resolved_sign`,
`analyzedType`, `target_is_ptr`, etc.) so codegen doesn't have to
re-resolve.

Files: `analyzer.c`, `analyzer.h`.

### Optimizer

Constant folding for binary ops on literals; simple dead-code
elimination after proven-true `if` branches; a couple of inlining
heuristics for trivial helpers. Conservative.

Files: `optimizer.c`, `optimizer.h`.

### Codegen

Walks the analysed program and emits C99. Order:

1. Auto-includes (stdio, stdlib, stdint, stdbool, stddef, string).
2. User `extern <header.h>` includes (deduped against auto list).
3. Struct typedefs.
4. Function forward declarations.
5. Function bodies.

Mangled C names disambiguate overloads. Templated structs and
functions emit per-instantiation; raw templates are skipped.

Files: `codegen.c`, `codegen.h`.

### C compiler invocation

After codegen, `main.c` exec's a system C compiler on the
intermediate `.c` file. Detected from the `CC` env var or by
trying `cc`, `gcc`, `clang`, `cl` in order. The C compiler's
stdout/stderr is forwarded verbatim.

## Plugin API

`--plugin=<dll>` loads a shared library that exports
`plugin_register(PluginAPI*)`. The plugin can:

- Register pre-parse / post-parse / pre-codegen hooks.
- Inject extern decls (used by the Zues plugin to bind ECS helpers).
- Append text to the codegen output (per-component glue).
- Read/write AST nodes through the public ASTWalker.

Plugin loading is `LoadLibrary` on Windows and `dlopen` on POSIX.
The plugin runs in the compiler's process, so plugin crashes take
down `lync.exe` -- design defensively.

Files: `plugin.c`, `plugin.h`, `plugin_dl.c`, `lync_plugin.h`.

## Memory model

The compiler does not free its own allocations. Every malloc / new
is leaked at process exit, which is fine for a short-lived process
and avoids a class of compiler-internal use-after-free bugs.

Long-running processes that embed the compiler (currently only
the Zues editor's live syntax check) re-exec the binary instead of
calling the entry function in a loop.

## Performance characteristics

- Lexer / parser: linear in source size; trivial for any file under
  10 KLOC.
- Template drain: linear in (templates x instantiations); typically
  hundreds of pending entries for a real game project.
- Analyzer: dominant in compile time for large programs because of
  the per-function ownership tracking. Still trivially fast in
  absolute terms (<100ms for a 5-KLOC project).
- Codegen: linear in AST size.
- C compiler: usually the longest stage. `gcc -O2` on a 5-KLOC
  project takes a few seconds.

## Related

- [[Compiler Reference]] -- per-stage notes
- [[CLI Usage]] -- flags
- [[Diagnostics]] -- error formats
- [[Contributing]] -- how to add features / fix bugs
