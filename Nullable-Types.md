<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Nullable Types</h1>
<p>Nullable types in Lync provide compile-time null safety by making null values explicit in the type system. This prevents null pointer dereferences and forces you to handle the absence of a value.</p>
<h2>What Are Nullable Types?</h2>
<p>A nullable type is a pointer type that may or may not contain a value. In Lync, you make a pointer type nullable by adding <code>?</code>:</p>
<pre><code class="language-c">value: own? int     // May be null
reference: ref? int // May be null
</code></pre>
<p><strong>Non-nullable (default):</strong></p>
<pre><code class="language-c">ptr: own int  // Must have a value, cannot be null
</code></pre>
<h2>How They Work</h2>
<h3>In C Translation</h3>
<p>Nullable types compile to standard C pointers, but Lync's compiler enforces null safety at compile time:</p>
<p><strong>Lync:</strong></p>
<pre><code class="language-c">ptr: own? int = alloc 42;
</code></pre>
<p><strong>Generated C:</strong></p>
<pre><code class="language-c">int* ptr = malloc(sizeof(int));
*ptr = 42;
</code></pre>
<p>The pointer itself can be NULL in C, but Lync prevents you from using it without checking first.</p>
<h3>Compile-Time Safety</h3>
<p>The compiler tracks whether a nullable value has been checked:</p>
<pre><code class="language-c">value: own? int = read_int();

// Error: cannot use value directly
print(value);  // Compiler error: value is nullable

// Must unwrap first
match value {
    some(n): {
        print(n);  // OK: n is guaranteed non-null here
    }
    null: {
        print("No value");
    }
};
</code></pre>
<h2>Creating Nullable Values</h2>
<h3>Returning Null</h3>
<pre><code class="language-c">def try_divide(a: int, b: int): own? int {
    if (b == 0) {
        return null;  // Explicit null return
    }
    return alloc (a / b);
}
</code></pre>
<h3>Allocating Values</h3>
<pre><code class="language-c">value: own? int = alloc 42;  // Has a value
empty: own? int = null;      // Explicitly null
</code></pre>
<h2>Pattern Matching (Required)</h2>
<p>Nullable values <strong>must</strong> be unwrapped with pattern matching before use:</p>
<pre><code class="language-c">result: own? int = try_parse(input);

match result {
    some(n): {
        // n is unwrapped: type is 'int', not 'own? int'
        print("Value:", n);
        x: int = n * 2;  // Can use normally
    }
    null: {
        print("No value");
    }
};

free result;  // Must free even if null
</code></pre>
<h3>Binding Names</h3>
<p>The <code>some(name)</code> pattern unwraps the value and binds it to a name:</p>
<pre><code class="language-c">match value {
    some(unwrapped): {
        // 'unwrapped' is the inner value
        process(unwrapped);
    }
    null: {
        // value was null
    }
};
</code></pre>
<h2>Standard Library Usage</h2>
<p>All standard library I/O functions return nullable types because input can fail:</p>
<pre><code class="language-c">include std.io.*;

def main(): int {
    print("Enter a number:");
    input: own? int = read_int();
    
    match input {
        some(num): {
            print("You entered:", num);
        }
        null: {
            print("Invalid input");
        }
    };
    
    free input;
    return 0;
}
</code></pre>
<h3>Why Nullable Returns?</h3>
<p>Input operations can fail for many reasons:</p>
<ul>
<li>Invalid format (user types "abc" instead of a number)</li>
<li>End of file</li>
<li>I/O error</li>
</ul>
<p>By returning <code>own? type</code>, these functions force you to handle failure explicitly.</p>
<h2>Common Use Cases</h2>
<h3>Safe Division</h3>
<pre><code class="language-c">def safe_divide(a: int, b: int): own? int {
    if (b == 0) {
        return null;  // Cannot divide by zero
    }
    return alloc (a / b);
}

