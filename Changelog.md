# Changelog

All notable changes to the Lync programming language.

## [0.3.2] - 2026-02-14

### Added

**Floating Point Support:**
- Added `float` (32-bit) and `double` (64-bit) data types
- Support for floating-point literals (e.g., `3.14`, `1.5f`, `1.2e-3`)
- Automatic type promotion in arithmetic operations (`int` → `float` → `double`)
- Updated `print` builtin to support floating-point values

**External Function Interface:**
- Added support for `extern` blocks to declare C functions
- Syntax: `extern <header.h> { def func(...); }`
- Enables integration with standard C libraries (like `<math.h>`)

**Character Literals:**
- Support for character literals: `'a'`, `'\n'`, `'\t'`, etc.
- Escape sequences: `\n`, `\t`, `\\`, `\'`, `\0`

**String Mutation:**
- `str[i] = 'c'` allowed for mutable strings
- Enables in-place string modification

**String Library:**
- Added standard string library (`LyncLibs/strings.lync`)
- Functions: `concat`, `clone`, `equals`, `substring`, `to_upper`, `to_lower`

### Changed

- Optimized `own string` codegen to `char*` (removed double indirection)

### Fixed

- Parsing of `extern` blocks causing issues with subsequent code
- `print` function handling of mixed types

---

## [0.3.1] - 2026-02-13

### Added

**File Include System:**
- `include` directive for importing functions from other files
- Wildcard imports: `include module.*;`
- Specific imports: `include module.function;`
- Compile-time import validation
- Automatic file resolution relative to current file

**VS Code Extension:**
- Version 0.3.1 with support for `include` statements
- Autocompletion for local `.lync` files
- Syntax highlighting for module paths

---

## [0.2.3] - 2026-02-13

### Added

**Compile-Time Bounds Checking:**
- Validates constant indices on constant-sized arrays at compile time
- Detects out-of-bounds access: `arr[6]` when array size is 5
- Detects negative indices: `arr[-1]`
- Provides helpful error messages with valid index ranges
- Zero runtime overhead (compile-time only)

**Optional Array Initialization:**
- VLAs can now be declared without initialization: `arr: int[size];`
- Non-array variables still require initialization

**Compile-Time VLA Validation:**
- Prevents VLA initialization (enforces C language limitation)
- Stack arrays with variable size cannot use array literal initialization
- Clear error messages direct users to use constant sizes or heap allocation

### Fixed

- Critical segfault when declaring non-array variables (NULL dereference in arraySize analyzer)
- Array allocation generating garbage values instead of proper size expressions
- Format string bugs in array size mismatch error messages
- Stack arrays now properly emit variable-sized array expressions
- Heap arrays now properly emit size expressions in malloc calls
- `length()` function incorrectly rejecting constant-sized arrays (type comparison bug)
- Array size extraction checking wrong type (analyzed type vs expression type)

### Changed

- Integer type now maps to C `int` instead of `int64_t` for simplicity
- Array sizes can now be runtime variables (e.g., `arr: int[x]` where x is computed)
- Improved codegen for array declarations to handle both constant and variable sizes
- Parser now allows optional initialization for arrays (required for non-arrays)
- Analyzer properly handles uninitialized VLAs using VOID_E placeholder

---

## [0.2.2] - 2026-02-13

### Added

**Array Support:**
- Stack arrays: `arr: int[5] = {1, 2, 3, 4, 5};`
- Heap arrays: `arr: own int[5] = alloc int[5];`
- Element access: `arr[index]`
- Element assignment: `arr[index] = value;`
- `length(arr)` built-in for stack arrays (compile-time constant)
- Direct array assignment blocked to prevent accidental copies
- Arrays of owned pointers with cascading free

**Reallocation After Free:**
- Freed variables can be reassigned with `alloc`
- State transitions from `FREED` → `ALIVE` automatically
- Example: `free ptr; ptr = alloc 20;`

### Fixed

- Critical buffer overflow in `declare()` (scope reallocation happened after write)
- Format string crashes (using %s with enum integers)
- NULL pointer dereference in ref variable handling
- Missing ALLOC_E codegen case
- Missing expression cases in AST printer

---

## [0.2.1] - 2026-02-13

### Added

**Immutability Support:**
- `const` keyword for immutable variables
- Syntax: `const x: int = 10;`
- Assignment to const variables triggers compile error
- Const parameters in function signatures: `def foo(const x: int): void`
- Attempting to assign to const parameters triggers compile error
- Automatic const propagation for references
  - References inherit const-ness from their owner
  - Prevents modifying const data through borrowed references
  - Example: `const x: own int = alloc 5; r: ref int = x;` makes `r` implicitly const

### Fixed

- Parser function parameter validation logic (incorrect use of OR instead of AND)

---

## [0.2.0] - 2026-02-13

### Added

**Module System:**
- Include statement with wildcard imports: `include std.io.*;`
- Specific imports: `include std.io.read_int;`
- Compile-time import validation

**Standard Library - `std.io` Module:**
- Five I/O functions: `read_int()`, `read_str()`, `read_bool()`, `read_char()`, `read_key()`
- All return nullable types (`own? T`)

**Char Type:**
- `char` primitive type

**Conditional Code Generation:**
- Only emit imported functions

### Fixed

- Critical use-after-free crash in codegen (FuncTable freed too early)
- Critical uninitialized Symbol fields causing crashes
- Function name mangling mismatch between declarations and calls

---

## [0.1.0] - 2026-02-11

### Added

**Nullable Types:**
- Pattern matching with `own? int`, `ref? int`
- Safe null handling with `some` and `null` patterns

**Reference Ownership Tracking:**
- Prevent dangling refs
- Lifetime validation

**Enhanced Diagnostics:**
- Print statement with string literals
- ANSI color output
- Error collector system (batch up to 20 errors)

---

## [0.0.1] - 2026-02-09

**Initial Release**

### Core Features

- Variables, functions, control flow
- Ownership system (`own`, `ref`, `alloc`, `free`)
- Compile-time ownership state tracking
- Memory leak detection
- Double-free detection
- Use-after-free detection
- Transpiles to C with automatic compiler detection

---

For detailed changes in each version, see the commit history on [[GitHub](https://github.com/TheHeliPilot/lync)](https://github.com/TheHeliPilot/lync).