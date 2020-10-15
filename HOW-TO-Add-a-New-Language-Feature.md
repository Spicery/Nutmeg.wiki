In this article we walkthrough how we added the if-syntax to Nutmeg. This gives a fairly good idea of the work involved when adding a new, basic feature to the language. 

## Design

The first step is designing the new feature. There's no recipe for this except the need for writing up, which acts as an essential form of reflection. We do write up by adding a wiki page that describes the feature. So in this case I wrote a page ["If Syntax"](If-Syntax) and added the description to that. This wiki page does not have to be perfect first time, by the way, but it should certainly convey the overall idea and be substantially correct.

 * An overview of the new feature, explaining its typical use, its meaning, some examples and providing some motivation.
 * Since the `if` statement has its own feature, it should include a EBNF grammar for the feature. This should be checked using https://bottlecaps.de/rr/ui and turned into a railroad diagram. This snippet will be included into the manual page in a later step.
 * A more formal explanation of its behaviour.

TO BE CONTINUED