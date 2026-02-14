<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compiler Reference</h1>
<p>The Lync compiler is a multi-stage transpiler that converts Lync source code to C, then uses a C compiler to produce native executables. This page documents the compiler's architecture and internals for developers who want to understand or contribute to the compiler.</p>
<h2>Architecture Overview</h2>
<p>Lync follows a traditional compiler pipeline with five main stages:</p>
<pre><code>Source Code (.lync)
    ↓
[Lexer] → Tokens
    ↓
[Parser] → Abstract Syntax Tree (AST)
    ↓
[Analyzer] → Validated &amp; Type-Checked AST
    ↓
[Optimizer] → Optimized AST (optional)
    ↓
[Codegen] → C Source Code (.c)
    ↓
[C Compiler] → Native Executable
</code></pre>
<h2>Compilation Stages</h2>
<h3>1. Lexer (Tokenization)</h3>
<p><strong>Purpose:</strong> Convert source code into tokens.</p>
<p><strong>Input:</strong> Raw source code string<br>
<strong>Output:</strong> Array of tokens with location information</p>
<p><strong>Implementation:</strong> <code>lexer.c</code> / <code>lexer.h</code></p>
<p>The lexer performs:</p>
<ul>
<li>Character-by-character scanning</li>
<li>Keyword recognition</li>
<li>Operator detection</li>
<li>String/character literal parsing</li>
<li>Comment removal</li>
<li>Location tracking (line, column, filename)</li>
</ul>
<p><strong>Token Structure:</strong></p>
<pre><code class="language-c">typedef struct {
    TokenType type;       // INT_LIT_T, VAR_T, PLUS_T, etc.
    void* value;          // Actual value (for literals)
    int line;             // Source line number
    int column;           // Source column number
    const char* filename; // Source file name
} Token;
</code></pre>
<p><strong>Example:</strong></p>
<pre><code class="language-c">// Input
x: int = 5 + 3;

// Output Tokens
[VAR_T("x"), COLON_T, INT_KEYWORD_T, EQUALS_T, 
 INT_LIT_T(5), PLUS_T, INT_LIT_T(3), SEMICOLON_T]
</code></pre>
<h3>2. Parser (AST Construction)</h3>
<p><strong>Purpose:</strong> Build an Abstract Syntax Tree from tokens.</p>
<p><strong>Input:</strong> Token array<br>
<strong>Output:</strong> AST (Program structure with functions)</p>
<p><strong>Implementation:</strong> <code>parser.c</code> / <code>parser.h</code></p>
<p>The parser:</p>
<ul>
<li>Constructs hierarchical AST nodes</li>
<li>Validates syntax</li>
<li>Handles operator precedence</li>
<li>Processes include statements</li>
<li>Builds function signatures</li>
</ul>
<p><strong>AST Node Types:</strong></p>
<p><strong>Expressions:</strong></p>
<pre><code class="language-c">typedef enum {
    INT_LIT_E,       // 42
    BOOL_LIT_E,      // true/false
    STR_LIT_E,       // "hello"
    CHAR_LIT_E,      // 'A'
    FLOAT_LIT_E,     // 3.14
    NULL_LIT_E,      // null
    VAR_E,           // x
    ARRAY_ACCESS_E,  // arr[i]
    FUNC_CALL_E,     // foo(a, b)
    UN_OP_E,         // !x, -x
    BIN_OP_E,        // x + y
    MATCH_E,         // match x { ... }
    ALLOC_E,         // alloc 42
    SOME_E,          // some(x)
    // ...
} ExprType;
</code></pre>
<p><strong>Statements:</strong></p>
<pre><code class="language-c">typedef enum {
    VAR_DECL_S,          // x: int = 5;
    ASSIGN_S,            // x = 10;
    ARRAY_ELEM_ASSIGN_S, // arr[i] = val;
    IF_S,                // if (cond) { }
    WHILE_S,             // while (cond) { }
    FOR_S,               // for (i: 0 to 10) { }
    BLOCK_S,             // { stmt; stmt; }
    MATCH_S,             // match x { ... }
    FREE_S,              // free ptr;
    EXPR_STMT_S,         // func(); (expression as statement)
} StmtType;
</code></pre>
<h3>3. File Loader (Module Resolution)</h3>
<p><strong>Purpose:</strong> Handle <code>include</code> statements and load imported files.</p>
<p><strong>Input:</strong> Main AST with include statements<br>
<strong>Output:</strong> Merged AST with all imported functions</p>
<p><strong>Implementation:</strong> <code>file_loader.c</code> / <code>file_loader.h</code></p>
<p><strong>Process:</strong></p>
<ol>
<li>Parse include statements from main file</li>
<li>Resolve module paths (e.g., <code>utils.math</code> → <code>utils/math.lync</code>)</li>
<li>Load and parse each included file</li>
<li>Merge functions based on import type (<code>*</code> or specific)</li>
<li>Detect circular includes (max depth: 32)</li>
<li>Handle standard library (<code>std.*</code>) separately</li>
</ol>
<p><strong>Example:</strong></p>
<pre><code class="language-c">// main.lync
include utils.math.square;

