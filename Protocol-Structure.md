**Table of Contents**
* [Protocol Header](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#header)
* [Command Header](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#command-header)
* Commands:
 * [Acknowledge](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#1---acknowledge)
 * [Connect](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#2---connect)
 * [Verify Connect](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Disconnect](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Ping](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Send Reliable](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Send Unreliable](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Send Fragment](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Send Unsequenced](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Bandwidth Limit](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)
 * [Throttle Configure](https://github.com/nicka101/ENetSharp/wiki/Protocol-Structure#3---verify_connect)

# Header

```
   |      0      |      1      |      2      |      3      |
------------------------------------------------------------
 0 |      Peer Id + Flags      |   [optional] Sent Time    |
------------------------------------------------------------

Note for later: In the official implementation, 
there can be an optional uint32 checksum if the host has a checksum
callback
```

Peer Id + Flags Format:

```
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |10 |11 |12 |13 |14 |15 |
-----------------------------------------------------------------
| x | y | z     |                   Peer Id                     |
-----------------------------------------------------------------
x = FLAG_SENT_TIME
y = FLAG_COMPRESSED
z = Session
```

FLAG_SENT_TIME = if included, Sent Time field is sent, otherwise, header length is 2 bytes


---

# Command Header
```
   |      0      |      1      |      2      |      3      |
------------------------------------------------------------
   |0|1|         |             |                           | 
 0 |A|U| Command | Channel ID  | Reliable Sequence Number  |
------------------------------------------------------------

A = FLAG_ACKNOWLEDGE
U = FLAG_UNSEQUENCED
Command = The id of the command being sent. Valid commands are
-  1 = ACKNOWLEDGE
-  2 = CONNECT
-  3 = VERIFY_CONNECT
-  4 = DISCONNECT
-  5 = PING
-  6 = SEND_RELIABLE
-  7 = SEND_UNRELIABLE
-  8 = SEND_FRAGMENT
-  9 = SEND_UNSEQUENCED
- 10 = BANDWIDTH_LIMIT
- 11 = THROTTLE_CONFIGURE
- 12 = SEND_UNRELIABLE_FRAGMENT
```

---

# 1 - ACKNOWLEDGE
**Description:** Acknowledge a received segment

```
   |      0      |      1      |      2      |      3      |
------------------------------------------------------------
 0 |    Received Seq Number    |   Received 'Sent Time'    |
------------------------------------------------------------
```

---

# 2 - CONNECT
**Description:** Initiate a connection to a host
```
   |      0      |      1      |      2      |      3      |
------------------------------------------------------------
 0 |      Outgoing peer id     |     SIN     |    SOUT     |
------------------------------------------------------------
 4 |                          MTU                          |
------------------------------------------------------------
 8 |                      Window Size                      |
------------------------------------------------------------
12 |                     Channel Count                     |
------------------------------------------------------------
16 |                  Incoming Bandwidth                   |
------------------------------------------------------------
20 |                  Outgoing Bandwidth                   |
------------------------------------------------------------
24 |               Packet Throttle Interval                |
------------------------------------------------------------
28 |             Packet Throttle Acceleration              |
------------------------------------------------------------
32 |             Packet Throttle Deceleration              |
------------------------------------------------------------
36 |                      Connect Id                       |
------------------------------------------------------------
40 |                         Data                          |
------------------------------------------------------------
SIN = Incoming session id
SOUT = Outgoing session id
```

---

# 3 - VERIFY_CONNECT
```
   |      0      |      1      |      2      |      3      |
------------------------------------------------------------
 0 |      Outgoing peer id     |     SIN     |    SOUT     |
------------------------------------------------------------
 4 |                          MTU                          |
------------------------------------------------------------
 8 |                      Window Size                      |
------------------------------------------------------------
12 |                     Channel Count                     |
------------------------------------------------------------
16 |                  Incoming Bandwidth                   |
------------------------------------------------------------
20 |                  Outgoing Bandwidth                   |
------------------------------------------------------------
24 |               Packet Throttle Interval                |
------------------------------------------------------------
28 |             Packet Throttle Acceleration              |
------------------------------------------------------------
32 |             Packet Throttle Deceleration              |
------------------------------------------------------------
36 |                      Connect Id                       |
------------------------------------------------------------
```