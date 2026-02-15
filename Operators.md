Lync provides standard arithmetic, comparison, logical, and assignment operators.

## Arithmetic Operators

### Basic Arithmetic

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Subtraction | `5 - 3` | `2` |
| `*` | Multiplication | `5 * 3` | `15` |
| `/` | Division | `15 / 3` | `5` |
| `%` | Modulo (remainder) | `15 % 4` | `3` |

### Examples

```c
def main(): int {
    a: int = 10;
    b: int = 3;
    
    sum: int = a + b;       // 13
    diff: int = a - b;      // 7
    product: int = a * b;   // 30
    quotient: int = a / b;  // 3
    remainder: int = a % b; // 1
    
    print(sum, diff, product, quotient, remainder);
    
    return 0;
}
```

### Integer Division

Division of integers truncates toward zero:

```c
def main(): int {
    x: int = 7 / 2;   // 3 (not 3.5)
    y: int = -7 / 2;  // -3
    
    print(x, y);
    return 0;
}
```

### Floating Point Arithmetic

```c
def main(): int {
    x: double = 7.5 + 2.3;   // 9.8
    y: double = 10.0 / 3.0;  // 3.333...
    z: double = 5.5 * 2.0;   // 11.0
    
    print(x, y, z);
    return 0;
}
```

## Comparison Operators

### Equality and Inequality

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `==` | Equal to | `5 == 5` | `true` |
| `!=` | Not equal to | `5 != 3` | `true` |

```c
def main(): int {
    x: int = 10;
    y: int = 10;
    z: int = 5;
    
    if (x == y) {
        print("x equals y");  // This prints
    }
    
    if (x != z) {
        print("x not equals z");  // This prints
    }
    
    return 0;
}
```

### Relational Operators

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `<` | Less than | `3 < 5` | `true` |
| `<=` | Less than or equal | `5 <= 5` | `true` |
| `>` | Greater than | `5 > 3` | `true` |
| `>=` | Greater than or equal | `5 >= 5` | `true` |

```c
def main(): int {
    score: int = 85;
    
    if (score >= 90) {
        print("Grade: A");
    } else if (score >= 80) {
        print("Grade: B");  // This prints
    } else if (score >= 70) {
        print("Grade: C");
    }
    
    return 0;
}
```

## Logical Operators

### Boolean Operations

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `&&` | Logical AND | `true && false` | `false` |
| `\|\|` | Logical OR | `true \|\| false` | `true` |
| `!` | Logical NOT | `!true` | `false` |

### AND Operator

Both conditions must be true:

```c
def main(): int {
    age: int = 25;
    has_license: bool = true;
    
    if (age >= 18 && has_license) {
        print("Can drive");  // This prints
    }
    
    return 0;
}
```

### OR Operator

At least one condition must be true:

```c
def main(): int {
    is_weekend: bool = true;
    is_holiday: bool = false;
    
    if (is_weekend || is_holiday) {
        print("Day off!");  // This prints
    }
    
    return 0;
}
```

### NOT Operator

Negates a boolean value:

```c
def main(): int {
    raining: bool = false;
    
    if (!raining) {
        print("Go outside");  // This prints
    }
    
    return 0;
}
```

### Short-Circuit Evaluation

Logical operators use short-circuit evaluation:

```c
def main(): int {
    x: int = 0;
    
    // Right side not evaluated if left is false
    if (x != 0 && 10 / x > 2) {
        print("Safe from division by zero");
    }
    
    return 0;
}
```

## Assignment Operators

### Simple Assignment

```c
x: int = 10;
x = 20;  // Reassignment
```

### Combined Assignment

Lync currently requires explicit operations:

```c
// Current syntax
x: int = 10;
x = x + 5;   // Add 5
x = x - 3;   // Subtract 3
x = x * 2;   // Multiply by 2
x = x / 2;   // Divide by 2

// Compound assignment (not yet supported)
x += 5;   // Not available
x -= 3;   // Not available
x *= 2;   // Not available
x /= 2;   // Not available
```

## Operator Precedence

From highest to lowest precedence:

1. **Parentheses** - `()`
2. **Unary** - `!`, `-` (negation)
3. **Multiplicative** - `*`, `/`, `%`
4. **Additive** - `+`, `-`
5. **Relational** - `<`, `<=`, `>`, `>=`
6. **Equality** - `==`, `!=`
7. **Logical AND** - `&&`
8. **Logical OR** - `||`
9. **Assignment** - `=`

