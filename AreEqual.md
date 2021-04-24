## CompulsoryCow.AreEqual

### AreEqual.Public

#### Does
Compares the content of every public property in two objects. Also compares nested objects.

#### The problem solved
Comparing two objects in C# requires comparing every property or field one by one. To add insult to injury, reference objects are compared by their references. This can be solved by overriding Equals and operators, a task that is easy to do wrong.

In most cases only public properties are compared so for simplicity's sake the method only looks at public properties.  
It can also handle nested objects.

```
var isObjectCopyCorrect = AreEqual.Public(source, destination);
```
or more complex, for nexted classes:
```
var isObjectDeepCopyCorrect = AreEqual.Public(Depth.Infinite, source, destination);
```

#### Code
[AreEqual](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.AreEqual/CompulsoryCow.AreEqual/AreEqual.cs)