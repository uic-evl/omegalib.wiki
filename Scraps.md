This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress ##

--------------------------------------------------------------------------------
### MVI: app manager ###
App has 1 associated device. Associated device **does not** control canvas. all others do.
Applications receive events from both associated and non-associated devices. Associated
devices get processed normally. Non-associated devices get filtered from everything 
**except** the service/module that handles canvas placement (the **application controller**)
The application controller needs to know which device is associated to perform event
filtering. given an event, application controller can work as follows:
- see if event has a custom `Exclusive` flag set. If it does, let it live. If it
does not, process for canvas purposes then mark as processed. I could work out 
something similar without using new flags by using the processed event state 
(input server inside app manager would need to send events marked as processed
instead of discarding them..) I could also add the Exclusive flag to omicron and
make it a somewhat core feature.


Implement as new integrated input server that also takes care of device association
and window management.
- To work, need to modify InputServer to support event routing: specific event
sources only get sent to specific clients.
- Need `RayPointMapper` in WandService: `RayPointMapper` derived classes that generate pointer coords 
(normalized) based on a ray.


#### Routable input event server ####
Event routing is based on user id field of events
```
    Dictionary<uint, Ref<MissionControlConnection> > myUserAppTable;
```

**Associating service ids**
For services like porthole its easy and can be done automatically based on connection id.
For head/wand mocap data it can be configuration based.

#### Workflow for event ####
- receive Wand/pointer event. Wand event has been processed through `RayPointMapper`
and contains normalized 2D pos data.
- If event source is associated, mark event as such and send to specified client. **done**
also, if de-association button is pressed, device association is deleted. 
**note** association is based on service id, so all events with same service id are 
routed to same app.
- If event is a pointer or wand, find target application as follows:
    - For wand events **convert** to pointer event by denormalizing coords.
    - See what app lies under pointer 2d coords.
    - send event to specified app.
- If event is something else (i.e. keyboard) 

#### Can everything be implemented is mcserver? ####
Instead of creating a new separate app. `mcserver` would contain all the canvas
management functionality. note that mcserver does not need to be aware of workspaces.
workspaces are handled at application level. Therefore, workspace functionality 
could still be implemented inside mvi module.. Issue with this: when apps connect
we need to tell them to start up app  controller. without app controller, apps are not
able to:
- filter unacquired events.
- manage canvas sizing/moving through input events.
- manage workspaces (this could be considered an extension)

**option: handle canvas sizing/moving on server?** - disadvantage of this is that
application canvas can't be controlled anymore if app is not connected to a server..
not desirable. so **NO**

Conclusion: **nah don't do this.** mcserver doesn't even read in a config file
and would need to be changed completely to work as an app manager. Just use it as
a base but create a separate application inside the mvi module. In the future,
everything may be joined into omegaToolkit.

#### client start syntax ####
Need to pass:
- address of server
- layout script (includes stating up AppController)
- a config file that possibly has different service section to exclude services
that should not be included when app connects to server
- if app is to run in standalone mode, only thing to pass is the layout script.

Ideally, want to only pass a thing to an app command line. I.e.
- `myapp runwithappmanager.cfg --mc @hostname`
Configuration file is used to disable undesired services and to specify layout 
template script (which also creates AppController). 


#### Work plan ####
**day 2**
- vrpnservice service user id
- porthole service id grouping

**day 3**
- Implement RayPointMapper and CylindricalRayPointMapper in omicron. 
- Update CAVE2 omicron input server and test, printing out written values in event. 
- fix stereo

**day 4** 
- input device acquire/unacquire function
- controllable canvas positioning/size
- canvas-based event routing

**day 5**
- improvements to canvas z layering. 
- always to bottom and always to top layers

**day 6** 
basic app launcher

#### Wishlist ####
appmanager might also include an olauncher daemon, so everything runs
within a single process. In this case, appmanager would connect to oinputserver
on other machine to receive input events.


--------------------------------------------------------------------------------
### WandPointerSwitcher ###
Pointer data is needed for
- window management when the wand is not acquired by any application.
- 2D ui input within an application when pointer is over some desired ui container.

Client side: `WandPointerSwitcher`. Mode:
- `Wand` - forward wand events
- `Pointer` - forward pointer events (use canvas info to adjust coords)
- `Auto` - Wand/pointer switch when pointer is on children of a specified container/
This class needs to be implemented in `omegaTooklit` or `mvi` since it uses Container.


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



## Closed ##
### MVI: Workspace and Canvas Allocation ###
- :white_check_mark: **need** `Rect Rect::subtract(Rect r)` to compute convex rect subtraction.
- :white_check_mark: **need** `eq::SystemWindow.bringToFront()` with OS-dependent implementations
- WorkspaceManager immediately executed workspace activation requests. Workspace
activation requests are always successful. If connected to an app controller,
workspace manager inform controller of allocation.
- Current workspace allocator will also take care of initializing porthole for 
input capture & doing input redirection from web interface input events.
- :white_check_mark: rename `WorkspaceAllocator` to `AppManager` 
- :white_check_mark: rename `WorkspaceManager` to `WorkspaceLibrary`
- :white_check_mark: remove activation methods from `Workspace`
- :white_check_mark: rename `AppControlOverlay` to `AppController`


#### General workflow ####
1. :white_check_mark: `AppController`: Application is **a.** moved/resized or **b.** set to 
predefined workspace. In both cases, I obtain a new canvas rect `r`. In **b.** 
queue workspace `onActivated` command for execution. 
2. :white_check_mark: At beginning of movement in **a** or upon workspace activation in **b** also 
bring application canvas to front, calling: `DisplayConfidg.bringToFront()`. Method sets 
internal flag `bringToFront` request which windows use next frame, and gets reset
upon window update.
3. :white_check_mark: call `AppController.setAppCanvas(Rect r)`. Call sets local canvas rect and, if 
connected to an app manager through mission control, send command. 
`AppManager.onAppCanvasChange(cli-name, x, y, w, h)`. 

**on server**
inside `AppManager.onAppCanvasChange(cli-name, x, y, w, h)`:

1. set cli-name to max z level, update stored workspace rect.
2. call `AppManager.computeApplicationCanvases()` which will generate canvas rect
for all applications using the non-overlapping algorithm. Apps whose canvas has been
modified get marked.
3. :white_check_mark: call `AppManager.updateAppCanvases()`, which iterates apps and for each app 
whose canvas has been modified sends a command: `getDisplayConfig().setCanvasRect()` 
(we probably don't need to call an intermediate method on AppManager, so don't do
it for now)

#### AppManager design ####
:white_check_mark:
```
class AppManager
{
    struct AppInstance
    {
        String id;
        Rect targetCanvas;
        Rect currentCanvas;
        int z;
    }
    Dictionary<String (cli name),  Ref<AppInstance> myAppInstanceDictionary;
    unsigned int myCurrentTopZ;
}
```


