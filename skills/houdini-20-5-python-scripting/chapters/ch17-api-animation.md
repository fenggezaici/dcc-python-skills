# Animation

# hou.AnimBar

_Kind: unknown_



[hou](index.html)

# hou.AnimBar class

The animation toolbar lives above the playbar or at the bottom of the
animation editor, and consists of simple slider tools for easily manipulating animation curves.

You cannot instantiate this object directly. Call [hou.playbar.animBar](playbar.html#animBar) or [hou.ChannelEditorPane.animBar](ChannelEditorPane.html#animBar) instead.

## Methods 

`tools(shown_only: bool=True)` → `tuple`

Returns a tuple of strings consisting of the ids of the tools currently
present on the animation toolbar. If `shown_only` is set to `False`, will
instead return the ids of all tools, including those that have been removed
from the toolbar.

Returns a tuple of strings consisting of the ids of the tools currently
present on the animation toolbar.

`hiddenTools()` → `tuple`

Returns a tuple of strings consisting of the ids of the tools that have
been removed from the animation toolbar.

Returns a tuple of strings consisting of the ids of the tools that have
been removed from the animation toolbar.

`setTools(tool_ids: tuple)`

Sets the active tools on the animation toolbar, replacing the previously
active tools.

`tool_ids` is a tuple of strings consisting of the ids of the tools to be
set.

Sets the active tools on the animation toolbar, replacing the previously
active tools.

`removeTool(id: str)`

Removes a tool with the given id from the animation toolbar.

Removes a tool with the given id from the animation toolbar.

`addTool(id: str, index: int=-1)`

Adds the tool with the given id to the animation toolbar, if it is not
already present.

`id` is the id of the tool to add.

`index` is an optional argument specifying the position at which to add the
tool. If not provided, the tool is added at the end of the toolbar.

Adds the tool with the given id to the animation toolbar, if it is not
already present.

`reset()`

Resets the animation toolbar, adding back all removed tools and placing
them back in their original order.

Resets the animation toolbar, adding back all removed tools and placing
them back in their original order.

`showLabels(show: bool)`

Shows or hides the labels that are displayed below each tool.

Shows or hides the labels that are displayed below each tool.

`labelsShown()` → `bool`

Returns whether or not full labels are currently displayed for each tool.

Returns whether or not full labels are currently displayed for each tool.

`setToolSize(size)`

Sets the size of the tools on the animation toolbar.

`size` is a [hou.animBarToolSize](animBarToolSize.html "Enumeration of values for the size options for Animation Toolbar tools.")

Sets the size of the tools on the animation toolbar.

`toolSize()` → [hou.animBarToolSize](animBarToolSize.html "Enumeration of values for the size options for Animation Toolbar tools.")

Returns the current size of the tools on the animation toolbar.

Returns the current size of the tools on the animation toolbar.

---

# hou.BaseKeyframe

_Kind: unknown_



[hou](index.html)

# hou.BaseKeyframe class

Abstract base class for all keyframe class.

|  |  |
| --- | --- |
| Inheritance | - **hou.BaseKeyframe**   - [hou.Keyframe](Keyframe.html)   - [hou.StringKeyframe](StringKeyframe.html) |

## Methods 

`asCode(brief=False, save_keys_in_frames=False, function_name=None)` → `str`

Returns a script of Python statements that can be executed to create
the keyframe. To run the script, use either Python’s `exec`
or `execfile` functions.

`brief`

When ‹brief› is True, the output script omits commands for
setting unused values, slopes and accelerations. This parameter
only applies to non-string keyframes. The value of ‹brief› must
be either True or False.

`save_keys_in_frames`

When ‹save\_keys\_in\_frames› is True, `asCode` outputs commands
for setting channel and key times in samples (frames) instead
of seconds. The value of ‹save\_keys\_in\_frames› must be either
True or False.

`function_name`

If ‹function\_name› is specified, then the output script
is wrapped in a Python function definition with the given name.
‹function\_name› must be a non-zero length string consisting of
only alphanumeric and underscore characters. Any invalid characters
are internally converted to underscores.

The function returns a reference to the newly created keyframe
object.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target keyframe.
tx_parm = hou.parm("/obj/geo1/tx")
key = tx_parm.keyframes()[0]

# Execute asCode and write the output script to file.
script = key.asCode()
f = open("create_key.py", "w")
f.write(script)
f.close()

# Execute the script.  The new keyframe will be stored 
# in the 'hou_keyframe' variable.
execfile("create_key.py")

# Commit the keyframe back into the node parameter.
tx_parm.setKeyframe(hou_keyframe)
```

Here is an example of saving the output into a function and then
calling it in Houdini:

```
# Get a reference to the target keyframe.
tx_parm = hou.node("/obj/geo1").Parm("tx")
key = tx_parm.keyframes()[0]

# Execute asCode and write the function definition to file.
func = key.asCode(function_name="createKeyframe")
f = open("keylib.py", "w")
f.write(func)
f.close()

# Call the function definition.
import keylib
hou_keyframe = keylib.createKeyframe()

# Commit the keyframe back into the node parameter.
tx_parm.setKeyframe(hou_keyframe)
```

Returns a script of Python statements that can be executed to create
the keyframe.

`evaluatedType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Returns the type that the keyframe evaluates to.

Returns the type that the keyframe evaluates to.

`expression()` → `str`

Returns the keyframe’s expression. For example, in cases where the keyframe has had two values set the interpolating function is returned e.g. “bezier()”, “spline()” etc.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if an expression has not been set.

See `setExpression()` and `isExpressionSet()`.

Returns the keyframe’s expression.

`expressionLanguage()` → [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enum value

Returns the keyframe’s expression’s language.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if an expression language has not ben set.

See `setExpression()`, and `isExpressionLanguageSet()`.

Returns the keyframe’s expression’s language.

`frame()` → `double`

Returns the keyframe’s frame number.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the frame or time has not been set.

See `setFrame()` and `setTime()`.

Returns the keyframe’s frame number.

`isExpressionLanguageSet()` → `bool`

Returns whether the keyframe expression’s language is set.

See `setExpression()` and `expressionLanguage()`.

Returns whether the keyframe expression’s language is set.

`isExpressionSet()` → `bool`

Returns whether the keyframe’s expression is set.

See `setExpression()` and `expression()`.

Returns whether the keyframe’s expression is set.

`isTimeSet()` → `bool`

Returns whether the keyframe’s time is set.

See `setTime()` and `time()`.

Returns whether the keyframe’s time is set.

`setExpression(expression, language=None)`

Sets the keyframe’s expression and language.

This function raises TypeError if `language` is not a value from [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.").

See `expression()`, `expressionLanguage()`, `isExpressionSet()`, `isExpressionLanguageSet()`.

Sets the keyframe’s expression and language.

`setFrame(frame)`

Sets the keyframe’s frame number. Using the number of frames per second ([hou.fps()](fps.html "Return the number of frames per second.")), setting the frame number also sets the time. For example, with an fps of 24, then setting the frame number to 49 will set the time to 2 seconds.

See `frame()`.

Sets the keyframe’s frame number.

`setTime(time)`

Sets the keyframe’s time in seconds. Using the number of frames per second ([hou.fps()](fps.html "Return the number of frames per second.")), setting the time also sets the frame number. For example, with an fps of 24, then setting the time to 2 seconds will set the frame number to 49.

See `time()`.

Sets the keyframe’s time in seconds.

`time()` → `double`

Returns the keyframe’s time in seconds.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the time or frame has not been set.

See `setTime()` and `setFrame()`.

Returns the keyframe’s time in seconds.

---

# hou.Bookmark

_Kind: unknown_



[hou](index.html)

# hou.Bookmark class

Represents a bookmark.

You cannot instantiate this object directly. Call [hou.anim.newBookmark](anim.html#newBookmark)
instead.

## Methods 

`name()` → `str`

Returns the name of this bookmark.

Returns the name of this bookmark.

`setName(name)`

Updates the name of the bookmark.

Updates the name of the bookmark.

`startFrame()` → `int`

Returns the start frame of this bookmark.

Returns the start frame of this bookmark.

`setStartFrame(start_frame)`

Updates the start frame of the bookmark.

Updates the start frame of the bookmark.

`endFrame()` → `int`

Returns the end frame of this bookmark.

Returns the end frame of this bookmark.

`setEndFrame(end_frame)`

Updates the end frame of the bookmark.

Updates the end frame of the bookmark.

`comment()` → `str`

Returns the comment of this bookmark.

Returns the comment of this bookmark.

`setComment(comment)`

Updates the comment of the bookmark.

Updates the comment of the bookmark.

`color()` → [hou.Color](Color.html "Represents a color value.")

Returns the color of this bookmark.

Returns the color of this bookmark.

`setColor(color)`

Updates the color of the bookmark.

The `color` parameter should be a [hou.Color](Color.html "Represents a color value.").

Updates the color of the bookmark.

`visible()` → `bool`

Returns whether or not this bookmark is visible.

Returns whether or not this bookmark is visible.

`setVisible(visible)`

Updates the visibility of the bookmark.

Updates the visibility of the bookmark.

`isTemporary()` → `bool`

Returns whether or not this bookmark is marked as temporary.

Returns whether or not this bookmark is marked as temporary.

`setTemporary(temporary)`

Marks this bookmark as temporary or not. Temporary bookmarks are not saved
when exporting bookmarks, nor are they saved in the .hip file by default.

See [hou.anim.saveBookmarks](anim.html#saveBookmarks).

Marks this bookmark as temporary or not.

`isEnabled()` → `bool`

Returns whether or not this bookmark is enabled.

Returns whether or not this bookmark is enabled.

`enable(enabled)`

Enable or disable this bookmark. Disabled bookmarks are greyed out on
the playbar.

Enable or disable this bookmark.

`metadata(key, default_value=None)` → Any

Returns the metadata associated with the given key, or default\_value
if no such key exists in the metadata.

key

The name of the metadata property to return.

default\_value

Value to return if no property with the given key exists in the
metadata.

Returns the metadata associated with the given key, or default\_value
if no such key exists in the metadata.

`setMetadata(key, value, type_hint = hou.fieldType.NoSuchField)`

Adds a metadata property to this bookmark.

key

The name of the metadata property to add.

value

The value to store as metadata.

type\_hint

Used to determine the exact [hou.fieldType](fieldType.html "Enumeration of field types.") desired when the
specified value is too ambiguous to determine the type.

Adds a metadata property to this bookmark.

`sessionId()` - `int`

Returns the ID of the bookmark.
Note that this is a per-session ID that is not guaranteed to be the same
between different sessions.

Returns the ID of the bookmark.

---

# hou.Keyframe

_Kind: unknown_



[hou](index.html)

# hou.Keyframe class

Class representing the default keyframe type, a numerical keyframe.

|  |  |
| --- | --- |
| Inheritance | - [hou.BaseKeyframe](BaseKeyframe.html)  - **hou.Keyframe** |

## Methods 

`__init__(values)`

Return a new Keyframe object. You can pass no parameters (the result will
have no value set), a float value, a float value and float time, or a
Keyframe object.

Return a new Keyframe object.

`accel()` → `double`

Returns the acceleration leaving the keyframe.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the acceleration has
not been set.

Returns the acceleration leaving the keyframe.

`asJSON(brief=False, save_keys_in_frames=False)` → `dict`

Returns a JSON dictionary that represents the keyframe. The dictionary
includes the frame time, value/expression, and the slope and acceleration
parameters. If the `brief` parameter is set to True a smaller set of
key/value pairs are included in the dictionary to reduce space usage.
If the `save_keys_in_frames` parameter is True the dictionary uses a frame
number instead of a time value.

See also the [fromJSON](Keyframe.html#fromJSON) method.

Returns a JSON dictionary that represents the keyframe.

`fromJSON(keyframe_dict)`

Sets the keyframe time, value and parameters using the key/value pairs from
a JSON dictionary.

See also the [asJSON](Keyframe.html#asJSON) method.

Sets the keyframe time, value and parameters using the key/value pairs from
a JSON dictionary.

`evaluatedType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type of the keyframe’s evaluated value. For keyframes
storing numerical values this method returns [hou.parmData.Float](parmData.html#Float).

Return the data type of the keyframe’s evaluated value.

`inAccel()` → `double`

Returns the acceleration entering the keyframe.

This method raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the acceleration has
not been set or it is tied.

Returns the acceleration entering the keyframe.

`inSlope()` → `double`

Returns the slope entering the keyframe.

This method raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the slope has not been
set or the slope is tied.

Returns the slope entering the keyframe.

`interpretAccelAsRatio(on)`

Sets whether Houdini should interpret the acceleration values entering
and leaving the keyframe as a single ratio. When set to True, the
ratio of the in-acceleration to out-acceleration is always maintained.
If, for example, the in-acceleration is made to be twice as large
using the Animation Editor, then the out-acceleration will automatically
be adjusted to be twice as large as well. This is the default behavior
for Houdini keyframes.

Sets whether Houdini should interpret the acceleration values entering
and leaving the keyframe as a single ratio.

`inValue()` → `double`

Returns the value entering the keyframe.

This method raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the value
has not been set or the value is tied.

Returns the value entering the keyframe.

`isAccelInterpretedAsRatio()` → `bool`

Returns True if the acceleration values entering and leaving the
keyframe are interpreted as a ratio by Houdini.

Returns True if the acceleration values entering and leaving the
keyframe are interpreted as a ratio by Houdini.

`isAccelSet()` → `bool`

Returns True if the acceleration entering or leaving the keyframe has
been set.

Returns True if the acceleration entering or leaving the keyframe has
been set.

`isAccelTied()` → `bool`

Returns True if the acceleration entering the keyframe has not been set.

Returns True if the acceleration entering the keyframe has not been set.

`isAccelUsed()` → `bool`

Returns True if the acceleration entering or leaving the keyframe is
being used.

Returns True if the acceleration entering or leaving the keyframe is
being used.

`isInSlopeAuto()` → `bool`

Returns True if the slope entering the keyframe is set to automatic.

Returns True if the slope entering the keyframe is set to automatic.

`isSlopeAuto()` → `bool`

Returns True if the slope leaving the keyframe is set to automatic.

Returns True if the slope leaving the keyframe is set to automatic.

`isSlopeSet()` → `bool`

Returns True if the slope entering or leaving the keyframe has been set.

Returns True if the slope entering or leaving the keyframe has been set.

`isSlopeTied()` → `bool`

Returns True if the slope entering the keyframe has not been set.

Returns True if the slope entering the keyframe has not been set.

`isSlopeUsed()` → `bool`

Returns True if the slope entering or leaving the keyframe is being used.

Returns True if the slope entering or leaving the keyframe is being used.

`isValueSet()` → `bool`

Returns True if the value entering or leaving the keyframe has been set.

Returns True if the value entering or leaving the keyframe has been set.

`isValueTied()` → `bool`

Returns True if the value entering the keyframe has not been set.

Returns True if the value entering the keyframe has not been set.

`isValueUsed()` → `bool`

Returns True if the value entering or leaving the keyframe is being used.

Returns True if the value entering or leaving the keyframe is being used.

`setAccel(accel)`

Sets the acceleration leaving the keyframe.

Sets the acceleration leaving the keyframe.

`setInAccel(in_accel)`

Sets the acceleration entering the keyframe. Sets the acceleration
leaving the keyframe, if not already set. Unties the acceleration.

Sets the acceleration entering the keyframe.

`setInSlope(in_slope)`

Sets the slope entering the keyframe. Sets the slope leaving the keyframe,
if not already set. Unties the slope.

Sets the slope entering the keyframe.

`setInSlopeAuto(on)`

Sets the slope entering the keyframe to automatic.

Sets the slope entering the keyframe to automatic.

`setInValue(in_value)`

Sets the value entering the keyframe. Sets the value leaving the keyframe,
if not already set. Unties the value.

Sets the value entering the keyframe.

`setSlope(slope)`

Sets the slope leaving the keyframe.

Sets the slope leaving the keyframe.

`setSlopeAuto(on)`

Sets the slope leaving the keyframe to automatic.

Sets the slope leaving the keyframe to automatic.

`setValue(value)`

Sets the value leaving the keyframe.

Sets the value leaving the keyframe.

`slope()` → `double`

Returns the slope leaving the keyframe.

This method raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the slope
has not been set.

Returns the slope leaving the keyframe.

`unsetInAccel()`

Unsets the acceleration entering the keyframe and tie the acceleration.

Unsets the acceleration entering the keyframe and tie the acceleration.

`unsetInSlope()`

Unsets the slope entering the keyframe and tie the slope.

Unsets the slope entering the keyframe and tie the slope.

`unsetInValue()`

Unsets the value entering the keyframe and tie the values.

Unsets the value entering the keyframe and tie the values.

`useAccel(on)`

Sets the acceleration used flag.

Sets the acceleration used flag.

`useSlope(on)`

Sets the slope used flag.

Sets the slope used flag.

`useValue(on)`

Sets the value used flag.

Sets the value used flag.

`value()` → `double`

Returns the value leaving the keyframe.

This method raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the value
has not been set.

Returns the value leaving the keyframe.

## Methods from [hou.BaseKeyframe](BaseKeyframe.html) 

`asCode(brief=False, save_keys_in_frames=False, function_name=None)` → `str`

Returns a script of Python statements that can be executed to create
the keyframe. To run the script, use either Python’s `exec`
or `execfile` functions.

`brief`

When ‹brief› is True, the output script omits commands for
setting unused values, slopes and accelerations. This parameter
only applies to non-string keyframes. The value of ‹brief› must
be either True or False.

`save_keys_in_frames`

When ‹save\_keys\_in\_frames› is True, `asCode` outputs commands
for setting channel and key times in samples (frames) instead
of seconds. The value of ‹save\_keys\_in\_frames› must be either
True or False.

`function_name`

If ‹function\_name› is specified, then the output script
is wrapped in a Python function definition with the given name.
‹function\_name› must be a non-zero length string consisting of
only alphanumeric and underscore characters. Any invalid characters
are internally converted to underscores.

The function returns a reference to the newly created keyframe
object.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target keyframe.
tx_parm = hou.parm("/obj/geo1/tx")
key = tx_parm.keyframes()[0]

# Execute asCode and write the output script to file.
script = key.asCode()
f = open("create_key.py", "w")
f.write(script)
f.close()

# Execute the script.  The new keyframe will be stored 
# in the 'hou_keyframe' variable.
execfile("create_key.py")

# Commit the keyframe back into the node parameter.
tx_parm.setKeyframe(hou_keyframe)
```

Here is an example of saving the output into a function and then
calling it in Houdini:

```
# Get a reference to the target keyframe.
tx_parm = hou.node("/obj/geo1").Parm("tx")
key = tx_parm.keyframes()[0]

# Execute asCode and write the function definition to file.
func = key.asCode(function_name="createKeyframe")
f = open("keylib.py", "w")
f.write(func)
f.close()

# Call the function definition.
import keylib
hou_keyframe = keylib.createKeyframe()

# Commit the keyframe back into the node parameter.
tx_parm.setKeyframe(hou_keyframe)
```

Returns a script of Python statements that can be executed to create
the keyframe.

`expression()` → `str`

Returns the keyframe’s expression. For example, in cases where the keyframe has had two values set the interpolating function is returned e.g. “bezier()”, “spline()” etc.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if an expression has not been set.

See `setExpression()` and `isExpressionSet()`.

Returns the keyframe’s expression.

`expressionLanguage()` → [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enum value

Returns the keyframe’s expression’s language.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if an expression language has not ben set.

See `setExpression()`, and `isExpressionLanguageSet()`.

Returns the keyframe’s expression’s language.

`frame()` → `double`

Returns the keyframe’s frame number.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the frame or time has not been set.

See `setFrame()` and `setTime()`.

Returns the keyframe’s frame number.

`isExpressionLanguageSet()` → `bool`

Returns whether the keyframe expression’s language is set.

See `setExpression()` and `expressionLanguage()`.

Returns whether the keyframe expression’s language is set.

`isExpressionSet()` → `bool`

Returns whether the keyframe’s expression is set.

See `setExpression()` and `expression()`.

Returns whether the keyframe’s expression is set.

`isTimeSet()` → `bool`

Returns whether the keyframe’s time is set.

See `setTime()` and `time()`.

Returns whether the keyframe’s time is set.

`setExpression(expression, language=None)`

Sets the keyframe’s expression and language.

This function raises TypeError if `language` is not a value from [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.").

See `expression()`, `expressionLanguage()`, `isExpressionSet()`, `isExpressionLanguageSet()`.

Sets the keyframe’s expression and language.

`setFrame(frame)`

Sets the keyframe’s frame number. Using the number of frames per second ([hou.fps()](fps.html "Return the number of frames per second.")), setting the frame number also sets the time. For example, with an fps of 24, then setting the frame number to 49 will set the time to 2 seconds.

See `frame()`.

Sets the keyframe’s frame number.

`setTime(time)`

Sets the keyframe’s time in seconds. Using the number of frames per second ([hou.fps()](fps.html "Return the number of frames per second.")), setting the time also sets the frame number. For example, with an fps of 24, then setting the time to 2 seconds will set the frame number to 49.

See `time()`.

Sets the keyframe’s time in seconds.

`time()` → `double`

Returns the keyframe’s time in seconds.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the time or frame has not been set.

See `setTime()` and `setFrame()`.

Returns the keyframe’s time in seconds.

---

# hou.StringKeyframe

_Kind: unknown_



[hou](index.html)

# hou.StringKeyframe class

|  |  |
| --- | --- |
| Inheritance | - [hou.BaseKeyframe](BaseKeyframe.html)  - **hou.StringKeyframe** |

## Methods 

`asJSON(brief=False, save_keys_in_frames=False)` → `dict`

Returns a JSON dictionary that describes the keyframe. The dictionary
includes the keyframe time and the expression if it has been set. If the
`save_keys_in_frames` parameter is set to True, a frame number is used
instead of a time.

See also the [fromJSON](StringKeyframe.html#fromJSON) method.

Returns a JSON dictionary that describes the keyframe.

`fromJSON(keyframe_dict)`

Sets the keyframe time and expression using the key/value pairs from a JSON
dictionary.

See also the [asJSON](StringKeyframe.html#asJSON) method.

Sets the keyframe time and expression using the key/value pairs from a JSON
dictionary.

`evaluatedType()` → hou.parmData enum value

Return the data type of the keyframe’s evaluated value. For string
keyframes this method returns [hou.parmData.String](parmData.html#String).

Return the data type of the keyframe’s evaluated value.

## Methods from [hou.BaseKeyframe](BaseKeyframe.html) 

`asCode(brief=False, save_keys_in_frames=False, function_name=None)` → `str`

Returns a script of Python statements that can be executed to create
the keyframe. To run the script, use either Python’s `exec`
or `execfile` functions.

`brief`

When ‹brief› is True, the output script omits commands for
setting unused values, slopes and accelerations. This parameter
only applies to non-string keyframes. The value of ‹brief› must
be either True or False.

`save_keys_in_frames`

When ‹save\_keys\_in\_frames› is True, `asCode` outputs commands
for setting channel and key times in samples (frames) instead
of seconds. The value of ‹save\_keys\_in\_frames› must be either
True or False.

`function_name`

If ‹function\_name› is specified, then the output script
is wrapped in a Python function definition with the given name.
‹function\_name› must be a non-zero length string consisting of
only alphanumeric and underscore characters. Any invalid characters
are internally converted to underscores.

The function returns a reference to the newly created keyframe
object.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target keyframe.
tx_parm = hou.parm("/obj/geo1/tx")
key = tx_parm.keyframes()[0]

# Execute asCode and write the output script to file.
script = key.asCode()
f = open("create_key.py", "w")
f.write(script)
f.close()

# Execute the script.  The new keyframe will be stored 
# in the 'hou_keyframe' variable.
execfile("create_key.py")

# Commit the keyframe back into the node parameter.
tx_parm.setKeyframe(hou_keyframe)
```

Here is an example of saving the output into a function and then
calling it in Houdini:

```
# Get a reference to the target keyframe.
tx_parm = hou.node("/obj/geo1").Parm("tx")
key = tx_parm.keyframes()[0]

# Execute asCode and write the function definition to file.
func = key.asCode(function_name="createKeyframe")
f = open("keylib.py", "w")
f.write(func)
f.close()

# Call the function definition.
import keylib
hou_keyframe = keylib.createKeyframe()

# Commit the keyframe back into the node parameter.
tx_parm.setKeyframe(hou_keyframe)
```

Returns a script of Python statements that can be executed to create
the keyframe.

`expression()` → `str`

Returns the keyframe’s expression. For example, in cases where the keyframe has had two values set the interpolating function is returned e.g. “bezier()”, “spline()” etc.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if an expression has not been set.

See `setExpression()` and `isExpressionSet()`.

Returns the keyframe’s expression.

`expressionLanguage()` → [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.") enum value

Returns the keyframe’s expression’s language.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if an expression language has not ben set.

See `setExpression()`, and `isExpressionLanguageSet()`.

Returns the keyframe’s expression’s language.

`frame()` → `double`

Returns the keyframe’s frame number.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the frame or time has not been set.

See `setFrame()` and `setTime()`.

Returns the keyframe’s frame number.

`isExpressionLanguageSet()` → `bool`

Returns whether the keyframe expression’s language is set.

See `setExpression()` and `expressionLanguage()`.

Returns whether the keyframe expression’s language is set.

`isExpressionSet()` → `bool`

Returns whether the keyframe’s expression is set.

See `setExpression()` and `expression()`.

Returns whether the keyframe’s expression is set.

`isTimeSet()` → `bool`

Returns whether the keyframe’s time is set.

See `setTime()` and `time()`.

Returns whether the keyframe’s time is set.

`setExpression(expression, language=None)`

Sets the keyframe’s expression and language.

This function raises TypeError if `language` is not a value from [hou.exprLanguage](exprLanguage.html "Enumeration of available expression languages.").

See `expression()`, `expressionLanguage()`, `isExpressionSet()`, `isExpressionLanguageSet()`.

Sets the keyframe’s expression and language.

`setFrame(frame)`

Sets the keyframe’s frame number. Using the number of frames per second ([hou.fps()](fps.html "Return the number of frames per second.")), setting the frame number also sets the time. For example, with an fps of 24, then setting the frame number to 49 will set the time to 2 seconds.

See `frame()`.

Sets the keyframe’s frame number.

`setTime(time)`

Sets the keyframe’s time in seconds. Using the number of frames per second ([hou.fps()](fps.html "Return the number of frames per second.")), setting the time also sets the frame number. For example, with an fps of 24, then setting the time to 2 seconds will set the frame number to 49.

See `time()`.

Sets the keyframe’s time in seconds.

`time()` → `double`

Returns the keyframe’s time in seconds.

This function raises [hou.KeyframeValueNotSet](KeyframeValueNotSet.html) if the time or frame has not been set.

See `setTime()` and `setFrame()`.

Returns the keyframe’s time in seconds.

---

# hou.addAnimationLayer()

_Kind: unknown_



[hou](index.html)

# hou.addAnimationLayer HOM function

Adds an Animation Layer to an existing Animation Layer Mixer.

`addAnimationLayer( layermixer, layername="" )` → `hou.OpNode`

Returns the created CHOP Channel node.

`layermixer`

A Layer CHOP on which to add the animation layer. A new multi instance will
be added, its name set to `layername`.

`layername`

The layer name of the new layer.

|  |  |
| --- | --- |
| See also | - [hou.createAnimationLayers()](createAnimationLayers.html) - [hou.removeAnimationLayer()](removeAnimationLayer.html) - [hou.createAnimationClip()](createAnimationClip.html) |

---

# hou.anim

_Kind: unknown_



[hou](index.html)

# hou.anim module

Module which contains functions for working with animation utilities.

## Functions 

`newBookmark(name, start_frame, end_frame)` → [hou.Bookmark](Bookmark.html "Represents a bookmark.")

Creates and returns a new [hou.Bookmark](Bookmark.html "Represents a bookmark.") object using the provided
options. You must use this function to create new bookmarks; you cannot
instantiate the `Bookmark` class directly.

Creates and returns a new hou.Bookmark object using the provided
options.

`bookmarks()` → `tuple` of [hou.Bookmark](Bookmark.html "Represents a bookmark.")s

Returns a tuple of current [hou.Bookmark](Bookmark.html "Represents a bookmark.")s, sorted by start time.

Returns a tuple of current hou.Bookmarks, sorted by start time.

`getBookmark(session_id)` → [hou.Bookmark](Bookmark.html "Represents a bookmark.")

This method is deprecated in favor of [hou.anim.bookmark](anim.html#bookmark).

Returns the [hou.Bookmark](Bookmark.html "Represents a bookmark.") with the matching session id, or returns None if
there is no such bookmark.

This method is deprecated in favor of hou.anim.bookmark.

`bookmark(session_id)` → [hou.Bookmark](Bookmark.html "Represents a bookmark.")

Returns the [hou.Bookmark](Bookmark.html "Represents a bookmark.") with the matching session id, or returns None if
there is no such bookmark.

Returns the hou.Bookmark with the matching session id, or returns None if
there is no such bookmark.

`saveBookmarks(filename, bookmarks=None, include_temporary=False)` → `bool`

Saves a provided list of [hou.Bookmark](Bookmark.html "Represents a bookmark.") objects to the given json
file. If the second argument is left empty, the list of current bookmarks
will be saved instead. Returns True on success, or False otherwise.

`filename`

Name of the file to export the bookmarks to. It should have either a
.json or .otio extension.

`bookmarks`

If provided, only the given bookmarks will be saved instead of saving
all bookmarks.

`include_temporary`

Whether or not bookmarks marked as temporary should be included in the
saved file. False by default. See [hou.Bookmark.setTemporary](Bookmark.html#setTemporary).

Saves a provided list of hou.Bookmark objects to the given json
file.

`loadBookmarks(filename, remove_existing=True)` → `bool`

Loads the list of bookmarks from the given file, returning True on success
or False otherwise. Note that any existing hou.Bookmark objects will
be invalid.

`filename`

Name of the file to load the bookmarks from. It should have either a
.json or .otio extension.

`remove_existing`

Whether or not to remove existing bookmarks before loading the new ones.

Loads the list of bookmarks from the given file, returning True on success
or False otherwise.

`saveBookmarksToString(bookmarks=None, include_temporary=False, binary=True)` → `bytes`

Returns the data for the bookmarks as ASCII or binary, depending on the
`binary` argument.

`bookmarks`

If provided, only the given bookmarks will be saved instead of saving
all bookmarks.

`include_temporary`

Whether or not bookmarks marked as temporary should be included in the
saved file. False by default. See [hou.Bookmark.setTemporary](Bookmark.html#setTemporary).

`binary`

Whether to return the data string in ASCII or binary.

Returns the data for the bookmarks as ASCII or binary, depending on the
binary argument.

`loadBookmarksFromString(data, remove_existing=True)`

Loads the given bookmarks from the provided string.

`data`

ASCII or binary string returned by `saveBookmarksToString`.

`remove_existing`

Whether or not to remove existing bookmarks before loading the new ones.

Loads the given bookmarks from the provided string.

`clearBookmarks()`

Clears out all bookmarks. Note that any existing hou.Bookmark objects will
be invalid.

Clears out all bookmarks.

`removeBookmarks(bookmarks)`

Deletes the given bookmarks and removes them from the list of active bookmarks.
The `bookmarks` parameter should be a list of [hou.Bookmark](Bookmark.html "Represents a bookmark.") objects.

Deletes the given bookmarks and removes them from the list of active bookmarks.

`addBookmarksChangedCallback(callback)`

Registers a callback function to be executed whenever the current bookmarks
are modified.

Registers a callback function to be executed whenever the current bookmarks
are modified.

`removeBookmarksChangedCallback(callback)`

Removes an existing callback.

Removes an existing callback.

`getGeometryChannels(collection_name, geometry, channel_names=None)`

This method is deprecated in favor of [hou.anim.mergeGeometryChannels](anim.html#mergeGeometryChannels).

Writes geometry channels which were previously added to the channel list
back into the provided geometry as channel primitives.

`collection_name`

Name of the collection from which to fetch the geometry channels.

`geometry`

Writeable geometry which the channel primitives will be written to.

`channel_names`

List of names of channels in the given collection to fetch. If not
specified, all channels in the collection will be fetched.

See also:

- [hou.ChannelList.addGeometryChannels](ChannelList.html#addGeometryChannels)
- [hou.ChannelList.addNodeGeometryChannels](ChannelList.html#addNodeGeometryChannels)
- [hou.playbar.setChannelList](playbar.html#setChannelList)

This method is deprecated in favor of hou.anim.mergeGeometryChannels.

`mergeGeometryChannels(collection_name, geometry, channel_names=None)`

Writes geometry channels which were previously added to the channel list
back into the provided geometry as channel primitives.

`collection_name`

Name of the collection from which to fetch the geometry channels.

`geometry`

Writeable geometry which the channel primitives will be written to.

`channel_names`

List of names of channels in the given collection to fetch. If not
specified, all channels in the collection will be fetched.

See also:

- [hou.ChannelList.addGeometryChannels](ChannelList.html#addGeometryChannels)
- [hou.ChannelList.addNodeGeometryChannels](ChannelList.html#addNodeGeometryChannels)
- [hou.playbar.setChannelList](playbar.html#setChannelList)

Writes geometry channels which were previously added to the channel list
back into the provided geometry as channel primitives.

`setGeometryChannels(collection_name, geometry, channel_names)`

Updates an existing scoped geometry channels collection with channels from
the specified geometry. If channels with conflicting names already exist
in the geometry, they will be overwritten.

`collection_name`

Name of the collection which the given channels will be added to.

`geometry`

Geometry from which to fetch the new channel primitives from.

`channel_names`

List of names of channels to add to the collection. If empty,
all channels in the geometry will be added.

Updates an existing scoped geometry channels collection with channels from
the specified geometry.

`setGeometryChannelsFromPattern(collection_name, geometry, pattern)`

Updates an existing scoped geometry channels collection with channels from
the specified geometry. If channels with conflicting names already exist
in the geometry, they will be overwritten.

`collection_name`

Name of the collection which the given channels will be added to.

`geometry`

Geometry from which to fetch the new channel primitives from.

`pattern`

Pattern string, of channel primitives to add to the collection.

Updates an existing scoped geometry channels collection with channels from
the specified geometry.

`setGeometryChannelPending(collection_name, channel_name, value)`

Sets the value of the scoped geometry channel at the current frame and marks
it as pending.

`collection_name`

Name of the collection which the channel belongs to.

`channel_name`

Name of the channel to modify.

`value`

Pending value to set at the current frame. If None, any pending keys
for the channel will be cleared.

Sets the value of the scoped geometry channel at the current frame and marks
it as pending.

`isGeometryChannelPending(collection_name, channel_name)`

Returns whether or not a channel has a pending value.

`collection_name`

Name of the collection which the channel belongs to.

`channel_name`

Name of the channel.

Returns whether or not a channel has a pending value.

`isGeometryChannelPinned(collection_name, channel_name=None)` → bool

Returns whether or not a geometry channel is pinned. If the second argument
is left empty, returns whether or not all channels in the collection are
pinned.

`collection_name`

Name of the collection which the channel belongs to.

`channel_name`

Name of the channel.

Returns whether or not a geometry channel is pinned.

`getPinnedGeometryChannels(collection_name)`

This method is deprecated in favor of [hou.anim.pinnedGeometryChannels](anim.html#pinnedGeometryChannels).

Returns a list of all pinned geometry channels in the provided collection.

`collection_name`

Name of the collection.

This method is deprecated in favor of hou.anim.pinnedGeometryChannels.

`pinnedGeometryChannels(collection_name)`

Returns a list of all pinned geometry channels in the provided collection.

`collection_name`

Name of the collection.

Returns a list of all pinned geometry channels in the provided collection.

`lockGeometryChannelCollection(collection_name, lock)`

Locks or unlocks a geometry channel collection, by preventing editing of its
channels.

`collection_name`

Name of the collection to modify

`lock`

Whether to lock or unlock the collection.

Locks or unlocks a geometry channel collection, by preventing editing of its
channels.

`addGeometryChannelsChangedCallback(collection_name, callback, on_mouse_up=True)`

Registers a callback function to be executed whenever geometry channels in
the given collection are modified. The collection must have already been
added to the channel list with `hou.playbar.setChannelList`.

`collection_name`

Name of the collection from which to listen for changes.

`callback`

Callback function, accepting two parameters, a tuple of the names
of geometry channels that have been changed, and the collection name.

`on_mouse_up`

When modifying geometry channels in the Channel Editor, whether this
callback should be triggered only on mouse up, or continuously as
channels are modified. Defaults to True, for only on mouse up.

See also:

- [hou.ChannelList.addGeometryChannels](ChannelList.html#addGeometryChannels)
- [hou.ChannelList.addNodeGeometryChannels](ChannelList.html#addNodeGeometryChannels)
- [hou.playbar.setChannelList](playbar.html#setChannelList)

Registers a callback function to be executed whenever geometry channels in
the given collection are modified.

`removeGeometryChannelsChangedCallback(collection_name, callback, on_mouse_up=True)`

Removes an existing callback from the given geometry channels collection.

`collection_name`

Name of the collection from which to remove a callback.

`callback`

Callback function to remove.

`on_mouse_up`

Whether the callback to remove was registered for mouse up events or
not. Must match the same value passed in when originally registering
the callback with `addGeometryChannelsChangedCallback`.

Removes an existing callback from the given geometry channels collection.

`slopeMode()` → [hou.slopeMode](slopeMode.html "Enumeration of values for default Slope Mode when inserting new keys into a channel.")

Returns the current slope mode for inserting new keys, auto or manual.

Returns the current slope mode for inserting new keys, auto or manual.

`setSlopeMode(mode)`

Set the default slope mode to one of the following:

- `hou.slopeMode.Manual`: Newly inserted keys will be set to manual slope mode.
- `hou.slopeMode.Automatic`: Newly inserted keys will be set to automatic slope mode.

Set the default slope mode to one of the following:

---

# hou.animBarToolSize

_Kind: unknown_



[hou](index.html)

# hou.animBarToolSize module

Enumeration of values for the size options for Animation Toolbar tools.

## Values 

`hou.animBarToolSize.Compact`

`hou.animBarToolSize.Standard`

`hou.animBarToolSize.Wide`

`hou.animBarToolSize.ExtraWide`

---

# hou.bookmarkEvent

_Kind: unknown_



[hou](index.html)

# hou.bookmarkEvent module

Enumeration of the bookmark events that can be handled by callback functions.

See [hou.playbar.addBookmarksChangedCallback](playbar.html#addBookmarksChangedCallback).

## Values 

`hou.bookmarkEvent.Created`

This event is triggered when a new bookmark has been created.

`hou.bookmarkEvent.Modified`

This event is triggered when a bookmark has been modified.

`hou.bookmarkEvent.Deleted`

This event is triggered when a bookmark has been deleted.

`hou.bookmarkEvent.Reset`

This event is triggered when the list of bookmarks has been reset or cleared, such as when loading a new set of bookmarks from a file.

`hou.bookmarkEvent.InteractionStarted`

This event is triggered when a new user interaction begins on a bookmark,
such as dragging it.

`hou.bookmarkEvent.InteractionFinished`

This event is triggered when releasing the bookmark after interacting with
it.

---

# hou.clipInfo()

_Kind: unknown_



[hou](index.html)

# hou.clipInfo HOM function

`clipInfo(data, binary=True, blosc_compressed=True)` → `dict`

Returns a dictionary with information about the clip specified by ‹data›.
The returned dictionary contains the following keys:

- `"start"` → the start frame in the clip
- `"length"` → the clip length
- `"rate"` → the clip’s sample rate
- `"tracks"` → a list of the track names in the clip

All values in the returned dictionary are strings (or list of strings for `"tracks"`).

‹binary› and ‹blosc\_compressed› specify the format of the given ‹data›.

- If ‹binary› is `True`, the given data is binary clip data otherwise it is plain text (ASCII) clip data.
- If ‹blosc\_compressed› is `True`, the given data is blosc compressed
  binary clip data. This cannot be used with ASCII clip data.

The `data` must be a `bytes` object in Python 3 and a `str` object in Python 2.
See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more information.

Raises a hou.InvalidInput exception if `binary = False` and
`blosc_compressed = True`.

Raises a hou.OperationFailed exception if the given ‹data› is invalid.

---

# hou.convertClipData()

_Kind: unknown_



[hou](index.html)

# hou.convertClipData HOM function

`convertClipData(data, from_binary, from_blosc_compression, to_binary, to_blosc_compression)` → `str` for Python 2, `bytes` for Python 3

Converts the given clip ‹data› from the given format into the specified format.

‹from\_binary› and ‹from\_blosc\_compression› specify the format of the given ‹data›.

- If ‹from\_binary› is `True`, the given data is binary clip data otherwise it is plain text (ASCII) clip data.
- If ‹from\_blosc\_compression› is `True`, the given data contains blosc compressed binary clip data. This cannot be used with ASCII clip data.

‹to\_binary› and ‹to\_blosc\_compression› specify the format the data should be converted to.

- If ‹to\_binary› is `True`, convert to a binary clip data otherwise convert to ASCII clip data.
- If ‹to\_blosc\_compression› is `True`, convert to blosc compressed binary clip data. This cannot be used with ASCII clip data.

The data passed into this function must be a `bytes` object in Python 3 and a
`str` object in Python 2. Similarly, the data returned by this function is a `bytes` object in Python 3 and a `str` object in Python 2. See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more information.

Raises a hou.InvalidInput exception if `from_binary = False` and
`from_blosc_compression = True`, or if `to_binary = False` and
`to_blosc_compression = True`.

Raises a hou.OperationFailed exception if the given ‹data› is invalid.

---

# hou.convertKeyframesToClipData()

_Kind: unknown_



[hou](index.html)

# hou.convertKeyframesToClipData HOM function

`convertKeyframesToClipData(keyframe_map, binary=True, use_blosc_compression=True)` → `str`

Converts the given keyframes into clip data.

`keyframe_map`

A dictionary mapping parameter names (`str`) to a list of keyframes for
the parameter ([hou.Keyframe](Keyframe.html "Class representing the default keyframe type, a numerical keyframe.")).

‹binary› and ‹use\_blosc\_compression› specify the format of the returned clip data.

- If ‹binary› is `True`, the returned data is binary clip data.
  Otherwise it is plain text (ASCII) clip data.
- If ‹use\_blosc\_compression› is `True`, the returned data is blosc compressed
  binary clip data. This cannot be used with ASCII clip data.

Raises a hou.InvalidInput exception if `binary = False` and
`use_blosc_compression = True`.

Raises a hou.OperationFailed exception if the given ‹keyframe\_map› is empty.

---

# hou.createAnimationClip()

_Kind: unknown_



[hou](index.html)

# hou.createAnimationClip HOM function

Creates an Animation Clip Mixer from the parameters in the Channel List.

`createAnimationClip( path="",set_export=False )` → `hou.ChopNode`

`path`

A full path to the location of the Channel CHOP node to create.
The parent CHOPnet will be created automatically. If `path` empty,
the default animation clip path will be used. If a node already exists,
a new node will still be created by with a numbered name.

`set_export`

Set the Export flag after creating the Channel CHOP.

|  |  |
| --- | --- |
| See also | - [hou.addAnimationLayer()](addAnimationLayer.html) - [hou.removeAnimationLayer()](removeAnimationLayer.html) - [hou.createAnimationLayers()](createAnimationLayers.html) |

---

# hou.createAnimationLayers()

_Kind: unknown_



[hou](index.html)

# hou.createAnimationLayers HOM function

Creates an Animation Layer Mixer from the parameters in the Channel List.

`createAnimationLayers( path="" )` → `hou.ChopNode`

Returns the created node of a the existing one if it already exists.

`path`

A full path to the location of the Layer CHOP node to create.
The parent CHOPnet will be created automatically. If `path` empty,
the default animation layers path will be used.

|  |  |
| --- | --- |
| See also | - [hou.addAnimationLayer()](addAnimationLayer.html) - [hou.removeAnimationLayer()](removeAnimationLayer.html) - [hou.createAnimationClip()](createAnimationClip.html) |

---

# hou.createApexRootNode()

_Kind: unknown_



[hou](index.html)

# hou.createApexRootNode HOM function

Creates a new APEX session graph and returns its root node.

`createApexRootNode()` → `hou.ApexNode`

|  |  |
| --- | --- |
| See also | - [hou.apexNodeBySessionId()](apexNodeBySessionId.html) - [hou.ApexNode](ApexNode.html) |

---

# hou.ik package

_Kind: unknown_



Module containing functions related to inverse kinematics.

## API 

- [hou.ik.Joint](Joint.html)

  Represents a joint in an inverse kinematics skeleton.
- [hou.ik.Skeleton](Skeleton.html)

  Represents a skeleton for use with inverse kinematics solvers.
- [hou.ik.Target](Target.html)

  Represents a position or orientation target for inverse kinematics solvers.
- [hou.ik.solveFBIK()](solveFBIK.html)

  Applies a full-body inverse kinematics algorithm to a skeleton.
- [hou.ik.solvePhysFBIK()](solvePhysFBIK.html)

  Applies a full-body inverse kinematics algorithm to a skeleton, with optional control over the center of mass.
- [hou.ik.targetType](targetType.html)

  Enumeration of IK target types.

---

# hou.removeAnimationLayer()

_Kind: unknown_



[hou](index.html)

# hou.removeAnimationLayer HOM function

Removes an Animation Layer from an existing Animation Layer Mixer.

`removeAnimationLayer( layermixer, layername, mergedown=False )` → `bool`

Returns True if the animation layer was removed.

`layermixer`

A Layer CHOP from which to remove the animation layer.

`layername`

The layer name to remove.

|  |  |
| --- | --- |
| See also | - [hou.createAnimationLayers()](createAnimationLayers.html) - [hou.addAnimationLayer()](addAnimationLayer.html) - [hou.createAnimationClip()](createAnimationClip.html) |

---

# hou.segmentType

_Kind: unknown_



[hou](index.html)

# hou.segmentType module

Enumeration of values for segment types used by channel primitives.

## Values 

`hou.segmentType.Bezier`

`hou.segmentType.Constant`

`hou.segmentType.Linear`

`hou.segmentType.Cubic`

`hou.segmentType.Ease`

`hou.segmentType.EaseIn`

`hou.segmentType.EaseOut`

`hou.segmentType.Quintic`

---

# hou.slopeMode

_Kind: unknown_



[hou](index.html)

# hou.slopeMode module

Enumeration of values for default Slope Mode when inserting new keys into a channel.

## Values 

`hou.slopeMode.Manual`

`hou.slopeMode.Automatic`

---
