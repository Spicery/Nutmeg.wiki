The following is a quick sketch of a few initial elements of the
codetree. The JSON schema, which gives a more formal definition, can
be found in codetree.schema at the top-level of the repo.

Every node of a codetree is a JSON object with a property "element" that
tells us what type of node it is (just as that word identifies a type of
atom in normal use). I have picked the more distinctive word 'element'
as opposed to 'type' in the hope that it will cause less ambiguity when
writing documents - but it is really just a synonym for being a subtype.

## CONSTANTS 
 *	Constants uniquely have the (required) property "value".
 * 	No other element may have that property.
 *	Constants may have auxilliary properties that tell us how to 
	decode the "value" property e.g. "radix" or "format"
 * Examples 
	- { "element": "string", "value" : "hello, world!" }
	- { "element": "int", "radix": 10, "value": "727823" }
	- { "element": "date", "format": "YYYY-MM-DD", "value": "2020-06-04" }

## IDs
 *	Identifiers can be introduced (var), used for their value (get) or
	may be assigned to (set). This is described by the "reftype" property.
 * 	Examples
	 - { "element" : "id", "name" : "x", "reftype" : "get|set|var" }

## BINDING
 * 	Bindings perform a one-way pattern-matching. 
 *	Examples
	 - { "element" : "bind", "lhs" : PATTERN, "rhs" : EXPRESSION }
