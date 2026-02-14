# Lync Programming Language

Lync is a systems programming language that provides manual memory management with compile-time safety guarantees. It prevents memory leaks, double frees, and use-after-free errors through a strict ownership system, without runtime garbage collection.

## Key Features
* **Manual Memory Control**: Uses `alloc` and `free` for explicit heap management.
* **Ownership System**: Provides zero-cost, compile-time tracking of resource ownership.
* **Safety**: Includes nullable types (`?`) and exhaustive pattern matching.
* **Interoperability**: Transpiles to standard C23 for wide compatibility.