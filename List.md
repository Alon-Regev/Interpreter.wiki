Lists (or arrays) are simple data structure types. They store a variable number of values from any type.

### syntax
Lists are initialized with square brackets. They can have any values between them, separated by commas.<br/>
They can be stored in the following types: `list, var, ref`.

### operators
Lists support the following operations:
- assignment (`=`): copying lists always returns deep copies.
- equality (`==` and `!=`): compares each item in both lists by index
- concatenation (`+`)
- index (`[n]`): Throws an error if index is invalid. Returns an Reference to the item if possible. Otherwise it returns a copy.

### example
```
list l = [1, 2, 3, 4];
print("concatenation:", l + [5, 6, 7]);

l[0] = 5;
print("index:", l);

print("equality:", l == [5, 2, 3, 4]);
```
output:
```
concatenation: [1, 2, 3, 4, 5, 6, 7]
index: [5, 2, 3, 4]
equality: true
```

<br/><br/>
### Behind the scenes (c++)
Lists are a child of `Type` used as `List*`. <br/>
Their type name is `#define LIST "list"`. <br/>
They have a public field `std::vector<Type*> _content`.