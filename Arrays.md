<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arrays</h1>
<p>Lync provides powerful array support with both stack and heap allocation. The ownership system extends to arrays, ensuring memory safety at compile time.</p>
<h2>Array Declaration Syntax</h2>
<p>Lync uses <strong>prefix syntax</strong> for array size: <code>[size] type</code></p>
<p>This combines with ownership qualifiers to create distinct array types:</p>

Syntax | Description | C Equivalent
-- | -- | --
[5] int | 5 ints on stack | int arr[5]
own [5] int | Pointer to 5 ints (heap) | int* arr
[5] own int | 5 pointers on stack | int* arr[5]
own [5] own int | Pointer to 5 pointers (heap) | int** arr


<h2>Stack Arrays</h2>
<h3>Fixed-Size Arrays</h3>
<p>Arrays with <strong>constant size</strong> can be initialized with array literals:</p>
<pre><code class="language-c">def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    
    print("First:", arr[0]);   // 1
    print("Last:", arr[4]);    // 5
    
    return 0;
}
</code></pre>
<h3>Element Access</h3>
<pre><code class="language-c">def main(): int {
    arr: [3] int = {10, 20, 30};
    
    // Read
    x: int = arr[1];  // 20
    
    // Write
    arr[1] = 25;
    print(arr[1]);  // 25
    
    return 0;
}
</code></pre>
<h3>Variable-Length Arrays (VLA)</h3>
<p>Arrays with <strong>variable size</strong> must be declared uninitialized:</p>
<pre><code class="language-c">def main(): int {
    size: int = 5;
    arr: [size] int;  // Uninitialized VLA
    
    // Must initialize elements manually
    for (i: 0 to size - 1) {
        arr[i] = i * 2;
    }
    
    print(arr[0], arr[1], arr[2]);  // 0, 2, 4
    
    return 0;
}
</code></pre>
<p><strong>Why?</strong> This is a C language limitation—VLAs cannot be initialized with literals.</p>
<h3>Built-in <code>length()</code> Function</h3>
<p>Get the compile-time size of stack arrays:</p>
<pre><code class="language-c">def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    len: int = length(arr);  // 5
    
    for (i: 0 to len - 1) {
        print(arr[i]);
    }
    
    return 0;
}
</code></pre>
<h2>Heap Arrays</h2>
<h3>Basic Heap Arrays</h3>
<p>Use <code>own [size] type</code> for heap-allocated arrays:</p>
<pre><code class="language-c">def main(): int {
    arr: own [10] int = alloc 0;
    
    for (i: 0 to 9) {
        arr[i] = i * 10;
    }
    
    print(arr[5]);  // 50
    
    free arr;  // Must free
    return 0;
}
</code></pre>
<h3>Dynamic Size</h3>
<p>Heap arrays can have runtime-determined sizes:</p>
<pre><code class="language-c">def main(): int {
    size: int = 10;
    arr: own [size] int = alloc 0;
    
    for (i: 0 to size - 1) {
        arr[i] = i;
    }
    
    free arr;
    return 0;
}
</code></pre>
<h2>Arrays of Pointers</h2>
<h3>Stack Arrays of Owned Pointers</h3>
<p>Each element is an owned pointer:</p>
<pre><code class="language-c">def main(): int {
    ptrs: [3] own int;
    
    ptrs[0] = alloc 10;
    ptrs[1] = alloc 20;
    ptrs[2] = alloc 30;
    
    print(ptrs[0], ptrs[1], ptrs[2]);
    
    // Must free each element
    free ptrs[0];
    free ptrs[1];
    free ptrs[2];
    
    return 0;
}
</code></pre>
<h3>Heap Arrays of Owned Pointers</h3>
<p><strong>Cascading free</strong> - automatically frees all elements:</p>
<pre><code class="language-c">def main(): int {
    ptrs: own [5] own int;
    
    for (i: 0 to 4) {
        ptrs[i] = alloc (i * 10);
    }
    
    print(ptrs[3]);  // 30
    
    free ptrs;  // Automatically frees all elements, then array
    return 0;
}
</code></pre>
<p>The compiler generates:</p>
<pre><code class="language-c">for (int i = 0; i &lt; 5; i++) {
    free(ptrs[i]);
}
free(ptrs);
</code></pre>
<h2>Compile-Time Bounds Checking</h2>
<p>The compiler validates constant indices on constant-sized arrays.</p>
<h3>Valid Access</h3>
<pre><code class="language-c">def main(): int {
    arr: [3] int = {1, 2, 3};
    
    x: int = arr[0];  // OK
    y: int = arr[2];  // OK (last valid index)
    
    return 0;
}
</code></pre>
<h3>Out-of-Bounds Error</h3>
<pre><code class="language-c">def main(): int {
    arr: [3] int = {1, 2, 3};
    
    x: int = arr[3];  // Error: index 3 out of bounds (valid: 0 to 2)
    
    return 0;
}
</code></pre>
<p>Compiler output:</p>
<pre><code>error: array index 3 out of bounds for array of size 3
  --&gt; example.lync:4:16
   |
 4 |     x: int = arr[3];
   |                  ^ valid indices are 0 to 2
