This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress ##

--------------------------------------------------------------------------------
### MVI: hybrid input management ###
Pointer data is needed for
- window management when the wand is not acquired by any application.
- 2D ui input within an application when pointer is over some desired ui container.

Pointer from mocap events: three ways of outputting pointer data:

#### Put in Mocap event extra data ####
**CON**: user code will not have direct access to wand buttons. No real 
advantages over want extra data embedding.

#### Put in Wand event extra data ####
**CON** some client-side processing needed if we want to use pointer data as 
normal pointer events.

Client side: `WandRayService`


#### Put in new Pointer event ####
Need to generate this from Wand events, so service may be either extension of
`WandService` or it has to execute after it.

**PRO**: all code using pointer events will be compatible right away
**CON**: more data to transmit. If application only wants to use wand version
of event, it needs to explicitly filter out pointer events with same source id.
There may be issues with backwards compatibility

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

See [[issues/101]]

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


