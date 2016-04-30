# LexicalAnalyzer.Analyze Method 
 

Analyzes the specified input and generates a list of lexemes.

**Namespace:**&nbsp;<a href="c7b52059-9ee6-ab6f-456f-3d00f6160d21">Sundew.Quantities.Engine.Representations.Hierarchical.Parsing.LexicalAnalysis</a><br />**Assembly:**&nbsp;Sundew.Quantities (in Sundew.Quantities.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public Result<Lexemes, LexicalError> Analyze(
	string input,
	bool throwOnError
)
```

**C#**<br />
``` C#
public Result<Lexemes, LexicalError> Analyze(
	string input,
	bool throwOnError
)
```

**VB**<br />
``` VB
Public Function Analyze ( 
	input As String,
	throwOnError As Boolean
) As Result(Of Lexemes, LexicalError)
```

**VB**<br />
``` VB
Public Function Analyze ( 
	input As String,
	throwOnError As Boolean
) As Result(Of Lexemes, LexicalError)
```

**C++**<br />
``` C++
public:
virtual Result<Lexemes^, LexicalError^>^ Analyze(
	String^ input, 
	bool throwOnError
) sealed
```

**C++**<br />
``` C++
public:
virtual Result<Lexemes^, LexicalError^>^ Analyze(
	String^ input, 
	bool throwOnError
) sealed
```

**F#**<br />
``` F#
abstract Analyze : 
        input : string * 
        throwOnError : bool -> Result<Lexemes, LexicalError> 
override Analyze : 
        input : string * 
        throwOnError : bool -> Result<Lexemes, LexicalError> 
```

**F#**<br />
``` F#
abstract Analyze : 
        input : string * 
        throwOnError : bool -> Result<Lexemes, LexicalError> 
override Analyze : 
        input : string * 
        throwOnError : bool -> Result<Lexemes, LexicalError> 
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The input.</dd><dt>throwOnError</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` an exception will be thrown on error.</dd></dl>

#### Return Value
Type: Result(<a href="09e56ac4-5e06-17e1-5285-c008a05183b2">Lexemes</a>, <a href="ac713db2-3b8e-487c-de43-96535da0f36d">LexicalError</a>)<br />A <a href="09e56ac4-5e06-17e1-5285-c008a05183b2">Lexemes</a>.

#### Implements
<a href="e0b3e38b-6288-1846-3e35-56cfc9323612">ILexicalAnalyzer.Analyze(String, Boolean)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="3fd7a3fb-7d4a-98c5-a107-63bdcab708cd">LexicalException</a></td><td>Thrown if input is invalid.</td></tr></table>

## See Also


#### Reference
<a href="31e13d7c-98b3-0dc2-3a34-3276d1b807ca">LexicalAnalyzer Class</a><br /><a href="c7b52059-9ee6-ab6f-456f-3d00f6160d21">Sundew.Quantities.Engine.Representations.Hierarchical.Parsing.LexicalAnalysis Namespace</a><br />