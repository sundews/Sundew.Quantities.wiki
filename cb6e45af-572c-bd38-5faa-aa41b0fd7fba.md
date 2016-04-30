# TimeSpanExtensions.ToTime Method 
 

Converts the specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> to <a href="993898d3-4b32-bb3f-2251-502608c87af7">Time</a> with the specified unit.

**Namespace:**&nbsp;<a href="9cfd8be7-81d5-bce9-0763-9c2272775a82">Sundew.Quantities.Periodics</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public static Time ToTime(
	this TimeSpan timeSpan,
	SelectUnit<TimeUnitSelector> unitSelector
)
```

**C#**<br />
``` C#
public static Time ToTime(
	this TimeSpan timeSpan,
	SelectUnit<TimeUnitSelector> unitSelector
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToTime ( 
	timeSpan As TimeSpan,
	unitSelector As SelectUnit(Of TimeUnitSelector)
) As Time
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToTime ( 
	timeSpan As TimeSpan,
	unitSelector As SelectUnit(Of TimeUnitSelector)
) As Time
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static Time^ ToTime(
	TimeSpan timeSpan, 
	SelectUnit<TimeUnitSelector^>^ unitSelector
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static Time^ ToTime(
	TimeSpan timeSpan, 
	SelectUnit<TimeUnitSelector^>^ unitSelector
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToTime : 
        timeSpan : TimeSpan * 
        unitSelector : SelectUnit<TimeUnitSelector> -> Time 

```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToTime : 
        timeSpan : TimeSpan * 
        unitSelector : SelectUnit<TimeUnitSelector> -> Time 

```


#### Parameters
&nbsp;<dl><dt>timeSpan</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />The time span.</dd><dt>unitSelector</dt><dd>Type: <a href="8d241d1f-a6cd-b394-befc-00833c59698a">Sundew.Quantities.Engine.UnitSelection.SelectUnit</a>(<a href="3a9229a0-93ca-df1b-7bbd-5459600aec6c">TimeUnitSelector</a>)<br />The unit selector.</dd></dl>

#### Return Value
Type: <a href="993898d3-4b32-bb3f-2251-502608c87af7">Time</a><br />The <a href="993898d3-4b32-bb3f-2251-502608c87af7">Time</a> quantity.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="6bd9563e-8514-8c9e-c5ab-d4ac407f6db6">TimeSpanExtensions Class</a><br /><a href="9cfd8be7-81d5-bce9-0763-9c2272775a82">Sundew.Quantities.Periodics Namespace</a><br />