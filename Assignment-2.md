# Assignment 2

## Team

James Juan Whei Tan - 40161156

Vithushon Maheswaran - 27052715

## VCS

Development of the project was carried out in a [Github repository](https://github.com/jamestjw/comp6231-s22/tree/main/assignment-2).

## Implementation Platform 
The implementation platform is Java

## Repository Core
A repository allows the storage of values (**integers only** for the sake of simplifying things) corresponding to keys (any string is a valid key as long as it does not contain a dot).

The Repository Core package defines the core interfaces that are implemented in the service
implementation.

## Repository Implementation (Basic Functionality) 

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

### Min
Returns the minimum value corresponding to a particular key. This returns `null` if the key does not exist.

### Max
Returns the maximum value corresponding to a particular key. This returns `null` if the key does not exist.

### Avg
Returns the average value (in floating point) corresponding to a particular key. This returns 0.0 if the key does not exist.

### Reset
Wipe out the entire repository

### Enum Keys
By receiving a callback, enumerates all keys currently stored in the repository.

### Enum Values
By receiving a key, and a callback, enumerates all values associated with the given key, currently stored in the repository.

## Repository Implementation (Extended Functionality) 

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

### Distributed average
Suppose that the client is connected to `R1` and wants to find the average value of `a` across the repositories `R1`, `R2`, and `R3`. The below command should be used

```
DAVG a INCLUDING R2 R3
```

This returns the below on a successful aggregation


```
OK <avg>
```

This does not return an error if the key does not exist on any of the servers, if the key is absent on all the servers the result would be  `0.0`, i.e. 

```
OK 0.0
```

### Distributed min/max
Suppose that the client is connected to `R1` and wants to find the min/max value of `a` across the repositories `R1`, `R2`, and `R3`. The below command should be used

```
DMIN a INCLUDING R2 R3
```

or

```
DMAX a INCLUDING R2 R3
```


This returns the below on a successful aggregation


```
OK <res>
```

This does not return an error if the key does not exist on any of the servers, if the key is absent on all the servers the result would be  `null`, i.e. 

```
OK
```
## Service Deamon
The deamon registers the RMI repository. The service uses distribution module, as specied in section 4.4 of the Assignment specification. Upon stopping the service, the service unregisters itself from the network of known repositories

## Distribution
By Extending the IDirectory interface, the IRegistry interface provides a distributed registry mechanism
for all repositories. Each repository registers itself through the IRegistry.register() method. 
Each repository is responsible to keep track of all other registries.


## Client
The client program connects to a given repository, demonstrating basic as well as extended repository functionalities

## Error Handling

## The UML Diagram








