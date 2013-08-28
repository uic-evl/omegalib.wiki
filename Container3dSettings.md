> ``[[module omegaToolkit | Python-Reference#module-omegaToolkit]]``
> wraps [omegaTookit::ui::Container3dSettings](http://omegalib.googlecode.com/svn/refdocs/trunk/html/structomega_toolkit_1_1ui_1_1_container3d_settings.html)

Stored settings used by ui container when rendering in 3d mode.

### Properties
Property| Description
|---|---|
`enable3d`| When set to `True` renders this container in 3d mode
`position`| The container 3d position as a `Vector3` value
`normal`| The container 3d normal as a `Vector3` value
`up`| The container 3d up vector as a `Vector3` value
`scale`| The container scale. Scale is the conversion between pixels and world units
`alpha`| The container transparency (between 0.0 and 1.0)
`node`| The scene node this container is attached to. When a container is attached to a scene node and rendered in 3d, its position and orientation will be relative to the attached node. This is useful to create camera-attached 3d widgets.
