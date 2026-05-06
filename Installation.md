# Installation

Lync ships as a single executable (`lync.exe` on Windows, `lync` on
Unix) plus a `stdlib/` directory of `.lync` files. Both must be
present and reachable for `include std.*` to resolve.

## Prebuilt release (recommended)

1. Download the latest release archive from
   https://github.com/TheHeliPilot/LyncLang/releases.
2. Extract anywhere. The archive layout:
   ```
   lync.exe
   stdlib/
     std.math.lync
     std.list.lync
     std.string.lync
     std.hash.lync
     std.mem.lync
   ```
3. Add the directory containing `lync.exe` to your `PATH`, OR call
   `lync.exe` by absolute path in your build script.

Verify:

```
lync --version
```

## Build from source

Requirements:

- CMake 3.20 or newer
- C compiler: GCC, Clang, or MSVC (any of the recent ones)
- Git

Steps:

```
git clone https://github.com/TheHeliPilot/LyncLang.git
cd LyncLang

cmake -B build_win -DCMAKE_BUILD_TYPE=Release
cmake --build build_win
```

The compiled `lync.exe` lands in `build_win/`. The `stdlib/` source
already sits at the repo root; either run `lync` with `--stdlib` or
copy `lync.exe` next to `stdlib/`.

### Platform notes

**Linux:**

```
sudo apt install build-essential cmake git    # Debian / Ubuntu
sudo dnf install gcc cmake git                # Fedora
cmake -B build && cmake --build build
```

**macOS:**

```
xcode-select --install
brew install cmake
cmake -B build && cmake --build build
```

**Windows (MSVC):**

```
cmake -B build_win -G "Visual Studio 17 2022"
cmake --build build_win --config Release
```

## Telling Lync where to find the stdlib

Two ways:

1. **Sibling layout.** Put `lync.exe` next to a `stdlib/` directory.
   No flag needed.
2. **`--stdlib=<path>`** on the command line:
   ```
   lync myprog.lync --stdlib=C:/LyncLang/stdlib
   ```

If neither resolves, `include std.math.*;` fails with a
"module not found" error pointing at the import line.

## Smoke test

Save `hello.lync`:

```lync
def main(): int {
    print("It works!");
    return 0;
}
```

Compile and run:

```
lync hello.lync
./hello
```

Output: `It works!`

For a stdlib smoke test:

```lync
include std.math.*;
def main(): int {
    return Max<int>(3, 9);   // exit code 9
}
```

```
lync hello.lync
./hello
echo $?              # 9
```

## Editor setup

The Zues game engine bundles a built-in Lync editor (syntax,
autocomplete, hot-reload). For other editors:

**VS Code:** install the Lync language extension if shipped (see
[[VS Code Extension]]).

**Vim / Neovim:** add to your config:

```vim
autocmd BufRead,BufNewFile *.lync set filetype=c
```

(C syntax highlighting is a workable approximation.)

## Troubleshooting

**`lync: command not found`** -- the directory holding `lync.exe`
is not on your PATH.

**`module not found: std.math`** -- `lync` cannot find the stdlib.
Pass `--stdlib=...` or place `stdlib/` next to `lync.exe`.

**C compiler errors during compile** -- the lync compiler invokes
your system C compiler to turn its emitted `.c` file into an
executable. If `gcc` / `clang` / `cl` is not on PATH, the lync
build will report the error after the lync analysis completes
successfully.

**Linker errors against extern decls** -- check that the
`extern <header.h>` form in your code matches what libc actually
provides. The lync compiler emits forward decls only; the linker
resolves them against your platform's libc.

## Next steps

- [[Quick Start]] -- first programs
- [[CLI Usage]] -- compiler flags reference
- [[Module System]] -- include and stdlib lookup
