## Recursive Descent Parsing (with Precedence)

The syntax is suitable for a style of parsing called recursive descent and some details are outlined here. The idea is that we drive the main expression parser from a table that maps syntax-words into mini-parsers. Each mini-parser is a function that consumes tokens from a (peekable) token-generator to return a code-tree at a given precedence level. The parser itself 

Here's the basic structure of a recursive descent parser that includes precedence:

```python
def readExpression( prec, source ):
    token = source.peek()
    if token:
        if token.isPostfixer():
            raise Exception( f'Unexpected token in bagging area: {token}' )
        else:
            source.pop()
            if token.isPrefixer():
                sofar = token.runPrefixMiniParser( source )
            else:
                sofar = token.toCodeTree()
            while True:
                token = source.peek()
                if not token: break
                if not token.isPostfixer(): break
                p = token.precedence()
                if not p >= prec: break
                source.pop()
                sofar = token.runPostfixMiniParser( p, sofar, source )
            return sofar
    else:
        raise Exception( 'Unexpected end of input' )
```

We can show this working on the expression `a * b + c * d` if we hard-code the token-source as follows:

```python
class TokenSource:

  def __init__( self ):
    self.tokens = [ Token( t ) for t in 'a * b + c * d'.split() ]

  def peek( self ):
    return self.tokens[0] if self.tokens else None

  def pop( self ):
    self.tokens = self.tokens[1:]
```

We will need to set up the mini-parsers. In practice we would make tokens a class whose methods did the table look-up. But we'll just hard-code everything here.
```python
class Token:

    def __init__( self, token_text ):
        self._token = token_text

    def isPrefixer( self ):
      return False

    def isPostfixer( self ):
      return self._token in '*+'

    def toCodeTree( self ):
      return dict( id=self._token )

    def runPrefixMiniParser( self, src ):
      raise Exception('No')

    def runPostfixMiniParser( self, prec, sofar, src ):
      return dict( call=self._token, lhs=sofar, rhs=readExpression(prec, src) )

    def precedence(self):
      if self._token == '+':
        return 30
      elif self._token == '*':
        return 60
      else:
        return 10
```

You can now test it out like this:
```python
steve% python3 -i test.py 
>>> readExpression(10,TokenSource())
{'kind': 'call', 'name': '+', 'lhs': {'kind': 'call', 'name': '*', 'lhs': {'id': 'a'}, 'rhs': {'id': 'b'}}, 'rhs': {'kind': 'call', 'name': '*', 'lhs': {'id': 'c'}, 'rhs': {'id': 'd'}}}
>>> 
```

