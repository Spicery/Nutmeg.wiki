The idea behind `__GUID__` is that it is a compile-time macro that is replaced by a GUID value. The idea behind this is to make writing event handlers straightforward. e.g.

```
button.OnClick[ __GUID__ ] = lambda x: .... end
```

It should combine with `@configuration` as follows:
```
@configuration
my_guid := __GUID__
```
Which is re-written into:
```
my_guid := LoadFromConfiguration( '/path/to/my_guid', 763735786489892389 ); 
```