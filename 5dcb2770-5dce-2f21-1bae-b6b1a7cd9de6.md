# UnitReductionResult Constructor 
 

Initializes a new instance of the <a href="f6620083-7784-6de2-6cf6-b5cbfd5fde32">UnitReductionResult</a> class.

**Namespace:**&nbsp;<a href="df844a07-9f00-78ea-f12f-77a89740253e">Sundew.Quantities.Engine.Representations.Evaluation</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public UnitReductionResult(
	FlatRepresentation flatRepresentation,
	Expression expression,
	bool reduceByBaseUnit,
	IEnumerable<Reduction> reductions,
	bool hasReductions
)
```

**C#**<br />
``` C#
public UnitReductionResult(
	FlatRepresentation flatRepresentation,
	Expression expression,
	bool reduceByBaseUnit,
	IEnumerable<Reduction> reductions,
	bool hasReductions
)
```

**VB**<br />
``` VB
Public Sub New ( 
	flatRepresentation As FlatRepresentation,
	expression As Expression,
	reduceByBaseUnit As Boolean,
	reductions As IEnumerable(Of Reduction),
	hasReductions As Boolean
)
```

**VB**<br />
``` VB
Public Sub New ( 
	flatRepresentation As FlatRepresentation,
	expression As Expression,
	reduceByBaseUnit As Boolean,
	reductions As IEnumerable(Of Reduction),
	hasReductions As Boolean
)
```

**C++**<br />
``` C++
public:
UnitReductionResult(
	FlatRepresentation^ flatRepresentation, 
	Expression^ expression, 
	bool reduceByBaseUnit, 
	IEnumerable<Reduction^>^ reductions, 
	bool hasReductions
)
```

**C++**<br />
``` C++
public:
UnitReductionResult(
	FlatRepresentation^ flatRepresentation, 
	Expression^ expression, 
	bool reduceByBaseUnit, 
	IEnumerable<Reduction^>^ reductions, 
	bool hasReductions
)
```

**F#**<br />
``` F#
new : 
        flatRepresentation : FlatRepresentation * 
        expression : Expression * 
        reduceByBaseUnit : bool * 
        reductions : IEnumerable<Reduction> * 
        hasReductions : bool -> UnitReductionResult
```

**F#**<br />
``` F#
new : 
        flatRepresentation : FlatRepresentation * 
        expression : Expression * 
        reduceByBaseUnit : bool * 
        reductions : IEnumerable<Reduction> * 
        hasReductions : bool -> UnitReductionResult
```


#### Parameters
&nbsp;<dl><dt>flatRepresentation</dt><dd>Type: <a href="a622aa24-8fe6-b0f1-4180-a5b45c5fd2a3">Sundew.Quantities.Engine.Representations.Flat.FlatRepresentation</a><br />The flat representation.</dd><dt>expression</dt><dd>Type: <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.Expression</a><br />The expression.</dd><dt>reduceByBaseUnit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` reducing was performed using the base unit.</dd><dt>reductions</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="27f3d8ea-6e85-127d-116f-5b36007a7971">Reduction</a>)<br />The reductions.</dd><dt>hasReductions</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the result has reductions.</dd></dl>

## See Also


#### Reference
<a href="f6620083-7784-6de2-6cf6-b5cbfd5fde32">UnitReductionResult Class</a><br /><a href="df844a07-9f00-78ea-f12f-77a89740253e">Sundew.Quantities.Engine.Representations.Evaluation Namespace</a><br />