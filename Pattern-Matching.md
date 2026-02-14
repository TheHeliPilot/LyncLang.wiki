# Pattern Matching

Pattern matching in Lync provides exhaustive, type-safe handling of values. It's especially powerful with nullable types for safe null checking.

## Basic Match Statement

### Syntax

```c
match expression {
    pattern1: {
        // code
    }
    pattern2: {
        // code
    }
    default: {
        // fallback
    }
};
```

Note the semicolon after the closing brace.

### Integer Matching

```c
def describe_number(x: int): void {
    match x {
        0: {
            print("zero");
        }
        1: {
            print("one");
        }
        2: {
            print("two");
        }
        default: {
            print("other number");
        }
    };
}

def main(): int {
    describe_number(0);  // "zero"
    describe_number(1);  // "one"
    describe_number(42); // "other number"
    return 0;
}
```

## Nullable Type Matching

The most common use of pattern matching is with nullable types.

### Basic Nullable Match

```c
def main(): int {
    value: own? int = alloc 42;
    
    match value {
        some(n): {
            print("Value:", n);  // n is unwrapped int
        }
        null: {
            print("No value");
        }
    };
    
    free value;
    return 0;
}
```

### Unwrapping with `some(name)`

The `some(n)` pattern unwraps the nullable value:

```c
ptr: own? int = alloc 100;

match ptr {
    some(unwrapped): {
        // unwrapped is an int (not own? int)
        print("Got:", unwrapped);
        x: int = unwrapped * 2;
    }
    null: {
        print("Was null");
    }
};

free ptr;
```

## Using with Standard Library

Pattern matching works perfectly with stdlib I/O functions that return nullables:

```c
include std.io.read_int;

def main(): int {
    print("Enter a number:");
    input: own? int = read_int();
    
    match input {
        some(num): {
            result: int = num * 2;
            print("Double:", result);
        }
        null: {
            print("Invalid input");
        }
    };
    
    free input;
    return 0;
}
```

## Multiple Nullable Values

Handle multiple nullable values with nested matching:

```c
include std.io.*;

def main(): int {
    print("Enter first number:");
    a: own? int = read_int();
    
    print("Enter second number:");
    b: own? int = read_int();
    
    match a {
        some(x): {
            match b {
                some(y): {
                    sum: int = x + y;
                    print("Sum:", sum);
                }
                null: {
                    print("Second input invalid");
                }
            };
        }
        null: {
            print("First input invalid");
        }
    };
    
    free a;
    free b;
    return 0;
}
```

## Flow-Sensitive Unwrapping

After matching, the compiler knows the value is non-null in that branch:

```c
def process(value: own? int): void {
    match value {
        some(n): {
            // Compiler knows n is not null here
            x: int = n + 10;
            y: int = n * 2;
            
            if (n > 50) {
                print("Large value");
            }
        }
        null: {
            // Compiler knows value is null here
            print("No value to process");
        }
    };
}
```

## Pattern Matching vs. Manual Null Checks

### Without Pattern Matching (Error)

```c
value: own? int = read_int();

if (value != null) {
    print(value);  // Error: value is still nullable here
}
```

### With Pattern Matching (Correct)

```c
value: own? int = read_int();

match value {
    some(n): {
        print(n);  // OK: n is unwrapped
    }
    null: {
        print("No value");
    }
};
```

## Default Branch

The `default` branch matches anything not covered by other patterns:

```c
def categorize(x: int): void {
    match x {
        0: {
            print("zero");
        }
        1: {
            print("one");
        }
        2: {
            print("two");
        }
        default: {
            print("other:", x);
        }
    };
}
```

## Exhaustiveness

Pattern matching on nullable types must handle both cases:

```c
// Error: missing null case
value: own? int = alloc 42;
match value {
    some(n): {
        print(n);
    }
    // Compiler error: null case not handled
};

// Correct: both cases handled
match value {
    some(n): {
        print(n);
    }
    null: {
        print("No value");
    }
};
```

## Early Returns

Use pattern matching with early returns for cleaner code:

```c
def process_input(): int {
    print("Enter a number:");
    input: own? int = read_int();
    
    match input {
        some(n): {
            result: int = n * 2;
            free input;
            return result;
        }
        null: {
            free input;
            return -1;  // Error value
        }
    };
}
```

## Nullable References

Pattern matching works with nullable references too:

