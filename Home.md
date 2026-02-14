# Welcome to the Lync Programming Language Wiki

Lync is a systems programming language with manual memory management, compile-time ownership tracking, and pattern matching. It transpiles to C for maximum compatibility while providing modern safety features.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Language: C](https://img.shields.io/badge/Language-C-gray.svg)
![Standard: C23](https://img.shields.io/badge/Standard-C23-green.svg)
![Version: 0.3.2](https://img.shields.io/badge/Version-0.3.2-orange.svg)

**File extension:** `.lync`

## Key Features

- **Manual Memory Control** - Explicit `alloc` and `free` for heap management
- **Ownership System** - Zero-cost, compile-time tracking of resource ownership
- **Safety Guarantees** - Prevents memory leaks, double frees, and use-after-free errors
- **Nullable Types** - Safe handling with `?` and exhaustive pattern matching
- **C Interoperability** - Transpiles to standard C23 for wide compatibility

## Quick Navigation

### Getting Started
- [[Installation]]
- [[Quick Start]]
- [[Your First Program]]

### Language Guide
- [[Types and Variables]]
- [[Functions]]
- [[Control Flow]]
- [[Pattern Matching]]
- [[Arrays]]
- [[Operators]]

### Advanced Topics
- [[Ownership System]]
- [[Nullable Types]]
- [[Module System]]
- [[Memory Management]]

### Compiler & Tools
- [[Compiler Reference]]
- [[CLI Usage]]
- [[Diagnostics]]
- [[VS Code Extension]]

### Development
- [[Architecture]]
- [[Changelog]]
- [[Roadmap]]
- [[Contributing]]

## Example Programs

### Hello World
```c
def main(): int {
    print("Hello, world!");
    return 0;
}
```

### Ownership in Action
```c
def main(): int {
    ptr: own int = alloc 42;
    print("Value:", ptr);
    free ptr;
    return 0;
}
```

### Pattern Matching with Nullable Types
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

## Resources

- [[GitHub Repository](https://github.com/TheHeliPilot/lync)](https://github.com/TheHeliPilot/lync)
- [[Issue Tracker](https://github.com/TheHeliPilot/lync/issues)](https://github.com/TheHeliPilot/lync/issues)
- [[License (MIT)](https://github.com/TheHeliPilot/lync/blob/main/LICENSE)](https://github.com/TheHeliPilot/lync/blob/main/LICENSE)

## Community

Questions or feedback? Open an issue on GitHub or reach out to [[@TheHeliPilot](https://github.com/TheHeliPilot)](https://github.com/TheHeliPilot).