# Parameters

# hou.Parm

_Kind: unknown_



[hou](index.html)

# hou.Parm class

A parameter in a node. Each parameter has a unique name within its node
and exists inside a parameter tuple.

## Methods 

## Animation 

`alias()` → `str`

Returns the parameter’s channel alias name.
Returns an empty string if no such name exists.

Returns the parameter’s channel alias name.

`setAlias(alias_name)`

Gives the parameter another name by which it can be referenced in
channels. You can pass in an empty string to remove an existing alias name.

Gives the parameter another name by which it can be referenced in
channels.

`isAutoscoped()` → `bool`

Returns whether this parameter’s autoscope property is on.

Returns whether this parameter’s autoscope property is on.

`isAutoSelected()` → `bool`

Returns whether this parameter’s autoselect property is on.

Returns whether this parameter’s autoselect property is on.

`deleteAllKeyframes()`

Removes all keyframes from this parameter.

This has no effect if there are no keyframes to delete. The value of the
parameter after all keyframes are removed will be the one it evaluated to
at the current frame.

This function will raise a hou.ObjectWasDeleted exception if it is invoked
on a parameter that does not exist in Houdini.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

See also [hou.Parm.deleteKeyframeAtFrame](Parm.html#deleteKeyframeAtFrame) and [hou.ParmTuple.deleteAllKeyframes](ParmTuple.html#deleteAllKeyframes).

Removes all keyframes from this parameter.

`deleteKeyframeAtFrame(frame)`

Removes a keyframe from this parameter at the given frame.

This function will raise a hou.ObjectWasDeleted exception if it is invoked
on a parameter that does not exist in Houdini.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

This function will raise a hou.OperationFailed exception the parameter doesn’t
have a keyframe at the given frame.

See also [hou.Parm.deleteAllKeyframes](Parm.html#deleteAllKeyframes).

Removes a keyframe from this parameter at the given frame.

`keyframes()` → tuple of [hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class.")

Returns the keyframes on this parameter.

Returns the keyframes on this parameter.

`keyframesAfter(frame)` → tuple of [hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class.")

Returns a tuple of keyframes on this parameter that occur at or after
`frame`. If no keyframes are found an empty tuple is returned.

Returns a tuple of keyframes on this parameter that occur at or after
frame.

`keyframesBefore(frame)` → tuple of [hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class.")

Returns a tuple of keyframes on this parameter that occur at or before
`frame`. If no keyframes are found an empty tuple is returned.

Returns a tuple of keyframes on this parameter that occur at or before
frame.

`keyframeExtrapolation(before)` → [hou.parmExtrapolate](parmExtrapolate.html "Enumeration of Extrapolation methods when evaluating value outside the keyframe range.")

Returns extrapolation on this parameter for time before the first keyframe
or after the last keyframe. Extrapolation defines how a parm value is evaluated
outside the keyframe range.

before

If set to true, returns extrapolation for evaluations before the first keyframe.
If set to false, returns extrapolation for evaluations after the last keyframe.

This function will raise a hou.ObjectWasDeleted exception if it is invoked
on a parameter that does not exist in Houdini.

This function will raise a hou.OperationFailed exception the parameter doesn’t
have a valid animation channel.

Returns extrapolation on this parameter for time before the first keyframe
or after the last keyframe.

`keyframesInRange(start_frame, end_frame)` → tuple of [hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class.")

Returns a tuple of keyframes on this parameter that fall in the range
`start_frame` to `end_frame`, inclusive. If no keyframes are found an empty
tuple is returned.

Returns a tuple of keyframes on this parameter that fall in the range
start\_frame to end\_frame, inclusive.

`keyframesRefit(refit, refit_tol, refit_preserve_extrema, refit_bezier, resample, resample_rate, resample_tol, range, range_start, range_end, bake_chop)`

Performs a refitting operation with resampling and range controls.

`refit`

If set to true, a cubic refitting will be performed with the supplied refit options.
If set to false, the refitting is skipped and only the resampling or range operation will be performed.

`refit_tol`

Refit Tolerance in absolute value.

`refit_preserve_extrema`

Preserves the keys that are local minima or maxima.

`refit_bezier`

If `True`, the new keyframes will be set to use bezier() segments.
If `False`, the new keyframes will be set to use cubic() segments.

`resample`

If `True`, a resampling operation is performed prior to the refitting.
If `False`, the channel is used as is.

`resample_rate`

Resample rate in frames. If set to 1.0, a keyframe will be added at every frame.

`resample_tol`

Resample Tolerance in frames. If set to 1.0, the resampling won’t happen if a frame exists within one frame.

`range`

If `True`, the range\_start and range\_end arguments are used. It’s useful when baking cycles when using cycle/cycle offset or oscillate channel extrapolation.
If `False`, the channel range will be used based on the first and last keyframes.

`range_start`

Start frame of the range.

`range_end`

End frame of the range.

`bake_chop`

A [hou.parmBakeChop](parmBakeChop.html "Enumeration of Bake Chop modes.") enumeration value.

`refit_smooth`

If `True`, the new keyframes will have auto slopes applied to them.
If `False`, the new keyframes use slopes chosen by the refitting algorithm.

Performs a refitting operation with resampling and range controls.

`isScoped()` → `bool`

Returns whether this parameter’s channel is scoped. If it is scoped, then
it is loaded in the animation editor.

Returns whether this parameter’s channel is scoped.

`isSelected()` → `bool`

Returns whether this parameter’s channel is selected. If it is selected, then
it is selected in the animation editor.

Returns whether this parameter’s channel is selected.

`saveClip(file_name, start=None, end=None, sample_rate=0)`

Saves the animation associated with this parameter to the clip file
specified by ‹file\_name›.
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

Raises a hou.OperationFailed exception if the parameter does not have
animation.

Raises a hou.OperationFailed exception if there is an error saving the
animation to file.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Saves the animation associated with this parameter to the clip file
specified by file\_name.

`loadClip(file_name, sample_rate=0, start=None)`

Load animation for this parameter from the clip file specified by
‹file\_name›.
See [hou.Parm.saveClip](Parm.html#saveClip) for the list of supported clip file formats.

Any tracks in the clip file that do not match this parameter’s
[hou.Parm.name](Parm.html#name) will be ignored.

If ‹sample\_rate› is set to a non-zero, non-negative value, the
specified value will be used when loading the animation.
For example, if the current frame rate is 24 ([hou.fps()](fps.html "Return the number of frames per second.")) and
‹sample\_rate› is set to 12, the animation will be loaded with a keyframe
at every second frame since ‹sample\_rate› is half of the current
frame rate.

‹start› specifies the frame the loaded animation should start from.
By default the animation starts at the frame specified in the clip file.

Warning

Any existing keyframes for this parameter that are within the range
of the loaded animation will be overwritten with the loaded data.

This function will raise a hou.OperationFailed exception if there is an
error reading animation data from the file.

Load animation for this parameter from the clip file specified by
file\_name.

`clipData(start=None, end=None, binary=True, use_blosc_compression=True, sample_rate=0)` → `str` for Python 2, `bytes` for Python 3

Returns the clip data for this parameter.
This method is similar to [hou.Parm.saveClip](Parm.html#saveClip), except that it returns
the clip data (file contents) instead of saving the animation to a clip file.

‹start›, ‹end›, and ‹sample\_rate› behave the same as in
[hou.Parm.saveClip](Parm.html#saveClip).

If ‹binary› is `True`, return binary clip data otherwise return plain
text (ASCII) clip data.

If ‹use\_blosc\_compression› is `True`, blosc compress the binary clip data.
This cannot be used for plain text (ASCII) clip data.

The returned clip data is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

Raises a hou.OperationFailed exception if the parameter does not have
animation.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Raises a hou.InvalidInput exception if `binary = False` and
`use_blosc_compression = True`.

Returns the clip data for this parameter.

`setClipData(data, binary=True, blosc_compressed=True, sample_rate=0, start=None)`

Load animation for this parameter from the given clip ‹data›.
This method is similar to [hou.Parm.loadClip](Parm.html#loadClip), except that it loads
animation from the given clip data instead of a clip file.

‹sample\_rate› and ‹start› behave the same as in [hou.Parm.loadClip](Parm.html#loadClip).

‹binary› and ‹blosc\_compressed› specify the type of input data.

If ‹binary› is `True`, the given data is binary clip data
otherwise, it is plain text (ASCII) clip data.

If ‹blosc\_compressed› is `True`, the given data is blosc compressed
binary data. This cannot be used for plain text (ASCII) clip data.

The `data` passed into this method must be a `bytes` object in Python 3
and a `str` object in Python 2. See [HOM binary data
support](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more information.

Raises a hou.OperationFailed exception if the given data is invalid.

Raises a hou.InvalidInput exception if `binary = False` and
`blosc_compressed = True`.

Load animation for this parameter from the given clip data.

`setScope(on)`

Changes the scope property of this parameter’s channel, which affects
whether it is loaded in the animation editor.

Changes the scope property of this parameter’s channel, which affects
whether it is loaded in the animation editor.

`setAutoscope(on)`

Changes the autoscope property of the parameter. If this property is on,
this parameter is automatically scoped when the object is selected.

Changes the autoscope property of the parameter.

`setSelect(on)`

Changes the select property of this parameter’s channel, which affects
whether it is selected in the animation editor.

Changes the select property of this parameter’s channel, which affects
whether it is selected in the animation editor.

`setAutoSelect(on)`

Changes the autoselect property of the parameter. If this property is on,
this parameter defines the default selection state when it is displayed in
the animation editor.

Changes the autoselect property of the parameter.

`setKeyframe(keyframe)`

Sets a keyframe on this parameter.

Raises `TypeError` if `keyframe` is not of type
[hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class."). Raises [hou.PermissionError](PermissionError.html) if this parameter
is not writable.

Sets a keyframe on this parameter.

`setKeyframes(keyframes)`

Sets multiple keyframe on this parameter. Calling this method is more efficient
than calling [hou.Parm.setKeyframe](Parm.html#setKeyframe) several times because it sends out
only one update event to Houdini for the entire batch of keyframes that are set.

`keyframes` must be a tuple or list of [hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class.") objects.

Raises [hou.PermissionError](PermissionError.html) if this parameter is not writable.

Sets multiple keyframe on this parameter.

`setKeyframeExtrapolation(before, extrapol)`

Sets a extrapolation on this parameter for time before the first keyframe
or after the last keyframe. Extrapolation defines how a parm value is evaluated
outside the keyframe range.

before

If set to true, the extrapolation for evaluations before the first keyframe will be set.
If set to false, the extrapolation for evaluations after the last keyframe will be set.

extrapol

A [hou.parmExtrapolate](parmExtrapolate.html "Enumeration of Extrapolation methods when evaluating value outside the keyframe range.") enumeration value.

This function will raise a hou.ObjectWasDeleted exception if it is invoked
on a parameter that does not exist in Houdini.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

This function will raise a hou.OperationFailed exception the parameter doesn’t
have a valid animation channel.

Sets a extrapolation on this parameter for time before the first keyframe
or after the last keyframe.

`setPending(value)`

Sets the parameter value at the current frame and marks it as pending if
the parameter is keyed.

Raises `TypeError` if the type of `value` does not match this
parameter’s type. Raises [hou.PermissionError](PermissionError.html) if this parameter is not
writable.

Sets the parameter value at the current frame and marks it as pending if
the parameter is keyed.

`isPending()` → `bool`

Returns whether this keyed parameter has been changed, but hasn’t been explicitly keyed.

Returns whether this keyed parameter has been changed, but hasn’t been explicitly keyed.

## Value 

`unexpandedString()` → `str`

Returns the contents of the parameter before dollar sign and back-tick
expansion.

Examples of unexpanded strings would be “image$F.pic”, “$HIP/split.hda”,
or “`chs('../font1/text')`”. If you were to call `eval()`
on them, Houdini would perform variable expansion and back-tick expression
evaluation, so you would get back something like “image1.pic” instead of
“image$F.pic”.

Because only string parameters will attempt to do dollar sign and string
expansion, this method will raise hou.OperationFailed if called from a
non-string parameter.

Suppose a string parameter contains keyframes. In this situation, Houdini
will not attempt to do string expansion on the parameter’s value, so calling
this method will raise hou.OperationFailed. Instead of calling this method,
you can call `expression()` to access the first Keyframe’s expression. If
there are multiple keyframes, you can call `keyframes()` to get a list of
[hou.StringKeyframe](StringKeyframe.html) objects and call `expression()` on those objects to
retrieve the expression.

Returns the contents of the parameter before dollar sign and back-tick
expansion.

`eval()` → `int`, `float`, or `str`

Evaluates this parameter at the current frame and returns the result.
See also the `evalAtFrame` and `evalAtTime` methods.

Evaluates this parameter at the current frame and returns the result.

`evalAsFloat()` → `float`

Evaluates this parameter at the current frame and returns the result as a
float.

Raises `TypeError` if the value cannot be converted to a float.

Evaluates this parameter at the current frame and returns the result as a
float.

`evalAsFloatAtFrame(frame)` → `float`

Evaluates this parameter at a certain frame and returns the result as a
float.

Raises `TypeError` if the value cannot be converted to a float.

Evaluates this parameter at a certain frame and returns the result as a
float.

`evalAsInt()` → `int`

Evaluates this parameter at the current frame and returns the result as an
integer.

Raises `TypeError` if the value cannot be converted to an integer.

Evaluates this parameter at the current frame and returns the result as an
integer.

`evalAsIntAtFrame(frame)` → `int`

Evaluates this parameter at a certain frame
and returns the result as an integer.

Raises `TypeError` if the value cannot be converted to an integer.

Evaluates this parameter at a certain frame
and returns the result as an integer.

`evalAsNode()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Evaluates this parameter at the current frame and returns the result as a
[hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

If the parameter resolves to multiple node paths, `None` will be returned.
See `evalAsNodes` for this.

Raises `TypeError` if the value cannot be converted to a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Evaluates this parameter at the current frame and returns the result as a
hou.OpNode.

`evalAsNodeAtFrame(frame)` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Evaluates this parameter at a certain frame and returns the result as a
[hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

If the parameter resolves to multiple node paths, `None` will be returned.
See `evalAsNodesAtFrame` for this.

Raises `TypeError` if the value cannot be converted to a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Evaluates this parameter at a certain frame and returns the result as a
hou.OpNode.

`evalAsNodes()` → `tuple` of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Evaluates this parameter at the current frame and returns the result as a
tuple of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Raises `TypeError` if the value cannot be converted to a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Evaluates this parameter at the current frame and returns the result as a
tuple of hou.OpNode.

`evalAsNodesAtFrame(frame)` → `tuple` of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Evaluates this parameter at a certain frame and returns the result as a
tuple of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Raises `TypeError` if the value cannot be converted to a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Evaluates this parameter at a certain frame and returns the result as a
tuple of hou.OpNode.

`evalAsString()` → `str`

Evaluates this parameter at the current frame and returns the result as a
string.

If you want the string contents of the parameter before variable expansion
and expression evaluation then call [hou.Parm.unexpandedString](Parm.html#unexpandedString).

Raises `TypeError` if the value cannot be converted to a string.

Evaluates this parameter at the current frame and returns the result as a
string.

`evalAsStringAtFrame(frame)` → `str`

Evaluates this parameter at a certain frame and returns the result as a
string.

If you want the string contents of the parameter before variable expansion
and expression evaluation then call [hou.Parm.unexpandedString](Parm.html#unexpandedString).

Raises `TypeError` if the value cannot be converted to a string.

Evaluates this parameter at a certain frame and returns the result as a
string.

`evalAtTime(time)` → `int`, `float`, or `str`

Evaluate this parameter at a given time and return the result as an
integer, float or string.

See also evalAtFrame.

Evaluate this parameter at a given time and return the result as an
integer, float or string.

`evalAtFrame(frame)` → `int`, `float`, or `str`

Evaluate this parameter at a given frame and return the result as an
integer, float or string.

See also evalAtTime.

Evaluate this parameter at a given frame and return the result as an
integer, float or string.

`evalAsRamp()` → [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evaluates this parameter at the current frame and returns the result as a
ramp.

Raises `TypeError` if the parameter is not a ramp.

Evaluates this parameter at the current frame and returns the result as a
ramp.

`evalAsRampAtFrame(frame)` → [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evaluates this parameter at a certain frame and returns the result as a
ramp.

Raises `TypeError` if the parameter is not a ramp.

Evaluates this parameter at a certain frame and returns the result as a
ramp.

`evalAsGeometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Evaluates this parameter at the current frame and returns the result as a
geometry.

Raises `TypeError` if the parameter is not a geometry.

Evaluates this parameter at the current frame and returns the result as a
geometry.

`evalAsGeometryAtFrame(frame)` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Evaluates this parameter at a certain frame and returns the result as a
geometry.

Raises `TypeError` if the parameter is not a geometry.

Evaluates this parameter at a certain frame and returns the result as a
geometry.

`evalAsJSONMap()` → dict of `str` to `str`

Evaluates this parameter at the current frame and returns the result as a
JSON map structure (i.e. Python dictionary).

Raises `TypeError` or [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parameter is
not a JSON map data parameter.

Evaluates this parameter at the current frame and returns the result as a
JSON map structure (i.e.

`evalAsJSONMapAtFrame(frame)` → dict of `str` to `str`

Evaluates this parameter at a certain frame and returns the result as a
JSON map structure (i.e. Python dictionary).

Raises `TypeError` or [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parameter is
not a JSON map data parameter.

Evaluates this parameter at a certain frame and returns the result as a
JSON map structure (i.e.

`evalAsNodePath()` → `str`

Evaluates this parameter at the current frame and returns the result as an
absolute node path.

If the parameter resolves to multiple node paths, an empty string will be
returned. See `evalAsNodePaths` for this.

Evaluates this parameter at the current frame and returns the result as an
absolute node path.

`evalAsNodePathAtFrame(frame)` → `str`

Evaluates this parameter at a certain frame and returns the result as an
absolute node path.

If the parameter resolves to multiple node paths, an empty string will be
returned. See `evalAsNodePathsAtFrame` for this.

Evaluates this parameter at a certain frame and returns the result as an
absolute node path.

`evalAsNodePaths()` → `tuple` of `str`

Evaluates this parameter at the current frame and returns the result as a
tuple of strings where each is an absolute node path.

Evaluates this parameter at the current frame and returns the result as a
tuple of strings where each is an absolute node path.

`evalAsNodePathsAtFrame(frame)` → `tuple` of `str`

Evaluates this parameter at a certain frame and returns the result as a
tuple of strings where each is an absolute node path.

Evaluates this parameter at a certain frame and returns the result as a
tuple of strings where each is an absolute node path.

`rawValue()` → `str`

Returns the parameter’s raw text value without evaluation or expansion. If
the parameter has an expression then the expression is returned otherwise
the parameter’s plain text value is returned.

Returns the parameter’s raw text value without evaluation or expansion.

## Setting 

`set(value, language=None, follow_parm_reference=True)`

Sets the parameter value at the current frame.

value

A float, integer, or string to set the parameter value to.

Pass in a [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.") object, as the parameter value, to set the
value of a ramp parameter. The ramp object’s type needs to match the
target ramp’s type. Note that the [hou.Ramp.colorType](Ramp.html#colorType)
information is ignored since the color type on a ramp parameter is
read-only.

Pass in a [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object, as the parameter value, to set
the value of a geometry data parameter.

Pass in a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") object to create a channel reference from this
parameter to the specified parameter.

language

This option only applies when setting to a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") value.
Specifies the expression language to use when creating a channel
reference from this parameter to the given parameter. Set this option
to an [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") object or `None` to choose the default
language.

follow\_parm\_reference

This option only applies when setting to a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") value. It
defines the [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") that gets modified.

If set to `True`, this method first follows the
current channel references on this [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") to determine the
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") to modify. It acts to keep the chain of
references and sets a new channel reference on the [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")
that doesn’t yet have one.

If set to `False`, the current [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") is modified directly and the
chain of references is broken if there was an existing channel reference.

If this parameter currently contains a channel reference to another
parameter, this method will follow the channel references and change the
value of the referenced parameter. If this is not the desired behavior,
first delete the channel reference for the string parameters that don’t have the
channel reference embedded in their string value using
[hou.Parm.deleteAllKeyframes](Parm.html#deleteAllKeyframes) or [hou.Parm.revertToDefaults](Parm.html#revertToDefaults).

Raises `TypeError` if the type of `value` does not match the
type of this parameter. Raises [hou.PermissionError](PermissionError.html) if this
parameter is not writable.

See also [hou.OpNode.setParms](OpNode.html#setParms).

Sets the parameter value at the current frame.

`setFromParm(src)`

Copies the value of an entire parameter, including channels, from the
provided `src` parameter.

Copies the value of an entire parameter, including channels, from the
provided src parameter.

`setFromParmDefaults(src)`

Copies the value of an entire parameter, including channels, from the
provided `src` parameter’s defaults.

Copies the value of an entire parameter, including channels, from the
provided src parameter’s defaults.

## Expression 

`expression()` → `str`

Returns this parameter’s expression.

For example, a parameter might contain the Python expression `frame() * 2`.
In this case [hou.Parm.eval](Parm.html#eval) at frame 2 would return the value 4,
while calling expression() would return the string `frame() * 2`.

If the parameter does not contain an expression, this method will raise
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes."). Also, if the parameter contains more than one
keyframe then it could contain multiple different expressions, so it also
raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") in that case.

This method is roughly equivalent to…

```
parm.keyframes()[0].expression()
```

See also the `setExpression()`, `expressionLanguage()`, `keyframes()`,
and `eval()` methods.

Returns this parameter’s expression.

`setExpression(expression, language=None, replace_expression=True)`

Sets this parameter’s expression.

expression:
A string containing the expression that will go inside the parameter.

language:
Either a [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enumeration value or `None`.

If language is None and the parameter does not already contain an
expression, the language will be the node’s expression language. (See
[hou.OpNode.expressionLanguage](OpNode.html#expressionLanguage).) Otherwise, if language is None and
the parameter already has an expression, the expression language will
not change.

replace\_expression:
This parameter only has effect if the parameter already contains
keyframes. If it is `True`, Houdini will replace the keyframe
before the current time with one containing the new expression.
Otherwise, it will always add a keyframe at the current time.
Note that this behavior matches what happens when you edit an
expression from Houdini’s parameter dialog.

Unlike [hou.Parm.set](Parm.html#set), this method does not follow channel references.
That is, if this parameter is referencing another parameter and you call
`setExpression()`, it change the channel reference expression into the
specified expression.

If the parameter does not already contain any keyframes, this method is
roughly equivalent to setting a keyframe at frame 1, where the keyframe’s
expression and language are the ones specified.

This method can be approximately implemented as follows:

```
def setExpression(self, expression, language=None, replace_expression=None)
if self.template().type() == hou.parmTemplateType.String:
    k = hou.StringKeyframe()
else:
    k = hou.Keyframe()

k.setExpression(expression, language)

if len(self.keyframes()):
    if replace_expression:
    k.setTime(self.effectiveKeyframeAtFrame(hou.frame()).time())
    else:
    k.setTime(hou.time())
else
    k.setTime(0.0)

self.setKeyframe(k)
```

See also the `expression`, `expressionLanguage`, and `setKeyframe`
methods, [hou.OpNode.expressionLanguage](OpNode.html#expressionLanguage), and
[hou.OpNode.setExpressions](OpNode.html#setExpressions).

Sets this parameter’s expression.

`expressionLanguage()` → [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enum value

Returns the parameter’s expression’s language.

If the parameter does not contain an expression, this method will raise
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes."). Also, if the parameter contains more than one
keyframe then it could contain multiple different expressions, so it also
raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") in that case.

To change the expression language, use [hou.Parm.setExpression](Parm.html#setExpression) and
explicitly specify the language:
`parm.setExpression(parm.expression(), language)`.

This method is roughly equivalent to…

```
parm.keyframes()[0].expressionLanguage()
```

See also the `expression()`, `setExpression()`, `keyframes()`,
and `setExpressionLanguage()` methods.

Returns the parameter’s expression’s language.

`isShowingExpression()` → `bool`

Return whether this parameter is shown as an expression or as the

See also the `showExpression()` method.

Return whether this parameter is shown as an expression or as the

`referenceExpression(parm, language=None, follow_parm_reference=True)` → `str`

Returns an expression string that contains a channel reference from this
parameter to the specified `parm`.

Returns an expression string that contains a channel reference from this
parameter to the specified parm.

`showExpression(on)`

Sets the UI for the parm to show the expression instead of the value.
See also the `isShowingExpression()` method.

Sets the UI for the parm to show the expression instead of the value.

## References 

`getReferencedParm()` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Returns the referenced parameter. If no parameter is referenced, returns
this parameter.

Returns the referenced parameter.

`parmsReferencingThis()` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return a tuple of all the parameters in the scene that have channel
references to this parameter.

Return a tuple of all the parameters in the scene that have channel
references to this parameter.

## Defaults 

`hasTemporaryDefaults()` → `bool`

Returns whether a default has been explicitly set on the parameter.

See also the `revertToDefaults()` and
`revertToAndRestorePermanentDefaults()`methods.

Returns whether a default has been explicitly set on the parameter.

`isAtDefault(compare_temporary_defaults=True, compare_expressions=False)` → `bool`

Returns whether the parameter is currently at its default.

`compare_temporary_defaults`:
When ‹compare\_temporary\_defaults› is True, `isAtDefault` also checks

`compare_expressions`:
When ‹compare\_Expressions› is True, `isAtDefault` compares the actual

See also the `revertToDefaults()` and
`revertToAndRestorePermanentDefaults()`methods.

Returns whether the parameter is currently at its default.

`isAtRampDefault()` → `bool`

Returns whether the ramp parameter is currently at its default.

This tests all of the multiparm parameters associated with the
ramp by comparing to the special ramp default spare paramater data.
Ramps with no default spare data will never be at default.

Returns whether the ramp parameter is currently at its default.

`overwriteDefaults()`

Overwrite the default value with the current parameter value.

Overwrite the default value with the current parameter value.

`revertToAndRestorePermanentDefaults()`

Changes the value back to the default that ships with Houdini, and
restores that default.

See also the `revertToDefaults()` method, and
[hou.ParmTuple.revertToAndRestorePermanentDefaults](ParmTuple.html#revertToAndRestorePermanentDefaults)

Changes the value back to the default that ships with Houdini, and
restores that default.

`revertToDefaults()`

Change the value back to the default(s).
See also the `revertToAndRestoreFactoryDefaults()` method.

Change the value back to the default(s).

`revertToRampDefaults()`

Change the value back to the default(s), removing all the non-default
control points from the ramp.

Raises `TypeError` if the parameter is not a ramp.

Change the value back to the default(s), removing all the non-default
control points from the ramp.

## Hierarchy 

`containingFolders()` → tuple of `str`

Returns a tuple of strings corresponding to the names of the folders
containing this parameter.

For example, if this parameter is in the Shading folder and the Shading
folder is inside the Render folder, this method will return (“Render”,
“Shading”). Note that by folder name, we mean the label used in the
parameter dialog, not the internal parameter name.

Returns an empty tuple if this parameter is not inside a folder.

Note that this method does not return containing multi-parameters.
To return the containing multi-parameter, if any, then call
[hou.Parm.parentMultiParm](Parm.html#parentMultiParm).

Note that calling this method on many parameters may be slow. For a faster
alternative, see [hou.OpNode.parmsInFolder](OpNode.html#parmsInFolder).

See also the `containingFolderSetParmTuples` method, and
[hou.OpNode.parmTuplesInFolder](OpNode.html#parmTuplesInFolder).

Returns a tuple of strings corresponding to the names of the folders
containing this parameter.

`containingFolderSetParmTuples()` → tuple of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Return a tuple of ParmTuples corresponding to the folders containing this
parameter.

For example, if this parameter is in the Shading folder and the Shading
folder is inside the Render folder, this method will return a tuple
containing the Render parm tuple and the Shading parm tuple. Any parm
tuples returned will be folder sets.

If this parameter is not inside a folder, an empty tuple is returned.

See also the `containingFolders()` method, and
[hou.OpNode.parmsInFolder](OpNode.html#parmsInFolder) and [hou.OpNode.parmTuplesInFolder](OpNode.html#parmTuplesInFolder).

Return a tuple of ParmTuples corresponding to the folders containing this
parameter.

`containingFolderIndices()` → tuple of `int`

Return a tuple of indices corresponding to the folders containing this
parameter. Each index refers to a folder in the corresponding folder set
parameter.

This method can be implemented as follows:

```
def containingFolderIndices(self):
return tuple(
    list(folder_set_parm_tuple.parmTemplate().folderNames()).index(
    folder_name)
    for folder_set_parm_tuple, folder_name in zip(
    parm.containingFolderSetParmTuples(), parm.containingFolders()))
```

This example makes a parameter visible in the parameter pane by opening
all the folders containing it.

```
def makeParmVisible(parm):
for folder_set_parm_tuple, folder_index in zip(
    parm.containingFolderSetParmTuples(),
    parm.containingFolderIndices()):
    folder_set_parm_tuple[0].set(folder_index)
```

Return a tuple of indices corresponding to the folders containing this
parameter.

## Clipboard 

`copyToParmClipboard()`

Copies this to the parameter clipboard.
See also [hou.parmClipboardContents()](parmClipboardContents.html "Returns the contents of the parameter clipboard as a tuple of copied parameter dictionaries.").

Copies this to the parameter clipboard.

## Metadata 

`name()` → `str`

Returns this parameter’s name.

Returns this parameter’s name.

`tuple()` → [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Returns the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") associated with this parameter.

For example, calling this method on the Parm object for the translation
parameter “tx”, would return a ParmTuple that contains Parm objects for the
three translation parameters “tx”, “ty” and “tz”. If no tuple is associated
with the parameter, then the parameter itself is returned in a tuple of size
1.

Returns the hou.ParmTuple associated with this parameter.

`path()` → `str`

Returns the full path to this parameter.

Returns the full path to this parameter.

`description()` → `str`

Returns this parameter’s label.

Returns this parameter’s label.

`node()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Returns the node on which this parameter exists.

Returns the node on which this parameter exists.

`parmTemplate()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Returns the template for this parameter.

Returns the template for this parameter.

`componentIndex()` → `int`

Returns the component index of this parameter.

For example, the translation parameter along the x-axis, “tx”, would return
a component index of 0, while the translation parameter along the y-axis,
“ty” would return a component index of 1.

Returns the component index of this parameter.

`isLocked()` → `bool`

Returns whether this parameter is locked (uneditable).

Returns whether this parameter is locked (uneditable).

`isSpare()` → `bool`

Returns whether this parameter is a “spare” (user-defined) parameter.

Returns whether this parameter is a spare (user-defined) parameter.

`isTimeDependent()` → `bool`

Returns whether this parameter is *time dependent*, that is, its
value changes depending on the point on the timeline at which it’s
evaluated. For example the parameter has an expression containing
the `$F` (current frame number) variable.

Returns whether this parameter is time dependent, that is, its
value changes depending on the point on the timeline at which it’s
evaluated.

`disable(on)`

Sets the UI disable state of this parameter in its node.
This is not the same as locking a parameter, as the underlying value
can still be modified. It’s closer to what a disable-when conditional
does, when a parameter is disabled automatically by it.

Sets the UI disable state of this parameter in its node.

`isDisabled()` → `bool`

Returns the disable state of the parameter, ignoring the lock state.
This can be used to read the result of a disable-when conditional.

It is recommended that [hou.OpNode.updateParmStates](OpNode.html#updateParmStates) is called before
executing this method either in non-graphical Houdini or when the owner
node has not yet been loaded into the Parameter Pane.

Returns the disable state of the parameter, ignoring the lock state.

`hide(on)`

Sets the UI hidden state of this parameter in its node.
Calling this method has the same effect as changing the `Invisible`
checkbox on the `Edit Parameter Interface` dialog, or hiding the parameter
with a hide-when conditional.

However, changing the UI state with this function is transient and does not
affect node parameter templates, which means that the new state is not saved
to .hip file and can be restored when refreshing the node to its
spare parameter templates.

To permanently change the UI state of a parameter on a node, please use
[hou.ParmTemplate.hide](ParmTemplate.html#hide) instead:

```
parms = hou.node('/obj/node').parmTemplateGroup()
p = parms.find('lookatpath')
p.hide(True)
parms.replace('lookatpath', p)
hou.node('/obj/node').setParmTemplateGroup(parms)
```

Sets the UI hidden state of this parameter in its node.

`isHidden()` → `bool`

Returns the hidden state of the parameter. This can be used to read the
result of a hide-when conditional.

It is recommended that [hou.OpNode.updateParmStates](OpNode.html#updateParmStates) is called before
executing this method either in non-graphical Houdini or when the owner
node has not yet been loaded into the Parameter Pane.

Returns the hidden state of the parameter.

`isVisible()` → `bool`

Returns whether or not this parameter would be visible in the parameter
dialog for this node. It checks both the parameter’s template, and the
hidden state of the parameter. This is equivalent to the following code
(but runs faster because it avoids creating the [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")):

```
>>> p = hou.parm('/obj/geo1/tx')
>>> not p.isHidden() and not p.parmTemplate().isHidden()
True
```

Returns whether or not this parameter would be visible in the parameter
dialog for this node.

`isConstrained()` → `bool`

Returns True if the Parm’s parent node is an OBJ that is cooked and has
constraints.

Returns True if the Parm’s parent node is an OBJ that is cooked and has
constraints.

`lock(on)`

Locks (`lock(True)`) or unlocks (`lock(False)`) this parameter
(this is, makes the value uneditable).

Raises [hou.PermissionError](PermissionError.html) if this parameter is part of a locked
digital asset.

Locks (lock(True)) or unlocks (lock(False)) this parameter
(this is, makes the value uneditable).

## CHOPs 

`overrideTrack()` → [hou.Track](Track.html) or None

Returns the CHOP track overriding this parameter, if any.

Returns the CHOP track overriding this parameter, if any.

`isOverrideTrackActive()` → `bool`

Returns True if the CHOP track overriding this parameter is active.

Returns True if the CHOP track overriding this parameter is active.

`createClip(parent_node, name, create_new, apply_immediately, current_value_only, create_locked, set_value_to_default)` → [hou.ChopNode](ChopNode.html "Class representing a CHOP node.")

Creates a Channel CHOP representing this parameter. The Channel CHOP is
created with the given name as a child of the given parent node. The
parent\_node is typically created via
[hou.OpNode.findOrCreateMotionEffectsNetwork](OpNode.html#findOrCreateMotionEffectsNetwork).

create\_new:
Always create a new Channel CHOP. If set to False, then if a Channel
CHOP already exists with the same name, it will be re-used. If the
parameter already exists on the Channel CHOP, the older parameter will
be removed first.

apply\_immediately:
If set to True, then the export flag on the Channel CHOP will be set.

current\_value\_only:
If set to True, then only the current value of the parameter will be
stored.

create\_locked:
If set to True, then the parameters are locked on creation.

set\_value\_to\_default:
If set to True, then the parameters are reverted to their default
values on creation

See also [hou.OpNode.findOrCreateMotionEffectsNetwork](OpNode.html#findOrCreateMotionEffectsNetwork).

Creates a Channel CHOP representing this parameter.

`appendClip(chop_node, apply_immediately, current_value_only, create_locked, set_value_to_default)`

Appends this parameter to the specified Channel CHOP.

apply\_immediately:
If set to True, then the export flag on the Channel CHOP will be set.

current\_value\_only:
If set to True, then only the current value of the parameter will be
stored.

create\_locked:
If set to True, then the parameters are locked on creation.

set\_value\_to\_default:
If set to True, then the parameters are reverted to their default
values on creation

Appends this parameter to the specified Channel CHOP.

## Scripts 

`pressButton(arguments={})`

Emulates clicking a button parameter to trigger its callback script.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback script could not be
run. An optional dictionary of arguments can be passed to the callback
script. Raises `TypeError` if a n argument value type is unsupported.

Note

This can be called on any type parameter to trigger its callback script, it is not limited to only button parameters.

arguments

An optional dictionary of arguments for the callback script. The dictionary
is merged with the keyword values passed to the callback. The arguments values
are single values of the following types: `int`, `bool`, `float`, `str`.

Emulates clicking a button parameter to trigger its callback script.

## Multiparms 

`insertMultiParmInstance(index)`

Insert a new multi parm instance before the given index. To append a new
multi parm instance, set the index to be the current number of instances.
The current number can be queried by calling `evalAsInt` on the this
parameter.

Insert a new multi parm instance before the given index.

`removeMultiParmInstance(index)`

Removes the multi parm instance at the given index.

Removes the multi parm instance at the given index.

`moveDownMultiParmInstance(index)`

Perform a move down operation on a Multi Parm Instance at the given index.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

This function will raise a hou.Error exception if the index is invalid or
is the first index or the only index.

Perform a move down operation on a Multi Parm Instance at the given index.

`moveUpMultiParmInstance(index)`

Perform a move up operation on a Multi Parm Instance at the given index.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

This function will raise a hou.Error exception if the index is invalid or
is the last index or the only index.

Perform a move up operation on a Multi Parm Instance at the given index.

`moveMultiParmInstances(moves)`

Perform a sequence of move operations on Multi Parm Instances.
The 'moves' argument must be an array of integers containing an even number
of entries. Entries at the odd-numbered array positions represent a 'from'
multi parm index. Entries at the even-numbered array positions represent
the associated 'to' multi parm index.

- To move the instance at index 2 up, 'moves' should be `[2,3]`.
- To move the instance at index 2 down, 'moves' should be `[2,1]`.
- To move the instance at index 0 to position 2, 'moves' should be `[0,2]`.

You can move multiple parm instances in one operation:

- To move the first 2 instances at index 0 and 1 up to index 1, 'moves' should be `[0,1, 1,2]`.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

This function will raise a hou.Error exception with descriptive text if the
'moves' argument doesn’t have an even number of entries or if an index is
invalid.

Perform a sequence of move operations on Multi Parm Instances.

`isMultiParmInstance()` → `bool`

Return whether this parameter is an instance of a multi parm. For example,
the `pt0x`, `pt1x`, `pt2x`, etc. parameters in an `add` SOP are instances
of a multiparm.

Return whether this parameter is an instance of a multi parm.

`isMultiParmParent()` → `bool`

Return whether this parameter is a parent multi parm, ie: the number of
instances parameter.

Return whether this parameter is a parent multi parm, ie: the number of
instances parameter.

`parentMultiParm()` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return the parent multi-parameter if this parameter is a multi-parameter
instance and None otherwise.

Return the parent multi-parameter if this parameter is a multi-parameter
instance and None otherwise.

`multiParmInstanceIndices()` → tuple of `int`

If this parameter is a multi-parameter instance, then return a tuple of
indices of where the parameter appears in the multi-parameter block and any
nested blocks. Indices for outer multi-parameter blocks are listed first.

For example if this parameter appears as the fourth instance in the
multi-parameter block then (3,) is returned.

As another example if this parameter appears as the third instance in the
multi-parameter block and the block itself appears as the first instance
of an outer multi-parameter block then (0, 2) is returned.

If this parameter is a multi-parameter instance, then return a tuple of
indices of where the parameter appears in the multi-parameter block and any
nested blocks.

`multiParmInstances()` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

If this parameter corresponds to the number of instances for a multiparm,
return all the parameters corresponding to all instances of this multiparm.

Returns an empty tuple if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return all the parameters corresponding to all instances of this multiparm.

`multiParmInstancesPerItem()` → int

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

Returns 0 if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

`multiParmInstancesCount()` → int

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

Returns 0 if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

`multiParmStartOffset()` → int

If this parameter corresponds to the number of instances for a multiparm,
return the starting index used when building multi parameter names.
The default value is 1.

Returns 0 if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return the starting index used when building multi parameter names.

## Menus 

`isDynamicMenu()` → `bool`

Returns `True` if the parameter’s menu item list is specified using custom
logic defined in the Houdini source code. Returns `False` if the parameter’s
menu items are specified with a script or item list, or if the parameter is
not a menu.

Returns True if the parameter’s menu item list is specified using custom
logic defined in the Houdini source code.

`menuLabels()` → tuple of `str`

Returns a list of labels for all possible menu items (for a menu parameter).
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this parameter is not a menu.

Returns a list of labels for all possible menu items (for a menu parameter).

`menuItems()` → tuple of `str`

Returns a list of all possible menu items (for a menu parameter).
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this parameter is not a menu.

Returns a list of all possible menu items (for a menu parameter).

`menuContents()` → tuple of `str`

Returns a list of the tokens and labels for all possible menu items (for a menu parameter).
This format is suitable for use in a [parameter menu script](../locations.html#parameter_menu_scripts).
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this parameter is not a menu.

Returns a list of the tokens and labels for all possible menu items (for a menu parameter).

## Misc 

`asCode(brief=False, save_values=True, save_keyframes=True, save_keys_in_frames=False, save_flag_values=True, save_aliases=True, function_name=None)` → `str`

Returns a script of Python statements that can be executed to
set the parameter’s values, flags and other properties.
To run the script, use either Python’s `exec` or `execfile` functions.

`brief`

When ‹brief› is True, the output script omits commands for
setting values and flags that are set to the factory defaults.
The script also omits keyframe commands that set unused
values, slopes and accelerations. The value of ‹brief› must
be either True or False.

`save_values`

When ‹save\_values› is True, `asCode` outputs commands
for setting the parameter’s value. The value of ‹save\_values›
must be either True or False.

`save_keyframes`

When ‹save\_keyframes› is True, `asCode` outputs commands
for creating the parameter’s keyframes (if any). The value
of ‹save\_keyframes› must be either True or False.

`save_keys_in_frames`

When ‹save\_keys\_in\_frames› is True, `asCode` outputs commands
for setting channel and key times in samples (frames) instead
of seconds. This parameter has no effect if ‹save\_keyframes›
is set to False. The value of ‹save\_keys\_in\_frames› must be either
True or False.

`save_flag_values`

When ‹save\_flag\_values› is True, `asCode` outputs commands
for setting the parameter’s flag values. The value of
‹save\_flag\_values› must be either True or False.

`save_aliases`

When ‹save\_aliases› is True, `asCode` outputs commands for
setting the parameter’s channel alias. The value of
‹save\_aliases› must be either True or False.

`function_name`

If ‹function\_name› is specified, then the output script
is wrapped in a Python function definition with the given name.
‹function\_name› must be a non-zero length string consisting of
only alphanumeric and underscore characters. Any invalid characters
are internally converted to underscores.

The wrapper function takes in a single argument which must be a
reference to an existing node parameter. For symmetry, the function
also returns the parameter reference.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter.
p = hou.parm("/obj/geo1/tx")

# Execute asCode and write the output script to file.
script = p.asCode()
f = open("set_parm_properties.py", "w")
f.write(script)
f.close()

# Execute the script.  This will set the values, flag values
# and other properties on /obj/geo1's tx parameter.  It will
# also store a reference to the tx parameter into a variable
# named 'hou_parm'.
execfile("set_parm_properties.py")
```

Here is an example of saving the output into a function and then
calling it in Houdini:

```
# Get a reference to the target parameter.
p = hou.parm("/obj/geo1/tx")

# Execute asCode and write the function definition to file.
func = p.asCode(function_name="setParmProperties")
f = open("parmlib.py", "w")
f.write(func)
f.close()

# Call the function definition to set the properties on another
# parameter.
import parmlib
hou_parm = parmlib.setParmProperties(node.parm("ty"))
```

Returns a script of Python statements that can be executed to
set the parameter’s values, flags and other properties.

`uiBackgroundColor()` → [hou.Color](Color.html "Represents a color value.")

Returns the background color used to indicate the state of this parm in
parm dialogs.
Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if there is no UI.

Returns the background color used to indicate the state of this parm in
parm dialogs.

## As data 

See [recipes](../../network/recipes.html "How to save parameter settings and groups of nodes so you can recreate them when needed.") for more information.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this parameter.

Returns a JSON-like structure representing this parameter.

`setFromData(data: dict[str, Any]) -> None`

Updates the settings and value of this parameter from the given data (as returned by `Parm.asData()`).

Updates the settings and value of this parameter from the given data (as returned by Parm.asData()).

`valueAsData(**kwargs) -> Union[int, str, float, dict, list]`

Returns a JSON-like value representing the value of this parameter.

Returns a JSON-like value representing the value of this parameter.

`setValueFromData(data: Union[int, str, float, dict, list]) -> None`

Updates the value of this parameter from the given data (as returned by `Parm.valueAsData()`).

Updates the value of this parameter from the given data (as returned by Parm.valueAsData()).

`multiParmInstancesAsData(**kwargs) -> Sequence[dict[str, Any]]`

Returns a JSON-like structure representating any child instances of this multiparm.

Returns a JSON-like structure representating any child instances of this multiparm.

`setMultiParmInstancesFromData(data: Sequence[dict[str, Any]]) -> None`

Sets the child instances of this multiparm from the given data (as returned by `Parm.multiParmInstancesAsData()`).

Sets the child instances of this multiparm from the given data (as returned by Parm.multiParmInstancesAsData()).

`rampPointsAsData(**kwargs) -> Sequence[dict[str, Any]]`

Returns a JSON-like structure representing the points of this ramp parameter.

Returns a JSON-like structure representing the points of this ramp parameter.

`setRampPointsFromData(data: Sequence[dict[str, Any]]) -> None`

Sets the points of this ramp parameter from the given data (as returned by `Parm.rampPointsAsData()`).

Sets the points of this ramp parameter from the given data (as returned by Parm.rampPointsAsData()).

`templateAsData(children=True, **kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing the parent [tuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")'s [template](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.").

Returns a JSON-like structure representing the parent tuple's template.

`templateChildrenAsData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing the children of the parent [tuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")'s [template](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.").

Returns a JSON-like structure representing the children of the parent tuple's template.

`insertTemplatesFromData(data: dict[str, Any], operation="insert_after", rename_conflicts=True) -> None`

Inserts spare parameters relative to this parameter, from the given data.

Inserts spare parameters relative to this parameter, from the given data.

---

# hou.ParmTuple

_Kind: unknown_



[hou](index.html)

# hou.ParmTuple class

A tuple of one or more node parameters. Each parameter tuple has a unique
name within its node.

The ParmTuple class behaves like a Python sequence, so you can index into it
using square brackets, iterate over it, call `len` on it, etc. The elements
inside the parameter tuple are [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects.

A parameter tuple’s name may only contain letters, numbers, and underscores.
For example, objects contain a parameter tuple named `"t"` that contains three
integer parameters. The names of the parameters inside the tuple are
determined from the parameter tuple’s name and its naming scheme. For example,
the `"t"` parameter uses the XYZW naming scheme, so the three parameters inside
it are named `"tx"`, `"ty"`, and `"tz"`. Note that if the parameter tuple
only contains one parameter, the tuple and the parameter inside it may have the
same name.

In addition to a name, a parameter tuple also has a label that is displayed to
the user in the parameter dialog. For example, the `"t"` parameter’s label is
`"Translate"`. The label may contain spaces and punctuation characters.

Each parameter in a tuple stores a value. Different instances of parm tuples
in different nodes will store their own set of parameter values. The value in
a parameter may be animated, in which case the parameter evaluates to a
different result depending on the current time on the playbar. See
[hou.Keyframe](Keyframe.html "Class representing the default keyframe type, a numerical keyframe.") for more information about animated parameters.

Each [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") has a set of parameter tuple descriptions associated
with it, and each instance of a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") has a corresponding set of
parameter tuple instances. The parameter tuples store specific values that
are saved with the node. The descriptions of the parameter tuples, however,
are represented by a [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates."). A parameter template describes
the type, default values, ranges, etc. of a parameter tuple.

See also [hou.parmTuple()](parmTuple_.html "Given a path string, return a ParmTuple object.  Return None if the path
does not refer to a parameter tuple.") and [hou.OpNode.parmTuple](OpNode.html#parmTuple).

## Methods 

## Operators 

`__getitem__(index)` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return the Parm object for the specified component of this parameter tuple.
Negative indices will index from the end.

This method makes instances of this class appear like a tuple, and lets
you iterate over the parms in a ParmTuple.

Raises IndexError if the index is not valid.

```
>>> parm_tuple = hou.node("/obj").createNode("geo").parmTuple("t")
>>> for parm in parm_tuple:
...     print parm.name(),
tx ty tz
>>> tuple(parm_tuple)
(<hou.Parm tx in /obj/geo1>, <hou.Parm ty in /obj/geo1>, <hou.Parm tz in /obj/geo1>)
```

Return the Parm object for the specified component of this parameter tuple.

`__len__()` → `int`

Return the number of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")s in this parameter tuple.

Return the number of hou.Parms in this parameter tuple.

## Metadata 

`name()` → `str`

Return the name of this parameter tuple. Note that the parameter tuple’s
name and its naming scheme determine the names of the parameters inside it.

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.parmTuple("t").parmTemplate().namingScheme()
parmNamingScheme.XYZW
>>> [parm.name() for parm in node.parmTuple("t")]
['tx', 'ty', 'tz']

>>> parm_tuple = node.parent().createNode("cam").parmTuple("dcolor")
>>> parm_tuple.parmTemplate().namingScheme()
parmNamingScheme.RGBA
>>> [parm.name() for parm in parm_tuple]
['dcolorr', 'dcolorg', 'dcolorb']
```

Return the name of this parameter tuple.

`description()` → `str`

Return this parameter tuple’s label that is displayed in the parameter
dialog.

Return this parameter tuple’s label that is displayed in the parameter
dialog.

`node()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Return the node containing this parameter tuple.

Return the node containing this parameter tuple.

`parmTemplate()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return this parameter tuple’s template.

Note that a folder parameter will have a [hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")
template and a multiparm parameter will have a [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")
template.

Return this parameter tuple’s template.

`isSpare()` → `bool`

Returns whether the parameter is a “spare” (user-defined) parameter.

Returns whether the parameter is a spare (user-defined) parameter.

`isTimeDependent()` → `bool`

Returns whether any of the parameters in the tuple are *time dependent*,
that is, a parameter’s value changes depending on the point on the timeline
at which it’s evaluated. For example the parameter has an expression
containing the `$F` (current frame number) variable.

Returns whether any of the parameters in the tuple are time dependent,
that is, a parameter’s value changes depending on the point on the timeline
at which it’s evaluated.

`lock(bool_values)`

Lock or unlock all the parameters in this tuple. Houdini displays locked
parameters as disabled and does not let you change their values.

bool\_values

Either a single `True` or `False` value to be applied to all
components of this parameter or a sequence of them where each value
corresponds to a single component. Where an element of `bool_values`
is `True`, that component will be locked (uneditable), and where
an element is `False`, the corresponding component will be unlocked
(editable).

For example, the parameter tuple for “translation” contains Parm objects for
translation along each of the axes, “tx”, “ty” and “tz”. If lock is called
with the following tuple of boolean values, (True, True, False), then the
parameter “tx” and “ty” will be locked and made non-editable, while “tz”
will be unlocked and made editable.

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if `bool_values` has a different length than
this parameter tuple. Raises [hou.PermissionError](PermissionError.html) if any of the
parameters in this parameter tuple are not writable.

Lock or unlock all the parameters in this tuple.

`disable(on)`

Sets the UI disable state of this parameter tuple in its node.
This is not the same as locking a parameter, as the underlying value
can still be modified. It’s closer to what a disable-when conditional
does, when a parameter is disabled automatically by it.

Sets the UI disable state of this parameter tuple in its node.

`isDisabled()` → `bool`

Returns the disable state of the parameter tuple, ignoring the lock state.
This can be used to read the result of a disable-when conditional.

It is recommended that [hou.OpNode.updateParmStates](OpNode.html#updateParmStates) is called before
executing this method either in non-graphical Houdini or when the owner
node has not yet been loaded into the Parameter Pane.

Returns the disable state of the parameter tuple, ignoring the lock state.

`hide(on)`

Sets the UI hidden state of this parameter tuple in its node.
Calling this method is equivalent to changing the `Invisible` checkbox
on the `Edit Parameter Interface` dialog, or hiding the parameter with
a hide-when conditional.

To hide a folder, use [hou.OpNode.setParmTemplateGroup](OpNode.html#setParmTemplateGroup). This method
cannot be used to hide a folder because a parm tuple corresponds to
a set of folders, not an individual folder.

To change the visibility of all new instances of the node type defined
by a digital asset, use [hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup)
as in the following example:

```
def showParmTupleInDefinition(parm_tuple, visible):
    '''parm_tuple is a hou.ParmTuple on an instance of the digital asset.'''
    definition = parm_tuple.node().type().definition()
    parm_template_group = definition.parmTemplateGroup()
    parm_template = parm_template_group.find(parm_tuple.name())
    parm_template.hide(not visible)
    parm_template_group.replace(parm_tuple.name(), parm_template)
    definition.setParmTemplateGroup(parm_template_group)
```

Sets the UI hidden state of this parameter tuple in its node.

`isHidden()` → `bool`

Returns the hidden state of the parameter tuple. This can be used to read
the result of a hide-when conditional.

It is recommended that [hou.OpNode.updateParmStates](OpNode.html#updateParmStates) is called before
executing this method either in non-graphical Houdini or when the owner
node has not yet been loaded into the Parameter Pane.

Returns the hidden state of the parameter tuple.

`isConstrained()` → `bool`

Returns True if the Parm’s parent node is an OBJ that is cooked and has
constraints.

Returns True if the Parm’s parent node is an OBJ that is cooked and has
constraints.

## Evaluation 

`eval()` → tuple of `int`, `float`, `str`, or [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evalute this parameter tuple at the current frame and returns the result as
a tuple of integers, floats or strings, or a [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.") object,
depending on the type of the parameter.

See also the [evalAtFrame](ParmTuple.html#evalAtFrame) and
[evalAtTime](ParmTuple.html#evalAtTime) methods.

Evalute this parameter tuple at the current frame and returns the result as
a tuple of integers, floats or strings, or a hou.Ramp object,
depending on the type of the parameter.

`evalAtTime(time)` → tuple of `int`, `float`, `str`, or [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evalute the parameter tuple at a given time and return the result as a
tuple of integers, floats, strings, or a Ramp object, depending on the type
of the parameter.

See also [evalAtFrame](ParmTuple.html#evalAtFrame).

Evalute the parameter tuple at a given time and return the result as a
tuple of integers, floats, strings, or a Ramp object, depending on the type
of the parameter.

`evalAtFrame(frame)` → tuple of `int`, `float`, `str`, or [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evalute the parameter tuple at a given frame and return the result as a
tuple of integers, floats, strings, or a Ramp object, depending on the type
of the parameter.

See also [evalAtTime](ParmTuple.html#evalAtTime).

Evalute the parameter tuple at a given frame and return the result as a
tuple of integers, floats, strings, or a Ramp object, depending on the type
of the parameter.

`evalAsFloats()` → tuple of `float`

Evaluates this parameter tuple at the current frame and returns the result
as a tuple of floats.

Raises `TypeError` if a value cannot be converted to a float.

Evaluates this parameter tuple at the current frame and returns the result
as a tuple of floats.

`evalAsFloatsAtFrame(frame)` → tuple of `float`

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple of floats.

Raises `TypeError` if a value cannot be converted to a float.

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple of floats.

`evalAsInts()` → tuple of `int`

Evaluates this parameter tuple at the current frame and returns the result
as a tuple of integers.

Raises `TypeError` if a value cannot be converted to an integer.

Evaluates this parameter tuple at the current frame and returns the result
as a tuple of integers.

`evalAsIntsAtFrame(frame)` → tuple of `int`

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple of integers.

Raises `TypeError` if a value cannot be converted to an integer.

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple of integers.

`evalAsRamps()` → [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evaluates this parameter tuple at the current frame and returns the result
as a tuple containing a [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.") object.

Raises `TypeError` if this is not a ramp parameter.

Evaluates this parameter tuple at the current frame and returns the result
as a tuple containing a hou.Ramp object.

`evalAsRampsAtFrame(frame)` → [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple containing a [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.") object.

Raises `TypeError` if this is not a ramp parameter.

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple containing a hou.Ramp object.

`evalAsStrings()` → tuple of `str`

Evaluates this parameter tuple at the current frame and returns the result
as a tuple of strings.

Raises `TypeError` if a value cannot be converted to a string.

Evaluates this parameter tuple at the current frame and returns the result
as a tuple of strings.

`evalAsStringsAtFrame(frame)` → tuple of `str`

Evaluates the parameter tuple at a frame and returns the result as a tuple
of strings.

Raises `TypeError` if a value cannot be converted to a string.

Evaluates the parameter tuple at a frame and returns the result as a tuple
of strings.

`evalAsGeometries()` → tuple of [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Evaluates this parameter tuple at the current frame and returns the result
as a tuple containing a [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

Raises `TypeError` if a value cannot be converted to a
[hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").

Evaluates this parameter tuple at the current frame and returns the result
as a tuple containing a hou.Geometry object.

`evalAsGeometriesAtFrame(frame)` → tuple of [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple containing a [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

Raises `TypeError` if a value cannot be converted to a
[hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.").

Evaluates this parameter tuple at a certain frame and returns the result as
a tuple containing a hou.Geometry object.

`evalAsJSONMaps()` → tuple of dict of `str` to `str`

Evaluates this parameter tuple at the current frame and returns the result
as a tuple containing JSON map structures (i.e. Python dictionary).

Raises `TypeError` or [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parameter
tuple is not a JSON map data parameter tuple.

Evaluates this parameter tuple at the current frame and returns the result
as a tuple containing JSON map structures (i.e.

`evalAsJSONMapsAtFrame(frame)` → tuple of dict of `str` to `str`

Evaluates this parameter tuple at a certain frame and returns the result as
a a tuple containing JSON map structures (i.e. Python dictionary).

Raises `TypeError` or [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parameter
tuple is not a JSON map data parameter tuple.

Evaluates this parameter tuple at a certain frame and returns the result as
a a tuple containing JSON map structures (i.e.

## Setting 

`set(values, language=None, follow_parm_references=True)`

Sets the values of the parameters in the tuple at the current frame.

values

A sequence of floats, integers or strings, corresponding to the
components of this parameter tuple.

For example, the parameter tuple for “translation” contains
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects for translation along each of the axes, “tx”,
“ty” and “tz”. If set is called with the following tuple of floats,
(2.5, 4.0, 5.5), then the parameter “tx” with be set to 2.5, “ty” will
be set to 4.0 and “tz” will be set to 5.5.

You can also pass in a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object for this argument to
create channel references from the parameters in this tuple to the
parameters in the passed-in tuple. If this tuple has more parameters
than the passed-in tuple then no work is performed on the extra
parameters. If the passed-in tuple has more parameters than this tuple
then the extra parameters are ignored.

language

This option only applies when setting to a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") value.
Specifies the expression language to use when creating channel
references from this parameter tuple to the given parameter tuple. Set
this option to an [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") object or `None` to choose the
default language.

follow\_parm\_references

This option only applies when setting to a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") value. It
defines the [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") that gets modified.

If set to `True`, this method first follows the
current channel references on this [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") to determine the
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") to modify. It acts to keep the chain of
references and sets a new channel reference on the [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")
that doesn’t have one yet.

If set to `False`, the current [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") is modified directly and the
chain of references is broken if there was an existing channel reference.

If this parameter tuple currently contains channel references to another
parameter tuple, this method will follow the channel references and change
the value of the referenced parameter tuple. If this is not the desired
behavior, first delete the channel reference for the
string parameters that don’t have the channel reference embedded in their
string value using [hou.Parm.deleteAllKeyframes](Parm.html#deleteAllKeyframes) or
[hou.Parm.revertToDefaults](Parm.html#revertToDefaults).

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if `values` has a different length than this
parameter tuple. Raises [hou.PermissionError](PermissionError.html) if any of the parameters
in this parameter tuple are not writable.

Sets the values of the parameters in the tuple at the current frame.

## Animation 

`saveClip(file_name, start=None, end=None, sample_rate=0)`

Saves the animation associated with the parameters of this tuple to the clip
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

Raises a hou.OperationFailed exception if none of the parameters of this
tuple have animation.

Raises a hou.OperationFailed exception if there is an error saving the
animation to file.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Saves the animation associated with the parameters of this tuple to the clip
file specified by file\_name.

`loadClip(file_name, sample_rate=0, start=None)`

Load animation for the parameters in this tuple from the clip file
specified by ‹file\_name›.
See [hou.ParmTuple.saveClip](ParmTuple.html#saveClip) for the list of supported clip file formats.

Any tracks in the clip file that do not match the name of the parameters
of this tuple will be ignored.

If ‹sample\_rate› is set to a non-zero, non-negative value, the
specified value will be used when loading the animation.
For example, if the current frame rate is 24 ([hou.fps()](fps.html "Return the number of frames per second.")) and
‹sample\_rate› is set to 12, the animation will be loaded with a keyframe
at every second frame since ‹sample\_rate› is half of the current
frame rate.

‹start› specifies the frame the loaded animation should start from.
By default the animation starts at the frame specified in the clip file.

Warning

Any existing keyframes for the parameters of this tuple that are
within the range of the loaded animation will be overwritten with
the loaded data.

This function will raise a hou.OperationFailed exception if there is an
error reading animation data from the file.

Load animation for the parameters in this tuple from the clip file
specified by file\_name.

`clipData(start=None, end=None, binary=True, use_blosc_compression=True, sample_rate=0)` → `str` for Python 2, `bytes` for Python 3

Returns the clip data for the parameters of this tuple.
This method is similar to [hou.ParmTuple.saveClip](ParmTuple.html#saveClip), except that it returns
the clip data (file contents) instead of saving the animation to a clip file.

‹start›, ‹end›, and ‹sample\_rate› behave the same as in
[hou.ParmTuple.saveClip](ParmTuple.html#saveClip).

If ‹binary› is `True`, return binary clip data otherwise, return plain
text (ASCII) clip data.

If ‹use\_blosc\_compression› is `True`, blosc compress the binary clip data.
This cannot be used for plain text (ASCII) clip data.

The returned clip data is a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for
more information.

Raises a hou.OperationFailed exception if none of the parameters of
this tuple have animation.

Raises a hou.InvalidInput exception if `start >= end`. If specifying only
‹start›, ensure that the specified value is less than the global
end frame. Likewise, if specifying only ‹end›, ensure it is larger than
the global start frame.

Raises a hou.InvalidInput exception if `binary = False` and
`use_blosc_compression = True`.

Returns the clip data for the parameters of this tuple.

`setClipData(data, binary=True, blosc_compressed=True, sample_rate=0, start=None)`

Load animation for the parameters of this tuple from the given clip ‹data›.
This method is similar to [hou.ParmTuple.loadClip](ParmTuple.html#loadClip), except that it loads
animation from the given clip data instead of a clip file.

‹sample\_rate› and ‹start› behave the same as in [hou.ParmTuple.loadClip](ParmTuple.html#loadClip).

‹binary› and ‹blosc\_compressed› specify the type of input data.

If ‹binary› is `True`, the given data is binary clip data otherwise, it
is plain text (ASCII) clip data.

If ‹blosc\_compressed› is `True`, the given data is blosc compressed
binary data. This cannot be used for plain text (ASCII) clip data.

The data must be a `bytes` object in Python 3 and a `str`
object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more
information.

Raises a hou.OperationFailed exception if the given data is invalid.

Raises a hou.InvalidInput exception if `binary = False` and
`blosc_compressed = True`.

Load animation for the parameters of this tuple from the given clip data.

`setPending(values)`

Sets the value of a parameter in the tuple at the current frame and marks
it as pending if the parameter is keyed.

values

A sequence of floats or strings, corresponding to the components of
this parameter tuple.

For example, the parameter tuple for “translation” contains Parm objects for
translation along each of the axes, “tx”, “ty” and “tz”. If set is called
with following tuple of floats, (2.5, 4.0, 5.5), then the parameter “tx”
with be set to 2.5, “ty” will be set to 4.0 and “tz” will be set to 5.5.

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if `values` has a different length than this
parameter tuple. Raises [hou.PermissionError](PermissionError.html) if any of the parameters
in this parameter tuple are not writable.

Sets the value of a parameter in the tuple at the current frame and marks
it as pending if the parameter is keyed.

`deleteAllKeyframes()`

Remove all the keyframes from this parameter tuple.

This method be approximately implemented as follows:

```
def deleteAllKeyframes(self):
for parm in self:
    parm.deleteAllKeyframes()
```

See also [hou.Parm.deleteAllKeyframes](Parm.html#deleteAllKeyframes).

Remove all the keyframes from this parameter tuple.

`deleteKeyframeAtFrame(frame)`

Removes a keyframe from this parameter tuple at the given frame.

This function will raise a hou.ObjectWasDeleted exception if it is invoked
on a parameter that does not exist in Houdini.

This function will raise a hou.PermissionError exception if writing to the
specified parameter is impossible.

This function will raise a hou.OperationFailed exception the parameter
doesn’t have a keyframe at the given frame.

See also [hou.ParmTuple.deleteAllKeyframes](ParmTuple.html#deleteAllKeyframes).

Removes a keyframe from this parameter tuple at the given frame.

`setAutoscope(bool_values)`

Changes the autoscope property of components of this parameter tuple.

bool\_values

A sequence of `True` or `False` values, where each value corresponds
to a component of this parameter. Where an element of `bool_values`
is `True`, that component will be autoscope.

For example, the parameter tuple for “translation” contains Parm objects for
translation along each of the axes, “tx”, “ty” and “tz”. If setAutoscope is
called with the following tuple of boolean values, (True, True, False), then
the parameter “tx” and “ty” will be automatically scoped, while “tz” will
not.

Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if `values` has a different length than this
parameter tuple. Raises [hou.PermissionError](PermissionError.html) if any of the parameters
in this parameter tuple are not writable.

Changes the autoscope property of components of this parameter tuple.

`setKeyframe(keyframe_vector)`

Sets a keyframe on this parameter.

keyframe\_vector

A sequence of keyframes for each component of the parameter tuple.

Raises `TypeError` if `keyframe` is not of type
[hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class."). Raises [hou.PermissionError](PermissionError.html) if this parameter
is not writable. Raises [hou.InvalidSize](InvalidSize.html "Raised when you pass a sequence of the wrong length to a function.") if `keyframe_vector` has a
different length than this parameter tuple.

Sets a keyframe on this parameter.

## Expressions 

`isShowingExpression()` → `bool`

Return whether this parameter is shown as an expression or as the

See also the `showExpression()` method.

Return whether this parameter is shown as an expression or as the

`showExpression(on)`

Sets the UI for the parm to show the expression instead of the value.
See also the `isShowingExpression()` method.

Sets the UI for the parm to show the expression instead of the value.

## Defaults 

`overwriteDefaults()`

Overwrite the default values with the current parameter tuple values.

Overwrite the default values with the current parameter tuple values.

`revertToAndRestorePermanentDefaults()`

Changes the value back to the defaults that ship with Houdini, and
restore those defaults.

See also the `revertToDefaults()` method.

Changes the value back to the defaults that ship with Houdini, and
restore those defaults.

`revertToDefaults()`

Changes the value back to the default(s).
See also the `revertToAndRestoreFactoryDefaults()` method.

Changes the value back to the default(s).

`isAtDefault(compare_temporary_defaults=True, compare_expressions=False)` → `bool`

Returns whether the parameter tuple is currently at its defaults.

`compare_temporary_defaults`:
When ‹compare\_temporary\_defaults› is True, `isDefault` also checks

`compare_expressions`:
When ‹compare\_Expressions› is True, `isDefault` compares the actual

See also the `revertToDefaults()` and
`revertToAndRestorePermanentDefaults()`methods.

Returns whether the parameter tuple is currently at its defaults.

`isAtRampDefault()` → `bool`

Returns whether the ramp parameter is currently at its default.

This tests all of the multiparm parameters associated with the
ramp by comparing to the special ramp default spare paramater data.
Ramps with no default spare data will never be at default.

Returns whether the ramp parameter is currently at its default.

## Multiparms 

`isMultiParmInstance()` → `bool`

Return whether this parameter is an instance of a multi parm. For example,
the `pt0`, `pt1`, `pt2`, etc. parameter tuples in an `add` SOP are
instances of a multiparm.

Return whether this parameter is an instance of a multi parm.

`isMultiParmParent()` → `bool`

Return whether this parameter is a parent multi parm, the number of
instances parameter or returns None otherwise

Return whether this parameter is a parent multi parm, the number of
instances parameter or returns None otherwise

`parentMultiParm()` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

Return the parent multi-parameter if this parameter is a multi-parameter
instance and None otherwise.

Return the parent multi-parameter if this parameter is a multi-parameter
instance and None otherwise.

`multiParmInstanceIndices()` → tuple of `int`

If this parameter is a multi-parameter instance, then return a tuple of
indices of where the parameter appears in the multi-parameter block and any
nested blocks. Indices for outer multi-parameter blocks are listed first.

For example if this parameter appears as the fourth instance in the
multi-parameter block then (3,) is returned.

As another example if this parameter appears as the third instance in the
multi-parameter block and the block itself appears as the first instance
of an outer multi-parameter block then (0, 2) is returned.

If this parameter is a multi-parameter instance, then return a tuple of
indices of where the parameter appears in the multi-parameter block and any
nested blocks.

`multiParmInstances()` → `tuple` of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

If this parameter corresponds to the number of instances for a multiparm,
return all the parameter tuples corresponding to all instances
of this multiparm.

Returns an empty tuple if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return all the parameter tuples corresponding to all instances
of this multiparm.

`multiParmInstancesPerItem()` → int

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

Returns 0 if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

`multiParmInstancesCount()` → int

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

Returns 0 if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return number of parameters per instance.

`multiParmStartOffset()` → int

If this parameter corresponds to the number of instances for a multiparm,
return the starting index used when building multi parameter names.
The default value is 1.

Returns 0 if this parameter is not for a multiparm.

If this parameter corresponds to the number of instances for a multiparm,
return the starting index used when building multi parameter names.

## CHOPs 

`createClip(parent_node, name, create_new, apply_immediately, current_value_only, create_locked, set_value_to_default)` → [hou.ChopNode](ChopNode.html "Class representing a CHOP node.")

Creates a Channel CHOP representing this parameter. The Channel CHOP is
created with the given name as a child of the given parent node. The
parent\_node is typically created via
[hou.OpNode.findOrCreateMotionEffectsNetwork](OpNode.html#findOrCreateMotionEffectsNetwork).

create\_new:
Always create a new Channel CHOP. If set to False, then if a Channel
CHOP already exists with the same name, it will be re-used. If the
parameter already exists on the Channel CHOP, the older parameter will
be removed first.

apply\_immediately:
If set to True, then the export flag on the Channel CHOP will be set.

current\_value\_only:
If set to True, then only the current value of the parameter will be
stored.

create\_locked:
If set to True, then the parameters are locked on creation.

set\_value\_to\_default:
If set to True, then the parameters are reverted to their default
values on creation

See also [hou.OpNode.findOrCreateMotionEffectsNetwork](OpNode.html#findOrCreateMotionEffectsNetwork).

Creates a Channel CHOP representing this parameter.

`appendClip(chop_node, apply_immediately, current_value_only, create_locked, set_value_to_default)`

Appends this parameter to the specified Channel CHOP.

apply\_immediately:
If set to True, then the export flag on the Channel CHOP will be set.

current\_value\_only:
If set to True, then only the current value of the parameter will be
stored.

create\_locked:
If set to True, then the parameters are locked on creation.

set\_value\_to\_default:
If set to True, then the parameters are reverted to their default
values on creation

Appends this parameter to the specified Channel CHOP.

## Hierarchy 

`containingFolders()` → tuple of `str`

Returns a tuple of strings corresponding to the names of the folders
containing this parameter.

For example, if this parameter is in the Shading folder and the Shading
folder is inside the Render folder, this method will return (“Render”,
“Shading”). Note that by folder name, we mean the label used in the
parameter dialog, not the internal parameter name.

Returns an empty tuple if this parameter is not inside a folder.

Note that calling this method on many parameters may be slow. For a faster
alternative, see [hou.OpNode.parmsInFolder](OpNode.html#parmsInFolder).

See also the `containingFolderSetParmTuples` method, and
[hou.OpNode.parmTuplesInFolder](OpNode.html#parmTuplesInFolder).

Returns a tuple of strings corresponding to the names of the folders
containing this parameter.

`containingFolderSetParmTuples()` → tuple of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Return a tuple of ParmTuples corresponding to the folders containing this
parameter.

For example, if this parameter is in the Shading folder and the Shading
folder is inside the Render folder, this method will return a tuple
containing the Render parm tuple and the Shading parm tuple. Any parm
tuples returned will be folder sets.

If this parameter is not inside a folder, an empty tuple is returned.

See also the `containingFolders()` method, and
[hou.OpNode.parmsInFolder](OpNode.html#parmsInFolder) and [hou.OpNode.parmTuplesInFolder](OpNode.html#parmTuplesInFolder).

Return a tuple of ParmTuples corresponding to the folders containing this
parameter.

`containingFolderIndices()` → tuple of `int`

Return a tuple of indices corresponding to the folders containing this
parameter. Each index refers to a folder in the corresponding folder set
parameter.

This method can be implemented as follows:

```
def containingFolderIndices(self):
return tuple(
    list(folder_set_parm_tuple.parmTemplate().folderNames()).index(
    folder_name)
    for folder_set_parm_tuple, folder_name in zip(
    parm.containingFolderSetParmTuples(), parm.containingFolders()))
```

This example makes a parameter visible in the parameter pane by opening
all the folders containing it.

```
def makeParmVisible(parm):
for folder_set_parm_tuple, folder_index in zip(
    parm.containingFolderSetParmTuples(),
    parm.containingFolderIndices()):
    folder_set_parm_tuple[0].set(folder_index)
```

Return a tuple of indices corresponding to the folders containing this
parameter.

## Clipboard 

`copyToParmClipboard()`

Copies this to the parameter clipboard.
See also [hou.parmClipboardContents()](parmClipboardContents.html "Returns the contents of the parameter clipboard as a tuple of copied parameter dictionaries.").

Copies this to the parameter clipboard.

## Misc 

`asCode(brief=False, save_values=True, save_keyframes=True, save_keys_in_frames=False, save_flag_values=True, save_aliases=True, function_name=None)` → `str`

Returns a script of Python statements that can be executed to
set the parameter tuple’s values, flags and other properties.
To run the script, use either Python’s `exec` or `execfile` functions.

`brief`

When ‹brief› is True, the output script omits commands for
setting values and flags that are set to the factory defaults.
The script also omits keyframe commands that set unused
values, slopes and accelerations. The value of ‹brief› must
be either True or False.
`save_values`:
When ‹save\_values› is True, `asCode` outputs commands
for setting the parameter tuple’s values. The value of
‹save\_values› must be either True or False.

`save_keyframes`

When ‹save\_keyframes› is True, `asCode` outputs commands
for creating the parameter tuple’s keyframes (if any). The value
of ‹save\_keyframes› must be either True or False.

`save_keys_in_frames`

When ‹save\_keys\_in\_frames› is True, `asCode` outputs commands
for setting channel and key times in samples (frames) instead
of seconds. This parameter has no effect if ‹save\_keyframes›
is set to False. The value of ‹save\_keys\_in\_frames› must be either
True or False.

`save_flag_values`

When ‹save\_flag\_values› is True, `asCode` outputs commands
for setting the parameter tuple’s flag values. The value of
‹save\_flag\_values› must be either True or False.

`save_aliases`

When ‹save\_aliases› is True, `asCode` outputs commands for
setting the parameter tuple’s channel aliases. The value of
‹save\_aliases› must be either True or False.

`function_name`

If ‹function\_name› is specified, then the output script
is wrapped in a Python function definition with the given name.
‹function\_name› must be a non-zero length string consisting of
only alphanumeric and underscore characters. Any invalid characters
are internally converted to underscores.

The wrapper function takes in a single argument which must be a
reference to an existing node parameter tuple. For symmetry,
the function also returns the parameter tuple reference.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter tuple.
pt = hou.parmTuple("/obj/geo1/t")

# Execute asCode and write the output script to file.
script = pt.asCode()
f = open("set_parm_tuple_properties.py", "w")
f.write(script)
f.close()

# Execute the script.  This will set the values, flag values
# and other properties on /obj/geo1's t parameter tuple.  It will
# also store a reference to the t parameter tuple into a variable
# named 'hou_parm_tuple'.
execfile("set_parm_tuple_properties.py")
```

Here is an example of saving the output into a function and then
calling it in Houdini:

```
# Get a reference to the target parameter tuple.
node = hou.parmTuple("/obj/geo1/t")

# Execute asCode and write the function definition to file.
func = p.asCode(function_name="setParmTupleProperties")
f = open("parmtuplelib.py", "w")
f.write(func)
f.close()

# Call the function definition to set the properties on another
# parameter tuple.
import parmtuplelib
hou_parm_tuple = parmtuplelib.setParmTupleProperties(node.parm("t"))
```

Returns a script of Python statements that can be executed to
set the parameter tuple’s values, flags and other properties.

## Scripts 

`pressScriptActionButton(arguments={})`

Emulates clicking a script action button on a parameter to trigger its script.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the action script could not be
run. An optional dictionary of arguments can be passed to the action
script. Returns the result of the execution of the script.

Note

This can be called on any type parameter to trigger its script action, it is not limited to only button parameters.

arguments

An optional dictionary of arguments for the callback script.
It lets you control the keyboard modifiers with boolean values for
'alt', 'shift', 'ctrl' and 'command'.

Emulates clicking a script action button on a parameter to trigger its script.

## As data 

See [recipes](../../network/recipes.html "How to save parameter settings and groups of nodes so you can recreate them when needed.") for more information.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this parameter.

Returns a JSON-like structure representing this parameter.

`setFromData(data: dict[str, Any]) -> None`

Updates the settings and value of this parameter from the given data (as returned by `ParmTuple.asData()`).

Updates the settings and value of this parameter from the given data (as returned by ParmTuple.asData()).

`valueAsData(**kwargs) -> Union[int, str, float, dict, list]`

Returns a JSON-like value representing the value of this parameter.

Returns a JSON-like value representing the value of this parameter.

`setValueFromData(data: Union[int, str, float, dict, list]) -> None`

Updates the value of this parameter from the given data (as returned by `ParmTuple.valueAsData()`).

Updates the value of this parameter from the given data (as returned by ParmTuple.valueAsData()).

`multiParmInstancesAsData(**kwargs) -> Sequence[dict[str, Any]]`

Returns a JSON-like structure representating any child instances of this multiparm.

Returns a JSON-like structure representating any child instances of this multiparm.

`setMultiParmInstancesFromData(data: Sequence[dict[str, Any]]) -> None`

Sets the child instances of this multiparm from the given data (as returned by `ParmTuple.multiParmInstancesAsData()`).

Sets the child instances of this multiparm from the given data (as returned by ParmTuple.multiParmInstancesAsData()).

`rampPointsAsData(**kwargs) -> Sequence[dict[str, Any]]`

Returns a JSON-like structure representing the points of this ramp parameter.

Returns a JSON-like structure representing the points of this ramp parameter.

`setRampPointsFromData(data: Sequence[dict[str, Any]]) -> None`

Sets the points of this ramp parameter from the given data (as returned by `ParmTuple.rampPointsAsData()`).

Sets the points of this ramp parameter from the given data (as returned by ParmTuple.rampPointsAsData()).

`templateAsData(children=True, **kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this tuple’s [template](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.").

Returns a JSON-like structure representing this tuple’s template.

`templateChildrenAsData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing the children of this tuple’s [template](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.").

Returns a JSON-like structure representing the children of this tuple’s template.

`insertTemplatesFromData(data: dict[str, Any], operation="insert_after", rename_conflicts=True) -> None`

Inserts spare parameters relative to this parameter, from the given data.

Inserts spare parameters relative to this parameter, from the given data.

---

# hou.addContextOptionChangeCallback()

_Kind: unknown_



[hou](index.html)

# hou.addContextOptionChangeCallback HOM function

Adds a callback to be executed when a default context option is changed.

`addContextOptionChangeCallback(callback)`

Adds a callback that is run every time a global context option is changed. This
refers to context options set in the Edit → Context Options window. The
callback is not run when a context option value is modified by a node, such as
the Edit Context Options LOP.

The callback is run whenever the value a context option changes, when a new
context option is added, the UI description of a context option is changed, or
when a context option is removed. In all cases, the name of the modified
context option is passed as a string to the callback function.

|  |  |
| --- | --- |
| See also | - [hou.contextOptionChangeCallbacks()](contextOptionChangeCallbacks.html) - [hou.removeContextOptionChangeCallback()](removeContextOptionChangeCallback.html) - [hou.setContextOption()](setContextOption.html) - [hou.setContextOptionConfig()](setContextOptionConfig.html) |

---

# hou.ch()

_Kind: unknown_



[hou](index.html)

# hou.ch HOM function

The same as evalParm(). Provided for backward compatibility.

`ch(path)` → int, float, or string

|  |  |
| --- | --- |
| See also | - [hou.evalParm()](evalParm.html) - [hou.evalParmTuple()](evalParmTuple.html) - [hou.chsop()](chsop.html) - [hou.chsoplist()](chsoplist.html) - [hou.parm](parm.html) - [hou.parmTuple](parmTuple.html) |

---

# hou.chsop()

_Kind: unknown_



[hou](index.html)

# hou.chsop HOM function

Evaluate a parameter that references a node, and return the absolute
path to the node.

`chsop(parameter_path) -> string`

|  |  |
| --- | --- |
| See also | - [hou.evalParm()](evalParm.html) - [hou.chsoplist()](chsoplist.html) |

---

# hou.chsoplist()

_Kind: unknown_



[hou](index.html)

# hou.chsoplist HOM function

Evaluate a parameter that references a node path list, and return a space separated list of absolute node paths.

`chsoplist(parameter_path) -> string`

|  |  |
| --- | --- |
| See also | - [hou.evalParm()](evalParm.html) - [hou.chsop()](chsop.html) |

---

# hou.contextOption()

_Kind: unknown_



[hou](index.html)

# hou.contextOption HOM function

Returns the value of a cook context option.

`contextOption(option)` → `float` or `str`

The return type will depend on the type of data used to set the option value.

Retrieves the current value of a cook context option. This may have been set
by a node requesting data from another node, or from the global default
context option values stored in the hip file. A number of context options are
also set and maintained automatically by Houdini. See
[hou.isAutoContextOption()](isAutoContextOption.html "Indicate whether the given context option is an automatic option.") for a list of these automatic options.

|  |  |
| --- | --- |
| See also | - [hou.contextOptionNames()](contextOptionNames.html) - [hou.hasContextOption()](hasContextOption.html) - [hou.isAutoContextOption()](isAutoContextOption.html) - [hou.setContextOption()](setContextOption.html) |

---

# hou.contextOptionChangeCallbacks()

_Kind: unknown_



[hou](index.html)

# hou.contextOptionChangeCallbacks HOM function

Returns all callbacks registered to be called when a default context option is changed.

`contextOptionChangeCallbacks()`

Returns all callbacks that have been registered with
[hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html "Adds a callback to be executed when a default context option is changed.").

|  |  |
| --- | --- |
| See also | - [hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html) - [hou.removeAllContextOptionChangeCallbacks()](removeAllContextOptionChangeCallbacks.html) - [hou.removeContextOptionChangeCallback()](removeContextOptionChangeCallback.html) - [hou.setContextOption()](setContextOption.html) - [hou.setContextOptionConfig()](setContextOptionConfig.html) |

---

# hou.contextOptionConfig()

_Kind: unknown_



[hou](index.html)

# hou.contextOptionConfig HOM function

Returns the string that holds the UI configuration for the default value of a context option.

`contextOptionConfig(option) -> str`

Returns a string associated with a context option that describes the
appearance of the UI for controlling the option’s default value in the Default
Context Options dialog.

See [hou.setContextOptionConfig()](setContextOptionConfig.html "Sets a string to hold the UI configuration for the default value of a context option.") for more information on the string format.

|  |  |
| --- | --- |
| See also | - [hou.setContextOptionConfig()](setContextOptionConfig.html) - [hou.setContextOption()](setContextOption.html) |

---

# hou.contextOptionNames()

_Kind: unknown_



[hou](index.html)

# hou.contextOptionNames HOM function

Returns the names of all available cook context options.

`contextOptionNames()` → `tuple` of `str`

Retrieves the names of all options available in the current cook context.
If this method is invoked outside a cook context, it will return the names
of all the default cook context options stored in the hip file. It will also
return all “automatic” context options

|  |  |
| --- | --- |
| See also | - [hou.contextOption()](contextOption.html) - [hou.hasContextOption()](hasContextOption.html) - [hou.setContextOption()](setContextOption.html) |

---

# hou.evalParm()

_Kind: unknown_



[hou](index.html)

# hou.evalParm HOM function

Evaluate a parameter, given either an absolute or a relative path to
it. Relative path searches are done from the node returned by . This
function is a shortcut for hou.parm(path).eval().

`evalParm(path)` → int, float, or string

The return type will depend on the type of the parameter.

When a parameter is evaluating, [hou.pwd()](pwd.html "If called from an evaluating parm, return the node containing the parm.
Otherwise, return Houdini’s global current node.  You can change this current
node with hou.cd") returns the node
containing that parameter, so hou.evalParm() can be used inside
expressions to perform relative parameter references.

This function throws a hou.NotAvailable exception if you call it from
MPlay.

|  |  |
| --- | --- |
| See also | - [hou.evalParmTuple()](evalParmTuple.html) - [hou.Parm](Parm.html) - [hou.ParmTuple](ParmTuple.html) |

---

# hou.evalParmTuple()

_Kind: unknown_



[hou](index.html)

# hou.evalParmTuple HOM function

Evaluate a parameter, given either an absolute or a relative path to
it. Relative path searches are done from the node returned by . This
function is a shortcut for hou.parmTuple(path).eval().

`evalParmTuple(path)` → tuple of `int`, `float`, or `str`, or [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

The return type will depend on the type of the parameter.

When a parameter is evaluating, [hou.pwd()](pwd.html "If called from an evaluating parm, return the node containing the parm.
Otherwise, return Houdini’s global current node.  You can change this current
node with hou.cd") returns the node
containing that parameter, so hou.evalParmTuple() can be used inside
expressions to perform relative parameter references.

This function throws a hou.NotAvailable exception if you call it from
MPlay.

|  |  |
| --- | --- |
| See also | - [hou.evalParm()](evalParm.html) - [hou.Parm](Parm.html) - [hou.ParmTuple](ParmTuple.html) |

---

# hou.evaluatingParm()

_Kind: unknown_



[hou](index.html)

# hou.evaluatingParm HOM function

Return the parameter that is currently evaluating.

`evaluatingParm()` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.")

You can call this function from a parameter expression to determine which
parameter is currently evaluating. This function provides the Python
equivalent of Hscript’s `$CH` variable.

|  |  |
| --- | --- |
| See also | - [hou.ScriptEvalContext](ScriptEvalContext.html) |

---

# hou.exprLanguage

_Kind: unknown_



[hou](index.html)

# hou.exprLanguage module

Enumeration of available expression languages.

## Values 

`hou.exprLanguage.Python`

`hou.exprLanguage.Hscript`

---

# hou.fileType

_Kind: unknown_



[hou](index.html)

# hou.fileType module

Enumeration of file types.

## Values 

`hou.fileType.Any`

`hou.fileType.Image`

`hou.fileType.Geometry`

`hou.fileType.Ramp`

`hou.fileType.Capture`

`hou.fileType.Clip`

`hou.fileType.Lut`

`hou.fileType.Cmd`

`hou.fileType.Midi`

`hou.fileType.I3d`

`hou.fileType.Chan`

`hou.fileType.Sim`

`hou.fileType.SimData`

`hou.fileType.Hip`

`hou.fileType.Otl`

`hou.fileType.Dae`

`hou.fileType.Gallery`

`hou.fileType.Directory`

`hou.fileType.Icon`

`hou.fileType.Ds`

`hou.fileType.Alembic`

`hou.fileType.Psd`

`hou.fileType.LightRig`

`hou.fileType.Gltf`

`hou.fileType.Movie`

`hou.fileType.Fbx`

`hou.fileType.Usd`

`hou.fileType.Sqlite`

---

# hou.hasContextOption()

_Kind: unknown_



[hou](index.html)

# hou.hasContextOption HOM function

Returns True if the specified option exists in the current cook context.

`hasContextOption(option)` → `bool`

This method tests for options that may have been set by a node requesting
data from another node, or that are set in the default cook context options
stored with the hip file.

|  |  |
| --- | --- |
| See also | - [hou.contextOption()](contextOption.html) - [hou.contextOptionNames()](contextOptionNames.html) - [hou.setContextOption()](setContextOption.html) |

---

# hou.isAutoContextOption()

_Kind: unknown_



[hou](index.html)

# hou.isAutoContextOption HOM function

Indicate whether the given context option is an “automatic” option.

`isAutoContextOption(option)` → `bool`

Return `True` if the specified context option is an automatic option, whose value is normally controlled by Houdini rather than set by the user. This does not necessarily indicate that the current value has been set automatically, as any context option can be overridden by a script or a node in the network. But if an automatic option is not being set by any other source, it will still be set to a value determined by the following rules:

`fend`

The last frame of the global Houdini frame range. Equivalent to the`FEND` global variable.

`finc`

The current playbar step size.

`fps`

The current playbar frames per second (FPS) setting.

`fstart`

The first frame of the global Houdini frame range. Equivalent to the`FSTART` global variable.

`rfend`

The last frame of the current playback range. Equivalent to the`RFEND` global variable.

`rfstart`

The first frame of the current playback range. Equivalent to the`RFSTART` global variable.

`ropcook`

An integer value that will be `1` while a ROP node is running, otherwise `0`.

`ropend`

The last frame of the range being evaluated by the currently cooking ROP node. If no ROP node is cooking, it will be equal to the `fend` automatic option.

`ropinc`

The increment value of the frame range being evaluated by the currently cooking ROP node. If no ROP node is cooking, it will be equal to the `finc` automatic option.

`ropname`

A string set to the name of the ROP node that is currently running, otherwise an empty string.

`roppath`

A string set to the full path of the ROP node that is currently running, otherwise an empty string.

`ropstart`

The first frame of the range being evaluated by the currently cooking ROP node. If no ROP node is cooking, it will be equal to the `fstart` automatic option.

|  |  |
| --- | --- |
| See also | - [hou.contextOption()](contextOption.html) - [hou.contextOptionNames()](contextOptionNames.html) - [hou.isAutoContextOptionOverridden()](isAutoContextOptionOverridden.html) |

---

# hou.isAutoContextOptionOverridden()

_Kind: unknown_



[hou](index.html)

# hou.isAutoContextOptionOverridden HOM function

Indicate whether the given context option is an “automatic” option that is currently overridden from its automatic value.

`isAutoContextOptionOverridden(option)` → `bool`

Return `True` if the specified context option is an automatic option, and that option has been overridden to replace the automatic value. This will be the case if an automatic option value is overwritten by a script, a node, or as a result of cooking a ROP. For a list of automatic context options, see [hou.isAutoContextOption()](isAutoContextOption.html "Indicate whether the given context option is an automatic option.").

|  |  |
| --- | --- |
| See also | - [hou.contextOption()](contextOption.html) - [hou.contextOptionNames()](contextOptionNames.html) - [hou.isAutoContextOption()](isAutoContextOption.html) |

---

# hou.lvar()

_Kind: unknown_



[hou](index.html)

# hou.lvar HOM function

Return the value of a node’s local variable. Call this function from
expressions inside node parameters.

`lvar(name)` → float or string

Many node algorithms involve iterating over a series of points (or primitives
or vertices, but we’ll use points for the examples). These nodes evaluate
their parameters for each point, setting a variable that you can access from
an expression in that parameter to a value specific to that point. For
example, the TX variable is set to evaluate to the X value of the position of
the current point. These variables are called local variables because they
are local to the expressions inside parameters in the node.

In the Hscript expression language, you use $ to evaluate local variables,
just like how you evaluate global variables. In Python, you use
the lvar function. So, the Python equivalent of `$TX` is `lvar("TX")`.

Tip

Inside a parameter expression you can drop the `hou.` prefix from the
call to lvar, since Houdini implicitly runs `from hou import *` when
it evaluates expressions.

If you call this function from outside a parameter expression it will raise
[hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available."). If you call it with an invalid variable name,
it will raise [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes."). Note that you cannot use this
function to evaluate Houdini global variables; instead use
[hou.expandString()](expandString.html "Expands global variables and expressions in a string at the current frame.").

Note that [hou.SopNode.curPoint](SopNode.html#curPoint) and similar methods on the
[hou.SopNode](SopNode.html "Represents a surface node.") class return the current point
that the node is iterating over. Using the point, you can evaluate attributes,
etc, to perform the equivalent of a local variable. You can also access
information that may not be accessible through local variables.

|  |  |
| --- | --- |
| See also | - [hou.SopNode.curPoint](SopNode.html#curPoint) - [hou.SopNode.curPoint2](SopNode.html#curPoint2) - [hou.SopNode.curPrim](SopNode.html#curPrim) - [hou.SopNode.curPrim2](SopNode.html#curPrim2) - [hou.SopNode.curVertex](SopNode.html#curVertex) - [hou.SopNode.curVertex2](SopNode.html#curVertex2) - [hou.expandString()](expandString.html) |

---

# hou.parm()

_Kind: unknown_



[hou](index.html)

# hou.parm HOM function

Given a path string, return a Parm object. Return None if the path
does not refer to a parameter.

`parm(path)` → [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or `None`

If the path starts with a `/`, Houdini will look for a parameter with
that exact path. Otherwise, the Houdini searches relative to the current node
path. For each occurrence of `..` in the path, Houdini will move up one node
from the current node location.

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.path()
'/obj/geo1'
>>> hou.parmTuple("/obj/geo1/t")
<hou.ParmTuple t in /obj/geo1>
>>> hou.parmTuple("/obj/geo1/t")[0]
<hou.Parm tx in /obj/geo1>
>>> hou.parm("/obj/geo1/tx")
<hou.Parm tx in /obj/geo1>
>>> hou.setPwd(node)
>>> hou.parm("t")
<hou.Parm tx in /obj/geo1>
```

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if you call it from MPlay.

|  |  |
| --- | --- |
| See also | - [hou.Parm](Parm.html) - [hou.evalParm()](evalParm.html) - [hou.parmTuple()](parmTuple_.html) |

---

# hou.parmBakeChop

_Kind: unknown_



[hou](index.html)

# hou.parmBakeChop module

Enumeration of Bake Chop modes.

See [hou.Parm.keyframesRefit](Parm.html#keyframesRefit).

## Values 

`hou.parmBakeChop.Off`

`hou.parmBakeChop.KeepExportFlag`

`hou.parmBakeChop.DisableExportFlag`

`hou.parmBakeChop.CreateDeleteChop`

---

# hou.parmClipboardContents()

_Kind: unknown_



[hou](index.html)

# hou.parmClipboardContents HOM function

Returns the contents of the parameter clipboard as a tuple of copied parameter dictionaries.

`parmClipboardContents()` → tuple of dictionaries

Returns a tuple of dictionaries, one per copied [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.").
Each dictionary has the following keys.

`path`

The path of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") parameter when it was copied.

`value`

The evaluated value of the parameter when it was copied as a string.

`expression`

The expression of the parameter when it was copied as a string.

`expressionLanguage`

The expression language of the parameter when it was copied.
This is a string. To convert to a [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.")
object, use `getattr(hou.exprLanguage, expr_language_str)`.

|  |  |
| --- | --- |
| See also | - [hou.Parm.copyToParmClipboard](Parm.html#copyToParmClipboard) - [hou.ParmTuple.copyToParmClipboard](ParmTuple.html#copyToParmClipboard) |

---

# hou.parmCondType

_Kind: unknown_



[hou](index.html)

# hou.parmCondType module

Enumeration of available parameter conditional types.

## Values 

`hou.parmCondType.DisableWhen`

`hou.parmCondType.HideWhen`

`hou.parmCondType.NoCookWhen`

---

# hou.parmExtrapolate

_Kind: unknown_



[hou](index.html)

# hou.parmExtrapolate module

Enumeration of Extrapolation methods when evaluating value outside the keyframe range.

## Values 

`hou.parmExtrapolate.Default`

`hou.parmExtrapolate.Hold`

`hou.parmExtrapolate.Cycle`

`hou.parmExtrapolate.Extend`

`hou.parmExtrapolate.Slope`

`hou.parmExtrapolate.CycleOffset`

`hou.parmExtrapolate.Oscillate`

---

# hou.parmTuple()

_Kind: unknown_



[hou](index.html)

# hou.parmTuple HOM function

Given a path string, return a ParmTuple object. Return None if the path
does not refer to a parameter tuple.

`parmTuple(path)` → [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") or `None`

If the path starts with a `/`, Houdini will look for a parameter tuple with
that exact path. Otherwise, the Houdini searches relative to the current node
path. For each occurrence of `..` in the path, Houdini will move up one node
from the current node location.

When a parameter is evaluating, [hou.pwd()](pwd.html "If called from an evaluating parm, return the node containing the parm.
Otherwise, return Houdini’s global current node.  You can change this current
node with hou.cd") returns the node
containing that parameter, so hou.parmTuple() can be used inside
expressions to perform relative parameter references.

```
>>> node = hou.node("/obj").createNode("geo")
>>> node.path()
'/obj/geo1'
>>> hou.parmTuple("/obj/geo1/t")
<hou.ParmTuple t in /obj/geo1>
>>> hou.setPwd(node)
>>> hou.parmTuple("tx")
<hou.ParmTuple t in /obj/geo1>
```

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if you call it from MPlay.

|  |  |
| --- | --- |
| See also | - [hou.ParmTuple](ParmTuple.html) - [hou.evalParmTuple()](evalParmTuple.html) - [hou.parm()](parm_.html) |

---

# hou.removeAllContextOptionChangeCallbacks()

_Kind: unknown_



[hou](index.html)

# hou.removeAllContextOptionChangeCallbacks HOM function

Stops all callbacks from being executed when a default context option is changed.

`removeAllContextOptionChangeCallbacks()`

Removes all callbacks that were previously registered with
[hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html "Adds a callback to be executed when a default context option is changed.").

|  |  |
| --- | --- |
| See also | - [hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html) - [hou.contextOptionChangeCallbacks()](contextOptionChangeCallbacks.html) - [hou.removeContextOptionChangeCallback()](removeContextOptionChangeCallback.html) - [hou.setContextOption()](setContextOption.html) - [hou.setContextOptionConfig()](setContextOptionConfig.html) |

---

# hou.removeContextOption()

_Kind: unknown_



[hou](index.html)

# hou.removeContextOption HOM function

Removes the default value for a cook context option.

`removeContextOption(option)`

Removes the named context option from the set of default options.

Note that “automatic” context options cannot be removed. Calling this method
for an automatic context option will only remove any explicit overrides set
with [hou.setContextOption()](setContextOption.html "Sets the default value for a cook context option."). The named context option will just revert to
its automatically generated value.

|  |  |
| --- | --- |
| See also | - [hou.contextOption()](contextOption.html) - [hou.contextOptionNames()](contextOptionNames.html) - [hou.hasContextOption()](hasContextOption.html) - [hou.setContextOption()](setContextOption.html) |

---

# hou.removeContextOptionChangeCallback()

_Kind: unknown_



[hou](index.html)

# hou.removeContextOptionChangeCallback HOM function

Stops a callback from being executed when a default context option is changed.

`removeContextOptionChangeCallback(callback)`

Removes a callback that was previously registered with
[hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html "Adds a callback to be executed when a default context option is changed."). If the supplied callback is not
currently registered, a [hou.OperationFaile](OperationFaile.html) exception is raised.

|  |  |
| --- | --- |
| See also | - [hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html) - [hou.contextOptionChangeCallbacks()](contextOptionChangeCallbacks.html) - [hou.removeAllContextOptionChangeCallbacks()](removeAllContextOptionChangeCallbacks.html) - [hou.setContextOption()](setContextOption.html) - [hou.setContextOptionConfig()](setContextOptionConfig.html) |

---

# hou.scriptLanguage

_Kind: unknown_



[hou](index.html)

# hou.scriptLanguage module

Enumeration of available script languages.

## Values 

`hou.scriptLanguage.Python`

`hou.scriptLanguage.Hscript`

---

# hou.setContextOption()

_Kind: unknown_



[hou](index.html)

# hou.setContextOption HOM function

Sets the default value for a cook context option.

`setContextOption(option, value)`

If the named context option doesn’t already exist, it is created as part of
the set of default cook context options that are stored with the hip file.
Passing a value of `None` will remove the named context option from the set of
default options. The value may be either a string or a number.

Note that the value for “automatic” context options can be overridden by this
method, but setting them to `None` will not remove these context options. It
will cause them to revert to their automatically generated values.

|  |  |
| --- | --- |
| See also | - [hou.contextOption()](contextOption.html) - [hou.contextOptionNames()](contextOptionNames.html) - [hou.hasContextOption()](hasContextOption.html) |

---

# hou.setContextOptionConfig()

_Kind: unknown_



[hou](index.html)

# hou.setContextOptionConfig HOM function

Sets a string to hold the UI configuration for the default value of a context option.

`setContextOptionConfig(option, config)`

Associates a configuration string `string` with the context option named `option`.
This value is saved in the HIP file, similar to the context option’s default value.

The string content is interpreted by the built-in Context Option editor pane. If a user or studio create their own context option editor UI, they can store arbitrary configuration data in this string.
However, in that case, you should avoid using the built-in editor because it will overwrite the string.

Warning

While we provide API for getting and setting a config string, SideFX does not consider the actual format of the string, as written by the built-in context option editor pane, to be public API.
**The format may change without notice between versions**.
If you write rely on the config strings created by Houdini, you should understand that they may stop working someday.

The current content is a JSON dictionary with the following keys:

|  |  |  |
| --- | --- | --- |
| `label` | `str` | A human-readable label for the context option. |
| `type` | `str` | This controls what type of interface the context option editor shows the user for editing the value. It only configures the user interface. Anyone can still set the option to any value through scripting.  `text`  A plain text field.  `number`  A text field that expects a number.  `file_path`  A text field with a button to open a file chooser.  `node_path`  A text field with a button to open a node chooser.  `float_slider`  A numeric text field with a slider. Other config keys below control the slider range.  `int_slider`  A numeric text field with a slider that snaps to integers. Other config keys below control the slider range.  `string_menu`  A pop-up menu that sets the option to a string value. See the `menu_items` key below.  `int_menu`  A pop-up menu that sets the option to an integer value. See the `menu_items` and `autovalues` keys below.  `py_menu`  A pop-up menu that runs a Python script to generate the menu item labels and values. See the `menu_source` key below.  `checkbox`  A checkbox. Sets the option value to `0` or `1`.  `heading`  The option label is displayed as a heading without any editor. You can use this to organize the options into categories. |
| `order` | `int` | The order in which the option appears in the editor view. Any time the user drag-reorders an option this number is overwritten. |
| `comment` | `str` | A string explaining the purpose of the context option. |
| `menu_items` | `array` | A list of `[label_str, value]` pairs, used for mene type editor UIs. |
| `autovalues` | `bool` | Whether `int_menu` type options should use automatically generated values. If this is on, the “values” for the menu items are set to `0`, `1`, `2`, etc., ignoring the “value” part of the paris in `menu_items`. |
| `menu_source` | `str` | For a `py_menu` type option, this is the Python source code for generating the menu. If this string is one line (that is, the string contains no newline characters), Houdini evaluates it as an expression. If this string has multiple lines, Houdini runs it as if it was the body of a function, so it should `return` the menu items. The result should be a `list` of `(label_str, value)` pairs. |
| `minimum` | `int` or `float` | The low end of the slider for `int_slider` and `float_slider` types. |
| `min_locked` | `bool` | If this is true, the UI doesn’t let the user manually enter numbers smaller than `minimum`. |
| `maximum` | `int` or `float` | The high end of the slider for `int_slider` and `float_slider` types. |
| `max_locked` | `bool` | If this is true, the UI doesn’t let the user manually enter numbers larger than `maximum`. |

|  |  |
| --- | --- |
| See also | - [hou.contextOptionConfig()](contextOptionConfig.html) - [hou.setContextOption()](setContextOption.html) |

---
