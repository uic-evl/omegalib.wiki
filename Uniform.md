> `[[module cyclops | Python-Reference#module-cyclops]]`

Represents a shader uniform value.

### Methods
Method(s)| Description
|---|---|
`**static** Uniform create(string name, UniformType type, int elements)`| Creates a new uniform
`getType()`| Returns the uniform type.
`setInt(value)`, `getInt()`| 
`setFloat(value)`, `getFloat()`| 
`setVector2f(value)`, `getVector2f()`| 
`setVector3f(value)`, `getVector3f()`| 
`setColor(value)`, `getColor()`| 

### Uniform Types
Currently supported uniform types are listed in the `UniformType` enumeration:
- `Float`
- `Int`
- `Vector2f`
- `Vector3f`
- `Color`
> **NOTE:** The color uniform type maps to a `vec4` type in the GL shading language. The use of `Color` here is due to lack of a Vector4 type in the used python math library (euclid).

