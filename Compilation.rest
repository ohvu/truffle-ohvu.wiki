.. contents::

Phases of Compilation and Evaluation
====================================

A module in Calipto is described by a single source file. For a module to perform any useful work, this source file must pass through two phases of processing, compilation and evaluation. Each of these phases broadly constitutes a single pass over the contents of the module; the former consumes the source text and produces IR, the latter consumes IR and may produce any number of side effects.

Compilation
-----------

Macros aren't passed any parameters, instead they access the reader via side effects. They may also circumvent the reader and access the scanner directly. The scanner and reader are rebased to the current reader depth, so we can't have a macro which escapes its scope. Reader macros are simulated by decorating the underlying reader and scanner effect handlers.

This design is different from macro implementations in most Lisps, but it has a number of advantages.
- Makes it simple to maintain state over the course of a single compilation.
- We don't need to pollute output data with metadata we don't always need like line numbers, it can be exposed through side effects.
- We don't need to hold the entire source in memory at once.
- We don't need to wait for each phase to complete before starting the next one.
- Entire languages and dialects can be bootstrapped from a tiny core.

The expander takes read data, applies macro expansion, and outputs IR. Users defining macros don't need to know IR, they output by calling side effects, which take care of translation.

Evaluation
----------

The second phase of the compiler is surfaced via the eval function. It consumes IR---in a stream via an effectful pull API rather than by accepting arguments---and then evaluates it and returns the result. Internally it may be implemented as an interpreter, generating nodes to represent the IR, or as a compiler, generating a binary representation.