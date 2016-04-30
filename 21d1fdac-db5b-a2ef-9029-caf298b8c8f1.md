# BaseExpressionVisitor.Magnitude Method 
 

Visits a <a href="ddb6f629-d38c-8ff6-673d-62f8d4b28c23">MagnitudeExpression</a>.

**Namespace:**&nbsp;<a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void Magnitude(
	MagnitudeExpression magnitudeExpression,
	Reference<Expression> currentResult
)
```

**C#**<br />
``` C#
public void Magnitude(
	MagnitudeExpression magnitudeExpression,
	Reference<Expression> currentResult
)
```

**VB**<br />
``` VB
Public Sub Magnitude ( 
	magnitudeExpression As MagnitudeExpression,
	currentResult As Reference(Of Expression)
)
```

**VB**<br />
``` VB
Public Sub Magnitude ( 
	magnitudeExpression As MagnitudeExpression,
	currentResult As Reference(Of Expression)
)
```

**C++**<br />
``` C++
public:
virtual void Magnitude(
	MagnitudeExpression^ magnitudeExpression, 
	Reference<Expression^>^ currentResult
) sealed
```

**C++**<br />
``` C++
public:
virtual void Magnitude(
	MagnitudeExpression^ magnitudeExpression, 
	Reference<Expression^>^ currentResult
) sealed
```

**F#**<br />
``` F#
abstract Magnitude : 
        magnitudeExpression : MagnitudeExpression * 
        currentResult : Reference<Expression> -> unit 
override Magnitude : 
        magnitudeExpression : MagnitudeExpression * 
        currentResult : Reference<Expression> -> unit 
```

**F#**<br />
``` F#
abstract Magnitude : 
        magnitudeExpression : MagnitudeExpression * 
        currentResult : Reference<Expression> -> unit 
override Magnitude : 
        magnitudeExpression : MagnitudeExpression * 
        currentResult : Reference<Expression> -> unit 
```


#### Parameters
&nbsp;<dl><dt>magnitudeExpression</dt><dd>Type: <a href="ddb6f629-d38c-8ff6-673d-62f8d4b28c23">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.MagnitudeExpression</a><br />The magnitude expression.</dd><dt>currentResult</dt><dd>Type: Reference(<a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>)<br />The current result.</dd></dl>

#### Implements
<a href="fcb96171-018a-a888-fbd2-8abcd2de7ef4">IExpressionVisitor(TParameter, TResult).Magnitude(MagnitudeExpression, TParameter)</a><br />

## See Also


#### Reference
<a href="dd1dda43-ae34-59e9-64ae-8ab6c9267cc1">BaseExpressionVisitor Class</a><br /><a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors Namespace</a><br />