# ThermodynamicsExtensions.Celsius(*TValue*) Method 
 

Gets the value as kelvin.

**Namespace:**&nbsp;<a href="a24847a6-72b3-6a6c-f1e7-7229aec71b57">Sundew.Quantities.Thermodynamics</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public static Temperature Celsius<TValue>(
	this TValue value
)
where TValue : struct, new(), IComparable, IFormattable

```

**C#**<br />
``` C#
public static Temperature Celsius<TValue>(
	this TValue value
)
where TValue : struct, new(), IComparable, IFormattable

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Celsius(Of TValue As {Structure, New, IComparable, IFormattable}) ( 
	value As TValue
) As Temperature
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Celsius(Of TValue As {Structure, New, IComparable, IFormattable}) ( 
	value As TValue
) As Temperature
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename TValue>
where TValue : value class, gcnew(), IComparable, IFormattable
static Temperature^ Celsius(
	TValue value
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename TValue>
where TValue : value class, gcnew(), IComparable, IFormattable
static Temperature^ Celsius(
	TValue value
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Celsius : 
        value : 'TValue -> Temperature  when 'TValue : struct, new() and IComparable and IFormattable

```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Celsius : 
        value : 'TValue -> Temperature  when 'TValue : struct, new() and IComparable and IFormattable

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TValue*<br />The value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValue</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: <a href="b594c2e9-7d3e-51cc-7122-8f89c1089d85">Temperature</a><br />A <a href="b594c2e9-7d3e-51cc-7122-8f89c1089d85">Temperature</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="bbe78ac5-e11b-4e8d-e531-32c60444d756">ThermodynamicsExtensions Class</a><br /><a href="a24847a6-72b3-6a6c-f1e7-7229aec71b57">Sundew.Quantities.Thermodynamics Namespace</a><br />