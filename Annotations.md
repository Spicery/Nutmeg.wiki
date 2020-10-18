## Overview

Annotations are additional information or modifications applied to a variable that typically conveys the intent of the coder for how that variable is to be used. You can stack as many annotations as you like in front of a variable declaration. e.g.
```
@clean 
@const(in) 
@leakproof
def add1( n ): n + 1 enddef
```
At this time there is no support for adding user annotations. This would count as a user-defined language extension, which is a planned feature. 

## List of Annotations
* [@allocator](Allocators)
* [@clean](Clean)
* [@finesse](Finesses)
* [@function](Functions)
* [@leakproof](Leakproof)
* @const(in), @const(out), @const
* @val(in), @val(out), @val


## Fundamental Annotations

* @clean
* @leakproof
* @const(in), @const(out), @const
* @val(in), @val(out), @val


Procedures fall into a rough hierarchy of function-ness in Nutmeg:

 1. General procedures that can do anything - just called procedures
 1. Allocators that can only use side-effects on local store and only take `const` inputs
 1. Clean procedures that can't use side effects but can only call cleans, finesses or functions - called clean procedures or 'cleans'
 1. Finesses that only accept and return `const` values and can only call other finesses or functions
 1. Functions that only accept and return `const` values, can't use side-effects and can only call other finesses or functions

They are related by which properties they have from
 * Side-effect free: @clean - clean procedures and functions
 * Leakproof: @leakproof - finesses, allocators and functions
 * const inputs: @const(in) - finesses, allocators and functions
 * const outputs: @const(out) - finesses and functions

![Venn diagram of annotations](Annotations.png)