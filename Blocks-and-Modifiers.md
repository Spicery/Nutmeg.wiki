Block scopes are special scopes where the modifiers `private`, `public` and `common` can be used. The most straightforward block scope in Nutmeg is introduced with the `block` ... `endblock` syntax. Between the block/endblock pair:

* Any variable declared as `private` is entirely local to that scope, as you might expect.
* Variables declared as `public` or `common` are visible outside that scope, as if they were declared in the parent scope.
* Variable declared as `common` cannot directly reference `private` variables, which is a rule that is special to Nutmeg.

The block/endblock form is most useful for defining some functions whilst hiding some auxiliary variables. For example:

```
    block
        x := ref(initial)
        countup := fun(): x!, x! <-- $$ + 1 end
    endblock
```


