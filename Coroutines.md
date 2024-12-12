Work in progress:

```
@coroutine
def findSolution():
    ### Attempt to find a valid solution using CHOICE and FAIL
    x := choose(1, 2, 3)
    y := choose(4, 5, 6)

    if x.isValid(y):
        (x, y)
    else:
        fail()  ### Causes an unhappy return tagged as a Fail
    endif
enddef

def main():
    try solution... := findSolution():
        print("Solution found: ", solution)
    catch Fail :
        print("No valid solution found")
    endtry
enddef
```