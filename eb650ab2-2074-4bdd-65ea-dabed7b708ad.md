# Quantity(*TQuantity*).Multiply Operator (Quantity(*TQuantity*), Quantity(*TQuantity*))
 

Multiplies the specified LHS and RHS.

**Namespace:**&nbsp;<a href="d5222b46-c670-9931-a34f-f690927f328c">Sundew.Quantities.Engine.Quantities</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public static Product<TQuantity, TQuantity> operator *(
	Quantity<TQuantity> lhs,
	Quantity<TQuantity> rhs
)
```

**C#**<br />
``` C#
public static Product<TQuantity, TQuantity> operator *(
	Quantity<TQuantity> lhs,
	Quantity<TQuantity> rhs
)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	lhs As Quantity(Of TQuantity),
	rhs As Quantity(Of TQuantity)
) As Product(Of TQuantity, TQuantity)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	lhs As Quantity(Of TQuantity),
	rhs As Quantity(Of TQuantity)
) As Product(Of TQuantity, TQuantity)
```

**C++**<br />
``` C++
public:
static Product<TQuantity, TQuantity>^ operator *(
	Quantity<TQuantity>^ lhs, 
	Quantity<TQuantity>^ rhs
)
```

**C++**<br />
``` C++
public:
static Product<TQuantity, TQuantity>^ operator *(
	Quantity<TQuantity>^ lhs, 
	Quantity<TQuantity>^ rhs
)
```

**F#**<br />
``` F#
static let inline (*)
        lhs : Quantity<'TQuantity> * 
        rhs : Quantity<'TQuantity>  : Product<'TQuantity, 'TQuantity>
```

**F#**<br />
``` F#
static let inline (*)
        lhs : Quantity<'TQuantity> * 
        rhs : Quantity<'TQuantity>  : Product<'TQuantity, 'TQuantity>
```


#### Parameters
&nbsp;<dl><dt>lhs</dt><dd>Type: <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Sundew.Quantities.Engine.Quantities.Quantity</a>(<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">*TQuantity*</a>)<br />The LHS quantity.</dd><dt>rhs</dt><dd>Type: <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Sundew.Quantities.Engine.Quantities.Quantity</a>(<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">*TQuantity*</a>)<br />The RHS quantity.</dd></dl>

#### Return Value
Type: <a href="08f024b6-c9ad-06cd-933b-f485bc9feede">Product</a>(<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">*TQuantity*</a>, <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">*TQuantity*</a>)<br />The product.

## See Also


#### Reference
<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity) Class</a><br /><a href="e5ccf8b4-e7b5-3878-68e4-547aabd4f555">Multiply Overload</a><br /><a href="d5222b46-c670-9931-a34f-f690927f328c">Sundew.Quantities.Engine.Quantities Namespace</a><br />