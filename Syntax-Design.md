# Outline of Concepts

* We can parse a standalone Nutmeg source file without reference to any other file.
* As a basic guide we tend to borrow syntax from our key influences, which are Pop-11, Python, and Java. 
  - We aim to only invent syntax when there's no good precursor syntax in our influencing sources.
* There are two main syntactic categories **Expressions** and **Statements**.
* Statements and expressions can be mutually nested, so there is no deep division between the two categories.
* We prefer the 'outfix' syntax of Pop-11 for 'bigger' syntax such as conditionals, loops etc.
  - Because these are expressions in Nutmeg, outfix-design helps avoids unpleasant syntactic ambiguity.
  - It also helps establish good layout for learners.
* We do not need compound-statements ('braces').
  - Because all contexts that support statements allow for a series of statements.
  - If you need to convert a statement into an expression, you can use a `let` form.
* We do not _require_ a statement terminator (semi-colon) but allow newlines to play that role.
  - A newline implies termination when a semi-colon would be legal _and_ 
  - The next token cannot not be a continuation.

## Tokens

Tokens fall into the following categories:

  - literal constants e.g. `"foo"`, `123.7`
  - identifiers e.g. `x`, `the_bad_play`, `Oboe`
  - syntax-word e.g. `if`, `+`, `endfor`, `)`, `]`, `then`
  - punctuation e.g. `)`, `]`, `endif`, `then`, `do`

Syntax-words are responsible for giving shape to the features of the language. They come in two flavours, prefixers and postfixers. Normally these are completely distinct but there are some rare tokens (e.g. `(`) that are both. Each syntax-word is associated with a grammar rule.

  - prefixers e.g. `if`, `[`, `let`, `(`
  - postfixers e.g. `+`, `*`, `,`, `(`

Postfixer-words have numerical precedences, which conventionally have a fixed range (e.g. 0 to 100). These are used to determine binding. Higher precedences bind more tightly and, by convention, the precedence of general expressions is a fixed value (e.g. 10). For example, the `+` token might have a precedence of (say) 30 and `*` might have a precedence of (say) 60. This would mean that in the expression `a * b + c` the parser will group it the way we want as `(a * b) + c`.

## Outfix Syntax

The phrase 'outfix' syntax here is used to describe syntactic features that start and end with distinctive keywords. In the below example, `if` is a prefixer and `then` and `endif` are punctuation. 
```
if EXPRESSION then STATEMENTS endif
```

## Recursive Descent Parsing and Precedence

The syntax is suitable for a style of parsing called recursive descent and some details are outlined here. The idea is that we drive the main expression parser from a table that maps syntax-words into mini-parsers. Each mini-parser is a function that consumes tokens from a (peekable) token-generator to return a code-tree at a given precedence level. The parser itself 

Here's the basic structure of a recursive descent parser.

```python
def readExpression( prec, source ):
    token = source.peek()
    if token:
        if isPostfixer( token ):
            raise Exception( f'Unexpected token in bagging area: {token}' )
        else:
            source.pop()
            if isPrefixer( token ):
                sofar = getPrefixMiniParser( token )( source )
            else:
                sofar = toCodeTree( token )
            while True:
                token = source.peek()
                if token and isPostfixer( token ) and precedence( token ) >= prec:
                    source.pop()
                    sofar = getPostfixMiniParser( token )( sofar, precedence( token ), source )
                else:
                    break
            return sofar
    else:
        raise Exception( 'Unexpected end of input' )
```

We can show this working on the expression `a * b + c * d` if we simulate the token-source as follows:

```python
class TokenSource:
  def __init__( self ):
    self.tokens = 'a * b + c * d'.split()
  def peek( self ):
    return self.tokens[0] if self.tokens else None
  def pop( self ):
    self.tokens = self.tokens[1:]
```

We will need to set up the mini-parsers:
```python
def isPrefixer(token):
  return False

def isPostfixer(token):
  return token in '*+'

def toCodeTree(token):
  return dict( id=token )

def getPrefixMiniParser(token):
  raise Exception('No')

def getPostfixMiniParser(token):
  return lambda sofar, prec, src: dict( token=token, lhs=sofar, rhs=readExpression(prec, src) )

def precedence(token):
  if token == '+':
    return 30
  elif token == '*':
    return 60
  else:
    return 10
```

