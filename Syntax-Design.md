# Outline of Concepts

* We can parse a standalone Nutmeg source file without reference to any other file.
* As a basic guide we tend to borrow syntax from our key influences, which are Pop-11, Python, and Java. 
  - We aim to only invent syntax when there's no good precursor syntax in our influencing sources.
* There are two main syntactic categories **Expressions** and **Statements**.
* Statements and expressions can be mutually nested, so there is no deep division between the two categories.
* We prefer the 'outfix' syntax of Pop-11 for 'bigger' syntax such as conditionals, loops etc.
  - Because these are expressions in Nutmeg, outfix-design helps avoids unpleasant syntactic ambiguity.
  - It also helps establish good layout for learners.
* We do not need compound-statements ('braces').
  - Because all contexts that support statements allow for a series of statements.
  - If you need to convert a statement into an expression, you can use a `let` form.
* We do not _require_ a statement terminator (semi-colon) but allow newlines to play that role.
  - A newline implies termination when a semi-colon would be legal _and_ 
  - The next token cannot not be a continuation.
* Terse alternatives
  - With interactive scripting in mind we allow the verbose outfix syntax to be shortened
  - We allow `end` as an all-purpose closer e.g. `end` instead of `endswitch`
  - We allow `:` as an all-purpose alternative to `then` or `do`
  - And we also allow `:` to appear after any outfix keyword e.g. `else` as well as `then` and `do`

## About 'Outfix' Syntax

The phrase 'outfix' syntax here is used to describe syntactic features that start and end with distinctive keywords. In the below example, `if` starts the expression and finishes with `endif`. Internal expressions and statements are not allowed to be adjacent but are always separated by reserved words. In this case the two parts are separated by the word `then`.
```
if EXPRESSION then STATEMENTS endif
```
Outfix syntax makes expressions easy to read, layout and provides syntactic redundancy that makes error checking and reporting easier. The main downside is that it requires a bit more typing. 
