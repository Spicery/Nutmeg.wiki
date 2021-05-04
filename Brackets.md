### Positionally Indexed

| Brackets   | Constructor | Data-type              |
| :--------- | :---------- | :--------------------- |
| [! x, y !] | Tuple       | tuple (long form only) |
| [ x, y ]   | Vector      | vector (short)         |
| [% x, y %] | List        | list (long form only)  |
| [: x, y :] | Stream      | stream (long only)     |


#### Mnemonics
* ! = exclamation is made from stroke+dot, which are different kinds of mark, like the different types in a tuple.
* % = two things linked by a slash, for a linked list
* : = one-dot-after-another, like a stream


### Key-Indexed

| Brackets           | Constructor | Data-type      |
| :----------------- | :---------- | :------------- |
| { a:x, b:y }       | Record      | record (short) |
| { a=x, b=y }       | Record      | record (long)  |
| { a => x, b => y } | Map         | map (short)    |
| {? x, y ?}         | Set         | set (long)     |


#### Mnemonics
* ? = are you in or out of the set?