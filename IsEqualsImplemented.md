## CompulsoryCow.IsEqualsImplemented

NOTE: Deprecated, use IsImplemented instead.

### Does
* HasEqualsBeenDeclared method for telling if a class has explicitly declared the Equals method at all.
* IsEqualsImplementedCorrectly method for telling if a class has implemented the Equals method correctly.

### HasEqualsBeenDeclared
#### The problem solved
Is an explicit Equals declared for a class or not? This method will answer True or False for that. Quite limited usefulness.

### IsEqualsImplementedCorrectly
#### The problem solved
It is easy to implement Equals. With today's tools it is just a ctrl-period or alt-enter away; just press and all public properties are compared. But what happens when a property is added, is it certain that the developer remembers to update Equals and GetHashCode? Probably not.  
So IsEqualsImplemententedCorrectly to the rescue. Call it with two objects with your class of choice and let it change one property at a time. The resutl is a boolean but the last comparisons value is in ResultMember and ResultMessage properties.

### AreAllEqualsImplementedCorrectly
#### The problem solved
Like IsEqualsImplementedCorrectly but on an assembly scale. Hand it an assembly and you get all failing Equals implementations back.

### Code
[Verify](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.IsEqualsImplemented/CompulsoryCow.IsEqualsImplemented/Verify.cs)