def main(): int {
    result: own? int = safe_divide(10, 0);
    
    match result {
        some(n): {
            print("Result:", n);
        }
        null: {
            print("Division by zero");
        }
    };
    
    free result;
    return 0;
}
</code></pre>
<h3>Optional Configuration</h3>
<pre><code class="language-c">def load_config(): own? Config {
    file: own? string = read_file("config.txt");
    
    match file {
        some(content): {
            config: own Config = parse_config(content);
            free file;
            return config;
        }
        null: {
            return null;  // Config file not found
        }
    };
}

def main(): int {
    config: own? Config = load_config();
    
    match config {
        some(c): {
            use_config(c);
            free c;
        }
        null: {
            use_defaults();
        }
    };
    
    return 0;
}
</code></pre>
<h3>Array Search</h3>
<pre><code class="language-c">def find_first_positive(arr: [5] int): own? int {
    for (i: 0 to 4) {
        if (arr[i] &gt; 0) {
            return alloc arr[i];  // Found
        }
    }
    return null;  // Not found
}

def main(): int {
    numbers: [5] int = {-5, -2, 0, 3, 7};
    result: own? int = find_first_positive(numbers);
    
    match result {
        some(n): {
            print("First positive:", n);
        }
        null: {
            print("No positive numbers");
        }
    };
    
    free result;
    return 0;
}
</code></pre>
<h3>Chained Operations</h3>
<pre><code class="language-c">def process_input(): own? int {
    print("Enter a number:");
    input: own? int = read_int();
    
    match input {
        some(n): {
            if (n &lt; 0) {
                free input;
                return null;  // Reject negative
            }
            
            result: own? int = calculate(n);
            free input;
            return result;
        }
        null: {
            free input;
            return null;
        }
    };
}
</code></pre>
<h2>Nullable References</h2>
<p>References can also be nullable:</p>
<pre><code class="language-c">def find_value(arr: [5] int, target: int): ref? int {
    for (i: 0 to 4) {
        if (arr[i] == target) {
            return arr[i];  // Returns reference
        }
    }
    return null;  // Not found
}

def main(): int {
    numbers: [5] int = {10, 20, 30, 40, 50};
    result: ref? int = find_value(numbers, 30);
    
    match result {
        some(r): {
            print("Found:", r);
        }
        null: {
            print("Not found");
        }
    };
    
    return 0;
}
</code></pre>
<p><strong>Note:</strong> Nullable references don't need to be freed (they don't own memory).</p>
<h2>Memory Management</h2>
<h3>Always Free Nullable Owned Pointers</h3>
<p>Even if a nullable owned pointer is null, you must free it:</p>
<pre><code class="language-c">value: own? int = null;

match value {
    some(n): {
        print(n);
    }
    null: {
        // Still need to free
    }
};

free value;  // Required even if null
</code></pre>
<h3>Freeing After Match</h3>
<pre><code class="language-c">input: own? int = read_int();

match input {
    some(n): {
        process(n);
    }
    null: {
        print("No input");
    }
};

free input;  // Free after match, regardless of which branch was taken
</code></pre>
<h2>Flow-Sensitive Analysis</h2>
<p>The compiler tracks which branches have checked for null:</p>
<pre><code class="language-c">value: own? int = get_value();

match value {
    some(n): {
        // Compiler knows: value is not null
        // n is type 'int' (unwrapped)
        x: int = n + 10;  // OK
        y: int = n * 2;   // OK
    }
    null: {
        // Compiler knows: value is null
        print("No value");
    }
};
</code></pre>
<h2>Error Handling Pattern</h2>
<p>Use nullable types for operations that can fail:</p>
<pre><code class="language-c">def try_operation(): own? Result {
    step1: own? Data = try_load();
    
    match step1 {
        some(data): {
            step2: own? Result = try_process(data);
            free data;
            
            match step2 {
                some(result): {
                    return result;  // Success
                }
                null: {
                    return null;  // Processing failed
                }
            };
        }
        null: {
            return null;  // Loading failed
        }
    };
}
</code></pre>
<h2>Best Practices</h2>
<h3>Use Descriptive Binding Names</h3>
<pre><code class="language-c">// Good: clear what's being unwrapped
match user_input {
    some(number): {
        process(number);
    }
    null: {
        handle_error();
    }
};

