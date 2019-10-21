Every value is either a symbol or a cons cell.

There are no other fundamental types at the language level; even things like numbers, strings, and functions are simply compositions of cons cells and symbols. A naive implementation of the language would therefore be very slow, but thankfully a sufficiently clever runtime is able to choose layouts for these values which allow us to operate on them as quickly as if they were built-in types.

This is true even for strings. Internally they should be stored as an array of bytes, but they will also be exposed via the common api of e.g.

"abc"
resolves to
(a b c)
or perhaps
    [a b c]    i.e…        ((0 a) (1 b) (2 c))

Even for numbers this can be done!

binary format:

`0` resolves to `()`
`1` resolves to `(true)`
`2` resolves to `(true false)`
    ...
`5` resolves to `(true false true)`

So we could have a general pattern for int with n bits:

(def-type (int n) (^boolean _ . ^(int (- n 1)) _)
    :where (> n 0))
(def-type (int 0) ())

Then e.g. a 32 bit int would be (int 32) and we could define functions that work on ints of equal number of bits like so:

(def-func smoosh-int
    (^(int n) x ^(int n) y) (sum x y (mul x y)))

Is `n` here instantiated so it can be used in local scope? Does this mean that any exact instantiations that can be inferred on type parameters & bounds can be captured by local scope?

And we can use reader-macros to implement literals for such types

# Immutability

This allows for efficient sharing of sub-structure and helps to produce some interesting properties in our type system.

# Literals

Special forms are provided for denoting numeric and textual literals. These forms have no special linguistic status and are implemented as reader macros.

Integers:
1
^int 1
Doubles:
^double 1
1.0
Floats:
^float 1
^float 1.0
Longs:
^long 1
10000000000

Strings:

"\tHello, world.\n"
; =>     Hello, world
; =>

\"Hello, world.\n"\
; => \tHello, world.\n

\"\tHello world.\n\"\
; => \tHello, world.
; =>

\\"\t\\Hello world.\n\"\\
; =>     Hello, world.\n\

\\"
public static void sayHello(String addressee) {
    System.out.print("Hello, " + addressee + "\n");
}
"\\
