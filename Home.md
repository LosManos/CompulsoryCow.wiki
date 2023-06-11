# CompulsoryCow

Useful functionality in Dotnet/C#. Will in the future take over from [CompulsoryCat](http://code.google.com/p/compulsorycat/) of [Selfelected](http://www.selfelected.com/) fame.

[CompulsoryCow.AreEqual](AreEqual)  
[Compulsorycow.CharacterSeparated](CharacterSeparated)  
[CompulsoryCow.DateTimeAbstractions](DateTimeAbstractions)  
[CompulsoryCow.AssemblyAbstractions](AssemblyAbstractions)  
[CompulsoryCow.DeSerialiser](DeSerialiser)  
[CompulsoryCow.IsEqualsImplemented](IsEqualsImplemented) Note: Deprecated, use IsImplemented instead.  
[CompulsoryCow.IsImplemented](IsImplemented)  
[CompulsoryCow.Meta](Meta)  
[CompulsoryCow.Permutation](Permutation)  
[CompulsoryCow.ReachIn](ReachIn)  
[CompulsoryCow.StringExtensions](StringExtensions)

## The projects might contain in the future:
* SqlServer exceptions are notorious for having crucial data in the message and in an [integer](http://stackoverflow.com/questions/6221951/sqlexception-catch-and-handling) or in the [free text message](http://stackoverflow.com/questions/6982647/smart-way-to-get-unique-index-name-from-sqlexception-message). The plan is to create a library that can parse the message and return an exception that contains the information is a more technical fashion so it can be understood by a computer. The library might have to read meta data from the database server and then this functionality should be moved to a library of its own so as to not dirty CompulsoryCow with SqlServer dependencies. Another complications are different Sqlserver versions and different languages. A Spanish Sqlserver might return different error messages than an "English".
* A Linq method that returns true if [all items in a list are equal](http://stackoverflow.com/questions/1628658/linq-check-whether-two-list-are-the-same).
* See [enhancements](https://github.com/LosManos/CompulsoryCow/issues?q=is%3Aissue+is%3Aopen+is%3Aenhancement)