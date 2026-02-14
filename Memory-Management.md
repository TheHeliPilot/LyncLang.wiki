# Memory Management

Lync provides explicit, manual memory management with compile-time safety guarantees. This page covers practical patterns and best practices for managing memory in Lync programs.

## Core Operations

### Allocation

Use `alloc` to allocate memory on the heap:

```c
ptr: own int = alloc 42;
```

**Generated C:**
```c
int* ptr = malloc(sizeof(int));
*ptr = 42;
```

### Deallocation

Use `free` to deallocate memory:

```c
free ptr;
```

**Generated C:**
```c
free(ptr);
```

### The Ownership Contract

When you allocate with `alloc`, you **must** free with `free`:

```c
def main(): int {
    ptr: own int = alloc 100;
    print(ptr);
    free ptr;  // Required
    return 0;
}
```

## Memory Safety Guarantees

### 1. No Memory Leaks

The compiler ensures every allocated pointer is freed:

```c
def main(): int {
    ptr: own int = alloc 42;
    return 0;  // Error: 'ptr' was not freed before going out of scope
}
```

**Fix:**
```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;  // OK
    return 0;
}
```

### 2. No Double Free

The compiler tracks when a pointer has been freed:

```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;
    free ptr;  // Error: use of freed variable 'ptr'
    return 0;
}
```

### 3. No Use After Free

Cannot use a pointer after freeing it:

```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;
    print(ptr);  // Error: use of freed variable 'ptr'
    return 0;
}
```

### 4. No Dangling References

References cannot outlive their owner:

```c
def get_ref(): ref int {
    local: own int = alloc 42;
    return local;  // Error: cannot return reference to local variable
}
```

## Common Patterns

### Factory Functions

Functions that create and return owned resources:

```c
def create_player(health: int): own Player {
    p: own Player = alloc Player;
    p.health = health;
    p.score = 0;
    return p;  // Ownership transferred to caller
}

def main(): int {
    player: own Player = create_player(100);
    // Use player...
    free player;  // Caller is responsible for freeing
    return 0;
}
```

### Temporary Allocations

Allocate, use, and free within a function:

```c
def process_data(size: int): void {
    buffer: own [size] int = alloc 0;
    
    // Use buffer for processing
    for (i: 0 to size - 1) {
        buffer[i] = compute(i);
    }
    
    free buffer;  // Cleanup before return
}
```

### Reallocation After Free

You can reallocate a freed variable:

```c
def main(): int {
    ptr: own int = alloc 10;
    print("First:", ptr);
    free ptr;
    
    // Reallocate is allowed
    ptr = alloc 20;
    print("Second:", ptr);
    free ptr;
    
    return 0;
}
```

The variable state transitions: `ALIVE` → `FREED` → `ALIVE` → `FREED`.

### Resource Managers

Guaranteed cleanup pattern:

```c
def with_buffer(size: int): void {
    buffer: own [size] int = alloc 0;
    
    // Do work with buffer
    process(buffer);
    
    // Guaranteed cleanup
    free buffer;
}
```

## Array Memory Management

### Heap Arrays

```c
def main(): int {
    // Allocate array
    arr: own [10] int = alloc 0;
    
    // Use array
    for (i: 0 to 9) {
        arr[i] = i * 2;
    }
    
    // Free entire array
    free arr;
    
    return 0;
}
```

**Generated C:**
```c
int* arr = malloc(10 * sizeof(int));
// ... use arr ...
free(arr);
```

### Arrays of Owned Pointers

Cascading free automatically frees all elements:

```c
def main(): int {
    ptrs: own [5] own int;
    
    // Allocate each element
    for (i: 0 to 4) {
        ptrs[i] = alloc (i * 10);
    }
    
    // One free handles all elements
    free ptrs;
    
    return 0;
}
```

**Generated C:**
```c
int** ptrs = malloc(5 * sizeof(int*));
for (int i = 0; i < 5; i++) {
    ptrs[i] = malloc(sizeof(int));
    *ptrs[i] = i * 10;
}

// Cascading free
for (int i = 0; i < 5; i++) {
    free(ptrs[i]);
}
free(ptrs);
```

