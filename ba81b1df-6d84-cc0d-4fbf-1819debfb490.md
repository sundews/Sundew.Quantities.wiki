# BaseExpressionVisitor.Parenthesis Method 
 

Visits a <a href="3e67f7fc-8c56-cae7-ea0d-cf247f8feafd">ParenthesisExpression</a>.

**Namespace:**&nbsp;<a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void Parenthesis(
	ParenthesisExpression parenthesisExpression,
	Reference<Expression> currentResult
)
```

**C#**<br />
``` C#
public void Parenthesis(
	ParenthesisExpression parenthesisExpression,
	Reference<Expression> currentResult
)
```

**VB**<br />
``` VB
Public Sub Parenthesis ( 
	parenthesisExpression As ParenthesisExpression,
	currentResult As Reference(Of Expression)
)
```

**VB**<br />
``` VB
Public Sub Parenthesis ( 
	parenthesisExpression As ParenthesisExpression,
	currentResult As Reference(Of Expression)
)
```

**C++**<br />
``` C++
public:
virtual void Parenthesis(
	ParenthesisExpression^ parenthesisExpression, 
	Reference<Expression^>^ currentResult
) sealed
```

**C++**<br />
``` C++
public:
virtual void Parenthesis(
	ParenthesisExpression^ parenthesisExpression, 
	Reference<Expression^>^ currentResult
) sealed
```

**F#**<br />
``` F#
abstract Parenthesis : 
        parenthesisExpression : ParenthesisExpression * 
        currentResult : Reference<Expression> -> unit 
override Parenthesis : 
        parenthesisExpression : ParenthesisExpression * 
        currentResult : Reference<Expression> -> unit 
```

**F#**<br />
``` F#
abstract Parenthesis : 
        parenthesisExpression : ParenthesisExpression * 
        currentResult : Reference<Expression> -> unit 
override Parenthesis : 
        parenthesisExpression : ParenthesisExpression * 
        currentResult : Reference<Expression> -> unit 
```


#### Parameters
&nbsp;<dl><dt>parenthesisExpression</dt><dd>Type: <a href="3e67f7fc-8c56-cae7-ea0d-cf247f8feafd">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.ParenthesisExpression</a><br />The parentheses expression.</dd><dt>currentResult</dt><dd>Type: Reference(<a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>)<br />The current result.</dd></dl>

#### Implements
<a href="cf090288-2df6-2b93-a132-dfdf7049c879">IExpressionVisitor(TParameter, TResult).Parenthesis(ParenthesisExpression, TParameter)</a><br />

## See Also


#### Reference
<a href="dd1dda43-ae34-59e9-64ae-8ab6c9267cc1">BaseExpressionVisitor Class</a><br /><a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors Namespace</a><br />