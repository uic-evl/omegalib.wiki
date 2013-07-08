> `[[module omega]]`

> **Last revision:** ver. 4.1-alpha5 - 8 Jul 2013

Implements a mission control client. Mission control is a protocol used to communicate to running omegalib * instances, or let different instances to connect with each other and exchange data or python commands.

### Methods
Method(s)| Description
|---|---|
| static `[[MissionControlClient]] create()` | Creates a new mission control client.
| `connect(string host, int port)` | Connects to a mission control server on the specified host and port. The default port used by mission control servers is 22500.
| `dispose()` | Shuts down the client
| `setName(string name)`, `string getName()` | Sets or gets this connection's name. The connection name may be used in log information to identify the client.
| `postCommand(string command)` | Sends a script command to be executed on the server.
| `bool isConnected()` | Returns true if the client is connected to a server.
| `closeConnection()` | Closes the connection. If no connection is open, does nothing.

### Example
