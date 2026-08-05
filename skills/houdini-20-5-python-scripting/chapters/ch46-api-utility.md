# Utility

# hou.BoundingBox

_Kind: unknown_



[hou](index.html)

# hou.BoundingBox class

An axis-aligned 3D rectangular region.

For example, a bounding box might describe a piece of geometry’s minimum and
maximum values on each of the coordinate axes. See
[hou.Geometry.boundingBox](Geometry.html#boundingBox) for an example of a function that returns
a bounding box.

## Methods 

`__init__(xmin=0.0, ymin=0.0, zmin=0.0, xmax=0.0, ymax=0.0, zmax=0.0)`

Construct a new bounding box with the specified minimum and maximum
bounds. Use [hou.BoundingBox.setTo](BoundingBox.html#setTo) to change the position of an
existing bounding box.

Construct a new bounding box with the specified minimum and maximum
bounds.

`setTo(bounds_sequence)`

Given a sequence of (xmin, ymin, zmin, xmax, ymax, zmax) values, set the
position of the bounding box.

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the tuple does not contain six elements.

Given a sequence of (xmin, ymin, zmin, xmax, ymax, zmax) values, set the
position of the bounding box.

`minvec()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return a vector describing the corner of the box with the smallest `x`,
`y`, and `z` values.

Return a vector describing the corner of the box with the smallest x,
y, and z values.

`maxvec()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return a vector describing the corner of the box with the largest `x`,
`y`, and `z` values.

Return a vector describing the corner of the box with the largest x,
y, and z values.

`sizevec()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return a vector describing the size of the box in each of the `x`, `y`,
and `z` axes.

This method can be implemented as follows:

```
def sizevec(self):
    return self.maxvec() - self.minvec()
```

Return a vector describing the size of the box in each of the x, y,
and z axes.

`center()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the position of the center of the bounding box.

This method can be implemented as follows:

```
def sizevec(self):
    return (self.minvec() + self.maxvec()) * 0.5
```

Return the position of the center of the bounding box.

`enlargeToContain(point_or_bbox)`

Enlarge the bounding box to contain the given element. The element
may be a sequence of 3 floats (such as a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")) describing a
position or another bounding box. If this box does not need to grow
because it already completely contains the element, it won’t be modified.

Enlarge the bounding box to contain the given element.

`contains(point)`

Given a sequence of 3 floats (such as a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")) describing a
position, return whether the position is inside the box.

Given a sequence of 3 floats (such as a hou.Vector3) describing a
position, return whether the position is inside the box.

`isAlmostEqual(bbox, tolerance=0.00001)` → `bool`

Returns whether this bounding box is equal to another, subject
to numerical tolerances.

Returns whether this bounding box is equal to another, subject
to numerical tolerances.

`isValid()` → `bool`

Returns whether this bounding box is valid.

Returns whether this bounding box is valid.

`__mul__(matrix4)` → `BoundingBox`

Take this bounding box, transform it by the given matrix, compute the
axis-aligned bounding box around this transformed box, and return it.

Take this bounding box, transform it by the given matrix, compute the
axis-aligned bounding box around this transformed box, and return it.

---

# hou.BoundingRect

_Kind: unknown_



[hou](index.html)

# hou.BoundingRect class

An axis-aligned 2D rectangular region.

A bounding rectangle can describe the size and location of a node in a
network, or the visible area or a network editor pane.

## Methods 

`__init__(x1, y1, x2, y2)`

Construct a new bounding rectangle with the specified bounds expressed
as floating point numbers.

Construct a new bounding rectangle with the specified bounds expressed
as floating point numbers.

`__init__(p1, p2)`

Construct a new bounding rectangle with the specified bounds expressed
as two [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")s.

Construct a new bounding rectangle with the specified bounds expressed
as two hou.Vector2s.

`setTo(bounds_sequence)`

Given a sequence of (xmin, ymin, xmax, ymax) values, set the
position of the bounding rectangle.

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the tuple does not contain four elements.

Given a sequence of (xmin, ymin, xmax, ymax) values, set the
position of the bounding rectangle.

`isValid()` → `bool`

Returns whether this bounding rectangle is valid, indicating it has been
initialized in any way.

```
>>> hou.BoundingRect().isValid()
False
>>> hou.BoundingRect(0, 0, 0, 0).isValid()
True
>>> hou.BoundingRect(0, 0, 0, 0).isValid()
True
```

Returns whether this bounding rectangle is valid, indicating it has been
initialized in any way.

`isAlmostEqual(rect, tolerance=0.00001)` → `bool`

Returns whether this bounding rectangle is equal to another, subject
to numerical tolerances.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> subrect = hou.BoundingRect(0.001, 0.001, 0.999, 1.001)
>>> unitrect.isAlmostEqual(subrect)
False
>>> unitrect.isAlmostEqual(subrect, 0.01)
True
```

Returns whether this bounding rectangle is equal to another, subject
to numerical tolerances.

`min()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a vector describing the corner of the rectangle with the smallest
`x` and `y` values.

Return a vector describing the corner of the rectangle with the smallest
x and y values.

`max()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a vector describing the corner of the rectangle with the largest
`x` and `y` values.

Return a vector describing the corner of the rectangle with the largest
x and y values.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a vector describing the size of the rectangle in each of the
`x` and `y` axes.

This method can be implemented as follows:

```
def size(self):
    return self.max() - self.min()
```

Return a vector describing the size of the rectangle in each of the
x and y axes.

`center()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of the center of the bounding rectangle.

This method can be implemented as follows:

```
def center(self):
    return (self.min() + self.max()) * 0.5
```

Return the position of the center of the bounding rectangle.

`contains(point)` → bool

Given a sequence of 2 floats (such as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")) describing a
position, return whether the position is inside the rectangle.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.contains((0.5, 0.5))
True
>>> unitrect.contains((1, 1))
True
>>> unitrect.contains((0, 0))
True
>>> unitrect.contains((1.01, 0.5))
False
```

Given a sequence of 2 floats (such as a hou.Vector2) describing a
position, return whether the position is inside the rectangle.

`contains(rect)` → bool

Given a hou.BoundingRect object, return whether that rectangle is inside
the one described by this object.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.contains(hou.BoundingRect(0.5, 0.5, 1.0, 1.0))
True
>>> unitrect.contains(hou.BoundingRect(0.5, 0.5, 1.5, 1.5))
False
```

Given a hou.BoundingRect object, return whether that rectangle is inside
the one described by this object.

`intersects(point0, point1)` → bool

Given a line defined by two end points (each of which is specified as a
sequence of two floats), return True if the line intersects this rectangle.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.intersects((0.5, 1.5), (0.5, -0.5))
True
>>> unitrect.intersects((0.5, 1.5), (-0.5, 1.5))
False
```

Given a line defined by two end points (each of which is specified as a
sequence of two floats), return True if the line intersects this rectangle.

`intersects(point0, point1, point2)` → bool

Given a triangle defined by three points (each of which is specified as a
sequence of two floats), return True if the triangle partially or fully
overlaps this rectangle.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.intersects((-1.0, -1.0), (4.0, -1.0), (-1.0, 4.0))
True
>>> unitrect.intersects((0.5, 2.0), (2.0, 0.5), (2.0, 2.0))
False
```

Given a triangle defined by three points (each of which is specified as a
sequence of two floats), return True if the triangle partially or fully
overlaps this rectangle.

`intersects(rect)` → bool

Given a hou.BoundingRect object, return whether that rectangle partially
or fully overlaps the one described by this object.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.intersects(hou.BoundingRect(0.5, 0.5, 1.0, 1.0))
True
>>> unitrect.intersects(hou.BoundingRect(0.5, 0.5, 1.5, 1.5))
True
>>> unitrect.intersects(hou.BoundingRect(1.5, 1.5, 2.5, 2.5))
False
```

Given a hou.BoundingRect object, return whether that rectangle partially
or fully overlaps the one described by this object.

`closestPoint(point)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Given a sequence of 2 floats (such as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")) describing a
position, return the position inside the rectangle that is closest to
the provided point.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.closestPoint((0.5, 0.5))
<hou.Vector2 [0.5, 0.5]>
>>> unitrect.closestPoint((100, 0.5))
<hou.Vector2 [1.0, 0.5]>
>>> unitrect.closestPoint((-10, -5))
<hou.Vector2 [0, 0]>
```

Given a sequence of 2 floats (such as a hou.Vector2) describing a
position, return the position inside the rectangle that is closest to
the provided point.

`getOffsetToAvoid(bounds, direction = None)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a vector describing the minimum distance this rectangle must be
translated to avoid any overlap with the `bounds` rectangle. If
`direction` is provided as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), it indicates the specific
direction the returned offset should be. If the rectangles do not overlap,
the result will be `hou.Vector2(0.0, 0.0)`.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> subrect = hou.BoundingRect(0.2, 0.4, 0.8, 0.6)
>>> unitrect.getOffsetToAvoid(subrect)
<hou.Vector2 [0, 0.6]>
>>> unitrect.getOffsetToAvoid(subrect, hou.Vector2(1.0, 0.0))
<hou.Vector2 [0.8, 0]>
>>> unitrect.getOffsetToAvoid(subrect, hou.Vector2(1.0, 1.0))
<hou.Vector2 [0.6, 0.6]>
```

Return a vector describing the minimum distance this rectangle must be
translated to avoid any overlap with the bounds rectangle.

`translate(offset)`

Moves this rectangle by the amount specified in the two float tuple or
[hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") passed as the offset parameter.

```
>>> rect = hou.BoundingRect(1, 1, 2, 2)
>>> rect.translate(hou.Vector2(1, -1))
>>> rect
<hou.BoundingRect [2, 0, 3, 1]>
```

Moves this rectangle by the amount specified in the two float tuple or
hou.Vector2 passed as the offset parameter.

`scale(scale)`

Scales this rectangle by the amount specified in the two float tuple or
[hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") passed as the scale parameter. Note that scaling the
rectangle by a negative value will result in an invlalid rectangle where
the lower left corner is above or to the right of the upper right corner.

```
>>> rect = hou.BoundingRect(1, 1, 2, 2)
>>> rect.scale(hou.Vector2(2, 3))
>>> rect
<hou.BoundingRect [2, 3, 4, 6]>
>>> rect.scale((-1, -1))
>>> rect
<hou.BoundingRect [-2, -3, -4, -6]>
>>> rect.isValid()
False
```

Scales this rectangle by the amount specified in the two float tuple or
hou.Vector2 passed as the scale parameter.

`expand(offset)`

Moves the edges of the rectangle away from its center by the distances
specified in the two float tuple or [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") passed as the
offset parameter. The offset is applied to both sides of the rectangle so
actually changes the width and height of the rectangle by twice the passed
in values.

Negative values can be passed into the offset to shrink the rectangle, but
shrinking the rectangle by more than its current size will result in an
invliad rectangle.

```
>>> rect = hou.BoundingRect(1, 1, 2, 2)
>>> rect.expand((1, 1))
>>> rect
<hou.BoundingRect [0, 0, 3, 3]>
>>> rect.expand((0, -2))
>>> rect
<hou.BoundingRect [0, 2, 3, 1]>
>>> rect.isValid()
False
```

Moves the edges of the rectangle away from its center by the distances
specified in the two float tuple or hou.Vector2 passed as the
offset parameter.

`enlargeToContain(point_or_rect)`

Enlarge the bounding rectangle to contain the given element. The element
may be a sequence of 2 floats (such as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")) describing a
position or another bounding rectangle. If this rectangle does not need
to grow because it already completely contains the element, it won’t be
modified.

```
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.enlargeToContain((2, 0.5))
>>> unitrect
<hou.BoundingRect [0, 0, 2, 1]>
>>> unitrect = hou.BoundingRect(0, 0, 1, 1)
>>> unitrect.enlargeToContain(hou.BoundingRect(0.5, 0.5, 2, 1.5))
>>> unitrect
<hou.BoundingRect [0, 0, 2, 1.5]>
```

Enlarge the bounding rectangle to contain the given element.

`intersect(rect)`

Given a hou.BoundingRect object, updates the rectangle in this object to
be the region where the two rectangles overlap.

```
>>> rect = hou.BoundingRect(0, 0, 1, 1)
>>> rect.intersect(hou.BoundingRect(0.5, 0.5, 1.5, 1.5))
>>> rect
<hou.BoundingRect [0.5, 0.5, 1, 1]>
```

Given a hou.BoundingRect object, updates the rectangle in this object to
be the region where the two rectangles overlap.

---

# hou.Color

_Kind: unknown_



[hou](index.html)

# hou.Color class

Represents a color value.

You can get and set the internal values using different color representations such as RGB and L\*a\*b\*.

Note that the constructor takes a single *tuple* of RGB values, not three arguments. So, for example, to create red you would say:

```
red = hou.Color((1.0, 0, 0))
```

You can set the color in one color space and get the color in a different color space to convert between spaces.

See [HSL and HSV](http://en.wikipedia.org/wiki/HSL_and_HSV), [Lab color space](http://en.wikipedia.org/wiki/Lab color space), [CIE 1931 color space](http://en.wikipedia.org/wiki/CIE 1931 color space), and [Color temperature](http://en.wikipedia.org/wiki/Color_temperature) for an introduction to the concepts the methods are based on.

## Methods 

`__init__(rgb_tuple=(0.0, 0.0, 0.0))` → `Color`

Creates a color object, optionally from RGB values.

To construct a color using a different representation, first create the object and then use a `set` method:

```
c = hou.Color()
c.setHSV(180, 0.5, 1.0)
```

Creates a color object, optionally from RGB values.

`rgb()` → `(float, float, float)`

Returns the color as a tuple of `(red, green, blue)` floating point values, where each value is in the range 0.0 to 1.0.

Returns the color as a tuple of (red, green, blue) floating point values, where each value is in the range 0.0 to 1.0.

`setRGB(tuple)`

Sets the color using a tuple of `(red, green, blue)` floating point values. See the [rgb()](Color.html#rgb) method.

Sets the color using a tuple of (red, green, blue) floating point values.

`hsv()` → `(float, float, float)`

Returns the color as a tuple of `(hue, saturation, value)`, where hue is 0 - 360, and saturation and value are 0.0 - 1.0.

Returns the color as a tuple of (hue, saturation, value), where hue is 0 - 360, and saturation and value are 0.0 - 1.0.

`setHSV(tuple)`

Sets the color as a tuple of `(hue, saturation, value)`. See the [hsv()](Color.html#hsv) method.

Sets the color as a tuple of (hue, saturation, value).

`hsl()` → `(float, float, float)`

Returns the color as a tuple of `(hue, saturation, lightness)`, where hue is 0 - 360, and saturation and lightness are 0.0 - 1.0.

Returns the color as a tuple of (hue, saturation, lightness), where hue is 0 - 360, and saturation and lightness are 0.0 - 1.0.

`setHSL(tuple)`

Sets the color as a tuple of `(hue, saturation, lightness)`. See the [hsl()](Color.html#hsl) method.

Sets the color as a tuple of (hue, saturation, lightness).

`lab()` → `(float, float, float)`

Returns the color as a tuple of `(L, a, b)` as defined in the L\*a\*b\* model, where `L` is 0 - 100, and `a` and `b` are unbound. (Note that `a` and `b` are restricted to -128 - 127 in TIFF files).

Returns the color as a tuple of (L, a, b) as defined in the L\*a\*b\* model, where L is 0 - 100, and a and b are unbound.

`setLAB(tuple)`

Sets the color as a tuple of `(L, a, b)` as defined in the L\*a\*b\* model. See the [lab()](Color.html#lab) method.

Sets the color as a tuple of (L, a, b) as defined in the L\*a\*b\* model.

`tmi()` → `(float, float, float)`

Returns the color as a tuple of `(temperature, magenta, intensity)`, where each component is -1.0 to 1.0.

Returns the color as a tuple of (temperature, magenta, intensity), where each component is -1.0 to 1.0.

`setTMI(tuple)`

Sets the color as a tuple of `(temperature, magenta, intensity)`. See the [tmi()](Color.html#tmi) method.

Sets the color as a tuple of (temperature, magenta, intensity).

`xyz()` → `(float, float, float)`

Returns the color as a tuple of `(x, y, z)` “tristimulus” values, where each component is 0.0 to 1.0 (but may go out of bounds from conversion).

Returns the color as a tuple of (x, y, z) tristimulus values, where each component is 0.0 to 1.0 (but may go out of bounds from conversion).

`setXYZ(tuple)`

Sets the color as a tuple of `(x, y, z)` “tristimulus” values. See the [xyz()](Color.html#xyz) method.

Sets the color as a tuple of (x, y, z) tristimulus values.

`ocio_transform(src_colorspace, dest_colorspace, looks) ->`hou.Color`

Transforms from this color (in `src_colorspace`) to a different colorspace (`dest_colorspace`) with optional transforms specified in `looks` and returns the transformed color. The color space names and the look name must be defined in the current OCIO config file.

Transforms from this color (in src\_colorspace) to a different colorspace (dest\_colorspace) with optional transforms specified in looks and returns the transformed color.

`ocio_viewTransform(src_colorspace, display_name, view_name) ->`hou.Color`

Transforms from this color (in `src_colorspace`) to the view specified by 'display\_name' and 'view\_name', and returns the transformed color. The color space names, display name, and view name must be defined in the current OCIO config file.

Transforms from this color (in src\_colorspace) to the view specified by 'display\_name' and 'view\_name', and returns the transformed color.

## OCIO-related class methods 

The following functions query the current OpenColorIO config. See [OpenColorIO](../../solaris/ocio.html "Learn more about OCIO, color spaces, gamma and tone mapping.") for more information. These are class methods on the `hou.Color` class. In other words you don’t need a `hou.Color` instance, you can call them directly on the class, for example:

```
>>> hou.Color.ocio_spaces()
('ACES2065-1', 'ACEScc', 'ACEScct', ...
```

`reloadOCIO()`

Reloads the OpenColorIO configuration file. This is generally paired with setting the OCIO environment variable to a new config file beforehand.

Reloads the OpenColorIO configuration file.

`ocio_spaces()`

Returns a list of the color spaces defined in the Open Color IO configuration in Houdini.

Returns a list of the color spaces defined in the Open Color IO configuration in Houdini.

`ocio_configPath()` → `str`

Query the full path to the current OpenColorIO 'config.ocio' file.

Query the full path to the current OpenColorIO 'config.ocio' file.

`ocio_activeDisplays()` → tuple of `str`

Return the list of active Displays, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_DISPLAYS environment variable.

Return the list of active Displays, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_DISPLAYS environment variable.

`ocio_activeViews()` → tuple of `str`

Return the list of active Views, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_VIEWS environment variable.

Return the list of active Views, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_VIEWS environment variable.

`ocio_looks()` → tuple of `str`

Return the list of Looks in the current OpenColorIO config.

Return the list of Looks in the current OpenColorIO config.

`ocio_roles()` → tuple of `str`

Return the list of Roles in the current OpenColorIO config.

Return the list of Roles in the current OpenColorIO config.

`ocio_views(display)` → tuple of `str`

Return the list of Views available for 'display'.

Return the list of Views available for 'display'.

`ocio_defaultDisplay()` → `str`

Returns the default Display, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_DISPLAYS environment variable (as the first Display in the list).

Returns the default Display, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_DISPLAYS environment variable (as the first Display in the list).

`ocio_defaultView()` → `str`

Returns the default View, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_VIEWS environment variable (as the first View in the list).

Returns the default View, specified in the config file or the OpenColorIO OCIO\_ACTIVE\_VIEWS environment variable (as the first View in the list).

---

# hou.Matrix2

_Kind: unknown_



[hou](index.html)

# hou.Matrix2 class

A 2×2 matrix of floating point values.

## Methods 

`__init__(values)`

Return a new Matrix2. You can pass no parameters (the result will contain
all zeros), a float (the result’s diagonal values will contain that float
and the rest is all zeros), a sequence of 4 floats, or a sequence of
sequences of 2 floats.

```
>>> hou.Matrix2()
<hou.Matrix2 [[0, 0], [0, 0]]]>

>>> hou.Matrix2(1)
<hou.Matrix2 [[1, 0], [0, 1]]>

>>> hou.Matrix2((0, 1, 2, 3))
<hou.Matrix2 [[0, 1], [2, 3]]>

>>> hou.Matrix2(((0, 1), (3, 4)))
<hou.Matrix2 [[0, 1], [2, 3]]>
```

Note that Houdini’s matrices are stored in row-major order, so the matrix’s
contents are grouped by row.

Return a new Matrix2.

`isAlmostEqual(matrix2, tolerance=0.00001)` → `bool`

Returns whether this matrix is equal to another, within a
tolerance.

Returns whether this matrix is equal to another, within a
tolerance.

`at(row, col)` → `double`

Return the value of the matrix at the given row and column.

Raises IndexError if the row or column are not between 0 and 1, inclusive.
Note that negative indices will not index from the end.

Return the value of the matrix at the given row and column.

`setAt(row, col, value)`

Set the value of the matrix at the given row and column.

Raises IndexError if the row or column are not between 0 and 1, inclusive.
Note that negative indices will not index from the end.

Set the value of the matrix at the given row and column.

`asTuple()` → `tuple` of `float`

Return the contents of the matrix as a tuple of 4 floats.

Return the contents of the matrix as a tuple of 4 floats.

`asTupleOfTuples()` → `tuple` of `tuple` of `float`

Return the contents of the matrix as a tuple of tuples of 2 floats.

Return the contents of the matrix as a tuple of tuples of 2 floats.

`setTo(tuple)`

Set this matrix’s contents. The sequence may contain either 4 floats
or 2 sequences, each with 2 floats.

See [hou.Matrix2.\_\_init\_\_](Matrix2.html#__init__) for examples of suitable parameter values.

Set this matrix’s contents.

`setToIdentity()`

Set this matrix to the multiplicative identity, having 1's in the diagonal.

The matrix will contain the values
`[[1, 0], [0, 1]]`. Note that you can construct a new
matrix with these values using `hou.Matrix2(1)`.

Set this matrix to the multiplicative identity, having 1's in the diagonal.

`setToZero()`

Set this matrix to contain all zeros.

Note that you can construct a new matrix with all zeros with
`hou.Matrix2()`.

Set this matrix to contain all zeros.

`__add__(matrix2)` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Add two matrices by adding corresponding entries together and return a new
matrix. This method lets you write `m1 + m2`, where `m1` and `m2` are
Matrix2 objects.

Add two matrices by adding corresponding entries together and return a new
matrix.

`__sub__(matrix2)` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Subtract another matrix from this one, subtracting corresponding entries,
and return a new matrix. This method lets you write `m1 - m2`, where `m1`
and `m2` are Matrix2 objects.

Subtract another matrix from this one, subtracting corresponding entries,
and return a new matrix.

`__mul__(matrix2_or_scalar)` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Multiply this matrix by another matrix or by a scalar, returning a new
matrix. This method lets you write `m1 * m2`, where `m1` and `m2` are
Matrix2 objects, or `m1 * s`, where `s` is a float.

See [Wikipedia’s matrix multiplication
page](http://en.wikipedia.org/wiki/Matrix_multiplication) for details on how
each element in the result is computed.

Multiply this matrix by another matrix or by a scalar, returning a new
matrix.

`preMult(matrix2)` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Returns `matrix2 * self`. Note that `__mul__` returns `self * matrix2`,
which is a different result because matrix multiplication is not
commutative.

Returns matrix2 \* self.

`transposed()` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Return the transpose of this matrix. The result is such that
`self.at(i, j) == self.transposed().at(j, i)` for `0 <= i,j <= 1`.

See [Wikipedia’s transpose page](http://en.wikipedia.org/wiki/Transpose)
for more information.

Return the transpose of this matrix.

`inverted()` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Return the inverse of this matrix.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the matrix is not invertible.
Otherwise,
`(self * self.inverted()).isAlmostEqual(hou.Matrix2(1))` is True.

See [Wikipedia’s invertible matrix
page](http://en.wikipedia.org/wiki/Invertible_matrix) for more information.

Return the inverse of this matrix.

`determinant()` → `double`

Return the determinant of the matrix.

See [Wikipedia’s determinant page](http://en.wikipedia.org/wiki/Determinant).

Return the determinant of the matrix.

---

# hou.Matrix3

_Kind: unknown_



[hou](index.html)

# hou.Matrix3 class

A 3×3 matrix of floating point values.

3×3 matrices are typically used in Houdini to represent a 3D rotation (with
a possible scale). Most places in Houdini use [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), which can
store generation 3D transformations (including translations).

Note that you can construct a general transformation Matrix4 from a Matrix3
by writing `hou.Matrix4(matrix3)`.

## Methods 

`__init__(values)`

Return a new Matrix3. You can pass no parameters (the result will contain
all zeros), a float (the result’s diagonal values will contain that float
and the rest is all zeros), a sequence of 9 floats, or a sequence of
sequences of 3 floats.

```
>>> hou.Matrix3()
<hou.Matrix3 [[0, 0, 0], [0, 0, 0], [0, 0, 0]]>

>>> hou.Matrix3(1)
<hou.Matrix3 [[1, 0, 0], [0, 1, 0], [0, 0, 1]]>

>>> hou.Matrix3((0, 1, 2, 3, 4, 5, 6, 7, 8))
<hou.Matrix3 [[0, 1, 2], [3, 4, 5], [6, 7, 8]]>

>>> hou.Matrix3(((0, 1, 2), (3, 4, 5), (6, 7, 8)))
<hou.Matrix3 [[0, 1, 2], [3, 4, 5], [6, 7, 8]]>
```

Note that Houdini’s matrices are stored in row-major order, so the matrix’s
contents are grouped by row.

Return a new Matrix3.

`at(row, col)` → `double`

Return the value of the matrix at the given row and column.

Raises IndexError if the row or column are not between 0 and 2, inclusive.
Note that negative indices will not index from the end.

Return the value of the matrix at the given row and column.

`setAt(row, col, value)`

Set the value of the matrix at the given row and column.

Raises IndexError if the row or column are not between 0 and 2, inclusive.
Note that negative indices will not index from the end.

Set the value of the matrix at the given row and column.

`asTuple()` → `tuple` of `float`

Return the contents of the matrix as a tuple of 9 floats.

Return the contents of the matrix as a tuple of 9 floats.

`asTupleOfTuples()` → `tuple` of `tuple` of `float`

Return the contents of the matrix as a tuple of tuples of 3 floats.

Return the contents of the matrix as a tuple of tuples of 3 floats.

`setTo(tuple)`

Set this matrix’s contents. The sequence may contain either 9 floats
or 3 sequences, each with 3 floats.

See [hou.Matrix3.\_\_init\_\_](Matrix3.html#__init__) for examples of suitable parameter values.

Set this matrix’s contents.

`setToIdentity()`

Set this matrix to the multiplicative identity, having 1's in the diagonal.

The matrix will contain the values
`[[1, 0, 0], [0, 1, 0], [0, 0, 1]]`. Note that you can construct a new
matrix with these values using `hou.Matrix3(1)`.

Set this matrix to the multiplicative identity, having 1's in the diagonal.

`setToZero()`

Set this matrix to contain all zeros.

Note that you can construct a new matrix with all zeros with
`hou.Matrix3()`.

Set this matrix to contain all zeros.

`__add__(matrix3)` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Add two matrices by adding corresponding entries together and return a new
matrix. This method lets you write `m1 + m2`, where `m1` and `m2` are
Matrix3 objects.

Add two matrices by adding corresponding entries together and return a new
matrix.

`__sub__(matrix3)` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Subtract another matrix from this one, subtracting corresponding entries,
and return a new matrix. This method lets you write `m1 - m2`, where `m1`
and `m2` are Matrix3 objects.

Subtract another matrix from this one, subtracting corresponding entries,
and return a new matrix.

`__mul__(matrix3_or_scalar)` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Multiply this matrix by another matrix or by a scalar, returning a new
matrix. This method lets you write `m1 * m2`, where `m1` and `m2` are
Matrix3 objects, or `m1 * s`, where `s` is a float.

See [Wikipedia’s matrix multiplication
page](http://en.wikipedia.org/wiki/Matrix_multiplication) for details on how
each element in the result is computed. Also see [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

Multiply this matrix by another matrix or by a scalar, returning a new
matrix.

`preMult(matrix3)` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Returns `matrix3 * self`. Note that `__mul__` returns `self * matrix3`,
which is a different result because matrix multiplication is not
commutative.

Returns matrix3 \* self.

`determinant()` → `double`

Return the determinant of the matrix.

See [Wikipedia’s determinant page](http://en.wikipedia.org/wiki/Determinant).

Return the determinant of the matrix.

`extractRotates(rotate_order="xyz")` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return a Vector3 of Euler angles, in degrees, representing the rotation
component of this matrix. Rotating about the coordinate axes in the
specified order by these amounts will yield the rotation contained in this
matrix.

rotate\_order

A string containing a permutation of the letters `x`, `y`, and `z`
that determines the order in which rotations are performed about
the coordinate axes.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the matrix does not represent a valid
rotation matrix (e.g. it is singular) or the rotate order is not a
permutation of the string `'xyz'`.

See also [hou.Matrix4.explode](Matrix4.html#explode) and [hou.Matrix4.extractRotates](Matrix4.html#extractRotates).

Warning

If there are scales or shears in the matrix, the results are as if they
were first removed on the left side. (ie. SR → R). If you wish to
control for this, first use [hou.Matrix3.removeScalesAndShears](Matrix3.html#removeScalesAndShears)
with the desired transform order.

Return a Vector3 of Euler angles, in degrees, representing the rotation
component of this matrix.

`removeScalesAndShears(transform_order="srt")` → tuple of ([hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."))

Remove scales and shears from this matrix and return them as a tuple of (scales, shears).

transform\_order

A 3 character string containing a permutation of the letters `s`, `r`, and `t`.
If s occurs before r, then the scales/shears are extracted from the
left of this matrix. Otherwise, they will be extracted from the right
instead.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if transform\_order is invalid.

See also: [hou.Matrix3.extractRotates](Matrix3.html#extractRotates),
[hou.Matrix4.extractRotates](Matrix4.html#extractRotates),
[hou.Matrix4.extractRotationMatrix3](Matrix4.html#extractRotationMatrix3)

Remove scales and shears from this matrix and return them as a tuple of (scales, shears).

`inverted()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Return the inverse of this matrix.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the matrix is not invertible.
Otherwise,
`(self * self.inverted()).isAlmostEqual(hou.Matrix3(1))` is True.

See [Wikipedia’s invertible matrix
page](http://en.wikipedia.org/wiki/Invertible_matrix) for more information.

Return the inverse of this matrix.

`transposed()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Return the transpose of this matrix. The result is such that
`self.at(i, j) == self.transposed().at(j, i)` for `0 <= i,j <= 2`.

See [Wikipedia’s transpose page](http://en.wikipedia.org/wiki/Transpose)
for more information.

Return the transpose of this matrix.

`isAlmostEqual(matrix3, tolerance=0.00001)` → `bool`

Returns whether this matrix is equal to another, within a
tolerance.

Returns whether this matrix is equal to another, within a
tolerance.

---

# hou.Matrix4

_Kind: unknown_



[hou](index.html)

# hou.Matrix4 class

A 4×4 matrix of floating point values.

4×4 matrices are typically used in Houdini to represent a 3D transformation
(e.g. some combination of rotation, scaling, shearing, and translation). A
single matrix compactly represents a transformation, and is much easier to deal
with than multiple translate, rotate, scale, shear, transformation order, and
rotation order values.

Note that Houdini’s matrices are stored in row-major format, and vectors that
are multiplied with matrices are treated as row vectors. So, if `p` is a
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") representing a point and `M` is a Matrix4, you write
`p*M`, **not** `M*p`. Similarly, `p*M1*M2` will first transform
`p` by `M1`, and then transform it by `M2`.

Note

Most mathematical notations treat vectors and points as column vectors
instead of row vectors. They will often use `A*B*C` (or simply `ABC`) to
refer to a combined transform that first applies `C`'s transform, then
`B`'s, and then applies `A`'s. However, the convention is different in
Houdini. To represent the equivalent matrix expression in Houdini, you need
to concatenate the transforms in the reverse order. So, you would instead
write `C'*B'*A'`, where `C'`, `B'`, `A'` are the transpose of C, B, A
respectively.

You can multiply Vector3s or Vector4s by Matrix4s. If you multiply a
Vector3, it is the same as multiplying a Vector4 where the fourth component
is 1 (see [hou.Vector3.\_\_mul\_\_](Vector3.html#__mul__)).

To transform a normal (as opposed to a point or vector), you need to multiply by
the inverse transpose of the matrix. For example, suppose:

`p`

is a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing a position (or a
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") with `p[3]==1`)

`v`

is a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") object representing a vector (a direction with a
length but no fixed location in space), with `v[3]==0`

`n`

is a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") object representing a normal, with `v[3]==0`

`m`

is a Matrix4 object representing a transform matrix

Then you would write:

```
p * m # to transform the point
v * m # to transform the vector
n * m.inverted().transposed() # to transform the normal
# (note that m.inverted().transposed() is mathematically equivalent to m.transposed().inverted())
```

Here is a concrete example:

```
>>> m = hou.hmath.buildTranslate((1, 1, 2))
>>> m
<hou.Matrix4 [[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0], [1, 1, 2, 1]]>
>>> p = hou.Vector3(1, 2, 3)
>>> p * m
<hou.Vector3 [2, 3, 5]>
```

Both VEX and the UT\_DMatrix4 class in the Houdini Development Kit (HDK) also
store matrices in row-major format.

## Methods 

`__init__(values)`

Return a new Matrix4. You can pass no parameters (the result will contain
all zeros), a float (the result’s diagonal values will contain that float
and the rest is all zeros), a sequence of 16 floats, a sequence of
sequences of 4 floats, or a [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.").

```
>>> hou.Matrix4()
<hou.Matrix4 [[0, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]>

>>> hou.Matrix4(1)
<hou.Matrix4 [[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]>

>>> hou.Matrix4((0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15))
<hou.Matrix4 [[0, 1, 2, 3], [4, 5, 6, 7], [8, 9, 10, 11], [12, 13, 14, 15]]>

>>> hou.Matrix4(((0, 1, 2, 3), (4, 5, 6, 7), (8, 9, 10, 11), (12, 13, 14, 15)))
<hou.Matrix4 [[0, 1, 2, 3], [4, 5, 6, 7], [8, 9, 10, 11], [12, 13, 14, 15]]>

>>> matrix3 = hou.Matrix3((0, 1, 2, 3, 4, 5, 6, 7, 8))
>>> matrix3
<hou.Matrix3 [[0, 1, 2], [3, 4, 5], [6, 7, 8]]>
>>> hou.Matrix4(matrix3)
<hou.Matrix4 [[0, 1, 2, 0], [3, 4, 5, 0], [6, 7, 8, 0], [0, 0, 0, 1]]>
```

Note that Houdini’s matrices are stored in row-major order, so the matrix’s
contents are grouped by row.

Return a new Matrix4.

`at(row, col)` → `float`

Return the value of the matrix at the given row and column.

Raises IndexError if the row or column are not between 0 and 3, inclusive.
Note that negative indices will not index from the end.

Return the value of the matrix at the given row and column.

`setAt(row, col, value)`

Set the value of the matrix at the given row and column.

Raises IndexError if the row or column are not between 0 and 3, inclusive.
Note that negative indices will not index from the end.

Set the value of the matrix at the given row and column.

`asTuple()` → `tuple` of `float`

Return the contents of the matrix as a tuple of 16 floats.

Return the contents of the matrix as a tuple of 16 floats.

`asTupleOfTuples()` → `tuple` of `tuple` of `float`

Return the contents of the matrix as a tuple of tuples of 4 floats.

Return the contents of the matrix as a tuple of tuples of 4 floats.

`setTo(sequence)`

Set this matrix’s contents. The sequence may contain either 16 floats
or 4 sequences, each with 4 floats.

See [hou.Matrix4.\_\_init\_\_](Matrix4.html#__init__) for examples of suitable parameter values.

Set this matrix’s contents.

`setToIdentity()`

Set this matrix to the multiplicative identity, having 1's in the diagonal.

The matrix will contain the values
`[[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]`. Note that
you can construct a new matrix with these values using
[hou.hmath.identityTransform](hmath.html#identityTransform) or `hou.Matrix4(1)`.

Set this matrix to the multiplicative identity, having 1's in the diagonal.

`setToZero()`

Set this matrix to contain all zeros.

Note that you can construct a new matrix with all zeros with
`hou.Matrix4()`.

Set this matrix to contain all zeros.

`__add__(matrix4)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Add two matrices by adding corresponding entries together and return a new
matrix. This method lets you write `m1 + m2`, where `m1` and `m2` are
Matrix4 objects.

Add two matrices by adding corresponding entries together and return a new
matrix.

`__sub__(matrix4)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Subtract another matrix from this one, subtracting corresponding entries,
and return a new matrix. This method lets you write `m1 - m2`, where `m1`
and `m2` are Matrix4 objects.

Subtract another matrix from this one, subtracting corresponding entries,
and return a new matrix.

`__mul__(matrix4_or_scalar)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Multiply this matrix by another matrix or by a scalar, returning a new
matrix. This method lets you write `m1 * m2`, where `m1` and `m2` are
Matrix4 objects, or `m1 * s`, where `s` is a float.

If `m1` and `m2` are transformation matrices and `v` is a vector,
`v * m1 * m2` will transform `v` by `m1`, and then transform it by `m2`.
This ordering occurs because Houdini’s Matrices are stored in row-major
format, and is opposite from the ordering used in traditional mathematical
notation. Note that `m1 * v` is not a valid expression in Houdini

See the Matrix4 class documentation and [hou.Vector3.\_\_mul\_\_](Vector3.html#__mul__) for
more information. See [Wikipedia’s matrix multiplication
page](http://en.wikipedia.org/wiki/Matrix_multiplication) for details on
how each element in the result is computed.

Multiply this matrix by another matrix or by a scalar, returning a new
matrix.

`preMult(matrix4)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns `matrix4 * self`. Note that `__mul__` returns `self * matrix4`,
which is a different result because matrix multiplication is not
commutative.

Returns matrix4 \* self.

`determinant()` → `float`

Return the determinant of the matrix.

See [Wikipedia’s determinant page](http://en.wikipedia.org/wiki/Determinant).

Return the determinant of the matrix.

`explode(transform_order='srt', rotate_order='xyz', pivot=hou.Vector3(), pivot_rotate=hou.Vector3())` → `dict` of `str` to [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return a dictionary with keys `'rotate'`, `'scale'`, `'translate'`, and
`'shear'` whose values are [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") objects. When applied in the
specified order, the corresponding rotations, scales (and shears), and
translations will give this matrix.

The rotation is returned as a set of Euler angles, in degrees. See
[Wikipedia’s Euler angles
page](http://en.wikipedia.org/wiki/Euler_angles) for more information.

transform\_order

A string containing a permutation of the letters `s`, `r`, and `t`.
The rotate, scale, and translate results are dependent on the order in
which you perform those operations, and this string specifies that
order.

For example, imagine a transformation where you first translate in x
by one unit, then you rotate in z by 45 degrees. With a transform
order of `'trs'` (translate, rotate, scale), the translate component
is (1, 0, 0). However, this same transformation could be constructed,
for example, by first scaling, then rotating, and then translating.
For this transformation order, the translate component would be
`(1.0 / math.sqrt(2), 1.0 / math.sqrt(2), 0)`.

rotate\_order

A string containing a permutation of the letters `x`, `y`, and `z`
that determines the order in which rotations are performed about
the coordinate axes.

pivot

A Vector3 containing a position about which rotations and scales are
performed. By default, this parameter is set to the origin.

pivot\_rotate

A Vector3 containing the Euler angles about the `x`, `y`, and `z` axes,
in degrees, that specifies the base rotation about the pivot. These
angles are always processed in `'xyz'` order.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the matrix does not represent a valid
transform matrix (e.g. it is singular), the transform order is not a
permutation of the string `'srt'`, or the rotate order is not a
permutation of the string `'xyz'`.

See [hou.hmath.buildRotateAboutAxis](hmath.html#buildRotateAboutAxis) for an example of how to convert
Euler angles into an axis and rotation.

See [hou.ObjNode.setParmTransform](ObjNode.html#setParmTransform) for an example. This method is
the inverse of [hou.hmath.buildTransform](hmath.html#buildTransform). See also the other
functions in [hou.hmath](hmath.html "Houdini and 3D related math functions.") that build transformation matrices.

Return a dictionary with keys 'rotate', 'scale', 'translate', and
'shear' whose values are hou.Vector3 objects.

`extractTranslates(transform_order='srt', pivot_rotate=hou.Vector3(), pivot=hou.Vector3())` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

A shortcut for `self.explode(transform_order, hou.Vector3(), pivot, pivot_rotate)['translate']`.
See [hou.Matrix4.explode](Matrix4.html#explode) for more information.

```
>>> matrix = hou.hmath.buildTranslate(1, 0, 0) * hou.hmath.buildRotate(0, 0, 45)
>>> matrix.extractTranslates('trs')
<hou.Vector3 [4, 0, 0]>
>>> matrix.extractTranslates('srt')
<hou.Vector3 [0.707107, 0.707107, 0]>
```

A shortcut for self.explode(transform\_order, hou.Vector3(), pivot, pivot\_rotate)['translate'].

`extractRotates(transform_order='srt', rotate_order='xyz', pivot=hou.Vector3(), pivot_rotate=hou.Vector3())` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

A shortcut for
`self.explode(transform_order, rotate_order, pivot, pivot_rotate)['rotate']`.
See [hou.Matrix4.explode](Matrix4.html#explode) for more information.

A shortcut for
self.explode(transform\_order, rotate\_order, pivot, pivot\_rotate)['rotate'].

`extractScales(transform_order='srt', pivot=hou.Vector3(), pivot_rotate=hou.Vector3())` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

A shortcut for
`self.explode(transform_order, rotate_order, pivot, pivot_rotate)['scale']`.
See [hou.Matrix4.explode](Matrix4.html#explode) for more information.

A shortcut for
self.explode(transform\_order, rotate\_order, pivot, pivot\_rotate)['scale'].

`extractShears(transform_order='srt', pivot=hou.Vector3(), pivot_rotate=hou.Vector3())` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

A shortcut for
`self.explode(transform_order, rotate_order, pivot, pivot_rotate)['shear']`.
See [hou.Matrix4.explode](Matrix4.html#explode) for more information.

A shortcut for
self.explode(transform\_order, rotate\_order, pivot, pivot\_rotate)['shear'].

`extractRotationMatrix3()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Extracts the 3×3 rotation matrix from this matrix, assuming it is a
transformation matrix. If it fails to extract the rotation, for example
if scaling is zero on one axis, it returns the identity matrix instead.

Extracts the 3×3 rotation matrix from this matrix, assuming it is a
transformation matrix.

`inverted()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Return the inverse of this matrix.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the matrix is not invertible.
Otherwise,
`(self * self.inverted()).isAlmostEqual(hou.hmath.identityTransform())` is
True.

See [Wikipedia’s invertible matrix
page](http://en.wikipedia.org/wiki/Invertible_matrix) for more information.

Return the inverse of this matrix.

`transposed()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Return the transpose of this matrix. The result is such that
`self.at(i, j) == self.transposed().at(j, i)` for `0 <= i,j <= 3`.

See [Wikipedia’s transpose page](http://en.wikipedia.org/wiki/Transpose)
for more information.

Return the transpose of this matrix.

`isAlmostEqual(matrix4, tolerance=0.00001)` → `bool`

Return whether this matrix is equal to another, within a tolerance.

Return whether this matrix is equal to another, within a tolerance.

`setToPerspective(zoom, image_aspect=1, pixel_aspect=1, clip_near=0, clip_far=1, window_xmin=0, window_xmax=1, window_ymin=0, window_ymax=1)`

Set this matrix to a perspective projection matrix with the given parameters.

Sometimes the zoom is expressed in terms of focal and aperture. In this case: zoom = focal/aperture.
Sometimes the image\_aspect is expressed in terms of xres and yres. In this case: image\_aspect = xres / yres.

Set this matrix to a perspective projection matrix with the given parameters.

`setToOrthographic(zoom, orthowidth=1, image_aspect=1, pixel_aspect=1, clip_near=0, clip_far=1, window_xmin=0, window_xmax=1, window_ymin=0, window_ymax=1)`

Set this matrix to an orthographic projection matrix with the given parameters.

Sometimes the zoom is expressed in terms of focal and aperture. In this case: zoom = focal/aperture.
Sometimes the image\_aspect is expressed in terms of xres and yres. In this case: image\_aspect = xres / yres.

Set this matrix to an orthographic projection matrix with the given parameters.

|  |  |
| --- | --- |
| See also | - [hou.hmath](hmath.html) - [hou.Matrix3](Matrix3.html) - [hou.Quaternion](Quaternion.html) - [hou.Vector3](Vector3.html) - [hou.Vector4](Vector4.html) |

---

# hou.OrientedBoundingBox

_Kind: unknown_



[hou](index.html)

# hou.OrientedBoundingBox class

An oriented 3D rectangular region.

Computes an oriented bounding box for a set of points.

## Methods 

`__init__()`

Constructs an empty bounding box.

Constructs an empty bounding box.

`__mul__(matrix4)` → `OrientedBoundingBox`

Return a copy of this bounding box transformed by the given matrix.

Return a copy of this bounding box transformed by the given matrix.

`center()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the position of the center of the bounding box.

Returns the position of the center of the bounding box.

`contains(point)` → `bool`

Given a sequence of 3 floats (such as a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")) describing a
position, return whether the position is inside the box.

Given a sequence of 3 floats (such as a hou.Vector3) describing a
position, return whether the position is inside the box.

`isAlmostEqual(bbox, tolerance=0.00001)` → `bool`

Returns whether this bounding box is equal to another, subject to numerical tolerances.

Returns whether this bounding box is equal to another, subject to numerical tolerances.

`isValid()` → `bool`

Returns whether this bounding box is valid.

Returns whether this bounding box is valid.

`rotation()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Returns a matrix describing the orientation of the bounding box in space.

Returns a matrix describing the orientation of the bounding box in space.

`sizevec()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns a vector describing the size of the box in each of the the `x`, `y` and `z` axes
relative to its rotated coordinate system (that is, where the `x` axis is the first row of `rotation`).

Returns a vector describing the size of the box in each of the the x, y and z axes
relative to its rotated coordinate system (that is, where the x axis is the first row of rotation).

---

# hou.OrientedBoundingRect

_Kind: unknown_



[hou](index.html)

# hou.OrientedBoundingRect class

An oriented 2D rectangular region.

Computes an oriented bounding rectangle for a set of points.

## Methods 

`__init__(points)`

Constructs the minimum area oriented bounding rectangle for the given points (a sequence of [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")).

Constructs the minimum area oriented bounding rectangle for the given points (a sequence of hou.Vector2).

`isAlmostEqual(brect, tolerance=0.00001)` → `bool`

Returns whether this bounding rectangle is equal to another, subject to numerical tolerances.

Returns whether this bounding rectangle is equal to another, subject to numerical tolerances.

`sizevec()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Returns a vector describing the size of the box in the `x` and `y` axes.

Returns a vector describing the size of the box in the x and y axes.

`center()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Returns the position of the center of the bounding rectangle.

Returns the position of the center of the bounding rectangle.

`orientation()` → [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.")

Returns a [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.") that defines the orientation of the bounding rectangle.

Returns a hou.Matrix2 that defines the orientation of the bounding rectangle.

---

# hou.Quaternion

_Kind: unknown_



[hou](index.html)

# hou.Quaternion class

A representation of a 3D rotation (or orientation). You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.

Quaternions provide an easy way to nicely interpolate between two rotation
values, and avoid the gimbal lock and direction changes caused by interpolating
Euler angles. They can easily be converted to and from rotation matrices, Euler
angles, and angle-axis rotations.

A quaternion is represented by a vector of 4 floats (x, y, z, and w). Any
rotation in three dimensions is a rotation by some angle about some axis,
and you can think of the (x, y, z) portion of the quaternion as storing
the axis and the w portion as storing a (representation of) the angle.

See [Wikipedia’s Quaternion page](http://en.wikipedia.org/wiki/Quaternion)
and its [Quaternions and space rotation page](http://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation)
for more information.

## Methods 

`__init__()`

You can construct a quaternion from a 3×3 rotation matrix, a 4×4 rotation
matrix, a rotation about an axis, Euler angles, or an (x, y, z, w) tuple.
Note that rotations are represented as unit quaternions (i.e. quaternions
of length 1), so constructing a quaternion from an arbitrary (x, y, z, w)
tuple will not necessarily give a unit quaternion.

```
# Construct a quaternion from a rotation matrix.
hou.Quaternion(matrix3)
hou.Quaternion(matrix4)

# Construct a quaternion from a rotation about an arbitrary axis.
hou.Quaternion(90, (1, 1, 0))

# Construct a quaternion from Euler angles.
quaternion = hou.Quaternion()
quaternion.setToEulerRotates((rx, ry, rz), rotate_order="xyz")

# Another way to construct a quaternion from Euler angles by first
# constructing a matrix.
hou.Quaternion(hou.hmath.buildRotate((rx, ry, rz), "xyz"))

# Construct a quaternion with specific x, y, z, and w values.
hou.Quaternion(x, y, z, w)

# Construct a quaternion with x, y, z, set to zero and w set to one.
# This quaternion corresponds to the identity quaternion (i.e. no
# rotation).
hou.Quaternion()
```

See also [hou.hmath.buildRotate](hmath.html#buildRotate), [hou.hmath.buildRotateAboutAxis](hmath.html#buildRotateAboutAxis),
and [hou.Matrix4.extractRotationMatrix3](Matrix4.html#extractRotationMatrix3).

You can construct a quaternion from a 3×3 rotation matrix, a 4×4 rotation
matrix, a rotation about an axis, Euler angles, or an (x, y, z, w) tuple.

`extractRotationMatrix3()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Return a 3×3 rotation matrix corresponding to the rotation in the
quaternion.

To create a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") instead of a [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."), you can
easily create a Matrix4 from the Matrix3:

```
hou.Matrix4(quaternion.extractRotationMatrix3())
```

If the quaternion is the zero quaternion, this method does not raise an
exception. Instead, it returns the identity matrix.

See also [hou.Quaternion.setToRotationMatrix](Quaternion.html#setToRotationMatrix).

Return a 3×3 rotation matrix corresponding to the rotation in the
quaternion.

`extractAngleAxis()` → (`float`, [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."))

Return an axis and a rotation about that axis corresponding to the rotation
in the quaternion. The return value is a 2-tuple containing a float
and a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."). The returned axis vector is normalized.

If this quaternion is the zero quaternion, the angle returned is zero and
the vector is the zero vector. Otherwise, if it is not normalized, the
return values will correspond to the rotation represented by the normalized
quaternion.

See also [hou.Quaternion.setToAngleAxis](Quaternion.html#setToAngleAxis).

Return an axis and a rotation about that axis corresponding to the rotation
in the quaternion.

`extractEulerRotates(rotate_order="xyz")` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the Euler rotations (the x, y, and z rotation values, in degrees,
about the coordinate axes) corresponding to the rotation in the quaternion.

This method can also be implemented as follows:

```
def extractEulerRotates(self, rotate_order="xyz"):
    return hou.Matrix4(self.extractRotationMatrix3()).explode(rotate_order=rotate_order)["rotate"]
```

See also [hou.Quaternion.setToEulerRotates](Quaternion.html#setToEulerRotates).

Return the Euler rotations (the x, y, and z rotation values, in degrees,
about the coordinate axes) corresponding to the rotation in the quaternion.

`rotate(vec)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Rotates the given [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") by this quaternion and returns the result.

Rotates the given hou.Vector3 by this quaternion and returns the result.

`slerp(other, fraction)` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Perform spherical linear interpolation between this quaternion and another,
returning a new quaternion. `fraction` is a float from 0.0 to 1.0, where
0.0 gives this quaternion and 1.0 gives the other quaternion. This method
is very useful to smoothly interpolate between two different rotations.

See [Wikipedia’s Slerp](http://en.wikipedia.org/wiki/Slerp) page for more
information.

The following example will nicely interpolate between two sets of Euler
rotations.

```
def interpolateEulerRotations(rotation1, rotation2, fraction, rotate_order="xyz"):
    quaternion1 = hou.Quaternion()
    quaternion1.setToEulerRotates(rotation1, rotate_order)
    quaternion2 = hou.Quaternion()
    quaternion2.setToEulerRotates(rotation2, rotate_order)

    return quaternion1.slerp(quaternion2, fraction).extractEulerRotates(rotate_order)
```

Perform spherical linear interpolation between this quaternion and another,
returning a new quaternion.

`setToRotationMatrix(matrix3_or_matrix4)`

Set this quaternion to contain the rotation component of the transformation
in a [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") or [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

See also [hou.Quaternion.extractRotationMatrix3](Quaternion.html#extractRotationMatrix3).

Set this quaternion to contain the rotation component of the transformation
in a hou.Matrix3 or hou.Matrix4.

`setToAngleAxis(angle_in_deg, axis)`

Set this quaternion to contain the rotation about an axis by the given
angle. `angle_in_deg` is in degrees and `axis` is a sequence of 3 floats.

This method can also be implemented as follows:

```
def setToAngleAxis(self, angle_in_deg, axis):
    self.setToRotationMatrix(
        hou.hmath.buildRotateAboutAxis(axis, angle_in_deg))
```

See also [hou.Quaternion.extractAngleAxis](Quaternion.html#extractAngleAxis).

Set this quaternion to contain the rotation about an axis by the given
angle.

`setToVectors(a, b)`

Sets this quaternion to the quaternion which rotates the [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") `a` onto the vector `b`.

Sets this quaternion to the quaternion which rotates the hou.Vector3 a onto the vector b.

`setToEulerRotates(angles_in_deg, rotate_order="xyz")`

Set this quaternion to contain the rotation specified by Euler rotations
about the x, y, and z coordinate axes.

This method can also be implemented as follows:

```
def setToEulerRotates(self, angles_in_deg, rotate_order="xyz"):
    self.setToRotationMatrix(
        hou.hmath.buildRotate(angles_in_deg, rotate_order))
```

See also [hou.Quaternion.extractEulerRotates](Quaternion.html#extractEulerRotates) and
[hou.hmath.buildRotate](hmath.html#buildRotate).

Set this quaternion to contain the rotation specified by Euler rotations
about the x, y, and z coordinate axes.

`setTo(tuple)`

Set the quaternion’s 4 float values (x, y, z, and w). `tuple` must be
a sequence of 4 floats.

This method will modify an existing quaternion object. Use
[hou.Quaternion.\_\_init\_\_](Quaternion.html#__init__) to construct a new quaternion from these four
values.

See also [hou.Quaternion.\_\_setitem\_\_](Quaternion.html#__setitem__).

Set the quaternion’s 4 float values (x, y, z, and w).

`almostEqual(quaternion, tolerance=0.00001)` → `bool`

Deprecated. Use [Quaternion.isAlmostEqual](../Quaternion.html#isAlmostEqual) instead.

Deprecated.

`isAlmostEqual(quaternion, tolerance=0.00001)` → `bool`

Returns whether this quaternion is equal to another, within
a numerical tolerance.

Returns whether this quaternion is equal to another, within
a numerical tolerance.

`conjugate()` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Return a quaternion containing the opposite rotation of that stored in
this quaternion. Intuitively, for unit length quaternions, the quaternion
returned contains a rotation by the same angle about an axis pointing in
the opposite direction.

Return a quaternion containing the opposite rotation of that stored in
this quaternion.

`inverse()` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Return a quaternion containing the multiplicative inverse of this
quaternion. For unit quaternions, the inverse is the same as the
conjugate.

See also [hou.Quaternion.conjugate](Quaternion.html#conjugate).

Return a quaternion containing the multiplicative inverse of this
quaternion.

`normalized()` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Return a normalized version of this quaternion (i.e. a version of this
quaternion whose length is one). Quaternions that represent rotations are
always normalized.

Normalizing a quaternion whose length is zero or near zero will return
a new quaternion with the same values.

This method can be implemented as follows (for non-zero length quaternions):

```
def normalized(self):
    return self * (1.0 / self.length())
```

Return a normalized version of this quaternion (i.e.

`length()` → float

Return the length of the quaternion. When quaternions represent rotations,
their length is one.

A quaternion’s length is compute the same as a Vector4's:
`hou.Vector4(self).length()`

Return the length of the quaternion.

`dot(other)` → `float`

Return the dot product of this quaternion with another one.

Return the dot product of this quaternion with another one.

`__getitem__(index)` → float

Return one of the four float values stored in the quaternion. This method,
along with [hou.Quaternion.\_\_setitem\_\_](Quaternion.html#__setitem__) and
[hou.Quaternion.\_\_len\_\_](Quaternion.html#__len__), make quaternions behave like sequences of 4
floats so you can use Python’s square bracket notation, sequence iteration,
etc.

```
>>> q = hou.Quaternion(1, 2, 3, 4)
>>> for value in q:
...     print value
1
2
3
4
>>> q[2]
3
>>> len(q)
4
```

Return one of the four float values stored in the quaternion.

`__setitem__(index, value)`

Set one of the four float values stored in the quaternion. See
[hou.Quaternion.\_\_getitem\_\_](Quaternion.html#__getitem__) for more information.

Set one of the four float values stored in the quaternion.

`__len__()` → int

Return 4, the number of float elements in the quaternion. See
[hou.Quaternion.\_\_getitem\_\_](Quaternion.html#__getitem__) for more information.

Return 4, the number of float elements in the quaternion.

`__add__(quaternion)` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Return a new quaternion containing the sum of this quaternion and another.
This method lets you write `quaternion1 + quaternion2`.

The sum of two quaternions is defined to be the vector containing
the pairwise sum of their elements.

Return a new quaternion containing the sum of this quaternion and another.

`__sub__(quaternion)` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Return a new quaternion containing the result of subtracting another
quaternion from this one. This method lets you write `quaternion1 -
quaternion2`.

Return a new quaternion containing the result of subtracting another
quaternion from this one.

`__mul__(quaternion_or_scalar)` → [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.")

Multiply this quaternion by either another quaternion or a scalar. This
method lets you write `quaternion1 * quaternion2` and `quaternion *
scalar`. This method returns a new [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.") and does not
change this object’s value.

The product of two quaternions is defined to be the vector containing
the pairwise product of their elements. Multiplying a quaternion by
a scalar multiplies each of the elements by that scalar.

Multiply this quaternion by either another quaternion or a scalar.

---

# hou.Ramp

_Kind: unknown_



[hou](index.html)

# hou.Ramp class

A Ramp represents a function that yields either floating point values or
colors. You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.

If you evaluate a ramp parameter on a node, Houdini will return a Ramp object.

You can check the curve “basis” of a ramp you get from a parameter by calling
the [hou.Ramp.basis](Ramp.html#basis) method,which returns a [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") value.

In the `Hermite` basis, the curve passes through the *odd* control points,
and the *even* control points control the tangent at the previous point. See the
[Wikipedia article on Hermite spline curves](http://en.wikipedia.org/wiki/Cubic_Hermite_spline)
for more information.

To get a smooth curve, you should evenly space the control points.

## Methods 

`__init__(basis, keys, values)` → `float`

`basis`

A sequence of [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") values, one for each key. The
ramp basis for a key determines how Houdini interpolates from the
key up until the next key. If there is no next key, Houdini will
hold the value constant until the end of the `[0,1]` domain, regardless
of the ramp basis.

`keys`

A sequence of floats, one for each key, each between 0.0 and 1.0,
inclusive. Each key represents the location in the `[0,1]` domain
of its corresponding value.

`values`

A sequence of values, where each value corresponds to a key. When
asked to evaluate at a value where there is no key, Houdini will
interpolate between adjacent values using the basis function for the
key on the left.

This sequence is *either* a sequence of floats *or* a sequence of
triples of floats. In the former case, the newly-created ramp will
evaluate to a single floating-point value. In the latter case, it
will evaluate to a color.

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the keys and values sequences are not
not same size, or if `values` contains subsequences of floats that are
not 3 elements long.

```
>>> lin = hou.rampBasis.Linear

# Create a ramp that linearly interpolates between 2.5 and 4.5.
>>> r = hou.Ramp((lin, lin), (0, 1), (2.5, 4.5))
>>> r
<hou.Ramp is_color=False num_keys=2 data=((t=0, 2.5), (t=1, 4.5))>
>>> r.lookup(0.0)
2.5
>>> r.lookup(0.5)
3.5
>>> r.lookup(1.0)
4.5

# Create a color ramp that linearly interpolates from black to red.
>>> hou.Ramp((lin, lin), (0, 1), ((0.0, 0.0, 0.0), (1.0, 0.0, 0.2)))
<hou.Ramp is_color=True num_keys=2 data=((t=0, rgb=(0, 0, 0)), (t=1, rgb=(1, 1, 1)))>
```

`isColor()` → `bool`

Return True if this is a color ramp, and False if it is a single float
ramp.

Return True if this is a color ramp, and False if it is a single float
ramp.

`colorType()` → `colorType`

If this is a color ramp, return the color space that is used during
interpolation. The default is [hou.colorType.RGB](colorType.html#RGB).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this ramp is not a color ramp.

If this is a color ramp, return the color space that is used during
interpolation.

`setColorType(hou.colorType)`

If this is a color ramp, set the color space that is used
during interpolation. The default is [hou.colorType.RGB](colorType.html#RGB).

To obtain a more perceptually uniform interpolation, use [hou.colorType.LAB](colorType.html#LAB).
To obtain a ramp that matches the rainbow, use [hou.colorType.HSV](colorType.html#HSV).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this ramp is not a color ramp.

If this is a color ramp, set the color space that is used
during interpolation.

`lookup(position)` → `float` or `tuple`

Return the value of the ramp at a specified position in the interval
`[0.0, 1.0)`. `position` will be clamped if outside this interval.

Returns a float (for floating-point value ramps) or a tuple of 3 floats
(for color ramps).

Return the value of the ramp at a specified position in the interval
[0.0, 1.0).

`basis()` → `tuple` of [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") enum values

Return a tuple of [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") enumeration values that determine how
Houdini interpolates between the keys in the ramp. See
[hou.Ramp.\_\_init\_\_](Ramp.html#__init__) for more information.

Return a tuple of hou.rampBasis enumeration values that determine how
Houdini interpolates between the keys in the ramp.

`keys()` → `tuple` of `float`

Return a tuple of floats between 0.0 and 1.0 containing the ramp key
positions. See [hou.Ramp.\_\_init\_\_](Ramp.html#__init__) for more information.

Return a tuple of floats between 0.0 and 1.0 containing the ramp key
positions.

`values()` → `tuple` of `float` or `tuple` of `tuple` of `float`

Return a tuple of floats (for a float ramp) or a tuple of tuples of 3
floats (for a color ramp) corresponding to the values in the ramp stored
at each key. See [hou.Ramp.\_\_init\_\_](Ramp.html#__init__) for more information.

Return a tuple of floats (for a float ramp) or a tuple of tuples of 3
floats (for a color ramp) corresponding to the values in the ramp stored
at each key.

|  |  |
| --- | --- |
| See also | - [spline](../../vex/functions/spline.html) |

---

# hou.ShopNodeType

_Kind: unknown_



[hou](index.html)

# hou.ShopNodeType class

This kind of NodeType contains extra attributes specific to SHOP nodes.

|  |  |
| --- | --- |
| Inheritance | - [hou.NodeType](NodeType.html)  - **hou.ShopNodeType** |

## Methods 

`renderMask() -> string`

Return a string with space-separated names of the renderers that this
SHOP type supports. Note that some SHOP types, like the switch SHOP,
return `"*"` to indicate that they support all renderers.

See [hou.ShopNode.shaderString](ShopNode.html#shaderString) for an example.

Return a string with space-separated names of the renderers that this
SHOP type supports.

`shaderType() -> [Hom:hou.shaderType] enum value`

Return the type of shader for this SHOP type. For example, this shop
type might be a surface shader or a displacement shader. See
[hou.shaderType](shaderType.html "Enumeration of SHOP shader types.") for the possible shader types.

See also [hou.ShopNode.shaderType](ShopNode.html#shaderType).

Return the type of shader for this SHOP type.

## Methods from [hou.NodeType](NodeType.html) 

`name()` → `str`

Return the name of this node type. For example, for the geometry
object type, the name is “geo”. The name and the node type category
together uniquely identify a node type.

Return the name of this node type.

`nameComponents()` → `tuple` of `str`

Returns a tuple of node type name components that constitute the full node
type name. The components in the tuple appear in the following order:
scope network type, node type namespace, node type core name, and version.

```
# parse the full name into components
>>> node_type = hou.nodeType(hou.dopNodeTypeCategory(), 'pyrosolver::2.0')
>>> node_type.nameComponents()
('', '', 'pyrosolver', '2.0')
```

Returns a tuple of node type name components that constitute the full node
type name.

`nameWithCategory()` → `str`

Return the name of the node type, prefixed with the name of the node
type category. For example, for the geometry object, this function
returns `"Object/geo"`. The category name and type name together
uniquely identify a node type.

```
>>> hou.nodeType(hou.objNodeTypeCategory(), "geo").nameWithCategory()
'Object/geo'
```

Return the name of the node type, prefixed with the name of the node
type category.

`namespaceOrder()` → `tuple` of `str`

Returns a node type name list sorted in the descending namespace precedence
order. The node types in the list have the same base type as this node type.
They have different namespace and/or version.

Houdini uses this list when resolving an unqualified type name in
`hou.Node.createNode()`; it will use the first entry in that list that
matches the name specified in the function.

```
# parse the full name into components
>>> node_type = hou.nodeType(hou.dopNodeTypeCategory(), 'pyrosolver')
>>> node_type.namespaceOrder()
('pyrosolver::2.0', 'pyrosolver')
```

Returns a node type name list sorted in the descending namespace precedence
order.

`description()` → `str`

Return the description of this node type that appears in the tab menu.
For example, for the geometry object, the description is `"Geometry"`.
This description is also called the operator label in Houdini.

Return the description of this node type that appears in the tab menu.

`category()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Return the node type category for this node type. For example, for
the geometry object, the result is the object returned by
[hou.objNodeTypeCategory()](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(/obj/model).type().category() is
hou.objectNodeTypeCategory().").

Return the node type category for this node type.

`parmTemplateGroup()` → [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.")

Return the group of parm templates corresponding to this node type’s
parameter interface.

See [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") for more information on parm template
groups. To change the parameter interface for a node type defined by a
digital asset, see [hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).

Return the group of parm templates corresponding to this node type’s
parameter interface.

`parmTemplates()` → `tuple` of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a tuple of parm templates for the parameters on this node type.
Note that spare parameters on individual node instances are not included
in this tuple, since they are independent from the node type.

Return a tuple of parm templates for the parameters on this node type.

`minNumInputs()` → `int`

Return the minimum number of inputs that nodes of this type can have. If
these inputs are not connected, the node will generate an error.

Return the minimum number of inputs that nodes of this type can have.

`maxNumInputs()` → `int`

Return the maximum number of inputs that nodes of this type can have.
Return 9999 if this node type can accept an unlimited number of inputs
(e.g. the merge SOP).

Return the maximum number of inputs that nodes of this type can have.

`maxNumOutputs()` → `int`

Return the maximum number of outputs that nodes of this type can have.
Most node types have only one output, but some, like the split dop, can
have multiple.

Return the maximum number of outputs that nodes of this type can have.

`hasEditableInputData()` → `bool`

Return True if nodes of this node type allow the user to associate data
with each input to the node. The purpose of this data may vary from one
node type to another. This data can be accessed with methods such as
[hou.Node.editableInputName](Node/editableInputName.html) and [hou.Node.setEditableInputName](Node/setEditableInputName.html).

Return True if nodes of this node type allow the user to associate data
with each input to the node.

`hasPermanentUserDefaults()` → `bool`

Returns whether a user has set permanent defaults for this node type.

See also [hou.Parm.hasTemporaryDefaults](Parm.html#hasTemporaryDefaults)

Returns whether a user has set permanent defaults for this node type.

`hasUnorderedInputs()` → `bool`

Return whether it is impossible for this node type to have gaps in its
connected inputs. For example, the cookie SOP has two inputs, and it’s
possible for only the second input to be connected, so this method would
return False. However, the merge SOP cannot have any gaps in its inputs,
so this method would return True.

See also [hou.Node.inputs](Node.html#inputs), [hou.Node.inputConnections](Node.html#inputConnections), and
[hou.Node.inputConnectors](Node.html#inputConnectors).

Return whether it is impossible for this node type to have gaps in its
connected inputs.

`isGenerator()` → `bool`

Return if this node type has been flagged as a generator. For example,
a grid SOP generates new geometry, while a subdivide SOP does not, and
instead processes the geometry passed into it. See also
[hou.NodeType.minNumInputs](NodeType.html#minNumInputs).

Return if this node type has been flagged as a generator.

`isManager(include_management_types=True)` → `bool`

Return whether this NodeType is a manager. The manager node instances are
`/obj`, `/out`, `/part`, `/ch`, `/shop`, `/img`, and `/vex`.

If `include_management_types` is set to True then this method will
additionally return True if this node type is a management node type such
as a SHOP network, or VOP network, etc.

Return whether this NodeType is a manager.

`icon()` → `str`

Return the name or path of the icon for this node type. Note that node
types that ship with Houdini use a name instead of a full path, and
Houdini uses its search path to locate the icon with that name.

Return the name or path of the icon for this node type.

`isReadable()` → `bool`

Return True if this node type is readable and False otherwise. A readable
node type is one that you can create node instances from.

Return True if this node type is readable and False otherwise.

`isWritable()` → `bool`

Return True if this node type is writable and False otherwise. A writable
node type is one that you can make changes to.

Return True if this node type is writable and False otherwise.

`areContentsViewable()` → `bool`

Return True if the node network contained in the node type is viewable and
False otherwise.

Return True if the node network contained in the node type is viewable and
False otherwise.

`containedNodeTypes()` → `tuple` of `str`

Return a tuple of all NodeType names of the contents of an HDA.

Return a tuple of all NodeType names of the contents of an HDA.

`childTypeCategory()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") or `None`

Return the NodeTypeCategory for this NodeType’s children, or `None` if
this NodeType doesn’t allow children.

Return the NodeTypeCategory for this NodeType’s children, or None if
this NodeType doesn’t allow children.

`embeddedHelp()` → `str`

Return the help text embedded in this node type. Return an empty string
if no embedded help exists.

The embedded help is searched for in two different places in the following
order:

- If an HDK node, the text given by its `OP_Operator::getHDKHelp()` override
- If an HDA node, the corresponding result of hou.HDADefinition.embeddedHelp()

Return the help text embedded in this node type.

`helpUrl()` → `str`

Return the URL where the node type stores the documentation, e.g., a file
name or an HDA section path. May return an empty string if node type
does not know where the documentation is.

Return the URL where the node type stores the documentation, e.g., a file
name or an HDA section path.

`defaultHelpUrl()` → `str`

Return a generic URL that the help system will try to resolve to
the actual location that stores the node type documentation.
The generic URL is in the form “operator:table/optypename” and may include
additional information such as a namespace or a version.

Return a generic URL that the help system will try to resolve to
the actual location that stores the node type documentation.

`defaultColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set.

Return the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set.

`setDefaultColor(color)`

Set the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set.
Pass None as the `color` parameter to remove the type-specific default.

Set the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set.

`defaultShape()` → `str`

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.

`setDefaultShape(shape)`

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.
Pass None as the `shape` parameter to remove the type-specific default.

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.

---

# hou.Vector2

_Kind: unknown_



[hou](index.html)

# hou.Vector2 class

A sequence of 2 floating point values, with associated mathematical
operations.

A Vector2 might be used to represent a position in 2D space, a 2D
direction and length, or the size of a rectangle. For example,
[hou.Node.position](Node.html#position) returns a position and [hou.Node.size](Node.html#size) returns
the size of a rectangle.

See also [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") and [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.").

## Methods 

`__init__(values=(0.0, 0.0))`

Return a new Vector2 from a sequence of floats. If this method is called
without parameters, the resulting vector contains the values (0.0, 0.0).

Raises `InvalidSize` if `values` is not 2 elements long, or `TypeError`
if `values` is not a sequence of floats or ints.

Return a new Vector2 from a sequence of floats.

`__getitem__(index)` → `float`

Return the float component at the specified index. This method makes
vectors behave as sequences (so you can, for example, use a for loop
on the elements of a vector, convert a vector to a tuple of floats, etc.)
and lets you use square brackets to index into a vector.

```
>>> v = hou.Vector2((1.0, 2.0))
>>> v[-1]
2.0
```

Return the float component at the specified index.

`__setitem__(index, value)`

This method lets you use square brackets to set a value on a vector.

```
>>> v = hou.Vector2((1.5, 2.5))
>>> v[0] = 0.5
>>> print v
[0.5, 2.5]
```

This method lets you use square brackets to set a value on a vector.

`setTo(sequence)`

Set the contents of this vector to a sequence of floats.

Raises `InvalidSize` if `values` is not 2 elements long, or `TypeError`
if `values` is not a sequence of floats or ints.

Set the contents of this vector to a sequence of floats.

`__len__()` → `int`

Returns 2. This method lets you call len() on a Vector2.

Returns 2.

`__add__(vector2)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Add two vectors, returning a new vector with each component equal to the
sum of the corresponding components in the two vectors. This method lets
you write `v1 + v2`, where `v1` and `v2` are Vector2 objects.

This method is equivalent to
`hou.Vector2(self[0] + vector2[0], self[1] + vector2[1])`.

Add two vectors, returning a new vector with each component equal to the
sum of the corresponding components in the two vectors.

`__sub__(vector2)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Subtract a vector from another, returning a new vector with each component
equal to the first vector’s corresponding component minus the second
vector’s. This method lets you write `v1 - v2`, where `v1` and `v2` are
Vector2 objects.

This method is equivalent to
`hou.Vector2(self[0] - vector2[0], self[1] - vector2[1])`.

Subtract a vector from another, returning a new vector with each component
equal to the first vector’s corresponding component minus the second
vector’s.

`__neg__()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a vector whose components contain the negative values of this
vector’s components. This method lets you write `-v`, where `v` is a
Vector2 object.

This method is equivalent to `hou.Vector2(-self[0], -self[1])`.

Return a vector whose components contain the negative values of this
vector’s components.

`__mul__(scalar_or_matrix2)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Multiply a vector with a float scalar or with a [hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values."),
returning a new vector. This method lets you write `v * s` where `v` is a
vector and `s` is a float, or `v * m` where `v` is a vector and `m` is a
[hou.Matrix2](Matrix2.html "A 2×2 matrix of floating point values.").

This method is equivalent to
`hou.Vector2(self[0] * scalar, self[1] * scalar)`.

Multiply a vector with a float scalar or with a hou.Matrix2,
returning a new vector.

`__rmul__(scalar)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Multiply a vector with a float scalar, returning a new vector. This method
lets you write `s * v` where `v` is a vector and `s` is a float.

This method is equivalent to
`hou.Vector2(self[0] * scalar, self[1] * scalar)`.

Multiply a vector with a float scalar, returning a new vector.

`__div__(scalar)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Divide a vector by a float scalar, returning a new vector. This method
lets you write `v / s` where `v` is a vector and `s` is a float.

This method is equivalent to
`hou.Vector2(self[0] / scalar, self[1] / scalar)`.

Divide a vector by a float scalar, returning a new vector.

`length()` → `float`

Interpret this vector as a direction vector and return its length.
The result is the same as `math.sqrt(self[0]**2 + self[1]**2)`.

Interpret this vector as a direction vector and return its length.

`lengthSquared()` → `float`

Interpret this vector as a direction vector and return the square of its
length. The result is the same as `self[0]**2 + self[1]**2`.

Interpret this vector as a direction vector and return the square of its
length.

`normalized()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Interpreting this vector as a direction, return a vector with the same
direction but with a length of 1.

If the vector’s length is 0 (or close to it), the result is the original
vector.

For vector’s with non-zero lengths, this method is equivalent to
`self * (1.0/self.length())`.

Interpreting this vector as a direction, return a vector with the same
direction but with a length of 1.

`distanceTo(vector2)` → `float`

Interpret this vector and the argument as 2D positions, and return the
distance between them. The return value is equivalent to
`(self - vector2).length()`.

Interpret this vector and the argument as 2D positions, and return the
distance between them.

`dot(vector2)` → `float`

Return the dot product between this vector and the one in the parameter.

See [Wikipedia’s dot product page](http://en.wikipedia.org/wiki/Dot_product).

Return the dot product between this vector and the one in the parameter.

`almostEqual(vector2, tolerance=0.00001)` → `bool`

Deprecated. Use [Vector2.isAlmostEqual](../Vector2.html#isAlmostEqual) instead.

Deprecated.

`isAlmostEqual(vector2, tolerance=0.00001)` → `bool`

Return whether this vector is equal to another, within a tolerance.
Verifies that the difference between each component of this vector and the
corresponding component of the other vector is within the tolerance.

Return whether this vector is equal to another, within a tolerance.

`x()` → `float`

Return the first component of the vector. Equivalent to v[/hom/hou/0.html](0.html).

Return the first component of the vector.

`y()` → `float`

Return the second component of the vector. Equivalent to v[/hom/hou/1.html](1.html).

Return the second component of the vector.

---

# hou.Vector3

_Kind: unknown_



[hou](index.html)

# hou.Vector3 class

A sequence of 3 floating point values, with associated mathematical
operations.

A Vector3 might be used to represent a position in 3D space, or a 3D
direction with a length.

See also [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") and [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.").

## Methods 

`__init__(values=(0.0, 0.0, 0.0))`

Return a new Vector3 from a sequence of floats. If this method is called
without parameters, the resulting vector contains the values (0.0, 0.0,
0.0).

You can also construct a Vector3 from a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."). The result
contains the first 3 values in the Vector4.

Raises `InvalidSize` if `values` is not 3 elements long, or `TypeError`
if `values` is not a sequence of floats.

Return a new Vector3 from a sequence of floats.

`__getitem__(index)` → `float`

Return the float component at the specified index. This method makes
vectors behave as sequences (so you can, for example, use a for loop
on the elements of a vector, convert a vector to a tuple of floats, etc.)
and lets you use square brackets to index into a vector.

```
>>> v = hou.Vector3((1.0, 2.0, 3.0))
>>> v[-1]
3.0
```

Return the float component at the specified index.

`__setitem__(index, value)`

This method lets you use square brackets to set a value on a vector.

```
>>> v = hou.Vector3((1.5, 2.5, 3.5))
>>> v[1] = 0.5
>>> print v
[1.5, 0.5, 3.5]
```

This method lets you use square brackets to set a value on a vector.

`setTo(sequence)`

Set the contents of this vector to a sequence of floats.

Raises `InvalidSize` if `values` is not 3 elements long, or `TypeError`
if `values` is not a sequence of floats or ints.

Set the contents of this vector to a sequence of floats.

`__len__()` → `int`

Returns 3. This method lets you call len() on a Vector3.

Returns 3.

`__add__(vector3)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Add two vectors, returning a new vector with each component equal to the
sum of the corresponding components in the two vectors. This method lets
you write `v1 + v2`, where `v1` and `v2` are Vector3 objects.

This method is equivalent to `hou.Vector3(self[0] + vector3[0],
self[1] + vector3[1], self[2] + vector3[2])`.

Add two vectors, returning a new vector with each component equal to the
sum of the corresponding components in the two vectors.

`__sub__(vector3)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Subtract a vector from another, returning a new vector with each component
equal to the first vector’s corresponding component minus the second
vector’s. This method lets you write `v1 - v2`, where `v1` and `v2` are
Vector3 objects.

This method is equivalent to `hou.Vector3(self[0] - vector3[0],
self[1] - vector3[1], self[2] - vector3[2])`.

Subtract a vector from another, returning a new vector with each component
equal to the first vector’s corresponding component minus the second
vector’s.

`__neg__()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return a vector whose components contain the negative values of this
vector’s components. This method lets you write `-v`, where `v` is a
Vector3 object.

This method is equivalent to `hou.Vector3(-self[0], -self[1], -self[2])`.

Return a vector whose components contain the negative values of this
vector’s components.

`__mul__(scalar_or_matrix3_or_matrix4)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Multiply this vector with a scalar or with a matrix, returning a new
vector. This method lets you write `v * s` or `v * m` where `v` is a
vector, `s` is a float scalar, and `m` is a [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") or a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

When the parameter is a float scalar `s`, this method is equivalent to
`hou.Vector3(self[0] * s, self[1] * s, self[2] * s)`.

In order to multiply the Vector3 by a Matrix4, the Vector3 is converted to
a Vector4 with the fourth component set to 1.0. The effect is that the
vector is treated as a position, so if the transformation matrix contains a
translation component, the return value will be translated. If you would
like to transform a vector (so translations are ignored but rotations, for
example, apply), you’ll need to transform a corresponding [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")
with the fourth component set to zero:

```
# Build a transformation matrix that rotates 180 degrees about z and then translates by 1 in x.
>>> matrix = hou.hmath.buildRotateAboutAxis((0, 0, 1), 180) * hou.hmath.buildTranslate((1, 0, 0))
>>> position = hou.Vector3(0.0, 1.0, 0.0)

# Rotate the point (0,1,0) to (0,-1,0), then translate to (1,-1,0).
>>> position * matrix
<hou.Vector3 [1, -1, 0]>

# Rotate the vector (0,1,0) to (0,-1,0), ignoring the translation.
>>> vector = hou.Vector4(tuple(position) + (0.0,))
>>> vector
<hou.Vector4 [0, 1, 0, 0]>
>>> vector * matrix
<hou.Vector4 [0, -1, 0, 0]>
>>> hou.Vector3(vector * matrix)
<hou.Vector3 [0, -1, 0]>

# We could have wrapped the above in a function:
>>> def transformAsVector(vector3):
...     return hou.Vector3(hou.Vector4(tuple(vector3) + (0.0,)) * matrix)
>>> transformAsVector(position)
<hou.Vector3 [0, -1, 0]>

# Change the Vector4's last component to 1 to illustrate that it's transformed as a point again.
>>> vector[-1] = 1.0
>>> vector
<hou.Vector4 [0, 1, 0, 1]>
>>> vector * matrix
<hou.Vector4 [1, -1, 0, 1]>
```

See also [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

Multiply this vector with a scalar or with a matrix, returning a new
vector.

`__rmul__(scalar)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Multiply this vector with a scalar, returning a new vector. This method
lets you write `s * v`, where `v` is a vector and `s` is a float scalar.
See also [hou.Vector3.\_\_mul\_\_](Vector3.html#__mul__), which lets you write `v * s`.

```
>>> v = hou.Vector3(1, 2, 3)
>>> v * 2
<hou.Vector3 [2, 4, 6]>
>>> 2 * v
<hou.Vector3 [2, 4, 6]>
```

Multiply this vector with a scalar, returning a new vector.

`__div__(scalar)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Divide a vector by a float scalar, returning a new vector. This method
lets you write `v / s` where `v` is a vector and `s` is a float.

This method is equivalent to
`hou.Vector3(self[0] / scalar, self[1] / scalar, self[2] / scalar)`.

Divide a vector by a float scalar, returning a new vector.

`length()` → `float`

Interpret this vector as a direction vector and return its length.
The result is the same as `math.sqrt(self[0]**2 + self[1]**2 + self[2]**2)`.

Interpret this vector as a direction vector and return its length.

`lengthSquared()` → `float`

Interpret this vector as a direction vector and return the square of its
length. The result is the same as `self[0]**2 + self[1]**2 + self[2]**2`.

Interpret this vector as a direction vector and return the square of its
length.

`normalized()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Interpret this vector as a direction and return a vector with the same
direction but with a length of 1.

If the vector’s length is 0 (or close to it), the result is the original
vector.

For vectors with non-zero lengths, this method is equivalent to
`self * (1.0/self.length())`.

Interpret this vector as a direction and return a vector with the same
direction but with a length of 1.

`multiplyAsDir(matrix4)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Interpret this vector as a direction and returns a transformed direction
that has been rotated and scaled (not translated) by the matrix4

Interpret this vector as a direction and returns a transformed direction
that has been rotated and scaled (not translated) by the matrix4

`distanceTo(vector3)` → `float`

Interpret this vector and the argument as 3D positions, and return the
distance between them. The return value is equivalent to
`(self - vector3).length()`.

Interpret this vector and the argument as 3D positions, and return the
distance between them.

`dot(vector3)` → `float`

Return the dot product between this vector and the one in the parameter.
This value is equal to
`self[0]*vector3[0] + self[1]*vector3[1] + self[2]*vector3[2]`, which is
also equal to `self.length() * vector3.length() *
math.cos(hou.hmath.degToRad(self.angleTo(vector3)))`

See [Wikipedia’s dot product page](http://en.wikipedia.org/wiki/Dot_product).

Return the dot product between this vector and the one in the parameter.

`cross(vector3)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the cross product of this vector with another vector. The
return value is a vector that is perpendicular to both vectors, pointing
in the direction defined by the right-hand rule, with length
`self.length() * vector3.length() * math.sin(hou.hmath.degToRad(self.angleTo(vector3)))`.

See [Wikipedia’s cross product page](http://en.wikipedia.org/wiki/Cross_product).

Return the cross product of this vector with another vector.

`angleTo(vector3)` → `float`

Interprets this Vector3 and the parameter as directions and returns the
angle (in degrees) formed between the two vectors when you place the
origins at the same location.

Interprets this Vector3 and the parameter as directions and returns the
angle (in degrees) formed between the two vectors when you place the
origins at the same location.

`matrixToRotateTo(vector3)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Return a matrix that rotates this vector onto `vector3`, rotating about the
axis perpendicular to the two vectors. If the two vectors have the same
direction, return the identity matrix.

Return a matrix that rotates this vector onto vector3, rotating about the
axis perpendicular to the two vectors.

`almostEqual(vector3, tolerance=0.00001)` → `bool`

Deprecated. Use [Vector3.isAlmostEqual](../Vector3.html#isAlmostEqual) instead.

Deprecated.

`isAlmostEqual(vector3, tolerance=0.00001)` → `bool`

Return whether this vector is equal to another, within a tolerance.
Verifies that the difference between each component of this vector and the
corresponding component of the other vector is within the tolerance.

Return whether this vector is equal to another, within a tolerance.

`smoothRotation(reference, rotate_order="xyz")` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the Euler rotations (in degrees) that have the closest values to
`reference` while still describing the same orientation as this vector.

reference

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of Euler angles, in degrees. Typically, this will
be the rotations from the previous sample or frame.

rotate\_order

A string containing a permutation of the letters `x`, `y`, and `z`
that determines the order in which rotations are performed about
the coordinate axes.

Returns the Euler rotations (in degrees) that have the closest values to
reference while still describing the same orientation as this vector.

`ocio_transform(src_space, dest_space)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Use Open Color IO to transform the color from the source space to the destination space.

Use Open Color IO to transform the color from the source space to the destination space.

`x()` → `float`

Return the first component of the vector. Equivalent to v[/hom/hou/0.html](0.html).

Return the first component of the vector.

`y()` → `float`

Return the second component of the vector. Equivalent to v[/hom/hou/1.html](1.html).

Return the second component of the vector.

`z()` → `float`

Return the third component of the vector. Equivalent to v[/hom/hou/2.html](2.html).

Return the third component of the vector.

`distanceToSegment(point1, point2)` → `float`

Compute the distance of this vector to the line segment defined by point1 to point2.

`point1'

The first [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of the line segment.

`point2'

The second [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of the line segment.

Compute the distance of this vector to the line segment defined by point1 to point2.

`distance2ToSegment(point1, point2)` → `float`

Compute the distance squared of this vector to the line segment defined by point1 to point2.

`point1'

The first [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of the line segment.

`point2'

The second [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of the line segment.

Compute the distance squared of this vector to the line segment defined by point1 to point2.

`pointOnSegment(point1, point2)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Project the underlying vector onto the line segment defined by point1 to point2. The returned point will lie on the line segment.

`point1'

The first [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of the line segment.

`point2'

The second [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") of the line segment.

Project the underlying vector onto the line segment defined by point1 to point2.

---

# hou.Vector4

_Kind: unknown_



[hou](index.html)

# hou.Vector4 class

A sequence of 4 floating point values, with associated mathematical
operations.

A Vector4 could be used to represent a position or direction in 4D space.
In 3D math, however, it is more commonly used to represent either a position or
a vector, depending on the value of the fourth component. Positions have a
fourth component of 1.0, and vectors have a fourth component of 0.0.
Subtracting a position from another yields a vector, adding two vectors
together yields a vector, and adding a point and a vector yields a point.
Operations that yield a fourth component value other than 0 or 1, like adding
two points together, are not valid. Similarly, is makes sense to speak about
a vector’s length but not a position’s length. The fourth component also
affects how the position/vector is transformed; see [hou.Vector3.\_\_mul\_\_](Vector3.html#__mul__)
for more information.

See also [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") and [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

## Methods 

`__init__(values=(0.0, 0.0, 0.0, 0.0))`

Return a new Vector4 from a sequence of floats. If this method is called
without parameters, the resulting vector contains the values
(0.0, 0.0, 0.0, 0.0).

You can also construct a Vector4 from a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."). The new vector
has its fourth component set to 1.0.

Raises `InvalidSize` if `values` is not 4 elements long, or `TypeError`
if `values` is not a sequence of floats or ints.

Return a new Vector4 from a sequence of floats.

`__getitem__(index)` → `float`

Return the float component at the specified index. This method makes
vectors behave as sequences (so you can, for example, use a for loop
on the elements of a vector, convert a vector to a tuple of floats, etc.)
and lets you use square brackets to index into a vector.

Return the float component at the specified index.

`__setitem__(index, value)`

This method lets you use square brackets to set a value on a vector.

This method lets you use square brackets to set a value on a vector.

`setTo(sequence)`

Set the contents of this vector to a sequence of floats.

Raises `InvalidSize` if `values` is not 4 elements long, or `TypeError`
if `values` is not a sequence of floats or ints.

Set the contents of this vector to a sequence of floats.

`__len__()` → int

Returns 4. This method lets you call len() on a Vector4.

Returns 4.

`__add__(vector4)` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Add two vectors, returning a new vector with each component (including
the last one) equal to the sum of the corresponding components in the two
vectors. This method lets you write `v1 + v2`, where `v1` and `v2` are
Vector4 objects.

This method is equivalent to `hou.Vector4(self[0] + vector4[0],
self[1] + vector4[1], self[2] + vector4[2], self[3] + vector4[3])`.

Add two vectors, returning a new vector with each component (including
the last one) equal to the sum of the corresponding components in the two
vectors.

`__sub__(vector4)` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Subtract a vector from another, returning a new vector with each component
(including the last one) equal to the first vector’s corresponding
component minus the second vector’s. This method lets you write `v1 - v2`,
where `v1` and `v2` are Vector4 objects.

This method is equivalent to `hou.Vector4(self[0] - vector4[0],
self[1] - vector4[1], self[2] - vector4[2], self[3] - vector4[3])`.

Subtract a vector from another, returning a new vector with each component
(including the last one) equal to the first vector’s corresponding
component minus the second vector’s.

`__mul__(scalar_or_matrix4)` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Multiply a vector with a scalar or with a matrix, returning a new vector.
This method lets you write `v * s` or `v * m` where `v` is a vector, `s` is
a float scalar, and `m` is a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

See [hou.Vector3.\_\_mul\_\_](Vector3.html#__mul__) for more information.

Multiply a vector with a scalar or with a matrix, returning a new vector.

`__rmul__(scalar)` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Multiply this vector with a scalar, returning a new vector. This method
lets you write `s * v`, where `v` is a vector and `s` is a float scalar.
See also [hou.Vector4.\_\_mul\_\_](Vector4.html#__mul__), which lets you write `v * s`.

```
>>> v = hou.Vector4(1, 2, 3, 4)
>>> v * 2
<hou.Vector4 [2, 4, 6, 8]>
>>> 2 * v
<hou.Vector4 [2, 4, 6, 8]>
```

Multiply this vector with a scalar, returning a new vector.

`__div__(scalar)` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Divide a vector by a float scalar, returning a new vector. This method
lets you write `v / s` where `v` is a vector and `s` is a float.

This method is equivalent to
`hou.Vector4(self[0] / scalar, self[1] / scalar, self[2] / scalar, self[3] / scalar)`.

Divide a vector by a float scalar, returning a new vector.

`length()` → float

Interpret this vector as a 4D direction vector and return its length. If
this vector is representing a 3D direction (so the fourth component is 0),
the result is the 3D length.

The result is the same as
`math.sqrt(self[0]**2 + self[1]**2 + self[2]**2 + self[3]**2)`.

Interpret this vector as a 4D direction vector and return its length.

`lengthSquared()` → float

Return the result of `self.length()**2`. The result is the same as
`self[0]**2 + self[1]**2 + self[2]**2 + self[3]**2`.

Return the result of self.length()\*\*2.

`normalized()` → Vector4

Interpret this vector as a 4D direction and return a vector with the same
direction but with a length of 1. If this vector being used to represent
a 3D direction (so the fourth component is 0), the result is still
meaningful, and represents the corresponding 3D direction.

If the vector’s length is 0 (or close to it), the result is the original
vector.

For vectors with non-zero lengths, this method is equivalent to
`self * (1.0/self.length())`.

Interpret this vector as a 4D direction and return a vector with the same
direction but with a length of 1.

`dot(vector4)` → float

Return the dot product between this 4D vector and the one in the parameter.
This value is equal to `self[0]*vector4[0] + self[1]*vector4[1] +
self[2]*vector4[2] + self[3]*vector4[3]`.

Return the dot product between this 4D vector and the one in the parameter.

`almostEqual(vector4, tolerance=0.00001)` → `bool`

Deprecated. Use [Vector4.isAlmostEqual](../Vector4.html#isAlmostEqual) instead.

Deprecated.

`isAlmostEqual(vector4, tolerance=0.00001)` → `bool`

Return whether this vector is equal to another, within a tolerance.
Verifies that the difference between each component of this vector and the
corresponding component of the other vector is within the tolerance.

Return whether this vector is equal to another, within a tolerance.

`ocio_transform(src_space, dest_space)` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Use Open Color IO to transform the color from the source space to the destination space.

Use Open Color IO to transform the color from the source space to the destination space.

`x()` → `float`

Return the first component of the vector. Equivalent to v[/hom/hou/0.html](0.html).

Return the first component of the vector.

`y()` → `float`

Return the second component of the vector. Equivalent to v[/hom/hou/1.html](1.html).

Return the second component of the vector.

`z()` → `float`

Return the third component of the vector. Equivalent to v[/hom/hou/2.html](2.html).

Return the third component of the vector.

`w()` → `float`

Return the fourth component of the vector. Equivalent to v[/hom/hou/3.html](3.html).

Return the fourth component of the vector.

---

# hou.VopNodeType

_Kind: unknown_



[hou](index.html)

# hou.VopNodeType class

This kind of NodeType contains extra attributes specific to VOP nodes.

|  |  |
| --- | --- |
| Inheritance | - [hou.NodeType](NodeType.html)  - **hou.VopNodeType** |

## Methods 

`renderMask()` → `str`

Returns a string with space-separated names of the renderers that this
VOP type supports. Note that some VOP types, like the switch VOP,
return `"*"` to indicate that they support all renderers, while others
return an empty string to indicate they are not real shaders.

See [hou.VopNode.shaderString](VopNode.html#shaderString) for an example.

Returns a string with space-separated names of the renderers that this
VOP type supports.

`shaderType()` → [hou.shaderType](shaderType.html "Enumeration of SHOP shader types.") enum value

Returns the type of shader for this VOP type. For example, this vop
type might be a surface shader or a displacement shader. See
[hou.shaderType](shaderType.html "Enumeration of SHOP shader types.") for the possible shader types.

See also [hou.VopNode.shaderType](VopNode.html#shaderType).

Returns the type of shader for this VOP type.

`vopnetMask()` → `str`

Returns a glob pattern that matches the network parents in which
this VOP node can appear.

See [hou.VopNode.shaderString](VopNode.html#shaderString) for an example.

Returns a glob pattern that matches the network parents in which
this VOP node can appear.

`inputTags(input_name)` → `dict` of `str` to `string`

Returns a dictionary of key-value pairs associated with the given input.
This dictionary allows attaching arbitrary data to node inputs.

Returns a dictionary of key-value pairs associated with the given input.

`outputTags(output_name)` → `dict` of `str` to `str`

Returns a dictionary of key-value pairs associated with the given output.
This dictionary allows attaching arbitrary data to node outputs.

Returns a dictionary of key-value pairs associated with the given output.

## Methods from [hou.NodeType](NodeType.html) 

`name()` → `str`

Return the name of this node type. For example, for the geometry
object type, the name is “geo”. The name and the node type category
together uniquely identify a node type.

Return the name of this node type.

`nameComponents()` → `tuple` of `str`

Returns a tuple of node type name components that constitute the full node
type name. The components in the tuple appear in the following order:
scope network type, node type namespace, node type core name, and version.

```
# parse the full name into components
>>> node_type = hou.nodeType(hou.dopNodeTypeCategory(), 'pyrosolver::2.0')
>>> node_type.nameComponents()
('', '', 'pyrosolver', '2.0')
```

Returns a tuple of node type name components that constitute the full node
type name.

`nameWithCategory()` → `str`

Return the name of the node type, prefixed with the name of the node
type category. For example, for the geometry object, this function
returns `"Object/geo"`. The category name and type name together
uniquely identify a node type.

```
>>> hou.nodeType(hou.objNodeTypeCategory(), "geo").nameWithCategory()
'Object/geo'
```

Return the name of the node type, prefixed with the name of the node
type category.

`namespaceOrder()` → `tuple` of `str`

Returns a node type name list sorted in the descending namespace precedence
order. The node types in the list have the same base type as this node type.
They have different namespace and/or version.

Houdini uses this list when resolving an unqualified type name in
`hou.Node.createNode()`; it will use the first entry in that list that
matches the name specified in the function.

```
# parse the full name into components
>>> node_type = hou.nodeType(hou.dopNodeTypeCategory(), 'pyrosolver')
>>> node_type.namespaceOrder()
('pyrosolver::2.0', 'pyrosolver')
```

Returns a node type name list sorted in the descending namespace precedence
order.

`description()` → `str`

Return the description of this node type that appears in the tab menu.
For example, for the geometry object, the description is `"Geometry"`.
This description is also called the operator label in Houdini.

Return the description of this node type that appears in the tab menu.

`category()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Return the node type category for this node type. For example, for
the geometry object, the result is the object returned by
[hou.objNodeTypeCategory()](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(/obj/model).type().category() is
hou.objectNodeTypeCategory().").

Return the node type category for this node type.

`parmTemplateGroup()` → [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.")

Return the group of parm templates corresponding to this node type’s
parameter interface.

See [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") for more information on parm template
groups. To change the parameter interface for a node type defined by a
digital asset, see [hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).

Return the group of parm templates corresponding to this node type’s
parameter interface.

`parmTemplates()` → `tuple` of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a tuple of parm templates for the parameters on this node type.
Note that spare parameters on individual node instances are not included
in this tuple, since they are independent from the node type.

Return a tuple of parm templates for the parameters on this node type.

`minNumInputs()` → `int`

Return the minimum number of inputs that nodes of this type can have. If
these inputs are not connected, the node will generate an error.

Return the minimum number of inputs that nodes of this type can have.

`maxNumInputs()` → `int`

Return the maximum number of inputs that nodes of this type can have.
Return 9999 if this node type can accept an unlimited number of inputs
(e.g. the merge SOP).

Return the maximum number of inputs that nodes of this type can have.

`maxNumOutputs()` → `int`

Return the maximum number of outputs that nodes of this type can have.
Most node types have only one output, but some, like the split dop, can
have multiple.

Return the maximum number of outputs that nodes of this type can have.

`hasEditableInputData()` → `bool`

Return True if nodes of this node type allow the user to associate data
with each input to the node. The purpose of this data may vary from one
node type to another. This data can be accessed with methods such as
[hou.Node.editableInputName](Node/editableInputName.html) and [hou.Node.setEditableInputName](Node/setEditableInputName.html).

Return True if nodes of this node type allow the user to associate data
with each input to the node.

`hasPermanentUserDefaults()` → `bool`

Returns whether a user has set permanent defaults for this node type.

See also [hou.Parm.hasTemporaryDefaults](Parm.html#hasTemporaryDefaults)

Returns whether a user has set permanent defaults for this node type.

`hasUnorderedInputs()` → `bool`

Return whether it is impossible for this node type to have gaps in its
connected inputs. For example, the cookie SOP has two inputs, and it’s
possible for only the second input to be connected, so this method would
return False. However, the merge SOP cannot have any gaps in its inputs,
so this method would return True.

See also [hou.Node.inputs](Node.html#inputs), [hou.Node.inputConnections](Node.html#inputConnections), and
[hou.Node.inputConnectors](Node.html#inputConnectors).

Return whether it is impossible for this node type to have gaps in its
connected inputs.

`isGenerator()` → `bool`

Return if this node type has been flagged as a generator. For example,
a grid SOP generates new geometry, while a subdivide SOP does not, and
instead processes the geometry passed into it. See also
[hou.NodeType.minNumInputs](NodeType.html#minNumInputs).

Return if this node type has been flagged as a generator.

`isManager(include_management_types=True)` → `bool`

Return whether this NodeType is a manager. The manager node instances are
`/obj`, `/out`, `/part`, `/ch`, `/shop`, `/img`, and `/vex`.

If `include_management_types` is set to True then this method will
additionally return True if this node type is a management node type such
as a SHOP network, or VOP network, etc.

Return whether this NodeType is a manager.

`icon()` → `str`

Return the name or path of the icon for this node type. Note that node
types that ship with Houdini use a name instead of a full path, and
Houdini uses its search path to locate the icon with that name.

Return the name or path of the icon for this node type.

`isReadable()` → `bool`

Return True if this node type is readable and False otherwise. A readable
node type is one that you can create node instances from.

Return True if this node type is readable and False otherwise.

`isWritable()` → `bool`

Return True if this node type is writable and False otherwise. A writable
node type is one that you can make changes to.

Return True if this node type is writable and False otherwise.

`areContentsViewable()` → `bool`

Return True if the node network contained in the node type is viewable and
False otherwise.

Return True if the node network contained in the node type is viewable and
False otherwise.

`containedNodeTypes()` → `tuple` of `str`

Return a tuple of all NodeType names of the contents of an HDA.

Return a tuple of all NodeType names of the contents of an HDA.

`childTypeCategory()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") or `None`

Return the NodeTypeCategory for this NodeType’s children, or `None` if
this NodeType doesn’t allow children.

Return the NodeTypeCategory for this NodeType’s children, or None if
this NodeType doesn’t allow children.

`embeddedHelp()` → `str`

Return the help text embedded in this node type. Return an empty string
if no embedded help exists.

The embedded help is searched for in two different places in the following
order:

- If an HDK node, the text given by its `OP_Operator::getHDKHelp()` override
- If an HDA node, the corresponding result of hou.HDADefinition.embeddedHelp()

Return the help text embedded in this node type.

`helpUrl()` → `str`

Return the URL where the node type stores the documentation, e.g., a file
name or an HDA section path. May return an empty string if node type
does not know where the documentation is.

Return the URL where the node type stores the documentation, e.g., a file
name or an HDA section path.

`defaultHelpUrl()` → `str`

Return a generic URL that the help system will try to resolve to
the actual location that stores the node type documentation.
The generic URL is in the form “operator:table/optypename” and may include
additional information such as a namespace or a version.

Return a generic URL that the help system will try to resolve to
the actual location that stores the node type documentation.

`defaultColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set.

Return the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set.

`setDefaultColor(color)`

Set the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set.
Pass None as the `color` parameter to remove the type-specific default.

Set the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set.

`defaultShape()` → `str`

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.

`setDefaultShape(shape)`

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.
Pass None as the `shape` parameter to remove the type-specific default.

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node.

---

# hou.colorType

_Kind: unknown_



[hou](index.html)

# hou.colorType module

Enumeration of color spaces.

## Values 

`hou.colorType.RGB`

The [red green blue](http://en.wikipedia.org/wiki/RGB_color_model) color model.

`hou.colorType.HSV`

The [hue saturation value](http://en.wikipedia.org/wiki/HSL_and_HSV) color model.

`hou.colorType.HSL`

The [hue saturation lightness](http://en.wikipedia.org/wiki/HSL_and_HSV) color model.

`hou.colorType.LAB`

The [CIE L\* a\* b\*](http://en.wikipedia.org/wiki/Lab_color_space) color space model.

`hou.colorType.XYZ`

The [CIE XYZ](http://en.wikipedia.org/wiki/CIE_1931_color_space) color space model.

---

# hou.compressionType

_Kind: unknown_



[hou](index.html)

# hou.compressionType module

Enumeration of compression types.

## Values 

`hou.compressionType.Gzip`

Compress using Gzip.

`hou.compressionType.Blosc`

Compress using Blosc.

`hou.compressionType.NoCompression`

Do not compress.

---

# hou.hipExtension()

_Kind: unknown_



[hou](index.html)

# hou.hipExtension HOM function

Returns the hip extension based on the license category.

`hipExtension(license_category: hou.licenseCategoryType)` → `str`

`license_category`

The license category to convert to the corresponding hip extension.
For example, `hou.licenseCategoryType.Commercial` hip extension is `.hip`.

|  |  |
| --- | --- |
| See also | - [hou.licenseCategory()](licenseCategory.html) - [hou.licenseCategoryType](licenseCategoryType.html) |

---

# hou.rampBasis

_Kind: unknown_



[hou](index.html)

# hou.rampBasis module

Enumeration of ramp interpolation types.

These interpolation types specify how Houdini interpolates between keyframed
values in a [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0."). See [hou.Ramp.basis](Ramp.html#basis) and
[hou.Ramp.\_\_init\_\_](Ramp.html#__init__) for more information about how to get and set ramp
interpolation types.

## Values 

`hou.rampBasis.Linear`

Does a linear (straight line) interpolation between keys.

`hou.rampBasis.Constant`

Holds the value constant until the next key.

`hou.rampBasis.CatmullRom`

Interpolates smoothly between the keys.
See [Catmull-Rom\_spline](http://en.wikipedia.org/wiki/Catmull-Rom_spline).

`hou.rampBasis.MonotoneCubic`

Another smooth interpolation that ensures that there is no overshoot.
For example, if a key’s value is smaller than the values in the adjacent
keys, this type ensures that the interpolated value is never less than
the key’s value.

`hou.rampBasis.Bezier`

Cubic Bezier curve that interpolates every third control point and uses the
other points to shape the curve.
See [Bezier curve](http://en.wikipedia.org/wiki/Bezier_curve).

`hou.rampBasis.BSpline`

Cubic curve where the control points influence the shape of the curve
locally (that is, they influence only a section of the curve).
See [B-Spline](http://en.wikipedia.org/wiki/B-spline).

`hou.rampBasis.Hermite`

Cubic Hermite curve that interpolates the odd control points, while even
control points control the tangent at the previous interpolation
point.
See [Hermite spline](http://en.wikipedia.org/wiki/Cubic_Hermite_spline).

---

# hou.rampParmType

_Kind: unknown_



[hou](index.html)

# hou.rampParmType module

Enumeration of ramp types.

## Values 

`hou.rampParmType.Color`

`hou.rampParmType.Float`

|  |  |
| --- | --- |
| See also | - [hou.RampParmTemplate](RampParmTemplate.html) |

---

# hou.text

_Kind: unknown_



[hou](index.html)

# hou.text module

Module containing Houdini-specific string manipulation methods.

## Functions 

`compareVersionString(str1, str2)` → `int`

Compares two version strings which have numbered components separated by
dots (eg “X.Y.Z”). Assumes the components are ordered from most to least
significant in left to right order.

Returns a negative `int` when version `str1` is less than version `str2`,
a positive `int` when version `str1` is greater than `str2`, and `0`
when `str1` is an equivalent version to `str2`.

```
>>> hou.text.compareVersionString('1.0', '2.0')
-1
>>> hou.text.compareVersionString('2.0', '1.0.0')
1
>>> hou.text.compareVersionString('1', '1.0.0.0')
0
```

Compares two version strings which have numbered components separated by
dots (eg X.Y.Z).

`decode(str) -> str`

Houdini VEX variable names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number.
Arbitrary strings can be passed through the `encode` method to generate a
string that obeys these restriction. This method takes one of these
encoded strings, and returns the original string. A string that has not
been encoded will be returned unmodified.

```
>>> hou.text.decode('xn__foobar_rla')
'foo:bar'
>>> hou.text.decode('safe_name')
'safe_name'
```

Houdini VEX variable names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number.

`encode(str) -> str`

Houdini VEX variable names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number. This
method takes any string, and encodes it into a string that obeys these
restrictions. The original string can be recovered using the `decode`
method. A string that already obeys the rules is returned unmodified.

One exception to this rule is that a string starting with `xn__` will be
encoded even if it is already a valid attribute name. This is because
`xn__` is the prefix used to identify an encoded string. In this case, an
additional `xn__` prefix will be added. This means a string can be encoded
any number of times, then decoded the same number of times to always
return to the original string, regardless of its contents.

```
>>> hou.text.encode('foo:bar')
'xn__foobar_rla'
>>> hou.text.encode('safe_name')
'safe_name'
```

Houdini VEX variable names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number.

`decodeAttrib(str) -> str`

Houdini geometry attributes and group names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number.
Arbitrary strings can be passed through the `encodeAttrib` method to
generate a string that obeys these restriction. This method takes one of
these encoded strings, and returns the original string. A string that has
not been encoded will be returned unmodified.

```
>>> hou.text.decodeAttrib('xn__foobar_rla')
'foo:bar'
>>> hou.text.decodeAttrib('safe_name')
'safe_name'
```

Houdini geometry attributes and group names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number.

`encodeAttrib(str) -> str`

Houdini geometry attributes and group names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number. This
method takes any string, and encodes it into a string that obeys these
restrictions. The original string can be recovered using the `decodeAttrib`
method. A string that already obeys the rules is returned unmodified.

One exception to this rule is that a string starting with `xn__` will be
encoded even if it is already a valid attribute name. This is because
`xn__` is the prefix used to identify an encoded string. In this case, an
additional `xn__` prefix will be added. This means a string can be encoded
any number of times, then decoded the same number of times to always
return to the original string, regardless of its contents.

```
>>> hou.text.encodeAttrib('foo:bar')
'xn__foobar_rla'
>>> hou.text.encodeAttrib('safe_name')
'safe_name'
```

Houdini geometry attributes and group names are only allowed to contain
letters, numbers, and underscores, and must not begin with a number.

`decodeParm(str) -> str`

Houdini parameter names are only allowed to contain letters, numbers, hash
characters (for multiparms), and underscores, and must not begin with a
number. Arbitrary strings can be passed through the `encodeParm` method
to generate a string that obeys these restriction. This method takes one
of these encoded strings, and returns the original string. A string that
has not been encoded will be returned unmodified.

```
>>> hou.text.decodeParm('xn__foobar_rla')
'foo:bar'
>>> hou.text.decodeParm('safe_name')
'safe_name'
```

Houdini parameter names are only allowed to contain letters, numbers, hash
characters (for multiparms), and underscores, and must not begin with a
number.

`encodeParm(str) -> str`

Houdini parameter names are only allowed to contain letters, numbers, hash
characters (for multiparms), and underscores, and must not begin with a
number. This method takes any string, and encodes it into a string that
obeys these restrictions. The original string can be recovered using the
`decodeParm` method. A string that already obeys the rules is returned
unmodified.

One exception to this rule is that a string starting with `xn__` will be
encoded even if it is already a valid attribute name. This is because
`xn__` is the prefix used to identify an encoded string. In this case, an
additional `xn__` prefix will be added. This means a string can be encoded
any number of times, then decoded the same number of times to always
return to the original string, regardless of its contents.

```
>>> hou.text.encodeParm('foo:bar')
'xn__foobar_rla'
>>> hou.text.encodeParm('safe_name')
'safe_name'
```

Houdini parameter names are only allowed to contain letters, numbers, hash
characters (for multiparms), and underscores, and must not begin with a
number.

`expandString(str, expand_tilde=True) -> str`

Expands global variables in the expression. For example, when Houdini is at
frame 10:

```
>>> hou.text.expandStringAtFrame('$F')
'10'
```

Also expands HScript expressions in backticks, such as the channel
reference in this example. This returns the value of the translate X
parameter for `geo1`  at the current frame as a string:

```
hou.text.expandStringAtFrame('`ch("/obj/geo1/tx")`')
```

The `expand_tilde` parameter can be set to `False` to prevent the
expansion of `~` to your home directory path.

This function evaluates the string as if it were the contents of a
non-animated text parameter. To evaluate a straight HScript expression
(without needing backticks), use [hou.hscriptExpression()](hscriptExpression.html "Evaluate an Hscript expression.").

Raises `hou.OperationFailed` exception if the first argument is `None`.

```
>>> hou.text.expandString("$HIP/file.geo")
'/dir/containing/hip/file/file.geo'
>>> hou.text.expandString("file`$F+1`.pic")
'file2.pic'
```

Expands global variables in the expression.

`expandStringAtFrame(str, frame_number, expand_tilde=True) -> str`

Expands global variables in the expression. For example:

```
>>> hou.text.expandStringAtFrame('$F', 10)
'10'
```

Also expands HScript expressions in back-ticks, such as the channel
reference in this example. This returns the value of the translate X
parameter for geo1 at the current frame as a string:

```
hou.text.expandStringAtFrame('`ch("/obj/geo1/tx")`', hou.frame())
```

The `expand_tilde` parameter can be set to `False` to prevent the
expansion of `~` to your home directory path.

This function evaluates the string as if it were the contents of a
non-animated text parameter. To evaluate a straight HScript expression
(without needing back-ticks), use [hou.hscriptExpression()](hscriptExpression.html "Evaluate an Hscript expression.").

Raises `hou.OperationFailed` exception if the first argument is `None`.

Expands global variables in the expression.

`expandHuskFilePath(str, frame_start = 1.0, frame_inc = 1.0, frame_idx = 0) -> str`

Expands global variables in the expression using the same formatting
supported by `husk` to evaluate time varying file paths. The current
frame number used for substitutions is calculated as
`frame_start + (frame_inc * frame_idx)`.

```
>>> hou.text.expandHuskFilePath('~/renders/output.<F4>.exr', 1, 1, 0)
'D:/cygwin/home/mtucker/renders/output.0001.exr'
```

Unlike the other string expansion functions, this method does not expand
hscript expressions enclosed in backticks, because husk does not support
this capability.

Returns an empty string if the first argument is `None`.

Expands global variables in the expression using the same formatting
supported by husk to evaluate time varying file paths.

`incrementNumberedString(str) -> str`

If the string ends with a number, that number is incremented, and the
resulting new string is returned. If the string does not end with a
number, a number is appended to the string. This is the algorithm used by
Houdini to generate uniquely named child nodes inside a network.

```
>>> hou.text.incrementNumberedString('name1')
'name2'
>>> hou.text.incrementNumberedString('name199')
'name200'
>>> hou.text.incrementNumberedString('name')
'name2'
>>> hou.text.incrementNumberedString('')
'2'
```

If the string ends with a number, that number is incremented, and the
resulting new string is returned.

`alphaNumeric(str) -> str`

Return a string that consists of only numbers, letters, and underscores.
Any other character in the string is replaced with an underscore.
This provides an easy way to create strings that are safe for use as file names, and almost safe to use as node or variable names (variable names usually have the additional condition that they are not allowed to start with a number).
[hou.text.variableName](text.html#variableName) can be used to produce a valid variable name.

Unlike the `encode` method, the original string cannot be recovered from the result of this method.
However the results of this method are more easily human readable than the result of an `encode` operation.

Return a string that consists of only numbers, letters, and underscores.

`variableName(str, safe_chars="") -> str`

Returns a string that is valid to use as a variable or node name.
This behaves the same as [hou.text.alphaNumeric](text.html#alphaNumeric), but also adds an underscore at the beginning of strings that begin with a number.
The optional `safe_chars` argument specifies a string with any extra characters that should not be converted to underscores.

```
>>> hou.text.variableName('foo:bar')
'foo_bar'
>>> hou.text.variableName('123')
'_123'
>>> hou.text.variableName('foo:?bar', safe_chars=":")
'foo:_bar'
```

Returns a string that is valid to use as a variable or node name.

`abspath(path, base_path = None) -> str`

Returns the supplied path converted to an absolute path. Relative paths
are treated as relative to the directory specified by `base_path`. If the
supplied path is already absolute, the path is returned unchanged. If the
`base_path` is not provided, Houdini’s current working directory is used
for this value. The file does not need to exist.

Returns the supplied path converted to an absolute path.

`relpath(path, base_path = None) -> str`

Returns the supplied path converted to a relative path, expressed as
relative to the directory specified by `base_path`. If the `base_path` is
not provided, Houdini’s current working directory is used for this value.
The file does not need to exist.

Returns the supplied path converted to a relative path, expressed as
relative to the directory specified by base\_path.

`normpath(path) -> str`

Returns a normalized version of the supplied path. This means that all
path separators are expressed as forward slashes (even on Windows). Any
redundant slashes are replaced by a single slash. And any relative path
components appearing in the middle of the path are collapsed.

```
>>> hou.text.normpath('http://foo/bar/..//something')
'http://foo/something'
>>> hou.text.normpath('\\foo\\bar\\something\\')
'/foo/bar/something'
>>> hou.text.normpath('../../foo/../bar/../something')
'../../something'
```

Returns a normalized version of the supplied path.

`collapseCommonVars(path, vars = ['$HIP', '$JOB']) -> str`

Tests if the `path` starts with the expanded form of any variable passed
in through the provided `vars` list. If it does, that prefix is replaced
with the corresponding unexpanded variable. For example, if `$HIP` is
`/home/user/hips`, and `path` is `/home/user/hips/file.hip`, the
returned string will be `$HIP/file.hip`.

Tests if the path starts with the expanded form of any variable passed
in through the provided vars list.

`oclExtractBindings(code)` → `tuple` of `dict`

Parses provided OpenCL code for @BIND commands and returns the set
of bindings specified.

Parses provided OpenCL code for @BIND commands and returns the set
of bindings specified.

`patternMatch(pattern_string, input_string, ignore_case = False, path_match = False) -> bool`

This function is case-sensitive. Set `ignore_case` to True for case-insensitive
pattern matching.

This function does not treat path separator characters specially. Set
`path_match` to True for path-aware matching, where the multi-level
wildcard () is required to cover multiple path components.

Returns 1 if any patterns in the pattern string matches the input string, or 0
if no patterns match.

In order to match, a pattern must match the input string from beginning to
end. Use wildcards (\*) to match substrings, e.g.

```
>>> hou.patternMatch("bar", "foobarbaz")
False
>>> hou.patternMatch("*bar*", "foobarbaz")
True
```

pattern is a space-separated list of one or more patterns. This can cause unintuitive behavior of this function. For example:

```
>>> hou.patternMatch("foo bar", "foo bar")
False
```

…will return 0, because the first argument consists of two patterns, foo and bar, and neither of those patterns match foo bar (since the pattern must match from beginning to end).

Similarly,

```
>>> hou.patternMatch("foo bar", "foo")
True
```

…will return 1, because the string matches the first of the two arguments in the pattern (foo and bar).

```
>>> hou.patternMatch("/foo/*", "/foo/bar/blah", path_match = True)
False
```

…will return 0, because the wildcard only matches against the first path
component (/bar), leaving the last path component (/blah) unmatched.

```
>>> hou.patternMatch("/foo/**", "/foo/bar/blah", path_match = True)
True
```

…will return 1, because the multi-level wildcard will matches against any
number of path components.

This function is case-sensitive.

`patternRename(input_string, pattern_find, pattern_replace) -> str`

This function finds the pattern given in pattern\_find and replaces any occurrences with the pattern given in pattern\_replace.
For example:

```
>>> hou.patternRename("foo_bar_baz", "*bar*", "*blah*")
foo_blah_baz
>>> hou.patternRename("left_hand_01", "left*", "right*")
right_hand_01
```

This function finds the pattern given in pattern\_find and replaces any occurrences with the pattern given in pattern\_replace.

---
