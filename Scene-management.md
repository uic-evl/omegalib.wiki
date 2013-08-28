> ``[[module omega | Python-Reference#module-omega]]``
> **Last revision:** ver. 4.2-alpha4 - 22 Aug 2013

These functions are used to access the scene, query nodes and read input events.

### `[[SceneNode]] getScene()`
Returns the root node of the scene.

Example:
```python
# Move the entire scene
root = getScene()
root.setPosition(Vector3(0, 2, 0))
```


### `[[Event]] getEvent()`
Returns the event currenty being processed. Should be used only inside an event handler function.

### `getRayFromEvent([[Event]] evt)`
Returns a 3D ray from events that support ray generation.
`Pointer`, `Wand` and `Mocap` events all support the generation of 3D rays into the scene. A typical use of rays is object picking. (see `querySceneRay`)
The function returns a tuple containing three values:
- A boolean, se tto true when ray generation was sucessfull
- A `Vector3` containing the ray origin
- A `Vector3`containing the ray direction

### `getRayFromPoint(float x, float y)`
Returns a ray from a 2D point on the screen plane. This method works for tiled displays as long as they provide a planar mapping of the display geometry (`PlanarDisplayConfig` and `CylindricalDisplayConfig` work. `CustomDisplayConfig` does not).
The function returns a tuple containing three values:
- A boolean, se tto true when ray generation was sucessfull
- A `Vector3` containing the ray origin
- A `Vector3`containing the ray direction

### `querySceneRay([[Vector]]3 origin, [[Vector]]3 dir, callback, [flags])`
Performs a query on the scene using a ray defined by the `origin` and `dir` parameters. For each hit node, it invokes a callback function taking the node reference and distance to the origin as parameters.

The function accepts optional flags that control the query:
- `QueryFlags.QuerySort` sorts the result nodes from closest to farthest.
- `QueryFlags.QueryFirst` returns only one result.
Multiple flags can be used together, i.e. `querySceneRay(a, b, func, QueryFlags.QuerySort | QueryFlags.QueryFirst)`

**NOTE:** only nodes tagged as selectable (see `Node.setSelectable`) will be considered for the query.

Example 1 - Simple query:
```python
node = SceneNode.create('node')
getScene().addChild(node)
node.setSelectable(true)

# attach some stuff to the node...
# [ ... ]

def queryCallback(node distance):
	print("Node " + node.getName() + " hit at " + distance)

querySceneRay(Vector3f(0, 0, 0), Vector3f(0, 0, -1), queryCallback)
```


Example 2 - Picking and moving objects:
```python
# Create multiple objects, do setSelectable(True) on them
# to make them selectable in ray queries
# [...] Skipping code

# Create an interactor, this will be used to move objects once they
# are selected
interactor = ToolkitUtils.setupInteractor('config/interactor')

# This function is called when an object is picked.
# Just set the object as the active movable object by passing it
# to the interactor
def onObjectSelected(node, distance):
	interactor.setSceneNode(node)

# Event function: on pointer events when the left button is pressed,
# do picking. 
def onEvent():
	e = getEvent()
	if(e.getServiceType() == ServiceType.Pointer):
		# When the confirm button is pressed:
		if(e.isButtonDown(EventFlags.Button1)):
			r = getRayFromEvent(e)
			if(r[0]): querySceneRay(r[1], r[2], onObjectSelected)

setEventFunction(onEvent)
```

### `hitNode([[SceneNode]] node, [[Vector]]3 origin, [[Vector]]3 direction)`
Computes a ray / scene node interesction. Returns a tuple with two elements:
- Elements 0 is a boolean set to true if the ray interescts the node
- Element 1 is a Vector3 storing the intersection position

```python
cube = BoxShape(1,1,1)
# This event handler changes a cube color when it's clicked.
def onEvent():
	e = getEvent()
	if(e.isButtonDown(EventFlags.Button2)):
		r = getRayFromEvent(e)
		hitData = hitNode(cube, r[1], r[2])
		if(hitData[0]):
			cube.setEffect('colored -e red')
setEventFunction(onEvent)
```