# Communication protocol

## Message structure
A packet is composed of a Header and a Body.

### Header
The Header of the packet is composed of 4 fields encoded on 4 bytes (32bits):
```
[--------][--------][--------][--------] bits
   type       id       size    position
```

### Field of kind `id`
The `id` of a message is an unsigned integer between 0 and 255 encoded on a single byte (8 bits).
The special value 0 represents an untracked message, useful for unreliable but faster exchanges.
Otherwise, any important message is assigned a strictly positive `id`, equal to the previous assigned `id` plus one, starting at one. Considering the limited number of bits in a byte and the special meaning of the value 0, a tracked message's `id` must be wrapped between 1 and 255.

### Field of kind `type`
The `type` of a message is an unsigned integer between 0 and 255 encoded on a single byte (8 bits).
Possible values are:

0. `Error`
0. `Ping`
0. `Connect`
0. `ConnectionNeeded`
0. `ConnectionRequest`
0. `Disconnect`
0. `PacketLoss`
0. `Text`
