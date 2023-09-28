Nutmeg provides [Actor-style](https://en.wikipedia.org/wiki/Actor_model) asynchronous message-passing. Messages can be thought of as deferred method-calls that are queued on a per-receiver basis. Every object conceptually has a queue and thread associated with it! In reality these are generated on-demand so that the programmer does not have to worry about them.

A typical message-send looks like:

```
(a, b) := send myobj.f( x, y )                   # PATTERN := send DOT_APPLY
```

Note that the return values from a message are generated immediately, they are [futures](https://en.wikipedia.org/wiki/Futures_and_promises) or (equivalently) deferred computations. Strictly speaking these are _implicit_ futures because they can be treated exactly like the values they deliver. However, when those return values are required, the calling thread may block. 

Note that the result from a send will apparently bind to all possible patterns! So both of these are possible - at least temporarily:

```
a := send x.msg()
(x, y) := send x.msg()
```

However, when the actual return values are available, the delayed binding occurs and an error will be raised if any of the patterns do not match. A Nutmeg implementation is encouraged to warn of invalid pattern matches as early as possible, ideally at compile-time.







