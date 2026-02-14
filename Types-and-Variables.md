<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Types and Variables</h1>
<p>Lync is a statically typed language with explicit type annotations. This page covers all available types and how to declare variables.</p>
<h2>Primitive Types</h2>

Type | Description | C Equivalent | Example
-- | -- | -- | --
int | Signed integer | int | 42, -17
float | 32-bit floating point | float | 3.14f
double | 64-bit floating point | double | 3.14159
bool | Boolean | bool | true, false
char | Single character | char | 'A', '\n'
string | String literal (read-only) | const char* | "hello"
void | No return value | void | (functions only)


<h3>Integer Type</h3>
<pre><code class="language-c">x: int = 42;
negative: int = -17;
zero: int = 0;
</code></pre>
<p>Lync's <code>int</code> type maps directly to C's <code>int</code> (typically 32-bit).</p>
<h3>Floating Point Types</h3>
<pre><code class="language-c">// Single precision (32-bit)
pi_float: float = 3.14;

// Double precision (64-bit)
pi_double: double = 3.14159265359;
</code></pre>
<h3>Boolean Type</h3>
<pre><code class="language-c">alive: bool = true;
dead: bool = false;

// In conditions
if (alive) {
    print("Still alive!");
}
</code></pre>
<h3>Character Type</h3>
<pre><code class="language-c">letter: char = 'A';
newline: char = '\n';
tab: char = '\t';
quote: char = '\'';
</code></pre>
<p><strong>Escape sequences:</strong></p>
<ul>
<li><code>\n</code> - Newline</li>
<li><code>\t</code> - Tab</li>
<li><code>\\</code> - Backslash</li>
<li><code>\'</code> - Single quote</li>
<li><code>\0</code> - Null character</li>
</ul>
<h3>String Type</h3>
<p>String literals are immutable by default:</p>
<pre><code class="language-c">message: string = "Hello, world!";
print(message);
</code></pre>
<p>For mutable strings, use <code>own string</code>:</p>
<pre><code class="language-c">text: own string = alloc "hello";
text[0] = 'H';  // Now "Hello"
free text;
</code></pre>
<h2>Variable Declaration</h2>
<p>All variables require explicit type annotations.</p>
<h3>Basic Syntax</h3>
<pre><code class="language-c">name: type = value;
</code></pre>
<p>Examples:</p>
<pre><code class="language-c">count: int = 0;
temperature: double = 98.6;
active: bool = true;
grade: char = 'A';
</code></pre>
<h3>Uninitialized Variables</h3>
<p>Non-array variables <strong>must</strong> be initialized:</p>
<pre><code class="language-c">x: int;  // Error: variable must be initialized
</code></pre>
<p>Exception: Arrays can be declared without initialization (see [[Arrays]]).</p>
<h3>Type Inference</h3>
<p>Lync does <strong>not</strong> have type inference. Types must be explicitly specified:</p>
<pre><code class="language-c">x := 42;  // Error: not supported in Lync
x: int = 42;  // Correct
</code></pre>
<h2>Mutability</h2>
<p>Variables are <strong>mutable</strong> by default.</p>
<h3>Mutable Variables</h3>
<pre><code class="language-c">counter: int = 0;
counter = counter + 1;  // OK
counter = 10;           // OK
</code></pre>
<h3>Immutable Variables</h3>
<p>Use <code>const</code> to make variables immutable:</p>
<pre><code class="language-c">const max_size: int = 100;
max_size = 200;  // Error: cannot assign to 'max_size', variable is immutable
</code></pre>
<p><strong>Use <code>const</code> for:</strong></p>
<ul>
<li>Constants that never change</li>
<li>Configuration values</li>
<li>Magic numbers with semantic meaning</li>
</ul>
<pre><code class="language-c">const PI: double = 3.14159265359;
const MAX_PLAYERS: int = 4;
const DEFAULT_NAME: string = "Player";
</code></pre>
<h2>Pointer Types</h2>
<p>Lync has two pointer types with ownership semantics.</p>
<h3>Owned Pointers (<code>own</code>)</h3>
<p>Owned pointers have exclusive ownership of their data.</p>
<pre><code class="language-c">ptr: own int = alloc 42;
free ptr;
</code></pre>
<p><strong>Rules:</strong></p>
<ul>
<li>Must be freed with <code>free</code></li>
<li>Cannot be copied (only moved)</li>
<li>Compiler tracks ownership state</li>
</ul>
<h3>Reference Pointers (<code>ref</code>)</h3>
<p>References are non-owning pointers for temporary access.</p>
<pre><code class="language-c">def use_value(r: ref int): void {
    print("Value:", r);
}

