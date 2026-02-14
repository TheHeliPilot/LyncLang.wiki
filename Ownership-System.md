# Ownership System

Lync's ownership system provides memory safety guarantees at compile time, preventing common bugs like memory leaks, double frees, and use-after-free errors—all without runtime garbage collection.

## Core Concepts

### Manual Memory Management

Unlike garbage-collected languages, Lync gives you explicit control:

```c
def main(): int {
    ptr: own int = alloc 42;  // Allocate on heap
    print("Value:", ptr);
    free ptr;                  // Deallocate
    return 0;
}
```

### Zero-Cost Abstractions

The ownership system operates entirely at compile time:
- **No runtime overhead**
- **No garbage collector**
- **No reference counting**

The compiler tracks ownership and validates memory operations, then generates clean C code.

## Ownership Qualifiers

Lync has two ownership qualifiers for pointers.

### `own` - Owned Pointers

Owned pointers have **exclusive ownership** of heap memory.

```c
ptr: own int = alloc 100;
```

**Rules:**
1. Must be allocated with `alloc`
2. Must be freed with `free`
3. Cannot be copied (only moved)
4. Ownership can be transferred

**Example:**

```c
def main(): int {
    x: own int = alloc 42;
    // x owns the memory
    
    free x;
    // x no longer owns anything
    
    return 0;
}
```

### `ref` - Borrowed References

References are **non-owning** pointers for temporary access.

```c
def print_value(r: ref int): void {
    print("Value:", r);
    // r borrows the value, doesn't own it
}

def main(): int {
    ptr: own int = alloc 100;
    print_value(ptr);  // Borrow ptr as ref
    free ptr;          // ptr still owns, so we free it
    return 0;
}
```

