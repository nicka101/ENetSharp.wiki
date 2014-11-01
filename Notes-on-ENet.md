# ENet Notes
This wiki page is for what I understand of ENet as a protocol. 
**DISCLAIMER:** It may contain speculation, things specific to LoL's ENet implementation and completely irrelevant musings. In addition, it may change as my understanding of the protocol changes. Treat it as such.
**Note:** Text in _**bold and italic**_ indicate class or member names and text in **just bold** indicates a constant

## Random shit
* Max possible channels = 256 (channel number is stored in a single byte in the protocol header)
* Remember to switch everything to network order if your system is little endian
* The fragment count in _**ENetProtocolSendFragment**_ is stored in a _**uint**_ meaning with the default MTU of 992, the maximum size of a single reassembled ENet packet is 4.261TB - Consider using the _**FragmentCount**_ and _**FragmentNumber**_ as _**ushort**_'s for faster math (if the .NET framework is optimized enough) which still allows a single packet to be 65.01MB with the default MTU
* incomingSequenceNumber is actually the last delivered sequence number.

## The protocol itself
* Each UDP packet may contain more than one ENet packet, as long as the size doesn't exceed the MTU.
* Each packet may only contain a single _**ENetProtocolHeader**_
* All ENet packets are contain an _**ENetProtocolCommandHeader**_ as the first section
* The protocol acts in no way similar to TCP for reliable packets. It utilizes an optimistic transfer where packets continue to be sent regardless of acknowledgements, only resending packets when they timeout. In this way, the recipient of the data should save all valid packets and store other reliable packets from the same channel in a queue, releasing them on receipt of the missing packet.
* A packet from a peer with its _**PeerId**_ set to **ENET_PROTOCOL_MAXIMUM_PEER_ID** is valid as long as it comes from a client which is not connected, and the first ENet packet within the UDP packet is an _**ENetProtocolConnect**_.
* Data which results in a packet larger than the MTU will cause it to be converted to _**ENetProtocolSendFragment**_.
* Each channels incoming sequence number is updated during the dispatch of incoming commands and is set to the sequence number of the highest dispatched packet (+ (_**fragmentCount**_ - 1) when the highest command was fragmented). In our implementation we can set this almost immediately for packets in sequence as we aren't differentiating the receive and dispatch stages.
* ENet utilizes a probabilistic packet dropping algorithm. The `throttle` is a value between 0 and 32, which represents a chance that an unreliable packet should actually be sent. ENet calculates the mean RTT over a certain interval (specified during connection: Throttle Interval). For each acknowledgement, if the RTT is significantly lower than the mean, the throttle is reduced by the specified amount (also specified during connection: Throttle Acceleration), and conversely for significantly higher values.

## enet_host_service's Jobs
1. Dispatch incoming commands if _**event**_ != **NULL** - The ones that are pending from last time
2. _**host->serviceTime**_ = _**enet_time_get**_();
3. _**timeout**_ += _**host->serviceTime**_;
4. Enter do-while loop
5. Calculate time difference for bandwidth throttling - Our implementation won't care about this as there's much more suitable places for this to be handled (like a firewall)
6. Send outgoing commands
7. Receive incoming commands
8. Send outgoing commands again, presumably for the acks
9. Dispatch incoming commands if _**event**_ != **NULL**
10. host->serviceTime = enet_time_get();
11. Return **0** if _**host->serviceTime**_ >= _**timeout**_
12. Call _**enet_socket_wait**_ and loop the do-while until something returns or _**waitCondition**_ != **ENET_SOCKET_WAIT_RECEIVE** (only possible when enet_socket_wait changes its value)
13. End of do-while loop
14. return **0**

### Notes
* A return value of 1 indicates an event, 0 indicates no event and -1 indicates failure.
* _**timeout**_ is passed to the function and is the time delay to wait for an event
* Both the receive and dispatch stages are capable of producing an event
* _**enet_protocol_receive_incoming_commands**_ calls _**enet_protocol_handle_incoming_commands**_ which will return **1** if any of the handle functions produced an event and **0** otherwise
* _**enet_protocol_receive_incoming_commands**_ only returns **0** if it receives no data
* _**enet_protocol_receive_incoming_commands**_ treats a **0** return code from _**enet_protocol_handle_incoming_commands**_ as an error and returns it as such to _**enet_host_service**_. This means if data is received, _**enet_host_service**_ is guaranteed to end

