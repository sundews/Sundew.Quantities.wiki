# DerivedUnit Class
 

Represents a base unit.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Sundew.Quantities.Engine.Units.DerivedUnit<br />
**Namespace:**&nbsp;<a href="a28c5e2c-040e-11ed-52ee-5d91c1d12cdc">Sundew.Quantities.Engine.Units</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public class DerivedUnit : IUnit, 
	IConvertToAndFromBase, IEquatable<IUnit>
```

**C#**<br />
``` C#
public class DerivedUnit : IUnit, 
	IConvertToAndFromBase, IEquatable<IUnit>
```

**VB**<br />
``` VB
Public Class DerivedUnit
	Implements IUnit, IConvertToAndFromBase, IEquatable(Of IUnit)
```

**VB**<br />
``` VB
Public Class DerivedUnit
	Implements IUnit, IConvertToAndFromBase, IEquatable(Of IUnit)
```

**C++**<br />
``` C++
public ref class DerivedUnit : IUnit, 
	IConvertToAndFromBase, IEquatable<IUnit^>
```

**C++**<br />
``` C++
public ref class DerivedUnit : IUnit, 
	IConvertToAndFromBase, IEquatable<IUnit^>
```

**F#**<br />
``` F#
type DerivedUnit =  
    class
        interface IUnit
        interface IConvertToAndFromBase
        interface IEquatable<IUnit>
    end
```

**F#**<br />
``` F#
type DerivedUnit =  
    class
        interface IUnit
        interface IConvertToAndFromBase
        interface IEquatable<IUnit>
    end
```

The DerivedUnit type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="64a499a4-37b5-c073-7249-89cb260ce4d7">DerivedUnit(Expression)</a></td><td>
Initializes a new instance of the DerivedUnit class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cb1d7fa6-be99-ac38-43bc-44837dec3731">DerivedUnit(String, Expression)</a></td><td>
Initializes a new instance of the DerivedUnit class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="6d6d48e1-f1c4-de43-65af-3e08a1317a18">DerivedUnit(Prefix, String, Expression)</a></td><td>
Initializes a new instance of the DerivedUnit class.</td></tr></table>&nbsp;
<a href="#derivedunit-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="5a3dc24f-5bb3-ac68-17a4-3058e102caa3">BaseUnit</a></td><td>
Gets the base unit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="cc9e85fe-4b7f-d53a-02b7-bf4a26d95f50">Notation</a></td><td>
Gets the notation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="19300bdc-e407-1983-e723-a67d5c3db5d4">PrefixFactor</a></td><td>
Gets the prefix factor.</td></tr></table>&nbsp;
<a href="#derivedunit-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3481f67f-dce7-7b60-a7d9-911637c0df65">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e0817d8e-de3f-a74c-8bdb-704cd0560ce3">Equals(IUnit)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="123bd11e-a0d4-b052-6cd3-3f4ce23778be">FormatValue</a></td><td>
Formats the value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8ceb4bf1-208b-debd-4476-fc4ed7441fbc">FromBase</a></td><td>
Converts the specified value from the SI base value into the unit value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ec219b9c-3fe7-72de-6d3e-0105b91fd548">GetBaseExpression</a></td><td>
The base expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4a9eb9b8-2a3d-001c-e895-15d4dbf309a6">GetBaseNotation</a></td><td>
Gets the base notation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="bb0eb15e-acc8-168d-6378-0c7fff161b92">GetExpression</a></td><td>
The expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cb386399-34a6-14d4-391b-7cc978c101b2">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="934ccc1b-a2bd-c5b6-e4d2-03e3a728cd01">GetNotation</a></td><td>
Gets the notation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="75ff4de4-5481-3432-a704-e1c4e31d9110">GetNotationWithoutPrefix</a></td><td>
Gets the notation without prefix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4678eb25-7663-0825-3a64-183550514924">GetPrefixedUnit</a></td><td>
Gets the prefixed unit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="bd0dec13-d729-12e2-d21d-a75b6709330d">ToBase</a></td><td>
Converts the specified value into the unit's base value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="40f6275d-2cf3-d41a-821b-2db78ce3ce39">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#derivedunit-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="e111d166-ecd7-b475-3abe-1081314fc9d5">Implicit(DerivedUnit to Expression)</a></td><td>
Gets the expression for the specified unit.</td></tr></table>&nbsp;
<a href="#derivedunit-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b03cd9ba-6007-37a3-14c1-9a6d3edda69d">Exp</a></td><td>
Raises the specified LHS into the power of the RHS.
 (Defined by <a href="63c9cb73-c90b-c07d-b280-5a64b5e3a0a5">UnitExtensions</a>.)</td></tr></table>&nbsp;
<a href="#derivedunit-class">Back to Top</a>

## See Also


#### Reference
<a href="a28c5e2c-040e-11ed-52ee-5d91c1d12cdc">Sundew.Quantities.Engine.Units Namespace</a><br />