def main(): int {
    ptr: own int = alloc 100;
    use_value(ptr);  // Borrows, doesn't transfer ownership
    free ptr;        // Still owned by main
    return 0;
}
</code></pre>
<p><strong>Rules:</strong></p>
<ul>
<li>Cannot outlive the owned pointer</li>
<li>Cannot be freed</li>
<li>Compiler prevents dangling references</li>
</ul>
<p>See [[Ownership System]] for details.</p>
<h2>Nullable Types</h2>
<p>Add <code>?</code> to pointer types to make them nullable:</p>
<pre><code class="language-c">maybe_value: own? int = alloc 42;
maybe_ref: ref? int = null;
</code></pre>
<p><strong>Nullable types:</strong></p>
<ul>
<li>Can hold <code>null</code></li>
<li>Must be unwrapped with <code>match</code> before use</li>
<li>See [[Nullable Types]] for details</li>
</ul>
<h2>Type Compatibility</h2>
<p>Lync enforces strict type checking.</p>
<h3>Implicit Conversions</h3>
<p><strong>Not allowed:</strong></p>
<pre><code class="language-c">x: int = 42;
y: double = x;  // Error: type mismatch
</code></pre>
<h3>Explicit Conversions</h3>
<p>Lync doesn't have built-in casting yet. Manual conversion required:</p>
<pre><code class="language-c">// Integer to double (manual)
i: int = 42;
d: double = 42.0;  // Must specify literal
</code></pre>
<h2>Arrays</h2>
<p>Arrays are first-class types in Lync. See [[Arrays]] for full documentation.</p>
<h3>Quick Reference</h3>
<pre><code class="language-c">// Stack array
arr: [5] int = {1, 2, 3, 4, 5};

// Heap array
heap_arr: own [10] int = alloc 0;

// Array of pointers
ptrs: [3] own int;
</code></pre>
<h2>Variable Scope</h2>
<p>Variables are scoped to their declaration block.</p>
<pre><code class="language-c">def main(): int {
    x: int = 10;  // Scoped to main
    
    if (true) {
        y: int = 20;  // Scoped to if block
        print(x, y);  // Both accessible
    }
    
    print(x);    // OK
    print(y);    // Error: y not in scope
    
    return 0;
}
</code></pre>
<h2>Shadowing</h2>
<p>Variables can shadow outer scope variables:</p>
<pre><code class="language-c">def main(): int {
    x: int = 10;
    print(x);  // 10
    
    if (true) {
        x: int = 20;  // Shadows outer x
        print(x);     // 20
    }
    
    print(x);  // 10 (outer x)
    return 0;
}
</code></pre>
<h2>Best Practices</h2>
<h3>Naming Conventions</h3>
<pre><code class="language-c">// Use snake_case for variables
player_count: int = 0;
max_health: int = 100;

// Use SCREAMING_SNAKE_CASE for constants
const MAX_SIZE: int = 1024;
const PI: double = 3.14159;
</code></pre>
<h3>Initialize Near Use</h3>
<pre><code class="language-c">// Good: initialize close to where used
def calculate(): int {
    x: int = expensive_operation();
    return x * 2;
}

// Avoid: initializing far from use
def calculate(): int {
    x: int = 0;
    // ... many lines ...
    x = expensive_operation();
    return x * 2;
}
</code></pre>
<h3>Use <code>const</code> When Possible</h3>
<pre><code class="language-c">// Prefer const for values that don't change
const grid_size: int = 8;
const player_speed: double = 5.0;

// Only mutable when necessary
current_score: int = 0;
is_paused: bool = false;
</code></pre>
<h2>Related Pages</h2>
<ul>
<li>[[Functions]] - Function parameters and return types</li>
<li>[[Ownership System]] - <code>own</code> and <code>ref</code> types</li>
<li>[[Nullable Types]] - Handling optional values</li>
<li>[[Arrays]] - Array types and operations</li>
<li>[[Operators]] - Operations on types</li>
</ul></body></html><!--EndFragment-->
</body>
</html>