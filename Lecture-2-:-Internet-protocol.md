_the internet protocol_ # The IP #

-> look into the RAND corporation


The basic pattern of the internet is to create a protocol where you could pass packet switches.

the reason why it is important is because if during a switch of information a node goes down, the packets can reroute themselves. 

The core of the internet protocol 

-> first layer is where the # ip # protocol is opened 
-> the link is the layer that connects the input to the internet
-> the transport is the layer that transport the information from the application to the user 
-> the application is where the user gains the information 


Programming with sockets 

A TCP ( transmission control protocol)

the way it transports the packets it's by sending the packet and receiving the confirmation that it arrived.

UDP/IP

User Datagram Protocol 

it sends all the packets together, but doesn't send them in order.

You use TCP if you want to make sure that the data turns up.
-FTP , http , HTTPS
You use the UDP if you want to make sure that the application has a better performance.
-skype, netflix, 


UDP was used a lot by old multiplayer game where it required a faster connections like FPS. 

TCP was used for more for casual gaming like browser Games.   

read -> http://www.gamasutra.com/view/feature/3227/designing_fastaction_for_the_.php

programming a game using a socket

SERVER 
-Creates a socket
-listen for clients 
-Accept new connection 
-receive end data 
-close connection

CLIENT 
-create a socket 
-listen for server 
-accept for connection 


Code example 

SERVER Example 

create the socket

mySocket = socket.socket();

bind the socket 
mySocket.bind(("127.0.0.1", 8222));
this is the loopback address that all the machines use

listen for clients 
mySocket.Listen(5); <- how many clients you will accept 

accept the client

client = mySocket.Accept()

data = client[0].recv(4096) <- amount of bytes you are willing to accept 

print(data.decode("utf-8");

look into working with files (like JSON).