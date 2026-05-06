# Arrays

Arrays are first-class types. Stack arrays live in their containing
block; heap arrays live until freed. Element types follow the
ownership rules.

## Declaration

```lync
arr_name: [N] T = initializer;
```

`N` is the element count (positive int literal for stack arrays;
runtime int for heap arrays). `T` is the element type.

## Stack arrays

Fixed size, lives on the stack:

```lync
nums:    [5] int    = {1, 2, 3, 4, 5};
flags:   [3] bool   = {true, false, true};
weights: [4] double = {0.1, 0.2, 0.3, 0.4};
```

Initialiser literal must match the declared length, or be a single
"fill" value:

```lync
zeros: [10] int = {0};               // every element zero
```

Stack arrays cannot be uninitialised:

```lync
arr: [5] int;                        // error: must initialize
```

## Heap arrays

Allocated with `alloc`. The owner is `own [N] T`:

```lync
arr: own [10] int = alloc 0;         // 10 ints, all zero
```

The fill value follows `alloc`. For non-trivial init, write a loop:

```lync
arr: own [16] int = alloc 0;
for (i: 0 to 15) {
    arr[i] = i * 2;
}
```

Free when done:

```lync
free arr;                            // releases the whole array
```

## Element access

Read/write via `[]`:

```lync
nums: [5] int = {1, 2, 3, 4, 5};
print(nums[0]);                      // 1
nums[2] = 99;                        // modify in place
```

Indexing is bounds-checked at compile time when the index is a
constant; runtime indices are not bounds-checked (responsibility of
the programmer).

## Array length

For stack arrays with constant size, `length(arr)` returns the
declared element count:

```lync
nums: [5] int = {1, 2, 3, 4, 5};
n: int = length(nums);               // 5
```

For heap arrays with a runtime size, `length` returns the value
that was passed to `alloc` if known.

## Heap arrays of owned pointers

```lync
ptrs: own [3] own int = alloc 0;
ptrs[0] = alloc 10;
ptrs[1] = alloc 20;
ptrs[2] = alloc 30;

// Free each element first:
for (i: 0 to 2) { free ptrs[i]; }
free ptrs;
```

The element ownership (`own int` here) is part of the array type.
The compiler tracks per-element ownership; `free arr` will cascade
through if you've explicitly freed each element first.

## Reference-typed arrays

Element type can be `ref T`; the array stores borrows:

```lync
owned: own int = alloc 100;
refs:  [3] ref int = {owned, owned, owned};
```

The same lifetime constraints apply -- borrows can't outlive the
owner.

## Variable-length stack arrays (VLAs)

```lync
n: int = some_runtime_value();
arr: [n] int = ...;                  // VLA -- size depends on n
```

VLAs are supported by the C backend; they live on the stack but
cannot be initialised with a literal at declaration. Assign elements
explicitly:

```lync
arr: [n] int = {0};                  // error -- VLA can't take literal init
```

```lync
arr: [n] int;                        // OK for VLA only
for (i: 0 to n - 1) {
    arr[i] = i;
}
```

This is a C limitation Lync inherits.

## Array fields in structs

```lync
Bag: struct {
    count: int,
    weights: [16] float
}
```

The array becomes part of the struct layout; sizeof(Bag) includes
the array bytes.

## Array parameters

Pass arrays by `ref` (borrow) or `own` (transfer ownership):

```lync
def Sum(arr: ref [5] int): int {
    total: int = 0;
    for (i: 0 to 4) { total = total + arr[i]; }
    return total;
}

def Consume(arr: own [10] int): void {
    // ... work ...
    free arr;
}
```

Plain (no modifier) array parameters copy the value -- legal but
expensive for large arrays; prefer `ref`.

## Heap-backed dynamic lists

For variable-length collections, use `std.list::List<T>` instead of
manually growing a heap array:

```lync
include std.list.*;

xs: List<int> = ListNew<int>(8);
xs.Push(1);
xs.Push(2);
xs.Push(3);
n: int = xs.count;
xs.Free();
```

`List<T>` handles allocation, growth, and indexing for you. See
[[Module System]] for `std.list` details.

## Limits in v0.4

- No multi-dimensional array literal syntax. Use `[ROWS * COLS] T`
  and compute the index manually, or nest a struct in an array.
- No slice type. Pass `(ptr, length)` pairs explicitly when you need
  to refer to a sub-range.
- VLAs cannot be initialised with `{...}` (C limitation).
- No `Array<T, N>` template type yet (planned in v0.6).

## Related

- [[Memory Management]] -- `alloc` / `free` / `addr_of` / `sizeof`
- [[Ownership System]] -- `own` and `ref` element types
- [[Module System]] -- `std.list` for growable collections
