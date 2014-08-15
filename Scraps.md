This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress ##

--------------------------------------------------------------------------------
### MVI: app manager ###

#### client start syntax ####
Ideally, want to only pass a thing to an app command line. I.e.
- `myapp runwithappmanager.cfg --mc @hostname`
Configuration file is used to disable undesired services and to specify layout 
template script (which also creates AppController). 

#### Multi App Input ####

**User-controllable inputs (pointer, wand, keyboard)**
- When alt button not pressed, only one associated application receives input
- When alt button is pressed, if input is pointer or wand, it's 2D position is
used to select app that will receive input event. Application will typically go
in alt mode and use the event to control the canvas. Wand events will be 
converted to pointer directly on appmanager side (no reason to convert twice..).
App COntrollwe will receive them and correctly process them as canvas control events.
- When alt button is released, event will be set to pointed-at application. 
Pointed-at application will become the associated one for the corresponding user id.
Application received release vent and AppCOntroller saves user id for future event
handling.

**Other events**
Other events are sent to all apps. Apps then use them ie.e to control camera, if
the event user id corresponds to the associated user id. This makes it possible
to have a user control one app but be tracked by multiple apps. Or control one
app without losing tracking in another.

#### Work plan ####
**day 5**
- canvas-based event routing

**day 6** 
- improvements to canvas z layering. 
- always to bottom and always to top layers

#### Wishlist ####
appmanager might also include an olauncher daemon, so everything runs
within a single process. In this case, appmanager would connect to oinputserver
on other machine to receive input events.

#### Wishlist 2: Control App Launching through appmanager ####
Launching multiple apps from console is annoying becase you need one open terminal
for each app you want to launch. Applications could be launched by communicating
directly with appmanager. From appmanager terminal, or through mcsend (**note**:
from mcsend appmanager needs to be able to see that mc connection is not from an
application, if this could cause things to break...)
```
> mcsend :o [executable or .py file...]
```
Note, mcsend should be able to receive some output back with application id so
it can use the id to control app or kill it. Alternatively, user can give app a
name that is used for future interaction.


--------------------------------------------------------------------------------
### WandPointerSwitcher ###
`WandPointerSwitcher` is a service

Pointer data is needed for
- window management when the wand is not acquired by any application.
- 2D ui input within an application when pointer is over some desired ui container.

Client side: `WandPointerSwitcher`. config options:
- `alwaysPointer` - when set to true, always generate pointer events
- `switchButton` - when set, the button will enabme switching between pointer and wand mode.

WandPointerSwitcher can also have a list of containers: when wand points to one
of these containers, switching happens. 

This class needs to be implemented in `omegaTooklit` or `mvi` since it uses Container.

#### WandPointerSwitcher revision 15Aug ####
After revisions to pointer/app management wandpointerswitcher may be unnecessary
- button switching is not needed, only time switchin is needed is when wand is
over a user interface.. Do directly in UiModule. Two ways
- register UiModule or small internal class as service, which will do pretty much
the same as 'WandPointerSwitcher'. Switching automatically happens if pointer 
interaction is enabled and **container pointed at** is enabled. For now, it's
probably enough to just iterate over containers contained by the root. 


--------------------------------------------------------------------------------
### Tracked stereo auto-disable ###
Given tracked glasses position disable/enable stereo and tracking.
If glassed are pointing up (i,e rotated on one's head) disable stereo
If glasses are lower that 1.5 meters (held or on a desk) disable stereo and tracking

#### Implementation ####
Implement in `omegaToolkit`
`CameraStereoSwitcher` engine module. Options:
- `Camera target`
- `orientationThreshold(Vector3 v, float thresh)`
- `positionThreshold(Vector3 v)` 

--------------------------------------------------------------------------------
### olauncher as a file viewer ###
Syntax: `olaunch [url] -s [viewer script]`
**note** url can be prefixed with option `-u` if we can't make drag/drop working with 
optional string.

- if no url specified, launch program as usual
- if url is a local file (use findfile to locate), add file to asset cache and add
`-x setFile("file name")` to the orun command line.
- if url is not a local file (could be a web address) do not copy file and just
pass address to orun command line like indicated above.

- if an entire folder is passed to orun (to simplify just check if no extension 
is present), run like now, but automatically launch a script file with the same
name as the folder. i.e. `olauncher -s myapp` is the same as `olauncher -s myapp/myapp.py`


--------------------------------------------------------------------------------
### PointCloud: LOD issues ###
pointCloud vis seems to break for larger point clouds
- use example dataset and identify break parameters (pc size, batch size, ...)


## Wishlist ##
### Reduce orun memory use ###
make it possible to start app without loading unwanted modules, in particular
cyclops. 
**possible solutions**
1. delay loading cyclops and only calling `cyclopsPythonApiInit` if cyclops 
functionality is desired (Windows only?)
2. turning cyclops into a normal python module and forcing users to explicitly load it.


Solution 2. seems better. To avoid naming conflicts on linux, library should be
named `cyclops_loader.pyd/.so`
Cyclops loader is a small wrapper that links the real cyclops library and in the
module initialization code calls `cyclopsPythonApiInit`.
To keep backwards compatibility with apps expecting cyclops to be auto-loaded,
just add `import cyclops_loader` to system config `initCommand` or (better) 
to `default_init.py`


