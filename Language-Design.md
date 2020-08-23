## Overview

* Nutmeg is intended to help teach the core ideas of functional programming to people familiar with procedural programming via side-by-side detailed comparisons of functional and procedural programming.
* In contrast to other cross-paradigm languages, the purity of Nutmeg functions is enforced and laziness is the default.
* It also introduces the [finesse](Finesse), which teaches how to program procedurally with many of the benefits of the functional style.

## Procedures

Nutmeg procedures provide unrestricted access to the full range of features of the language. 

```
def hello( name ) =>>
    println( 'Hello, ', name )
enddef
```

The conceit of functional programming is that unrestricted access is difficult to rigorously control and makes it impractical to reason about behaviour and that the cure is a radical return to our mathematical roots. 

## Functions

Nutmeg provides support for defining pure functions out of the box. Pure functions have immutable inputs and return immutable outputs, cannot mutate existing store and cannot use procedural I/O. Functions are lazy by default, although this can be overridden.

```
function nfib( n ) =>>
    if n <= 1 then
        1
    else
        nfib( n - 1 ) + nfib( n - 2 ) + 1
    endif
endfunction
```



## Finesses - Hybrid Functions

A key design objective of Nutmeg is to support a coding style that is halfway between functional and imperative. It is defined as functional-on-the-outside but imperative-on-the-inside. In other words, in the body of a hybrid-definition, or [_finesse_](Finesse), we can use some imperative programming features but they are encapsulated so that you can treat the result as purely functional.

For example, we can write the classic iterative version of factorial as follows. (Incidentally, this motivates the design of the local assignment operator `<-` to only be allowed on non-captured local variables.)
```
@[finesse]
def factorial( n ) =>>
    var sofar = 1
    for n in [ 2 ... n ]:
        sofar <- sofar * n
    endfor
    sofar
end
```

Finesses can also make use of stateful objects, as long as the objects stay 'inside' the dynamic scope of an invocation of the finesse. Only immutable objects can be passed in and out of a finesse.
```
@[finesse]                             ### Finesses are declared by an attribute, syntax TBD.
def bubblesort( list ) =>>
    vector := MutableList( **list )    ### **x means all the values of x, syntax TBD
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


