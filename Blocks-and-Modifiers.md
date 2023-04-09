There are many situations where it is convenient to introduce local variables or local function definitions that are only visible to a small section of a program or _scope_. In Nutmeg, many constructs implicitly introduce new scopes. For example, every construct that has a starting-keyword and an ending keyword introduces a scope. The rules of Nutmeg (as for many other languages) ensure that scopes are lexically nested; you cannot have two scopes that overlap unless one is entirely contained by the other.


