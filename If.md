If statements are blocks which are run only when a condition is true. <br/>
Blocks add a new scope (like functions).

### syntax
```
if(condition)
{
    // do something
}
```

### example
```
int a = 4;
int b = 5;

if(a % 2 == 0)
{
    print(a + " is even");
}
if(b % 2 == 0)
{
    print(b + " is even");
}
```
output:
```
4 is even
```