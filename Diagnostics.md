# Diagnostics

Lync provides clear, helpful error messages with source location information. This page explains how to interpret and resolve common compiler diagnostics.

## Error Format

Errors follow this format:

```
[file:line:col] stage:severity: message
```

**Example:**
```
[main.lync:5:11] analyzer:error: use of freed variable 'ptr'
```

### Components

- **`file:line:col`** - Source location (filename, line number, column)
- **`stage`** - Compiler phase (lexer, parser, analyzer, optimizer, codegen)
- **`severity`** - Error level (error, warning, note)
- **`message`** - Description of the issue

## Severity Levels

### Errors (Red)

Fatal issues that prevent compilation:

```
[test.lync:3:5] analyzer:error: use of freed variable 'ptr'
```

Compilation stops after collecting up to 20 errors.

### Warnings (Yellow)

Non-fatal issues that should be addressed:

```
[test.lync:10:5] analyzer:warning: unused variable 'x'
```

Compilation continues, but warnings indicate potential problems.

### Notes (Cyan)

Additional context or suggestions:

```
[test.lync:5:11] analyzer:note: variable was freed here
```

Notes provide helpful information about errors or warnings.

## Common Errors

### Memory Management Errors

#### Use After Free

**Error:**
```
[test.lync:5:11] analyzer:error: use of freed variable 'ptr'
```

**Example:**
```c
ptr: own int = alloc 42;
free ptr;
print(ptr);  // Error: use after free
```

**Fix:** Use the variable before freeing it:
```c
ptr: own int = alloc 42;
print(ptr);
free ptr;  // OK
```

#### Double Free

**Error:**
```
[test.lync:4:6] analyzer:error: use of freed variable 'ptr'
```

**Example:**
```c
ptr: own int = alloc 42;
free ptr;
free ptr;  // Error: already freed
```

**Fix:** Only free once:
```c
ptr: own int = alloc 42;
free ptr;
```

#### Memory Leak

**Error:**
```
[test.lync:2:5] analyzer:error: 'ptr' was not freed before going out of scope
```

**Example:**
```c
def main(): int {
    ptr: own int = alloc 42;
    return 0;  // Error: ptr not freed
}
```

**Fix:** Free before return:
```c
def main(): int {
    ptr: own int = alloc 42;
    free ptr;
    return 0;
}
```

#### Moved Variable

**Error:**
```
[test.lync:4:11] analyzer:error: use of moved variable 'a'
```

**Example:**
```c
a: own int = alloc 42;
b: own int = a;  // Ownership moved to b
print(a);        // Error: a was moved
```

**Fix:** Use the new owner:
```c
a: own int = alloc 42;
b: own int = a;
print(b);  // OK: b is the owner
```

#### Dangling Reference

**Error:**
```
[test.lync:3:12] analyzer:error: cannot return reference to local variable
```

**Example:**
```c
def get_ref(): ref int {
    local: own int = alloc 42;
    return local;  // Error: local will be freed
}
```

**Fix:** Return ownership instead:
```c
def get_value(): own int {
    local: own int = alloc 42;
    return local;  // OK: ownership transferred
}
```

### Type Errors

#### Type Mismatch

**Error:**
```
[test.lync:2:16] analyzer:error: type mismatch: expected 'int', got 'bool'
```

**Example:**
```c
x: int = true;  // Error: bool cannot be assigned to int
```

**Fix:** Use correct type:
```c
x: bool = true;
```

#### Incompatible Types in Operation

**Error:**
```
[test.lync:3:15] analyzer:error: cannot add 'int' and 'string'
```

**Example:**
```c
x: int = 5 + "hello";  // Error: incompatible types
```

**Fix:** Use compatible types:
```c
x: int = 5 + 3;  // OK
```

### Nullable Type Errors

#### Using Nullable Without Unwrapping

**Error:**
```
[test.lync:3:11] analyzer:error: cannot use nullable type without unwrapping
```

**Example:**
```c
value: own? int = read_int();
print(value);  // Error: value is nullable
```

