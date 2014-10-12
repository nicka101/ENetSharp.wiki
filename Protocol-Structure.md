# Header

```
   |      0      |      1      |      2      |      3      |
------------------------------------------------------------
 0 |      Peer Id + Flags      |   [optional] Sent Time    |
------------------------------------------------------------

Note for later: In the official implementation, 
there can be an optional uint32 checksum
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