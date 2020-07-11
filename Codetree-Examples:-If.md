# Example 1

**Nutmeg**:
```
if x then "yes" else "no" endif
```

**JSON**:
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