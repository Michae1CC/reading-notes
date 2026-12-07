
pg 346

### Unreliable Networks

- The internet and most internal networks in datacenters are async packet networks. In this kind of network, one node can send a message to another node, but the network gives no guarantees as to when it will arrive or whether it will arrive at all.
- Things that can go wrong:
	- Your request was lost
	- Your request is in queue
	- The remote node failed
	- The remote node temporarily stopped
	- Response was lost
	- Response is delayed

#### TCP Limitations

- When you send data by writing to a socket, it's placed in a buffer managed by the OS. When congestion control alg decides that it has capacity to send a packet, it takes the nest packet's worth of data from the buffer and passes it to the network interface