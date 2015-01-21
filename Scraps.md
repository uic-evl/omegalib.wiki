This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress ##

--------------------------------------------------------------------------------
### C++11 Transition ###
- [ ] Create a C++11 branch in omegalib&omicron

#### omicron ####
- [ ] update Asio
- [ ] update Eigen

#### Omegalib ####
- [ ] add new '-std=c++11' flag to linux, OSX CMakelists
**NOTE** it might be easier to disable c++11 on 3rd party libraries.. it can
probably be done when adding external projects


--------------------------------------------------------------------------------
### OSG static build ###

#### bullet ####
ok, already static

#### osg ####
#### osgWorks ####
#### osgBullet ####
#### omegaOsg ####



--------------------------------------------------------------------------------
### VTK distribution ###
Automate following steps
- copy vtkbuild/Wrapping/Python/Vtk to modules/vtk
- copy vtkbuild/bin/Release/*.pyd to bin
- copy vtkbuild/bin/Release/*.dll to bin

Side note: sceneTools export to sceneTool, should export to modules/sceneTools

--------------------------------------------------------------------------------
### Cluster screenshot taker ###
- C++ module
- Can be enabled / disabled
- When enabled, one button starts area selection, same button takes screenshot
while another button cancels. Buttons are configurable.
- max screenshot size configurable
- when screenshot take is scheduled, each node captures brushed framebuffer area
on next frame (to have time to disable stereo)



--------------------------------------------------------------------------------
### custom 2D pointer ###

--------------------------------------------------------------------------------
### mvi app launcher auto-size ###
when opening app launcher, if user just clicks button on empty screen area without
dragging, open app launcher maximized (i.e. take all available area given clicked
point)

--------------------------------------------------------------------------------
### secondary camera active viewport ###
Let secondary cameras have an active viewport so they can become disabled on
tiles/nodes that do not need them. Use case is secondary cameras rendering to an
image widget - if the widget is off tile boundaries, camera does not need to render
on that node.

--------------------------------------------------------------------------------
### orun within initScript breaks cluster launcher ###
used by applauncher to set a configurable init script wich then launches the
mvi config script using orun. Need a way to start orun without changing dir or
an alternative way of running the mvi config scripts.

--------------------------------------------------------------------------------
### Canvas size sugar ###
getting canvas rect from context / system is horrible:
`context.tile->displayConfig.getCanvasRect().size()`
add some syntactic sugar for this (make issue)

## Wishlist ##

--------------------------------------------------------------------------------
### struct - a scene editor for cyclops ###
Load / save xml-based scenes
Initially most interface is console based.
Basic functionality:
- Load/save xml scene
- Add basic shapes to scene
- Load & add models to scene
- set effect (no material just effect string for now)
- select objects and edit from console
- select objects and edit through screen widgets (just translate/rotate for now)
- create lights

--------------------------------------------------------------------------------
### PointCloud: LOD issues ###
pointCloud vis seems to break for larger point clouds
- use example dataset and identify break parameters (pc size, batch size, ...)

--------------------------------------------------------------------------------
### Per-node data sharing ###
Right now, modules with data sharing enabled share the same data with all slaves.
In some scenarios (i.e. pixel data streaming) it is desirable to send a different
subset of the data to each slave (i.e. to account for window position and send only
tiles of the pixel data to target nodes, to reuce overhead).

#### Possible API ####
#### Implementation ####
Can we use Equalizer `co::Object` functions?

--------------------------------------------------------------------------------
### Porthole-based screen sharing ###
Add some module that add one-click button to turn on a porthole server configured
to stream the same camera that is rendered in the app. This needs change to porthole
to allow for frame data coming **directly** from main camera (instead of secondary
camera following main). 
#### TODO ####
- add porthole option for streaming frame from main camera
- output canvas may have some option to preserve aspect ratio of received frame
- add a `screenshare` module in porthole (auto-loaded like browser in webView)
put it inside screenshare dir so we keep it nice and separate with its own readme
    - `screenshare` has one function to set up screensharing server plus a couple
    of utility methods to add an overlay UI to turn on sharing or to add an option
    to the system menu

    