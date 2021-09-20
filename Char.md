A char is a 1 byte value containing one ASCII character.

### syntax
A char is written like a string, but uses single quotes.

### operations
Chars support addition and subtraction with ints, or finding the difference between two chars. They also support comparisons and bitwise operations. They can be casted into ints. They can also be appended to strings, or be taken out of strings with indexes.

### example
```
string msg = "hello world";
char c = msg[1];
print(c);
print(c - 1);
print("appending the letter " + c);
```
output:
```
e
d
appending the letter e
```