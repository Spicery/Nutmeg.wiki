## Hybrid Mode - def-function

A key design objective is to support a coding style that is halfway between functional and imperative. It is defined as functional-on-the-outside but imperative-on-the-inside. In other words, in the body of a hybrid-definition we can use some imperative programming features but they are encapsulated so that you can treat the result as purely functional.

For example, we can write the classic iterative version of factorial as follows. This motivates the design of the local assignment operator `<-` to only be allowed on non-captured local variables.
```
def-function factorial( n ):
    var sofar = 1
    for n in [ 2 ... n ]:
        sofar <- sofar * n
    end
    sofar
end
```



