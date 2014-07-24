This page is mostly for internal use and contains misc notes for omegalib 
features and modifications. Information here may refer to changes in the 
omegalib core library or any of the modules.

## Works In Progress

--------------------------------------------------------------------------------
### MVI: Workspace Transition Scripting
Workspace activation command, AppControlOverlay shortcut scripting so users can
control workspace assignment through keys (for now using arrow keys)

#### Items
- `property Workspace.onActivated = <string cmd>`: Command that will be executed
when this workspace becomes active.

- `AppControlOverlay.setShortcut(EventFlags button, string target, [string command])`:
Adds a button shortcut to the app control overlay. Only buttons supported currenly
are the arrow buttons (`Left`, `Right`, `Up`, `Down`). `target` can be a workspace
name **or** if no workspace with that name is found, an image file to be used as
the icon for that shortcut. When button is pressed, if a workspace has been 
specified, that workspace will be requested for activation. If an optional string
command has been specified, that command will be executed after workspace activation. 
The command can be used to change the overlay state after workspace activation, i.e.
to modify shortcuts depending on current workspace state.

--------------------------------------------------------------------------------
### MIV: Workspace and Canvas Allocation
- **need** `Rect Rect::subtract(Rect r)` to compute convext rect subtraction.
- WorkspaceManager immediately executed workspace activation requests. Workspace
activation requests are always successful. If connected to an app controller,
workspace manager inform controller of allocation

1. step 1
1. step 2
1. step 3
1. step 4


## Wishlist


## Closed




