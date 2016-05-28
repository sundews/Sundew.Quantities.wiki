# Pressure Class
 

Represents an pressure quantity.

Represents a pressure quantity.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Sundew.Quantities.Engine.Quantities.Quantity</a>(Pressure)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="e59f1238-f586-fb0e-d3da-c55a60e04959">Sundew.Quantities.Engine.Quantities.Quantity</a>(Pressure, <a href="c0f43d9b-a5d7-90c5-464c-307b3d46515b">PressureUnitSelector</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sundew.Quantities.Mechanics.Pressure<br />
**Namespace:**&nbsp;<a href="06ae3d3a-b132-cd5d-a929-cdeefa014bdd">Sundew.Quantities.Mechanics</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public sealed class Pressure : Quantity<Pressure, PressureUnitSelector>
```

**C#**<br />
``` C#
public sealed class Pressure : Quantity<Pressure, PressureUnitSelector>
```

**VB**<br />
``` VB
Public NotInheritable Class Pressure
	Inherits Quantity(Of Pressure, PressureUnitSelector)
```

**VB**<br />
``` VB
Public NotInheritable Class Pressure
	Inherits Quantity(Of Pressure, PressureUnitSelector)
```

**C++**<br />
``` C++
public ref class Pressure sealed : public Quantity<Pressure^, PressureUnitSelector^>
```

**C++**<br />
``` C++
public ref class Pressure sealed : public Quantity<Pressure^, PressureUnitSelector^>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type Pressure =  
    class
        inherit Quantity<Pressure, PressureUnitSelector>
    end
```

**F#**<br />
``` F#
[<SealedAttribute>]
type Pressure =  
    class
        inherit Quantity<Pressure, PressureUnitSelector>
    end
```

The Pressure type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="45079455-b244-0e1a-b09e-287e5e6e657f">Pressure(Double)</a></td><td>
Initializes a new instance of the Pressure class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="08334bcd-6519-3659-b0ec-b1b1bf7f33a7">Pressure(IQuantity)</a></td><td>
Initializes a new instance of the Pressure class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="26882ad2-fda8-455e-ee7f-6d1bae25918e">Pressure(Double, IUnit)</a></td><td>
Initializes a new instance of the Pressure class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2134c351-67ed-0582-7823-91c1bcaba4ec">Pressure(Double, SelectUnit(PressureUnitSelector))</a></td><td>
Initializes a new instance of the Pressure class.</td></tr></table>&nbsp;
<a href="#pressure-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="173fab5a-5d7a-0b07-05ef-86025214acf5">Unit</a></td><td>
Gets the unit.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="e88812fe-6b45-0758-ec97-804019b1c68b">Value</a></td><td>
Gets the value.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr></table>&nbsp;
<a href="#pressure-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="064fa340-1a77-bb48-b061-29945da29ea4">CompareTo(Object)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d3844a06-6782-b705-3649-52b7010bbef9">CompareTo(TQuantity)</a></td><td>
Compares this instance the specified quantity.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="1df03a1a-4e2f-a93d-960a-c1cfe021cfd9">CompareTo(IQuantity)</a></td><td>
Compares the quantity to this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="51ced20c-ae98-b676-3390-7cbd88c53965">CreateQuantity</a></td><td>
Creates a pressure quantity.
 (Overrides <a href="c07b0985-d089-a5a7-3c5e-e32d63d23466">Quantity(TQuantity).CreateQuantity(Double, IUnit)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="6a6e208e-a539-18fb-93b8-4b0ddbffc44a">CreateUnitSelector</a></td><td>
Creates the pressure unit selector.
 (Overrides <a href="d631c4ec-3c2a-1c24-e558-9a910e7636c8">Quantity(TQuantity, TUnitSelector).CreateUnitSelector()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="1647067d-1686-b31e-9745-ef477958d4b5">Cubed</a></td><td>
Cubes this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="babee52d-2af0-2396-435e-5537e293cb89">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b7b4ac04-12a5-1222-e2db-f374faf3c589">Equals(TQuantity)</a></td><td>
Checks if this instance is equal to the specified quantity.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c413f16d-8a30-f691-0f06-eda4b948f90f">Equals(IQuantity)</a></td><td>
Determines whether the specified quantity is equal to this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="218fe732-50e6-4ec8-3f20-1fd3473f99cd">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="739d9725-b74a-7d5f-836f-961e5d2374fc">GetResult</a></td><td>
Gets the result.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="366b4ccb-5d51-d8d8-933e-13dd2ad2deb6">Interval</a></td><td>
Creates a interval based on the specified min, max and unit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="22373b1e-3044-e44a-b294-2c2b2ce5b738">Squared</a></td><td>
Squares this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="223e3ce4-95e3-d1c6-fd4c-c5512c496e25">ToDouble(IUnit)</a></td><td>
Converts this object to a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> using the specified unit.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f8eff51b-4c03-dd8b-1e17-3df36ac3c098">ToDouble(SelectUnit(TUnitSelector))</a></td><td>
Converts this object to a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> using the unit specified by the [!:TUnitSelector].
 (Inherited from <a href="e59f1238-f586-fb0e-d3da-c55a60e04959">Quantity(TQuantity, TUnitSelector)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2ad64abe-17e2-0df1-9281-20da1fbe34a1">ToQuantity</a></td><td>
Converts this object to a <a href="c87ff6a4-956d-7190-c60c-332a25f98666">IQuantity</a> using the unit specified by the <a href="3897f817-28a6-5abe-23a3-180114cd4b89">IUnit</a>.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="585a1d9b-98f6-46a9-649a-0c729c63c5ea">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="fcc8bbea-bfd4-5377-31a9-d1354256b6bb">ToString(IFormatProvider)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="fe216c1c-e046-dfaf-651f-2ff0041b7009">ToString(String)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="15381e4a-1dff-eb99-e7f3-d86547b683d5">ToString(UnitFormat)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2170f25c-cbda-a444-8ed1-e3e8e6887b64">ToString(String, IFormatProvider)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="da4d9de5-0312-e7ad-e864-b53189e0511f">ToString(UnitFormat, IFormatProvider)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c8d62a20-e1ac-c2fd-8db0-041c75c78b2a">ToString(UnitFormat, String)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f3f6d95d-1753-9541-03fe-283b5e2a6d93">ToString(UnitFormat, String, IFormatProvider)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cb844171-803d-a012-3fb6-3c1b252c2e14">ToUnit(IUnit)</a></td><td>
Converts this object to a [!:TQuantity] using the specified unit.
 (Inherited from <a href="c025c4ab-a8f6-7a7e-5135-136e8154e52a">Quantity(TQuantity)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e505e713-dd1f-9a9b-664a-15695811e525">ToUnit(SelectUnit(TUnitSelector))</a></td><td>
Converts this object to a [!:TQuantity] using the unit specified by the [!:TUnitSelector].
 (Inherited from <a href="e59f1238-f586-fb0e-d3da-c55a60e04959">Quantity(TQuantity, TUnitSelector)</a>.)</td></tr></table>&nbsp;
<a href="#pressure-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="9fae4950-ff03-462f-751e-b7d6edcb82a2">Decrement</a></td><td>
Decrements the specified LHS with 1.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="7559f3a9-f817-2df5-59c6-ec2c00aafc7f">Increment</a></td><td>
Increments the specified LHS with 1.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="fb9bc5cf-9e1a-5a89-ef86-7498efb9377b">Multiply</a></td><td>
Multiplies the specified LHS and RHS.</td></tr></table>&nbsp;
<a href="#pressure-class">Back to Top</a>

## See Also


#### Reference
<a href="06ae3d3a-b132-cd5d-a929-cdeefa014bdd">Sundew.Quantities.Mechanics Namespace</a><br />