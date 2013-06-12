## `class SphereShape` (extends `SphereShape`)
Wraps [cyclops::SphereShape](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classcyclops_1_1_sphere_shape.html). 
Represents a sphere shape, with a specific radius.

> `[[module cyclops]]`
> extends `[[Entity]]`

### Methods
Method(s)| Description
|---|---|
`create(radius, subdivisions)` **static**| Returns true if an effect is set for the entity

### Examples

#### Creation
```python
	# Create a sphere with a radius on 1 meter, with a 4 subdivision level.
	s = SphereShape.create(1, 4)
	# Make the sphere half-transparent and move it
	s.getMaterial().setAlpha(0.5)
	s.setPosition(Vector3(0, 1.5, 0))
```

