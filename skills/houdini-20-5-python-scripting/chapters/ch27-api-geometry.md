# Geometry

# hou.Attrib

_Kind: unknown_



[hou](index.html)

# hou.Attrib class

This class stores information about a Geometry attribute.

An attribute describes extra data you can attach to different elements
of geometry. The attribute values are the individual instances of that data,
and for each attribute there is exactly one attribute value per geometry
element. For example, if you look at the points in Houdini’s geometry
spreadsheet, the point numbers are listed down the side, the point
attributes are listed across the top, and the point attribute values are
contained in the table.

The attribute specifies which elements store the attribute values: points,
primitives, or vertices. An attribute can also be global (also known as
a detail attribute), in which case there is one instance of the attribute
value in the geometry.

The attribute also specifies the data type of the attribute values.

To look up existing attributes, use [hou.Geometry.findPointAttrib](Geometry.html#findPointAttrib),
[hou.Geometry.findPrimAttrib](Geometry.html#findPrimAttrib), [hou.Geometry.findVertexAttrib](Geometry.html#findVertexAttrib), and
[hou.Geometry.findGlobalAttrib](Geometry.html#findGlobalAttrib). To add a new attribute, use
[hou.Geometry.addAttrib](Geometry.html#addAttrib).

Note

Point positions are stored in a point attribute named `P` and point weights
are stored in `Pw`. See [hou.Point.position](Point.html#position) and
[hou.Point.weight](Point.html#weight) for more information.

## Methods 

`name()` → `str`

Return the attribute’s name. Each attribute in the geometry has a unique
name.

Return the attribute’s name.

`type()` → [hou.attribType](attribType.html "Enumeration of geometry attribute types.") enum value

Return the type of attribute (point, primitive, vertex, or global).

Return the type of attribute (point, primitive, vertex, or global).

`dataType()` → [hou.attribData](attribData.html "Enumeration of attribute data types.") enum value

Return the attribute’s data type (int, float or string).

The size of the attribute also determines the format of the attribute
values. For example, if the data type is `int` and the size is 3,
the attribute value will be a tuple of 3 ints. If the size was 1,
the attribute value would simply be an int.

Note that a string attribute’s size must be 1.

Return the attribute’s data type (int, float or string).

`numericDataType()` → [hou.numericData](numericData.html "Enumeration of numeric value types.") enum value

Return the numeric (int, float) attribute’s precision.

Return the numeric (int, float) attribute’s precision.

`isArrayType()` → `bool`

Return True if the attribute is a type that contains array data (i.e. Float
Array, Integer Array, String Array) and False otherwise.

Return True if the attribute is a type that contains array data (i.e.

`qualifier()` → `str`

Return the attribute’s type qualifier. The qualifier is a description
of the data contained in the attribute. An empty string is returned
if the attribute has no numeric representation or if the
attribute is the pseudo `Pw` point attribute.

Return the attribute’s type qualifier.

`size()` → `int`

Return the number of data components in the attribute value. See
[hou.Attrib.dataType](Attrib.html#dataType) for more information.

Return the number of data components in the attribute value.

`setSize()`

Sets the number of data components in the attribute value. See
[hou.Attrib.dataType](Attrib.html#dataType) for more information.

Sets the number of data components in the attribute value.

`defaultValue()` → `int` or `float` or `str` or `tuple`

Return the attribute’s default value. Returns a single int/float/string
for attributes of size 1 and a tuple of values for attributes with more
than one component.

This method is useful when duplicating an attribute. See
[hou.Geometry.addAttrib](Geometry.html#addAttrib) for an example.

Return the attribute’s default value.

`strings()` → tuple of `str`

Return the string table for this attribute. If the attribute is not
a string, returns an empty tuple.

A string attribute does not store each string value inside the attribute
element (i.e. point, primitive, etc.). Instead, the unique string
attribute values are stored in a table inside the attribute, and each
attribute value stores an index to that string.

For example, suppose this attribute stores strings on points. If
all points have the attribute value `"foo"` then the string table will be
just `("foo",)` and each point will store the index 0. When you set some
points' values to `"bar"`, Houdini adds sets the string table to
`("foo", "bar")` and sets stores the index 1 in those points. When you set
one of those points back to `"foo"`, Houdini leaves the string table
unchanged and stores the index 0 in that point.

When using string attribute values, this implementation is hidden from you,
and you get and set those attributes as strings. This method is provided
only in case you need access to the string table.

Return the string table for this attribute.

`replaceString(before, after)` → `bool`

Replace a string in the attribute’s string table.

This changes the string value for all elements that had the `before` value,
without iterating over all these elements.

You can get the current table of strings using [hou.Attrib.strings](Attrib.html#strings).

Returns True if an element was replaced. Returns False if the attribute
doesn’t have a string table or `before` string wasn’t found.

Note

The attribute drops a table entry when the replacement action would
result in a duplicate. All elements are then updated so they point to
the remaining entry.

Replace a string in the attribute’s string table.

`dicts()` → tuple of `dict`

Return the dictionary table for this attribute. If the attribute is not
a dictionary, returns an empty tuple.

A dictionary attribute does not store each dictionary value inside the
attribute element (i.e. point, primitive, etc.). Instead, the unique
dictionary attribute values are stored in a table inside the attribute, and
each attribute value stores an index to that dictionary.

For example, suppose this attribute stores dictionaries on points. If all
points have the attribute value `{ "foo" : 1 }` then the dictionary table
will be just `({ "foo" : 1 },)` and each point will store the index 0.
When you set some points' values to `{ "bar" : 2}`, Houdini adds sets the
dictionary table to `({"foo":1}, {"bar":2})` and sets stores the index 1 in
those points. When you set one of those points back to `{"foo":1}`,
Houdini leaves the dictionary table unchanged and stores the index 0 in
that point.

When using dictionary attribute values, this implementation is hidden from
you, and you get and set those attributes as dictionaries. This method is
provided only in case you need access to the dictionary table.

Return the dictionary table for this attribute.

`indexPairPropertyTables()` → tuple of [hou.IndexPairPropertyTable](IndexPairPropertyTable.html "Describes properties of an index pair attribute.")

Return the property tables for this attribute. If the attribute is not
an index pair, returns an empty tuple.

Return the property tables for this attribute.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the Geometry object containing this attribute.

Return the Geometry object containing this attribute.

`isTransformedAsNormal()` → `bool`

Return whether attribute values in the geometry are automatically
transformed as a normal when Houdini transforms (e.g. rotates) the
geometry.

For more information, see the [hou.Geometry.addAttrib](Geometry.html#addAttrib), in the
`transform_as_normal` parameter documentation.

Return whether attribute values in the geometry are automatically
transformed as a normal when Houdini transforms (e.g.

`destroy()`

Remove this attribute from the geometry. You would typically call this
method from the code of a Python-defined SOP.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you try to destroy the `P` or `Pw`
point attributes.

Remove this attribute from the geometry.

`options()` → `dict` of `str` to `bool`, `int`, `float`, `str`

Return a dictionary containing the extra options attached to this
attribute.

Note that the contents of this dictionary are saved to geometry files.

See also [hou.Attrib.option](Attrib.html#option), [hou.Attrib.setOption](Attrib.html#setOption) and
[hou.Attrib.removeOption](Attrib.html#removeOption).

Return a dictionary containing the extra options attached to this
attribute.

`option(name)` → `bool`, `int`, `float`, `str`, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."), [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), tuple of `int`, or tuple of `float`

Return the value of an individual option, on `None` if no such option
exists.

See also [hou.Attrib.options](Attrib.html#options), [hou.Attrib.setOption](Attrib.html#setOption) and
[hou.Attrib.removeOption](Attrib.html#removeOption).

Return the value of an individual option, on None if no such option
exists.

`optionType(name)` → [hou.fieldType](fieldType.html "Enumeration of field types.") enum value

Return a [hou.fieldType](fieldType.html "Enumeration of field types.") enumerated value that describes the type
of data stored in an option. Returns `hou.fieldType.NoSuchField` if
no field exists with that name.

Return a hou.fieldType enumerated value that describes the type
of data stored in an option.

`setOption(name, value, type_hint = hou.fieldType::NoSuchField)`

Set an entry in the dictionary of options. See
[hou.Attrib.options](Attrib.html#options) for more information.

name

The name of the option to set.

value

An integer, float, string, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."),
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."),
[hou.matrix4](matrix4.html), or sequence of numbers.

type\_hint

Used to determine the exact [hou.fieldType](fieldType.html "Enumeration of field types.") desired when the
specified value type is not enough to unambiguously determine it.

Set an entry in the dictionary of options.

`removeOption(name)`

Remove an entry in the dictionary of options. See [hou.Attrib.options](Attrib.html#options)
for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is no entry in the dictionary
with this name.

Remove an entry in the dictionary of options.

`dataId()`

Returns the data id that represents the contents of this attribute.

Returns the data id that represents the contents of this attribute.

`incrementDataId()`

Increment the data id to indicate that the contents of this attribute has
changed.

Increment the data id to indicate that the contents of this attribute has
changed.

---

# hou.AttribDataId

_Kind: unknown_



[hou](index.html)

# hou.AttribDataId class

Used for detecting when contents of geometry have changed

Every geometry attribute contains a data id that is incremented whenever it is
modified (by at least 1). To perform optimizations that depend on whether an
attribute has changed, these data ids can be cached and then compared again to
see if they match at some future point in time. If they do not match, then one
should assume that the contents of the attribute is no longer the same as
before.

If two attributes have matching data id values, then you can assume that their
contents are the same. To preserve data id values across geometry copies, set
the `clone_data_ids` parameter on such methods to `True`.

This is typically used in a [![](../../icons/MISC/python.svg)Python](../../nodes/sop/python.html "Runs a Python snippet to modify the incoming geometry.") SOP to optimize operations in
conjunction with setting [hou.SopNode.setManagesAttribDataIds](SopNode.html#setManagesAttribDataIds) to True.

Note

The values of data ids are only valid within the same session. They cannot
be compared across sessions or different running Houdini processes.

## Methods 

`__init__()`

Constructs an invalid data id. This can be used as a placeholder in a
list of data id’s for attributes that don’t exist.

Constructs an invalid data id.

`isValid()` → `bool`

Return True if this is a valid data id.

Return True if this is a valid data id.

`vexAttribDataId()` → tuple of `int`

Return the same list of integers that the [attribdataid](../../vex/functions/attribdataid.html "Returns the data id of a geometry attribute.") VEX function
returns for this data id. This is provided for interoperability with VEX.

Return the same list of integers that the attribdataid VEX function
returns for this data id.

`__getstate__()` → tuple of `int`

Return a tuple of `int` that can be used for the pickle module. Note that
data id values are only valid within the same session.

Return a tuple of int that can be used for the pickle module.

`__setstate__(state)`

Restore the state previously obtained by `__getstate__`.

Restore the state previously obtained by \_\_getstate\_\_.

---

# hou.ChannelPrim

_Kind: unknown_



[hou](index.html)

# hou.ChannelPrim class

A ChannelPrim is a geometry primitive (Prim object) which stores channel data.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.ChannelPrim** |

Channel primitives are lightweight, standalone channels optimized for quick
evaluation. The following example demonstrates how to construct, insert keys
into, and evaluate a channel primitive:

```
# Create a mutable geometry
g = hou.Geometry()
# Add a new channel primitive to the geometry
chan = g.createChannelPrim()

keys = [24, 48, 72, 96]
values = [0.5, 1.0, 1.5, 2.0]

# Insert keys at the specified frames and set their values
for i in range(len(keys)):
    chan.insertKey(keys[i])
    chan.setKeyValue(keys[i], values[i])

# Smooth the slopes of all keys
chan.smoothAutoSlopes()

# Evaluate the channel at frame 36
value = chan.eval(36)
```

Channel primitives can also be added to the global channel list in order to
visualize and edit them on the playbar or animation editor. For an example of
this, see [hou.ChannelList.addGeometryChannels](ChannelList.html#addGeometryChannels).

## Methods 

`start()` → `float`

Returns the start frame of this channel primitive.

Returns the start frame of this channel primitive.

`end()` → `float`

Returns the end frame of this channel primitive.

Returns the end frame of this channel primitive.

`length()` → `float`

Returns the length in frames of this channel primitive.

Returns the length in frames of this channel primitive.

`defaultValue()` → `float`

Returns the default value for this channel primitive, which is used when the
channel is empty.

Returns the default value for this channel primitive, which is used when the
channel is empty.

`setDefaultValue(value: float)`

Sets the default value for this channel primitive.

Sets the default value for this channel primitive.

`eval(frame: float)` → `float`

Evaluates the channel at the given frame, returning the result.

Evaluates the channel at the given frame, returning the result.

`hasKeyAtFrame(frame: float)` → `bool`

Returns whether or not the channel has a key at the given frame.

Returns whether or not the channel has a key at the given frame.

`insertKey(frame: float, auto_slope = True)`

Inserts a key at the given frame, if there isn’t one already.
If the frame is outside the channel’s current range, it will be extended
accordingly.

`auto_slope` determines whether slopes for this key are set automatically or manually.

Inserts a key at the given frame, if there isn’t one already.

`destroyKey(frame: float)`

Destroys a key at the given frame, if one exists.

Destroys a key at the given frame, if one exists.

`clear()`

Clears the channel primitive, removing all keys and segments.

Clears the channel primitive, removing all keys and segments.

`keyIndex(frame: float)` → `int`

Returns the index of the key at the given frame, or -1 if there is no key
at that frame.

Returns the index of the key at the given frame, or -1 if there is no key
at that frame.

`setKeyValue(frame: float, value: float, key_half = hou.keyHalf.InOut)` → `bool`

Sets the value of the key at the given frame, if one exists.
Returns `False` if no key exists at the given frame.

`key_half` is a [hou.keyHalf](keyHalf.html "Enumeration of the halves of a key, used when setting keyframe data in a Channel Primitive.") which defines the side of the key
to set (in, out, or both). Setting this to `hou.keyHalf.In` or `hou.keyHalf.Out`
will create a discontinuity at this key.

Sets the value of the key at the given frame, if one exists.

`setKeySlope(frame: float, slope: float, key_half = hou.keyHalf.InOut)` → `bool`

Sets the slope of the key at the given frame.
Returns `False` if no key exists at the given frame.

`key_half` is a [hou.keyHalf](keyHalf.html "Enumeration of the halves of a key, used when setting keyframe data in a Channel Primitive.") which defines the side of the key
to set (in, out, or both). Setting this to `hou.keyHalf.In` or `hou.keyHalf.Out`
will create a discontinuity in the slope at this key.

Sets the slope of the key at the given frame.

`setKeyAccel(frame: float, accel: float, key_half = hou.keyHalf.InOut)` → `bool`

Sets the acceleration of the key at the given frame, if one exists.
Returns `False` if no key exists at the given frame.

`key_half` is a [hou.keyHalf](keyHalf.html "Enumeration of the halves of a key, used when setting keyframe data in a Channel Primitive.") which defines the side of the key
to set (in, out, or both). Setting this to `hou.keyHalf.In` or `hou.keyHalf.Out`
will create a discontinuity in the acceleration at this key.

Sets the acceleration of the key at the given frame, if one exists.

`setKeyAutoSlope(frame: float, auto_slope: bool, key_half = hou.keyHalf.InOut)` → `bool`

Sets the auto slope property of the key at the given frame, if one exists.
Returns `False` if no key exists at the given frame.

`key_half` is a [hou.keyHalf](keyHalf.html "Enumeration of the halves of a key, used when setting keyframe data in a Channel Primitive.") which defines the side of the key
to set (in, out, or both). Setting this to `hou.keyHalf.In` or `hou.keyHalf.Out` results in only the respective half of the key’s slope being affected when [hou.ChannelPrim.smoothAutoSlopes](ChannelPrim.html#smoothAutoSlopes) is called, which will create a discontinuity in the slope at this key.

Sets the auto slope property of the key at the given frame, if one exists.

`segmentType(frame: float)` → [hou.segmentType](segmentType.html "Enumeration of values for segment types used by channel primitives.")

Returns the type of the segment at the given frame.

Returns the type of the segment at the given frame.

`setSegmentType(frame: float, type)`

Sets the type of the segment at the given frame, where `type` is a [hou.segmentType](segmentType.html "Enumeration of values for segment types used by channel primitives.").

Sets the type of the segment at the given frame, where type is a hou.segmentType.

`keyFrames()` → `tuple`

Returns an ordered list of frames at which keys exist in this channel.

Returns an ordered list of frames at which keys exist in this channel.

`keyValues()` → `tuple`

Returns a list of the values of each key (ordered by frame) in this channel.

Returns a list of the values of each key (ordered by frame) in this channel.

`moveKeyframes(key_indices, frame_offsets)`

Shifts the keys at the given indices by the offsets, specified in frames.

`key_indices` is a tuple of integers, each specifying an index of a key
to move.

`frame_offsets` is a tuple of numbers, specifying the offset to apply to
each key. It must either be the same length as the `key_indices` tuple, or
it must be a tuple of a single element, in which case all specified keys
will be shifted by the same offset.

Shifts the keys at the given indices by the offsets, specified in frames.

`smoothAutoSlopes(force: bool = False)`

Smooths the slopes of any keys with the auto slope flag set to true. If the
force parameter is set to True, smooths the slopes of all keys regardless
of the auto slope flag.

Smooths the slopes of any keys with the auto slope flag set to true.

`smoothAutoSlopesForKeys(start_index, end_index = -1, force: bool = False)`

Smooths the slopes of any keys in the given range which have the auto slope
flag set to true. If the force parameter is set to True, smooths the slopes
of all keys in the range regardless of the auto slope flag.

`start_index` is the index at which to start smoothing auto slopes

`end_index` is the index at which to stop smoothing slopes. If omitted, only
the key at the `start_index` will be smoothed.

Smooths the slopes of any keys in the given range which have the auto slope
flag set to true.

`addVertex(point)` → [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Creates a new vertex inside this channel primitive, adding it to the end of
the vertex list. You would typically call this method from the code of a
Python-defined SOP.

`point` is a [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") object that the new vertex will refer to. See
[hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") for information on the relationship between points and
vertices.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

See also:

- [hou.Geometry.createPoint](Geometry.html#createPoint)

Creates a new vertex inside this channel primitive, adding it to the end of
the vertex list.

`vertex(index)`

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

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

---

# hou.CopNode

_Kind: unknown_



[hou](index.html)

# hou.CopNode class

Represents a compositing node.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - [hou.Node](Node.html)  - [hou.OpNode](OpNode.html)  - **hou.CopNode** |

## Methods 

`setDisplayFlag(on)`

Turns the node’s display flag on or off. When the display flag is
on, the node’s image will appear in the image viewport.
The value of the `on` argument must be True or False.

Raises [hou.PermissionError](PermissionError.html) if the node is unwritable.

Turns the node’s display flag on or off.

`isDisplayFlagSet()` → `bool`

Returns True if the node’s display flag is turned on. Returns False
otherwise.

Returns True if the node’s display flag is turned on.

`setTemplateFlag(on)`

Turns the node’s template flag on or off.
The value of the `on` argument must be True or False.

Raises [hou.PermissionError](PermissionError.html) if the node is unwritable.

Turns the node’s template flag on or off.

`isTemplateFlagSet()` → `bool`

Returns True if the node’s template flag is turned on. Returns False
otherwise.

Returns True if the node’s template flag is turned on.

`setCompressFlag(on)`

Turns the node’s compress flag on or off. If the compress flag is True,
this node will not show a preview image in the Network View. If the
compress flag is False, a preview image will be shown in the Network View.
The value of the `on` argument must be True or False.

Raises [hou.PermissionError](PermissionError.html) if the node is unwritable.

Turns the node’s compress flag on or off.

`isCompressFlagSet()` → `bool`

Returns True if the node’s compress flag is turned on. Returns False
otherwise. The compress flag controls whether or not a preview image is
shown for this node in the Network View.

Returns True if the node’s compress flag is turned on.

`bypass(on)`

Turns the node’s bypass flag on or off. When the bypass flag is
on, the node will have no effect on the scene. The value of the
`on` argument must be True or False.

Raises [hou.PermissionError](PermissionError.html) if the node is unwritable.

Turns the node’s bypass flag on or off.

`isBypassed()` → `bool`

Returns True if the node’s bypass flag is turned on. Returns False
otherwise.

Returns True if the node’s bypass flag is turned on.

`displayNode()` → Node

If this is a subnet COP, return the COP inside the subnet with its display
flag on. Otherwise, return None.

If this is a subnet COP, return the COP inside the subnet with its display
flag on.

## Inputs and Outputs 

`inputDataTypes()` → tuple of `str`

Returns a tuple of all input data types for this node. Data types for input
connectors that are hidden are also included.

Returns a tuple of all input data types for this node.

`outputDataTypes()` → tuple of `str`

Returns a tuple of all output data types for this node. Data types for
output connectors that are hidden are also included.

Returns a tuple of all output data types for this node.

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

## Methods from [hou.Node](Node.html) 

`node(node_path)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or `None`

Return the node at the given path, or None if no such node exists. If
you pass in a relative path (i.e. the path does not start with `/`),
searches are performed relative to this node.

For example, to get the parent node of a node in the variable `n`, use
`n.node("..")`. To get a child node named `geo5`, use `n.node("geo5")`.
To get a sibling node named `light3`, use `n.node("../light3")`.

Note that the return value may be an instance of a subclass of Node. For
example, if the node being found is an object node, the return value
will be a [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") instance.

If the path is an absolute path (i.e. it starts with `/`), this
method is a shortcut for `hou.node(node_path)`. Otherwise, it is
a shortcut for `hou.node(self.path() + "/" + node_path)`. See also
[hou.node()](node_.html "Given a path string, return a Node object.  Return None if the path does not
refer to a node.").

Return the node at the given path, or None if no such node exists.

`nodes(node_path_tuple)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or `None`

This is like [node()](Node.html#node) but takes multiple paths and returns multiple Node objects. This is the equivalent of:

```
nodes = [self.node(path) for path in paths]
```

This is like node() but takes multiple paths and returns multiple Node objects.

`item(item_path)` → [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") or `None`

Return the network item at the given path, or None if no such item exists.
If you pass in a relative path (i.e. the path does not start with `/`),
searches are performed relative to this node.

If the path is an absolute path (i.e. it starts with `/`), this
method is a shortcut for `hou.item(node_path)`. Otherwise, it is
a shortcut for `hou.item(self.path() + "/" + item_path)`. See also
[hou.item()](item.html "Given a path string, return a NetworkMovableItem object.  Return None if
the path does not refer to an item.").

Note that the return value may be an instance of a subclass of
NetworkMovableItem. For example, if the item being found is an object node,
the return value will be a [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") instance. If the item is a
network box, the return value will be a [hou.NetworkBox](NetworkBox.html "Represents a network box.") instance.

Return the network item at the given path, or None if no such item exists.

`items(item_path_tuple)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") or `None`

This is like [item()](Node.html#item) but takes multiple paths and returns multiple NetworkMovableItem objects. This is the equivalent of:

```
items = [self.item(path) for path in paths]
```

This is like item() but takes multiple paths and returns multiple NetworkMovableItem objects.

`isNetwork()` → `bool`

Return `True` if this node is a network, in other words a node that may
contain child nodes. Otherwise return `False` which indicates that several
other methods such as [hou.Node.createNode](Node.html#createNode) will raise
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if they are called.

Return True if this node is a network, in other words a node that may
contain child nodes.

`isEditable()` → `bool`

If this node is not an HDA and not inside an HDA, this method returns True.

If this node is an HDA node, returns True if the node is unlocked,
False if it is locked (this is equivalent to
`not node.matchesCurrentDefinition()`).

If this node is inside a locked HDA node, this method returns True if
this node is or is inside an editable subnet within the locked HDA.
Otherwise it returns False.

This method reflects the ability of certain types of modifications to be
made to the children of this node. These modifications, such as wiring
nodes together, or setting flags are edits to the child nodes which also
affect the behavior of the parent or surrounding nodes. For example, to
determine if a node can have its display flag turned on, you would test
`node.parent().isEditable()`. For modifications to a node that are purely
internal to the node itself, such as modifying a parameter value, you
should test if `node.isEditableInsideLockedHDA()`.

If this node is not an HDA and not inside an HDA, this method returns True.

`children()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a list of nodes that are children of this node. Using the file
system analogy, a node’s children are like the contents of a
folder/directory.

To find the number of children nodes, use `len(node.children())`.

The order of the children in the result is the same as the user defined
ordering in Houdini. To see this order, switch the network view pane
into list mode, and ensure that the list order is set to **user defined**.
To reorder nodes, drag and drop them in the list.

```
def pc(node):
    '''Print the names of the children of a particular node.  This function
       can be handy when working interactively in the Python shell.'''
    for child in node.children():
        print child.name()

def ls():
    '''Print the names of the nodes under the current node.'''
    pc(hou.pwd())
```

The following expression evaluates to a list of children of a particular
node type:

```
[c for c in node.children() if c.type() == node_type]
```

Return a list of nodes that are children of this node.

`allItems()` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Return a tuple containing all the children of this node.
Unlike `children`, this method will also return
[hou.NetworkBox](NetworkBox.html "Represents a network box."), [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."),
[hou.StickyNote](StickyNote.html "Represents a sticky note."), and [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") objects.

Return a tuple containing all the children of this node.

`allSubChildren(top_down=True, recurse_in_locked_nodes=True, sync_delayed_definition=False)` → tuple of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Recursively return all sub children of this node. For example,
`hou.node("/").allSubChildren()` will return all the nodes in the hip
file.

top\_down

If True, this function will do a top-down traversal, placing a node
in the returned tuple before its children. If False, it will do
a bottom-up traversal, placing children before their parents.

recurse\_in\_locked\_nodes

If True, the function will recurse inside locked child nodes
(child nodes for which the `isEditable()` method returns `False`)
and include children of the locked child nodes in the returned tuple.

If False, the function will not recurse inside locked children nodes,
and children of the locked child nodes will not be included in the
returned tuple. (The locked child nodes, however, will be included.)

For example if ‹recurse\_in\_locked\_nodes› is `True` and
`hou.node("/obj/geo1")` contains a Platonic Solids node (a locked node),
then the tuple returned by `hou.node("/obj").allSubChildren()`
will include the Platonic Solids node and its child nodes. If
‹recurse\_in\_locked\_nodes› is `False`, the returned tuple will
contain the Platonic Solids node, but not its child nodes.

sync\_delayed\_definition

The contents of nodes may some times not be loaded until the
node is evaluated. To avoid expanding all nodes unnecessarily,
by default these are left un-expanded so the contents will
not be returned. Setting ‹sync\_delayed\_definition› to `True`
will recursively sync all children, fully instantiating the
entire network, and returning all the synced nodes.

Note that a tuple is returned, not a generator. This means that it is
safe to delete or create nodes while looping through the return value.

The following function deletes all children of a particular type that
appear anywhere inside a given node:

```
def removeSubChildrenOfType(node, node_type):
    '''Recursively delete all children of a particular type.'''
    for child in node.allSubChildren():
        if child.type() == node_type:
            child.destroy()
```

This code, for example, removes all the visibility SOPs anywhere under /obj:

```
>>> removeSubChildrenOfType(hou.node("/obj"), hou.sopNodeTypeCategory().nodeTypes()['visibility'])
```

Recursively return all sub children of this node.

`allSubItems(top_down=True, recurse_in_locked_nodes=True, sync_delayed_definition=False)` → tuple of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Recursively return all sub items (nodes, network boxes, sticky notes, etc.)
in this node. For example, `hou.node("/").allSubItems()` will return all
the node network items in the hip file.

Refer to [hou.Node.allSubChildren](Node.html#allSubChildren) for more information on the method
parameters.

Recursively return all sub items (nodes, network boxes, sticky notes, etc.)
in this node.

`allNodes()` → generator of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Recursively return a sequence of all nodes contained in this node including
this node. This method differs from [hou.Node.allSubChildren](Node.html#allSubChildren) in the
following ways:

- It includes this node in the returned sequence.
- It does not guarantee a top-down or bottom-up traversal order.
- The method is a generator and does not return a tuple so it is not safe
  to create or delete nodes while looping through the return value.

Here is an example of printing out the paths for all nodes under /obj:

```
root_node = hou.node("/obj")
for node in root_node.allNodes():
    print node.path()
```

Recursively return a sequence of all nodes contained in this node including
this node.

`glob(pattern, ignore_case=False)` → tuple of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of children nodes name matches the pattern.

The pattern may contain multiple pieces, separated by spaces. An asterisk
(`*`) in a pattern piece will match any character. By default, Houdini
will add the nodes from each pattern piece to those already matched.
However, if the pattern piece begins with a caret (`^`), Houdini will
remove the matches for that piece from the result.

By default the pattern match is case-sensitive. Set `ignore_case` to
True for case-insensitive pattern matching. Note that case insensitivity
only applies when matching node names. It does not apply when matching
group, network box or bundle names.

This method returns an empty tuple if you pass in an empty pattern.

```
>>> obj = hou.node("/obj")
>>> obj.createNode("geo", "geo1")
<hou.ObjNode of type geo at /obj/geo1>
>>> obj.createNode("geo", "geo2")
<hou.ObjNode of type geo at /obj/geo2>
>>> obj.createNode("geo", "grid")
<hou.ObjNode of type geo at /obj/grid>
>>> obj.createNode("geo", "garbage")
<hou.ObjNode of type geo at /obj/garbage>
>>> obj.createNode("geo", "box")
<hou.ObjNode of type geo at /obj/box>

>>> def names(nodes):
... return [node.name() for node in nodes]

>>> names(obj.glob("g*"))
['geo1', 'geo2', 'grid', 'garbage']
>>> names(obj.glob("ge* ga*"))
['geo1', 'geo2', 'garbage']
>>> names(obj.glob("g* ^ga*"))
['geo1', 'geo2', 'grid']
```

See also [hou.Node.recursiveGlob](Node.html#recursiveGlob).

Return a tuple of children nodes name matches the pattern.

`recursiveGlob(pattern, filter=hou.nodeTypeFilter.NoFilter, include_subnets=True)` → tuple of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Like [hou.Node.glob](Node.html#glob), return a tuple of children nodes whose name
matches the pattern. However, any matching child will have all its children
added, recursively. As well, the result may be filtered by node type.

Houdini first matches children nodes against the pattern, then recursively
adds the subchildren of matching children, and then applies the filter.

`pattern`

Child node names will be matched against this string pattern.
See [hou.Node.glob](Node.html#glob) and [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for information about the pattern syntax.
Note that if a child node matches the pattern and `include_subnets` is `True`, all of its subchildren will be added to the result (subject to filtering), regardless of the pattern.

`filter`

A [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enumeration value to limit matched nodes
to a particular type (e.g. object nodes, geometry object nodes,
surface shader SHOPs, etc.).

`include_subnets`

Specifies whether the children of a matching node will also be returned, regardless of the pattern.

The pattern and filter behavior is very similar to that used by node
bundles in Houdini. See [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the pattern is invalid.

Like hou.Node.glob, return a tuple of children nodes whose name
matches the pattern.

`createNode(node_type_name, node_name=None, run_init_scripts=True, load_contents=True, exact_type_name=False, force_valid_node_name=False)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Create a new node of type `node_type_name` as a child of this node.

`node_name`

The name of the new node. If not specified, Houdini appends a number
to the node type name, incrementing that number until a unique node
name is found. If you specify a name and a node already exists with
that name, Houdini will append a number to create a unique name.

`run_init_scripts`

If True, the initialization script associated with the node type will
be run on the new node.

`load_contents`

If True, any subnet contents will be loaded for custom subnet
operators.

`exact_type_name`

If True, the node’s type name will be exactly as specified in the
`node_type_name`. Otherwise, a preferred operator type that matches
the given `node_type_name` may be used. For example, the given “hda”
may match a newer version “hda::2.0”, or if there are two available
operators “namespaceA::hda” and “namespaceB::hda”, and the “namespaceB”
has precedence, then the created node will be of type “namespaceB::hda”.

`force_valid_node_name`

If True, then create a new node with a valid name even if
`node_name` is invalid. For example, if `node_name` is
=foo bar=, then the new node name becomes =foo\_bar=. If
`force_valid_node_name` is False and `node_name` is invalid,
then raise a [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the given node name is invalid and
`force_valid_node_name` is False.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot contain children.
Raises [hou.PermissionError](PermissionError.html) if this node is inside a locked asset.

```
>>> obj = hou.node("/obj")

# Let Houdini choose a name based on the node type name.
>>> obj.createNode("geo")
<hou.ObjNode of type geo at /obj/geo1>

# Let Houdini choose a unique name.
>>> obj.createNode("geo")
<hou.ObjNode of type geo at /obj/geo2>

# Give the node a specific name.
>>> obj.createNode("geo", "foo")
<hou.ObjNode of type geo at /obj/foo>

# Let Houdini create a unique name from our suggested name.  Also, don't
# run the geometry object init scripts so the contents are empty.
>>> obj.createNode("geo", "geo1", run_init_scripts=False)
<hou.ObjNode of type geo at /obj/geo3>
>>> obj.node("geo1").children()
(<hou.SopNode of type file at /obj/geo1/file1>,)
>>> obj.node("geo3").children()
()
```

Create a new node of type node\_type\_name as a child of this node.

`destroy(disable_safety_checks=False)`

Delete this node.

If you call methods on a Node instance after it has been destroyed, Houdini
will raise [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.").

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you try to delete a node inside a
locked asset.

When `disable_safety_checks` is `True`, this disables safety checks that
might otherwise crash Houdini when this method is called while nodes are
cooking.

Delete this node.

`copyItems(items, channel_reference_originals = False, relative_references = True, connect_outputs_to_multi_inputs = True)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Create copies of all specified items in this network. The items do not
need to be children of this network, but all items must be contained in
the same parent network.

If `channel_reference_originals` is True, the parameters of all new nodes
are set to channel reference the original nodes. If a copied node is a
sub-network, only the top level node establishes channel references to the
original. Child nodes inside the sub-network will be simple copies of the
original child nodes. The `relative_references` parameter controls whether
the channel references use relative or absolute paths to the source nodes.

If `connect_outputs_to_multi_inputs` is True, and any items being copied
have outputs connected to a multi-input node (like a Merge), then the new
item copies will also be connected to the multi-input node. Normally
copied nodes do not have any outputs to nodes outside the copied set.

Returns a `tuple` of all the new network items.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot contain children.
Raises [hou.PermissionError](PermissionError.html) if this node is inside a locked asset.

Create copies of all specified items in this network.

`deleteItems(items, disable_safety_checks=False)`

Destroys all the items in the provided tuple of
[hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects. This is significantly more efficient
than looping over the items and calling `destroy()` on each one. It also
safely handles cases where one object may not be allowed to be deleted
unless another object is also deleted.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if one or more of the provided items is
not a child of this node.
Raises [hou.PermissionError](PermissionError.html) if this node is or is inside a locked
digital asset.

When `disable_safety_checks` is `True`, this disables safety checks that
might otherwise crash Houdini when this method is called while nodes are
cooking.

Destroys all the items in the provided tuple of
hou.NetworkMovableItem objects.

`canCreateDigitalAsset()` → bool

Return `True` if a digital asset can be created from this node (for example, whether [hou.OpNode.createDigitalAsset](OpNode.html#createDigitalAsset) can succeed).

Return True if a digital asset can be created from this node (for example, whether hou.OpNode.createDigitalAsset can succeed).

`isCurrent()` → `bool`

Return a boolean to indicate of the node is the last selected node in its
network.

Each network (i.e. node containing children) stores its own list of
selected nodes, and the last selected node has special meaning. For
example, it is the node displayed in unpinned parameter panes.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.") to get a tuple of all the selected nodes
in all networks in Houdini. The last node in this list also has special
meaning in Houdini, and corresponds to the global current node.

Return a boolean to indicate of the node is the last selected node in its
network.

`setCurrent(on, clear_all_selected=False)`

Set or unset this node as the last selected one.

Each network (i.e. node containing children) stores its own list of
selected nodes, and the last selected node has special meaning. For
example, it is the node displayed in unpinned parameter panes.

If `on` is True, this node will become the last selected node. If it
is False and this node was the last selected one, it will be unselected
and the second-last selected node will become the last selected node.

If `clear_all_selected` is true, Houdini will unselect every node in
this network before performing the operation.

See also [hou.Node.setSelected](Node.html#setSelected) and [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Set or unset this node as the last selected one.

`selectedChildren(include_hidden=False, include_hidden_support_nodes=False)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple containing the children of this node that are selected.
Note that the last selected node has special meaning, and can also be
retrieved with [hou.Node.isCurrent](Node.html#isCurrent).

`include_hidden`

If False, hidden nodes are not included in the result, even if they
are selected.

`include_hidden_support_nodes`

If True, include in the returned tuple any hidden nodes that exist
solely to support nodes that are actually selected. This specifically
refers to VOP Parameter nodes, but may include other support nodes
as well.

The following example will print the names of all selected objects in
`/obj`:

```
for n in hou.node("/obj").selectedChildren():
    print n.name()
```

To find the total number of selected children nodes, use
`len(node.selectedChildren())`.

Return a tuple containing the children of this node that are selected.

`selectedItems(include_hidden=False, include_hidden_support_nodes=False)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Return a tuple containing the children of this node that are selected.
Unlike `selectedChildren`, this method will also return any selected
[hou.NetworkBox](NetworkBox.html "Represents a network box."), [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."),
[hou.StickyNote](StickyNote.html "Represents a sticky note."), and [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") objects.

`include_hidden`

If False, hidden nodes are not included in the result, even if they
are selected. Other network item types cannot be hidden, and so are
unaffected by the value of this parameter.

`include_hidden_support_nodes`

If True, include in the returned tuple any hidden nodes that exist
solely to support nodes that are actually selected. This specifically
refers to VOP Parameter nodes, but may include other support nodes
as well.

The following example will print the positions of all selected items in
`/obj`:

```
for n in hou.node("/obj").selectedItems():
    print n.position()
```

Return a tuple containing the children of this node that are selected.

`numItems(item_type=None, selected_only=False, include_hidden=False)` → `int`

Return the number of children of this node that are selected and are of
the type specified by `item_type`.

`item_type`

If `None`, the total number of selected items of any type is returned.
If a [hou.networkItemType](networkItemType.html "<Summary>") value is provided, the number of
selected items of that type is returned.

`selected_only`

If `True`, only selected items are counted.

`include_hidden`

If `False`, hidden nodes are not included in the result, even if they
are selected. Other network item types cannot be hidden, and so are
unaffected by the value of this parameter.

Return the number of children of this node that are selected and are of
the type specified by item\_type.

`type()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return the [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") object for this node.

For example, all camera node instances share the same node type.

Return the hou.NodeType object for this node.

`childTypeCategory()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Return the [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") corresponding to the children of
this node. For example, if this node is a geometry object, the children
are SOPs. If it is an object subnet, the children are objects.

Return the hou.NodeTypeCategory corresponding to the children of
this node.

`inputs()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of the nodes connected to this node’s inputs. If an input
is connected to a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), the node connected to the
corresponding input on the parent subnet is returned. In other words the
presence of the indirect input is hidden. This means the resulting nodes
may not all be siblings of the calling node.

If a particular input is not connected (or is connected to an indirect
input and the corresponding subnet parent input is not connected), a
`None` value is placed in the tuple at that location.

Return a tuple of the nodes connected to this node’s inputs.

`input(inputidx)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node connected to specified input of this node.
If an input is connected to a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), the node
connected to the corresponding input on the parent subnet is returned. In
other words the presence of the indirect input is hidden. This means the
resulting nodes may not all be siblings of the calling node.

If the input is not connected (or is connected to an indirect
input and the corresponding subnet parent input is not connected), a
`None` value is returned.

Return the node connected to specified input of this node.

`inputFollowingOutputs(inputidx)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node connected to specified input of this node.
If an input is connected to a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), the node
connected to the corresponding input on the parent subnet is returned. In
other words the presence of the indirect input is hidden. This means the
resulting nodes may not all be siblings of the calling node.

In addition, if the input is connected to a non-primary output in SOPs,
the returned node will be the node inside of the SOP network rather
than the subnet itself. This can be used for code that doesn’t
understand multiple outputs as it will attempt to resolve the
node whose first output matches the input of this node.

If the input is not connected (or is connected to an indirect
input and the corresponding subnet parent input is not connected), a
`None` value is returned.

Return the node connected to specified input of this node.

`outputs()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of the nodes connected to this node’s outputs.

This method is a shortcut for `[connection.outputNode() for connection in
self.outputConnections()]`.

Return a tuple of the nodes connected to this node’s outputs.

`inputConnections()` → `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Returns a tuple of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") objects for the connections
coming into the top of this node. The tuple will have a length equal to
the number of connections coming into the node. Returns an empty tuple
if nothing is connected to this node.

To get a list of the connected nodes themselves, use [hou.Node.inputs](Node.html#inputs).
To get a list of all possible connection sites (whether or not anything
is connected to them), use [hou.Node.inputConnectors](Node.html#inputConnectors).

```
>>> cookie = hou.node("/obj").createNode("geo").createNode("cookie")
>>> cookie.setInput(1, cookie.parent().createNode("box"))
>>> cookie.inputConnections()
(<hou.NodeConnection from grid1 output 0 to cookie input 1>,)
>>> cookie.inputConnectors()
((), (<hou.NodeConnection from grid1 output 0 to cookie input 1>,))
```

See also [hou.Node.inputConnectors](Node.html#inputConnectors).

Returns a tuple of hou.NodeConnection objects for the connections
coming into the top of this node.

`outputConnections()` → `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Return a tuple of NodeConnection objects for the connections going out of
the bottom of this node. If nothing is wired into the output of this
node, return an empty tuple.

To get a list of the connected nodes themselves, use
[hou.Node.outputs](Node.html#outputs).

Note that this method is a shortcut for: `reduce(lambda a, b: a+b,
self.outputConnectors(), ())`. Since most nodes have only one output
connector, though, this method is usually equivalent to
`self.outputConnectors()[0]`.

```
>>> box = hou.node("/obj").createNode("geo").createNode("box")
>>> box.parent().createNode("xform").setFirstInput(box)
>>> box.parent().createNode("subdivide").setFirstInput(box)
>>> box.outputConnections()
(<hou.NodeConnection from box1 output 0 to xform1 output 0>, <hou.NodeConnection from box1 output 0 to subdivide1 input 0>)
```

See also [hou.node.outputConnectors](node.html#outputConnectors).

Return a tuple of NodeConnection objects for the connections going out of
the bottom of this node.

`inputConnectors()` → `tuple` of `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Return a tuple of tuples of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") objects. The length
of the result tuple is equal to the maximum number of inputs that can be
connected to this node. Each subtuple contains exactly one node
connection if something is wired into the connector; otherwise it is the
empty tuple.

See also [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") and [hou.Node.inputConnections](Node.html#inputConnections).

Return a tuple of tuples of hou.NodeConnection objects.

`outputConnectors()` → `tuple` of `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Return a tuple of tuples of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") objects. The length
of the result tuple is equal to the number of output connectors on this
node. Each subtuple contains all the connections going out of that
connector, and is empty if nothing is wired to that connector.

```
>>> split = hou.node("/obj").createNode("dopnet").createNode("split")
>>> split.parent().createNode("rbdsolver").setFirstInput(split)
>>> split.parent().createNode("gravity").setFirstInput(split, 1)
>>> split.parent().createNode("merge").setFirstInput(split, 1)
>>> split.outputConnectors()
((<hou.NodeConnection from split1 output 0 to rbdsolver1 input 0>,), (<hou.NodeConnection from split1 output 1 to gravity2 input 0>, <hou.NodeConnection from split1 output 1 to merge1 input 0>), (), ())
```

See also [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") and [hou.Node.outputConnections](Node.html#outputConnections).

Return a tuple of tuples of hou.NodeConnection objects.

`indirectInputs()` → `tuple` of [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.")

Return the hou.SubnetIndirectInput objects of a subnet.

Raises [hou.InvalidNodeType](InvalidNodeType.html "Raised if you try to call a method on a Node that doesn’t support it.") if this node is not a subnetwork.

Return the hou.SubnetIndirectInput objects of a subnet.

`subnetOutputs()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the child output nodes of a subnetwork.

Certain networks, such as SOPs, have special Output nodes to override
the canonical Display or Render nodes and allow multiple outputs.
If any output nodes are present, this returns a list of those
nodes. If no output nodes are present, either the display or
render node is returned depending on if the target of cooking
is the display or an output driver. If the node has no children,
an empty list is returned.

Return the child output nodes of a subnetwork.

`inputAncestors(include_ref_inputs=True, follow_subnets=False, only_used_inputs=False)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of all input ancestors of this node. If include\_ref\_inputs
is False, then reference inputs are not traversed. If follow\_subnets is
True, then instead of treating subnetwork nodes as a single node, we also
traverse its children starting with its display node. If only\_used\_inputs
is True, we only traverse nodes that were involved in the last cook.

See also the `inputs()` method.

Return a tuple of all input ancestors of this node.

`inputIndex(input_name)`

Obtains an index of a node input that has the given name.

For the node categories that use input names, it returns the index
of the input with the given name. For VOP nodes, the name may also be
a node parameter name that has a corresponding input.

Obtains an index of a node input that has the given name.

`outputIndex(output_name)`

Obtains an index of a node output that has the given name.

For the node categories that use input names, it returns the index
of the output with the given name.

Obtains an index of a node output that has the given name.

`setInput(input_index, item_to_become_input, output_index=0)`

If `item_to_become_input` is not None, connect the output connector of
another node to an input connector of this node. Otherwise, disconnect
anything connected to the input connector.

input\_index

The index of this node’s input connector.

item\_to\_become\_input

If `None` this method disconnects everything from the input connector.
If a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), this method
connects its output to this node’s input connector.

output\_index

The index of the other node’s output connector.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if `output_index` is invalid. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `item_to_become_input` is not in the same
network as this node. Raises [hou.PermissionError](PermissionError.html) if the node is
inside a locked asset.

If item\_to\_become\_input is not None, connect the output connector of
another node to an input connector of this node.

`setNamedInput(input_name, item_to_become_input, output_name_or_index)`

Connects an input on this node, specified by input\_name, to an output on
the item\_to\_become\_input, specified by either an output name or an
an output index.

Connects an input on this node, specified by input\_name, to an output on
the item\_to\_become\_input, specified by either an output name or an
an output index.

`setFirstInput(item_to_become_input, output_index=0)`

A shortcut for `self.setInput(0, item_to_become_input)`. See
[hou.Node.setInput](Node.html#setInput) for more information.

A shortcut for self.setInput(0, item\_to\_become\_input).

`setNextInput(item_to_become_input, output_index=0, unordered_only=False)`

Connect the output connector from another node into the first unconnected
input connector or a multi-input connector of this node. If a node has
some ordered inputs followed by a multi-input connector, the
`unordered_only` parameter can be used to force the input to connect to
the unordered multi-input connection instead of any of the ordered input
which may not be connected.

This method is roughly equivalent to:

```
for input_index, connectors in enumerate(self.inputConnectors()):
    if len(connectors) == 0:
        self.setInput(input_index, item_to_become_input, output_index)
    raise hou.InvalidInput("All inputs are connected")
```

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if all inputs are connected. See
[hou.Node.setInput](Node.html#setInput) for more information.

Connect the output connector from another node into the first unconnected
input connector or a multi-input connector of this node.

`insertInput(input_index, item_to_become_input, output_index=0)`

Insert an input wire. In other words, for each input connector after
input\_index, shift the contents of that input connector to the next
one, and then call [hou.Node.setInput](Node.html#setInput). See [hou.Node.setInput](Node.html#setInput)
for the meanings of the parameters.

Insert an input wire.

`numOrderedInputs()` → `int`

Some nodes can have a small number of dedicated inputs with specific
meanings, followed by an arbitrary number of additional inputs, where
gaps are not permitted between the inputs (these are referred to as
unordered inputs). This is common in DOP nodes such as the
[![](../../icons/DOP/multisolver.svg)Multiple Solver DOP](../../nodes/dop/multisolver.html). This function returns the
number of dedicated (or ordered) inputs that occur before the unordered
inputs begin. This function will only return non-zero values if the
[hou.NodeType.hasUnorderedInputs](NodeType.html#hasUnorderedInputs) function for this node’s
[hou.Node.type](Node.html#type) object returns `True`.

Some nodes can have a small number of dedicated inputs with specific
meanings, followed by an arbitrary number of additional inputs, where
gaps are not permitted between the inputs (these are referred to as
unordered inputs).

`createInputNode(input_index, node_type_name, node_name=None, run_init_scripts=True, load_contents=True, bool exact_type_name=False)`

Create a new node and connect it to one of this node’s inputs. Return the
new node.

input\_index

The index of this node’s input connector.

node\_type\_name

The name of the type of node to create. See the
[createNode](Node.html#createNode) method for more information.

node\_name

See the [createNode](Node.html#createNode) method for more
information.

run\_init\_scripts

See the [createNode](Node.html#createNode) method for more
information.

load\_contents

See the [createNode](Node.html#createNode) method for more
information.

exact\_type\_name

See the [createNode](Node.html#createNode) method for more
information.

See also the [createOutputNode](Node.html#createOutputNode) method.

Create a new node and connect it to one of this node’s inputs.

`createOutputNode(node_type_name, node_name=None, run_init_scripts=True, load_contents=True, bool exact_type_name=False)`

Create a new node and connect its first input to this node’s (first) output.
Return the new node.

See the [createNode](Node.html#createNode) method for more information
on the parameters.

See also the [createInputNode](Node.html#createInputNode) method.

Create a new node and connect its first input to this node’s (first) output.

`inputNames()` → tuple of `str`

Returns a tuple of all input names for this node. Names for input
connectors that are hidden are also included.

Returns a tuple of all input names for this node.

`inputLabels()` → tuple of `str`

Returns a tuple of all input labels for this node. Labels for input
connectors that are hidden are also included.

Returns a tuple of all input labels for this node.

`outputNames()` → tuple of `str`

Returns a tuple of all output names for this node.

Returns a tuple of all output names for this node.

`outputLabels()` → tuple of `str`

Returns a tuple of all output labels for this node.

Returns a tuple of all output labels for this node.

`editableInputStrings(input_index)` → `dict` of `str` to `str`

Return a dictionary of the string key/value pairs associated with the
specified input index. The purpose of these strings may vary from one
node type to another.

This method will raise an exception if the node type does not use this
feature. Use [hasEditableInputData](NodeType.html#hasEditableInputData)
to determine if a node type supports editable input data.

Return a dictionary of the string key/value pairs associated with the
specified input index.

`editableInputString(input_index, key)` → `str`

Return the string associated with the specified input index and key.
The purpose of this string may vary from one node type to another.

This method will raise an exception if the node type does not use this
feature. Use [hasEditableInputData](NodeType.html#hasEditableInputData)
to determine if a node type supports editable input data.

Return the string associated with the specified input index and key.

`setEditableInputString(input_index, key, value)`

Sets a string value associated with the specified input index and key.
The purpose of this string may vary from one node type to another.

This method will raise an exception if the node type does not use this
feature. Use [hasEditableInputData](NodeType.html#hasEditableInputData)
to determine if a node type supports editable input data.

Sets a string value associated with the specified input index and key.

`isSubNetwork()` → `bool`

Return True if the node is a sub-network and False otherwise.

Return True if the node is a sub-network and False otherwise.

`collapseIntoSubnet(child_nodes, subnet_name=None, subnet_type=None)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Given a sequence of children nodes of this node, collapse them into a
subnetwork. In other words, create a subnet inside this node’s network
and move the specified children of this network inside that subnet.

child\_nodes

The children nodes of this node that will go in the new subnet.

subnet\_name

The name for the new subnet node, or None if you want Houdini to
automatically choose a name.

subnet\_type

The type for the new subnet node, or None if you want Houdini to
automatically choose a primary subnetwork type, which is recommended.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a node inside `child_nodes` is not
a child of this network, or if `child_nodes` is an empty sequence.

This example function takes a single node and replaces it with a subnet,
moving the node into the subnet..

```
def collapseSingleNodeIntoSubnet(node, subnet_name=None):
    node.parent().collapseIntoSubnet((node,), subnet_name=None)
```

Given a sequence of children nodes of this node, collapse them into a
subnetwork.

`extractAndDelete()` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Move the children of this subnet node to become siblings of this node, and
then delete this node. The method is the opposite of
`collapseIntoSubnet()`. Returns a tuple containing all extracted items.

Raises [hou.InvalidNodeType](InvalidNodeType.html "Raised if you try to call a method on a Node that doesn’t support it.") if this node is not a subnetwork.

Move the children of this subnet node to become siblings of this node, and
then delete this node.

`comment()` → `str`

Return the node’s comment string.

Return the node’s comment string.

`setComment(comment)`

Sets the comment associated with this node.
See also `appendComment()`.

Sets the comment associated with this node.

`appendComment(comment)`

Appends the given text to the comment associated with this node.

Appends the given text to the comment associated with this node.

`isDisplayDescriptiveNameFlagSet()` → `bool`

Return a boolean to indicate of the node should display its
descriptive name in the network editor.

Return a boolean to indicate of the node should display its
descriptive name in the network editor.

`setDisplayDescriptiveNameFlag(on)`

Set or unset whether this node should display its descriptive
name in the network editor.

Set or unset whether this node should display its descriptive
name in the network editor.

`creator()` → Node

Returns the first parent of different type from this node. For simple
networks this will be the same as parent(), but if the parent is
the same node type, eg, both are SOPs, the process is repeated until
a different type is found. This is useful for finding the container
node, for example, the Object that a SOP is in, without having to
worry about nested SOP networks. Note that SOPs do not always have
Objects as parents, however!

Returns the first parent of different type from this node.

`moveToGoodPosition(relative_to_inputs=True, move_inputs=True, move_outputs=True, move_unconnected=True)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Moves a node to a well-spaced position near its inputs or outputs and
returns the new position of the node.

Moves a node to a well-spaced position near its inputs or outputs and
returns the new position of the node.

`layoutChildren(items=(), horizontal_spacing=-1.0, vertical_spacing=-1.0)`

Automatically position all or some children of this node in the network
editor.

items

A sequence of child [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects to position.
This may include nodes, dots, and/or subnet inputs. If this sequence
is empty, this method will reposition all child items of this node.

horizontal\_spacing

A fraction of the width and height of a tile that affects the space
between nodes with common inputs. If this parameter is -1, Houdini
uses the default spacing.

vertical\_spacing

A fraction of the width and height of a tile that affects the space
between a node and its output nodes. If this parameter is -1, Houdini
uses the default spacing.

Automatically position all or some children of this node in the network
editor.

`isHidden()`

Return whether the node is hidden in the network editor. Note that Houdini
also uses the term “exposed” to refer to nodes that are not hidden.

If a visible node is connected to a hidden node, the network editor will
display dashed lines for the wire going from the visible node to the hidden
node.

See also [hou.Node.hide](Node.html#hide).

Return whether the node is hidden in the network editor.

`hide(on)`

Hide or show a node in the network editor. See [hou.Node.isHidden](Node.html#isHidden)
for more information about hidden nodes.

Hide or show a node in the network editor.

`errors()` → `tuple` of `str`

Return the text of any errors from the last cook of this node,
or an empty tuple if there were no errors.

Return the text of any errors from the last cook of this node,
or an empty tuple if there were no errors.

`warnings()` → `tuple` of `str`

Return the text of any warnings from the last cook of this node,
or an empty tuple if there were no warnings.

Return the text of any warnings from the last cook of this node,
or an empty tuple if there were no warnings.

`messages()` → `tuple` of `str`

Return the text of any messages from the last cook of this node,
or an empty tuple if there were no messages.

Return the text of any messages from the last cook of this node,
or an empty tuple if there were no messages.

`networkBoxes()` → tuple of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a list of the network boxes inside this node.

Return a list of the network boxes inside this node.

`iterNetworkBoxes()` → generator of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a generator that iterates through all the network boxes inside this
node.

Return a generator that iterates through all the network boxes inside this
node.

`findNetworkBox(name)` → [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a network box with the given name inside this node, or `None` if
no network box with the given name exists.

Return a network box with the given name inside this node, or None if
no network box with the given name exists.

`findNetworkBoxes(pattern)` → `tuple` of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a list of network boxes inside this node whose names match a
pattern.

Return a list of network boxes inside this node whose names match a
pattern.

`createNetworkBox(name=None)` → [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Creates a network box inside this network. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.")
if this node is not a network.

If you don’t specify a `name`, Houdini gives the box a default name.

Network box names are not displayed in the network editor pane. Instead, a
“comment” can be specified with the [hou.NetworkBox.setComment](NetworkBox.html#setComment)
method, and this comment will appear in the title bar of the network box.

Creates a network box inside this network.

`copyNetworkBox(network_box_to_copy, new_name=None, channel_reference_original=False)` → [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Copies a network box and returns the copy.

If `new_name` is given, the network box will be copied to a new network box
named new\_name (a different name will be generated if there is already a
network box with that name).

If `channel_reference_original` is `True`, all operators created by the copy
will have their animatable parameters set to reference the original
operators.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node is not a network or if the
node child type does not match the network box’s node type.

Copies a network box and returns the copy.

`stickyNotes()` → tuple of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a list of the sticky notes inside this node.

Return a list of the sticky notes inside this node.

`iterStickyNotes()` → generator of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a generator that iterates through all the sticky notes inside this
node.

Return a generator that iterates through all the sticky notes inside this
node.

`findStickyNote(name)` → [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a sticky note with the given name inside this node, or `None` if
no sticky note with the given name exists.

Return a sticky note with the given name inside this node, or None if
no sticky note with the given name exists.

`findStickyNotes(pattern)` → `tuple` of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a list of sticky notes inside this node whose names match a
pattern.

Return a list of sticky notes inside this node whose names match a
pattern.

`createStickyNote(name=None)` → [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Creates a sticky note inside this network. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.")
if this node is not a network.

If you don’t specify a `name`, Houdini gives the note a default name.

Creates a sticky note inside this network.

`copyStickyNote(network_box_to_copy, new_name=None)` → [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Copies a sticky note and returns the copy.

If `new_name` is given, the sticky note will be copied to a new sticky note
named new\_name (a different name will be generated if there is already a
sticky note with that name).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node is not a network or if the
node child type does not match the sticky note’s node type.

Copies a sticky note and returns the copy.

`createNetworkDot()` → [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.")

Creates a network dot inside this network. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.")
if this node is not a network.

Creates a network dot inside this network.

`networkDots()` → `tuple` of [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.")

Returns a tuple of all dots in this network.

Returns a tuple of all dots in this network.

`copyItemsToClipboard(items)`

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save them to the clipboard so they can be pasted into this or another
network.

items

A sequence of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")s that are children of this
node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the nodes or network boxes
are node children of this node.
Raises [hou.PermissionError](PermissionError.html) if you do not have permission to read
the contents of this node.

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save them to the clipboard so they can be pasted into this or another
network.

`pasteItemsFromClipboard(position = None)`

Load the contents of a file saved with [hou.Node.copyItemsToClipboard](Node.html#copyItemsToClipboard)
into the contents of this node. If the `position` parameter is given as a
tuple of two float values (or equivalent, like a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")), the
pasted items are moved such that they are centered around the provided
position.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node is not a network, or if
there are errors loading the items from the clipboard. Raises
[hou.PermissionError](PermissionError.html) if this node is a locked instance of a
digital asset.

Load the contents of a file saved with hou.Node.copyItemsToClipboard
into the contents of this node.

`__eq__(node)` → `bool`

Implements `==` between `Node` objects.

For example, hou.root() == hou.node(“/”) will return `True`.

There can be multiple Python `Node` objects for the same Houdini node.
Two identical calls to `hou.node()` will return different Python `Node`
objects, with each representing the same Houdini node. Comparing these nodes
using `==` (which calls `__eq__`) will return `True`, while comparing them
using `is` (the object identity test) will return `False`.

Implements == between Node objects.

`__ne__(node)` → `bool`

Implements `!=` between `Node` objects. See `__eq__()`.

Implements != between Node objects.

`setUserData(name, value)`

Add/set a named string on this node instance.

`name`

A unique name (key) for the user-defined data. By using different
names, you can attach multiple pieces of user-defined data to a node.

`value`

The string to store.

This name/value pair is stored with the hip file and is included in the
output from [opscript](../../commands/opscript.html "Prints the commands necessary to recreate an operator.") and [hou.Node.asCode](Node.html#asCode).

The following example illustrates how to set, access, and delete
user-defined data:

```
>>> n = hou.node("/obj").createNode("geo")
>>> n.setUserData("my data", "my data value")
>>> n.userData("my data")
'my data value'
>>> n.userDataDict()
{'my data': 'my data value'}
>>> n.destroyUserData("my data")
>>> n.userDataDict()
{}
>>> print n.userData("my data")
None
```

See [per-node user-defined data](../nodeuserdata.html "You can use HOM to store and retrieve arbitrary data on individual nodes.") for more information
and examples.

Tip

If you prefix a user data key with `nodeinfo_`, the key (without the prefix) and the value will be shown as a custom field in the [node info popup window](../../network/nodes.html#info).

Add/set a named string on this node instance.

`userDataDict()` → `dict` of `str` to `str`

Return a dictionary containing all the user-defined name/string pairs
for this node.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

Return a dictionary containing all the user-defined name/string pairs
for this node.

`userData(name)` → `str` or `None`

Return the user-defined data with this name, or `None` if no data with this
name exists.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

This method can be implemented as follows:

```
def userData(self, name):
    return self.userDataDict().get(name)
```

Return the user-defined data with this name, or None if no data with this
name exists.

`destroyUserData(name, must_exist=True)`

Remove the user-defined data with this name.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no user data with this name exists
and must\_exist is True.

Remove the user-defined data with this name.

`clearUserDataDict()`

Remove all user-defined data.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

Remove all user-defined data.

`isFlagReadable(flag)` → `bool`

Return True if the specified flag is readable and False otherwise.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Return True if the specified flag is readable and False otherwise.

`isFlagWritable(flag)` → `bool`

Return True if the specified flag is writable and False otherwise.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Return True if the specified flag is writable and False otherwise.

`isGenericFlagSet(flag)` → `bool`

Returns the value of the specific flag.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Returns the value of the specific flag.

`setGenericFlag(flag, value)`

Sets the value of the specified flag based on the `bool` `value` argument.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Sets the value of the specified flag based on the bool value argument.

## Methods from [hou.OpNode](OpNode.html) 

`createOrMoveVisualizer(output_index)`

Creates a node for visualizing the data from a particular output of this
node. If a visualizer node already exists in the current network, it is
moved and connected to the specified `output_index`. This method is only
implemented for SOP and VOP nodes. Other node types do nothing when
this method is called.

Creates a node for visualizing the data from a particular output of this
node.

`copyTo(destination_node)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Copy this node to a new place in the node hierarchy. The new node is placed
inside the given destination node. This method returns the new node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the destination node cannot contain the new node.
Raises [hou.PermissionError](PermissionError.html) if the destination node is inside a locked asset.

Copy this node to a new place in the node hierarchy.

`parm(parm_path)` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or `None`

Return the parameter at the given path, or `None` if the parameter
doesn’t exist.

Return the parameter at the given path, or None if the parameter
doesn’t exist.

`globParms(pattern, ignore_case=False, search_label=False, single_pattern=False)` → tuple of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a tuple of parameters matching the pattern.

The pattern may contain multiple pieces, separated by spaces. An asterisk
(`*`) in a pattern piece will match any character. By default, Houdini
will add the parameters from each pattern piece to those already matched.
However, if the pattern piece begins with a caret (`^`), Houdini will
remove the matches for that piece from the result.

By default the pattern match is case-sensitive. Set `ignore_case` to
True for case-insensitive pattern matching. Note that case insensitivity
only applies when matching node and parameter names. It does not apply
when matching group, network box or bundle names.

By default, only parameters with names matching the pattern are returned. Set `search_label`
to True to also return parameters with labels matching the pattern.

If `single_pattern` is True, the pattern will be treated as one pattern even if there are spaces in the pattern.

This method returns an empty tuple if you pass in an empty pattern.

Return a tuple of parameters matching the pattern.

`evalParm(parm_path)` → `int`, `float`, or `str`

Evaluates the specified parameter and returns the result.

Evaluates the specified parameter and returns the result.

`parms()` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of the parameters on this node.

Return a list of the parameters on this node.

`parmsReferencingThis()` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of the parameters that reference this node.

Return a list of the parameters that reference this node.

`allParms()` → generator of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Recursively return a sequence of all the parameters on all of the nodes
contained in this node including this node.

This method is a generator and does not return a tuple.

Here is an example of printing out the parameter paths for all nodes under /obj:

```
root_node = hou.node("/obj")
for parm in root_node.allParms():
    print parm.path()
```

Recursively return a sequence of all the parameters on all of the nodes
contained in this node including this node.

`setParms(parm_dict)`

Given a dictionary mapping parm names to values, set each of the
corresponding parms on this node to the given value in the dictionary.

The following example sets the `tx` and `sy` parameters at once:

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.setParms({"tx": 1, "sy": 3})
```

The names are tried against both parameters and parmameter tuples, so
the base name can also be used:

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.setParms({"t": (1, 2, 3), "s": (3, 3, 3)})
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parameter names are not
valid.

See also the [setParmExpressions](Node.html#setParmExpressions) method.

Given a dictionary mapping parm names to values, set each of the
corresponding parms on this node to the given value in the dictionary.

`setParmsPending(parm_dict)`

Given a dictionary mapping parm names to values, sets the pending value of
each of the corresponding parms on this node. Supports both parameters
and parameter tuples.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parameter names are not
valid.

See also the [setPending](Parm.html#setPending) method.

Given a dictionary mapping parm names to values, sets the pending value of
each of the corresponding parms on this node.

`setParmExpressions(parm_dict, language=None, replace_expressions=True)`

Given a dictionary mapping parm names to expression strings, set each of
the corresponding parms on this node to the given expression string in
the dictionary.

See [hou.Parm.setExpression](Parm.html#setExpression) for a description of the `language` and
`replace_expressions` parms.

The following example expressions set the `tx` and `sy` parameters at once:

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.setParmExpressions({"tx": 'ch("ty")', "sy": "sin($F)"})
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parameter names are not
valid.

See also the [setParms](Node.html#setParms) method.

Given a dictionary mapping parm names to expression strings, set each of
the corresponding parms on this node to the given expression string in
the dictionary.

`parmTuple(parm_path)` → [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") or `None`

Return the parm tuple at the given path, or `None` if it doesn’t exist.

This method is similar to `parm()`, except it returns a
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instead of a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.").

Return the parm tuple at the given path, or None if it doesn’t exist.

`evalParmTuple(parm_path)` → `tuple` of `int`, `float`, or `str`

Evaluates the specified parameter tuple and returns the result.

Evaluates the specified parameter tuple and returns the result.

`parmTuples()` → `tuple` of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Return a list of all parameter tuples on this node.

This method is similar to `parms()`, except it returns a list of
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instead of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.").

Return a list of all parameter tuples on this node.

`parmsInFolder(folder_names)` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of parameters in a folder on this node. Returns all
parameters in the folder and its subfolders (if any).

folder\_names

A sequence of folder name strings. For example, to get a list of the
parameters in the Shading folder of the Render folder, use
`("Render", "Shading")`. Note that by folder name, we mean the label
used in the parameter dialog, not the internal parameter name.

If this sequence is empty, the method returns all parameters on the
node, the same as if you called `parms()`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the folder specified by `folder_names`
does not exist.

For example, suppose a node had a Render folder that contained a Shading
subfolder. Then this line of code would return the parameters in the
Render folder:

```
# Note the trailing comma after "Render" to tell Python that "Render" is
# contained in a tuple/sequence as opposed to just a single string with
# parentheses around it.
>>> node.parmsInFolder(("Render", ))
```

And this line of code would return the parameters in the Shading subfolder.

```
>>> node.parmsInFolder(("Render", "Shading"))
```

See also [hou.Parm.containingFolders](Parm.html#containingFolders)
and [hou.Parm.containingFolderSetParmTuples](Parm.html#containingFolderSetParmTuples)

Note that this method does not work for multi-parameters,
which behave similar to folder parameters. To get a list of parameters
in a multi-parameter, call [hou.Parm.multiParmInstances](Parm.html#multiParmInstances).

Return a list of parameters in a folder on this node.

`parmTuplesInFolder(folder_names)` → tuple of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Return a list of the parameter tuples in a folder on this node.
This method is similar to `parmsInFolder()`, except it returns a list of
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instead of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple."). See `parmsInFolder()`
above for information about the arguments.

See also [hou.Parm.containingFolders](Parm.html#containingFolders)
and [hou.Parm.containingFolderSetParmTuples](Parm.html#containingFolderSetParmTuples)

Return a list of the parameter tuples in a folder on this node.

`expressionLanguage()` → [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enum value

Return the node’s default expression language.

When you enter an expression in a parameter that does not already contain
an expression, the node’s expression language is used to determine how
that expression should be evaluated. You can change a node’s expression
language in the parameter dialog in the GUI.

Changing the node’s expression language will not change the language in
parameters already containing expressions (i.e. parameters with keyframes).

Note that if a parameter already contains an expression and you change that
expression in the GUI, the expression language will not change, regardless
of the value of the node’s expression language. To change the language of an
existing expression in a parameter from Python, use
[hou.Parm.setExpression](Parm.html#setExpression), as in
`parm.setExpression(parm.expression(), language)`.

Return the node’s default expression language.

`setExpressionLanguage(language)`

Set the node’s default expression language.
See `expressionLanguage()` for more information.

Set the node’s default expression language.

`parmAliases(recurse=False)` → dict of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") to `str`

Return a dictionary of parameter aliases on the node’s parameters. The
keys in the dictionary are the parameters that have aliases and the values
are the alias names.

recurse

Return the parameter aliases for this node *and its children*.

Return a dictionary of parameter aliases on the node’s parameters.

`clearParmAliases()`

Removes all alias names from parameters on the node.

Removes all alias names from parameters on the node.

`spareParms()` → tuple of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of the spare (user-defined) parameters on this node.

Return a list of the spare (user-defined) parameters on this node.

`removeSpareParms()`

Removes all spare parameters from this node.

Removes all spare parameters from this node.

`parmTemplateGroup()` → [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.")

Return the group of parm templates corresponding to the current parameter
layout for this node.

You can edit the parameter layout for this node (add or remove spare
parameters, reorder or hide built-in parameters, etc.) by getting the
current parameter group, modifying it, and calling
[hou.Node.setParmTemplateGroup](Node.html#setParmTemplateGroup) with it.

The following example creates a geometry object, adds a `My Parms` folder
to it, and adds a `My Parm` float parameter to it in that folder. The
parameters are added only to the geometry object created; other geometry
objects are unaffected.

```
>>> node = hou.node("/obj").createNode("geo")
>>> group = node.parmTemplateGroup()
>>> folder = hou.FolderParmTemplate("folder", "My Parms")
>>> folder.addParmTemplate(hou.FloatParmTemplate("myparm", "My Parm", 1))
>>> group.append(folder)
>>> node.setParmTemplateGroup(group)
```

See [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") and the
[setParmTemplateGroup](Node.html#setParmTemplateGroup) method for more
information and examples.

Return the group of parm templates corresponding to the current parameter
layout for this node.

`setParmTemplateGroup(parm_template_group, rename_conflicting_parms=False)`

Change the spare parameters for this node.

`parm_template_group`

A [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") object containing the new parameter
layout.

`rename_conflicting_parms`

If `True`, parameters in the group with the same parm tuple names will
be automatically renamed. If `False` and there are parms with the same
name, this method raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that each node type has a set of parameters which must exist and
must be of certain types. If your parm template group does not contain
the required parameters for the node type the will be added at the
bottom and will be made invisible. Similarly, if your parm template
group attempts to modify the type, range, label, or other property of
a required parameter, all changes to that parameter other than visibility
settings will be ignored.

This method is preferred over the other parameter-related methods in this
class (addSpareParmTuple, removeSpareParmTuple, replaceSpareParmTuple,
addSpareParmFolder, removeSpareParmFolder) because it lets you more easily
make manipulate parameters.

See [hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup) to change the parameter
interface of a digital asset.

Change the spare parameters for this node.

`addSpareParmTuple(parm_template, in_folder=(), create_missing_folders=False)` → [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Add a spare parameter tuple to the end of the parameters on the node. If
`in_folder` is not an empty sequence, this method adds the parameters to
the end of the parameters in a particular folder.

parm\_template

A [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") subclass instance that specifies the type
of parameter tuple, the default value, range, etc.

in\_folder

A sequence of folder names specifying which folder will hold the
parameter. If this parameter is an empty sequence (e.g. `()`), Houdini
will not put the parameter inside a folder. If it is, for example,
`("Misc", "Controls")`, Houdini puts it inside the “Controls” folder
that’s inside the “Misc” folder. If it is, for example, `("Misc",)`,
Houdini puts it inside the “Misc” folder.

create\_missing\_folders

If True, and the folder location specified by `in_folder` does not
exist, this method creates the missing containing folders.

Note that this method can add a single folder by passing a
[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") for `parm_template`.

See also the `removeSpareParmTuple()` and `addSpareParmFolder()` methods.

This method is deprecated in favor of `setParmTemplateGroup`.

Add a spare parameter tuple to the end of the parameters on the node.

`removeSpareParmTuple(parm_tuple)`

Removes the specified spare parameter tuple.

See also `addSpareParmTuple()`.

This method is deprecated in favor of `setParmTemplateGroup`.

Removes the specified spare parameter tuple.

`addControlParmFolder(folder_name=None, parm_name=None)`

Adds a control parameter folder as the front-most folder at the top-level.
This is used to increase visibility of customized control parameters. If a
folder of the same name already exists, no new folder will be created.
If `folder_name` is None, it will be set as 'Controls'. If `parm_name` is None,
it will be set as 'folder'.

If there are no current folders present, the existing parameters will be
grouped together and stored into a new folder named 'Parameters' and placed
after the new control parameter folder.

Adds a control parameter folder as the front-most folder at the top-level.

`addSpareParmFolder(folder_name, in_folder=(), parm_name=None, create_missing_folders=False)`

Adds a folder to the spare parameters.

Note that all the folders in a set correspond to one parameter. If this
is the first folder to go in the set, `parm_name` will be used as the
parameter name. Otherwise, `parm_name` will be ignored and the parameter
name of the first folder in the set is used.

If this is the first folder in the set and `parm_name` is None, it will
default to 'sparefolder0'. If `parm_name` is already in use, a unique name
will be automatically generated.

If `create_missing_folders` is True, this method will create the folders in
in\_folder that don’t exist. So, this method can be used to add spare folders
and a spare parameter at the same time.

Note that you can add folders by passing a [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")
to the `addSpareParmTuple` method, so this method is deprecated. Note
also that `addSpareParmTuple` is deprecated in favor of
`setParmTemplateGroup`.

See also the `removeSpareParmFolder` and `addSpareParmTuple` methods.

This method is deprecated in favor of `setParmTemplateGroup`.

Adds a folder to the spare parameters.

`removeSpareParmFolder(folder)`

Removes an empty folder from the spare parameters.

`folder` is a sequence of folder names. So, to remove
the Output folder, use `("Output",)` instead of `"Output"`.

See also `addSpareParmFolder()`, [hou.ParmTemplateGroup.remove](ParmTemplateGroup.html#remove), and
[hou.ParmTemplateGroup.findFolder](ParmTemplateGroup.html#findFolder).

Removes an empty folder from the spare parameters.

`replaceSpareParmTuple(parm_tuple_name, parm_template)`

Replace an existing spare parameter tuple with a new one. The old
parameter tuple is removed and the new one is added in its place.

parm\_tuple\_name

The name of the spare parameter tuple to replace. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no parameter tuple exists with this name,
or if it is the name of a non-spare parameter.

parm\_template

A [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") describing the new parameter tuple.

The new parameter tuple may or may not have the same name as the old one.
By providing a parameter tuple with the same name, you can modify an
existing spare parameter tuple.

Note that you cannot replace non-spare parameter tuples. However, you can
change the visibility of non-spare parameters using
[hou.ParmTuple.hide](ParmTuple.html#hide).

To change a parameter for all instances of digital asset, use
[hou.HDADefinition.replaceParmTuple](HDADefinition.html#replaceParmTuple).

This method is deprecated in favor of `setParmTemplateGroup`.

Replace an existing spare parameter tuple with a new one.

`localVariables()`

Return a list of local variables that can be referenced in parameter
expressions on this node using the `$` prefix.

Return a list of local variables that can be referenced in parameter
expressions on this node using the $ prefix.

`localAttributes()`

Return a list of local variables that can be referenced in parameter
expressions on this node using the `@` prefix. This includes local
variables defined in this node as attributes and any context options
that were available to this node the last time it was cooked.

Return a list of local variables that can be referenced in parameter
expressions on this node using the @ prefix.

`saveParmClip(file_name, start=None, end=None, sample_rate=0, scoped_only=False)`

Saves the animation associated with the parameters of this node to the clip
file specified by ‹file\_name›.
The extension of ‹file\_name› determines the format of the saved file.

You can use one of the following extensions:

- `.clip`: save animation as plain text (ASCII) clip file.
- `.bclip`: save animation as a bclip (binary clip) file.
- `.bclip.sc`: save animation as a bclip file using Blosc compression.

Set ‹sample\_rate› to a non-zero, non-negative value to specify the
sample\_rate to be used for the clip file.
For example, if the current frame rate is 24 ([hou.fps()](fps.html "Return the number of frames per second.")), and
‹sample\_rate› is set to 12, the animation will be sampled every second
frame since ‹sample\_rate› is half of the current frame rate.

If ‹start› is not `None`, start saving the animation from the specified
frame (inclusive).
Otherwise, the animation will be saved from the global start frame (inclusive).

Similarly, if ‹end› is not `None`, stop saving the animation at the
specified frame (inclusive).
Otherwise, the animation will be saved until the global end frame (inclusive).

The global start and end frame are specified in the
[Global Animation Options](../../ref/windows/global_anim_opts.html) window.

If ‹scoped\_only› is `True`, only the animation associated with scoped
parameters will be saved. If there are no scoped parameters,
the animation associated with auto-scoped parameters will be saved.

If ‹scoped\_only› is `False`, animation associated with any of the
parameters of this node will be saved.

Raises a hou.OperationFailed exception if none of the parameters of this
node have animation. If ‹scoped\_only› is `True`, this exception can be
raised if none of the scoped parameters have animation, or if none of
the auto-scoped parameters have animation (if the node has no scoped
parameters).

Raises a hou.OperationFailed exception if there is an error saving the
animation to file.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Saves the animation associated with the parameters of this node to the clip
file specified by file\_name.

`loadParmClip(file_name, sample_rate=0, start=None)`

Load animation for the parameters in this node from the clip file
specified by ‹file\_name›.
See [hou.Node.saveParmClip](Node.html#saveParmClip) for the list of supported clip file formats.

Any tracks in the clip file that do not match the name of the parameters
of this node will be ignored.

If ‹sample\_rate› is set to a non-zero, non-negative value, the
specified value will be used when loading the animation.
For example, if the current frame rate is 24 ([hou.fps()](fps.html "Return the number of frames per second.")) and
‹sample\_rate› is set to 12, the animation will be loaded with a keyframe
at every second frame since ‹sample\_rate› is half of the current
frame rate.

‹start› specifies the frame the loaded animation should start from.
By default the animation starts at the frame specified in the clip file.

Warning

Any existing keyframes for the parameters of this node that are
within the range of the loaded animation will be overwritten with
the loaded data.

This function will raise a hou.OperationFailed exception if there is an
error reading animation data from the file.

Load animation for the parameters in this node from the clip file
specified by file\_name.

`parmClipData(start=None, end=None, binary=True, use_blosc_compression=True, sample_rate=0, scoped_only=False)` → `str` for Python 2, `bytes` for Python 3

Returns the clip data for the parameters of this node.
This method is similar to [hou.Node.saveParmClip](Node.html#saveParmClip), except that it returns
the clip data (file contents) instead of saving the animation to a clip file.

‹start›, ‹end›, ‹sample\_rate›, and ‹scoped\_only› behave the same as
in [hou.Node.saveParmClip](Node.html#saveParmClip).

If ‹binary› is `True`, return binary clip data otherwise return plain
text (ASCII) clip data.

If ‹use\_blosc\_compression› is `True`, blosc compress the binary clip data.
This cannot be used for plain text (ASCII) clip data.

The returned clip data is a `bytes` object in Python 3 and a `str` object
in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

Raises a hou.OperationFailed exception if none of the parameters of
this tuple have animation.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Raises a hou.InvalidInput exception if `binary = False` and
`use_blosc_compression = True`.

Returns the clip data for the parameters of this node.

`setParmClipData(data, binary=True, blosc_compressed=True, sample_rate=0, start=1)`

Load animation for the parameters in this node from the given clip ‹data›.
This method is similar to [hou.Node.loadParmClip](Node.html#loadParmClip), except that it loads
animation from the given clip data instead of a clip file.

The clip data must be a `bytes` object in Python 3 and a `str` object
in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

‹sample\_rate› and ‹start› behave the same as in [hou.Node.loadParmClip](Node.html#loadParmClip).

‹binary› and ‹blosc\_compressed› specify the type of input data.

If ‹binary› is `True`, the given data is binary clip data
otherwise it is plain text (ASCII) clip data.

If ‹blosc\_compressed› is `True`, the given data is blosc compressed
binary data. This cannot be used for plain text (ASCII) clip data.

Raises a hou.OperationFailed exception if the given data is invalid.

Raises a hou.InvalidInput exception if `binary = False` and
`blosc_compressed = True`.

Load animation for the parameters in this node from the given clip data.

`references(include_children = True)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of nodes that are referenced by this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by another node. These reflect all the
other ways (besides connecting to an input) in which one node may affect
another.

Note that the result can differ depending last cook of the nodes. It’s
recommended that you first call cook() on the node first.

Return a tuple of nodes that are referenced by this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by another node.

`dependents(include_children = True)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of nodes that are reference this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by this node. These reflect all the
other ways (besides connecting to an input) in which one node may affect
another.

Note that the result can differ depending last cook of the nodes.

Return a tuple of nodes that are reference this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by this node.

`fileReferences(recurse = True, project_dir_variable = "HIP", include_all_refs = True)` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") and `str` tuples

Returns a sequence of tuples representing references to external files (such as
textures, geometry files, and asset libraries) from this node. Applies to all sub children
of this node if recurse is set to true.

`recurse`

Recursively apply to the entire operator hierarchy.

`project_dir_variable`

You can specify the name of an environment variable. If an asset path starts with the variable, it will be replaced with a variable reference in the path string returned by this function.

`include_all_refs`

If this is True, then the function will return all the file references.
If this is False, then the function will return only the selected file references.

See also [hou.fileReferences()](fileReferences.html)

Returns a sequence of tuples representing references to external files (such as
textures, geometry files, and asset libraries) from this node.

`createDigitalAsset(name=None, hda_file_name=None, description=None, min_num_inputs=0, max_num_inputs=0, compress_contents=False, comment=None, version=None, save_as_embedded=False, ignore_external_references=False, change_node_type=True, create_backup=True, install_path=None)` → `Node`

Create a digital asset from this node. You would typically call this
method on subnet nodes.

name

The name of the node type that the new digital asset will define.

hda\_file\_name

The name of the hda file where Houdini will save the digital asset.
If `None` Houdini will use `$HOME/houdiniX.Y/hda/OPcustom.hda`.

description

The name that will appear in the tab menu. If None, Houdini will use
the name for the description.

min\_num\_inputs

The minimum number of inputs that need to be wired into instances of
the digital asset. See [hou.HDADefinition.minNumInputs](HDADefinition.html#minNumInputs) for more
information.

max\_num\_inputs

The number of input connectors available on instances of the digital
asset for input connections. See [hou.HDADefinition.minNumInputs](HDADefinition.html#minNumInputs)
for more information.

compress\_contents

Whether or not the contents of this digital asset are compressed inside
the hda file. See [hou.HDAOptions.compressContents](HDAOptions.html#compressContents) for more
information.

comment

A user-defined comment string. See [hou.HDADefinition.comment](HDADefinition.html#comment)
for more information.

version

A user-defined version string. See [hou.HDADefinition.version](HDADefinition.html#version)
for more information.

save\_as\_embedded

Whether or not the digital asset’s definition will be saved with the
hip file instead of an hda file. When this parameter is True, Houdini
ignores the `hda_file_name` parameter. Setting this parameter to True
is equivalent to setting this parameter to False and setting the
`hda_file_name` parameter to “Embedded”.

ignore\_external\_references

If True, Houdini will not generate warnings if the contents of this
digital asset reference nodes outside the asset.

change\_node\_type

Normally, Houdini will change the node creating the digital asset into
the new digital asset type. Setting this flag to false will cause the
node to remain unchanged.

create\_backup

Create a backup before modifying an existing hda file.

install\_path

Where to install the new hda. When not specified, it will install to
either “Current HIP File” or “Scanned Asset Library Directories”.

Create a digital asset from this node.

`createCompiledDigitalAsset(name=None, hda_file_name=None, description=None)`

Create a compiled digital asset from this node. You would typically call
this method on VOP network nodes, such as Material Shader Builder SHOP,
Surface Shader Builder SHOP, or VEX Surface SHOP Type VOPNET. The digital asset
does not have contents section, which means it does not have VOP network inside,
but instead relies on the saved VEX code sections to provide the shader code.

After the creation of a compiled HDA, if its VEX code section is ever
changed manually, the corresponding vex object code section can be
recompiled using [hou.HDADefinition.compileCodeSection](HDADefinition.html#compileCodeSection).

name

The name of the node type that the new digital asset will define.

hda\_file\_name

The name of the hda file where Houdini will save the digital asset.
If `None` Houdini will use `$HOME/houdiniX.Y/hda/OPcustom.hda`.

description

The name that will appear in the tab menu. If None, Houdini will use
the name for the description.

Create a compiled digital asset from this node.

`changeNodeType(new_node_type, keep_name=True, keep_parms=True, keep_network_contents=True, force_change_on_node_type_match=False)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Changes the node to a new type (within the same context). `new_node_type`
is the internal string name of the type you want to change to.

`Keep_name`, `keep_parms`, and `keep_network_contents` indicate that the
node should keep the same name, parameter values, and contents,
respectively, after its type has changed. `force_change_on_node_type_match`
indicates whether to perform the change even when is already of the
specified type.

Changes the node to a new type (within the same context).

`allowEditingOfContents(propagate=False)`

Unlocks a digital asset so its contents can be edited.

To use this function, you must have permission to modify the HDA.

Unlocks a digital asset so its contents can be edited.

`matchCurrentDefinition()`

If this node is an unlocked digital asset, change its contents to match
what is stored in the definition and lock it. The parameter values are
unchanged.

If this node is locked or is not a digital asset, this method has no
effect.

See also [hou.Node.matchesCurrentDefinition](Node.html#matchesCurrentDefinition) and
[hou.Node.isLocked](Node.html#isLocked).

If this node is an unlocked digital asset, change its contents to match
what is stored in the definition and lock it.

`matchesCurrentDefinition()` → `bool`

Return whether the contents of the node are locked to its type definition.

Return whether the contents of the node are locked to its type definition.

`syncDelayedDefinition()`

If this node is a digital assets whose contents are currently in a
delay-sync condition, the contents will be synced. If it is already
synced or not a syncable asset, no effect occurs.

If this node is a digital assets whose contents are currently in a
delay-sync condition, the contents will be synced.

`isDelayedDefinition()` → `bool`

If this node is a digital assets whose contents are currently in a
delay-sync condition, returns true. Otherwise returns false,
which will include nodes that are not syncable.

If this node is a digital assets whose contents are currently in a
delay-sync condition, returns true.

`isLockedHDA()` → `bool`

If this node is an instance of a digital asset, return whether or not it
is locked. Otherwise, return False.

To differentiate between unlocked digital assets and nodes that are
not instances of digital assets, check if the node’s type has a definition:

```
def isUnlockedAsset(node):
    return not node.isLockedHDA() and node.type().definition() is not None
```

See [hou.HDADefinition.updateFromNode](HDADefinition.html#updateFromNode) for an example of how to
save and lock all unlocked digital asset instances.

If this node is an instance of a digital asset, return whether or not it
is locked.

`isInsideLockedHDA()` → `bool`

Return whether this node is inside a locked digital asset. If this node is
not inside a locked HDA, the node may deviate from the HDA definition.

Return whether this node is inside a locked digital asset.

`isEditableInsideLockedHDA()` → `bool`

Return False if the node is contained inside a locked HDA node and, is
not marked as editable within that locked HDA, and True otherwise. In
particular this function will return True for a node that is not inside a
locked HDA (or not inside an HDA at all).

Return False if the node is contained inside a locked HDA node and, is
not marked as editable within that locked HDA, and True otherwise.

`isMaterialManager()` → `bool`

Returns True if the node contains materials.

Returns True if the node contains materials.

`hdaModule()` → [hou.HDAModule](HDAModule.html "User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.")

This method is a shortcut for `self.type().hdaModule()` to reduce the length
of expressions in Python parameters and button callbacks. See
[hou.NodeType.hdaModule](NodeType.html#hdaModule) for more information.

See also the `hm` method and [hou.phm()](phm.html "A shortcut for hou.pwd().hdaModule().").

This method is a shortcut for self.type().hdaModule() to reduce the length
of expressions in Python parameters and button callbacks.

`hm()` → [hou.HDAModule](HDAModule.html "User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.")

This method is a shortcut for `self.hdaModule()`.

See also [hou.phm()](phm.html "A shortcut for hou.pwd().hdaModule().").

This method is a shortcut for self.hdaModule().

`hdaViewerStateModule()` → [hou.HDAViewerStateModule](HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer state stored in a digital asset.")

This method creates an instance of [hou.HDAViewerStateModule](HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer state stored in a digital asset.") associated
to the underlying `Node`.

See also [hou.NodeType.hdaViewerStateModule](NodeType.html#hdaViewerStateModule).

This method creates an instance of hou.HDAViewerStateModule associated
to the underlying Node.

`hdaViewerHandleModule()` → [hou.HDAViewerHandleModule](HDAViewerHandleModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer handle stored in a digital asset.")

This method creates an instance of [hou.HDAViewerHandleModule](HDAViewerHandleModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer handle stored in a digital asset.") associated
to the underlying `Node`.

See also [hou.NodeType.hdaViewerHandleModule](NodeType.html#hdaViewerHandleModule).

This method creates an instance of hou.HDAViewerHandleModule associated
to the underlying Node.

`syncNodeVersionIfNeeded(from_version)`

Synchronize the node from the specified version to the current version of
its HDA definition. See also [hou.HDADefinition.version](HDADefinition.html#version).

Synchronize the node from the specified version to the current version of
its HDA definition.

`outputForViewFlag()` → `int`

Return an integer to indicate which output of the node should
be used for display purposes.

Warning

This method can return a negative number if a surface node asset uses an [![](../../icons/VOP/output.svg)Output node](../../nodes/sop/output.html "Marks the output of a sub-network.") with its index set to `-1`. Some nodes use this “trick” to show preview geometry in the viewer, so to be fully robust your code should deal with values less than `0` (unfortunately it’s not clear which output to actually use in the case).

Return an integer to indicate which output of the node should
be used for display purposes.

`setOutputForViewFlag(output)`

Sets which output should be used for display purposes on this node.

Sets which output should be used for display purposes on this node.

`creationTime()` → `datetime.datetime`

Return the date and time when the node was created.

Return the date and time when the node was created.

`modificationTime()` → `datetime.datetime`

Return the date and time when the node was last modified.

Return the date and time when the node was last modified.

`creatorState()` → `str`

This returns the name of the viewport tool that was used to be created.
This name is not set by default and is usually the empty string.

This returns the name of the viewport tool that was used to be created.

`setCreatorState(state)`

This sets the name of the tool that created this node. If you call this
with a name that differs from the node type name, you should also call
`setBuiltExplicitly(False)`.

This sets the name of the tool that created this node.

`isBuiltExplicitly()` → `bool`

Return whether this node was built explicitly (defaults to True). Most
nodes are built explicitly, but some are implicitly created by Houdini.
For example, if you select geometry from multiple SOPs and then perform
an operation, Houdini will put down an implicit merge SOP before performing
that operation. When reselecting geometry in SOPs, Houdini will
automatically delete any SOPs that were created implicitly.

Return whether this node was built explicitly (defaults to True).

`setBuiltExplicitly(built_explicitly)`

Set whether this node was built explicitly (default value is True). If
set to False, this node will not show up in various menus and in the
Network View pane’s list mode. This flag is typically used for
intermediate utility nodes that one is unlikely to want to change its
parameters.

Set whether this node was built explicitly (default value is True).

`isTimeDependent()` → `bool`

Return whether the node is time dependent. A time dependent node is
re-evaluated every time the frame changes.

Return whether the node is time dependent.

`lastCookTime()` → `float`

Returns the duration of the node’s last cook in milliseconds.

Returns the duration of the node’s last cook in milliseconds.

`cook(force=False, frame_range=())`

Asks or forces the node to re-cook.

frame\_range

The frames at which to cook the object. This should be a tuple of 2 or 3
ints giving the start frame, end frame, and optionally a frame
increment, in that order. If you supply a two-tuple `(start, end)`, the
increment is `1`.

Asks or forces the node to re-cook.

`needsToCook(time=hou.time())` → `bool`

Asks if the node needs to re-cook.

Asks if the node needs to re-cook.

`invalidateOutput()`

Invalidate this node’s output data, dirtying the node and its dependents.
If this node or any of its dependents are displayed in a UI pane (eg.
a viewport), this will cause the panes the refresh and cook these nodes
again.

Note

This method currently only invalidates the first output for nodes that have multiple outputs.

Invalidate this node’s output data, dirtying the node and its dependents.

`cookCount()` → `int`

Returns the number of times this node has cooked in the current session.

Returns the number of times this node has cooked in the current session.

`lastCookContextOptions(only_used_options=False)` → `dict` of `str` to `str` or `float`

Returns a dictionary of context options that were set during the most
recent cook of this node. Setting `only_used_options` to `True` restricts
the returned context option values to those that were actually used while
cooking the node (or its inputs).

Returns a dictionary of context options that were set during the most
recent cook of this node.

`updateParmStates()`

Update the UI states, such as hidden and disabled, for each parameter
in the node.

UI states can be expressed as conditionals (i.e. Disable
When) which require evaluation. Typically in graphical Houdini the
Parameter Pane performs the evaluation when the node is selected in order
to determine how the node parameters should look in the pane. However in
non-graphical Houdini or if the Parameter Pane has not yet loaded the node,
then the evaluation does not occur and the UI states remain at their
defaults causing methods such as [hou.Parm.isDisabled](Parm.html#isDisabled) and
[hou.Parm.isHidden](Parm.html#isHidden) to return incorrect values. In these cases, it
is recommended that [hou.Node.updateParmStates](Node.html#updateParmStates) is called.

Update the UI states, such as hidden and disabled, for each parameter
in the node.

`infoTree(verbose=False, debug=False, output_index=0, force_cook=False)` → [hou.NodeInfoTree](NodeInfoTree.html "A tree structure designed to contain information about nodes and the data they generate.")

Returns a tree structure containing information about the node and its
most recently cooked data. The contents of the tree vary widely depending
on the node type, and the nature of its cooked data. This tree of data is
used to generate the node information window contents.

verbose

Setting `verbose` to `True` will cause some additional information to
be generated. In particular data that is expensive to calculate, or
which will generate a large amount of information tends to be generated
only if this option is turned on.

debug

Setting `debug` to `True` will, in a few cases, cause additional
information to be displayed which generally will be most useful when
debugging the internal operation of Houdini. For example, geometry
attributes will display their “data ids”, which can be helpful when
tracking down errors in SOPs written with the HDK.

output\_index

Specifies which of the node’s outputs to return information for.

force\_cook

If `True`, ensures that output has been cooked before building the info tree.
Note that if the node already has errors, this will attempt to recook the node.

Returns a tree structure containing information about the node and its
most recently cooked data.

`cookPathNodes()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a list of the nodes, including nodes in subnets, that were used in the last cook for the network this node belongs to.

Return a list of the nodes, including nodes in subnets, that were used in the last cook for the network this node belongs to.

`canGenerateCookCode(check_parent=False, check_auto_shader=True)` → `bool`

Return True if the node can generate compiled cook code and False otherwise.

If `check_parent` is true, the parents in the ancestor hierarchy are tested
if any of them can generate code.

If the node cannot generate cook code explicitly, it might still be able
to provide such code implicitly, if it can be wrapped in auto-shader.
E.g., a building-block VOPs such as Anti-Aliased Noise don’t generate
a complete cook code; they provide code fragment that contributes to the
full cook function. But sometimes they can be automatically wrapped in such
a function, which which will act as cook code. If `check_auto_shader`
is true, the node will be tested if it provides implicit cook code.

Return True if the node can generate compiled cook code and False otherwise.

`cookCodeGeneratorNode(check_parent=False)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node itself or a network node that contains this node and
can generate compiled cook code. For example, the generator node for
a VOP node could be the SHOP node or SOP node that contains it for example.

Return None if this node cannot generate code and is not contained
in a code generating node either either.

Return the node itself or a network node that contains this node and
can generate compiled cook code.

`cookCodeLanguage()` → `str`

Return the language of the generated cook code (i.e. VEX, RSL).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot generate compiled code.

Return the language of the generated cook code (i.e.

`supportsMultiCookCodeContexts()` → `bool`

Return True if this node can generate compiled cook code for multiple
contexts (i.e. surface context, displacement context, etc.) and False otherwise.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot generate compiled code.

Return True if this node can generate compiled cook code for multiple
contexts (i.e.

`saveCompiledCookCodeToFile(file_name, context_name=None)`

Saves compiled VEX code to a disk file (for nodes that support this).
See [hou.Node.saveCookCodeToFile](Node.html#saveCookCodeToFile) for a description of the arguments.

Saves compiled VEX code to a disk file (for nodes that support this).

`saveCookCodeToFile(file_name, skip_header=False, context_name=None)`

Saves VEX/RSL source code to a disk file (on nodes that support this).

`file_name`

The file path in which to save the generated code.

`skip_header`

If `True`, the method does not write a header comment at the beginning
of the file containing the file name and node path from which the code
was generated and a time stamp.

`context_name`

A string containing name of the shader context for the code. This
option applies to nodes such as the
[![](../../icons/SHOP/vopmaterial.svg)Material Shader Builder](../../nodes/shop/vopmaterial.html "A higher-level shader that can contain one or more sub-shaders,
such as surface shaders, displacement shaders, and property shaders.") which can generate
code for multiple context types.

For example, a Material network might contain both surface and
displacement shaders, so you must specify which type of shader code to
generate:

```
node("/shop/vopmaterial1").saveCookCodeToFile("myfile.vfl", context_name="surface")
```

On single-context nodes this argument is ignored.

For VEX materials, possible values are `surface`, `displacement`,
`light`, `shadow`, `fog`, `image3d`, `photon`, or `cvex`.

For RSL materials, possible values are `surface`, `displacement`,
`light`, `volume`, or `imager`.

Saves VEX/RSL source code to a disk file (on nodes that support this).

`addNodeGroup(name=None)` → [hou.NodeGroup](NodeGroup.html "Represents a node group.")

Add a node group to the node and return the new group.

If a group of the given name already exists then this function simply
returns the existing group without adding a new one. If the name of the
group is None or an empty string, then a unique default name is
automatically chosen.

This function can only be called on nodes that are networks. If it is called
on a node that is not a network, then it raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

To remove a node group, use [hou.NodeGroup.destroy](NodeGroup.html#destroy).

Add a node group to the node and return the new group.

`nodeGroup(name)` → [hou.NodeGroup](NodeGroup.html "Represents a node group.")

Return a node group contained by the node with the given name, or `None` if
the group does not exist.

Return a node group contained by the node with the given name, or None if
the group does not exist.

`nodeGroups()` → tuple of [hou.NodeGroup](NodeGroup.html "Represents a node group.")

Return the list of node groups in this node.

Return the list of node groups in this node.

`runInitScripts()`

Runs the initialization script associated with this node’s type.

Runs the initialization script associated with this node’s type.

`deleteScript()` → `str`

Return the script that will run when this node is deleted.

Return the script that will run when this node is deleted.

`setDeleteScript(script_text, language=hou.scriptLanguage.Python)`

Sets the script that will run when this node is deleted.

Sets the script that will run when this node is deleted.

`motionEffectsNetworkPath()` → `str`

Return a node path representing the location for storing clips. This
location may or may not exist. To find or create such a network, use
[hou.Node.findOrCreateMotionEffectsNetwork](Node.html#findOrCreateMotionEffectsNetwork).

Return a node path representing the location for storing clips.

`findOrCreateMotionEffectsNetwork(create=True)` → [hou.chopNetNodeTypeCategory()](chopNetNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini channel container
(chopnet) nodes.")

Return a CHOP network node suitable for storing Motion Effects. By
default, if the node doesn’t exist, it will be created.

See also [hou.Parm.storeAsClip](Parm.html#storeAsClip) and
[hou.Node.motionEffectsNetworkPath](Node.html#motionEffectsNetworkPath).

Return a CHOP network node suitable for storing Motion Effects.

`stampValue(parm_name, default_value)`

Return a copy stamping floating point or string value. This node must be a
downstream stamping operator, such as a Copy SOP, Cache SOP, LSystem SOP,
or Copy CHOP.

`parm_name`

The name of the stamping variable.

`default_value`

The value that this function returns if Houdini is not currently
performing stamping, or if `parm_name` is not a valid variable
name. This value may be a float or a string.

You might put the following expression in a Python parameter:

```
node("../copy1").stampValue("sides", 5)
```

Return a copy stamping floating point or string value.

`saveItemsToFile(items, file_name, save_hda_fallbacks = False)`

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save a file containing those items. You can load this file using
[hou.Node.loadItemsFromFile](Node.html#loadItemsFromFile).

items

A sequence of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")s that are children of this
node.

file\_name

The name of the file to write the contents to. You can use any
extension for this file name.

save\_hda\_fallbacks

Set to `True` to save simplified definitions for HDAs into the file
along with the child nodes. Doing this allows the generated file to
be safely loaded into any houdini session, even if the assets used
in the file are not already loaded into the houdini session. Depending
on the use of the generated file, this information is often not
required and makes the files unnecessarily large.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the nodes or network boxes
are node children of this node, or if the file could not be written to.
Raises [hou.PermissionError](PermissionError.html) if you do not have permission to read
the contents of this node.

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save a file containing those items.

`saveChildrenToFile(nodes, network_boxes, file_name)`

Combines separate lists of nods and network boxes into a single sequence,
and calls [hou.Node.saveItemsToFile](Node.html#saveItemsToFile). This method is provided for
backward compatibility. New code should call `saveItemsToFile` directly.

nodes

A sequence of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")s that are children of this node.

network\_boxes

A sequence of [hou.NetworkBox](NetworkBox.html "Represents a network box.")es that are contained in this node.
Note that the contents of the network boxes are not automatically
saved, so it is up to you to put them in the list of nodes.

Combines separate lists of nods and network boxes into a single sequence,
and calls hou.Node.saveItemsToFile.

`loadItemsFromFile(file_name, ignore_load_warnings=False)`

Load the contents of a file (saved with [hou.Node.saveItemsToFile](Node.html#saveItemsToFile))
into the contents of this node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or it is not
the correct type of file. Raises [hou.PermissionError](PermissionError.html) if this
node is a locked instance of a digital asset. Raises [hou.LoadWarning](LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.")
if the load succeeds but with warnings and `ignore_load_warnings` is
`False`.

Load the contents of a file (saved with hou.Node.saveItemsToFile)
into the contents of this node.

`loadChildrenFromFile(file_name, ignore_load_warnings=False)`

Calls [hou.Node.loadItemsFromFile](Node.html#loadItemsFromFile). Provided for backward
compatibility. New code should call `loadItemsFromFile` directly.

Calls hou.Node.loadItemsFromFile.

`asCode(brief=False, recurse=False, save_channels_only=False, save_creation_commands=True, save_keys_in_frames=False, save_outgoing_wires=False, save_parm_values_only=False, save_spare_parms=True, save_box_membership=True, function_name=None)` → `str`

Prints the Python code necessary to recreate a node.

`brief`

Do not set values if they are the parameter’s default. Applies to the
contents of the node if either recurse or save\_box\_contents is True.

`recurse`

Recursively apply to the entire operator hierarchy.

`save_box_contents`

Script the contents of the node.

`save_channels_only`

Only output channels. Applies to the contents of the node if either
recurse or save\_box\_contents is True.

`save_creation_commands`

Generate a creation script for the node. If set to False, the
generated script assumes that the network box already exists. When set
to True, the script will begin by creating the network box.

`save_keys_in_frames`

Output channel and key times in samples (frames) instead of seconds.
Applies to the contents of the node if either recurse or
save\_box\_contents is True.

`save_parm_values_only`

Evaluate parameters, saving their values instead of the expressions.
Applies to the contents of the node if either recurse or
save\_box\_contents is True.

`save_spare_parms`

Save spare parameters as well. When save\_creation\_commands is True,
commands for creating spare parameters will also be output. Applies to
the contents of the node if either recurse or save\_box\_contents is
True.

`save_box_membership`

Output code to add the root item to its parent network box, if any.

`function_name`

If a function\_name is specified, the output will be wrapped in a Python
function.

Prints the Python code necessary to recreate a node.

`addEventCallback(event_types, callback)`

Registers a Python callback that Houdini will call whenever a particular action, or event, occurs on *this particular node instance*.

Callbacks only persist for the current session. For example, they are not saved to the `.hip` file. If you want persistent callbacks in every session, you can add them in code in `456.py` (runs when the user opens a `.hip` file). See [where to add Python scripting](../locations.html "Various places in Houdini where you can customize behavior using Python scripting.") for more information.

`event_types`

A sequence of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") enumeration values describing the event types that will cause Houdini to call the `callback` function.

`callback`

A callable Python object, such as a function or bound method. Houdini will call this function whenever one of the event types in `event_types` occurs.

Houdini calls the function with an `event_type` keyword argument containing the [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") value corresponding to the event that triggered the callback.

Houdini will pass additional keyword arguments depending on the event type. For example, in a callback for the `ParmTupleChanged` event, Houdini will pass a `parm_tuple` keyword argument containing a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") reference to the parameter that changed. See [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") for the extra arguments (if any) passed for each event type.

You can add `**kwargs` to the argument list to accept all keyword arguments, to allow the same callback to be used for different events, or to be safe from future changes:

```
def event_callback(event_type, **kwargs):
    ...
```

Note

If you try to add the exact same callback function more than once, Houdini will still only call the function only once in response to an event. However, it may be useful to “add” the same function if you want to register it with different `event_types`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the `event_types` list argument is
empty.

The following example shows to set up a function that’s called whenever a certain node’s name changes:

```
def name_changed(node, event_type, **kwargs):
    print("The geometry object is now named", node.name())

hou.node("/obj/geo1").addEventCallback((hou.nodeEventType.NameChanged, ), name_changed)
```

See also [hou.Node.removeEventCallback](Node.html#removeEventCallback) and [hou.Node.removeAllEventCallbacks](Node.html#removeAllEventCallbacks).

Registers a Python callback that Houdini will call whenever a particular action, or event, occurs on this particular node instance.

`removeEventCallback(event_types, callback)`

Given a callback that was previously added on this node and a sequence
of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") enumerated values, remove those event types from
the set of event types for the callback. If the remaining set of event
types is empty, the callback will be removed entirely from this node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback had not been previously
added.

See [hou.Node.addEventCallback](Node.html#addEventCallback) for more information.

Given a callback that was previously added on this node and a sequence
of hou.nodeEventType enumerated values, remove those event types from
the set of event types for the callback.

`addParmCallback(callback, parm_names)`

Registers a Python callback that Houdini will call whenever a parameter in
`parm_names` changes on *this particular node instance*. This is can be faster
than filtering the parameter names in a callback installed with
[hou.Node.addEventCallback](Node.html#addEventCallback) if you only care about some parameters or if
the node has many parameters.

`callback`

A callable Python object, such as a function or bound method. Houdini will call this function whenever one of the event types in `event_types` occurs.

`parm_names`

All list of parameter names.

See [hou.Node.addEventCallback](Node.html#addEventCallback) for more information.

Registers a Python callback that Houdini will call whenever a parameter in
parm\_names changes on this particular node instance.

`removeAllEventCallbacks()`

Remove all event callbacks for all event types from this node.

See [hou.Node.addEventCallback](Node.html#addEventCallback) for more information.

Warning

`removeAllEventCallbacks` should be used carefully, especially
with viewer states as it may cause functionality to silently
stop working when entering a state.

Remove all event callbacks for all event types from this node.

`eventCallbacks()` → `tuple` of (`tuple` of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes."), callback)

Return a tuple of all the Python callbacks that have been registered with
this node with calls to [hou.Node.addEventCallback](Node.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with
this node with calls to hou.Node.addEventCallback.

`setCachedUserData(name, value)`

Add/set a named value on this node instance. Unlike `setUserData`,
values set using this method are not saved with the hip file.

`name`:
A unique name (key) for the user-defined data. By using different
names, you can attach multiple pieces of user-defined data to a node.
`value`:
The value to store. Unlike `setUserData`, this value may be any Python
object.

This name/value pair is not stored with the hip file. It is useful for
nodes implemented in Python that want to save temporary values between
cooks, to avoid recomputing them on subsequent cooks.

The following example illustrates how to set, access, and delete
cached user-defined data:

```
>>> n = hou.node("/obj").createNode("geo")
>>> n.setCachedUserData("my data", [1, 2, {"a": "b", "c": "d"}])
>>> n.cachedUserData("my data")
[1, 2, {'a': 'b', 'c': 'd'}]
>>> n.cachedUserDataDict()
{'my data': [1, 2, {'a': 'b', 'c': 'd'}]}
>>> n.destroyCachedUserData("my data")
>>> n.cachedUserDataDict()
{}
>>> print n.cachedUserData("my data")
None
```

See [per-node user-defined data](../nodeuserdata.html "You can use HOM to store and retrieve arbitrary data on individual nodes.") for more information
and examples.

Add/set a named value on this node instance.

`cachedUserDataDict()` → `dict` of `str` to any python object`

Return a dictionary containing all the user-defined name/string pairs
for this node.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

Return a dictionary containing all the user-defined name/string pairs
for this node.

`cachedUserData(name)` → any python obect or `None`

Return the user-defined cached data with this name, or `None` if no data
with this name exists.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

This method can be implemented as follows:

```
def cachedUserData(self, name):
    return self.cachedUserDataDict().get(name)
```

Note that `None` is a valid value for a key, so the most reliable way to
check if a key is valid is to check if it is in the result of
`cachedUserDataDict`:

```
>>> n = hou.node("/obj").createNode("geo")
>>> n.cachedUserDataDict()
{}
>>> print n.cachedUserData("foo")
None
>>> "foo" in n.cachedUserDataDict()
False
>>> n.setCachedUserData("foo", None)
>>> n.cachedUserDataDict()
{'foo': None}
>>> print n.cachedUserData("foo")
None
>>> "foo" in n.cachedUserDataDict()
True
```

Return the user-defined cached data with this name, or None if no data
with this name exists.

`destroyCachedUserData(name, must_exist=True)`

Remove the user-defined cached data with this name.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no user data with this name exists
and must\_exist is True.

Remove the user-defined cached data with this name.

`clearCachedUserDataDict()`

Remove all user-defined cached data.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

Remove all user-defined cached data.

`dataBlockKeys(blocktype)` → `tuple` of `str`

Return the names of all data blocks stored on this node that are of the
data type specified by the `blocktype` parameter.

Data blocks are similar to user data in that they can contain any extra
data that may be useful to attach to a specific node. They differ from user
data in that data blocks are designed to more efficiently handle large
blocks of data. Data blocks can also contain binary data, and have a data
type associated with each block.

Return the names of all data blocks stored on this node that are of the
data type specified by the blocktype parameter.

`dataBlockType(key)` → `str`

Return the data type of the block specified by the `key` parameter.

Raises [hou.ValueError](ValueError.html) if the provided key is not associated with any
data block on this node.

Return the data type of the block specified by the key parameter.

`dataBlock(key)` → `str` for Python 2, `bytes` for Python 3

Returns the data block as a binary string stored under
the given key. This method will only work if the specified data block is
has a type that can be represented by a python object. Otherwise None is
returned.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

Raises [hou.ValueError](ValueError.html) if the provided key is not associated with any
data block on this node.

Returns the data block as a binary string stored under
the given key.

`setDataBlock(key, block, block_type=None)`

Stores the provided data block on the node under the provided key name,
marking it with the provided data type.

Passing an empty string as the block value will remove any data block with
the specified key. Data blocks can also be removed with the
`removeDataBlock()` method.

The blocktype string argument requires a C++/HDK plugin to interpret data blocks and turn them into C++ objects. If you're using Python to get and set data blocks, leave the blocktype empty.

Stores the provided data block on the node under the provided key name,
marking it with the provided data type.

`removeDataBlock(key)`

Removes any existing data block on the node with the specified key. If
there is no data block with this key, this method does nothing.

Removes any existing data block on the node with the specified key.

`simulation()` → [hou.DopSimulation](DopSimulation.html "A dynamics simulation contained inside a DOP network node.")

Return the simulation defined by this DOP network node. This raises
an exception if this is not a dop network.

Return the simulation defined by this DOP network node.

`findNodesThatProcessedObject(dop_object)` → `tuple` of [hou.DopNode](DopNode.html "Represents a dynamics node.")

Given a [hou.DopObject](DopObject.html "A type of DOP data that contains an object in the simulation."), return a tuple of DOP nodes that processed
that object. This raises an exception if this is not a dopnetwork.

Given a hou.DopObject, return a tuple of DOP nodes that processed
that object.

`selectNextVisibleWorkItem()`

If a work item is selected, selects the next visible work item

If a work item is selected, selects the next visible work item

`selectPreviousVisibleWorkItem()`

If a work item is selected, selects the previous work item

If a work item is selected, selects the previous work item

`deselectWorkItem()`

Deselects the active work item if this node is inside or contains the TOP
network with the currently selected work item.

Deselects the active work item if this node is inside or contains the TOP
network with the currently selected work item.

`setCurrentTOPPage(page_index)`

If a TOP node can’t display all work items, sets which
work item subset (page) will be displayed

If a TOP node can’t display all work items, sets which
work item subset (page) will be displayed

`addMessage(message)`

Add an info message badge to the node

`message`

A string containing the info message to show on the node.

Note

This should only be called on the currently cooking node within a cook.

Add an info message badge to the node

`addWarning(message)`

Add a warning badge to the node

`message`

A string containing the warning message to show on the node.

Note

This should only be called on the currently cooking node within a cook.

Add a warning badge to the node

`addError(message, severity=Hom:hou.severityType.Error)`

Add an error badge to the node

`message`

A string containing the error message to show on the node.

`severity`

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") object that specifies the severity level

Note

This should only be called on the currently cooking node within a cook.

Add an error badge to the node

`inputsWithIndices(ignore_network_dots=False, ignore_subnet_indirect_inputs=False, use_names=False) -> Sequence[hou.OpNode, int | str, int | str]]`

Returns a sequence of tuples representing each *connected* input of this node, where each tuple has three items:

- A `hou.OpNode` instance representing the node connected to this input.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of **the upstream node’s output** that is connected to this input.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of this input.

`ignore_network_dots`

Ignore any network dots connected to each input and return the nearest upstream node instead.

`ignore_subnet_indirect_inputs`

If an input is connected to a subnet input, return the node connected to the subnet in the parent network instead of the subnet input pseudo-node.

`use_names`

Return the internal names of the connections instead of their indices.

Returns a sequence of tuples representing each connected input of this node, where each tuple has three items:

`outputsWithIndices(ignore_network_dots=False, use_names=False) -> Sequence[hou.OpNode, int | str, int | str]]`

Returns a sequence of tuples representing each *connected* output of this node, where each tuple has three items:

- A `hou.OpNode` instance representing the node connected to this output.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of the output.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of **the downstream node’s input** that is connected to this input.

`ignore_network_dots`

Ignore any network dots connected to each input and return the nearest upstream node instead.

`use_names`

Return the internal names of the connections instead of their indices.

Returns a sequence of tuples representing each connected output of this node, where each tuple has three items:

`asData(nodes_only=False, children=False, editables=False, inputs=False, outputs=False, position=False, flags=False, parms: Union[bool, Sequence[hou.ParmTuple], Sequence[str]] = True, sparparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing this node.

Returns a JSON-like data structure representing this node.

`setFromData(data: dict[str, Any], clear_content=False, force_item_creation=True, parms=True, parmtemplates=True, children=True, editables=True, skip_notes=False) -> None`

Updates the parameters, options, and contents of this node from `data`, as returned by `OpNode.asData()`.

Updates the parameters, options, and contents of this node from data, as returned by OpNode.asData().

`parmsAsData(values=True, parms=True, default_values=False, evaluate_values=False, locked=True, brief=True, multiparm_instances=True, metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data strcture representing this node’s parameters.

Returns a JSON-like data strcture representing this node’s parameters.

`setParmsFromData(data: dict[str, Any]) -> None`

Updates the parameters on this node from `data`, as returned by `OpNode.parmsAsData()`.

Updates the parameters on this node from data, as returned by OpNode.parmsAsData().

`childrenAsData(nodes_only=False, children=True, editables=True, inputs=True, outputs=False, position=True, flags=True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data strcture representing the contents of this node.

Returns a JSON-like data strcture representing the contents of this node.

`setChildrenFromData(clear_content=True, external_connections=True, start_position: hou.Vector2 = None, force_item_creation=True, parms=True,parmtemplates=True, children=True editables=True, skip_notes=False) -> None`

Replaces or updates the content of this node using `data`, as returned by `OpNode.childrenAsData()`.

Replaces or updates the content of this node using data, as returned by OpNode.childrenAsData().

`editablesAsData(nodes_only=False, children=True, editables=True, inputs=True, outputs=False, position=True, flags=True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the contents of any editable dive targets inside this node.

Returns a JSON-like data structure representing the contents of any editable dive targets inside this node.

`setEditablesFromData(clear_content=True, external_connections=True, start_position: hou.Vector2 = None, force_item_creation=True, parms=True,parmtemplates=True, children=True editables=True, skip_notes=False) -> None`

Replaces or updates the content of any editable dive targets inside this node using `data`, as returned by `OpNode.childrenAsData()`.

Replaces or updates the content of any editable dive targets inside this node using data, as returned by OpNode.childrenAsData().

`createDecorationItemsFromData(data: dict[str, Any]) -> None`

Create the network items represented by `data` as “decorations” with this node as the target. See [decoration recipes](../../network/recipes.html#decoration) for more information.

Create the network items represented by data as decorations with this node as the target.

`parmTemplatesAsData(name: str = "", children=True, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the parameter template group of this node.

Returns a JSON-like data structure representing the parameter template group of this node.

`appendParmTemplatesFromData(data: dict[str, Any], rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and adds them to this node’s parameter template group, after existing parameters.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and adds them to this node’s parameter template group, after existing parameters.

`replaceParmTemplatesFromData(data: dict[str, Any]) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and replaces any existing parameters with the same names on this node.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and replaces any existing parameters with the same names on this node.

`insertParmTemplatesBeforeFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts them before the parameter named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts them before the parameter named parm\_name.

`insertParmTemplatesAfterFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True)`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts them after the parameter named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts them after the parameter named parm\_name.

`appendParmTemplatesToFolderFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts at the start of the folder named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts at the start of the folder named parm\_name.

`prependParmTemplatesToFolderFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts at the start of the folder named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts at the start of the folder named parm\_name.

`inputsAsData(ignore_network_dots=False, ignore_subnet_indirect_inputs=False, use_names=False) -> Sequence[dict[str, Any]]`

Returns a JSON-like data structure representing this node’s input connections.

Returns a JSON-like data structure representing this node’s input connections.

`setInputsFromData(data: dict[str, Any]) -> None`

Creates input wires on this node from `data`, as returned by `OpNode.inputsAsData()`.

Creates input wires on this node from data, as returned by OpNode.inputsAsData().

`outputsAsData(ignore_network_dots=False, ignore_subnet_indirect_inputs=False, use_names=False) -> Sequence[dict[str, Any]]`

Returns a JSON-like data structure representing this node’s output connections.

Returns a JSON-like data structure representing this node’s output connections.

`setOutputsFromData() -> None`

Creates output wires on this node from `data`, as returned by `OpNode.inputsAsData()`.

Creates output wires on this node from data, as returned by OpNode.inputsAsData().

---

# hou.Edge

_Kind: unknown_



[hou](index.html)

# hou.Edge class

Each Edge object resides inside a Geometry object and stores an
edge. Edges are reprsented as pairs of points.

## Methods 

`points()` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return a tuple of the points that make up this edge.

Return a tuple of the points that make up this edge.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing this point.

Return the hou.Geometry object containing this point.

`prims()` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a tuple of the prims that has this edge

Return a tuple of the prims that has this edge

`edgeId()` → `str`

Return a string such as p8-9 that identifies the edge

Return a string such as p8-9 that identifies the edge

`length()` → `float`

Returns the length of this edge

Returns the length of this edge

---

# hou.EdgeGroup

_Kind: unknown_



[hou](index.html)

# hou.EdgeGroup class

A named group of edges inside a Geometry object.

Edge groups reside inside the geometry, and each edge group has a unique name.

See [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") for more information about edges. See also
[hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object."), [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object."), and [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object.").

## Methods 

`name()`

Return the name of the group. Each edge group has a unique name.

Return the name of the group.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry object containing this group.

Return the geometry object containing this group.

`edges()` → `tuple` of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")

Return the contents of this group.

See also [hou.EdgeGroup.iterEdges](EdgeGroup.html#iterEdges).

Return the contents of this group.

`iterEdges()` → generator of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")

Return a generator that iterates through all the contents of this group.

Whereas [hou.EdgeGroup.edges](EdgeGroup.html#edges) allocates and returns a tuple of all the
edges in the group, this method returns a generator object that will yield
[hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") objects on demand.

Return a generator that iterates through all the contents of this group.

`contains(edge)` → `bool`

Return whether or not an edge is in this group.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the edge belongs to a different
geometry object than this group.

Return whether or not an edge is in this group.

`edgeCount()` → `int`

Returns the number of edges in this group.

Returns the number of edges in this group.

`add(edge_or_list_or_edge_group)`

If given a [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") or a list of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")'s, add the edge(s) to
the group. If given a [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object."), merge the contents of the other
edge group with this group (the other group is unaffected). You would
typically call this method from the code of a Python-defined SOP.

It is ok to add edges to the group that were already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the edge or edge group belong to a
different geometry object than this group.

If given a hou.Edge or a list of hou.Edge's, add the edge(s) to
the group.

`remove(edge_or_list_or_edge_group)`

If given a [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") or a list of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")'s, remove the edge(s)
from the group. If given a [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object."), remove all edges in the
other group from this group (the other group is unaffected). You would
typically call this method from the code of a Python-defined SOP.

It is not an error to try to remove an edge from the group that wasn’t
already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the edge belongs to a different
geometry object than this group.

If given a hou.Edge or a list of hou.Edge's, remove the edge(s)
from the group.

`clear()`

Remove all edges from this group. You would typically call this method
from the code of a Python-defined SOP.

The edges remain in the geometry; only the group is affected.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove all edges from this group.

`destroy()`

Remove this group from the geometry. You would typically call this method
from the code of a Python-defined SOP.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove this group from the geometry.

`dataId()`

Returns the data id that represents the contents of this group.

Returns the data id that represents the contents of this group.

`incrementDataId()`

Increment the data id to indicate that the contents of this group has
changed.

Increment the data id to indicate that the contents of this group has
changed.

---

# hou.Face

_Kind: unknown_



[hou](index.html)

# hou.Face class

A Face is a kind of geometry primitive (Prim object) that contains a
sequence of vertices (Vertex objects). How these vertices are used depends on
the type of face; polygons, for example, use the vertices to define the
edges of the polygon, while NURBS curves use them as control points.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.Face**   - [hou.Polygon](Polygon.html) |

A [hou.Surface](Surface.html "A Surface is a kind of geometry primitive (Prim object) that contains a
two dimensional grid of vertices (Vertex objects).  How these vertices are
used depends on the type of surface: meshes, for example, use the vertices to
define a quadrilateral mesh, while NURBS surfaces use them as control
points."), on the other hand, stores a two dimension grid of
vertices, and might be a NURBS surface, Bezier surface, or quadrilateral mesh.

## Methods 

`addVertex(point)` → [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Create a new vertex inside this face, adding it to the end of the vertex
list. You would typically call this method from the code of a
Python-defined SOP.

`point` is a [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") object that the new vertex will refer to. See
[hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") for information on the relationship between points and
vertices.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

```
# These arrays define point positions and a set of polygons composed
# of those points.  Note that the point positions could also be floating
# point values.
point_positions = ((0,0,0), (1,0,0), (1,1,0), (0,1,0))
poly_point_indices = ((0,1,2), (2,3,0))

geo = hou.pwd().geometry()

# Create all the points.
points = []
for position in point_positions:
    points.append(geo.createPoint())
    points[-1].setPosition(position)

# Now create the polygons, adding vertices that refer to the points.
for point_indices in poly_point_indices:
    poly = geo.createPolygon()
    for point_index in point_indices:
        poly.addVertex(points[point_index])
```

See also:

- [hou.Geometry.createPoint](Geometry.html#createPoint)
- [hou.Geometry.createPolygon](Geometry.html#createPolygon)

Create a new vertex inside this face, adding it to the end of the vertex
list.

`vertex(index)`

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

`isClosed() -> bool`

Return whether the first and last vertex are connected.

An open face forms a multi-segment line or curve, since the first and last
vertices are not connected. A closed face forms a very thin surface.

Return whether the first and last vertex are connected.

`setIsClosed(on)`

Set whether the face is open or closed. See [hou.Face.isClosed](Face.html#isClosed) for
more information. You would typically call this method from the code of a
Python-defined SOP.

Note that this method will raise [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") on a Bezier
curve. See [hou.Geometry.createBezierCurve](Geometry.html#createBezierCurve) for more information.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Set whether the face is open or closed.

`closed() -> bool`

This method is deprecated in favor of [hou.isClosed](isClosed.html).

This method is deprecated in favor of hou.isClosed.

`normal()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the vector that’s perpendicular to the face.

Return the vector that’s perpendicular to the face.

`positionAt(u)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a normalized (i.e. from 0 to 1) u value, return the position
of the curve at that parametric location.

Given a normalized (i.e.

`attribValueAt(attrib_or_name, u, du=0)` → `int`, `float`, `str` or `tuple`

Return an attribute value at a normalized u parametric position on
the curve. If du is 0, returns the interpolated attribute value;
otherwise, returns the derivative of the attribute value.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute is not a point or vertex
attribute. If you want a primitive attribute value, it doesn’t vary across
the surface, so use [hou.Prim.attribValue](Prim.html#attribValue).

Return an attribute value at a normalized u parametric position on
the curve.

`arcLength(u_start, u_stop, divs=10)` ->`float`

Given normalized (i.e. from 0 to 1) u\_start and u\_stop values, return the length
of the arc of curve. divs represents the number of divisions per spans. Increasing
it increases the precision of the computation.

Given normalized (i.e.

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

---

# hou.Geometry

_Kind: unknown_



[hou](index.html)

# hou.Geometry class

A Geometry object contains the points and primitives that define a 3D geometric shape. For example, each SOP node in Houdini generates a single Geometry object.

|  |  |
| --- | --- |
| On this page | - [Geometry Modification](#geometry-modification) - [Methods](#methods)    - [Attributes](#attributes)   - [Intrinsics](#intrinsics)   - [Data Modification](#data-modification)   - [Averages](#averages)   - [Creation](#creation)   - [Deletion](#deletion)   - [Groups](#groups)   - [Freezing](#freezing)   - [Nodes](#nodes)   - [Points](#points)   - [Edges](#edges)   - [Primitives](#primitives)   - [Vertices](#vertices)   - [Data](#data)   - [Transformation](#transformation)   - [Loops](#loops)   - [Selection](#selection)   - [Packed Folders](#packed-folders) |

If you ask a SOP for its geometry via [hou.SopNode.geometry](SopNode.html#geometry), you’ll get
a read-only reference to it. If the SOP recooks, the corresponding Geometry
object will update to the SOP’s new geometry. If the SOP is deleted, accessing
the Geometry object will raise a [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.") exception. If
you call methods that try to modify the geometry, they will raise a
[hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") exception.

Note

Whenever you call a method on a hou.Geometry object, Houdini will first
attempt to acquire a handle to the underlying geometry. When working with
read-only references to geometry on a SOP node, if the SOP in question
fails to cook after the read-only reference has been assigned to a
variable then any calls to methods on that variable will throw a
[hou.InvalidGeometry](InvalidGeometry.html "Exception raised when you try to access a reference to SOP Geometry that has since failed to cook.") exception. If you receive this exception, your
read-only reference is still 'live' and so methods on it will be accessible
when the node errors are resolved, until then your code should handle this
exception to avoid getting further errors. See [hou.Geometry.isValid](Geometry.html#isValid)

If you do not want the geometry to update when the SOP recooks, you can call
[hou.Geometry.freeze](Geometry.html#freeze). freeze returns another Geometry object that will
not change when the SOP recooks. Accessing frozen Geometry is slightly faster,
since Houdini does not need to look up the SOP node for each access, so you
may want to use frozen geometry for speed-crucial operations.

If you're writing a SOP using Python, you will have read-write access to
the geometry, and it will be frozen. To create a Python-defined SOP,
select **File ▸ New Operator Type…** and place the Python code in the
**Code** tab.

Finally, you can allocate a new frozen geometry with read-write access by
creating an instance of [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").

## Geometry Modification 

Since Houdini 18, modifying geometry outside of cooking that is then passed
into other HOM methods requires a corresponding increment of the appropriate
[data ids](AttribDataId.html "Used for detecting when contents of geometry have changed") as well as incrementing the modification
counter. This is especially important if you pass this geometry to be processed
such as [hou.SopVerb.execute](SopVerb.html#execute) since it uses data id optimizations. The
simplest way to do this is to call [hou.Geometry.incrementAllDataIds](Geometry.html#incrementAllDataIds).
However, a fine-grained list of methods can used to obtain the best
performance:
[hou.Geometry.incrementDataIdsForAddOrRemove](Geometry.html#incrementDataIdsForAddOrRemove),
[hou.Geometry.incrementPrimitiveIntrinsicsDataId](Geometry.html#incrementPrimitiveIntrinsicsDataId),
[hou.Geometry.incrementTopologyDataId](Geometry.html#incrementTopologyDataId),
[hou.Attrib.incrementDataId](Attrib.html#incrementDataId),
[hou.PointGroup.incrementDataId](PointGroup.html#incrementDataId),
[hou.PrimGroup.incrementDataId](PrimGroup.html#incrementDataId),
[hou.EdgeGroup.incrementDataId](EdgeGroup.html#incrementDataId),
[hou.VertexGroup.incrementDataId](VertexGroup.html#incrementDataId),
[hou.Geometry.incrementModificationCounter](Geometry.html#incrementModificationCounter).

When modifying geometry while inside a [![](../../icons/MISC/python.svg)Python](../../nodes/sop/python.html "Runs a Python snippet to modify the incoming geometry.") SOP, all data ids are
automatically incremented, as well as the geometry change counter. To opt out
of automatic data ids incrementing, call
[hou.SopNode.setManagesAttribDataIds](SopNode.html#setManagesAttribDataIds) with `True`. Note that you cannot
opt out of incrementing the geometry change counter, it must be always done
whenever a SOP node cooks. When unsure, it is better to leave
[hou.SopNode.managesAttribDataIds](SopNode.html#managesAttribDataIds) to the default `False` or else there is
a risk that users of the output geometry (eg. the viewport) will fail to update
when the geometry has changed.

## Methods 

`__init__(src_geo=None, clone_data_ids=False)`

Return a new `Geometry` as either empty if `src_geo` is `None`, or as a
deep copy of `src_geo`.

When `src_geo` is not `None`, `clone_data_ids` specifies whether the new
copy has the same data ids. This is useful to enable optimizations that
cache data by only looking at the attribute data id regardless of whether
it is from the same geometry object or not. Otherwise, the new copy will
have data ids that are unique.

Return a new Geometry as either empty if src\_geo is None, or as a
deep copy of src\_geo.

`isValid()`

Check that the hou.Geometry object references a non-null geometry.

Will only be `False` when the hou.Geometry is a read-only reference to a
SOP node’s geometry that has failed to cook since the reference was assigned.

Will always be `True` for a 'frozen' geometry, see also [hou.Geometry.freeze](Geometry.html#freeze).

Check that the hou.Geometry object references a non-null geometry.

## Attributes 

`findPointAttrib(name, scope=hou.attribScope.Public)` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") or `None`

Look up a point attribute by name. Returns the corresponding
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, or None if no attribute exists with that name.

name

The name of the point attribute.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the attribute is
public or private.

Note that the point position attribute is named `P` and is 3 floats in
size. Also, the point weight attribute is named `Pw` and is 1 float in
size. `P` always exists, but `Pw` may not.

See [hou.Point.attribValue](Point.html#attribValue) for an example.

Look up a point attribute by name.

`findPrimAttrib(name, scope=hou.attribScope.Public)` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") or `None`

Look up a primitive attribute by name. Returns the corresponding
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, or None if no attribute exists with that name.

name

The name of the primitive attribute.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the attribute is
public or private.

Look up a primitive attribute by name.

`findVertexAttrib(name, scope=hou.attribScope.Public)` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") or `None`

Look up a vertex attribute by name. Returns the corresponding
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, or None if no attribute exists with that name.

name

The name of the vertex attribute.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the attribute is
public or private.

Look up a vertex attribute by name.

`findGlobalAttrib(name, scope=hou.attribScope.Public)` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") or `None`

Look up a global (a.k.a. detail) attribute by name. Returns the
corresponding [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, or None if no attribute exists with
that name.

name

The name of the global attribute.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the attribute is
public or private.

Look up a global (a.k.a.

`pointAttribs(scope=hou.attribScope.Public)` → `tuple` of [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Return a tuple of all the point attributes.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the public or private
attributes should be listed.

Note that the point position attribute is named `P` and is 3 floats in
size. Also, the point weight attribute is named `Pw` and is 1 float in
size. `P` always exists, but `Pw` may not.

Return a tuple of all the point attributes.

`primAttribs(scope=hou.attribScope.Public)` → `tuple` of [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Return a tuple of all the primitive attributes.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the public or private
attributes should be listed.

Return a tuple of all the primitive attributes.

`vertexAttribs(scope=hou.attribScope.Public)` → `tuple` of [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Return a tuple of all the vertex attributes.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the public or private
attributes should be listed.

Return a tuple of all the vertex attributes.

`globalAttribs(scope=hou.attribScope.Public)` → `tuple` of [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Return a tuple of all the global (a.k.a. detail) attributes.

scope

A [hou.attribScope](attribScope.html "Enumeration of geometry attribute scope.") value to specify whether the public or private
attributes should be listed.

Return a tuple of all the global (a.k.a.

`addAttrib(type, name, default_value, transform_as_normal=False, create_local_variable=True)` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Create a new point, primitive, vertex, or global (a.k.a. detail) attribute.
Returns a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object describing the newly created attribute.
You would typically call this method from the code of a Python-defined
SOP.

type

A [hou.attribType](attribType.html "Enumeration of geometry attribute types.") value to specify if the new attribute should be
a point, primitive, vertex, or global attribute.

name

The new attribute’s name. Each attribute in the geometry must have
a unique name.

default\_value

The default value for this attribute. When an attribute is created,
all existing elements (e.g. primitives or points) will store this
value. As well, elements that you add later will also use this value.

**This value also determines the attribute’s data type**.

You can use one of the following Python types:

- `int`
- `float`
- `str`
- sequence (generator, iterator, list, or tuple) of `int`
- sequence of `float`
- sequence of `str`
- `dict`
- sequence of `dict`

If the default value is a sequence of integers or floats, the sequence
size will determine the attribute’s size. Otherwise, the attribute’s
size is 1.

String attributes do not support a default value and use this value
solely for type determination.

transform\_as\_normal

This parameter may only be set to `True` when the default value is a
sequence of 3 floats. For such attributes, Houdini will not modify the
attribute values when it transforms (translates, rotates, etc.) the
geometry. If you want to the attribute to be transformed as a vector
(such as a normal vector) when Houdini transforms the geometry, set
this parameter to `True`.

create\_local\_variable

If `True`, Houdini will create a local variable for this attribute
that may be used in parameter expressions. The name of the local
variable is the attribute’s name, all in upper case. The mapping from
attribute names to local variables is stored in a special global
attribute named `"varmap"`.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if an attribute with this name already
exists. If you are familiar with the C++ Houdini Development Kit (HDK),
you know that Houdini can support attributes with the same name but with
different types. However, many SOPs do not let you distinguish between
attributes that have the same name, and multiple attributes with the same
name are discouraged. For this reason, you cannot create them with this
method.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if transform\_as\_normal is `True` and the
default value is not a sequence of 3 floats.

```
# Create an integer point attribute of size 1 named "population", and
# create 5 points with attribute values 0, 5, 10, 15, and 20.  This code
# will work from inside a Python SOP, but not from the Python shell.
geo = hou.pwd().geometry()
population_attrib = geo.addAttrib(hou.attribType.Point, "population", 0)
for i in range(5):
    point = geo.createPoint()
    point.setPosition((i, 0, 0))
    point.setAttribValue(population_attrib, i * 5)
```

The following example shows how to copy an existing attribute:

```
def copyAttrib(attrib, new_name):
    return attrib.geometry().addAttrib(
        attrib.type(), new_name, attrib.defaultValue(), attrib.isTransformedAsNormal())
```

If `create_local_variable` is `True`, this function performs the equivalent
of the following code:

```
def addLocalVariable(geo, attrib_name):
    '''Create a geometry attribute and add a local variable for it.'''
    # The variable mappings are stored in the varmap attribute's string
    # table.  This table is different than varmap's current value, which
    # simply refers to an entry in that table.  So, to ensure an entry
    # exists in the table, we simply set varmap's value.
    map_value = "%s -> %s" % (attrib_name, attrib_name.upper())
    if geo.findGlobalAttrib("varmap") is None:
        geo.addAttrib(hou.attribType.Global, "varmap", "")
    geo.setGlobalAttribValue("varmap", map_value)
```

See also:

- [hou.Prim.setAttribValue](Prim.html#setAttribValue)
- [hou.Point.setAttribValue](Point.html#setAttribValue)
- [hou.Prim.setAttribValue](Prim.html#setAttribValue)
- [hou.Geometry.setGlobalAttribValue](Geometry.html#setGlobalAttribValue)
- [hou.Geometry.setArrayAttrib](Geometry.html#setArrayAttrib)

Create a new point, primitive, vertex, or global (a.k.a.

`addArrayAttrib(type, name, data_type, tuple_size=1)` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Create a new point, primitive, vertex, or global (a.k.a. detail) array
attribute. Returns a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object describing the newly created
attribute. You would typically call this method from the code of a
Python-defined SOP.

type

A [hou.attribType](attribType.html "Enumeration of geometry attribute types.") value to specify if the new attribute should be
a point, primitive, vertex, or global attribute.

name

The new attribute’s name. Each attribute in the geometry must have
a unique name.

data\_type

A [hou.attribData](attribData.html "Enumeration of attribute data types.") value to specify if the new attribute should be
an int, float, or string attribute.

tuple\_size

The new attribute’s tuple size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if an attribute with this name already
exists. If you are familiar with the C++ Houdini Development Kit (HDK),
you know that Houdini can support attributes with the same name but with
different types. However, many SOPs do not let you distinguish between
attributes that have the same name, and multiple attributes with the same
name are discouraged. For this reason, you cannot create them with this
method.

Create a new point, primitive, vertex, or global (a.k.a.

`attribValue(name_or_attrib)` → `int`, `float`, `str`, `tuple` or `dict`

Return the global (a.k.a. detail) attribute value for a particular
attribute. The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")
object.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name.

Return the global (a.k.a.

`floatAttribValue(name_or_attrib)` → `float`

Return the global (a.k.a. detail) attribute value for a particular floating
point attribute. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or the attribute is not a float of size 1.

In most cases, you’ll just use [hou.Geometry.attribValue](Geometry.html#attribValue) to access
attribute values. Houdini uses this method internally to implement
attribValue.

Return the global (a.k.a.

`floatListAttribValue(name_or_attrib)` → `tuple` of `float`

Return the global (a.k.a. detail) attribute value for a particular floating
point attribute. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The return value is a list of floats.

It is valid to call this method when the attribute’s size is 1. In this
case, a list with one element is returned.

See also:

- [hou.Geometry.attribValue](Geometry.html#attribValue)

Return the global (a.k.a.

`intAttribValue(name_or_attrib)` → `int`

Return the global (a.k.a. detail) attribute value for a particular integer
attribute of size 1. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See [hou.Geometry.floatAttribValue](Geometry.html#floatAttribValue) for more
information.

Return the global (a.k.a.

`intListAttribValue(name_or_attrib)` → `tuple` of `int`

Return the global (a.k.a. detail) attribute value for a particular integer
attribute. The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")
object. The return value is a list of ints. See
[hou.Geometry.floatListAttribValue](Geometry.html#floatListAttribValue) for more information.

Return the global (a.k.a.

`stringAttribValue(name_or_attrib)` → `str`

Return the global (a.k.a. detail) attribute value for a particular string
attribute. The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")
object. See [hou.Geometry.floatAttribValue](Geometry.html#floatAttribValue) for more information.

Return the global (a.k.a.

`stringListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the global (a.k.a. detail) attribute value for a particular string
attribute. The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")
object. The return value is a list of strings. See
[hou.Geometry.floatListAttribValue](Geometry.html#floatListAttribValue) for more information.

Return the global (a.k.a.

`dictAttribValue(name_or_attrib)` → `dict`

Return the global (a.k.a detail) attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Geometry.floatAttribValue](Geometry.html#floatAttribValue) for more information.

Return the global (a.k.a detail) attribute value for a particular dictionary attribute.

`dictListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the global (a.k.a detail) attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of dictionaries.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned. See
[hou.Geometry.floatAttribValue](Geometry.html#floatAttribValue) for more information.

Return the global (a.k.a detail) attribute value for a particular dictionary attribute.

`setGlobalAttribValue(name_or_attrib, attrib_value)`

Set a global (a.k.a. detail) attribute value. The attribute may be
specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. You would typically call
this method from the code of a Python-defined SOP.

If the attribute is an array attribute, then a sequence of values with
length divisble by the attribute’s tuple size must be passed in for
`attrib_value`. Any values at the end of the sequence that do not complete
a tuple with the desired size are discarded.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or if the attribute’s data type does not match the value passed in.
If the attribute’s size is more than 1, the attribute value must be a
sequence of integers/floats, and the size of the sequence must match the
attribute’s size.

If the attribute is an array, the seqeunce must be a flat array,
not an array of tuples. If the attribute is float, ensure the
python objects are float, and not integer (1.0, not 1).

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

```
# This code will work from inside a Python SOP, but not from the Python
# shell.
geo = hou.pwd().geometry()
geo.addAttrib(hou.attribType.Global, "author", "")
geo.addAttrib(hou.attribType.Global, "version", (0, 0, 0))
geo.setGlobalAttribValue("author", "Joe")
geo.setGlobalAttribValue("version", (1, 0, 7))
```

Here is an example for setting values in a global array attribute:

```
geo = hou.pwd().geometry()
geo.addArrayAttrib(
    hou.attribType.Global, "data", hou.attribData.Float, tuple_size=3)

# This will set the global attribute's value to 
# [(1.0, 2.0, 3.0), (4.0, 5.0, 6.0)].
geo.setGlobalAttribValue("data", [1.0, 2.0, 3.0, 4.0, 5.0, 6.0])
```

See also:

- [hou.Geometry.attribValue](Geometry.html#attribValue)
- [hou.Point.setAttribValue](Point.html#setAttribValue)
- [hou.Prim.setAttribValue](Prim.html#setAttribValue)
- [hou.Vertex.setAttribValue](Vertex.html#setAttribValue)

Set a global (a.k.a.

`attributeCaptureRegions()` → `tuple` of `str`

Returns a tuple of strings representing the capture region paths for
this geometry. The capture regions are identified from the geometry’s capture
attributes.

See also:

- [hou.Geometry.attributeCaptureObjectPaths](Geometry.html#attributeCaptureObjectPaths)

Returns a tuple of strings representing the capture region paths for
this geometry.

`attributeCaptureObjectPaths()` → `tuple` of `str`

Returns a tuple of strings representing the capture object paths for
this geometry. The capture objects are those used to capture this geometry and
are identified from the geometry’s capture attributes. The skeleton root path
is prepended to the capture object paths and the object nodes are given by:

```
# This code will work from inside a Python SOP, but not from the Python
# shell.
geo = hou.pwd().geometry()
nodes = [hou.node(x) for x in geo.attributeCaptureObjectPaths()]
```

See also:

- [hou.Geometry.attributeCaptureRegions](Geometry.html#attributeCaptureRegions)

Returns a tuple of strings representing the capture object paths for
this geometry.

`attribType()` → [hou.attribType](attribType.html "Enumeration of geometry attribute types.") enum value

Return the enumerated value [hou.attribType.Global](attribType.html#Global). Points,
primitives, vertices, and geometry support the same set of methods for
querying their attributes, and this method is one of them.

See also:

- [hou.Prim.attribType](Prim.html#attribType)
- [hou.Point.attribType](Point.html#attribType)
- [hou.Vertex.attribType](Vertex.html#attribType)

Return the enumerated value hou.attribType.Global.

`renamePointAttrib(old_name, new_name)`

Rename the point attribute with the specified old name to the new name.
This method is typically called from within a Python-defined SOP when the
SOP’s geometry is writable.

Raises `GeometryPermissionError` if called on a read-only geometry.
Raises `TypeError` if `old_name` or `new_name` is None.
Raises `OperationFailed` if no such point attribute with the old name
exists.
Raises `OperationFailed` if a point attribute with the new name already
exists.

Rename the point attribute with the specified old name to the new name.

`renamePrimAttrib(old_name, new_name)`

Rename the primitive attribute with the specified old name to the new name.
This method is typically called from within a Python-defined SOP when the
SOP’s geometry is writable.

Raises `GeometryPermissionError` if called on a read-only geometry.
Raises `TypeError` if `old_name` or `new_name` is None.
Raises `OperationFailed` if no such primitive attribute with the old name
exists.
Raises `OperationFailed` if a primitive attribute with the new name already
exists.

Rename the primitive attribute with the specified old name to the new name.

`renameVertexAttrib(old_name, new_name)`

Rename the vertex attribute with the specified old name to the new name.
This method is typically called from within a Python-defined SOP when the
SOP’s geometry is writable.

Raises `GeometryPermissionError` if called on a read-only geometry.
Raises `TypeError` if `old_name` or `new_name` is None.
Raises `OperationFailed` if no such vertex attribute with the old name
exists.
Raises `OperationFailed` if a vertex attribute with the new name already
exists.

Rename the vertex attribute with the specified old name to the new name.

`renameGlobalAttrib(old_name, new_name)`

Rename the global attribute with the specified old name to the new name.
This method is typically called from within a Python-defined SOP when the
SOP’s geometry is writable.

Raises `GeometryPermissionError` if called on a read-only geometry.
Raises `TypeError` if `old_name` or `new_name` is None.
Raises `OperationFailed` if no such global attribute with the old name
exists.
Raises `OperationFailed` if a global attribute with the new name already
exists.

Rename the global attribute with the specified old name to the new name.

`generateAttribMenu(attrib_type=None, data_type=None, min_size=1, max_size=-1, array_type=True, scalar_type=True, case_sensitive=True, pattern="*", decode_tokens=False)` → `tuple` of `str`

Generates the tokens and labels for a [parameter menu](../locations.html#parameter_menu_scripts) listing the geometry’s attributes.

attrib\_type

A [hou.attribType](attribType.html "Enumeration of geometry attribute types.") value specifying whether to list point, primitive, vertex, or global attributes.
Providing a value of `None` will list attributes of all types.

data\_type

Filters the attribute list to include only attributes with the specified [hou.attribData](attribData.html "Enumeration of attribute data types.") data type.
Providing a value of `None` will list attributes of all data types.

min\_size

Includes only attributes whose [size](Attrib.html#size) is at least this value.

max\_size

If greater than `min_size`, includes only attributes whose [size](Attrib.html#size) is at most this value.

array\_type

Specifies whether array attributes should be included.

scalar\_type

Specifies whether attributes that do not contain array data should be included.

case\_sensitive

Specifies whether the menu labels are produced in a case-sensitive order.
This also controls whether the `pattern` is treated as case-sensitive.

pattern

Specifies a pattern of attribute names that should be included.

decode\_tokens

If enabled, the menu tokens will contain the [decoded](text.html#decodeAttrib) attribute names rather than the actual attribute names.
This can be useful for parameters that support matching against decoded attribute names.

Generates the tokens and labels for a parameter menu listing the geometry’s attributes.

`copyAttrib(attrib)`

Copy an attribute from another geometry. The attribute with the same name and
right context must exist on the current geometry.
Raises `OperationFailed` on failure describing the error condition in detail.

Copy an attribute from another geometry.

`copyAttrib(attrib)`

Copy an attribute [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") from another geometry. An attribute with the same name and
right context must exist on the current geometry.
Raises `OperationFailed` on failure describing the error condition in detail.

Copy an attribute hou.Attrib from another geometry.

`copyAttribs(attribs)`

Copy a list of attributes [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") from another geometry. Attributes with the same name and right context must exist on the current geometry.
Raises `OperationFailed` on failure describing the error condition in detail.

Copy a list of attributes hou.Attrib from another geometry.

## Intrinsics 

`intrinsicValue(intrinsic_name)` → `int`, `float`, `str`, or `tuple`

Gets the value of an “intrinsic”, often computed, value of the geometry,
such as `memoryusage`, `pointcount`, `pointattributes`, and so on. Raises
`OperationFailed` if the given intrinsic name does not exist.

You can also view these values in the user interface using the
[geometry spreadsheet](../../ref/panes/geosheet.html).

In Houdini, some primitives have “intrinsic” values which can’t be accessed
directly through the attribute interface. Most intrinsic values are
computed, such as `measuredarea`, however a few are writeable with the
[setIntrinsicValue method](Geometry.html#setIntrinsicValue). For example, sphere
primitives have a transform matrix as part of their definition.

You can get a list of the available intrinsic value names with the
[intrinsicNames method](Geometry.html#intrinsicNames). Different geometry types will have
different intrinsic values available.

Bounding box intrinsic values like `bounds` are returned in (xmin, xmax,
ymin, ymax, zmin, zmax) order.

Gets the value of an intrinsic, often computed, value of the geometry,
such as memoryusage, pointcount, pointattributes, and so on.

`intrinsicNames()` → `tuple` of `str`

Returns a tuple of strings representing the intrinsic values available for
this geometry. Different geometry types will have different intrinsic values
available. You can then get or set the value using
[intrinsicValue](Geometry.html#intrinsicValue) and/or [setIntrinsicValue](Geometry.html#setIntrinsicValue).

See the [intrinsicValue method](Geometry.html#intrinsicValue) for more information.

Returns a tuple of strings representing the intrinsic values available for
this geometry.

`intrinsicValueDict()` → `dict` of `str` to `value`

Returns a dictionary mapping intrinsic names to their values.

Returns a dictionary mapping intrinsic names to their values.

`setIntrinsicValue(intrinsic_name, value)`

Some “intrinsic” values can be modified. For example, you change the
internal size and rotation (transform) of a sphere primitive by passing a 16
float tuple representing the transform to `setIntrinsicValue`. Raises
`Error` if the intrinsic is not writeable or does not accept the passed
value, or if the given intrinsic name does not exist.

Note

Modifying the geometry directly will lock the geometry’s parent node.

See the [intrinsicValue method](Geometry.html#intrinsicValue) for more information.

Some intrinsic values can be modified.

`intrinsicReadOnly(intrinsic_name)` → `bool`

This method is not yet documented.

Returns whether the intrinsic is read-only or can be modified with
setIntrinsicValue()

`intrinsicSize(intrinsic_name)` → `int`

This method is not yet documented.

Returns the intrinsic value tuple size.

`preferredPrecision()` → `int`

Returns the preferred computation precision of the geometry.
This can be used to determine what sort of attributes to create
and what precision to run intermediate computations in. Can
be either 32 or 64.

Returns the preferred computation precision of the geometry.

`setPreferredPrecision(int)`

Adjusts the preferred precision of the geometry. The value should
be either 32 or 64. Nodes may use this precision as a hint to
set default attribute creation and computation to a certain
precision.

Adjusts the preferred precision of the geometry.

## Data Modification 

`vexAttribDataId()` → tuple of `int`

Return the same list of integers that the [attribdataid](../../vex/functions/attribdataid.html "Returns the data id of a geometry attribute.") VEX function
returns when calling `attribdataid(geo, "meta", "detail")`. It is an
identifier that can be used as a conservative check whether there are any
modifications to this object. The value of
[hou.Geometry.modificationCounter](Geometry.html#modificationCounter) is included in the return value.

Return the same list of integers that the attribdataid VEX function
returns when calling attribdataid(geo, "meta", "detail").

`modificationCounter()` → `int` or `long`

Return a counter that can be used as a conservative check to determine if
changes have been made to this object. Note that this counter is not unique
across different [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") objects. To compare these values across
different geometries, use [hou.Geometry.vexAttribDataId](Geometry.html#vexAttribDataId) instead.

Return a counter that can be used as a conservative check to determine if
changes have been made to this object.

`incrementModificationCounter()`

Increment the modification counter to mark this object as having its
contents modified.

Increment the modification counter to mark this object as having its
contents modified.

`incrementAllDataIds()`

Increment all data ids on attributes in this geometry. Use this as an easy
way to mark that everything in this geometry has changed. Internally, this
also calls [hou.Geometry.incrementModificationCounter](Geometry.html#incrementModificationCounter).

Increment all data ids on attributes in this geometry.

`incrementDataIdsForAddOrRemove(for_points=True, for_prims=True)`

Increment data ids which indicate that points and/or primitives have
been added or removed.

Increment data ids which indicate that points and/or primitives have
been added or removed.

`primitiveIntrinsicsDataId()`

Returns the data id that represents the contents of primitives, excluding
primitive attributes. Note that this data id is also incremented whenever
the number of primitives changes as well.

Returns the data id that represents the contents of primitives, excluding
primitive attributes.

`incrementPrimitiveIntrinsicsDataId()`

Increment the primitive intrinsics data id to indicate that the contents of
primitives have changed, excluding primitive attributes.

Increment the primitive intrinsics data id to indicate that the contents of
primitives have changed, excluding primitive attributes.

`topologyDataId()`

Returns the data id that represents the topology of this geometry such as
when points are wired to primitives.

Returns the data id that represents the topology of this geometry such as
when points are wired to primitives.

`incrementTopologyDataId()`

Increment data ids to indicate that topology in this geometry has changed
in some way.

Increment data ids to indicate that topology in this geometry has changed
in some way.

## Averages 

`pointBoundingBox(pointpattern)` → [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.")

Return an axis-aligned 3D bounding box that is sized and positioned
to include the points specified by the point pattern. If the pattern
is blank, all points will be included.

Some primitives, such as spheres, extend beyond their points. This
extension will not be included.

Return an axis-aligned 3D bounding box that is sized and positioned
to include the points specified by the point pattern.

`primBoundingBox(primpattern)` → [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.")

Return an axis-aligned 3D bounding box that is sized and positioned
to include the primitives specified by the primitive pattern. If the
pattern is blank, all primitives will be included.

Some primitives, such as spheres, extend beyond their points. This
extension will be included.

Return an axis-aligned 3D bounding box that is sized and positioned
to include the primitives specified by the primitive pattern.

`boundingBox(transform=None)` → [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.")

Return an axis-aligned 3D bounding box (of optionally transformed instantiation) that is sized and positioned to be
large enough to hold this geometry.

`transform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") that transforms the geometry instance. Does not change the original geometry.

Return an axis-aligned 3D bounding box (of optionally transformed instantiation) that is sized and positioned to be
large enough to hold this geometry.

`orientedBoundingBox()` → [hou.orientedBoundingBox](orientedBoundingBox.html)

Return an oriented 3D bounding box that is sized and positioned to be
large enough to hold this geometry.

Return an oriented 3D bounding box that is sized and positioned to be
large enough to hold this geometry.

`orientedPointBoundingBox(pointpattern)` → [hou.OrientedBoundingBox](OrientedBoundingBox.html "An oriented 3D rectangular region.")

Return an oriented 3D bounding box that is sized and positioned
to include the points specified by the point pattern. If the pattern
is blank, all points will be included.

Some primitives, such as spheres, extend beyond their points. This
extension will not be included.

Return an oriented 3D bounding box that is sized and positioned
to include the points specified by the point pattern.

`orientedPrimBoundingBox(primpattern)` → [hou.OrientedBoundingBox](OrientedBoundingBox.html "An oriented 3D rectangular region.")

Return an oriented 3D bounding box that is sized and positioned
to include the primitives specified by the primitive pattern. If the
pattern is blank, all primitives will be included.

Some primitives, such as spheres, extend beyond their points. This
extension will be included.

Return an oriented 3D bounding box that is sized and positioned
to include the primitives specified by the primitive pattern.

`averageMinDistance(local_transform, geometry, geometry_transform)` → `float`

Return the average over all points in ‹geometry› of the minimum
distance to the point set of ‹self›

local\_transform

A transform to be applied to all points in this geometry.

geometry

The geometry to find distances from.

geometry\_transform

A transform to be applied to all points in ‹geometry›.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if ‹geometry› has no vertices.

```
query_geometry = query_node.geometry()
queried_geometry = queried_node.geometry()

# Return the average over all points in <queried_geometry> of the minimum
# distance to the point set of <query_geometry>
query_geometry.averageMinDistance(
    query_node.worldTransform(),
    queried_geometry,
    queried_node.worldTransform())
```

Return the average over all points in geometry of the minimum
distance to the point set of self

`averageEdgeLength()` → `float`

Return the average edge length of the mesh.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if mesh does not contain any edges.

```
# Return the average edge length.
geo.averageEdgeLength()
```

Return the average edge length of the mesh.

## Creation 

`createPoint()` → [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Create a new point located at (0, 0, 0) and return the corresponding
[hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") object. You would typically call this method from the code
of a Python-defined SOP.

If the geometry contains point attributes, the new point receives the
default values for those attributes.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

See [hou.Geometry.addAttrib](Geometry.html#addAttrib), [hou.Geometry.createPolygon](Geometry.html#createPolygon), and
[hou.Face.addVertex](Face.html#addVertex) for examples.

Create a new point located at (0, 0, 0) and return the corresponding
hou.Point object.

`createPoints(point_positions)` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Create a set of points located at the specified positions and return
a tuple of the new [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects. You would typically call this
method from the code of a Python-defined SOP.

`point_positions` can be either a tuple of [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") objects or a
tuple of 3-tuple floating point numbers. For example, if `point_positions`
is `((0, 1, 2), (1, 2, 3))` then this method will create 2 points with one
positioned at (0, 1, 2) and the other at (1, 2, 3).

If the geometry contains point attributes, the new points receive the
default values for those attributes.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if one of the specified point positions does
not contain 3 values (for x, y, z).

See [hou.Geometry.addAttrib](Geometry.html#addAttrib), [hou.Geometry.createPolygons](Geometry.html#createPolygons), and
[hou.Face.addVertex](Face.html#addVertex) for examples.

Create a set of points located at the specified positions and return
a tuple of the new hou.Point objects.

`createPolygon(is_closed=True)` → [hou.Polygon](Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
lines.")

Create a new polygon and return the corresponding [hou.Polygon](Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
lines.")
object. You would typically call this method from the code of a
Python-defined SOP.

The newly created polygon has no vertices. Use [hou.Face.addVertex](Face.html#addVertex)
to add them. The polygon is also closed (see [hou.Face.isClosed](Face.html#isClosed)
for more information) by default unless specified otherwise for a polygon
curve.

If the geometry contains primitive attributes, the new polygon receives the
default values for those attributes.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

```
geo = hou.pwd().geometry()
poly = geo.createPolygon()
for position in (0,0,0), (1,0,0), (0,1,0):
    point = geo.createPoint()
    point.setPosition(position)
    poly.addVertex(point)
```

See [hou.Face.addVertex](Face.html#addVertex) for a slightly more complicated example.

Create a new polygon and return the corresponding hou.Polygon
object.

`createPolygons(points, is_closed=True)` → `tuple` of [hou.Polygon](Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
lines.")

Create a set of polygons with the specified points as vertices and return
a tuple of the new [hou.Polygon](Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
lines.") objects. You would typically call
this method from the code of a Python-defined SOP.

`points` can be either a tuple of tuples of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects
or a tuple of tuples of integers representing the point numbers. For
example, if `points` is `((0, 1, 2), (3, 4, 5, 6))` then this method will
create 2 polygons with one having points 0, 1 and 2 as its vertices and the
other one having points 3, 4, 5 and 6 as its vertices.

The created polygons are closed (see [hou.Face.isClosed](Face.html#isClosed) for more
information) by default unless specified otherwise for polygon curves.

If the geometry contains primitive attributes, then the new polygons
receive the default values for those attributes.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if one of the specified point tuples does not
contain at least 3 elements. Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if one of the
point numbers or [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects do not exist in the geometry.

Example:

```
# Create 6 points in the geometry.
geo = hou.pwd().geometry()
point_positions = (
    (1, 0, 0), (0, 1, 0), (0, 0, 1),
    (1, 1, 0), (1, 0, 1), (0, 1, 1),
)
points = geo.createPoints(point_positions)

# Create 2 polygons.
# The first polygon uses the first 3 points in the geometry as its vertices.
# The second polygon uses the last 3 points in the geometry as its vertices.
polygons = geo.createPolygons(
    ((points[0], points[1], points[2]), (points[3], points[4], points[5])))
```

Create a set of polygons with the specified points as vertices and return
a tuple of the new hou.Polygon objects.

`createTetrahedron()` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Create a new tetrahedron and return the corresponding [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")
object. You would typically call this method from the code of a
Python-defined SOP.

The newly created tetrahedron has four vertices and new points
have been allocated for them. To build a tetrahedron out of existing
points, use [hou.Geometry.createTetrahedronInPlace](Geometry.html#createTetrahedronInPlace)

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Create a new tetrahedron and return the corresponding hou.Prim
object.

`createTetrahedronInPlace(p0, p1, p2, p3)` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Create a new tetrahedron and return the corresponding [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")
object. You would typically call this method from the code of a
Python-defined SOP.

The newly created tetrahedron has four vertices and uses the points
that have been passed into it.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Create a new tetrahedron and return the corresponding hou.Prim
object.

`createHexahedron()` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Create a new hexahedron and return the corresponding [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")
object. You would typically call this method from the code of a
Python-defined SOP.

The newly created hexahedron has eight vertices and new points
have been allocated for them. To build a hexahedron out of existing
points, use [hou.Geometry.createHexahedronInPlace](Geometry.html#createHexahedronInPlace)

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Create a new hexahedron and return the corresponding hou.Prim
object.

`createHexahedronInPlace(p0, p1, p2, p3, p4, p5, p6, p7)` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Create a new hexahedron and return the corresponding [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")
object. You would typically call this method from the code of a
Python-defined SOP.

The newly created hexahedron has eight vertices and uses the points
that have been passed into it.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Create a new hexahedron and return the corresponding hou.Prim
object.

`createNURBSCurve(num_vertices=4, is_closed=False, order=4)` → [hou.Face](Face.html "A Face is a kind of geometry primitive (Prim object) that contains a
sequence of vertices (Vertex objects).  How these vertices are used depends on
the type of face; polygons, for example, use the vertices to define the
edges of the polygon, while NURBS curves use them as control points.")

Create a new NURBS with the specified number of vertices and return it.
You would typically call this method from the code of a Python-defined SOP.

num\_vertices

The number of verticies in the curve. A new point is added to the
geometry for each vertex, and this point is located at the origin until
you change its position. You can also add more vertices with
[hou.Face.addVertex](Face.html#addVertex).

The minimum number of vertices for a NURBS curve is identical to its
order. So for the default order of 4, the curve must have a minimum of
4 vertices. If you specify too few vertices, this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

is\_closed

Controls if the curve is open or closed; see [hou.Face.isClosed](Face.html#isClosed)
for more information. If not specified, the resulting curve is open.
This behavior is different from [hou.Geometry.createPolygon](Geometry.html#createPolygon),
where the new polygon is closed. You can also open or close it with
[hou.Face.setIsClosed](Face.html#setIsClosed).

order

Specifies the curve’s order. The default order is 4, corresponding to
a cubic NURBS curve. An order of 2, the lowest order, will give a curve
with linear segments.

If the geometry contains primitive attributes, the new curve receives the
default values for those attributes.

```
# This code will work from inside a Python SOP, but not from the Python
# shell.
geo = hou.pwd().geometry()
curve = geo.createNURBSCurve(10)
i = 0
for vertex in curve.vertices():
    vertex.point().setPosition((i, i % 3, 0))
    i = i + 1
```

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

See also:

- [hou.Prim.vertices](Prim.html#vertices)
- [hou.Point.setPosition](Point.html#setPosition)

Create a new NURBS with the specified number of vertices and return it.

`createBezierCurve(num_points: 'int' = 4, is_closed: 'bool' = False, order: 'int' = 4)` → [hou.Face](Face.html "A Face is a kind of geometry primitive (Prim object) that contains a
sequence of vertices (Vertex objects).  How these vertices are used depends on
the type of face; polygons, for example, use the vertices to define the
edges of the polygon, while NURBS curves use them as control points.")

Create a new Bezier curve with the specified number of vertices and
return it. You would typically call this method from the code of a
Python-defined SOP.

num\_vertices

The number of verticies in the curve. A new point is added to the
geometry for each vertex, and this point is located at the origin until
you change its position. You can also add more vertices with
[hou.Face.addVertex](Face.html#addVertex).

is\_closed

Controls if the curve is open or closed; see [hou.Face.isClosed](Face.html#isClosed)
for more information. If not specified, the resulting curve is open.
This behavior is different from [hou.Geometry.createPolygon](Geometry.html#createPolygon),
where the new polygon is closed.

order

Specifies the curve’s order. The default order is 4, corresponding to
a cubic Bezier curve. An order of 2, the lowest order, will give a curve
with linear segments.

An open Bezier curve must have `(order - 1) * n + 1` vertices for some
integer `n>=1` (so valid values for order 4 curves are 4, 7, 10, etc.).
A closed Bezier curve must have `(order - 1) * n` vertices (e.g. 3, 6, 9, etc.
for order 4 curve). This restriction does not apply to curves of order 2, however.

As a consequence, you cannot use [hou.Face.setIsClosed](Face.html#setIsClosed) on non-linear
Bezier curves, since the number of vertices would need to change.

See [hou.Geometry.createNURBSCurve](Geometry.html#createNURBSCurve) for more information.

Create a new Bezier curve with the specified number of vertices and
return it.

`createNURBSSurface(rows, cols, is_closed_in_u=False, is_closed_in_v=False)` → [hou.Surface](Surface.html "A Surface is a kind of geometry primitive (Prim object) that contains a
two dimensional grid of vertices (Vertex objects).  How these vertices are
used depends on the type of surface: meshes, for example, use the vertices to
define a quadrilateral mesh, while NURBS surfaces use them as control
points.")

Create a NURBS surface in the XY plane centered at the origin with size
(1, 1) and return it. You would typically call this method from the code
of a Python-defined SOP.

rows, cols

Determines the size of the 2D array of vertices defining the control
points of the surface. The number of cols and rows in each direction,
must be equal to or larger than the U and V orders, respectively.

is\_closed\_in\_u, is\_closed\_in\_v

Controls if the surface is open or closed in each of the U and V
directions; see [hou.Surface.isClosedInU](Surface.html#isClosedInU) for more information.
If not specified, the default behavior is to build an open surface.

order\_u, order\_v

Specifies the surface’s order in each of the U and V directions.
The default order for both is 4, corresponding to a cubic NURBS surface.
An order of 2, the lowest order, will give a surface with linear segments,
essentially a mesh.

If the geometry contains primitive attributes, the new surface receives the
default values for those attributes.

You can move or resize the surface using [hou.Geometry.transformPrims](Geometry.html#transformPrims).

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the number of rows and/or columns
is invalid.

```
# This code will work from inside a Python SOP, but not from the Python
# shell.
geo = hou.pwd().geometry()

# Create a surface with a 10x10 grid of vertices.
surf = geo.createNURBSSurface(10, 10)

# Initially, the center is at (0, 0, 0), size is (1, 1, 1), on the XY
# plane.  Scale to (20, 10) and rotate into the XZ plane.
geo.transformPrims((surf,),
    hou.hmath.buildScale((20, 10, 1)) *
    hou.hmath.buildRotateAboutAxis((1, 0, 0), 90))
```

See also:

- [hou.Geometry.transformPrims](Geometry.html#transformPrims)
- [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")
- [hou.hmath](hmath.html "Houdini and 3D related math functions.")

Create a NURBS surface in the XY plane centered at the origin with size
(1, 1) and return it.

`createBezierSurface(rows, cols, is_closed_in_u=False, is_closed_in_v=False)` → [hou.Surface](Surface.html "A Surface is a kind of geometry primitive (Prim object) that contains a
two dimensional grid of vertices (Vertex objects).  How these vertices are
used depends on the type of surface: meshes, for example, use the vertices to
define a quadrilateral mesh, while NURBS surfaces use them as control
points.")

Create a Bezier surface in the XY plane centered at the origin with size
(1, 1) and return it. You would typically call this method from the code
of a Python-defined SOP.

rows, cols

Determines the size of the 2D array of vertices defining the control
points of the surface.

Note that the number of rows corresponds to `v` and the number or
columns corresponds to `u`, which can be slightly confusing. For
example, `geo.createBezierSurface(9, 7, is_closed_in_u=False, is_closed_in_v=True)` is valid, but `geo.createBezierSurface(9, 7, is_closed_in_u=True, is_closed_in_v=False)` raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

is\_closed\_in\_u, is\_closed\_in\_v

Determines if it is open or closed in each of the `u` and `v`
directions; see [hou.Surface.isClosedInU](Surface.html#isClosedInU) for more information.

order\_u, order\_v

Specifies the surface’s order in of the U and V directions.
The default order for both is 4, corresponding to a cubic NURBS surface.
An order of 2, the lowest order, will give a surface with linear segments,
essentially a mesh.

As with Bezier curves, a Bezier surface has some restrictions on the point
count in each of the U and V directions. For a given direction; if it’s
open the number of points in the direction must be `(order - 1) * n + 1`
for some integer `n >= 1` (e.g. 4, 7, 10, …). If it’s open, the number of
points must be `(order - 1) * n` where `n >= 1` in that direction (e.g.
2, 4, 6, .. for order 3).

You can move or resize the surface using [hou.Geometry.transformPrims](Geometry.html#transformPrims).

If the geometry contains primitive attributes, the new surface receives the
default values for those attributes.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

```
import math

# This code will work from inside a Python SOP, but not from the Python
# shell.
geo = hou.pwd().geometry()

# Build a tube-like object about the y axis.
num_rows, num_cols = (10, 9)
surf = geo.createBezierSurface(num_rows, num_cols, is_closed_in_u=True)
for v_index in range(num_rows):
    for u_index in range(num_cols):
        angle = u_index * (2.0 * math.pi) / num_cols
        surf.vertex(u_index, v_index).point().setPosition(
            (math.cos(angle), v_index / float(num_cols-1), math.sin(angle)))
```

Create a Bezier surface in the XY plane centered at the origin with size
(1, 1) and return it.

`createMeshSurface(rows, cols, is_closed_in_u=False, is_closed_in_v=False)` → [hou.Surface](Surface.html "A Surface is a kind of geometry primitive (Prim object) that contains a
two dimensional grid of vertices (Vertex objects).  How these vertices are
used depends on the type of surface: meshes, for example, use the vertices to
define a quadrilateral mesh, while NURBS surfaces use them as control
points.")

Create a quadrilateral mesh surface in the XY plane centered at the origin
with size (1, 1) and return it. You would typically call this method from
the code of a Python-defined SOP.

Note that a mesh object is not the same as a set of polygons defining the
same shape. A mesh object is a single primitive.

See [hou.Geometry.createNURBSSurface](Geometry.html#createNURBSSurface) for more information.

Create a quadrilateral mesh surface in the XY plane centered at the origin
with size (1, 1) and return it.

`createVolume(xres, yres, zres, bounding_box=None)` → [hou.Volume](Volume.html "A Volume is a kind geometry primitive (Prim object) storing a three
dimensional array of voxels.")

Given the x, y, and z resolution (or size) of a voxel array, add a new
volume primitive to the geometry and return it. The values in the new
volume’s voxels are all zero.

xres, yres, zres

Integers greater than zero that specify the size of the voxel array
in one dimension. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of these
values are not positive.

bounding\_box

A [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.") that specifies the volume’s 3D size. Note that
this size is independent of the volume’s voxel resolution. If
this parameter is None, Houdini uses a bounding box going from
(-1,-1,-1) to (1,1,1).

Given the x, y, and z resolution (or size) of a voxel array, add a new
volume primitive to the geometry and return it.

`createChannelPrim()` → [hou.ChannelPrim](ChannelPrim.html "A ChannelPrim is a geometry primitive (Prim object) which stores channel data.")

Creates and adds a new channel primitive to the geometry and returns it.
The new channel primitive is initialized to an empty channel.

Creates and adds a new channel primitive to the geometry and returns it.

`createPacked(typename, point=None)` → [hou.PackedPrim](PackedPrim.html "A packed primitive.")

`typename`

A string containing the name of a type of packed primitive.
Typical examples are `"PackedDisk"` (on-disk geometry file)
or `"AlembicRef"` (Alembic file).

To see a complete list of possible `typename` values,
run `ginfo -P` on a Houdini tools command line.

`point`

See [hou.PackedPrim](PackedPrim.html "A packed primitive.") for more information.

`createPackedGeometry(geo, point=None)` → [hou.PackedPrim](PackedPrim.html "A packed primitive.")

Create a geometry packed primitive that uses the given embedded geometry.

`geo`

hou.Geometry object to create PackedGeometry primitive with

`point`

See [hou.PackedPrim](PackedPrim.html "A packed primitive.") for more information.

Create a geometry packed primitive that uses the given embedded geometry.

## Deletion 

`deletePrims(prims, keep_points=False)`

Delete a sequence of primitives. You would typically call this method
from the code of a Python-defined SOP.

prims

A list of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects or [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.") to delete with.

keep\_points

If `True`, the primitive will be deleted but its points will remain.

To delete a single primitive, pass in a sequence with one primitive.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

```
# Delete every other primitive:
prims = [p for p in geo.prims() if p.number() % 2 == 0]
geo.deletePrims(prims)

# Delete the first primitive:
geo.deletePrims([geo.iterPrims()[0]])
```

Delete a sequence of primitives.

`deletePrimsOutsideBoundingBox(bbox)`

Delete primitives who’s bounding boxes are entirely outside of the
specified bounding box.

Also deletes points associated with the deleted primitives.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Delete primitives who’s bounding boxes are entirely outside of the
specified bounding box.

`deletePoints(points)`

Delete a sequence of points. You would typically call this method
from the code of a Python-defined SOP.

Note that Houdini will delete any vertices that reference the point.
For example, suppose you have a box with 6 polygons, each with 4 vertices.
Also suppose that each point on the box is shared by 3 vertices on 3
separate polygons. If you delete one of those points, Houdini will remove
each of those vertices from their corresponding polygons, leaving 3
polygons with 4 vertices and 3 polygons with 3 vertices.

To delete a single primitive, pass in a sequence with one point.

points

A list of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects or [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.") to delete with.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Delete a sequence of points.

## Groups 

`findPointGroup(name, scope=hou.groupScope.Public)` → [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.") or `None`

Return the point group with the given name, or `None` if no such group
exists.

name

The name of the point group.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the group is public or
private.

Return the point group with the given name, or None if no such group
exists.

`pointGroups(scope=hou.groupScope.Public)` → `tuple` of [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.")

Return a tuple of all the point groups in the geometry.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the public or private
groups should be listed.

The following function returns the names of all the groups in the
geometry:

```
def pointGroupNames(geometry):
    return [group.name() for group in geometry.pointGroups()]
```

Return a tuple of all the point groups in the geometry.

`createPointGroup(name, is_ordered=False, unique_name=False)` → [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.")

Create a new point group in this geometry.

`name`

The name of the new group. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a
group with this name already exists.

`is_ordered`

Whether or not the new group should be ordered. See
[hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.") for more information about ordered groups.

`unique_name`

By default, an exception is thrown if the given group already exists.
If ‹unique\_name› is set to True, then the name will instead be
modified to a non-existing name based on ‹name›.

Use [hou.PointGroup.destroy](PointGroup.html#destroy) to remove a point group from the
geometry.

Note

Group names cannot start with a digit and can only contain alphanumeric
characters or underscores.

Create a new point group in this geometry.

`findPrimGroup(name, scope=hou.groupScope.Public)` → [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.") or `None`

Return the primitive group with the given name, or `None` if no such group
exists.

name

The name of the primitive group.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the group is public or
private.

Return the primitive group with the given name, or None if no such group
exists.

`primGroups(scope=hou.groupScope.Public)` → `tuple` of [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.")

Return a tuple of all the primitive groups in the geometry.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the public or private
groups should be listed.

Return a tuple of all the primitive groups in the geometry.

`createPrimGroup(name, is_ordered=False, unique_name=False)` → [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.")

Create a new primitive group in this geometry.

`name`

The name of the new group. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a
group with this name already exists.

`is_ordered`

Whether or not the new group should be ordered. See
[hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.") for more information about ordered groups.

`unique_name`

By default, an exception is thrown if the given group already exists.
If ‹unique\_name› is set to True, then the name will instead be
modified to a non-existing name based on ‹name›.

Use [hou.PrimGroup.destroy](PrimGroup.html#destroy) to remove a primitive group from the
geometry.

Note

Group names cannot start with a digit and can only contain alphanumeric
characters or underscores.

Create a new primitive group in this geometry.

`findEdgeGroup(name, scope=hou.groupScope.Public)` → [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.") or `None`

name

The name of the edge group.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the group is public or
private.

Return the edge group with the given name, or `None` if no such group
exists.

`edgeGroups(scope=hou.groupScope.Public)` → `tuple` of [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.")

Return a tuple of all the edge groups in the geometry.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the public or private
groups should be listed.

Return a tuple of all the edge groups in the geometry.

`createEdgeGroup(name)` → [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.")

Create a new edge group in this geometry.

`name`

The name of the new group. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a
group with this name already exists.

Use [hou.EdgeGroup.destroy](EdgeGroup.html#destroy) to remove an edge group from the
geometry.

Create a new edge group in this geometry.

`findVertexGroup(name, scope=hou.groupScope.Public)` → [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object.") or `None`

Return the vertex group with the given name, or `None` if no such group
exists.

name

The name of the vertex group.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the group is public or
private.

Return the vertex group with the given name, or None if no such group
exists.

`vertexGroups(scope=hou.groupScope.Public)` → `tuple` of [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object.")

Return a tuple of all the vertex groups in the geometry.

scope

A [hou.groupScope](groupScope.html "Enumeration of geometry group scope.") value to specify whether the public or private
groups should be listed.

The following function returns the names of all the groups in the
geometry:

```
def vertexGroupNames(geometry):
    return [group.name() for group in geometry.vertexGroups()]
```

Return a tuple of all the vertex groups in the geometry.

`createVertexGroup(name, is_ordered=False)` → [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object.")

Create a new vertex group in this geometry.

`name`

The name of the new group. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a
group with this name already exists.

`is_ordered`

Whether or not the new group should be ordered. See
[hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object.") for more information about ordered groups.

Use [hou.VertexGroup.destroy](VertexGroup.html#destroy) to remove a vertex group from the
geometry.

Create a new vertex group in this geometry.

`generateGroupMenu(group_types=None, include_selection=True, include_name_attrib=True, case_sensitive=True, pattern="*", decode_tokens=False, parm=None)` → `tuple` of `str`

Generates the tokens and labels for a [parameter menu](../locations.html#parameter_menu_scripts) listing the geometry’s groups.

group\_types

A [hou.geometryType](geometryType.html "Enumeration of geometry component types.") value (or sequence of [hou.geometryType](geometryType.html "Enumeration of geometry component types.")) specifying the component types to list groups for.
The default value of `None` will list all point, primitive, and edge groups.

include\_selection

Includes the current component selection in the group menu, if this geometry is from a SOP.

include\_name\_attrib

If a primitive `name` attribute exists, includes the unique names in the menu (for example, `@name=piece2`).

case\_sensitive

Specifies whether the menu labels are produced in a case-sensitive order.
This also controls whether the `pattern` is treated as case-sensitive.

pattern

Specifies a pattern of group names that should be included.

decode\_tokens

If enabled, the menu tokens will contain the [decoded](text.html#decodeAttrib) group names rather than the actual group names.
This can be useful for parameters that support matching against decoded group names.

parm

Optionally specifies the [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") for which the menu is being generated.
The parameter’s current group string is used to indicate which groups have already been toggled on.

Generates the tokens and labels for a parameter menu listing the geometry’s groups.

## Freezing 

`freeze(read_only=False, clone_data_ids=False)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return another Geometry object that is not linked to a particular SOP.

Normally, when you call [hou.SopNode.geometry](SopNode.html#geometry), the resultant Geometry
object retains a reference to that SOP, and is said to be unfrozen. Each
time you access points, primitives, attributes, etc. in an unfrozen
Geometry object, Houdini uses the SOP’s latest cooked geometry. So, if you
change parameters or change the time for an animated SOP, the Geometry
object will update to the SOP’s new geometry.

Unless Python SOPs are involved, a frozen Geometry object does not have a
similar live association with a particular SOP. If you ask a SOP for its
geometry and then store a frozen copy of that geometry, when the SOP
recooks the frozen Geometry object will not update. Instead, the frozen
geometry saves its own copy of the point and primitive data, and is
unaffected by subsequent changes to the SOP. When a frozen Geometry object
is destroyed, any geometry copy it created is also destroyed.

Note that accessing a Geometry object’s points, primitives, attributes,
etc. may be faster when dealing with frozen objects. You may want to work
with frozen Geometry in speed-sensitive operations.

Calling this method on an unfrozen Geometry object returns a frozen
one. Calling it on a frozen object has no effect, and it returns
a frozen object.

When a Python-defined SOP cooks and runs Python code that asks for the
SOP’s geometry, the returned Geometry object is writable. Modifying this
Geometry object affects the output of this SOP. For efficiency, this
geometry object is already frozen, so calling freeze on it has no effect.

read\_only

If True, the resulting frozen geometry will be read-only. Use
read-only frozen geometry to share embedded geometry among multiple
packed primitives.

clone\_data\_ids

If the conditions of this method causes a copy of the geometry to be
made, then this specifies whether the new copy will have the same data
ids. This is useful to enable optimizations that cache data by only
looking at the attribute data id regardless of whether it is from the
same geometry object or not. Otherwise, the new copy will have data
ids that are unique.

Return another Geometry object that is not linked to a particular SOP.

`isReadOnly()` → `bool`

Return true if the geometry is read-only.

Return true if the geometry is read-only.

## Nodes 

`sopNode()` → [hou.SopNode](SopNode.html "Represents a surface node.")

If the Geometry is not frozen, return the [hou.SopNode](SopNode.html "Represents a surface node.") object
corresponding to this Geometry. Otherwise, return None.

See [hou.Geometry.freeze](Geometry.html#freeze) for more information on frozen geometry.

If the Geometry is not frozen, return the hou.SopNode object
corresponding to this Geometry.

`sopNodeOutputIndex()` → `int`

If the Geometry is not frozen, return the index of the SOP node output that
this geometry corresponds to. Otherwise, return -1.

For most cases this method will return 0 to indicate that the geometry
corresponds to the first output. This method will only return a value
other than 0 for SOP nodes that have multiple outputs.

See [hou.Geometry.freeze](Geometry.html#freeze) for more information on frozen geometry.

If the Geometry is not frozen, return the index of the SOP node output that
this geometry corresponds to.

## Points 

`points()` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return a tuple of all the points in the geometry.

See also the [hou.Geometry.iterPoints](Geometry.html#iterPoints) method.

Return a tuple of all the points in the geometry.

`iterPoints()` → generator of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return a generator that iterates through all the points in the geometry.

Whereas [hou.Geometry.points](Geometry.html#points) allocates and returns a tuple of all the
points in the geometry, this method returns a generator object that will
allocate [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects on demand. This object is very fast at
random access into the sequence.

If you're accessing a specific point by index and the geometry contains many
points, it is faster to use `iterPoints()` than `points()`. If, however, you
are iterating over all the points in the geometry, it is generally faster
to use `points()` than `iterPoints()`.

```
# This is preferred:
geo.iterPoints()[23]

# over this:
geo.points()[23]

# But this is preferred:
for point in geo.points():
    ...process point...

# over this:
for point in geo.iterPoints():
    ...process point...
```

Return a generator that iterates through all the points in the geometry.

`globPoints(pattern, ordered=False)` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return a tuple of points corresponding to a pattern of point numbers.

The pattern format is the same one used by the group fields on SOP
nodes that take point selections. Elements in the pattern are separated
by spaces, and elements can be point numbers, point number ranges,
or group names.

Optionally, the points can be returned in the order they were added to the group.

This method can be useful when writing a Python SOP that works on only
a selected set of points.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the pattern is not valid or if it
refers to a group that does not exist. Note that an empty pattern is
considered to be invalid. Numbers that do not refer to valid points are
not errors, and simply do not match points.

```
# Return a tuple containing points 5 and 7.
geo.globPoints("5 7")

# Return a tuple containing points 5 to 10.
geo.globPoints("5-10")

# Return a tuple containing all the points in the pointgroup called group1.
geo.globPoints("group1")

# Return all the points except those from 0 to 98.
geo.globPoints("!0-98")

# Return points 5, 10 to 20, and those in group1.
geo.globPoints("5 group1 10-20")
```

The following Python SOP example is behaves similarly to the
[Point sop](../../nodes/sop/point.html).

```
# This code will work from inside a Python SOP, but not from the Python
# shell.  It assumes the Python sop has the following parm tuples:
#     group: A string containing which points to affect
#     t:     A set of 3 floats that behaves like the point sop's position
#            parameter.  Set these parameters to the expressions ($TX, $TY, $TZ).
geo = hou.pwd().geometry()

# Use the group field to determine which points to affect.  If it's blank,
# operate on all points.
pattern = hou.ch("group")
if pattern == "":
    points = geo.points()
else:
    points = geo.globPoints(pattern)

# Loop through the points, setting the SOP's current point as we go.
# Then evaluate the t parm tuple, so it can use the current point (e.g.
# with hscript's $TX or Python's pwd().curPoint()).
for point in points:
    hou.pwd().setCurPoint(point)
    new_position = hou.pwd().evalParmTuple("t")
    point.setPosition(new_position)
```

Return a tuple of points corresponding to a pattern of point numbers.

`point(index)` → [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return the point at the specified index.

This is a convenience method for accessing a particular point without
the overhead of obtaining all points via [hou.Geometry.points](Geometry.html#points).

Return None if no such point at the specified index exists.

Return the point at the specified index.

`nearestPoint(position, ptgroup=None, max_radius=1E18)` → [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") or `None`

Given a sequence of three floats containing a query position, find the
closest point in the geometry to that position within `max_radius`.

If ptgroup is a string group pattern, then the search will be restricted to
the points specified.

Note that `None` is returned when there are no points in the geometry.

See also: [hou.nearestPoints](nearestPoints.html)

Given a sequence of three floats containing a query position, find the
closest point in the geometry to that position within max\_radius.

`nearestPoints(position, max_points, ptgroup=None, max_radius=1E18)` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Given a sequence of three floats containing a query position, find the
closest `max_points` in the geometry to that position within `max_radius`.

If ptgroup is a string group pattern, then the search will be restricted to
the points specified.

Note that `None` is returned when there are no points in the geometry.

See also: [hou.nearestPoint](nearestPoint.html)

Given a sequence of three floats containing a query position, find the
closest max\_points in the geometry to that position within max\_radius.

`pointFloatAttribValues(name)` → `tuple` of `float`

Return a tuple of floats containing one attribute’s values for all the
points.

This method only works on int or float attributes. If the attribute
contains more than one element, each point will correspond to multiple
values in the result. For example, if `Cd` is a float attribute of size 3
and there are 3 points with values (0.1, 0.2, 0.3), (0.5, 0.5, 0.5), and
(0.8, 0.7, 0.6) then the result will be (0.1, 0.2, 0.3, 0.5, 0.5, 0.5, 0.8,
0.7, 0.6).

Calling this method is faster than looping over all the points and calling
[hou.Point.attribValue](Point.html#attribValue).

If the attribute name is invalid or the attribute is not an int or float
(e.g. it’s a string attribute), this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of floats containing one attribute’s values for all the
points.

`pointFloatAttribValuesAsString(name, float_type=hou.numericData.Float32)` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the floats of
one attribute’s value for all the points. This method is faster than
[hou.Geometry.pointFloatAttribValues](Geometry.html#pointFloatAttribValues), and you can use the `array`
module to convert the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

float\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the float data type (either
Float16, Float32 or Float64).

This method provides a faster implementation of the following:

```
import array
def pointFloatAttribValuesAsString(self, name):
    return array.array("f", self.pointFloatAttribValues(name)).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def pointFloatAttribValuesAsArray(geometry, name):
    a = array.array("f")
    a.fromstring(geometry.pointFloatAttribValuesAsString(name))
    return a
```

See [hou.Geometry.pointFloatAttribValues](Geometry.html#pointFloatAttribValues) for more information.

Return a binary string representation of the floats of
one attribute’s value for all the points.

`setPointFloatAttribValues(name, values)`

For a particular attribute, set the attribute values for all points.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the point attribute.

values

A sequence of int or float values in the same format as that returned
by [hou.Geometry.pointFloatAttribValues](Geometry.html#pointFloatAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not an int or float (i.e. it’s a string), or the array of
values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.pointFloatAttribValues](Geometry.html#pointFloatAttribValues).

For a particular attribute, set the attribute values for all points.

`setPointFloatAttribValuesFromString(name, values, float_type=hou.numericData.Float32)`

For a particular attribute, set the attribute values for all points from
a string representation of a sequence of the specified float\_type values.
This method is faster than [hou.Geometry.setPointFloatAttribValues](Geometry.html#setPointFloatAttribValues).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

float\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the float data type (either
Float16, Float32 or Float64).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not
`len(self.iterPoints() * byte_size_of_float_type)`.

See [hou.Geometry.setPointFloatAttribValues](Geometry.html#setPointFloatAttribValues) and
[hou.Geometry.pointFloatAttribValuesAsString](Geometry.html#pointFloatAttribValuesAsString) for more information.

The following example function accepts an `array.array("f")` and sets
the attribute values to its contents:

```
def setPointFloatAttribValuesFromArray(geometry, arr):
    assert(arr.typecode == "f")
    geometry.setPointFloatAttribValuesFromString(arr))
```

For a particular attribute, set the attribute values for all points from
a string representation of a sequence of the specified float\_type values.

`pointIntAttribValues(name)` → `tuple` of `int`

Return a tuple of integers containing one attribute’s values for all the
points.

This method only works on int or float attributes. If the attribute
contains more than one element, each point will correspond to multiple
values in the result. For example, if “idmap” is an integer attribute of
size 2 and there are 3 points with values (1, 2), (2, 3), and (3, 4)
then the result will be (1, 2, 2, 3, 3, 4).

Calling this method is faster than looping over all the points and calling
[hou.Point.attribValue](Point.html#attribValue).

If the attribute name is invalid or the attribute is not an int or float
(e.g. it’s a string attribute), this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of integers containing one attribute’s values for all the
points.

`pointIntAttribValuesAsString(name, int_type=hou.numericData.Int32)` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the integers
of one attribute’s value for all the points. This method is faster than
[hou.Geometry.pointIntAttribValues](Geometry.html#pointIntAttribValues), and you can use the `array` module
to convert the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

int\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the integer data type (either
Int8, Int16, Int32 or Int64).

This method provides a faster implementation of the following:

```
import array
def pointIntAttribValuesAsString(self, name):
    return array.array("i", self.pointIntAttribValues(name)).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def pointIntAttribValuesAsArray(geometry, name):
    a = array.array("i")
    a.fromstring(geometry.pointIntAttribValuesAsString(name))
    return a
```

See [hou.Geometry.pointIntAttribValues](Geometry.html#pointIntAttribValues) for more information.

Return a binary string representation of the integers
of one attribute’s value for all the points.

`setPointIntAttribValues(name, values)`

For a particular attribute, set the attribute values for all points.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the point attribute.

values

A sequence of int or float values in the same format as that returned
by [hou.Geometry.pointIntAttribValues](Geometry.html#pointIntAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not an int or float (i.e. it’s a string), or the array of
values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.pointIntAttribValues](Geometry.html#pointIntAttribValues).

For a particular attribute, set the attribute values for all points.

`setPointIntAttribValuesFromString(name, values, int_type=hou.numericData.Int32)`

For a particular attribute, set the attribute values for all points from
a string representation of a sequence of the specified int\_type values.
This method is faster than [hou.Geometry.setPointIntAttribValues](Geometry.html#setPointIntAttribValues).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

int\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the integer data type (either
Int8, Int16, Int32 or Int64).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not
`len(self.iterPoints() * byte_size_of_int_type)`.

See [hou.Geometry.setPointIntAttribValues](Geometry.html#setPointIntAttribValues) and
[hou.Geometry.pointIntAttribValuesAsString](Geometry.html#pointIntAttribValuesAsString) for more information.

The following example function accepts an `array.array("i")` and sets
the attribute values to its contents, assuming sizeof(signed int) == 4:

```
def setPointIntAttribValuesFromArray(geometry, arr):
    assert(arr.typecode == "i")
    geometry.setPointIntAttribValuesFromString(arr))
```

For a particular attribute, set the attribute values for all points from
a string representation of a sequence of the specified int\_type values.

`pointStringAttribValues(name)` → `tuple` of `str`

Return a tuple of strings containing one attribute’s values for all the
points.

This method only works on string attributes. If the attribute
contains more than one element, each point will correspond to multiple
values in the result. For example, if “strmap” is a string attribute of
size 2 and there are 3 points with values (“apple”, “orange”),
(“red”, “blue”), and (“one”, “two”)
then the result will be (“apple”, “orange”, “red”, “blue”, “one”, “two”).

Calling this method is faster than looping over all the points and calling
[hou.Point.attribValue](Point.html#attribValue).

If the attribute name is invalid or the attribute is not a string attribute
then this method raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of strings containing one attribute’s values for all the
points.

`setPointStringAttribValues(name, values)`

For a particular attribute, set the attribute values for all points.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the point attribute.

values

A sequence of string values in the same format as that returned
by [hou.Geometry.pointStringAttribValues](Geometry.html#pointStringAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not a string, or the array of values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.pointStringAttribValues](Geometry.html#pointStringAttribValues).

For a particular attribute, set the attribute values for all points.

## Edges 

`findEdge(p0, p1)` → [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")

`p0`

The first point that makes up the edge. See [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") for more information.

`p1`

The second point that makes up the edge. See [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") for more information.

finds an edge given two points, or `None` if no such edge exists

`globEdges(pattern)` → `tuple` of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")

Return a tuple of edges corresponding to an edge pattern.

The pattern format is the same one used by the group fields on SOP nodes
that take edge selections. See [hou.Geometry.globPoints](Geometry.html#globPoints) for
more information.

Return a tuple of edges corresponding to an edge pattern.

## Primitives 

`nearestPrim(position)` → ([hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") or `None`, `float`, `float`, `float`)

Given a sequence of three floats containing a position, find the location
on the primitive closest to that position and return a tuple containing
that primitive, the u value on the primitive, the v value on the primitive,
and the distance to the primitive.

Note that the first value in the return tuple can be None if there are
no primitives in the geometry.

NOTE: The returned UVs are in real coordinates, use the
hou.Prim.primuvConvert to switch to unit coordinates to match VEX’s
xyzdist.

Given a sequence of three floats containing a position, find the location
on the primitive closest to that position and return a tuple containing
that primitive, the u value on the primitive, the v value on the primitive,
and the distance to the primitive.

`prims()` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a tuple of all the primitives in the geometry. The primitives
returned will be subclasses of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") (e.g.polygons, volumes,
etc.).

See also:

- [hou.Geometry.iterPrims](Geometry.html#iterPrims)
- [hou.Face](Face.html "A Face is a kind of geometry primitive (Prim object) that contains a
  sequence of vertices (Vertex objects).  How these vertices are used depends on
  the type of face; polygons, for example, use the vertices to define the
  edges of the polygon, while NURBS curves use them as control points.")
- [hou.Polygon](Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
  lines.")
- [hou.Surface](Surface.html "A Surface is a kind of geometry primitive (Prim object) that contains a
  two dimensional grid of vertices (Vertex objects).  How these vertices are
  used depends on the type of surface: meshes, for example, use the vertices to
  define a quadrilateral mesh, while NURBS surfaces use them as control
  points.")
- [hou.Volume](Volume.html "A Volume is a kind geometry primitive (Prim object) storing a three
  dimensional array of voxels.")

Return a tuple of all the primitives in the geometry.

`iterPrims()` → generator of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a generator that iterates through all the primitives in the
geometry.

Whereas [hou.Geometry.prims](Geometry.html#prims) allocates and returns a tuple of all the
primitives in the geometry, this method returns a generator object that
will yield [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects on demand. This object is very fast at
random access into the sequence.

If you're accessing a specific primitive by index and the geometry contains
many primitives, it is faster to use `iterPrims()` than `prims()`. If, however,
you are iterating over all the primitives in the geometry, it is generally
faster to use `prims()` than `iterPrims()`.

```
# This is preferred:
geo.iterPrims()[23]

# over this:
geo.prims()[23]

# But this is preferred:
for prim in geo.prims():
    ...process prim...

# over this:
for prim in geo.iterPrims():
    ...process prim...
```

See also the [hou.Geometry.prims](Geometry.html#prims) method.

Return a generator that iterates through all the primitives in the
geometry.

`primsOfType(primtype)` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a tuple of the primitives of the specified type in the geometry.
The primitives returned will be subclasses of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")
(e.g.polygons, volumes, etc.).

Return a tuple of the primitives of the specified type in the geometry.

`iterPrimsOfType(primtype)` → generator of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a generator that iterates through all the primitives of the
specified type in the geometry.

See also the [hou.Geometry.prims](Geometry.html#prims) and [hou.Geometry.iterPrims](Geometry.html#iterPrims) methods.

Return a generator that iterates through all the primitives of the
specified type in the geometry.

`globPrims(pattern)` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a tuple of primitives corresponding to a pattern of primitive
numbers.

The pattern format is the same one used by the group fields on SOP nodes
that take primitive selections. See [hou.Geometry.globPoints](Geometry.html#globPoints) for
more information.

Return a tuple of primitives corresponding to a pattern of primitive
numbers.

`prim(index)` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return the primitive at the specified index.

This is a convenience method for accessing a particular primitive without
the overhead of obtaining all primitives via [hou.Geometry.prims](Geometry.html#prims).

Return None if no such primitive at the specified index exists.

Return the primitive at the specified index.

`primTypeNames()` → `tuple` of `str`

Returns a list of all possible primitive type names. These are
the internal names, as used by `containsPrimType` and similar
functions. This includes HDK definied primitive types.

Note the order may vary depending on library orders, but will be
consistent with the other primType methods..

Returns a list of all possible primitive type names.

`primTypeLabels()` → `tuple` of `str`

Returns a list of all possible primitive type labels. These are
the external names meant to be more human readable. This includes
HDK definied primitive types.

Note the order may vary depending on library orders, but will be
consistent with the other primType methods..

Returns a list of all possible primitive type labels.

`primTypeIcons()` → `tuple` of `str`

Returns a list of all possible primitive type icons. These are
icon files that represent the primitive. Many are not defined.
This includes HDK definied primitive types.

Note the order may vary depending on library orders, but will be
consistent with the other primType methods..

Returns a list of all possible primitive type icons.

`containsPrimType(type_or_name)` → `bool`

Returns whether the geometry contains at least one primitive of the
specified type.

`type_or_name`

A [hou.primType](primType.html "Enumeration of primitive types."), or a string containing the name of a primitive
type.

Typical examples of string values are `"Poly"` (polygon) or
`"PackedAgent"` (agent packed primitive).
To see a complete list of possible `typename` values, run `ginfo -P` on
a Houdini tools command line.

Returns whether the geometry contains at least one primitive of the
specified type.

`countPrimType(type_or_name)` → `long`

Returns the number of primitives of the specified type in the geometry.

`type_or_name`

A [hou.primType](primType.html "Enumeration of primitive types."), or a string containing the name of a primitive
type.

Typical examples of string values are `"Poly"` (polygon) or
`"PackedAgent"` (agent packed primitive).
To see a complete list of possible `typename` values, run `ginfo -P` on
a Houdini tools command line.

Returns the number of primitives of the specified type in the geometry.

`countUnusedPoints()` → `long`

Returns the number of points in the geometry that are not part of
any primitive.

Returns the number of points in the geometry that are not part of
any primitive.

`primFloatAttribValues(name)` → `tuple` of `float`

Return a tuple of floats containing one attribute’s values for all the
primitives.

This method only works on int or float attributes. If the attribute
contains more than one element, each primitive will correspond to multiple
values in the result. For example, if `Cd` is a float attribute of size 3
and there are 3 primitives with values (0.1, 0.2, 0.3), (0.5, 0.5, 0.5), and
(0.8, 0.7, 0.6) then the result will be (0.1, 0.2, 0.3, 0.5, 0.5, 0.5, 0.8,
0.7, 0.6).

Calling this method is faster than looping over all the primitives and
calling [hou.Prim.attribValue](Prim.html#attribValue).

If the attribute name is invalid or the attribute is not an int or float
(e.g. it’s a string attribute), this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of floats containing one attribute’s values for all the
primitives.

`primFloatAttribValuesAsString(name)` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the floats of
one attribute’s value for all the primitives. This method is faster than
[hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues), and you can use the `array`
module to convert the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

This method provides a faster implementation of the following:

```
import array
def primFloatAttribValuesAsString(self, name):
    return array.array("f", self.primFloatAttribValues(name)).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def primFloatAttribValuesAsArray(geometry, name):
    a = array.array("f")
    a.fromstring(geometry.primFloatAttribValuesAsString(name))
    return a
```

See [hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues) for more information.

Return a binary string representation of the floats of
one attribute’s value for all the primitives.

`setPrimFloatAttribValues(name, values)`

For a particular attribute, set the attribute values for all primitives.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the primitive attribute.

values

A sequence of int or float values in the same format as that returned
by [hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not an int or float (i.e. it’s a string), or the array of
values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues).

For a particular attribute, set the attribute values for all primitives.

`setPrimFloatAttribValuesFromString(name, values, float_type=hou.numericData.Float32)`

For a particular attribute, set the attribute values for all primitives
from a string representation of a sequence of the specified float\_type
values.
This method is faster than [hou.Geometry.setPrimFloatAttribValues](Geometry.html#setPrimFloatAttribValues).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

float\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the float data type (either
Float16, Float32 or Float64).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not
`len(self.iterPrims() * byte_size_of_float_type)`.

See [hou.Geometry.setPrimFloatAttribValues](Geometry.html#setPrimFloatAttribValues) and
[hou.Geometry.primFloatAttribValuesAsString](Geometry.html#primFloatAttribValuesAsString) for more information.

The following example function accepts an `array.array("f")` and sets
the attribute values to its contents:

```
def setPrimFloatAttribValuesFromArray(geometry, arr):
    assert(arr.typecode == "f")
    geometry.setPrimFloatAttribValuesFromString(arr)
```

For a particular attribute, set the attribute values for all primitives
from a string representation of a sequence of the specified float\_type
values.

`primIntAttribValues(name)` → `tuple` of `int`

Return a tuple of integers containing one attribute’s values for all the
primitives.

This method only works on int or float attributes. If the attribute
contains more than one element, each primitive will correspond to multiple
values in the result. For example, if `idmap` is an integer attribute of
size 2 and there are 3 primitives with values (1, 2), (2, 3), and (3,4)
then the result will be (1, 2, 2, 3, 3, 4).

Calling this method is faster than looping over all the primitives and
calling [hou.Prim.attribValue](Prim.html#attribValue).

If the attribute name is invalid or the attribute is not an int or float
(e.g. it’s a string attribute), this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of integers containing one attribute’s values for all the
primitives.

`primIntAttribValuesAsString(name, int_type=hou.numericData.Int32)` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the integers
of one attribute’s value for all the primitives. This method is faster
than [hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues), and you can use the `array`
module to convert the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

int\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the integer data type (either
Int8, Int16, Int32 or Int64).

This method provides a faster implementation of the following:

```
import array
def primIntAttribValuesAsString(self, name):
    return array.array("i", self.primIntAttribValues(name)).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def primIntAttribValuesAsArray(geometry, name):
    a = array.array("i")
    a.fromstring(geometry.primIntAttribValuesAsString(name))
    return a
```

See [hou.Geometry.primIntAttribValues](Geometry.html#primIntAttribValues) for more information.

Return a binary string representation of the integers
of one attribute’s value for all the primitives.

`setPrimIntAttribValues(name, values)`

For a particular attribute, set the attribute values for all primitives.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the primitive attribute.

values

A sequence of int or float values in the same format as that returned
by [hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not an int or float (i.e. it’s a string), or the array of
values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.primIntAttribValues](Geometry.html#primIntAttribValues).

For a particular attribute, set the attribute values for all primitives.

`setPrimIntAttribValuesFromString(name, values, int_type=hou.numericData.Int32)`

For a particular attribute, set the attribute values for all primitives
from a string representation of a sequence of the specified int\_type
values.
This method is faster than [hou.Geometry.setPrimIntAttribValues](Geometry.html#setPrimIntAttribValues).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

int\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the integer data type (either
Int8, Int16, Int32 or Int64).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not
`len(self.iterPrims() * byte_size_of_int_type)`.

See [hou.Geometry.setPrimIntAttribValues](Geometry.html#setPrimIntAttribValues) and
[hou.Geometry.primIntAttribValuesAsString](Geometry.html#primIntAttribValuesAsString) for more information.

The following example function accepts an `array.array("i")` and sets
the attribute values to its contents, assuming sizeof(signed int) == 4:

```
def setPrimIntAttribValuesFromArray(geometry, arr):
    assert(arr.typecode == "i")
    geometry.setPrimIntAttribValuesFromString(arr)
```

For a particular attribute, set the attribute values for all primitives
from a string representation of a sequence of the specified int\_type
values.

`primStringAttribValues(name)` → `tuple` of `str`

Return a tuple of strings containing one attribute’s values for all the
primitives.

This method only works on string attributes. If the attribute
contains more than one element, each primitive will correspond to multiple
values in the result. For example, if “strmap” is a string attribute of
size 2 and there are 3 primitives with values (“apple”, “orange”),
(“red”, “blue”), and (“one”, “two”)
then the result will be (“apple”, “orange”, “red”, “blue”, “one”, “two”).

Calling this method is faster than looping over all the primitives and
calling [hou.Prim.attribValue](Prim.html#attribValue).

If the attribute name is invalid or the attribute is not a string
attribute) then this method raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of strings containing one attribute’s values for all the
primitives.

`setPrimStringAttribValues(name, values)`

For a particular attribute, set the attribute values for all primitives.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the primitive attribute.

values

A sequence of string values in the same format as that returned
by [hou.Geometry.primStringAttribValues](Geometry.html#primStringAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not a string, or the array of values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.primStringAttribValues](Geometry.html#primStringAttribValues).

For a particular attribute, set the attribute values for all primitives.

`intersect(ray_origin, ray_direction, position_out, normal_out, uvw_out, pattern=None, min_hit=0.01, max_hit=1E18, tolerance=0.01)` → `int`

Determines the intersection point of a ray with the geometry in this object.

Note

This method is unusual in that instead of returning multiple pieces of information about the intersection, it requires that you pass it objects which it modifies in-place with the information.

```
# Get some geometry from a SOP node
geometry = hou.node("/obj/geo1/sphere1").geometry()
# Shoot a ray from high up in the "sky" straight down at the origin
origin = hou.Vector3(0, 100, 0)
direction = hou.Vector3(0, -1, 0)
# Make objects for the intersect() method to modify
position = hou.Vector3()
normal = hou.Vector3()
uvw = hou.Vector3()
# Find the first intersection (if it exists)
did_intersect = geometry.intersect(origin, direction, position, normal, uvw)
```

Returns the ID number of the hit primitive if the ray intersected the geometry, or `-1` if the ray did not hit.

`ray_origin`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the starting point of the ray in world space.

`ray_direction`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the direction vector of the ray.

`position_out`

Pass a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to this argument. The method will change the object’s values to represent the intersection position in world space.

`normal_out`

Pass a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to this argument. The method will change the object’s values to represent the normal direction from the surface to the ray.

`uvw_out`

Pass a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to this argument. The method will change the object’s values to represent the UVW position within the intersecting primitive where the ray hit.

`pattern`

If you pass a string containing [primitive group syntax](../../model/groups.html#manual), the ray can only intersect primitives that match the pattern.

`min_hit`

Ignore intersections closer than this distance.
You can use the `min_hit` argument to iterate through all possible hits along the ray, by setting the `min_hit` a tiny bit farther than the previous hit.

```
hit_positions = []
prev_dist = 0.01
while geometry.intersect(origin, direction, position, normal, uvw,
                         min_hit=prev_dist):
    # Make sure to store a *copy* of the position, not the object
    # that is being modified in each iteration of the loop
    hit_positions.append(hou.Vector3(position))
    prev_dist = origin.distanceTo(position) + 0.01
```

`max_hit`

Ignore intersections farther than this distance.

`tolerance`

Use this parameter to adjust the accuracy of intersections. If the ray approaches the geometry within the tolerance value, an intersection hit is assumed. A 0.01 tolerance (default) gives strict intersections while larger values produces less accurate intersections.

Determines the intersection point of a ray with the geometry in this object.

## Vertices 

`globVertices(pattern)` → `tuple` of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Return a tuple of vertices corresponding to a pattern of vertex
numbers.

The pattern format is the same one used by the group fields on SOP nodes
that take vertex selections. See [hou.Geometry.globPoints](Geometry.html#globPoints) for
more information.

Return a tuple of vertices corresponding to a pattern of vertex
numbers.

`vertexFloatAttribValues(name)` → `tuple` of `float`

Return a tuple of floats containing one attribute’s values for all the
vertices.

This method only works on int or float attributes. If the attribute
contains more than one element, each vertex will correspond to multiple
values in the result. For example, if “attrib” is a float attribute of size 3
and there are 3 vertices with values (0.1, 0.2, 0.3), (0.5, 0.5, 0.5), and
(0.8, 0.7, 0.6) then the result will be (0.1, 0.2, 0.3, 0.5, 0.5, 0.5, 0.8,
0.7, 0.6).

Calling this method is faster than looping over all the vertices and calling
[hou.Vertex.attribValue](Vertex.html#attribValue).

If the attribute name is invalid or the attribute is not an int or float
(e.g. it’s a string attribute), this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of floats containing one attribute’s values for all the
vertices.

`vertexFloatAttribValuesAsString(name, float_type=hou.numericData.Float32)` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the floats of
one attribute’s value for all the vertices. This method is faster than
[hou.Geometry.vertexFloatAttribValues](Geometry.html#vertexFloatAttribValues), and you can use the `array`
module to convert the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

float\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the float data type (either
Float16, Float32 or Float64).

This method provides a faster implementation of the following:

```
import array
def vertexFloatAttribValuesAsString(self, name):
    return array.array("f", self.vertexFloatAttribValues(name)).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def vertexFloatAttribValuesAsArray(geometry, name):
    a = array.array("f")
    a.fromstring(geometry.vertexFloatAttribValuesAsString(name))
    return a
```

See [hou.Geometry.vertexFloatAttribValues](Geometry.html#vertexFloatAttribValues) for more information.

Return a binary string representation of the floats of
one attribute’s value for all the vertices.

`setVertexFloatAttribValues(name, values)`

For a particular attribute, set the attribute values for all vertices.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the vertex attribute.

values

A sequence of int or float values in the same format as that returned
by [hou.Geometry.vertexFloatAttribValues](Geometry.html#vertexFloatAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not an int or float (i.e. it’s a string), or the array of
values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.vertexFloatAttribValues](Geometry.html#vertexFloatAttribValues).

For a particular attribute, set the attribute values for all vertices.

`setVertexFloatAttribValuesFromString(name, values, float_type=hou.numericData.Float32)`

For a particular attribute, set the attribute values for all vertices from
a string representation of a sequence of the specified float\_type values.
This method is faster than [hou.Geometry.setVertexFloatAttribValues](Geometry.html#setVertexFloatAttribValues).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

float\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the float data type (either
Float16, Float32 or Float64).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not
`len(self.iterVertexs() * byte_size_of_float_type)`.

See [hou.Geometry.setVertexFloatAttribValues](Geometry.html#setVertexFloatAttribValues) and
[hou.Geometry.vertexFloatAttribValuesAsString](Geometry.html#vertexFloatAttribValuesAsString) for more information.

The following example function accepts an `array.array("f")` and sets
the attribute values to its contents:

```
def setVertexFloatAttribValuesFromArray(geometry, arr):
    assert(arr.typecode == "f")
    geometry.setVertexFloatAttribValuesFromString(arr))
```

For a particular attribute, set the attribute values for all vertices from
a string representation of a sequence of the specified float\_type values.

`vertexIntAttribValues(name)` → `tuple` of `int`

Return a tuple of integers containing one attribute’s values for all the
vertices.

This method only works on int or float attributes. If the attribute
contains more than one element, each vertex will correspond to multiple
values in the result. For example, if “idmap” is an integer attribute of
size 2 and there are 3 vertices with values (1, 2), (2, 3), and (3, 4)
then the result will be (1, 2, 2, 3, 3, 4).

Calling this method is faster than looping over all the vertices and calling
[hou.Vertex.attribValue](Vertex.html#attribValue).

If the attribute name is invalid or the attribute is not an int or float
(e.g. it’s a string attribute), this method raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of integers containing one attribute’s values for all the
vertices.

`vertexIntAttribValuesAsString(name, int_type=hou.numericData.Int32)` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the integers
of one attribute’s value for all the vertices. This method is faster than
[hou.Geometry.vertexIntAttribValues](Geometry.html#vertexIntAttribValues), and you can use the `array`
module to convert the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

int\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the integer data type (either
Int8, Int16, Int32 or Int64).

This method provides a faster implementation of the following:

```
import array
def vertexIntAttribValuesAsString(self, name):
    return array.array("i", self.vertexIntAttribValues(name)).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def vertexIntAttribValuesAsArray(geometry, name):
    a = array.array("i")
    a.fromstring(geometry.vertexIntAttribValuesAsString(name))
    return a
```

See [hou.Geometry.vertexIntAttribValues](Geometry.html#vertexIntAttribValues) for more information.

Return a binary string representation of the integers
of one attribute’s value for all the vertices.

`setVertexIntAttribValues(name, values)`

For a particular attribute, set the attribute values for all vertices.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the vertex attribute.

values

A sequence of int or float values in the same format as that returned
by [hou.Geometry.vertexIntAttribValues](Geometry.html#vertexIntAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not an int or float (i.e. it’s a string), or the array of
values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.vertexIntAttribValues](Geometry.html#vertexIntAttribValues).

For a particular attribute, set the attribute values for all vertices.

`setVertexIntAttribValuesFromString(name, values, int_type=hou.numericData.Int32)`

For a particular attribute, set the attribute values for all vertices from
a string representation of a sequence of the specified int\_type values.
This method is faster than [hou.Geometry.setVertexIntAttribValues](Geometry.html#setVertexIntAttribValues).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

int\_type

A [hou.numericData](numericData.html "Enumeration of numeric value types.") value to specify the integer data type (either
Int8, Int16, Int32 or Int64).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not
`len(self.iterVertexs() * byte_size_of_int_type)`.

See [hou.Geometry.setVertexIntAttribValues](Geometry.html#setVertexIntAttribValues) and
[hou.Geometry.vertexIntAttribValuesAsString](Geometry.html#vertexIntAttribValuesAsString) for more information.

The following example function accepts an `array.array("i")` and sets
the attribute values to its contents, assuming sizeof(signed int) == 4:

```
def setVertexIntAttribValuesFromArray(geometry, arr):
    assert(arr.typecode == "i")
    geometry.setVertexIntAttribValuesFromString(arr))
```

For a particular attribute, set the attribute values for all vertices from
a string representation of a sequence of the specified int\_type values.

`vertexStringAttribValues(name)` → `tuple` of `str`

Return a tuple of strings containing one attribute’s values for all the
vertices.

This method only works on string attributes. If the attribute
contains more than one element, each vertex will correspond to multiple
values in the result. For example, if “strmap” is a string attribute of
size 2 and there are 3 vertices with values (“apple”, “orange”),
(“red”, “blue”), and (“one”, “two”)
then the result will be (“apple”, “orange”, “red”, “blue”, “one”, “two”).

Calling this method is faster than looping over all the vertices and calling
[hou.Vertex.attribValue](Vertex.html#attribValue).

If the attribute name is invalid or the attribute is not a string attribute
then this method raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that you cannot pass a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object to this method like
you can with many methods dealing with attributes. However, you can use
[hou.Attrib.name](Attrib.html#name) to easily get the name from an Attrib object.

Return a tuple of strings containing one attribute’s values for all the
vertices.

`setVertexStringAttribValues(name, values)`

For a particular attribute, set the attribute values for all vertices.
You would typically call this method from the code of a Python-defined
SOP.

name

The name of the vertex attribute.

values

A sequence of string values in the same format as that returned
by [hou.Geometry.vertexStringAttribValues](Geometry.html#vertexStringAttribValues). See that method for
more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute name is not valid, the
attribute is not a string, or the array of values is not the correct size.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Also see [hou.Geometry.vertexStringAttribValues](Geometry.html#vertexStringAttribValues).

For a particular attribute, set the attribute values for all vertices.

## Data 

`data()` → `bytes`

Return the geometry data in bgeo format.

For example:

```
geometry = hou.node("/obj/geo1/torus1").geometry()
bgeo_data = geometry.data()
open("/tmp/torus.bgeo", "wb").write(bgeo_data)
```

Return the geometry data in bgeo format.

`load(data)`

Loads a bgeo bytes into this object.

For example:

```
torus = hou.node("/obj/geo1/torus1").geometry()
bgeo_data = torus.data()

geometry = hou.Geometry()
geometry.load(bgeo_data)
```

Loads a bgeo bytes into this object.

`saveToFile(file_name)`

Save the contents of the geometry object to a file. The file extension
determines what file format to use.

All file formats supported by Houdini (e.g. geo, bgeo, obj, etc.),
including extensions listed in `GEOio`, are supported. If the file
extension is not recognized, the bgeo format is used.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the path to the file is invalid or
there were permission or other I/O errors.

Save the contents of the geometry object to a file.

`loadFromFile(file_name)`

Replace the contents of this geometry object with the data stored in a
file. You would typically call this method from the code of a
Python-defined SOP.

You may specify any type of file supported by Houdini’s File SOP. See
[hou.Geometry.saveToFile](Geometry.html#saveToFile) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or otherwise
cannot be loaded.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.merge](Geometry.html#merge).

Replace the contents of this geometry object with the data stored in a
file.

`clear()`

Remove everything from this geometry object. The geometry will have no
points or primitives after calling this method.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Remove everything from this geometry object.

`merge(geometry, clone_data_ids=False, prims=None)`

Merge the points and primitives from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into
this one. The new points and primitives are appended to this geometry’s
points and primitives. You would typically call this method from the code
of a Python-defined SOP.

When merging into an empty `Geometry` object, `clone_data_ids` specifies
whether the resulting attributes will have the same data ids. This is
useful to enable optimizations that cache data by only looking at the
attribute data id regardless of whether it is from the same geometry object
or not. Otherwise, the copied attributes will have data ids that are unique.

The optional ‹prims› parameter is `hou.Selection` that gives a more
precise subset of primitives to merge from.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.loadFromFile](Geometry.html#loadFromFile).

Merge the points and primitives from another hou.Geometry object into
this one.

`mergePoints(geometry, points=None)`

Merge a group of points from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into this
one. The new points are appended to this geometry’s points.

geometry

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to merge.

points

The [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.") to merge. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if
`geometry` does not contain the `points` group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.merge](Geometry.html#merge).

Merge a group of points from another hou.Geometry object into this
one.

`mergePrims(geometry, prims=None)`

Merge a group of primitives from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into
this one. The new points and primitives are appended to this geometry’s
points and primitives.

geometry

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to merge.

prims

The [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.") to merge. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if
`geometry` does not contain the `prims` group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.merge](Geometry.html#merge).

Merge a group of primitives from another hou.Geometry object into
this one.

`mergeEdges(geometry, edges=None)`

Merge a group of edges from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into this
one. The new points are appended to this geometry’s points. Each edge
merged as a separate two-point line segment.

geometry

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to merge.

edges

The [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.") to merge. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if
`geometry` does not contain the `edges` group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.merge](Geometry.html#merge).

Merge a group of edges from another hou.Geometry object into this
one.

`copy(geometry, clone_data_ids=False, prims=None)`

Copy the points and primitives from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into
this one. This is faster than doing a clear() and a merge() as it avoid
reallocating attributes and primitives. You would typically call this
method from the code of a Python-defined SOP.

When merging into an empty `Geometry` object, `clone_data_ids` specifies
whether the resulting attributes will have the same data ids. This is
useful to enable optimizations that cache data by only looking at the
attribute data id regardless of whether it is from the same geometry object
or not. Otherwise, the copied attributes will have data ids that are unique.

The optional ‹prims› parameter is `hou.Selection` that gives a more
precise subset of primitives to copy from.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.loadFromFile](Geometry.html#loadFromFile).

Copy the points and primitives from another hou.Geometry object into
this one.

`copyPoints(geometry, points=None)`

Copy a group of points from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into this
one.

geometry

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to copy.

points

The [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.") to copy. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if
`geometry` does not contain the `points` group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.copy](Geometry.html#copy).

Copy a group of points from another hou.Geometry object into this
one.

`copyPrims(geometry, prims=None)`

Copy a group of primitives from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into
this one.

geometry

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to copy.

prims

The [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.") to copy. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if
`geometry` does not contain the `prims` group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.copy](Geometry.html#copy).

Copy a group of primitives from another hou.Geometry object into
this one.

`copyEdges(geometry, edges=None)`

Copy a group of edges from another [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object into this
one. Each edge copied as a separate two-point line segment.

geometry

The [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") to copy.

edges

The [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.") to copy. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if
`geometry` does not contain the `edges` group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

See also [hou.Geometry.copy](Geometry.html#copy).

Copy a group of edges from another hou.Geometry object into this
one.

`execute(verb, inputs=[])` → `HOM_Geometry`

Invokes verb.execute() with myself as the first input, and returns
the resulting geometry. This allows one to chain a series of
verbs invocations: geo.execute(subdivide).execute(subdivide).

The optional inputs will have the geometry itself prepended.

Invokes verb.execute() with myself as the first input, and returns
the resulting geometry.

`importLop(lopnode, selectionrule, purpose=None, traversal=None, path_attrib_name=None, name_attrib_name=None, strip_layers=False, frame=None)` → [hou.LopLockedStage](LopLockedStage.html "Guarantees the lifetime of a USD stage created by a LOP node.")

Imports primitives from the stage of the specified LOP as packed
primitives.

Returns a [hou.LopLockedStage](LopLockedStage.html "Guarantees the lifetime of a USD stage created by a LOP node.") object which should be kept in scope
for as long as this geometry object contains packed primitives created
by this method. Allowing this [hou.LopLockedStage](LopLockedStage.html "Guarantees the lifetime of a USD stage created by a LOP node.") object to be
destroyed will prevent the USD packed primitives from being displayed
or unpacked.

Primitives are selected according to the [hou.LopSelectionRule](LopSelectionRule.html "Stores a set of rules that define how to make a selection of scene graph
primitives.").

When a purpose is specified, only primitives with that purpose are imported.

When a traversal method is specified, the children of primitives specified
by the [hou.LopSelectionRule](LopSelectionRule.html "Stores a set of rules that define how to make a selection of scene graph
primitives.") will be traversed using the specified
traversal. Possible values are, for example `std:component`,
`std:boundables`, `std:groups`.

When a path\_attrib\_name is given, the path of each LOP primitive is stored
in an attribute of that name.

When a name\_attrib\_name is given, the name of each LOP primitive is stored
in an attribute of that name.

If strip\_layers is `True`, any layers preceding a Layer Break node
connected directly or indirectly to the requested LOP node will be
stripped from the USD stage before importing the stage. This can be
useful if a Layer Break is being used to keep data that may be modified
(added after the Layer Break node) separate from primitives that should
not be modified (added to the stage before the Layer Break node).

If frame is given, the LOP will be evaluated at that specific sample. If
left at `None`, the current evaluation time sample will be used instead.

Imports primitives from the stage of the specified LOP as packed
primitives.

`importUsdStage(stage, selectionrule, purpose=None, traversal=None, path_attrib_name=None, name_attrib_name=None, frame=None)`

Imports primitives from a USD Stage as packed primitives.

The USD Stage should be kept in scope for as long as this geometry object
contains packed primitives created by this method. Allowing the Stage
object to be destroyed may prevent the USD packed primitives from being
displayed or unpacked.

Primitives are selected according to the [hou.LopSelectionRule](LopSelectionRule.html "Stores a set of rules that define how to make a selection of scene graph
primitives.").

When a purpose is specified, only primitives with that purpose are imported.

When a traversal method is specified, the children of primitives specified
by the [hou.LopSelectionRule](LopSelectionRule.html "Stores a set of rules that define how to make a selection of scene graph
primitives.") will be traversed using the specified
traversal. Possible values are, for example `std:component`,
`std:boundables`, `std:groups`.

When a path\_attrib\_name is given, the path of each LOP primitive is stored
in an attribute of that name.

When a name\_attrib\_name is given, the name of each LOP primitive is stored
in an attribute of that name.

If frame is given, time samples from the stage will be extracted for the
requested sample. If left at `None`, Houdini’s current evaluation time
sample will be used instead.

Imports primitives from a USD Stage as packed primitives.

## Transformation 

`transform(matrix)`

Transforms (e.g. rotates, scales, translates, etc.) the geometry by a
transformation matrix. You would typically call this method from the code
of a Python-defined SOP.

See [hou.hmath](hmath.html "Houdini and 3D related math functions.") for functions that build transformation matrices.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

Transforms (e.g.

`transformPrims(prims, matrix)`

Transforms a set of primitives (e.g. rotates, scales, translates, etc.) by
a transformation matrix. You would typically call this method from the
code of a Python-defined SOP.

prims

A list of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects or [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object.") to transform.

matrix

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") to transform with. See [hou.hmath](hmath.html "Houdini and 3D related math functions.") functions
that build transformation matrices.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not
modifiable.

```
import math

# This code will work from inside a Python SOP, but not from the Python
# shell.

def createCircle(geo, num_vertices=10):
    # Create a closed curve with the specified number of vertices.
    curve = geo.createNURBSCurve(num_vertices)
    curve.setIsClosed(True)

    # Arrange the points into a unit circle on the XZ plane,
    # centered about the origin.
    for i, vertex in enumerate(curve.vertices()):
        angle = i * (2.0 * math.pi) / num_vertices
        position = (math.cos(angle), 0, math.sin(angle))
        vertex.point().setPosition(position)
    return curve

# Create a bunch of circles on the XZ plane, tilt them slightly
# about X, translate them away from the origin, and rotate each
# one about the y axis by a different amount.
geo = hou.pwd().geometry()
num_copies = 20
for i in range(num_copies):
    curve = createCircle(geo)
    geo.transformPrims([curve],
        hou.hmath.buildRotateAboutAxis((1, 0, 0), 30) *
        hou.hmath.buildTranslate((2, 0, 0)) *
        hou.hmath.buildRotateAboutAxis((0, 1, 0), i * 360.0 / num_copies))
```

Transforms a set of primitives (e.g.

## Loops 

`primLoop(prims, loop_type)` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Returns a tuple of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects that make a path connecting the
primitives provided in the prims parameter. If multiple paths are being
returned, they will be separated in the single returned tuple by a value
of None. The paths are generated using the same algorithm used when
performing loop selections in the viewport.

prims:
A list of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects that define the path or paths of
connected primitives this function should return. Must contain at least
two primitives.

loop\_type:
Controls the type of path returned. Can be any of the
[hou.componentLoopType](componentLoopType.html "Enumeration of component loop types.") values. If using either the
[hou.componentLoopType.Extended](componentLoopType/Extended.html) or
[hou.componentLoopType.Closed](componentLoopType/Closed.html) loop types, the inputs prims
cannot contain any None entries. Furthermore, each pair of primitives
is used to define a separate full loop, so the number of primitives
must be even. If these conditions are not met, a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception will be thrown.

Raises a [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if it was unable to construct a loop
from the desired components.

Returns a tuple of hou.Prim objects that make a path connecting the
primitives provided in the prims parameter.

`pointLoop(points, full_loop)` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Returns a tuple of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects that make a path connecting the
points provided in the points parameter. If multiple paths are being
returned, they will be separated in the single returned tuple by a value
of None. The paths are generated using the same algorithm used when
performing loop selections in the viewport.

points:
A list of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects that define the path or paths of
connected points this function should return. Must contain at least
two points.

loop\_type:
Controls the type of path returned. Can be any of the
[hou.componentLoopType](componentLoopType.html "Enumeration of component loop types.") values. If using either the
[hou.componentLoopType.Extended](componentLoopType/Extended.html) or
[hou.componentLoopType.Closed](componentLoopType/Closed.html) loop types, the inputs points
cannot contain any None entries. Furthermore, each pair of points
is used to define a separate full loop, so the number of points
must be even. If these conditions are not met, a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception will be thrown.

Raises a [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if it was unable to construct a loop
from the desired components.

Returns a tuple of hou.Point objects that make a path connecting the
points provided in the points parameter.

`edgeLoop(edges, loop_type, full_loop_per_edge, force_ring, allow_ring)` → `tuple` of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")

Returns a tuple of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") objects that make a path connecting the
edges provided in the edges parameter. If multiple paths are being
returned, they will be separated in the single returned tuple by a value
of None. The paths are generated using the same algorithm used when
performing loop selections in the viewport.

edges:
A list of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") objects that define the path or paths of
connected edges this function should return. Must contain at least
one or two edges depending on the loop options.

loop\_type:
Controls the type of path returned. Can be any of the
[hou.componentLoopType](componentLoopType.html "Enumeration of component loop types.") values. If using either the
[hou.componentLoopType.Extended](componentLoopType/Extended.html) or
[hou.componentLoopType.Closed](componentLoopType/Closed.html) loop types, the inputs edges
cannot contain any None entries. If these conditions are not met, a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception will be thrown.

full\_loop\_per\_edge:
If set to True, with the loop\_type set to
[hou.componentLoopType.Extended](componentLoopType/Extended.html) or
[hou.componentLoopType.Closed](componentLoopType/Closed.html) loop types, each inputs edge
is used to create its own full loop or ring. If False, the edges
are taken in pairs, and so the number of edges must be even.

force\_ring:
If set to True, this function will return edge rings instead of edge
loops.

allow\_ring:
If set to True, this function may return an edge ring if the
edges provided produce a ring more naturally than they produce a
loop (for example if two perpendicular edges are provided from the
same row on a polygonal grid). If set to False, only edge loops will
be returned.

Raises a [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if it was unable to construct a loop
from the desired components.

Returns a tuple of hou.Edge objects that make a path connecting the
edges provided in the edges parameter.

`pointNormals(points)` → `tuple` of [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns a tuple of [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") objects representing the point normals
for the supplied points.

points

A list of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects or [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object.") for which to
compute point normals.

Returns a tuple of hou.Vector3 objects representing the point normals
for the supplied points.

## Selection 

`selection()` → [hou.Selection](Selection.html "A class that represents a geometry component selection.")

Returns the current cook component selection associated with this geometry.
This is the default selection set by the SOP that created the geometry.

Returns the current cook component selection associated with this geometry.

## Packed Folders 

`extractPackedPaths(pattern)` → `tuple` of `str`

Returns paths of any packed prim files that match the given pattern.
See also [hou.Geometry.unpackFromFolder](Geometry.html#unpackFromFolder) and [hou.Geometry.packToFolder](Geometry.html#packToFolder).

Returns paths of any packed prim files that match the given pattern.

`unpackFromFolder(path)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the unpacked geometry of the file at the given path.
See also [hou.Geometry.packToFolder](Geometry.html#packToFolder) and [hou.Geometry.extractPackedPaths](Geometry.html#extractPackedPaths).

Returns the unpacked geometry of the file at the given path.

`packToFolder(path, geometry, is_folder=False)` → bool

Packs and inserts `geometry` into the folder at the given `path`.
If `is_folder` is True, treat the inserted geometry as a folder with packed
contents. Returns True on success. Fails if the given path cannot be
created.
See also [hou.Geometry.unpackFromFolder](Geometry.html#unpackFromFolder) and [hou.Geometry.extractPackedPaths](Geometry.html#extractPackedPaths).

Packs and inserts geometry into the folder at the given path.

`packedFolderProperties(path)` → `dict`

Returns a dict containing the folder properties for the given `path`.
The dict contains two entries: the entry under the “visible” key specifies whether the packed primitive is in the `_3d_hidden_primitives` group, and the entry under the “treat\_as\_folder” key specifies whether the primitive is treated as a folder with packed contents.

Returns a dict containing the folder properties for the given path.

|  |  |
| --- | --- |
| See also | - [hou.AttribDataId](AttribDataId.html) |

---

# hou.GeometryDelta

_Kind: unknown_



[hou](index.html)

# hou.GeometryDelta class

Geometry delta provides access to the geometry differences (deltas) stored by some Geometry nodes such as the edit SOP.

If you ask a SOP for its geometry delta via [hou.SopNode.geometryDelta](SopNode.html#geometryDelta), you’ll get a reference to it. If the SOP recooks, the corresponding geometry delta objects will update to the SOP’s new geometry delta object. If the SOP is deleted, accessing the geometry delta object will raise a [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.") exception.

## Methods 

`setPointPositionsFromString(positions)`

Stores the differences between the provided positions and this SOP node’s input geometry into this node’s geometry delta object. This can be used, for example, to preload an edit SOP’s delta so its output geometry matches a desired shape without changing the input geometry.

The positions parameter should be a binary representation of the positions. For example, the result of calling [hou.Geometry.pointFloatAttribValuesAsString](Geometry.html#pointFloatAttribValuesAsString).

Stores the differences between the provided positions and this SOP node’s input geometry into this node’s geometry delta object.

---

# hou.GeometryRayCache

_Kind: unknown_



[hou](index.html)

# hou.GeometryRayCache class

Geometry Ray Cache allows caching of ray-intersection structures.

When you use hou.Geometry.intersect(), the hou.Geometry will store
an acceleration structure. This is reset if the geometry changes at all,
however. A ray cache allows you to maintain an acceleration structure
and re-use it if only the point positions change.

## Methods 

`__init__()`

Return a new `GeometryRayCache`. The same ray cache can be used
across multiple geometries and, where possible, it will cache the
acceleration structures for faster ray intersection.

Return a new GeometryRayCache.

`intersect(ray_origin, ray_direction, position_out, normal_out, uvw_out, min_hit=0.01, max_hit=1E18, tolerance=0.01)` → `int`

Determines the intersection point of a ray with the geometry in this object.

Note

This method is unusual in that instead of returning multiple pieces of information about the intersection, it requires that you pass it objects which it modifies in-place with the information.

Returns the ID number of the hit primitive if the ray intersected the geometry, or `-1` if the ray did not hit.

`ray_origin`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the starting point of the ray in world space.

`ray_direction`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the direction vector of the ray.

`position_out`

Pass a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to this argument. The method will change the object’s values to represent the intersection position in world space.

`normal_out`

Pass a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to this argument. The method will change the object’s values to represent the normal direction from the surface to the ray.

`uvw_out`

Pass a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to this argument. The method will change the object’s values to represent the UVW position within the intersecting primitive where the ray hit.

`min_hit`

Ignore intersections closer than this distance.
You can use the `min_hit` argument to iterate through all possible hits along the ray, by setting the `min_hit` a tiny bit farther than the previous hit.

```
hit_positions = []
prev_dist = 0.01
while geometry.intersect(origin, direction, position, normal, uvw,
                         min_hit=prev_dist):
    # Make sure to store a *copy* of the position, not the object
    # that is being modified in each iteration of the loop
    hit_positions.append(hou.Vector3(position))
    prev_dist = origin.distanceTo(position) + 0.01
```

`max_hit`

Ignore intersections farther than this distance.

`tolerance`

Use this parameter to adjust the accuracy of intersections. If the ray approaches the geometry within the tolerance value, an intersection hit is assumed. A 0.01 tolerance (default) gives strict intersections while larger values produces less accurate intersections.

Determines the intersection point of a ray with the geometry in this object.

`findAllInTube(line_origin, line_direction, radius, min_hit=0, max_hit=1E18, tolerance=5E-3)` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return a tuple of all the points in the geometry inside the tube given by the line and radius.

`ray_origin`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the starting point of the line in world space.

`ray_direction`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the direction vector of the line.

`radius`

Find points within this distance of the line.

`min_hit`

Ignore intersections closer than this distance.
You can use the `min_hit` argument to iterate through all possible hits along the ray, by setting the `min_hit` a tiny bit farther than the previous hit.

`max_hit`

Ignore intersections farther than this distance.

`tolerance`

Use this parameter to adjust the accuracy of intersections. A 5E-3 tolerance (default) gives strict intersections while larger values produces less accurate intersections.

Return a tuple of all the points in the geometry inside the tube given by the line and radius.

---

# hou.IndexPairPropertyTable

_Kind: unknown_



[hou](index.html)

# hou.IndexPairPropertyTable class

Describes properties of an index pair attribute.

## Methods 

`attrib()` → [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")

Return the parent index pair attribute.

Return the parent index pair attribute.

`numIndices()` → `int`

Return the number of indices in the property table.

Return the number of indices in the property table.

`propertyNames()` → `tuple` of `string`

Return a list of all property names.

Return a list of all property names.

`propertyDataType(property_name)` → [hou.attribData](attribData.html "Enumeration of attribute data types.") enum value

Return the property’s data type (int, float or string).

Return the property’s data type (int, float or string).

`propertySize(property_name)` → `int`

Return the number of data components in the property value.

Return the number of data components in the property value.

`floatPropertyValueAtIndex(property_name, row)` → `float`

Return the property value for a particular floating point property.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no property exists with this name
or the property is not float of size 1.

Return the property value for a particular floating point property.

`floatListPropertyValueAtIndex(property_name, row)` → `tuple` of `float`

Return a list of property values for a particular floating point property.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no property exists with this name.

Return a list of property values for a particular floating point property.

`intPropertyValueAtIndex(property_name, row)` → `int`

Return the property value for a particular integer property.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no property exists with this name
or the property is not integer of size 1.

Return the property value for a particular integer property.

`intListPropertyValueAtIndex(property_name, row)` → `tuple` of `int`

Return a list of property values for a particular integer property.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no property exists with this name.

Return a list of property values for a particular integer property.

`stringPropertyValueAtIndex(property_name, row)` → `string`

Return the property value for a particular string property.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no property exists with this name
or the property is not string of size 1.

Return the property value for a particular string property.

`stringListPropertyValueAtIndex(property_name, row)` → `tuple` of `string`

Return a list of property values for a particular string property.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no property exists with this name.

Return a list of property values for a particular string property.

---

# hou.PackedFragment

_Kind: unknown_



[hou](index.html)

# hou.PackedFragment class

A packed fragment primitive.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - [hou.PackedPrim](PackedPrim.html)  - **hou.PackedFragment** |

See [packed primitives](../../model/packed.html) for more information.

## Methods 

`setEmbeddedGeometry(geo, attrib, name)`

Embeds into this primitive all primitives from `geo` with the value `name`
for the primitive attribute `attrib`. Use read-only frozen geometry to
share geometry between multiple packed fragment primitives. See
[hou.Geometry.freeze](Geometry.html#freeze) for more information.

Embeds into this primitive all primitives from geo with the value name
for the primitive attribute attrib.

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

# hou.PackedGeometry

_Kind: unknown_



[hou](index.html)

# hou.PackedGeometry class

A packed geometry primitive.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - [hou.PackedPrim](PackedPrim.html)  - **hou.PackedGeometry** |

See [packed primitives](../../model/packed.html) for more information.

## Methods 

`getEmbeddedGeometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the geometry of this primitive.

Returns the geometry of this primitive.

`setEmbeddedGeometry(geo)`

Embeds the provided geometry into this primitive. Use read-only frozen
geometry to share geometry between multiple packed geometry primitives.
See [hou.Geometry.freeze](Geometry.html#freeze) for more information.

Embeds the provided geometry into this primitive.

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

# hou.PackedPrim

_Kind: unknown_



[hou](index.html)

# hou.PackedPrim class

A packed primitive.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.PackedPrim**   - [hou.Agent](Agent.html)   - [hou.PackedFragment](PackedFragment.html)   - [hou.PackedGeometry](PackedGeometry.html) |

See [packed primitives](../../model/packed.html) for more information.

To set contents of the packed primitive, use the
[hou.Prim.setIntrinsicValue](Prim.html#setIntrinsicValue) method:

```
prim = myGeometry.createPacked("PackedDisk")
prim.setIntrinsicValue("unexpandedfilename", "defgeo.bgeo")
```

To get the list of available “intrinsic attributes” you can set:

- View a packed primitive of the type you want in the [geometry spreadsheet](../../ref/panes/geosheet.html) and turn on display of intrinsic attributes.

  *or*
- In a Houdini tools command line, type `ginfo -IP` to see a list of all intrinsic attributes on all packed primitive types.

## Methods 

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

---

# hou.Point

_Kind: unknown_



[hou](index.html)

# hou.Point class

Represents a point on a geometry primitive, such as a polygon or NURBS surface.

Each Point object resides inside a Geometry object and stores a
3D position. Points may be shared between primitives (such as polygons), and
the set of points and primitives describes a 3D shape.

Each point can store arbitrary values in named attributes.

## Methods 

## Point data 

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing this point.

Returns the hou.Geometry object containing this point.

`number()` → `int`

Returns the point number of this point. Points are numbered sequentially across the entire Geometry
starting from 0, and the points returned by [hou.Geometry.points](Geometry.html#points)
are in point number order.

Returns the point number of this point.

`prims()` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Returns a tuple of the primitives that reference this point.

Returns a tuple of the primitives that reference this point.

`vertices()` → `tuple` of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Returns a tuple of the vertices that reference this point.

This requires a search through a primitive’s vertices, so the cost grows with
the total number of vertices across this point’s primitives.

Returns a tuple of the vertices that reference this point.

`position()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the position of this point as a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") containing the (X, Y, Z) values.

You can transform the `Vector3` using a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."):

```
xform = hou.node("/obj/geo1").worldTransform()  # Matrix4
new_pos = point.position() * xform
```

This method is a shortcut for accessing the `P` attribute of the point. However, it is not equivalent, because `point.attribValue("P")` returns a 3-tuple of floats, not a `Vector3` object:

```
point.position()
# is equivalent to
hou.Vector3(point.attribValue("P"))
```

Return the position of this point as a hou.Vector3 containing the (X, Y, Z) values.

`setPosition(position)`

Changes the point’s location. You would typically call this method from
the code of a Python-defined SOP.

`position` is any sequence of floats, such has a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") or a tuple or list of
floats, of length 3 or 4. The fourth coordinate corresponds to
the weight, and is usually 1. The weight is typically used by NURBS
curves and sequences. If the sequence is of size 3, the weight will be
unchanged.

This method is a shortcut for calling [hou.Point.setAttribValue](Point.html#setAttribValue) on
the `P` attribute.

```
point.setPosition((x, y, z))
# is the same as
point.setAttribValue("P", (x, y, z))
```

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if the geometry is not modifiable.
Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if the length of `position` is not 3 or 4.

Changes the point’s location.

`weight()` → `float`

Return the weight of this point. Point weights are displayed in Houdini’s
geometry spreadsheet as the fourth component of the position. Point weights
are used by NURBS.

Usually, the weight is 1.0.

This method is an alternative for accessing the `Pw` attribute of the point
that will still work even when the `Pw` attribute does not exist.

```
point.weight()
# is equivalent to
point.attribValue("Pw")
# if the "Pw" attribute exists, and otherwise returns 1.0
```

You can build a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") containing both the position and weight:

```
hou.Vector4(tuple(point.position()) + (point.weight(),))
```

See also [hou.Point.position](Point.html#position).

Return the weight of this point.

`setWeight(weight)`

Change the point’s weight. You would typically call this method from
the code of a Python-defined SOP.

This method is an alternative for calling [hou.Point.setAttribValue](Point.html#setAttribValue) on
the `Pw` attribute that will create the attribute if necessary.

See [hou.Point.weight](Point.html#weight) for more information about a point’s weight.
See also [hou.Point.setPosition](Point.html#setPosition).

Change the point’s weight.

## Attributes 

`attribType()` → [hou.attribType](attribType.html "Enumeration of geometry attribute types.") enum value

Always returns `hou.attribType.Point`.

This is only useful if you want to write generic code that works whether the input objects are [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object."), [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface."), or [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point."). They all have an `attribType()` method that returns the right `attribType` value for the given object.

Always returns hou.attribType.Point.

`attribValue(name_or_attrib)` → `int`, `float`, `str`, `tuple` or `dict`

Return value stored in this point for a particular attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object.

Looking up an attribute value using a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object is slightly
faster than looking it up by name. When looking up attribute values inside
a loop, look up the [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object outside the loop, and pass it
into this method.

Note that the point position attribute is named `P` and is 4 floats in size.
This attribute always exists.

When looking up the attribute values of all points, it is faster to call
[hou.Geometry.pointFloatAttribValues](Geometry.html#pointFloatAttribValues) or
[hou.Geometry.pointFloatAttribValuesAsString](Geometry.html#pointFloatAttribValuesAsString) than to call this method
for each point in the geometry.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name.

```
# Create an object containing two SOPs: a box SOP wired into a color SOP.
geo_node = hou.node("/obj").createNode("geo")
box = geo_node.createNode("box")
color = geo_node.createNode("color")
color.setFirstInput(box)

# Grab the color SOP's geometry, get its first point, and print out the
# value of the Cd attribute.
geo = color.geometry()
point = geo.iterPoints()[0]
print point.attribValue("Cd")

# Look up the Cd attribute and illustrate how to access the attribute
# value using the attribute object.
cd_attribute = geo.findPointAttrib("Cd")
print point.attribValue(cd_attribute)
```

Return value stored in this point for a particular attribute.

`setAttribValue(name_or_attrib, attrib_value)`

Store an attribute value in this point. The attribute may be specified by
name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, and must be an existing point attribute
in the geometry. You would typically call this method from the code of a
Python-defined SOP.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or if the attribute’s data type does not match the value passed in. If the
attribute’s size is more than 1, the attribute value must be a sequence of
integers/floats, and the size of the sequence must match the attribute’s
size.

If the attribute is an array, the seqeunce must be a flat array,
not an array of tuples. If the attribute is float, ensure the
python objects are float, and not integer (1.0, not 1).

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

See [hou.Geometry.addAttrib](Geometry.html#addAttrib) for an example.

See also:

- [hou.Prim.setAttribValue](Prim.html#setAttribValue)
- [hou.Vertex.setAttribValue](Vertex.html#setAttribValue)
- [hou.Geometry.setGlobalAttribValue](Geometry.html#setGlobalAttribValue)

Store an attribute value in this point.

`floatAttribValue(name_or_attrib)` → `float`

Return the point attribute value for a particular floating point attribute.
The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or the attribute is not float of size 1.

In most cases, you’ll just use [hou.Point.attribValue](Point.html#attribValue) to access
attribute values. Houdini uses this method internally to implement
attribValue.

Return the point attribute value for a particular floating point attribute.

`floatListAttribValue(name_or_attrib)` → `tuple` of `float`

Return the point attribute value for a particular floating point
attribute. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The return value is a tuple of floats.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned.

See also [hou.Point.attribValue](Point.html#attribValue).

Return the point attribute value for a particular floating point
attribute.

`intAttribValue(name_or_attrib)` → `int`

Return the point attribute value for a particular integer
attribute of size 1. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See [hou.Point.floatAttribValue](Point.html#floatAttribValue) for more
information.

Return the point attribute value for a particular integer
attribute of size 1.

`intListAttribValue(name_or_attrib)` → `tuple` of `int`

Return the point attribute value for a particular integer attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of ints. See [hou.Point.floatListAttribValue](Point.html#floatListAttribValue)
for more information.

Return the point attribute value for a particular integer attribute.

`stringAttribValue(name_or_attrib)` → `str`

Return the point attribute value for a particular string attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Point.floatAttribValue](Point.html#floatAttribValue) for more information.

Return the point attribute value for a particular string attribute.

`stringListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the point attribute value for a particular string attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of strings.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned. See
[hou.Point.floatAttribValue](Point.html#floatAttribValue) for more information.

Return the point attribute value for a particular string attribute.

`dictAttribValue(name_or_attrib)` → `dict`

Return the point attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Point.floatAttribValue](Point.html#floatAttribValue) for more information.

Return the point attribute value for a particular dictionary attribute.

`dictListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the point attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of dictionaries.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned. See
[hou.Point.floatAttribValue](Point.html#floatAttribValue) for more information.

Return the point attribute value for a particular dictionary attribute.

---

# hou.PointGroup

_Kind: unknown_



[hou](index.html)

# hou.PointGroup class

A named group of points inside a Geometry object.

Point groups reside inside the geometry, and each point group has a unique name.

Groups are either ordered or unordered. When asking for the contents of an
ordered group, the results will be returned in the order they were added to
to the group. For an unordered group, the results will be returned in an
arbitrary order (though it is normally arranged by increasing point number).
When creating a group using the group SOP, use the ‹Create Ordered› checkbox
to create an ordered group. When creating one from Python, Use the
`is_ordered` parameter of [hou.Geometry.createPointGroup](Geometry.html#createPointGroup) to control
whether a group is ordered.

See [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") for more information about points. See also
[hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object."), [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object."), and [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.").

## Methods 

`name()`

Return the name of the group. Each point group has a unique name.

Return the name of the group.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry object containing this group.

Return the geometry object containing this group.

`points()` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return the contents of this group.

See also [hou.PointGroup.iterPoints](PointGroup.html#iterPoints).

Return the contents of this group.

`iterPoints()` → generator of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return a generator that iterates through all the contents of this group.

Whereas [hou.PointGroup.points](PointGroup.html#points) allocates and returns a tuple of all the
points in the group, this method returns a generator object that will yield
[hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects on demand.

Return a generator that iterates through all the contents of this group.

`contains(point)` → `bool`

Return whether or not a point is in this group.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the point belongs to a different
geometry object than this group.

Return whether or not a point is in this group.

`pointCount()` → `int`

Returns the number of points in this group.

Returns the number of points in this group.

`isOrdered()` → `bool`

Returns whether or not this group is ordered.

Returns whether or not this group is ordered.

`add(point_or_list_or_point_group)`

If given a [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") or a list of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")'s, add the point(s)
to the group. If given a [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object."), merge the contents of the
other point group with this group (the other group is unaffected). You
would typically call this method from the code of a Python-defined SOP.

It is ok to add points to the group that were already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the point or point group belong to a
different geometry object than this group.

If given a hou.Point or a list of hou.Point's, add the point(s)
to the group.

`remove(point_or_list_or_point_group)`

If given a [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") or a list of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")'s, remove the point
from the group. If given a [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object."), remove all points in the
other group from this group (the other group is unaffected). You would
typically call this method from the code of a Python-defined SOP.

It is not an error to try to remove a point from the group that wasn’t
already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the point belongs to a different
geometry object than this group.

If given a hou.Point or a list of hou.Point's, remove the point
from the group.

`clear()`

Remove all points from this group. You would typically call this method
from the code of a Python-defined SOP.

The points remain in the geometry; only the group is affected.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove all points from this group.

`destroy()`

Remove this group from the geometry. You would typically call this method
from the code of a Python-defined SOP.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove this group from the geometry.

`options()` → `dict` of `str` to `bool`, `int`, `float`, `str`

Return a dictionary containing the extra options attached to this
point group.

Note that the contents of this dictionary are saved to geometry files.

See also [hou.PointGroup.option](PointGroup.html#option), [hou.PointGroup.setOption](PointGroup.html#setOption) and
[hou.PointGroup.removeOption](PointGroup.html#removeOption).

Return a dictionary containing the extra options attached to this
point group.

`option(name)` → `bool`, `int`, `float`, `str`, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."), [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), tuple of `int`, or tuple of `float`

Return the value of an individual option, on `None` if no such option
exists.

See also [hou.PointGroup.options](PointGroup.html#options), [hou.PointGroup.setOption](PointGroup.html#setOption) and
[hou.PointGroup.removeOption](PointGroup.html#removeOption).

Return the value of an individual option, on None if no such option
exists.

`optionType(name)` → [hou.fieldType](fieldType.html "Enumeration of field types.") enum value

Return a [hou.fieldType](fieldType.html "Enumeration of field types.") enumerated value that describes the type
of data stored in an option. Returns `hou.fieldType.NoSuchField` if
no field exists with that name.

Return a hou.fieldType enumerated value that describes the type
of data stored in an option.

`setOption(name, value, type_hint = hou.fieldType::NoSuchField)`

Set an entry in the dictionary of options. See
[hou.PointGroup.options](PointGroup.html#options) for more information.

name

The name of the option to set.

value

An integer, float, string, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."),
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."),
[hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), or sequence of numbers.

type\_hint

Used to determine the exact [hou.fieldType](fieldType.html "Enumeration of field types.") desired when the
specified value type is not enough to unambiguously determine it.

Set an entry in the dictionary of options.

`removeOption(name)`

Remove an entry in the dictionary of options. See
[hou.PointGroup.options](PointGroup.html#options) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is no entry in the dictionary
with this name.

Remove an entry in the dictionary of options.

`dataId()`

Returns the data id that represents the contents of this group.

Returns the data id that represents the contents of this group.

`incrementDataId()`

Increment the data id to indicate that the contents of this group has
changed.

Increment the data id to indicate that the contents of this group has
changed.

---

# hou.Polygon

_Kind: unknown_



[hou](index.html)

# hou.Polygon class

A Polygon is a kind of Face whose vertices are connected via straight
lines.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - [hou.Face](Face.html)  - **hou.Polygon** |

Currently, [hou.Face](Face.html "A Face is a kind of geometry primitive (Prim object) that contains a
sequence of vertices (Vertex objects).  How these vertices are used depends on
the type of face; polygons, for example, use the vertices to define the
edges of the polygon, while NURBS curves use them as control points."), and its base class [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") contain all the
necessary methods for polygon inspection and manipulation.

## Methods 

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

## Methods from [hou.Face](Face.html) 

`addVertex(point)` → [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Create a new vertex inside this face, adding it to the end of the vertex
list. You would typically call this method from the code of a
Python-defined SOP.

`point` is a [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") object that the new vertex will refer to. See
[hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") for information on the relationship between points and
vertices.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

```
# These arrays define point positions and a set of polygons composed
# of those points.  Note that the point positions could also be floating
# point values.
point_positions = ((0,0,0), (1,0,0), (1,1,0), (0,1,0))
poly_point_indices = ((0,1,2), (2,3,0))

geo = hou.pwd().geometry()

# Create all the points.
points = []
for position in point_positions:
    points.append(geo.createPoint())
    points[-1].setPosition(position)

# Now create the polygons, adding vertices that refer to the points.
for point_indices in poly_point_indices:
    poly = geo.createPolygon()
    for point_index in point_indices:
        poly.addVertex(points[point_index])
```

See also:

- [hou.Geometry.createPoint](Geometry.html#createPoint)
- [hou.Geometry.createPolygon](Geometry.html#createPolygon)

Create a new vertex inside this face, adding it to the end of the vertex
list.

`vertex(index)`

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

`isClosed() -> bool`

Return whether the first and last vertex are connected.

An open face forms a multi-segment line or curve, since the first and last
vertices are not connected. A closed face forms a very thin surface.

Return whether the first and last vertex are connected.

`setIsClosed(on)`

Set whether the face is open or closed. See [hou.Face.isClosed](Face.html#isClosed) for
more information. You would typically call this method from the code of a
Python-defined SOP.

Note that this method will raise [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") on a Bezier
curve. See [hou.Geometry.createBezierCurve](Geometry.html#createBezierCurve) for more information.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Set whether the face is open or closed.

`closed() -> bool`

This method is deprecated in favor of [hou.isClosed](isClosed.html).

This method is deprecated in favor of hou.isClosed.

`normal()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the vector that’s perpendicular to the face.

Return the vector that’s perpendicular to the face.

`positionAt(u)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a normalized (i.e. from 0 to 1) u value, return the position
of the curve at that parametric location.

Given a normalized (i.e.

`attribValueAt(attrib_or_name, u, du=0)` → `int`, `float`, `str` or `tuple`

Return an attribute value at a normalized u parametric position on
the curve. If du is 0, returns the interpolated attribute value;
otherwise, returns the derivative of the attribute value.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute is not a point or vertex
attribute. If you want a primitive attribute value, it doesn’t vary across
the surface, so use [hou.Prim.attribValue](Prim.html#attribValue).

Return an attribute value at a normalized u parametric position on
the curve.

`arcLength(u_start, u_stop, divs=10)` ->`float`

Given normalized (i.e. from 0 to 1) u\_start and u\_stop values, return the length
of the arc of curve. divs represents the number of divisions per spans. Increasing
it increases the precision of the computation.

Given normalized (i.e.

---

# hou.Prim

_Kind: unknown_



[hou](index.html)

# hou.Prim class

Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume. Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.

|  |  |
| --- | --- |
| Inheritance | - **hou.Prim**   - [hou.ChannelPrim](ChannelPrim.html)   - [hou.Face](Face.html)   - [hou.PackedPrim](PackedPrim.html)   - [hou.Quadric](Quadric.html)   - [hou.Surface](Surface.html)   - [hou.VDB](VDB.html)   - [hou.Volume](Volume.html) |

This class has a number of subclasses for the different primitive types,
such as [hou.Polygon](Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
lines.") and [hou.Volume](Volume.html "A Volume is a kind geometry primitive (Prim object) storing a three
dimensional array of voxels.").

## Methods 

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

---

# hou.PrimGroup

_Kind: unknown_



[hou](index.html)

# hou.PrimGroup class

A named group of primitives inside a Geometry object.

Primitive groups reside inside the geometry, and each primitive group has a
unique name.

Groups are either ordered or unordered. When asking for the contents of an
ordered group, the results will be returned in the order they were added to
to the group. For an unordered group, the results will be returned in an
arbitrary order (though it is normally arranged by increasing primitive number).
When creating a group using the group SOP, use the ‹Create Ordered› checkbox
to create an ordered group. When creating one from Python, Use the
`is_ordered` parameter of [hou.Geometry.createPrimGroup](Geometry.html#createPrimGroup) to control
whether a group is ordered.

See [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") for more information about primitives. See also
[hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object."), [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object."), and [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.").

## Methods 

`name()`

Return the name of the group. Each primitive group has a unique name.

Return the name of the group.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry object containing this group.

Return the geometry object containing this group.

`prims()` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return the contents of this group.

See also [hou.PrimGroup.iterPrims](PrimGroup.html#iterPrims).

Return the contents of this group.

`iterPrims()` → generator of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return a generator that iterates through all the contents of this group.

Whereas [hou.PrimGroup.prims](PrimGroup.html#prims) allocates and returns a tuple of all the
primitives in the group, this method returns a generator object that will
yield [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects on demand.

Return a generator that iterates through all the contents of this group.

`contains(prim)` → `bool`

Return whether or not a primitive is in this group.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the primitive belongs to a different
geometry object than this group.

Return whether or not a primitive is in this group.

`primCount()` → `int`

Returns the number of primitives in this group.

Returns the number of primitives in this group.

`isOrdered()` → `bool`

Returns whether or not this group is ordered.

Returns whether or not this group is ordered.

`add(prim_or_list_or_prim_group)`

If given a [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") or a list of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")'s, add the
primitive(s) to the group. If given a [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object."), merge the
contents of the other primitive group with this group (the other group is
unaffected). You would typically call this method from the code of a
Python-defined SOP.

It is okay to add primitives to the group that were already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the primitive or primitive group belong
to a different geometry object than this group.

If given a hou.Prim or a list of hou.Prim's, add the
primitive(s) to the group.

`remove(prim_or_list_or_prim_group)`

If given a [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") or a list of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")'s, remove the
primitive(s) from the group. If given a [hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object."), remove all
primitives in the other group from this group (the other group is
unaffected). You would typically call this method from the code of a
Python-defined SOP.

It is not an error to try to remove a primitive from the group that wasn’t
already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the primitive belongs to a different
geometry object than this group.

If given a hou.Prim or a list of hou.Prim's, remove the
primitive(s) from the group.

`clear()`

Remove all primitives from this group. You would typically call this method
from the code of a Python-defined SOP.

The primitives remain in the geometry; only the group is affected.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove all primitives from this group.

`destroy()`

Remove this group from the geometry. You would typically call this method
from the code of a Python-defined SOP.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove this group from the geometry.

`options()` → `dict` of `str` to `bool`, `int`, `float`, `str`

Return a dictionary containing the extra options attached to this
primitive group.

Note that the contents of this dictionary are saved to geometry files.

See also [hou.PrimGroup.option](PrimGroup.html#option), [hou.PrimGroup.setOption](PrimGroup.html#setOption) and
[hou.PrimGroup.removeOption](PrimGroup.html#removeOption).

Return a dictionary containing the extra options attached to this
primitive group.

`option(name)` → `bool`, `int`, `float`, `str`, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."), [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), tuple of `int`, or tuple of `float`

Return the value of an individual option, on `None` if no such option
exists.

See also [hou.PrimGroup.options](PrimGroup.html#options), [hou.PrimGroup.setOption](PrimGroup.html#setOption) and
[hou.PrimGroup.removeOption](PrimGroup.html#removeOption).

Return the value of an individual option, on None if no such option
exists.

`optionType(name)` → [hou.fieldType](fieldType.html "Enumeration of field types.") enum value

Return a [hou.fieldType](fieldType.html "Enumeration of field types.") enumerated value that describes the type
of data stored in an option. Returns `hou.fieldType.NoSuchField` if
no field exists with that name.

Return a hou.fieldType enumerated value that describes the type
of data stored in an option.

`setOption(name, value, type_hint = hou.fieldType::NoSuchField)`

Set an entry in the dictionary of options. See
[hou.PrimGroup.options](PrimGroup.html#options) for more information.

name

The name of the option to set.

value

An integer, float, string, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."),
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."),
[hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), or sequence of numbers.

type\_hint

Used to determine the exact [hou.fieldType](fieldType.html "Enumeration of field types.") desired when the
specified value type is not enough to unambiguously determine it.

Set an entry in the dictionary of options.

`removeOption(name)`

Remove an entry in the dictionary of options. See
[hou.PrimGroup.options](PrimGroup.html#options) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is no entry in the dictionary
with this name.

Remove an entry in the dictionary of options.

`dataId()`

Returns the data id that represents the contents of this group.

Returns the data id that represents the contents of this group.

`incrementDataId()`

Increment the data id to indicate that the contents of this group has
changed.

Increment the data id to indicate that the contents of this group has
changed.

---

# hou.Quadric

_Kind: unknown_



[hou](index.html)

# hou.Quadric class

A Quadric is a kind of geometry primitive (Prim object) that represents a
3-dimensional surface defined by a quadratic polynomial equation (e.g. a
sphere or tube).

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.Quadric** |

## Methods 

`transform()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Return the 3×3 matrix associated with this quadric. This matrix determines
what type of quadric it is.

See [Wikipedia’s Quadric page](http://en.wikipedia.org/wiki/Quadric) for
more information.

Return the 3×3 matrix associated with this quadric.

`vertex(index)` → [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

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

---

# hou.Selection

_Kind: unknown_



[hou](index.html)

# hou.Selection class

A class that represents a geometry component selection.

Component selections are not tied to any specific [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").
Therefore most method on this class must be passed a Geometry object to look
up information about individual components. This explicit separation allows
the selection class to be used as a utility class for processing geometry
topology (growing the set of components, shrinking it, finding the boundary,
etc.). This separation also avoids any expectations that changing the
contents of a selection object might be expected to update the selection
visible on some geometry in the viewport. Setting the visible viewport
selection must always be an explicit operation on a [hou.SopNode](SopNode.html "Represents a surface node.") in order
for Houdini to be able to track changes properly.

If a selection object is returned from a call to [hou.Geometry.selection](Geometry.html#selection),
[hou.GeometrySelection.selections](GeometrySelection.html#selections), or a [hou.SopNode.selection](SopNode.html#selection), the
selection cannot be modified. A copy of the selection must be made first with
the `freeze()` method. This new selection can be modified, and passed back into
a [hou.SopNode.setSelection](SopNode.html#setSelection) if desired. Because each SOP has a selection
for each component type, when you set a new selection it will replace the
existing selection of that component type. Note that this may not result in
the visible selection in the viewport changing if the viewport is not
currently configured to select that component type. The viewport selection
type can be controlled with the [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") class. A selection
created by calling any of the `hou.Selection()` initializer methods are
created in a modifiable state, so a call to `freeze()` is not required.

A selection returned from a [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") or a [hou.SopNode](SopNode.html "Represents a surface node.") is a
reference to the source selection, and so will change if the selection on the
source geometry is changed. This seems like a departure from the separation of
selection objects from any particular geometry, however it matches the
behavior of the [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") class returned from a SOP node. This is
because the underlying selection data is shared with the SOP rather than
copied. The `freeze()` method can be used to force a copy of the selection
data that is disconnected from any particular SOP (as well as allowing the
selection contents to be modified).

## Methods 

`__init__(selection_type)`

Creates a new empty Selection object with one of the [hou.geometryType](geometryType.html "Enumeration of geometry component types.")
values passed as the `selection_type` to control the type of component
that can be part of this selection.

Creates a new empty Selection object with one of the hou.geometryType
values passed as the selection\_type to control the type of component
that can be part of this selection.

`__init__(geo, selection_type, selection_string)`

Creates a new Selection object with initial contents defined by a group
string evaluated on a particular Geometry object.

geo

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object that is used when evaluating the selection
string.

selection\_type

A [hou.geometryType](geometryType.html "Enumeration of geometry component types.") value to indicate the type of component that
will appear in this Selection.

selection\_string

Any string that might appear in a SOP Group parameter that describes
which components to include in the selection. This string may include
any features supported by SOP group parsing, such as group names,
numeric ranges, and attribute value tests.

Creates a new Selection object with initial contents defined by a group
string evaluated on a particular Geometry object.

`__init__(prims)`

Creates a new primitive component selection from the passed in sequence of
[hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") objects.

Creates a new primitive component selection from the passed in sequence of
hou.Prim objects.

`__init__(points)`

Creates a new point component selection from the passed in sequence of
[hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") objects.

Creates a new point component selection from the passed in sequence of
hou.Point objects.

`__init__(vertices)`

Creates a new vertex component selection from the passed in sequence of
[hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") objects.

Creates a new vertex component selection from the passed in sequence of
hou.Vertex objects.

`__init__(edges)`

Creates a new edge component selection from the passed in sequence of
[hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.") objects.

Creates a new edge component selection from the passed in sequence of
hou.Edge objects.

`freeze()` → [hou.Selection](Selection.html "A class that represents a geometry component selection.")

Returns a copy of the Selection object. This copy can be modified with any
of the functions that alter the selection.

Returns a copy of the Selection object.

`invert(geo)`

Using the supplied [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for reference, inverts the
current selection. The selection will contain only those components that
were not in the selection before this method call.

Using the supplied hou.Geometry object for reference, inverts the
current selection.

`convert(geo, selection_type, select_only_whole=False)`

Using the supplied [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for reference, converts the
current selection to the new [hou.geometryType](geometryType.html "Enumeration of geometry component types."). If `select_only_whole`
is True, select only the edges or primitives that have all their points
selected.

Using the supplied hou.Geometry object for reference, converts the
current selection to the new hou.geometryType.

`boundary(geo, uv_connectivity = False)`

Using the supplied [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for reference, changes the
selection to contain those components on the boundary of the current
selection. The `uv_connectivity` parameter controls whether to use
topology or uv attribute values to determine whether components are
connected.

Using the supplied hou.Geometry object for reference, changes the
selection to contain those components on the boundary of the current
selection.

`grow(geo, uv_connectivity = False)`

Using the supplied [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for reference, adds to the
selection any components connected to the current selection. The
`uv_connectivity` parameter controls whether to use topology or uv
attribute values to determine whether components are connected.

Using the supplied hou.Geometry object for reference, adds to the
selection any components connected to the current selection.

`shrink(geo, uv_connectivity = False)`

Using the supplied [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for reference, removes from
the selection any components on the boundary of the current selection. The
`uv_connectivity` parameter controls whether to use topology or uv
attribute values to determine whether components are connected.

Using the supplied hou.Geometry object for reference, removes from
the selection any components on the boundary of the current selection.

`combine(geo, selection, modifier)`

Using the supplied [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for reference, combines this
selection with another.

geo

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object that is used when doing any selection
conversions.

selection

A [hou.Selection](Selection.html "A class that represents a geometry component selection.") object that will be combined with the current
selection. If this selection does not have the same component type as
the current selection, an implicit conversion to the current component
type is performed before combining the selections.

modifier

A [hou.pickModifier](pickModifier.html "Enumeration of methods for modifying selections with new components.") value that controls how the selections will
be combined. This lets you perform a union, intersection, or other
operation on a pairs of selections.

Using the supplied hou.Geometry object for reference, combines this
selection with another.

`clear()`

Removes all components from the current selection.

Removes all components from the current selection.

`selectionType()`

Returns a [hou.geometryType](geometryType.html "Enumeration of geometry component types.") value indicating the type of component
referenced by this selection.

Returns a hou.geometryType value indicating the type of component
referenced by this selection.

`numSelected()`

Returns the number of components in the selection.

Returns the number of components in the selection.

`prims(geo)` → `tuple` of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Returns a tuple of all primitives in the selection. If the selection does
not contain primitives, an implicit conversion to primitives is performed
to generate the return value.

Returns a tuple of all primitives in the selection.

`points(geo)` → `tuple` of [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Returns a tuple of all points in the selection. If the selection does
not contain points, an implicit conversion to points is performed
to generate the return value.

Returns a tuple of all points in the selection.

`vertices(geo)` → `tuple` of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Returns a tuple of all vertices in the selection. If the selection does
not contain vertices, an implicit conversion to vertices is performed
to generate the return value.

Returns a tuple of all vertices in the selection.

`edges(geo)` → `tuple` of [hou.Edge](Edge.html "Each Edge object resides inside a Geometry object and stores an
edge.  Edges are reprsented as pairs of points.")

Returns a tuple of all edges in the selection. If the selection does
not contain edges, an implicit conversion to edges is performed
to generate the return value.

Returns a tuple of all edges in the selection.

`selectionString(geo, force_numeric = False, collapse_where_possible = True, asterisk_to_select_all = False)` → `str`

Returns a string that specifies the selected components. The format of
this string is appropriate for use in SOP Group parameter fields.

geo

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object that is used when generating the selection
string (such as determining if all components are selected).

force\_numeric

Set this to `True` to force the generated string to contain only numeric
ranges, even if the selection was constructed with group or attribute
based selection.

collapse\_where\_possible

Set this to `True` to cause numeric ranges to be collapsed as much as
possible, regardless of the selection order. So for example if the
user selected primitive 3, then 2, then 1, the generated selection
string would either be '3 2 1' or '1-3' depending on this parameter.

asterisk\_to\_select\_all

When this parameter is set to `False`, if a selection contains all
components in the supplied geometry, the resulting value is an empty
string. This is appropriate when using the resulting string in a SOP
node Group parameter. If this parameter is set to `True`, a full
selection will return a value of '\*' instead.

Returns a string that specifies the selected components.

---

# hou.SopNode

_Kind: unknown_



[hou](index.html)

# hou.SopNode class

Represents a surface node.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - [hou.Node](Node.html)  - [hou.OpNode](OpNode.html)  - **hou.SopNode** |

## Methods 

`geometry(output_index=0)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry computed by this SOP node. If the SOP has not already
cooked, this method will cook the SOP.

The returned Geometry object is not frozen. See [hou.Geometry.freeze](Geometry.html#freeze)
for more information on frozen Geometry objects.

You can optionally specify the `output_index` argument to request the
geometry attached to another output on the node. This only applies to SOP
nodes with multiple outputs. If there is no geometry for the specified
output index then None is returned.

Return the geometry computed by this SOP node.

`geometryAtFrame(frame, output_index=0)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry computed by this SOP node cooked at the specified
frame. If the SOP has not already cooked, this method will cook the SOP.

The returned Geometry object is frozen. See [hou.Geometry.freeze](Geometry.html#freeze)
for more information on frozen Geometry objects.

You can optionally specify the `output_index` argument to request the
geometry attached to another output on the node. This only applies to SOP
nodes with multiple outputs. If there is no geometry for the specified
output index then None is returned.

Return the geometry computed by this SOP node cooked at the specified
frame.

`inputGeometry(index)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry that is connected to the node input specified by `index`.
If there is no geometry connected to the node input specified by `index`,
then None is returned.

The returned Geometry object is not frozen. See [hou.Geometry.freeze](Geometry.html#freeze)
for more information on frozen Geometry objects.

Return the geometry that is connected to the node input specified by index.

`inputGeometryAtFrame(frame, index)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry that is connected to the node input specified by `index`
and at the specified frame.
If there is no geometry connected to the node input specified by `index`,
then None is returned.

The returned Geometry object is frozen. See [hou.Geometry.freeze](Geometry.html#freeze)
for more information on frozen Geometry objects.

Return the geometry that is connected to the node input specified by index
and at the specified frame.

`generateInputAttribMenu(index, attrib_type=None, data_type=None, min_size=1, max_size=-1, array_type=True, scalar_type=True, case_sensitive=True, pattern="*", decode_tokens=False)` → `tuple` of `str`

Generates the tokens and labels for a [parameter menu](../locations.html#parameter_menu_scripts) listing the input geometry’s attributes.
This method is a convenient wrapper around [hou.Geometry.generateAttribMenu](Geometry.html#generateAttribMenu).

Generates the tokens and labels for a parameter menu listing the input geometry’s attributes.

`generateInputGroupMenu(index, group_types=None, include_selection=True, include_name_attrib=True, case_sensitive=True, pattern="*", decode_tokens=False, parm=None)` → `tuple` of `str`

Generates the tokens and labels for a [parameter menu](../locations.html#parameter_menu_scripts) listing the input geometry’s groups.
This method is a convenient wrapper around [hou.Geometry.generateGroupMenu](Geometry.html#generateGroupMenu).

Generates the tokens and labels for a parameter menu listing the input geometry’s groups.

`geometryDelta()` → [hou.GeometryDelta](GeometryDelta.html "Geometry delta provides access to the geometry differences (deltas) stored by some Geometry nodes such as the edit SOP.")

Return the geometry delta stored in this SOP node. If the SOP has no deltas
then None is returned.

If the SOP recooks, the geometry delta objects will update to the SOP’s new
geometry delta object. If the SOP is deleted, accessing the geometry delta
object will raise a [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.") exception.

Return the geometry delta stored in this SOP node.

`geometryNoDep(output_index=0)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry computed by this SOP node. If the SOP has not already
cooked, this method will cook the SOP.

The returned Geometry object is not frozen. See [hou.Geometry.freeze](Geometry.html#freeze)
for more information on frozen Geometry objects.

You can optionally specify the `output_index` argument to request the
geometry attached to another output on the node. This only applies to SOP
nodes with multiple outputs. If there is no geometry for the specified
output index then None is returned.

This method doesn’t add a dependency on the node when called from a Python
SOP.

Return the geometry computed by this SOP node.

`geometryDep(output_index=0)`

Add a geometry dependency without cooking the geometry.

This method works only when called from a Python SOP.

Add a geometry dependency without cooking the geometry.

`selection(selection_type)` → [hou.Selection](Selection.html "A class that represents a geometry component selection.")

Return the current component selection of the specified component type.

This method is deprecated now that component selections are once again
managed at the viewer level. See [hou.SceneViewer.currentGeometrySelection](SceneViewer.html#currentGeometrySelection).

Return the current component selection of the specified component type.

`setSelection(selection)`

Sets the current component selection to the supplied value. A separate
selection object is stored for each component type, so changing the
selection this way may not update the viewport if it is not currently set
to show this type of selection.

This method is deprecated now that component selections are once again
managed at the viewer level. See [hou.SceneViewer.setCurrentGeometrySelection](SceneViewer.html#setCurrentGeometrySelection).

Sets the current component selection to the supplied value.

`curPoint()` → Point

Return this node’s current point. You would typically call this method
from an expression on a node that iterates over a set of points and
re-evaluates the parameter for each point.

This method lets you implement the Python equivalent of Hscript’s local
variables. Many of Houdini’s SOPs iterate over a set of points, and
for each point they store the current point and then evaluate a parameter.
If the parameter contains a local variable, Houdini looks up the SOP’s
current point when evaluating that variable. For example, the point SOP
evaluates the `t` parameter for each point, and sets that point’s position
according to the value of the parameter. If that parameter contains,
say, the local variable $TX, it will evaluate to the x position of the
current point.

This method gives you access to the [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") representation of
Houdini’s current point. Using this point you could evaluate the position,
an attribute value, or do more complex operations like compute the
distance from the point to the origin.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this method from outside
a SOP parameter expression, or if the SOP does not support local variables.

The following lists Python equivalents for some point-related Hscript
expression local variables. Note that you can also access local variables
from Python using [hou.lvar()](lvar.html "Return the value of a node’s local variable.  Call this function from
expressions inside node parameters.").

```
# $PT (Hscript expression) or lvar('PT') (Python):
pwd().curPoint().number()

# $NPT (Hscript expression) or lvar('NPT') (Python):
len(pwd().geometry().iterPoints())

# $TX (Hscript expression) or lvar('TX') (Python):
pwd().curPoint().position()[0]

# $WEIGHT (Hscript expression) or lvar('WEIGHT`) (Python):
pwd().curPoint().position()[3]

# $CR (Hscript expression) or lvar('CR') (Python):
pwd().curPoint().attribValue("Cd")[0]

# $ID (Hscript expression) or lvar('ID') (Python):
pwd().curPoint().attribValue("id")

# $LIFE (Hscript expression) or lvar('LIFE') (Python):
pwd().curPoint().attribValue("life")

# $VX (Hscript expression) or lvar('VX') (Python):
pwd().curPoint().attribValue("v")[0]
```

Return this node’s current point.

`setCurPoint(point_or_none)`

Set this node’s current point. You can only call this method from
a Python-defined SOP.

See [hou.SopNode.curPoint](SopNode.html#curPoint) for an explanation of a SOP’s current point.
You would use this method to set the current point from inside a SOP
written in Python, before you evaluate a parameter containing a local
variable referring to the current point. See [hou.Geometry.globPoints](Geometry.html#globPoints)
for an example.

Note that you can set the current point to None. In this case,
subsequent calls to [hou.SopNode.curPoint](SopNode.html#curPoint) will raise
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes."). After a Python SOP is done cooking, Houdini
will automatically set the current point back to None.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if called from outside a Python-defined
SOP.

Set this node’s current point.

`curPrim()` → Prim

Return this node’s current primitive. You would typically call this method
from an expression on a node that iterates over a set of primitives and
re-evaluates the parameter for each primitive.

See [hou.SopNode.curPoint](SopNode.html#curPoint) for more information.

The following lists Python equivalents for some primitive-related Hscript
expression local variables. Note that you can also access local variables
from Python using [hou.lvar()](lvar.html "Return the value of a node’s local variable.  Call this function from
expressions inside node parameters.").

```
# $PR (Hscript expression) or lvar('PR') (Python):
pwd().curPrim().number()

# $NPR (Hscript expression) or lvar('NPR') (Python):
len(pwd().geometry().iterPrims())

# $NX (Hscript expression) or lvar('NX') (Python):
pwd().curPrim().attribValue("N")[0]
pwd().curPrim().normal()[0]

# $CR (Hscript expression) or lvar('CR') (Python):
pwd().curPrim().attribValue("Cd")[0]
```

Return this node’s current primitive.

`setCurPrim(prim_or_none)`

Set this node’s current primitive. You can only call this method from
a Python-defined SOP. See [hou.SopNode.setCurPoint](SopNode.html#setCurPoint) for more
information.

Set this node’s current primitive.

`curVertex()` → Vertex

Return this node’s current vertex. You would typically call this method
from an expression on a node that iterates over a set of primitive
vertices and re-evaluates the parameter for each vertex.

See [hou.SopNode.curPoint](SopNode.html#curPoint) for more information.

Note that [hou.SopNode.curPrim](SopNode.html#curPrim) returns the primitive containing this
vertex returned by this method.

The following lists Python equivalents for some vertex-related Hscript
expression local variables. Note that you can also access local variables
from Python using [hou.lvar()](lvar.html "Return the value of a node’s local variable.  Call this function from
expressions inside node parameters.").

```
# $VTX (Hscript expression) or lvar('VTX') (Python):
pwd().curVertex().number()

# $NVTX (Hscript expression) or lvar('NVTX') (Python):
pwd().curPrim().numVertices()
```

Return this node’s current vertex.

`setCurVertex(vertex_or_none)`

Set this node’s current primitive. You can only call this method from
a Python-defined SOP. See [hou.SopNode.setCurPoint](SopNode.html#setCurPoint) for more
information.

Note that setting the current vertex will also set the current primitive
to the primitive containing the vertex.

Set this node’s current primitive.

`displayNode()` → Node

If this is a subnet SOP, return the SOP inside the subnet with its display
flag on. Otherwise, return None.

If this is a subnet SOP, return the SOP inside the subnet with its display
flag on.

`renderNode()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

If this is a subnet SOP, return the SOP inside the subnet with its render
flag on. Otherwise, return None.

If this is a subnet SOP, return the SOP inside the subnet with its render
flag on.

`isBypassed()` → `bool`

Return whether this node’s bypass flag is on.

Return whether this node’s bypass flag is on.

`bypass(on)`

Turn this node’s bypass flag on or off, making this node have no effect.

Turn this node’s bypass flag on or off, making this node have no effect.

`isDisplayFlagSet()` → `bool`

Return whether this node’s display flag is on.

Return whether this node’s display flag is on.

`setDisplayFlag(on)`

Turn this node’s display flag on or off.

Turn this node’s display flag on or off.

`isRenderFlagSet()` → `bool`

Return whether this node’s render flag is on.

Return whether this node’s render flag is on.

`setRenderFlag(on)`

Turns this node’s render flag on or off.

Turns this node’s render flag on or off.

`isHighlightFlagSet()` → `bool`

Return whether this node’s highlight flag is on. When this flag is
turned on, Houdini displays portions of the geometry in yellow in
the viewport, to indicate the operations performed by this SOP.

Return whether this node’s highlight flag is on.

`setHighlightFlag(on)`

Turn this node’s highlight flag on or off.

Turn this node’s highlight flag on or off.

`isTemplateFlagSet()` → `bool`

Returns whether this node’s template flag is on. Templated SOPs are
display as wireframe in the viewport, and you cannot select geometry
from them.

Returns whether this node’s template flag is on.

`setTemplateFlag(on)`

Turns this node’s template flag on or off.

Turns this node’s template flag on or off.

`isSelectableTemplateFlagSet()` → `bool`

Return whether this node’s selectable template flag is on. A selectable
template displays like the display SOP in the viewport, and you can
select it when choosing points, primitives, etc. Note that only the
display SOP will be included in the containing geometry object or
SOP subnet, however, so selectable templates are only visible while
working inside their SOP network.

Return whether this node’s selectable template flag is on.

`setSelectableTemplateFlag(on)`

Turn this node’s selectable template flag on or off.

Turn this node’s selectable template flag on or off.

`isHardLocked()` → `bool`

Return whether this node is hard-locked. A hard-locked node stores
its data inside the node, and no longer responds to parameter or input
node changes.

Return whether this node is hard-locked.

`setHardLocked(on)`

Turn this node’s hard-lock flag on or off. Locking a node saves its
current cooked geometry into the node. If you unlock a hard-locked
node, it will discard its locked geometry data and recook, computing its
geometry from its inputs and parameters.

Turn this node’s hard-lock flag on or off.

`isSoftLocked()` → `bool`

Return whether this node is soft-locked. A soft-locked node stores
position delta information
, preventing all but a small set of
manual modeling changes from being made.

Return whether this node is soft-locked.

`setSoftLocked(on)`

Turns this node’s soft-lock flag on or off, allowing a subset of manual
modeling changes to be made to the locked node.

Turns this node’s soft-lock flag on or off, allowing a subset of manual
modeling changes to be made to the locked node.

`isUnloadFlagSet()` → `bool`

Returns whether this node’s unload flag is on.

Returns whether this node’s unload flag is on.

`setUnloadFlag(on)`

Turns this node’s unload flag on or off.

Turns this node’s unload flag on or off.

`hasVerb()` → `bool`

Returns if the node has a verb representation.

Returns if the node has a verb representation.

`verb()` → [hou.SopVerb](SopVerb.html "Represents the code of a surface node.")

Returns the verb associated with a specific node. This allows you to
run the nodes operation on geometry independently of the node itself.

Returns the verb associated with a specific node.

`managesAttribDataIds()` → `bool`

Returns whether this node manages attribute data ids. When true, then it is
the responsibility of the cooking code to increment the appropriate data
ids when changing any of the output geometry. This defaults to `False`.

Returns whether this node manages attribute data ids.

`setManagesAttribDataIds(on)`

This method can only be called during the cook of the node itself.
It declares responsibility for whether the cooking code for the node will
increment the appropriate data ids when modifying its output geometry.

When this property is `False`, all data ids on the output is automatically
incremented after cooking. Setting this to `True` prevents this automatic
incrementing from happening. The cooking code is then responsible for
calling one of data id incrementing methods such as:
[hou.Geometry.incrementDataIdsForAddOrRemove](Geometry.html#incrementDataIdsForAddOrRemove),
[hou.Geometry.incrementPrimitiveIntrinsicsDataId](Geometry.html#incrementPrimitiveIntrinsicsDataId),
[hou.Geometry.incrementTopologyDataId](Geometry.html#incrementTopologyDataId),
[hou.Attrib.incrementDataId](Attrib.html#incrementDataId),
[hou.PointGroup.incrementDataId](PointGroup.html#incrementDataId),
[hou.PrimGroup.incrementDataId](PrimGroup.html#incrementDataId),
[hou.EdgeGroup.incrementDataId](EdgeGroup.html#incrementDataId).

When unsure, it is better to leave this to the default `False` or else
there is a risk that users of the output geometry (eg. the viewport) will
fail to update when the geometry has changed. When modifying geometry
outside of cooking, then there is no automatic data id incrementing
process. In that case, the most conservative action is to call
[hou.Geometry.incrementAllDataIds](Geometry.html#incrementAllDataIds) whenever modifying geometry.

Note

On the [![](../../icons/MISC/python.svg)Python](../../nodes/sop/python.html "Runs a Python snippet to modify the incoming geometry."), the `Maintain State` parameter also needs to
be enabled to perform these data id optimizations since one must record
these values across different cooks of the node.

This method can only be called during the cook of the node itself.

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

## Methods from [hou.Node](Node.html) 

`node(node_path)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or `None`

Return the node at the given path, or None if no such node exists. If
you pass in a relative path (i.e. the path does not start with `/`),
searches are performed relative to this node.

For example, to get the parent node of a node in the variable `n`, use
`n.node("..")`. To get a child node named `geo5`, use `n.node("geo5")`.
To get a sibling node named `light3`, use `n.node("../light3")`.

Note that the return value may be an instance of a subclass of Node. For
example, if the node being found is an object node, the return value
will be a [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") instance.

If the path is an absolute path (i.e. it starts with `/`), this
method is a shortcut for `hou.node(node_path)`. Otherwise, it is
a shortcut for `hou.node(self.path() + "/" + node_path)`. See also
[hou.node()](node_.html "Given a path string, return a Node object.  Return None if the path does not
refer to a node.").

Return the node at the given path, or None if no such node exists.

`nodes(node_path_tuple)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or `None`

This is like [node()](Node.html#node) but takes multiple paths and returns multiple Node objects. This is the equivalent of:

```
nodes = [self.node(path) for path in paths]
```

This is like node() but takes multiple paths and returns multiple Node objects.

`item(item_path)` → [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") or `None`

Return the network item at the given path, or None if no such item exists.
If you pass in a relative path (i.e. the path does not start with `/`),
searches are performed relative to this node.

If the path is an absolute path (i.e. it starts with `/`), this
method is a shortcut for `hou.item(node_path)`. Otherwise, it is
a shortcut for `hou.item(self.path() + "/" + item_path)`. See also
[hou.item()](item.html "Given a path string, return a NetworkMovableItem object.  Return None if
the path does not refer to an item.").

Note that the return value may be an instance of a subclass of
NetworkMovableItem. For example, if the item being found is an object node,
the return value will be a [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") instance. If the item is a
network box, the return value will be a [hou.NetworkBox](NetworkBox.html "Represents a network box.") instance.

Return the network item at the given path, or None if no such item exists.

`items(item_path_tuple)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") or `None`

This is like [item()](Node.html#item) but takes multiple paths and returns multiple NetworkMovableItem objects. This is the equivalent of:

```
items = [self.item(path) for path in paths]
```

This is like item() but takes multiple paths and returns multiple NetworkMovableItem objects.

`isNetwork()` → `bool`

Return `True` if this node is a network, in other words a node that may
contain child nodes. Otherwise return `False` which indicates that several
other methods such as [hou.Node.createNode](Node.html#createNode) will raise
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if they are called.

Return True if this node is a network, in other words a node that may
contain child nodes.

`isEditable()` → `bool`

If this node is not an HDA and not inside an HDA, this method returns True.

If this node is an HDA node, returns True if the node is unlocked,
False if it is locked (this is equivalent to
`not node.matchesCurrentDefinition()`).

If this node is inside a locked HDA node, this method returns True if
this node is or is inside an editable subnet within the locked HDA.
Otherwise it returns False.

This method reflects the ability of certain types of modifications to be
made to the children of this node. These modifications, such as wiring
nodes together, or setting flags are edits to the child nodes which also
affect the behavior of the parent or surrounding nodes. For example, to
determine if a node can have its display flag turned on, you would test
`node.parent().isEditable()`. For modifications to a node that are purely
internal to the node itself, such as modifying a parameter value, you
should test if `node.isEditableInsideLockedHDA()`.

If this node is not an HDA and not inside an HDA, this method returns True.

`children()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a list of nodes that are children of this node. Using the file
system analogy, a node’s children are like the contents of a
folder/directory.

To find the number of children nodes, use `len(node.children())`.

The order of the children in the result is the same as the user defined
ordering in Houdini. To see this order, switch the network view pane
into list mode, and ensure that the list order is set to **user defined**.
To reorder nodes, drag and drop them in the list.

```
def pc(node):
    '''Print the names of the children of a particular node.  This function
       can be handy when working interactively in the Python shell.'''
    for child in node.children():
        print child.name()

def ls():
    '''Print the names of the nodes under the current node.'''
    pc(hou.pwd())
```

The following expression evaluates to a list of children of a particular
node type:

```
[c for c in node.children() if c.type() == node_type]
```

Return a list of nodes that are children of this node.

`allItems()` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Return a tuple containing all the children of this node.
Unlike `children`, this method will also return
[hou.NetworkBox](NetworkBox.html "Represents a network box."), [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."),
[hou.StickyNote](StickyNote.html "Represents a sticky note."), and [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") objects.

Return a tuple containing all the children of this node.

`allSubChildren(top_down=True, recurse_in_locked_nodes=True, sync_delayed_definition=False)` → tuple of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Recursively return all sub children of this node. For example,
`hou.node("/").allSubChildren()` will return all the nodes in the hip
file.

top\_down

If True, this function will do a top-down traversal, placing a node
in the returned tuple before its children. If False, it will do
a bottom-up traversal, placing children before their parents.

recurse\_in\_locked\_nodes

If True, the function will recurse inside locked child nodes
(child nodes for which the `isEditable()` method returns `False`)
and include children of the locked child nodes in the returned tuple.

If False, the function will not recurse inside locked children nodes,
and children of the locked child nodes will not be included in the
returned tuple. (The locked child nodes, however, will be included.)

For example if ‹recurse\_in\_locked\_nodes› is `True` and
`hou.node("/obj/geo1")` contains a Platonic Solids node (a locked node),
then the tuple returned by `hou.node("/obj").allSubChildren()`
will include the Platonic Solids node and its child nodes. If
‹recurse\_in\_locked\_nodes› is `False`, the returned tuple will
contain the Platonic Solids node, but not its child nodes.

sync\_delayed\_definition

The contents of nodes may some times not be loaded until the
node is evaluated. To avoid expanding all nodes unnecessarily,
by default these are left un-expanded so the contents will
not be returned. Setting ‹sync\_delayed\_definition› to `True`
will recursively sync all children, fully instantiating the
entire network, and returning all the synced nodes.

Note that a tuple is returned, not a generator. This means that it is
safe to delete or create nodes while looping through the return value.

The following function deletes all children of a particular type that
appear anywhere inside a given node:

```
def removeSubChildrenOfType(node, node_type):
    '''Recursively delete all children of a particular type.'''
    for child in node.allSubChildren():
        if child.type() == node_type:
            child.destroy()
```

This code, for example, removes all the visibility SOPs anywhere under /obj:

```
>>> removeSubChildrenOfType(hou.node("/obj"), hou.sopNodeTypeCategory().nodeTypes()['visibility'])
```

Recursively return all sub children of this node.

`allSubItems(top_down=True, recurse_in_locked_nodes=True, sync_delayed_definition=False)` → tuple of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Recursively return all sub items (nodes, network boxes, sticky notes, etc.)
in this node. For example, `hou.node("/").allSubItems()` will return all
the node network items in the hip file.

Refer to [hou.Node.allSubChildren](Node.html#allSubChildren) for more information on the method
parameters.

Recursively return all sub items (nodes, network boxes, sticky notes, etc.)
in this node.

`allNodes()` → generator of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Recursively return a sequence of all nodes contained in this node including
this node. This method differs from [hou.Node.allSubChildren](Node.html#allSubChildren) in the
following ways:

- It includes this node in the returned sequence.
- It does not guarantee a top-down or bottom-up traversal order.
- The method is a generator and does not return a tuple so it is not safe
  to create or delete nodes while looping through the return value.

Here is an example of printing out the paths for all nodes under /obj:

```
root_node = hou.node("/obj")
for node in root_node.allNodes():
    print node.path()
```

Recursively return a sequence of all nodes contained in this node including
this node.

`glob(pattern, ignore_case=False)` → tuple of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of children nodes name matches the pattern.

The pattern may contain multiple pieces, separated by spaces. An asterisk
(`*`) in a pattern piece will match any character. By default, Houdini
will add the nodes from each pattern piece to those already matched.
However, if the pattern piece begins with a caret (`^`), Houdini will
remove the matches for that piece from the result.

By default the pattern match is case-sensitive. Set `ignore_case` to
True for case-insensitive pattern matching. Note that case insensitivity
only applies when matching node names. It does not apply when matching
group, network box or bundle names.

This method returns an empty tuple if you pass in an empty pattern.

```
>>> obj = hou.node("/obj")
>>> obj.createNode("geo", "geo1")
<hou.ObjNode of type geo at /obj/geo1>
>>> obj.createNode("geo", "geo2")
<hou.ObjNode of type geo at /obj/geo2>
>>> obj.createNode("geo", "grid")
<hou.ObjNode of type geo at /obj/grid>
>>> obj.createNode("geo", "garbage")
<hou.ObjNode of type geo at /obj/garbage>
>>> obj.createNode("geo", "box")
<hou.ObjNode of type geo at /obj/box>

>>> def names(nodes):
... return [node.name() for node in nodes]

>>> names(obj.glob("g*"))
['geo1', 'geo2', 'grid', 'garbage']
>>> names(obj.glob("ge* ga*"))
['geo1', 'geo2', 'garbage']
>>> names(obj.glob("g* ^ga*"))
['geo1', 'geo2', 'grid']
```

See also [hou.Node.recursiveGlob](Node.html#recursiveGlob).

Return a tuple of children nodes name matches the pattern.

`recursiveGlob(pattern, filter=hou.nodeTypeFilter.NoFilter, include_subnets=True)` → tuple of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Like [hou.Node.glob](Node.html#glob), return a tuple of children nodes whose name
matches the pattern. However, any matching child will have all its children
added, recursively. As well, the result may be filtered by node type.

Houdini first matches children nodes against the pattern, then recursively
adds the subchildren of matching children, and then applies the filter.

`pattern`

Child node names will be matched against this string pattern.
See [hou.Node.glob](Node.html#glob) and [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for information about the pattern syntax.
Note that if a child node matches the pattern and `include_subnets` is `True`, all of its subchildren will be added to the result (subject to filtering), regardless of the pattern.

`filter`

A [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enumeration value to limit matched nodes
to a particular type (e.g. object nodes, geometry object nodes,
surface shader SHOPs, etc.).

`include_subnets`

Specifies whether the children of a matching node will also be returned, regardless of the pattern.

The pattern and filter behavior is very similar to that used by node
bundles in Houdini. See [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the pattern is invalid.

Like hou.Node.glob, return a tuple of children nodes whose name
matches the pattern.

`createNode(node_type_name, node_name=None, run_init_scripts=True, load_contents=True, exact_type_name=False, force_valid_node_name=False)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Create a new node of type `node_type_name` as a child of this node.

`node_name`

The name of the new node. If not specified, Houdini appends a number
to the node type name, incrementing that number until a unique node
name is found. If you specify a name and a node already exists with
that name, Houdini will append a number to create a unique name.

`run_init_scripts`

If True, the initialization script associated with the node type will
be run on the new node.

`load_contents`

If True, any subnet contents will be loaded for custom subnet
operators.

`exact_type_name`

If True, the node’s type name will be exactly as specified in the
`node_type_name`. Otherwise, a preferred operator type that matches
the given `node_type_name` may be used. For example, the given “hda”
may match a newer version “hda::2.0”, or if there are two available
operators “namespaceA::hda” and “namespaceB::hda”, and the “namespaceB”
has precedence, then the created node will be of type “namespaceB::hda”.

`force_valid_node_name`

If True, then create a new node with a valid name even if
`node_name` is invalid. For example, if `node_name` is
=foo bar=, then the new node name becomes =foo\_bar=. If
`force_valid_node_name` is False and `node_name` is invalid,
then raise a [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the given node name is invalid and
`force_valid_node_name` is False.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot contain children.
Raises [hou.PermissionError](PermissionError.html) if this node is inside a locked asset.

```
>>> obj = hou.node("/obj")

# Let Houdini choose a name based on the node type name.
>>> obj.createNode("geo")
<hou.ObjNode of type geo at /obj/geo1>

# Let Houdini choose a unique name.
>>> obj.createNode("geo")
<hou.ObjNode of type geo at /obj/geo2>

# Give the node a specific name.
>>> obj.createNode("geo", "foo")
<hou.ObjNode of type geo at /obj/foo>

# Let Houdini create a unique name from our suggested name.  Also, don't
# run the geometry object init scripts so the contents are empty.
>>> obj.createNode("geo", "geo1", run_init_scripts=False)
<hou.ObjNode of type geo at /obj/geo3>
>>> obj.node("geo1").children()
(<hou.SopNode of type file at /obj/geo1/file1>,)
>>> obj.node("geo3").children()
()
```

Create a new node of type node\_type\_name as a child of this node.

`destroy(disable_safety_checks=False)`

Delete this node.

If you call methods on a Node instance after it has been destroyed, Houdini
will raise [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.").

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you try to delete a node inside a
locked asset.

When `disable_safety_checks` is `True`, this disables safety checks that
might otherwise crash Houdini when this method is called while nodes are
cooking.

Delete this node.

`copyItems(items, channel_reference_originals = False, relative_references = True, connect_outputs_to_multi_inputs = True)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Create copies of all specified items in this network. The items do not
need to be children of this network, but all items must be contained in
the same parent network.

If `channel_reference_originals` is True, the parameters of all new nodes
are set to channel reference the original nodes. If a copied node is a
sub-network, only the top level node establishes channel references to the
original. Child nodes inside the sub-network will be simple copies of the
original child nodes. The `relative_references` parameter controls whether
the channel references use relative or absolute paths to the source nodes.

If `connect_outputs_to_multi_inputs` is True, and any items being copied
have outputs connected to a multi-input node (like a Merge), then the new
item copies will also be connected to the multi-input node. Normally
copied nodes do not have any outputs to nodes outside the copied set.

Returns a `tuple` of all the new network items.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot contain children.
Raises [hou.PermissionError](PermissionError.html) if this node is inside a locked asset.

Create copies of all specified items in this network.

`deleteItems(items, disable_safety_checks=False)`

Destroys all the items in the provided tuple of
[hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects. This is significantly more efficient
than looping over the items and calling `destroy()` on each one. It also
safely handles cases where one object may not be allowed to be deleted
unless another object is also deleted.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if one or more of the provided items is
not a child of this node.
Raises [hou.PermissionError](PermissionError.html) if this node is or is inside a locked
digital asset.

When `disable_safety_checks` is `True`, this disables safety checks that
might otherwise crash Houdini when this method is called while nodes are
cooking.

Destroys all the items in the provided tuple of
hou.NetworkMovableItem objects.

`canCreateDigitalAsset()` → bool

Return `True` if a digital asset can be created from this node (for example, whether [hou.OpNode.createDigitalAsset](OpNode.html#createDigitalAsset) can succeed).

Return True if a digital asset can be created from this node (for example, whether hou.OpNode.createDigitalAsset can succeed).

`isCurrent()` → `bool`

Return a boolean to indicate of the node is the last selected node in its
network.

Each network (i.e. node containing children) stores its own list of
selected nodes, and the last selected node has special meaning. For
example, it is the node displayed in unpinned parameter panes.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.") to get a tuple of all the selected nodes
in all networks in Houdini. The last node in this list also has special
meaning in Houdini, and corresponds to the global current node.

Return a boolean to indicate of the node is the last selected node in its
network.

`setCurrent(on, clear_all_selected=False)`

Set or unset this node as the last selected one.

Each network (i.e. node containing children) stores its own list of
selected nodes, and the last selected node has special meaning. For
example, it is the node displayed in unpinned parameter panes.

If `on` is True, this node will become the last selected node. If it
is False and this node was the last selected one, it will be unselected
and the second-last selected node will become the last selected node.

If `clear_all_selected` is true, Houdini will unselect every node in
this network before performing the operation.

See also [hou.Node.setSelected](Node.html#setSelected) and [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Set or unset this node as the last selected one.

`selectedChildren(include_hidden=False, include_hidden_support_nodes=False)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple containing the children of this node that are selected.
Note that the last selected node has special meaning, and can also be
retrieved with [hou.Node.isCurrent](Node.html#isCurrent).

`include_hidden`

If False, hidden nodes are not included in the result, even if they
are selected.

`include_hidden_support_nodes`

If True, include in the returned tuple any hidden nodes that exist
solely to support nodes that are actually selected. This specifically
refers to VOP Parameter nodes, but may include other support nodes
as well.

The following example will print the names of all selected objects in
`/obj`:

```
for n in hou.node("/obj").selectedChildren():
    print n.name()
```

To find the total number of selected children nodes, use
`len(node.selectedChildren())`.

Return a tuple containing the children of this node that are selected.

`selectedItems(include_hidden=False, include_hidden_support_nodes=False)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Return a tuple containing the children of this node that are selected.
Unlike `selectedChildren`, this method will also return any selected
[hou.NetworkBox](NetworkBox.html "Represents a network box."), [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."),
[hou.StickyNote](StickyNote.html "Represents a sticky note."), and [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") objects.

`include_hidden`

If False, hidden nodes are not included in the result, even if they
are selected. Other network item types cannot be hidden, and so are
unaffected by the value of this parameter.

`include_hidden_support_nodes`

If True, include in the returned tuple any hidden nodes that exist
solely to support nodes that are actually selected. This specifically
refers to VOP Parameter nodes, but may include other support nodes
as well.

The following example will print the positions of all selected items in
`/obj`:

```
for n in hou.node("/obj").selectedItems():
    print n.position()
```

Return a tuple containing the children of this node that are selected.

`numItems(item_type=None, selected_only=False, include_hidden=False)` → `int`

Return the number of children of this node that are selected and are of
the type specified by `item_type`.

`item_type`

If `None`, the total number of selected items of any type is returned.
If a [hou.networkItemType](networkItemType.html "<Summary>") value is provided, the number of
selected items of that type is returned.

`selected_only`

If `True`, only selected items are counted.

`include_hidden`

If `False`, hidden nodes are not included in the result, even if they
are selected. Other network item types cannot be hidden, and so are
unaffected by the value of this parameter.

Return the number of children of this node that are selected and are of
the type specified by item\_type.

`type()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return the [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") object for this node.

For example, all camera node instances share the same node type.

Return the hou.NodeType object for this node.

`childTypeCategory()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Return the [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") corresponding to the children of
this node. For example, if this node is a geometry object, the children
are SOPs. If it is an object subnet, the children are objects.

Return the hou.NodeTypeCategory corresponding to the children of
this node.

`inputs()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of the nodes connected to this node’s inputs. If an input
is connected to a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), the node connected to the
corresponding input on the parent subnet is returned. In other words the
presence of the indirect input is hidden. This means the resulting nodes
may not all be siblings of the calling node.

If a particular input is not connected (or is connected to an indirect
input and the corresponding subnet parent input is not connected), a
`None` value is placed in the tuple at that location.

Return a tuple of the nodes connected to this node’s inputs.

`input(inputidx)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node connected to specified input of this node.
If an input is connected to a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), the node
connected to the corresponding input on the parent subnet is returned. In
other words the presence of the indirect input is hidden. This means the
resulting nodes may not all be siblings of the calling node.

If the input is not connected (or is connected to an indirect
input and the corresponding subnet parent input is not connected), a
`None` value is returned.

Return the node connected to specified input of this node.

`inputFollowingOutputs(inputidx)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node connected to specified input of this node.
If an input is connected to a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), the node
connected to the corresponding input on the parent subnet is returned. In
other words the presence of the indirect input is hidden. This means the
resulting nodes may not all be siblings of the calling node.

In addition, if the input is connected to a non-primary output in SOPs,
the returned node will be the node inside of the SOP network rather
than the subnet itself. This can be used for code that doesn’t
understand multiple outputs as it will attempt to resolve the
node whose first output matches the input of this node.

If the input is not connected (or is connected to an indirect
input and the corresponding subnet parent input is not connected), a
`None` value is returned.

Return the node connected to specified input of this node.

`outputs()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of the nodes connected to this node’s outputs.

This method is a shortcut for `[connection.outputNode() for connection in
self.outputConnections()]`.

Return a tuple of the nodes connected to this node’s outputs.

`inputConnections()` → `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Returns a tuple of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") objects for the connections
coming into the top of this node. The tuple will have a length equal to
the number of connections coming into the node. Returns an empty tuple
if nothing is connected to this node.

To get a list of the connected nodes themselves, use [hou.Node.inputs](Node.html#inputs).
To get a list of all possible connection sites (whether or not anything
is connected to them), use [hou.Node.inputConnectors](Node.html#inputConnectors).

```
>>> cookie = hou.node("/obj").createNode("geo").createNode("cookie")
>>> cookie.setInput(1, cookie.parent().createNode("box"))
>>> cookie.inputConnections()
(<hou.NodeConnection from grid1 output 0 to cookie input 1>,)
>>> cookie.inputConnectors()
((), (<hou.NodeConnection from grid1 output 0 to cookie input 1>,))
```

See also [hou.Node.inputConnectors](Node.html#inputConnectors).

Returns a tuple of hou.NodeConnection objects for the connections
coming into the top of this node.

`outputConnections()` → `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Return a tuple of NodeConnection objects for the connections going out of
the bottom of this node. If nothing is wired into the output of this
node, return an empty tuple.

To get a list of the connected nodes themselves, use
[hou.Node.outputs](Node.html#outputs).

Note that this method is a shortcut for: `reduce(lambda a, b: a+b,
self.outputConnectors(), ())`. Since most nodes have only one output
connector, though, this method is usually equivalent to
`self.outputConnectors()[0]`.

```
>>> box = hou.node("/obj").createNode("geo").createNode("box")
>>> box.parent().createNode("xform").setFirstInput(box)
>>> box.parent().createNode("subdivide").setFirstInput(box)
>>> box.outputConnections()
(<hou.NodeConnection from box1 output 0 to xform1 output 0>, <hou.NodeConnection from box1 output 0 to subdivide1 input 0>)
```

See also [hou.node.outputConnectors](node.html#outputConnectors).

Return a tuple of NodeConnection objects for the connections going out of
the bottom of this node.

`inputConnectors()` → `tuple` of `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Return a tuple of tuples of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") objects. The length
of the result tuple is equal to the maximum number of inputs that can be
connected to this node. Each subtuple contains exactly one node
connection if something is wired into the connector; otherwise it is the
empty tuple.

See also [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") and [hou.Node.inputConnections](Node.html#inputConnections).

Return a tuple of tuples of hou.NodeConnection objects.

`outputConnectors()` → `tuple` of `tuple` of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")

Return a tuple of tuples of [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") objects. The length
of the result tuple is equal to the number of output connectors on this
node. Each subtuple contains all the connections going out of that
connector, and is empty if nothing is wired to that connector.

```
>>> split = hou.node("/obj").createNode("dopnet").createNode("split")
>>> split.parent().createNode("rbdsolver").setFirstInput(split)
>>> split.parent().createNode("gravity").setFirstInput(split, 1)
>>> split.parent().createNode("merge").setFirstInput(split, 1)
>>> split.outputConnectors()
((<hou.NodeConnection from split1 output 0 to rbdsolver1 input 0>,), (<hou.NodeConnection from split1 output 1 to gravity2 input 0>, <hou.NodeConnection from split1 output 1 to merge1 input 0>), (), ())
```

See also [hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.") and [hou.Node.outputConnections](Node.html#outputConnections).

Return a tuple of tuples of hou.NodeConnection objects.

`indirectInputs()` → `tuple` of [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.")

Return the hou.SubnetIndirectInput objects of a subnet.

Raises [hou.InvalidNodeType](InvalidNodeType.html "Raised if you try to call a method on a Node that doesn’t support it.") if this node is not a subnetwork.

Return the hou.SubnetIndirectInput objects of a subnet.

`subnetOutputs()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the child output nodes of a subnetwork.

Certain networks, such as SOPs, have special Output nodes to override
the canonical Display or Render nodes and allow multiple outputs.
If any output nodes are present, this returns a list of those
nodes. If no output nodes are present, either the display or
render node is returned depending on if the target of cooking
is the display or an output driver. If the node has no children,
an empty list is returned.

Return the child output nodes of a subnetwork.

`inputAncestors(include_ref_inputs=True, follow_subnets=False, only_used_inputs=False)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of all input ancestors of this node. If include\_ref\_inputs
is False, then reference inputs are not traversed. If follow\_subnets is
True, then instead of treating subnetwork nodes as a single node, we also
traverse its children starting with its display node. If only\_used\_inputs
is True, we only traverse nodes that were involved in the last cook.

See also the `inputs()` method.

Return a tuple of all input ancestors of this node.

`inputIndex(input_name)`

Obtains an index of a node input that has the given name.

For the node categories that use input names, it returns the index
of the input with the given name. For VOP nodes, the name may also be
a node parameter name that has a corresponding input.

Obtains an index of a node input that has the given name.

`outputIndex(output_name)`

Obtains an index of a node output that has the given name.

For the node categories that use input names, it returns the index
of the output with the given name.

Obtains an index of a node output that has the given name.

`setInput(input_index, item_to_become_input, output_index=0)`

If `item_to_become_input` is not None, connect the output connector of
another node to an input connector of this node. Otherwise, disconnect
anything connected to the input connector.

input\_index

The index of this node’s input connector.

item\_to\_become\_input

If `None` this method disconnects everything from the input connector.
If a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."), this method
connects its output to this node’s input connector.

output\_index

The index of the other node’s output connector.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if `output_index` is invalid. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `item_to_become_input` is not in the same
network as this node. Raises [hou.PermissionError](PermissionError.html) if the node is
inside a locked asset.

If item\_to\_become\_input is not None, connect the output connector of
another node to an input connector of this node.

`setNamedInput(input_name, item_to_become_input, output_name_or_index)`

Connects an input on this node, specified by input\_name, to an output on
the item\_to\_become\_input, specified by either an output name or an
an output index.

Connects an input on this node, specified by input\_name, to an output on
the item\_to\_become\_input, specified by either an output name or an
an output index.

`setFirstInput(item_to_become_input, output_index=0)`

A shortcut for `self.setInput(0, item_to_become_input)`. See
[hou.Node.setInput](Node.html#setInput) for more information.

A shortcut for self.setInput(0, item\_to\_become\_input).

`setNextInput(item_to_become_input, output_index=0, unordered_only=False)`

Connect the output connector from another node into the first unconnected
input connector or a multi-input connector of this node. If a node has
some ordered inputs followed by a multi-input connector, the
`unordered_only` parameter can be used to force the input to connect to
the unordered multi-input connection instead of any of the ordered input
which may not be connected.

This method is roughly equivalent to:

```
for input_index, connectors in enumerate(self.inputConnectors()):
    if len(connectors) == 0:
        self.setInput(input_index, item_to_become_input, output_index)
    raise hou.InvalidInput("All inputs are connected")
```

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if all inputs are connected. See
[hou.Node.setInput](Node.html#setInput) for more information.

Connect the output connector from another node into the first unconnected
input connector or a multi-input connector of this node.

`insertInput(input_index, item_to_become_input, output_index=0)`

Insert an input wire. In other words, for each input connector after
input\_index, shift the contents of that input connector to the next
one, and then call [hou.Node.setInput](Node.html#setInput). See [hou.Node.setInput](Node.html#setInput)
for the meanings of the parameters.

Insert an input wire.

`numOrderedInputs()` → `int`

Some nodes can have a small number of dedicated inputs with specific
meanings, followed by an arbitrary number of additional inputs, where
gaps are not permitted between the inputs (these are referred to as
unordered inputs). This is common in DOP nodes such as the
[![](../../icons/DOP/multisolver.svg)Multiple Solver DOP](../../nodes/dop/multisolver.html). This function returns the
number of dedicated (or ordered) inputs that occur before the unordered
inputs begin. This function will only return non-zero values if the
[hou.NodeType.hasUnorderedInputs](NodeType.html#hasUnorderedInputs) function for this node’s
[hou.Node.type](Node.html#type) object returns `True`.

Some nodes can have a small number of dedicated inputs with specific
meanings, followed by an arbitrary number of additional inputs, where
gaps are not permitted between the inputs (these are referred to as
unordered inputs).

`createInputNode(input_index, node_type_name, node_name=None, run_init_scripts=True, load_contents=True, bool exact_type_name=False)`

Create a new node and connect it to one of this node’s inputs. Return the
new node.

input\_index

The index of this node’s input connector.

node\_type\_name

The name of the type of node to create. See the
[createNode](Node.html#createNode) method for more information.

node\_name

See the [createNode](Node.html#createNode) method for more
information.

run\_init\_scripts

See the [createNode](Node.html#createNode) method for more
information.

load\_contents

See the [createNode](Node.html#createNode) method for more
information.

exact\_type\_name

See the [createNode](Node.html#createNode) method for more
information.

See also the [createOutputNode](Node.html#createOutputNode) method.

Create a new node and connect it to one of this node’s inputs.

`createOutputNode(node_type_name, node_name=None, run_init_scripts=True, load_contents=True, bool exact_type_name=False)`

Create a new node and connect its first input to this node’s (first) output.
Return the new node.

See the [createNode](Node.html#createNode) method for more information
on the parameters.

See also the [createInputNode](Node.html#createInputNode) method.

Create a new node and connect its first input to this node’s (first) output.

`inputNames()` → tuple of `str`

Returns a tuple of all input names for this node. Names for input
connectors that are hidden are also included.

Returns a tuple of all input names for this node.

`inputLabels()` → tuple of `str`

Returns a tuple of all input labels for this node. Labels for input
connectors that are hidden are also included.

Returns a tuple of all input labels for this node.

`outputNames()` → tuple of `str`

Returns a tuple of all output names for this node.

Returns a tuple of all output names for this node.

`outputLabels()` → tuple of `str`

Returns a tuple of all output labels for this node.

Returns a tuple of all output labels for this node.

`editableInputStrings(input_index)` → `dict` of `str` to `str`

Return a dictionary of the string key/value pairs associated with the
specified input index. The purpose of these strings may vary from one
node type to another.

This method will raise an exception if the node type does not use this
feature. Use [hasEditableInputData](NodeType.html#hasEditableInputData)
to determine if a node type supports editable input data.

Return a dictionary of the string key/value pairs associated with the
specified input index.

`editableInputString(input_index, key)` → `str`

Return the string associated with the specified input index and key.
The purpose of this string may vary from one node type to another.

This method will raise an exception if the node type does not use this
feature. Use [hasEditableInputData](NodeType.html#hasEditableInputData)
to determine if a node type supports editable input data.

Return the string associated with the specified input index and key.

`setEditableInputString(input_index, key, value)`

Sets a string value associated with the specified input index and key.
The purpose of this string may vary from one node type to another.

This method will raise an exception if the node type does not use this
feature. Use [hasEditableInputData](NodeType.html#hasEditableInputData)
to determine if a node type supports editable input data.

Sets a string value associated with the specified input index and key.

`isSubNetwork()` → `bool`

Return True if the node is a sub-network and False otherwise.

Return True if the node is a sub-network and False otherwise.

`collapseIntoSubnet(child_nodes, subnet_name=None, subnet_type=None)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Given a sequence of children nodes of this node, collapse them into a
subnetwork. In other words, create a subnet inside this node’s network
and move the specified children of this network inside that subnet.

child\_nodes

The children nodes of this node that will go in the new subnet.

subnet\_name

The name for the new subnet node, or None if you want Houdini to
automatically choose a name.

subnet\_type

The type for the new subnet node, or None if you want Houdini to
automatically choose a primary subnetwork type, which is recommended.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a node inside `child_nodes` is not
a child of this network, or if `child_nodes` is an empty sequence.

This example function takes a single node and replaces it with a subnet,
moving the node into the subnet..

```
def collapseSingleNodeIntoSubnet(node, subnet_name=None):
    node.parent().collapseIntoSubnet((node,), subnet_name=None)
```

Given a sequence of children nodes of this node, collapse them into a
subnetwork.

`extractAndDelete()` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Move the children of this subnet node to become siblings of this node, and
then delete this node. The method is the opposite of
`collapseIntoSubnet()`. Returns a tuple containing all extracted items.

Raises [hou.InvalidNodeType](InvalidNodeType.html "Raised if you try to call a method on a Node that doesn’t support it.") if this node is not a subnetwork.

Move the children of this subnet node to become siblings of this node, and
then delete this node.

`comment()` → `str`

Return the node’s comment string.

Return the node’s comment string.

`setComment(comment)`

Sets the comment associated with this node.
See also `appendComment()`.

Sets the comment associated with this node.

`appendComment(comment)`

Appends the given text to the comment associated with this node.

Appends the given text to the comment associated with this node.

`isDisplayDescriptiveNameFlagSet()` → `bool`

Return a boolean to indicate of the node should display its
descriptive name in the network editor.

Return a boolean to indicate of the node should display its
descriptive name in the network editor.

`setDisplayDescriptiveNameFlag(on)`

Set or unset whether this node should display its descriptive
name in the network editor.

Set or unset whether this node should display its descriptive
name in the network editor.

`creator()` → Node

Returns the first parent of different type from this node. For simple
networks this will be the same as parent(), but if the parent is
the same node type, eg, both are SOPs, the process is repeated until
a different type is found. This is useful for finding the container
node, for example, the Object that a SOP is in, without having to
worry about nested SOP networks. Note that SOPs do not always have
Objects as parents, however!

Returns the first parent of different type from this node.

`moveToGoodPosition(relative_to_inputs=True, move_inputs=True, move_outputs=True, move_unconnected=True)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Moves a node to a well-spaced position near its inputs or outputs and
returns the new position of the node.

Moves a node to a well-spaced position near its inputs or outputs and
returns the new position of the node.

`layoutChildren(items=(), horizontal_spacing=-1.0, vertical_spacing=-1.0)`

Automatically position all or some children of this node in the network
editor.

items

A sequence of child [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects to position.
This may include nodes, dots, and/or subnet inputs. If this sequence
is empty, this method will reposition all child items of this node.

horizontal\_spacing

A fraction of the width and height of a tile that affects the space
between nodes with common inputs. If this parameter is -1, Houdini
uses the default spacing.

vertical\_spacing

A fraction of the width and height of a tile that affects the space
between a node and its output nodes. If this parameter is -1, Houdini
uses the default spacing.

Automatically position all or some children of this node in the network
editor.

`isHidden()`

Return whether the node is hidden in the network editor. Note that Houdini
also uses the term “exposed” to refer to nodes that are not hidden.

If a visible node is connected to a hidden node, the network editor will
display dashed lines for the wire going from the visible node to the hidden
node.

See also [hou.Node.hide](Node.html#hide).

Return whether the node is hidden in the network editor.

`hide(on)`

Hide or show a node in the network editor. See [hou.Node.isHidden](Node.html#isHidden)
for more information about hidden nodes.

Hide or show a node in the network editor.

`errors()` → `tuple` of `str`

Return the text of any errors from the last cook of this node,
or an empty tuple if there were no errors.

Return the text of any errors from the last cook of this node,
or an empty tuple if there were no errors.

`warnings()` → `tuple` of `str`

Return the text of any warnings from the last cook of this node,
or an empty tuple if there were no warnings.

Return the text of any warnings from the last cook of this node,
or an empty tuple if there were no warnings.

`messages()` → `tuple` of `str`

Return the text of any messages from the last cook of this node,
or an empty tuple if there were no messages.

Return the text of any messages from the last cook of this node,
or an empty tuple if there were no messages.

`networkBoxes()` → tuple of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a list of the network boxes inside this node.

Return a list of the network boxes inside this node.

`iterNetworkBoxes()` → generator of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a generator that iterates through all the network boxes inside this
node.

Return a generator that iterates through all the network boxes inside this
node.

`findNetworkBox(name)` → [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a network box with the given name inside this node, or `None` if
no network box with the given name exists.

Return a network box with the given name inside this node, or None if
no network box with the given name exists.

`findNetworkBoxes(pattern)` → `tuple` of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Return a list of network boxes inside this node whose names match a
pattern.

Return a list of network boxes inside this node whose names match a
pattern.

`createNetworkBox(name=None)` → [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Creates a network box inside this network. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.")
if this node is not a network.

If you don’t specify a `name`, Houdini gives the box a default name.

Network box names are not displayed in the network editor pane. Instead, a
“comment” can be specified with the [hou.NetworkBox.setComment](NetworkBox.html#setComment)
method, and this comment will appear in the title bar of the network box.

Creates a network box inside this network.

`copyNetworkBox(network_box_to_copy, new_name=None, channel_reference_original=False)` → [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Copies a network box and returns the copy.

If `new_name` is given, the network box will be copied to a new network box
named new\_name (a different name will be generated if there is already a
network box with that name).

If `channel_reference_original` is `True`, all operators created by the copy
will have their animatable parameters set to reference the original
operators.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node is not a network or if the
node child type does not match the network box’s node type.

Copies a network box and returns the copy.

`stickyNotes()` → tuple of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a list of the sticky notes inside this node.

Return a list of the sticky notes inside this node.

`iterStickyNotes()` → generator of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a generator that iterates through all the sticky notes inside this
node.

Return a generator that iterates through all the sticky notes inside this
node.

`findStickyNote(name)` → [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a sticky note with the given name inside this node, or `None` if
no sticky note with the given name exists.

Return a sticky note with the given name inside this node, or None if
no sticky note with the given name exists.

`findStickyNotes(pattern)` → `tuple` of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Return a list of sticky notes inside this node whose names match a
pattern.

Return a list of sticky notes inside this node whose names match a
pattern.

`createStickyNote(name=None)` → [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Creates a sticky note inside this network. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.")
if this node is not a network.

If you don’t specify a `name`, Houdini gives the note a default name.

Creates a sticky note inside this network.

`copyStickyNote(network_box_to_copy, new_name=None)` → [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Copies a sticky note and returns the copy.

If `new_name` is given, the sticky note will be copied to a new sticky note
named new\_name (a different name will be generated if there is already a
sticky note with that name).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node is not a network or if the
node child type does not match the sticky note’s node type.

Copies a sticky note and returns the copy.

`createNetworkDot()` → [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.")

Creates a network dot inside this network. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.")
if this node is not a network.

Creates a network dot inside this network.

`networkDots()` → `tuple` of [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.")

Returns a tuple of all dots in this network.

Returns a tuple of all dots in this network.

`copyItemsToClipboard(items)`

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save them to the clipboard so they can be pasted into this or another
network.

items

A sequence of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")s that are children of this
node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the nodes or network boxes
are node children of this node.
Raises [hou.PermissionError](PermissionError.html) if you do not have permission to read
the contents of this node.

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save them to the clipboard so they can be pasted into this or another
network.

`pasteItemsFromClipboard(position = None)`

Load the contents of a file saved with [hou.Node.copyItemsToClipboard](Node.html#copyItemsToClipboard)
into the contents of this node. If the `position` parameter is given as a
tuple of two float values (or equivalent, like a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")), the
pasted items are moved such that they are centered around the provided
position.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node is not a network, or if
there are errors loading the items from the clipboard. Raises
[hou.PermissionError](PermissionError.html) if this node is a locked instance of a
digital asset.

Load the contents of a file saved with hou.Node.copyItemsToClipboard
into the contents of this node.

`__eq__(node)` → `bool`

Implements `==` between `Node` objects.

For example, hou.root() == hou.node(“/”) will return `True`.

There can be multiple Python `Node` objects for the same Houdini node.
Two identical calls to `hou.node()` will return different Python `Node`
objects, with each representing the same Houdini node. Comparing these nodes
using `==` (which calls `__eq__`) will return `True`, while comparing them
using `is` (the object identity test) will return `False`.

Implements == between Node objects.

`__ne__(node)` → `bool`

Implements `!=` between `Node` objects. See `__eq__()`.

Implements != between Node objects.

`setUserData(name, value)`

Add/set a named string on this node instance.

`name`

A unique name (key) for the user-defined data. By using different
names, you can attach multiple pieces of user-defined data to a node.

`value`

The string to store.

This name/value pair is stored with the hip file and is included in the
output from [opscript](../../commands/opscript.html "Prints the commands necessary to recreate an operator.") and [hou.Node.asCode](Node.html#asCode).

The following example illustrates how to set, access, and delete
user-defined data:

```
>>> n = hou.node("/obj").createNode("geo")
>>> n.setUserData("my data", "my data value")
>>> n.userData("my data")
'my data value'
>>> n.userDataDict()
{'my data': 'my data value'}
>>> n.destroyUserData("my data")
>>> n.userDataDict()
{}
>>> print n.userData("my data")
None
```

See [per-node user-defined data](../nodeuserdata.html "You can use HOM to store and retrieve arbitrary data on individual nodes.") for more information
and examples.

Tip

If you prefix a user data key with `nodeinfo_`, the key (without the prefix) and the value will be shown as a custom field in the [node info popup window](../../network/nodes.html#info).

Add/set a named string on this node instance.

`userDataDict()` → `dict` of `str` to `str`

Return a dictionary containing all the user-defined name/string pairs
for this node.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

Return a dictionary containing all the user-defined name/string pairs
for this node.

`userData(name)` → `str` or `None`

Return the user-defined data with this name, or `None` if no data with this
name exists.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

This method can be implemented as follows:

```
def userData(self, name):
    return self.userDataDict().get(name)
```

Return the user-defined data with this name, or None if no data with this
name exists.

`destroyUserData(name, must_exist=True)`

Remove the user-defined data with this name.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no user data with this name exists
and must\_exist is True.

Remove the user-defined data with this name.

`clearUserDataDict()`

Remove all user-defined data.

See [hou.Node.setUserData](Node.html#setUserData) for more information.

Remove all user-defined data.

`isFlagReadable(flag)` → `bool`

Return True if the specified flag is readable and False otherwise.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Return True if the specified flag is readable and False otherwise.

`isFlagWritable(flag)` → `bool`

Return True if the specified flag is writable and False otherwise.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Return True if the specified flag is writable and False otherwise.

`isGenericFlagSet(flag)` → `bool`

Returns the value of the specific flag.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Returns the value of the specific flag.

`setGenericFlag(flag, value)`

Sets the value of the specified flag based on the `bool` `value` argument.

`flag` must be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") value.

Sets the value of the specified flag based on the bool value argument.

## Methods from [hou.OpNode](OpNode.html) 

`createOrMoveVisualizer(output_index)`

Creates a node for visualizing the data from a particular output of this
node. If a visualizer node already exists in the current network, it is
moved and connected to the specified `output_index`. This method is only
implemented for SOP and VOP nodes. Other node types do nothing when
this method is called.

Creates a node for visualizing the data from a particular output of this
node.

`copyTo(destination_node)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Copy this node to a new place in the node hierarchy. The new node is placed
inside the given destination node. This method returns the new node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the destination node cannot contain the new node.
Raises [hou.PermissionError](PermissionError.html) if the destination node is inside a locked asset.

Copy this node to a new place in the node hierarchy.

`parm(parm_path)` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or `None`

Return the parameter at the given path, or `None` if the parameter
doesn’t exist.

Return the parameter at the given path, or None if the parameter
doesn’t exist.

`globParms(pattern, ignore_case=False, search_label=False, single_pattern=False)` → tuple of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a tuple of parameters matching the pattern.

The pattern may contain multiple pieces, separated by spaces. An asterisk
(`*`) in a pattern piece will match any character. By default, Houdini
will add the parameters from each pattern piece to those already matched.
However, if the pattern piece begins with a caret (`^`), Houdini will
remove the matches for that piece from the result.

By default the pattern match is case-sensitive. Set `ignore_case` to
True for case-insensitive pattern matching. Note that case insensitivity
only applies when matching node and parameter names. It does not apply
when matching group, network box or bundle names.

By default, only parameters with names matching the pattern are returned. Set `search_label`
to True to also return parameters with labels matching the pattern.

If `single_pattern` is True, the pattern will be treated as one pattern even if there are spaces in the pattern.

This method returns an empty tuple if you pass in an empty pattern.

Return a tuple of parameters matching the pattern.

`evalParm(parm_path)` → `int`, `float`, or `str`

Evaluates the specified parameter and returns the result.

Evaluates the specified parameter and returns the result.

`parms()` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of the parameters on this node.

Return a list of the parameters on this node.

`parmsReferencingThis()` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of the parameters that reference this node.

Return a list of the parameters that reference this node.

`allParms()` → generator of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Recursively return a sequence of all the parameters on all of the nodes
contained in this node including this node.

This method is a generator and does not return a tuple.

Here is an example of printing out the parameter paths for all nodes under /obj:

```
root_node = hou.node("/obj")
for parm in root_node.allParms():
    print parm.path()
```

Recursively return a sequence of all the parameters on all of the nodes
contained in this node including this node.

`setParms(parm_dict)`

Given a dictionary mapping parm names to values, set each of the
corresponding parms on this node to the given value in the dictionary.

The following example sets the `tx` and `sy` parameters at once:

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.setParms({"tx": 1, "sy": 3})
```

The names are tried against both parameters and parmameter tuples, so
the base name can also be used:

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.setParms({"t": (1, 2, 3), "s": (3, 3, 3)})
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parameter names are not
valid.

See also the [setParmExpressions](Node.html#setParmExpressions) method.

Given a dictionary mapping parm names to values, set each of the
corresponding parms on this node to the given value in the dictionary.

`setParmsPending(parm_dict)`

Given a dictionary mapping parm names to values, sets the pending value of
each of the corresponding parms on this node. Supports both parameters
and parameter tuples.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parameter names are not
valid.

See also the [setPending](Parm.html#setPending) method.

Given a dictionary mapping parm names to values, sets the pending value of
each of the corresponding parms on this node.

`setParmExpressions(parm_dict, language=None, replace_expressions=True)`

Given a dictionary mapping parm names to expression strings, set each of
the corresponding parms on this node to the given expression string in
the dictionary.

See [hou.Parm.setExpression](Parm.html#setExpression) for a description of the `language` and
`replace_expressions` parms.

The following example expressions set the `tx` and `sy` parameters at once:

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.setParmExpressions({"tx": 'ch("ty")', "sy": "sin($F)"})
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parameter names are not
valid.

See also the [setParms](Node.html#setParms) method.

Given a dictionary mapping parm names to expression strings, set each of
the corresponding parms on this node to the given expression string in
the dictionary.

`parmTuple(parm_path)` → [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") or `None`

Return the parm tuple at the given path, or `None` if it doesn’t exist.

This method is similar to `parm()`, except it returns a
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instead of a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.").

Return the parm tuple at the given path, or None if it doesn’t exist.

`evalParmTuple(parm_path)` → `tuple` of `int`, `float`, or `str`

Evaluates the specified parameter tuple and returns the result.

Evaluates the specified parameter tuple and returns the result.

`parmTuples()` → `tuple` of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Return a list of all parameter tuples on this node.

This method is similar to `parms()`, except it returns a list of
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instead of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.").

Return a list of all parameter tuples on this node.

`parmsInFolder(folder_names)` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of parameters in a folder on this node. Returns all
parameters in the folder and its subfolders (if any).

folder\_names

A sequence of folder name strings. For example, to get a list of the
parameters in the Shading folder of the Render folder, use
`("Render", "Shading")`. Note that by folder name, we mean the label
used in the parameter dialog, not the internal parameter name.

If this sequence is empty, the method returns all parameters on the
node, the same as if you called `parms()`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the folder specified by `folder_names`
does not exist.

For example, suppose a node had a Render folder that contained a Shading
subfolder. Then this line of code would return the parameters in the
Render folder:

```
# Note the trailing comma after "Render" to tell Python that "Render" is
# contained in a tuple/sequence as opposed to just a single string with
# parentheses around it.
>>> node.parmsInFolder(("Render", ))
```

And this line of code would return the parameters in the Shading subfolder.

```
>>> node.parmsInFolder(("Render", "Shading"))
```

See also [hou.Parm.containingFolders](Parm.html#containingFolders)
and [hou.Parm.containingFolderSetParmTuples](Parm.html#containingFolderSetParmTuples)

Note that this method does not work for multi-parameters,
which behave similar to folder parameters. To get a list of parameters
in a multi-parameter, call [hou.Parm.multiParmInstances](Parm.html#multiParmInstances).

Return a list of parameters in a folder on this node.

`parmTuplesInFolder(folder_names)` → tuple of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Return a list of the parameter tuples in a folder on this node.
This method is similar to `parmsInFolder()`, except it returns a list of
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instead of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple."). See `parmsInFolder()`
above for information about the arguments.

See also [hou.Parm.containingFolders](Parm.html#containingFolders)
and [hou.Parm.containingFolderSetParmTuples](Parm.html#containingFolderSetParmTuples)

Return a list of the parameter tuples in a folder on this node.

`expressionLanguage()` → [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enum value

Return the node’s default expression language.

When you enter an expression in a parameter that does not already contain
an expression, the node’s expression language is used to determine how
that expression should be evaluated. You can change a node’s expression
language in the parameter dialog in the GUI.

Changing the node’s expression language will not change the language in
parameters already containing expressions (i.e. parameters with keyframes).

Note that if a parameter already contains an expression and you change that
expression in the GUI, the expression language will not change, regardless
of the value of the node’s expression language. To change the language of an
existing expression in a parameter from Python, use
[hou.Parm.setExpression](Parm.html#setExpression), as in
`parm.setExpression(parm.expression(), language)`.

Return the node’s default expression language.

`setExpressionLanguage(language)`

Set the node’s default expression language.
See `expressionLanguage()` for more information.

Set the node’s default expression language.

`parmAliases(recurse=False)` → dict of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") to `str`

Return a dictionary of parameter aliases on the node’s parameters. The
keys in the dictionary are the parameters that have aliases and the values
are the alias names.

recurse

Return the parameter aliases for this node *and its children*.

Return a dictionary of parameter aliases on the node’s parameters.

`clearParmAliases()`

Removes all alias names from parameters on the node.

Removes all alias names from parameters on the node.

`spareParms()` → tuple of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a list of the spare (user-defined) parameters on this node.

Return a list of the spare (user-defined) parameters on this node.

`removeSpareParms()`

Removes all spare parameters from this node.

Removes all spare parameters from this node.

`parmTemplateGroup()` → [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.")

Return the group of parm templates corresponding to the current parameter
layout for this node.

You can edit the parameter layout for this node (add or remove spare
parameters, reorder or hide built-in parameters, etc.) by getting the
current parameter group, modifying it, and calling
[hou.Node.setParmTemplateGroup](Node.html#setParmTemplateGroup) with it.

The following example creates a geometry object, adds a `My Parms` folder
to it, and adds a `My Parm` float parameter to it in that folder. The
parameters are added only to the geometry object created; other geometry
objects are unaffected.

```
>>> node = hou.node("/obj").createNode("geo")
>>> group = node.parmTemplateGroup()
>>> folder = hou.FolderParmTemplate("folder", "My Parms")
>>> folder.addParmTemplate(hou.FloatParmTemplate("myparm", "My Parm", 1))
>>> group.append(folder)
>>> node.setParmTemplateGroup(group)
```

See [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") and the
[setParmTemplateGroup](Node.html#setParmTemplateGroup) method for more
information and examples.

Return the group of parm templates corresponding to the current parameter
layout for this node.

`setParmTemplateGroup(parm_template_group, rename_conflicting_parms=False)`

Change the spare parameters for this node.

`parm_template_group`

A [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") object containing the new parameter
layout.

`rename_conflicting_parms`

If `True`, parameters in the group with the same parm tuple names will
be automatically renamed. If `False` and there are parms with the same
name, this method raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Note that each node type has a set of parameters which must exist and
must be of certain types. If your parm template group does not contain
the required parameters for the node type the will be added at the
bottom and will be made invisible. Similarly, if your parm template
group attempts to modify the type, range, label, or other property of
a required parameter, all changes to that parameter other than visibility
settings will be ignored.

This method is preferred over the other parameter-related methods in this
class (addSpareParmTuple, removeSpareParmTuple, replaceSpareParmTuple,
addSpareParmFolder, removeSpareParmFolder) because it lets you more easily
make manipulate parameters.

See [hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup) to change the parameter
interface of a digital asset.

Change the spare parameters for this node.

`addSpareParmTuple(parm_template, in_folder=(), create_missing_folders=False)` → [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Add a spare parameter tuple to the end of the parameters on the node. If
`in_folder` is not an empty sequence, this method adds the parameters to
the end of the parameters in a particular folder.

parm\_template

A [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") subclass instance that specifies the type
of parameter tuple, the default value, range, etc.

in\_folder

A sequence of folder names specifying which folder will hold the
parameter. If this parameter is an empty sequence (e.g. `()`), Houdini
will not put the parameter inside a folder. If it is, for example,
`("Misc", "Controls")`, Houdini puts it inside the “Controls” folder
that’s inside the “Misc” folder. If it is, for example, `("Misc",)`,
Houdini puts it inside the “Misc” folder.

create\_missing\_folders

If True, and the folder location specified by `in_folder` does not
exist, this method creates the missing containing folders.

Note that this method can add a single folder by passing a
[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") for `parm_template`.

See also the `removeSpareParmTuple()` and `addSpareParmFolder()` methods.

This method is deprecated in favor of `setParmTemplateGroup`.

Add a spare parameter tuple to the end of the parameters on the node.

`removeSpareParmTuple(parm_tuple)`

Removes the specified spare parameter tuple.

See also `addSpareParmTuple()`.

This method is deprecated in favor of `setParmTemplateGroup`.

Removes the specified spare parameter tuple.

`addControlParmFolder(folder_name=None, parm_name=None)`

Adds a control parameter folder as the front-most folder at the top-level.
This is used to increase visibility of customized control parameters. If a
folder of the same name already exists, no new folder will be created.
If `folder_name` is None, it will be set as 'Controls'. If `parm_name` is None,
it will be set as 'folder'.

If there are no current folders present, the existing parameters will be
grouped together and stored into a new folder named 'Parameters' and placed
after the new control parameter folder.

Adds a control parameter folder as the front-most folder at the top-level.

`addSpareParmFolder(folder_name, in_folder=(), parm_name=None, create_missing_folders=False)`

Adds a folder to the spare parameters.

Note that all the folders in a set correspond to one parameter. If this
is the first folder to go in the set, `parm_name` will be used as the
parameter name. Otherwise, `parm_name` will be ignored and the parameter
name of the first folder in the set is used.

If this is the first folder in the set and `parm_name` is None, it will
default to 'sparefolder0'. If `parm_name` is already in use, a unique name
will be automatically generated.

If `create_missing_folders` is True, this method will create the folders in
in\_folder that don’t exist. So, this method can be used to add spare folders
and a spare parameter at the same time.

Note that you can add folders by passing a [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")
to the `addSpareParmTuple` method, so this method is deprecated. Note
also that `addSpareParmTuple` is deprecated in favor of
`setParmTemplateGroup`.

See also the `removeSpareParmFolder` and `addSpareParmTuple` methods.

This method is deprecated in favor of `setParmTemplateGroup`.

Adds a folder to the spare parameters.

`removeSpareParmFolder(folder)`

Removes an empty folder from the spare parameters.

`folder` is a sequence of folder names. So, to remove
the Output folder, use `("Output",)` instead of `"Output"`.

See also `addSpareParmFolder()`, [hou.ParmTemplateGroup.remove](ParmTemplateGroup.html#remove), and
[hou.ParmTemplateGroup.findFolder](ParmTemplateGroup.html#findFolder).

Removes an empty folder from the spare parameters.

`replaceSpareParmTuple(parm_tuple_name, parm_template)`

Replace an existing spare parameter tuple with a new one. The old
parameter tuple is removed and the new one is added in its place.

parm\_tuple\_name

The name of the spare parameter tuple to replace. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no parameter tuple exists with this name,
or if it is the name of a non-spare parameter.

parm\_template

A [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") describing the new parameter tuple.

The new parameter tuple may or may not have the same name as the old one.
By providing a parameter tuple with the same name, you can modify an
existing spare parameter tuple.

Note that you cannot replace non-spare parameter tuples. However, you can
change the visibility of non-spare parameters using
[hou.ParmTuple.hide](ParmTuple.html#hide).

To change a parameter for all instances of digital asset, use
[hou.HDADefinition.replaceParmTuple](HDADefinition.html#replaceParmTuple).

This method is deprecated in favor of `setParmTemplateGroup`.

Replace an existing spare parameter tuple with a new one.

`localVariables()`

Return a list of local variables that can be referenced in parameter
expressions on this node using the `$` prefix.

Return a list of local variables that can be referenced in parameter
expressions on this node using the $ prefix.

`localAttributes()`

Return a list of local variables that can be referenced in parameter
expressions on this node using the `@` prefix. This includes local
variables defined in this node as attributes and any context options
that were available to this node the last time it was cooked.

Return a list of local variables that can be referenced in parameter
expressions on this node using the @ prefix.

`saveParmClip(file_name, start=None, end=None, sample_rate=0, scoped_only=False)`

Saves the animation associated with the parameters of this node to the clip
file specified by ‹file\_name›.
The extension of ‹file\_name› determines the format of the saved file.

You can use one of the following extensions:

- `.clip`: save animation as plain text (ASCII) clip file.
- `.bclip`: save animation as a bclip (binary clip) file.
- `.bclip.sc`: save animation as a bclip file using Blosc compression.

Set ‹sample\_rate› to a non-zero, non-negative value to specify the
sample\_rate to be used for the clip file.
For example, if the current frame rate is 24 ([hou.fps()](fps.html "Return the number of frames per second.")), and
‹sample\_rate› is set to 12, the animation will be sampled every second
frame since ‹sample\_rate› is half of the current frame rate.

If ‹start› is not `None`, start saving the animation from the specified
frame (inclusive).
Otherwise, the animation will be saved from the global start frame (inclusive).

Similarly, if ‹end› is not `None`, stop saving the animation at the
specified frame (inclusive).
Otherwise, the animation will be saved until the global end frame (inclusive).

The global start and end frame are specified in the
[Global Animation Options](../../ref/windows/global_anim_opts.html) window.

If ‹scoped\_only› is `True`, only the animation associated with scoped
parameters will be saved. If there are no scoped parameters,
the animation associated with auto-scoped parameters will be saved.

If ‹scoped\_only› is `False`, animation associated with any of the
parameters of this node will be saved.

Raises a hou.OperationFailed exception if none of the parameters of this
node have animation. If ‹scoped\_only› is `True`, this exception can be
raised if none of the scoped parameters have animation, or if none of
the auto-scoped parameters have animation (if the node has no scoped
parameters).

Raises a hou.OperationFailed exception if there is an error saving the
animation to file.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Saves the animation associated with the parameters of this node to the clip
file specified by file\_name.

`loadParmClip(file_name, sample_rate=0, start=None)`

Load animation for the parameters in this node from the clip file
specified by ‹file\_name›.
See [hou.Node.saveParmClip](Node.html#saveParmClip) for the list of supported clip file formats.

Any tracks in the clip file that do not match the name of the parameters
of this node will be ignored.

If ‹sample\_rate› is set to a non-zero, non-negative value, the
specified value will be used when loading the animation.
For example, if the current frame rate is 24 ([hou.fps()](fps.html "Return the number of frames per second.")) and
‹sample\_rate› is set to 12, the animation will be loaded with a keyframe
at every second frame since ‹sample\_rate› is half of the current
frame rate.

‹start› specifies the frame the loaded animation should start from.
By default the animation starts at the frame specified in the clip file.

Warning

Any existing keyframes for the parameters of this node that are
within the range of the loaded animation will be overwritten with
the loaded data.

This function will raise a hou.OperationFailed exception if there is an
error reading animation data from the file.

Load animation for the parameters in this node from the clip file
specified by file\_name.

`parmClipData(start=None, end=None, binary=True, use_blosc_compression=True, sample_rate=0, scoped_only=False)` → `str` for Python 2, `bytes` for Python 3

Returns the clip data for the parameters of this node.
This method is similar to [hou.Node.saveParmClip](Node.html#saveParmClip), except that it returns
the clip data (file contents) instead of saving the animation to a clip file.

‹start›, ‹end›, ‹sample\_rate›, and ‹scoped\_only› behave the same as
in [hou.Node.saveParmClip](Node.html#saveParmClip).

If ‹binary› is `True`, return binary clip data otherwise return plain
text (ASCII) clip data.

If ‹use\_blosc\_compression› is `True`, blosc compress the binary clip data.
This cannot be used for plain text (ASCII) clip data.

The returned clip data is a `bytes` object in Python 3 and a `str` object
in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

Raises a hou.OperationFailed exception if none of the parameters of
this tuple have animation.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Raises a hou.InvalidInput exception if `binary = False` and
`use_blosc_compression = True`.

Returns the clip data for the parameters of this node.

`setParmClipData(data, binary=True, blosc_compressed=True, sample_rate=0, start=1)`

Load animation for the parameters in this node from the given clip ‹data›.
This method is similar to [hou.Node.loadParmClip](Node.html#loadParmClip), except that it loads
animation from the given clip data instead of a clip file.

The clip data must be a `bytes` object in Python 3 and a `str` object
in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

‹sample\_rate› and ‹start› behave the same as in [hou.Node.loadParmClip](Node.html#loadParmClip).

‹binary› and ‹blosc\_compressed› specify the type of input data.

If ‹binary› is `True`, the given data is binary clip data
otherwise it is plain text (ASCII) clip data.

If ‹blosc\_compressed› is `True`, the given data is blosc compressed
binary data. This cannot be used for plain text (ASCII) clip data.

Raises a hou.OperationFailed exception if the given data is invalid.

Raises a hou.InvalidInput exception if `binary = False` and
`blosc_compressed = True`.

Load animation for the parameters in this node from the given clip data.

`references(include_children = True)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of nodes that are referenced by this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by another node. These reflect all the
other ways (besides connecting to an input) in which one node may affect
another.

Note that the result can differ depending last cook of the nodes. It’s
recommended that you first call cook() on the node first.

Return a tuple of nodes that are referenced by this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by another node.

`dependents(include_children = True)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a tuple of nodes that are reference this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by this node. These reflect all the
other ways (besides connecting to an input) in which one node may affect
another.

Note that the result can differ depending last cook of the nodes.

Return a tuple of nodes that are reference this node, either through
parameter expressions, referring to the node by name, or using expressions
which rely on the data generated by this node.

`fileReferences(recurse = True, project_dir_variable = "HIP", include_all_refs = True)` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") and `str` tuples

Returns a sequence of tuples representing references to external files (such as
textures, geometry files, and asset libraries) from this node. Applies to all sub children
of this node if recurse is set to true.

`recurse`

Recursively apply to the entire operator hierarchy.

`project_dir_variable`

You can specify the name of an environment variable. If an asset path starts with the variable, it will be replaced with a variable reference in the path string returned by this function.

`include_all_refs`

If this is True, then the function will return all the file references.
If this is False, then the function will return only the selected file references.

See also [hou.fileReferences()](fileReferences.html)

Returns a sequence of tuples representing references to external files (such as
textures, geometry files, and asset libraries) from this node.

`createDigitalAsset(name=None, hda_file_name=None, description=None, min_num_inputs=0, max_num_inputs=0, compress_contents=False, comment=None, version=None, save_as_embedded=False, ignore_external_references=False, change_node_type=True, create_backup=True, install_path=None)` → `Node`

Create a digital asset from this node. You would typically call this
method on subnet nodes.

name

The name of the node type that the new digital asset will define.

hda\_file\_name

The name of the hda file where Houdini will save the digital asset.
If `None` Houdini will use `$HOME/houdiniX.Y/hda/OPcustom.hda`.

description

The name that will appear in the tab menu. If None, Houdini will use
the name for the description.

min\_num\_inputs

The minimum number of inputs that need to be wired into instances of
the digital asset. See [hou.HDADefinition.minNumInputs](HDADefinition.html#minNumInputs) for more
information.

max\_num\_inputs

The number of input connectors available on instances of the digital
asset for input connections. See [hou.HDADefinition.minNumInputs](HDADefinition.html#minNumInputs)
for more information.

compress\_contents

Whether or not the contents of this digital asset are compressed inside
the hda file. See [hou.HDAOptions.compressContents](HDAOptions.html#compressContents) for more
information.

comment

A user-defined comment string. See [hou.HDADefinition.comment](HDADefinition.html#comment)
for more information.

version

A user-defined version string. See [hou.HDADefinition.version](HDADefinition.html#version)
for more information.

save\_as\_embedded

Whether or not the digital asset’s definition will be saved with the
hip file instead of an hda file. When this parameter is True, Houdini
ignores the `hda_file_name` parameter. Setting this parameter to True
is equivalent to setting this parameter to False and setting the
`hda_file_name` parameter to “Embedded”.

ignore\_external\_references

If True, Houdini will not generate warnings if the contents of this
digital asset reference nodes outside the asset.

change\_node\_type

Normally, Houdini will change the node creating the digital asset into
the new digital asset type. Setting this flag to false will cause the
node to remain unchanged.

create\_backup

Create a backup before modifying an existing hda file.

install\_path

Where to install the new hda. When not specified, it will install to
either “Current HIP File” or “Scanned Asset Library Directories”.

Create a digital asset from this node.

`createCompiledDigitalAsset(name=None, hda_file_name=None, description=None)`

Create a compiled digital asset from this node. You would typically call
this method on VOP network nodes, such as Material Shader Builder SHOP,
Surface Shader Builder SHOP, or VEX Surface SHOP Type VOPNET. The digital asset
does not have contents section, which means it does not have VOP network inside,
but instead relies on the saved VEX code sections to provide the shader code.

After the creation of a compiled HDA, if its VEX code section is ever
changed manually, the corresponding vex object code section can be
recompiled using [hou.HDADefinition.compileCodeSection](HDADefinition.html#compileCodeSection).

name

The name of the node type that the new digital asset will define.

hda\_file\_name

The name of the hda file where Houdini will save the digital asset.
If `None` Houdini will use `$HOME/houdiniX.Y/hda/OPcustom.hda`.

description

The name that will appear in the tab menu. If None, Houdini will use
the name for the description.

Create a compiled digital asset from this node.

`changeNodeType(new_node_type, keep_name=True, keep_parms=True, keep_network_contents=True, force_change_on_node_type_match=False)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Changes the node to a new type (within the same context). `new_node_type`
is the internal string name of the type you want to change to.

`Keep_name`, `keep_parms`, and `keep_network_contents` indicate that the
node should keep the same name, parameter values, and contents,
respectively, after its type has changed. `force_change_on_node_type_match`
indicates whether to perform the change even when is already of the
specified type.

Changes the node to a new type (within the same context).

`allowEditingOfContents(propagate=False)`

Unlocks a digital asset so its contents can be edited.

To use this function, you must have permission to modify the HDA.

Unlocks a digital asset so its contents can be edited.

`matchCurrentDefinition()`

If this node is an unlocked digital asset, change its contents to match
what is stored in the definition and lock it. The parameter values are
unchanged.

If this node is locked or is not a digital asset, this method has no
effect.

See also [hou.Node.matchesCurrentDefinition](Node.html#matchesCurrentDefinition) and
[hou.Node.isLocked](Node.html#isLocked).

If this node is an unlocked digital asset, change its contents to match
what is stored in the definition and lock it.

`matchesCurrentDefinition()` → `bool`

Return whether the contents of the node are locked to its type definition.

Return whether the contents of the node are locked to its type definition.

`syncDelayedDefinition()`

If this node is a digital assets whose contents are currently in a
delay-sync condition, the contents will be synced. If it is already
synced or not a syncable asset, no effect occurs.

If this node is a digital assets whose contents are currently in a
delay-sync condition, the contents will be synced.

`isDelayedDefinition()` → `bool`

If this node is a digital assets whose contents are currently in a
delay-sync condition, returns true. Otherwise returns false,
which will include nodes that are not syncable.

If this node is a digital assets whose contents are currently in a
delay-sync condition, returns true.

`isLockedHDA()` → `bool`

If this node is an instance of a digital asset, return whether or not it
is locked. Otherwise, return False.

To differentiate between unlocked digital assets and nodes that are
not instances of digital assets, check if the node’s type has a definition:

```
def isUnlockedAsset(node):
    return not node.isLockedHDA() and node.type().definition() is not None
```

See [hou.HDADefinition.updateFromNode](HDADefinition.html#updateFromNode) for an example of how to
save and lock all unlocked digital asset instances.

If this node is an instance of a digital asset, return whether or not it
is locked.

`isInsideLockedHDA()` → `bool`

Return whether this node is inside a locked digital asset. If this node is
not inside a locked HDA, the node may deviate from the HDA definition.

Return whether this node is inside a locked digital asset.

`isEditableInsideLockedHDA()` → `bool`

Return False if the node is contained inside a locked HDA node and, is
not marked as editable within that locked HDA, and True otherwise. In
particular this function will return True for a node that is not inside a
locked HDA (or not inside an HDA at all).

Return False if the node is contained inside a locked HDA node and, is
not marked as editable within that locked HDA, and True otherwise.

`isMaterialManager()` → `bool`

Returns True if the node contains materials.

Returns True if the node contains materials.

`hdaModule()` → [hou.HDAModule](HDAModule.html "User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.")

This method is a shortcut for `self.type().hdaModule()` to reduce the length
of expressions in Python parameters and button callbacks. See
[hou.NodeType.hdaModule](NodeType.html#hdaModule) for more information.

See also the `hm` method and [hou.phm()](phm.html "A shortcut for hou.pwd().hdaModule().").

This method is a shortcut for self.type().hdaModule() to reduce the length
of expressions in Python parameters and button callbacks.

`hm()` → [hou.HDAModule](HDAModule.html "User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.")

This method is a shortcut for `self.hdaModule()`.

See also [hou.phm()](phm.html "A shortcut for hou.pwd().hdaModule().").

This method is a shortcut for self.hdaModule().

`hdaViewerStateModule()` → [hou.HDAViewerStateModule](HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer state stored in a digital asset.")

This method creates an instance of [hou.HDAViewerStateModule](HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer state stored in a digital asset.") associated
to the underlying `Node`.

See also [hou.NodeType.hdaViewerStateModule](NodeType.html#hdaViewerStateModule).

This method creates an instance of hou.HDAViewerStateModule associated
to the underlying Node.

`hdaViewerHandleModule()` → [hou.HDAViewerHandleModule](HDAViewerHandleModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer handle stored in a digital asset.")

This method creates an instance of [hou.HDAViewerHandleModule](HDAViewerHandleModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer handle stored in a digital asset.") associated
to the underlying `Node`.

See also [hou.NodeType.hdaViewerHandleModule](NodeType.html#hdaViewerHandleModule).

This method creates an instance of hou.HDAViewerHandleModule associated
to the underlying Node.

`syncNodeVersionIfNeeded(from_version)`

Synchronize the node from the specified version to the current version of
its HDA definition. See also [hou.HDADefinition.version](HDADefinition.html#version).

Synchronize the node from the specified version to the current version of
its HDA definition.

`outputForViewFlag()` → `int`

Return an integer to indicate which output of the node should
be used for display purposes.

Warning

This method can return a negative number if a surface node asset uses an [![](../../icons/VOP/output.svg)Output node](../../nodes/sop/output.html "Marks the output of a sub-network.") with its index set to `-1`. Some nodes use this “trick” to show preview geometry in the viewer, so to be fully robust your code should deal with values less than `0` (unfortunately it’s not clear which output to actually use in the case).

Return an integer to indicate which output of the node should
be used for display purposes.

`setOutputForViewFlag(output)`

Sets which output should be used for display purposes on this node.

Sets which output should be used for display purposes on this node.

`creationTime()` → `datetime.datetime`

Return the date and time when the node was created.

Return the date and time when the node was created.

`modificationTime()` → `datetime.datetime`

Return the date and time when the node was last modified.

Return the date and time when the node was last modified.

`creatorState()` → `str`

This returns the name of the viewport tool that was used to be created.
This name is not set by default and is usually the empty string.

This returns the name of the viewport tool that was used to be created.

`setCreatorState(state)`

This sets the name of the tool that created this node. If you call this
with a name that differs from the node type name, you should also call
`setBuiltExplicitly(False)`.

This sets the name of the tool that created this node.

`isBuiltExplicitly()` → `bool`

Return whether this node was built explicitly (defaults to True). Most
nodes are built explicitly, but some are implicitly created by Houdini.
For example, if you select geometry from multiple SOPs and then perform
an operation, Houdini will put down an implicit merge SOP before performing
that operation. When reselecting geometry in SOPs, Houdini will
automatically delete any SOPs that were created implicitly.

Return whether this node was built explicitly (defaults to True).

`setBuiltExplicitly(built_explicitly)`

Set whether this node was built explicitly (default value is True). If
set to False, this node will not show up in various menus and in the
Network View pane’s list mode. This flag is typically used for
intermediate utility nodes that one is unlikely to want to change its
parameters.

Set whether this node was built explicitly (default value is True).

`isTimeDependent()` → `bool`

Return whether the node is time dependent. A time dependent node is
re-evaluated every time the frame changes.

Return whether the node is time dependent.

`lastCookTime()` → `float`

Returns the duration of the node’s last cook in milliseconds.

Returns the duration of the node’s last cook in milliseconds.

`cook(force=False, frame_range=())`

Asks or forces the node to re-cook.

frame\_range

The frames at which to cook the object. This should be a tuple of 2 or 3
ints giving the start frame, end frame, and optionally a frame
increment, in that order. If you supply a two-tuple `(start, end)`, the
increment is `1`.

Asks or forces the node to re-cook.

`needsToCook(time=hou.time())` → `bool`

Asks if the node needs to re-cook.

Asks if the node needs to re-cook.

`invalidateOutput()`

Invalidate this node’s output data, dirtying the node and its dependents.
If this node or any of its dependents are displayed in a UI pane (eg.
a viewport), this will cause the panes the refresh and cook these nodes
again.

Note

This method currently only invalidates the first output for nodes that have multiple outputs.

Invalidate this node’s output data, dirtying the node and its dependents.

`cookCount()` → `int`

Returns the number of times this node has cooked in the current session.

Returns the number of times this node has cooked in the current session.

`lastCookContextOptions(only_used_options=False)` → `dict` of `str` to `str` or `float`

Returns a dictionary of context options that were set during the most
recent cook of this node. Setting `only_used_options` to `True` restricts
the returned context option values to those that were actually used while
cooking the node (or its inputs).

Returns a dictionary of context options that were set during the most
recent cook of this node.

`updateParmStates()`

Update the UI states, such as hidden and disabled, for each parameter
in the node.

UI states can be expressed as conditionals (i.e. Disable
When) which require evaluation. Typically in graphical Houdini the
Parameter Pane performs the evaluation when the node is selected in order
to determine how the node parameters should look in the pane. However in
non-graphical Houdini or if the Parameter Pane has not yet loaded the node,
then the evaluation does not occur and the UI states remain at their
defaults causing methods such as [hou.Parm.isDisabled](Parm.html#isDisabled) and
[hou.Parm.isHidden](Parm.html#isHidden) to return incorrect values. In these cases, it
is recommended that [hou.Node.updateParmStates](Node.html#updateParmStates) is called.

Update the UI states, such as hidden and disabled, for each parameter
in the node.

`infoTree(verbose=False, debug=False, output_index=0, force_cook=False)` → [hou.NodeInfoTree](NodeInfoTree.html "A tree structure designed to contain information about nodes and the data they generate.")

Returns a tree structure containing information about the node and its
most recently cooked data. The contents of the tree vary widely depending
on the node type, and the nature of its cooked data. This tree of data is
used to generate the node information window contents.

verbose

Setting `verbose` to `True` will cause some additional information to
be generated. In particular data that is expensive to calculate, or
which will generate a large amount of information tends to be generated
only if this option is turned on.

debug

Setting `debug` to `True` will, in a few cases, cause additional
information to be displayed which generally will be most useful when
debugging the internal operation of Houdini. For example, geometry
attributes will display their “data ids”, which can be helpful when
tracking down errors in SOPs written with the HDK.

output\_index

Specifies which of the node’s outputs to return information for.

force\_cook

If `True`, ensures that output has been cooked before building the info tree.
Note that if the node already has errors, this will attempt to recook the node.

Returns a tree structure containing information about the node and its
most recently cooked data.

`cookPathNodes()` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return a list of the nodes, including nodes in subnets, that were used in the last cook for the network this node belongs to.

Return a list of the nodes, including nodes in subnets, that were used in the last cook for the network this node belongs to.

`canGenerateCookCode(check_parent=False, check_auto_shader=True)` → `bool`

Return True if the node can generate compiled cook code and False otherwise.

If `check_parent` is true, the parents in the ancestor hierarchy are tested
if any of them can generate code.

If the node cannot generate cook code explicitly, it might still be able
to provide such code implicitly, if it can be wrapped in auto-shader.
E.g., a building-block VOPs such as Anti-Aliased Noise don’t generate
a complete cook code; they provide code fragment that contributes to the
full cook function. But sometimes they can be automatically wrapped in such
a function, which which will act as cook code. If `check_auto_shader`
is true, the node will be tested if it provides implicit cook code.

Return True if the node can generate compiled cook code and False otherwise.

`cookCodeGeneratorNode(check_parent=False)` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node itself or a network node that contains this node and
can generate compiled cook code. For example, the generator node for
a VOP node could be the SHOP node or SOP node that contains it for example.

Return None if this node cannot generate code and is not contained
in a code generating node either either.

Return the node itself or a network node that contains this node and
can generate compiled cook code.

`cookCodeLanguage()` → `str`

Return the language of the generated cook code (i.e. VEX, RSL).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot generate compiled code.

Return the language of the generated cook code (i.e.

`supportsMultiCookCodeContexts()` → `bool`

Return True if this node can generate compiled cook code for multiple
contexts (i.e. surface context, displacement context, etc.) and False otherwise.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this node cannot generate compiled code.

Return True if this node can generate compiled cook code for multiple
contexts (i.e.

`saveCompiledCookCodeToFile(file_name, context_name=None)`

Saves compiled VEX code to a disk file (for nodes that support this).
See [hou.Node.saveCookCodeToFile](Node.html#saveCookCodeToFile) for a description of the arguments.

Saves compiled VEX code to a disk file (for nodes that support this).

`saveCookCodeToFile(file_name, skip_header=False, context_name=None)`

Saves VEX/RSL source code to a disk file (on nodes that support this).

`file_name`

The file path in which to save the generated code.

`skip_header`

If `True`, the method does not write a header comment at the beginning
of the file containing the file name and node path from which the code
was generated and a time stamp.

`context_name`

A string containing name of the shader context for the code. This
option applies to nodes such as the
[![](../../icons/SHOP/vopmaterial.svg)Material Shader Builder](../../nodes/shop/vopmaterial.html "A higher-level shader that can contain one or more sub-shaders,
such as surface shaders, displacement shaders, and property shaders.") which can generate
code for multiple context types.

For example, a Material network might contain both surface and
displacement shaders, so you must specify which type of shader code to
generate:

```
node("/shop/vopmaterial1").saveCookCodeToFile("myfile.vfl", context_name="surface")
```

On single-context nodes this argument is ignored.

For VEX materials, possible values are `surface`, `displacement`,
`light`, `shadow`, `fog`, `image3d`, `photon`, or `cvex`.

For RSL materials, possible values are `surface`, `displacement`,
`light`, `volume`, or `imager`.

Saves VEX/RSL source code to a disk file (on nodes that support this).

`addNodeGroup(name=None)` → [hou.NodeGroup](NodeGroup.html "Represents a node group.")

Add a node group to the node and return the new group.

If a group of the given name already exists then this function simply
returns the existing group without adding a new one. If the name of the
group is None or an empty string, then a unique default name is
automatically chosen.

This function can only be called on nodes that are networks. If it is called
on a node that is not a network, then it raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

To remove a node group, use [hou.NodeGroup.destroy](NodeGroup.html#destroy).

Add a node group to the node and return the new group.

`nodeGroup(name)` → [hou.NodeGroup](NodeGroup.html "Represents a node group.")

Return a node group contained by the node with the given name, or `None` if
the group does not exist.

Return a node group contained by the node with the given name, or None if
the group does not exist.

`nodeGroups()` → tuple of [hou.NodeGroup](NodeGroup.html "Represents a node group.")

Return the list of node groups in this node.

Return the list of node groups in this node.

`runInitScripts()`

Runs the initialization script associated with this node’s type.

Runs the initialization script associated with this node’s type.

`deleteScript()` → `str`

Return the script that will run when this node is deleted.

Return the script that will run when this node is deleted.

`setDeleteScript(script_text, language=hou.scriptLanguage.Python)`

Sets the script that will run when this node is deleted.

Sets the script that will run when this node is deleted.

`motionEffectsNetworkPath()` → `str`

Return a node path representing the location for storing clips. This
location may or may not exist. To find or create such a network, use
[hou.Node.findOrCreateMotionEffectsNetwork](Node.html#findOrCreateMotionEffectsNetwork).

Return a node path representing the location for storing clips.

`findOrCreateMotionEffectsNetwork(create=True)` → [hou.chopNetNodeTypeCategory()](chopNetNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini channel container
(chopnet) nodes.")

Return a CHOP network node suitable for storing Motion Effects. By
default, if the node doesn’t exist, it will be created.

See also [hou.Parm.storeAsClip](Parm.html#storeAsClip) and
[hou.Node.motionEffectsNetworkPath](Node.html#motionEffectsNetworkPath).

Return a CHOP network node suitable for storing Motion Effects.

`stampValue(parm_name, default_value)`

Return a copy stamping floating point or string value. This node must be a
downstream stamping operator, such as a Copy SOP, Cache SOP, LSystem SOP,
or Copy CHOP.

`parm_name`

The name of the stamping variable.

`default_value`

The value that this function returns if Houdini is not currently
performing stamping, or if `parm_name` is not a valid variable
name. This value may be a float or a string.

You might put the following expression in a Python parameter:

```
node("../copy1").stampValue("sides", 5)
```

Return a copy stamping floating point or string value.

`saveItemsToFile(items, file_name, save_hda_fallbacks = False)`

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save a file containing those items. You can load this file using
[hou.Node.loadItemsFromFile](Node.html#loadItemsFromFile).

items

A sequence of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")s that are children of this
node.

file\_name

The name of the file to write the contents to. You can use any
extension for this file name.

save\_hda\_fallbacks

Set to `True` to save simplified definitions for HDAs into the file
along with the child nodes. Doing this allows the generated file to
be safely loaded into any houdini session, even if the assets used
in the file are not already loaded into the houdini session. Depending
on the use of the generated file, this information is often not
required and makes the files unnecessarily large.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the nodes or network boxes
are node children of this node, or if the file could not be written to.
Raises [hou.PermissionError](PermissionError.html) if you do not have permission to read
the contents of this node.

Given a sequence of child items (nodes, network boxes, sticky notes, etc),
save a file containing those items.

`saveChildrenToFile(nodes, network_boxes, file_name)`

Combines separate lists of nods and network boxes into a single sequence,
and calls [hou.Node.saveItemsToFile](Node.html#saveItemsToFile). This method is provided for
backward compatibility. New code should call `saveItemsToFile` directly.

nodes

A sequence of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")s that are children of this node.

network\_boxes

A sequence of [hou.NetworkBox](NetworkBox.html "Represents a network box.")es that are contained in this node.
Note that the contents of the network boxes are not automatically
saved, so it is up to you to put them in the list of nodes.

Combines separate lists of nods and network boxes into a single sequence,
and calls hou.Node.saveItemsToFile.

`loadItemsFromFile(file_name, ignore_load_warnings=False)`

Load the contents of a file (saved with [hou.Node.saveItemsToFile](Node.html#saveItemsToFile))
into the contents of this node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file does not exist or it is not
the correct type of file. Raises [hou.PermissionError](PermissionError.html) if this
node is a locked instance of a digital asset. Raises [hou.LoadWarning](LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.")
if the load succeeds but with warnings and `ignore_load_warnings` is
`False`.

Load the contents of a file (saved with hou.Node.saveItemsToFile)
into the contents of this node.

`loadChildrenFromFile(file_name, ignore_load_warnings=False)`

Calls [hou.Node.loadItemsFromFile](Node.html#loadItemsFromFile). Provided for backward
compatibility. New code should call `loadItemsFromFile` directly.

Calls hou.Node.loadItemsFromFile.

`asCode(brief=False, recurse=False, save_channels_only=False, save_creation_commands=True, save_keys_in_frames=False, save_outgoing_wires=False, save_parm_values_only=False, save_spare_parms=True, save_box_membership=True, function_name=None)` → `str`

Prints the Python code necessary to recreate a node.

`brief`

Do not set values if they are the parameter’s default. Applies to the
contents of the node if either recurse or save\_box\_contents is True.

`recurse`

Recursively apply to the entire operator hierarchy.

`save_box_contents`

Script the contents of the node.

`save_channels_only`

Only output channels. Applies to the contents of the node if either
recurse or save\_box\_contents is True.

`save_creation_commands`

Generate a creation script for the node. If set to False, the
generated script assumes that the network box already exists. When set
to True, the script will begin by creating the network box.

`save_keys_in_frames`

Output channel and key times in samples (frames) instead of seconds.
Applies to the contents of the node if either recurse or
save\_box\_contents is True.

`save_parm_values_only`

Evaluate parameters, saving their values instead of the expressions.
Applies to the contents of the node if either recurse or
save\_box\_contents is True.

`save_spare_parms`

Save spare parameters as well. When save\_creation\_commands is True,
commands for creating spare parameters will also be output. Applies to
the contents of the node if either recurse or save\_box\_contents is
True.

`save_box_membership`

Output code to add the root item to its parent network box, if any.

`function_name`

If a function\_name is specified, the output will be wrapped in a Python
function.

Prints the Python code necessary to recreate a node.

`addEventCallback(event_types, callback)`

Registers a Python callback that Houdini will call whenever a particular action, or event, occurs on *this particular node instance*.

Callbacks only persist for the current session. For example, they are not saved to the `.hip` file. If you want persistent callbacks in every session, you can add them in code in `456.py` (runs when the user opens a `.hip` file). See [where to add Python scripting](../locations.html "Various places in Houdini where you can customize behavior using Python scripting.") for more information.

`event_types`

A sequence of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") enumeration values describing the event types that will cause Houdini to call the `callback` function.

`callback`

A callable Python object, such as a function or bound method. Houdini will call this function whenever one of the event types in `event_types` occurs.

Houdini calls the function with an `event_type` keyword argument containing the [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") value corresponding to the event that triggered the callback.

Houdini will pass additional keyword arguments depending on the event type. For example, in a callback for the `ParmTupleChanged` event, Houdini will pass a `parm_tuple` keyword argument containing a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") reference to the parameter that changed. See [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") for the extra arguments (if any) passed for each event type.

You can add `**kwargs` to the argument list to accept all keyword arguments, to allow the same callback to be used for different events, or to be safe from future changes:

```
def event_callback(event_type, **kwargs):
    ...
```

Note

If you try to add the exact same callback function more than once, Houdini will still only call the function only once in response to an event. However, it may be useful to “add” the same function if you want to register it with different `event_types`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the `event_types` list argument is
empty.

The following example shows to set up a function that’s called whenever a certain node’s name changes:

```
def name_changed(node, event_type, **kwargs):
    print("The geometry object is now named", node.name())

hou.node("/obj/geo1").addEventCallback((hou.nodeEventType.NameChanged, ), name_changed)
```

See also [hou.Node.removeEventCallback](Node.html#removeEventCallback) and [hou.Node.removeAllEventCallbacks](Node.html#removeAllEventCallbacks).

Registers a Python callback that Houdini will call whenever a particular action, or event, occurs on this particular node instance.

`removeEventCallback(event_types, callback)`

Given a callback that was previously added on this node and a sequence
of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") enumerated values, remove those event types from
the set of event types for the callback. If the remaining set of event
types is empty, the callback will be removed entirely from this node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback had not been previously
added.

See [hou.Node.addEventCallback](Node.html#addEventCallback) for more information.

Given a callback that was previously added on this node and a sequence
of hou.nodeEventType enumerated values, remove those event types from
the set of event types for the callback.

`addParmCallback(callback, parm_names)`

Registers a Python callback that Houdini will call whenever a parameter in
`parm_names` changes on *this particular node instance*. This is can be faster
than filtering the parameter names in a callback installed with
[hou.Node.addEventCallback](Node.html#addEventCallback) if you only care about some parameters or if
the node has many parameters.

`callback`

A callable Python object, such as a function or bound method. Houdini will call this function whenever one of the event types in `event_types` occurs.

`parm_names`

All list of parameter names.

See [hou.Node.addEventCallback](Node.html#addEventCallback) for more information.

Registers a Python callback that Houdini will call whenever a parameter in
parm\_names changes on this particular node instance.

`removeAllEventCallbacks()`

Remove all event callbacks for all event types from this node.

See [hou.Node.addEventCallback](Node.html#addEventCallback) for more information.

Warning

`removeAllEventCallbacks` should be used carefully, especially
with viewer states as it may cause functionality to silently
stop working when entering a state.

Remove all event callbacks for all event types from this node.

`eventCallbacks()` → `tuple` of (`tuple` of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes."), callback)

Return a tuple of all the Python callbacks that have been registered with
this node with calls to [hou.Node.addEventCallback](Node.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with
this node with calls to hou.Node.addEventCallback.

`setCachedUserData(name, value)`

Add/set a named value on this node instance. Unlike `setUserData`,
values set using this method are not saved with the hip file.

`name`:
A unique name (key) for the user-defined data. By using different
names, you can attach multiple pieces of user-defined data to a node.
`value`:
The value to store. Unlike `setUserData`, this value may be any Python
object.

This name/value pair is not stored with the hip file. It is useful for
nodes implemented in Python that want to save temporary values between
cooks, to avoid recomputing them on subsequent cooks.

The following example illustrates how to set, access, and delete
cached user-defined data:

```
>>> n = hou.node("/obj").createNode("geo")
>>> n.setCachedUserData("my data", [1, 2, {"a": "b", "c": "d"}])
>>> n.cachedUserData("my data")
[1, 2, {'a': 'b', 'c': 'd'}]
>>> n.cachedUserDataDict()
{'my data': [1, 2, {'a': 'b', 'c': 'd'}]}
>>> n.destroyCachedUserData("my data")
>>> n.cachedUserDataDict()
{}
>>> print n.cachedUserData("my data")
None
```

See [per-node user-defined data](../nodeuserdata.html "You can use HOM to store and retrieve arbitrary data on individual nodes.") for more information
and examples.

Add/set a named value on this node instance.

`cachedUserDataDict()` → `dict` of `str` to any python object`

Return a dictionary containing all the user-defined name/string pairs
for this node.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

Return a dictionary containing all the user-defined name/string pairs
for this node.

`cachedUserData(name)` → any python obect or `None`

Return the user-defined cached data with this name, or `None` if no data
with this name exists.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

This method can be implemented as follows:

```
def cachedUserData(self, name):
    return self.cachedUserDataDict().get(name)
```

Note that `None` is a valid value for a key, so the most reliable way to
check if a key is valid is to check if it is in the result of
`cachedUserDataDict`:

```
>>> n = hou.node("/obj").createNode("geo")
>>> n.cachedUserDataDict()
{}
>>> print n.cachedUserData("foo")
None
>>> "foo" in n.cachedUserDataDict()
False
>>> n.setCachedUserData("foo", None)
>>> n.cachedUserDataDict()
{'foo': None}
>>> print n.cachedUserData("foo")
None
>>> "foo" in n.cachedUserDataDict()
True
```

Return the user-defined cached data with this name, or None if no data
with this name exists.

`destroyCachedUserData(name, must_exist=True)`

Remove the user-defined cached data with this name.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no user data with this name exists
and must\_exist is True.

Remove the user-defined cached data with this name.

`clearCachedUserDataDict()`

Remove all user-defined cached data.

See [hou.Node.setCachedUserData](Node.html#setCachedUserData) for more information.

Remove all user-defined cached data.

`dataBlockKeys(blocktype)` → `tuple` of `str`

Return the names of all data blocks stored on this node that are of the
data type specified by the `blocktype` parameter.

Data blocks are similar to user data in that they can contain any extra
data that may be useful to attach to a specific node. They differ from user
data in that data blocks are designed to more efficiently handle large
blocks of data. Data blocks can also contain binary data, and have a data
type associated with each block.

Return the names of all data blocks stored on this node that are of the
data type specified by the blocktype parameter.

`dataBlockType(key)` → `str`

Return the data type of the block specified by the `key` parameter.

Raises [hou.ValueError](ValueError.html) if the provided key is not associated with any
data block on this node.

Return the data type of the block specified by the key parameter.

`dataBlock(key)` → `str` for Python 2, `bytes` for Python 3

Returns the data block as a binary string stored under
the given key. This method will only work if the specified data block is
has a type that can be represented by a python object. Otherwise None is
returned.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

Raises [hou.ValueError](ValueError.html) if the provided key is not associated with any
data block on this node.

Returns the data block as a binary string stored under
the given key.

`setDataBlock(key, block, block_type=None)`

Stores the provided data block on the node under the provided key name,
marking it with the provided data type.

Passing an empty string as the block value will remove any data block with
the specified key. Data blocks can also be removed with the
`removeDataBlock()` method.

The blocktype string argument requires a C++/HDK plugin to interpret data blocks and turn them into C++ objects. If you're using Python to get and set data blocks, leave the blocktype empty.

Stores the provided data block on the node under the provided key name,
marking it with the provided data type.

`removeDataBlock(key)`

Removes any existing data block on the node with the specified key. If
there is no data block with this key, this method does nothing.

Removes any existing data block on the node with the specified key.

`simulation()` → [hou.DopSimulation](DopSimulation.html "A dynamics simulation contained inside a DOP network node.")

Return the simulation defined by this DOP network node. This raises
an exception if this is not a dop network.

Return the simulation defined by this DOP network node.

`findNodesThatProcessedObject(dop_object)` → `tuple` of [hou.DopNode](DopNode.html "Represents a dynamics node.")

Given a [hou.DopObject](DopObject.html "A type of DOP data that contains an object in the simulation."), return a tuple of DOP nodes that processed
that object. This raises an exception if this is not a dopnetwork.

Given a hou.DopObject, return a tuple of DOP nodes that processed
that object.

`selectNextVisibleWorkItem()`

If a work item is selected, selects the next visible work item

If a work item is selected, selects the next visible work item

`selectPreviousVisibleWorkItem()`

If a work item is selected, selects the previous work item

If a work item is selected, selects the previous work item

`deselectWorkItem()`

Deselects the active work item if this node is inside or contains the TOP
network with the currently selected work item.

Deselects the active work item if this node is inside or contains the TOP
network with the currently selected work item.

`setCurrentTOPPage(page_index)`

If a TOP node can’t display all work items, sets which
work item subset (page) will be displayed

If a TOP node can’t display all work items, sets which
work item subset (page) will be displayed

`addMessage(message)`

Add an info message badge to the node

`message`

A string containing the info message to show on the node.

Note

This should only be called on the currently cooking node within a cook.

Add an info message badge to the node

`addWarning(message)`

Add a warning badge to the node

`message`

A string containing the warning message to show on the node.

Note

This should only be called on the currently cooking node within a cook.

Add a warning badge to the node

`addError(message, severity=Hom:hou.severityType.Error)`

Add an error badge to the node

`message`

A string containing the error message to show on the node.

`severity`

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") object that specifies the severity level

Note

This should only be called on the currently cooking node within a cook.

Add an error badge to the node

`inputsWithIndices(ignore_network_dots=False, ignore_subnet_indirect_inputs=False, use_names=False) -> Sequence[hou.OpNode, int | str, int | str]]`

Returns a sequence of tuples representing each *connected* input of this node, where each tuple has three items:

- A `hou.OpNode` instance representing the node connected to this input.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of **the upstream node’s output** that is connected to this input.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of this input.

`ignore_network_dots`

Ignore any network dots connected to each input and return the nearest upstream node instead.

`ignore_subnet_indirect_inputs`

If an input is connected to a subnet input, return the node connected to the subnet in the parent network instead of the subnet input pseudo-node.

`use_names`

Return the internal names of the connections instead of their indices.

Returns a sequence of tuples representing each connected input of this node, where each tuple has three items:

`outputsWithIndices(ignore_network_dots=False, use_names=False) -> Sequence[hou.OpNode, int | str, int | str]]`

Returns a sequence of tuples representing each *connected* output of this node, where each tuple has three items:

- A `hou.OpNode` instance representing the node connected to this output.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of the output.
- An int representing the index (or a string representing the internal name, depending on the `use_names` argument) of **the downstream node’s input** that is connected to this input.

`ignore_network_dots`

Ignore any network dots connected to each input and return the nearest upstream node instead.

`use_names`

Return the internal names of the connections instead of their indices.

Returns a sequence of tuples representing each connected output of this node, where each tuple has three items:

`asData(nodes_only=False, children=False, editables=False, inputs=False, outputs=False, position=False, flags=False, parms: Union[bool, Sequence[hou.ParmTuple], Sequence[str]] = True, sparparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing this node.

Returns a JSON-like data structure representing this node.

`setFromData(data: dict[str, Any], clear_content=False, force_item_creation=True, parms=True, parmtemplates=True, children=True, editables=True, skip_notes=False) -> None`

Updates the parameters, options, and contents of this node from `data`, as returned by `OpNode.asData()`.

Updates the parameters, options, and contents of this node from data, as returned by OpNode.asData().

`parmsAsData(values=True, parms=True, default_values=False, evaluate_values=False, locked=True, brief=True, multiparm_instances=True, metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data strcture representing this node’s parameters.

Returns a JSON-like data strcture representing this node’s parameters.

`setParmsFromData(data: dict[str, Any]) -> None`

Updates the parameters on this node from `data`, as returned by `OpNode.parmsAsData()`.

Updates the parameters on this node from data, as returned by OpNode.parmsAsData().

`childrenAsData(nodes_only=False, children=True, editables=True, inputs=True, outputs=False, position=True, flags=True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data strcture representing the contents of this node.

Returns a JSON-like data strcture representing the contents of this node.

`setChildrenFromData(clear_content=True, external_connections=True, start_position: hou.Vector2 = None, force_item_creation=True, parms=True,parmtemplates=True, children=True editables=True, skip_notes=False) -> None`

Replaces or updates the content of this node using `data`, as returned by `OpNode.childrenAsData()`.

Replaces or updates the content of this node using data, as returned by OpNode.childrenAsData().

`editablesAsData(nodes_only=False, children=True, editables=True, inputs=True, outputs=False, position=True, flags=True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the contents of any editable dive targets inside this node.

Returns a JSON-like data structure representing the contents of any editable dive targets inside this node.

`setEditablesFromData(clear_content=True, external_connections=True, start_position: hou.Vector2 = None, force_item_creation=True, parms=True,parmtemplates=True, children=True editables=True, skip_notes=False) -> None`

Replaces or updates the content of any editable dive targets inside this node using `data`, as returned by `OpNode.childrenAsData()`.

Replaces or updates the content of any editable dive targets inside this node using data, as returned by OpNode.childrenAsData().

`createDecorationItemsFromData(data: dict[str, Any]) -> None`

Create the network items represented by `data` as “decorations” with this node as the target. See [decoration recipes](../../network/recipes.html#decoration) for more information.

Create the network items represented by data as decorations with this node as the target.

`parmTemplatesAsData(name: str = "", children=True, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the parameter template group of this node.

Returns a JSON-like data structure representing the parameter template group of this node.

`appendParmTemplatesFromData(data: dict[str, Any], rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and adds them to this node’s parameter template group, after existing parameters.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and adds them to this node’s parameter template group, after existing parameters.

`replaceParmTemplatesFromData(data: dict[str, Any]) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and replaces any existing parameters with the same names on this node.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and replaces any existing parameters with the same names on this node.

`insertParmTemplatesBeforeFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts them before the parameter named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts them before the parameter named parm\_name.

`insertParmTemplatesAfterFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True)`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts them after the parameter named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts them after the parameter named parm\_name.

`appendParmTemplatesToFolderFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts at the start of the folder named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts at the start of the folder named parm\_name.

`prependParmTemplatesToFolderFromData(data: dict[str, Any], parm_name: str, rename_conflicts=True) -> None`

Creates spare parameters from the `data` (as returned by `OpNode.parmTemplatesAsData()`), and inserts at the start of the folder named ‹parm\_name›.

Creates spare parameters from the data (as returned by OpNode.parmTemplatesAsData()), and inserts at the start of the folder named parm\_name.

`inputsAsData(ignore_network_dots=False, ignore_subnet_indirect_inputs=False, use_names=False) -> Sequence[dict[str, Any]]`

Returns a JSON-like data structure representing this node’s input connections.

Returns a JSON-like data structure representing this node’s input connections.

`setInputsFromData(data: dict[str, Any]) -> None`

Creates input wires on this node from `data`, as returned by `OpNode.inputsAsData()`.

Creates input wires on this node from data, as returned by OpNode.inputsAsData().

`outputsAsData(ignore_network_dots=False, ignore_subnet_indirect_inputs=False, use_names=False) -> Sequence[dict[str, Any]]`

Returns a JSON-like data structure representing this node’s output connections.

Returns a JSON-like data structure representing this node’s output connections.

`setOutputsFromData() -> None`

Creates output wires on this node from `data`, as returned by `OpNode.inputsAsData()`.

Creates output wires on this node from data, as returned by OpNode.inputsAsData().

---

# hou.SopVerb

_Kind: unknown_



[hou](index.html)

# hou.SopVerb class

Represents the code of a surface node.

See [using a verb](../../model/verbs.html#using-a-verb) for more information.

## Methods 

`execute(destgeo, inputgeolist)`

Applies the verb to the giving destination [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").
The input list is a list of [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") corresponding to the
source node’s inputs. The parameters used in execution are whatever
was set with the setParms or loadParmsFromNode functions. The parameters
are initialized with the node defaults.

NOTE: Node defaults may change between versions.

Applies the verb to the giving destination hou.Geometry.

`executeAtTime(destgeo, inputgeolist, time, add_time_dep)`

Applies the verb to the giving destination [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") at a given
cooking time. The input list is a list of [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") corresponding
to the source node’s inputs. The parameters used in execution are whatever
was set with the setParms or loadParmsFromNode functions. The parameters
are initialized with the node defaults.

NOTE: Node defaults may change between versions.

Applies the verb to the giving destination hou.Geometry at a given
cooking time.

`loadParmsFromNode(sopnode)`

Initializes all the parameters of this verb from the parameters
of a specific [hou.SopNode](SopNode.html "Represents a surface node."). Useful for cloning an existing
node instance’s behavior.

Initializes all the parameters of this verb from the parameters
of a specific hou.SopNode.

`loadParmsFromNodeAtTime(sopnode, time)`

Initializes all the parameters of this verb from the parameters
of a specific [hou.SopNode](SopNode.html "Represents a surface node.") at a given time.
Useful for cloning an existing node instance’s behavior.

Initializes all the parameters of this verb from the parameters
of a specific hou.SopNode at a given time.

`parms()` → dictionary

Returns a dictionary of parameter name / value pairs currently
set on this verb. This will be the complete list understood,
including defaults. Multiparms are represented as a sub list of
dictionaries.

This uses ParmTuple names, not channel names.

Returns a dictionary of parameter name / value pairs currently
set on this verb.

`setParms(parmdictionary)`

Updates a subset of parmeters on this verb with those specified
in the dictionary. Exceptions are raised if attempts are made to
set non-existent parameters or with incorrect types.

This uses ParmTuple names, not channel names. So for a transform
you would use `xform.setParms({'t':(2,0,0)})` rather than `tx`.

Updates a subset of parmeters on this verb with those specified
in the dictionary.

`minNumInputs()` → integer

Returns the minimum number of geometry inputs required for this
verb to compute successfully.

Returns the minimum number of geometry inputs required for this
verb to compute successfully.

---

# hou.Surface

_Kind: unknown_



[hou](index.html)

# hou.Surface class

A Surface is a kind of geometry primitive (Prim object) that contains a
two dimensional grid of vertices (Vertex objects). How these vertices are
used depends on the type of surface: meshes, for example, use the vertices to
define a quadrilateral mesh, while NURBS surfaces use them as control
points.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.Surface** |

A [hou.Face](Face.html "A Face is a kind of geometry primitive (Prim object) that contains a
sequence of vertices (Vertex objects).  How these vertices are used depends on
the type of face; polygons, for example, use the vertices to define the
edges of the polygon, while NURBS curves use them as control points."), on the other hand, stores a sequence of vertices, and might
be a polygon or NURBS curve.

## Methods 

`numCols()`

Return the number of columns in the 2D array of vertices.

Return the number of columns in the 2D array of vertices.

`numRows()`

Return the number of rows in the 2D array of vertices.

Return the number of rows in the 2D array of vertices.

`vertex(u_index, v_index)`

Return an element in the 2D array of vertices, given the u (column)
and v (row) indices into the array.

Negative indices are allowed, in which case Houdini will index starting
from the last vertex.

For non-negative indices, this method is roughly equivalent to writing
`surf.vertices()[v_index * surf.numCols() + u_index]`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the u or v indices are invalid.

```
# Use a grid SOP to create a NURBS grid with 3 rows and 2 columns.
geo = hou.node("/obj").createNode("geo").createNode("grid").geometry()
grid_node = geo.sopNode()
grid_node.setDisplayFlag(True)
for name, value in ("type", "nurbs"), ("rows", 5), ("cols", 4):
    grid_node.parm(name).set(value)

# Print out the x positions of all the vertices in the surface.
surf = geo.iterPrims()[0]
for v_index in surf.numRows():
    for u_index in surf.numCols():
        print surf.vertex(u_index, v_index).point().position()[0],
    print
```

See also:

- [hou.Prim.vertices](Prim.html#vertices)
- [hou.Surface.verticesInCol](Surface.html#verticesInCol)
- [hou.Surface.verticesInRow](Surface.html#verticesInRow)
- [hou.Geometry.iterPrims](Geometry.html#iterPrims)

Return an element in the 2D array of vertices, given the u (column)
and v (row) indices into the array.

`verticesInCol(u_index)`

Given a u (i.e. column) index, return a tuple containing all the vertices
in that column.

See also [hou.Prim.vertices](Prim.html#vertices).

Given a u (i.e.

`verticesInRow(v_index)`

Given a v (i.e. row) index, return a tuple containing all the vertices
in that row.

See also [hou.Prim.vertices](Prim.html#vertices).

Given a v (i.e.

`addCol(after=-1)`

Add a column of vertices after the given u (i.e. column) index. You would
typically call this method from the code of a Python-defined SOP.

This method also adds one point per vertex added. The new points are
located at the origin until you move them.

The u (i.e. column) index `after` may be negative, in which case the
indexing starts from the end. By default, `after` is -1, meaning that
the new column will go after the last column. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the `after` index is invalid.

```
# This code will work from inside a Python SOP, but not from the Python
# shell.
def vertexPos(vertex):
    return hou.Vector3(vertex.point().position())

# Build a NURBS surface.
geo = hou.pwd().geometry()
surf = geo.createNURBSSurface(10, 10)

# Add a new column, and set the new point positions to the average of
# the adjacent point positions.
surf.addCol(after=7)
for v_index in range(surf.numRows()):
    vertex_before = surf.vertex(7, v_index)
    vertex_after = surf.vertex(9, v_index)
    surf.vertex(8, v_index).point().setPosition(
        (vertexPos(vertex_before) + vertexPos(vertex_after)) * 0.5)
```

Add a column of vertices after the given u (i.e.

`addRow(after=-1)`

Add a row of vertices after the given v (i.e. row) index. The new
vertices are located at the origin until you move them. You would
typically call this method from the code of a Python-defined SOP.

See [hou.Surface.addCol](Surface.html#addCol) for more information.

Add a row of vertices after the given v (i.e.

`positionAt(u, v)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given normalized (i.e. from 0 to 1) u and v values, returns the position
of the surface at that parametric location.

See the [surface\_wires cookbook example](../cookbook/surface_wires.html) for
an example.

Given normalized (i.e.

`normalAt(u, v)` → Vector3

Given normalized (i.e. from 0 to 1) u and v values, returns the normal
of the surface at that parametric location. The normal is a vector that
is perpendicular to the surface at that location.

The normal vector is normalized (i.e. it is a unit vector, so its length
is 1).

See the [surface\_wires cookbook example](../cookbook/surface_wires.html) for
an example.

Given normalized (i.e.

`attribValueAt(attrib_or_name, u, v, du=0, dv=0)` → `int`, `float`, `str` or `tuple`

Return an attribute value at a normalized (u, v) parametric position on
the surface. If du and dv are both 0, returns the interpolated attribute
value; otherwise, returns the (partial) derivative of the attribute value.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the attribute is not a point or vertex
attribute. If you want a primitive attribute value, it doesn’t vary across
the surface, so use [hou.Prim.attribValue](Prim.html#attribValue).

Return an attribute value at a normalized (u, v) parametric position on
the surface.

`isClosedInU()`

Return whether the first and last columns of vertices are connected.

A grid, for example, is open in both U and V. A tube is open in one of
U or V and closed in the other. A torus is closed in both U and V.

Return whether the first and last columns of vertices are connected.

`isClosedInV()`

Return whether the first and last rows of vertices are connected.

See [hou.Surface.isClosedInU](Surface.html#isClosedInU) for more information.

Return whether the first and last rows of vertices are connected.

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

---

# hou.VDB

_Kind: unknown_



[hou](index.html)

# hou.VDB class

A VDB is a kind geometry primitive (Prim object) that stores data in a three
dimensional grid of voxels.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.VDB** |

## Methods 

`sample(position)` → `float`

Given a sequence of three floats containing a 3D position, return the value
of the volume at that position. If the position is not in the middle of
a voxel, Houdini will interpolate using values from surrounding voxels.

See also [hou.VDB.voxel](VDB.html#voxel) and [hou.VDB.posToIndex](VDB.html#posToIndex).

Given a sequence of three floats containing a 3D position, return the value
of the volume at that position.

`samplev(position)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a sequence of three floats containing a 3D position, return the value
of the vector valued volume at that position. If the position is not in the
middle of a voxel, Houdini will interpolate using values from surrounding
voxels.

See also [hou.VDB.voxel](VDB.html#voxel) and [hou.VDB.posToIndex](VDB.html#posToIndex).

Given a sequence of three floats containing a 3D position, return the value
of the vector valued volume at that position.

`gradient(position)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a sequence of three floats containing a 3D position, return a
vector which points in the direction of the greatest rate of increase
of the volume’s value.

See [Wikipedia’s gradient page](http://en.wikipedia.org/wiki/Gradient) for more information.

Given a sequence of three floats containing a 3D position, return a
vector which points in the direction of the greatest rate of increase
of the volume’s value.

`voxel(index)` → `float`

Given a sequence of three integers containing a voxel index, return the
value of the corresponding voxel.

Given a sequence of three integers containing a voxel index, return the
value of the corresponding voxel.

`resolution()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Return the x, y, and z dimensions of [hou.VDB.activeVoxelBoundingBox](VDB.html#activeVoxelBoundingBox).
Since VDB volumes are sparse, this represents the virtual resolution of all
the voxels which have data (or are “active”).

Return the x, y, and z dimensions of hou.VDB.activeVoxelBoundingBox.

`indexToPos(index)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a sequence of three ints containing an index into the voxel array,
return the corresponding 3D position of the middle of that voxel.

Given a sequence of three ints containing an index into the voxel array,
return the corresponding 3D position of the middle of that voxel.

`posToIndex(position)` → `tuple` of `int`

Given a sequence of three floats containing a 3D position, return a tuple
of three ints containing the corresponding index into the voxel array.

Given a sequence of three floats containing a 3D position, return a tuple
of three ints containing the corresponding index into the voxel array.

`isSDF()` → `bool`

Return whether or not the volume should be semantically treated as a signed
distance field. If true, the volume can be thought of as representing a
closed surface, where the negative voxel values are inside, the positive
voxel values are outside, and voxels on the surface are zero.

For VDB volumes, there is typically only a 3 voxel radius around the
surface where there exists data.

Return whether or not the volume should be semantically treated as a signed
distance field.

`isHeightField()` → `bool`

Return whether or not the volume is flagged as a heightfield.
While VDBs are never heightfields, this allows for volumes and
VDBs to be treated interchangeably.

Return whether or not the volume is flagged as a heightfield.

`volumeAverage()` → `float`

Return the average value of all active voxels.

Return the average value of all active voxels.

`volumeMin()` → `float`

Return the minimum value of all active voxels.

Return the minimum value of all active voxels.

`volumeMax()` → `float`

Return the maximum value of all active voxels.

Return the maximum value of all active voxels.

`transform()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Return a 3×3 matrix containing the scale and rotation transformations
for this volume.

Note that the position information for the volume can be obtained by
calling `volume.vertex(0).point().position()`.

The following function returns a 4×4 transformation matrix for the volume
that includes the translation:

```
def fullTransform(volume):
    return (hou.Matrix4(volume.transform()) *
        hou.hmath.buildTranslate(volume.vertex(0).point().position()))
```

Note

You need to get the object node’s transform to get to worldspace.

Return a 3×3 matrix containing the scale and rotation transformations
for this volume.

`taper()` → `int`

Returns the taper value of the volume’s transform. For untapered
transforms, this value will be 1.

Returns the taper value of the volume’s transform.

`isEmpty()` → `bool`

Returns whether the VDB volume has no data.

Returns whether the VDB volume has no data.

`activeVoxelCount()` → `int`

Returns the number of active voxels in the volume.

Returns the number of active voxels in the volume.

`activeVoxelBoundingBox()` → `hou.BoundingBox`

Returns the smallest exclusive bounding box within the VDB volume that has
active voxels.

Returns the smallest exclusive bounding box within the VDB volume that has
active voxels.

`voxelSize()` → `hou.Vector3`

Returns the size of voxels within the VDB volume. All voxels will be of
this size for untapered volumes. For tapered volumes, this size represents
the size of voxel at the origin of the frustum.

Returns the size of voxels within the VDB volume.

`dataType()` → `hou.vdbData`

Returns the voxel data type within the VDB volume.

Returns the voxel data type within the VDB volume.

`voxelRange(range)` → tuple of bool, float, int, or hou.Vector3

Return a tuple containing the values of all voxels withing a bounding box
range. It is faster to call this method to retrieve all the voxels than it
is to loop through the voxel array in Python.

The result voxel type is determine by the underlying [hou.VDB.dataType](VDB.html#dataType).

This method can be approximately implemented as follows (though this Python
implementation is much slower):

```
def allVoxels(self):
    result = []
    xres, yres, zres = self.activeVoxelBoundingBox()
    for z in range(zres):
        for y in range(yres):
            for x in range(xres):
                result.append(self.voxel((x, y, z)))
    return tuple(result)
```

See also [hou.VDB.voxelRangeAsBool](VDB.html#voxelRangeAsBool),
[hou.VDB.voxelRangeAsFloat](VDB.html#voxelRangeAsFloat),
[hou.VDB.voxelRangeAsInt](VDB.html#voxelRangeAsInt),
[hou.VDB.voxelRangeAsVector3](VDB.html#voxelRangeAsVector3).

Return a tuple containing the values of all voxels withing a bounding box
range.

`voxelRangeAsBool(range)` → tuple of bool

Return a tuple containing the values of all voxels withing a bounding box
range. It is faster to call this method to retrieve all the voxels than it
is to loop through the voxel array in Python.

See help for [hou.VDB.voxelRange](VDB.html#voxelRange) for implementation details.

Return a tuple containing the values of all voxels withing a bounding box
range.

`voxelRangeAsFloat(range)` → tuple of float

Return a tuple containing the values of all voxels withing a bounding box
range. It is faster to call this method to retrieve all the voxels than it
is to loop through the voxel array in Python.

See help for [hou.VDB.voxelRange](VDB.html#voxelRange) for implementation details.

Return a tuple containing the values of all voxels withing a bounding box
range.

`voxelRangeAsInt(range)` → tuple of int

Return a tuple containing the values of all voxels withing a bounding box
range. It is faster to call this method to retrieve all the voxels than it
is to loop through the voxel array in Python.

See help for [hou.VDB.voxelRange](VDB.html#voxelRange) for implementation details.

Return a tuple containing the values of all voxels withing a bounding box
range.

`voxelRangeAsVector3(range)` → tuple of hou.Vector3

Return a tuple containing the values of all voxels withing a bounding box
range. It is faster to call this method to retrieve all the voxels than it
is to loop through the voxel array in Python.

See help for [hou.VDB.voxelRange](VDB.html#voxelRange) for implementation details.

Return a tuple containing the values of all voxels withing a bounding box
range.

`vertex(index)`

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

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

---

# hou.Vertex

_Kind: unknown_



[hou](index.html)

# hou.Vertex class

Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.

This setup allows points to be shared between primitives. For example, a
polygon contains its own list of vertices that are not shared with other
primitives, but vertices in different polygons may refer to the same point.
When that point moves, the corresponding vertices on all adjacent polygons
will also move, preventing polygon edges from separating.

Note that you can use [hou.Vertex.point](Vertex.html#point) to retrieve a point from a vertex,
but there is no method to retrieve all the vertices referring to a point.
Houdini does not store this information internally, but you can derive it. The
best way to quickly retrieve this information is to build a dictionary mapping
all points to sets of vertices, and then reuse this dictionary in your
algorithm.

## Methods 

`attribValue(name_or_attrib)` → `int`, `float`, `str`, `tuple` or `dict`

Return the value store in this vertex for a particular attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object.

Looking an attribute value using a [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object is slightly
faster than looking it up by name. When looking up attribute values inside
a loop, look up the [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object outside the loop, and pass it
into this method.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name.

Return the value store in this vertex for a particular attribute.

`floatAttribValue(name_or_attrib)` → `float`

Return the vertex attribute value for a particular floating point
attribute. The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.")
object.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no attribute exists with this name
or the attribute is not float of size 1.

In most cases, you’ll just use [hou.Vertex.attribValue](Vertex.html#attribValue) to access
attribute values. Houdini uses this method internally to implement
attribValue.

Return the vertex attribute value for a particular floating point
attribute.

`floatListAttribValue(name_or_attrib)` → `tuple` of `float`

Return the vertex attribute value for a particular floating point
attribute. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The return value is a tuple of floats.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned.

See also [hou.Vertex.attribValue](Vertex.html#attribValue).

Return the vertex attribute value for a particular floating point
attribute.

`intAttribValue(name_or_attrib)` → `int`

Return the vertex attribute value for a particular integer
attribute of size 1. The attribute may be specified by name or by
[hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See [hou.Vertex.floatAttribValue](Vertex.html#floatAttribValue) for more
information.

Return the vertex attribute value for a particular integer
attribute of size 1.

`intListAttribValue(name_or_attrib)` → `tuple` of `int`

Return the vertex attribute value for a particular integer attribute.
The attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of ints. See [hou.Vertex.floatListAttribValue](Vertex.html#floatListAttribValue)
for more information.

Return the vertex attribute value for a particular integer attribute.

`stringAttribValue(name_or_attrib)` → `str`

Return the vertex attribute value for a particular string attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Vertex.floatAttribValue](Vertex.html#floatAttribValue) for more information.

Return the vertex attribute value for a particular string attribute.

`stringListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the vertex attribute value for a particular string attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of strings.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned.

See also [hou.Vertex.attribValue](Vertex.html#attribValue).

Return the vertex attribute value for a particular string attribute.

`dictAttribValue(name_or_attrib)` → `dict`

Return the vertex attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. See
[hou.Vertex.floatAttribValue](Vertex.html#floatAttribValue) for more information.

Return the vertex attribute value for a particular dictionary attribute.

`dictListAttribValue(name_or_attrib)` → `tuple` of `str`

Return the vertex attribute value for a particular dictionary attribute. The
attribute may be specified by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object. The
return value is a tuple of dictionaries.

It is valid to call this method when the attribute’s size is 1. In this
case, a tuple with one element is returned. See
[hou.Vertex.floatAttribValue](Vertex.html#floatAttribValue) for more information.

Return the vertex attribute value for a particular dictionary attribute.

`setAttribValue(name_or_attrib, attrib_value)`

Store an attribute value in this vertex. The attribute may be specified
by name or by [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object, and must be an existing vertex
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

Store an attribute value in this vertex.

`attribType()` → [hou.attribType](attribType.html "Enumeration of geometry attribute types.") enum value

Return the enumerated value [hou.attribType.Vertex](attribType.html#Vertex). Points,
primitives, vertices, and geometry support the same set of methods for
querying their attributes, and this method is one of them.

See also:

- [hou.Point.attribType](Point.html#attribType)
- [hou.Prim.attribType](Prim.html#attribType)
- [hou.Geometry.attribType](Geometry.html#attribType)
- [hou.attribType](attribType.html "Enumeration of geometry attribute types.")

Return the enumerated value hou.attribType.Vertex.

`point()` → [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.")

Return the [hou.Point](Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") object that this vertex refers to. Each
vertex refers to exactly one point.

Return the hou.Point object that this vertex refers to.

`prim()` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.")

Return the [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") object containing this vertex.

If the primitive is a face, use [hou.Prim.vertices](Prim.html#vertices) to access the other
vertices in the primitive. If it is a surface, use
[hou.Surface.vertex](Surface.html#vertex), [hou.Surface.numRows](Surface.html#numRows), and
[hou.Surface.numCols](Surface.html#numCols).

Return the hou.Prim object containing this vertex.

`geometry()` → `Geometry`

Return the [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing this vertex.

Return the hou.Geometry object containing this vertex.

`number()` → `int`

Return the number of this vertex within its primitive.
Vertices in the same primitive are numbered sequentially starting from 0,
and the vertices returned by [hou.Prim.vertices](Prim.html#vertices) are in order by their
number.

Return the number of this vertex within its primitive.

`linearNumber()` → `int`

Return the number of this vertex within its whole detail.
Vertices in the detail are sometimes in the same order as they occur
in primitives, but this is often **not** true. Linear vertex numbers
in a detail are sequential, starting from 0, and ending with one
less than the total number of vertices in the detail.
This can be useful so that a function that can be applied to point, vertex,
primitive, or detail attributes doesn’t have to take two numbers just
to handle the vertex case.

Return the number of this vertex within its whole detail.

---

# hou.VertexGroup

_Kind: unknown_



[hou](index.html)

# hou.VertexGroup class

A named group of vertices inside a Geometry object.

Vertex groups reside inside the geometry, and each vertex group has a unique name.

Groups are either ordered or unordered. When asking for the contents of an
ordered group, the results will be returned in the order they were added to
to the group. For an unordered group, the results will be returned in an
arbitrary order (though it is normally arranged by increasing vertex number).
When creating a group using the group SOP, use the ‹Create Ordered› checkbox
to create an ordered group. When creating one from Python, Use the
`is_ordered` parameter of [hou.Geometry.createVertexGroup](Geometry.html#createVertexGroup) to control
whether a group is ordered.

See [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") for more information about vertices. See also
[hou.PrimGroup](PrimGroup.html "A named group of primitives inside a Geometry object."), [hou.PointGroup](PointGroup.html "A named group of points inside a Geometry object."), and [hou.EdgeGroup](EdgeGroup.html "A named group of edges inside a Geometry object.").

## Methods 

`name()`

Return the name of the group. Each vertex group has a unique name.

Return the name of the group.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Return the geometry object containing this group.

Return the geometry object containing this group.

`vertices()` → `tuple` of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Return the contents of this group.

See also [hou.VertexGroup.iterVertices](VertexGroup.html#iterVertices).

Return the contents of this group.

`iterVertices()` → generator of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")

Return a generator that iterates through all the contents of this group.

Whereas [hou.VertexGroup.vertices](VertexGroup.html#vertices) allocates and returns a tuple of all
the vertices in the group, this method returns a generator object that will
yield [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") objects on demand.

Return a generator that iterates through all the contents of this group.

`contains(vertex)` → `bool`

Return whether or not a vertex is in this group.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the vertex belongs to a different
geometry object than this group.

Return whether or not a vertex is in this group.

`vertexCount()` → `int`

Returns the number of vertices in this group.

Returns the number of vertices in this group.

`isOrdered()` → `bool`

Returns whether or not this group is ordered.

Returns whether or not this group is ordered.

`add(vertex_or_list_or_vertex_group)`

If given a [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") or a list of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")'s, add the vertex (vertices)
to the group. If given a [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object."), merge the contents of the
other vertex group with this group (the other group is unaffected). You
would typically call this method from the code of a Python-defined SOP.

It is ok to add vertices to the group that were already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the vertex or vertex group belong to a
different geometry object than this group.

If given a hou.Vertex or a list of hou.Vertex's, add the vertex (vertices)
to the group.

`remove(vertex_or_list_or_vertex_group)`

If given a [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.") or a list of [hou.Vertex](Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
exactly one Prim, and references exactly one Point.")'s, remove the vertex
from the group. If given a [hou.VertexGroup](VertexGroup.html "A named group of vertices inside a Geometry object."), remove all vertices in the
other group from this group (the other group is unaffected). You would
typically call this method from the code of a Python-defined SOP.

It is not an error to try to remove a vertex from the group that wasn’t
already in the group.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the vertex belongs to a different
geometry object than this group.

If given a hou.Vertex or a list of hou.Vertex's, remove the vertex
from the group.

`clear()`

Remove all vertices from this group. You would typically call this method
from the code of a Python-defined SOP.

The vertices remain in the geometry; only the group is affected.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove all vertices from this group.

`destroy()`

Remove this group from the geometry. You would typically call this method
from the code of a Python-defined SOP.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Remove this group from the geometry.

`options()` → `dict` of `str` to `bool`, `int`, `float`, `str`

Return a dictionary containing the extra options attached to this
vertex group.

Note that the contents of this dictionary are saved to geometry files.

See also [hou.VertexGroup.option](VertexGroup.html#option), [hou.VertexGroup.setOption](VertexGroup.html#setOption) and
[hou.VertexGroup.removeOption](VertexGroup.html#removeOption).

Return a dictionary containing the extra options attached to this
vertex group.

`option(name)` → `bool`, `int`, `float`, `str`, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."), [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), tuple of `int`, or tuple of `float`

Return the value of an individual option, on `None` if no such option
exists.

See also [hou.VertexGroup.options](VertexGroup.html#options), [hou.VertexGroup.setOption](VertexGroup.html#setOption) and
[hou.VertexGroup.removeOption](VertexGroup.html#removeOption).

Return the value of an individual option, on None if no such option
exists.

`optionType(name)` → [hou.fieldType](fieldType.html "Enumeration of field types.") enum value

Return a [hou.fieldType](fieldType.html "Enumeration of field types.") enumerated value that describes the type
of data stored in an option. Returns `hou.fieldType.NoSuchField` if
no field exists with that name.

Return a hou.fieldType enumerated value that describes the type
of data stored in an option.

`setOption(name, value, type_hint = hou.fieldType::NoSuchField)`

Set an entry in the dictionary of options. See
[hou.VertexGroup.options](VertexGroup.html#options) for more information.

name

The name of the option to set.

value

An integer, float, string, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."),
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."),
[hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values."), or sequence of numbers.

type\_hint

Used to determine the exact [hou.fieldType](fieldType.html "Enumeration of field types.") desired when the
specified value type is not enough to unambiguously determine it.

Set an entry in the dictionary of options.

`removeOption(name)`

Remove an entry in the dictionary of options. See
[hou.VertexGroup.options](VertexGroup.html#options) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is no entry in the dictionary
with this name.

Remove an entry in the dictionary of options.

`dataId()`

Returns the data id that represents the contents of this group.

Returns the data id that represents the contents of this group.

`incrementDataId()`

Increment the data id to indicate that the contents of this group has
changed.

Increment the data id to indicate that the contents of this group has
changed.

---

# hou.Volume

_Kind: unknown_



[hou](index.html)

# hou.Volume class

A Volume is a kind geometry primitive (Prim object) storing a three
dimensional array of voxels.

|  |  |
| --- | --- |
| Inheritance | - [hou.Prim](Prim.html)  - **hou.Volume** |

## Methods 

`resolution()` → `tuple` of `int`

Return the x, y, and z dimensions of the volume. For example, a resolution
of (10, 20, 30) means the volume is 10 voxels in x by 20 voxels in y by
30 voxels in z.

Return the x, y, and z dimensions of the volume.

`sample(position)` → `float`

Given a sequence of three floats containing a 3D position, return the value
of the volume at that position. If the position is not in the middle of
a voxel, Houdini will interpolate using values from surrounding voxels.

See also [hou.Volume.voxel](Volume.html#voxel) and [hou.Volume.posToIndex](Volume.html#posToIndex).

Given a sequence of three floats containing a 3D position, return the value
of the volume at that position.

`gradient(position)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a sequence of three floats containing a 3D position, return a
vector which points in the direction of the greatest rate of increase
of the volume’s value.

See [Wikipedia’s gradient page](http://en.wikipedia.org/wiki/Gradient) for
more information.

Given a sequence of three floats containing a 3D position, return a
vector which points in the direction of the greatest rate of increase
of the volume’s value.

`voxel(index)` → `float`

Given a sequence of three integers containing a voxel index, return the
value of the corresponding voxel.

```
>>> volume_sop = hou.node("/obj").createNode("geo").createNode("volume")
>>> volume_sop.parm("initialval1").set(0.3)
>>> volume = volume_sop.geometry().prims()[0]
>>> volume.resolution()
(10, 10, 10)
>>> volume.voxel((0, 0, 0))
0.3
```

Given a sequence of three integers containing a voxel index, return the
value of the corresponding voxel.

`setVoxel(index, value)`

Set the value of a voxel. You would typically call this method from the
code of a Python-defined SOP.

index

A sequence of three integers containing a voxel index. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the values in index are out
of range.

value

A float containing the voxel’s new value.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

Set the value of a voxel.

`allVoxels()` → tuple of float

Return a tuple of floats containing the values of all voxels. It is faster
to call this method to retrieve all the voxels than it is to loop through
the voxel array in Python.

You can, for example, use Python’s Numpy library to perform operations on
the voxel data and then store the result back into the volume from a Python
SOP using [hou.Volume.setAllVoxels](Volume.html#setAllVoxels). Note that Numpy allows you to
reshape the flat tuple of floats to behave like a 3D matrix of floats.

This method can be approximately implemented as follows (though this Python
implementation is much slower):

```
def allVoxels(self):
    result = []
    xres, yres, zres = self.resolution()
    for z in range(zres):
        for y in range(yres):
            for x in range(xres):
                result.append(self.voxel((x, y, z)))
    return tuple(result)
```

See also [hou.Volume.allVoxelsAsString](Volume.html#allVoxelsAsString),
[hou.Geometry.pointFloatAttribValues](Geometry.html#pointFloatAttribValues), and
[hou.Geometry.primFloatAttribValues](Geometry.html#primFloatAttribValues).

Return a tuple of floats containing the values of all voxels.

`allVoxelsAsString()` → `str` for Python 2, `bytes` for Python 3

Return a binary string representation of the floats
containing all the values of all voxels. This method is faster than
[hou.Volume.allVoxels](Volume.html#allVoxels), and you can use the `array` module to convert
the string into a Python sequence.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

This method provides a faster implementation of the following:

```
import array
def allVoxelsAsString(self):
    return array.array("f", self.allVoxels()).tostring()
```

You can convert the return value from this method to an array using the
following method:

```
import array
def allVoxelsAsArray(volume):
    a = array.array("f")
    a.fromstring(volume.allVoxelsAsString())
    return a
```

See [hou.Volume.allVoxels](Volume.html#allVoxels) for more information.

Return a binary string representation of the floats
containing all the values of all voxels.

`setAllVoxels(values)`

Set the value of all voxels in this volume. You would typically call this
method from the code of a Python-defined SOP.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the sequence of values is not exactly
the same as `self.resolution()[0] * self.resolution()[1] *
self.resolution()[2]`.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

See also [hou.Volume.allVoxels](Volume.html#allVoxels).

Set the value of all voxels in this volume.

`setAllVoxelsFromString(values)`

Set the value of all voxels in this volume from a string representation of
a sequence of single precision float values. This method is faster than
[hou.Volume.setAllVoxels](Volume.html#setAllVoxels).

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the length of the string is not exactly
the same as `self.resolution()[0] * self.resolution()[1] *
self.resolution()[2] * 4`.

See [hou.Volume.setAllVoxels](Volume.html#setAllVoxels) and [hou.Volume.allVoxelsAsString](Volume.html#allVoxelsAsString)
for more information.

The following example function accepts an `array.array("f")` and sets
the voxels to its contents:

```
def setAllVoxelsFromArray(volume, arr):
    assert(arr.typecode == "f")
    volume.setAllVoxelsFromString(arr)
```

Set the value of all voxels in this volume from a string representation of
a sequence of single precision float values.

`voxelSlice(plane, index)` → `tuple` of `float`

Return a tuple of floats containing the values of all voxels in a
particular slice. It is faster to call this method to retrieve a slice
than it is to loop through the voxel array in Python.

plane

The plane corresponding to this slice. This value must be either “xy”,
“xz”, or “yz”.

index

The index of this slice in the array. For example, if the plane is
“xy”, this index is the z value and the result will contain all values
in the voxel with this particular z value.

This method can be approximately implemented as follows (though this Python
implementation is much slower):

```
def voxelSlice(self, plane, index):
    result = []

    start = [0] * 3
    stop = list(self.resolution())

    slice_axis = {"xy": 2, "xz": 1, "yz": 0}[plane]
    start[slice_axis] = index
    stop[slice_axis] = index + 1

    for z in range(start[2], stop[2]):
        for y in range(start[1], stop[1]):
            for x in range(start[0], stop[0]):
                result.append(self.voxel((x, y, z)))
    return tuple(result)
```

See also [hou.Volume.voxelSliceAsString](Volume.html#voxelSliceAsString) and [hou.Volume.allVoxels](Volume.html#allVoxels).

Return a tuple of floats containing the values of all voxels in a
particular slice.

`voxelSliceAsString(plane, index)` → `str`

Return a binary string representation of the floats
containing all the values of voxels in a particular slice.

The returned binary string is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

See [hou.Volume.voxelSlice](Volume.html#voxelSlice) and [hou.Volume.allVoxelsAsString](Volume.html#allVoxelsAsString) for
more information.

Return a binary string representation of the floats
containing all the values of voxels in a particular slice.

`setVoxelSlice(values, plane, index)`

Set the value of the voxels in a particular slice of this volume. You
would typically call this method from the code of a Python-defined SOP.

values

A sequence of floats containing the new values for the slice.

plane

The plane corresponding to this slice. This value must be either “xy”,
“xz”, or “yz”.

index

The index of this slice in the array. For example, if the plane is
“xy”, this index is the z value and the result will contain all values
in the voxel with this particular z value.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the sequence of values is not equal to
the number of voxels in the slice.

Raises [hou.GeometryPermissionError](GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") if this geometry is not modifiable.

See also [hou.Volume.voxelSlice](Volume.html#voxelSlice). See
[hou.Volume.setVoxelSliceFromString](Volume.html#setVoxelSliceFromString) for an example.

Set the value of the voxels in a particular slice of this volume.

`setVoxelSliceFromString(values, plane, index)`

Set the value of the voxels in a particular slice of this volume. You
would typically call this method from the code of a Python-defined SOP.

values

A binary string representing of a sequence of floats containing the new
values for the slice.

Note that this method can accept more types that just a string: it can
receive any Python object that supports the buffer interface. In
particular, arrays from the `array` and `numpy` Python modules are
supported, so there is no need to first construct strings from those
arrays.

plane

The plane corresponding to this slice. This value must be either “xy”,
“xz”, or “yz”.

index

The index of this slice in the array.

See [hou.Volume.setVoxelSlice](Volume.html#setVoxelSlice) for more information.

The following example builds a volume from an compositing network sequence:

```
def buildVolumeFromCopSequence(
        cop_node, geo, voxel_depth, plane="C", component="r"):
    zres = int(cop_node.sequenceFrameLength())
    volume_bbox = hou.BoundingBox(*(
        0, 0, 0,
        cop_node.xRes(), cop_node.yRes(), zres) * voxel_depth)
    volume = geo.createVolume(
        cop_node.xRes(), cop_node.yRes(), zres, volume_bbox)

    for z in range(zres):
        pixels = cop_node.allPixelsAsString(
            plane, component,
            time=hou.frameToTime(z + cop_node.sequenceStartFrame()))
        volume.setVoxelSliceFromString(pixels, "xy", z)
```

Set the value of the voxels in a particular slice of this volume.

`posToIndex(position)` → `tuple` of `int`

Given a sequence of three floats containing a 3D position, return a tuple
of three ints containing the corresponding index into the voxel array.

Note that the returned index will be invalid if the position is outside
the volume. Use [hou.Volume.isValidIndex](Volume.html#isValidIndex) to determine if the index is
valid.

Given a sequence of three floats containing a 3D position, return a tuple
of three ints containing the corresponding index into the voxel array.

`indexToPos(index)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a sequence of three ints containing an index into the voxel array,
return the corresponding 3D position of the middle of that voxel.

Given a sequence of three ints containing an index into the voxel array,
return the corresponding 3D position of the middle of that voxel.

`isValidIndex(index)` → `bool`

Return whether or not a sequence of three ints containing an index into the
voxel array is valid, ie, within the bounds of the array.

This method can approximately be implemented as follows:

```
def isValidIndex(self, index):
    for i, maximum in zip(index, self.resolution()):
        if i < 0 or i >= maximum:
            return False
    return True
```

Return whether or not a sequence of three ints containing an index into the
voxel array is valid, ie, within the bounds of the array.

`isSDF()` → `bool`

Return whether or not the volume is flagged as a signed distance field.
Such volumes have a special border condition where out of bound reads will
add the distance to the bounding box to the streaked boundary condition.
They are also best to be semantically treated as signed distance fields.

Return whether or not the volume is flagged as a signed distance field.

`isHeightField()` → `bool`

Return whether or not the volume is flagged as a heightfield.
Such volumes are two dimensional and have the heightfield visualization
set.

Return whether or not the volume is flagged as a heightfield.

`volumeAverage()` → `float`

Return the average value of all voxels.

Return the average value of all voxels.

`volumeMin()` → `float`

Return the minimum value of all voxels.

Return the minimum value of all voxels.

`volumeMax()` → `float`

Return the maximum value of all voxels.

Return the maximum value of all voxels.

`transform()` → [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.")

Return a 3×3 matrix containing the scale and rotation transformations
for this volume.

Note that the position information for the volume can be obtained by
calling `volume.vertex(0).point().position()`.

The following function returns a 4×4 transformation matrix for the volume
that includes the translation:

```
def fullTransform(volume):
    return (hou.Matrix4(volume.transform()) *
        hou.hmath.buildTranslate(volume.vertex(0).point().position()))
```

Note

You need to get the node transform to get to worldspace.

Return a 3×3 matrix containing the scale and rotation transformations
for this volume.

`setTransform(matrix4)`

Given a 4×4 matrix, set the position, rotation, and scale of this volume.

Note that if you want to just set the translate portion of a volume to a
[hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), you could just call
`volume.vertex(0).point().setPosition(position)`.

Given a 4×4 matrix, set the position, rotation, and scale of this volume.

`vertex(index)`

A shortcut for `self.vertices()[index]`. You probably don’t need to
call this method.

This method supports negative indices to index from the end, just like
`self.vertices()[index]` would. Also, like Python’s indexing operator,
it will raise IndexError when the index is out of range.

A shortcut for self.vertices()[index].

`voxelSize()` → `hou.Vector3`

Returns the size of voxels within the volume. All voxels will be of
this size for untapered volumes.

Returns the size of voxels within the volume.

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

---

# hou.attribData

_Kind: unknown_



[hou](index.html)

# hou.attribData module

Enumeration of attribute data types.

## Values 

`hou.attribData.Int`

`hou.attribData.Float`

`hou.attribData.String`

`hou.attribData.Dict`

---

# hou.attribScope

_Kind: unknown_



[hou](index.html)

# hou.attribScope module

Enumeration of geometry attribute scope.

The scope of attribute data. All visible attributes have a public scope.
Private attributes are hidden from the [node info window](../../network/nodes.html#info)
and the [geometry spreadsheet](../../ref/panes/geosheet.html). Private attributes are
often not transferred when geometry is copied or merged.

## Values 

`hou.attribScope.Public`

`hou.attribScope.Private`

---

# hou.attribType

_Kind: unknown_



[hou](index.html)

# hou.attribType module

Enumeration of geometry attribute types.

Note that global attributes are also known as detail attributes.

The type of data (e.g. int, float, string) is called the attribute data type,
can correspond to [hou.attribData](attribData.html "Enumeration of attribute data types.").

See [hou.Geometry.addAttrib](Geometry.html#addAttrib) and [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") for more information.

## Values 

`hou.attribType.Point`

`hou.attribType.Prim`

`hou.attribType.Vertex`

`hou.attribType.Global`

---

# hou.componentLoopType

_Kind: unknown_



[hou](index.html)

# hou.componentLoopType module

Enumeration of component loop types.

## Values 

`hou.componentLoopType.Partial`

A partial loop connects the components provided in a path with each input
component acting as a way-point on the path. The loop will always start
with the first provided component and end with the last.

`hou.componentLoopType.Extended`

An extended loop is always created from just two components (or possibly
one edge component). It finds a path between these two components, then
extends that path at both ends. It extends each direction until it either
hits a boundary in the geometry, or finds its way back to the existing path.
Often the resulting path will neither start with the start component or end
with the end component.

`hou.componentLoopType.Closed`

A closed loop is always created from just two components (or possibly one
edge component). It always tries to find a path the goes from the starting
component, passes through the end component, and then continues on looking
for a path back to the starting component. The paths returned will
generally both start and end with the starting component.

---

# hou.geometryType

_Kind: unknown_



[hou](index.html)

# hou.geometryType module

Enumeration of geometry component types.

## Values 

`hou.geometryType.Points`

`hou.geometryType.Vertices`

`hou.geometryType.Edges`

`hou.geometryType.Breakpoints`

`hou.geometryType.Primitives`

---

# hou.groupScope

_Kind: unknown_



[hou](index.html)

# hou.groupScope module

Enumeration of geometry group scope.

The scope of group data. All visible groups have a public scope.
Private groups are hidden from the [node info window](../../network/nodes.html#info) and
the [geometry spreadsheet](../../ref/panes/geosheet.html). Private groups are not
transferred when geometry is copied or merged.

## Values 

`hou.groupScope.Public`

`hou.groupScope.Private`

---

# hou.keyHalf

_Kind: unknown_



[hou](index.html)

# hou.keyHalf module

Enumeration of the halves of a key, used when setting keyframe data in a Channel Primitive.

See [hou.ChannelPrim.setKeyValue](ChannelPrim.html#setKeyValue).

## Values 

`hou.keyHalf.In`

Used to set only the in (left) side of a key.

`hou.keyHalf.Out`

Used to set only the out (right) side of a key.

`hou.keyHalf.InOut`

Used to set both sides of a key.

---

# hou.primType

_Kind: unknown_



[hou](index.html)

# hou.primType module

Enumeration of primitive types.

## Values 

`hou.primType.Agent`

`hou.primType.AlembicRef`

`hou.primType.BezierCurve`

`hou.primType.BezierSurface`

`hou.primType.Circle`

`hou.primType.ChannelPrim`

`hou.primType.Custom`

Catch-all for all HDK-defined primitives types.

`hou.primType.Hexahedron`

Eight points that deform a cubic volume.

`hou.primType.Mesh`

`hou.primType.Metaball`

`hou.primType.NURBSCurve`

`hou.primType.NURBSSurface`

`hou.primType.PackedFragment`

`hou.primType.PackedGeometry`

`hou.primType.PackedPrim`

`hou.primType.ParticleSystem`

Obsolete type that represented particles, unconnected points are currently used for particles.

`hou.primType.PastedSurface`

Obsolete type to support NURBS that lie in the domain of other NURBS.

`hou.primType.Polygon`

`hou.primType.PolySoup`

`hou.primType.Sphere`

`hou.primType.Tetrahedron`

Four points that define a pyrmadial volume.

`hou.primType.TriangleBezier`

`hou.primType.TriangleFan`

Defines a triangle between the first point and each consecutive pair of points.

`hou.primType.TriangleStrip`

Defines a triangle between each consecutive triple of points.

`hou.primType.Tube`

`hou.primType.Unknown`

`hou.primType.VDB`

`hou.primType.Volume`

---

# hou.scaleInheritanceMode

_Kind: unknown_



[hou](index.html)

# hou.scaleInheritanceMode module

Enumeration of scale inheritance modes for transforms.

## Values 

`hou.scaleInheritanceMode.Default`

Simple inheritance: `world = local * parent_world`

`hou.scaleInheritanceMode.OffsetOnly`

Child doesn’t scale with the parent local scales, but local translation is
scaled:
`world = local_scale_rotates * parent_local_scales.inverted() * local_translates * parent_world`

`hou.scaleInheritanceMode.OffsetAndScale`

Local translation is scaled as before but parent local scaling is also
reapplied by the child in local space:
`world = parent_local_scales * local_scale_rotates * parent_local_scales.inverted() * local_translates * parent_world`

`hou.scaleInheritanceMode.ScaleOnly`

Local translation is not scaled, but parent local scaling is reapplied by
the child in local space:
`world = parent_local_scales * local * parent_local_scales.inverted() * parent_world`

`hou.scaleInheritanceMode.Ignore`

Child completely ignores any parent local scaling:
`world = local * parent_local_scales.inverted() * parent_world`

---

# hou.vdbData

_Kind: unknown_



[hou](index.html)

# hou.vdbData module

Enumeration of voxel data types.

See [hou.VDB](VDB.html "A VDB is a kind geometry primitive (Prim object) that stores data in a three
dimensional grid of voxels.").

## Values 

`hou.vdbData.Boolean`

`hou.vdbData.Float`

`hou.vdbData.Int`

`hou.vdbData.Vector3`

---
