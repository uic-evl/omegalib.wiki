> [[module cyclops | Python-Reference#module-cyclops]]

Represents a shader uniform value.

### Methods
Method(s)| Description
|---|---|
`**static** Uniform create(string name, UniformType type, int elements)`| Creates a new uniform
`UniformType getType()`| Returns the uniform type.
`setInt(int value)`, `int getInt()`| 
`setFloat(float value)`, `float getFloat()`| 
`setVector2f(Vector2 value)`, `Vector2 getVector2f()`| 
`setVector3f(Vector3 value)`, `Vector3 getVector3f()`| 
`setColor(Color value)`, `Color getColor()`| 

### Uniform Types
Currently supported uniform types are listed in the `UniformType` enumeration:
- `Float`
- `Int`
- `Vector2f`
- `Vector3f`
- `Color`
> **NOTE:** The color uniform type maps to a `vec4` type in the GL shading language. The use of `Color` here is due to lack of a Vector4 type in the used python math library (euclid).

