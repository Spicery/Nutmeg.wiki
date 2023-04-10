Block scopes are special scopes where the modifiers `private`, `public` and `common` can be used. The most straightforward block scope in Nutmeg is introduced with the `block` ... `endblock` syntax. Between the block/endblock pair:

* Any variable declared as `private` is entirely local to that scope, as you might expect.
* Variables declared as `public` or `common` are visible outside that scope, as if they were declared in the parent scope. 
* And, special to Nutmeg, variables declared as `common` cannot directly reference `private` variables. These are mainly useful when defining classes, as we will see.

Variables visibility can be modified either by adding `private`/`public`/`common` in front of the name being defined _or_ by the whole declaration being annotated as `@private`/`@public`/`@common`.

# block/endblock

The block/endblock form is most useful for defining some functions whilst hiding some auxiliary variables. For example:

```
    block
        private x := ref(initial)
        public countup := fun(): x!, x! <-- $$ + 1 end
    endblock
```

If there is no modifier then the compiler will assume `private` - although that can be flipped by marking the block explicitly as `public` (or `common`). e.g.

```
    public block
        private x := ref(initial)
        countup := fun(): x!, x! <-- $$ + 1 end    ### Defaults to public.
    endblock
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

# Classes as Block Scope

Class definitions also introduce block scopes, again with a default of public. 

# Nesting Block Scopes
