IO Interface

The IO interface determines where messages go and come from.

It will be used by input and output formaters to pass some form of data to and from the client.

Depending on the client type and connection the IO interface will maintain a pool of threads to handle various network connections.

Network IO

Networking will be able to work in multiple modes and multiple formats on the same server host.

Telnet
HTTP/HTTPS
Custom TPC or UDP Protocol
Threading

Each network connection will have several threading models available to it depending on what type of processing and latency it requires.

One Thread Per Port
One Thread per port for inbound connections, then thread pooling for player data
IO Formaters

IO formaters will manage the interface between the parser/describer and the player connetion.

The formater will be the only thing that directly interacts with the IO interface.

Sample formater/IO combinations can include

Simple ASCII and Telnet
Simple ASCII and ConsoleIO
ANSI Color and Telnet
HTML and HTTP
Direct Binary Message and UDP (for custom graphical client)
The IO Interface will pick an IO formater that matches it's input type and will return a standardized command stream for the game system to process. IO systems that rely on text such as telnet will make use of the Parser system to build up the command stream.

Threading

Since multiple IO systems may use the same formater and formaters that use parsers that can take noticeable processing time, formaters will make use of thread pools to process tasks. Formating tasks will be pushed into pools in a FIFO style system and then pushed to ether the output or command processing system when they are complete.