# Types and variables

Lync is statically typed with required annotations. There is no type
inference. There are no implicit narrowing conversions.

## Primitive types

| Lync     | C equivalent | Notes                                        |
| -------- | ------------ | -------------------------------------------- |
| `int`    | `int`        | Platform `int` (typically 32-bit signed).    |
| `usize`  | `size_t`     | Unsigned size; matches libc `size_t` width.  |
| `bool`   | `bool`       | `true` / `false`.                            |
| `char`   | `char`       | Single byte; `'a'`, `'\n'`, etc.             |
| `float`  | `float`      | 32-bit IEEE.                                 |
| `double` | `double`     | 64-bit IEEE.                                 |
| `string` | `char*`      | Read-only by default; mutable via `own string`. |
| `void`   | `void`       | Function return only.                        |
| `ptr`    | `void*`      | Opaque pointer; arithmetic via `ptr +/- int`. |

## Variable declaration

```lync
name: type = value;
```

```lync
count: int     = 0;
temp: double   = 98.6;
active: bool   = true;
grade: char    = 'A';
size: usize    = 1024;
greeting: string = "hello";
```

Non-array variables must be initialised at the point of declaration.
Arrays may be declared without an initialiser; see [[Arrays]].

## Mutability

Variables are mutable by default. Mark with `const` to forbid
reassignment.

```lync
counter: int = 0;
counter = counter + 1;       // OK

const PI: double = 3.14159;
PI = 4.0;                    // error: cannot assign to immutable
```

`const` on parameters works the same way:

```lync
def show(const x: int): void {
    print(x);
    x = 0;                   // error
}
```

## Pointer types

Two ownership flavours plus an opaque `ptr`:

| Form       | Meaning                                                   |
| ---------- | --------------------------------------------------------- |
| `own T`    | Owned heap pointer. Must be freed exactly once.           |
| `ref T`    | Borrowed pointer. Cannot outlive the owner. Cannot free.  |
| `ptr`      | Opaque `void*`. No type-system tracking; for raw memory.  |

```lync
p: own int = alloc 42;       // owns the allocation
r: ref int = p;              // borrows; analyzer tracks lifetime
free p;                      // r is now dangling -- analyzer would
                             // refuse `print(r)` after this point
```

See [[Ownership System]] for the full move / borrow / free model.

## Nullable types

Add `?` to a pointer type to allow `null`. Two equivalent syntaxes:

```lync
a: own? int = alloc 42;      // prefix form
b: int?     = alloc 42;      // postfix form (v0.4+)
c: ref? int = null;
```

A nullable value cannot be used directly. Unwrap with `match`:

```lync
match a {
    some(v): { print("got", v); }
    null:    { print("nothing"); }
};
```

Or test with `if (some(v))`:

```lync
if (some(a)) {
    // a is non-null inside this block
}
```

See [[Nullable Types]].

## String type

```lync
s: string = "hello";         // read-only literal
print(s);
```

Mutable owned strings:

```lync
t: own string = alloc "hello";
t[0] = 'H';                  // now "Hello"
free t;
```

## Type compatibility

Lync widens but does not narrow without an explicit conversion.

```lync
i: int    = 42;
d: double = i;               // error: type mismatch (no implicit widening either currently)
d2: double = 42.0;           // OK -- literal is a double
```

Pointer types do not implicitly convert across ownership flavours; an
`own T` cannot be passed where a `ref T` is expected without an
explicit binding.

## Variable scope

Variables are scoped to their containing block. Inner declarations
shadow outer ones:

```lync
def main(): int {
    x: int = 10;
    if (true) {
        x: int = 20;          // shadows outer x
        print(x);             // 20
    }
    print(x);                 // 10
    return 0;
}
```

## Related

- [[Functions]] -- parameter and return types
- [[Ownership System]] -- `own` and `ref` rules
- [[Nullable Types]] -- handling optional values
- [[Arrays]] -- array types and operations
- [[Operators]] -- operations on types
