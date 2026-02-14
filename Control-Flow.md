# Control Flow

Lync provides standard control flow constructs for conditionals and loops.

## If Statements

### Basic If

```c
def main(): int {
    x: int = 10;
    
    if (x > 5) {
        print("x is greater than 5");
    }
    
    return 0;
}
```

### If-Else

```c
def main(): int {
    age: int = 18;
    
    if (age >= 18) {
        print("Adult");
    } else {
        print("Minor");
    }
    
    return 0;
}
```

### If-Else If-Else

```c
def main(): int {
    score: int = 85;
    
    if (score >= 90) {
        print("Grade: A");
    } else if (score >= 80) {
        print("Grade: B");
    } else if (score >= 70) {
        print("Grade: C");
    } else {
        print("Grade: F");
    }
    
    return 0;
}
```

### Nested If

```c
def main(): int {
    x: int = 10;
    y: int = 20;
    
    if (x > 5) {
        if (y > 15) {
            print("Both conditions met");
        }
    }
    
    return 0;
}
```

## Conditions

### Comparison Operators

```c
x == y  // Equal
x != y  // Not equal
x < y   // Less than
x <= y  // Less than or equal
x > y   // Greater than
x >= y  // Greater than or equal
```

### Logical Operators

```c
// AND
if (x > 5 && y < 10) {
    print("Both true");
}

// OR
if (x == 0 || y == 0) {
    print("At least one is zero");
}

// NOT
if (!(x == 0)) {
    print("x is not zero");
}
```

### Boolean Values

```c
alive: bool = true;
dead: bool = false;

if (alive) {
    print("Still alive");
}

if (!dead) {
    print("Not dead");
}
```

## For Loops

### Range-Based For

Lync uses `to` for inclusive ranges:

```c
def main(): int {
    for (i: 0 to 4) {
        print(i);
    }
    return 0;
}
```

Output:
```
0
1
2
3
4
```

### Iterating Arrays

```c
def main(): int {
    arr: [5] int = {10, 20, 30, 40, 50};
    
    for (i: 0 to 4) {
        print(arr[i]);
    }
    
    return 0;
}
```

### Using `length()`

```c
def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    len: int = length(arr);
    
    for (i: 0 to len - 1) {
        print(arr[i]);
    }
    
    return 0;
}
```

### Countdown Loop

```c
def main(): int {
    for (i: 10 to 0) {
        print(i);
    }
    print("Liftoff!");
    return 0;
}
```

### Step Size

Currently, for loops always increment/decrement by 1. For custom steps, use while:

```c
def main(): int {
    i: int = 0;
    while (i < 10) {
        print(i);
        i = i + 2;  // Step by 2
    }
    return 0;
}
```

## While Loops

### Basic While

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

Output:
```
0
1
2
3
4
```

### Infinite Loop with Break

```c
def main(): int {
    counter: int = 0;
    
    while (true) {
        print(counter);
        counter = counter + 1;
        
        if (counter >= 5) {
            break;
        }
    }
    
    return 0;
}
```

### Input Loop

```c
include std.io.read_int;

def main(): int {
    total: int = 0;
    
    while (true) {
        print("Enter a number (0 to quit):");
        input: own? int = read_int();
        
        match input {
            some(n): {
                if (n == 0) {
                    free input;
                    break;
                }
                total = total + n;
            }
            null: {
                print("Invalid input");
            }
        };
        
        free input;
    }
    
    print("Total:", total);
    return 0;
}
```

## Break and Continue

### Break

Exit a loop early:

```c
def main(): int {
    for (i: 0 to 10) {
        if (i == 5) {
            break;  // Exit loop when i is 5
        }
        print(i);
    }
    return 0;
}
```

Output:
```
0
1
2
3
4
```

### Continue

Skip to next iteration:

```c
def main(): int {
    for (i: 0 to 10) {
        if (i % 2 == 0) {
            continue;  // Skip even numbers
        }
        print(i);
    }
    return 0;
}
```

Output:
```
1
3
5
7
9
```

### Nested Loops with Break

`break` only exits the innermost loop:

```c
def main(): int {
    for (i: 0 to 2) {
        for (j: 0 to 2) {
            if (j == 1) {
                break;  // Only breaks inner loop
            }
            print(i, j);
        }
    }
    return 0;
}
```

