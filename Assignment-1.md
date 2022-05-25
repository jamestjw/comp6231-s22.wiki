# Assignment 1

## Class Diagram
![Assignment 1 class diagram](https://www.plantuml.com/plantuml/png/dLPDRzim3BtdL-YsZwA7NOsYQzeCQx5s2P80FGp3e4Y48rIM0ab94HJzxwDasPPbf_l8eOWUAUgHV6HpPHqrRbz9ChLMbAe2vSWdmYIrbd11IqEhINrQ09WPE2ga9IyJWfzpGZatO6r1Liu8LKPqfuqhY50kdCEVCrA2Mo3-_aDjUPsaOGLpGYjgZcraJXqjo2srsmUwYzX6KlOaXSNWKsFeyQ9-zNBIFU739qIZmTQ6WnOy8XmaE9WgVjt4R1sGMSRfu_bvBsZ2V0NKi2sOblSkNYson1gEPgzwL31JOPa-WF7-DhDPUe0n73ETnMiFM7zQWdU8JSXAMxiTLs0E2Ky3Ett7iyPviFPRz5g8H3Hx0aHcs1QlYLKuT_qDT-KnexdP2ybxB9PWTrhPFzDT6Eqqqp8IVa6TEi5UoVLoFftTJ5VhNulvSfrI_EkC6b5uvMUoy2ADRMkLrBMmLKREiT57lzPlEpVAQR9V8bChd3uv0oUrZ4CuJCCZzoZhYplbe0HpsHD-vc_tbKUYQzUHkii-JCif6J-FJqvmU4VMyzcy8Dy1E75ROJ_7-qng2-civTbdZKVf5IHH6vuPLGeCelMN23yRuJowmEwxnt18D50aBvmUnOq1-iJrixhHLKKL_mR7JgW_VaQlBLeaBA7I3g9Z5iS4srTejrra3dXH3NpPeGPxmktNgSQ4lT6OCNCG7jneBO6gj8Y14fNoDb3iflsVQzOL_J-uOs6JkdHZFj9a78O1woQT1ohKUeijuODqdDvr-G-xYMyDBuUdSW93_OtjoTd8LkafgbkIzs4-ki5f6u1WYDne-OqjvDCRMKpz_vu3nlaIQbCyxTbkjZ6N9BqnSvBYc7bG_wRIzxeia_gsYrq6l8ZsQDLx5zM9zGVyAHBBqTx2kjmfF2WMXYMvV1QwPDmNOxJfrH9VwdHoXRh6dp-_0G00 "Assignment 1 class diagram")

## Repository
A repository allows the storage of values (**integers only** for the sake of simplifying things) corresponding to keys (any string is a valid key as long as it does not contain a dot).

### Set
Make a particular key correspond to a list containing just the given value.

### Add
Adds a value to the list of values that correspond to a particular key. If the key does not exist yet, then a new list will be created for it.

### Get
Returns a particular list of values corresponding to a particular key, this returns an empty list if the key does not exist.

### Sum
Returns the sum of values corresponding to a particular key. This returns 0 if the key does not exist.

### Delete
Delete a particular key-value pair by specifying the key. This is a no-op if the key does not exist.

### Min (TODO)
### Max (TODO)
### Avg (TODO)

### Reset (TODO!)
Wipe out the entire repository

## Repository Access Protocol (RAP)
All commands are case sensitive. When the server encounters an invalid syntax or an invalid argument, it returns an error message that begins with `ERR`.

### Initial connection
When you first connect to a repository via the RAP, you will be greeted with the message `OK Repository <<ID>> ready`. The server identifies itself with a unique ID.

### Setting a value
In order to set a value in the repository, the following command should be used.

```
SET <key> <value>
```

This corresponds to the [set](https://github.com/jamestjw/comp6231-s22/wiki/Assignment-1#set) operation of the repository. 

The server responds with the below upon a successful set.

```
OK
```

### Adding a value
In order to add a value to a particular key, the following command should be used.

```
ADD <key> <value>
```

This corresponds to the [add](https://github.com/jamestjw/comp6231-s22/wiki/Assignment-1#add) operation of the repository. 

The server responds with the below upon a successful addition.

```
OK
```

### Deleting a key
In order to delete a particular key, the following command should be used.

```
DELETE <key>
```

This corresponds to the [delete](https://github.com/jamestjw/comp6231-s22/wiki/Assignment-1#delete) operation of the repository.

The server responds with the below regardless of whether the key exists.

```
OK
```

### Getting a key
In order to get the values that correspond to a particular key, the following command should be used.

```
GET <key>
```

This corresponds to the [get](https://github.com/jamestjw/comp6231-s22/wiki/Assignment-1#get) operation of the repository.

The server responds with the below if the key exists.

```
OK <value>
```

If the key does not exist, the server returns the following

```
OK
```


### Summing up the values of a key
In order to sum up the values that correspond to a particular key, the following command should be used.

```
SUM <key>
```

This corresponds to the [get](https://github.com/jamestjw/comp6231-s22/wiki/Assignment-1#get) operation of the repository. 

The server responds with the below upon a successful summation.

```
OK <sum>
```

## Peer Discovery
The peer discovery protocol (PDP) makes use of a known address and port for communication, i.e. `230.0.0.0:6789`.

Every 5 seconds, each peer sends out a **discovery message** to the above multicast address. The message has the format

```
DISCOVER <peer-id>
```

e.g. the peer with ID `R1` would send out the message `DISCOVER R1`.

The peers who receive this discovery message should then respond with an **existence message** of the following format to announce their existence

```
ALIVE <peer-id> <address> <port-number>
```

e.g. suppose that the peer `R2` responds to `R1`, it would send the message

```
ALIVE R2 127.123.8.1 60521
```

A peer that receives an **existence message** will parse it and store the details of its fellow peer in a `PeerDictionary`. If 2 different peers with different addresses and ports claim to have the same ID, that ID will then be blacklisted and users will no longer be able to connect to it.

## Extended Repository Access Protocol (ERAP)

## List peers
In order to find out which peers are connected to a particular server, the client may use the command

```
GET-PEERS
```

After which the server responds with a list of IDs that correspond to its peers.

```
OK R2, R4, R5, R1
```

## Remote operations

All the operations that are valid in the RAP are also valid here, users are just given the possibility of specifying which repository should each action be carried out on. For example, the below command would set the key `A` to a value of `10`.

```
SET A 10
```

If the client intends to set the value of `A` on a different repository, he may do so by specifying the exact repository using the dot notation, e.g. 

```
SET R1.A 10
```

The above is also valid for all the commands that have been defined in the RAP. Below is a non-exhaustive list of examples 

```
GET R5.b
SUM R4.c
ADD R2.d 5
DELETE R1.a
```

When a particular server is requested to carry out an operation on a peer, it forwards the operation to its peer. For instance, if the server `R1` receives the below request

```
DELETE R2.b
```

It searches for the address and port of `R2` in its `PeerDictionary` and sends the following command to `R2`

```
DELETE b
```

`R1` would then forward the response of `R2` to the client. 

If the server does not recognise the peer server, e.g. if a user intends to communicate with a server that does not exist or if the server has not been discovered yet via the [PDP](https://github.com/jamestjw/comp6231-s22/wiki/Assignment-1#peer-discovery), the server responds with the below error message


```
ERR Non-existence or ambiguous repository R2
```

## Distributed operations
Clients are also able to carry out distributed aggregations

### Distributed sum
Suppose that the client is connected to `R1` and wants to sum up the values that correspond to the key `a` on the servers `R1`, `R2`, and `R3`. The below command should be used

```
DSUM a INCLUDING R2 R3
```

This returns the below on a successful summation


```
OK <sum>
```

This does not return an error if the key does not exist on any of the servers, if the key is absent on all the servers the sum would be 0.


