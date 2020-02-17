REPL
====

(loop (print (eval (read))))

Macros must be allowed to establish a handler context within which to evaluate contents. But the context need only be available during nested macro expansion of contents, not the actual eval side effect… Maybe expansion isn't automatically recursive on results and must be manual.

Any function surrounded by (static _) is executed at compile time, with the unevaluated arguments. The # reader macro expands to (static _).

To illustrate how this behaves, we define a counter handler. The handler maintains state via the "count" parameter. Each time it receives the 'next-count effect it increments "count" and resumes with the previous value.

(define counter (lambda
  (count)
  (handler
    ('next-count
      ((counter (++ count))
        (resume count))))))

(define counting (lambda
  expressions
  ((counter 0) (expand expressions))))

And finally we can use our macros to keep track of a static counter; each subsequent occurrence of (m-next-count) statically resolves to the next integer.

#(counting
  (list #(next-count) #(next-count) #(next-count)))
;; (1 2 3)

And finally we can use our macros to keep track of a static counter; each subsequent occurrence of (m-next-count) statically resolves to the next integer.

(macro counter)

(list (next-count) (next-count) (next-count))
;; (1 2 3)

The REPL doesn't have to accept input at the root of the document (post macro expansion). After each command it can save the state as a continuation, compile as if the command were the last given, display the output of the command, then resume from the continuation point.

The REPL can both save an image of the current state, or rerun the entire history to refresh the state in the presence of e.g. new imports. Because everything in the heap is immutable, it's very easy to take multiple snapshots of REPL state as continuations, and they will probably share most of their data.

The REPL can support meta-commands that aren't logged and don't necessarily affect the program state but have other side effects, such as:
- Clear the screen a la bash.
- Take an in-memory snapshot of the REPL state as a continuation.
- Restore a previous REPL state.
- Save the REPL state to file.
- Copy a set of definitions to the clipboard.
- Remove old definitions

How to usefully access other modules from within repl? We can example exports from the outside. Any useful information about internal state is buried in the stack.