**Fix:** Use pattern matching:
```c
value: own? int = read_int();
match value {
    some(n): {
        print(n);  // OK: unwrapped
    }
    null: {
        print("No value");
    }
};
```

#### Missing Null Case

**Error:**
```
[test.lync:4:1] analyzer:error: pattern match must handle null case
```

**Example:**
```c
match value {
    some(n): {
        print(n);
    }
    // Missing null case
};
```

**Fix:** Add null case:
```c
match value {
    some(n): {
        print(n);
    }
    null: {
        print("No value");
    }
};
```

### Const Errors

#### Assignment to Const Variable

**Error:**
```
[test.lync:3:5] analyzer:error: cannot assign to 'x', variable is immutable
```

**Example:**
```c
const x: int = 10;
x = 20;  // Error: x is const
```

**Fix:** Remove const or don't reassign:
```c
x: int = 10;  // Mutable
x = 20;       // OK
```

#### Assignment to Const Parameter

**Error:**
```
[test.lync:2:5] analyzer:error: cannot assign to const parameter 'x'
```

**Example:**
```c
def modify(const x: int): void {
    x = 10;  // Error: x is const
}
```

**Fix:** Remove const from parameter:
```c
def modify(x: int): void {
    x = 10;  // OK
}
```

### Array Errors

#### Array Index Out of Bounds

**Error:**
```
[test.lync:3:16] analyzer:error: array index 5 out of bounds for array of size 3
```

**Example:**
```c
arr: [3] int = {1, 2, 3};
x: int = arr[5];  // Error: index too large
```

**Fix:** Use valid index:
```c
arr: [3] int = {1, 2, 3};
x: int = arr[2];  // OK: last element
```

#### Negative Array Index

**Error:**
```
[test.lync:3:16] analyzer:error: array index -1 is negative
```

**Example:**
```c
arr: [5] int = {1, 2, 3, 4, 5};
x: int = arr[-1];  // Error: negative index
```

**Fix:** Use non-negative index:
```c
arr: [5] int = {1, 2, 3, 4, 5};
x: int = arr[0];  // OK
```

#### Array Size Mismatch

**Error:**
```
[test.lync:2:5] analyzer:error: array initializer has 5 elements, but array size is 3
```

**Example:**
```c
arr: [3] int = {1, 2, 3, 4, 5};  // Error: too many elements
```

**Fix:** Match sizes:
```c
arr: [5] int = {1, 2, 3, 4, 5};  // OK
```

### Function Errors

#### Function Not Found

**Error:**
```
[test.lync:5:16] analyzer:error: no function named 'foo' found
```

**Example:**
```c
result: int = foo(10);  // Error: foo not defined
```

**Fix:** Define or import the function:
```c
def foo(x: int): int {
    return x * 2;
}

result: int = foo(10);  // OK
```

#### Parameter Count Mismatch

**Error:**
```
[test.lync:5:16] analyzer:error: function 'add' expects 2 parameters, got 1
```

**Example:**
```c
def add(a: int, b: int): int {
    return a + b;
}

result: int = add(5);  // Error: missing parameter
```

**Fix:** Pass correct number of arguments:
```c
result: int = add(5, 3);  // OK
```

#### Parameter Type Mismatch

**Error:**
```
[test.lync:5:20] analyzer:error: parameter 1: expected 'int', got 'string'
```

**Example:**
```c
def square(x: int): int {
    return x * x;
}

result: int = square("hello");  // Error: wrong type
```

**Fix:** Pass correct type:
```c
result: int = square(5);  // OK
```

### Module Errors

#### Module Not Found

**Error:**
```
[test.lync:1:9] parser:error: could not load module 'utils.math' (file: utils/math.lync)
```

**Example:**
```c
include utils.math.*;  // Error: file doesn't exist
```

**Fix:** Ensure file exists or fix path:
```c
include math.*;  // If file is math.lync in same directory
```

#### Function Not Found in Module

**Error:**
```
[test.lync:1:20] parser:error: function 'foo' not found in module 'utils.math'
```

**Example:**
```c
include utils.math.foo;  // Error: foo doesn't exist in module
```

