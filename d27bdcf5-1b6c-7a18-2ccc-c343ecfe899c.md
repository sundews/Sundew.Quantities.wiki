# DistanceUnitSelector Class
 

Unit selector for <a href="d747048d-f838-e26f-8eb0-02e1ff70f601">Distance</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">Sundew.Quantities.Engine.UnitSelection.ExponentSelector</a>(<a href="96b6a3e2-1e86-803e-0cc0-ef8f670b3050">IDistanceUnitSelector</a>, <a href="4c5ca1d3-4a03-1b91-661a-4e9074002de9">IPrefixedDistanceUnitSelector</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="165c357e-fcb8-c692-79f3-0fefed9168bc">Sundew.Quantities.Engine.UnitSelection.PrefixSelector</a>(<a href="96b6a3e2-1e86-803e-0cc0-ef8f670b3050">IDistanceUnitSelector</a>, <a href="4c5ca1d3-4a03-1b91-661a-4e9074002de9">IPrefixedDistanceUnitSelector</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sundew.Quantities.Spatial.UnitSelection.DistanceUnitSelector<br />
**Namespace:**&nbsp;<a href="c5244b7f-4e83-4002-69d6-6cbe1775fc0e">Sundew.Quantities.Spatial.UnitSelection</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public class DistanceUnitSelector : PrefixSelector<IDistanceUnitSelector, IPrefixedDistanceUnitSelector>, 
	IPrefixedDistanceUnitSelector, IPrefixSelector<IDistanceUnitSelector>, IDistanceUnitSelector, IUnitSelector
```

**C#**<br />
``` C#
public class DistanceUnitSelector : PrefixSelector<IDistanceUnitSelector, IPrefixedDistanceUnitSelector>, 
	IPrefixedDistanceUnitSelector, IPrefixSelector<IDistanceUnitSelector>, IDistanceUnitSelector, IUnitSelector
```

**VB**<br />
``` VB
Public Class DistanceUnitSelector
	Inherits PrefixSelector(Of IDistanceUnitSelector, IPrefixedDistanceUnitSelector)
	Implements IPrefixedDistanceUnitSelector, IPrefixSelector(Of IDistanceUnitSelector), 
	IDistanceUnitSelector, IUnitSelector
```

**VB**<br />
``` VB
Public Class DistanceUnitSelector
	Inherits PrefixSelector(Of IDistanceUnitSelector, IPrefixedDistanceUnitSelector)
	Implements IPrefixedDistanceUnitSelector, IPrefixSelector(Of IDistanceUnitSelector), 
	IDistanceUnitSelector, IUnitSelector
```

**C++**<br />
``` C++
public ref class DistanceUnitSelector : public PrefixSelector<IDistanceUnitSelector^, IPrefixedDistanceUnitSelector^>, 
	IPrefixedDistanceUnitSelector, IPrefixSelector<IDistanceUnitSelector^>, IDistanceUnitSelector, IUnitSelector
```

**C++**<br />
``` C++
public ref class DistanceUnitSelector : public PrefixSelector<IDistanceUnitSelector^, IPrefixedDistanceUnitSelector^>, 
	IPrefixedDistanceUnitSelector, IPrefixSelector<IDistanceUnitSelector^>, IDistanceUnitSelector, IUnitSelector
```

**F#**<br />
``` F#
type DistanceUnitSelector =  
    class
        inherit PrefixSelector<IDistanceUnitSelector, IPrefixedDistanceUnitSelector>
        interface IPrefixedDistanceUnitSelector
        interface IPrefixSelector<IDistanceUnitSelector>
        interface IDistanceUnitSelector
        interface IUnitSelector
    end
```

**F#**<br />
``` F#
type DistanceUnitSelector =  
    class
        inherit PrefixSelector<IDistanceUnitSelector, IPrefixedDistanceUnitSelector>
        interface IPrefixedDistanceUnitSelector
        interface IPrefixSelector<IDistanceUnitSelector>
        interface IDistanceUnitSelector
        interface IUnitSelector
    end
