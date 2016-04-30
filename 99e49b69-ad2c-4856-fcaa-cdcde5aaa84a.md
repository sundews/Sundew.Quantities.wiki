# MultiplicationExpression.Visit(*TParameter1*, *TParameter2*, *TParameter3*, *TResult*) Method (IExpressionVisitor(*TParameter1*, *TParameter2*, *TParameter3*, *TResult*), *TParameter1*, *TParameter2*, *TParameter3*)
 

Visits the specified expression visitor.

**Namespace:**&nbsp;<a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public override void Visit<TParameter1, TParameter2, TParameter3, TResult>(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TResult> expressionVisitor,
	TParameter1 parameter1,
	TParameter2 parameter2,
	TParameter3 parameter3
)

```

**C#**<br />
``` C#
public override void Visit<TParameter1, TParameter2, TParameter3, TResult>(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TResult> expressionVisitor,
	TParameter1 parameter1,
	TParameter2 parameter2,
	TParameter3 parameter3
)

```

**VB**<br />
``` VB
Public Overrides Sub Visit(Of TParameter1, TParameter2, TParameter3, TResult) ( 
	expressionVisitor As IExpressionVisitor(Of TParameter1, TParameter2, TParameter3, TResult),
	parameter1 As TParameter1,
	parameter2 As TParameter2,
	parameter3 As TParameter3
)
```

**VB**<br />
``` VB
Public Overrides Sub Visit(Of TParameter1, TParameter2, TParameter3, TResult) ( 
	expressionVisitor As IExpressionVisitor(Of TParameter1, TParameter2, TParameter3, TResult),
	parameter1 As TParameter1,
	parameter2 As TParameter2,
	parameter3 As TParameter3
)
```

**C++**<br />
``` C++
public:
generic<typename TParameter1, typename TParameter2, typename TParameter3, typename TResult>
virtual void Visit(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TResult>^ expressionVisitor, 
	TParameter1 parameter1, 
	TParameter2 parameter2, 
	TParameter3 parameter3
) override
```

**C++**<br />
``` C++
public:
generic<typename TParameter1, typename TParameter2, typename TParameter3, typename TResult>
virtual void Visit(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TResult>^ expressionVisitor, 
	TParameter1 parameter1, 
	TParameter2 parameter2, 
	TParameter3 parameter3
) override
```

**F#**<br />
``` F#
abstract Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 -> unit 
override Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 -> unit 
```

**F#**<br />
``` F#
abstract Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 -> unit 
override Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 -> unit 
```


#### Parameters
&nbsp;<dl><dt>expressionVisitor</dt><dd>Type: <a href="499cb0e9-b2fb-a0a3-cf9f-aadfbece44e0">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors.IExpressionVisitor</a>(*TParameter1*, *TParameter2*, *TParameter3*, *TResult*)<br />The expression visitor.</dd><dt>parameter1</dt><dd>Type: *TParameter1*<br />The parameter1.</dd><dt>parameter2</dt><dd>Type: *TParameter2*<br />The parameter2.</dd><dt>parameter3</dt><dd>Type: *TParameter3*<br />The parameter3.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TParameter1</dt><dd>The type of the parameter1.</dd><dt>TParameter2</dt><dd>The type of the parameter2.</dd><dt>TParameter3</dt><dd>The type of the parameter3.</dd><dt>TResult</dt><dd>The type of the result.</dd></dl>

## See Also


#### Reference
<a href="a045cb0d-653f-e2ad-b811-efca76770ed1">MultiplicationExpression Class</a><br /><a href="052c75c4-850b-f561-91db-012bae48f0b3">Visit Overload</a><br /><a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions Namespace</a><br />