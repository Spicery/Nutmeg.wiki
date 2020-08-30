In reverse chronological order:

-----------
**30 Aug 2020:**
* Modifiers `var`, `val` and `const` adopted meaning re-assignable, single-assignment, single-assignment-to-immutable value.
  * `var x` means `x` can be reassigned after the initial binding
  * `val y` means `y` cannot be reassigned after the initial binding but may be bound to any kind of value
  * `const z` means `z` cannot be assigned after the initial binding and may only be bound to immutable* values
* The default is `const` in functions and `val` in procedures and finesses.

-----------
**24 Aug 2020:**
* `private` modifier introduced along with `block` scope.
* `class ... endclass` is implicitly a block scope.
