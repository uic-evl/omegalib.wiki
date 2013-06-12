> `[[module omega]]`
> extends `[[SceneNode]]`

Wraps the [omega::Camera](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_1_1_camera.html) class. Controls the applications camera (accessed through `getDefaultCamera()` or additional cameras in the application.

### Methods
Method(s)| Description
|---|---|
`setPitchYawRoll(value)`| Sets the camera orientation as yaw, pitch roll in radians. `value` is a `Vector3`. For example, to rotate 45 degrees around the global Y axis: {{{ camera.setPitchYawRoll(Vector3(0, radians(45), 0)) }}}
`getHeadOffset()`, `setHeadOffset(value)`| 
`setEyeSeparation(float value)`, `getEyeSeparation()`| Gets or sets the eye separation for stereo rendering
`setHeadOrientation(Vector3 value)`, `getHeadOrientation()`| 
`isTrackingEnabled()`, `setTrackingEnabled(value)`| 
`getTrackerSourceId()`, `setTrackerSourceId(value)`| 
`setControllerEnabled(value)`, `isControllerEnabled()`| 
`localToWorldPosition(position)`| 
`localToWorldOrientation(orientation)`| 
`focusOn(node)`| Moves and orients the camera to center the node in the field of view.
