# Structs

Structs are user-defined record types. Fields are typed, ordered,
and laid out exactly as declared (the C backend emits a `struct {}`
typedef of the same shape).

## Declaration

```lync
Name: struct {
    field1: T1,
    field2: T2,
    field3: T3
}
```

```lync
Point: struct {
    x: int,
    y: int
}

Player: struct {
    hp: int,
    mana: int,
    name: string
}
```

Fields are separated by `,` (semicolons also accepted). The closing
`}` ends the declaration; no trailing semicolon is required.

## Field types

Any type valid in a variable declaration is valid in a field.

```lync
Bag: struct {
    count:  int,
    weights: [16] float,           // fixed-size array field
    tag:    string,
    parent: ref Player              // borrowed pointer to a Player
}
```

### Owned fields

Fields can carry the `own` modifier. The struct then owns the heap
allocation pointed to by that field; freeing the field through
`free instance.field;` releases it.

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
    free b.data;                    // legal: data is `own`
    b.cap = 0;
}
```

`ref` on a struct field marks the field as a borrowed pointer (no
free responsibility). Useful for parent / child references.

### Nullable fields

Same syntax as variable declarations: `field: own? T` or `field: T?`.

```lync
Node: struct {
    value: int,
    left:  own? Node,
    right: own? Node
}
```

## Struct templates

Generics work the same as on functions:

```lync
Pair<A, B>: struct {
    first:  A,
    second: B
}

Box<T>: struct {
    value: T
}
```

Each instantiation (`Pair<int, string>`, `Box<float>`, etc.)
produces a distinct C struct under the hood.

## Struct literals

Initialise with `Type{ field: value, ... }`:

```lync
p: Point = Point{ x: 3, y: 4 };

q: Player = Player{
    hp:   100,
    mana: 50,
    name: "Hero"
};
```

Field order in the literal does not have to match the declaration --
the codegen emits designated initialisers. Missing fields are
zero-initialised.

## Field access

Read and write fields with `.`:

```lync
p: Point = Point{ x: 3, y: 4 };
print(p.x, p.y);                   // 3 4
p.x = 10;
```

The compiler picks `.` vs `->` automatically based on whether the
target is a value or a pointer. From outside, you always write `.`.

```lync
def MoveBy(p: ref Point, dx: int, dy: int): void {
    p.x = p.x + dx;                // emits as p->x = p->x + dx
    p.y = p.y + dy;
}
```

Chained field access works:

```lync
World: struct { player: Player }
w: World = ...;
print(w.player.hp);                // valid
```

## Method-style call (fake OOP)

Lync has no `class` keyword. Instead, free functions named
`<TypeName><Method>` are callable as methods on instances of that
type:

```lync
def PlayerHeal(self: ref Player, n: int): void {
    self.hp = self.hp + n;
}

def PlayerDamage(self: ref Player, n: int): void {
    self.hp = self.hp - n;
}

def main(): int {
    p: Player = Player{ hp: 100, mana: 50, name: "Hero" };
    p.Heal(10);                    // PlayerHeal(p, 10)
    p.Damage(20);                  // PlayerDamage(p, 20)
    return p.hp;                   // 90
}
```

The compiler:

1. Sees `p.Heal(10)`.
2. Prepends the receiver type's name to the method: `PlayerHeal`.
3. Looks up `PlayerHeal` and calls it with `p` as the first argument.
4. If the parameter is `ref Player` and `p` is a value, the compiler
   inserts the address-of automatically.

This works for templated receivers too. `xs.Push(7)` where
`xs: List<int>` resolves to `ListPush<int>(xs, 7)`. See [[Functions]]
for the full receiver-type dispatch rules and [[Module System]] for
how the std.list module's `ListPush` template gets instantiated.

## Allocation patterns

Stack:

```lync
p: Point = Point{ x: 3, y: 4 };    // lives on the stack
```

Heap (single instance):

```lync
p: own Player = alloc Player;
p.hp = 100;
free p;
```

Heap (with owned fields):

```lync
b: own Buf = alloc Buf;
b.data = malloc(64);
b.cap  = 64;
free b.data;                       // free the field's allocation first
free b;                            // then the struct itself
```

Or via a destructor function:

```lync
b: own Buf = alloc Buf;
BufInit(b, 64);
BufFree(b);                        // releases b.data
free b;
```

## Forward references

Structs can refer to themselves through pointer fields (linked
lists, trees) since the field type is just a name lookup at codegen
time:

```lync
Node: struct {
    value: int,
    next:  own? Node
}
```

Direct value-type self-reference is not supported (would imply
infinite size).

## Limits in v0.4

- No methods declared inside the struct body. Use the
  `<Type><Method>` naming convention with free functions.
- No private / public field visibility. Every field is accessible
  from any code that has the struct value.
- No constructors. Initialise via struct literals or factory
  functions (`def MakePlayer(...): Player { return Player{...}; }`).
- No inheritance. Composition only; embed one struct as a field of
  another.

## Related

- [[Types and Variables]] -- field type rules
- [[Ownership System]] -- `own` and `ref` semantics
- [[Functions]] -- free functions, overloading, method-call dispatch
- [[Memory Management]] -- `alloc` / `free` for heap structs
