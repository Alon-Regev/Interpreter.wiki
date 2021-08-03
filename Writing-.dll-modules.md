You need to write .dll modules in c++, therefore you'll need to know the language. <br/>
There's a template for writing .dll modules in this repository. <br/>
There are some "Behind the scenes" sections in this wiki which can help you write the c++ code.

1. Download this repository. and open the solution file "Interpreter.sln" in visual studio.
2. Right click on the DllTemplate project and select "Set as Startup Project".

There are two files in the project. One header file "Implementation.h", and one source file "Implementation.cpp". <br/>
Now for the steps of adding a new function:

3. In "Implementation.h", include the files you need (should be types and/or exceptions). For example, if you'll use ints, add `#include "Interpreter/Int.h"`.

4. In "Implementation.h", add a declaration for your function. Your function should be in the form `Type* f(Type*);`.

5. In "Implementation.cpp", add the name of your function to the `functions` vector.

6. Add the definition of your function in "Implementation.cpp".

7. Build the project (Ctrl+B). Now you can use the built .dll file.

### notes
Functions should receive a parameter `Type* params` and a return value of type `Type*`. <br/>
The params can be read in the following way:
- 0 params: undefined will be passed.
- 1 param: the parameter itself will be passed.
- 1+ params: the parameter will be passed as a tuple.

### function example
```
Type* function(Type* param)
{
    if(param->getType() == UNDEFINED)
        std::cout << "hello world!";
    else
        std::cout << "There are params passed to this function";
    return new Void();
}
```
Complete example: see [full dll example](https://github.com/Alon-Regev/Interpreter/wiki/dll-example)