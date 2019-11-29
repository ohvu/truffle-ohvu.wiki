Phases of Compilation and Evaluation
====================================

A module in Calipto is described by a single source file. For a module to perform any useful work, this source file must pass through two phases of processing, compilation and evaluation. Each of these phases broadly constitutes a single pass over the contents of the module; the former consumes the source text and produces a series of IR nodes, the latter consumes a series of IR nodes and may produce any number of side effects.

Compilation
-----------

A source file contains a series of root s-expressions. The compiler consumes these root expressions in sequence, producing an IR node from each one.

When the compilation of a module begins, a new private context is introduced. As each expression is processed, it may induce side effects within this context. In turn, this may affect the compilation of subsequent expressions within the same module. When compilation of the module is complete, this context is discarded.

The compilation of each root s-expression can be further broken down into two steps, reading and expanding. Reading consists of parsing the character stream into Calipto data, i.e. cons cells and symbols, and may also constitute application of reader macros. The expanding step refers to the expanding of macros, which may have side effects within the compilation context such as importing, exporting, constraining types, etc.

Evaluation
----------

Evaluation may proceed sequentially on each root element as it is compiled to data, or it may wait until 
