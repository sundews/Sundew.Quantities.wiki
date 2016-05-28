# Frequency.Interval Method 
 

Creates a interval based on the specified min, max and unit.

**Namespace:**&nbsp;<a href="9cfd8be7-81d5-bce9-0763-9c2272775a82">Sundew.Quantities.Periodics</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public static Interval<Frequency> Interval(
	double min,
	double max,
	SelectUnit<FrequencyUnitSelector> unitSelector
)
```

**C#**<br />
``` C#
public static Interval<Frequency> Interval(
	double min,
	double max,
	SelectUnit<FrequencyUnitSelector> unitSelector
)
```

**VB**<br />
``` VB
Public Shared Function Interval ( 
	min As Double,
	max As Double,
	unitSelector As SelectUnit(Of FrequencyUnitSelector)
) As Interval(Of Frequency)
```

**VB**<br />
``` VB
Public Shared Function Interval ( 
	min As Double,
	max As Double,
	unitSelector As SelectUnit(Of FrequencyUnitSelector)
) As Interval(Of Frequency)
```

**C++**<br />
``` C++
public:
static Interval<Frequency^>^ Interval(
	double min, 
	double max, 
	SelectUnit<FrequencyUnitSelector^>^ unitSelector
)
```

**C++**<br />
``` C++
public:
static Interval<Frequency^>^ Interval(
	double min, 
	double max, 
	SelectUnit<FrequencyUnitSelector^>^ unitSelector
)
```

**F#**<br />
``` F#
static member Interval : 
        min : float * 
        max : float * 
        unitSelector : SelectUnit<FrequencyUnitSelector> -> Interval<Frequency> 

```

**F#**<br />
``` F#
static member Interval : 
        min : float * 
        max : float * 
        unitSelector : SelectUnit<FrequencyUnitSelector> -> Interval<Frequency> 

```


#### Parameters
&nbsp;<dl><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The minimum.</dd><dt>max</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The maximum.</dd><dt>unitSelector</dt><dd>Type: <a href="8d241d1f-a6cd-b394-befc-00833c59698a">Sundew.Quantities.Engine.UnitSelection.SelectUnit</a>(<a href="8b1afb6d-9c8f-2891-4c2b-9fb4f84e16fd">FrequencyUnitSelector</a>)<br />The unit selector.</dd></dl>

#### Return Value
Type: <a href="3385cf2e-5afb-57c5-5d9c-433b53d7414e">Interval</a>(<a href="bafd8dc2-97ed-526f-d4b9-d5d80bcbd252">Frequency</a>)<br />The new interval.

## See Also


#### Reference
<a href="bafd8dc2-97ed-526f-d4b9-d5d80bcbd252">Frequency Class</a><br /><a href="9cfd8be7-81d5-bce9-0763-9c2272775a82">Sundew.Quantities.Periodics Namespace</a><br />