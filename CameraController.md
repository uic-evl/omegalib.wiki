> ``[[module omega | Python-Reference#module-omega]]``

**Last revision:** ver. 4.0.6 - 21 June 2013

Implements a navigation technique applied to a camera.

### Methods
Method(s)| Description
|---|---|
|`float getSpeed()`, `setSpeed(float speed)` | Gets or sets the movement speed for the controller, in meters per second.
| `reset()` | resets this controller navigation data. It can be used after manually setting the owner camera position or orientation, to tell the controller to update its internal state.
