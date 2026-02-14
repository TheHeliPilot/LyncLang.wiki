<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CLI Usage</h1>
<p>The Lync compiler provides a command-line interface for compiling and running programs.</p>
<h2>Basic Commands</h2>
<h3>Compile</h3>
<p>Compile a Lync program to an executable:</p>
<pre><code class="language-bash">lync file.lync
</code></pre>
<p>This generates an executable named <code>file</code> (or <code>file.exe</code> on Windows).</p>
<h3>Compile and Run</h3>
<p>Compile and immediately execute:</p>
<pre><code class="language-bash">lync run file.lync
</code></pre>
<p>Equivalent to:</p>
<pre><code class="language-bash">lync file.lync
./file
</code></pre>
<h3>Check Version</h3>
<pre><code class="language-bash">lync --version
</code></pre>
<p>Output:</p>
<pre><code>Lync 0.3.2
</code></pre>
<h3>Help</h3>
<pre><code class="language-bash">lync --help
</code></pre>
<p>Shows available commands and options.</p>
<h2>Compiler Options</h2>
<h3>Output File</h3>
<p>Specify custom output name:</p>
<pre><code class="language-bash">lync file.lync -o myprogram
</code></pre>
<p>Generates <code>myprogram</code> instead of <code>file</code>.</p>
<h3>Verbose Output</h3>
<p>See detailed compilation steps:</p>
<pre><code class="language-bash">lync file.lync -v
</code></pre>
<p>Shows:</p>
<ul>
<li>Lexing stage</li>
<li>Parsing stage</li>
<li>Analysis stage</li>
<li>Optimization stage</li>
<li>Code generation stage</li>
<li>C compilation command</li>
</ul>
<h3>Debug Mode</h3>
<p>Include debug information:</p>
<pre><code class="language-bash">lync file.lync -g
</code></pre>
<p>Generates executable with debugging symbols for use with <code>gdb</code> or <code>lldb</code>.</p>
<h3>Optimization Levels</h3>
<p>Control optimization (passed to C compiler):</p>
<pre><code class="language-bash">lync file.lync -O0  # No optimization (default for debug)
lync file.lync -O1  # Basic optimization
lync file.lync -O2  # Recommended for release
lync file.lync -O3  # Aggressive optimization
</code></pre>
<h3>Keep Generated C</h3>
<p>Don't delete intermediate C file:</p>
<pre><code class="language-bash">lync file.lync --keep-c
</code></pre>
<p>Generates <code>file.c</code> and keeps it after compilation.</p>
<h3>C-Only Mode</h3>
<p>Generate C code without compiling:</p>
<pre><code class="language-bash">lync file.lync --emit-c
</code></pre>
<p>Generates <code>file.c</code> but doesn't invoke the C compiler.</p>
<h2>Compilation Pipeline</h2>
<p>Understanding what happens when you run <code>lync</code>:</p>
<ol>
<li><strong>Lexical Analysis</strong> - Source code → tokens</li>
<li><strong>Parsing</strong> - Tokens → Abstract Syntax Tree (AST)</li>
<li><strong>Semantic Analysis</strong> - Type checking, ownership validation</li>
<li><strong>Optimization</strong> - AST transformations</li>
<li><strong>Code Generation</strong> - AST → C code</li>
<li><strong>C Compilation</strong> - C code → executable</li>
</ol>
<h3>Viewing Pipeline</h3>
<pre><code class="language-bash">lync file.lync -v
</code></pre>
<p>Output:</p>
<pre><code>[Lexing] Tokenizing file.lync...
[Parsing] Building AST...
[Analysis] Type checking and ownership validation...
[Optimization] Applying transformations...
[Codegen] Generating C code...
[C Compiler] Compiling with gcc...
Done! Generated: file
</code></pre>
<h2>C Compiler Selection</h2>
<p>Lync automatically detects available C compilers.</p>
<h3>Priority Order</h3>
<ol>
<li><strong>GCC</strong> - Preferred on Linux/macOS</li>
<li><strong>Clang</strong> - Alternative on Linux/macOS</li>
<li><strong>MSVC</strong> - Used on Windows</li>
<li><strong>MinGW</strong> - Alternative on Windows</li>
</ol>
<h3>Specifying Compiler</h3>
<pre><code class="language-bash">lync file.lync --cc gcc
lync file.lync --cc clang
lync file.lync --cc msvc
</code></pre>
<h3>Compiler Requirements</h3>
<ul>
<li>C23 support (or good C11/C17 compatibility)</li>
<li>GCC 13+ or Clang 16+ recommended</li>
</ul>
<h2>Working with Multiple Files</h2>
<p>Lync automatically handles includes:</p>
<pre><code class="language-bash"># This compiles main.lync and all included modules
lync main.lync
</code></pre>
<p>No need to specify each file—the compiler follows <code>include</code> statements.</p>
<h3>Example</h3>
<p><strong>Project structure:</strong></p>
<pre><code>project/
├── main.lync
└── utils/
    └── math.lync
