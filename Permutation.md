## CompulsoryCow.Permutation

### The problem solved

This method permutates the input parameters.

The thought of usage is for testing, to make up all possible parameter inputs for a method and then permutate them.

It would probably be unwise to have an <see cref="System.Int32"/> or <see cref="System.Char"/> as input parameters as the permutations would be ridiculously many.

A <see cref="System.String"/> as input parameter would be even worse as it has in infinity of possible values.

### Example of usage:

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