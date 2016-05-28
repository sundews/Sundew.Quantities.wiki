# ConstantExpression.Visit(*TParameter1*, *TParameter2*, *TParameter3*, *TParameter4*, *TResult*) Method (IExpressionVisitor(*TParameter1*, *TParameter2*, *TParameter3*, *TParameter4*, *TResult*), *TParameter1*, *TParameter2*, *TParameter3*, *TParameter4*)
 

Visits the specified expression visitor.

**Namespace:**&nbsp;<a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public override void Visit<TParameter1, TParameter2, TParameter3, TParameter4, TResult>(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TParameter4, TResult> expressionVisitor,
	TParameter1 parameter1,
	TParameter2 parameter2,
	TParameter3 parameter3,
	TParameter4 parameter4
)

```

**C#**<br />
``` C#
public override void Visit<TParameter1, TParameter2, TParameter3, TParameter4, TResult>(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TParameter4, TResult> expressionVisitor,
	TParameter1 parameter1,
	TParameter2 parameter2,
	TParameter3 parameter3,
	TParameter4 parameter4
)

```

**VB**<br />
``` VB
Public Overrides Sub Visit(Of TParameter1, TParameter2, TParameter3, TParameter4, TResult) ( 
	expressionVisitor As IExpressionVisitor(Of TParameter1, TParameter2, TParameter3, TParameter4, TResult),
	parameter1 As TParameter1,
	parameter2 As TParameter2,
	parameter3 As TParameter3,
	parameter4 As TParameter4
)
```

**VB**<br />
``` VB
Public Overrides Sub Visit(Of TParameter1, TParameter2, TParameter3, TParameter4, TResult) ( 
	expressionVisitor As IExpressionVisitor(Of TParameter1, TParameter2, TParameter3, TParameter4, TResult),
	parameter1 As TParameter1,
	parameter2 As TParameter2,
	parameter3 As TParameter3,
	parameter4 As TParameter4
)
```

**C++**<br />
``` C++
public:
generic<typename TParameter1, typename TParameter2, typename TParameter3, typename TParameter4, typename TResult>
virtual void Visit(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TParameter4, TResult>^ expressionVisitor, 
	TParameter1 parameter1, 
	TParameter2 parameter2, 
	TParameter3 parameter3, 
	TParameter4 parameter4
) override
```

**C++**<br />
``` C++
public:
generic<typename TParameter1, typename TParameter2, typename TParameter3, typename TParameter4, typename TResult>
virtual void Visit(
	IExpressionVisitor<TParameter1, TParameter2, TParameter3, TParameter4, TResult>^ expressionVisitor, 
	TParameter1 parameter1, 
	TParameter2 parameter2, 
	TParameter3 parameter3, 
	TParameter4 parameter4
) override
```

**F#**<br />
``` F#
abstract Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TParameter4, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 * 
        parameter4 : 'TParameter4 -> unit 
override Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TParameter4, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 * 
        parameter4 : 'TParameter4 -> unit 
```

**F#**<br />
``` F#
abstract Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TParameter4, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 * 
        parameter4 : 'TParameter4 -> unit 
override Visit : 
        expressionVisitor : IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TParameter4, 'TResult> * 
        parameter1 : 'TParameter1 * 
        parameter2 : 'TParameter2 * 
        parameter3 : 'TParameter3 * 
        parameter4 : 'TParameter4 -> unit 
```


#### Parameters
&nbsp;<dl><dt>expressionVisitor</dt><dd>Type: <a href="b271d51e-ff3c-eae5-c8a1-e92bd08be416">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors.IExpressionVisitor</a>(*TParameter1*, *TParameter2*, *TParameter3*, *TParameter4*, *TResult*)<br />The expression visitor.</dd><dt>parameter1</dt><dd>Type: *TParameter1*<br />The parameter1.</dd><dt>parameter2</dt><dd>Type: *TParameter2*<br />The parameter2.</dd><dt>parameter3</dt><dd>Type: *TParameter3*<br />The parameter3.</dd><dt>parameter4</dt><dd>Type: *TParameter4*<br />The parameter4.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TParameter1</dt><dd>The type of the parameter1.</dd><dt>TParameter2</dt><dd>The type of the parameter2.</dd><dt>TParameter3</dt><dd>The type of the parameter3.</dd><dt>TParameter4</dt><dd>The type of the parameter4.</dd><dt>TResult</dt><dd>The type of the result.</dd></dl>

## See Also


#### Reference
<a href="d61244b7-f245-960e-ae2f-d79a0284aa62">ConstantExpression Class</a><br /><a href="22195d42-3790-8386-91c9-2c41177d3330">Visit Overload</a><br /><a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions Namespace</a><br />