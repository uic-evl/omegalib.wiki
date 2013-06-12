> `[[module omega]]`

This functions control execution and can be used to start stop and clean scripts, and to execute deferred code.

### `oexit()`

Exits the application

### `isMaster()`

Returns `True` if the script is executing on the **master node** of a cluster display system.

### `queueCommand(script)`

Queues a script command for execution. The command will be executed during the next update cycle.

### `broadcastCommand(script)`

**For cluster systems only**. When executed on the master node, it tells all the slaves (and itself) to execute the specified command. Useful to implement event handlers after some code executed only on the master node (i.e. caching of remote data).
A `broadcastCommand` call executed on a slave node does nothing. A call on a non-cluster environment behaves like `queueCommand`.

Example:
```python
	import urllib
	# On the master node, fetch an image somewhere on the internet
	if(isMaster())
		urllib.urlretrieve("http://www.digimouth.com/news/media/2011/09/google-logo.jpg", "local-image.jpg")
		# Call this when you are done
		broadcastCommand('onImageLoaded()')
	
	# This will be called on all nodes once the image is loaded. You can open the image here.
	# (Assuming use of a shared filesystem in your cluster installation)
	def onImageLoaded():
		img = loadImage("local-image.jpg")
```


### `orun(script)`

Runs an external script. The script is executed immediately.

### `oclean()`

Stops the current script, cleans the engine and get everything back to its initial state.

### `ocleanrun(script)`

Like orun, but performs a cleanup first. Useful for runtime switching to a different application.

### `getHostname()`

Gets the name of the host running the slave instance of omegalib

### `isHostInTileSection(string host, int tilex, int tiley, int tilew, int tileh)`

Returns true if the specified host owns at least a tile in the specified tile rectangle.
Example:
```python
	# Prints TRUE on hosts that are within the tile rectangle [1,1 -> 2,1]
	if(isHostInTileSection(getHostname(), 1, 1, 2, 1) print('TRUE')
```
