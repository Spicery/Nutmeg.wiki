# Introducing Modifiers

In Nutmeg there are three visibility modifiers: `private`, `public` and `common`. These can only be used in certain scopes in Nutmeg:

- In the top-level declarations of files
- Class declarations, and
- Let-expressions

The visibility rules that apply are:

* Any variable declared as `private` is entirely local to that scope, as you might expect. 
* Variables declared as `public` or `common` are visible outside that scope, as if they were declared in the parent scope. 
* And variables declared as `common` cannot directly reference `private` variables. This is a modifier that is unique to Nutmug that is mainly useful when defining classes.

In order to apply one of these modifiers to a variable, simply place it immediately before the variable name being defined or, alternatively, annotate the definition with the marker `@private`, `@public` or `@common`.

## Examples
 
For example you could use this to write a definition for `height` but conceals the internal variables `height_in_feet` and `feet_to_cm`. (Note that `private` is the default inside a `let` expression.)

```
let
    height_in_feet := 6
    feet_to_cm := 12 * 2.54
    public height := height_in_feet * feet_to_cm 
end
```

You can also use this in the top-level of a file to conceal a helper function. This example shows the use of the `@private` annotation:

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

# Nested Scopes

One obvious question arises: what happens when you nest these scopes? For example, suppose you write at the top-level of a file the following:

```
let
    public factorial := fact(% ?, 1 %)

    function fact( n, sofar ):
        if n <= 1:
            sofar
        else:
            fact( n-1, n*sofar )
        endif
    endfunction
end
```

Clearly we expect the `factorial` function to be visible throughout the file. But is it actually exported? This depends on what modifier is applied to the variables of a block. In this case, the `factorial` variable is given the default of the top-level - namely `public` - so it is exported!

## Overriding the Default

What if we did not want `factorial` to be exported but only visible in the file? In that case we can override the default by applying a modifier to the whole block. In this case we would write:

```
private let
    public factorial := fact(% ?, 1 %)

    function fact( n, sofar ):
        if n <= 1:
            sofar
        else:
            fact( n-1, n*sofar )
        endif
    endfunction
end
```

# The Common Modifier





