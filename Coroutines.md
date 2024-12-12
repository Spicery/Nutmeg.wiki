Work in progress:

- `choose`/`fail` are backtracking constructs from Lisp's `AMB` / `FAIL`.
- `fail` has variants `fail if EXPR` and `fail ifnot EXPR`.
- `returns` is a way of adding a normal return value on normal exit.
- a coroutine that fails returns the unhappy result `Fail`.

```
@coroutine
def findSolution() returns (x, y):
    ### Attempt to find a valid solution using CHOICE and FAIL
    x := choose(1, 2, 3)
    y := choose(4, 5, 6)

    fail ifnot x.isValid(y)
enddef

def main():
    try solution... := findSolution():
        print("Solution found: ", solution)
    case Fail:
        print("No valid solution found")
    endtry
enddef
```