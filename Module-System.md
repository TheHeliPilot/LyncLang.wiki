# Module System

Lync's module system allows you to split code across multiple files and import functions selectively. This enables better code organization and reusability.

## The `include` Statement

### Basic Syntax

```c
include path.to.module.*;
```

- Paths use dots (`.`) as separators
- Dots represent directory structure
- The `.lync` extension is added automatically
- Use `*` to import all functions or specify individual functions

## Import Modes

### Wildcard Import

Import all functions from a module:

```c
include utils.math.*;
```

This imports every function defined in `utils/math.lync`.

### Specific Import

Import only specific functions:

```c
include utils.math.square;
include utils.math.cube;
```

This imports only `square` and `cube` from `utils/math.lync`.

## File Structure

### Path Resolution

Paths are relative to the current file.

**Example structure:**
```
project/
├── main.lync
└── utils/
    └── math.lync
```

**In `main.lync`:**
```c
include utils.math.*;
```

This resolves to `utils/math.lync` relative to `main.lync`.

### Nested Directories

**Structure:**
```
project/
├── main.lync
└── lib/
    └── helpers/
        └── string.lync
```

**In `main.lync`:**
```c
include lib.helpers.string.*;
```

This resolves to `lib/helpers/string.lync`.

## Standard Library

Lync includes a standard library with I/O functions.

### `std.io` Module

Located at `LyncLibs/std/io.lync` in the Lync installation.

**Available functions:**

```c
// Read functions return nullable owned pointers
read_int(): own? int
read_str(): own? string
read_bool(): own? bool
read_char(): own? char
read_key(): own? char
```

### Using Standard Library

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
            print("No input");
        }
    };
    
    free name;
    return 0;
}
```

### Selective Import

```c
include std.io.read_int;
include std.io.read_str;

def main(): int {
    // Only read_int and read_str available
    num: own? int = read_int();
    text: own? string = read_str();
    
    // ...
    
    free num;
    free text;
    return 0;
}
```

## Creating Modules

### Simple Module

**File: `utils/math.lync`**
```c
def square(x: int): int {
    return x * x;
}

def cube(x: int): int {
    return x * x * x;
}
```

**File: `main.lync`**
```c
include utils.math.*;

def main(): int {
    x: int = square(5);   // 25
    y: int = cube(3);     // 27
    
    print(x, y);
    return 0;
}
```

### Module with Dependencies

Modules can include other modules:

**File: `lib/advanced.lync`**
```c
include lib.basic.*;

def advanced_operation(x: int): int {
    return basic_operation(x) * 2;
}
```

**File: `lib/basic.lync`**
```c
def basic_operation(x: int): int {
    return x + 10;
}
```

**File: `main.lync`**
```c
include lib.advanced.*;

def main(): int {
    result: int = advanced_operation(5);
    print(result);  // (5 + 10) * 2 = 30
    return 0;
}
```

## Compilation

The compiler automatically includes all referenced files.

### Single Command

```bash
lync main.lync
```

This compiles `main.lync` and all included modules into a single executable.

### How It Works

1. Compiler reads `main.lync`
2. Finds `include` statements
3. Resolves file paths
4. Parses included files
5. Generates code for all functions
6. Links everything together

## String Library Example

Lync includes a string manipulation library.

**File: `LyncLibs/strings.lync`**
```c
def concat(a: string, b: string): own string {
    // Concatenate two strings
}

def clone(s: string): own string {
    // Create a copy of a string
}

def equals(a: string, b: string): bool {
    // Compare two strings
}

def substring(s: string, start: int, length: int): own string {
    // Extract substring
}

def to_upper(s: string): own string {
    // Convert to uppercase
}

def to_lower(s: string): own string {
    // Convert to lowercase
}
```

**Usage:**
```c
include strings.*;

def main(): int {
    a: string = "Hello";
    b: string = " World";
    
    result: own string = concat(a, b);
    print(result);  // "Hello World"
    
    free result;
    return 0;
}
```

## Organization Best Practices

### Grouping by Functionality

```
project/
├── main.lync
└── utils/
    ├── math.lync
    ├── string.lync
    └── file.lync
```

### Layered Architecture

```
project/
├── main.lync
├── ui/
│   └── display.lync
├── logic/
│   └── game.lync
└── data/
    └── storage.lync