// Compiler resolves to: utils/math.lync
// Loads file, parses it
// Merges square() function into main program
</code></pre>
<h3>4. Analyzer (Semantic Analysis)</h3>
<p><strong>Purpose:</strong> Type checking and ownership validation.</p>
<p><strong>Input:</strong> AST<br>
<strong>Output:</strong> Validated AST with type annotations</p>
<p><strong>Implementation:</strong> <code>analyzer.c</code> / <code>analyzer.h</code></p>
<p>The analyzer performs:</p>
<ul>
<li><strong>Type checking</strong> - Ensure type compatibility</li>
<li><strong>Ownership tracking</strong> - Track variable states (ALIVE/MOVED/FREED)</li>
<li><strong>Lifetime validation</strong> - Prevent dangling references</li>
<li><strong>Nullable checking</strong> - Enforce pattern matching on nullables</li>
<li><strong>Scope management</strong> - Track variable visibility</li>
<li><strong>Function resolution</strong> - Resolve overloaded functions</li>
</ul>
<p><strong>Symbol Table:</strong></p>
<pre><code class="language-c">typedef struct {
    TokenType type;
    char* name;
    Ownership ownership;
    VarState state;          // ALIVE, MOVED, FREED
    bool is_nullable;
    bool is_const;
    bool is_array;
    int array_size;
} Symbol;
</code></pre>
<p><strong>Variable States:</strong></p>
<pre><code class="language-c">typedef enum {
    ALIVE,   // Can be used
    MOVED,   // Ownership transferred
    FREED,   // Has been freed
} VarState;
</code></pre>
<p><strong>Checks performed:</strong></p>
<ul>
<li>Use after free</li>
<li>Double free</li>
<li>Memory leaks (unfree'd owned pointers)</li>
<li>Type mismatches</li>
<li>Null safety violations</li>
<li>Const violations</li>
<li>Array bounds (when possible at compile-time)</li>
</ul>
<h3>5. Optimizer (AST Optimization)</h3>
<p><strong>Purpose:</strong> Improve code quality and performance.</p>
<p><strong>Input:</strong> Validated AST<br>
<strong>Output:</strong> Optimized AST</p>
<p><strong>Implementation:</strong> <code>optimizer.c</code> / <code>optimizer.h</code></p>
<p><strong>Optimization Levels:</strong></p>
<pre><code class="language-c">typedef enum {
    OPT_NONE = 0,
    OPT_CONST_FOLD = 1 &lt;&lt; 0,   // -O1: Constant folding
    OPT_DEAD_CODE = 1 &lt;&lt; 1,     // -O2: Dead code elimination
    OPT_PEEPHOLE = 1 &lt;&lt; 2,      // -O2: Peephole optimizations
    OPT_INLINE = 1 &lt;&lt; 3,        // -O3: Function inlining
} OptimizationLevel;
</code></pre>
<p><strong>Optimizations:</strong></p>
<ol>
<li>
<p><strong>Constant Folding</strong> (<code>-O1</code>):</p>
<pre><code class="language-c">// Before
x: int = 2 + 3 * 4;

// After
x: int = 14;
</code></pre>
</li>
<li>
<p><strong>Dead Code Elimination</strong> (<code>-O2</code>):</p>
<pre><code class="language-c">// Before
if (false) {
    unreachable_code();
}

// After
// (removed)
</code></pre>
</li>
<li>
<p><strong>Peephole</strong> (<code>-O2</code>):</p>
<ul>
<li>Simplify patterns like <code>x = x + 0</code> → <code>// removed</code></li>
<li>Remove redundant assignments</li>
</ul>
</li>
<li>
<p><strong>Inlining</strong> (<code>-O3</code>):</p>
<pre><code class="language-c">// Before
def add(a: int, b: int): int { return a + b; }
result: int = add(2, 3);

// After
result: int = 2 + 3;  // Inlined
</code></pre>
</li>
</ol>
<h3>6. Code Generator (C Transpilation)</h3>
<p><strong>Purpose:</strong> Convert AST to C source code.</p>
<p><strong>Input:</strong> Validated (and optionally optimized) AST<br>
<strong>Output:</strong> C source code</p>
<p><strong>Implementation:</strong> <code>codegen.c</code> / <code>codegen.h</code></p>
<p><strong>Translation Examples:</strong></p>
<p><strong>Lync Types → C Types:</strong></p>
<pre><code class="language-c">int     → int
bool    → bool
char    → char
float   → float
double  → double
string  → const char*
void    → void

own int     → int*
ref int     → int*
own? int    → int* (nullable in C)
[5] int     → int[5]
own [5] int → int*
</code></pre>
<p><strong>Ownership → C:</strong></p>
<pre><code class="language-c">// Lync
ptr: own int = alloc 42;
free ptr;

// C
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
</code></pre>
<p><strong>Pattern Matching → C:</strong></p>
<pre><code class="language-c">// Lync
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
</code></pre>
<p><strong>Arrays of Owned Pointers (Cascading Free):</strong></p>
<pre><code class="language-c">// Lync
ptrs: own [5] own int;
free ptrs;

// C
int** ptrs = malloc(5 * sizeof(int*));
// ... initialize ...

// Cascading free
for (int i = 0; i &lt; 5; i++) {
    free(ptrs[i]);
}
free(ptrs);
</code></pre>
<h3>7. C Backend (Native Compilation)</h3>
<p><strong>Purpose:</strong> Compile generated C code to native executable.</p>
<p><strong>Compiler Detection:</strong>
The compiler automatically detects available C compilers in this priority order:</p>
<p><strong>Windows:</strong></p>
<ol>
<li>GCC (MinGW)</li>
<li>Clang</li>
<li>MSVC (cl.exe)</li>
</ol>
<p><strong>Linux/macOS:</strong></p>
<ol>
<li>cc (system compiler)</li>
<li>GCC</li>
<li>Clang</li>
</ol>
<p><strong>Requirements:</strong></p>
<ul>
<li>C23 support (or good C17/C11 compatibility)</li>
<li>GCC 13+ or Clang 16+ recommended</li>
</ul>
<h2>Error Collection System</h2>
<p><strong>Implementation:</strong> <code>error.c</code> / <code>error.h</code></p>
<p>Lync uses a sophisticated error collection system that batches errors:</p>
<p><strong>Features:</strong></p>
<ul>
<li>Collects up to 20 errors before stopping</li>
<li>ANSI color support (auto-detected)</li>
<li>Severity levels: ERROR, WARNING, NOTE</li>
<li>Source location tracking</li>
<li>Stage identification (which compiler phase)</li>
</ul>
<p><strong>Error Format:</strong></p>
<pre><code>[file:line:col] stage:severity: message
  |
  | (source context if available)
  |
</code></pre>
<p><strong>Example Output:</strong></p>
<pre><code>[test.lync:5:11] analyzer:error: use of freed variable 'ptr'
  |
3 |     free ptr;
  |          --- variable freed here
4 | 
5 |     print(ptr);
  |           ^^^ use of freed variable
</code></pre>
<h2>Trace Mode</h2>
<p>Enable with <code>-trace</code> flag to see compiler internals:</p>
<pre><code class="language-bash">lync -trace program.lync
</code></pre>
<p><strong>Output:</strong></p>
<pre><code>[lexer:trace] starting lexical analysis
  [lexer:trace] tokenizing...
  [lexer:trace] completed, 42 tokens
[parser:trace] starting parsing
  [parser:trace] parsing function 'main'
  [parser:trace] parsed 3 functions, 2 imports
[analyzer:trace] starting semantic analysis
  [analyzer:trace] analyzing function 'main'
  [analyzer:trace] analysis complete
[codegen:trace] starting code generation
  [codegen:trace] wrote program.c
  [codegen:trace] invoking C backend
  [codegen:trace] running: gcc program.c -o program
  [codegen:trace] C compiler exited with 0
</code></pre>
<h2>Data Structures</h2>
<h3>Program Structure</h3>
<pre><code class="language-c">typedef struct {
    ImportList* imports;        // include statements
    ExternBlock** externBlocks; // extern blocks
    Func** functions;           // function definitions
    int func_count;
} Program;
</code></pre>
<h3>Function Signature</h3>
<pre><code class="language-c">typedef struct {
    char* name;
    FuncParam* parameters;
    int paramNum;
    TokenType retType;
    Ownership retOwnership;
    bool isExtern;
} FuncSign;
</code></pre>
<h3>Expression Node</h3>
<pre><code class="language-c">struct Expr {
    ExprType type;
    SourceLocation loc;
    TokenType analyzedType;  // Filled by analyzer
    bool is_nullable;        // Filled by analyzer
    
    union {
        int int_val;
        char* str_val;
        struct { char* name; } var;
        struct { Expr* left; TokenType op; Expr* right; } bin_op;
        // ... other variants
    } as;
};
</code></pre>
<h2>Building the Compiler</h2>
<h3>Requirements</h3>
<ul>
<li>CMake 3.29+</li>
<li>C compiler (GCC/Clang/MSVC)</li>
<li>Standard C library</li>
</ul>
<h3>Build Steps</h3>
<pre><code class="language-bash"># Configure
cmake -B build -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build

# Install (optional)
sudo cmake --install build
</code></pre>
<h3>Development Build</h3>
<pre><code class="language-bash"># Debug build with symbols
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build

# Run with trace
./build/lync -trace test.lync
</code></pre>
<h2>Source Code Organization</h2>
<pre><code>lync/
├── lexer.c/h          - Tokenization
├── parser.c/h         - AST construction
├── analyzer.c/h       - Type checking &amp; ownership
├── optimizer.c/h      - AST optimization
├── codegen.c/h        - C code generation
├── error.c/h          - Error collection
├── file_loader.c/h    - Module system
├── common.h           - Shared types and macros
└── main.c             - CLI entry point
</code></pre>
<h3>Key Files</h3>

File | Purpose | Lines
-- | -- | --
lexer.c | Tokenization | ~800
parser.c | Parsing & AST | ~2000
analyzer.c | Semantic analysis | ~1500
optimizer.c | Optimizations | ~500
codegen.c | C generation | ~1200
error.c | Error handling | ~200
file_loader.c | Module loading | ~300


<h2>Extension Points</h2>
<h3>Adding New Types</h3>
<ol>
<li>Add token type in <code>lexer.h</code>: <code>NEW_TYPE_T</code></li>
<li>Add token recognition in <code>lexer.c</code></li>
<li>Add parsing in <code>parser.c</code></li>
<li>Add type checking in <code>analyzer.c</code></li>
<li>Add C translation in <code>codegen.c</code></li>
</ol>
<h3>Adding New Operators</h3>
<ol>
<li>Add token type in <code>lexer.h</code></li>
<li>Add lexer recognition in <code>lexer.c</code></li>
<li>Update operator precedence in <code>parser.c</code></li>
<li>Add type checking in <code>analyzer.c</code></li>
<li>Add C code generation in <code>codegen.c</code></li>
</ol>
<h3>Adding New Statements</h3>
<ol>
<li>Add statement type in <code>parser.h</code>: <code>NEW_STMT_S</code></li>
<li>Add parsing in <code>parseStatement()</code> in <code>parser.c</code></li>
<li>Add analysis in <code>analyze_stmt()</code> in <code>analyzer.c</code></li>
<li>Add code generation in <code>emit_stmt()</code> in <code>codegen.c</code></li>
</ol>
<h2>Testing</h2>
<p>Currently manual testing. Planned:</p>
<ul>
<li>Unit tests for each compiler stage</li>
<li>Integration tests for full compilation</li>
<li>Regression test suite</li>
</ul>
<h3>Manual Testing</h3>
<pre><code class="language-bash"># Test a feature
echo 'def main(): int { return 0; }' &gt; test.lync
lync test.lync
./test

# Test with trace
lync -trace test.lync
</code></pre>
<h2>Performance</h2>
<p><strong>Compilation Speed:</strong></p>
<ul>
<li>Small files (&lt; 100 lines): &lt; 0.1s</li>
<li>Medium files (&lt; 1000 lines): &lt; 0.5s</li>
<li>Large files (&lt; 10000 lines): &lt; 2s</li>
</ul>
<p>Bottleneck is typically the C compiler, not Lync.</p>
<p><strong>Memory Usage:</strong></p>
<ul>
<li>Lexer: O(n) for input size</li>
<li>Parser: O(n) for AST nodes</li>
<li>Analyzer: O(n) for symbols</li>
<li>Optimizer: O(n) for passes</li>
<li>Codegen: O(n) for output</li>
</ul>
<h2>Known Limitations</h2>
<h3>Technical Debt</h3>
<ol>
<li><strong>Memory Leaks in Compiler:</strong> AST nodes not freed (acceptable for short-lived process)</li>
<li><strong>Error Recovery:</strong> Stops on first error in some cases</li>
<li><strong>Parser Complexity:</strong> Large functions need refactoring</li>
</ol>
<h3>Planned Improvements</h3>
<ul>
<li>Arena allocator for compiler memory</li>
<li>Better error recovery</li>
<li>Incremental compilation</li>
<li>Parallel compilation of modules</li>
</ul>
<h2>Related Pages</h2>
<ul>
<li>[[CLI Usage]] - Using the compiler</li>
<li>[[Diagnostics]] - Understanding error messages</li>
<li>[[Installation]] - Building from source</li>
<li>[[Architecture]] - High-level design (this page)</li>
<li>[[Contributing]] - How to contribute</li>
</ul></body></html><!--EndFragment-->
</body>
</html>