# Operators

## Arithmetic

| Op   | Meaning              | Operand types                          |
| ---- | -------------------- | -------------------------------------- |
| `+`  | addition             | int, usize, char, float, double, ptr   |
| `-`  | subtraction          | same                                   |
| `*`  | multiplication       | int, usize, char, float, double         |
| `/`  | division             | int, usize, char, float, double         |
| `%`  | modulo               | int, usize, char                       |

```lync
sum:  int = 7 + 3;
diff: int = 10 - 4;
prod: int = 6 * 7;
quot: int = 20 / 4;
rem:  int = 17 % 5;
```

### Promotion

Mixed numeric operands widen to the larger type:

- `int op double` -> `double`
- `int op float`  -> `float`
- `int op usize`  -> `usize`
- `char op int`   -> `int`

There is no implicit narrowing. Down-conversion needs an explicit
cast (not yet available; v0.4 has none -- write the literal in the
target type).

### Pointer arithmetic

Pointers participate in `+` and `-` with integer operands:

```lync
extern <stdlib.h> { def malloc(n: usize): ptr; }

p: ptr = malloc(64);
slot: ptr = p + 4 * sizeof(int);    // step by four ints
diff: int = slot - p;                // 16 (ptr - ptr -> int)
```

`ptr + int` and `int + ptr` produce a `ptr`. `ptr - int` produces a
`ptr`. `ptr - ptr` produces an `int` (byte difference).

## Comparison

| Op   | Meaning              | Result |
| ---- | -------------------- | ------ |
| `<`  | less than            | bool   |
| `<=` | less than or equal   | bool   |
| `>`  | greater than         | bool   |
| `>=` | greater than or equal | bool  |

Operands must be both numeric (any width). String / pointer ordering
is not supported.

## Equality

| Op   | Meaning      | Operand types                                   |
| ---- | ------------ | ----------------------------------------------- |
| `==` | equal        | numeric / numeric, ptr / ptr, ptr / null        |
| `!=` | not equal    | same                                            |

```lync
if (x == y) { ... }
if (alive == true) { ... }

// pointer equality
if (p == null) { ... }              // legal in v0.4
if (null != q) { ... }
```

`ptr == null` / `null == ptr` produces a `bool`. The compiler emits
the C equivalent (`p == NULL`).

## Logical

| Op   | Meaning      | Operand types | Result |
| ---- | ------------ | ------------- | ------ |
| `&&` | logical AND  | bool, bool    | bool   |
| `||` | logical OR   | bool, bool    | bool   |
| `!`  | logical NOT  | bool          | bool   |

Short-circuit evaluation: `a && b` does not evaluate `b` when `a` is
false; `a || b` skips `b` when `a` is true.

```lync
if (alive && hp > 0) { ... }
if (paused || at_menu) { ... }
if (!ready) { ... }
```

## Assignment

| Op    | Equivalent      |
| ----- | --------------- |
| `=`   | assign          |
| `+=`  | `x = x + y`     |
| `-=`  | `x = x - y`     |
| `*=`  | `x = x * y`     |
| `/=`  | `x = x / y`     |
| `%=`  | `x = x % y`     |
| `++`  | `x = x + 1`     |
| `--`  | `x = x - 1`     |

```lync
hp += 10;
hp -= 1;
score *= 2;
counter++;
```

These work on locals, struct fields, and array elements:

```lync
v.x += dx;
arr[i] += 1;
```

## Operator precedence

From highest (binds tightest) to lowest:

1. Unary `!` `-` `++` `--` `addr_of(x)`
2. Field access `.` and call `()`
3. `*` `/` `%`
4. `+` `-`
5. `<` `<=` `>` `>=`
6. `==` `!=`
7. `&&`
8. `||`
9. `=` and compound assignments

Use parentheses for any ordering you do not want to depend on
precedence to enforce.

## Built-in pseudo-functions

Three call-shaped expressions compile to operators rather than
function calls:

| Form           | C output         | Result type |
| -------------- | ---------------- | ----------- |
| `sizeof(T)`    | `sizeof(T)`      | `usize`     |
| `addr_of(x)`   | `&(x)`           | `ptr`       |
| (none yet)     |                  |             |

```lync
sz: usize = sizeof(int);
p:  ptr   = addr_of(my_local);
```

`sizeof` accepts primitive types and struct names. Inside a generic
body, `sizeof(T)` substitutes per instantiation.

## Truthiness

Conditions accept `bool` and integer types (non-zero is true). No
implicit pointer-to-bool conversion -- use `p != null` explicitly.

```lync
count: int = 5;
while (count) { count -= 1; }       // OK -- non-zero is truthy
```

## Limits in v0.4

- No bitwise operators (`&` `|` `^` `<<` `>>`). On the roadmap.
- No ternary expression (`cond ? a : b`). Use `if`/`else`.
- No operator overloading.

## Related

- [[Types and Variables]] -- numeric types and conversions
- [[Control Flow]] -- using operators in conditions
- [[Memory Management]] -- pointer arithmetic and `addr_of`
