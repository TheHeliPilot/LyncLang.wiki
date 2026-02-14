# Roadmap

Lync's development roadmap, organized by priority and implementation status.

## Current Version: 0.3.2

**Latest features:**
- Float and double types
- External function declarations (`extern`)
- Character literals
- String manipulation library

---

## Completed Features ✅

- ✅ **Ownership System** - Core tracking with move semantics
- ✅ **Nullable Types** - `own?`, `ref?` with pattern matching
- ✅ **Pattern Matching** - Values, nullables, wildcards
- ✅ **File Includes** - Module system with selective imports
- ✅ **Arrays** - Stack and heap, with compile-time bounds checking
- ✅ **Immutability** - `const` keyword for variables and parameters
- ✅ **Reference Tracking** - Prevents dangling references
- ✅ **Flow-Sensitive Analysis** - Nullable unwrapping
- ✅ **Function Overloading** - By parameter types
- ✅ **Cross-Platform Support** - Windows, macOS, Linux
- ✅ **Variable-Length Arrays** - VLAs and dynamic heap arrays
- ✅ **Reallocation** - Re-use freed variables
- ✅ **Floating Point** - `float` and `double` types
- ✅ **External Functions** - C library interop with `extern`
- ✅ **String Library** - Basic string manipulation functions

---

## Phase 6: Structs (Next Up)

User-defined composite types with field validation.

### Basic Structs

```c
Point: struct {
    x: int;
    y: int;
}

// Allocation
p: own Point = alloc Point;
p.x = 10;
p.y = 20;

// Auto-dereferencing with dot operator (no -> needed)
print(p.x, p.y);

free p;
```

### Struct Features

- **Definition**: `Type: struct { field: type; }`
- **Allocation**: `instance: own Type = alloc Type;`
- **Field Access**: `instance.field = value;`
- **Auto-Dereference**: `.` operator works on `own` pointers (no `->` needed)
- **Field Validation**: Compile-time field access checking
- **"Did you mean"**: Suggestions for field name typos

### Owned Struct Fields (Future)

```c
Player: struct {
    name: own string;
    inventory: own [10] Item;
}

// Automatic cascading free
p: own Player = alloc Player;
p.name = alloc "Hero";
// ...
free p;  // Automatically frees name and inventory
```

---

## Phase 7: Enums (Tagged Unions)

Sum types with pattern matching.

### Basic Enums

```c
enum Shape {
    Circle { radius: int },    // Inline struct
    Rectangle(Point),          // Existing struct
    Empty                      // No data
}
```

### Pattern Matching on Enums

```c
def area(this: Shape): int {
    match this {
        Circle(r): return 3 * r * r;
        Rectangle(p): return p.x * p.y;
        Empty: return 0;
    };
}

// Usage
s: Shape = Circle { radius: 5 };
a: int = area(s);
```

### Type Inference

```c
match s {
    Circle(r): print(r);        // Infers Shape.Circle
    Rectangle(p): print(p.x);   // Infers Shape.Rectangle
    Empty: print("void");       // Infers Shape.Empty
};
```

### Features

- **Tagged unions** with associated data
- **Exhaustive matching** (compiler ensures all cases handled)
- **Type-safe** pattern matching
- **Methods** on enums (fake OOP)

---

## Phase 8: Templates & Macros

Compile-time metaprogramming replacing generics.

### Templates (C++ Style)

```c
def max<T>(a: T, b: T): T {
    if (a > b) {
        return a;
    }
    return b;
}

// Usage - type deduced
x: int = max(5, 10);
y: double = max(3.14, 2.71);
```

**Compile-time monomorphization:** Generates separate code for each type.

### Macros (C Preprocessor Style)

```c
#define DEBUG 1
#define MAX_SIZE 1024

#if DEBUG
    print("Debug mode");
#endif

buffer: [MAX_SIZE] int;
```

### Conditional Compilation

```c
#ifdef WINDOWS
    // Windows-specific code
#endif

#ifdef LINUX
    // Linux-specific code
#endif

#if DEBUG && LOGGING
    log_message("Debug log");
#endif
```

---

## Phase 9: Missing Language Features

### Control Flow

