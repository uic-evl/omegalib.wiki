> **Last revision:** ver. 4.2-alpha5 - 26 August 2013

omegalib exposes most of its API to Python, so the vast majority of omegalib applications are developed as python scripts. Using python instead of C++ to develop your omegalib application offers several advantages:
- You can port your application to different systems without recompiling. For instance you can develop a script on your laptop, then copy it to CAVE2 and just launch it. Configuration files will do the rest.
- You can modify your application at runtime using the interactive python console
- If you need integration with C++ or need access to advanced omegalib functionality, you can write C++ code as an **omegalib module** and import it into your python script.
 
omegalib uses its own python interpreter to run python scripts. The interpreter executable is called `orun`, and is built with omegalib when you enable python support.

## Running python omegalib programs: orun
To run python omegalib programs, you need the `orun` application. orun is part of the standard omegalib distribution.
You have two ways to start a script using orun

Though the command line using a command in the form:
```python
	orun -s <filepath.py>
```

After starting orun, typing:
```python
	:r <applicationName> 
```

### Stopping orun
To stop an orun program, press esc, type `oexit()` or `:q` or press control-C (on linux) at the orun console, or run `orun -K` on another terminal.

### orun quick commands
If the interactive console as been enabled in the loaded configuration file (using `pythonShellEnabled = true;`) it will be possible to type in commands while the script runs. orun offers a full python interpreter, and preloads all the default omegalib modules (euclid, omega, omegaToolkit, cyclops).

In addition to python, the orun console supports **quick commands** that perform some utility functions at runtime. All quick commands start with a colon symbol, like `:q` or `:r`. The default commands supported by orun are:
- `:? [prefix] [topic]`: prints help reference for objects and classes. Use this to quickly look up the methods offered by a specific class or object. The command also accepts a `prefix` argument, to limit results that start with a specified string. The command `:? .` returns the name of all global variables currently used by the script. A few examples of the command are `:? .`, `:? SceneNode`, `:? Entity get`.
- `:r [script]` Runs a script (shortcut to `orun(script)`)
- `:r! [script]` Runs a script, after unloading the current one (shortcut to `ocleanrun(script)`)
- `:lo` Lists all live, reference counted objects
- `:ln` Prints the scene node tree

For a full reference about quick commands check the [[QuickCommands]] page

## omegalib Python Reference
### module `omega`
`[[module omega]]` contains all the core functionality of omegalib like scene graph management and event handling. It also offers a few utility functions to manage verious aspects of an omegalib application. omega is always imported by default in omegalib applications, so you do not need to write any `import` statement to access its classes and functions.

| **Core**			| **Scene**		| **Other** 				|
|---|---|---|
|[[Callbacks]]			|[[Scene Management]]	|[[Sound Management]]
|[[Application Control]]	|[[Camera Management]]	|[[Diagnostics and Configuration]]
|[[Data Access]]		|[[SceneNode]]		|[[DrawInterface]]
|[[Event]]			|[[Camera]]		|[[Font]]
|[[Color]]			|[[Actor]]		|[[PixelData]]
|[[MissionControlClient]]	|[[CameraController]]	|[[DisplayConfig]]
|				|			|[[DisplayTileConfig]]
| **Math** 			|			|
|[[Vector]](2D,3D)		|[[Quaternion]]		|[[Matrix]]
|[[Point]](2D,3D)		|[[Plane]]		|[[Line, Ray, LineSegment]](2D/3D)
|[[Circle]]			|[[Sphere]]		|[[Misc Math Functions]]

--------------------------------------------------------------------------------
### module `omegaToolkit`
omegaToolkit is a utility module for omegalib. It exposes some non-core functionalities such as
- a 2D / 3D graphical user interface
- a set of object manipulator techniques based on mouse / touch, 3d wands and kinect tracking

| **General**			| **GUI**			| **Menu System** 	|
|---|---|---|
| [[omegaToolkit Functions]]	|[[Container3dSettings]]	|[[MenuManager]]	|
| [[ToolkitUtils]]		|[[UiModule]]			|[[Menu]]		|
| [[PortholeService]]		|[[WidgetFactory]]		|[[MenuItem]]		|
|				|[[Widget]]			|			|
|				|[[Container]]			|			|
|				|[[Button]]			|			|
|				|[[Label]]			|			|
|				|[[Image]]			|			|
|				|[[Slider]]			|			|


--------------------------------------------------------------------------------
### module `cyclops`
Cyclops is a utility library that sits on top of omegalib and OpenSceneGraph, and it is designed to simplify developement of applications that need to draw complex and visually pleasant scenes, without having to deal with the low-level details of osg. SOme of cyclops features are:
- Support for loading scenes defined in a simple xml format
- Easy creation of primitive shapes, like planes, spheres, cubes and so on
- Out-of-the-box support for soft shadows
- An expandable shaders and effects library

| **Entities** 		| **Materials and Shading** 	| **Core** 			|
|---|---|---|
|[[Entity]]		|[[ProgramAsset]]		|[[cyclops misc functions]] 	|
|[[SphereShape]]	|[[Uniform]]			|[[SceneManager]]	 	|
|[[PlaneShape]]		|[[Uniforms]]			|[[ModelLoader]]		|
|[[BoxShape]]		|[[Material]]			|[[ModelInfo]]			|
|[[CylinderShape]]	|				|[[Light]]			|
|[[LineSet]]		|				|[[ShadowSettings]]		|
|[[StaticObject]]	|				|[[SkyBox]]			|
|[[AnimatedObject]]	|				|				|
|[[Text3D]]		|				|				|		