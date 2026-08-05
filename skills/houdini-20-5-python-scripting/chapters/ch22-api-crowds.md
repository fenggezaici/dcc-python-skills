# Crowds

# hou.Agent

_Kind: unknown_



[hou](index.html)

# hou.Agent class

An agent primitive.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - [hou.PackedPrim](PackedPrim.html)  - **hou.Agent** |

See [Crowd Agents](../../crowds/agents.html "About agents, the moving actors that make up a crowd simulation.") for more information.

## Methods 

`channelValue(channel_index)` → `float`

Returns the current value of an agent primitive’s channel.

`channel_index`

Index of a channel in the agent’s rig.

Returns the current value of an agent primitive’s channel.

`clipCatalog()` → `tuple` of [hou.AgentClip](AgentClip.html "An agent’s animation clip.")

Returns all of the animation clips that are available. This is equivalent to `definition().clips()`.

Returns all of the animation clips that are available.

`clips()` → `tuple` of [hou.AgentClip](AgentClip.html "An agent’s animation clip.")

Returns the agent’s current animation clips.

Returns the agent’s current animation clips.

`clipTimes()` → `tuple` of `float`

Returns the current times for the agent’s animation clips.

Returns the current times for the agent’s animation clips.

`clipWeights()` → `tuple` of `float`

Returns the blend weights for the agent’s animation clips.

Returns the blend weights for the agent’s animation clips.