## Ownership Transfer

### Transferring Between Variables

```c
def main(): int {
    a: own int = alloc 42;  // a owns memory
    b: own int = a;          // Ownership transferred to b
    
    // a is now invalid (state: MOVED)
    // print(a);  // Error: use of moved variable
    
    free b;  // b is responsible for freeing
    return 0;
}
```

### Transferring to Functions

```c
def consume(ptr: own int): void {
    print("Consuming:", ptr);
    free ptr;  // Function takes ownership and frees
}

def main(): int {
    x: own int = alloc 100;
    consume(x);  // Ownership transferred
    // x is now invalid
    return 0;
}
```

### Returning Ownership

```c
def create(): own int {
    local: own int = alloc 42;
    return local;  // Ownership transferred to caller
}

def main(): int {
    value: own int = create();
    // Caller now owns the memory
    free value;
    return 0;
}
```

## Borrowing (Non-Owning Access)

Use references to access data without taking ownership:

```c
def inspect(r: ref int): void {
    print("Value:", r);
    // Cannot free - doesn't own
}

def main(): int {
    ptr: own int = alloc 100;
    
    inspect(ptr);  // Borrow (doesn't transfer ownership)
    inspect(ptr);  // Can borrow multiple times
    
    free ptr;  // Still responsible for freeing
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
    
    // Both still valid
    free x;
    free y;
    return 0;
}
```

## Nullable Owned Pointers

### Allocation Can Fail

Operations that can fail return nullable owned pointers:

```c
include std.io.read_int;

def main(): int {
    input: own? int = read_int();
    
    match input {
        some(n): {
            print("Got:", n);
        }
        null: {
            print("Failed to read");
        }
    };
    
    free input;  // Must free even if null
    return 0;
}
```

### Safe Optional Returns

```c
def try_allocate(size: int): own? Buffer {
    if (size <= 0) {
        return null;  // Invalid size
    }
    
    buffer: own Buffer = alloc Buffer;
    initialize(buffer, size);
    return buffer;
}

def main(): int {
    buf: own? Buffer = try_allocate(1024);
    
    match buf {
        some(b): {
            use_buffer(b);
        }
        null: {
            print("Allocation failed");
        }
    };
    
    free buf;
    return 0;
}
```

## Memory Lifetimes

### Local Scope

Memory allocated in a scope must be freed before the scope ends:

```c
def main(): int {
    if (condition) {
        temp: own int = alloc 50;
        print(temp);
        free temp;  // Must free before `}` 
    }
    
    return 0;
}
```

### Function Scope

Memory allocated in a function must be freed before return:

```c
def process(): void {
    data: own [100] int = alloc 0;
    
    // Process data...
    
    free data;  // Must free before return
}
```

**Unless** ownership is transferred:

```c
def create_data(): own [100] int {
    data: own [100] int = alloc 0;
    // Initialize data...
    return data;  // Ownership transferred, no free needed
}
```

## Performance Considerations

### Stack vs Heap

**Stack allocation** (automatic):
- Very fast (just adjust stack pointer)
- Limited size (typically 1-8 MB total)
- Automatically cleaned up

**Heap allocation** (with `alloc`):
- Slower (involves allocator)
- Can be very large
- Manual management required

### When to Use Each

Use **stack** for:
- Small, fixed-size arrays: `arr: [10] int`
- Local variables: `x: int = 5`

Use **heap** (`own`) for:
- Large data structures
- Dynamic sizes: `arr: own [size] int`
- Data that outlives the function

### Example: Stack vs Heap Choice

```c
// Good: small, fixed size → stack
def quick_sort_5(arr: [5] int): void {
    // Array on stack
}

// Good: large, dynamic size → heap
def process_large(size: int): void {
    data: own [size] int = alloc 0;
    // ... process ...
    free data;
}

// Bad: large fixed size on stack (may overflow)
def bad(): void {
    huge: [1000000] int;  // Too large for stack!
}

// Better: large data on heap
def good(): void {
    huge: own [1000000] int = alloc 0;
    // ... use ...
    free huge;
}
```

