In the interpreter you can write code and immediately run it. <br/>
Using the Interpreter can look like that:
```
Welcome to <nameless interpreter> version x!

>>> print("hello world")
hello world
>>> 1 + 2 * 3
7
>>> string s = input("Enter a number");
... int n = (int)s;
... print(n ** 2)
Enter a number: 8
64
>>> 
```
Usually, you can write one line to execute. <br/>
If you use `;` at the end of the line, the interpreter will expect another line of code (you'll see `...` instead of the regular `>>>`). <br/>
If you want to continue to another line somewhere where you can't use `;`, you can't just start a new line like in a code file. Instead, You can use a backslash `\`, to indicate you didn't finish the last statement. <br/>
example:
```
>>> string name = input("Enter your name: ");
... if(name == "admin")\
... {\
...     print("no you're not");
... }\
... else\
... {\
...     print("sorry, " + name + ", only admins can access :(");
... }
Enter your name: hi
sorry, hi, only admins can access :(
```
As you can see, the input ended when there wasn't a ';' or a '\' at the end of the line.

### special commands
In the interpreter there are a couple of special commands you can use.
- quit: Entering `>>> quit` will close the interpreter.
- var list | list variables: Entering either one of those will print the list of currently defined variables.