// Avoid: unclear binding name
match user_input {
    some(x): {
        process(x);
    }
    null: {
        handle_error();
    }
};
</code></pre>
<h3>Handle Null Early</h3>
<pre><code class="language-c">// Good: early return
def process_data(): int {
    data: own? Data = load_data();
    
    match data {
        some(d): {
            result: int = process(d);
            free data;
            return result;
        }
        null: {
            free data;
            return -1;  // Error value
        }
    };
}
</code></pre>
<h3>Avoid Deep Nesting</h3>
<pre><code class="language-c">// Avoid: deeply nested matches
match a {
    some(x): {
        match b {
            some(y): {
                match c {
                    some(z): {
                        // too deep
                    }
                    null: { }
                };
            }
            null: { }
        };
    }
    null: { }
};

// Better: extract to functions
def process_a_b_c(): own? Result {
    a_data: own? Data = load_a();
    match a_data {
        some(a): {
            result: own? Result = process_with_a(a);
            free a_data;
            return result;
        }
        null: {
            free a_data;
            return null;
        }
    };
}
</code></pre>
<h3>Prefer Nullable Returns Over Error Codes</h3>
<pre><code class="language-c">// Good: nullable return
def find_user(id: int): own? User {
    // ...
    if (not_found) {
        return null;
    }
    return user;
}

// Less ideal: error codes
def find_user(id: int, out: ref? User): int {
    // Returns 0 for success, -1 for error
    // Mixes error handling with return value
}
</code></pre>
<h2>Type System Details</h2>
<h3>Nullable vs Non-Nullable</h3>

Type | Can be null? | Must check? | Example
-- | -- | -- | --
own int | No | No | ptr: own int = alloc 42;
own? int | Yes | Yes (with match) | ptr: own? int = null;
ref int | No | No | r: ref int = x;
ref? int | Yes | Yes (with match) | r: ref? int = null;


<h3>Type Compatibility</h3>
<p>Nullable and non-nullable types are <strong>not compatible</strong>:</p>
<pre><code class="language-c">def take_non_null(ptr: own int): void {
    print(ptr);
    free ptr;
}

def main(): int {
    nullable: own? int = alloc 42;
    
    // Error: cannot pass own? to function expecting own
    take_non_null(nullable);
    
    // Must unwrap first
    match nullable {
        some(n): {
            ptr: own int = alloc n;
            take_non_null(ptr);
        }
        null: { }
    };
    
    free nullable;
    return 0;
}
</code></pre>
<h2>Limitations</h2>
<h3>No Null Coalescing Operator</h3>
<p>Currently no <code>??</code> operator for defaults:</p>
<pre><code class="language-c">// Not supported (yet)
value: int = nullable ?? 0;

// Use pattern matching
result: int = 0;
match nullable {
    some(n): {
        result = n;
    }
    null: {
        result = 0;
    }
};
</code></pre>
<h3>No Optional Chaining</h3>
<pre><code class="language-c">// Not supported (yet)
result: int = obj?.field?.value ?? 0;

// Use nested matching
match obj {
    some(o): {
        match o.field {
            some(f): {
                result = f.value;
            }
            null: { }
        };
    }
    null: { }
};
</code></pre>
<h2>Related Pages</h2>
<ul>
<li>[[Pattern Matching]] - Required for unwrapping nullable types</li>
<li>[[Ownership System]] - Memory management with nullable owned pointers</li>
<li>[[Module System]] - Standard library functions that return nullables</li>
<li>[[Functions]] - Returning nullable types from functions</li>
<li>[[Types and Variables]] - Type system overview</li>
</ul></body></html><!--EndFragment-->
</body>
</html>