Block scopes are special scopes where the modifiers `private`, `public` and `common` can be used. The most straightforward block scope in Nutmeg is introduced with the `block` ... `endblock` syntax. Between the block/endblock pair:

* Any variable declared as `private` is entirely local to that scope, as you might expect.
* Variables declared as `public` or `common` are visible outside that scope, as if they were declared in the parent scope. This is the default scope of any variable that does not have an explicit modifier.
* And variables declared as `common` cannot directly reference `private` variables. This is a modifier that is unique to Nutmug that is mainly useful when defining classes.

Variables visibility can be modified either by adding `private`/`public`/`common` in front of the name being defined _or_ by the whole declaration being annotated as `@private`/`@public`/`@common`.

# block/endblock

The block/endblock form is most useful for defining some functions whilst hiding some auxiliary variables. For example:

```
    block
        private x := ref(initial)
        public countup := fun(): x!, x! <-- $$ + 1 end
    endblock
```

Within block scopes, you may use `let` as a synonym for private. So the above code can be written more tersely like this:

```
    block
        let x := ref(initial)
        countup := fun(): x!, x! <-- $$ + 1 end
    end
```

# Files as block scopes 

There are a couple of other block scopes in Nutmeg. Each compiled file forms a block scope with public default. This means it is possible to have private top-level definitions that are hidden from the rest of the program. e.g.

```
def factorial( n ):
    fact( n, 1 )
enddef

@private
def fact( n, sofar ) =>>
    if n <= 1:
        sofar
    else:
        fact( n-1, b=n*sofar )
    endif
enddef
```

Note that the default visibility for files is `public`.

# Classes as Block Scope

Class definitions also introduce block scopes with a default of `public`. 

# Nesting Block Scopes
