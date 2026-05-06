# Quick start

Get a Lync project compiling and running in under five minutes.

## 1. Hello world

`hello.lync`:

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

Output:

```
Hello, world!
```

## 2. Variables

```lync
def main(): int {
    x: int    = 42;
    alive: bool = true;
    pi: double  = 3.14;
    name: string = "world";

    print("x =", x);
    print("alive =", alive);
    print("pi =", pi);
    print("hello,", name);
    return 0;
}
```

Type annotations are required. Mutable by default; add `const` for
immutable.

## 3. Functions

```lync
def add(a: int, b: int): int {
    return a + b;
}

def greet(name: string): void {
    print("Hello,", name);
}

def main(): int {
    print("3 + 4 =", add(3, 4));
    greet("Alice");
    return 0;
}
```

## 4. Control flow

```lync
def main(): int {
    x: int = 10;

    if (x > 5) { print("greater"); }
    else       { print("not greater"); }

    for (i: 0 to 4) { print("i =", i); }

    j: int = 0;
    while (j < 3) {
        print("j =", j);
        j = j + 1;
    }

    return 0;
}
```

## 5. Memory

```lync
def main(): int {
    p: own int = alloc 42;
    print("got", p);
    free p;
    return 0;
}
```

`own` marks the local as the unique owner of the allocation. The
analyzer rejects double-free, use-after-free, and use-after-move.

## 6. Nullable types

```lync
include std.io.*;

def main(): int {
    print("Enter a number:");
    n: own? int = read_int();   // own? = "owned, but might be null"

    match n {
        some(v): { print("you typed", v); }
        null:    { print("not a number"); }
    };

    free n;
    return 0;
}
```

`?` makes a pointer type nullable. The compiler refuses to use a
nullable value until you unwrap it, and `match` is the unwrap site.

## 7. A real container

```lync
include std.list.*;

def main(): int {
    xs: List<int> = ListNew<int>(4);
    xs.Push(7);              // method-style; resolves to ListPush<int>(xs, 7)
    xs.Push(11);
    xs.Push(13);
    xs.Set(0, 99);
    n: int = xs.count;
    xs.Free();
    return n;                // 3
}
```

`List<T>` lives in `std.list`. Bringing it in with `include
std.list.*;` makes every `List*` function available, and the
compiler picks the right one when you write `xs.Push(...)`.

## 8. Custom struct with method-style call

```lync
Player: struct {
    hp: int,
    mana: int
}

def PlayerHeal(self: ref Player, n: int): void {
    self.hp = self.hp + n;
}

def PlayerSpend(self: ref Player, cost: int): bool {
    if (self.mana < cost) { return false; }
    self.mana = self.mana - cost;
    return true;
}

def main(): int {
    p: Player = Player{ hp: 100, mana: 50 };
    p.Heal(10);                      // PlayerHeal(p, 10)
    ok: bool = p.Spend(30);          // PlayerSpend(p, 30)
    return p.hp;                      // 110
}
```

The compiler dispatches `p.Heal(10)` to `PlayerHeal` because the
receiver type is `Player`. No classes, no vtables -- just the naming
convention.

## 9. Multi-file projects

`math.lync`:

```lync
def Square(x: int): int { return x * x; }
```

`main.lync`:

```lync
include math.*;

def main(): int {
    print("5^2 =", Square(5));
    return 0;
}
```

Compile:

```
lync main.lync
```

The compiler walks every `.lync` file referenced by `include` and
compiles them as a single unit.

## Where to next

- [[Types and Variables]] -- every primitive in detail
- [[Functions]] -- params, returns, generics, overloading
- [[Structs]] -- struct decls, field ownership, method call
- [[Pattern Matching]] -- nullable unwrap, value patterns
- [[Memory Management]] -- `alloc` / `free`, `addr_of`, `sizeof`
- [[Module System]] -- `include`, std.* layout
