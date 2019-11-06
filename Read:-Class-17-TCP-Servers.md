# TCP (Transmission Control Protocol)

TCP (Transmission Control Protocol) is an important network protocol that is used in the transmission of data over networks. TCP works together with IP(Internet Protocol) in a well-known duo called TCP/IP. The IP part deals with the addressing and forwarding of data packets from source to destination while TCP manages the reliability of the transmission. 

## The Job of TCP
The function of TCP is to control the transfer of data such that it is reliable. On the Internet, data is transmitted in packets, which are units of data that are sent independently on the network, and are reassembled once they reach the destination to give back the original data. Transmission of data on a network is done in layers, each protocol on one layer doing something complementary with what the others are doing. This set of layers is called a protocol stack. TCP and IP work hand in hand in the stack, one above the other. 

## How TCP Works
TCP labels its packets so that they are numbered. It also makes sure they have a deadline to reach the destination, and other technical provisions. For each packet received, the sending device is notified through a packet called acknowledgment; if after the time-out, no acknowledgment is received, the source sends another copy of the missing or delayed packet. Out-of-order packets are also not acknowledged. This way, all packets are always assembled in order, without holes and within a predetermined and acceptable delay.  