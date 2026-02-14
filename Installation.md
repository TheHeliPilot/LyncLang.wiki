# Installation

## Windows (Pre-built)
1. Download the latest release from the repository.
2. Run `install.bat` as Administrator.
3. (Optional) Install `lync-language-0.3.2.vsix` in VS Code for syntax highlighting.

## Build from Source
Requirements: CMake 3.29+ and a C compiler (GCC, Clang, or MSVC).

```bash
cmake -B build
cmake --build build

```

### **3. Quick Start**
```markdown
# Quick Start

## Hello World
Create a file named `hello.lync`:
```c
def main(): int {
    print("Hello, world!");
    return 0;
}