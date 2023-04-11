In Nutmeg there are three visibility modifiers: `private`, `public` and `common`. These can only be used in certain places in Nutmeg:

- In the top-level declarations of files
- Class declarations, and
- Let-expressions

The visibility rules that apply are:

* Any variable declared as `private` is entirely local to that scope, as you might expect. 
* Variables declared as `public` or `common` are visible outside that scope, as if they were declared in the parent scope. 
* And variables declared as `common` cannot directly reference `private` variables. This is a modifier that is unique to Nutmug that is mainly useful when defining classes.

In order to apply one of these markers to a variable, simply place it immediately before the variable name being defined or, alternatively, annotate the definition with the marker `@private`, `@public` or `@common`. For example you could use this to write a definition for `height` but conceals the internal variables `height_in_feet` and `feet_to_cm`. (Note that `private` is the default inside a `let` expression.)

```
let
    height_in_feet := 6
    feet_to_cm := 12 * 2.54
    public height := height_in_feet * feet_to_cm 
end
```

You can also use this in the top-level of a file to conceal a helper function. In this example we use the `@private` annotation rather than the `private` modifier, which has the same effect.

```
def factorial( n ):
    fact( n, 1 )
enddef

@private
function fact( n, sofar ):
    if n <= 1:
        sofar
    else:
        fact( n-1, n*sofar )
    endif
endfunction
```