</code></pre>
<p><strong>main.lync:</strong></p>
<pre><code class="language-c">include utils.math.*;

def main(): int {
    x: int = square(5);
    print(x);
    return 0;
}
</code></pre>
<p><strong>Compile:</strong></p>
<pre><code class="language-bash">lync main.lync
</code></pre>
<p>The compiler automatically includes <code>utils/math.lync</code>.</p>
<h2>Error Handling</h2>
<h3>Compilation Errors</h3>
<p>The compiler reports up to 20 errors before stopping:</p>
<pre><code class="language-bash">lync broken.lync
</code></pre>
<p>Output:</p>
<pre><code>error: use of undeclared variable 'x'
  --&gt; broken.lync:3:11
   |
 3 |     print(x);
   |           ^ not found in this scope

error: expected ';' after statement
  --&gt; broken.lync:5:17
   |
 5 |     return 0
   |              ^ help: add ';' here

Found 2 errors.
</code></pre>
<h3>Warnings</h3>
<p>Currently limited, but planned for future versions:</p>
<pre><code class="language-bash">lync code.lync -Wall
</code></pre>
<p>Will show warnings for:</p>
<ul>
<li>Unused variables</li>
<li>Unreachable code</li>
<li>Non-exhaustive patterns</li>
</ul>
<h2>Exit Codes</h2>
<p>The compiler returns different exit codes:</p>

Code | Meaning
-- | --
0 | Success
1 | Compilation error
2 | File not found
3 | Invalid arguments


<h3>Using in Scripts</h3>
<pre><code class="language-bash">if lync program.lync; then
    echo "Compilation successful"
    ./program
else
    echo "Compilation failed"
    exit 1
fi
</code></pre>
<h2>Environment Variables</h2>
<h3><code>LYNC_HOME</code></h3>
<p>Set custom Lync installation directory:</p>
<pre><code class="language-bash">export LYNC_HOME=/opt/lync
lync file.lync
</code></pre>
<p>Used to locate standard library.</p>
<h3><code>LYNC_CC</code></h3>
<p>Set default C compiler:</p>
<pre><code class="language-bash">export LYNC_CC=clang
lync file.lync
</code></pre>
<h3><code>LYNC_CFLAGS</code></h3>
<p>Additional C compiler flags:</p>
<pre><code class="language-bash">export LYNC_CFLAGS="-march=native -mtune=native"
lync file.lync
</code></pre>
<h2>Platform-Specific Notes</h2>
<h3>Windows</h3>
<p><strong>Using PowerShell:</strong></p>
<pre><code class="language-powershell">lync file.lync
.\file.exe
</code></pre>
<p><strong>Using Command Prompt:</strong></p>
<pre><code class="language-cmd">lync file.lync
file.exe
</code></pre>
<p><strong>Path issues:</strong>
Ensure Lync is in your PATH. If not:</p>
<pre><code class="language-cmd">C:\path\to\lync\lync.exe file.lync
</code></pre>
<h3>Linux</h3>
<p><strong>Permissions:</strong>
Executables are automatically marked executable on Linux:</p>
<pre><code class="language-bash">lync file.lync
./file  # No chmod needed
</code></pre>
<p><strong>Installing system-wide:</strong></p>
<pre><code class="language-bash">sudo cmake --install build
lync file.lync  # Available globally
</code></pre>
<h3>macOS</h3>
<p><strong>Apple Silicon (M1/M2):</strong>
Lync compiles native ARM64 binaries.</p>
<p><strong>Rosetta 2:</strong>
Can also build x86_64 binaries if needed:</p>
<pre><code class="language-bash">lync file.lync --arch x86_64
</code></pre>
<h2>Common Workflows</h2>
<h3>Development</h3>
<p>Quick iteration during development:</p>
<pre><code class="language-bash"># Compile and run in one command
lync run program.lync
</code></pre>
<h3>Release Build</h3>
<p>Optimized build for production:</p>
<pre><code class="language-bash">lync program.lync -O2 -o myapp
strip myapp  # Remove debug symbols (optional)
</code></pre>
<h3>Debugging</h3>
<p>Build with debug info:</p>
<pre><code class="language-bash">lync program.lync -g
gdb ./program

