# Control flow

Standard if / while / do-while / for, plus `break` and `continue`.

## `if`

```lync
if (cond) {
    // ...
}
```

```lync
if (cond) {
    // ...
} else {
    // ...
}
```

Chained:

```lync
if (cond1) {
    // ...
} else if (cond2) {
    // ...
} else {
    // ...
}
```

The condition must be a `bool` or any integer type (non-zero is
truthy).

```lync
count: int = 5;
if (count) { print("nonzero"); }     // OK -- non-zero int is truthy
```

Pointer-to-bool conversion is NOT implicit. Use `if (some(p))` for
nullable pointers (see [[Nullable Types]]) or `if (p != null)` for
plain pointer null-checks.

## `while`

```lync
while (cond) {
    // ...
}
```

```lync
i: int = 0;
while (i < 5) {
    print(i);
    i = i + 1;
}
```

## `do-while`

Body runs at least once, then re-runs while the condition is true:

```lync
i: int = 0;
do {
    print(i);
    i = i + 1;
} while (i < 5);
```

## `for`

Range loop with explicit endpoints (inclusive lower, inclusive upper):

```lync
for (i: 0 to 4) {
    print("i =", i);
}
```

Output:

```
i = 0
i = 1
i = 2
i = 3
i = 4
```

The loop variable type is inferred from the range bounds (always
integer in v0.4). Use C-style `while` for non-trivial step or
descending order:

```lync
i: int = 10;
while (i > 0) {
    print(i);
    i = i - 2;
}
```

## `break` and `continue`

`break` exits the innermost loop. `continue` skips to the next
iteration.

```lync
for (i: 0 to 10) {
    if (i == 5) { break; }
    if (i % 2 == 0) { continue; }
    print(i);                        // 1, 3
}
```

Both are statements; they end with `;`.

## `return`

Exits the enclosing function. For `void` functions, `return;` with
no expression is allowed.

```lync
def find(x: int, n: int): int {
    if (x == n) { return 0; }
    return -1;
}

def log(msg: string): void {
    if (msg == "") { return; }
    print(msg);
}
```

## `match` as control flow

`match` is statement and expression; see [[Pattern Matching]]. Quick
example:

```lync
match xs.Get(i) {
    some(p): print("found");
    null:    print("missing");
};
```

## Truthy values in conditions

The following are accepted as `bool`-shaped:

- `bool` literals and expressions.
- Any integer (`int`, `usize`, `char`); zero is false, anything else
  is true.

These are NOT implicitly bool:

- Pointers (use `p != null` or `if (some(p))`).
- Strings (compare with `StrEq` or against another string).

## Limits in v0.4

- No `switch` / `case`. Use `match` for value dispatch.
- No `for` over an iterator object (`for x in xs`); on the roadmap.
  Use `while` + index for iteration over containers.
- No labelled `break` / `continue` for nested loops; only the
  innermost is targeted.
- No early-exit lambdas / closures.

## Related

- [[Pattern Matching]] -- `match` syntax in detail
- [[Operators]] -- truthiness rules and comparisons
- [[Nullable Types]] -- conditional null-handling
