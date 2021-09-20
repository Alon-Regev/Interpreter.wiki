Function is a basic type. It stores code which can be later executed.

### syntax
Lambda functions can be created and stored in a variable. <br/>
First the parameters need to be declared, then the body of the function. <br/>
When the function is executed, a new scope is created, meaning that variables which are created or redeclared inside the function are reverted when the function finishes it's execution. <br/>
functions can be stored in the following types: `function, var, ref`.


### operators
Functions support assignment and overloading<br/>
To create a function, the lambda function operator (`=>`) is used. It gets a list of comma seperated parameters on one side, and the body of the function on the other. 
<br/><br/>
For function overloading, the extension operator (`->`) is used.
<br/><br/>
To return a value from the function, the return function is used.

### example 1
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
### example 2
```
function f = (int a) => 
{
    return("number " + a);
} -> (string s, int a) =>
{
    return(s + " " + a);
}

print(f(4));
print(f("hi", 5));
```
output:
```
number 4
hi 5
```