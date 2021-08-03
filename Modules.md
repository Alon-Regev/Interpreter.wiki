You can separate code to multiple files or use packages using modules. <br/>
With modules, you can use code from another file. <br/>
To use a module, you can use `#include <module path>`. The module would be included by the preprocessor. <br/>
There are two types of modules:

### .nli modules
This are modules written in the nli language. The preprocessor replaces the include statement by the content of the .nli file. You can write your own .nli modules or install one from the package manager. <br/>
example: <br/>
- module.nli
```
function hi = () =>
{
    print("hello world");
}
```
- main.nli
```
#include module.nli
hi();
```
output:
```
hello world
```

### .dll modules
This are modules coded in c++. They export functions which can be used in nli code. They are used for features which aren't included in the standard nli (files, sockets...) or for performance gains. <br/>
You can use .dll modules from the package manager or you can write your own (see [Writing .dll modules](https://github.com/Alon-Regev/Interpreter/wiki/Writing-.dll-modules)). <br/>

example:
TODO with one of the .dll modules from version 0.9