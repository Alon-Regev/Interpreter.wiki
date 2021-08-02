Type is the base class for all types. It is only relevant for c++ extensions.
<br/><br/>
It declares multiple public virtual methods and features: 
- `std::string toString()`, a method which returns a string representation of the type.
- `Type* copy()`, which returns a copy of the type.
- `std::string getType()`, which returns the string identifier of the type.
- static types: variables which are set to one static type. They are the ones declared not as `var`.
- variable: the variable name. It's empty if the value isn't a variable.
- all of the operation methods such as `add, div, mul, assign`...

<br/><br/>
Throughout the code, types are stored as `Type*`, and are casted into specific types after checking the type with `getType()`:
```
Type* type= ?
if(type->getType() == INT)
    std::cout << "this value is an int with the value " << ((Int*)type)->getValue() << std::endl;
```
