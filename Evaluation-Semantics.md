An evaluation strategy, implemented by an "evaluator", is chosen for an expression according to the form of the value in the car position, once all sub-expressions have been evaluated.

An evaluable expression must take the following form:

    ((^symbol S . _) . _)

Here, the symbol S is the name of the evaluator to be applied to the expression. The name should resolve to a statically defined evaluator.

# Classical Lambda

    ((lambda P . B) . A)

Which binds argument list A to parameters P to evaluate body B. P is just a list of symbols of static length, thus ideally we can transparently support currying & partial application.

    /(P1 -> P2 -> P3 -> . B)
    ;; desugars to (lambda (P1 P2 P3) . B)

Some examples of expressions which evaluate to functions

    ;; alias for addition
    /(a -> b -> (+ a b))

    ;; identity function
    /(x -> x)

    ;; function which adds 10 to argument
    (+ 10)

We can also express the types of functions with similar notations. The types mean only that given something conforming to the input types, the function must return something of the output type. They do not preclude the function from also accepting values of other types.

    ^/(string -> int -> character)

    ^/(int -> int)
     |(double -> double)

    ;; function a list of `a` and an int to an `a`
    ^/((list a) -> int -> a)

    ;; define it...
    (define get-item
      /((h . t) -> 0 -> h)
      |((_ . t) -> i -> (get-item t (-- i))))

# Map Access

    (('keyword T) M)
    (:T M)

Which resolves the value of key T in map M

We could also pull the same trick for `(('quote T) M)` or `(''T M)`

And allow them to be chained, e.g. `(:T ''U :V M)` to resolve through multiple levels

The advantage over just doing this with macros is pretty slim, but we do achieve the potential for dynamically resolving which keys with which to index into the map.

# Pattern Matching

    (('matcher (P0 . B0) (P1 . B1) (P2 . B2) ...) . A)
    (?((P0 . B0) (P1 . B1) (P2 . B2) ...) . A)

Which binds argument A to the first pattern PN which matches to evaluate body BN

# Class Method

If we simulate OOP/mutability with side effects (or provide interop with languages with those features) we could choose to dispatch via some sort of v-table on the receiver. The receiver passed to the dispatcher can't actually be the object, since mutable objects don't exist. Instead it would have to resolve to some unique ID which referred to an object known about by the side effect context.

Can we manage to express these semantics in the language and still translate the invocation to some node structure that Truffle is able to properly optimise and specialize? Difficult.

    (('method M) R . A)
    (.M R . A)
    ;; set name on person-1
    (.setName person-1 "Harry")

# Generic Dispatch

All other dispatch mechanisms delegate to just a boring old function call with no pattern matching, overloading, currying & partial application, or other fancy tricks.

For a fully dynamic invocation where we don't know what type of invoker we're invoking, we therefore may have to do two dispatches.

First we dispatch against the invoker name to figure out which invocation semantics we need. We pass the whole invocation expression to the invoker, i.e. the form of the function and the arguments.

The invoker might first do some pre-processing and re-binding of the arguments (i.e. pattern destructuring). If we have a simple form like a map access, there doesn't need to be another dispatch, the invoker can do all the work. For a funtion-like mechanism such as the lambda or matcher forms we then need the invoker to perform a second dispatch against the actual function.

The invoker behaviour is intended to be simple, with essentially a fixed footprint. It should ALWAYS BE INLINED wherever possible. That means that if we can resolve it statically (which should be most of the time) then we should just inline it manually with the compiler.

For fully dynamic call sites (i.e. function parameter on a method … is a functional language after all) we should have graal keep a polymorphic cache of invokers. There will probably only be a very small number of them, so a decent cache means fast calls in pretty much all cases.