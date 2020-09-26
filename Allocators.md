In a nutshell, _allocators_ are procedures that are both [leakproof](Leakproof) and only accept `const` arguments. Their significance to the compiler is that any store that is returned is guaranteed to be either `const` or unshared. This enables the compiler eliminate superfluous copying when it knows that it has the only copy.

Allocators are closely related to finesses. All finesses are allocators, by definition. But allocators can return mutable store whereas a finesse cannot. 

## Example

```
[allocator]
def pairOfRefs( const x, const y ):
    tuple( ref( x ), ref( y ) )
end
```

## No Obligation

Allocators are not obliged to allocate new store, although typically they will be a finesse or even a function if they don't.

```
[allocator]
def reallyAFunction( const x ):
     x
end
```