`collisionLayer()` → [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

This method is deprecated in favor of [hou.Agent.collisionLayers](Agent.html#collisionLayers).

Returns the current collision layer of the agent.
If there are multiple current collision layers, only the first layer will be returned.

This method is deprecated in favor of hou.Agent.collisionLayers.

`collisionLayers()` → `tuple` of [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

Returns the agent’s current collision layers.

Returns the agent’s current collision layers.

`currentLayer()` → [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

This method is deprecated in favor of [hou.Agent.currentLayers](Agent.html#currentLayers).

Returns the current display layer of the agent.
If there are multiple current display layers, only the first layer will be returned.

This method is deprecated in favor of hou.Agent.currentLayers.

`currentLayers()` → `tuple` of [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

Returns the agent’s current display layers.

Returns the agent’s current display layers.

`definition()` → [hou.AgentDefinition](AgentDefinition.html "The shared data for an agent primitive.")

Returns the shared agent definition.

Returns the shared agent definition.

`layers()` → `tuple` of [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

Returns all of the layers that are available. This is equivalent to `definition().layers()`.

Returns all of the layers that are available.

`localTransform(transform)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the current local space transform of an agent primitive’s bone.

`transform`

Index of a transform in the agent’s rig.

Returns the current local space transform of an agent primitive’s bone.

`rig()` → [hou.AgentRig](AgentRig.html "The rig of an agent primitive.")

Returns the agent’s rig. This is equivalent to `definition().rig()`.

Returns the agent’s rig.

`setChannelValue(value, channel_index)`

Set the current value of an agent primitive’s channel.

`value`

A `float` value for the channel.

`channel_index`

Index of a channel in the agent’s rig.

Set the current value of an agent primitive’s channel.

`setClips(clips)`

Sets the agent’s current animation clips.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`clips`

A [hou.AgentClip](AgentClip.html "An agent’s animation clip.") sequence.

Sets the agent’s current animation clips.

`setClipTimes(times)`

Sets the current times for the agent’s animation clips.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`times`

A `float` sequence.

Sets the current times for the agent’s animation clips.

`setClipWeights(weights)`

Sets the blend weights for the agent’s animation clips.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`weights`

A `float` sequence.

Sets the blend weights for the agent’s animation clips.

`setCurrentLayer(layer)`

This method is deprecated in favor of [hou.Agent.setCurrentLayers](Agent.html#setCurrentLayers).

Sets the agent’s current display layer.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`layer`

A [hou.AgentLayer](AgentLayer.html "An agent’s layer.").

This method is deprecated in favor of hou.Agent.setCurrentLayers.

`setCurrentLayers(layers)`

Sets the agent’s current display layers.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`layers`

A [hou.AgentLayer](AgentLayer.html "An agent’s layer.") sequence.

Sets the agent’s current display layers.

`setCollisionLayer(layer)`

This method is deprecated in favor of [hou.Agent.setCollisionLayers](Agent.html#setCollisionLayers).

Sets the agent’s current collision layer.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`layer`

A [hou.AgentLayer](AgentLayer.html "An agent’s layer.").

This method is deprecated in favor of hou.Agent.setCollisionLayers.

`setCollisionLayers(layers)`

Sets the agent’s current collision layers.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`layers`

A [hou.AgentLayer](AgentLayer.html "An agent’s layer.") sequence.

Sets the agent’s current collision layers.

`setDefinition(definition)`

Changes the agent’s definition.
If the new definition’s rig has a different number of transforms, the agent’s current transforms will be reset.
The agent’s current clips will be reset if the new definition does not contain clips with the same names.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`definition`

A [hou.AgentDefinition](AgentDefinition.html "The shared data for an agent primitive.").

Changes the agent’s definition.

`setLocalTransform(xform, index)`

Sets the current local space transform of an agent primitive’s bone.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

`index`

Index of a transform in the agent’s rig.

Sets the current local space transform of an agent primitive’s bone.

`setWorldTransform(xform, index)`

Sets the current world space transform of an agent primitive’s bone.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

`index`

Index of a transform in the agent’s rig.

Sets the current world space transform of an agent primitive’s bone.

`shapeLibrary()` → [hou.AgentShapeLibrary](AgentShapeLibrary.html "The shape library of an agent primitive.")

Returns the agent’s shape library. This is equivalent to `definition().shapeLibrary()`.

Returns the agent’s shape library.

`worldTransform(transform)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the current world space transform of an agent primitive’s bone.

`transform`

Index of a transform in the agent’s rig.

Returns the current world space transform of an agent primitive’s bone.

## Methods from [hou.Prim](Prim.html) 

`attribValue(name_or_attrib)` → `int`, `float`, `str`, `tuple` or `dict`

Return the value stored in this primitive for a particular attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object.

Looking an attribute value using a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object is slightly
faster than looking it up by name. When looking up attribute values inside
a loop, look up the [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object outside the loop, and pass it
into this method.

When looking up the attribute values of all primitives, it is faster to
call [hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues) or
[hou.Geometry.primFloatAttribValuesAsString](Geometry.html#primFloatAttribValuesAsString) than to call this method
for each primitive in the geometry.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name.

Return the value stored in this primitive for a particular attribute.

`floatAttribValue(attrib)` → `float`

Return the primitive attribute value for a particular floating point
attribute. The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")
object.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or the attribute is not float of size 1.

In most cases, you’ll just use [hou.Prim.attribValue](Prim.html#attribValue) to access
attribute values. Houdini uses this method internally to implement
attribValue.

Return the primitive attribute value for a particular floating point
attribute.

`floatListAttribValue(name_or_attrib)` → `tuple` of `float`

Return the primitive attribute value for a particular floating point
attribute. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The return value is a tuple of floats.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned.

See also [hou.Prim.attribValue](Prim.html#attribValue).

Return the primitive attribute value for a particular floating point
attribute.

`intAttribValue(name_or_attrib)` → `int`

Return the primitive attribute value for a particular integer
attribute of size 1. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See [hou.Point.floatAttribValue](Point.html#floatAttribValue) for more
information.

Return the primitive attribute value for a particular integer
attribute of size 1.

`intListAttribValue(name_or_attrib)` → `tuple` of `int`

Return the primitive attribute value for a particular integer attribute.
The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of ints. See [hou.Prim.floatListAttribValue](Prim.html#floatListAttribValue)
for more information.

Return the primitive attribute value for a particular integer attribute.

`stringAttribValue(name_or_attrib)` → `str`

Return the primitive attribute value for a particular string attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Prim.floatAttribValue](Prim.html#floatAttribValue) for more information.

Return the primitive attribute value for a particular string attribute.

`stringListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the primitive attribute value for a particular string attribute.
The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of strings.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned.

See also [hou.Prim.attribValue](Prim.html#attribValue).

Return the primitive attribute value for a particular string attribute.

`dictAttribValue(name_or_attrib)` → `dict`

Return the primitive attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Prim.floatAttribValue](Prim.html#floatAttribValue) for more information.

Return the primitive attribute value for a particular dictionary attribute.

`dictListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the primitive attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of dictionaries.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned. See
[hou.Prim.floatAttribValue](Prim.html#floatAttribValue) for more information.

Return the primitive attribute value for a particular dictionary attribute.

`setAttribValue(name_or_attrib, attrib_value)`

Store an attribute value in this primitive. The attribute may be specified
by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, and must be an existing primitive
attribute in the geometry. You would typically call this method from the
code of a Python-defined SOP.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or if the attribute’s data type does not match the value passed in. If the
attribute’s size is more than 1, the attribute value must be a sequence of
integers/floats, and the size of the sequence must match the attribute’s
size.

If the attribute is an array, the seqeunce must be a flat array,
not an array of tuples. If the attribute is float, ensure the
python objects are float, and not integer (1.0, not 1).

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

```
# Create a float primitive attribute of size 3 named "Cd", and assign
# each primitive a unique color.  This code will work from inside a Python
# SOP, but not from the Python shell.
geo = hou.pwd().geometry()
color_attrib = geo.addAttrib(hou.attribType.Prim, "Cd", (1.0, 1.0, 1.0))
num_prims = len(geo.prims())
color = hou.Color()
for prim in geo.prims():
    fraction = float(prim.number()) / num_prims
    # Give each primitive a different hue, but full saturation and value.
    # Store the RGB value in the attribute.
    color.setHSV((fraction * 255, 1, 1))
    prim.setAttribValue(color_attrib, color.rgb())
```

Store an attribute value in this primitive.

`attribType()` → [hou.attribType](attribType.html "Enumeration of geometry attribute types.") enum value

Return the enumerated value [hou.attribType.Prim](attribType.html#Prim). Points, primitives,
vertices, and geometry support the same set of methods for querying
their attributes, and this method is one of them.

See also:

- [hou.Point.attribType](Point.html#attribType)
- [hou.Vertex.attribType](Vertex.html#attribType)
- [hou.Geometry.attribType](Geometry.html#attribType)
- [hou.attribType](attribType.html "Enumeration of geometry attribute types.")

Return the enumerated value hou.attribType.Prim.

`intrinsicValueDict()` → `dict` of `str` to `value`

Returns a dictionary mapping intrinsic names to their values.

Returns a dictionary mapping intrinsic names to their values.

`intrinsicValue(intrinsic_name)` → `int`, `float`, `str`, or `tuple`

Gets the value of an “intrinsic”, often computed, value of the primitive, such as `bounds`, `measuredarea`, `vertexcount`, and so on.

Most intrinsic values are computed, such as `measuredarea`, however a few are writeable with [hou.Prim.setIntrinsicValue](Prim.html#setIntrinsicValue).
For example, sphere primitives have a transform matrix as part of their definition.

You can also view these values in the user interface using the [geometry spreadsheet](../../ref/panes/geosheet.html).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the given intrinsic name does not exist.
You can get a list of the available intrinsic value names with [hou.Prim.intrinsicNames](Prim.html#intrinsicNames).
Different primitive types will have different intrinsic values available.

Bounding box intrinsic values like `bounds` or `packedbounds` are returned
in (xmin, xmax, ymin, ymax, zmin, zmax) order.

Gets the value of an intrinsic, often computed, value of the primitive, such as bounds, measuredarea, vertexcount, and so on.

`intrinsicNames()` → `tuple` of `str`

Returns a tuple of strings representing the intrinsic values available for this primitive.
Different primitive types will have different intrinsic values available.
You can then get or set the value using [hou.Prim.intrinsicValue](Prim.html#intrinsicValue) and/or [hou.Prim.setIntrinsicValue](Prim.html#setIntrinsicValue).

Returns a tuple of strings representing the intrinsic values available for this primitive.

`setIntrinsicValue(intrinsic_name, value)`

Some “intrinsic” values can be modified.
For example, you change the internal size and rotation (transform) of a sphere primitive by passing a 9 float tuple representing the transform to [hou.Prim.setIntrinsicValue](Prim.html#setIntrinsicValue).
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the intrinsic is not writeable or does not accept the passed value, or if the given intrinsic name does not exist.

Some intrinsic values can be modified.

`intrinsicReadOnly(intrinsic_name)` → `bool`

Returns whether the intrinsic is read-only or can be modified with [hou.Prim.setIntrinsicValue](Prim.html#setIntrinsicValue).

Returns whether the intrinsic is read-only or can be modified with hou.Prim.setIntrinsicValue.

`intrinsicSize(intrinsic_name)` → `int`

Returns the intrinsic value’s tuple size.

Returns the intrinsic value’s tuple size.

`positionAtInterior(u, v, w=0.0)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given normalized (i.e. from 0 to 1) u, v, w values, return the interior
position of the primitive at that parametric location.

Use [hou.Face.positionAt](Face.html#positionAt) for querying positions along the perimeter.

Given normalized (i.e.

`attribValueAtInterior(attrib_or_name, u, v, w=0.0)` → `int`, `float`, `str` or `tuple`

Return an attribute value at the normalized u, v, w parametric position in
the interior of the primitive.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute is not a point or vertex
attribute. If you want a primitive attribute value, it doesn’t vary across
the surface, so use [hou.Prim.attribValue](Prim.html#attribValue).

If the attribute name is “N” the primitive’s intrinsic normal is
evaluated, not the value from any point or primitive attributes.

Use [hou.Face.attribValueAt](Face.html#attribValueAt) for querying attributes along the
perimeter.

Return an attribute value at the normalized u, v, w parametric position in
the interior of the primitive.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing this primitive.

Return the hou.Geometry object containing this primitive.

`number()` → `int`

Return the number of this primitive. Primitives are numbered sequentially
starting from 0, and the primitives returned by [hou.Geometry.prims](Geometry.html#prims)
are in order by their number.

Return the number of this primitive.

`type()` → [hou.primType](primType.html "Enumeration of primitive types.") enum value

Return a [hou.primType](primType.html "Enumeration of primitive types.") value containing the type of this primitive
(e.g. polygon, NURBS curve, metaball, etc).

Return a hou.primType value containing the type of this primitive
(e.g.

`vertices()` → generator of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Return a sequence of the vertices contained in this primitive.

If the primitive is a face (e.g. a polygon or NURBS curve), the result
corresponds to the order of the vertices in that face. If it is a surface
(e.g. a NURBS mesh), however, the primitive has a 2D array of vertices, and
this method returns all vertices in the 2D array, ordered by the rows.

See [hou.Surface.vertex](Surface.html#vertex) for more information about the relationship
between the 2D vertex array and the sequential vertex index, and for more
ways to access the vertices in a surface.

Return a sequence of the vertices contained in this primitive.

`numVertices()` → `int`

A shortcut for `len(self.vertices())`. You probably don’t need to call
this method.

A shortcut for len(self.vertices()).

`points()` → list of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Shortcut for getting all the points of a primitive without iterating through
each vertex.

Shortcut for getting all the points of a primitive without iterating through
each vertex.

`boundingBox()` → [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.")

Return an axis-aligned 3D bounding box that is sized and positioned to be
large enough to hold this primitive.

Return an axis-aligned 3D bounding box that is sized and positioned to be
large enough to hold this primitive.

`nearestToPosition(pos3)`

Given a sequence of three floats containing a position, find the location
on this primitive that is closest to that position. Returns a tuple
containing the u value on this primitive, the v value on this primitive,
and the distance to this primitive.

NOTE: The returned UVs are in real coordinates, use the primuvConvert
to switch to unit coordinates to match VEX’s xyzdist.

Given a sequence of three floats containing a position, find the location
on this primitive that is closest to that position.

`primuvConvert(uv, mode, tol)`

Given a 2D uv coordinate, compute the location in a different coordinate system.
The tol argument is optional.
See the primuvconvert VEX function for the different valid modes.

Given a 2D uv coordinate, compute the location in a different coordinate system.

`primuConvert(u, mode, tol)`

Given a 1D u coordinate, compute the location in a different coordinate system.
The tol argument is optional.
See the primuvconvert VEX function for the different valid modes.

Given a 1D u coordinate, compute the location in a different coordinate system.

`groups()` → `tuple` of [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.")

Return a tuple of the primitive groups that contain this primitive.

Return a tuple of the primitive groups that contain this primitive.

## Methods from [hou.PackedPrim](PackedPrim.html) 

`transform()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Returns the local 3×3 transform associated with this primitive.
The transform doesn’t include the local point transform
or any transforms inside the primitive
(for example, transforms inside an Alembic file).

Returns the local 3×3 transform associated with this primitive.

`fullTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the full 4×4 transform for this primitive’s geometry.
This includes translations due to points
and any transforms inside the primitive
(for example, transforms inside an Alembic file).

Returns the full 4×4 transform for this primitive’s geometry.

`setTransform(m4)`

Sets this primitive’s local transform.
This sets the local 3×3 transform *and* the translation of the point.
This does not affect any transforms inside the primitive
(for example, transforms inside an Alembic file).

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

`m4`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") object containing the full transform.

Sets this primitive’s local transform.

`vertex(index)`

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

---

# hou.AgentClip

_Kind: unknown_



[hou](index.html)

# hou.AgentClip class

An agent’s animation clip.

See [Crowd Animation Clips](../../crowds/agents.html#clip) for more information.

## Methods 

`__init__(name, filename, rig, keep_external_ref = True, delay_load = False)`

Creates a new agent clip by loading it from the specified `.bclip` or `.clip` file.

The channels within the clip should be of the form `transform_name:channel_name`, where `transform_name` is a string matching the values returned by [hou.AgentRig.transformName](AgentRig.html#transformName) and `channel_name` is one of `tx`, `ty`, `tz`, `rx`, `ry`, `rz`, `sx`, `sy`, or `sz`.
The channels starting with `t` denote translation, `r` denote rotation, and `s` denote scale.
The resulting transforms will be treated as local transforms and can be read via [hou.AgentClip.sampleLocal](AgentClip.html#sampleLocal) (i.e. they are relative to the corresponding parent transform in the agent’s skeleton).
Any other channels can be read via [hou.AgentClip.sample](AgentClip.html#sample).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

`name`

A name for the new clip, such as `walk`.

`filename`

A path to a clip file.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the clip will be associated with.
The rig is used, for example, when converting transforms from local space to world space.

`keep_external_ref`

A `bool` indicating whether the external reference should be maintained when the agent is saved to a geometry file.
If the reference is maintained, then the clip file needs to be available when the saved geometry is used (only the path to the clip is saved in the geometry file).
Otherwise, a copy of the clip will be inlined when saving out the geometry so that the original clip is no longer needed.

`delay_load`

If `keep_external_ref` is `True`, specifies whether to delay loading the clip from disk until the clip’s data is queried.
This can improve loading times and memory usage if some clips are unused, but any load errors will not be immediately reported.

Creates a new agent clip by loading it from the specified .bclip or .clip file.

`__init__(name, chop, rig, frame = hou.frame())`

Creates a new agent clip from a CHOP in the scene.

`name`

A name for the new clip, such as `walk`.

`chop`

A [hou.ChopNode](ChopNode.html "Class representing a CHOP node.") to load the clip from.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the clip will be associated with.
The rig is used, for example, when converting transforms from local space to world space.

`frame`

Specifies the frame to cook the CHOP node at.

Creates a new agent clip from a CHOP in the scene.

`__init__(name, rig, sample_count)`

Creates an empty (and modifiable) agent clip with the specified number of samples.
The samples are initialized to identity transforms.

`name`

A name for the new clip, such as `walk`.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the clip will be associated with.
The rig is used, for example, when converting transforms from local space to world space.

`sample_count`

The number of samples that the clip will have.

Creates an empty (and modifiable) agent clip with the specified number of samples.

`__init__(clip, rig, name = "")`

Creates a copy of an existing agent clip.
The source clip may reference a different rig - in this case, identity transforms will be filled in for any new joints in the rig.

`clip`

A [hou.AgentClip](AgentClip.html "An agent’s animation clip.") to copy the clip from.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the clip will be associated with.
The rig is used, for example, when converting transforms from local space to world space.

`name`

A name for the new clip, such as `walk`. If this parameter is not specified, the source clip’s name will be used.

Creates a copy of an existing agent clip.

`__init__(name, stage, prim_path, rig)`

Creates a new agent clip from a USD primitive.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the clip could not be loaded.

`name`

A name for the new clip, such as `walk`.

`stage`

The USD stage to load the clip from.
For example, this could be the [output stage](LopNode.html#stage) from a LOP node.

`prim_path`

A path to a `Skeleton` or `SkelRoot` primitive in the stage to load the clip from.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the clip will be associated with.
The rig is used, for example, when converting transforms from local space to world space.

Creates a new agent clip from a USD primitive.

`addChannel(name, samples)`

Creates an additional channel in the clip.
If a channel already exists with the same name, the previous samples will be overwritten.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the clip is not modifiable.

`name`

The name of the channel.

`samples

A `float` sequence containing the channel’s data.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match [hou.AgentClip.sampleCount](AgentClip.html#sampleCount).

Creates an additional channel in the clip.

`allLocalTransformValues()` → `tuple` of `float`

Returns a flat tuple of floats containing the local transforms for all samples.
This data layout can be convenient for manipulating the transforms with other Python libraries.
The number of entries is `16 * rig.transformCount() * clip.sampleCount()`.

Returns a flat tuple of floats containing the local transforms for all samples.

`channelNames()` → `tuple` of `str`

Returns the names of the additional (non-transform) channels in the clip.
These channels can be sampled with [hou.AgentClip.sample](AgentClip.html#sample).

Returns the names of the additional (non-transform) channels in the clip.

`data(binary, worldspace = False)` → `str` for Python 2, `bytes` for Python 3

Returns the clip data in ASCII or binary.

The returned clip data is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

`binary`

Specifies whether the clip data should be saved in ASCII (`.clip`) or binary (`.bclip`) format.

`worldspace`

Specifies whether the transform channels should be saved in local or world space.

Returns the clip data in ASCII or binary.

`extractLocomotion(cog_transform, cog_lookat_transform=-1, convert_inplace=True, project_on_dominant_axis=False)`

Converts the animation to in-place and records the locomotion transform in the `__locomotion__:[srt][xyz]` channels.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the clip is not modifiable.

`cog_transform`

Index of a transform in the agent’s rig that controls the locomotion of the character (i.e. has the translation that moves it forward in space).

`cog_lookat_transform`

Optional index of a transform in the agent’s rig, which is used to extract an overall rotation using the vector from the `cog_transform` to this transform.

`convert_inplace`

Specifies whether to convert the animation to an in-place clip in addition to recording the locomotion transform.

`project_on_dominant_axis`

Projects the locomotion translation along the dominant axis of motion in the XZ plane.
If the clip will be used as an in-place clip in the crowd solver, this can help to maintain hip swaying in the motion.

Converts the animation to in-place and records the locomotion transform in the \_\_locomotion\_\_:[srt][xyz] channels.

`fileName(expanded = False)` → `str`

If the clip is an [external reference](AgentClip.html#isExternalReference), returns the path to the file on disk.

`expanded`

Specifies whether to expand any variables in the path, such as `$HIP`.

If the clip is an external reference, returns the path to the file on disk.

`freeze()` → [hou.AgentClip](AgentClip.html "An agent’s animation clip.")

Creates a modifiable copy of the clip.
The copy will not be marked as an [external reference](AgentClip.html#isExternalReference).

Creates a modifiable copy of the clip.

`isExternalReference()` → `bool`

Returns a `bool` indicating whether the clip [references a file on disk](../../crowds/agents.html#agentdefinition).

Returns a bool indicating whether the clip references a file on disk.

`isLoaded()` → `bool`

If the clip is an [external reference](AgentClip.html#isExternalReference), returns whether the clip’s data has been loaded from disk.

If the clip is an external reference, returns whether the clip’s data has been loaded from disk.

`length()` → `float`

Returns the length (in seconds) of the clip.

Returns the length (in seconds) of the clip.

`loadFromFile()`

Explicitly loads the clip’s data from disk if it is an [external reference](AgentClip.html#isExternalReference) that is [delay loaded](AgentClip.html#isLoaded).
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

Calling any methods that require access to the clip’s data will also cause the clip to be loaded, but this method can be used to report errors immediately.

Explicitly loads the clip’s data from disk if it is an external reference that is delay loaded.

`localTransforms(sample)` → `tuple` of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the local space transforms for the specified sample.
The number of entries matches [hou.AgentRig.transformCount](AgentRig.html#transformCount).

`sample`

Index of a sample in the clip.

Returns the local space transforms for the specified sample.

`name()` → `str`

Returns the name of the clip.

Returns the name of the clip.

`sample(time, channel_name)` → `float`

`time`

The time (in seconds) to evaluate the clip at.

`channel_name`

Name of a channel in the clip. See [hou.AgentClip.channelNames](AgentClip.html#channelNames).

Evaluates the clip at the given time and returns the value of the specified channel.
For sampling the clip’s transforms, use [hou.AgentClip.sampleLocal](AgentClip.html#sampleLocal) or [hou.AgentClip.sampleWorld](AgentClip.html#sampleWorld).

`sampleCount()` → `int`

Returns the number of samples in the clip.

Returns the number of samples in the clip.

`sampleLocal(time, transform)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

`time`

The time (in seconds) to evaluate the clip at.

`transform`

Index of a transform in the agent’s rig.

Evaluates the clip at the given time and returns the local transform.

`sampleRate()` → `float`

Returns the sample rate of the clip.

Returns the sample rate of the clip.

`sampleWorld(time, transform)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

`time`

The time (in seconds) to evaluate the clip at.

`transform`

Index of a transform in the agent’s rig.

Evaluates the clip at the given time and returns the world transform.

`setAllLocalTransformValues(values)`

Edits the local transforms for all samples in the clip from a flat sequence of floats.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the clip is not modifiable.

`values`

A flat tuple of floats containing the local transforms for each sample.
The length and data layout is expected to match [hou.AgentClip.allLocalTransformValues](AgentClip.html#allLocalTransformValues).
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length is invalid.

Edits the local transforms for all samples in the clip from a flat sequence of floats.

`setLocalTransforms(sample, xforms)`

Edits the local transforms for a sample in the clip.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the clip is not modifiable.

`sample`

Index of a sample in the clip.

`xforms`

A sequence of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), with a local space transform for each joint in the rig.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match [hou.AgentRig.transformCount](AgentRig.html#transformCount).

Edits the local transforms for a sample in the clip.

`startTime()` → `float`

Returns the start time of the clip (in seconds).

Returns the start time of the clip (in seconds).

`worldTransforms(sample)` → `tuple` of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the world space transforms for the specified sample.
The number of entries matches [hou.AgentRig.transformCount](AgentRig.html#transformCount).

`sample`

Index of a sample in the clip.

Returns the world space transforms for the specified sample.

---

# hou.AgentDefinition

_Kind: unknown_



[hou](index.html)

# hou.AgentDefinition class

The shared data for an agent primitive.

An agent definition includes a rig, shape library, layers, and clips, and can
be shared between agent primitives. See [Agent Primitives](../../crowds/agents.html "About agents, the moving actors that make up a crowd simulation.") for
more information.

Since an agent definition is shared between copies of an agent primitive (such
as agents in an upstream SOP’s geometry), the definition returned by
[hou.Agent.definition](Agent.html#definition) is read-only. The [hou.AgentDefinition.freeze](AgentDefinition.html#freeze)
method can be used to create a modifiable copy of an agent definition.

## Methods 

`__init__(rig, shapelib)`

Creates a new (and modifiable) agent definition.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the definition should reference.

`shapelib`

The [hou.AgentShapeLibrary](AgentShapeLibrary.html "The shape library of an agent primitive.") that the definition should reference.

Creates a new (and modifiable) agent definition.

`addClip(clip)`

Adds a clip to the agent definition.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the clip is associated with a different rig.

`clip`

A [hou.AgentClip](AgentClip.html "An agent’s animation clip.").

Adds a clip to the agent definition.

`addLayer(layer)`

Adds a layer to the agent definition.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the layer is associated with a different rig or shape library.

`layer`

A [hou.AgentLayer](AgentLayer.html "An agent’s layer.").

Adds a layer to the agent definition.

`addTransformGroup(group)`

Adds a transform group to the agent definition.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the group is associated with a different rig.

`group`

A [hou.AgentTransformGroup](AgentTransformGroup.html "A group of transforms and channels in an agent’s rig.").

Adds a transform group to the agent definition.

`clips()` → `tuple` of [hou.AgentClip](AgentClip.html "An agent’s animation clip.")

Returns a list of the clips in the agent definition.

Returns a list of the clips in the agent definition.

`findClip(name)` → [hou.AgentClip](AgentClip.html "An agent’s animation clip.")

Finds the clip with the specified name, or None if no such clip exists.

Finds the clip with the specified name, or None if no such clip exists.

`findLayer(name)` → [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

Finds the layer with the specified name, or None if no such layer exists.

Finds the layer with the specified name, or None if no such layer exists.

`findTransformGroup(name)` → [hou.AgentTransformGroup](AgentTransformGroup.html "A group of transforms and channels in an agent’s rig.")

Finds the transform group with the specified name, or None if no such group exists.

Finds the transform group with the specified name, or None if no such group exists.

`freeze(new_shapelib = None, new_rig = None)` → [hou.AgentDefinition](AgentDefinition.html "The shared data for an agent primitive.")

Creates a modifiable copy of the agent definition.
Use [hou.Agent.setDefinition](Agent.html#setDefinition) to change one or more agents to use the new agent definition.

`new_shapelib`

If specified, the copied agent definition and its layers will reference the new shape library.

`new_rig`

If specified, the copied agent definition (and its clips, layers, and transform groups) will reference the new rig.

Creates a modifiable copy of the agent definition.

`layers()` → `tuple` of [hou.AgentLayer](AgentLayer.html "An agent’s layer.")

Returns a list of the layers in the agent definition.

Returns a list of the layers in the agent definition.

`metadata()` → [hou.AgentMetadata](AgentMetadata.html "Stores metadata in an agent definition.")

Returns the agent definition’s metadata.
This may return `None` if the agent definition does not have any metadata.

Returns the agent definition’s metadata.

`removeClip(name)`

Removes a clip from the agent definition.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

`name`

The name of the clip to remove.

Removes a clip from the agent definition.

`removeLayer(name)`

Removes a layer from the agent definition.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

`name`

The name of the layer to remove.

Removes a layer from the agent definition.

`removeTransformGroup(name)`

Removes a transform group from the agent definition.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

`name`

The name of the transform group to remove.

Removes a transform group from the agent definition.

`rig()` → [hou.AgentRig](AgentRig.html "The rig of an agent primitive.")

Returns the agent definition’s rig.

Returns the agent definition’s rig.

`setMetadata(metadata)`

Replaces the agent definition’s metadata.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the agent definition is not modifiable.

`metadata`

A [hou.AgentMetadata](AgentMetadata.html "Stores metadata in an agent definition.").

Replaces the agent definition’s metadata.

`shapeLibrary()` → [hou.AgentShapeLibrary](AgentShapeLibrary.html "The shape library of an agent primitive.")

Returns the agent definition’s shape library.

Returns the agent definition’s shape library.

`transformGroups()` → `tuple` of [hou.AgentTransformGroup](AgentTransformGroup.html "A group of transforms and channels in an agent’s rig.")

Returns a list of the transform groups in the agent definition.

Returns a list of the transform groups in the agent definition.

|  |  |
| --- | --- |
| See also | - [hou.crowds.findAgentDefinitions](crowds.html#findAgentDefinitions) |

---

# hou.AgentLayer

_Kind: unknown_



[hou](index.html)

# hou.AgentLayer class

An agent’s layer.

See [Agent Layers](../../crowds/diversity.html#layers) for more information.

## Methods 

`__init__(filename, rig, shapelib, keep_external_ref = True)`

Creates a new agent layer by loading it from the specified [JSON file](../../crowds/agents.html#layer).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

`filename`

A path to a JSON file.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the layer will be associated with.

`shapelib`

The [hou.AgentShapeLibrary](AgentShapeLibrary.html "The shape library of an agent primitive.") that the layer will be associated with.

`keep_external_ref`

A `bool` indicating whether the external reference should be maintained when the agent is saved to a geometry file.
If the reference is maintained, then the layer file needs to be available when the saved geometry is used (only the path to the layer file is saved in the geometry file).
Otherwise, a copy of the layer will be inlined when saving out the geometry so that the original layer file is no longer needed.

Creates a new agent layer by loading it from the specified JSON file.

`__init__(name, rig, shapelib, shape_bindings, source_layer = None)`

Creates a new agent layer with the specified shape bindings.

`name`

The name of the new layer.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the layer will be associated with.

`shapelib`

The [hou.AgentShapeLibrary](AgentShapeLibrary.html "The shape library of an agent primitive.") that the layer will be associated with.

`shape_bindings`

A list of [shape bindings](AgentShapeBinding.html "A shape binding in an agent’s layer.") to add to the layer.

`source_layer`

Specifies an optional [hou.AgentLayer](AgentLayer.html "An agent’s layer.") to copy shape bindings from.

Creates a new agent layer with the specified shape bindings.

`asJSON()` → `str`

Returns a string containing the JSON that [represents the layer](../../crowds/agents.html#layer).

Returns a string containing the JSON that represents the layer.

`bindings(transform = None)` → `tuple` of [hou.AgentShapeBinding](AgentShapeBinding.html "A shape binding in an agent’s layer.")

Returns the list of shape bindings in the layer.

`transform`

Index of a transform in the agent’s rig. If specified, only
the shape bindings attached to the specified transform will be
returned.

Returns the list of shape bindings in the layer.

`fileName(expanded = False)` → `str`

If the layer is an [external reference](AgentLayer.html#isExternalReference), returns the path to the file on disk.

`expanded`

Specifies whether to expand any variables in the path, such as `$HIP`.

If the layer is an external reference, returns the path to the file on disk.

`isExternalReference()` → `bool`

Returns a `bool` indicating whether the layer [references a file on disk](../../crowds/agents.html#agentdefinition).

Returns a bool indicating whether the layer references a file on disk.

`deformingBindings()` → `tuple` of [hou.AgentShapeBinding](AgentShapeBinding.html "A shape binding in an agent’s layer.")

Returns the shape bindings in the layer which reference deforming shapes.

Returns the shape bindings in the layer which reference deforming shapes.

`name()` → `str`

Returns the name of the layer.

Returns the name of the layer.

`staticBindings()` → `tuple` of [hou.AgentShapeBinding](AgentShapeBinding.html "A shape binding in an agent’s layer.")

Returns the shape bindings in the layer which reference static shapes.

Returns the shape bindings in the layer which reference static shapes.

---

# hou.AgentMetadata

_Kind: unknown_



[hou](index.html)

# hou.AgentMetadata class

Stores metadata in an agent definition.

The [metadata](../../crowds/agents.html#metadata) contains a dictionary mapping strings to values, and can be used to store additional custom data in the agent definition.

## Methods 

`__init__(filename, keep_external_ref = True)`

Loads the metadata from the specified JSON file.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

`filename`

A path to a JSON file.

`keep_external_ref`

A `bool` indicating whether the external reference should be maintained when the agent is saved to a geometry file.
If the reference is maintained, then the JSON file needs to be available when the saved geometry is used (only the path to the JSON file is saved in the geometry file).
Otherwise, a copy of the metadata will be inlined when saving out the geometry so that the original file is no longer needed.

Loads the metadata from the specified JSON file.

`__init__(data)`

Creates new metadata from the provided dictionary.

`data`

A `dict` mapping strings to values.

Creates new metadata from the provided dictionary.

`asJSON()` → `str`

Returns a string containing the JSON representation of the metadata.

Returns a string containing the JSON representation of the metadata.

`data()` → `dict` of `str` to `value`

Returns the metadata dictionary.

Returns the metadata dictionary.

`fileName(expanded = False)` → `str`

If the metadata is an [external reference](AgentMetadata.html#isExternalReference), returns the path to the file on disk.

`expanded`

Specifies whether to expand any variables in the path, such as `$HIP`.

If the metadata is an external reference, returns the path to the file on disk.

`freeze()` → [hou.AgentMetadata](AgentMetadata.html "Stores metadata in an agent definition.")

Creates a modifiable copy of the metadata.
The copy will not be marked as an [external reference](AgentMetadata.html#isExternalReference).

Creates a modifiable copy of the metadata.

`isExternalReference()` → `bool`

Returns a `bool` indicating whether the metadata [references a file on disk](../../crowds/agents.html#agentdefinition).

Returns a bool indicating whether the metadata references a file on disk.

`isReadOnly()` → `bool`

Return a `bool` indicating whether the metadata is read-only.

Return a bool indicating whether the metadata is read-only.

`setData(data)`

Replaces the metadata dictionary.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the metadata is not modifiable.

`data`

A `dict` mapping strings to values.

Replaces the metadata dictionary.

|  |  |
| --- | --- |
| See also | - [hou.AgentDefinition](AgentDefinition.html) |

---

# hou.AgentRig

_Kind: unknown_



[hou](index.html)

# hou.AgentRig class

The rig of an agent primitive.

See [Crowd Agents](../../crowds/agents.html "About agents, the moving actors that make up a crowd simulation.") for more information.

## Methods 

`__init__(filename, keep_external_ref = True)`

Creates a new agent rig by loading it from the specified [JSON file](../../crowds/agents.html#rig).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

`filename`

A path to a JSON file.

`keep_external_ref`

A `bool` indicating whether the external reference should be maintained when the agent is saved to a geometry file.
If the reference is maintained, then the rig file needs to be available when the saved geometry is used (only the path to the rig file is saved in the geometry file).
Otherwise, a copy of the rig will be inlined when saving out the geometry so that the original rig file is no longer needed.

Creates a new agent rig by loading it from the specified JSON file.

`__init__(name, transform_names, hierarchy)`

Creates a new agent rig from the given transform hierarchy.

`name`

The name of the new rig.

`transform_names`

A sequence of transform names.

`hierarchy`

A sequence of `int` sequences that specifies, for each transform in `transform_names`, the indices of its children in `transform_names`.
See [hou.AgentRig.transformHierarchy](AgentRig.html#transformHierarchy).

The following example shows how to create a simple rig where transforms “b”
and “c” are children of transform “a”.

```
transforms = ["a", "b", "c"]
hierarchy = [ [1, 2], [], [] ]
rig = hou.AgentRig("my_rig", transforms, hierarchy)
```

Creates a new agent rig from the given transform hierarchy.

`addChannel(name, default_value=0.0, transform=-1)`

Adds a new channel to the rig.
If a channel already exists with the same name, properties such as the default value will be overwritten.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the rig is not modifiable.

`name`

The name of the channel.

`default\_value

A `float` containing the channel’s default value.

`transform

Optional index of a transform that the channel is associated with.

Adds a new channel to the rig.

`asJSON()` → `str`

Returns a string containing the JSON that [represents the rig](../../crowds/agents.html#rig).

Returns a string containing the JSON that represents the rig.

`channelCount()` → `int`

Returns the number of channels in the rig.

Returns the number of channels in the rig.

`channelDefaultValue(channel_index)` → `float`

Returns the default value of the specified channel.

`channel_index`

Index of a channel in the rig.

Returns the default value of the specified channel.

`channelTransform(channel_index)` → `int`

Returns the transform index that the specified channel is associated with, or -1.

`channel_index`

Index of a channel in the rig.

Returns the transform index that the specified channel is associated with, or -1.

`channelName(channel_index)` → `str`

Returns the name of the specified channel.

`channel_index`

Index of a channel in the rig.

Returns the name of the specified channel.

`childIndices(transform)` → `tuple` of `int`

Returns the children of the specified transform.

`transform`

Index of a transform in the rig.

Returns the children of the specified transform.

`fileName(expanded = False)` → `str`

If the rig is an [external reference](AgentRig.html#isExternalReference), returns the path to the file on disk.

`expanded`

Specifies whether to expand any variables in the path, such as `$HIP`.

If the rig is an external reference, returns the path to the file on disk.

`findChannel(channel_name)` → `int`

Returns the index of the channel with the given name, or -1 if the channel name is invalid.

`channel_name`

Name of a channel in the rig.

Returns the index of the channel with the given name, or -1 if the channel name is invalid.

`findTransform(transform_name)` → `int`

Returns the index of the transform with the given name, or -1 if the
transform name is invalid.

`transform_name`

Name of a transform in the rig.

Returns the index of the transform with the given name, or -1 if the
transform name is invalid.

`freeze()` → [hou.AgentRig](AgentRig.html "The rig of an agent primitive.")

Creates a modifiable copy of the rig.
The copy will not be marked as an [external reference](AgentRig.html#isExternalReference).

Creates a modifiable copy of the rig.

`isExternalReference()` → `bool`

Returns a `bool` indicating whether the rig [references a file on disk](../../crowds/agents.html#agentdefinition).

Returns a bool indicating whether the rig references a file on disk.

`name()` → `str`

Returns the name or filename of the rig.

Returns the name or filename of the rig.

`parentIndex(transform)` → `int`

Returns the parent of the specified transform, or -1 if the transform is a
root of the transform hierarchy.

`transform`

Index of a transform in the rig.

Returns the parent of the specified transform, or -1 if the transform is a
root of the transform hierarchy.

`restLocalTransform(transform)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the local space rest transform for the specified index in the hierarchy.

`transform`

Index of a transform in the rig.

Returns the local space rest transform for the specified index in the hierarchy.

`restWorldTransform(transform)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the world space rest transform for the specified index in the hierarchy.

`transform`

Index of a transform in the rig.

Returns the world space rest transform for the specified index in the hierarchy.

`setRestLocalTransforms(xforms)`

Sets the local space rest transforms for the rig.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the rig is not modifiable.

`xforms`

A sequence of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), with a local space transform for each joint in the rig.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match [hou.AgentRig.transformCount](AgentRig.html#transformCount).

Sets the local space rest transforms for the rig.

`transformCount()` → `int`

Returns the number of transforms in the rig.

Returns the number of transforms in the rig.

`transformName(transform)` → `str`

Returns the name of the specified transform.

`transform`

Index of a transform in the rig.

Returns the name of the specified transform.

`transformNames()` → `tuple` of `str`

Returns a list of the transform names in the rig.

Returns a list of the transform names in the rig.

`transformHierarchy()` → `tuple` of `tuple` of `int`

Returns a list of the child indices for each transform in the rig.

Returns a list of the child indices for each transform in the rig.

---

# hou.AgentShape

_Kind: unknown_



[hou](index.html)

# hou.AgentShape class

An agent’s shape.

See [Crowd Agents](../../crowds/agents.html "About agents, the moving actors that make up a crowd simulation.") for more information.

## Methods 

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the shape’s geometry.

Returns the shape’s geometry.

`setGeometry(geometry)`

Replaces the shape’s geometry.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the shape is not [modifiable](AgentShape.html#freeze).

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") containing the shape’s new geometry.

Replaces the shape’s geometry.

`freeze()` → [hou.AgentShape](AgentShape.html "An agent’s shape.")

Creates a new modifiable copy of the shape.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the shape library is not modifiable.

Creates a new modifiable copy of the shape.

`name()` → `str`

Returns the shape’s name, which is unique within a shape library.

Returns the shape’s name, which is unique within a shape library.

`uniqueId()` → `int`

Returns the shape’s globally unique id.

Returns the shape’s globally unique id.

`addBlendshapeInputs(shapes, channel_names)`

Adds [blendshape](../../crowds/agents.html#blendshapes) inputs to the shape.
This sets up the required detail attributes (`blendshape_shapenames` and `blendshape_channels`) for the base shape’s geometry.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the shape is not [modifiable](AgentShape.html#freeze).

`shapes`

A [hou.AgentShape](AgentShape.html "An agent’s shape.") sequence to add as blendshape inputs.
[hou.AgentShapeLibrary.addShape](AgentShapeLibrary.html#addShape) should be called separately to add these shapes to the shape library.

`channel_names`

A `str` sequence specifying the [channel name](AgentRig.html#channelName) to use for each shape.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match the `shapes` list.

Adds blendshape inputs to the shape.

`blendshapeInputShapeNames()` → `tuple` of `str`

If this shape is a base shape used with the [blendshape](../../crowds/agents.html#blendshapes) deformer, returns a list of the input shape names.

If this shape is a base shape used with the blendshape deformer, returns a list of the input shape names.

`blendshapeInputChannels()` → `tuple` of `str`

If this shape is a base shape used with the [blendshape](../../crowds/agents.html#blendshapes) deformer, returns a list of the input channel names.
This list matches the order of [hou.AgentShape.blendshapeInputShapeNames](AgentShape.html#blendshapeInputShapeNames).

If this shape is a base shape used with the blendshape deformer, returns a list of the input channel names.

`addInBetweenShapes(shapes, weights)`

Adds in-between shapes to a [blendshape input](../../crowds/agents.html#blendshapes).
This sets up the required detail attributes (`blendshape_shapenames` and `blendshape_inbetweenweights`) on the primary shape’s geometry.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the shape is not [modifiable](AgentShape.html#freeze).

`shapes`

A [hou.AgentShape](AgentShape.html "An agent’s shape.") sequence to add as in-between shapes.
[hou.AgentShapeLibrary.addShape](AgentShapeLibrary.html#addShape) should be called separately to add these shapes to the shape library.

`weights`

A `float` sequence specifying the weight that each in-between shape is applied at.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match the `shapes` list.

Adds in-between shapes to a blendshape input.

`inBetweenShapeNames()` → `tuple` of `str`

If this shape is used as a [blendshape](../../crowds/agents.html#blendshapes) input, returns a list of its in-between shape names.

If this shape is used as a blendshape input, returns a list of its in-between shape names.

`inBetweenShapeWeights()` → `tuple` of `float`

If this shape is used as a [blendshape](../../crowds/agents.html#blendshapes) input, returns a list of the weight that each in-between shape is applied at.
This list matches the order of [hou.AgentShape.inBetweenShapeNames](AgentShape.html#inBetweenShapeNames).

If this shape is used as a blendshape input, returns a list of the weight that each in-between shape is applied at.

`setBlendshapeDeformerParms(attribs="P N", point_id_attrib="id", prim_id_attrib="id")`

Adds attributes to the shape’s geometry to specify parameters for the [blendshapes deformer](../../crowds/agents.html#blendshapes).
This creates the following detail attributes: `blendshape_attribs`, `blendshape_ptidattr`, and `blendshape_primidattr`.
Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the shape is not [modifiable](AgentShape.html#freeze).

`attribs`

Specifies a list or pattern of attributes to be blended by the deformer.

`point_id_attrib`

Specifies the name of a point attribute used to match up points between the different blendshape inputs.

`prim_id_attrib`

Specifies the name of a primitive attribute used to match up points between the different blendshape inputs.

Adds attributes to the shape’s geometry to specify parameters for the blendshapes deformer.

|  |  |
| --- | --- |
| See also | - [hou.AgentShapeBinding](AgentShapeBinding.html) - [hou.AgentShapeLibrary](AgentShapeLibrary.html) - [hou.crowds.addBlendshapeInputs](crowds.html#addBlendshapeInputs) - [hou.crowds.addInBetweenShapes](crowds.html#addInBetweenShapes) - [hou.crowds.setBlendshapeDeformerParms](crowds.html#setBlendshapeDeformerParms) |

---

# hou.AgentShapeBinding

_Kind: unknown_



[hou](index.html)

# hou.AgentShapeBinding class

A shape binding in an agent’s layer.

A shape binding attaches a shape from the agent’s shape library to a transform
in the agent’s rig.
See [Agent Layers](../../crowds/diversity.html#layers) for more information.

## Methods 

`__init__(transform, shape, deforming, bounds_scale = 1.0)`

Creates a new shape binding.

`transform`

The index of a transform in the agent’s [rig](AgentRig.html "The rig of an agent primitive.").

`shape`

A [shape](AgentShape.html "An agent’s shape.") in the agent’s [shape library](AgentShapeLibrary.html "The shape library of an agent primitive.").

`deforming`

Specifies whether the shape should be treated as static or deforming.

`bounds_scale`

Scale factor for the shape’s bounding box.

Creates a new shape binding.

`__init__(transform, shape, deformer, bounds_scale = 1.0)`

Creates a new shape binding.

`transform`

The index of a transform in the agent’s [rig](AgentRig.html "The rig of an agent primitive.").

`shape`

A [shape](AgentShape.html "An agent’s shape.") in the agent’s [shape library](AgentShapeLibrary.html "The shape library of an agent primitive.").

`deformer`

Specifies the [hou.AgentShapeDeformer](AgentShapeDeformer.html "A deformer for agent shapes.") that should be used to deform the shape.
A value of `None` will produce a static shape binding.

`bounds_scale`

Scale factor for the shape’s bounding box.
This can be a single float (for a uniform scale) or a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

Creates a new shape binding.

`__init__(shape, deformer, bounds_scale = 1.0)`

Creates a new shape binding, where the shape is not attached to a transform in the agent’s rig.
This can be useful for deforming shapes, which are deformed based on their capture attributes and the agent’s current pose.

`shape`

A [shape](AgentShape.html "An agent’s shape.") in the agent’s [shape library](AgentShapeLibrary.html "The shape library of an agent primitive.").

`deformer`

Specifies the [hou.AgentShapeDeformer](AgentShapeDeformer.html "A deformer for agent shapes.") that should be used to deform the shape.
A value of `None` will produce a static shape binding.

`bounds_scale`

Scale factor for the shape’s bounding box.
This can be a single float (for a uniform scale) or a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

Creates a new shape binding, where the shape is not attached to a transform in the agent’s rig.

`boundsScale()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the scale factor for the shape’s bounding box.

Returns the scale factor for the shape’s bounding box.

`deformer()` → [hou.AgentShapeDeformer](AgentShapeDeformer.html "A deformer for agent shapes.")

Returns the deformer used for the shape, or `None` if the shape binding is static.

Returns the deformer used for the shape, or None if the shape binding is static.

`isAttachedToTransform()` → `bool`

Returns whether the shape is attached to a transform in the agent’s rig.

Returns whether the shape is attached to a transform in the agent’s rig.

`isDeforming()` → `bool`

Returns whether the shape is static or deforming.

Returns whether the shape is static or deforming.

`shape()` → [hou.AgentShape](AgentShape.html "An agent’s shape.")

Returns the referenced shape.

Returns the referenced shape.

`shapeId()` → `int`

Returns the unique id of the shape. This is equivalent to `shape().uniqueId()`.

Returns the unique id of the shape.

`shapeName()` → `str`

Returns the name of the shape. This is equivalent to `shape().name()`.

Returns the name of the shape.

`transformId()` → `int`

Returns the index of the transform in the agent’s [rig](AgentRig.html "The rig of an agent primitive.") that the shape is attached to.

Returns the index of the transform in the agent’s rig that the shape is attached to.

---

# hou.AgentShapeDeformer

_Kind: unknown_



[hou](index.html)

# hou.AgentShapeDeformer class

A deformer for agent shapes.

Agent shape deformers are used to provide different deformation methods for shapes, such as linear skinning or dual quaternion skinning.
Each [shape binding](AgentShapeBinding.html "A shape binding in an agent’s layer.") can specify the deformer that should be used.
The [hou.crowds.shapeDeformers](crowds.html#shapeDeformers) method provides a list of the available deformers.

## Methods 

`__init__(deformer_type)`

Creates a new deformer instance from the specified built-in deformer type.

`deformer_type`

A [hou.agentShapeDeformerType](agentShapeDeformerType.html "Enumeration of agent shape deformer types.").

The following example shows how to use the dual quaternion skinning deformer:

```
shape = ...
deformer = hou.AgentShapeDeformer(hou.agentShapeDeformerType.DualQuatSkinning)
binding = hou.AgentShapeBinding(-1, shape, deformer)
```

Creates a new deformer instance from the specified built-in deformer type.

`__init__(name)`

Creates a new deformer instance from the specified unique name.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is not a registered deformer with this name.

When using the built-in shape deformers, it is preferable to use the constructor that accepts a [hou.agentShapeDeformerType](agentShapeDeformerType.html "Enumeration of agent shape deformer types.").
However, this constructor can be used with custom shape deformers that were registered via the HDK.

[hou.crowds.shapeDeformers](crowds.html#shapeDeformers) provides a list of the registered deformers.

`name`

The unique name of the deformer (e.g. `linearskinning`).

Creates a new deformer instance from the specified unique name.

`name()` → `str`

Returns the unique name for the deformer.

Returns the unique name for the deformer.

---

# hou.AgentShapeLibrary

_Kind: unknown_



[hou](index.html)

# hou.AgentShapeLibrary class

The shape library of an agent primitive.

See [Crowd Agents](../../crowds/agents.html "About agents, the moving actors that make up a crowd simulation.") for more information.

## Methods 

`__init__()`

Creates an empty (and modifiable) agent shape library.

Creates an empty (and modifiable) agent shape library.

`__init__(geometry, name = "")`

Creates a new agent shape library by loading it from its [geometry representation](AgentShapeLibrary.html#data).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the shape library could not be loaded.

`geometry`

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to load the shape library from.

`name`

The name for the new shape library.

Creates a new agent shape library by loading it from its geometry representation.

`__init__(filename, keep_external_ref = True)`

Creates a new agent shape library by loading it from the specified geometry file.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

`filename`

A path to a geometry file.

`keep_external_ref`

A `bool` indicating whether the external reference should be maintained when the agent is saved to a geometry file.
If the reference is maintained, then the shape library file needs to be available when the saved geometry is used (only the path to the shape library is saved in the geometry file).
Otherwise, a copy of the shape library will be inlined when saving out the geometry so that the original shape library file is no longer needed.

Creates a new agent shape library by loading it from the specified geometry file.

`addShape(name, geometry)` → [hou.AgentShape](AgentShape.html "An agent’s shape.")

Adds a new shape to the shape library.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the shape library is not modifiable.

`name`

The name for the new shape.

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") containing the shape’s geometry.

Adds a new shape to the shape library.

`data()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the geometry representation of the shape library, which can be saved to disk.

Returns the geometry representation of the shape library, which can be saved to disk.

`fileName(expanded = False)` → `str`

If the shape library is an [external reference](AgentShapeLibrary.html#isExternalReference), returns the path to the file on disk.

`expanded`

Specifies whether to expand any variables in the path, such as `$HIP`.

If the shape library is an external reference, returns the path to the file on disk.

`freeze(keep_external_ref = False)` → [hou.AgentShapeLibrary](AgentShapeLibrary.html "The shape library of an agent primitive.")

Creates a modifiable copy of the shape library.

`keep_external_ref`

If the original shape library referenced a file on disk, specifies whether the new shape library should be marked as *including* the original library.
In this situation, saving out the new shape library will only write out shapes that were not included from the original library, along with the path to the included shape library.
Otherwise, saving out the new shape library will produce a standalone library containing all of the shapes.

Creates a modifiable copy of the shape library.

`isExternalReference()` → `bool`

Returns a `bool` indicating whether the shape library [references a file on disk](../../crowds/agents.html#agentdefinition).

Returns a bool indicating whether the shape library references a file on disk.

`findShape(shape_name)` → [hou.AgentShape](AgentShape.html "An agent’s shape.")

Finds the shape with the specified name, or None if no such shape exists.

Finds the shape with the specified name, or None if no such shape exists.

`name()` → `str`

Returns the name or filename of the shape library.

Returns the name or filename of the shape library.

`shapes()` → `tuple` of [hou.AgentShape](AgentShape.html "An agent’s shape.")

Returns a list of all shapes in the shape library.

Returns a list of all shapes in the shape library.

---

# hou.AgentTransformGroup

_Kind: unknown_



[hou](index.html)

# hou.AgentTransformGroup class

A group of transforms and channels in an agent’s rig.

See [Crowd Agents](../../crowds/agents.html "About agents, the moving actors that make up a crowd simulation.") for more information.

## Methods 

`__init__(filename, rig, keep_external_ref = True)`

Creates a new transform group by loading it from the specified JSON file.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise cannot be loaded.

`filename`

A path to a JSON file.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the group will be associated with.

`keep_external_ref`

A `bool` indicating whether the external reference should be maintained when the agent is saved to a geometry file.
If the reference is maintained, then the JSON file needs to be available when the saved geometry is used (only the path to the JSON file is saved in the geometry file).
Otherwise, a copy of the rig will be inlined when saving out the geometry so that the original file is no longer needed.

Creates a new transform group by loading it from the specified JSON file.

`__init__(name, transforms, rig)`

Creates a new transform group containing the specified transforms.

`name`

The name of the new transform group.

`transforms`

An `int` sequence containing the [index of each transform](AgentRig.html#findTransform) in the group.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the group will be associated with.

Creates a new transform group containing the specified transforms.

`__init__(name, transforms, rig, weights)`

Creates a new transform group containing the specified transforms.
This signature allows specifying a `float` sequence with the weight (between 0 and 1) of each transform in the group.

`name`

The name of the new transform group.

`transforms`

An `int` sequence containing the [index of each transform](AgentRig.html#findTransform) in the group.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the group will be associated with.

`weights`

A `float` sequence specifying the weight (between 0 and 1) of each transform in the group.

Creates a new transform group containing the specified transforms.

`__init__(name, transforms, rig, weights, channels)`

Creates a new transform group containing the specified transforms and channels.

`name`

The name of the new transform group.

`transforms`

An `int` sequence containing the [index of each transform](AgentRig.html#findTransform) in the group.

`rig`

The [hou.AgentRig](AgentRig.html "The rig of an agent primitive.") that the group will be associated with.

`weights`

A `float` sequence specifying the weight (between 0 and 1) of each transform in the group.

`channels`

An `int` sequence containing the [index of each channel](AgentRig.html#findChannel) in the group.

Creates a new transform group containing the specified transforms and channels.

`asJSON()` → `str`

Returns a string containing the JSON representation of the group.

Returns a string containing the JSON representation of the group.

`channelIndices()` → tuple of `int`

Returns a list containing the index of each channel in the group.

Returns a list containing the index of each channel in the group.

`fileName(expanded = False)` → `str`

If the transform group is an [external reference](AgentTransformGroup.html#isExternalReference), returns the path to the file on disk.

`expanded`

Specifies whether to expand any variables in the path, such as `$HIP`.

If the transform group is an external reference, returns the path to the file on disk.

`isExternalReference()` → `bool`

Returns a `bool` indicating whether the transform group [references a file on disk](../../crowds/agents.html#agentdefinition).

Returns a bool indicating whether the transform group references a file on disk.

`name()` → `str`

Returns the name of the transform group.

Returns the name of the transform group.

`transformIndices()` → tuple of `int`

Returns a list containing the index of each transform in the group.

Returns a list containing the index of each transform in the group.

`weights()` → tuple of `float`

Returns a list containing the weight of each transform in the group.

Returns a list containing the weight of each transform in the group.

---

# hou.agentShapeDeformerType

_Kind: unknown_



[hou](index.html)

# hou.agentShapeDeformerType module

Enumeration of agent shape deformer types.

Specifies the [built-in shape deformer types](../../crowds/agents.html#deformer), which can be used when creating a [hou.AgentShapeDeformer](AgentShapeDeformer.html "A deformer for agent shapes.").

## Values 

`hou.agentShapeDeformerType.LinearSkinning`

`hou.agentShapeDeformerType.DualQuatSkinning`

`hou.agentShapeDeformerType.DualQuatBlendSkinning`

`hou.agentShapeDeformerType.BlendShape`

`hou.agentShapeDeformerType.BlendShapeAndLinearSkinning`

`hou.agentShapeDeformerType.BlendShapeAndDualQuatSkinning`

`hou.agentShapeDeformerType.BlendShapeAndDualQuatBlendSkinning`

---

# hou.crowds

_Kind: unknown_



[hou](index.html)

# hou.crowds module

Crowd-related functions.

## Functions 

`addBlendshapeInputs(base_shape_geo, shapes, channel_names)`

Adds [blendshape](../../crowds/agents.html#blendshapes) inputs to a shape’s geometry.
This sets up the required detail attributes (`blendshape_shapenames` and `blendshape_channels`) on the base shape’s geometry.
For an existing agent shape, blendshape inputs can also be added using [hou.AgentShape.addBlendshapeInputs](AgentShape.html#addBlendshapeInputs).

`base_shape_geo`

A modifiable [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") for the base shape.

`shapes`

A [hou.AgentShape](AgentShape.html "An agent’s shape.") sequence to add as blendshape inputs.
[hou.AgentShapeLibrary.addShape](AgentShapeLibrary.html#addShape) should be called separately to add these shapes to the shape library.

`channel_names`

A `str` sequence specifying the [channel name](AgentRig.html#channelName) to use for each shape.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match the `shapes` list.

Adds blendshape inputs to a shape’s geometry.

`addInBetweenShapes(primary_shape_geo, shapes, weights)`

Adds in-between shapes to a [blendshape input](../../crowds/agents.html#blendshapes).
This sets up the required detail attributes (`blendshape_shapenames` and `blendshape_inbetweenweights`) on the primary shape’s geometry.
For an existing agent shape, in-between shapes can also be added using [hou.AgentShape.addInBetweenShapes](AgentShape.html#addInBetweenShapes).

`primary_shape_geo`

A modifiable [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") for the primary shape.

`shapes`

A [hou.AgentShape](AgentShape.html "An agent’s shape.") sequence to add as in-between shapes.
[hou.AgentShapeLibrary.addShape](AgentShapeLibrary.html#addShape) should be called separately to add these shapes to the shape library.

`weights`

A `float` sequence specifying the weight that each in-between shape is applied at.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match the `shapes` list.

Adds in-between shapes to a blendshape input.

`applyUsdProcedural(stage, selection_rule, camera_path, resolution, lod_threshold, frame, optimize_identical_poses, bake_all_agents, prototype_material, instance_material, default_material)`

Applies the [![](../../icons/CROWDS/crowdobject.svg)crowd procedural](../../nodes/lop/houdinicrowdprocedural.html "Houdini Crowd Procedural for Solaris.") to a USD stage.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if an error occurred when applying the procedural.

`stage`

The USD stage to modify.

`selection_rule`

A [hou.LopSelectionRule](LopSelectionRule.html "Stores a set of rules that define how to make a selection of scene graph
primitives.") specifying the `SkelRoot` instances the procedural should be applied to.

`camera_path`

A path to a `Camera` primitive in the stage to use for evaluating LOD.

`resolution`

A pair of integers specifying the output image’s resolution.

`lod_threshold`

The threshold at which the LOD optimization will be used.
The default value of 1.0 means that the optimization will be used when tolerance between the agent poses is less than approximately 1 pixel.
Lower values can eliminate deformed geometry differences which might still be noticeable depending on the scene, but make it less likely for the LOD optimization to trigger and may increase the render’s memory footprint.

`offscreen_quality`

Scales the approximate size of the agent in screen space for agents that are not directly visible to the camera.
Smaller values will make offscreen agents more likely to become an instance of another agent.

`optimize_identical_poses`

A boolean value indicating whether to instance the deformed geometry for agents with exactly the same pose (including foreground agents).
In most scenarios it is rare for agents to have identical poses (due to randomizing clip speeds, time offsets, etc) so this can typically be disabled to eliminate unnecessary computation.

`bake_all_agents`

A boolean value indicating whether to generate deformed geometry for the remaining `SkelRoot` primitives that did not become an instance or prototype.
This can be useful if the deformed geometry is required for subsequent procedurals.
Otherwise, the deformed point positions for these agents will be generated through Hydra at render time.

`frame`

The time sample to apply the procedural at.

`prototype_material`

The path to a material to apply to `SkelRoot` primitives whose deformed geometry became a prototype for background instances.

`instance_material`

The path to a material to apply to `SkelRoot` primitives which became an instance of another SkelRoot’s deformed geometry.

`default_material`

The path to a material to apply to `SkelRoot` primitives which were not modified by the crowd procedural.

Applies the crowd procedural to a USD stage.

`computeLocalTransforms(rig, xforms)` → `tuple` of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Converts transforms from world space to local space using the provided rig.

`rig`

A [hou.AgentRig](AgentRig.html "The rig of an agent primitive."), which specifies the transform hierarchy.

`xforms`

A sequence of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), with a world space transform for each joint in the rig.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match [hou.AgentRig.transformCount](AgentRig.html#transformCount).

Converts transforms from world space to local space using the provided rig.

`computeWorldTransforms(rig, xforms)` → `tuple` of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Converts transforms from local space to world space using the provided rig.

`rig`

A [hou.AgentRig](AgentRig.html "The rig of an agent primitive."), which specifies the transform hierarchy.

`xforms`

A sequence of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), with a local space transform for each joint in the rig.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length does not match [hou.AgentRig.transformCount](AgentRig.html#transformCount).

Converts transforms from local space to world space using the provided rig.

`computeRotationLimits(rig, clips, transform, parent_transform)` → `dict` of `str` to values

Computes rotation limits for the specified joint based on the range of motion in the provided clips.

The return value is a dictionary with the following keys:

- `anchor_pos`: A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
  operations.") containing the cone’s anchor position.
- `rotation`: A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
  operations.") containing the cone’s orientation.
- `child_rotation`: A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
  operations.") containing the child’s orientation.
- `twist_limits`: A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
  operations.") containing the rotation limits for the twist axis.
- `up_limits`: A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
  operations.") containing the rotation limits for the up axis.
- `out_limits`: A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
  operations.") containing the rotation limits for the out axis.

`rig`

A [hou.AgentRig](AgentRig.html "The rig of an agent primitive.").

`clips`

A list of [hou.AgentClip](AgentClip.html "An agent’s animation clip.").

`transform`

Index of a transform in the agent’s rig.

`parent_transform`

Index of the parent transform in the agent’s rig.

Computes rotation limits for the specified joint based on the range of motion in the provided clips.

`findAgentDefinitions(geometry, group = "", group_type=hou.geometryType.Primitives)` → `tuple` of [hou.AgentDefinition](AgentDefinition.html "The shared data for an agent primitive.")

Returns a list of the unique agent definitions in the geometry.

This is equivalent to the following code, but is significantly faster.

```
definitions = set()
for prim in geometry.globPrims(group):
    if prim.type() == hou.primType.Agent:
        definitions.add(prim.definition())

return definitions
```

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").

`group`

An optional group string to filter which primitives are inspected.
The pattern format is the same as the format used for group parameters on SOP nodes.

`group_type`

A [hou.geometryType](geometryType.html "Enumeration of geometry component types.") indicating whether to parse the `group` string as a point or primitive group.
If the value is `None`, the group will be guessed by parsing it as a point group if it fails to parse as a primitive group.

Returns a list of the unique agent definitions in the geometry.

`findShapeDeformer(name)` → [hou.AgentShapeDeformer](AgentShapeDeformer.html "A deformer for agent shapes.")

Finds the shape deformer with the specified [name](AgentShapeDeformer.html#name), or None if no such deformer exists.

Finds the shape deformer with the specified name, or None if no such deformer exists.

`replaceAgentDefinitions(geometry, new_definition_map, group = "", group_type=hou.geometryType.Primitives)`

Replaces agent definitions in the geometry with new versions.
This is a useful convenience function when modifying each agent definition in the geometry, particularly when also using [hou.crowds.findAgentDefinitions](crowds.html#findAgentDefinitions).

For example:

```
defns = hou.crowds.findAgentDefinitions(geo, group)
new_defn_map = {}
for defn in defns:
    new_defn = defn.freeze()
    new_defn_map[defn] = new_defn

    # Add a clip to the new agent definition.
    new_defn.addClip(...)

# Switch all agents in the group to their respective new agent definition.
hou.crowds.replaceAgentDefinitions(geo, new_defn_map, group)
```

`geometry`

A modifiable [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").

`new_definition_map`

A dictionary mapping each [hou.AgentDefinition](AgentDefinition.html "The shared data for an agent primitive.") to a [hou.AgentDefinition](AgentDefinition.html "The shared data for an agent primitive.") that it should be replaced by.

`group`

An optional group string to filter which primitives are modified.
The pattern format is the same as the format used for group parameters on SOP nodes.

`group_type`

A [hou.geometryType](geometryType.html "Enumeration of geometry component types.") indicating whether to parse the `group` string as a point or primitive group.
If the value is `None`, the group will be guessed by parsing it as a point group if it fails to parse as a primitive group.

Replaces agent definitions in the geometry with new versions.

`setBlendshapeDeformerParms(base_shape_geo, attribs="P N", point_id_attrib="id", prim_id_attrib="id")`

Adds attributes to the geometry to specify parameters for the [blendshapes deformer](../../crowds/agents.html#blendshapes).
This creates the following detail attributes: `blendshape_attribs`, `blendshape_ptidattr`, and `blendshape_primidattr`.
For an existing agent shape, the deformer parameters can be set using [hou.AgentShape.setBlendshapeDeformerParms](AgentShape.html#setBlendshapeDeformerParms).

`attribs`

Specifies a list or pattern of attributes to be blended by the deformer.

`point_id_attrib`

Specifies the name of a point attribute used to match up points between the different blendshape inputs.

`prim_id_attrib`

Specifies the name of a primitive attribute used to match up points between the different blendshape inputs.

Adds attributes to the geometry to specify parameters for the blendshapes deformer.

`shapeDeformers()` → `tuple` of [hou.AgentShapeDeformer](AgentShapeDeformer.html "A deformer for agent shapes.")

Returns a list of the available shape deformers.

Returns a list of the available shape deformers.

---
