> **Last revision:** ver. 4.2 - 11 September 2013


| Method(s) | Description
|---|---|
`[[ModelGeometry]] create(string name)` |
`int addVertex([[Vector]]3 position)` | Adds a vertex and return its index.
`setVertex(int index, [[Vector]]3 position)` | Replaces an existing vertex.
`[[Vector]]3 getVertex(int index)` | Retrieves an existing vertex.
`int addColor([[Color]] color)` | Adds a vertex color and return its index. The color will be applied to the vertex with the same index as this color.
`setColor(int index, [[Color]] color)` | Replaces an existing color.
`[[Color]] getColor(int index)` | Retrieves an existing color.
`addPrimitive(PrimitiveType type, int startIndex, int endIndex)` | Adds a primitive set. Type can be `PrimitiveType.Point`, `PrimitiveType.Triangles`, `PrimitiveType.TriangleStrip`.
`clear()` | Removes all vertices and colors from this model.
`string getName()` |