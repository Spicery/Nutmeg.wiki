## Literal (Short) Strings

Literal strings in Nutmeg can be single-quoted or double-quoted, following the convention established by language such as Python and JavaScript. This redundant syntax is somewhat wasteful but does make strings that involve quotes easier to read. Literal strings correspond to immutable objects at runtime. Strings can be arbitrarily long but occupy a single line (no unescaped newlines or returns).

The backslash (`/`) character is used to escape characters that would otherwise be awkward to write. Nutmeg includes four escaping conventions: single character escapes, Unicode escapes, [HTML character entity](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references) escapes, and [HTML numerical character](https://en.wikipedia.org/wiki/Numeric_character_reference) escapes.

### Short Escapes

Nutmeg supports the following single character escapes, which will be familiar from languages like C, JavaScript, C# etc



### HTML Character Entity Reference Escapes

### HTML Numerical Character Reference Escapes

## Raw Strings



## Long Strings

Literal Long-Strings are a planned feature for a future release. 

## Semantics

## See Also

* [Characters](Characters)
* [Symbols](Symbols)