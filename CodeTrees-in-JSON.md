The following is a quick sketch of a few initial types of the
codetree. The code-tree refers to a whole collection of nodes,
each node being a codelet. The JSON schema, which gives a more 
formal definition, and can be found in codetree.schema at the 
top-level of the repo.

Every codelet of a codetree is a JSON object with a property "kind" that
tells us what type of node it is . We have picked the more distinctive word 
'kind' as opposed to 'type' in the hope that it will cause less ambiguity 
when writing documents. However it is really a synonym for being a subtype.

## All
 *  Every codelet has a (required) property "kind".

## Literal Constants 
 *	Constants uniquely have the (required) property "value".
 * 	No other codelet may have that property.
 *	Constants may have auxilliary properties that tell us how to 
	decode the "value" property e.g. "radix" or "format"
 * Examples 
	- `{ "kind": "string", "value" : "hello, world!" }`
	- `{ "kind": "int", "radix": 10, "value": "727823" }`
	- `{ "kind": "date", "format": "YYYY-MM-DD", "value": "2020-06-04" }`

## Identifiers (IDs)
 *	Identifiers can be introduced (var), used for their value (get) or
	may be assigned to (set). This is described by the "reftype" property.
 * 	Examples
	 - `{ "kind" : "id", "name" : "x", "reftype" : "get|set|var" }`

## Binding
 * 	Bindings perform a one-way pattern-matching. 
 *	Examples
	 - `{ "kind" : "bind", "lhs" : PATTERN, "rhs" : EXPRESSION }`

## If

* If-expressions are an array of TEST-ACTION pairs followed by a default ELSE action, where the actions are statements.
* Statements are represented as an array of expressions - as there's no distinction between a single statement and an expression at the syntactic level.
* Example
  - `{ "kind":"if", "testactions": [ [ {"kind":"bool", "value":"true"}, {"kind":"string", "value":"yes"} ] ], "else": {"kind":"string", "value":"yes"} }`
  - See [Extended Example](https://github.com/Spicery/Nutmeg/wiki/Extended-Examples:-If)
### if - Extended Example

```
if x then "yes" else "no" endif
```

```json
{
    "kind": "if",
    "testactions": [
        [
            {
                "kind": "id",
                "name": "x",

            },
            {
                "kind": "string",
                "value": "yes",
                "reftype": "get"
            }
        ]
    ],
    "else": {
        "kind": "string",
        "value": "yes"
    }
}
```

## Let

 * Let-expressions have an upper half that introduces bindings (typically) and then a lower half that has a series of statements.
 * Statements are represented by an array e.g. [ {"kind":"binding", "lhs": {"kind":"id", "name":"x", "reftype": "var"}, "rhs": {"kind":"null"} } ]
 * Examples
   - `{ "kind": "let", "top": STATEMENTS, "bottom": STATEMENTS }`

### Let - Extended Example

```
let x := 1;
    y := 2
in
    x + y;   ### With optional terminating semi-colon
endlet
```

```json
{
    "kind": "let",
    "top": [
        {
            "kind": "binding",
            "lhs": {
                "kind": "id",
                "name": "x",
                "reftype": "var"
            },
            "rhs": {
                "kind": "int",
                "value": "1"
            }
        },
        {
            "kind": "binding",
            "lhs": {
                "kind": "id",
                "name": "y",
                "reftype": "var"
            },
            "rhs": {
                "kind": "int",
                "value": "2"
            }
        }
    ],
    "bottom": [
        {
            "kind": "syscall",
            "name": "+",
            "arguments": [
                {
                    "kind": "id",
                    "name": "x",
                    "reftype": "get"
                },
                {
                    "kind": "id",
                    "name": "y",
                    "reftype": "get"
                }
            ]
        }
    ]
}
```

## System Call (kind: syscall)

* Used to represent calls to built-in functions
* Examples
  - `{"kind": "syscall", "name": "currentDirectory", "arguments: [] }`

### System Call - Extended Example
```json
{
    "kind": "syscall",
    "name": "+",
    "arguments": [
        {
            "kind": "id",
            "name": "x",
            "reftype": "get"
        },
        {
            "kind": "id",
            "name": "y",
            "reftype": "get"
        }
    ]
}
```

## Function Objects

* Used to represent (user-defined) functions and methods.
* They have the required property of "parameters", which should be a list of patterns (ids).
* And the required property "body", which is the code that should be executed.
* The compilation process will add two fields "nargs" (number of arguments) and "nlocals" (number of locals), which determine how many values are popped off the value stack and into the first slots of the call-frame and how big the call-frame is.

### Function Object - Extended Example

```json
{
    "comment": "fn x: x + 1 end",
    "kind": "function",
    "parameters": [
        {
            "kind": "id",
            "name": "x",
            "reftype": "var"
        }
    ],
    "body": {
        "kind": "syscall",
        "name": "+",
        "arguments": [
            {
                "kind": "id",
                "name": "x",
                "reftype": "get"
            },
            {
                "kind": "int",
                "value": "1"
            }
        ]
    }
}
```

