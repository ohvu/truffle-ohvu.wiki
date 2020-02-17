Phases of Compilation and Evaluation
====================================

A module in Calipto is described by a single source file. For a module to perform any useful work, this source file must pass through two phases of processing, compilation and evaluation. Each of these phases broadly constitutes a single pass over the contents of the module; the former consumes the source text and produces IR, the latter consumes IR and may produce any number of side effects.

Compilation
-----------

Macros aren't passed any parameters, instead they access the reader via side effects. They may also circumvent the reader and access the scanner directly. The scanner and reader are rebased to the current scope so we can't have a macro which escapes its scope.  Reader macros are simulated by decorating the underlying reader/scanner.

Expander takes read data, applies macro expansion, and outputs IR. Users defining macros don't need to know IR, they output by calling side effects, which take care of translation.

Evaluation
----------

The compiler is surfaced via the eval function. It consumes IR in a stream via an effectful pull API rather than by accepting arguments. Internally it may be implemented as an interpreter, generating nodes to represent the IR, or as a compiler, generating a binary representation.

A single 