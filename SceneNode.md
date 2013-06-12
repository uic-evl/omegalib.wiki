> `[[module omega]]`
> wraps [omega::SceneNode](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_1_1_scene_node.html) 

Base class for nodes in the scene graph

### Methods
Method(s)| Description
|---|---|
**Basic**| 
`create(name)` **static**| Creates a scene node with the specified name
`getName()`| Gets the node name
**Transformation**| 
`getPosition()`| Gets the node position
`setPosition(pos)`, `getPosition()`| Gets and sets the node position
`getScale()`, `setScale(pos)`| Gets and sets the node scale
`getOrientation()`, `setOrientation(orientation)`| Gets and sets the node orientation
`yaw(rads)`, `pitch(rads)`, `roll(rads)`| Applies a yaw, pitch or roll to the node (in radians)
`lookAt(position, upvector)`| Makes the node face the specified position and orients the node Y axis to correspond to the passed up vector.
`setFacingCamera(camera)` `getFacingCamera()`| Makes the node face the specified camera (billboard) pass `None` to disable billboard mode.
**Hierarchy**| 
`numChildren()`| Gets the number of children of this node
`getChildByName(name)`| Finds a child by name
`getChildByIndex(index)`| Gets a child by index
`addChild(node)`| Adds a child to this node
`removeChildByRef(node)`| Removes a child by reference
`removeChildByName(name)`| Removes a child by its name
`removeChildByIndex(index)`| Removes a child by its index
`getParent()`| Gets the node parent
**Visibility**| 
`isVisible()`, `setVisible(value)`| Gets or sets the node visibility status
**Bounding box**| 
`isBoundingBoxVisible()`, `setBoundingBoxVisible(value)`| 
`getBoundMinimum()`, `getBoundMaximum()`| Gets the bounding box minimum or maximum points (as `Vector3`)
`getBoundCenter()`| Gets the bounding box center (as `Vector3`)
`getBoundRadius()`| Gets the bounding box radius
**Selection control**| 
`isBoundingBoxVisible()`, `setBoundingBoxVisible(value)`| 
`isSelected()`, `setSelected(value)`| 
`isSelectable()`, `setSelectable(value)`| 
`getTag()`, `setTag(tag)`| Gets or sets the string tag for the node
`getFacingCamera()`, `setFacingCamera(camera)`| Gets or sets the camera this node should be always facing (billboard mode)

### Examples

#### Basic

```python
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
```
