# Pattern matching

`match` discriminates on a value and runs the arm that fits. Two
forms: as a statement (the common case) and as an expression.

## Match on a nullable

The most common shape. Unwraps a nullable pointer.

```lync
x: own? int = alloc 42;

match x {
    some(v): { print("got", v); }
    null:    { print("nothing"); }
};
```

Inside `some(v): { ... }`, `v` is non-null and has the underlying
type. The compiler refuses to use a nullable value outside a `match`
or an `if (some(...))` shorthand; this is the safety guarantee
enforced by [[Nullable Types]].

The discriminant itself does NOT need to be unwrapped first -- the
match IS the unwrap. (Earlier versions errored on the discriminant
lookup; fixed in v0.4.)

## Single-statement arms

Each arm body can be a single statement (no braces) or a block.

```lync
match x {
    some(v): print("got", v);
    null:    print("nothing");
};
```

Equivalent to:

```lync
match x {
    some(v): { print("got", v); }
    null:    { print("nothing"); }
};
```

Use the block form when an arm has more than one statement.

## Match on a value

Patterns can be primitive constants:

```lync
def describe(n: int): void {
    match n {
        0: print("zero");
        1: print("one");
        default: print("other");
    };
}
```

Wildcards and `default` accept anything that isn't matched by an
explicit arm. Without a `default`, every possible value must be
covered (or the analyzer warns).

## Nested binding

```lync
match a {
    some(v): {
        match b {
            some(w): print(v + w);
            null:    print("b missing");
        };
    }
    null: print("a missing");
};
```

`v` is in scope for the inner arm body.

## Trailing semicolon

Match-as-statement requires a `;` after the closing `}`:

```lync
match x { some(v): foo(v); null: bar(); };
```

This is intentional and matches Lync's expression-level convention
(every statement ends with `;`).

## Match as an expression

The match expression form returns a value. Each arm body is a single
expression:

```lync
label: string = match n {
    0: "zero";
    1: "one";
    default: "other";
};
```

All arms must produce values of the same type. Use a block-form
match-as-statement when arms need multiple side effects.

## What is in scope inside an arm

- The bound variable from `some(v)` (if present).
- All variables that were in scope before the `match`.
- Modifications to outer locals are visible after the match
  completes.

```lync
hit: int = 0;
match xs.Get(i) {
    some(p): hit = 1;
    null:    hit = 0;
};
print(hit);                        // visible
```

## Exhaustiveness

For a nullable, the compiler requires both a `some` and a `null`
arm (or a `default`). Missing one produces an error.

For value patterns, missing arms only warn; runtime hits a `default`
or falls through with no effect if no `default` is present.

## Limits in v0.4

- Tagged unions (sum types) and matching on multiple variants are
  not supported; planned for a future release. Current value-match
  is single-discriminant equality.
- No range patterns (`1..5`). Use chained `if` for now.
- No guard clauses (`some(v) if v > 0:`). Use a nested `if` inside
  the arm body.

## Related

- [[Nullable Types]] -- `some(v)` / `null` semantics
- [[Control Flow]] -- `if` / `while` / `for`
- [[Functions]] -- using `match` on function returns
