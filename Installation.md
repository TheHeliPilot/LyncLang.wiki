# Installation

## Windows (Pre-built)
* Download the latest release.
* Run `install.bat` as Administrator.
* (Optional) Install `lync-language-0.3.2.vsix` in VS Code for syntax highlighting.

## Build from Source
Building from source requires CMake 3.29+ and a C compiler such as GCC, Clang, or MSVC.

```bash
cmake -B build
cmake --build build