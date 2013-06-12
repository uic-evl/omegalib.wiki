> `[[module omega]]`

These global functions that control the camera.

### `getDefaultCamera()`

Returns the main omegalib camera instance

### `getCamera(name)`

Finds a camera by name

### `getOrCreateCamera(name)`

Finds a camera by name, or creates it if no camera with the specified name exists.

### `setTileCamera(tileName, cameraName)`

Sets the camera attached to the specified tile (by name). The tile names can be obtained using the `getTiles()` function. If a camera with the specified name does not exist, it will be created.

### `setNearFarZ(near, far)`

Sets the near and far clip planes for the default camera

### `getNearZ()`

Gets the near clip plane for the default camera

### `getFarZ()`

Gets the far clip plane for the default camera
