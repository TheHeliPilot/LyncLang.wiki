# Diagnostics

What the compiler messages mean and how to fix them.

## Message format

```
[file:line:col] <stage>:<level>: <message>
[file:line:col] <stage>:note: <hint>
```

Stages: `lexer`, `parser`, `analyzer`, `codegen`. Levels: `error`,
`warning`, `note`. The `note:` lines provide context or suggested
fixes; they share the location of the preceding error.

Example:

```
[main.lync:14:9] analyzer:error: nullable variable 'p' must be unwrapped before use
[main.lync:14:9] analyzer:note: use 'match p { some(val): { ... } null: { ... } }' to safely unwrap, or 'if(some(p))' to check
```

Lync compiles to first error and exits non-zero. (Multi-error
recovery is on the roadmap.)

## Common errors

### Lexer / parser

**`unexpected token at top level: <kind>`**
A statement appears outside a function body. Move it into `def
main() { ... }` or wrap it in a function.

**`expected ; but found <kind>`**
Missing semicolon. Lync ends every statement with `;`, including
the closing `};` after a `match` block.

**`expected } but found <kind>`**
Brace imbalance. Often caused by a missing `;` or unclosed string.

**`nullable '?' goes BEFORE the type, glued to 'own' or 'ref'`**
This error existed in older versions. v0.4 accepts both `T?`
postfix and `own?` / `ref?` prefix forms; if you see this from a
new version, file a bug.

### Analyzer

**`variable '<name>' is not declared`**
Used a name with no preceding `name: type = ...` declaration. Check
the spelling and that the declaration is in the same or an
enclosing scope.

**`variable '<name>' must be initialized`**
Non-array variables require an initialiser. Add `= <value>`. (Stack
arrays may be declared without one; VLAs in particular need it.)

**`type mismatch: expected <T> got <U>`**
Used a value of one type where another was required. Lync widens
(`int -> double`) but does not narrow without explicit conversion.

**`cannot assign to '<name>', variable is immutable`**
Tried to reassign a `const` local or parameter. Drop `const` or
work via a copy.

**`use after free: variable '<name>' has been freed`**
Touched a variable after `free <name>;`. To re-use the slot,
assign a new allocation: `name = alloc ...`.

**`use after move: variable '<name>' has been moved`**
Passed an `own T` value into an `own` parameter or returned it from
a function; the caller no longer has access. Use `ref T` parameters
to borrow without moving.

**`double free: variable '<name>' has already been freed`**
Two `free` statements on the same variable in a path the analyzer
can prove. Remove one or guard with a state flag.

**`cannot free '<name>', it is not an 'own' variable`**
Tried `free` on a borrow or a non-pointer. Only `own T` (or `own?
T`) values are freeable.

**`nullable variable '<name>' must be unwrapped before use`**
Used a nullable directly. Wrap with `match name { some(v): { ... }
null: { ... } };` or `if (some(name))`. The `match` discriminant
is exempt -- you can `match nullable_var { ... }` directly without
having unwrapped first.

**`no function '<name>' takes <N> arguments`**
The analyzer couldn't find an overload. Check name spelling, arity,
and argument types. For method-style calls (`xs.Foo(...)`), check
that `<TypeName><Foo>` exists with the receiver type as the first
parameter (see [[Functions]]).

**`Extern function '<name>' already defined`**
Two `extern` blocks declared the same C symbol with different
signatures. v0.4 dedupes silently for matching signatures; if the
two decls disagree on parameter or return types, fix one or remove
the duplicate.

**`operands of '<op>' must be numeric, got <T> and <U>`**
Mixed type operands beyond what the operator accepts. Add a cast
(literal in the right type) or use a different operator.

**`cannot compare <T> with <U> using '=='`**
Equality across incompatible types. Use the same type on both sides,
or compare against `null` for nullable pointers.

### Codegen

Codegen errors are rare; if they happen they typically indicate a
bug in the compiler (please file an issue with a minimal repro).

### C compiler errors

After Lync produces its `.c` output, your system C compiler
(`gcc`/`clang`/`cl`) handles the final compile and link. Errors
from that stage appear with the C compiler's prefix and refer to
the intermediate `.c` file. Use `--keep-c` to inspect:

```
lync myprog.lync --keep-c
gcc myprog.c -o myprog              # reproduce manually
```

Common causes:

- An `extern` decl in your `.lync` that doesn't match the real libc
  signature.
- Missing `--include=<path>` for headers your `extern <header.h>`
  references.

## Warnings

v0.4 emits warnings for:

- Unused `default:` arm in a `match` whose explicit arms cover all
  cases.
- Implicit narrowing in numeric assignments (rare; usually a hard
  error).

There is no `-Wall` switch yet; warnings are always on.

## Notes

`note:` lines following an error provide context: candidate
overloads when a call is ambiguous, the location of a previous
move, the suggested unwrap form for nullables, etc. They share the
file/line of the preceding error and are part of the same
diagnostic.

## Related

- [[Compiler Reference]] -- pipeline and stage breakdown
- [[CLI Usage]] -- flags that affect diagnostics (`--keep-c`)