**Fix:** Import existing function:
```c
include utils.math.square;  // OK: square exists
```

#### Circular Include

**Error:**
```
[test.lync:1:9] parser:error: maximum include depth (32) exceeded — possible circular include
```

**Example:**
```c
// a.lync includes b.lync
// b.lync includes a.lync
```

**Fix:** Refactor to avoid circular dependencies:
```c
// Extract shared code to common.lync
// a.lync includes common.lync
// b.lync includes common.lync
```

### Syntax Errors

#### Expected Token

**Error:**
```
[test.lync:2:16] parser:error: expected ';' after statement
```

**Example:**
```c
x: int = 5  // Error: missing semicolon
y: int = 10;
```

**Fix:** Add missing token:
```c
x: int = 5;  // OK
y: int = 10;
```

#### Unexpected Token

**Error:**
```
[test.lync:3:5] parser:error: unexpected token 'else'
```

**Example:**
```c
if (x > 5) {
    print("big");
else {  // Error: missing closing brace
    print("small");
}
```

**Fix:** Fix syntax:
```c
if (x > 5) {
    print("big");
} else {  // OK
    print("small");
}
```

## Reading Error Context

Some errors include source context:

```
[test.lync:5:11] analyzer:error: use of freed variable 'ptr'
  |
3 |     free ptr;
  |          --- variable freed here
4 | 
5 |     print(ptr);
  |           ^^^ use of freed variable
```

**How to read:**
- Line 3 shows where the variable was freed
- Line 5 shows where it's used incorrectly
- `^^^` points to the exact location of the error

## Error Batching

The compiler collects up to **20 errors** before stopping:

```
error: ...
error: ...
...
error: ...

...and 5 more errors.

20 errors generated.
```

This helps you fix multiple issues in one pass.

## Warnings

### Unused Variable

**Warning:**
```
[test.lync:3:5] analyzer:warning: unused variable 'x'
```

**Example:**
```c
def main(): int {
    x: int = 10;  // Declared but never used
    return 0;
}
```

**Fix:** Remove unused variable or use it:
```c
def main(): int {
    x: int = 10;
    print(x);  // Now used
    return 0;
}
```

## Tips for Debugging

### 1. Read the Error Message Carefully

Error messages are specific. They tell you:
- **What** went wrong
- **Where** it went wrong (file, line, column)
- **Why** it's a problem

### 2. Check the Line Number

The error location points to the exact problem:

```
[test.lync:5:11] analyzer:error: ...
              ^     ^
              |     column 11
              line 5
```

### 3. Use Trace Mode

For complex issues, enable trace mode:

```bash
lync -trace program.lync
```

This shows what the compiler is doing at each stage.

### 4. Fix Errors Top-Down

Fix errors from top to bottom of the file. Earlier errors can cause cascade errors later.

### 5. Check for Missing Semicolons

Many parser errors are caused by missing semicolons:

```c
x: int = 5  // Missing ;
y: int = 10;  // This line will show error
```

### 6. Verify Ownership

Memory errors often involve ownership:
- Did you free too early?
- Did you forget to free?
- Did you use after moving?

### 7. Check Pattern Matching

Nullable errors require pattern matching:
```c
// Wrong
value: own? int = read_int();
print(value);  // Error

// Right
match value {
    some(n): print(n);
    null: print("none");
};
```

## Getting Help

If you're stuck:

1. Read the error message carefully
2. Check this page for similar errors
3. Enable `-trace` mode to see internals
4. Check the generated C code with `--emit-c`
5. Open an issue on GitHub with the error message and minimal example

## Color Support

Error messages use ANSI colors when supported:
- **Red** - Errors
- **Yellow** - Warnings  
- **Cyan** - Notes

Disable with `-no-color` flag:

```bash
lync -no-color program.lync
```

## Related Pages

- [[Compiler Reference]] - How the compiler works
- [[CLI Usage]] - Compiler command-line options
- [[Ownership System]] - Understanding memory errors
- [[Nullable Types]] - Understanding nullable errors
- [[Pattern Matching]] - Required for nullables