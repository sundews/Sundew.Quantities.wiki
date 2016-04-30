# UnitSystemDependencyFactory.CreateParser Method (IUnitRegistry)
 

Creates the parser.

**Namespace:**&nbsp;<a href="e2903aa7-2470-ff80-b1fb-8263f5a01bfb">Sundew.Quantities.Engine</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public IExpressionParser CreateParser(
	IUnitRegistry unitRegistry
)
```

**C#**<br />
``` C#
public IExpressionParser CreateParser(
	IUnitRegistry unitRegistry
)
```

**VB**<br />
``` VB
Public Function CreateParser ( 
	unitRegistry As IUnitRegistry
) As IExpressionParser
```

**VB**<br />
``` VB
Public Function CreateParser ( 
	unitRegistry As IUnitRegistry
) As IExpressionParser
```

**C++**<br />
``` C++
public:
virtual IExpressionParser^ CreateParser(
	IUnitRegistry^ unitRegistry
) sealed
```

**C++**<br />
``` C++
public:
virtual IExpressionParser^ CreateParser(
	IUnitRegistry^ unitRegistry
) sealed
```

**F#**<br />
``` F#
abstract CreateParser : 
        unitRegistry : IUnitRegistry -> IExpressionParser 
override CreateParser : 
        unitRegistry : IUnitRegistry -> IExpressionParser 
```

**F#**<br />
``` F#
abstract CreateParser : 
        unitRegistry : IUnitRegistry -> IExpressionParser 
override CreateParser : 
        unitRegistry : IUnitRegistry -> IExpressionParser 
```


#### Parameters
&nbsp;<dl><dt>unitRegistry</dt><dd>Type: <a href="5f2cf333-74eb-4e54-c573-806a77f36e1f">Sundew.Quantities.Engine.Representations.Hierarchical.Parsing.IUnitRegistry</a><br />The unit registry.</dd></dl>

#### Return Value
Type: <a href="520bf9a3-e103-9076-e98a-4a3ac8e6830b">IExpressionParser</a><br />A new <a href="520bf9a3-e103-9076-e98a-4a3ac8e6830b">IExpressionParser</a>.

#### Implements
<a href="93b59b70-59b7-bf12-2c66-72b410d3a172">IUnitSystemDependencyFactory.CreateParser(IUnitRegistry)</a><br />

## See Also


#### Reference
<a href="f3446240-ad98-50cc-39a4-ac26b0130fad">UnitSystemDependencyFactory Class</a><br /><a href="33ebc54d-c1fe-eed4-be2a-d5282c349ef0">CreateParser Overload</a><br /><a href="e2903aa7-2470-ff80-b1fb-8263f5a01bfb">Sundew.Quantities.Engine Namespace</a><br />