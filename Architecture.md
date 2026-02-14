# Architecture

High-level design and architecture of the Lync programming language and compiler.

## Language Design Philosophy

### Core Principles

1. **Explicit Over Implicit**
   - Manual memory management with `alloc`/`free`
   - Explicit type annotations required
   - Ownership qualifiers (`own`, `ref`) are mandatory

2. **Safety Without Garbage Collection**
   - Compile-time ownership tracking
   - Zero runtime overhead for safety
   - Prevent memory leaks, double frees, use-after-free

3. **C Interoperability**
   - Transpiles to readable C
   - Can use any C library via `extern`
   - Compatible with existing C toolchains

4. **Simplicity and Clarity**
   - Small, focused feature set
   - Clear error messages
   - Predictable behavior

## System Architecture

```
┌─────────────────────────────────────────────────┐
│                  User Code                       │
│                 (program.lync)                   │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│              Lync Compiler                       │
│  ┌───────────────────────────────────────────┐  │
│  │ 1. Lexer: Source → Tokens                 │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 2. Parser: Tokens → AST                   │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 3. File Loader: Process Includes         │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 4. Analyzer: Type Check & Ownership      │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 5. Optimizer: AST Transformations (opt)  │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 6. Codegen: AST → C Source                │  │
│  └───────────────────────────────────────────┘  │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│               C Compiler (GCC/Clang/MSVC)        │
│              C Source → Native Binary            │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│            Native Executable                     │
│               (program / program.exe)            │
└─────────────────────────────────────────────────┘
```

## Compiler Stages

### Stage 1: Lexer (Tokenization)

**Purpose:** Convert character stream to token stream

**Input:** Raw source code  
**Output:** Array of tokens

**Process:**
- Scan characters left to right
- Recognize keywords, identifiers, operators, literals
- Track source locations (line, column, filename)
- Filter out whitespace and comments

**Example:**
```
Input:  "x: int = 5;"
Output: [VAR_T("x"), COLON_T, INT_KEYWORD_T, EQUALS_T, INT_LIT_T(5), SEMICOLON_T]
```

### Stage 2: Parser (AST Construction)

**Purpose:** Build Abstract Syntax Tree from tokens

**Input:** Token array  
**Output:** AST (hierarchical program structure)

**Process:**
- Recursive descent parsing
- Handle operator precedence
- Build expression and statement nodes
- Parse function signatures and bodies

**AST Node Types:**
- **Expressions:** Literals, variables, operators, function calls
- **Statements:** Declarations, assignments, control flow
- **Functions:** Signatures and bodies

### Stage 3: File Loader (Module System)

**Purpose:** Resolve and load included files

**Input:** Main AST with `include` statements  
**Output:** Merged AST with all functions

**Process:**
- Parse `include` directives
- Resolve module paths (`utils.math` → `utils/math.lync`)
- Recursively load and parse included files
- Merge functions based on import type (`*` or specific)
- Detect circular includes (max depth: 32)

**Example:**
```
main.lync includes utils.math.*
  → Load utils/math.lync
  → Parse it
  → Merge all functions into main program
```

### Stage 4: Analyzer (Semantic Analysis)

**Purpose:** Type checking and ownership validation

**Input:** Complete AST  
**Output:** Validated AST with type annotations

**Key Subsystems:**

#### Type System
- Type inference for expressions
- Type compatibility checking
- Function overload resolution
- Array type validation

#### Ownership Tracking
- Track variable states: ALIVE, MOVED, FREED
- Prevent use-after-free
- Prevent double-free
- Detect memory leaks

#### Scope Management
- Symbol table per scope
- Nested scope support
- Variable shadowing

#### Nullable Checking
- Enforce pattern matching on `own?` and `ref?`
- Track unwrapped state within branches

**Symbol Table:**
```c
{
  name: "ptr",
  type: INT_KEYWORD_T,
  ownership: OWNERSHIP_OWN,
  state: ALIVE,
  is_nullable: false,
  is_const: false
}
```

### Stage 5: Optimizer (AST Optimization)

**Purpose:** Improve performance and code size

**Input:** Validated AST  
**Output:** Optimized AST

**Optimization Passes:**

