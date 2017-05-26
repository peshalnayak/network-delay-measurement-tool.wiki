Welcome to the network-delay-measurement-tool wiki!

The client and the server together are used to measure the network's performance in transmitting messages of various sizes.

***

The client program takes 4 command line parameters, in the following order:

_hostname:_ The host where the server is running. The code supports connecting to a server by domain name 

_port:_ The port on which the server is running (on CLEAR, the usable range is 18000 <= port <= 18200).

_size:_ The size in bytes of each message to send (10 <= size <= 65,535).

_count:_ The number of message exchanges to perform (1 <= count <= 10,000).

***

The server program takes 1 mandatory parameter:

_port:_ The port on which the server should run. 

***

message is formatted as follows, with the first byte starting from the left:

|| size (2 bytes) || timestamp tv_sec (4 bytes) || timestamp tv_usec (4 bytes) || data (size - 10 bytes) ||

The size and the two timestamp fields are numeric values and therefore are stored in network-byte order in the message. The data portion can contain arbitrary byte values of your choice. The size lets the receiver of the message know how much data there is to read from the socket to completely receive the message.

The client establishes a SOCK_STREAM connection with the server. Once the connection is established, the client sends a "ping" message to the server. Upon receiving the "ping" message, the server replies with that same message without modifying its content, a.k.a. a "pong" message, immediately. The client waits for the reply, then repeats such message exchange for "count" number of times, then closes the connection. The client should measure the latency of each such exchange and printf() to the screen the average latency of the exchanges (expressed in millisecond, with up to 3 decimal places of precision) and then terminate.

In order to measure latency, the client uses gettimeofday() to obtain the current time before sending a ping message and puts it as a timestamp in the ping message. gettimeofday() fills in a struct timeval, which consists of two 32bit fields, tv_sec and tv_usec, the second and microsecond components of the time since 00:00:00 UTC, January 1, 1970. Subsequently, when a pong message is received, the timestamp embedded in the pong message can be compared to the current time (again, use gettimeofday()) to compute the latency experienced by this ping-pong exchange.