**Rules:**
1. Cannot be freed (they don't own)
2. Must not outlive the owner
3. Can be copied freely
4. Automatically created from `own` when needed

## Compile-Time Checks

The compiler tracks ownership state and prevents dangerous operations.

### Preventing Double Free

```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;
    free ptr;  // Error: use of freed variable 'ptr'
    return 0;
}
```

### Preventing Use After Free

```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;
    print(ptr);  // Error: use of freed variable 'ptr'
    return 0;
}
```

### Preventing Memory Leaks

```c
def main(): int {
    ptr: own int = alloc 42;
    // Error: 'ptr' was not freed before going out of scope
    return 0;
}
```

You must explicitly free owned memory:

```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;  // OK
    return 0;
}
```

### Preventing Dangling References

```c
def get_ref(): ref int {
    local: own int = alloc 42;
    return local;  // Error: cannot return reference to local variable
}
```

References cannot outlive their owner.

## Ownership States

The compiler tracks three states for owned pointers:

1. **`ALIVE`** - Allocated and usable
2. **`FREED`** - Deallocated, cannot be used
3. **`MOVED`** - Ownership transferred elsewhere

### State Transitions

```c
def main(): int {
    ptr: own int = alloc 42;  // ALIVE
    
    print(ptr);  // OK: ALIVE
    
    free ptr;    // → FREED
    
    print(ptr);  // Error: FREED
    
    return 0;
}
```

### Reallocation After Free

You can reallocate a freed variable:

```c
def main(): int {
    ptr: own int = alloc 10;
    print("First:", ptr);
    free ptr;  // → FREED
    
    ptr = alloc 20;  // FREED → ALIVE
    print("Second:", ptr);
    free ptr;
    
    return 0;
}
```

## Ownership Transfer

Ownership can be transferred between variables.

### Simple Transfer

```c
def main(): int {
    a: own int = alloc 42;  // a is ALIVE
    b: own int = a;          // a → MOVED, b → ALIVE
    
    print(b);  // OK
    print(a);  // Error: a was moved
    
    free b;    // Free through b
    return 0;
}
```

### Transfer Through Function Call

```c
def take_ownership(ptr: own int): void {
    print("Received:", ptr);
    free ptr;  // Callee frees
}

def main(): int {
    x: own int = alloc 100;
    take_ownership(x);  // Ownership transferred
    // x is now MOVED
    return 0;
}
```

### Transfer Through Return

```c
def create_value(): own int {
    local: own int = alloc 42;
    return local;  // Ownership transferred to caller
}

def main(): int {
    value: own int = create_value();
    free value;
    return 0;
}
```

## Borrowing

References allow temporary access without transferring ownership.

### Basic Borrowing

```c
def use_value(r: ref int): void {
    print("Value:", r);
    // No free needed - ref doesn't own
}

def main(): int {
    ptr: own int = alloc 100;
    use_value(ptr);  // ptr borrowed as ref
    free ptr;        // ptr still owns, so we free
    return 0;
}
```

### Multiple Borrows

```c
def sum(a: ref int, b: ref int): int {
    return a + b;
}

def main(): int {
    x: own int = alloc 10;
    y: own int = alloc 20;
    
    result: int = sum(x, y);  // Both borrowed
    
    print("Sum:", result);
    
    free x;
    free y;
    return 0;
}
```

### Borrow Rules

1. **Multiple readers** - Can have many `ref` to same data
2. **No writers while borrowed** - Cannot free while refs exist
3. **Lifetime bound** - References cannot outlive owner

## Immutability

Immutability is tracked alongside ownership.

### Immutable Owned Pointers

```c
def main(): int {
    const ptr: own int = alloc 42;
    ptr = 84;    // Error: cannot assign to immutable reference
    free ptr;    // OK: can still free
    return 0;
}
```

### Const Propagation to References

References inherit const-ness from the owner:

```c
def try_modify(r: ref int): void {
    r = 100;  // Error if owner is const
}

def main(): int {
    const ptr: own int = alloc 42;
    try_modify(ptr);  // Error: r is implicitly const
    free ptr;
    return 0;
}
```

### Const Parameters

```c
def read_only(const r: ref int): void {
    print(r);  // OK
    r = 100;   // Error: r is const
}

def main(): int {
    ptr: own int = alloc 42;
    read_only(ptr);
    free ptr;
    return 0;
}
```

## Arrays and Ownership

Ownership extends to arrays with special rules.

### Owned Arrays

```c
def main(): int {
    arr: own [5] int = alloc 0;
    arr[0] = 10;
    free arr;  // Frees entire array
    return 0;
}
```

### Arrays of Owned Pointers

```c
def main(): int {
    ptrs: own [3] own int;
    
    ptrs[0] = alloc 10;
    ptrs[1] = alloc 20;
    ptrs[2] = alloc 30;
    
    free ptrs;  // Cascading free: frees all elements, then array
    return 0;
}
```

The compiler automatically generates cascading free for arrays of owned pointers.

## Common Patterns

### Factory Functions

```c
def create_player(health: int): own Player {
    p: own Player = alloc Player;
    p.health = health;
    return p;  // Transfer ownership to caller
}

def main(): int {
    player: own Player = create_player(100);
    // Use player...
    free player;
    return 0;
}
```

### Resource Managers

```c
def with_file(path: string, callback: ref void): void {
    file: own File = alloc File;
    open_file(file, path);
    
    callback(file);  // Borrow to callback
    
    close_file(file);
    free file;  // Guaranteed cleanup
}
```

### Temporary Allocations

```c
def process_data(size: int): void {
    buffer: own [size] int = alloc 0;
    
    // Use buffer...
    for (i: 0 to size - 1) {
        buffer[i] = i * 2;
    }
    
    free buffer;  // Cleanup before return
}
```

## Compiler Diagnostics

The compiler provides helpful error messages for ownership violations.

### Example: Use After Free

```c
ptr: own int = alloc 42;
free ptr;
print(ptr);
```

Error:
```
error: use of freed variable 'ptr'
  --> example.lync:3:7
   |
 2 |     free ptr;
   |          --- variable freed here
 3 |     print(ptr);
   |           ^^^ use of freed variable
```

### Example: Missing Free

```c
ptr: own int = alloc 42;
return 0;
```

Error:
```
error: 'ptr' was not freed before going out of scope
  --> example.lync:1:5
   |
 1 |     ptr: own int = alloc 42;
   |     ^^^ variable must be freed
```

## Best Practices

### Ownership Guidelines

1. **Prefer borrowing** - Use `ref` when you don't need ownership
2. **Transfer sparingly** - Only transfer when necessary
3. **Free close to allocation** - Minimize lifetime of owned resources
4. **Use const** - Make owned pointers const when they won't be reassigned

### Code Organization

```c
// Good: Clear ownership
def process(): void {
    data: own int = alloc 100;
    work_with(data);  // Borrow
    free data;
}

// Good: Ownership transfer explicit
def create(): own int {
    return alloc 42;
}

// Bad: Unclear ownership
def ambiguous(ptr: own int): void {
    // Does this function free ptr? Unclear!
}
```

### Error Handling

```c
def safe_operation(): own? Result {
    resource: own Resource = alloc Resource;
    
    if (initialize(resource)) {
        return resource;  // Success
    } else {
        free resource;
        return null;  // Failure
    }
}
```

## Related Pages

- [[Memory Management]] - Practical memory patterns
- [[Nullable Types]] - Handling optional owned pointers
- [[Types and Variables]] - Type system overview
- [[Functions]] - Parameter passing and ownership
- [[Arrays]] - Array ownership rules