# Or with lldb
lldb ./program
</code></pre>
<h3>Profiling</h3>
<p>Build with profiling enabled:</p>
<pre><code class="language-bash">lync program.lync -pg
./program
gprof ./program gmon.out
</code></pre>
<h3>Static Analysis</h3>
<p>View generated C code:</p>
<pre><code class="language-bash">lync program.lync --emit-c
clang-tidy program.c
</code></pre>
<h2>Batch Compilation</h2>
<p>Compile multiple programs:</p>
<pre><code class="language-bash"># Bash
for file in *.lync; do
    lync "$file"
done

# PowerShell
Get-ChildItem *.lync | ForEach-Object { lync $_.Name }
</code></pre>
<h2>Integration with Build Systems</h2>
<h3>Makefile</h3>
<pre><code class="language-makefile">CC = lync
CFLAGS = -O2

all: program

program: program.lync
	$(CC) $(CFLAGS) -o $@ $&lt;

clean:
	rm -f program program.c

run: program
	./program
</code></pre>
<p>Usage:</p>
<pre><code class="language-bash">make
make run
make clean
</code></pre>
<h3>CMake</h3>
<pre><code class="language-cmake">cmake_minimum_required(VERSION 3.29)
project(MyProject)

add_custom_target(
    program
    COMMAND lync ${CMAKE_SOURCE_DIR}/program.lync -o program
    WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
)
</code></pre>
<h2>Troubleshooting</h2>
<h3>Compiler Not Found</h3>
<pre><code>Error: No C compiler found
</code></pre>
<p><strong>Solution:</strong> Install GCC, Clang, or MSVC.</p>
<h3>Library Not Found</h3>
<pre><code>Error: cannot find module 'std.io'
</code></pre>
<p><strong>Solution:</strong> Ensure Lync is properly installed and <code>LYNC_HOME</code> is set.</p>
<h3>Permission Denied (Linux/macOS)</h3>
<pre><code>bash: ./program: Permission denied
</code></pre>
<p><strong>Solution:</strong> The compiler should set permissions automatically, but if not:</p>
<pre><code class="language-bash">chmod +x program
</code></pre>
<h3>Generated C Compilation Fails</h3>
<pre><code>error: unknown type name 'int64_t'
</code></pre>
<p><strong>Solution:</strong> Update your C compiler. Lync requires C23 or good C17 support.</p>
<h2>Best Practices</h2>
<h3>Use <code>lync run</code> for Quick Tests</h3>
<pre><code class="language-bash"># During development
lync run test.lync
</code></pre>
<h3>Keep Generated C for Debugging</h3>
<pre><code class="language-bash"># When diagnosing issues
lync program.lync --keep-c
cat program.c  # Inspect generated code
</code></pre>
<h3>Use <code>-v</code> to Understand Errors</h3>
<pre><code class="language-bash"># See exactly where compilation fails
lync broken.lync -v
</code></pre>
<h3>Automate Release Builds</h3>
<pre><code class="language-bash"># Create a release script
#!/bin/bash
lync program.lync -O2 -o myapp
strip myapp
echo "Release build complete: myapp"
</code></pre>
<h2>Related Pages</h2>
<ul>
<li>[[Installation]] - Setting up the compiler</li>
<li>[[Module System]] - Multi-file compilation</li>
<li>[[Diagnostics]] - Understanding error messages</li>
<li>[[Architecture]] - How the compiler works</li>
<li>[[Quick Start]] - Basic usage examples</li>
</ul></body></html><!--EndFragment-->
</body>
</html>