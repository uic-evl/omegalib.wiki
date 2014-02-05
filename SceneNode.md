> _[[module omega | Python-Reference#module-omega]]_
> wraps [omega::SceneNode](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_1_1_scene_node.html) 

> **Last revision:** ver. 5.1 - 10 December 2013


Base class for nodes in the scene graph

### Methods
Method(s)| Description
|---|---|
**Basic**| 
_create(string name)_ **static**| Creates a scene node with the specified name
_string getName()_, _setName(string name)_| Gets or sets the node name
**Transformation**| 
_setPosition(Vector3 pos)_, _setPosition(float x, float y, float z)_, _[[Vector]]3 getPosition()_| Gets and sets the node position
_translate([[Vector]]3 position, Space space)_, _translate(float x, float y, float z, Space space)_ | Moves the node by the specified amount, using the reference frame specified in _Space_ (see the _Space_ subsection for details)
_setScale([[Vector]]3 pos)_, _setScale(float x, float y, float z)_, _[[Vector]]3 getScale()_| Gets and sets the node scale
_[[Quaternion]] getOrientation()_, _setOrientation([[Quaternion]] orientation)_| Gets and sets the node orientation
_rotate([[Vector]]3 axis, float angle, Space space)_ | Rotates the node around the specified axis by _angle_ radians, using the reference frame specified in _Space_ (see the _Space_ subsection for details)
_yaw(float rads)_, _pitch(float rads)_, _roll(float rads)_| Applies a yaw, pitch or roll to the node (in radians)
_resetOrientation()_ | Resets the node orientation to identity (i.e. zero) orientation |
_lookAt([[Vector]]3 position, [[Vector]]3 upvector)_| Makes the node face the specified position and orients the node Y axis to correspond to the passed up vector.
_setFacingCamera([[Camera]] camera)_ _[[Camera]] getFacingCamera()_| Makes the node face the specified camera (billboard) pass _None_ to disable billboard mode.
**Reference Frame**| 
_[[Vector]]3 convertLocalToWorldPosition([[Vector]]3 position)_ | Converts a position from the local node reference frame to the global reference frame
_[[Vector]]3 convertWorldToLocalPosition([[Vector]]3 position)_ | Converts a position from the global reference frame to the local node reference frame
_[[Quaternion]] convertLocalToWorldOrientation([[Quaternion]] orientation)_ | Converts an orientation from the local node reference frame to the global reference frame
_[[Quaternion]] convertWorldToLocalOrientation([[Quaternion]] orientation)_ | Converts an orientation from the global reference frame to the local node reference frame
**Hierarchy**| 
_int numChildren()_| Gets the number of children of this node
_[[SceneNode]] getChildByName(string name)_| Finds a child by name
_[[SceneNode]] getChildByIndex(int index)_| Gets a child by index. **Note** there is no guarantee the objects will be returned back in the same order they were added. If you need precise ordering, consider adding scene nodes to your own list.
_addChild([[SceneNode]] node)_| Adds a child to this node
_removeChildByRef([[SceneNode]] node)_| Removes a child by reference
_removeChildByName(string name)_| Removes a child by its name
_removeChildByIndex(int index)_| Removes a child by its index
_[[SceneNode]] getParent()_| Gets the node parent
**Visibility**| 
_bool isVisible()_, _setVisible(bool value)_| Gets or sets the node visibility status. A node visibility does not influence children of the node, but only scene objects attached to the node itself. To change children visibility use _setChildrenVisible_ instead.
|_setChildrenVisible(bool value)_ | Recursively sets the visibility of descendants of this node.
**Bounding box**| 
_bool isBoundingBoxVisible()_, _setBoundingBoxVisible(bool value)_| 
_[[Vector]]3 getBoundMinimum()_, _[[Vector]]3 getBoundMaximum()_| Gets the bounding box minimum or maximum points
_[[Vector]]3 getBoundCenter()_| Gets the bounding box center
_float getBoundRadius()_| Gets the bounding box radius
**Selection control**| 
_bool isBoundingBoxVisible()_, _setBoundingBoxVisible(bool value)_| 
_bool isSelected()_, _setSelected(bool value)_| 
_isSelectable()_, _setSelectable(bool value)_| 
**Camera**|
_[[Camera]] getFacingCamera()_, _setFacingCamera([[Camera]] camera)_| Gets or sets the camera this node should be always facing (billboard mode)
_bool isFacingCameraFixedY()_, _setFacingCameraFixedY(bool value)_ | When set to True, Y axis for nodes facing camera will be fixed to the world Y axis. When set to false, the Y axis will follow the camera Y axis (This is the default mode).
**Motion Capture**|
_followTrackable(int trackabeId)_| Starts following the motion-captured trackable _trackableId_
_setFollowOffset([[Vector]]3 offset, [[Quaternion]] orientationOffset)_| Sets the tracking position and orientation offset applied to this object, with respect to the motion captured trackable
_unfollow()_| Stops following a motion-captured trackable
**User Data** |
_string getTag()_, _setTag(string tag)_| Gets or sets the string tag for the node
(**v5.1**) _setFlag(uint bit)_ | Sets a custom flag bit on the node.
(**v5.1**) _unsetFlag(uint bit)_ | Unsets a custom flag bit on the node.
(**v5.1**) _bool isFlagSet(uint bit)_ | Checks if a custom flag is set on the node.

### Global functions
The following is a list of useful global functions related to scene node management
#### _[[SceneNode]] getScene()_
Returns the root node of the scene.

#### _querySceneRay([[Vector]]3 origin, [[Vector]]3 dir, callback, [flags])_
Performs a query on the scene using a ray defined by the _origin_ and _dir_ parameters. For each hit node, it invokes a callback function taking the node reference and distance to the origin as parameters.

The function accepts optional flags that control the query:
- _QueryFlags.QuerySort_ sorts the result nodes from closest to farthest.
- _QueryFlags.QueryFirst_ returns only one result.
Multiple flags can be used together, i.e. _querySceneRay(a, b, func, QueryFlags.QuerySort | QueryFlags.QueryFirst)_

**NOTE:** only nodes tagged as selectable (see _Node.setSelectable_) will be considered for the query.

#### _hitNode([[SceneNode]] node, [[Vector]]3 origin, [[Vector]]3 direction)_
Computes a ray / scene node interesction. Returns a tuple with two elements:
- Elements 0 is a boolean set to true if the ray interescts the node
- Element 1 is a Vector3 storing the intersection position


### The _Space_ Enumeration
The _Space_ enumeration is used by some of the node methods to indicate what is the reference of the applied transformation. _Space_ specifies three values: 
- _Local_: the transformation is applied relative to the node current reference frame
- _Parent_: the transformation is applied relative to the node parent reference frame
- _World_: the transformation is applied relative to the world reference frame



### Examples

#### Basic
``_python
	# gets the root scene node
	root = getEngine().getScene()
	# prints the node position
	print(root.getPosition()
	
	root.setPosition(Vector3(0, 2, -2))
	
	# scale is returned as a Vector3
	scale = root.getScale()
	scale.x = 0.1
	root.setScale(scale)
	
	# orientation is of Quaternion type
	print(root.getOrientation())
	
	# yaw, pitch roll are in radians	
	root.yaw(1)
_`_

#### Hierarchy, relative position, rotation around another node
_`_python
from omega import *
from euclid import *
# needed for radians()
from math import *
 
a = SceneNode.create('a')
b = SceneNode.create('b')
 
a.addChild(b)
 
# set position of a relative to b
b.setPosition(Vector3(0,1,0))
 
# set position of a: after this, world position of b will be (1,1,0)
a.setPosition(Vector3(1,0,0))
 
# apply 90 degrees yaw to a: b will rotate around a's center (1,0,0)
a.yaw(radians(90))
_`_

#### Simple node hit callback
_`_python
node = SceneNode.create('node')
getScene().addChild(node)
node.setSelectable(true)

# attach some stuff to the node...
# [ ... ]

def queryCallback(node distance):
	print("Node " + node.getName() + " hit at " + distance)

querySceneRay(Vector3f(0, 0, 0), Vector3f(0, 0, -1), queryCallback)
_`_

#### Picking and moving objects
_`_python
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
_`_

#### The _hitNode_ function
_`_python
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
_``