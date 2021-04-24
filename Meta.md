## CompulsoryCow.Meta

### Meta info helper 

#### Does
Get various meta information.

#### The problem solved
Getting meta information in C# can be tricky. Some helper method can come in handy.

For instance get the name of a method of property without writing a string that later might be wrong when the method name is updated.
Not yet implemented at github.  Code resides at [code.google](http://code.google.com/p/compulsorycat/) for the time being.

##### GetCallingMethod

This method gets information about whatever called your code.

```
void MyFirstMethod(){
	MySecondMethod();
}
void MySecondMethod(){
	var callingMethod = CompulsoryCow.ReflectionUtilities.GetCallingMethod();
	//	callingMethod.Name is now "MyFirstMethod".
}
```

##### GetProperty
This method gets information about the property you are in.
```
class MyClass{
    public string Title{
	      get{
	          //  Just call with this.GetProperty.
            Log( "The user just called the property" + this.GetProperty().Name );
            return _title;
        }
    }
}
```

##### GetPrivate...
 *GetPrivateField, GetPrivateStaticField, GetPrivateProperty GetPrivateStaticProperty, GetPrivateMethod, GetPrivateStaticMethod*
```
var method = Meta.GetPrivateMethod(anObject, "GetCustomer");
method.Invoke(anObject, new[]{42});
```
Warning: These methods might be deprecated in the future in favour of ReachIn.

##### GetPublicProperties
*GetPublicProperties*
```
var properties = Meta.GetPublicProperties(anObject);
```
Returns an array of all public properties on an object.

##### GetCallingMethod
A method retrieving information about the calling method. Warning: This method might be deprecated as it only works properly in debug compile and doesn't behave as expected as it contains the historical where-you've-been but rather [where it will go when it returns](https://stackoverflow.com/a/15368508/521554).

### Code
[Meta](https://github.com/LosManos/CompulsoryCow/blob/master/CompulsoryCow.Meta/CompulsoryCow.Meta/Meta.cs)