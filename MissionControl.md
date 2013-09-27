> **Last revision:** ver. 4.1 - 18 September 2013<font color=#ff0000> (This is a preliminary / work in progress document and may be incomplete)</font>

## Using external applications to connect to omegalib
The quick-and-dirty way is to use the `mcsend` executable that you can find in your copy of omegalib (in bin)

`mcsend` syntax is like this
```
> mcsend <python-command> [-h host][-p port]
```

for instance, 
```
> mcsend "getSceneManager().setBackgroundColor(Color('white'))" -h machine.mydomain.com
```

will set a white background to an application running on machine.mydomain.com.

For basic message sending, if you can invoke mcsend from your application that's pretty much all you need.

Another option is to connect directly to the omegalib application with a TCP socket, sending a message in the same format used by `mcsend`. This would allow you to keep a connection open and send multiple messages and or / get answers back.

The protocol is pretty basic and is as follows:
 - **4 bytes** - message header (interpreted as 4 ASCII characters)
 - **4 bytes** - data length (converted to 32bit integer)
 - **n bytes** - data

For instance if you want to send a python command to an omegalib application, you would connect to that application on **port 22500** (the default mission control port) and send a message like this:
 - **[bytes 0-3]** - "scmd"   < tells the server this message contains an executable script command
 - **[bytes 4-7]** - command string length
 - **[bytes 8-n]** - command string as ASCII, not \0 terminated.

## Mission Control: Application Control and Collaboration Support
<p align="middle"><img src="http://omegalib.googlecode.com/svn/wiki/MissionControl/mccontrol.png" width="400"/></p><p align="middle">
*^Mission Control Example 1: Controlling an instance through a web interface or the command-line `mcsend` tool.^*
</p>

<p align="middle"><img src="http://omegalib.googlecode.com/svn/wiki/MissionControl/mcp2p.png" width="400"/></p><p align="middle">
*^Mission Control Example 2: Peer-to-peer communication between two omegalib instances.^*
</p>

<p align="middle"><img src="http://omegalib.googlecode.com/svn/wiki/MissionControl/mcserver.png" width="400"/></p><p align="middle">
*^Mission Control Example 3: Multi-application collaboration and control using a standalone mission control server.^*
</p>
