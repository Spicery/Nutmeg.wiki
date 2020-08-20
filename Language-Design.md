## Hybrid Function - def-function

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

Hybrid functions can also make use of stateful objects, where the methods obey the non-escape criteria. The `local` modifier requires that the variable is bound to a uniquely allocated object and can only be referenced for use in a method call, where the method call does not update any store that is not uniquely referenced from the subject (of the method).
```
def-function bubblesort( list ):
    local vector := Vector( list )
    N := vector.length
  
    # Traverse through all array elements 
    for i in [ 0 ..< N-1 ] do
        ### Here: the elements from [ N-i ..< N ] are sorted.
        for j in [ 0 ..< N-1-i ] do
            ### Here: the biggest element in the range [ 0 ... j ] is at j.
            if vector[ j ] > vector[ j+1 ] then
                vector.swap( j, j+1 )
            endif
            ### Here: the biggest element in the range [ 0 ... j+1 ] is at j + 1.
        endfor
        ### Here: the elements from [ N-(i+1) ..< N ] are sorted.
    endfor

    List( vector )
end
```


