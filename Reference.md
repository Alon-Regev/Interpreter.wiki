Reference is a basic type which points to a different variable. It acts like that variable.

### syntax
By assigning a value to reference, it becomes a reference to this value. <br/>
A reference should stored in the type `ref`, but a reference can also be assigned to a `var`.

### operators
A reference supports all operations it's referenced type supports.

### example
```
int a = 1;
ref r = a;
print("r, a:", r, a);

a = 2;
print("r, a:", r, a);

r = 3;
print("r, a:", r, a);

var v1 = r;  // reference
var v2 = a;  // copy, not reference
a = 4;
print("a, r, v1, v2:", a, r, v1, v2);
```
output:
```
r, a: 1 1
r, a: 2 2
r, a: 3 3
a, r, v1, v2: 4 4 4 3
```

<br/><br/>
### Behind the scenes (c++)
Reference is a child of `Type` used as `Reference*`. <br/>
It's type name is `#define REFERENCE "ref"`. <br/>
It has a private field which can be accesed with the public method `Type* getValue()` which returns the referenced type.