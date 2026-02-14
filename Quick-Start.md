

Get started with Lync in minutes with these essential examples.

## Hello World

Create a file named `hello.lync`:

```c
def main(): int {
    print("Hello, world!");
    return 0;
}
```

Compile and run:

```bash
# Compile to executable
lync hello.lync

# Run the program
./hello
```

Or compile and run in one step:

```bash
lync run hello.lync
```

Output:
```
Hello, world!
```

## Basic Variables

```c
def main(): int {
    x: int = 42;
    alive: bool = true;
    pi: double = 3.14;
    
    print("x =", x);
    print("alive =", alive);
    print("pi =", pi);
    
    return 0;
}
```

**Key points:**
- Type annotations are **required** on all variables
- Variables are **mutable** by default
- Use `const` for immutable values

## Immutable Variables

```c
def main(): int {
    const max: int = 100;
    max = 200;  // Error: cannot assign to 'max', variable is immutable
    return 0;
}
```

## Functions

```c
def add(a: int, b: int): int {
    return a + b;
}

def greet(name: string): void {
    print("Hello,", name);
}

def main(): int {
    result: int = add(3, 4);
    print("3 + 4 =", result);
    
    greet("Alice");
    
    return 0;
}
```

## Control Flow

### If Statement

```c
def main(): int {
    x: int = 10;
    
    if (x > 5) {
        print("x is greater than 5");
    } else {
        print("x is 5 or less");
    }
    
    return 0;
}
```

### For Loop

```c
def main(): int {
    for (i: 0 to 4) {
        print("i =", i);
    }
    return 0;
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

### While Loop

```c
def main(): int {
    i: int = 0;
    while (i < 5) {
        print(i);
        i = i + 1;
    }
    return 0;
}
```

## Memory Management

Lync provides explicit control over heap memory with `alloc` and `free`.

### Basic Allocation

```c
def main(): int {
    ptr: own int = alloc 42;
    print("Value:", ptr);
    free ptr;
    return 0;
}
```

**Key concepts:**
- `own` indicates ownership of heap memory
- `alloc` allocates memory
- `free` deallocates memory
- Compiler prevents double-free and use-after-free

### Reallocation

```c
def main(): int {
    ptr: own int = alloc 10;
    print("First value:", ptr);
    free ptr;
    
    ptr = alloc 20;  // Reallocation is allowed
    print("Second value:", ptr);
    free ptr;
    
    return 0;
}
```

## Arrays

### Stack Arrays

```c
def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    
    print("First element:", arr[0]);
    print("Last element:", arr[4]);
    
    arr[0] = 10;
    print("Modified first:", arr[0]);
    
    return 0;
}
```

### Heap Arrays

```c
def main(): int {
    arr: own [5] int = alloc 0;
    
    for (i: 0 to 4) {
        arr[i] = i * 2;
    }
    
    print("arr[2] =", arr[2]);
    
    free arr;
    return 0;
}
```

## Nullable Types

Handle optional values safely with nullable types.

```c
include std.io.read_int;

def main(): int {
    print("Enter a number:");
    num: own? int = read_int();
    
    match num {
        some(n): {
            print("You entered:", n);
        }
        null: {
            print("Invalid input");
        }
    };
    
    free num;
    return 0;
}
```

**Key points:**
- `?` makes a pointer type nullable
- Must unwrap with `some()` before use (either by using `match` or `if`)
- Ensures null safety at compile time

## Pattern Matching

```c
def check_value(x: int): void {
    match x {
        0: {
            print("zero");
        }
        1: {
            print("one");
        }
        default: {
            print("other");
        }
    };
}

def main(): int {
    check_value(0);
    check_value(1);
    check_value(42);
    return 0;
}
```

## Using the Module System

Split your code across files and import functions.

**math.lync:**
```c
def square(x: int): int {
    return x * x;
}
```

**main.lync:**
```c
include math.*;

def main(): int {
    result: int = square(5);
    print("5^2 =", result);
    return 0;
}
```

Compile:
```bash
lync main.lync
```

The compiler automatically includes referenced files.

## Standard Library

Lync includes a standard library with I/O functions.

```c
include std.io.*;

def main(): int {
    print("Enter your name:");
    name: own? string = read_str();
    
    match name {
        some(n): {
            print("Hello,", n);
        }
        null: {
            print("No input received");
        }
    };
    
    free name;
    return 0;
}
```

Available functions:
- `read_int()` - Read integer
- `read_str()` - Read string
- `read_bool()` - Read boolean
- `read_char()` - Read character
- `read_key()` - Read single key press

## Next Steps

- [[Types and Variables]] - Learn all available types
- [[Functions]] - Function syntax and features
- [[Ownership System]] - Master memory safety
- [[Pattern Matching]] - Advanced matching patterns
- [[Arrays]] - Working with arrays in depth