## Unsequenced data
```
`/--------\
| Packet | - Unsequenced group g in [0, 0xffff], data length l in [0, 0xffff] 
\--------/


-------------------------------------------------------------------------
|       |       |       |       |       |       |       |       |       |  
-------------------------------------------------------------------------  
                                                                           
Unsequenced Window (32 slots, each holding a 32-bit integer for a total of 1024 bits)
Essentially a 1024-bit bitset
Every bit in the window marks an incoming unsequenced packet


Index i = g % 1024
Slot slot = i / 32
Bitoffset offset = i % 32

Incoming incoming = peer.incomingUnsequencedGroup

Extended group g_e = g if g > incoming else g + 0x1_0000
if g_e >= incoming + 0x8000 
    return

If g in [incoming, incoming+1024)
    If bit in slot at offset is set 
        return              // Already received
Else
    incoming = g - i
    Clear Window            // Clean slate

Mark bit in slot at offset  // Mark as received

```

## Fragmented data
```
Fragment
- Start seqnum seq_s        // Sequence number of the packet
- Fragment count count_f    // Fragments in this packet
- Fragment number n         // Fragment n out of count_f, starting at 0
- Fragment offset offset    // Offset in bytes from the start of the packet
- Fragment length len_f     // Bytes in this fragment
- Total length len          // Total length of the packet

Channel
- Incoming reliable sequence number seq_in

- Start window win_s = seq_s / WINDOW_SIZE
- Current window win_c = seq_in / WINDOW_SIZE

If seq_s < sec_in                                  
    win_s += (WINDOW_MAX_LENGTH / WINDOW_SIZE)     // i.e. 0x10000 / 0x1000 = 16 

If win_s < win_c || win_s >= (win_c + 8 - 1)       // i.e. (0x10000 / 0x1000) / 2
    return

If offset + len_f > len || n >= count_f
    return error


For command cmd in incomingCcommands[n-1 -> 0]:
    If seq_s >= seq_in
        If cmd.seq < seq_in
            Continue
    Else If cmd.seq >= seq_in
        Break

    If cmd.seq < seq_s
        Break

    If cmd.seq == seq_s
        If cmd.type != ENET_PROTOCOL_COMMAND_SEND_FRAGMENT
        || cmd.dataLength != len
        || cmd.fragCount != count_f
            Return error
        Else
            frag_s = cmd

If frag_s not found // == NULL
    create frag_s

If fragment not yet received
    mark received
    frag_s.remaining--

    If offset + len_f > frag_s.totalLength:
        len_f = frag_s.totalLength - offset

    Copy frag[0 .. len_f] to frag_s.buffer[offset .. offset + len_f]

    If frag_s.remaining == 0
        dispatch packet
```

## Window stuff
```c
        reliableSequenceNumber = command -> header.reliableSequenceNumber;
        // New window every 0x1000 packets
        reliableWindow = reliableSequenceNumber / ENET_PEER_RELIABLE_WINDOW_SIZE;
        currentWindow = channel -> incomingReliableSequenceNumber / ENET_PEER_RELIABLE_WINDOW_SIZE;

        if (reliableSequenceNumber < channel -> incomingReliableSequenceNumber)
            // Windows are in N/16N, so adding 16 is a noop (required in case sequence numbers overflowed)
            reliableWindow += ENET_PEER_RELIABLE_WINDOWS;

        // Condition (a): reliableWindow < currentWindow. Since we accounted for wrap-around above, this should never occur
        // Condition (b): reliableWindow >= currentWindow + (free windows - 1).
        // The current window is always assumed to be in the middle, with the following (freeWindows - 2)
        // lieing in the future and the previous (freeWindows + 1) in the past
        if (reliableWindow < currentWindow || reliableWindow >= currentWindow + ENET_PEER_FREE_RELIABLE_WINDOWS - 1)
          goto freePacket;
```