</code></pre>
<h3>Negative Index Error</h3>
<pre><code class="language-c">def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    
    x: int = arr[-1];  // Error: index -1 is negative
    
    return 0;
}
</code></pre>
<h3>Runtime Indices</h3>
<p>Variable indices cannot be checked at compile time:</p>
<pre><code class="language-c">def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    i: int = 10;
    
    x: int = arr[i];  // No compile-time check (would need runtime bounds checking)
    
    return 0;
}
</code></pre>
<h2>Array Assignment Rules</h2>
<h3>Direct Assignment Blocked</h3>
<p>Prevents accidental full array copies:</p>
<pre><code class="language-c">def main(): int {
    arr1: [5] int = {1, 2, 3, 4, 5};
    arr2: [5] int = arr1;  // Error: direct array assignment not allowed
    
    return 0;
}
</code></pre>
<h3>Element-Wise Assignment Allowed</h3>
<pre><code class="language-c">def main(): int {
    src: [5] int = {1, 2, 3, 4, 5};
    dst: [5] int;
    
    for (i: 0 to 4) {
        dst[i] = src[i];  // OK
    }
    
    return 0;
}
</code></pre>
<h2>Multi-Dimensional Arrays</h2>
<p>Lync supports nested arrays:</p>
<pre><code class="language-c">def main(): int {
    // 2D array: 3 rows, 4 columns
    matrix: [3] [4] int;
    
    for (i: 0 to 2) {
        for (j: 0 to 3) {
            matrix[i][j] = i * 4 + j;
        }
    }
    
    print(matrix[1][2]);  // Element at row 1, col 2
    
    return 0;
}
</code></pre>
<h3>Heap 2D Arrays</h3>
<pre><code class="language-c">def main(): int {
    rows: int = 3;
    cols: int = 4;
    
    matrix: own [rows] own [cols] int;
    
    for (i: 0 to rows - 1) {
        matrix[i] = alloc 0;
        for (j: 0 to cols - 1) {
            matrix[i][j] = i + j;
        }
    }
    
    free matrix;  // Cascading free handles all allocations
    return 0;
}
</code></pre>
<h2>Passing Arrays to Functions</h2>
<h3>Stack Arrays</h3>
<pre><code class="language-c">def sum_array(arr: [5] int): int {
    total: int = 0;
    for (i: 0 to 4) {
        total = total + arr[i];
    }
    return total;
}

def main(): int {
    numbers: [5] int = {1, 2, 3, 4, 5};
    result: int = sum_array(numbers);
    print("Sum:", result);  // 15
    return 0;
}
</code></pre>
<h3>Heap Arrays</h3>
<pre><code class="language-c">def fill_array(arr: ref [10] int): void {
    for (i: 0 to 9) {
        arr[i] = i * i;
    }
}

def main(): int {
    arr: own [10] int = alloc 0;
    fill_array(arr);  // Pass by reference
    print(arr[5]);    // 25
    free arr;
    return 0;
}
</code></pre>
<h3>Ownership Transfer</h3>
<pre><code class="language-c">def take_array(arr: own [5] int): void {
    print(arr[0]);
    free arr;  // Function takes ownership and frees
}

def main(): int {
    arr: own [5] int = alloc 0;
    take_array(arr);  // Ownership transferred
    // arr is now invalid (moved)
    return 0;
}
</code></pre>
<h2>Common Patterns</h2>
<h3>Array Initialization</h3>
<pre><code class="language-c">def fill_sequential(arr: ref [10] int): void {
    for (i: 0 to 9) {
        arr[i] = i;
    }
}

