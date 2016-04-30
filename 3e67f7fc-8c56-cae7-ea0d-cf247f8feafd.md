# ParenthesisExpression Class
 

Represents parentheses in an expression.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.Expression</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Sundew.Quantities.Engine.Representations.Hierarchical.Expressions.ParenthesisExpression<br />
**Namespace:**&nbsp;<a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public sealed class ParenthesisExpression : Expression, 
	IEquatable<ParenthesisExpression>
```

**C#**<br />
``` C#
public sealed class ParenthesisExpression : Expression, 
	IEquatable<ParenthesisExpression>
```

**VB**<br />
``` VB
Public NotInheritable Class ParenthesisExpression
	Inherits Expression
	Implements IEquatable(Of ParenthesisExpression)
```

**VB**<br />
``` VB
Public NotInheritable Class ParenthesisExpression
	Inherits Expression
	Implements IEquatable(Of ParenthesisExpression)
```

**C++**<br />
``` C++
public ref class ParenthesisExpression sealed : public Expression, 
	IEquatable<ParenthesisExpression^>
```

**C++**<br />
``` C++
public ref class ParenthesisExpression sealed : public Expression, 
	IEquatable<ParenthesisExpression^>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ParenthesisExpression =  
    class
        inherit Expression
        interface IEquatable<ParenthesisExpression>
    end
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ParenthesisExpression =  
    class
        inherit Expression
        interface IEquatable<ParenthesisExpression>
    end
```

The ParenthesisExpression type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="1b8961de-1bd1-df7f-6a9b-061dd497982b">ParenthesisExpression</a></td><td>
Initializes a new instance of the ParenthesisExpression class.</td></tr></table>&nbsp;
<a href="#parenthesisexpression-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="8652ccb5-fbbd-87da-864d-1b80e8267bcc">Expression</a></td><td>
Gets the expression.</td></tr></table>&nbsp;
<a href="#parenthesisexpression-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3fd27e7e-bb93-b2f5-66e5-e12633054b16">Equals(ParenthesisExpression)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="85dd2f82-c247-05fc-1fab-8bffb147ccec">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f27dafa6-2386-3042-a373-741704b06d7c">Visit(TParameter, TResult)(IExpressionVisitor(TParameter, TResult), TParameter)</a></td><td>
Visits the specified expression visitor.
 (Inherited from <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="90d0630c-db0d-3786-41fe-02af3b647ebd">Visit(TParameter, TResult)(IExpressionVisitor(TParameter, TResult), TParameter)</a></td><td>
Visits the specified expression visitor.
 (Overrides <a href="f27dafa6-2386-3042-a373-741704b06d7c">Expression.Visit(TParameter, TResult)(IExpressionVisitor(TParameter, TResult), TParameter)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="41a4b205-5f90-687c-1c12-081a2fa7eed8">Visit(TParameter1, TParameter2, TResult)(IExpressionVisitor(TParameter1, TParameter2, TResult), TParameter1, TParameter2)</a></td><td>
Visits the specified expression visitor.
 (Inherited from <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="472482c9-c50a-ea5e-eddc-d62697cfcf5a">Visit(TParameter1, TParameter2, TResult)(IExpressionVisitor(TParameter1, TParameter2, TResult), TParameter1, TParameter2)</a></td><td>
Visits the specified expression visitor.
 (Overrides <a href="41a4b205-5f90-687c-1c12-081a2fa7eed8">Expression.Visit(TParameter1, TParameter2, TResult)(IExpressionVisitor(TParameter1, TParameter2, TResult), TParameter1, TParameter2)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="1dd3b4c7-a5eb-442e-a70a-34f5b59d5946">Visit(TParameter1, TParameter2, TParameter3, TResult)(IExpressionVisitor(TParameter1, TParameter2, TParameter3, TResult), TParameter1, TParameter2, TParameter3)</a></td><td>
Visits the specified expression visitor.
 (Inherited from <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="a1d7c801-498d-88de-111d-5c03893b809c">Visit(TParameter1, TParameter2, TParameter3, TResult)(IExpressionVisitor(TParameter1, TParameter2, TParameter3, TResult), TParameter1, TParameter2, TParameter3)</a></td><td>
Visits the specified expression visitor.
 (Overrides <a href="1dd3b4c7-a5eb-442e-a70a-34f5b59d5946">Expression.Visit(TParameter1, TParameter2, TParameter3, TResult)(IExpressionVisitor(TParameter1, TParameter2, TParameter3, TResult), TParameter1, TParameter2, TParameter3)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d02537c1-d22a-af05-af49-c05edba80cbf">Visit(TParameter1, TParameter2, TParameter3, TParameter4, TResult)(IExpressionVisitor(TParameter1, TParameter2, TParameter3, TParameter4, TResult), TParameter1, TParameter2, TParameter3, TParameter4)</a></td><td>
Visits the specified expression visitor.
 (Inherited from <a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="76acc6b6-3fc5-5bff-6905-1c3f3ede03fe">Visit(TParameter1, TParameter2, TParameter3, TParameter4, TResult)(IExpressionVisitor(TParameter1, TParameter2, TParameter3, TParameter4, TResult), TParameter1, TParameter2, TParameter3, TParameter4)</a></td><td>
Visits the specified expression visitor.
 (Overrides <a href="d02537c1-d22a-af05-af49-c05edba80cbf">Expression.Visit(TParameter1, TParameter2, TParameter3, TParameter4, TResult)(IExpressionVisitor(TParameter1, TParameter2, TParameter3, TParameter4, TResult), TParameter1, TParameter2, TParameter3, TParameter4)</a>.)</td></tr></table>&nbsp;
<a href="#parenthesisexpression-class">Back to Top</a>

## See Also


#### Reference
<a href="d39c4dd4-3dd4-5bc3-22c9-ec5ff3482cdf">Sundew.Quantities.Engine.Representations.Hierarchical.Expressions Namespace</a><br />