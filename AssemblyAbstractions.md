## CompulsoryCow.AssemblyAbstractions

### Does
Makes it possible to mock (not yet)all of [System.Reflection.Assembly](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly).

### The problem solved
It is very hard to test Assembly related stuff as all constructors are static.  
This class mimics original Assembly behaviour (it calls the original Assembly) but makes everything mockable and/or testable.

* Some (not everything is implemented, yet) of System.Reflection.Assembly's instance methods and properties implemented as interface for making mocking easier.
* The static constructors are moved to the class [AssemblyFactory](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.AssemblyAbstractions/CompulsoryCow.AssemblyAbstractions/AssemblyFactory.cs)
* When testing use the methods and properties in the partial class [Assembly.Set](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.AssemblyAbstractions/CompulsoryCow.AssemblyAbstractions/Assembly.Set.cs) to set explicit values.

### Dependency injection
Inject [AssemblyFactory](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.AssemblyAbstractions/CompulsoryCow.AssemblyAbstractions/AssemblyFactory.cs) and the calls should be, almost, as original dotnet code.

### Code
[Assembly](https://github.com/LosManos/CompulsoryCow/tree/master/CompulsoryCow.AssemblyAbstractions/CompulsoryCow.AssemblyAbstractions)  
