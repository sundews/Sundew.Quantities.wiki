# NotationVisitor.Visit Method 
 

Visits the specified expression.

**Namespace:**&nbsp;<a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public string Visit(
	Expression expression,
	IFormatProvider formatProvider = null,
	bool requestPrecendence = false,
	bool expressionIsChild = false,
	StringBuilder stringBuilder = null
)
```

**C#**<br />
``` C#
public string Visit(
	Expression expression,
	IFormatProvider formatProvider = null,
	bool requestPrecendence = false,
	bool expressionIsChild = false,
	StringBuilder stringBuilder = null
)
```

**VB**<br />
``` VB
Public Function Visit ( 
	expression As Expression,
	Optional formatProvider As IFormatProvider = Nothing,
	Optional requestPrecendence As Boolean = false,
	Optional expressionIsChild As Boolean = false,
	Optional stringBuilder As StringBuilder = Nothing
) As String
```

**VB**<br />
``` VB
Public Function Visit ( 
	expression As Expression,
	Optional formatProvider As IFormatProvider = Nothing,
	Optional requestPrecendence As Boolean = false,
	Optional expressionIsChild As Boolean = false,
	Optional stringBuilder As StringBuilder = Nothing
) As String
```

**C++**<br />
``` C++
public:
virtual String^ Visit(
	Expression^ expression, 
	IFormatProvider^ formatProvider = nullptr, 
	bool requestPrecendence = false, 
	bool expressionIsChild = false, 
	StringBuilder^ stringBuilder = nullptr
) sealed
```

**C++**<br />
``` C++
public:
virtual String^ Visit(
	Expression^ expression, 
	IFormatProvider^ formatProvider = nullptr, 
	bool requestPrecendence = false, 
	bool expressionIsChild = false, 
	StringBuilder^ stringBuilder = nullptr
) sealed
```

**F#**<br />
``` F#
abstract Visit : 
        expression : Expression * 
        ?formatProvider : IFormatProvider * 
        ?requestPrecendence : bool * 
        ?expressionIsChild : bool * 
        ?stringBuilder : StringBuilder 
(* Defaults:
        let _formatProvider = defaultArg formatProvider null
        let _requestPrecendence = defaultArg requestPrecendence false
        let _expressionIsChild = defaultArg expressionIsChild false
        let _stringBuilder = defaultArg stringBuilder null
*)
-> string 
override Visit : 
        expression : Expression * 
        ?formatProvider : IFormatProvider * 
        ?requestPrecendence : bool * 
        ?expressionIsChild : bool * 
        ?stringBuilder : StringBuilder 
(* Defaults:
        let _formatProvider = defaultArg formatProvider null
        let _requestPrecendence = defaultArg requestPrecendence false
        let _expressionIsChild = defaultArg expressionIsChild false
        let _stringBuilder = defaultArg stringBuilder null
*)
-> string 
```

**F#**<br />
``` F#
abstract Visit : 
        expression : Expression * 
        ?formatProvider : IFormatProvider * 
        ?requestPrecendence : bool * 
        ?expressionIsChild : bool * 
        ?stringBuilder : StringBuilder 
(* Defaults:
        let _formatProvider = defaultArg formatProvider null
        let _requestPrecendence = defaultArg requestPrecendence false
        let _expressionIsChild = defaultArg expressionIsChild false
        let _stringBuilder = defaultArg stringBuilder null
*)
-> string 
override Visit : 
        expression : Expression * 
        ?formatProvider : IFormatProvider * 
        ?requestPrecendence : bool * 
        ?expressionIsChild : bool * 
        ?stringBuilder : StringBuilder 
(* Defaults:
        let _formatProvider = defaultArg formatProvider null
        let _requestPrecendence = defaultArg requestPrecendence false
        let _expressionIsChild = defaultArg expressionIsChild false
        let _stringBuilder = defaultArg stringBuilder null
*)
-> string 
```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.Expression</a><br />The expression.</dd><dt>formatProvider (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />The format provider.</dd><dt>requestPrecendence (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` precedence is requested.</dd><dt>expressionIsChild (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the expression is a child expression.</dd><dt>stringBuilder (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">System.Text.StringBuilder</a><br />The string builder.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The resulting string notation.

#### Implements
IVisitor.Visit(UTP, UTP, UTP, UTP, UTP)<br />

## See Also


#### Reference
<a href="5bab611c-ea39-64dc-f132-98d964a284a7">NotationVisitor Class</a><br /><a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors Namespace</a><br />