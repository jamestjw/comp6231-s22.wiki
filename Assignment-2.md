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

### List
Lists all keys

### Get
Returns a particular list of values corresponding to a particular key, If the key does not exist, returns error. (Returns an empty list if the key does not exist)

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

By calling the method `aggregate()`, the client informs the
Distributed Repository that which repositories are to be used.

### Distributed sum
`Integer dsum(String key, String[] repids);`

Returns the sum of values corresponding to a particular key. This returns 0 if the key does not exist.

This does not return an error if the key does not exist on any of the servers, if the key is absent on all the servers the sum would be 0.

e.g.
```
r1.dsum("a", new String[] { "R2", "R3" })
```

### Distributed average
Suppose that the client is connected to `R1` and wants to find the average value of `a` across the repositories `R1`, `R2`, and `R3`. The below command should be used

`Double davg(String key, String[] repids);`

e.g.
```
r1.davg("a", new String[] { "R2", "R3" })
```

### Distributed min/max
Suppose that the client is connected to `R1` and wants to find the min/max value of `a` across the repositories `R1`, `R2`, and `R3`. The below command should be used

`Integer dmin(String key, String[] repids);`

`Integer dmax(String key, String[] repids);`

e.g.
```
r1.dmin("a", new String[] { "R2", "R3" })
```

## Service Deamon
The deamon registers the RMI repository. The service uses distribution module, as specied in section 4.4 of the Assignment specification. Upon stopping the service, the service unregisters itself from the network of known repositories

## Repository Distribution and Registry
By extending the `IDirectory` interface, the `IRegistry` interface provides a distributed registry mechanismnm 
for all repositories. Each repository registers itself through the `IRegistry.register()` method. 
Each repository is responsible to keep track of all other registries.

## Peer Discovery

Implemented using RMI, by which every repository will keep a copy of all registered repository.
Upon receiving a new registration request, the receiving repository will add the information to its in-memory database, and then replicate the info to all connected repositories by passing along the information, thereby implementing a full mesh and all repositories will have the links to all other repositories. If the information already exists, the information is discarded.

## Client
The client may connect to any repository. Access to all repositories are available through
the IDistributedRepository interface. This interface provides local access to the local
repository, including the local aggregate method(s). Additionally, the aggregate interface
enables the client to query aggregate methods over multiple repositories

## Error Handling

Errors are handled in the repository implementation. In case of errors, `RepException` is thrown, by which, the exception is eventually caught and processed by the client.

## The UML Diagram

https://www.plantuml.com/plantuml/png/dLPDRzGm4BtxLvXoMMXNMf2G05LHeUMm0eIq5LnAGTvacZLrx61FLbrL_Uyq7zb9upgrS0zjFI_Futbl9ZbnA2nMXMBFS0C5y589gHcQagFXQuDe2fv92obAevcxbheKLXHSIGsuAu4RYnl3MAg4S_nKIT38RnddXroaAJYtWi8WhA0qJgAn4jpinNk-DJAx1ysvS0ui_eQ_is_hFv3Y4Mz_4-QGRuMgu5GejHRfzMof4NAmGy0rxFRXSxHIvyDe8QJkjYyk-y1Tdx7H6b8qbXyVymse4YnFalO2EU2Pj4rqHxpB_LuFMa4k7ThTzzMIOEqV7iy4fgzH64Hd3VFfjtoUOT8rHAuhX8pYOzAFk-LP53419yZlcDG8zagam9SVyjn2BX3gEjD-adHcSLL1X9t4hOksEGNEJBLMqAbwy_W3XTHUu64khKjxn_W9XJqLPydXOUIMm3bAEgmxeZTeitabTJQuHAYeVjt3vsHKiAFzOQFIPQH264Fr3MD8DCAGV8CxaCa2QTic39ReF2qgFG8zgiEJ1RBW06asjPOdnY_IuN5toQG9WwuAi0BXHsq6rsSuzjUGKRbPJzMYHqoVOUTc4y-BBADZ_3de0AV26IX0w13ZGVXLIDtt8WhRDBjVTAhYETYjJE7f2RiN-7RQsX5oXnfcNXUcJcZYmNbtVOB5seWkKdwwIQ54QNJj8TZ_aoG46PZCtPCem0PmI_f52nGlx7I_XSTehFN2ypQ-3U8RYwRGv6YF7rn-VqUFHBzZOwOWUMRSBu_xmg4f-zIe1JqVihQat5lpY-UBnTlNYyLH9jm6iilvBpuMeCSo-kJnIDwygt_s90b_Q7fQBF3k6MJIV4csYGm1j1ZD_k4ASD1xTCpXSuSuw2Dak5Wp-cXD5yHJjEMWgyGeuwEV8ebNXXACo2GW8_DlEP598EqGoS6h0_wIY3fz4dvWEvwV-XuHJnfPe_yc8J0x0PrLXVe7