- ✅ **Break/Continue** - Loop control (IMPLEMENTED in 0.3.2)
- ⬜ **Else If** - Syntactic sugar (currently supported)
- ⬜ **Switch/Case** - Alternative to if-else chains (use `match`)

### Operators

- ⬜ **Bitwise Operations**: `&`, `|`, `^`, `<<`, `>>`
- ⬜ **Compound Assignments**: `+=`, `-=`, `*=`, `/=`, `%=`
- ⬜ **Increment/Decrement**: `++`, `--`
- ⬜ **Ternary Operator**: `condition ? true_val : false_val`

---

## Phase 10: Compiler Polish

### Error Recovery

- ⬜ **Multiple Errors Per Run** - Currently collects up to 20 errors
- ⬜ **Token Synchronization** - Better error recovery
- ⬜ **Suggestions** - "Did you mean?" for typos

### Warnings

- ⬜ **Unused Variables** - Warn about declared but unused variables
- ⬜ **Unreachable Code** - Detect code after return/break
- ⬜ **Non-Exhaustive Patterns** - Warn when match cases incomplete

### Code Quality

- ⬜ **Parser Refactoring** - Split monolithic functions
- ⬜ **Arena Allocator** - Region-based memory for compiler
- ⬜ **Regression Tests** - Automated test suite

---

## Standard Library Expansion

### Completed

- ✅ **String Library** - `concat`, `clone`, `substring`, `to_upper`, `to_lower`
- ✅ **I/O Functions** - `read_int`, `read_str`, `read_bool`, `read_char`, `read_key`
- ✅ **External C** - `extern <header>` blocks

### Planned

- ⬜ **File I/O** - Wrapper around C `stdio`
- ⬜ **Math Library** - Common math functions
- ⬜ **Collections** - Dynamic arrays, hash maps
- ⬜ **Memory Utilities** - Custom allocators, memory pools

---

## Long-Term Goals

### Advanced Type System

- ⬜ **Traits/Interfaces** - Shared behavior definition
- ⬜ **Methods** - `type.function` syntax
- ⬜ **Operator Overloading** - Custom operators for types

### Output Targets

- ⬜ **WebAssembly** - Compile to Wasm
- ⬜ **LLVM Backend** - Optimized IR generation
- ⬜ **Direct Assembly** - Native code generation

### Tooling

- ⬜ **VS Code Language Server** - LSP implementation
- ⬜ **Debugger** - Debug Lync code directly
- ⬜ **Profiler** - Performance analysis tools
- ⬜ **Package Manager** - Dependency management

### Optimization

- ⬜ **Incremental Compilation** - Only recompile changed files
- ⬜ **Parallel Compilation** - Compile modules concurrently
- ⬜ **Link-Time Optimization** - Cross-module optimization

---

## Known Limitations

Issues to address in future releases:

### Language Limitations

- No standalone `{}` blocks (only function bodies)
- Variable-sized stack arrays (VLAs) cannot be initialized (C limitation)
- No multi-file compilation beyond includes
- No format specifiers in print

### Technical Debt

- Memory leaks in compiler (acceptable for short-lived process)
- Parser needs refactoring (large monolithic functions)
- No comprehensive test suite

---

## Community Requests

Features requested by the community:

- Dynamic arrays/lists (standard library)
- Better error messages with suggestions
- IDE integration improvements
- More example programs
- Tutorial series

---

## Contributing

Lync development is managed by the core team. Feature requests and bug reports are welcome on [[GitHub Issues](https://github.com/TheHeliPilot/lync/issues)](https://github.com/TheHeliPilot/lync/issues).

Major features go through design review with the core team before implementation.

See [[Contributing]] for details on how to get involved.

---

## Version Planning

### v0.4.x - Structs

- Basic struct definitions
- Field access and validation
- Owned struct fields

### v0.5.x - Enums

- Tagged unions
- Pattern matching on enums
- Methods on enums

### v0.6.x - Templates

- Template functions
- Template types
- Compile-time metaprogramming

### v1.0 - Stable Release

- All core features complete
- Comprehensive test suite
- Production-ready compiler
- Extensive documentation
- Stable ABI

---

For detailed task tracking, see [[TODO.md](https://github.com/TheHeliPilot/lync/blob/main/TODO.md)](https://github.com/TheHeliPilot/lync/blob/main/TODO.md) in the repository.