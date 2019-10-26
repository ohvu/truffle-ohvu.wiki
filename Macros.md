# Compiler Macros

The compiler provides certain side-effects which macros are allowed to call upon. This could include:
- Hooks to add constraints to the current type context.
- Loading other files / inspecting file system.
- Throwing compilation errors.
- Reflect over the lexical scope.

A macro can also declare its own context via scoped continuations. This implies that the result of the macro must be compiled within the macro rather than be returned by it.

# Reader Macros

The reader, like the compiler, provides its own set of side effects.
- Scanner functionality, i.e. `advanceInput`, `advanceInputWhile`, `takeInput`, etc.

If a reader macro wants to access compiler side effects it must simply emit another macro form to punt to the appropriate compiler macro.

Reader macros can't be scoped, because they can't perform any side effects which change the compilation context. Instead, once defined they apply to the remainder of the file. This works without needing side effects, because the compiler reads and evals lines one at a time.

Reader macros can be loaded from other files by the same logic.

Examples

- `:X` produces `(keyword X)`

- `'X` produces `(quote X)`

- `^X Y` produces `(type X Y)`

- `{A B . C}` produces `(set A B . C)`
