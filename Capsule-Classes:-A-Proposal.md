This page outlines a proposal for a compiler/runtime-enforced discipline for defining classes. Classes that obey this discipline are called capsule classes (or 'capsules') and have the attractive property that their mutable state is fully isolated from all other state. This means that capsules are an ideal basis for safe, threaded computation.

## Capsule Definitions

Like regular class definitions, capsules have fields called 'slots' that appear inside the capsule definition which are `val` (read-only) by default but may have the `var`, `val` or `const` modifiers applied. Slots may have initial values. 

Methods that appear inside the capsule may have the modifiers `private` and `public`, modifiers that may only appear in class definitions. Private methods may only be called from other private or public methods. Public methods may be called from anywhere but their inputs and outputs are restricted. The input arguments to public methods must either be `const` or an instance of the capsule class; the same condition applies to the results. Slots count as methods but instead default to `private`.

Note that methods inside the capsule that are not declare `private` or `public` are `independent`. Independent methods have no access to `private` methods - and in fact are perfectly ordinary procedures. Independence is the default. These methods are very useful for enriching the minimal interface established by the `public` methods.

### An Example of Capsule Syntax

Just to give an idea of what capsules (might) look like, here's an example that uses the proposed syntax.
```
capsule CLASSNAME:

    var slot alpha = 99         ### slots default to private
    val slot beta = MutableList()

    [private]
    def ^addItem( x ):          ### ^ is simply syntactic sugar for 'this.'
        if x > ^alpha:
            ^beta.Add( x )
        end
    end

    [public]
    def ^bumpAndAdd( n ):
        ^alpha <- ^alpha + 1
        ^addItem( n )
    end

    [independent]               ### Methods that are neither private or public faces of the class
    def ^bumpAndAddTwice( n ):  ### are independent. This is the default declaration. 
        ^bumpAndAdd( n )
        ^bumpAndAdd( n )
    end

endcapsule
```

## How Capsules Protect their State

The key principle is that all state S that is reachable from an encapsulated object E is only reachable from the outside by going through E. This is illustrated below.

![Diagram showing capsule as gatekeeper to capsule state](Capsules.png)





