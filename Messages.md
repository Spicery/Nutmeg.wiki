Nutmeg provides [Actor-style](https://en.wikipedia.org/wiki/Actor_model) asynchronous message-passing. Messages can be thought of as deferred method-calls that are queued on a per-receiver basis. A typical message-send looks like:

```
myobj <-< f( x, y )             # Results are discarded
(p, q) := myobj <=< f( x, y )   # Results (implicit 'futures') are bound to p, q.
```

Note that the return values from a message come back immediately, they are 'futures' or (equivalently) deferred computations. Strictly speaking these are _implicit_ futures because they can be treated exactly like the values they deliver. However, when those return values are required, the calling thread may block. Furthermore, if the message returns an unpredictable number of results the caller may block in order to determine how many results there are. 







