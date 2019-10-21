Every value is either a symbol or a cons cell.

There are no other fundamental types at the language level; even things like numbers, strings, and functions are simply compositions of cons cells and symbols. A naive implementation of the language would therefore be very slow, but thankfully a sufficiently clever runtime is able to choose layouts for these values which allow us to operate on them as quickly as if they were built-in types.

# Every value is immutable.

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
