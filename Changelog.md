# Changelog

All notable changes to the Lync programming language.

## [0.4] - 2026-05-06

### Added

**Language primitives**

- `usize` keyword, emits as C `size_t`. Use in `extern` decls for any
  libc function that takes a size (malloc, realloc, snprintf size,
  memcpy length). Removes the `int` vs `size_t` extern conflict on
  64-bit platforms.
- `sizeof(T)` expression. Operand is a primitive type or a struct
  name. Returns `usize`. Emits as C `sizeof(T)`. Inside a generic
  body, `sizeof(T)` substitutes correctly per instantiation.
- `addr_of(x)` expression. Returns `ptr` to a local. Emits as C
  `&(x)`. Pair with `memcpy` to write a `T` value into a raw heap
  buffer.
- Pointer arithmetic: `ptr + int`, `int + ptr`, `ptr - int`,
  `ptr - ptr` accepted in the analyzer's binary-op pass. Emits as
  the equivalent C arithmetic.
- Postfix `T?` accepted on var declarations and function return
  types in addition to the existing `ref?` / `own?` prefix forms.
  Both syntaxes mean the same thing.
- `own` and `ref` modifiers on struct fields. A field declared
  `data: own ptr` is a C pointer that the struct owns; `free
  s.data;` releases it. `ref` is the borrowed equivalent.

**Method-style call dispatch (fake OOP)**

- `xs.Push(7)` resolves to `ListPush<int>(xs, 7)` automatically when
  the receiver's type is `List<int>` and a function `ListPush` exists
  in scope. The compiler infers the type args from the receiver and
  rewrites the call name. Works with any `<TypeName><Method>` pair --
  e.g. `PlayerHeal(p, n)` is callable as `p.Heal(n)`.
- Eager method instantiation: instantiating a struct template (e.g.
  `List<int>`) brings in every function template named
  `<StructBase><Method>` against the same args. Single use of
  `List<int>` makes `ListPush__int`, `ListGet__int`, etc. all
  available without explicit per-method instantiation.

**Match statements**

- Single-statement arm form: `some(p): foo(p);` works alongside
  `some(p): { ... }`. Reduces ceremony for one-line arms.
- Match on a nullable variable as discriminant no longer requires
  prior unwrapping. The match itself IS the unwrap site; the
  analyzer used to error on the discriminant lookup.

**Pointer comparison**

- `ptr == null` / `null == ptr` / `ptr != null` accepted in the
  equality branch. Emits as C `p == NULL`. Same applies to
  `string` and nullable pointer values.

**Stdlib renamed to PascalCase**

| Module       | Public surface |
| ------------ | -------------- |
| `std.math`   | `Sqrt`, `Floor`, `Ceil`, `Pow`, `Sin`, `Cos`, `Pi()`, `E()`, `Inf()`, generic `Min<T>` / `Max<T>` / `Clamp<T>` / `Abs<T>` / `Lerp<T>`. Float-arg overloads for `Sqrt` / `Sin` / `Cos`. |
| `std.list`   | `ListNew<T>`, `ListPush<T>`, `ListPop<T>`, `ListGet<T>`, `ListSet<T>`, `ListRemove<T>`, `ListClear<T>`, `ListFree<T>`. The buffer is owned and freed by `ListFree`. |
| `std.string` | `StrLen`, `StrEq`, `StrStartsWith`, `StrEndsWith`, `StrContains`. Construction (concat, format, int-to-str) is deferred to the real String type in v0.5. |
| `std.hash`   | `HashInt` (Knuth multiplicative), `HashStr` (djb2). The full generic `HashMap<K, V>` is deferred. |
| `std.mem`    | `Alloc`, `Realloc`, `MemCopy`, `MemSet`, generic `Swap<T>` (uses `sizeof(T)` + temp buffer). |

### Changed

- Auto-`&` for `ref` parameters. Calling `xs.Push(7)` (where the param
  is `ref List<int>`) now passes `&xs` automatically when the arg is
  a value local. An arg that's already a pointer (`own` / `ref` local)
  passes through verbatim.
- Function return type emission: structs no longer emit `-UNKNOWN-`
  in C. `def fn(): MyStruct` produces `MyStruct fn(...)` correctly.
- `extern` blocks dedupe by symbol name. Two modules can both declare
  `def sqrtf(x: float): float;` in their own `extern <math.h>` block
  without the analyzer rejecting the second.
- Header path reconstruction in `extern <header>`: the parser was
  corrupting `<string.h>` to `<str.h>` (and similar for any header
  whose path contained a Lync keyword spelling). Fixed.
- Codegen unconditionally emits `#include <stddef.h>` so `size_t` is
  always in scope when `usize` is used.
- Template substitution walks embedded mangled names. `def fn<T>(l:
  ref List<T>)` in a generic body now correctly mangles to
  `List__int` at int-instantiation, and queues `List__int` for the
  drain pass.
- Template substitution walks function-call names too. A generic body
  that calls `_ListEnsureCap<T>(...)` re-mangles to
  `_ListEnsureCap__int` at instantiation.
- `free` accepts a one-level field-access path. `free l.items;` is
  legal when `l` is a struct value or `ref`/`own` to a struct whose
  `items` field carries the `own` modifier.

### Tooling

- `--stdlib=<path>` honoured. Resolved by walking up from the
  compiler exe directory until a `stdlib/` is found, or set
  explicitly. End-user installs put the stdlib at
  `<dist>/lync/stdlib/`.

---

## [0.3.2] - 2026-02-14

### Added

**Floating point support**

- `float` (32-bit) and `double` (64-bit) data types.
- Floating-point literals: `3.14`, `1.5f`, `1.2e-3`.
- Automatic widening promotion: `int` -> `float` -> `double`.
- `print` accepts floats and doubles.

**External function interface**

- `extern <header.h> { def fn(...); }` declares C library functions.
- Enables interop with `<math.h>`, `<stdlib.h>`, etc.

**Character literals**

- `'a'`, `'\n'`, `'\t'`, etc. with escape sequences `\n` `\t` `\\`
  `\'` `\0`.

**String mutation**

- `str[i] = 'c'` allowed when `str` has been allocated as `own
  string`.

**String library**

- `LyncLibs/strings.lync` with `concat`, `clone`, `equals`,
  `substring`, `to_upper`, `to_lower`.

(See git history for the full timeline of earlier releases.)
