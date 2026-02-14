<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Operators</h1>
<p>Lync provides standard arithmetic, comparison, logical, and assignment operators.</p>
<h2>Arithmetic Operators</h2>
<h3>Basic Arithmetic</h3>

Operator | Description | Example | Result
-- | -- | -- | --
+ | Addition | 5 + 3 | 8
- | Subtraction | 5 - 3 | 2
* | Multiplication | 5 * 3 | 15
/ | Division | 15 / 3 | 5
% | Modulo (remainder) | 15 % 4 | 3


<h3>AND Operator</h3>
<p>Both conditions must be true:</p>
<pre><code class="language-c">def main(): int {
    age: int = 25;
    has_license: bool = true;
    
    if (age &gt;= 18 &amp;&amp; has_license) {
        print("Can drive");  // This prints
    }
    
    return 0;
}
</code></pre>
<h3>OR Operator</h3>
<p>At least one condition must be true:</p>
<pre><code class="language-c">def main(): int {
    is_weekend: bool = true;
    is_holiday: bool = false;
    
    if (is_weekend || is_holiday) {
        print("Day off!");  // This prints
    }
    
    return 0;
}
</code></pre>
<h3>NOT Operator</h3>
<p>Negates a boolean value:</p>
<pre><code class="language-c">def main(): int {
    raining: bool = false;
    
    if (!raining) {
        print("Go outside");  // This prints
    }
    
    return 0;
}
</code></pre>
<h3>Short-Circuit Evaluation</h3>
<p>Logical operators use short-circuit evaluation:</p>
<pre><code class="language-c">def main(): int {
    x: int = 0;
    
    // Right side not evaluated if left is false
    if (x != 0 &amp;&amp; 10 / x &gt; 2) {
        print("Safe from division by zero");
    }
    
    return 0;
}
</code></pre>
<h2>Assignment Operators</h2>
<h3>Simple Assignment</h3>
<pre><code class="language-c">x: int = 10;
x = 20;  // Reassignment
</code></pre>
<h3>Combined Assignment</h3>
<p>Lync currently requires explicit operations:</p>
<pre><code class="language-c">// Current syntax
x: int = 10;
x = x + 5;   // Add 5
x = x - 3;   // Subtract 3
x = x * 2;   // Multiply by 2
x = x / 2;   // Divide by 2

// Compound assignment (not yet supported)
x += 5;   // Not available
x -= 3;   // Not available
x *= 2;   // Not available
x /= 2;   // Not available
</code></pre>
<h2>Operator Precedence</h2>
<p>From highest to lowest precedence:</p>
<ol>
<li><strong>Parentheses</strong> - <code>()</code></li>
<li><strong>Unary</strong> - <code>!</code>, <code>-</code> (negation)</li>
<li><strong>Multiplicative</strong> - <code>*</code>, <code>/</code>, <code>%</code></li>
<li><strong>Additive</strong> - <code>+</code>, <code>-</code></li>
<li><strong>Relational</strong> - <code>&lt;</code>, <code>&lt;=</code>, <code>&gt;</code>, <code>&gt;=</code></li>
<li><strong>Equality</strong> - <code>==</code>, <code>!=</code></li>
<li><strong>Logical AND</strong> - <code>&amp;&amp;</code></li>
<li><strong>Logical OR</strong> - <code>||</code></li>
<li><strong>Assignment</strong> - <code>=</code></li>
</ol>
<h3>Examples</h3>
<pre><code class="language-c">def main(): int {
    // Multiplication before addition
    x: int = 2 + 3 * 4;  // 14, not 20
    
    // Use parentheses to override
    y: int = (2 + 3) * 4;  // 20
    
    // Comparison before logical AND
    age: int = 25;
    if (age &gt;= 18 &amp;&amp; age &lt; 65) {
        print("Working age");
    }
    
    return 0;
}
</code></pre>
<h2>Unary Operators</h2>
<h3>Negation</h3>
<pre><code class="language-c">def main(): int {
    x: int = 10;
    y: int = -x;  // -10
    
    print(y);
    return 0;
}
</code></pre>
<h3>Boolean NOT</h3>
<pre><code class="language-c">def main(): int {
    active: bool = true;
    inactive: bool = !active;  // false
    
    if (!active) {
        print("Inactive");
    } else {
        print("Active");  // This prints
    }
    
    return 0;
}
</code></pre>
<h2>Type-Specific Operations</h2>
<h3>Integer Operations</h3>
<pre><code class="language-c">def main(): int {
    x: int = 17;
    y: int = 5;
    
    quotient: int = x / y;   // 3
    remainder: int = x % y;  // 2
    
    // Check if even
    if (x % 2 == 0) {
        print("Even");
    } else {
        print("Odd");  // This prints
    }
    
    return 0;
}
</code></pre>
<h3>Boolean Operations</h3>
<pre><code class="language-c">def main(): int {
    a: bool = true;
    b: bool = false;
    
    result1: bool = a &amp;&amp; b;  // false
    result2: bool = a || b;  // true
    result3: bool = !a;      // false
    
    return 0;
}
</code></pre>
<h3>Character Comparisons</h3>
<pre><code class="language-c">def main(): int {
    c1: char = 'A';
    c2: char = 'Z';
    
    if (c1 &lt; c2) {
        print("c1 comes before c2");  // This prints
    }
    
    return 0;
}
</code></pre>
<h2>Common Patterns</h2>
<h3>Range Check</h3>
<pre><code class="language-c">def in_range(x: int, min: int, max: int): bool {
    return x &gt;= min &amp;&amp; x &lt;= max;
}

