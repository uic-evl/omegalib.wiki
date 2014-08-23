This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress ##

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

**LOD branch?**
- point cloud: create LOD branch, bring back master to non-lod ver?
- ENDURANCE app: add LOD flag to choose point cloud mode?


## Wishlist ##


