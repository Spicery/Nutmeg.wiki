This page outlines a proposal for a compiler-enforced discipline for defining classes. Classes that obey this discipline are called capsule classes (or 'capsules') and have the attractive property that their mutable state is fully isolated from all other state. This means that capsules are ideal units for safe, threaded computation.

## Capsule Definitions

Like regular class definitions, capsules have fields called `slot`s that appear inside the capsule definition which are `val` (read-only) by default but may have the `var` or `const` modifiers applied. Slots always have initial values.

TO BE CONTINUED

```
capsule CLASSNAME:
    var slot alpha = 99
    val slot beta = MutableList()
endcapsule
```
