This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress ##

--------------------------------------------------------------------------------
### orun within initScript breaks cluster launcher ###
used by applauncher to set a configurable init script wich then launches the
mvi config script using orun. Need a way to start orun without changing dir or
an alternative way of running the mvi config scripts.

--------------------------------------------------------------------------------
### Mappev ivew navigation ###
Now view mapping (ie cylindrical) works but since transform is applied only 
before drawing, camera navigation becomes inconsistent, i.e. for wand since

--------------------------------------------------------------------------------
### Canvas size sugar ###
getting canvas rect from context / system is horrible:
`context.tile->displayConfig.getCanvasRect().size()`
add some syntactic sugar for this (make issue)

--------------------------------------------------------------------------------
### Omegalib package manager (OPM) ###
CMake script to handle omegalib installation / building. This is mostly a developer
tool. Omegalib end users should have a tool to install binary only omegalib application
distributions. Following commands are supported:
- `opm get`
- `opm build`
#### opm get ####
Syntax: `opm get <name> [version] [modules]`
- `name` is name of local dir where omegalib will be downloaded/built. Makes it 
possible to have multiple installs of same version with different modules configured.
- `version` is the optional version to get. omit to get master.
- `modules` lists modules to install/uninstall as a semicolon separated string of
module names preceded by + or - (example: `+ISS;+porthole;-webView`)

`opm get` downloads / updates the specified local copy of omegalib but does not start 
a build.

#### opm build ####
Syntax: `opm build <name> [debug]`
BUilds the specified installed omegalib version. Optionally builds in debug mode.


## Wishlist ##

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
