#Arrays

Lync provides powerful array support with both stack and heap allocation. The ownership system extends to arrays, ensuring memory safety at compile time.

## Array Declaration Syntax

Lync uses **prefix syntax** for array size: `[size] type`

This combines with ownership qualifiers to create distinct array types:

| Syntax | Description | C Equivalent |
|--------|-------------|--------------|
| [5] int | 5 ints on stack | int arr[5] |
| own [5] int | Pointer to 5 ints (heap) | int* arr |
| [5] own int | 5 pointers on stack | int* arr[5] |
| own [5] own int | Pointer to 5 pointers (heap) | int** arr |

## Stack Arrays

### Fixed-Size Arrays

Arrays with **constant size** can be initialized with array literals:

```c
def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    
    print("First:", arr[0]);   // 1
    print("Last:", arr[4]);    // 5
    
    return 0;
}
```

### Element Access

```c
def main(): int {
    arr: [3] int = {10, 20, 30};
    
    // Read
    x: int = arr[1];  // 20
    
    // Write
    arr[1] = 25;
    print(arr[1]);  // 25
    
    return 0;
}
```

### Variable-Length Arrays (VLA)

Arrays with **variable size** must be declared uninitialized:

```c
def main(): int {
    size: int = 5;
    arr: [size] int;  // Uninitialized VLA
    
    // Must initialize elements manually
    for (i: 0 to size - 1) {
        arr[i] = i * 2;
    }
    
    print(arr[0], arr[1], arr[2]);  // 0, 2, 4
    
    return 0;
}
```

**Why?** This is a C language limitation—VLAs cannot be initialized with literals.

### Built-in `length()` Function

Get the compile-time size of stack arrays:

```c
def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    len: int = length(arr);  // 5
    
    for (i: 0 to len - 1) {
        print(arr[i]);
    }
    
    return 0;
}
```

## Heap Arrays

### Basic Heap Arrays

Use `own [size] type` for heap-allocated arrays:

```c
def main(): int {
    arr: own [10] int = alloc 0;
    
    for (i: 0 to 9) {
        arr[i] = i * 10;
    }
    
    print(arr[5]);  // 50
    
    free arr;  // Must free
    return 0;
}
```

### Dynamic Size

Heap arrays can have runtime-determined sizes:

```c
def main(): int {
    size: int = 10;
    arr: own [size] int = alloc 0;
    
    for (i: 0 to size - 1) {
        arr[i] = i;
    }
    
    free arr;
    return 0;
}
```

## Arrays of Pointers

### Stack Arrays of Owned Pointers

Each element is an owned pointer:

```c
def main(): int {
    ptrs: [3] own int;
    
    ptrs[0] = alloc 10;
    ptrs[1] = alloc 20;
    ptrs[2] = alloc 30;
    
    print(ptrs[0], ptrs[1], ptrs[2]);
    
    // Must free each element
    free ptrs[0];
    free ptrs[1];
    free ptrs[2];
    
    return 0;
}
```

### Heap Arrays of Owned Pointers

**Cascading free** - automatically frees all elements:

```c
def main(): int {
    ptrs: own [5] own int;
    
    for (i: 0 to 4) {
        ptrs[i] = alloc (i * 10);
    }
    
    print(ptrs[3]);  // 30
    
    free ptrs;  // Automatically frees all elements, then array
    return 0;
}
```

The compiler generates:

```c
for (int i = 0; i < 5; i++) {
    free(ptrs[i]);
}
free(ptrs);
```

## Compile-Time Bounds Checking

The compiler validates constant indices on constant-sized arrays.

### Valid Access

```c
def main(): int {
    arr: [3] int = {1, 2, 3};
    
    x: int = arr[0];  // OK
    y: int = arr[2];  // OK (last valid index)
    
    return 0;
}
```

### Out-of-Bounds Error

```c
def main(): int {
    arr: [3] int = {1, 2, 3};
    
    x: int = arr[3];  // Error: index 3 out of bounds (valid: 0 to 2)
    
    return 0;
}
```

Compiler output:

```
error: array index 3 out of bounds for array of size 3
  --> example.lync:4:16
   |
 4 |     x: int = arr[3];
   |                  ^ valid indices are 0 to 2
```

### Negative Index Error

```c
def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    
    x: int = arr[-1];  // Error: index -1 is negative
    
    return 0;
}
```

### Runtime Indices

Variable indices cannot be checked at compile time:

```c
def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    i: int = 10;
    
    x: int = arr[i];  // No compile-time check (would need runtime bounds checking)
    
    return 0;
}
```

## Array Assignment Rules

### Direct Assignment Blocked

Prevents accidental full array copies:

```c
def main(): int {
    arr1: [5] int = {1, 2, 3, 4, 5};
    arr2: [5] int = arr1;  // Error: direct array assignment not allowed
    
    return 0;
}
```

### Element-Wise Assignment Allowed

```c
def main(): int {
    src: [5] int = {1, 2, 3, 4, 5};
    dst: [5] int;
    
    for (i: 0 to 4) {
        dst[i] = src[i];  // OK
    }
    
    return 0;
}
```