```

The DistanceUnitSelector type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="129f6a32-b6d7-67e8-df52-3c1b61ed2620">DistanceUnitSelector</a></td><td>
Initializes a new instance of the DistanceUnitSelector class</td></tr></table>&nbsp;
<a href="#distanceunitselector-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="466d2126-cb9d-163c-ec8d-14c2e80774f5">Atto</a></td><td>
Gets the atto.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="eb6ef159-e444-a0a0-ea7e-71ea65a4b4d7">BaseUnit</a></td><td>
Gets the base unit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="6f73e6cf-95da-121c-147f-b735d60d9543">Centi</a></td><td>
Gets the centi.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="d1159eac-460e-ae15-54b3-856de6ec3246">Cubic</a></td><td>
Gets the cubic.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="91b8c1e0-2b96-6eda-e5e5-0eb403f61a96">Deca</a></td><td>
Gets the deca.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ad783bda-d78e-0c53-5ee6-3a35e8ab8306">Deci</a></td><td>
Gets the deci.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="eca57393-fd0c-f0c7-b6e0-557882345512">Exa</a></td><td>
Gets the exa.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="e8ce84a0-2acf-3a81-ad2c-db4bb467231d">Feet</a></td><td>
Gets the foot.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="aefe11fd-de88-6a76-8cbd-4831f0f9a15c">Femto</a></td><td>
Gets the femto.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ff83a8f4-2a11-16bc-05dd-670de0408687">Giga</a></td><td>
Gets the giga.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="270ca7ee-9f94-a0c2-ee15-31670d5ea3a6">Hecto</a></td><td>
Gets the hecto.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="f21e0730-f3e3-94f4-88d2-0e0752cb6efc">Inches</a></td><td>
Gets the inch.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="3d0ec3e1-7464-b166-fc0f-13f04c5c118a">Kilo</a></td><td>
Gets the kilo.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="553e7dff-be20-f72b-9240-696f2f4358fe">Mega</a></td><td>
Gets the mega.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="97abb135-11c4-8bef-2e31-c661e58a3153">Meters</a></td><td>
Gets the meter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9490b004-bd81-40ba-4b4b-02c435f26d42">Micro</a></td><td>
Gets the micro.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="cd4509f1-14b7-8edf-0537-358717bc9aea">Miles</a></td><td>
Gets the mile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="359855ba-09e7-1c52-2fc3-42e4b2fabb3b">Milli</a></td><td>
Gets the milli.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9eb68e84-c1b7-2153-ef03-bb8cf86bebf3">Nano</a></td><td>
Gets the nano.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="c129dc19-4edc-db74-bd63-7b96c99ffe3e">NauticalMiles</a></td><td>
Gets the nautical mile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="620f43ca-a56e-6dd4-cfcd-c34be8be46b1">Peta</a></td><td>
Gets the peta.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="4896aded-ffc2-0419-23e9-ba92c139864a">Pico</a></td><td>
Gets the pico.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="816d76ef-7272-4114-c95d-2ca01096e360">Quartic</a></td><td>
Gets the quartic.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="42ce7845-7fd6-4091-9611-3adb52ab458f">Quintic</a></td><td>
Gets the quintic.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="84527042-e7e5-5f56-c737-11f89e1ebdef">Square</a></td><td>
Gets the square.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ff6dcae6-b9cf-0a0b-fcdc-72dc7b6a517a">Tera</a></td><td>
Gets the tera.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="e47d4125-5015-44d4-dd08-1686d097d27f">Yards</a></td><td>
Gets the yard.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="613cb938-d9b8-ca40-5f17-7d0b7435edc9">Yocto</a></td><td>
Gets the yocto.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7357c5a8-9329-ace1-b476-f5cadef7247c">Yotta</a></td><td>
Gets the yotta.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7dd775bd-123c-6a97-d7bb-9d6411c60ac8">Zepto</a></td><td>
Gets the zepto.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ff5a3d33-d230-a410-8184-1a53f1f3107f">Zetta</a></td><td>
Gets the zetta.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr></table>&nbsp;
<a href="#distanceunitselector-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="a2df30c6-83ec-11f6-dcac-626b14e22411">By</a></td><td>
Specifies the prefix by the specified factor.
 (Inherited from <a href="165c357e-fcb8-c692-79f3-0fefed9168bc">PrefixSelector(TUnits, TPrefixedUnits)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e241d378-e61f-f992-802a-764d5f11c5a8">GetDefaultUnits</a></td><td>
Gets the default units.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="56fb0394-edaa-304c-678f-ed7fbad0c30f">GetPrefixesAndUnits</a></td><td>
Gets the derived units.
 (Overrides <a href="92559d3d-c5c1-fa27-d276-465f940f5a9e">ExponentSelector(TUnits, TPrefixesAndUnits).GetPrefixesAndUnits()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="ac598c73-0e35-da27-6a52-e2fc07d3e1fa">GetUnits</a></td><td>
Gets the units.
 (Overrides <a href="7d6ca074-b4b1-33d8-a69f-1ee27b6f154f">PrefixSelector(TUnits, TPrefixedUnits).GetUnits()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="214fcc9b-ca81-28f6-fb74-95e1cc857082">P</a></td><td>
Wraps the specified <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a> in a <a href="3e67f7fc-8c56-cae7-ea0d-cf247f8feafd">ParenthesisExpression</a>.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d6108429-ee17-cdeb-9149-80f1659db0ce">SpecifyExponent</a></td><td>
Specifies the exponent.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="9bdd52ae-94d3-e444-9288-e473c6a01963">SpecifyPrefix</a></td><td>
Specifies the prefix.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ce4df6e9-fdda-d814-6ba2-a23e84aaf049">SpecifyUnit</a></td><td>
Selects the unit based on the specified magnitude, prefix and base unit.
 (Inherited from <a href="d3ea8212-85e3-be36-d7c2-c31d32e2e0d6">ExponentSelector(TUnits, TPrefixesAndUnits)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#distanceunitselector-class">Back to Top</a>

## See Also


#### Reference
<a href="c5244b7f-4e83-4002-69d6-6cbe1775fc0e">Sundew.Quantities.Spatial.UnitSelection Namespace</a><br />