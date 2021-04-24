## DeSerialiser

### Does
Serialises and deserialises an object. No bells. No whistles. Just a wrapper.

### Serialize.ToXml

#### The problem solved
Every time one wants to serialise an object to XML one has to go google hunting.  With this method it is already solved and unit tested.

```csharp
class MyClass{
    string MyProp{ get; set; }
}
var myObject = new MyClass{ MyProp = "asdf"};
var xmlDocument = CompulsoryCow.Serialize( myObject );
```

----
### Deseralize.FromXml
##### The problem solved
Every time one wants to deserialise an object from XML one has to go google hunting.  With this method it is already solved and unit tested.

```csharp
class MyClass{
    string MyProp{ get; set; }
}
var myObject = CompulsoryCow.Deserialize<MyClass>( myXmlString );
```

### Code
[Deserialiser](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.DeSerialiser/CompulsoryCow.DeSerialiser/Deserialiser.cs)  
[Serialiser](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.DeSerialiser/CompulsoryCow.DeSerialiser/Serialiser.cs)