### Examples

```c
def main(): int {
    // Multiplication before addition
    x: int = 2 + 3 * 4;  // 14, not 20
    
    // Use parentheses to override
    y: int = (2 + 3) * 4;  // 20
    
    // Comparison before logical AND
    age: int = 25;
    if (age >= 18 && age < 65) {
        print("Working age");
    }
    
    return 0;
}
```

## Unary Operators

### Negation

```c
def main(): int {
    x: int = 10;
    y: int = -x;  // -10
    
    print(y);
    return 0;
}
```

### Boolean NOT

```c
def main(): int {
    active: bool = true;
    inactive: bool = !active;  // false
    
    if (!active) {
        print("Inactive");
    } else {
        print("Active");  // This prints
    }
    
    return 0;
}
```

## Type-Specific Operations

### Integer Operations

```c
def main(): int {
    x: int = 17;
    y: int = 5;
    
    quotient: int = x / y;   // 3
    remainder: int = x % y;  // 2
    
    // Check if even
    if (x % 2 == 0) {
        print("Even");
    } else {
        print("Odd");  // This prints
    }
    
    return 0;
}
```

### Boolean Operations

```c
def main(): int {
    a: bool = true;
    b: bool = false;
    
    result1: bool = a && b;  // false
    result2: bool = a || b;  // true
    result3: bool = !a;      // false
    
    return 0;
}
```

### Character Comparisons

```c
def main(): int {
    c1: char = 'A';
    c2: char = 'Z';
    
    if (c1 < c2) {
        print("c1 comes before c2");  // This prints
    }
    
    return 0;
}
```

## Common Patterns

### Range Check

```c
def in_range(x: int, min: int, max: int): bool {
    return x >= min && x <= max;
}

def main(): int {
    value: int = 42;
    if (in_range(value, 0, 100)) {
        print("In range");
    }
    return 0;
}
```

### Clamp Value

```c
def clamp(value: int, min: int, max: int): int {
    if (value < min) {
        return min;
    }
    if (value > max) {
        return max;
    }
    return value;
}
```

### Absolute Value

```c
def abs(x: int): int {
    if (x < 0) {
        return -x;
    }
    return x;
}
```

### Sign Function

```c
def sign(x: int): int {
    if (x > 0) {
        return 1;
    } else if (x < 0) {
        return -1;
    }
    return 0;
}
```

### Power of Two Check

```c
def is_power_of_two(x: int): bool {
    return x > 0 && (x % 2 == 0);
}
```

### Average

```c
def average(a: int, b: int): int {
    return (a + b) / 2;
}
```

## Limitations

### No Increment/Decrement

```c
// Not supported
x++;
++x;
x--;
--x;

// Use explicit assignment
x = x + 1;
x = x - 1;
```

### No Compound Assignment

```c
// Not supported
x += 5;
x -= 3;
x *= 2;
x /= 2;

// Use explicit operations
x = x + 5;
x = x - 3;
x = x * 2;
x = x / 2;
```

### No Bitwise Operators

```c
// Not supported (yet)
x & y   // AND
x | y   // OR
x ^ y   // XOR
x << 2  // Left shift
x >> 2  // Right shift
```

### No Ternary Operator

```c
// Not supported
result = condition ? value1 : value2;

// Use if-else
if (condition) {
    result = value1;
} else {
    result = value2;
}
```

## Best Practices

### Use Parentheses for Clarity

```c
// Good: clear intent
result: int = (a + b) * (c + d);

// Less clear: relies on precedence
result: int = a + b * c + d;
```

### Extract Complex Expressions

```c
// Avoid: complex inline expression
if ((x > 5 && y < 10) || (z == 0 && w != 5)) {
    // code
}

// Better: extract to variable
condition1: bool = x > 5 && y < 10;
condition2: bool = z == 0 && w != 5;
if (condition1 || condition2) {
    // code
}
```

### Avoid Magic Numbers

```c
// Avoid
if (status == 1) {
    // code
}

// Better: use const
const STATUS_ACTIVE: int = 1;
if (status == STATUS_ACTIVE) {
    // code
}
```

### Check for Division by Zero

```c
def safe_divide(a: int, b: int): own? int {
    if (b == 0) {
        return null;
    }
    return alloc (a / b);
}
```

## Related Pages

- [[Types and Variables]] - Type system and operations
- [[Control Flow]] - Using operators in conditionals
- [[Functions]] - Operations in function bodies
- [[Arrays]] - Array indexing with operators