```c
def find_value(arr: [5] int, target: int): ref? int {
    for (i: 0 to 4) {
        if (arr[i] == target) {
            return arr[i];  // Returns reference
        }
    }
    return null;
}

def main(): int {
    numbers: [5] int = {10, 20, 30, 40, 50};
    result: ref? int = find_value(numbers, 30);
    
    match result {
        some(r): {
            print("Found:", r);
        }
        null: {
            print("Not found");
        }
    };
    
    return 0;
}
```

## Common Patterns

### Optional Return Values

```c
def try_divide(a: int, b: int): own? int {
    if (b == 0) {
        return null;
    }
    return alloc (a / b);
}

def main(): int {
    result: own? int = try_divide(10, 2);
    
    match result {
        some(n): {
            print("Result:", n);
        }
        null: {
            print("Cannot divide by zero");
        }
    };
    
    free result;
    return 0;
}
```

### Resource Acquisition

```c
include std.io.read_str;

def main(): int {
    print("Enter filename:");
    filename: own? string = read_str();
    
    match filename {
        some(name): {
            print("Opening:", name);
            // Open file with name...
        }
        null: {
            print("No filename provided");
        }
    };
    
    free filename;
    return 0;
}
```

### Chained Operations

```c
include std.io.read_int;

def process_number(x: int): own? int {
    if (x < 0) {
        return null;
    }
    return alloc (x * 2);
}

def main(): int {
    print("Enter a number:");
    input: own? int = read_int();
    
    match input {
        some(n): {
            result: own? int = process_number(n);
            
            match result {
                some(r): {
                    print("Result:", r);
                }
                null: {
                    print("Processing failed");
                }
            };
            
            free result;
        }
        null: {
            print("Invalid input");
        }
    };
    
    free input;
    return 0;
}
```

## Match Expressions

Pattern matching is a statement, not an expression (yet):

```c
// Not supported (yet)
result: int = match value {
    some(n): n * 2,
    null: 0
};

// Current approach
result: int = 0;
match value {
    some(n): {
        result = n * 2;
    }
    null: {
        result = 0;
    }
};
```

## Boolean Matching

Standard `if` statements are preferred for booleans:

```c
// Prefer if statement
alive: bool = true;
if (alive) {
    print("Alive");
} else {
    print("Dead");
}

// Match works but is verbose
match alive {
    true: {
        print("Alive");
    }
    false: {
        print("Dead");
    }
};
```

## Limitations

### No Partial Patterns

Can't match ranges or conditions (yet):

```c
// Not supported
match x {
    0 to 10: {  // Error
        print("Small");
    }
    default: {
        print("Large");
    }
};

// Use if statement instead
if (x >= 0 && x <= 10) {
    print("Small");
} else {
    print("Large");
}
```

### No Guard Clauses

Can't add conditions to patterns (yet):

```c
// Not supported
match value {
    some(n) if n > 0: {  // Error
        print("Positive");
    }
    default: {
        print("Other");
    }
};

// Use nested if instead
match value {
    some(n): {
        if (n > 0) {
            print("Positive");
        }
    }
    null: {
        print("Null");
    }
};
```

## Best Practices

### Always Handle All Cases

```c
// Good: explicit null handling
match value {
    some(n): {
        print(n);
    }
    null: {
        print("No value");
    }
};
```

### Use Descriptive Names

```c
// Good: clear unwrapped name
match user_input {
    some(number): {
        process(number);
    }
    null: {
        handle_error();
    }
};

// Avoid: unclear names
match user_input {
    some(x): {
        process(x);
    }
    null: {
        handle_error();
    }
};
```

### Free Nullable Values

Always free nullable owned pointers:

```c
value: own? int = read_int();

match value {
    some(n): {
        print(n);
    }
    null: {
        print("No value");
    }
};

free value;  // Required even if null
```

## Future Features

Planned enhancements to pattern matching:

- Range patterns: `1 to 10:`
- Boolean patterns: `true:` and `false:` branches
- Exhaustiveness checking warnings
- Unreachable pattern warnings
- Guard clauses: `some(n) if n > 0:`

## Related Pages

- [[Nullable Types]] - Working with optional values
- [[Ownership System]] - Managing nullable owned pointers
- [[Control Flow]] - Alternative conditional constructs
- [[Functions]] - Returning nullable types
- [[Module System]] - Using stdlib nullable functions