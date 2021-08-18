regex.dll is a library containing 4 regex functions.
### content:
name|description
---|---
match(string, regex)|Tries to match entire string to regex. Returns `undefined` if no match was found, a list of all matched groups, or the string itself if there are no groups.
search(string, regex)|Finds the earliest instance of the regex. Returns `undefind` if no match was found, a list of all all matched groups, or the match as a string if there are no groups.
replace(string, regex, replaceBy)|Finds all instances of the regex, and replaces them by "replaceBy". It can also be used with groups (`$&`, `$1`...)
findAll(string, regex)|Finds all instances of the regex and returns them in a list. Each instance is represented as a list of it's groups (meaning the return type is a 2d list), or a string if there are no groups (return type is a 1d list).
### use examples
```
#include regex.dll

string s = "the quick brown fox jumps over the lazy dog";
string regex = "[^ ]*?";    // match words

print(match(s, regex));
print(search(s, regex));
print(replace(s, regex, "($&)"));
print(findAll(s, regex));
```
output:
```
undefined
the
(the) (quick) (brown) (fox) (jumps) (over) (the) (lazy) (dog)
[the, quick, brown, fox, jumps, over, the, lazy, dog]
```