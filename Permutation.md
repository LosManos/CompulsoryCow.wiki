## CompulsoryCow.Permutation

### Permutate
`static IEnumerable<Parameters> Permutate(IEnumerable<Parameters> parametersCollection)`

#### The problem solved

The thought of usage is for testing, to make up all possible parameter inputs for a method and then permutate them.

(The same result could be achieved by writing a bunch of nested loops for hand but what is the fun in that?)

#### Example of usage:

If the signature of the method to test looks like:  

`bool Authenticate( bool isUserLoggedOn, RoleEnum role, string companyName )`

and we know that having a blank `companyName` has a business value;  
the code would be:

```
var permutations = Permutation.Permutate(
    new object[][]{
        new object[]{false, true}, 
        new object[]{Role.User, Role.Admin, Role.System},
        new string[]{"", "whatever"}
    });
    foreach( perm in permutation ){
        var params = perm.ToList();
        var isUserLoggedOn = (bool)params[0];
        var role = (Role)params[1];
        var companyName = (string)params[2[;
        ...
    }
```
For more example of usage, see test code.

#### Comments

It would probably be unwise to have an `System.Int32` or `System.Char` as input parameters as the permutations would be ridiculously many.

A `System.String` as input parameter would be even worse as it has an infinit number of possible values.