Output:
```
0 0
1 0
2 0
```

## Early Returns

Use `return` to exit a function early:

```c
def find_first_positive(arr: [5] int): int {
    for (i: 0 to 4) {
        if (arr[i] > 0) {
            return arr[i];  // Exit function immediately
        }
    }
    return -1;  // Not found
}

def main(): int {
    numbers: [5] int = {-5, -2, 3, 7, 9};
    result: int = find_first_positive(numbers);
    print("First positive:", result);  // 3
    return 0;
}
```

## Common Patterns

### Sum Array

```c
def sum_array(arr: [5] int): int {
    total: int = 0;
    for (i: 0 to 4) {
        total = total + arr[i];
    }
    return total;
}
```

### Find Maximum

```c
def find_max(arr: [5] int): int {
    max: int = arr[0];
    
    for (i: 1 to 4) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    
    return max;
}
```

### Count Occurrences

```c
def count_value(arr: [10] int, target: int): int {
    count: int = 0;
    
    for (i: 0 to 9) {
        if (arr[i] == target) {
            count = count + 1;
        }
    }
    
    return count;
}
```

### Linear Search

```c
def find_index(arr: [5] int, target: int): int {
    for (i: 0 to 4) {
        if (arr[i] == target) {
            return i;  // Found, return index
        }
    }
    return -1;  // Not found
}
```

### Filter Array

```c
def copy_evens(src: [10] int, dst: ref [10] int): int {
    dst_index: int = 0;
    
    for (i: 0 to 9) {
        if (src[i] % 2 == 0) {
            dst[dst_index] = src[i];
            dst_index = dst_index + 1;
        }
    }
    
    return dst_index;  // Number of elements copied
}
```

### Two Pointer

```c
def reverse_array(arr: ref [10] int): void {
    left: int = 0;
    right: int = 9;
    
    while (left < right) {
        // Swap
        temp: int = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        
        left = left + 1;
        right = right - 1;
    }
}
```

## Best Practices

### Use For Loops for Known Ranges

```c
// Good: known range
for (i: 0 to 9) {
    print(i);
}

// Less ideal: while for simple counting
i: int = 0;
while (i < 10) {
    print(i);
    i = i + 1;
}
```

### Use While for Unknown Iterations

```c
// Good: unknown number of iterations
while (user_wants_to_continue()) {
    process_input();
}

// Less ideal: for loop with break
for (i: 0 to 999999) {
    if (!user_wants_to_continue()) {
        break;
    }
    process_input();
}
```

### Avoid Deep Nesting

```c
// Avoid: deeply nested
if (condition1) {
    if (condition2) {
        if (condition3) {
            if (condition4) {
                // code
            }
        }
    }
}

// Better: early returns
if (!condition1) {
    return;
}
if (!condition2) {
    return;
}
if (!condition3) {
    return;
}
if (!condition4) {
    return;
}
// code
```

### Extract Complex Conditions

```c
// Avoid: complex inline condition
if ((x > 5 && y < 10) || (z == 0 && w != 5)) {
    // code
}

// Better: extract to function
def should_process(x: int, y: int, z: int, w: int): bool {
    return (x > 5 && y < 10) || (z == 0 && w != 5);
}

if (should_process(x, y, z, w)) {
    // code
}
```

## Limitations

### No Do-While Loop

Currently not supported:

```c
// Not supported
do {
    // code
} while (condition);

// Use while with initial check
flag: bool = true;
while (flag) {
    // code
    flag = check_condition();
}
```

### No Switch Statement

Use if-else chains or pattern matching:

```c
// Use if-else
if (x == 1) {
    // case 1
} else if (x == 2) {
    // case 2
} else {
    // default
}

// Or pattern matching
match x {
    1: { }
    2: { }
    default: { }
};
```

### No For-Each

Currently no direct iterator-based loops:

```c
// Not supported
for (element in array) {
    // code
}

// Use indexed for
for (i: 0 to length(array) - 1) {
    element: int = array[i];
    // code
}
```

## Related Pages

- [[Functions]] - Using control flow in functions
- [[Pattern Matching]] - Alternative to if-else chains
- [[Arrays]] - Iterating over arrays
- [[Operators]] - Comparison and logical operators
- [[Types and Variables]] - Boolean type