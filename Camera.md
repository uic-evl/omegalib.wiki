> `[[module omega]]`
> extends `[[SceneNode]]`
> wraps [omega::Camera](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_1_1_camera.html)

Controls the applications camera (accessed through `getDefaultCamera()` or additional cameras in the application.

### Methods
Method(s)| Description
|---|---|
`setPitchYawRoll([[Vector]]3 value)`| Sets the camera orientation as yaw, pitch roll in radians. `value` is a `Vector3`. For example, to rotate 45 degrees around the global Y axis: {{{ camera.setPitchYawRoll(Vector3(0, radians(45), 0)) }}}
`[[Vector]]3 getHeadOffset()`, `setHeadOffset([[Vector]]3 value)`| 
`setEyeSeparation(float value)`, `float getEyeSeparation()`| Gets or sets the eye separation for stereo rendering
`setHeadOrientation([[Quaternion]] value)`, `[[Quaternion]] getHeadOrientation()`| 
`bool isTrackingEnabled()`, `setTrackingEnabled(bool value)`| 
`int getTrackerSourceId()`, `setTrackerSourceId(int value)`| 
`setControllerEnabled(bool value)`, `bool isControllerEnabled()`| 
`[[Vector]]3 localToWorldPosition([[Vector]]3 position)`| Converts a position from the local camera reference frame to world reference frame.
`[[Quaternion]] localToWorldOrientation([[Quaternion]] orientation)`| Converts an orientation from the local camera reference frame to world reference frame.
`focusOn([[SceneNode]] node)`| Moves and orients the camera to center the node in the field of view.
`[[CameraController]] getController()` | Gets the controller used to handle this camera navigation.