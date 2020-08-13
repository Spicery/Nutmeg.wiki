# Example 1

**Nutmeg**:
```
if x then "yes" else "no" endif
```

**JSON**:
```json
{
    "kind": "if",
    "iftest": {
        "kind": "id",
        "name": "x"
    },
    "ifso":{
        "kind": "string",
        "value": "yes",
        "reftype": "get"
    },
    "ifnot": {
        "kind": "string",
        "value": "no"
    }
}
```