1. **Constant Folding** (`-O1`)
   - Evaluate constant expressions at compile time
   - `2 + 3 * 4` → `14`

2. **Dead Code Elimination** (`-O2`)
   - Remove unreachable code
   - `if (false) { ... }` → (removed)

3. **Peephole Optimization** (`-O2`)
   - Pattern-based local optimizations
   - `x = x + 0` → (removed)

4. **Function Inlining** (`-O3`)
   - Replace small function calls with body
   - Reduces call overhead

### Stage 6: Code Generator (C Transpilation)

**Purpose:** Convert AST to C source code

**Input:** Validated (and optimized) AST  
**Output:** C source file

**Translation Strategy:**

**Types:**
```
int     → int
bool    → bool
float   → float
double  → double
own int → int*
ref int → int*
```

**Ownership:**
```c
// Lync
ptr: own int = alloc 42;
free ptr;

// C
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
```

**Pattern Matching:**
```c
// Lync
match value {
    some(n): { print(n); }
    null: { print("null"); }
};

// C
if (value != NULL) {
    int n = *value;
    printf("%d\n", n);
} else {
    printf("null\n");
}
```

**Arrays:**
```c
// Lync: Stack array
arr: [5] int = {1, 2, 3, 4, 5};

// C
int arr[5] = {1, 2, 3, 4, 5};

// Lync: Heap array
arr: own [5] int = alloc 0;

// C
int* arr = malloc(5 * sizeof(int));
memset(arr, 0, 5 * sizeof(int));
```

**Cascading Free:**
```c
// Lync: Array of owned pointers
ptrs: own [5] own int;
free ptrs;

// C: Generated cascading free
for (int i = 0; i < 5; i++) {
    free(ptrs[i]);
}
free(ptrs);
```

### Stage 7: C Backend (Native Compilation)

**Purpose:** Compile C code to native executable

**Input:** C source file  
**Output:** Native executable

**Compiler Selection:**
- Auto-detects available compiler (GCC, Clang, MSVC)
- Passes optimization flags (`-O0`, `-O1`, `-O2`, `-O3`)
- Links with C standard library

## Memory Model

### Stack vs Heap

**Stack:**
- Automatic allocation/deallocation
- Fixed size known at compile time
- Very fast (just pointer adjustment)
- Limited size (~1-8 MB)
- Used for: local variables, fixed arrays

**Heap:**
- Manual allocation with `alloc`
- Manual deallocation with `free`
- Slower (involves allocator)
- Large capacity (limited by system memory)
- Used for: dynamic data, large structures

### Ownership Model

**Three Ownership States:**

1. **ALIVE** - Allocated and usable
2. **MOVED** - Ownership transferred to another variable
3. **FREED** - Deallocated, cannot be used

**State Transitions:**
```
ALIVE ──move──> MOVED
ALIVE ──free──> FREED
FREED ──alloc─> ALIVE (reallocation)
```

**Ownership Transfer:**
```c
a: own int = alloc 42;  // a: ALIVE
b: own int = a;          // a: MOVED, b: ALIVE
free b;                  // b: FREED
```

**Borrowing (Non-Owning):**
```c
ptr: own int = alloc 100;  // ptr: ALIVE
ref: ref int = ptr;        // ptr still ALIVE (borrowed)
free ptr;                  // ptr: FREED
```

## Type System

### Type Hierarchy

```
Type
├── Primitive
│   ├── int
│   ├── bool
│   ├── char
│   ├── float
│   ├── double
│   └── string (literal)
├── Pointer
│   ├── own T
│   ├── ref T
│   ├── own? T (nullable)
│   └── ref? T (nullable)
├── Array
│   ├── [N] T (stack)
│   ├── own [N] T (heap)
│   ├── [N] own T (stack of pointers)
│   └── own [N] own T (heap of pointers)
└── void (functions only)
```

### Type Checking

**Compile-Time:**
- All types must be explicitly declared
- No implicit conversions
- Type compatibility strictly enforced
- Function overload resolution

**No Runtime Type Information:**
- Types erased during C generation
- Zero overhead type system

## Error Handling Strategy

### Error Collection

Errors are batched (up to 20) before compilation stops:

