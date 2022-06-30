To be completed 

```
\( EXPRESSION )               # A future that when forced (implicitly) must yield a single value.
PATTERN :=\( EXPRESSION )     # Binds the variables of the pattern to futures, which when forced evaluate the single-valued expression.
PATTERN :=\\( EXPRESSION )    # Binds the variables of the pattern to futures, which when forced evaluate the potentially multi-valued expression.
```