In this article we walkthrough how we added the if-syntax to Nutmeg. This gives a fairly good idea of the work involved when adding a new, basic feature to the language. 

## Design

The first step is designing the new feature. There's no recipe for this except the need for writing up, which acts as an essential form of reflection. We do write up by adding a wiki page that describes the feature. So in this case I wrote a page ["If Syntax"](If-Syntax) and added the description to that. This wiki page does not have to be perfect first time, by the way, but it should certainly convey the overall idea and be substantially correct.

 * An overview of the new feature, explaining its typical use, its meaning, some examples and providing some motivation.
 * Since the `if` statement has its own feature, it should include a EBNF grammar for the feature. This should be checked using https://bottlecaps.de/rr/ui and turned into a railroad diagram. This snippet will be included into the manual page in a later step.
 * A more formal explanation of its behaviour.

## Syntax Colouring

When a new feature introduces new syntax, the VS Code syntax-colouring extension will need updating. This lives in [its own repository](https://github.com/Spicery/nutmeg-syntax-highlighter). The `if` syntax introduces the following keywords: `if`, `then`, `elseif`, `else`, `endif`. These need to be added to the [syntaxes/nutmeg.tmLanguage.json](https://github.com/Spicery/nutmeg-syntax-highlighter/blob/master/syntaxes/nutmeg.tmLanguage.json) page in the "keywords" section, highlighted below.

<pre><code>
"keywords": {
	"patterns": [{
		"name": "keyword.control.nutmeg",
		"match": "\\b(def|enddef|<b>if</b>|<b>then</b>|<b>else</b>|<b>elseif</b>|<b>endif</b>|while|for|do|endfor|return|begin|end|let|in|var)\\b"
	}]
},
</code></pre>

## Create a Feature Branch

All the other work that is required is best done in a 'feature branch'. This is a relatively short-lived branch that will contain the code changes and also the addition to the [Nutmeg in a Nutshell](https://spicery.github.io/Nutmeg/) programmer's guide.


TO BE CONTINUED ...