This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress

--------------------------------------------------------------------------------
### MIV: Workspace and Canvas Allocation
- **need** `Rect Rect::subtract(Rect r)` to compute convext rect subtraction.
- **need** `eq::SystemWindow.bringToFront()` with OS-dependent implementations
- WorkspaceManager immediately executed workspace activation requests. Workspace
activation requests are always successful. If connected to an app controller,
workspace manager inform controller of allocation.
- Current workspace allocator will also take care of initializing porthole for 
input capture & doing input redicrection from web interface input events.
- rename `WorkspaceAllocator`

####General workflow




## Wishlist


## Closed