```
Stage → Collect Errors → Continue
                ↓
        (if errors) Stop & Report
```

### Error Stages

Each compiler stage can emit errors:

- **Lexer:** Invalid characters, malformed literals
- **Parser:** Syntax errors, unexpected tokens
- **Analyzer:** Type errors, ownership violations
- **Optimizer:** (rarely emits errors)
- **Codegen:** (rarely emits errors)

### Diagnostic Format

```
[file:line:col] stage:severity: message
```

Severity levels:
- **ERROR** - Fatal, stops compilation
- **WARNING** - Non-fatal issue
- **NOTE** - Additional context

## Module System Design

### File Resolution

```
include utils.math.*;
         ↓
utils.math → utils/math.lync
         ↓
Load, Lex, Parse
         ↓
Merge Functions
```

### Standard Library

Standard library lives in `LyncLibs/`:

```
LyncLibs/
├── std/
│   └── io.lync       (I/O functions)
└── strings.lync      (String utilities)
```

**Resolution Order:**
1. Current directory
2. Relative to current file
3. Standard library path (`LyncLibs/`)

### Import Types

**Wildcard:** `include module.*;`
- Imports all functions from module

**Specific:** `include module.function;`
- Imports only named function

## Performance Characteristics

### Compile Time

- **Lexer:** O(n) - linear in source size
- **Parser:** O(n) - single pass
- **Analyzer:** O(n) - linear in AST nodes
- **Optimizer:** O(n × passes)
- **Codegen:** O(n) - linear in AST nodes

**Typical Performance:**
- Small files (< 100 lines): < 0.1s
- Medium files (< 1000 lines): < 0.5s
- Large files (< 10000 lines): < 2s

### Runtime Performance

**Zero-Cost Abstractions:**
- Ownership tracking: Compile-time only, zero runtime cost
- Type checking: Compile-time only, zero runtime cost
- Pattern matching: Compiles to efficient C code

**Generated Code Quality:**
- Comparable to hand-written C
- Benefits from C compiler optimizations
- No runtime library overhead

## Toolchain Integration

### Build Systems

Integrates with standard build tools:
- **Make** - Via custom rules
- **CMake** - Via custom commands
- **Shell Scripts** - Direct invocation

### Debuggers

Debug generated C code:
- **GDB** - On Linux/macOS
- **LLDB** - On macOS
- **MSVC Debugger** - On Windows

Use `--emit-c` flag to inspect generated C code.

### Editors

- **VS Code** - Official extension with full support
- **Vim/Neovim** - Use C syntax highlighting
- **Emacs** - Use C mode
- **Sublime Text** - Custom syntax definition

## Extension Points

### Adding Language Features

1. **Add Token Type** (`lexer.h`)
2. **Add Lexer Recognition** (`lexer.c`)
3. **Add Parser Support** (`parser.c`)
4. **Add Semantic Analysis** (`analyzer.c`)
5. **Add Optimization** (`optimizer.c`) - optional
6. **Add Code Generation** (`codegen.c`)

### Adding Standard Library

1. Create `.lync` file in `LyncLibs/`
2. Define functions
3. Use via `include` statement

Example: `LyncLibs/math.lync`
```c
def abs(x: int): int {
    if (x < 0) {
        return -x;
    }
    return x;
}
```

Usage:
```c
include math.abs;

def main(): int {
    x: int = abs(-42);
    return 0;
}
```

## Future Architecture Plans

### Incremental Compilation

Cache parsed modules to avoid re-parsing:
```
Module → Parse → Cache
                   ↓
         (if unchanged) Reuse Cache
```

### Parallel Compilation

Compile independent modules concurrently:
```
main.lync ──┬── module1.lync (thread 1)
            ├── module2.lync (thread 2)
            └── module3.lync (thread 3)
```

### LLVM Backend

Generate LLVM IR instead of C:
```
AST → LLVM IR → Optimizations → Machine Code
```

Benefits:
- Better optimizations
- More platforms
- Faster compilation

## Related Pages

- [[Compiler Reference]] - Detailed compiler internals
- [[Ownership System]] - Memory safety design
- [[Type System]] - Type checking architecture
- [[Module System]] - Import resolution
- [[Roadmap]] - Future architectural changes