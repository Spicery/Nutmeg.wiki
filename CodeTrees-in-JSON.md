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
	- { "kind": "string", "value" : "hello, world!" }
	- { "kind": "int", "radix": 10, "value": "727823" }
	- { "kind": "date", "format": "YYYY-MM-DD", "value": "2020-06-04" }

## Identifiers (IDs)
 *	Identifiers can be introduced (var), used for their value (get) or
	may be assigned to (set). This is described by the "reftype" property.
 * 	Examples
	 - { "kind" : "id", "name" : "x", "reftype" : "get|set|var" }

## Binding
 * 	Bindings perform a one-way pattern-matching. 
 *	Examples
	 - { "kind" : "bind", "lhs" : PATTERN, "rhs" : EXPRESSION }
