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

Scoping reader macros still seems possible. We can just have ad-hoc lexical scoping rules. (Well, we only traverse the code lexically so that's the only kind of scoping that makes sense.) But how do we load them from other files? For normal macros we said that 

How do we load reader macros from other files then?

Examples

- `:X` produces `(keyword X)`

- `'X` produces `(quote X)`

- `^X Y` produces `(type X Y)`

- `{A B . C}` produces `(set A B . C)`

Module Access
Access to modules must be provided to both reader and compiler macros. Preferable by name and scope rather than relative path.

Maybe they have to be injected in, i.e. whatever is managing the compilation of a project and multiple files is responsible for figuring out how to create the proper context for each file, then they can enable whatever reader macros are in scope. Still sounds a lot like side-effects … but simpler than file access.