## Common Mistakes

### Forgetting to Free

```c
// Wrong
def leak(): void {
    data: own int = alloc 42;
    // Error: data not freed
}

// Correct
def no_leak(): void {
    data: own int = alloc 42;
    free data;
}
```

### Double Free

```c
// Wrong
def double_free(): void {
    ptr: own int = alloc 42;
    free ptr;
    free ptr;  // Error: already freed
}

// Correct: free only once
def correct(): void {
    ptr: own int = alloc 42;
    free ptr;
}
```

### Using After Free

```c
// Wrong
def use_after_free(): void {
    ptr: own int = alloc 42;
    free ptr;
    print(ptr);  // Error: use after free
}

// Correct: use before free
def correct(): void {
    ptr: own int = alloc 42;
    print(ptr);
    free ptr;
}
```

### Returning Local References

```c
// Wrong
def bad(): ref int {
    local: own int = alloc 42;
    return local;  // Error: dangling reference
    // local will be freed when function returns
}

// Correct: return ownership
def good(): own int {
    local: own int = alloc 42;
    return local;  // Ownership transferred
}
```

## Best Practices

### 1. Free Close to Allocation

Keep allocations and frees close together:

```c
// Good
def process(): void {
    buffer: own [100] int = alloc 0;
    work_with(buffer);
    free buffer;  // Close to allocation
}

// Avoid: far apart
def process(): void {
    buffer: own [100] int = alloc 0;
    // ... hundreds of lines ...
    free buffer;  // Easy to forget
}
```

### 2. Use Factory Functions

Encapsulate allocation logic:

```c
def create_config(): own Config {
    cfg: own Config = alloc Config;
    cfg.timeout = 30;
    cfg.retries = 3;
    return cfg;
}

def main(): int {
    config: own Config = create_config();
    use_config(config);
    free config;
    return 0;
}
```

### 3. Prefer Borrowing

Only take ownership when necessary:

```c
// Good: borrow when you don't need ownership
def print_value(r: ref int): void {
    print("Value:", r);
}

// Wasteful: taking ownership just to print
def print_value_bad(ptr: own int): void {
    print("Value:", ptr);
    free ptr;
}
```

### 4. Document Ownership

Make ownership clear in function names:

```c
// Clear: takes ownership
def consume_data(data: own Data): void {
    process(data);
    free data;
}

// Clear: borrows data
def inspect_data(data: ref Data): void {
    print_stats(data);
}

// Clear: creates and returns ownership
def create_data(): own Data {
    return alloc Data;
}
```

### 5. Use RAII-Style Patterns

Allocate at the start, free at the end:

```c
def process_with_buffer(): void {
    buffer: own [1024] int = alloc 0;
    
    // All logic here
    step1(buffer);
    step2(buffer);
    step3(buffer);
    
    free buffer;  // Guaranteed cleanup
}
```

## Debug Tips

### Trace Allocations

Use print statements during development:

```c
def main(): int {
    print("[DEBUG] Allocating buffer");
    buffer: own [100] int = alloc 0;
    
    print("[DEBUG] Using buffer");
    process(buffer);
    
    print("[DEBUG] Freeing buffer");
    free buffer;
    
    return 0;
}
```

### Compiler Error Messages

The compiler provides helpful error messages:

```
error: 'ptr' was not freed before going out of scope
  --> example.lync:5:1
   |
 2 |     ptr: own int = alloc 42;
   |     ^^^ variable must be freed
```

## Related Pages

- [[Ownership System]] - Core ownership concepts
- [[Types and Variables]] - `own` and `ref` types
- [[Arrays]] - Array memory management
- [[Nullable Types]] - Memory management with nullables
- [[Functions]] - Ownership transfer in parameters