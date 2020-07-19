The resolver has the job of annotating references to identifiers with critical information. The codetree for an identifier might look something like this:

```json
{
    "kind": "id",
    "name": "myexampleid",
    "reftype": "get"
}
```

The resolver will add extra fields to this to describe the scope, the protection level and whether this is the last reference. These are described in more detail below.

## Scope

TO BE COMPLETED