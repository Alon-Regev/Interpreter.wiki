file.dll library contains 1 file class and a total of 17 file and directory related functions and methods.

## content:
### file class
name|description
---|---
file(path)|The constructor opens a file at the specified path.
read(n)|Reads n bytes starting from the current position. Returns a string.
read()|Reads entire file (starting from current position).
readLine()|Reads from current position until next line end into string.
readLines()|Reads all lines from current position until the end of the file. returns a list with all lines.
write(string)|Writes string in the current position. Replaces previous content if position isn't the end of the file.
writeLine(line)|Writes line in the current position and ends it in a line break.
writeLines(l1, l2...)|Writes all lines in the current position. Input can be multiple arguments, tuple or list.
close()|Closes file. Makes the class instance unusable.
getPos()|Returns the current position in the file as an int.
setPos(n)|Sets the current position in the file to the specified int.
movePos(n)|Moves the current position by n bytes. n can be negative to move backwards.
posEnd()|Sets the current position to the end of the file.
posStart()|Sets the current position the the beginning of the file.
length()|Returns length of the opened file as an int.

### example
```
#include file.dll
var f = file("secretFile.txt");

print(f.readLine());
f.posStart();

f.write("it isnt");
f.posEnd();
f.writeLines(["line3", "line4"]);
f.posStart();

print(f.read());
```
output:
```
this is a super secret file
```
```
it isnt a super secret file
this is the second line
line3
line4
```

### other functions
name|description
---|---
fileSize(path)|Returns the size of the file at the specified path as an int.
directoryFiles(path)|Returns a list of the paths of files under the specified directory.
createFile(path)|Creates an empty file at the specified path. Deletes previous content if the file already exists.
createDirectory(path)|Creates an empty directory at the specified path.

### example
list files and their sizes from a directory
```
#include file.dll
string dirPath = input("Enter directory path: ");

createFile(dirPath + "/empty.txt");

list files = directoryFiles(dirPath);
foreach(var filePath, files)
{
    print(filePath + ", " + fileSize(filePath) + " bytes");
}
```
output:
```
Enter directory path: c:/dir
c:/dir/f1.txt, 134 bytes
c:/dir/program.exe, 1676228 bytes
c:/dir/empty.txt, 0 bytes
```

