Function is a basic type. It stores code which can be later executed.

### syntax
Lambda functions can be created and stored in a variable. <br/>
First the parameters need to be declared, then the body of the function. <br/>
When the function is executed, a new scope is created, meaning that variables which are created or redeclared inside the function are reverted when the function finishes it's execution. <br/>
functions can be stored in the following types: `function, var, ref`.


### operators
Functions support assignment and (TODO: overloading)<br/>
To create a function, the lambda function operator (`=>`) is used. It gets a list of comma seperated parameters on one side, and the body of the function on the other.

### example
```
int a = 0;
function f = (int b) => 
{
    int a = b;
    print("a inside:", a);
}

f(3);
print("a outside:", a);
```
output:
```
a inside: 3
a outside: 0
```