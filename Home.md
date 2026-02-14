# Lync Programming Language

Lync is a systems programming language that provides manual memory management with compile-time safety guarantees. It prevents memory leaks, double frees, and use-after-free errors through a strict ownership system, without the need for runtime garbage collection.

Lync transpiles directly to standard C23 for wide compatibility and high performance.

## Key Features
* **Manual Memory Control**: Provides `alloc` and `free` for explicit heap management.
* **Ownership System**: Zero-cost, compile-time tracking of resource ownership.
* **Safety**: Includes nullable types (`?`) and exhaustive pattern matching.
* **Interoperability**: Seamlessly transpiles to C code.

## Language Metadata
* **File Extension**: `.lync`
* **Current Version**: 0.3.2
* **License**: MIT