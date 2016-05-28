# Quantity(*TQuantity*).Inequality Operator 
 

Checks if the specified LHS differs from the RHS.

**Namespace:**&nbsp;<a href="d5222b46-c670-9931-a34f-f690927f328c">Sundew.Quantities.Engine.Quantities</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Quantity<TQuantity> lhs,
	Quantity<TQuantity> rhs
)
```

**C#**<br />
``` C#
public static bool operator !=(
	Quantity<TQuantity> lhs,
	Quantity<TQuantity> rhs
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	lhs As Quantity(Of TQuantity),
	rhs As Quantity(Of TQuantity)
) As Boolean
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	lhs As Quantity(Of TQuantity),
	rhs As Quantity(Of TQuantity)
) As Boolean
```

**C++**<br />
``` C++
public:
static bool operator !=(
	Quantity<TQuantity>^ lhs, 
	Quantity<TQuantity>^ rhs
)
```

**C++**<br />
``` C++
public:
static bool operator !=(
	Quantity<TQuantity>^ lhs, 
	Quantity<TQuantity>^ rhs
)
```

**F#**<br />
``` F#
static let inline (<>)
        lhs : Quantity<'TQuantity> * 
        rhs : Quantity<'TQuantity>  : bool
```

**F#**<br />
``` F#
static let inline (<>)
        lhs : Quantity<'TQuantity> * 
        rhs : Quantity<'TQuantity>  : bool
```


#### Parameters
&nbsp;<dl><dt>lhs</dt><dd>Type: <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Sundew.Quantities.Engine.Quantities.Quantity</a>(<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">*TQuantity*</a>)<br />The LHS quantity.</dd><dt>rhs</dt><dd>Type: <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Sundew.Quantities.Engine.Quantities.Quantity</a>(<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">*TQuantity*</a>)<br />The RHS quantity.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A value indicating whether the lhs differs from the rhs.

## See Also


#### Reference
<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity) Class</a><br /><a href="d5222b46-c670-9931-a34f-f690927f328c">Sundew.Quantities.Engine.Quantities Namespace</a><br />