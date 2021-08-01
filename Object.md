An Object is a simple data structure type. It stores named types.

### syntax
Objects are initialized with curly brackets. They can have pairs of names and values in them. The name and the value in the pair are separated by a colon `:`. The pairs are separated by commas `,`. <br/>
Objects can be stored in the following types: `object, var, ref`.

### operators
Objects support the following operations:
- assignment (`=`): performs a deep copy of the object.
- index (`[n]`) or point access (`.n`): returns the value named `n` or undefined if it doesn't exist. Returns a reference if value isn't temporary.
- object extension (`<-` or `->`): assigns the values of the first object into the second object. If the objects have a repeating name, the value of the assigned object is overridden (the object the arrow points to). An object can also be extended with a pair.

### example
```
object obj = {a: 1};
obj.b = 2;
print("1.", obj);

print("2.", {c: 3} -> obj);

obj = {c: 5} -> obj;   // obj.c = 3 will be overridden by 5
print("3. c =", obj[c]);
```
output:
```
1. {a: 1, b: 2}
2. {a: 1, b: 2, c: 3}
3. c = 5
```

<br/><br/>
### Behind the scenes (c++)
Object is a child of `Type` used as `Object*`. <br/>
It's type name is `#define OBJECT "object"`. <br/>
It has a public field `std::map<std::string, Type*> _variables`.