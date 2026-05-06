# VS Code extension

A VS Code extension provides syntax highlighting and basic
language features for `.lync` files.

## Status

The Lync extension is shipped as a `.vsix` file alongside compiler
releases. It provides:

- Syntax highlighting for keywords, types, attributes, strings,
  numbers, comments.
- Bracket matching and auto-indent.
- File association for `.lync`.
- Basic snippet support (`def`, `match`, `if/else`).

A full language server (LSP) with goto-definition, find-references,
and hover-types is on the roadmap. For full editor support today,
use the Zues game engine's built-in Lync editor (it has live syntax
checking, autocomplete, hot-reload, and project-wide goto).

## Install

1. Download `lync-language-<version>.vsix` from the
   [releases page](https://github.com/TheHeliPilot/LyncLang/releases).
2. In VS Code, open the Command Palette (`Ctrl+Shift+P`).
3. Run `Extensions: Install from VSIX...`.
4. Pick the downloaded file.

After install, opening any `.lync` file applies highlighting
automatically.

## Without the extension

If the extension isn't available for your version, set Lync files
to use C syntax highlighting as a workable approximation:

**VS Code `settings.json`:**

```json
"files.associations": {
    "*.lync": "c"
}
```

**Vim / Neovim:**

```vim
autocmd BufRead,BufNewFile *.lync set filetype=c
```

**Sublime Text:**

```json
"file_patterns": ["*.lync"]
```

## Features (current vs planned)

| Feature                           | Status            |
| --------------------------------- | ----------------- |
| Syntax highlighting               | Shipping          |
| File associations                 | Shipping          |
| Snippets (`def`, `match`, `if`)   | Shipping          |
| Bracket matching                  | Shipping          |
| Goto definition                   | Planned (LSP)     |
| Find references                   | Planned (LSP)     |
| Hover-type info                   | Planned (LSP)     |
| Inline diagnostics                | Planned (LSP)     |
| Autocomplete                      | Planned (LSP)     |
| Refactor / rename                 | Planned (LSP)     |

The Zues editor's Lync panel offers all of the planned features
today, sourced from the compiler's `--emit-symbols` JSON output.
The standalone LSP exposes the same data once it ships.

## Reporting extension issues

File on https://github.com/TheHeliPilot/LyncLang/issues with the
`extension` label, the VS Code version, and the extension version.

## Related

- [[Installation]] -- compiler install (extension is separate)
- [[CLI Usage]] -- `--emit-symbols` for IDE integration
