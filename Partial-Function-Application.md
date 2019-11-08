In a language with variable-arity functions, the usual approach to partial application and currying encounters some awkward ambiguities. Imagine, for instance, a `concat` function, which takes any number of strings and concatenates them into a single result.

    (concat "Hello!")
    ;; "Hello!"

    (concat "Hello, " "World!")
    ;; "Hello, World."

With partial application, we would expect the following expression to be equivalent to the one above.

    ((concat "Hello, ") "World!")

But how do we determine that the first invocation of `concat` is partial, and should therefore return a function accepting further arguments and not a string? In a simple example like this, we could lean on the type system to infer this information, on the basis that only one of the possible interpretations is valid. It general though this is not possible, it is not too difficult to find examples which are truly ambiguous.

Currying is even more problematic; if we curry a series of variable-arity functions together the number of valid argument bindings explodes and we are forced to choose a resolution arbitrarily.

These problems don't make implicit partial application and currying impossible, but they do severely limit the places in which they can be useful, and they do make them more difficult to reason about precisely. For these reasons, Astrid chooses a different abstraction; a partial application must be explicit.

    ((partial concat "Hello, ") "World!")

Or with a little reader-macro sugar.

    (%(concat "Hello, ") "World!")

An interesting consequence of this is that a thunk---i.e. a delayed computation wrapped in a nullary function---can be expressed very succinctly simply by preceding the computation with the `%` character.

    %(concat "Hello, " "World")

This can be used to easily implement lazy data structures, for example lazy sequences.