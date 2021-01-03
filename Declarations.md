Nutmeg directly supports three different ways to declare variables, as `var`, `val` or `const`. 

```
var x := 0      ### Unrestricted
val y := 1      ### Not-assignable, read-only - default!
const z := 2    ### Only binds to const (recursively immutable) values
```

The `var` keyword is required if you want to assign to a variable using. As you may have guessed, `var` is short for 'variable'. Perhaps surprisingly loop variables do not need to be var-declared because each time around a loop you get a new variable (i.e. [bound not assigned](Bindings)).

The `val` keyword restricts the new variable to be read-only. Any attempts to assign to the variable will generate a compiler error. This is the default declaration when there is no explicit declaration. This is because we believe that using a variable is unremarkable in contrast to assignment, which is an important implementation decision that readers should have their attention drawn to. The `val` keyword is short for 'value' because these variables cannot change their value.

The `const` keyword goes even further. Not only can it not be assigned to, the new variable can only be bound to values that are immutable all the way down. In other words, any reference you can reach from a const value is guaranteed to also be immutable. This is a vital property that functional programming enjoys and Nutmeg aims to fully support functional programming. In practical terms, such fully-immutable values allow for completely unrestricted store sharing (aliasing) without complications.

If you are writing a lot of pure functions, it is tedious to keep writing `const` in front of every variable declaration. So Nutmeg allows you to define functions with an alternative syntax `function` rather than `def`. The only difference is that the all declarations inside a `function` are treated as `const`. 

```
function f( x ) =>> 
    x + 1           ### f and x are both consts
endfunction   
```

It is worth being aware that crossing from imperative to functional code may require the compiler to plant immutability checks. These are a small overhead and rarely a concern.