```

### Feature-Based Organization

```
project/
├── main.lync
├── player/
│   ├── movement.lync
│   └── inventory.lync
└── enemy/
    ├── ai.lync
    └── combat.lync
```

## Common Patterns

### Utility Functions

**File: `utils/helpers.lync`**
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

def abs(x: int): int {
    if (x < 0) {
        return -x;
    }
    return x;
}
```

**Usage:**
```c
include utils.helpers.*;

def main(): int {
    x: int = clamp(150, 0, 100);  // 100
    y: int = abs(-42);             // 42
    return 0;
}
```

### Constants Module

**File: `config/constants.lync`**
```c
def get_max_health(): int {
    return 100;
}

def get_player_speed(): double {
    return 5.0;
}

def get_grid_size(): int {
    return 8;
}
```

**Usage:**
```c
include config.constants.*;

def main(): int {
    health: int = get_max_health();
    print("Max health:", health);
    return 0;
}
```

### Type Definitions (Future)

When structs are supported:

```c
// types/player.lync
Player: struct {
    health: int;
    name: string;
}

// main.lync
include types.player.*;

def main(): int {
    p: own Player = alloc Player;
    p.health = 100;
    free p;
    return 0;
}
```

## Import Resolution

### Search Order

1. Current directory
2. Relative to current file
3. Standard library path (`LyncLibs/`)

### Standard Library Location

The compiler looks for standard library in:
- `LyncLibs/` in the Lync installation directory
- `LyncLibs/` in the current project (if present)

### Custom Library Path

Currently not supported, but planned:

```bash
# Future feature
lync main.lync --lib-path /path/to/libraries
```

## Limitations

### Current Limitations

1. **No circular imports** - Module A cannot include Module B if B includes A
2. **Single file per module** - Each module is a single `.lync` file
3. **No namespace control** - All imported functions are in global scope
4. **No selective export** - All functions in a module can be imported

### Workarounds

**Avoid circular dependencies:**
```
// Bad
// a.lync includes b.lync
// b.lync includes a.lync

// Good: Extract common code
// common.lync has shared functions
// a.lync includes common.lync
// b.lync includes common.lync
```

## Error Messages

### File Not Found

```c
include missing.module.*;
```

Error:
```
error: cannot find module 'missing.module'
  --> main.lync:1:9
   |
 1 | include missing.module.*;
   |         ^^^^^^^^^^^^^^ module not found
   |
   = help: ensure the file 'missing/module.lync' exists
```

### Function Not Found

```c
include utils.math.nonexistent;
```

Error:
```
error: function 'nonexistent' not found in module 'utils.math'
  --> main.lync:1:9
   |
 1 | include utils.math.nonexistent;
   |                    ^^^^^^^^^^^ function not found
   |
   = note: available functions: square, cube, sqrt
```

## Best Practices

### Module Size

Keep modules focused and reasonably sized:

```c
// Good: focused module
// math.lync
def add(a: int, b: int): int { }
def multiply(a: int, b: int): int { }

// Avoid: too many unrelated functions
// utils.lync
def add(a: int, b: int): int { }
def read_file(path: string): own string { }
def play_sound(name: string): void { }
```

### Naming Conventions

Use descriptive module names:

```c
// Good
include player.movement.*;
include enemy.ai.*;
include utils.math.*;

// Avoid
include stuff.*;
include helpers.*;
include utils.*;
```

### Selective Imports

Import only what you need:

```c
// Good: specific imports
include std.io.read_int;
include std.io.read_str;

// Less ideal: importing everything
include std.io.*;
```

### Documentation

Document your modules:

```c
// File: utils/math.lync
// Mathematical utility functions for common operations

def square(x: int): int {
    // Returns the square of x
    return x * x;
}
```

## Future Features

Planned improvements to the module system:

- **Export control** - Mark functions as public/private
- **Namespaces** - Prefix imported functions (e.g., `math.square()`)
- **Module initialization** - Run code when module is imported
- **Circular import detection** - Better error messages
- **Package manager** - Download and manage external modules

## Related Pages

- [[Installation]] - Setting up the standard library
- [[Functions]] - Defining functions to export
- [[Ownership System]] - Passing owned values between modules
- [[Nullable Types]] - Standard library nullable returns
- [[CLI Usage]] - Compiling multi-file projects