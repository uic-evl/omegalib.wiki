> [[module cyclops | Python-Reference#module-cyclops]]
> wraps [cyclops::Skybox](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classcyclops_1_1_skybox.html)

Defines a sky box for the scene, using a cube map texture.

### Methods
Method(s)| Description
|---|---|
`loadCubeMap(string path, string extension)`| loads a cube map using a set of six textures contained in the specified path.

### Examples

#### Basic example
```python
	# Load a cube map and attach it to the scene
	# the textures in common/cubemaps/grid4 must be named
	# posx.png, posy.png, negx.png, negy.png, posz.png, negz.png
	skybox = Skybox()
	skybox.loadCubeMap("common/cubemaps/grid4", "png")
	getSceneManager().setSkyBox(skybox)
```