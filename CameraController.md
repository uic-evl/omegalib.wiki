> [[module omega | Python-Reference#module-omega]]

**Last revision:** ver. 6.0-beta6 - 8 January 2015

Implements a navigation technique applied to a camera.

### Methods ###
Method(s)| Description
|---|---|
|`float getSpeed()`, `setSpeed(float speed)` | Gets or sets the movement speed for the controller, in meters per second.
| (**6.0-beta6**) `setFreeFlyEnabled(bool enabled)`, `bool isFreeFlyEnabled()` | Gets or sets freefly mode. Freefly implementation is controller-specific but in general means that the user will have limited control on the camera orientation (typically only on yaw).
| `reset()` | resets this controller navigation data. It can be used after manually setting the owner camera position or orientation, to tell the controller to update its internal state.
