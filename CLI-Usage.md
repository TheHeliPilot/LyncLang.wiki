# CLI usage

The `lync` command compiles `.lync` source into a C99 file and then
invokes a C compiler to produce the final binary.

## Synopsis

```
lync <input.lync> [flags]
```

The input file is the entry point. Other `.lync` files referenced by
`include` are pulled in automatically.

## Common flags

| Flag                           | What it does                                              |
| ------------------------------ | --------------------------------------------------------- |
| `--target=<exe|dll>`           | Output kind. Default: `exe`.                              |
| `-o <path>` / `--output=<path>`| Output file path.                                         |
| `--stdlib=<dir>`               | Where to find `std.*.lync`. Defaults to `stdlib/` next to lync.exe. |
| `--include=<path>`             | Extra header search root for the C backend.               |
| `--plugin=<dll>`               | Load a Lync compiler plugin (e.g. the Zues plugin).       |
| `--prelude=<path>`             | Prepend this `.lync` file to the entry source. The Zues editor uses it for engine bindings. |
| `--emit-symbols=<path>`        | Write a JSON symbol export (used by IDE features).        |
| `--keep-c`                     | Keep the intermediate `.c` file next to the output.       |
| `--version`                    | Print version and exit.                                   |
| `--help`                       | Print flag reference and exit.                            |

## Examples

### Hello world

```
lync hello.lync
./hello
```

Implicitly: target=exe, output=`./hello[.exe]`, stdlib resolved by
sibling lookup.

### Build a DLL (for the Zues game engine)

```
lync src/main.lync --target=dll -o build/MyGame.dll \
    --plugin=lync/zues_lync_plugin.dll \
    --prelude=lync/zues_api.lync \
    --include=lync/include
```

Plugin emits Zues-specific component glue; prelude adds the engine
bindings; the C backend's `--include` ensures `<zues/...>` headers
resolve.

### Override stdlib location

```
lync myprog.lync --stdlib=C:/LyncLang/stdlib
```

Useful when running `lync.exe` out of a build directory that doesn't
have a sibling `stdlib/`.

### Keep the generated C for inspection

```
lync myprog.lync --keep-c
ls myprog.c                        # the generated source
```

The C file is normally deleted after the C compiler links the final
binary; `--keep-c` keeps it.

### Emit symbol JSON for an IDE

```
lync myprog.lync --emit-symbols=.lync/symbols.json
```

Produces a JSON tree of every top-level def / struct, for tools that
want type-aware autocomplete or goto-definition.

## Exit codes

| Code | Meaning                                                |
| ---- | ------------------------------------------------------ |
| 0    | Compile + link succeeded.                              |
| 1    | Lync compile error (parser / analyzer / codegen).      |
| 2    | C compiler / linker error after Lync produced its `.c`. |

## C compiler invocation

After Lync produces the `.c` file, it invokes a system C compiler.
Detected in this order:

1. `cc` (Unix POSIX default)
2. `gcc`
3. `clang`
4. `cl` (MSVC, on Windows)

To force a specific compiler, set the `CC` environment variable:

```
CC=clang lync hello.lync
```

If the C compiler emits an error, lync surfaces it verbatim and
preserves the intermediate `.c` so you can inspect it.

## Working with the Zues engine

The Zues editor invokes `lync` automatically on every `.lync` save
with the right flags for the current project. You normally don't run
`lync` by hand inside a Zues project; the Console panel shows the
exact command line if you want to reproduce it manually.

For builds outside of Zues, see [[Module System]] for
`include std.*` resolution and [[Compiler Reference]] for the
internal pipeline.

## Related

- [[Compiler Reference]] -- pipeline + diagnostics
- [[Installation]] -- getting `lync` on your PATH
- [[Module System]] -- where `include` looks for files
