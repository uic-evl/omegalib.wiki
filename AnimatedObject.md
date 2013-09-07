> **Last revision:** ver. 4.2 - 7 September 2013

> `[[module cyclops | Python-Reference#module-cyclops]]`
> extends `[[Entity]]`
> wraps [cyclops::AnimatedObject](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classcyclops_1_1_animated_object.html)

Represents an instance of a loaded, animated 3D model. If the model contains animations, they can be played back through this class. Models using the Autodesk .fbx format are supported by default. `AnimatedObject` also supports loading a set of separate model files that can be played back in a flipbook-style animation.

### Methods
Method(s)| Description
|---|---|
static `create(modelName)` | Creates an object using a loaded model with the specified name
`hasAnimations()`| Returns true if the object contains animations
`getNumAnimations()`| 
`playAnimation(animId)`| 
`loopAnimation(animId)`| 
`pauseAnimation(animId)`| 
`stopAllAnimations()`| 
`getCurAnimation()`| 
`getAnimationLength(animId)`| 
`getAnimationStart(animId)` `setAnimationStart(int animId)`| 
`getCurrentModelIndex(int modelIndex)`, `setCurrentModelIndex(int modelIndex)`| Sets or gets the index of the currently visualized model (valid only for multi-model animated entities).
`getNumModels()`| Gets the number of models stored in this entity. Use with `setCurrentModelIndex`.
