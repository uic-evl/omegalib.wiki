## module `omega`
`[[module omega]]` contains all the core functionality of omegalib like scene graph management and event handling. It also offers a few utility functions to manage verious aspects of an omegalib application.

| **Core**			| **Scene**		| **Other** 
|---|---|---|
|[[Callbacks]]			|[[Scene Management]]	|[[Sound Management]]	
|[[Application Control]]	|[[Camera Management]]	|[[Diagnostics and Configuration]]
|[[Data Access]]		|[[SceneNode]]		|[[DrawInterface]]
|[[Event]]			|[[Camera]]		|[[Font]]
|[[Color]]			|[[Actor]]		|[[PixelData]]
|[[MissionControlClient]]	|[[CameraController]]	|


## module `omegaToolkit`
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


## module `cyclops`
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
