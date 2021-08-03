Classes are templates which are used to create object. <br/>
Both classes and instances of them are types of objects. <br/>

### syntax
Classes are created as objects. Regular values can be used either for default values or static values, and functions can be used as methods. <br/>
All methods get an additional unspecified parameter `this`, which is a reference to the class instance. <br/>
Inheritance works using object extension. A class can inherit from multiple parent classes.

### operators
classes have three main operators which can be used (+assignment): 
- member access (`.n` or `[n]`) for accessing or changing static (or default) values.
- object extension (`<-` or `->`) for inheritance.
- call (`class(...)`) for creating a new instance of the class (calling the constructor).

### example
definitions:
```
class Greeting = 
{
    // constructor
    Greeting: (string message) =>
    {
        this.message = message;
    },
    // method
    printMessage: () =>
    {
        print(this.message);
    }
}

// Hello inherits from Greeting
class Hello = Greeting -> 
{
    // constructor
    Hello: (string name) => 
    {
        // calling parent's constructor
        this.Greeting("Hello, " + name);
    }
}
```
use:
```
object helloInstance = Hello("Bob");
helloInstance.printMessage();

helloInstance.message = "Hello, Alice";    // All fields are public
helloInstance.printMessage();
```
output:
```
Hello, Bob
Hello, Alice
```