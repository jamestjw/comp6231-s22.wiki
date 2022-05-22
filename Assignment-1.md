# Assignment 1

## Class Diagram
![class-diagram](https://www.plantuml.com/plantuml/png/dLRTRjem5BxdANotdwel45LT6LGh6go8CFLYcYQJd865iP5jg5ZLTz-9OoUsaspQk43a_9_lVEU4EsseCgS37nMSQasM06eAXZAkoSk8uEUQqB9Ke7L6SgEOs3hfKIgJ4IQCVRPVLsGBPbnRltqNsLlL4bqgUUNqEWepii8mAQYwD4bBQcX67gZUBUZHoJQS5dlEDEOTAqKlDtM2sr6ReWeVzE0KkbQS9IkTf0GE1iQY_EXZDWPOMLBJ--lhA6XGUGvK5JjGJTr7vvebZVaQrKb4fM2dJ1Vo3AgorubEqpFqoR7JgNDR8DXq2m7U2RIrsIK7TGxgL72KipAPwU743IkezaCSKY-ZsRyXwyVfOqQ-09J4x9Z-uAityfYHZPGSg4XZvBBO0qPPn8AGJKmmmoXdlw0nId30BlWbaMrEZ9THwolGHodqtp5QAcba8Rb3wGMN0zE-aiNN-Nes6UVh7-FfT7MVvn4mFMRBnzMw1MW0xK6gj3xrq5guFP-hfKqONUsN2zCiGHko8NNQgQTsJ9C_6tlIUmnNMAbcHWwkx-0Qucdfjb59vhYHDpDXO0lgDjhPn5wV3fN4cRPphTbKXMbg2Yv79HyDr318vu9B3U6PIBjFw8CBa960rVXSK250eRJ-uSJFYfbAkaHoc2Vx470W2p8CNv6D0helvREOoCE1Yl8pN5gwV_lkh7QeuR22WpJW33iRLUa-GNEeNUM0Zg9ZMvnhOSJh6ATQnlH4OiU50PlGtuG0H5iIvVp1bjWUgd_6h0NzFsf7O0DSscFHCsHSXaxLlfq5PMAzmv6KdNOwDp6U9kRgEjjKQG5T_lMT-6dQOCeeLnOYDhVxqIvECm0KsiYUouDNoA_EP0V5dh2VTdrmzcZAE2Su_-fbvP9UMInwhbZyBw7JNdgn6Zo6BPips6SIOD6d3l3eKtU6vSSobzjjC8pc9S6jF7DwfvKduwYCmm9wy7lUU24kCu4Feh2R5JXVsP4gSw-KL16McAabrHqk0VxD-mq0 "class-diagram")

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

## Extended Repository Access Protocol (ERAP)


