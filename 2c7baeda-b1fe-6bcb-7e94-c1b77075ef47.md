# NotationVisitor.Constant Method 
 

Visits a <a href="d61244b7-f245-960e-ae2f-d79a0284aa62">ConstantExpression</a>.

**Namespace:**&nbsp;<a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public void Constant(
	ConstantExpression constantExpression,
	IFormatProvider formatProvider,
	bool requestPrecendence,
	bool expressionIsChild,
	StringBuilder stringBuilder
)
```

**C#**<br />
``` C#
public void Constant(
	ConstantExpression constantExpression,
	IFormatProvider formatProvider,
	bool requestPrecendence,
	bool expressionIsChild,
	StringBuilder stringBuilder
)
```

**VB**<br />
``` VB
Public Sub Constant ( 
	constantExpression As ConstantExpression,
	formatProvider As IFormatProvider,
	requestPrecendence As Boolean,
	expressionIsChild As Boolean,
	stringBuilder As StringBuilder
)
```

**VB**<br />
``` VB
Public Sub Constant ( 
	constantExpression As ConstantExpression,
	formatProvider As IFormatProvider,
	requestPrecendence As Boolean,
	expressionIsChild As Boolean,
	stringBuilder As StringBuilder
)
```

**C++**<br />
``` C++
public:
virtual void Constant(
	ConstantExpression^ constantExpression, 
	IFormatProvider^ formatProvider, 
	bool requestPrecendence, 
	bool expressionIsChild, 
	StringBuilder^ stringBuilder
) sealed
```

**C++**<br />
``` C++
public:
virtual void Constant(
	ConstantExpression^ constantExpression, 
	IFormatProvider^ formatProvider, 
	bool requestPrecendence, 
	bool expressionIsChild, 
	StringBuilder^ stringBuilder
) sealed
```

**F#**<br />
``` F#
abstract Constant : 
        constantExpression : ConstantExpression * 
        formatProvider : IFormatProvider * 
        requestPrecendence : bool * 
        expressionIsChild : bool * 
        stringBuilder : StringBuilder -> unit 
override Constant : 
        constantExpression : ConstantExpression * 
        formatProvider : IFormatProvider * 
        requestPrecendence : bool * 
        expressionIsChild : bool * 
        stringBuilder : StringBuilder -> unit 
```

**F#**<br />
``` F#
abstract Constant : 
        constantExpression : ConstantExpression * 
        formatProvider : IFormatProvider * 
        requestPrecendence : bool * 
        expressionIsChild : bool * 
        stringBuilder : StringBuilder -> unit 
override Constant : 
        constantExpression : ConstantExpression * 
        formatProvider : IFormatProvider * 
        requestPrecendence : bool * 
        expressionIsChild : bool * 
        stringBuilder : StringBuilder -> unit 
```


#### Parameters
&nbsp;<dl><dt>constantExpression</dt><dd>Type: <a href="d61244b7-f245-960e-ae2f-d79a0284aa62">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.ConstantExpression</a><br />The constant expression.</dd><dt>formatProvider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />The format provider.</dd><dt>requestPrecendence</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` precedence is requested.</dd><dt>expressionIsChild</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the expression is a child expression.</dd><dt>stringBuilder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">System.Text.StringBuilder</a><br />The string builder.</dd></dl>

#### Implements
<a href="126e7051-722c-4c64-0c32-cbb3b87f09d7">IExpressionVisitor(TParameter1, TParameter2, TParameter3, TParameter4, TResult).Constant(ConstantExpression, TParameter1, TParameter2, TParameter3, TParameter4)</a><br />

## See Also


#### Reference
<a href="5bab611c-ea39-64dc-f132-98d964a284a7">NotationVisitor Class</a><br /><a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors Namespace</a><br />