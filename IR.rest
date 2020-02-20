.. contents::

Intermediate Representation
===========================

The core of the Calipto language is its IR, and any other syntax is essentially bootstrapped from this core via macro expansion.

Minimal Primitives
------------------

There are built-in special forms, which must be implemented by the runtime. When one of the following is resolved on the LHS of an expression, the interpreter/compiler must have special knowledge of their semantics.
- (handle [(id . body)...])
- (perform id . value)
- cons
- car
- cdr
- eq
- atom
- quote

There are built-in effects, which may be performed and/or handled automatically by the runtime:
- call (performed when all arguments are done with list of arguments)
- return (performed after call with last argument)
- Alternative:
- arg (performed with each argument in turn)
- return (performed after all arguments with nil)

Format of IR
------------

The IR can exist in two formats. The first format is before substitution of local variables, and the second format is after substitution of locals. We refer to these as presub and postsub.

The format of valid presub IR is as follows:

`...`

Some of the builtin forms have function-like evaluation strategy, i.e. evaluate each expression before deciding what to do with the results. For these forms, if the symbol is encountered in a location expecting an expression it should evaluate to a function which delegates to the proper builtin form.

Variable substitution proceeds by recursively descending through each of the following productions Call/Handle/Expressions/Expression/Effects/Effect/Resolve. For each Resolve encountered, it is replaced by the value of the variable with the name Symbol.
