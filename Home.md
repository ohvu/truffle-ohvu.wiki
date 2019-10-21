# Astrid

Astrid is a dependently-typed, purely-functional Lisp.

A type in Astrid is essentially just a predicate, and membership in that type is determined by applying that predicate to a value to see whether it returns true or false. For example, the type of all numbers which are bigger than `10` can be expressed with the partially-applied function `(> 10)`. The type system is not nominative like most type systems, which is to say that type names don't really matter.

An expression is annotated with a type using the `^` character. The type system will enforce that such an expression evaluates to a value of the given type. Most of the time these type annotations can be omitted, as the types of most expressions can be inferred.

Astrid provides utilities for defining types in terms of patterns, such that type membership is reduced to the problem of pattern matching (or more accurately, unification with a pattern). The `~` character resolves a macro which creates a type pattern from the following expression.

Here we define a variable `point2`, giving its value as a pattern matching any list of two doubles.

    (define point2 ~(,double ,double))

Type predicates may also bind fresh variables.

    (define point2 ~(^double x ^double y))