## Multi-Dimensional Arrays

Lync supports nested arrays:

```c
def main(): int {
    // 2D array: 3 rows, 4 columns
    matrix: [3] [4] int;
    
    for (i: 0 to 2) {
        for (j: 0 to 3) {
            matrix[i][j] = i * 4 + j;
        }
    }
    
    print(matrix[1][2]);  // Element at row 1, col 2
    
    return 0;
}
```

### Heap 2D Arrays

```c
def main(): int {
    rows: int = 3;
    cols: int = 4;
    
    matrix: own [rows] own [cols] int;
    
    for (i: 0 to rows - 1) {
        matrix[i] = alloc 0;
        for (j: 0 to cols - 1) {
            matrix[i][j] = i + j;
        }
    }
    
    free matrix;  // Cascading free handles all allocations
    return 0;
}
```

## Passing Arrays to Functions

### Stack Arrays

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
def fill_array(arr: ref [10] int): void {
    for (i: 0 to 9) {
        arr[i] = i * i;
    }
}

def main(): int {
    arr: own [10] int = alloc 0;
    fill_array(arr);  // Pass by reference
    print(arr[5]);    // 25
    free arr;
    return 0;
}
```

### Ownership Transfer

```c
def take_array(arr: own [5] int): void {
    print(arr[0]);
    free arr;  // Function takes ownership and frees
}

def main(): int {
    arr: own [5] int = alloc 0;
    take_array(arr);  // Ownership transferred
    // arr is now invalid (moved)
    return 0;
}
```

## Common Patterns

### Array Initialization

```c
def fill_sequential(arr: ref [10] int): void {
    for (i: 0 to 9) {
        arr[i] = i;
    }
}

def main(): int {
    arr: [10] int;
    fill_sequential(arr);
    return 0;
}
```

### Array Search

```c
def find(arr: [5] int, target: int): int {
    for (i: 0 to 4) {
        if (arr[i] == target) {
            return i;
        }
    }
    return -1;  // Not found
}

def main(): int {
    numbers: [5] int = {10, 20, 30, 40, 50};
    index: int = find(numbers, 30);
    print("Found at index:", index);  // 2
    return 0;
}
```

### Array Reversal

```c
def reverse(arr: ref [5] int): void {
    for (i: 0 to 2) {  // Only go to middle
        temp: int = arr[i];
        arr[i] = arr[4 - i];
        arr[4 - i] = temp;
    }
}

def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    reverse(arr);
    print(arr[0], arr[4]);  // 5, 1
    return 0;
}
```

### Dynamic Buffer

```c
def create_buffer(size: int): own [size] int {
    buffer: own [size] int = alloc 0;
    
    for (i: 0 to size - 1) {
        buffer[i] = 0;
    }
    
    return buffer;  // Transfer ownership
}

def main(): int {
    buf: own [100] int = create_buffer(100);
    // Use buffer...
    free buf;
    return 0;
}
```

## Performance Considerations

### Stack vs Heap

**Stack arrays:**
- Faster allocation (no malloc)
- Automatic cleanup (no free needed)
- Size limited by stack size
- Best for small, fixed-size arrays

**Heap arrays:**
- Slower allocation (malloc overhead)
- Manual cleanup required
- Can be very large
- Best for large or dynamic-size arrays

### Array Bounds

Lync provides compile-time bounds checking for constant indices, which has **zero runtime cost**.

Variable indices cannot be checked at compile time and require runtime validation if needed:

```c
def safe_access(arr: [10] int, index: int): int {
    if (index >= 0 && index < 10) {
        return arr[index];
    }
    return -1;  // Error value
}
```

## Limitations

1. **VLA initialization** - Variable-sized stack arrays cannot use array literals (C limitation)
2. **Direct assignment** - Full array copy blocked (use element-wise loops)
3. **Type flexibility** - Array size is part of the type (can't pass different sizes to same function)

## Best Practices

### Use Appropriate Storage

```c
// Good: Small, fixed array on stack
def process(): void {
    buffer: [16] int = {0};
}

// Good: Large or dynamic array on heap
def process(size: int): void {
    buffer: own [size] int = alloc 0;
    // ...
    free buffer;
}
```

### Validate Runtime Indices

```c
def safe_get(arr: [10] int, index: int): int {
    if (index < 0 || index >= 10) {
        print("Error: index out of bounds");
        return 0;
    }
    return arr[index];
}
```

### Use `length()` for Loops

```c
def sum(arr: [5] int): int {
    total: int = 0;
    len: int = length(arr);
    
    for (i: 0 to len - 1) {
        total = total + arr[i];
    }
    
    return total;
}
```

## Related Pages

- [[Types and Variables]] - Array type syntax
- [[Ownership System]] - Memory management for arrays
- [[Functions]] - Passing arrays as parameters
- [[Control Flow]] - Looping over arrays
- [[Memory Management]] - Heap allocation patterns