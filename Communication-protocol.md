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
0. `ConnectionNeeded`
0. `ConnectionRequest`
0. `Disconnect`
0. `PacketLoss`
0. `Text`



## Message types

### `Ping`
Pings aim to make sure the connection with the distant peer is still alive, and no incoming messages have been missed.
To initiate a ping, a peer sends an important message of `type` `Ping` with all of its `argument` fields' bits unset.
On reception of a `Ping` initiating message, a peer sends back a similar but untracked `Ping` response message.

#### Check for prematured disconnection (not implemented yet)
A peer sends one `Ping` initiating message per second to its distant peer.
If no response was received for the five last `Ping` messages sent, the distant peer is considered disconnected.

#### Check for missed incoming messages
A peer keeps a record of every received message's non-null `id`.
If an `id` is skipped in the expected continuous sequence of integers from 1 to 255, a message was missed.
The peer then sends a new important `Ping` message, with its first `argument` equal to the `id` of the missing message.
Finally, the distant peer sends the lost message again, as if it was the first try, and does not respond to the ping.

### `JoinGame`

In order to join a game, a client peer sends a `JoinGame` message to the server lobby peer (port 8765), whose first argument is the id of the game to join, or 0 to ask for the launch of a new game.
The server then creates a unique peer that establishes an exclusive connection with the client, and introduces itself by sending a `JoinGame` response whose first argument is the non-null id of the game.