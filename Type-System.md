A type in Astrid is essentially just a predicate, and membership in that type is determined by application of that predicate to a value. For example, the type of all numbers which are smaller than 10 can be expressed with the partially-applied function `(> 10)`.

The type system is not nominative like most type systems, which is to say that types don't really have names. It is often convenient, however, to refer to types by name, in which case they should be referred to by the name of the variable they are assigned to.

We can inform the compiler that an expression should resolve to something matching a certain type by preceding it with a type annotation. A type annotation is an expression which begins with the character `^`. For example:

    ^(> 10) 12
    ;; 12

    ^(> 10) 9.99
    ;; !error

Notice that every value is self-describing via the equality function. That is, by partially applying `eq` to a value, we produce a type predicate which matches only that value.

    ^(eq 10) 10

In a sense, this means that each value can trivially produce the exact reification of its own unit type. In turn this unit type must be a valid specialization of every other type of which the value is a member.

# Type Patterns

Type predicates are powerful, but in and of themselves they are not very convenient for expressing complex types. The standard library builds on this foundation to implement a system for defining types as patterns.

For example, we can define a simple pattern which describes a type of two-dimensional vectors:

    (define vec2 {:x ^double X
                  :y ^double Y})

Then we can match some values against this pattern to check type membership.

    ^vec2 {:x 1 
           :y 2})
    ;; :true

    ^vec2 {:x 1
           :y 2
           :z 3})
    ;; :false

    ^vec2 {:x "hello"
           :y "world"})
    ;; :false

Note that there is nothing special about the name `vec2` here, is is simply a variable whose assigned value happens to be a pattern.

(set value (a b c (1 2 3) e f g))
(matches (quote value) value)
; => :true

# Type Constraints

Since type predicates attempt to bind any free variables, and will unify those in the same lexical scope, it is possible to write a type predicate which throws away its argument but is still useful.

    ?(< a b) (a b)

Type patterns can declare arbitrary constraints in the form of boolean expressions. Constraints are denoted by a leading ?. Since they are implemented with macros, they must directly precede the expression they relate to.

There is no restriction on where constraints can appear. When they appear before an expression, they apply to all sub-expressions.

    (define positive-int (< 0))

    ^(and (< 0)
          (even))
    (some-positive-even-int)

They can appear in a scope where a variable has not been declared yet, in which case they will apply to all unrelated variable declarations with that name appearing within that scope.

?(> i 0)
(progn
  (define positive-int ^int i)

  ?(even i)
  (define positive-even-int ^int i)

  (do-stuff ...))

# Type Variables

Higher order types are expressed as a function which returns a type. The parameters of the type are the parameters of the function. For example we may express the type of a homogeneous list as a function from a pattern to a pattern as follows.

(definen list ((^pattern t) `(,t . ,(list t)))
              ((^pattern _) `()))))

(define (list ^pattern t) (anyof (t . (list t)) ()))

Here the variable `t` is introduced to represent the types of the elements of a list. Any pattern can be given as the value for `t`.

(matches (list int) (1 2 3))
; :true
(matches (list int) ())
; :true
(matches (list '(^int I :where (< I 3))) (1 2 3))
; :false
(matches (list int) ("one" "two"))
; :false
(matches (list '(_)) (1 "two"))
; :true

But type variables don't have to be patterns, they can be values of any type. For example the type of a heterogeneous list of fixed length could be expressed as follows:

(define listn
  (listn n) (_ . (listn (- n 1))) :where (> n 0)
  (listn 0) ())

(define listn (lambda (^(> 0) n (_ . (listn (- n 1))))
                      (0 ()))

(define (listn ^(> 0) n) (_ . (listn (- n 1)))
        (listn 0) ())

(define listn /(^(> 0) n -> ~(_ . (listn (- n 1)))
              |(0 -> ~()))

We don't always need to parameterize all type variables ourselves, sometimes we can rely on the inference engine to perform this task. We can even extract this information so it's available at runtime, or apply addition constraints. For instance here is a function which accepts a minimum of 10 arguments, and which returns the number of arguments given.

    (defun (count-params . p) (:where (> n 10) (~ p (list n))) n)

So for example, adopting labmda syntax from CL, the term (lambda (x) x) would resolve to itself, and the special meaning would be inferred from its form. Internally it will probably be treated differently, but this is an implementation detail. (This can't work for lambdas with closures over mutable variables.)

