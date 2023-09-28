Nutmeg provides [Actor-style](https://en.wikipedia.org/wiki/Actor_model) asynchronous message-passing. Messages can be thought of as deferred method-calls that are queued on a per-receiver basis. Every object conceptually has a queue and thread associated with it! In reality these are generated on-demand so that the programmer does not have to worry about them.

A typical message-send looks like this, where `myobj` is an object, `f` is a method that plays the role of a message, and `x` and `y` are arguments to be passed to `f`:

```
(a, b) := send myobj.f( x, y )                   # PATTERN := send DOT_APPLY
send myobj.f( x, y );;                           # No results returned
send myobj.f( x, y )                             # EXPR must return a single value
```

The thread that is used depends on the nature of the object `myobj` and the method `f`. 

- If the method is a function or finesse then is eligible to be run on any thread (which will be taken from the thread pool)
- Or if the object is a capsule then it will typically run in its own thread and the work is queued for that thread
- Otherwise it is run in the same thread but only when the results are implicitly forced

Note that the return values from a message are generated immediately, they are [futures](https://en.wikipedia.org/wiki/Futures_and_promises) or (equivalently) deferred computations. Strictly speaking these are _implicit_ futures because they can be treated exactly like the values they deliver. However, when those return values are required, the calling thread may block. 

Note that the result from a send will apparently bind to all possible patterns! So both of these are possible - at least temporarily:

```
a := send x.msg()
(x, y) := send x.msg()
```

However, when the actual return values are available, the delayed binding occurs and an error will be raised if any of the patterns do not match. A Nutmeg implementation is encouraged to warn of invalid pattern matches as early as possible, ideally at compile-time.

Tightly related to `send` is deferral. These are always delayed until their results are required, when they run out-of-sequence on the current thread.

```
(a, b) := |EXPR|                                 # Defers a pattern match to a deferred expression EXPR
|EXPR|                                           # Defers a single-valued expression EXPR
```





