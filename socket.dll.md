socket.dll is a library containing 2 socket objects with 13 different methods.
## content:
### client class:
name|description
---|---
client(ip, port)|Client constructor connects to the specified ip and port.
send(str)|Sends string to connection. Returns number of bytes sent.
recv(n)|Receives n bytes from connection. Returns received string.
request(str, n)|Sends string, then receives n bytes from connection. Returns the response as a string.
fsend(str1, str2...)|Formatted Send. Sends strings to connection. Strings can be passed as one list.
frecv()|Formatted Recv. Receives strings sent with fsend. Returns a string if one was sent, otherwise returns a list.
frequest(str1, str2...)|Formatted Request. Sends strings with fsend, then receives and returns response with frecv.
sendFile(path)|Sends file at the specified path to connection. Compatible with frecv.
recvFile(path)|Receives a file and saves it at the specified path. Compatible with fsend.
close()|Closes the connection.

### server class:
name|description
---|---
server(port)|Server constructor sets up a listening socket locally at the specified port.
accept()|Accepts one client. Returns a client object.
accept(function)|Accept one client. Starts a thread with the specified function and passes a client object to it.
acceptLoop(function)|Accept client in a loop (blocking). Starts a thread with the specified function and passes a client object to it, for every client which connects to the server.
close()|Closes the server.

### notes
fsend / frecv format: <br/>
`string count (2 bytes) | string1 size (4 bytes) | string1 (n bytes) | string2 size (4 bytes) | string 2 (n bytes)...`
example: <br/>
```
0x02 0x00             2 strings        
0x03 0x00 0x00 0x00   (first string) length 3
0x68 0x65 0x79        "hey"
0x04 0x00 0x00 0x00   (second string) length 4
0x68 0x61 0x68 0x61   "haha"
```
```
0x02 0x00 0x03 0x00 0x00 0x00 0x68 0x65 0x79 0x04 0x00 0x00 0x00 0x68 0x61 0x68 0x61
```

### code example
(local echo server and client) <br/>

server:
```
#include socket.dll

function clientConversation = (object clientSocket) =>
{
    while(true)
    {
        string msg = clientSocket.frecv();
        clientSocket.fsend("echo " + msg);
    }
};

var serverSocket = server(123);
servrerSocket.acceptLoop(clientConversation);
```

client:
```
#include socket.dll

var socket = client("127.0.0.1", 123);

string msg = input("> Enter message: ");
while(msg != "quit")
{
    string response = socket.frequest(msg);
    print(response);
    input("Enter something")
};
socket.close();
print("Goodbye!");
```
output:
```
> Enter message: hello
echo hello
> Enter message: abcdefghijklmnopqrstuvwxyz
echo abcdefghijklmnopqrstuvwxyz
> Enter message: quit
Goodbye!
```