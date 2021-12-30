## General info:
To make it possible to publish messages with Blazing Fast performance, a TCP/IP connection is introduced.


## The Basic Packet Structure is:

* u8: PacketType
* payload: payload - according to the packet_type;


## Packets:

### PING
* Direction: From Client to Server
* Payload - empty