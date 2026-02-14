<html>
<body>
<!--StartFragment--><html><head></head><body><h1>VS Code Extension</h1>
<p>Official Visual Studio Code extension for the Lync programming language, providing syntax highlighting, error checking, code snippets, and integrated compilation.</p>
<p><strong>Current Version:</strong> 0.3.2</p>
<h2>Features</h2>
<h3>Syntax Highlighting</h3>
<p>Full syntax support for <code>.lync</code> files:</p>
<ul>
<li><strong>Keywords:</strong> <code>def</code>, <code>if</code>, <code>else</code>, <code>while</code>, <code>for</code>, <code>match</code>, <code>return</code>, <code>include</code>, <code>const</code>, <code>extern</code></li>
<li><strong>Types:</strong> <code>int</code>, <code>bool</code>, <code>void</code>, <code>string</code>, <code>char</code>, <code>float</code>, <code>double</code></li>
<li><strong>Ownership:</strong> <code>own</code>, <code>ref</code>, <code>own?</code>, <code>ref?</code> (nullable)</li>
<li><strong>Memory:</strong> <code>alloc</code>, <code>free</code></li>
<li><strong>Nullable:</strong> <code>some</code>, <code>null</code></li>
<li><strong>Built-ins:</strong> <code>print</code>, <code>length</code></li>
<li><strong>Standard Library:</strong> <code>read_int</code>, <code>read_str</code>, <code>read_bool</code>, <code>read_char</code>, <code>read_key</code></li>
<li><strong>Module Paths:</strong> <code>std.io.*</code>, <code>std.io.read_int</code>, etc.</li>
<li><strong>Arrays:</strong> <code>int[5]</code>, <code>arr[index]</code>, <code>alloc int[n]</code></li>
<li><strong>Comments:</strong> Single-line <code>//</code> and multi-line <code>/* */</code></li>
<li><strong>Extern Blocks:</strong> <code>extern &lt;header.h&gt; { ... }</code></li>
</ul>
<h3>Real-Time Error Checking</h3>
<p>The extension runs the Lync compiler in the background:</p>
<ul>
<li><strong>Errors</strong> (red squiggles) - Compilation errors</li>
<li><strong>Warnings</strong> (yellow squiggles) - Compiler warnings</li>
<li><strong>Notes</strong> (blue info) - Additional context</li>
</ul>
<p>Diagnostics update automatically 500ms after you stop typing.</p>
<p><strong>Example:</strong></p>
<pre><code class="language-c">ptr: own int = alloc 42;
free ptr;
print(ptr);  // Red squiggle: use of freed variable
</code></pre>
<h3>Run Commands</h3>
<p>Execute Lync code directly from VS Code:</p>
<h4>Keyboard Shortcuts</h4>

Shortcut | Action
-- | --
Ctrl+Shift+B | Compile current file
Ctrl+Shift+R | Run current file (compile & execute)
F5 | Compile and run


<p><strong>Example:</strong></p>
<pre><code class="language-c">Type: externmath
Press Tab
Result:
extern &lt;math.h&gt; {
    def sqrt(x: double): double;
    def pow(x: double, y: double): double;
    def sin(x: double): double;
    def cos(x: double): double;
}
</code></pre>
<h2>Installation</h2>
<h3>From VS Code Marketplace</h3>
<ol>
<li>Open VS Code</li>
<li>Press <code>Ctrl+Shift+X</code> to open Extensions</li>
<li>Search for "Lync"</li>
<li>Click "Install"</li>
</ol>
<h3>From VSIX File</h3>
<ol>
<li>Download <code>lync-language-0.3.2.vsix</code> from the <a href="https://github.com/TheHeliPilot/lync/releases">releases page</a></li>
<li>Open VS Code</li>
<li>Press <code>Ctrl+Shift+P</code></li>
<li>Type "Extensions: Install from VSIX..."</li>
<li>Select the downloaded <code>.vsix</code> file</li>
</ol>
<h2>Configuration</h2>
<h3>Compiler Path</h3>
<p>Set custom compiler path in VS Code settings:</p>
<ol>
<li>Press <code>Ctrl+,</code> to open Settings</li>
<li>Search for "Lync"</li>
<li>Set <strong>Lync: Compiler Path</strong></li>
</ol>
<p><strong>Default:</strong> <code>lync</code> (uses system PATH)</p>
<p><strong>Custom Examples:</strong></p>
<ul>
<li>Windows: <code>C:\Program Files\Lync\lync.exe</code></li>
<li>Linux: <code>/usr/local/bin/lync</code></li>
<li>macOS: <code>/usr/local/bin/lync</code></li>
<li>Development: <code>C:\Projects\lync\build\lync.exe</code></li>
</ul>
<h3>Run in Terminal</h3>
<p>Control whether programs run in the integrated terminal:</p>
<p><strong>Lync: Run In Terminal</strong> - Default: <code>true</code></p>
<p>When enabled, programs run in the integrated terminal where you can interact with them (input, output, etc.).</p>
<h2>Using the Extension</h2>
<h3>Quick Start</h3>
<ol>
<li>Create a new file: <code>hello.lync</code></li>
<li>Type <code>defmain</code> and press Tab</li>
<li>Add code inside the function</li>
<li>Press <code>Ctrl+Shift+R</code> to run</li>
</ol>
<h3>Example Workflow</h3>
<pre><code class="language-c">// 1. Type 'defmain' + Tab
def main(): int {
    // 2. Type 'readint' + Tab
    print("Enter a number:");
    input: own? int = read_int();

    match input {
        some(n): {
            // 3. Add your logic
            print("You entered:", n);
        }
        null: {
            print("Invalid input");
        }
    };

    free input;
    return 0;
}

