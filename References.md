A reference is an object with a single value, created using the `Ref` constructor and whose contents are accessed using the postfix `!` operator. Updating the contents of a Ref object needs the structure updating operator `<--` because the simple assignment operator `<-` only works on variables.

```
x := Ref( "Hello world" )
println( x! )
### Prints: Hello world
x! <-- "Bye for now"
println( x! )
### Prints: Bye for now
```