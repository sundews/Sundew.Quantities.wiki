# IExpressionVisitor(*TParameter1*, *TParameter2*, *TParameter3*, *TResult*) Interface
 

Interface for implementing the an expression visitor with three parameters.

**Namespace:**&nbsp;<a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.2.0 (1.0.2.0)

## Syntax

**C#**<br />
``` C#
public interface IExpressionVisitor<in TParameter1, in TParameter2, in TParameter3, out TResult> : IVisitor<Expression, TParameter1, TParameter2, TParameter3, TResult>

```

**C#**<br />
``` C#
public interface IExpressionVisitor<in TParameter1, in TParameter2, in TParameter3, out TResult> : IVisitor<Expression, TParameter1, TParameter2, TParameter3, TResult>

```

**VB**<br />
``` VB
Public Interface IExpressionVisitor(Of In TParameter1, In TParameter2, In TParameter3, Out TResult)
	Inherits IVisitor(Of Expression, TParameter1, TParameter2, TParameter3, TResult)
```

**VB**<br />
``` VB
Public Interface IExpressionVisitor(Of In TParameter1, In TParameter2, In TParameter3, Out TResult)
	Inherits IVisitor(Of Expression, TParameter1, TParameter2, TParameter3, TResult)
```

**C++**<br />
``` C++
generic<typename TParameter1, typename TParameter2, typename TParameter3, typename TResult>
public interface class IExpressionVisitor : IVisitor<Expression^, TParameter1, TParameter2, TParameter3, TResult>
```

**C++**<br />
``` C++
generic<typename TParameter1, typename TParameter2, typename TParameter3, typename TResult>
public interface class IExpressionVisitor : IVisitor<Expression^, TParameter1, TParameter2, TParameter3, TResult>
```

**F#**<br />
``` F#
type IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TResult> =  
    interface
        interface IVisitor<Expression, 'TParameter1, 'TParameter2, 'TParameter3, 'TResult>
    end
```

**F#**<br />
``` F#
type IExpressionVisitor<'TParameter1, 'TParameter2, 'TParameter3, 'TResult> =  
    interface
        interface IVisitor<Expression, 'TParameter1, 'TParameter2, 'TParameter3, 'TResult>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TParameter1</dt><dd>The type of the parameter1.</dd><dt>TParameter2</dt><dd>The type of the parameter2.</dd><dt>TParameter3</dt><dd>The type of the parameter3.</dd><dt>TResult</dt><dd>The type of the result.</dd></dl>&nbsp;
The IExpressionVisitor(TParameter1, TParameter2, TParameter3, TResult) type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7bbf4b7b-b02c-0caa-c7ff-63901742b79c">Constant</a></td><td>
Visits a <a href="d61244b7-f245-960e-ae2f-d79a0284aa62">ConstantExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d462fb31-bb6f-d71c-ae1e-81de429b672d">Divide</a></td><td>
Visits a <a href="6e95b6a4-b7b2-910d-47a9-76619349b449">DivisionExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4bdfc7ca-1e7c-04ff-9473-e4bb2905f4a7">Magnitude</a></td><td>
Visits a <a href="ddb6f629-d38c-8ff6-673d-62f8d4b28c23">MagnitudeExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2c23b3a5-ca4e-502f-ffb9-8163f467caf5">Multiply</a></td><td>
Visits a <a href="a045cb0d-653f-e2ad-b811-efca76770ed1">MultiplicationExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d4bb0d26-f3ef-00e3-8e8c-e376d1b79874">Parenthesis</a></td><td>
Visits a <a href="3e67f7fc-8c56-cae7-ea0d-cf247f8feafd">ParenthesisExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="fe147adb-96fc-9c9a-72b2-b8d3c6ceb884">Unit</a></td><td>
Visits a <a href="2a6e2c63-0634-3c57-5260-d2b8be40ab67">UnitExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c0ce4346-b68b-deed-e481-0d67c4d08e58">Variable</a></td><td>
Visits a <a href="96cfec3f-0547-0bbd-3cb0-138e929d5969">VariableExpression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Visit</td><td> (Inherited from IVisitor(<a href="4849546d-df05-3ef4-6bdd-0f606c21d87f">Expression</a>, *TParameter1*, *TParameter2*, *TParameter3*, *TResult*).)</td></tr></table>&nbsp;
<a href="#iexpressionvisitor(*tparameter1*,-*tparameter2*,-*tparameter3*,-*tresult*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="56d18a10-a811-083f-b921-98b58563090d">Sundew.Quantities.Engine.Representations.Hierarchical.Visitors Namespace</a><br />