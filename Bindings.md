In Nutmeg, whenever a variable is introduced it is simultaneously given its first value. We call this event a _binding_ of the variable to the value rather than and assignment. A binding cannot alter the value of a variable because (conceptually) creates the variable.

```
### This binds the new variable 'myshorts' to the string "eaten".
myshorts := "eaten"
```

In contrast to bindings, assignments change the value of variables. Nutmeg uses completely different symbols for assignment to emphasise the difference from bindings. Bindings are considered part of functional programming but assignments are not. This is because bindings cannot alter the truth of any previously true statement about the runtime but assignments can.