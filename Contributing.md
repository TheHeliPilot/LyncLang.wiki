# Contributing

Lync is a small project run by a small team. Contributions of every
size are welcome -- bug reports, doc fixes, language features, new
stdlib modules.

## Reporting issues

File on https://github.com/TheHeliPilot/LyncLang/issues. A useful
report includes:

- Lync version (`lync --version`).
- A minimal `.lync` file that reproduces the problem.
- The exact command line you ran.
- The output you got vs what you expected.

If the bug is in the C output, attach the `.c` file produced by
`lync myfile.lync --keep-c`.

## Building

See [[Installation]] for the basic build steps. For development:

```
git clone https://github.com/TheHeliPilot/LyncLang.git
cd LyncLang
cmake -B build_win -DCMAKE_BUILD_TYPE=Debug
cmake --build build_win
```

Debug builds keep symbols and disable optimisation; useful when
attaching a debugger to `lync.exe` itself.

## Code layout

See [[Architecture]] for the source-file map. Quick orientation:

- Language feature lives in 4 files: `lexer.c` (token), `parser.c`
  (AST + parsing), `analyzer.c` (type/ownership check), `codegen.c`
  (C emit). Almost every change to the language touches all four.
- Templates: `template.c`. Independent of the four above; it sits
  between parse and analyze.
- Plugins: `plugin.c`, `plugin_dl.c`. Stable surface; rarely
  changed.

## Adding a language feature

A typical feature lands in 4-6 commits:

1. **Lexer.** Add the token if there's a new keyword.
2. **Parser.** Add the AST node and the parse rule.
3. **Analyzer.** Type-check; resolve any references.
4. **Codegen.** Emit the C equivalent.
5. **Test.** Add an example to `test/` that compiles and produces a
   known exit code.
6. **Docs.** Update the relevant wiki page (and `Changelog.md`).

The Lync v0.4 changelog is a good worked example -- see
[[Changelog]] for the per-feature breakdown.

## Tests

Tests live in `test/`. Each is a `.lync` file plus an expected exit
code. Run via:

```
cd test
../build_win/lync.exe my_test.lync
./my_test
echo $?
```

There's no formal harness yet; the user-facing test approach is
"compile + run + check exit code". A proper harness is on the
roadmap.

## Style

C code follows roughly the K&R / Linux-kernel style:

- 4-space indentation, no tabs.
- Braces on the same line as control statements.
- Lower_snake_case for functions and variables.
- ALL_CAPS for macros.
- Comments wrap at ~80 columns; explain WHY when the WHAT is
  obvious from the code.

There is no formatter config in the repo (`clang-format` works
acceptably with `-style=file` if you add one).

## Commit messages

Short subject (50 chars or less) describing the change in
imperative mood. Body wraps at 72 cols; explain WHY the change
helps.

```
Allow `T?` postfix on var declarations

The parser previously only accepted `ref?` / `own?` prefix forms.
v0.4 ships postfix `T?` on returns; extend to var decls for
consistency. Test added.
```

## Pull requests

- Open a draft PR early if the change is large; it's easier to
  course-correct before all the code is written.
- One feature or bug fix per PR. Keeps reviews focused.
- Include a test (`test/feature_name.lync`) when adding a feature.
- Update the wiki in the same PR if the user-visible surface
  changes.

## Where to ask

- Issues for bugs, feature requests, design discussions.
- Reach out to https://github.com/TheHeliPilot for direct contact.

## License

Lync is MIT-licensed. By contributing you agree your changes are
released under the same terms.
