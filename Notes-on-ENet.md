# ENet Notes
This wiki page is for what I understand of ENet as a protocol. 
**DISCLAIMER:** It may contain speculation, things specific to LoL's ENet implementation and completely irrelevant musings. In addition, it may change as my understanding of the protocol changes. Treat it as such.
**Note:** Text in _**bold and italic**_ indicate class or member names and text in **just bold** indicates a constant

## Random shit
* Max possible channels = 256 (channel number is stored in a single byte in the protocol header)
* Remember to switch everything to network order if your system is little endian
* The fragment count in _**ENetProtocolSendFragment**_ is stored in a _**uint**_ meaning with the default MTU of 992, the maximum size of a single reassembled ENet packet is 4.261TB - Consider using the _**FragmentCount**_ and _**FragmentNumber**_ as _**ushort**_'s for faster math (if the .NET framework is optimized enough) which still allows a single packet to be 65.01MB with the default MTU

## The protocol itself
* Each UDP packet may contain more than one ENet packet, as long as the size doesn't exceed the MTU.
* Each packet may only contain a single _**ENetProtocolHeader**_
* All ENet packets are contain an _**ENetProtocolCommandHeader**_ as the first section
* The protocol acts in no way similar to TCP for reliable packets. It utilizes an optimistic transfer where packets continue to be sent regardless of acknowledgements, only resending packets when they timeout. In this way, the recipient of the data should save all valid packets and store other reliable packets from the same channel in a queue, releasing them on receipt of the missing packet.
* A packet from a peer with its _**PeerId**_ set to **ENET_PROTOCOL_MAXIMUM_PEER_ID** is valid as long as it comes from a client which is not connected, and the first ENet packet within the UDP packet is an _**ENetProtocolConnect**_.
* Data which results in a packet larger than the MTU will cause it to be converted to _**ENetProtocolSendFragment**_.