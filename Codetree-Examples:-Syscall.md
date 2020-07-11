# Example 1

**Nutmeg**:
```
x + y
```

**JSON**:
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

# Example 2

**Nutmeg**:
```
x * y + 1
```

**JSON**:
```json
{
    "comment": "x * y + 1",
    "kind": "syscall",
    "name": "+",
    "arguments": [
        {
            "comment": "x * y",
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
        },
        {
            "comment": "1",
            "kind": "int",
            "value": "1"
        }
    ]
}
```