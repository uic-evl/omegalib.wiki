> ``[[module omega | Python-Reference#module-omega]]``

> **Last revision:** ver. 4.2-alpha1 - 8 Aug 2013


These global functions are used to manage cameras.

### `[[Camera]] getDefaultCamera()`
Returns the main omegalib camera instance

### `[[Camera]] getCamera(string name)`
Finds a camera by name

### `[[Camera]] getCameraById(int id)`
Finds a camera by id. Each camera created by an application has a unique id. When a camera gets destroyed its id will not get recycled.

### `[[Camera]] getOrCreateCamera(string name)`
Finds a camera by name, or creates it if no camera with the specified name exists.

### `setTileCamera(string tileName, string cameraName)`
Sets the camera attached to the specified tile (by name). The tile names can be obtained using the `getTiles()` function. If a camera with the specified name does not exist, it will be created.

### `setNearFarZ(near, far)`
Sets the near and far clip planes for the default camera

### `getNearZ()`
Gets the near clip plane for the default camera

### `getFarZ()`
Gets the far clip plane for the default camera
