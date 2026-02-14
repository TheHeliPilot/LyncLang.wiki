# Functions

Functions in Lync require explicit type annotations and support powerful features like overloading and ownership semantics.

## Function Declaration

### Basic Syntax

```c
def function_name(param1: type1, param2: type2): return_type {
    // function body
    return value;
}
```

### Example

```c
def add(a: int, b: int): int {
    return a + b;
}

def greet(name: string): void {
    print("Hello,", name);
}

def main(): int {
    result: int = add(3, 4);
    greet("Alice");
    return 0;
}
```

## Parameters

### Type Annotations Required

All parameters must have explicit types:

```c
def square(x: int): int {
    return x * x;
}

// Error: missing type annotation
def bad(x): int {  // Error
    return x;
}
```

### Multiple Parameters

```c
def multiply(a: int, b: int, c: int): int {
    return a * b * c;
}

def main(): int {
    result: int = multiply(2, 3, 4);  // 24
    return 0;
}
```

### No Parameters

```c
def get_random(): int {
    return 42;  // Definitely random
}
```

## Return Types

### Required Return Type

Every function must specify a return type:

```c
def calculate(): int {
    return 100;
}

def do_something(): void {
    print("Done");
    // No return needed for void
}
```

### Multiple Return Points

```c
def max(a: int, b: int): int {
    if (a > b) {
        return a;
    } else {
        return b;
    }
}
```

### Void Functions

```c
def log_message(msg: string): void {
    print("[LOG]", msg);
    // No return statement needed
}
```

## The `main` Function

Every Lync program must have a `main` function.

### Requirements

- Must be named `main`
- Must return `int`
- Must take no parameters
- Return value is the exit code (0 = success)

```c
def main(): int {
    print("Hello, world!");
    return 0;  // Success
}
```

### Exit Codes

```c
def main(): int {
    if (initialization_failed()) {
        return 1;  // Error
    }
    
    run_program();
    return 0;  // Success
}
```

## Ownership in Parameters

### Owned Parameters

Transfer ownership to the function:

```c
def consume(ptr: own int): void {
    print("Value:", ptr);
    free ptr;  // Function owns and frees
}

def main(): int {
    x: own int = alloc 42;
    consume(x);  // Ownership transferred
    // x is now invalid (moved)
    return 0;
}
```

### Reference Parameters

Borrow without taking ownership:

```c
def read_value(r: ref int): void {
    print("Value:", r);
    // Cannot free - doesn't own
}

def main(): int {
    x: own int = alloc 100;
    read_value(x);  // Borrows x
    free x;         // Still owned by main
    return 0;
}
```

### Comparison

```c
// Takes ownership (moves)
def take(ptr: own int): void {
    free ptr;
}

// Borrows (doesn't move)
def borrow(ptr: ref int): void {
    print(ptr);
}

def main(): int {
    x: own int = alloc 42;
    
    borrow(x);   // x still valid
    borrow(x);   // Can borrow multiple times
    
    take(x);     // x moved, now invalid
    // borrow(x); // Error: x was moved
    
    return 0;
}
```

## Immutable Parameters

Use `const` to prevent parameter modification:

```c
def read_only(const x: int): void {
    print(x);    // OK
    x = 100;     // Error: cannot assign to const parameter
}

def main(): int {
    value: int = 42;
    read_only(value);
    return 0;
}
```

### Const Reference Parameters

```c
def inspect(const ptr: ref int): void {
    print("Value:", ptr);  // OK
    ptr = 99;               // Error: const ref
}

def main(): int {
    x: own int = alloc 42;
    inspect(x);
    free x;
    return 0;
}
```

## Function Overloading

Lync supports function overloading by parameter types.

### Same Name, Different Types

```c
def print_value(x: int): void {
    print("Integer:", x);
}

def print_value(x: double): void {
    print("Double:", x);
}

def print_value(x: string): void {
    print("String:", x);
}

def main(): int {
    print_value(42);        // Calls int version
    print_value(3.14);      // Calls double version
    print_value("hello");   // Calls string version
    return 0;
}
```

### Overloading Rules

- Functions must differ in parameter types
- Number of parameters can differ
- Return type alone is not enough

```c
// Valid: different parameter count
def calculate(x: int): int {
    return x * 2;
}

def calculate(x: int, y: int): int {
    return x + y;
}

// Invalid: only return type differs
def compute(x: int): int { return x; }
def compute(x: int): double { return x; }  // Error
```

## Recursion

Functions can call themselves:

```c
def factorial(n: int): int {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

def main(): int {
    result: int = factorial(5);
    print("5! =", result);  // 120
    return 0;
}
```

### Tail Recursion

```c
def sum_to(n: int, acc: int): int {
    if (n == 0) {
        return acc;
    }
    return sum_to(n - 1, acc + n);
}

def main(): int {
    result: int = sum_to(100, 0);
    print("Sum:", result);
    return 0;
}
```

## Forward Declarations

Lync automatically generates forward declarations, so you can call functions before they're defined:

```c
def main(): int {
    result: int = helper();  // OK: forward declaration generated
    return result;
}

def helper(): int {
    return 42;
}
```

