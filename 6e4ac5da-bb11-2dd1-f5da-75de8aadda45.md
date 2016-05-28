# Illuminance.CreateQuantity Method 
 

Creates a illuminance quantity.

**Namespace:**&nbsp;<a href="f2c35bd7-34c3-5a9b-7f5b-69c0be1d0718">Sundew.Quantities.Photometry</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public override Illuminance CreateQuantity(
	double value,
	IUnit unit
)
```

**C#**<br />
``` C#
public override Illuminance CreateQuantity(
	double value,
	IUnit unit
)
```

**VB**<br />
``` VB
Public Overrides Function CreateQuantity ( 
	value As Double,
	unit As IUnit
) As Illuminance
```

**VB**<br />
``` VB
Public Overrides Function CreateQuantity ( 
	value As Double,
	unit As IUnit
) As Illuminance
```

**C++**<br />
``` C++
public:
virtual Illuminance^ CreateQuantity(
	double value, 
	IUnit^ unit
) override
```

**C++**<br />
``` C++
public:
virtual Illuminance^ CreateQuantity(
	double value, 
	IUnit^ unit
) override
```

**F#**<br />
``` F#
abstract CreateQuantity : 
        value : float * 
        unit : IUnit -> Illuminance 
override CreateQuantity : 
        value : float * 
        unit : IUnit -> Illuminance 
```

**F#**<br />
``` F#
abstract CreateQuantity : 
        value : float * 
        unit : IUnit -> Illuminance 
override CreateQuantity : 
        value : float * 
        unit : IUnit -> Illuminance 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value.</dd><dt>unit</dt><dd>Type: <a href="3897f817-28a6-5abe-23a3-180114cd4b89">Sundew.Quantities.Engine.Representations.Hierarchical.Units.IUnit</a><br />The unit.</dd></dl>

#### Return Value
Type: <a href="1d0bf1ec-d1b5-d1fa-b744-67f5b0d009cc">Illuminance</a><br />A <a href="1d0bf1ec-d1b5-d1fa-b744-67f5b0d009cc">Illuminance</a>.

#### Implements
<a href="c5f34493-646f-591d-21ab-f5536958847f">IQuantity(TQuantity).CreateQuantity(Double, IUnit)</a><br />

## See Also


#### Reference
<a href="1d0bf1ec-d1b5-d1fa-b744-67f5b0d009cc">Illuminance Class</a><br /><a href="f2c35bd7-34c3-5a9b-7f5b-69c0be1d0718">Sundew.Quantities.Photometry Namespace</a><br />