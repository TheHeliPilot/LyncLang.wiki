# Module system

Lync compiles a single program at a time. The entry file is what
you pass to `lync`; everything else is pulled in by `include`. The
standard library lives at a configurable `--stdlib` path and is
imported through the `std.*` namespace.

## `include` keyword

Three forms:

```lync
include other.*;          // pull every top-level def + struct from other.lync
include other.foo;        // pull only `foo`
include std.math.*;       // stdlib module, pulls every public def
```

Paths are resolved as filenames:

- `other.*`     -> `other.lync` in the same directory as the importer
- `pkg.sub.*`   -> `pkg/sub.lync` (dot becomes path separator) OR
                   `pkg.sub.lync` flat under stdlib root
- `std.math.*`  -> `<stdlib>/std.math.lync`

The compiler walks every included file and compiles the lot as one
program. Re-included modules are de-duplicated.

## `std.*` namespace

The Lync standard library is a directory of `std.*.lync` files
shipped alongside `lync.exe`. v0.4 ships:

| Module       | What it covers                                  |
| ------------ | ----------------------------------------------- |
| `std.math`   | Sqrt / Sin / Cos / Pi / Min / Max / Clamp / ... |
| `std.list`   | Generic `List<T>` container                     |
| `std.string` | String helpers (length / equality / search)     |
| `std.hash`   | HashInt / HashStr                               |
| `std.mem`    | Alloc / Realloc / MemCopy / MemSet / Swap<T>    |

```lync
include std.list.*;
include std.math.*;

def main(): int {
    xs: List<int> = ListNew<int>(4);
    xs.Push(7);
    return Max<int>(xs.count, 1);
}
```

## Single-name imports

Pull just the names you use:

```lync
include std.math.Sqrt;
include std.math.Clamp;
```

Useful for keeping the namespace tidy in larger projects.

## Where the compiler looks for `std.*`

Two ways to set the stdlib root:

1. **`--stdlib=<path>` flag** on the `lync` command line.
2. **Sibling `stdlib/`** next to the `lync.exe` binary
   (the auto-fallback when `--stdlib` isn't passed).

If neither resolves, `include std.math.*;` fails with a "module not
found" error.

The Zues editor passes `--stdlib=...` automatically; standalone
users either set the flag in their build script or drop `lync.exe`
+ `stdlib/` next to each other.

## Authoring your own modules

Any `.lync` file is importable. Put it in your project src/ and
include it by name:

```
project/
  main.lync
  src/
    physics.lync
    inventory.lync
```

`main.lync`:

```lync
include src.physics.*;
include src.inventory.*;

def main(): int {
    StepPhysics(0.016);
    return 0;
}
```

There are no module-level visibility modifiers in v0.4: every
top-level `def` and `struct` is exported. Use a `_`-prefixed name
convention (`_HelperFn`) to signal "internal -- don't use externally"
without the compiler enforcing it.

## Templates and includes

A struct or function template defined in module A is available for
instantiation by module B as long as B includes A. The instantiation
runs once per (template, type-args) tuple regardless of how many
modules reference it.

When `List<int>` first instantiates, the compiler also instantiates
every function template named `List*` against `int` -- so
`xs.Push(7)` resolves the same way no matter which module first
forced the instantiation. See [[Functions]] for the full method-call
dispatch rules.

## `extern <header.h>` blocks

Not strictly part of the module system, but they declare external C
symbols the same way `include` declares Lync symbols:

```lync
extern <stdio.h> {
    def printf(fmt: string, x: int): int;
}

extern <stdlib.h> {
    def malloc(n: usize): ptr;
}
```

Two modules can both `extern`-declare the same C symbol with the
same signature; the compiler dedupes by name.

## Compile invocation

```
lync main.lync
lync main.lync --stdlib=C:/LyncLang/stdlib
lync main.lync --output=mygame.exe
```

See [[CLI Usage]] for all flags.

## Limits in v0.4

- No package manager. To consume third-party Lync code, drop the
  `.lync` files into your project and `include` them.
- No incremental compilation; every build re-walks every included
  file. Acceptable for projects up to a few thousand lines.
- No selective re-export (`include` always pulls top-level decls; no
  way to hide a name from your own module's importers without
  prefixing it with `_`).

## Related

- [[Compiler Reference]] -- pipeline + flags
- [[CLI Usage]] -- command-line examples
- [[Functions]] -- function templates and overloading
