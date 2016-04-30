# ExponentSelector(*TUnits*, *TPrefixesAndUnits*).SpecifyUnit Method 
 

Selects the unit based on the specified magnitude, prefix and base unit.

**Namespace:**&nbsp;<a href="c23fda51-7fb8-da0c-78a7-171d431f9028">Sundew.Quantities.Engine.UnitSelection</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public Expression SpecifyUnit(
	IUnit unit
)
```

**C#**<br />
``` C#
public Expression SpecifyUnit(
	IUnit unit
)
```

**VB**<br />
``` VB
Public Function SpecifyUnit ( 
	unit As IUnit
) As Expression
```

**VB**<br />
``` VB
Public Function SpecifyUnit ( 
	unit As IUnit
) As Expression
```

**C++**<br />
``` C++
public:
Expression^ SpecifyUnit(
	IUnit^ unit
)
```

**C++**<br />
``` C++
public:
Expression^ SpecifyUnit(
	IUnit^ unit
)
```

**F#**<br />
``` F#
member SpecifyUnit : 
        unit : IUnit -> Expression 

```

**F#**<br />
``` F#
member SpecifyUnit : 
        unit : IUnit -> Expression 

```


#### Parameters
&nbsp;<dl><dt>unit</dt><dd>Type: <a href="3897f817-28a6-5abe-23a3-180114cd4b89">Sundew.Quantities.Engine.Representations.Hierarchical.Units.IUnit</a><br />The unit.</dd></dl>

#### Return Value
Type: <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a><br />A UnitBuilder.

## See Also


#### Reference
<a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits) Class</a><br /><a href="c23fda51-7fb8-da0c-78a7-171d431f9028">Sundew.Quantities.Engine.UnitSelection Namespace</a><br />