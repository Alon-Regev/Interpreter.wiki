With loops, you can run one block of code many times.

### while loop
While loops repeat as long as the specified condition is true. <br/>
syntax: <br/>
```
while(condition)
{
    // do something
}
```

### for loop
For loops are usually used for counting an int in a certain range. <br/>
syntax: <br/>
```
for(initial_statement; condition; step_statement)
{
    // do something
```
The initial statment is run once before the loop. The step statment is run every iteration. The loop runs as long as the condition is true. <br/>
For loops are usually used as the following:
```
for(int i = 0; i < length; i++)
{

}
```

### foreach loops
Foreach loops are used to iterate over containers. <br/>
syntax:
```
foreach(type item, container)
{

}
```
In every iteration, the item will be equal to the next item in the container. The container can be a list of a string, with item types var or chars.


### list comprehension
List comprehension is used to create lists using loops. <br/>
syntax:
```
list l = [f(item) foreach item, container];
```
They work like foreach loops. The list will be filled with f(item) for all items in the container. Both it and regular foreach loops can be used with the range function.