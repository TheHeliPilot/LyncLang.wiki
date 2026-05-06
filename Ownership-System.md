# Ownership system

Lync tracks who owns each heap allocation at compile time. The
analyzer refuses to compile programs that double-free, free a
borrow, or use a value after move/free. There is no runtime cost --
no reference counts, no garbage collector. The bookkeeping happens
once during analysis.

## The two modifiers

| Modifier | Means                                              |
| -------- | -------------------------------------------------- |
| `own T`  | Unique owner of an allocation. Freed exactly once. |
| `ref T`  | Borrow. Cannot outlive the owner. Cannot free.    |

If neither modifier is present:

- For primitives, the value is by-value (no pointer).
- For struct types, the value is by-value (a copy of the struct).
- For `ptr`, the type is opaque; ownership is by API contract.

## Locals

```lync
p: own int = alloc 42;              // p owns the heap value
q: ref int = p;                      // q borrows p
print(p, q);                         // both can read
free p;                              // p frees, q is now invalid
print(q);                            // error: ref of a freed owner
```

## Move semantics

Passing an `own` value to an `own` parameter is a MOVE: the caller
loses access. Subsequent use of the moved variable is a compile
error.

```lync
def consume(x: own int): void {
    print(x);
    free x;                          // function takes responsibility
}

def main(): int {
    p: own int = alloc 42;
    consume(p);                      // p is moved -- consume now owns
    print(p);                        // error: use after move
    return 0;
}
```

`ref` does NOT move:

```lync
def borrow(x: ref int): void { print(x); }

p: own int = alloc 42;
borrow(p);                           // p still owned
borrow(p);                           // can borrow many times
free p;                              // OK
```

## Returning ownership

Returning `own T` transfers ownership to the caller:

```lync
def make(): own int {
    return alloc 42;
}

p: own int = make();                  // p now owns the alloc
free p;
```

A function that returns `ref T` borrows from a parameter or a
longer-lived source; the analyzer tracks lifetime.

## Nullable variants

Add `?` for "may be null":

```lync
maybe: own? int = alloc 42;
maybe = null;                        // legal
free maybe;                          // OK -- frees if non-null
```

You cannot use `maybe` directly as an `int`; unwrap with `match` or
`if (some(maybe))`. See [[Nullable Types]].

## Owned struct fields

Struct fields can carry `own`. The struct is then responsible for
freeing the field through `free instance.field;`.

```lync
Buf: struct {
    data: own ptr,
    cap:  usize
}

extern <stdlib.h> { def malloc(n: usize): ptr; }

def BufInit(b: ref Buf, n: usize): void {
    b.data = malloc(n);
    b.cap  = n;
}

def BufFree(b: ref Buf): void {
    free b.data;                     // legal: data is `own`
    b.cap = 0;
}
```

`ref` fields are borrowed pointers; they never get freed by the
struct.

## What the analyzer rejects

These cases produce a compile error before any code is generated:

```lync
// 1. Double free
p: own int = alloc 42;
free p;
free p;                               // error: double free

// 2. Use after free
p: own int = alloc 42;
free p;
print(p);                             // error: use after free

// 3. Use after move
def take(x: own int): void { free x; }
p: own int = alloc 42;
take(p);
print(p);                             // error: use after move

// 4. Free of a borrow
def f(r: ref int): void { free r; }   // error: cannot free a ref

// 5. Dangling reference
r: ref int;
{
    inner: own int = alloc 1;
    r = inner;
}                                     // inner goes out of scope
print(r);                             // error: ref outlived owner

// 6. Forgotten free (warning, not error currently)
p: own int = alloc 42;
return 0;                             // p is leaked
```

## Reassignment after free

A variable can be re-allocated after free; the analyzer flips its
state back to LIVE:

```lync
p: own int = alloc 10;
free p;                              // p is FREED
p = alloc 20;                        // p re-acquires ownership; LIVE again
free p;                              // OK
```

## Const

`const` forbids reassignment (immutable variable / parameter). It is
orthogonal to ownership -- a `const own T` is an owner that cannot
be moved or replaced, only freed.

```lync
def use(const x: ref int): void {
    print(x);                        // OK
    x = 99;                          // error: const forbids reassignment
}
```

## Lifetime visualisation

Think of every `own` value as having three states:

```
  alloc           free            (re-alloc)
  -----            -----            -----
  LIVE  ---move-->  MOVED   X       LIVE   ----> ...
                |
                +---free-->  FREED  -----> (assign) -> LIVE
```

The analyzer tracks state per variable per branch. Conditional
free needs care:

```lync
p: own int = alloc 42;
if (cond) {
    free p;                          // FREED in this branch
}
print(p);                             // error: may be FREED here
```

To be valid in both branches, the use must be inside the same branch
that does NOT free, or the free must be unconditional.

## The Lync vs Rust mental model

Both use compile-time ownership tracking, but Lync is intentionally
simpler:

- No lifetime annotations on functions. The analyzer infers borrow
  lifetimes from declaration order; you cannot return a `ref T` to a
  local because the local's frame is gone by then.
- No exclusive vs shared borrow distinction. Multiple `ref T` to the
  same `own T` coexist freely.
- No automatic destructors. You free explicitly (or via a
  `<Type>Free` helper called explicitly).

The trade is: simpler mental model, but you write more `free` calls
yourself.

## Related

- [[Memory Management]] -- `alloc` / `free` / `addr_of` / `sizeof`
- [[Nullable Types]] -- `T?` semantics
- [[Functions]] -- `own` / `ref` parameter rules
- [[Structs]] -- `own` and `ref` fields
