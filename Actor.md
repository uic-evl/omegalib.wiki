> [[module omega | Python-Reference#module-omega]]

Actors can be used to modularize interaction and animation in an omegalib script. Each actor has its own update, event and command handler callbacks and can be derived from a python class to define custom behaviors.

### Methods
Method(s)| Description
|---|---|
| `kill()` | Kills this actor. The `dispose()` callback will be invoked as part of the kill process.
`setSceneNode(SceneNode node)` `SceneNode getSceneNode()` | Gets or sets the scene node this actor will control. Actors do not need to be attached to a scene node, this method is optional and just here for convenience.
| `setUpdateEnabled(bool enabled)`, `bool isUpdateEnabled()`| Gets or sets the update enabled flag. When set to true, this Actor update callback will be called for each frame.
| `setEventsEnabled(bool enabled)`, `bool areEventsEnabled()`| Gets or sets the events enabled flag. When set to true, this Actor event callback will be called for each received event.
| `setCommandsEnabled(bool enabled)`, `bool areCommandsEnabled()`| Gets or sets the commands enabled flag. When set to true, this Actor event callback will be called for each received quick command. See the [[QuickCommands]] page for more information.
| **Callbacks** |
| `onUpdate(int frame, float time, float dt)` | The frame update callback
| `onEvent(Event e)` | The event handling callback
| `onCommand(string command)` | The command handling callback
| `dispose()` | Called after this actor is killed.


### Examples ###

#### Basic ####
```python
# This example creates a spinning cube every time the user right-clicks on the window.
# A custom Actor keeps track of each cube spinning.
from math import *
from euclid import *
from omega import *
from omegaToolkit import *
from cyclops import *

# The actor list is needed to avoid garbage-collecting alive actors.
actors = []

class SpinningCube(Actor):
	cube = None # The cube
	def __init__(self, position):
		super(SpinningCube, self).__init__("spinCube")
		actors.append(self) # Add myself to the actor list
		# Setup the cube
		self.cube = BoxShape.create(0.5, 0.5, 0.5)
		self.cube.setPosition(position)
		self.cube.setEffect('colored -d #ff8080')
		self.setUpdateEnabled(True) # Enable the update callback
		
	def dispose(self):
		# remove myself (and the cube) from the scene.
		actors.remove(self)
		self.cube.getParent().removeChildByRef(self.cube)
	
	# Update animates the cube
	def onUpdate(self, frame, time, dt):
		self.cube.yaw(dt)
		self.cube.pitch(sin(time) / 5.0)

scene = getSceneManager()

# Create light
light1 = Light.create()
light1.setColor(Color(0.8, 0.8, 0.8, 1))
light1.setPosition(Vector3(0, 4, -4))
light1.setEnabled(True)

def onEvent():
	e = getEvent()
	if(e.getServiceType() == ServiceType.Pointer):
		if(e.isButtonDown(EventFlags.Button2)):
			r = getRayFromEvent(e)
			# Create a new spinning cube 5 meters away from the pointer
			pos = r[1] + r[2] * 5
			SpinningCube(pos)

setEventFunction(onEvent)
```

#### Actor Picking ####
https://gist.github.com/febret/6314793