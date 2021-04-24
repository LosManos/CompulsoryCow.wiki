## CompulsoryCow.DateTimeAbstractions

### Does
Makes it possible to mock all of [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime) and [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan?view=net-5.0).

#### The problem solved
It is very hard to test DateTime related stuff as nothing is virtual and many things are static.  
This class mimics original DateTime behaviour (it calls the original DateTime) but makes everything mockable and/or testable.

* All of System.DateTime's instance methods and properties implemented as interface for making mocking easier.
* All of System.DateTime's static methods, properties and all constructors and operators, but setable for making testing possible in a deterministic way.


#### Code
[DateTime](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.DateTimeAbstractions/CompulsoryCow.DateTimeAbstractions/Datetime.cs)  
[TimeSpan](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.DateTimeAbstractions/CompulsoryCow.DateTimeAbstractions/TimeSpan.cs)
