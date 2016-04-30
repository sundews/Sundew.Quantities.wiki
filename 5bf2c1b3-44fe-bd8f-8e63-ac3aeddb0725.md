# ReductionResult Constructor 
 

Initializes a new instance of the <a href="9690a93f-9ebf-2ed2-9678-af3898541da0">ReductionResult</a> class.

**Namespace:**&nbsp;<a href="df844a07-9f00-78ea-f12f-77a89740253e">Sundew.Quantities.Engine.Representations.Evaluation</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public ReductionResult(
	FlatRepresentation flatRepresentation,
	Expression expression,
	bool reduceByBaseUnit
)
```

**C#**<br />
``` C#
public ReductionResult(
	FlatRepresentation flatRepresentation,
	Expression expression,
	bool reduceByBaseUnit
)
```

**VB**<br />
``` VB
Public Sub New ( 
	flatRepresentation As FlatRepresentation,
	expression As Expression,
	reduceByBaseUnit As Boolean
)
```

**VB**<br />
``` VB
Public Sub New ( 
	flatRepresentation As FlatRepresentation,
	expression As Expression,
	reduceByBaseUnit As Boolean
)
```

**C++**<br />
``` C++
public:
ReductionResult(
	FlatRepresentation^ flatRepresentation, 
	Expression^ expression, 
	bool reduceByBaseUnit
)
```

**C++**<br />
``` C++
public:
ReductionResult(
	FlatRepresentation^ flatRepresentation, 
	Expression^ expression, 
	bool reduceByBaseUnit
)
```

**F#**<br />
``` F#
new : 
        flatRepresentation : FlatRepresentation * 
        expression : Expression * 
        reduceByBaseUnit : bool -> ReductionResult
```

**F#**<br />
``` F#
new : 
        flatRepresentation : FlatRepresentation * 
        expression : Expression * 
        reduceByBaseUnit : bool -> ReductionResult
```


#### Parameters
&nbsp;<dl><dt>flatRepresentation</dt><dd>Type: <a href="a622aa24-8fe6-b0f1-4180-a5b45c5fd2a3">Sundew.Quantities.Engine.Representations.Flat.FlatRepresentation</a><br />The flat representation.</dd><dt>expression</dt><dd>Type: <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.Expression</a><br />The expression.</dd><dt>reduceByBaseUnit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` reducing was performed using the base unit.</dd></dl>

## See Also


#### Reference
<a href="9690a93f-9ebf-2ed2-9678-af3898541da0">ReductionResult Class</a><br /><a href="df844a07-9f00-78ea-f12f-77a89740253e">Sundew.Quantities.Engine.Representations.Evaluation Namespace</a><br />