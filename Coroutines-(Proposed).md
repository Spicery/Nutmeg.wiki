The following proposal is largely based on the proven ["process"](http://www.poplog.cs.reading.ac.uk/popbook/ref/process.html) model of Pop-11, although we prefer the phrase [coroutine](https://en.wikipedia.org/wiki/Coroutine). 

A coroutine definition looks like the following:
```
@coroutine               ### Optional - the presence of a yield marks it as a coroutine.
def factorials():
    sofar := 1
    for i from 1 do
        yield( sofar )   ### Mandatory parentheses - similar to returns.
        sofar <- $$ * i
    endfor
end
```
