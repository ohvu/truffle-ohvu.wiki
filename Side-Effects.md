Astrid brings together both purely functional and imperative programming styles in perfect harmony. Any "purely functional" language must permit some mechanism to make side effects to be able to do any useful work; what's important is that such "impure" functions are clearly isolated from their pure counterparts.

Impure functions in Astrid are required to declare which side effects they are permitted to make. These constraints are then statically verified; if a function tries to make a side effect which it does not declare, either directly, or indirectly via another function call, this is an error.

Functions which do not declare any side effects are therefore pure, and so the programmer (and compiler) can be confident that it is safe to reason about them locally.

Most functional languages choose to isolate side effects monadically, but Astrid chooses a simpler abstraction which is equally expressive and which is a more natural fit within an otherwise-imperative language; scoped continuations. https://www.youtube.com/watch?v=449j7oKQVkc

# Built-in Side Effects

The entry-point of a user program must have access to certain built-in side effects. Which side effects are available may depend on the platform, and may be further restricted for a given execution context. This should allow for dependable sandboxing of scripts, and fine grained control of the capabilities of the environment.

As some examples of side effects, and the conditions under which they may be available:
- Standard IO should probably always be available.
- Filesystem IO might not be available in a sandboxed script execution environment.
- Network IO may be made available modulo permission being granted by the executor.
- Interop with Java / other JVM languages / FFI / Graal languages
- Eval may be modelled as a side effect? (parametrically over the side-effects available in the execution context?). It may be unavailable in certain AOT compilation scenarios depending on the platform (e.g. Graal native image can't support this without dropping back to an interpreter, which would produce a much larger image so it makes sense to have the option not to include the ability.)
- Presenting windows, drawing to the screen, accessing keyboard/mouse input.

The language/platform specification should describe a number of standard side effects which may be provided by the environment and specify how they should behave. It may however be optional for an implementation of the platform to actually support a given side effect.

# User Side Effects

The platform side effects don't have any special status other than the fact that they should be specified. It's possible for user code to implement them manually via scoped continuations. This makes e.g. testing much more flexible since all IO can be mocked out. It also means that e.g. code operating on filesystem IO may be applied transparently to an in-memory file system.

# Strictness

Some side effects may be tolerant to different evaluation semantics. For example a logging side effect may not care about the evaluation order of expressions which yield to it, or even whether they are called at all or constant folded away.

It may be useful if the logging side effect were able to declare these tolerances, so that otherwise pure functions can access the logger without compromising their "purity" from the perspective of the average programmer or the compiler.