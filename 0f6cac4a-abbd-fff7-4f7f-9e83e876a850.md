# VariableExpression.Visit(*TParameter1*, *TParameter2*, *TResult*) Method (IExpressionVisitor(*TParameter1*, *TParameter2*, *TResult*), *TParameter1*, *TParameter2*)
 

Visits the specified expression visitor.

**Namespace:**&nbsp;<a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public override void Visit<TParameter1, TParameter2, TResult>(
	IExpressionVisitor<TParameter1, TParameter2, TResult> expressionVisitor,
	TParameter1 parameter1,
	TParameter2 parameter2
)

```

**C#**<br />
``` C#
public override void Visit<TParameter1, TParameter2, TResult>(
	IExpressionVisitor<TParameter1, TParameter2, TResult> expressionVisitor,
	TParameter1 parameter1,
	TParameter2 parameter2
)

```

**VB**<br />
``` VB
Public Overrides Sub Visit(Of TParameter1, TParameter2, TResult) ( 
	expressionVisitor As IExpressionVisitor(Of TParameter1, TParameter2, TResult),
	parameter1 As TParameter1,
	parameter2 As TParameter2
)
```

**VB**<br />
``` VB
Public Overrides Sub Visit(Of TParameter1, TParameter2, TResult) ( 
	expressionVisitor As IExpressionVisitor(Of TParameter1, TParameter2, TResult),
	parameter1 As TParameter1,
	parameter2 As TParameter2
)
```

**C++**<br />
``` C++
public:
generic<typename TParameter1, typename TParameter2, typename TResult>
virtual void Visit(
	IExpressionVisitor<TParameter1, TParameter2, TResult>^ expressionVisitor, 
	TParameter1 parameter1, 
	TParameter2 parameter2
) override
```

**C++**<br />
``` C++
public:
generic<typename TParameter1, typename TParameter2, typename TResult>
virtual void Visit(
	IExpressionVisitor<TParameter1, TParameter2, TResult>^ expressionVisitor, 
	TParameter1 parameter1, 
	TParameter2 parameter2
) override
```

**F#**<br />
``` F#
abstract Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 -> unit 
override Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 -> unit 
```

**F#**<br />
``` F#
abstract Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 -> unit 
override Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 -> unit 
```


#### Parameters
&nbsp;<dl><dt>expressionVisitor</dt><dd>Type: <a href="82febb88-e9a4-8de6-00d5-efd762c1fd79">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors.IExpressionVisitor</a>(*TParameter1*, *TParameter2*, *TResult*)<br />The expression visitor.</dd><dt>parameter1</dt><dd>Type: *TParameter1*<br />The parameter1.</dd><dt>parameter2</dt><dd>Type: *TParameter2*<br />The parameter2.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TParameter1</dt><dd>The type of the parameter1.</dd><dt>TParameter2</dt><dd>The type of the parameter2.</dd><dt>TResult</dt><dd>The type of the result.</dd></dl>

## See Also


#### Reference
<a href="96cfec3f-0547-0bbd-3cb0-138e929d5969">VariableExpression Class</a><br /><a href="bebc1403-b784-9706-2525-db1607e25d58">Visit Overload</a><br /><a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions Namespace</a><br />