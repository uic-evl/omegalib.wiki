> `[[module cyclops]]`
> wraps [cyclops::ModelInfo](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classcyclops_1_1_model_info.html)

Contains the name of a model to load and load options.

### Properties
Properties| Description
|---|---|
`name`| The unique name for this model
`description`| A description for this model. Can be used in user interfaces
`generateNormals`| when set to `True`, cyclops will generate normals for the loaded model
`generateTangents`| when set to `True`, cyclops will generate tangents for the loaded model. Tangents are used for tangent space computations in bump shaders and effects
`numFiles`| If set to a value other than 1, cyclops will attempt to load multiple models the string `%1` in the model path will be substituded by a model index
`path`| The relative path to the model. File lookup follows the rules defined in [the filesystem page](https://code.google.com/p/omegalib/wiki/Filesystem)
`size`| The size of the loaded model in meters. If left to 0, the original model size will be preserved
`optimize`| When set to `True` cyclops will perform some optimizations on the loaded model to increase rendering performance. This is a recommended setting.
`usePowerOfTwoTextures`| When set to `True` non-power-of-two textures will e converted to power of two. Can be usually left set to false.
