The resolver has the job of annotating references to identifiers with critical information. The codetree for an identifier might look something like this:

```json
{
    "kind": "id",
    "name": "myexampleid",
    "reftype": "get"        // or var or set.
}
```

## Scope