// 4. Press Ctrl+Shift+R to compile and run
</code></pre>
<h3>Real-Time Error Checking</h3>
<p>As you type, the extension shows errors inline:</p>
<pre><code class="language-c">ptr: own int = alloc 42;
free ptr;
print(ptr);  // Red squiggle appears
</code></pre>
<p>Hover over the squiggle to see the error:</p>
<pre><code>[analyzer:error] use of freed variable 'ptr'
</code></pre>
<h3>Auto-Completion</h3>
<ul>
<li>Brackets: <code>{</code> auto-closes to <code>{}</code></li>
<li>Parentheses: <code>(</code> auto-closes to <code>()</code></li>
<li>Quotes: <code>"</code> auto-closes to <code>""</code></li>
<li>Auto-indent after opening braces</li>
</ul>
<h2>Troubleshooting</h2>
<h3>"lync: command not found"</h3>
<p>The compiler is not in your PATH.</p>
<p><strong>Fix:</strong></p>
<ol>
<li>Install Lync system-wide using the install script, OR</li>
<li>Set custom compiler path in VS Code settings</li>
</ol>
<h3>Diagnostics Not Working</h3>
<p>Error checking requires the compiler.</p>
<p><strong>Fix:</strong></p>
<ol>
<li>Ensure Lync is installed</li>
<li>Check compiler path in settings</li>
<li>Try running <code>lync --version</code> in terminal</li>
</ol>
<h3>Code Doesn't Run</h3>
<p><strong>Check:</strong></p>
<ol>
<li>File is saved (auto-saves before run)</li>
<li>No compilation errors in the file</li>
<li>Compiler path is correct in settings</li>
</ol>
<h3>Snippets Not Expanding</h3>
<p><strong>Check:</strong></p>
<ol>
<li>File has <code>.lync</code> extension</li>
<li>Language mode is "Lync" (bottom-right corner of VS Code)</li>
<li>You're pressing <code>Tab</code> after typing the prefix</li>
</ol>
<h3>Terminal Output Not Showing</h3>
<p><strong>Check:</strong></p>
<ol>
<li>"Lync: Run In Terminal" is enabled in settings</li>
<li>Integrated terminal is visible (`Ctrl+``)</li>
</ol>
<h2>Features by Version</h2>
<h3>0.3.2 (Current)</h3>
<ul>
<li>Float and double syntax highlighting</li>
<li>Extern block support</li>
<li>Character literals</li>
<li>Updated for latest compiler changes</li>
</ul>
<h3>0.3.1</h3>
<ul>
<li>File include support</li>
<li>Autocompletion for local <code>.lync</code> files</li>
<li>Module path resolution</li>
</ul>
<h3>0.3.0</h3>
<ul>
<li>New array syntax (<code>[size] type</code>)</li>
<li>Arrays of owned pointers</li>
<li>Cascading free support</li>
</ul>
<h3>0.2.1</h3>
<ul>
<li>Immutability support (<code>const</code> keyword)</li>
<li>Const parameter snippets</li>
<li>Auto-const for loop variables</li>
</ul>
<h3>0.2.0</h3>
<ul>
<li>Module system support</li>
<li>Standard library highlighting</li>
<li>Run commands (Ctrl+Shift+R, etc.)</li>
<li>Include snippets</li>
</ul>
<h3>0.1.0</h3>
<ul>
<li>Initial release</li>
<li>Basic syntax highlighting</li>
<li>Real-time error checking</li>
<li>Code snippets</li>
</ul>
<h2>Tips and Tricks</h2>
<h3>Snippet Workflow</h3>
<p>Chain snippets for faster coding:</p>
<pre><code class="language-c">1. defmain + Tab
2. readint + Tab
3. matchnull + Tab
</code></pre>
<h3>Custom Snippets</h3>
<p>Add your own snippets in VS Code:</p>
<ol>
<li>File → Preferences → Configure User Snippets</li>
<li>Select "lync"</li>
<li>Add custom snippets</li>
</ol>
<h3>Keyboard Navigation</h3>
<ul>
<li><code>F12</code> - Go to definition (when implemented)</li>
<li><code>Ctrl+Space</code> - Trigger snippet suggestions</li>
<li><code>Ctrl+Shift+P</code> - Command palette</li>
</ul>
<h3>Multi-File Projects</h3>
<p>When working with multiple files:</p>
<ol>
<li>Keep all <code>.lync</code> files in the project directory</li>
<li>Use <code>include</code> statements for imports</li>
<li>Compile the main file (includes are resolved automatically)</li>
</ol>
<h2>Reporting Issues</h2>
<p>Found a bug or have a feature request?</p>
<ol>
<li>Check <a href="https://github.com/TheHeliPilot/lync/issues">existing issues</a></li>
<li>Create a new issue with:
<ul>
<li>VS Code version</li>
<li>Extension version</li>
<li>Steps to reproduce</li>
<li>Sample code (if applicable)</li>
</ul>
</li>
</ol>
<h2>Related Pages</h2>
<ul>
<li>[[Installation]] - Installing the Lync compiler</li>
<li>[[Quick Start]] - Learning Lync basics</li>
<li>[[CLI Usage]] - Using the compiler from command line</li>
<li>[[Module System]] - Using includes and standard library</li>
<li>[[Diagnostics]] - Understanding error messages</li>
</ul></body></html><!--EndFragment-->
</body>
</html># VS Code Extension

Official Visual Studio Code extension for the Lync programming language, providing syntax highlighting, error checking, code snippets, and integrated compilation.

**Current Version:** 0.3.2

## Features

### Syntax Highlighting

Full syntax support for `.lync` files:

- **Keywords:** `def`, `if`, `else`, `while`, `for`, `match`, `return`, `include`, `const`, `extern`
- **Types:** `int`, `bool`, `void`, `string`, `char`, `float`, `double`
- **Ownership:** `own`, `ref`, `own?`, `ref?` (nullable)
- **Memory:** `alloc`, `free`
- **Nullable:** `some`, `null`
- **Built-ins:** `print`, `length`
- **Standard Library:** `read_int`, `read_str`, `read_bool`, `read_char`, `read_key`
- **Module Paths:** `std.io.*`, `std.io.read_int`, etc.
- **Arrays:** `int[5]`, `arr[index]`, `alloc int[n]`
- **Comments:** Single-line `//` and multi-line `/* */`
- **Extern Blocks:** `extern <header.h> { ... }`

### Real-Time Error Checking

The extension runs the Lync compiler in the background:

- **Errors** (red squiggles) - Compilation errors
- **Warnings** (yellow squiggles) - Compiler warnings  
- **Notes** (blue info) - Additional context

Diagnostics update automatically 500ms after you stop typing.

**Example:**
```c
ptr: own int = alloc 42;
free ptr;
print(ptr);  // Red squiggle: use of freed variable
```

### Run Commands

Execute Lync code directly from VS Code:

#### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Shift+B` | Compile current file |
| `Ctrl+Shift+R` | Run current file (compile & execute) |
| `F5` | Compile and run |

#### Commands (Ctrl+Shift+P)

- **Lync: Compile Current File** - Compile to executable
- **Lync: Run Current File** - Uses `lync run` (one-step compile & execute)
- **Lync: Compile and Run** - Compile, then run the executable

#### Right-Click Menu

Right-click in any `.lync` file to access all run commands.

#### Terminal Integration

- Files are automatically saved before compilation
- All output appears in the integrated terminal
- Interactive programs work perfectly (can read user input)
- Cross-platform: PowerShell on Windows, bash on Unix

## Code Snippets

### Module Imports

| Prefix | Expands To |
|--------|------------|
| `include` | `include module.*;` |
| `includes` | `include module.function;` |
| `incio` | `include std.io.*;` |
| `increadint` | `include std.io.read_int;` |
| `increadstr` | `include std.io.read_str;` |

**Example:**
```c
Type: incio
Press Tab
Result: include std.io.*;
```

### Control Flow

| Prefix | Expands To |
|--------|------------|
| `defmain` | Main function skeleton |
| `def` | Function definition |
| `defconst` | Function with const parameter |
| `if` | If statement |
| `ife` | If-else statement |
| `while` | While loop |
| `dowhile` | Do-while loop |
| `for` | For range loop |

**Example:**
```c
Type: defmain
Press Tab
Result:
def main(): int {
    $0
    return 0;
}
```

### Variables

| Prefix | Expands To |
|--------|------------|
| `vari` | Integer variable: `x: int = $0;` |
| `varb` | Boolean variable: `alive: bool = $0;` |
| `vars` | String variable: `str: string = "$0";` |
| `varf` | Float variable: `f: float = $0;` |
| `vard` | Double variable: `d: double = $0;` |
| `varc` | Char variable: `c: char = '$0';` |
| `varown` | Owned pointer: `ptr: own int = alloc $0;` |
| `varref` | Reference: `r: ref int = $0;` |
| `varownnull` | Nullable owned: `ptr: own? int = $0;` |
| `varrefnull` | Nullable ref: `r: ref? int = $0;` |

**Immutable (const):**
| Prefix | Expands To |
|--------|------------|
| `varci` | Const integer |
| `varcb` | Const boolean |
| `varcs` | Const string |
| `varcown` | Const owned pointer |

**Memory management:**
| Prefix | Expands To |
|--------|------------|
| `allocfree` | Alloc and free pattern |

### Pattern Matching

| Prefix | Expands To |
|--------|------------|
| `match` | Match expression |
| `matchs` | Match statement |
| `matchnull` | Match nullable (some/null statement) |
| `matchnulle` | Match nullable expression |
| `ifsome` | If some() check for nullable |
| `ifsomeelse` | If some() with else branch |

**Example:**
```c
Type: matchnull
Press Tab
Result:
match $1 {
    some($2): {
        $0
    }
    null: {
        
    }
};
```

### Standard Library I/O

| Prefix | Expands To |
|--------|------------|
| `readint` | Read integer with match unwrapping |
| `readstr` | Read string with match unwrapping |
| `readbool` | Read boolean with match unwrapping |
| `readchar` | Read char with match unwrapping |
| `readkey` | Read single keypress with match unwrapping |
| `print` | Print statement: `print($0);` |
| `printm` | Print multiple values: `print($1, $2);` |

**Example:**
```c
Type: readint
Press Tab
Result:
print("Enter a number:");
input: own? int = read_int();

match input {
    some(n): {
        $0
    }
    null: {
        print("Invalid input");
    }
};

free input;
```

### Arrays

| Prefix | Expands To |
|--------|------------|
| `array` | Stack array: `arr: [5] int = {1, 2, 3, 4, 5};` |
| `arrayown` | Heap array with alloc/free |
| `arrayget` | Access element: `x: int = arr[index];` |
| `arrayset` | Assign element: `arr[index] = value;` |
| `arraylen` | Get length: `len: int = length(arr);` |
| `arrayloop` | Loop through array |

### Extern Blocks

| Prefix | Expands To |
|--------|------------|
| `extern` | Extern block template |
| `externmath` | Extern math.h block with common functions |

**Example:**
```c
Type: externmath
Press Tab
Result:
extern <math.h> {
    def sqrt(x: double): double;
    def pow(x: double, y: double): double;
    def sin(x: double): double;
    def cos(x: double): double;
}
```

## Installation

### From VS Code Marketplace

1. Open VS Code
2. Press `Ctrl+Shift+X` to open Extensions
3. Search for "Lync"
4. Click "Install"

### From VSIX File

1. Download `lync-language-0.3.2.vsix` from the [[releases page](https://github.com/TheHeliPilot/lync/releases)](https://github.com/TheHeliPilot/lync/releases)
2. Open VS Code
3. Press `Ctrl+Shift+P`
4. Type "Extensions: Install from VSIX..."
5. Select the downloaded `.vsix` file

## Configuration

### Compiler Path

Set custom compiler path in VS Code settings:

1. Press `Ctrl+,` to open Settings
2. Search for "Lync"
3. Set **Lync: Compiler Path**

**Default:** `lync` (uses system PATH)

**Custom Examples:**
- Windows: `C:\Program Files\Lync\lync.exe`
- Linux: `/usr/local/bin/lync`
- macOS: `/usr/local/bin/lync`
- Development: `C:\Projects\lync\build\lync.exe`

### Run in Terminal

Control whether programs run in the integrated terminal:

**Lync: Run In Terminal** - Default: `true`

When enabled, programs run in the integrated terminal where you can interact with them (input, output, etc.).

## Using the Extension

### Quick Start

1. Create a new file: `hello.lync`
2. Type `defmain` and press Tab
3. Add code inside the function
4. Press `Ctrl+Shift+R` to run

### Example Workflow

```c
// 1. Type 'defmain' + Tab
def main(): int {
    // 2. Type 'readint' + Tab
    print("Enter a number:");
    input: own? int = read_int();

    match input {
        some(n): {
            // 3. Add your logic
            print("You entered:", n);
        }
        null: {
            print("Invalid input");
        }
    };

    free input;
    return 0;
}

// 4. Press Ctrl+Shift+R to compile and run
```

### Real-Time Error Checking

As you type, the extension shows errors inline:

```c
ptr: own int = alloc 42;
free ptr;
print(ptr);  // Red squiggle appears
```

Hover over the squiggle to see the error:
```
[analyzer:error] use of freed variable 'ptr'
```

### Auto-Completion

- Brackets: `{` auto-closes to `{}`
- Parentheses: `(` auto-closes to `()`
- Quotes: `"` auto-closes to `""`
- Auto-indent after opening braces

## Troubleshooting

### "lync: command not found"

The compiler is not in your PATH.

**Fix:**
1. Install Lync system-wide using the install script, OR
2. Set custom compiler path in VS Code settings

### Diagnostics Not Working

Error checking requires the compiler.

**Fix:**
1. Ensure Lync is installed
2. Check compiler path in settings
3. Try running `lync --version` in terminal

### Code Doesn't Run

**Check:**
1. File is saved (auto-saves before run)
2. No compilation errors in the file
3. Compiler path is correct in settings

### Snippets Not Expanding

**Check:**
1. File has `.lync` extension
2. Language mode is "Lync" (bottom-right corner of VS Code)
3. You're pressing `Tab` after typing the prefix

### Terminal Output Not Showing

**Check:**
1. "Lync: Run In Terminal" is enabled in settings
2. Integrated terminal is visible (`Ctrl+``)

## Features by Version

### 0.3.2 (Current)
- Float and double syntax highlighting
- Extern block support
- Character literals
- Updated for latest compiler changes

### 0.3.1
- File include support
- Autocompletion for local `.lync` files
- Module path resolution

### 0.3.0
- New array syntax (`[size] type`)
- Arrays of owned pointers
- Cascading free support

### 0.2.1
- Immutability support (`const` keyword)
- Const parameter snippets
- Auto-const for loop variables

### 0.2.0
- Module system support
- Standard library highlighting
- Run commands (Ctrl+Shift+R, etc.)
- Include snippets

### 0.1.0
- Initial release
- Basic syntax highlighting
- Real-time error checking
- Code snippets

## Tips and Tricks

### Snippet Workflow

Chain snippets for faster coding:

```c
1. defmain + Tab
2. readint + Tab
3. matchnull + Tab
```

### Custom Snippets

Add your own snippets in VS Code:
1. File → Preferences → Configure User Snippets
2. Select "lync"
3. Add custom snippets

### Keyboard Navigation

- `F12` - Go to definition (when implemented)
- `Ctrl+Space` - Trigger snippet suggestions
- `Ctrl+Shift+P` - Command palette

### Multi-File Projects

When working with multiple files:
1. Keep all `.lync` files in the project directory
2. Use `include` statements for imports
3. Compile the main file (includes are resolved automatically)

## Reporting Issues

Found a bug or have a feature request?

1. Check [[existing issues](https://github.com/TheHeliPilot/lync/issues)](https://github.com/TheHeliPilot/lync/issues)
2. Create a new issue with:
   - VS Code version
   - Extension version
   - Steps to reproduce
   - Sample code (if applicable)

## Related Pages

- [[Installation]] - Installing the Lync compiler
- [[Quick Start]] - Learning Lync basics
- [[CLI Usage]] - Using the compiler from command line
- [[Module System]] - Using includes and standard library
- [[Diagnostics]] - Understanding error messages