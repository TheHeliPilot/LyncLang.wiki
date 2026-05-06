# Lync Programming Language

Lync is a small systems language that transpiles to C. It was built to
power the Zues game engine's project DLLs but is independent of it.
The compiler is one binary (`lync.exe`), the standard library is a
dozen `.lync` files, and the output is plain C99 you can read.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Standard: C99](https://img.shields.io/badge/Output-C99-green.svg)
![Version: 0.4](https://img.shields.io/badge/Version-0.4-orange.svg)

File extension: `.lync`

## What Lync gives you

- **Static types with explicit annotations.** No surprise inference.
- **Manual memory + ownership tracking.** `own` and `ref` modifiers,
  `alloc` / `free` keywords, compile-time double-free / use-after-free
  protection.
- **Nullable types.** `T?` postfix or `own?` / `ref?` prefix; unwrap
  with `match`.
- **Pattern matching.** `match expr { some(p): ...; null: ...; }`,
  value patterns, default arms.
- **Templates.** `def name<T>(...)` and `Name<T>: struct {...}`,
  C++-style monomorphisation, zero runtime cost.
- **Function overloading.** Same name, different parameter types ->
  distinct C symbols via name mangling.
- **Method-style call.** `xs.Push(7)` resolves to `ListPush<int>(xs, 7)`
  by receiver type. No classes, no vtables -- just a naming convention
  the compiler honours.
- **C interop.** `extern <header.h> { def fn(...); }` declares libc /
  any C library symbol; codegen emits a real forward decl + a real
  call.

## Hello World

```lync
def main(): int {
    print("Hello, world!");
    return 0;
}
```

```
lync hello.lync
./hello
```

## Containers, the short version

```lync
include std.list.*;
include std.math.*;

def main(): int {
    xs: List<int> = ListNew<int>(4);
    xs.Push(7);                        // method-style call
    xs.Push(11);
    xs.Push(13);
    xs.Set(0, 99);
    n: int = xs.count;                 // 3
    xs.Free();                         // releases the buffer

    m: int = Max<int>(3, 9);           // generic, monomorphised
    return n + m;                      // 12
}
```

## Owned pointers and pattern matching

```lync
extern <stdlib.h> { def malloc(n: usize): own ptr; }

def main(): int {
    p: own? int = alloc 42;
    match p {
        some(v): { print("got", v); }
        null:    { print("alloc failed"); }
    };
    free p;
    return 0;
}
```

## Resources

- Repo: https://github.com/TheHeliPilot/LyncLang
- Issues: https://github.com/TheHeliPilot/LyncLang/issues
- Standard library: `<install>/stdlib/std.*.lync`

## Where to next

- [[Quick Start]] -- install, hello-world, build a real project
- [[Types and Variables]] -- every primitive, declaration syntax
- [[Functions]] -- params, returns, generics, overloading
- [[Structs]] -- struct decl, fields, ownership, method-style call
- [[Pattern Matching]] -- nullable unwrap and value matching
- [[Ownership System]] -- the `own` / `ref` model end-to-end
- [[Memory Management]] -- alloc / free, sizeof, addr_of, ptr arithmetic
- [[Module System]] -- `include`, std.* lookup, --stdlib path
- [[Changelog]] -- what changed in v0.4
- [[Roadmap]] -- what's next
