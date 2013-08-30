> ``[[module omega | Python-Reference#module-omega]]``
> extends `[[SceneNode]]`
> wraps [omega::Camera](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomega_1_1_camera.html)

> **Last revision:** ver. 4.2-alpha4 - 26 Aug 2013


Controls the applications camera (accessed through `getDefaultCamera()` or additional cameras in the application.

### Methods
Method(s)| Description
|---|---|
`setEnabled(bool enabled)` `bool isEnabled()` | When set to disabled, the camera will not draw new frames.
`setPitchYawRoll([[Vector]]3 value)`| Sets the camera orientation as yaw, pitch roll in radians. `value` is a `Vector3`. For example, to rotate 45 degrees around the global Y axis: ` camera.setPitchYawRoll([[Vector]]3(0, radians(45), 0)) `
`[[Vector]]3 getHeadOffset()`, `setHeadOffset([[Vector]]3 value)`| 
`setEyeSeparation(float value)`, `float getEyeSeparation()`| Gets or sets the eye separation for stereo rendering
`setHeadOrientation([[Quaternion]] value)`, `[[Quaternion]] getHeadOrientation()`| 
`focusOn([[SceneNode]] node)`| Moves and orients the camera to center the node in the field of view.
`int getCameraId()` | Gets the unique id of this camera. 
`float getNearZ()` `float getFarZ()` `setNearFarZ(float near, float far)` | Gets or sets the near and far Z clipping planes for this camera.
**Tracking and Navigation** |
`bool isTrackingEnabled()`, `setTrackingEnabled(bool value)`| 
`int getTrackerSourceId()`, `setTrackerSourceId(int value)`| 
`setControllerEnabled(bool value)`, `bool isControllerEnabled()`| 
`[[CameraController]] getController()` | Gets the controller used to handle this camera navigation.
**View Management** |
`[[DisplayTileConfig]] getCustomTileConfig()` | Gets the custom rendering configuration for this camera. Cameras usually render using the tile configuration of the physical tile they are rendering to. Setting this display tile configuration to enabled will cause the camera to render using these custom settings instead.
`[[Vector]]2 getViewPosition()` `setViewPosition(float x, float y)` | experimental
`[[Vector]]2 getViewSize()` `setViewSize(float x, float y)` | experimental
| `bool isSceneEnabled()` `setSceneEnabled(bool enabled)` | When set to true, will draw all 3D scene render passes for this camera. Set to true by default.
| `bool isOverlayEnabled()` `setOverlayEnabled(bool enabled)` | When set to true, will draw all 2D overlay render passes for this camera. Set to true by default.