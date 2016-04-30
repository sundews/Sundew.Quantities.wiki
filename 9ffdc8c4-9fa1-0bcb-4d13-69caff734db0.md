# ConstantFlatIdentifierRepresentation Class
 

Flat representation of a constant value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Sundew.Quantities.Engine.Representations.Conversion.ConstantFlatIdentifierRepresentation<br />
**Namespace:**&nbsp;<a href="1d3e3051-33cd-b523-f02d-dead509b6945">Sundew.Quantities.Engine.Representations.Conversion</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public sealed class ConstantFlatIdentifierRepresentation : IFlatIdentifierRepresentation, 
	IEquatable<IFlatIdentifierRepresentation>, IEquatable<ConstantFlatIdentifierRepresentation>
```

**C#**<br />
``` C#
public sealed class ConstantFlatIdentifierRepresentation : IFlatIdentifierRepresentation, 
	IEquatable<IFlatIdentifierRepresentation>, IEquatable<ConstantFlatIdentifierRepresentation>
```

**VB**<br />
``` VB
Public NotInheritable Class ConstantFlatIdentifierRepresentation
	Implements IFlatIdentifierRepresentation, IEquatable(Of IFlatIdentifierRepresentation), 
	IEquatable(Of ConstantFlatIdentifierRepresentation)
```

**VB**<br />
``` VB
Public NotInheritable Class ConstantFlatIdentifierRepresentation
	Implements IFlatIdentifierRepresentation, IEquatable(Of IFlatIdentifierRepresentation), 
	IEquatable(Of ConstantFlatIdentifierRepresentation)
```

**C++**<br />
``` C++
public ref class ConstantFlatIdentifierRepresentation sealed : IFlatIdentifierRepresentation, 
	IEquatable<IFlatIdentifierRepresentation^>, IEquatable<ConstantFlatIdentifierRepresentation^>
```

**C++**<br />
``` C++
public ref class ConstantFlatIdentifierRepresentation sealed : IFlatIdentifierRepresentation, 
	IEquatable<IFlatIdentifierRepresentation^>, IEquatable<ConstantFlatIdentifierRepresentation^>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ConstantFlatIdentifierRepresentation =  
    class
        interface IFlatIdentifierRepresentation
        interface IEquatable<IFlatIdentifierRepresentation>
        interface IEquatable<ConstantFlatIdentifierRepresentation>
    end
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ConstantFlatIdentifierRepresentation =  
    class
        interface IFlatIdentifierRepresentation
        interface IEquatable<IFlatIdentifierRepresentation>
        interface IEquatable<ConstantFlatIdentifierRepresentation>
    end
```

The ConstantFlatIdentifierRepresentation type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="393b4dcf-8a3c-feb1-daf8-a225167875f8">ConstantFlatIdentifierRepresentation</a></td><td>
Initializes a new instance of the ConstantFlatIdentifierRepresentation class.</td></tr></table>&nbsp;
<a href="#constantflatidentifierrepresentation-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="a3be47dd-0f37-db3f-a9be-5d676457eb20">Constant</a></td><td>
Gets the constant.</td></tr></table>&nbsp;
<a href="#constantflatidentifierrepresentation-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8f2bd3f9-4060-f1ec-f6b9-e8993e9ea302">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="9f287abf-7e63-185a-c7bc-ccd39da74ed1">Equals(ConstantFlatIdentifierRepresentation)</a></td><td>
Determines whether the specified ConstantFlatIdentifierRepresentation, is equal to this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="23aa8134-1ced-9704-2e18-58a2f95f05d2">Equals(IFlatIdentifierRepresentation)</a></td><td>
Determines whether the specified <a href="eb32d5dd-3a97-72a5-5af0-1165c6d92203">IFlatIdentifierRepresentation</a>, is equal to this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="47e06a9c-9ef9-7413-21bc-0da48ac93b2d">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="72c50f5a-2469-5a3e-2f77-947293d68a1f">ToResultingExpression</a></td><td>
Converts this instance to the resulting expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="452128ac-2c28-b9df-b28c-dbbaae17d599">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#constantflatidentifierrepresentation-class">Back to Top</a>

## See Also


#### Reference
<a href="1d3e3051-33cd-b523-f02d-dead509b6945">Sundew.Quantities.Engine.Representations.Conversion Namespace</a><br />