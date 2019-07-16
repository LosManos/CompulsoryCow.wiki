## StringExtensions

----
### Left, Right and Mid
##### The problem solved
Today's functionality for taking left, right and mid of a string is not as easy as Left$(mystring,length), Right$(mystring,length) and Mid$(mystring,startIndex,length) from the BASIC hey days.

Feel free to take Left, Right and Mid of a string without being afraid of stepping outside the string length as we are with Substr.
```csharp
"SplitAt".Left(5) => "Split"
"SplitAt".Right(2) => "At"
"SplitAt".Left(100) => "SplitAt"
"SplitAt".Mid(4,2) => "tA"
"SplitAt".Mid(5,100) => "At"
"SplitAt".Mid(6,3) => "itA"
```

----
### SplitAt
##### The problem solved
Splitting a string is often needed.  The built in Split method cannot split at a certain index or with a string as splitter.

Split a string at a certain index.
```csharp
"SplitAt".SplitAt(5) => [ "Split", "At" ]
```

Split a string at a certain string.
```csharp
"SplitAt".SplitAt("it") => [ "Spl", "At" ]
```

----
### string.SFormat that does not crash
This method is losing its value with the adoptiojn of [string interpolation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated).

##### The problem solved
The normal Microsoft string.Format _throws an exception_ when the {n} are more than the arguments.  Throwing an exception might be ok during the development phase but maybe not later on; especially during production when logging to a file.
Read this again:  If a system is running in production the log files are often the only way to search for problems.  _We want the logging to log, not throw exception._

```csharp
string.Format( "We are using {0} many {1}", "too" );
```
Will throw an exception.

Contrary SFormat
```csharp
"We are using {0} many {1}".SFormat( "too" );
```
will render to a `We are using {0} many {1}[Failed formatting. Parameter(s) missing. Parameter(s) is/are:{System.String:'too'}.]`

We could also solve the above problem with inline string concatenation like so:
```csharp
"We are using " + "too" + " many " + whatchagot.ToString();
```
but if one prefers the string.Format way then there is now a safe way to do it.
Besides; what happens if whatchagot is null?  Exception...

##### Remaining bugs and caveats
* SFormat [does not handle escaped {](https://github.com/LosManos/CompulsoryCow/issues/1).  
* As long as there is no [null dot operator](http://visualstudio.uservoice.com/forums/121579-visual-studio/suggestions/2216723-automaticaly-check-object-nullity-before-access-so)
```csharp
class MyClass{
    string MyProp{ get; set; }
}
MyClass myObject = null;
"This {0} fail".SFormat( myObject.MyProp );
```
will fail no matter which method one uses.

##### Info
log.Error( string.Format( "Method {0} threw an exception with message {1}", methodName ) );
throws an exception.  Resharper warns you but without such a tool you will get a string formatting? exception at runtime and the real exception wasn't logged.
That is why you have unit tests you might say but 1) do you really have 100% test coveraget and 2) if you know the method succeeds no test is needed.

### Parse.StringLine 
Think of it as a slightly better or more complex `string.Split` or think of it as what is called for every row in a CSV file.  
`Parse.StringLine( "abc,def" )` => [ "abc", "def" ]  
`Parse.StringLine( "abc\",\"def" )` => [ "abc\"def" ]  

### Parse.String
This method is also a `string.Split` with some extra bells and some fewer whistles. It's raison d'être is that it converts ever item to its type.
`Parse.String( "\"abc\",1, 1.0, , \"\"" )` => [ (string)"abc", (int)1, (double)1.0, (object)null, (string)"" ]

One can make the rules oneself by sending in a list of `Func<...>` that decides whether a word is a string or an int or a bool or your own type.

    var parse = new Parse(
        new ParseOptions { ImplicitString = false }, // Just some settings. We might get rid of standard settings in the future.
        new WordParser[] { (word, implicitString) => // A list of...
            new WordParseResult( word == "1", word == "1" ? bool.Parse(word) : false ),  // ...word parsers....
            new WordParseResult( word == "yes", word == "yes" ? bool.Parse(word) : false ) });  // ...run after each other.