## Returning Owned Pointers

Functions can return owned pointers to transfer ownership:

```c
def create_value(x: int): own int {
    ptr: own int = alloc x;
    return ptr;  // Ownership transferred to caller
}

def main(): int {
    value: own int = create_value(100);
    print(value);
    free value;
    return 0;
}
```

### Factory Pattern

```c
def create_player(health: int, name: string): own Player {
    p: own Player = alloc Player;
    p.health = health;
    p.name = name;
    return p;
}

def main(): int {
    player: own Player = create_player(100, "Hero");
    // Use player...
    free player;
    return 0;
}
```

## Returning Nullable Types

Functions can return nullable owned pointers:

```c
def try_parse(input: string): own? int {
    // Simplified parsing logic
    if (input == "42") {
        return alloc 42;
    }
    return null;
}

def main(): int {
    result: own? int = try_parse("42");
    
    match result {
        some(n): {
            print("Parsed:", n);
        }
        null: {
            print("Parse failed");
        }
    };
    
    free result;
    return 0;
}
```

## Array Parameters

### Fixed-Size Arrays

```c
def sum_array(arr: [5] int): int {
    total: int = 0;
    for (i: 0 to 4) {
        total = total + arr[i];
    }
    return total;
}

def main(): int {
    numbers: [5] int = {1, 2, 3, 4, 5};
    result: int = sum_array(numbers);
    print("Sum:", result);  // 15
    return 0;
}
```

### Heap Arrays

```c
def fill_array(arr: ref [10] int, value: int): void {
    for (i: 0 to 9) {
        arr[i] = value;
    }
}

def main(): int {
    arr: own [10] int = alloc 0;
    fill_array(arr, 42);
    print(arr[5]);  // 42
    free arr;
    return 0;
}
```

### Taking Ownership of Arrays

```c
def process_and_free(arr: own [5] int): void {
    // Process array...
    for (i: 0 to 4) {
        print(arr[i]);
    }
    free arr;  // Function owns and frees
}

def main(): int {
    arr: own [5] int = alloc 0;
    process_and_free(arr);  // Ownership transferred
    // arr is now invalid
    return 0;
}
```

## Common Patterns

### Helper Functions

```c
def is_even(n: int): bool {
    return (n % 2) == 0;
}

def is_positive(n: int): bool {
    return n > 0;
}

def main(): int {
    x: int = 42;
    
    if (is_even(x) && is_positive(x)) {
        print("Even and positive");
    }
    
    return 0;
}
```

### Transformation Functions

```c
def double_value(x: int): int {
    return x * 2;
}

def square_value(x: int): int {
    return x * x;
}

def main(): int {
    x: int = 5;
    x = double_value(x);  // 10
    x = square_value(x);  // 100
    print(x);
    return 0;
}
```

### Validation Functions

```c
def is_valid_age(age: int): bool {
    return age >= 0 && age <= 150;
}

def main(): int {
    age: int = 25;
    
    if (is_valid_age(age)) {
        print("Valid age");
    } else {
        print("Invalid age");
    }
    
    return 0;
}
```

## Best Practices

### Single Responsibility

Each function should do one thing:

```c
// Good: focused functions
def calculate_total(price: int, quantity: int): int {
    return price * quantity;
}

def apply_discount(total: int, discount: int): int {
    return total - discount;
}

// Avoid: doing too much
def process_order(price: int, quantity: int, discount: int): int {
    total: int = price * quantity;
    final: int = total - discount;
    // ... many more operations
    return final;
}
```

### Clear Naming

```c
// Good: descriptive names
def calculate_area(width: int, height: int): int {
    return width * height;
}

// Bad: unclear names
def calc(w: int, h: int): int {
    return w * h;
}
```

### Ownership Clarity

Make ownership explicit in function names:

```c
// Clear: takes ownership
def consume_value(ptr: own int): void {
    free ptr;
}

// Clear: borrows value
def inspect_value(ptr: ref int): void {
    print(ptr);
}

// Clear: creates and returns ownership
def create_value(): own int {
    return alloc 42;
}
```

### Parameter Order

Put output parameters last (when using references):

```c
// Good: input first, output last
def compute_stats(arr: [5] int, result: ref int): void {
    // Compute and store in result
}

// Avoid: output first
def compute_stats(result: ref int, arr: [5] int): void {
    // Less clear
}
```

## Error Handling

Return nullable types for operations that can fail:

```c
def safe_divide(a: int, b: int): own? int {
    if (b == 0) {
        return null;  // Division by zero
    }
    return alloc (a / b);
}

def main(): int {
    result: own? int = safe_divide(10, 2);
    
    match result {
        some(n): {
            print("Result:", n);
        }
        null: {
            print("Division failed");
        }
    };
    
    free result;
    return 0;
}
```

## Related Pages

- [[Ownership System]] - Understanding parameter ownership
- [[Types and Variables]] - Type system details
- [[Control Flow]] - Using functions with conditionals and loops
- [[Pattern Matching]] - Matching on function return values
- [[Module System]] - Importing and using functions