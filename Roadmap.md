# Roadmap

Where Lync is and where it is going. Status as of v0.4.

## Current state (v0.4)

Done and stable:

- Static type system with explicit annotations.
- Primitives: `int`, `usize`, `bool`, `char`, `float`, `double`,
  `string`, `void`, `ptr`.
- Functions with overloading by parameter types; templates
  (`def name<T>(...)`); structs (`Name<T>: struct {...}`).
- Ownership model: `own` and `ref` modifiers on locals, parameters,
  return types, and struct fields. `alloc` / `free` keywords. Move
  tracking, double-free / use-after-free detection.
- Nullable types via `T?` postfix or `own?` / `ref?` prefix; `match`
  with `some(p)` / `null` arms; `if (some(x))` shorthand.
- Pattern matching: value patterns, nullable unwrap, single-statement
  arms, default arms.
- Pointer arithmetic (`ptr +/- int`), `addr_of(x)`, `sizeof(T)`.
- Function-style and method-style call (UFCS-like dispatch by
  receiver type).
- Module system: `include <module>.*;`, `--stdlib=<path>` for the
  search root.
- `extern <header.h> { ... }` blocks for C interop, with auto-included
  libc headers and per-block deduplication.
- Standard library: `std.math`, `std.list`, `std.string`, `std.hash`,
  `std.mem`. PascalCase API.

## v0.5 -- The String release

Top of the next-release queue.

- **Real `String` type.** Heap-backed value type with small-buffer
  optimisation. Operators: `+` for concat, `[]` for indexing, `==`
  for byte-equality. Methods: `Len`, `Substr`, `Find`, `Replace`,
  `ToUpper`, `ToLower`, `Trim`, `Split`. Inspector field kind so
  Zues components can carry strings without char buffers.
- **Format strings.** `Format("Score: {0} of {1}", a, b)` lowering
  to per-arg snprintf into a grown String buffer.
- **`String <-> int` / `String <-> float` conversions.** `IntToStr`,
  `StrToInt`, `FloatToStr`, `StrToFloat`. Parse failures return
  `int?` / `float?`.

## v0.6 -- Containers

- **`Array<T, N>`.** Fixed-capacity inline array; lives entirely
  inside its parent struct; POD-friendly so it serialises cleanly.
  Fills the gap between a one-shot `[N] T` literal and a heap
  `List<T>`.
- **`HashMap<K, V>`.** Full generic. Requires v0.5's String type
  (for K=string) plus a generic `==` operator the analyzer can
  resolve per type.
- **Iterators.** `for x in xs { ... }` for any container with an
  `Iter` method returning `T?`. Sugar for the existing while-pop
  pattern.

## v0.7+

- **Bitwise operators.** `&`, `|`, `^`, `<<`, `>>`. Currently absent.
- **Ternary expression.** `cond ? a : b`. (Workaround: inline `if`
  expressions are not supported either; this lands in the same pass.)
- **Switch / case.** Alternative to chained `if`s when matching a
  scalar against fixed values; `match` already covers most cases.
- **Defer.** `defer free p;` runs at scope exit. Cleaner than
  manual `free` at every return path.
- **Enum (tagged union).** Sum types with pattern matching.
- **Multi-file compilation.** Currently one entry point per
  invocation; the lync auto-include scan handles the rest. A
  proper module compilation graph would speed up large projects.

## Tooling backlog

- **Better diagnostics.** Multi-error reporting (currently bails on
  first), "did you mean?" suggestions for typos, source-quote
  underline rendering.
- **Language server.** Real LSP for editor support outside Zues.
- **Debugger / profiler.** PDB-aware Lync source mapping.
- **Package manager.** Dependency resolution for stdlib + community
  packages.
- **WebAssembly target.** Lync emits C; an LLVM or wasi-libc back-end
  wires through cleanly.

## Known limitations (v0.4)

These are unintentional rough edges, not deliberate scope decisions:

- `match` as a statement requires a trailing `;` after the closing
  `}`. Parser quirk; matches Lync expression-level conventions.
- VLAs (variable-length stack arrays) cannot be initialised inline;
  C limitation that Lync inherits.
- `print` has no format specifiers (`%d` etc.); each call accepts a
  fixed list of arguments and emits them in sequence.
- The compiler leaks during compilation (acceptable for a
  short-lived process).
- The parser is monolithic in places; refactor pending.