def main(): int {
    arr: [10] int;
    fill_sequential(arr);
    return 0;
}
</code></pre>
<h3>Array Search</h3>
<pre><code class="language-c">def find(arr: [5] int, target: int): int {
    for (i: 0 to 4) {
        if (arr[i] == target) {
            return i;
        }
    }
    return -1;  // Not found
}

def main(): int {
    numbers: [5] int = {10, 20, 30, 40, 50};
    index: int = find(numbers, 30);
    print("Found at index:", index);  // 2
    return 0;
}
</code></pre>
<h3>Array Reversal</h3>
<pre><code class="language-c">def reverse(arr: ref [5] int): void {
    for (i: 0 to 2) {  // Only go to middle
        temp: int = arr[i];
        arr[i] = arr[4 - i];
        arr[4 - i] = temp;
    }
}

def main(): int {
    arr: [5] int = {1, 2, 3, 4, 5};
    reverse(arr);
    print(arr[0], arr[4]);  // 5, 1
    return 0;
}
</code></pre>
<h3>Dynamic Buffer</h3>
<pre><code class="language-c">def create_buffer(size: int): own [size] int {
    buffer: own [size] int = alloc 0;
    
    for (i: 0 to size - 1) {
        buffer[i] = 0;
    }
    
    return buffer;  // Transfer ownership
}

def main(): int {
    buf: own [100] int = create_buffer(100);
    // Use buffer...
    free buf;
    return 0;
}
</code></pre>
<h2>Performance Considerations</h2>
<h3>Stack vs Heap</h3>
<p><strong>Stack arrays:</strong></p>
<ul>
<li>Faster allocation (no malloc)</li>
<li>Automatic cleanup (no free needed)</li>
<li>Size limited by stack size</li>
<li>Best for small, fixed-size arrays</li>
</ul>
<p><strong>Heap arrays:</strong></p>
<ul>
<li>Slower allocation (malloc overhead)</li>
<li>Manual cleanup required</li>
<li>Can be very large</li>
<li>Best for large or dynamic-size arrays</li>
</ul>
<h3>Array Bounds</h3>
<p>Lync provides compile-time bounds checking for constant indices, which has <strong>zero runtime cost</strong>.</p>
<p>Variable indices cannot be checked at compile time and require runtime validation if needed:</p>
<pre><code class="language-c">def safe_access(arr: [10] int, index: int): int {
    if (index &gt;= 0 &amp;&amp; index &lt; 10) {
        return arr[index];
    }
    return -1;  // Error value
}
</code></pre>
<h2>Limitations</h2>
<ol>
<li><strong>VLA initialization</strong> - Variable-sized stack arrays cannot use array literals (C limitation)</li>
<li><strong>Direct assignment</strong> - Full array copy blocked (use element-wise loops)</li>
<li><strong>Type flexibility</strong> - Array size is part of the type (can't pass different sizes to same function)</li>
</ol>
<h2>Best Practices</h2>
<h3>Use Appropriate Storage</h3>
<pre><code class="language-c">// Good: Small, fixed array on stack
def process(): void {
    buffer: [16] int = {0};
}

// Good: Large or dynamic array on heap
def process(size: int): void {
    buffer: own [size] int = alloc 0;
    // ...
    free buffer;
}
</code></pre>
<h3>Validate Runtime Indices</h3>
<pre><code class="language-c">def safe_get(arr: [10] int, index: int): int {
    if (index &lt; 0 || index &gt;= 10) {
        print("Error: index out of bounds");
        return 0;
    }
    return arr[index];
}
</code></pre>
<h3>Use <code>length()</code> for Loops</h3>
<pre><code class="language-c">def sum(arr: [5] int): int {
    total: int = 0;
    len: int = length(arr);
    
    for (i: 0 to len - 1) {
        total = total + arr[i];
    }
    
    return total;
}
</code></pre>
<h2>Related Pages</h2>
<ul>
<li>[[Types and Variables]] - Array type syntax</li>
<li>[[Ownership System]] - Memory management for arrays</li>
<li>[[Functions]] - Passing arrays as parameters</li>
<li>[[Control Flow]] - Looping over arrays</li>
<li>[[Memory Management]] - Heap allocation patterns</li>
</ul></body></html><!--EndFragment-->
</body>
</html>