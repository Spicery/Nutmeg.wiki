Nutmeg provides [Actor-style](https://en.wikipedia.org/wiki/Actor_model) asynchronous message-passing. Messages can be thought of as deferred method-calls that are queued on a per-receiver basis. Every object potentially has a queue and thread associated with it! Of course these are generated on-demand so that the programmer does not have to worry about them.

A typical message-send looks like:

```
(a, b) := send myobj.f( x, y ) end               # PATTERN := send DOT_APPLY end
send myobj.f( x, y ) case PATTERN: EXPR endsend  # Binds the variables to future values using switch-like syntax
send myobj.f( x, y ):: _ end                     # Returns a single future, using a pattern expression
send myobj.f( x, y );; end                       # Does not return any values, using returned-values erasure
myobj.$f( x, y )                                 # Shortcut version for erasing/ignoring returned-values
send myobj.f( x, y ):: ... end                   # Returns multiple values, which may be futures, using a pattern
                                                 # n.b. this form may cause the caller to block until the number of results can be determined.
```

Note that the return values from a message are generated immediately, they are [futures](https://en.wikipedia.org/wiki/Futures_and_promises) or (equivalently) deferred computations. Strictly speaking these are _implicit_ futures because they can be treated exactly like the values they deliver. However, when those return values are required, the calling thread may block. Furthermore, if the message returns an unpredictable number of results the caller may immediately block in order to determine how many results there are. 







