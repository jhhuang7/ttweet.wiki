# Overview
The aim of this project is to develop both a client and server program. The server will be able to handle multipleclient connections at once. Clients will connect to the server and then handle user commandsuntil the user decides to exit. Clients will be able to tweet as before but this time they will include a hashtag. Clients will also be able to subscribe to a hashtag. The server will send the tweet to all clients who have subscribed tothat hashtag. Clients will store these tweets until the user asks for them to be output using the‘timeline’ command. Moreover, clients can request a list of all online clients’ usernames  fromthe server. Then, clients can get all the history tweets of a specific client by his/her username.

# Client
When first starting it should accept 3 command line args:
1. Server IP: This can be ​ANY​ valid IP address (not just loopback addresses)
2. Server Port: This can be ​ANY​ valid port number
3. Username: This is a string consisting of only ​alphabet characters(upper case + lowercase) and numbers

./ttweetcli ServerIP ServerPort Username

After the above command is run to start your client it should use system standard input to getuser input and output corresponding result through system standard output. ​Username should be unique for each client. After a client starts, it should contact the server to check if theusername has been taken.​ If so, the client should exit directly and notify our user. The same username could only be used after the previous client logout.

# Server
The server should take in the port number as its only command line arg like so: ./ttweetser Port

The server will be responsible for managing up to 5 concurrent client connections. It will keep receiving uploaded tweets from a client and then forward the tweet to theappropriate clients immediately based on the hashtag. The server should store all tweets from all online clients. When a client logs out, the server will remove all history tweets and otherstates of this client from its memory.