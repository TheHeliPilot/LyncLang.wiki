Lync is a statically typed language with explicit type annotations. This page covers all available types and how to declare variables.

Primitive Types
---------------

Type | Description | C Equivalent | Example -- | -- | -- | -- int | Signed integer | int | 42, -17 float | 32-bit floating point | float | 3.14f double | 64-bit floating point | double | 3.14159 bool | Boolean | bool | true, false char | Single character | char | 'A', '\\n' string | String literal (read-only) | const char\* | "hello" void | No return value | void | (functions only)

### Integer Type

```c
x: int = 42;
negative: int = -17;
zero: int = 0;
```

Lync's `int` type maps directly to C's `int` (typically 32-bit).

### Floating Point Types

```c
// Single precision (32-bit)
pi_float: float = 3.14;
    
// Double precision (64-bit)
pi_double: double = 3.14159265359;
```    

### Boolean Type

```c
alive: bool = true;
dead: bool = false;
    
// In conditions
if (alive) {
    print("Still alive!");
}
```

### Character Type

```c
letter: char = 'A';
newline: char = '\n';
tab: char = '\t';
quote: char = '\'';
```    

**Escape sequences:**

*   `\n` - Newline
*   `\t` - Tab
*   `\\` - Backslash
*   `\'` - Single quote
*   `\0` - Null character

### String Type

String literals are immutable by default:

```c
message: string = "Hello, world!";
print(message);
```    

For mutable strings, use `own string`:

```c
text: own string = alloc "hello";
text[0] = 'H';  // Now "Hello"
free text;
```    

Variable Declaration
--------------------

All variables require explicit type annotations.

### Basic Syntax

```c
name: type = value;
```

Examples:

```c
count: int = 0;
temperature: double = 98.6;
active: bool = true;
grade: char = 'A';
``` 

### Uninitialized Variables

Non-array variables **must** be initialized:

```c
x: int;  // Error: variable must be initialized
```

Exception: Arrays can be declared without initialization (see \[\[Arrays\]\]).

### Type Inference

Lync does **not** have type inference. Types must be explicitly specified:

```c
x := 42;  // Error: not supported in Lync
x: int = 42;  // Correct
```

Mutability
----------

Variables are **mutable** by default.

### Mutable Variables

```c
counter: int = 0;
counter = counter + 1;  // OK
counter = 10;           // OK
```

### Immutable Variables

Use `const` to make variables immutable:

```c
const max_size: int = 100;
max_size = 200;  // Error: cannot assign to 'max_size', variable is immutable
```    

**Use `const` for:**

*   Constants that never change
*   Configuration values
*   Magic numbers with semantic meaning

```c
const PI: double = 3.14159265359;
const MAX_PLAYERS: int = 4;
const DEFAULT_NAME: string = "Player";
```

Pointer Types
-------------

Lync has two pointer types with ownership semantics.

### Owned Pointers (`own`)

Owned pointers have exclusive ownership of their data.

```c
ptr: own int = alloc 42;
free ptr;
```

**Rules:**

*   Must be freed with `free`
*   Cannot be copied (only moved)
*   Compiler tracks ownership state

### Reference Pointers (`ref`)

References are non-owning pointers for temporary access.

```c
def use_value(r: ref int): void {
    print("Value:", r);
}
    
def main(): int {
    ptr: own int = alloc 100;
    use_value(ptr);  // Borrows, doesn't transfer ownership
    free ptr;        // Still owned by main
    return 0;
}
```

**Rules:**

*   Cannot outlive the owned pointer
*   Cannot be freed
*   Compiler prevents dangling references

See \[\[Ownership System\]\] for details.

Nullable Types
--------------

Add `?` to pointer types to make them nullable:

```c
maybe_value: own? int = alloc 42;
maybe_ref: ref? int = null;
```    

**Nullable types:**

*   Can hold `null`
*   Must be unwrapped with `match` before use
*   See \[\[Nullable Types\]\] for details

Type Compatibility
------------------

Lync enforces strict type checking.

### Implicit Conversions

**Not allowed:**

```c
x: int = 42;
y: double = x;  // Error: type mismatch
```

### Explicit Conversions

Lync doesn't have built-in casting yet. Manual conversion required:

```c
// Integer to double (manual)
i: int = 42;
d: double = 42.0;  // Must specify literal
```    

Arrays
------

Arrays are first-class types in Lync. See \[\[Arrays\]\] for full documentation.

### Quick Reference

```c
// Stack array
arr: [5] int = {1, 2, 3, 4, 5};
    
// Heap array
heap_arr: own [10] int = alloc 0;
    
// Array of pointers
ptrs: [3] own int;
```    

Variable Scope
--------------

Variables are scoped to their declaration block.

```c
def main(): int {
    x: int = 10;  // Scoped to main
        
    if (true) {
        y: int = 20;  // Scoped to if block
        print(x, y);  // Both accessible
    }
        
    print(x);    // OK
    print(y);    // Error: y not in scope
        
    return 0;
}
```

Shadowing
---------

Variables can shadow outer scope variables:

```c
def main(): int {
    x: int = 10;
    print(x);  // 10
        
    if (true) {
        x: int = 20;  // Shadows outer x
        print(x);     // 20
    }
        
    print(x);  // 10 (outer x)
    return 0;
}
``` 

Related Pages
-------------

*   \[\[Functions\]\] - Function parameters and return types
*   \[\[Ownership System\]\] - `own` and `ref` types
*   \[\[Nullable Types\]\] - Handling optional values
*   \[\[Arrays\]\] - Array types and operations
*   \[\[Operators\]\] - Operations on types