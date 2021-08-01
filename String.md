String is a basic type. It contains ASCII text.

### syntax
Strings are defined with text between quotation marks. <br/>
Strings can be stored in the following types: `string, var, ref`.

### operators
Strings behave similarly to lists.<br/>
They support assignment (`=`), equality (`==` and `!=`) and concatenation (`+`). <br/>
Unlike lists, string index (`[n]`) returns a copy of the char as string. It can't be assigned into. Therefore, specific characters in strings cannot be changed.

### example
```
string a = "hello";
string b = "world";
print("concatenation:", a + " " + b);

print("index:", a[0], a[1], a[2], b[1]);

// this will cause an error:
// a[0] = "b";
```
output:
```
concatenation: hello world
index: h e l o
```


<br/><br/>
### Behind the scenes (c++)
Strings are children of `Type` used as `String*`. <br/>
Their type name is `#define STRING "string"`. <br/>
They have a public field `std::vector<char> _content`.