def main(): int {
    value: int = 42;
    if (in_range(value, 0, 100)) {
        print("In range");
    }
    return 0;
}
</code></pre>
<h3>Clamp Value</h3>
<pre><code class="language-c">def clamp(value: int, min: int, max: int): int {
    if (value &lt; min) {
        return min;
    }
    if (value &gt; max) {
        return max;
    }
    return value;
}
</code></pre>
<h3>Absolute Value</h3>
<pre><code class="language-c">def abs(x: int): int {
    if (x &lt; 0) {
        return -x;
    }
    return x;
}
</code></pre>
<h3>Sign Function</h3>
<pre><code class="language-c">def sign(x: int): int {
    if (x &gt; 0) {
        return 1;
    } else if (x &lt; 0) {
        return -1;
    }
    return 0;
}
</code></pre>
<h3>Power of Two Check</h3>
<pre><code class="language-c">def is_power_of_two(x: int): bool {
    return x &gt; 0 &amp;&amp; (x % 2 == 0);
}
</code></pre>
<h3>Average</h3>
<pre><code class="language-c">def average(a: int, b: int): int {
    return (a + b) / 2;
}
</code></pre>
<h2>Limitations</h2>
<h3>No Increment/Decrement</h3>
<pre><code class="language-c">// Not supported
x++;
++x;
x--;
--x;

// Use explicit assignment
x = x + 1;
x = x - 1;
</code></pre>
<h3>No Compound Assignment</h3>
<pre><code class="language-c">// Not supported
x += 5;
x -= 3;
x *= 2;
x /= 2;

// Use explicit operations
x = x + 5;
x = x - 3;
x = x * 2;
x = x / 2;
</code></pre>
<h3>No Bitwise Operators</h3>
<pre><code class="language-c">// Not supported (yet)
x &amp; y   // AND
x | y   // OR
x ^ y   // XOR
x &lt;&lt; 2  // Left shift
x &gt;&gt; 2  // Right shift
</code></pre>
<h3>No Ternary Operator</h3>
<pre><code class="language-c">// Not supported
result = condition ? value1 : value2;

// Use if-else
if (condition) {
    result = value1;
} else {
    result = value2;
}
</code></pre>
<h2>Best Practices</h2>
<h3>Use Parentheses for Clarity</h3>
<pre><code class="language-c">// Good: clear intent
result: int = (a + b) * (c + d);

// Less clear: relies on precedence
result: int = a + b * c + d;
</code></pre>
<h3>Extract Complex Expressions</h3>
<pre><code class="language-c">// Avoid: complex inline expression
if ((x &gt; 5 &amp;&amp; y &lt; 10) || (z == 0 &amp;&amp; w != 5)) {
    // code
}

// Better: extract to variable
condition1: bool = x &gt; 5 &amp;&amp; y &lt; 10;
condition2: bool = z == 0 &amp;&amp; w != 5;
if (condition1 || condition2) {
    // code
}
</code></pre>
<h3>Avoid Magic Numbers</h3>
<pre><code class="language-c">// Avoid
if (status == 1) {
    // code
}

// Better: use const
const STATUS_ACTIVE: int = 1;
if (status == STATUS_ACTIVE) {
    // code
}
</code></pre>
<h3>Check for Division by Zero</h3>
<pre><code class="language-c">def safe_divide(a: int, b: int): own? int {
    if (b == 0) {
        return null;
    }
    return alloc (a / b);
}
</code></pre>
<h2>Related Pages</h2>
<ul>
<li>[[Types and Variables]] - Type system and operations</li>
<li>[[Control Flow]] - Using operators in conditionals</li>
<li>[[Functions]] - Operations in function bodies</li>
<li>[[Arrays]] - Array indexing with operators</li>
</ul></body></html><!--EndFragment-->
</body>
</html>