# Functions

Functions are declared with `def`. Every parameter and the return
type carry an explicit annotation. There is no type inference at the
declaration site.

## Basic syntax

```lync
def name(p1: T1, p2: T2): RetType {
    // body
    return value;
}
```

```lync
def add(a: int, b: int): int {
    return a + b;
}

def greet(name: string): void {
    print("hello,", name);
}
```

## Return types

Every function declares a return type. Use `void` when there is no
return value; the body may omit `return`.

```lync
def helper(): void {
    print("done");
}
```

A function whose return type is a pointer or struct may also opt in
to nullability via postfix `?` or the `own?` / `ref?` prefix:

```lync
def find_or_null(x: int): int? {
    if (x > 0) { return x; }
    return null;
}

def maybe_alloc(): own? Player {
    if (no_room()) { return null; }
    return alloc Player;
}
```

## Parameters

### Ownership

Parameters can carry the `own` or `ref` modifier (no modifier is the
default and means "by-value" for primitives or "borrow without
tracking" for structs).

```lync
def consume(p: own int): void {
    print(p);
    free p;                    // function takes ownership
}

def borrow(r: ref int): void {
    print(r);                  // borrows; cannot free
}

def main(): int {
    x: own int = alloc 100;
    borrow(x);                 // x still valid
    consume(x);                // x now MOVED -- can't use x after this
    return 0;
}
```

Pass-by-value vs auto-`&`: when the parameter is `ref T` and you
pass a plain local of type `T`, the compiler inserts the address-of
automatically. You write `xs.Push(7)` even though the signature is
`def ListPush<T>(l: ref List<T>, v: T)`.

### Const

`const` forbids reassignment of the parameter inside the function body.

```lync
def show(const x: int): void {
    print(x);
    x = 0;                     // error
}
```

### Nullable parameters

```lync
def maybe_print(p: int?): void {
    match p {
        some(v): { print(v); }
        null:    { print("(nothing)"); }
    };
}
```

## The `main` function

Every program defines `main`:

```lync
def main(): int {
    return 0;                  // 0 = success
}
```

Returns the process exit code. Must return `int`. Takes no parameters
in v0.4 (argv passing is on the roadmap).

## Function overloading

Same name, different parameter types. The compiler mangles each
overload to a distinct C symbol so they coexist.

```lync
def Show(x: int):    void { print("int", x); }
def Show(x: double): void { print("double", x); }
def Show(x: string): void { print("string", x); }

def main(): int {
    Show(42);                  // calls int overload
    Show(3.14);                // calls double overload
    Show("hi");                // calls string overload
    return 0;
}
```

Rules:

- Differ by parameter type or count.
- Return type alone is not enough to distinguish two overloads.
- Numeric promotion (e.g. `char` -> `int`) participates in
  resolution; explicit casts are not yet available, so prefer to
  match the literal type.

## Templates

Generic functions monomorphise at compile time:

```lync
def Max<T>(a: T, b: T): T {
    if (a > b) { return a; }
    return b;
}

def main(): int {
    a: int    = Max<int>(3, 9);
    b: double = Max<double>(0.5, 0.7);
    return a;
}
```

Each instantiation produces a distinct C function. Bodies are
duck-typed at instantiation: any expression that compiles for the
chosen type is accepted; types that lack the operations used will
produce a compile error at the call site.

See also [[Structs]] for `Name<T>: struct {...}` template structs.

## Recursion

Functions can call themselves directly or mutually:

```lync
def factorial(n: int): int {
    if (n <= 1) { return 1; }
    return n * factorial(n - 1);
}
```

Forward declarations are not required; the compiler resolves all
top-level names before analysing bodies.

## Returning owned pointers

A function can return `own T` to transfer ownership to the caller:

```lync
def make(): own int {
    return alloc 42;
}

def main(): int {
    p: own int = make();
    free p;
    return 0;
}
```

Returning `own?` for "may fail":

```lync
def parse_age(s: string): own? int {
    if (s == "") { return null; }
    return alloc 30;             // placeholder for real parse
}
```

## Method-style call (UFCS)

Free functions can be invoked as methods on their first argument:

```lync
xs: List<int> = ListNew<int>(4);
xs.Push(7);                     // ListPush<int>(xs, 7)
xs.Set(0, 99);                  // ListSet<int>(xs, 0, 99)
g: ptr? = xs.Get(0);            // ListGet<int>(xs, 0)
xs.Free();                      // ListFree<int>(xs)
```

The compiler synthesises the call by prepending the receiver type's
base name to the method name (`List` + `Push` = `ListPush`). When
the receiver is a templated struct, type args are carried through
automatically. See [[Structs]] for the full mechanism.

## Related

- [[Types and Variables]] -- type annotations
- [[Ownership System]] -- `own` / `ref` parameters
- [[Pattern Matching]] -- matching on function returns
- [[Module System]] -- importing functions across files
- [[Nullable Types]] -- nullable returns
