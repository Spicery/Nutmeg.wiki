# Example 1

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