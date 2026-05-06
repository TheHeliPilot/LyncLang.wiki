# Memory management

Lync gives you explicit, manual memory control with compile-time
ownership tracking. This page covers the practical primitives:
`alloc`, `free`, `addr_of`, `sizeof`, pointer arithmetic, and how
the standard library's container code uses them.

## The model

- **Stack values** are scoped to their containing block. They live
  until the block exits; no cleanup needed.
- **Heap values** are obtained via `alloc` (Lync) or `malloc` /
  `realloc` (libc, declared in an `extern` block). They live until
  freed.
- **Ownership** is tracked by the compiler. An `own T` is the unique
  owner of an allocation; a `ref T` is a borrow. The compiler refuses
  to compile code that double-frees, frees a borrow, or uses a value
  after move/free.

## `alloc` (Lync built-in)

Allocates a single value or array on the heap. The result is `own T`.

```lync
p: own int = alloc 42;              // single int on the heap
arr: own [16] int = alloc 0;         // 16-element array, zero-init
```

`alloc` is for typed allocations; it uses the right size for `T`.
For raw byte buffers, call libc's `malloc`.

## `free` (Lync built-in)

Releases an `own` allocation. The variable becomes invalid (state
flips to FREED in the analyzer); subsequent use is a compile error.

```lync
p: own int = alloc 42;
print(p);
free p;
print(p);                            // error: use after free
```

### Field-access form

`free` accepts a one-level field path so a struct can release its
owned member buffer without an intermediate local:

```lync
Buf: struct {
    data: own ptr,
    cap:  usize
}

def BufFree(b: ref Buf): void {
    free b.data;
    b.cap = 0;
}
```

The field must carry the `own` modifier in the struct declaration
(see [[Structs]]).

## `malloc` / `realloc` via `extern`

For raw byte allocations (containers, dynamic strings):

```lync
extern <stdlib.h> {
    def malloc(n: usize): ptr;
    def realloc(p: ptr, n: usize): ptr;
}
```

```lync
p: ptr = malloc(64);                 // 64 bytes
p     = realloc(p, 128);             // grow to 128
```

The argument is `usize` because libc's `size_t` is unsigned. Using
plain `int` would produce a "conflicting types" error against
`<stdlib.h>` on 64-bit platforms.

## `sizeof(T)`

Returns the byte size of a type as a `usize`.

```lync
sz: usize = sizeof(int);             // 4 on most platforms
sz_struct: usize = sizeof(Player);
sz_ptr: usize = sizeof(ptr);         // 8 on 64-bit
```

`sizeof` accepts primitive types and struct names. Inside a generic
body, `sizeof(T)` substitutes per instantiation:

```lync
def make<T>(n: int): ptr {
    return malloc(n * sizeof(T));    // sizeof(int) when called as make<int>
}
```

## `addr_of(x)`

Returns a `ptr` to a local. Pair with `memcpy` to write a `T` value
into a raw heap buffer.

```lync
extern <string.h> { def memcpy(dst: ptr, src: ptr, n: usize): ptr; }

def write_at<T>(buf: ptr, i: int, v: T): void {
    slot: ptr = buf + i * sizeof(T);
    memcpy(slot, addr_of(v), sizeof(T));
}
```

`addr_of` is the only way to take the address of a stack value. The
returned pointer is valid for the lifetime of the local; do not
store it past the local's scope.

## Pointer arithmetic

`ptr +/- int` and `ptr - ptr` are accepted in the analyzer's binary
op pass. The C output is the equivalent pointer arithmetic.

```lync
buf: ptr = malloc(64);

// Step through 16 ints.
for (i: 0 to 15) {
    slot: ptr = buf + i * sizeof(int);
    // ... use slot ...
}

// Distance between two pointers (bytes).
diff: int = end_ptr - start_ptr;
```

Combined with `addr_of` and `memcpy`, this is enough to implement
any container that needs to walk a buffer:

```lync
def push<T>(buf: ptr, count: int, v: T): void {
    slot: ptr = buf + count * sizeof(T);
    memcpy(slot, addr_of(v), sizeof(T));
}
```

`std.list` uses exactly this pattern internally.

## `null`

Pointer literal for "no allocation". Compatible with any pointer
type (own, ref, ptr, string).

```lync
p: own? int = null;
if (p == null) { print("nothing"); }
match p {
    some(v): print("got", v);
    null:    print("nothing");
};
```

## Common patterns

### Single-value heap allocation

```lync
score: own int = alloc 0;
score = 100;                         // updates the heap value
print(score);
free score;
```

### Heap struct with owned field

```lync
b: own Buf = alloc Buf;
b.data = malloc(64);
b.cap  = 64;
// ... use b.data ...
free b.data;                         // release the buffer
free b;                              // release the struct
```

Or via a destructor function:

```lync
b: own Buf = alloc Buf;
BufInit(b, 64);
BufFree(b);
free b;
```

### Reusing a freed slot

Once a variable is freed, you can re-assign it to a fresh allocation:

```lync
p: own int = alloc 10;
free p;
p = alloc 20;                        // legal: p re-acquires ownership
free p;
```

### Borrowing without taking ownership

```lync
def show(r: ref int): void { print(r); }

p: own int = alloc 42;
show(p);                             // p still owns
show(p);                             // multiple borrows OK
free p;
```

## Compile-time guarantees

The analyzer rejects:

- Double free (`free p; free p;`)
- Use after free
- Use after move (passed to `own` parameter; returned by value)
- Free of a non-`own` value
- Borrow that outlives the owner

These checks run before code generation. If the program compiles, it
does not have these specific memory bugs.

## Limits in v0.4

- `free` only walks one level of field access. `free a.b.c;` is not
  yet supported; introduce a local: `tmp: own X = a.b.c; free tmp;`.
- The compiler does not insert deep destructors. Owned fields must
  be freed explicitly (typically in a `<TypeName>Free` function).
- Custom allocators are not first-class. Wrap libc and pass pointers
  manually.

## Related

- [[Ownership System]] -- the `own` / `ref` rules in detail
- [[Nullable Types]] -- `T?` and `match`
- [[Structs]] -- `own` fields and method-style call
- [[Operators]] -- pointer arithmetic and `addr_of` / `sizeof`
