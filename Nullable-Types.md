# Nullable types

Lync's nullable types make "this might be null" part of the type
system. The compiler refuses to use a nullable value until you
prove (via `match` or an `if` check) that it is non-null.

## Syntax

Add `?` to a pointer type. Two equivalent spellings:

```lync
// Prefix form -- pairs with own/ref ownership
a: own? int = alloc 42;
b: ref? int = null;

// Postfix form (v0.4+)
c: int? = alloc 42;
d: ptr? = null;
```

Both produce the same type. The prefix form pairs naturally with
ownership; the postfix form is shorter when ownership is implied.

## Returning nullable from a function

Use postfix `T?` or prefix `own?`:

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

## Direct use is rejected

```lync
n: int? = find_or_null(5);
print(n);                            // error: nullable variable
                                      //        must be unwrapped
```

The error message points you at the unwrap forms below.

## Unwrap with `match`

The standard form. Both arms must be present.

```lync
n: int? = find_or_null(5);
match n {
    some(v): { print("got", v); }    // v is `int` here, non-null
    null:    { print("nothing"); }
};
```

`v` is a fresh local of the underlying type, in scope for the arm
body only. The match itself counts as the unwrap site -- the
discriminant does NOT need to have been unwrapped previously
(corrected in v0.4).

Single-statement arms also work:

```lync
match n {
    some(v): print("got", v);
    null:    print("nothing");
};
```

## `if (some(x))` shortcut

Use when you only care about the `some` case (or want early-return
on null):

```lync
n: int? = find_or_null(5);
if (some(n)) {
    // n is non-null in this block; use it directly
    print(n);
} else {
    print("missing");
}
```

This is sugar over `match` for the common "do something if non-null"
pattern.

## `ptr == null` comparison

Equality against `null` is accepted (v0.4+):

```lync
p: ptr? = malloc(64);
if (p == null) {
    print("alloc failed");
    return 1;
}
// proceed using p
```

`null == ptr`, `ptr != null`, `null != ptr` all work. The compiler
emits the C equivalent (`p == NULL`).

## Move and ownership

A nullable owned pointer follows the same move/free rules as a
plain `own T`:

```lync
n: own? int = alloc 42;
free n;                              // OK -- frees if non-null
free n;                              // error: double free
```

After unwrap inside `match some(v):`, `v` is a borrow into the same
allocation; freeing `v` is not allowed (free `n` outside the match).

## Storing null

```lync
maybe: own? int = null;              // explicit null assignment
maybe = alloc 42;                    // later assign a real value
free maybe;
```

Reassigning a nullable resets the move/free state.

## Functions returning nullable

```lync
include std.io.*;

def main(): int {
    n: own? int = read_int();        // returns own? int
    match n {
        some(v): print("got", v);
        null:    print("invalid input");
    };
    free n;                          // safe: free of null is no-op
    return 0;
}
```

## Limits in v0.4

- Non-pointer nullables (`int?` for a value type) compile to a plain
  `int` in C; the `null` sentinel is `NULL == 0`. There is no
  separate "null int" representation; if you need to distinguish
  zero from absent, use `own? int` (a real pointer).
- The analyzer does not flow-track `if (some(p)) { ... }` across
  function call boundaries. Inside the block, `p` is treated as
  non-null; in the else / fall-through, treat as nullable again.

## Related

- [[Pattern Matching]] -- `match` arm syntax in detail
- [[Ownership System]] -- move/free rules
- [[Memory Management]] -- `alloc` / `free` / `null`
- [[Operators]] -- `==` / `!=` against `null`
