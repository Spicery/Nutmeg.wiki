The idea behind `__GUID__` is that it is a compile-time macro that is replaced by a GUID value. The idea behind this is to make writing event handlers straightforward. e.g.

```
button.OnClick[ __GUID__ ] = lambda x: .... end
```

It should combine with `@resource` as follows:
```
@resource
my_guid := __GUID__
```
Which is re-written into:
```
my_guid := LoadResource( '/path/to/my_guid', 763735786489892389 ); 
```