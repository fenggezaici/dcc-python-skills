# General

# hou.EnumValue

_Kind: unknown_



[hou](index.html)

# hou.EnumValue class

This class is the base class for an enumeration value. It cannot be
instanced and is not meant to be used directly by the user.

All the built-in HOM enumeration values are derived from this class such as
`hou.paneTabType.*`, `hou.severityType.*`, and `hou.connectivityType.*`.

## Methods 

`name() -> string`

Returns the name of the enumeration value.

Returns the name of the enumeration value.

---

# hou.InterruptableOperation

_Kind: unknown_



[hou](index.html)

# hou.InterruptableOperation class

Use this class to turn any Python code block into an interruptable operation.

Note

hou.InterruptableOperation does not work in the Python Shell.
For testing purposes, use a shelf tool instead.

## Methods 

`__init__(operation_name, long_operation_name=None, open_interrupt_dialog=False)`

Construct a new InterruptableOperation.

`operation_name`

A description of the interruptable operation that appears in the
progress bar of the interrupt dialog.

`long_operation_name`

A description of the long, or higher-level, operation. If it is not
`None`, a second progress bar appears on the interrupt dialog with the
long operation name in it.

`open_interrupt_dialog`

Determines whether the interrupt dialog should appear or not.

The constructor should only be called from within a `with` statement. For
example:

```
with hou.InterruptableOperation(
        "Performing Tasks", open_interrupt_dialog=True) as operation:
    for i in num_tasks:
        #
        # PERFORM TASK HERE.
        #

        # Update operation progress.
        percent = float(i) / float(num_tasks)
        operation.updateProgress(percent)
```

In Python 2.5, the `with` statement is not enabled by default. To enable
it, you need to add the following line at the beginning of your
script/module:

```
from __future__ import with_statement
```

You can nest multiple interruptable operations. This is ideal when you
have a long operation consisting of several smaller operations. For
example:

```
# Start the overall, long operation.
with hou.InterruptableOperation(
        "Performing", "Performing Tasks",
        open_interrupt_dialog=True) as operation:
    for i in num_tasks:
        # Update long operation progress.
        overall_percent = float(i) / float(num_tasks)
        operation.updateLongProgress(overall_percent)

        # Start the sub-operation.
        with hou.InterruptableOperation(
                "Performing Task %i" % i) as suboperation:
            for j in num_subtasks:
                # Update sub-operation progress.
                percent = float(j) / float(num_subtasks)
                suboperation.updateProgress(percent)

                #
                # PERFORM SUBTASK HERE.
                #
```

Construct a new InterruptableOperation.

`updateLongProgress(percentage=-1.0, long_op_status=None)`

Update the progress percentage and status of the long, or high-level,
operation. At the same time, check if the operation was interrupted by the
user.

`percentage`

A fractional number between 0.0 and 1.0. A value of 0.0 means that no
progress has been made while 1.0 means that the operation is complete.
A negative percentage indicates that the progress percentage is not
available.

`long_op_status`

Text describing the current status of the long operation. The status
will overwrite the text in the 2nd progress bar of the interrupt
dialog. To keep the previous text in the progress bar, set this
parameter to `None`.

Raises [hou.OperationInterrupted](OperationInterrupted.html) if the user has chosen to interrupt
the operation.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the interruptable operation object was
constructed outside of a `with` statement.

Update the progress percentage and status of the long, or high-level,
operation.

`updateProgress(percentage=-1.0)`

Update the progress percentage of the operation. At the same time, check
if the operation was interrupted by the user.

`percentage`

A fractional number between 0.0 and 1.0. A value of 0.0 means that no
progress has been made while 1.0 means that the operation is complete.
A negative percentage indicates that the progress percentage is not
available.

Raises [hou.OperationInterrupted](OperationInterrupted.html) if the user has chosen to interrupt
the operation.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the interruptable operation object was
constructed outside of a `with` statement.

Update the progress percentage of the operation.

---

# hou.RedrawBlock

_Kind: unknown_



[hou](index.html)

# hou.RedrawBlock class

Use this class to collect multiple redraws for any Python code block and only redraw once.

## Methods 

`__init__()`

Construct a new RedrawBlock.

The constructor should only be called from within a `with` statement. For
example:

```
with hou.RedrawBlock() as redrawblock:
    #
    # Perform tasks
    #
```

All tasks within the code block will have their redraw requests collected
and deferred until after the code in the block is complete.
Once the code block is complete (or an exception causes a jump out of the
block), a single redraw per window with redraw requests will be performed.
This cuts down on “redraw flickering” for a long set of commands.

Warning

Use care with Redraw Blocks. If an operation requires user interaction
it should not be within a Redraw Block, otherwise the user will not see
any prompts or the results of their actions.

Construct a new RedrawBlock.

---

# hou.UndosDisabler

_Kind: unknown_



[hou](index.html)

# hou.UndosDisabler class

Use this class to disable undos within a Python code block.

This object cannot be instantiated directly. See [hou.undos.disabler](undos.html#disabler).

This object is a context manager. You can create one using [hou.undos.disabler](undos.html#disabler).
Changes inside the `with` block will not add actions to the undo stack.

## Methods

---

# hou.UndosGroup

_Kind: unknown_



[hou](index.html)

# hou.UndosGroup class

Used to group all undos within a Python code block into a single action.

This object is a context manager. You can create one using [hou.undos.group](undos.html#group).
Changes inside the `with` block appear as a single action in the undo stack.

## Methods 

`label()`

Returns the group label.

Returns the group label.

---

# hou.allowEnvironmentToOverwriteVariable()

_Kind: unknown_



[hou](index.html)

# hou.allowEnvironmentToOverwriteVariable HOM function

Allow (or disallow) an environment variable to overwrite the value of a
global variable saved in a hip file.

`allowEnvironmentToOverwriteVariable(name, onoff)`

Note that you need to allow the variable to be overwritten from within
Houdini/hython *before* loading in the hip file.

For example, suppose you set the `JOB` environment variable to
`/home/john/dyproject` and created a hip file in
`/home/john/myproject/hip/scene.hip`. Your hip file could then reference
files using a `$JOB` prefix. If you then moved your project to
`/mnt/projects/myproject` you cannot simply change the `JOB` environment
variable because Houdini saved the old value of `$JOB` to the hip file. This
function lets you override the value of `$JOB` before you load the hip file, as
follows:

```
import os
os.environ["JOB"] = "/mnt/projects/myproject"
hou.allowEnvironmentToOverwriteVariable("JOB", True)
hou.hipFile.load(os.path.expandvars("$JOB/hip/scene.hip"))
```

---

# hou.almostEqual()

_Kind: unknown_



[hou](index.html)

# hou.almostEqual HOM function

Compares two numbers and returns True if they are almost equal in terms
of how far apart they are when represented as floating point numbers.

`almostEqual(x, y)` → bool

---

# hou.appendSessionModuleSource()

_Kind: unknown_



[hou](index.html)

# hou.appendSessionModuleSource HOM function

Appends the given source code to the hou.session module. The appended
code is made available immediately. You do not have to re-import hou.session.

`appendSessionModuleSource(source)`

This function throws a hou.OperationFailed exception if it fails to update the
hou.session module. This can happen if the appended source has syntax errors
or if it conflicts with the existing contents of the module.

|  |  |
| --- | --- |
| See also | - [hou.session](session.html) - [hou.sessionModuleSource()](sessionModuleSource.html) - [hou.setSessionModuleSource()](setSessionModuleSource.html) |

---

# hou.applicationCompilationDate()

_Kind: unknown_



[hou](index.html)

# hou.applicationCompilationDate HOM function

Returns the application’s compilation date.

`applicationCompilationDate()` → string

If this method is executed in python, then it returns the date which the
hou module was compiled on.

|  |  |
| --- | --- |
| See also | - [hou.applicationName()](applicationName.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.applicationPlatformInfo()](applicationPlatformInfo.html) - [hou.licenseCategory()](licenseCategory.html) - [hou.isApprentice()](isApprentice.html) |

---

# hou.applicationName()

_Kind: unknown_



[hou](index.html)

# hou.applicationName HOM function

Returns the application name.

`applicationName()` → string

|  |  |
| --- | --- |
| See also | - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.applicationPlatformInfo()](applicationPlatformInfo.html) - [hou.licenseCategory()](licenseCategory.html) - [hou.isApprentice()](isApprentice.html) |

---

# hou.applicationPlatformInfo()

_Kind: unknown_



[hou](index.html)

# hou.applicationPlatformInfo HOM function

Returns a string containing information about the system that compiled
this version of Houdini.

`applicationPlatformInfo()` → string

Most of the time you can use Python’s `platform` module to get information
about the current operating system, processor type, etc. However, this
function can provide information not available through the `platform` module,
such as the version of the compiler that compiled Houdini.

```
>>> hou.applicationPlatformInfo()
linux-x86_64-gcc4.4
```

|  |  |
| --- | --- |
| See also | - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.applicationName()](applicationName.html) - [hou.licenseCategory()](licenseCategory.html) - [hou.isApprentice()](isApprentice.html) |

---

# hou.applicationVersion()

_Kind: unknown_



[hou](index.html)

# hou.applicationVersion HOM function

Returns the application’s version number as a tuple of integers –
(major\_version, minor\_version, build\_version).

`applicationVersion()` → tuple of 3 ints

If this method is executed in python, then it returns the hou module’s
version number.

|  |  |
| --- | --- |
| See also | - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationName()](applicationName.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.applicationPlatformInfo()](applicationPlatformInfo.html) - [hou.licenseCategory()](licenseCategory.html) - [hou.isApprentice()](isApprentice.html) |

---

# hou.applicationVersionString()

_Kind: unknown_



[hou](index.html)

# hou.applicationVersionString HOM function

Returns the application’s version number as a string.

`applicationVersionString()` → string

The format of the string is 'major\_version.minor\_version.build\_version'.
If this method is executed in python, then it returns the hou module’s
version number.

|  |  |
| --- | --- |
| See also | - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationName()](applicationName.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationPlatformInfo()](applicationPlatformInfo.html) - [hou.licenseCategory()](licenseCategory.html) - [hou.isApprentice()](isApprentice.html) |

---

# hou.audio

_Kind: unknown_



[hou](index.html)

# hou.audio module

Functions related to playing audio using Houdini’s playbar.

## Functions 

`setAudioFileName(path)`

Set the Audio Panel to play the sound inside an audio file. Houdini plays
this sound during testing, animation or scrubbing. See also
[hou.audio.useAudioFile](audio.html#useAudioFile).

Set the Audio Panel to play the sound inside an audio file.

`setChopPath(path)`

Set the Audio Panel to play the sound inside a CHOP node. Houdini plays
this sound during testing, animation or scrubbing. See also
[hou.audio.useChops](audio.html#useChops).

path

A string containing the path to the CHOP node.

Set the Audio Panel to play the sound inside a CHOP node.

`useAudioFile()`

Set the Audio Panel to use a disk file for the audio.

Set the Audio Panel to use a disk file for the audio.

`useChops()`

Set the Audio Panel to use a CHOP node for the audio.

Set the Audio Panel to use a CHOP node for the audio.

`setMono(on)`

Set whether the audio will play in mono or stereo mode.

Set whether the audio will play in mono or stereo mode.

`setLeftVolume(value)`

Set the volume for the left audio channel.

Set the volume for the left audio channel.

`setRightVolume(value)`

Set the volume for the right channel.

Set the volume for the right channel.

`setVolumeTied(on)`

Set whether changing the volume of one channel affects the volume of the
other channel. If so, both channels will have the same volume set.

Set whether changing the volume of one channel affects the volume of the
other channel.

`setMeter(on)`

Ses whether the meter will show the volume levels during the audio
playback.

Ses whether the meter will show the volume levels during the audio
playback.

`setAudioOffset(offset)`

Set the time offset of the sound to sync the audio. This offset,
specified in seconds, will coincide with the audio frame. See also
[hou.audio.setAudioFrame](audio.html#setAudioFrame).

Set the time offset of the sound to sync the audio.

`setAudioFrame(frame)`

Set the frame to sync the audio. The audio offset (in seconds) will
coincide with this frame. See also [hou.audio.setAudioOffset](audio.html#setAudioOffset).

Set the frame to sync the audio.

`useTestMode()`

Put the Audio Panel into a mode that tests the audio playback.

When the Audio Panel is in the test mode, it will play the entire audio
soundtrack. The test can be stopped and resumed with stop() and play()
functions.

The sound will not play when scrubbing the thumb in the playbar or when
playing the animation in the playbar. The audio must be in either scrub or
realtime mode for playing the sound during animation or scrubbing.

Put the Audio Panel into a mode that tests the audio playback.

`useTimeLineMode()`

Put the Audio Panel into a scrub mode.

When the Audio Panel is in the scrub (a.k.a. timeline) mode, Houdini will
play the audio during the animation or when scrubbing the thumb in the
playbar.

Put the Audio Panel into a scrub mode.

`useTimeSliceMode()`

Put the Audio Panel into realtime (a.k.a. timeslice) mode.

Put the Audio Panel into realtime (a.k.a.

`turnOffAudio()`

Turn off the audio playback.

Turn off the audio playback.

`play()`

When the Audio Panel is in the test mode, start playing the Audio Panel’s
specified audio file or CHOP. See also [hou.audio.setAudioFileName](audio.html#setAudioFileName)
and [hou.audio.setChopPath](audio.html#setChopPath).

When the Audio Panel is in the test mode, start playing the Audio Panel’s
specified audio file or CHOP.

`stop()`

When the Audio Panel is in the test mode, stop the test playback if any
audio is currently playing.

When the Audio Panel is in the test mode, stop the test playback if any
audio is currently playing.

`reverse()`

When the Audio Panel is in the test mode, start playing the sound in
reverse.

When the Audio Panel is in the test mode, start playing the sound in
reverse.

`setLooping(on)`

When the Audio Panel is in the test mode, set whether the test should start
playing from the beginning once the end is reached. See also
[hou.audio.setRewind](audio.html#setRewind).

When the Audio Panel is in the test mode, set whether the test should start
playing from the beginning once the end is reached.

`setRewind(on)`

When the Audio Panel is in the test mode, set whether the sound should
rewind to the beginning when the test is stopped. If not, on subsequent
start, the sound will resume from the point at which it was previously
stopped. See also [hou.audio.setLooping](audio.html#setLooping).

When the Audio Panel is in the test mode, set whether the sound should
rewind to the beginning when the test is stopped.

`setScrubRate(value)`

When the sustain period is non-zero, the small chunk of the sound will be
repeated with this frequency when the scrubbing comes to a standstill at a
single frame. See also [hou.audio.useTimeSliceMode](audio.html#useTimeSliceMode).

When the sustain period is non-zero, the small chunk of the sound will be
repeated with this frequency when the scrubbing comes to a standstill at a
single frame.

`setScrubRepeat(on)`

Set whether the sound chunk is repeated during scrubbing. See also
[hou.audio.useTimeSliceMode](audio.html#useTimeSliceMode).

Set whether the sound chunk is repeated during scrubbing.

`setScrubSustain(value)`

Set the length of time the that the sound chunk is repeatedly played when
scrubbing comes to a standstill on a particular single frame. In practice,
when the value is zero, no sound will be played when scrubbing keeps
hovering over one frame. But, when the value is non-zero, a small sound
chunk will keep playing repeatedly with a specified frequency. See also
[hou.audio.useTimeSliceMode](audio.html#useTimeSliceMode).

Set the length of time the that the sound chunk is repeatedly played when
scrubbing comes to a standstill on a particular single frame.

---

# hou.chopExportConflictResolutionPattern()

_Kind: unknown_



[hou](index.html)

# hou.chopExportConflictResolutionPattern HOM function

Returns a CHOP node path pattern to take precedence when exporting to
the same channel.

`chopExportConflictResolutionPattern()` → `str`

Returns a pattern for matching CHOP node paths that should take
precedence when there are other CHOPs that override the same channels
thus leading to conflicts.

---

# hou.clone.Connection class

_Kind: unknown_



Represents a connection to a clone process.

These objects represent an active or potential connection to a Houdini clone process, either on the local machine or a remote machine. A connection can be connected and disconnected repeatedly, but the object continues to be valid. As with [hou.Node](../Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") objects, objects of thie type are references to the underlying connection object owned by the Houdini cloning framework. This means that all instances of this class that refer to the same underlying clone connection will affect each other. The underlying object can even be deleted in which case almost all methods on this object will raise exceptions (though the [hou.clone.Connection.isValid](Connection.html#isValid) method can be used to test if the underlying object still exists without raising an exception).

Clone connections are identified by a unique session id string which behaves much like a Houdini node name. At any given time, the session id for each clone connection is unique. But session ids can be reused if a connection is deleted and a new one created. Clones connections are saved to the hip file, and are automatically disconnected when Huodini is shut down or a new hip file is opened. When opening a hip file, the loaded connection objects are always left in a disconnected state, and must be explicitly connected to start the clones processes.

New connections can only be created by calling [hou.clone.createClone()](createClone.html "Creates a new  object.") or [hou.clone.Connection.duplicate](Connection.html#duplicate). Existing connection can be accessed using [hou.clone.clone()](clone.html "Return a specific  object.") or [hou.clone.clones()](clones.html "Return a tuple of all  objects.").

## Methods 

`isValid()` → `bool`

Return `True` if the connection associated with this object is still valid. Valid simply means that the underlying connection has not been deleted. This method and [hou.clone.Connection.sessionId](Connection.html#sessionId) are the only methods that will not raise an exception when run after the underlying connection has been deleted.

Return True if the connection associated with this object is still valid.

`sessionId()` → `str`

Return the unique string that can be used to identify this connection object, or fetch it from the cloning framework using the [hou.clone.clone()](clone.html "Return a specific  object.") method. This value is set when constructing the connection and cannot be changed. This value has limitations like those for node names.

Return the unique string that can be used to identify this connection object, or fetch it from the cloning framework using the hou.clone.clone() method.

`name()` → `str`

Return the user-facing name for this clone.

Return the user-facing name for this clone.

`setName(name)`

Checng the user-facing name for this clone. This is the name shown in the Clone control pane, and does not have any restrictions on its value (spaces and punctuation are allowed).

Checng the user-facing name for this clone.

`lopNode()` → [hou.LopNode](../LopNode.html "Represents a lighting node.")

Return the LOP node that defines the stage which will be rendered by this clone.

Return the LOP node that defines the stage which will be rendered by this clone.

`setLopNode(lop)`

Set the LOP node that defines the stage which will be rendered by this clone. This value must be set for the clone to generate an image.

Set the LOP node that defines the stage which will be rendered by this clone.

`cameraPath()` → `str`

Return the USD primitive path of the camera prim that defines the view that will be rendered by this clone.

Return the USD primitive path of the camera prim that defines the view that will be rendered by this clone.

`setCameraPath(camerapath)`

Set the USD primitive path of the camera prim that defines the view that will be rendered by this clone. This path should point to a USD Camera primitive on the stage defined by the [hou.clone.Connection.lopNode](Connection.html#lopNode). This value must be set for the clone to generate an image.

Set the USD primitive path of the camera prim that defines the view that will be rendered by this clone.

`renderer()` → `str`

Return the name of the Render Delegate this clone will use.

Return the name of the Render Delegate this clone will use.

`setRenderer(renderer)`

Set the name of the Render Delegate this clone will use. This can be the internal name or label of any render delegate installed on the computer running this clone.

Set the name of the Render Delegate this clone will use.

`renderSettings()` → `str`

Return the USD primitive path of the render settings prim that controls therendering configurations for this clone.

Return the USD primitive path of the render settings prim that controls therendering configurations for this clone.

`setRenderSettings(rendersettings)`

Return the USD primitive path of the render settings prim that controls therendering configurations for this clone. This path should point to a USD Render Settings primitive on the stage defined by the [hou.clone.Connection.lopNode](Connection.html#lopNode).

Return the USD primitive path of the render settings prim that controls therendering configurations for this clone.

`availableAovs()` → `tuple` of `str`

Return the names of all AOVs generated by the clone render. This will return an empty tuple if the clone has not yet returned an image.

Return the names of all AOVs generated by the clone render.

`displayAov()` → `str`

Return the name of the AOV this clone should return to the host. This string may contain wildcards in which case multiple matching AOVs may be returned.

Return the name of the AOV this clone should return to the host.

`setDisplayAov(aov)`

Set the name of the AOV this clone should return to the host. A string matching pattern can be specified to return multiple AOVs. Passing an empty string or `None` for the `aov` parameter instructs the clone to return all AOVs.

Set the name of the AOV this clone should return to the host.

`resolutionScale()` → `float`

Return the override resolution scale factor. This scaling is applied to the resolution set on the render settings for this clone. A value of `0` indicates that the render settings resolution will be used. A non-zero resolution scale value takes precedence over an override resolution explicitly set using `setResolution`.

Return the override resolution scale factor.

`setResolutionScale(resolution_scale)`

Set the resolution scale for the image generated by this clone. This scale value is always applied to the resolution set on the render settings primitive. The value can be less than one to render a lower resolution image, or greater than one to render a higher resolution image. A value of `0` disables the resolution scaling.

Set the resolution scale for the image generated by this clone.

`resolution()` → (`int`, `int`)

Return the override resolution set for the clone’s returned image. If no override resolution has been set, this method returns `(0, 0)`. In this case, the clone will generate an image with a resolution determined by the render settings primitive. A non-zero resolution scale value takes precedence over an override resolution explicitly set using `setResolution`, but the resolution scale setting does not affect the value returned by this method.

Return the override resolution set for the clone’s returned image.

`setResolution(width, height)`

Set the resolution of the image generated by this clone. Specifying a `width` and `height` of `0` instructs the clone to generate an image with a resolution determined by the render settings primitive. A non-zero resolution scale value set with `setResolutionScale` takes precedence over an override resolution explicitly set using this method.

Set the resolution of the image generated by this clone.

`frameExpression()` → `str`

Return a string specifying the expression that is run to generate the frame to which this clone should be set when cooking. If the returned string is empty, the frame number used by the clone will match the host’s current frame number.

Return a string specifying the expression that is run to generate the frame to which this clone should be set when cooking.

`setFrameExpression(expression)`

Set the expression that is run to generate the frame to which this clone should be set when cooking. The `expression` must always be a string, but can be any hscript expression that returns a number. For example, `$F + 10` instructs the clone to cook ten frames ahead of the host’s current frame. The expression is run in the host process, and the resulting value is sent to the clone.

Set the expression that is run to generate the frame to which this clone should be set when cooking.

`contextOptionExpression(opt)` → `str`

Return a string specifying the expression that is run to generate the value for the context option `opt` that this clone will use when cooking. If the returned string is empty, the context option value used by the clone will match the host’s value for this option.

Return a string specifying the expression that is run to generate the value for the context option opt that this clone will use when cooking.

`setContextOptionExpression(opt, expression)`

Set the expression that is run to generate the the value for the context option `opt` that this clone use when cooking. The `expression` must always be a string, but can be any hscript expression that returns a number or string. For example, `$SHOT + 1` instructs the clone to cook with a value for `SHOT` that is one more than the host’s value for this option. The expression is run in the host process, and the resulting value is sent to the clone.

Set the expression that is run to generate the the value for the context option opt that this clone use when cooking.

`contextOptionsWithExpressions()` → `str`

Return a tuple of context option names that have expressions set for this clone, and thus where the clone’s value for these context options may differ from the host process.

Return a tuple of context option names that have expressions set for this clone, and thus where the clone’s value for these context options may differ from the host process.

`setProcessUpdates(process_updates)`

Configure the clone process to ignore updates from the host process, and continue rendering whatever stage is currently being rendered.

Configure the clone process to ignore updates from the host process, and continue rendering whatever stage is currently being rendered.

`processUpdates()` → `bool`

Return a boolean value indicating whether the clone will restart its render in response to updates from the host.

Return a boolean value indicating whether the clone will restart its render in response to updates from the host.

`setLauncherConfig(config)`

Store the dictionary of launcher configuration options that should be used when launching this clone process. The contents and interpretation of this dictionary is under the discretion of the launcher plugin. It is stored with the clone connection object for convenience since launching a clone process is generally a pre-requisite to connecting to the clone.

Store the dictionary of launcher configuration options that should be used when launching this clone process.

`launcherConfig()` → `dict`

Return a dictionary of configuration options that control the launcher plugin when starting up this clone process.

Return a dictionary of configuration options that control the launcher plugin when starting up this clone process.

`connect(host, port)` → `bool`

Connect this host to a running clone process on the specified `host` machine accessible through the provided TCP/IP `port` number. The connection attempt lasts for one second. If the connection is made, this method returns `True`. Returns `False` if the connection cannot be made for any reason. The `host` and `port` values are generally provided by the launcher plugin, which starts the clone process and reads the output from the process to determine the port number (which is output by the [hou.clone.runAsClone()](runAsClone.html "Causes the current process to operate as a clone process.") method.

Connect this host to a running clone process on the specified host machine accessible through the provided TCP/IP port number.

`isConnected()` → `bool`

Return true if this clone connection object represents an active connection to a clone process.

Return true if this clone connection object represents an active connection to a clone process.

`host()` → `str`

Return the name of the host machine on which the connected clone process is running. Returns an empty string if there is no connected clone process.

Return the name of the host machine on which the connected clone process is running.

`port()` → `int`

Return the port number used to connect to this object’s clone process. Returns `0` if there is no connected clone process.

Return the port number used to connect to this object’s clone process.

`setWaitingToConnect(waiting_to_connect)`

Sets a flag on this connection indicating that it is waiting to connect to a clone process. This flag is only used as a visual hint and does not affect the operation of the clone framework. This flag can be set whether the clone is connected or disconnected. Only launcher plugins should set this flag, and only while waiting for a clone process to initialize or for a connection to be made to the clone process. Calling `disconnect` will also set this flag to `False`.

Sets a flag on this connection indicating that it is waiting to connect to a clone process.

`isWaitingToConnect()` → `bool`

Return true if `setWaitingToConnect(True)` has been called on this connection.

Return true if setWaitingToConnect(True) has been called on this connection.

`disconnect()`

Disconnects from a connected clone process. Does nothing if the clone is not currently connected.

Disconnects from a connected clone process.

`imagePath()` → `str`

Returns a string that can be used to access the image most recently returned by this clone. This string generally does not change when new images are sent from the clone, but this is not guaranteed. The format of this string will be of the form `membuf:XXXXX`. This unusual “path” value indicates that the image is not written to disk, but instead exists only as a block of memory. But Houdini nodes and HOM methods which can load images from disk will also be able to load the rendered image using this `membuf` path.

Returns a string that can be used to access the image most recently returned by this clone.

`imageSize()` → `tuple` of `int`

Returns a `tuple` of two integers that are the width and height of the image most recently returned by this clone. Note that the image size may change any time a new image is sent to the host if the resolution parameters or render settings primitive has changed. Becuase this is the true size of the most recently sent image, this value may differ from the resolution requested from this clone through the `setResolution` method.

Returns a tuple of two integers that are the width and height of the image most recently returned by this clone.

`imageVersion()` → `int`

A number that is increased every time a new image is sent to the host by this clone. This number can be used to detect when the image needs to be reloaded, redrawn, or otherwise re-processed to account for the updated image.

A number that is increased every time a new image is sent to the host by this clone.

`percentComplete()` → `float`

Indicates the progress of the render as reported through the render statistics.

Indicates the progress of the render as reported through the render statistics.

`renderGalleryDataSource()` → [hou.AssetGalleryDataSource](../AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.")

If this clone is currently connected and rendering, the resulting images are placed into the snapshot gallery for the target LOP Network. This method returns a [hou.AssetGalleryDataSource](../AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.") that provides access to the snapshot gallery database in which the image metadata is stored. If this clone is not connected or has not generated any image data yet, this method returns `None`.

If this clone is currently connected and rendering, the resulting images are placed into the snapshot gallery for the target LOP Network.

`renderGalleryItemId()` → `str`

If this clone is currently connected and rendering, the resulting images are placed into the snapshot gallery for the target LOP Network. This method returns the unique identifier of this image’s entry in the snapshot gallery database. This identifier can be passed to the [hou.AssetGalleryDataSource](../AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.") object returned by the `renderGalleryDataSource` method to look up additional information about the image. If this clone is not connected or has not generated any image data yet, this method returns an empty string.

If this clone is currently connected and rendering, the resulting images are placed into the snapshot gallery for the target LOP Network.

`createSnapshot()` → `str`

If this clone is currently connected and rendering, this method creates a snapshot in the LOP Network’s snapshot gallery database, along with the current state of the LOP Network’s nodes, just as when hitting the snapshot button to save the current viewport contents. The snapshot will contain all AOVs currently being sent from the clone process. Returns the snapshot gallery item identifier of the newly created snapshot. Returns an empty string if no snapshot could be created, or the clone is not connected or doesn’t have image data avilable.

If this clone is currently connected and rendering, this method creates a snapshot in the LOP Network’s snapshot gallery database, along with the current state of the LOP Network’s nodes, just as when hitting the snapshot button to save the current viewport contents.

`duplicate()` → [hou.clone.Connection](Connection.html "Represents a connection to a clone process.")

Makes a copy of this clone object. All the settings and configuration information is duplicated. The new clone does not launch or connect to a new clone process even if this clone connection is currently active. This must be done explicitly, after creating the duplicate.

Makes a copy of this clone object.

---

# hou.clone.addConnectionChangeCallback HOM function

_Kind: unknown_



Registers a callback method to be run any time a [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") is modified.

`addConnectionChangeCallback(callback)`

This method allows code to monitor clone connections for creation, removal, and changes of configuration or state. To monitor changes to incoming rendered images, the [hou.clone.addImageChangeCallback()](addImageChangeCallback.html "Registers a callback method to be run any time a  receives a new image.") method must be used.

`callback`

The function that is invoked when a connection object changes. This method should accept a single `cloneid` parameter, which is the unique identifier of the clone object that has changed. Because this callback can indicate the destruction of a clone object, be aware that calling [hou.clone.clone()](clone.html "Return a specific  object.") with this `cloneid` value may return `None`.

---

# hou.clone.addImageChangeCallback HOM function

_Kind: unknown_



Registers a callback method to be run any time a [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") receives a new image.

`addImageChangeCallback(callback)`

This method allows code to monitor clone connections for changes to the any clone’s rendered image. To monitor changes to the connection state, use [hou.clone.addConnectionChangeCallback()](addConnectionChangeCallback.html "Registers a callback method to be run any time a  is modified.").

`callback`

The function that is invoked when a clone’s rendered image is updated. This method should accept a single `cloneid` parameter, which is the unique identifier of the clone object whose image has changed.

---

# hou.clone.clone HOM function

_Kind: unknown_



Return a specific [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") object.

`clone(cloneid)`

Every [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") object has a unique identifier associated with it (see [hou.clone.Connection.sessionId](Connection.html#sessionId)). This method returns the connection object that corresponds to the provided unique identifier.

`cloneid`

The unique identifier of the clone object that should be returned. If the provided identifier does not correspond to an existing [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") object, this method returns `None`.

---

# hou.clone.clones HOM function

_Kind: unknown_



Return a tuple of all [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") objects.

`clones()`

Use this method to get access to all [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") objects that currently exist. To more efficiently look up a specific connection object, use [hou.clone.clone()](clone.html "Return a specific  object.") instead.

---

# hou.clone.connectionChangeCallbacks HOM function

_Kind: unknown_



Return a tuple of all registered connection change callbacks.

`connectionChangeCallbacks()`

Provides access to every callback method registered with the [hou.clone.addConnectionChangeCallback()](addConnectionChangeCallback.html "Registers a callback method to be run any time a  is modified.") method.

---

# hou.clone.createClone HOM function

_Kind: unknown_



Creates a new [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") object.

`createClone(cloneid=None)`

Creates and returns a new default [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") object with the provided unique identifier. Note that this does not start a new clone process or establish a connection. It simply creates the connection object so that it can be configured and connected later. The [hou.clone.Connection.duplicate](Connection.html#duplicate) method can also be used to create a new connection object.

`cloneid`

The unique identifier for the new clone connection. If this value is `None` or an empty string, a unique identifier is created automatically. If a clone with the provided identifier already exists, the provided identifier increments a numeric suffix until the identifier does not match any existing connectino object.

---

# hou.clone.deleteClone HOM function

_Kind: unknown_



Deletes a [hou.clone.Connection](Connection.html "Represents a connection to a clone process.").

`deleteClone(cloneid)`

Disconnects and deletes an existing [hou.clone.Connection](Connection.html "Represents a connection to a clone process.") object. This is different from simply disconnecting a clone using [hou.clone.Connection.disconnect](Connection.html#disconnect), after which the connection object still exists and can be reconnected. After calling this method, the provided clone identifier ceases to be valid,

`cloneid`

The unique identifier of the clone conenction object to delete. If the provided clone identifier doesn’t correspond to an existing clone, this method does nothing.

---

# hou.clone.deleteDisconnectedClones HOM function

_Kind: unknown_



Deletes all disconnected [hou.clone.Connection](Connection.html "Represents a connection to a clone process.").

`deleteDisconnectedClones()`

This method is a shortcut for calling [hou.clone.clones()](clones.html "Return a tuple of all  objects."), checking the connection status of each clone, and calling [/hom/hou/clone/hou.clone.deleteClone.html](hou.clone.deleteClone.html) for every clone that is not currently connected.

---

# hou.clone.imageChangeCallbacks HOM function

_Kind: unknown_



Return a tuple of all registered image change callbacks.

`imageChangeCallbacks()`

Provides access to every callback method registered with the [hou.clone.addImageChangeCallback()](addImageChangeCallback.html "Registers a callback method to be run any time a  receives a new image.") method.

---

# hou.clone.isRunningAsClone HOM function

_Kind: unknown_



Return whether the current process is operating as a clone process.

`isRunningAsClone()`

Returns `True` if [hou.clone.runAsClone()](runAsClone.html "Causes the current process to operate as a clone process.") has been called in this process, and the clone has not yet been shut down.

---

# hou.clone.removeAllConnectionChangeCallbacks HOM function

_Kind: unknown_



Deregister all connection change callback methods.

`removeAllConnectionChangeCallbacks()`

This method is a shortcut for calling [hou.clone.connectionChangeCallbacks()](connectionChangeCallbacks.html "Return a tuple of all registered connection change callbacks.") and calling [hou.clone.removeConnectionChangeCallback()](removeConnectionChangeCallback.html "Deregisters a specific connection change callback method.") for each returned callback method.

---

# hou.clone.removeAllImageChangeCallbacks HOM function

_Kind: unknown_



Deregister all image change callback methods.

`removeAllImageChangeCallbacks()`

This method is a shortcut for calling [hou.clone.imageChangeCallbacks()](imageChangeCallbacks.html "Return a tuple of all registered image change callbacks.") and calling [hou.clone.removeImageChangeCallback()](removeImageChangeCallback.html "Deregisters a specific image change callback method.") for each returned callback method.

---

# hou.clone.removeConnectionChangeCallback HOM function

_Kind: unknown_



Deregisters a specific connection change callback method.

`removeConnectionChangeCallback(callback)`

Removes the provided callback from the list of methods that are run when a clone connection’s state changes. This is the opposite of the [hou.clone.addConnectionChangeCallback()](addConnectionChangeCallback.html "Registers a callback method to be run any time a  is modified.") method.

`callback`

The callback method that should be deregistered. If this callback is not curently registered, this method raises a [hou.OperationFailed](../OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception.

---

# hou.clone.removeImageChangeCallback HOM function

_Kind: unknown_



Deregisters a specific image change callback method.

`removeImageChangeCallback(callback)`

Removes the provided callback from the list of methods that are run when a clone connection’s rendered image changes. This is the opposite of the [hou.clone.addImageChangeCallback()](addImageChangeCallback.html "Registers a callback method to be run any time a  receives a new image.") method.

`callback`

The callback method that should be deregistered. If this callback is not curently registered, this method raises a [hou.OperationFailed](../OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception.

---

# hou.clone.runAsClone HOM function

_Kind: unknown_



Causes the current process to operate as a clone process.

`runAsClone(start_port=0, end_port=-1, debug=False, block=False, print_port=False, connection_timeout_seconds=-1)`

This method opens a network port to receive connections from a host process. Once connected, the host process sends its hip file contents and any changes made in the host process. This process maintains its network state to match the host process, and sends back rendered images to the host.

Both graphical and non-graphical Houdini processes can act as clones. Using a graphical Houdini process as a clone may be useful for debugging, but generally clone processes will be non-graphical (`hbatch` or `hython`). Note that the synchronization if one way, from host to clones. Changes made in the clone process are not sent to the host process, and may cause issues with the synchronization of future changes from the host.

Generally (except for debugging) it is easiest to run a clone process in a blocking mode where user input and interaction with the clone process is not permitted until the host process disconnects. This is controlled with the `block` parameter.

`start_port`

The lowest TCP/IP port number that can be opened for the host to establish a connection. The default value of `0` indicates that any available port can be used. In some renderfarm setups, only certain ports will allow a connection to be made from the host to the clone process. These restrictions will depend on the configuration of the firewall between the host and clone machines.

`end_port`

Highest TCP/IP port number that can be opened to receive the host connection. The default value of `-1` allows any port number higher than the `start_port`.

`debug`

Sets the clone process' networking debug mode. Setting this to `True` will cause additional logging of networking events.

`block`

Controls whether user interation with this process should be blocked. This block lasts as long as a host process is connected to this clone (or the connection timeout expires without any host connection being established).

`print_port`

Set this to `True` to have this process output its port number to the standard output stream. The output will be of the form `HOUDINI_CLONE_PORT=12345`. The printing of this port is often necessary for the host process (which often launches the clone process) to know what port number it can use to connect to the clone process. The only other way to know the clone’s port number is by setting the `start_port` and `end_port` parameters to the same fixed value.

`connection_timeout_seconds`

Indicates how long this method should wait for a host connection to be established before giving up and closing the connection port. This setting can help prevent zombie processes on a render farm, but be sure to allocate enough time for the host process to establish communication with the clone.

---

# hou.exit()

_Kind: unknown_



[hou](index.html)

# hou.exit HOM function

Exits Houdini, returning the exit code to the operating system. If
suppress\_save\_prompt is false, this function asks the user if he/she
wants to save. If the user presses “Cancel”, the exit will be canceled
and the next statement will execute.

`exit(exit_code=0, suppress_save_prompt=False)`

The exit confirmation prompt only appears if the session has unsaved
changes. This function will not return until after the user has made a
choice from the prompt. If this function is called from outside Houdini
(e.g. MPlay or a non-graphical Python shell), the dialog is not
displayed and suppress\_save\_prompt==True is implied.

Note that if the user chose to exit, this function will raise a Python
SystemExit exception to ensure the executing Python script terminates.
This approach ensures that the next Python statement will not be
executed, since Houdini may add events to its event queue that carry out
the actual shutdown, or hou.exit() may be called from a different thread
than the one executing the shutdown.

Note that if you call sys.exit() from within the interactive Houdini
Python shell, it will call hou.exit() with suppress\_save\_prompt=True.
The Houdini Python shell does this by intercepting the SystemExit
exception raised by sys.exit() and calling hou.exit(). Since both
sys.exit() and hou.exit() both raise SystemExit exceptions, the shell
calls hou.\_isExiting() to differentiate between the two.

Avoid calling sys.exit() from any place other than the interactive
Houdini Python shell, such as non-graphical Python shells, and instead
call hou.exit(). Using hou.exit() ensures that Houdini shuts down
cleanly.

---

# hou.fs package

_Kind: unknown_



Module containing file system utilities, modeled off Python’s [`pathlib`](https://docs.python.org/3/library/pathlib.html) .

Unlike Python’s standard file system utilities, this library works with any custom file system handlers registered with Houdini (i.e. paths with custom `handler://` prefixes).

## API 

- [hou.fs.FileReader](FileReader.html)

  Convenience class for reading plain text or binary files.
- [hou.fs.FileWriter](FileWriter.html)

  Convenience class for reading plain text or binary files.
- [hou.fs.Path](Path.html)

  Represents a path in a filesystem.

---

# hou.hdkAPIVersion()

_Kind: unknown_



[hou](index.html)

# hou.hdkAPIVersion HOM function

Returns the HDK API version number.

`hdkAPIVersion()` → `int`

Returns the HDK API version number.

This monotonically increasing value is updated to the last Houdini version with
known ABI incompatibilities.
Typically, this will be set on every major release and only occasionally on
releases within a X.Y version.
If this version number has changed, plugins should be recompiled.

|  |  |
| --- | --- |
| See also | - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationName()](applicationName.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.applicationPlatformInfo()](applicationPlatformInfo.html) - [hou.thirdPartyLibraryVersions()](thirdPartyLibraryVersions.html) |

---

# hou.hipFile

_Kind: unknown_



[hou](index.html)

# hou.hipFile module

Functions for working with the current scene (`.hip`) file.

Note

Houdini inherits the “current directory” (sometimes called the “current working directory”) from the environment where you run it. Some functions return or accept paths relative to the current directory. You can check Houdini’s current directory by calling `os.getcwd()`, and change it by calling `os.chdir`.

## Functions 

`basename()` → `str`

Return the filename portion of the current scene’s path (including the `.hip` extension).

Return the filename portion of the current scene’s path (including the .hip extension).

`name()` → `str`

Return the **path** of the current hip file relative to the current directory. Remember that **a file may not exist at this path** if the current scene hasn’t been saved yet.

This function returns a *relative path* from the current directory. For example, if the current directory is `/home/alyah/` and the current scene file is `/home/alyah/Houdini/Projects/city.hip`, this would return `Houdini/Projects/city.hip`. If the current scene file, this is the same as calling `hou.hipFile.basename()`.

If you want an absolute path to the current scene file, use `Hom:hou.hipFile#path` instead.

Return the path of the current hip file relative to the current directory.

`path()` → `str`

Return the absolute file path of the current scene file. Remember that **a file may not exist at this path** if the current scene hasn’t been saved yet.

Return the absolute file path of the current scene file.

`hasUnsavedChanges()` → `bool`

Returns whether the current Houdini session has been modified since it was last saved. (This is sometimes referred to as the current file being “dirty”.)

This function only works in a graphical session. In a non-graphical session (`hython`) it will always return True.

Returns whether the current Houdini session has been modified since it was last saved.

`isNewFile()` → `bool`

Returns whether the current Houdini file is a new file or is a previously loaded file.

This function only works accurately in a graphical session. In a non-graphical session (`hython`) it will always return True if the filename matches the default filename.

Returns whether the current Houdini file is a new file or is a previously loaded file.

`load(file_name, suppress_save_prompt=False, ignore_load_warnings=False)`

Loads a new scene (`.hip`) file.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if Houdini cannot read the file.

Raises [hou.LoadWarning](LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.") if loading the new file triggers warnings (such as missing assets). You can prevent these exceptions by passing `ignore_load_warnings=True`.

`file_name`

The path to the scene file to load.

`suppress_save_prompt`

Normally, in a graphical session, this function acts the same as if the user had chosen **File ▸ Open**, and prompts to save the current file if it has unsaved changes. You can force Houdini to load the new file without prompting by passing `suppress_save_prompt=True`.

In a non-graphical session (`hython`), the function always acts like `suppress_save_prompt` is on.

`ignore_load_warnings`

Prevents Houdini from raising [hou.LoadWarning](LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.") exceptions if loading the new file triggers warnings (such as missing assets).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is cooking a node, shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is saving the scene file. If this method is called when loading a hip file (from 456.py), the operation will succeed, but after merging the hip file the 456.py script will not be run again.

Loads a new scene (.hip) file.

`save(file_name=None, save_to_recent_files=True)`

Saves the current scene to a `.hip` file.

`file_name`

If this is a string, saves the current scene to a file at this path, like **File ▸ Save As**. The path can be absolute or relative to the current directory.

If this is `None`, saves the scene to its current path ([hou.hipFile.path](hipFile.html#path)), like **File ▸ Save**.

If intermediate directories in the path do not exist, *Houdini will create them*.

`save_to_recent_files`

In a graphical session, whether to add this file to the list of recent files in the **File ▸ Open Recent Files** menu. The default is True.

In a non-graphical session (`hython`), the function always acts like `save_to_recent_files` is off.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if Houdini can’t create intermediate directories or write to the specified file (for example, because of filesystem permissions).

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is already loading or saving the scene file (see [hou.hipFile.isLoadingHipFile](hipFile.html#isLoadingHipFile)).

Saves the current scene to a .hip file.

`setName(file_name)`

Sets the in-memory path of the current scene file. This is the path Houdini will save to if the user chooses **File ▸ Save** or you call [hou.hipFile.save](hipFile.html#save) without a file path.

`file_name`

The path to use. This can be an absolute path or relative to the current directory.

This function does not save the scene, it only changes the path Houdini thinks the scene should be saved at. To actually save the scene to a new path, use [hou.hipFile.save](hipFile.html#save).

Sets the in-memory path of the current scene file.

`saveAndIncrementFileName()`

Saves the scene to its current path (same as **File ▸ Save**), but increments a number at the end of the filename.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if Houdini can’t create intermediate directories or write to the specified file (for example, because of filesystem permissions).

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is already loading or saving the scene file (see [hou.hipFile.isLoadingHipFile](hipFile.html#isLoadingHipFile)).

Saves the scene to its current path (same as File ▸ Save), but increments a number at the end of the filename.

`saveAndBackup()` → `str`

Saves the current scene but first creates a backup of the previous saved state to a backup file in `$HOUDINI_BACKUP_DIR` with `_bak` and an increasing number added before the `.hip` extension. If `$HOUDINI_BACKUP_DIR` is not set, then this method creates the backup file in a `backup` directory in the same directory as the scene file.

Returns the absolute path of the backup file.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if Houdini can’t create intermediate directories or write to the specified file (for example, because of filesystem permissions).

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is already loading or saving the scene file (see [hou.hipFile.isLoadingHipFile](hipFile.html#isLoadingHipFile)).

Saves the current scene but first creates a backup of the previous saved state to a backup file in $HOUDINI\_BACKUP\_DIR with \_bak and an increasing number added before the .hip extension.

`saveAsBackup()` → `str`

Saves the current scene to a new file in `$HOUDINI_BACKUP_DIR` with `_bak` and an increasing number added before the `.hip` extension. If `$HOUDINI_BACKUP_DIR` is not set, this saves the file to a `backup` directory in the same directory as the scene file.

Returns the absolute path of the backup file.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if Houdini can’t create intermediate directories or write to the specified file (for example, because of filesystem permissions).

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is already loading or saving the scene file (see [hou.hipFile.isLoadingHipFile](hipFile.html#isLoadingHipFile)).

Saves the current scene to a new file in $HOUDINI\_BACKUP\_DIR with \_bak and an increasing number added before the .hip extension.

`clear(suppress_save_prompt=False)`

Clears the contents of the current scene file, starting a new unsaved file.

`suppress_save_prompt`

Normally, in a graphical session, this function acts the same as if the user had chosen **File ▸ New**, and prompts to save the current file if it has unsaved changes. You can force Houdini to clear without prompting by passing `suppress_save_prompt=True`.

In a non-graphical session (`hython`), the function always acts like `suppress_save_prompt` is on.

Clears the contents of the current scene file, starting a new unsaved file.

`merge(file_name, node_pattern="*", overwrite_on_conflict=False, ignore_load_warnings=False)`

Imports the contents of the file at path `file_name` into the current scene. (This does not save the current scene file.)

Raises [hou.LoadWarning](LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.") if loading the new file triggers warnings (such as missing assets). You can prevent these exceptions by passing `ignore_load_warnings=True`.

`node_pattern`

Only merge in nodes matching this pattern.

`overwrite_on_conflict`

What to do if merged-in nodes have the same path/name as existing nodes. If this is `True`, merged in nodes replace existing nodes. If this is `False` (the default), merged in nodes are renamed if the conflict with existing nodes.

See [hou.hipFile.collisionNodesIfMerged](hipFile/collisionNodesIfMerged.html) to check for conflicts *before* merging.

`ignore_load_warnings`

Prevents Houdini from raising [hou.LoadWarning](LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.") exceptions if loading the new file triggers warnings (such as missing assets).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file to merge doesn’t exist or Houdini cannot read the file.

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is cooking a node, shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is saving the scene file. If this method is called when loading a hip file (from 456.py), the operation will succeed, but after merging the hip file the 456.py script will not be run again.

Imports the contents of the file at path file\_name into the current scene.

`collisionNodesIfMerged(file_name, node_pattern="*")` → tuple of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Returns a sequence of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") objects representing the nodes that *would have conflicts* if you tried to merge the given file with [hou.hipFile.merge](hipFile/merge.html).

`node_pattern`

Only check nodes matching this pattern.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file to merge doesn’t exist or Houdini cannot read the file.

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is already loading or saving the scene file (see [hou.hipFile.isLoadingHipFile](hipFile.html#isLoadingHipFile)).

Returns a sequence of hou.OpNode objects representing the nodes that would have conflicts if you tried to merge the given file with hou.hipFile.merge.

`isLoadingHipFile()` → `bool`

Returns `True` if Houdini is currently loading a scene file.

Returns True if Houdini is currently loading a scene file.

`isShuttingDown()` → `bool`

Returns `True` if Houdini is currently exiting.

Returns True if Houdini is currently exiting.

`groupColorTable()` → `dict` of `str` to [hou.Color](Color.html "Represents a color value.")

Returns a dictionary of color overrides for the viewport group list.
The viewport group list automatically assigns colors to groups based on a
hash of the group name. The group color table is a dictionary of overrides
to these default color assignments. This allows particular important
groups to be assigned distinctive colors. The group color table is saved
with the hip file. The color table can be modified with
[hou.hipFile.setGroupColorTable](hipFile.html#setGroupColorTable).

Returns a dictionary of color overrides for the viewport group list.

`setGroupColorTable(color_table)`

Sets a dictionary of color overrides for the viewport group list.
The viewport group list automatically assigns colors to groups based on a
hash of the group name. The group color table is a dictionary of overrides
to these default color assignments. This allows particular important
groups to be assigned distinctive colors. The group color table is saved
with the hip file. The current color table can be queried with
[hou.hipFile.groupColorTable](hipFile.html#groupColorTable).

The supplied `color_table` must be a `dict` of `str` to [hou.Color](Color.html "Represents a color value."). The
following example will cause groups names 'special\_group' to appear with a
red overlay:

```
color_table = { 'special_group' : hou.Color([1,0,0]) }
hou.hipFile.setGroupColorTable(color_table)
```

Sets a dictionary of color overrides for the viewport group list.

`saveMode()` → [hou.saveMode](saveMode.html "Enumeration of hip file save modes.")

Return the save mode of the current scene, either [hou.saveMode.Binary](saveMode.html#Binary)
or [hou.saveMode.Text](saveMode.html#Text).

Return the save mode of the current scene, either hou.saveMode.Binary
or hou.saveMode.Text.

`setSaveMode(save_mode)`

Set the save mode of the current scene to either [hou.saveMode.Binary](saveMode.html#Binary) or
[hou.saveMode.Text](saveMode.html#Text).

Set the save mode of the current scene to either hou.saveMode.Binary or
hou.saveMode.Text.

`importFBX(file_name, suppress_save_prompt=False, merge_into_scene=True, import_cameras=True, import_joints_and_skin=True, import_geometry=True, import_lights=True, import_animation=True, import_materials=True, resample_animation=False, resample_interval=1.0, override_framerate=False,framerate=-1, hide_joints_attached_to_skin=True, convert_joints_to_zyx_rotation_order=False, material_mode=hou.fbxMaterialMode.FBXShaderNodes, compatibility_mode=hou.fbxCompatibilityMode.Maya, single_precision_vertex_caches=False, triangulate_nurbs=False, triangulate_patches=False, import_global_ambient_light=False, import_blend_deformers_as_blend_sops=False, segment_scale_already_baked_in=True, convert_file_paths_to_relative=True, unlock_geometry=False, unlock_deformations=False, import_nulls_as_subnets=False, import_into_object_subnet=True, convert_into_y_up_coordinate_system=False, create_sibling_bones=True, override_scene_frame_range=False, convert_units=False)` → ([hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene."), `str`)

Imports the contents of an FBX file into the scene, like when the user chooses **File ▸ Import ▸ FBX**. Returns a tuple of the parent Subnetwork Object node containing the FBX nodes (see `import_into_object_subnet` option) and a string containing any generated load messages.

**Important**: see the help for [the FBX import dialog](../../ref/windows/import_fbx.html) for information on the various options.

`import_into_object_subnet`

When this is `True` (the default), Houdini creates a new Subnetwork node at the object level and puts imported FBX nodes inside the subnet. If you pass `import_into_object_subnet=False`, Houdini creates the FBX nodes directly at the object level (and the first item in the returned tuple will be the `/obj` network node).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file to merge doesn’t exist or Houdini cannot read the file.

Also raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if you call this while Houdini is shutting down (see [hou.hipFile.isShuttingDown](hipFile.html#isShuttingDown)) or if Houdini is already loading or saving the scene file (see [hou.hipFile.isLoadingHipFile](hipFile.html#isLoadingHipFile)).

Imports the contents of an FBX file into the scene, like when the user chooses File ▸ Import ▸ FBX.

`addEventCallback(callback)`

Register a Python callback to be called whenever a .hip file event occurs
(for example, file load, file save).

`callback`

Any callable Python object that expects one argument.
The argument is an [hou.hipFileEventType](hipFileEventType.html "Enumeration of the hip file event types that can be handled by callback functions.") enum value.

See [how to write a scene event callback](../locations.html#scene_events) for more information.

```
def scene_event_callback(event_type):
    hou.ui.displayMessage("An event of type {} occured".format(event_type))

hou.hipFile.addEventCallback(scene_event_callback)
```

Register a Python callback to be called whenever a .hip file event occurs
(for example, file load, file save).

`removeEventCallback(callback)`

Removes a Python callback that was previously registered with
[hou.hipFile.addEventCallback](hipFile.html#addEventCallback). See [hou.hipFile.addEventCallback](hipFile.html#addEventCallback)
for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback was not previously
registered.

Removes a Python callback that was previously registered with
hou.hipFile.addEventCallback.

`clearEventCallbacks()`

Removes all Python callbacks that have been registered with
[hou.hipFile.addEventCallback](hipFile.html#addEventCallback).

Removes all Python callbacks that have been registered with
hou.hipFile.addEventCallback.

`eventCallbacks()` → `tuple` of callback

Returns a tuple of all the callback functions that have been registered with
[hou.hipFile.addEventCallback](hipFile.html#addEventCallback).

Returns a tuple of all the callback functions that have been registered with
hou.hipFile.addEventCallback.

---

# hou.hipFileEventType

_Kind: unknown_



[hou](index.html)

# hou.hipFileEventType module

Enumeration of the hip file event types that can be handled by callback functions.

See [hou.hipFile.addEventCallback](hipFile.html#addEventCallback).

## Values 

`hou.hipFileEventType.BeforeClear`

This event is triggered immediately before the current .hip file is
cleared. For example, when selecting File → New in the main menu bar.

`hou.hipFileEventType.AfterClear`

This event is triggered immediately after the current .hip file is
cleared. For example, when selecting File → New in the main menu bar.

`hou.hipFileEventType.BeforeLoad`

This event is triggered immediately before a .hip file is loaded into
Houdini.

`hou.hipFileEventType.AfterLoad`

This event is triggered immediately after a .hip file is loaded into
Houdini.

`hou.hipFileEventType.BeforeMerge`

This event is triggered immediately before a .hip file is merged into
the current Houdini session.

`hou.hipFileEventType.AfterMerge`

This event is triggered immediately after a .hip file is merged into
the current Houdini session.

`hou.hipFileEventType.BeforeSave`

This event is triggered immediately before the current .hip file is
saved.

`hou.hipFileEventType.AfterSave`

This event is triggered immediately after the current .hip file is
saved.

---

# hou.hmath

_Kind: unknown_



[hou](index.html)

# hou.hmath module

Houdini and 3D related math functions.

See [hou.Geometry.transformPrims](Geometry.html#transformPrims) and [hou.Matrix4.explode](Matrix4.html#explode) for matrix transform examples.

## Functions 

`buildTranslate(tx, ty, tz)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a transformation matrix containing only a translation.
You can build more complex transformations by multiplying this with another transform matrix.

You can supply three float values for x, y, and z, or a sequence of three floats, or a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

```
forward_z = hou.hmath.buildTranslate(0, 0, 1)
forward_x = hou.hmath.buildTranslate(hou.Vector3(1, 0, 0))
```

Returns a transformation matrix containing only a translation.

`buildRotateAboutAxis(axis, angle_in_deg)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a transformation matrix containing only a rotation computed from an axis and a rotation amount.
You can build more complex transformations by multiplying this with another transform matrix.

`axis`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") normal defining an axis to rotate around. For example, `hou.Vector3(0, 1, 1)` would rotate around a diagonal pointed along positive Y and Z.

`angle_in_deg`

Number of degrees of rotation around the axis to store in the matrix.

```
turn_45_around_yz = hou.hmath.buildRotateAboutAxis(hou.Vector3(0, 1, 1), 45)
```

If you want to convert Euler angles into a corresponding axis and angle,
you can use the following code:

```
def extractAxisAndAngleFromRotateMatrix(m):
    '''
    Given a matrix, return an (Vector3, float) tuple containing the
    axis and angle.  See Wikipedia's rotation representation page for
    more details.
    '''

    import math

    acos_input = (m.at(0, 0) + m.at(1, 1) + m.at(2, 2) - 1.0) * 0.5
    if acos_input < -1.0 or acos_input > 1.0:
        return None

    angle = math.acos(acos_input)
    if angle >= -1e-6 and angle <= 1e-6:
        # There is no rotation.  Choose an arbitrary axis and a rotation of 0.
        return hou.Vector3(1, 0, 0), 0.0

    inv_sin = 1.0 / (2.0 * math.sin(angle))
    axis = hou.Vector3(
        (m.at(1, 2) - m.at(2, 1)) * inv_sin,
        (m.at(2, 0) - m.at(0, 2)) * inv_sin,
        (m.at(0, 1) - m.at(1, 0)) * inv_sin)
    return axis, hou.hmath.radToDeg(angle)

def eulerToAxisAndAngle(angles):
    return extractAxisAndAngleFromRotateMatrix(hou.hmath.buildRotate(angles))
```

See [Wikipedia’s axis angle page](http://en.wikipedia.org/wiki/Axis_angle) and [rotation representation page](http://en.wikipedia.org/wiki/Rotation_representation_(mathematics)) for more information.

Returns a transformation matrix containing only a rotation computed from an axis and a rotation amount.

`buildRotateZToAxis(axis)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a transformation matrix rotating the z-axis onto the given axis.
You can build more complex transformations by multiplying this with another transform matrix.

`axis`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") defining an axis to rotate the z-axis to.

```
rotate_z_to_x = hou.hmath.buildRotateZToAxis(hou.Vector3(1, 0, 0))
```

The rotation picked is the shortest rotation. If the goal vector
is pointed the opposite direction of the z-axis, an arbitrary but
consistent rotation that maps to the negative z-axis will be picked.

Returns a transformation matrix rotating the z-axis onto the given axis.

`buildRotate(rx, ry, rz, order="xyz")` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a transformation matrix containing only a rotation, given Euler angles in degrees.
You can build more complex transformations by multiplying this with another transform matrix.

You can supply three float values for x, y, and z, or a sequence of three floats, or a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

```
xform1 = hou.hmath.buildRotate(45, 45, 0)
xform2 = hou.hmath.buildRotate(hou.Vector3(90, 0, 90))
```

`order`

A string containing a permutation of the letters `x`, `y`, and `z` that controls the order of rotations.

See [Wikipedia’s Euler angles page](http://en.wikipedia.org/wiki/Euler_angles) for more information.

Returns a transformation matrix containing only a rotation, given Euler angles in degrees.

`buildRotateLookAt(__from, to, up)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a rotation matrix to orient negative z-axis point along the vector (`_from`-`to`). `up` is an up vector that defines the roll and orienting the positive y-axis.

`_from`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") defining the origin position of the lookat.

`to`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") defining the target position of the lookat.

`up`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") defining the up vector.

```
p0 = hou.Vector3(1, 2, 3)
p1 = hou.Vector3(1, 1, 0)
up = hou.Vector3(0, 1, 0)
lookat_m = hou.hmath.buildRotateLookAt(p0, p1, up)

# You can change which axis is the target by using another lookat
# and multiplying by the inverse matrix.
lookaxis = hou.Vector3(1, 0, 0)
upaxis = hou.Vector3(0, 0, 1)
fix_m = hou.hmath.buildRotateLookAt(hou.Vector3(0,0,0), lookaxis, upaxis)
lookat_m1 = fix_m.inverted() * lookat_m
```

Returns a rotation matrix to orient negative z-axis point along the vector (\_from-to).

`buildScale(sx, sy, sz)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a transformation matrix containing only a scale.
You can build more complex transformations by multiplying this with another transform matrix.

You can supply three float values for x, y, and z, or a sequence of three floats, or a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."). To apply a uniform scale, use the same value for x, y, and z.

```
stretch = hou.hmath.buildScale(2, 1, 1)
uniform = hou.hmath.buildScale(hou.Vector3(2, 2, 2))
```

See [hou.Geometry.createNURBSSurface](Geometry.html#createNURBSSurface) for an example.

Returns a transformation matrix containing only a scale.

`buildShear(shearx, sheary, shearz)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a transformation matrix containing only a shear.
You can build more complex transformations by multiplying this with another transform matrix.

You can supply three float values for x, y, and z, or a sequence of three floats, or a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

See [Wikipedia’s shear matrix page](http://en.wikipedia.org/wiki/Shear_matrix) for more information.

Returns a transformation matrix containing only a shear.

`buildTransform(values_dict, transform_order="srt", rotate_order="xyz")` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Takes a dictionary containing mapping strings to vectors (such as produced by [hou.Matrix4.explode](Matrix4.html#explode)), and returns a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation. You can use this to explode a matrix, modify one or a few components, and then recompose into a matrix, or to generate a matrix from scratch from a few components.

The dictionary can contain any of the following keys: `translate`, `rotate`, `scale`, `shear`, `pivot`, `pivot_rotate`. The values can be [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") objects or 3-tuples of floats.

`transform_order`

A string containing a permutation of the letters `s`, `r`, and `t`.
The rotate, scale, and translate results are dependent on the order in
which you perform those operations, and this string specifies that
order.

`rotate_order`

A string containing a permutation of the letters `x`, `y`, and `z`
that determines the order in which rotations are performed about
the coordinate axes. This does not apply to the “pivot\_rotate”

angles, which are always applied in `"xyz"` order.

This function could be re-implemented like this:

```
def buildTransform(values_dict, transform_order="srt", rotate_order="xyz"):
    # Take the return value from explode, along with the transform and
    # rotate order, and rebuild the original matrix.
    result = hou.hmath.identityTransform()
    for operation_type in transform_order:
        if operation_type == "t":
            result *= hou.hmath.buildTranslate(values_dict["translate"])
        elif operation_type == "s":
            result *= hou.hmath.buildScale(values_dict["scale"])
            if "shear" in values_dict:
                result *= hou.hmath.buildShear(values_dict["shear"])
        elif operation_type == "r":
            result *= hou.hmath.buildRotate(values_dict["rotate"], rotate_order)
        else:
            raise ValueError("Invalid transform order")
    return result
```

Takes a dictionary containing mapping strings to vectors (such as produced by hou.Matrix4.explode), and returns a hou.Matrix4 transformation.

`combineLocalTransform(local, world, parent_local=None, mode=hou.scaleInheritanceMode.Default)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a new world transform given its local and parent world transforms.

Returns a new world transform given its local and parent world transforms.

`extractLocalTransform(world, parent_world, parent_local, mode=hou.scaleInheritanceMode.Default, effective_local=None)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns a new local transform given its world and new parent transforms. If
`effective_local` is given, then it is a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") modified to be
the effective local transform taking into account `mode`.

Returns a new local transform given its world and new parent transforms.

`identityTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the identity matrix. This is the same as `hou.Matrix4(1)` but may make your code more understandable.

```
>>> hou.hmath.identityTransform()
<hou.Matrix4 [[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]>
```

See [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

Returns the identity matrix.

`degToRad(degrees)` → `float`

Given a value in degrees, return the corresponding value in radians.

This function is equivalent to `degrees * math.pi / 180.0`.

Given a value in degrees, return the corresponding value in radians.

`radToDeg(radians)` → `double`

Given a value in radians, return the corresponding value in degrees.

This function is equivalent to `radians * 180.0 / math.pi`.

Given a value in radians, return the corresponding value in degrees.

`clamp(value, min, max)` → `float`

Returns the value clamped to the range `min` to `max`. See also
[hou.hmath.wrap](hmath.html#wrap). This function is useful in expressions to prevent
a value from going outside the specified range.

Returns the value clamped to the range min to max.

`wrap(value, min, max)`

Similar to the [hou.hmath.clamp](hmath.html#clamp) function in that the resulting value
will always fall between the specified minimum and maximum value. However,
it will create a saw-tooth wave for continuously increasing or decreasing
parameter values.

Similar to the hou.hmath.clamp function in that the resulting value
will always fall between the specified minimum and maximum value.

`sign(value)` → `int`

Returns 1.0 if `value` is positive, -1.0 if negative and 0.0 if `value` is
zero.

Note that you can achieve the same effect with Python’s built-in `cmp`
function: `float(cmp(value, 0))`.

Returns 1.0 if value is positive, -1.0 if negative and 0.0 if value is
zero.

`smooth(value, min, max)` → `float`

Takes a value and range and returns a smooth interpolation between 0
and 1.

When `value` is less than `min`, the return value is 0.
If `value` is greater than `max`, the return value is 1.

```
>>> hou.hmath.smooth(5, 0, 20)
0.15625
>>> hou.hmath.smooth(10, 0, 20)
0.5
>>> hou.hmath.smooth(15, 0, 20)
0.84375
```

```
# Visualize the output of this function by positioning geometry objects at  various locations.
def createSpheres(num_spheres=40):
    for i in range(num_spheres):
        sphere = hou.node("/obj").createNode("geo").createNode("sphere")
        sphere.parmTuple("rad").set((0.1, 0.1, 0.1))
        sphere.setDisplayFlag(True)

        # Given a value between 0 and 5, we'll call smooth with a range
        # of 0 to 3, and the resulting y value will be between 0 and 1.
        x = 5.0 * i / num_spheres
        y = hou.hmath.smooth(x, 0, 3)
        sphere.parent().setParmTransform(hou.hmath.buildTranslate((x, y, 0)))
```

Takes a value and range and returns a smooth interpolation between 0
and 1.

`fit(value, old_min, old_max, new_min, new_max)` → `float`

Returns a number between `new_min` and `new_max` that is relative to
the `value` between the range `old_min` and `old_max`. If the value
is outside the `old_min` to `old_max` range, it will be clamped to the new
range.

```
>>> hou.hmath.fit(3, 1, 4, 5, 20)
15.0
```

Returns a number between new\_min and new\_max that is relative to
the value between the range old\_min and old\_max.

`fit01(value, new_min, new_max)` → `float`

Returns a number between `new_min` and `new_max` that is relative to
the `value` between the range 0 and 1. If the value is outside the 0
to 1 range, it will be clamped to the new range.

This function is a shortcut for
`hou.hmath.fit(value, 0.0, 1.0, new_min, new_max)`.

Returns a number between new\_min and new\_max that is relative to
the value between the range 0 and 1.

`fit10(value, new_min, new_max)` → `float`

Returns a number between `new_min` and `new_max` that is relative to
the `value` between the range 1 to 0. If the value is outside the 1 to 0
range, it will be clamped to the new range.

This function is a shortcut for
`hou.hmath.fit(value, 1.0, 0.0, new_min, new_max)`.

Returns a number between new\_min and new\_max that is relative to
the value between the range 1 to 0.

`fit11(value, new_min, new_max)` → `float`

Returns a number between `new_min` and `new_max` that is relative to
the `value` between the range -1 to 1. If the value is outside the
-1 to 1 range, it will be clamped to the new range.

This function is a shortcut for
`hou.hmath.fit(value, -1.0, 1.0, new_min, new_max)`.

Returns a number between new\_min and new\_max that is relative to
the value between the range -1 to 1.

`rand(seed)` → `float`

Returns a pseudo-random number from 0 to 1. Using the same `seed` will
always give the same result.

Returns a pseudo-random number from 0 to 1.

`noise1d(pos)` → `float`

Given a sequence of 1 to 4 floats representing a position in
N-dimensional space, return a single float corresponding to 1 dimensional
noise.

This function matches the output of the [noise](../../vex/functions/noise.html "There are two forms of Perlin-style noise: a non-periodic noise which
changes randomly throughout N-dimensional space, and a periodic form
which repeats over a given range of space.") function from VEX.

Given a sequence of 1 to 4 floats representing a position in
N-dimensional space, return a single float corresponding to 1 dimensional
noise.

`noise3d(pos)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Given a sequence of 1 to 4 floats representing a position in
N-dimensional space, return a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the
vector noise at the given position.

This function matches the output of the [noise](../../vex/functions/noise.html "There are two forms of Perlin-style noise: a non-periodic noise which
changes randomly throughout N-dimensional space, and a periodic form
which repeats over a given range of space.") function from VEX.

Given a sequence of 1 to 4 floats representing a position in
N-dimensional space, return a hou.Vector3 object representing the
vector noise at the given position.

`orient2d(pa, pb, point)` → `float`

Performs an adaptive exact sidedness test of the 2d point against the line
defined by `pa` and `pb`.

See http://www.cs.cmu.edu/~quake/robust.html for details of the
implementation.

Performs an adaptive exact sidedness test of the 2d point against the line
defined by pa and pb.

`orient3d(pa, pb, pc, point)` → `float`

Performs an adaptive exact sidedness test of the 3d point against the plane
defined by `pa`, `pb`, and `pc`.

See http://www.cs.cmu.edu/~quake/robust.html for details of the
implementation.

Performs an adaptive exact sidedness test of the 3d point against the plane
defined by pa, pb, and pc.

`inCircle(pa, pb, pc, point)` → `float`

Performs an adaptive exact inside test of the 2d point against the circle
defined by `pa`, `pb`, and `pc`. `pa`, `pb`, and `pc` must be in counter-clockwise
order to get a positive value for interior points.

See http://www.cs.cmu.edu/~quake/robust.html for details of the
implementation.

Performs an adaptive exact inside test of the 2d point against the circle
defined by pa, pb, and pc.

`inSphere(pa, pb, pc, pd, point)` → `float`

Performs an adaptive exact inside test of the 3d point against the sphere
defined by `pa`, `pb`, `pc`, and `pd`. Note that inconsistent orientation of the
four sphere defining points will reverse the sign of the result.

See http://www.cs.cmu.edu/~quake/robust.html for details of the
implementation.

Performs an adaptive exact inside test of the 3d point against the sphere
defined by pa, pb, pc, and pd.

`intersectPlane(plane_point, plane_normal, line_origin, line_dir)` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Takes a plane defined by an origin point and normal vector (`plane_point` and `plane_normal`) and a line defined by an origin and direction (`line_origin` and `line_dir`) and returns a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") value representing the XYZ coordinates of the intersection point between the line and plane. All arguments must be [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.").

```
hou.hmath.intersectPlane(
    hou.Vector3(0, 0, 0), hou.Vector3(0, 1, 0),
    hou.Vector3(0.212, 1.56, 0), hou.Vector3(0, 0.62, -0.34)
)  # -> hou.Vector3(0.212, -1.19209e-07, 0.855484)
```

(Note that line runs forward and backward along the `line_dir` from the origin. That is, even if `line_dir` points away from the plane, you will get the intersection “behind” the origin.)

```
hou.hmath.intersectPlane(
    hou.Vector3(0, 0, 0), hou.Vector3(0, 1, 0),  # Ground plane
    hou.Vector3(0, 1, 0), hou.Vector3(0, 1, 0)  # Line up from 1u above ground
)  # -> hou.Vector3(0, 0, 0)
```

This function raises an exception if the line is parallel to the plane, or if the `line_dir` has no length, or even if the line is not mathematically parallel but “parallel enough” that the answer would be outside roughly a `-100000, -100000` to `100000, 100000` square.

Takes a plane defined by an origin point and normal vector (plane\_point and plane\_normal) and a line defined by an origin and direction (line\_origin and line\_dir) and returns a hou.Vector3 value representing the XYZ coordinates of the intersection point between the line and plane.

`slerpTransforms( xforms, input_weights, normalize_weights, slerp_method, slerp_flip_method)` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Spherically blend transforms by decomposing into separate quaternions. `xforms` is the array of [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transforms to blend. `input_weights` is an array of floats with the same size as the `xforms`. Set `normalize_weights` to True to normalize the input weights. `slerp_method` can be 0 to blend using normalized linear interpolation of quaternions or 1 to use an iterative method. `slerp_flip_method` defines a flip methid for slerp to ensure consistency during blending. It can be 0 to use the hemisphere of the first quaternion, or 1 to compare each adjacent quaternions when using NLERP.

Spherically blend transforms by decomposing into separate quaternions.

---

# hou.hotkeys

_Kind: unknown_



[hou](index.html)

# hou.hotkeys module

Module containing hotkey related functions.

See [hotkeys](../../basics/hotkeys.html) for information about hotkeys in Houdini.

## Functions 

## Hotkeys 

`addCommand(hotkey_symbol, label, description, assignments)` → `bool`

This method is deprecated. Use [hou.hotkeys.installDefinitions](hotkeys.html#installDefinitions) instead.

Registers a new configurable hotkey command with Houdini. The context it belongs to should already exist, see [hou.hotkeys.addContext](hotkeys.html#addContext).

A hotkey symbol represents an action, for example deleting the selected geometry when a certain tool is active. The user can change the actual key assigned to the action using the hotkey editor. After registering the symbol you can programmatically assign a default key using [hou.hotkeys.addAssignment](hotkeys.html#addAssignment).

To add a `delete` action to the `demo` python state, you would do something like this:

```
# Add a hotkey context for the demo python state
demo_context = "h.pane.gview.state.sop.demo"
hou.hotkeys.addContext(demo_context, "demo Operation", "These keys apply to the demo operations")

# Add hotkeys to the "demo" state
delete_symbol = demo_context + ".delete"
hou.hotkeys.addCommand(
    delete_symbol,
    "Delete Selected",
    "Delete the selected geometry"
)
commit_symbol = demo_context + ".commit"
hou.hotkeys.addCommand(
    commit_symbol,
    "Commit Changes",
    "Save changes to parameters and start a new cache"
)
cancel_symbol = demo_context + ".cancel"
hou.hotkeys.addCommand(
    cancel_symbol,
    "Cancel Changes",
    "Discard any  changes and return to an empty cache"
)
```

`hotkey_symbol`

A string containing a full dotted hotkey symbol.

`label`

A human readable title for the action. For example, “Delete Selected”.

`description`

A human readable description of the action. This should generally be one to three sentences of help text for the action.

`assignments`

An optional list of shortcut strings to be used as the default assignments for this command.

This method is deprecated.

`addContext(hotkey_symbol, label, long_description )` → `bool`

This method is deprecated. Use [hou.hotkeys.installDefinitions](hotkeys.html#installDefinitions) instead.

Registers a new hotkey context with Houdini. A context should be created before creating contexts or commands within that context.

Currently this is only useful for adding hotkeys to [Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.").

`hotkey_symbol`

A string containing a full dotted hotkey symbol representing the context. Currently the only useful value for `hotkey_symbol` is:

```
h.pane.gview.state.sop
```

`label`

A human readable title for the context. For example, “Demo State Operation”.

`description`

A human readable description of the context. This should generally be one to three sentences of help text for the action.

This method is deprecated.

`removeHotkeySymbol(hotkey_symbol)`

This method is deprecated. Use [hou.hotkeys.uninstallDefinitions](hotkeys.html#uninstallDefinitions) instead.

Removes an existing hotkey previously created with [/hom/hou/hotkeys.html#addCommand](hotkeys.html#addCommand).

`hotkey_symbol`

A string containing a full dotted hotkey symbol.

Currently this is only useful for removing hotkeys of [Python SOP states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer."), so `symbol` will be in the form:

`h.pane.gview.state.sop.‹state_name›.‹action_name›`

```
hou.hotkeys.removeHotkeySymbol("h.pane.gview.state.sop.demo.delete")
```

This method is deprecated.

`installDefinitions(definitions)`

Installs any command categories, commands, binding contexts and default
bindings used by a plugin.

Though python states install their hotkey definitions through their
[hou.ViewerStateTemplate](ViewerStateTemplate.html "Contains attributes describing a custom viewer state (tool).") and should not call this method, they
are still a good example of how to populate to populate a
[hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object. For instance, for adding several
hotkey actions to the `demo` python state, you would do something like this:

```
definitions = hou.PluginHotkeyDefinitions()

# Add a command category the demo python state
demo_category = "h.pane.gview.state.sop.demo"
definitions.addCommandCategory(demo_category, "demo Operation", "These actions apply to the demo operation")

# Add commands under the command category for the demo python state
delete_symbol = demo_category + ".delete"
definitions.addCommand(
    delete_symbol,
    "Delete Selected",
    "Delete the selected geometry"
)
commit_symbol = demo_category + ".commit"
definitions.addCommand(
    commit_symbol,
    "Commit Changes",
    "Save changes to parameters and start a new cache"
)
cancel_symbol = demo_category + ".cancel"
definitions.addCommand(
    cancel_symbol,
    "Cancel Changes",
    "Discard any  changes and return to an empty cache"
)

# Add a context for the demo python state to hold the state's key bindings
demo_context = "h.pane.gview.state.sop.demo"
definitions.addContext(demo_context, "demo Operation", "These keys apply to the demo operation")

# Add any default key bindings for the commands to the context.
definitions.addDefaultBinding(demo_context, delete_symbol, ("Del",))
definitions.addDefaultBinding(demo_context, commit_symbol, ())
definitions.addDefaultBinding(demo_context, cancel_symbol, ())
```

`definitions`

A populated [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object.

Installs any command categories, commands, binding contexts and default
bindings used by a plugin.

`uninstallDefinitions(definitions)`

Uninstalls any command categories, commands, binding contexts and default
bindings used by a plugin.

`definitions`

A populated [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object that was previously
used to install the definitions with [hou.hotkeys.installDefinitions()](hotkeys.html#installDefinitions()).

Uninstalls any command categories, commands, binding contexts and default
bindings used by a plugin.

`hotkeySymbol(context_label_path, command_label=None)` → `str` or None

Does a “reverse-lookup” to retrieve the hotkey symbol given the human-readable context label(s). If you supply only a context label, the function returns the context’s prefix symbol. If you also supply a command label, the function returns the command’s hotkey symbol.

`context_label_path`

A string containing a “path” through the hierarchy of human-readable context labels, starting with and separated by slashes. For example, `"/Houdini/Panes/Geometry Viewers"`.

`command_label`

An optional human-readable command label, for example `"Box Selection"`.

```
hou.hotkeys.hotkeySymbol("/Houdini/Panes/Geometry Viewers", "Box Selection")
# "h.pane.gview.selectstylebox"
```

Does a reverse-lookup to retrieve the hotkey symbol given the human-readable context label(s).

`addCommandBinding(context, command)` → `bool`

Adds a binding for `command` in `context` so that it appears in the hotkey
manager for key assignment if one does not already exist. Keys can then be
assigned to this binding via [hou.hotkeys.addAssignment](hotkeys.html#addAssignment). It is not
necessary to do this prior to adding assignments, but if you want to create
an empty binding without any assigned keys, use this.

`context`

The hotkey context in which to create the binding.

`command`

The hotkey command to bind in the given context.

Adds a binding for command in context so that it appears in the hotkey
manager for key assignment if one does not already exist.

`removeCommandBinding(context, command)` → `bool`

Removes the binding for `command` from `context`. Note that in most cases
you probably want remove all key assignments from the binding, leaving the
binding itself in place. See [hou.hotkeys.clearAssignments](hotkeys.html#clearAssignments).

`context`

The hotkey context from which to remove the binding.

`command`

The hotkey command to unbind from the given context.

Removes the binding for command from context.

## Keyboard Shortcut Assignments 

`addAssignment(context, hotkey_symbol, key)` → `bool`

Assigns a key (or key combination) to a hotkey symbol in the given context.

```
hou.hotkeys.addAssignment("h.pane.gview.state.sop.demo", "h.pane.gview.state.sop.demo.delete", "alt+k")
hou.hotkeys.addAssignment("h.pane.gview.state.sop.demo", "h.pane.gview.state.sop.demo.delete", "shift+del")
```

Returns `True` if the assignment succeeds, or `False` if the symbol is
unknown or the key string is not valid.

`context`

The hotkey context in which to add the asssignment.

`hotkey_symbol`

The symbol string for the action you want to assign a hotkey to.

`key`

A string specifying the key (or key combination) to assign to the action. For example, `"shift+del"`.

This function also has a deprecated signature without the context argument.
The deprecated signature should not be used unless use of the old hotkey
system has been forced with an environment variable.

Assigns a key (or key combination) to a hotkey symbol in the given context.

`clearAssignments(context, hotkey_symbol)` → `bool`

Removes any keys assigned to a hotkey symbol in the given context.

```
hou.hotkeys.clearAssignments("h.pane.gview.state.sop.demo", "h.pane.gview.state.sop.demo.delete")
```

`context`

The hotkey context in which to clear the asssignments.

`hotkey_symbol`

The symbol string for the action you want to remove hotkeys from.

This function also has a deprecated signature without the context argument.
The deprecated signature should not be used unless use of the old hotkey
system has been forced with an environment variable.

- [hou.hotkeys.addCommand](hotkeys/addCommand.html)

Removes any keys assigned to a hotkey symbol in the given context.

`removeAssignment(context, hotkey_symbol, key)` → `bool`

Removes a key (or key combination) from a hotkey symbol in a given context.

```
hou.hotkeys.removeAssignment("h.pane.gview.state.sop.demo", "h.pane.gview.state.sop.demo.delete", "alt+k")
```

`context`

The target context name.

`hotkey_symbol`

The target hotkey symbol name.

`key`

The key string identifier to remove. For example, `"shift+del"`.

This function also has a deprecated signature without the context argument.
The deprecated signature should not be used unless use of the old hotkey
system has been forced with an environment variable.

Removes a key (or key combination) from a hotkey symbol in a given context.

`findConflicts(context, symbol, key)` → `tuple` of `str`

Returns a sequence of symbol strings in ancestor and/or descendant contexts relative to the given `context` (including the symbol you passed in itself) that use the given `key`. This lets you see existing or potential conflicts. The returned strings are encoded as <context>?<symbol>.

This function also has a deprecated signature without the context argument.
The deprecated signature should not be used unless use of the old hotkey
system has been forced with an environment variable. Under the old hotkey
system, the returned strings are simply the symbols.

An example of a conflict would be if a high level action (for example, `h.copy`, in the `h` context) has hotkey `⌃ Ctrl` + `C`, and a lower-level action (for example, `h.panes.gview.state.sop.demo.duplicate` in the `h.panes.gview.state.sop.demo` context) also uses `⌃ Ctrl` + `C`, then where you're in that state, the higher-level Copy key won’t be available because it’s overridden by the lower-level key.

```
# Find potential conflicts with K on the top-level Add Keyframe command
symbols = hou.hotkeys.findConflicts("h", "h.add_key", "k")
# Returns ('h.pane.gview.state.sop.topobuild?h.pane.gview.state.sop.topobuild.bridge', 'h?h.add_key'),
# meaning K is assigned to both h.add_key and
# h.pane.gview.state.sop.topobuild.bridge
# in the same hierarchy

# Find potential conflicts with Ctrl + C on the top-level Copy command
symbols = hou.hotkeys.findConflicts("h.copy", "ctrl+c")  # (Use cmd+c on Mac)
# Returns ("h.copy",) meaning there are no conflicts (the symbol
# you checked is the only symbol in that hierarchy using that key)
```

Returns a sequence of symbol strings in ancestor and/or descendant contexts relative to the given context (including the symbol you passed in itself) that use the given key.

`changeIndex()` → `int`

Return the monotonically increasing change index from the hotkey manager. This number increases by one whenever any change is made to the hotkey manager. If a module is caching any information from the hotkey manager it should check this change index to see if any changes have been made and thus the cache should be refreshed.

Return the monotonically increasing change index from the hotkey manager.

## Hotkey information 

`assignments(context, hotkey_symbol, resolve_refs=True)` → `tuple` of `str`

Return a list of shortcuts assigned to the specified hotkey symbol in a
context.

`context`

The target context symbol.

`hotkey_symbol`

The target hotkey symbol name.

`resolve_refs`

An assignment can be a reference to another command binding. When this
argument is False, the raw reference will be returned, and when True,
the referenced assignments from that binding will be returned.

This function also has a deprecated signature without the context and
resolve\_refs arguments. The deprecated signature should not be used
unless use of the old hotkey system has been forced with an environment
variable.

Return a list of shortcuts assigned to the specified hotkey symbol in a
context.

`hotkeyLabel(hotkey_symbol)` → `str`

Return the human-readable label for a symbol string.

`hotkey_symbol`

The target hotkey symbol name.

```
label = hou.hotkeys.hotkeyLabel("h.open")
# "Open"
```

Return the human-readable label for a symbol string.

`hotkeyDescription(hotkey_symbol)` → `str`

Returns the long description/help for a the given symbol string.

```
desc = hou.hotkeys.hotkeyDescription("h.open")
# "Open a file"
```

Returns the long description/help for a the given symbol string.

`isKeyMatch(key, hotkey_symbol)` → `bool`

Return True is `key` is a match for the given hotkey symbol. If `key` is a keyvoard shortcut string then it must match one of the keyboard shortcuts assigned to the hotkey. If `key` is a hotkey symbol then it must be a string match to `hotkey_symbol`.

`key`

Either a keyboard sequence string or a hotkey symbol. This is typically something given to us by an event processing system which would either know the hotkey invoked (like when a button is clicked) or just the key sequence pressed.

`hotkey_symbol`

The hotkey to check for a match against.

Return True is key is a match for the given hotkey symbol.

`isKeycodeMatch(key_code, hotkey_symbol)` → `bool`

Return True is `keycode` is a match for the given hotkey symbol.

`key_code`

A keycode from a keyboard event.

`hotkey_symbol`

The hotkey to check for a match against.

Return True is keycode is a match for the given hotkey symbol.

`commandsInContext(context)` → `tuple` of `dict`

This method is deprecated under the new hotkey system. Use either
[hou.hotkeys.commandsInCategory](hotkeys.html#commandsInCategory) or
[hou.hotkeys.commandBindingsInContext](hotkeys.html#commandBindingsInContext) instead.

Return all hotkey commands at the given parent hotkey context.

Each command is a dict with the following keys: “symbol”, “label”, and “help”.

`context`

The hotkey symbol of the context.

This method is deprecated under the new hotkey system.

`contextsInContext(context)` → `tuple` of `dict`

Return all hotkey contexts at the given parent hotkey context.

Each command is a dict with the following keys: “symbol”, “label”, and “help”.

`context`

The hotkey symbol of the context.

Return all hotkey contexts at the given parent hotkey context.

`commandCategoriesInCategory(category)` → `tuple` of `dict`

Return all hotkey command categories under the given parent hotkey category.

Each category is a dict with the following keys: “symbol”, “label”, and “help”.

`category`

The symbol of the command category.

Return all hotkey command categories under the given parent hotkey category.

`commandsInCategory(category)` → `tuple` of `dict`

Return all hotkey commands under the given parent category.

Each command is a dict with the following keys: “symbol”, “label”, and “help”.

`category`

The symbol of the command category.

Return all hotkey commands under the given parent category.

`commandBindingsInContext(context)` → `tuple` of `dict`

Return all commands bound in the given hotkey context.

Each command is a dict with the following keys: “symbol”, “label”, and “help”.

`context`

The hotkey symbol of the context.

Return all commands bound in the given hotkey context.

## Backup / Restore / Save 

`revertToDefaults(context, hotkey_symbol, one_level_only)`

Revert the specified hotkey to its defaults from the keymap.

`hotkey_symbol`

The hotkey command symbol to reset. If using the deprecated signature
without the context argument, this can also be a hotkey context symbol,
otherwise a value of None or an empty string to revert all the bindings
in the context.

`one_level_only`

When False, this item and its children are all set to their default.
When True, only this context or command is reset.
This only has an effect for contexts since commands have no children.

This function also has a deprecated signature without the context argument.
The deprecated signature should not be used unless use of the old hotkey
system has been forced with an environment variable.

Revert the specified hotkey to its defaults from the keymap.

`saveOverrides()` → `bool`

Save changes to the hotkeys as overrides to the current keymap. Changes are things that are different from their default value e.g. modifying a shortcut key assignment. Note that adding a new hotkey command with `addHotkey` will treat it as a new default so that it won’t be saved unless a change is made to it after it is added.

Save changes to the hotkeys as overrides to the current keymap.

## Keymaps 

`saveAsKeymap(name, path=None)` → `bool`

Save the currently defined hotkeys as a keymap. This combines the loaded keymap with all of the defined overrides into a single new keymap. Returns True upon successful save.

`name`

The name of the new keymap.

`path`

Optional save path for the new keymap. If None then it will be saved into the user prefs dir with a filename derived from the keymap name.

Save the currently defined hotkeys as a keymap.

`loadKeymap(name, path=None)` → `bool`

Save the currently defined hotkeys as a keymap. This combines the loaded keymap with all of the defined overrides into a single new keymap. Returns True upon successful load.

`name`

The name of the keymap to load.

`path`

Optional path for the keymap to load. If None then it will be searched in the search path.

Save the currently defined hotkeys as a keymap.

`importKeymap(name, path=None)` → `bool`

Copy the specified keymap into the user preferences directory and save it with an appropriate name.
Returns True upon successful import.

`name`

The new name of the keymap.

`path`

The path of the keymap to import.

Copy the specified keymap into the user preferences directory and save it with an appropriate name.

`keymaps()` → `tuple` or `str`

Return a list of tuples of all the keymaps found. The tuple has the keymap’s name and path.

Return a list of tuples of all the keymaps found.

`currentKeymap()` → `str`

Return the name of the currently loaded keymap.

Return the name of the currently loaded keymap.

## Key information 

`availableKeycodes(context, hotkey_symbol, layout_keys, modifiers=0)` → `tuple` of `int`

Return all available shortcut keycodes with their conflict status bits set w.r.t. the specified hotkey symbol. A keycode is considered available if it isn’t assigned to another hotkey within the given context.

`context`

The context to check for availability.

`hotkey_symbol`

The target hotkey symbol name.

`layout_keys`

A list of unmodified keycodes to check. If empty, the unmodified
keycodes from a standard US keyboard will be checked.

`modifiers`

UI\_KeyBindings modifier key bits to be applied. Only keycodes with these modifier bits are returned.

This function also has a deprecated signature without the context argument.
The deprecated signature should not be used unless use of the old hotkey
system has been forced with an environment variable.

Return all available shortcut keycodes with their conflict status bits set w.r.t.

`stringToKeycode(key, modifiers=0)` → `int`

Convert a keystring to a hotkeymanager keycode.

`modifiers`

UI\_KeyBindings modifier key bits to be applied.

Convert a keystring to a hotkeymanager keycode.

`keycodeToString(keycode, modifiers=0)` → `str`

Convert a hotkeymanager keycode to a key string.

`modifiers`

UI\_KeyBindings modifier key bits to be applied.

Convert a hotkeymanager keycode to a key string.

`resolveAssignments(contexts, hotkey_symbols)` → `tuple` of `tuple` of `str`

Return a tuple of strings that represent the hotkeys that will invoke each
action from a tuple of hotkey symbols when resolved against a specific
list of hotkey contexts. The key strings are of the form returned by the
[hou.ui.hotkeys](ui.html#hotkeys) method, which is a combination of the symbol on the
key, and any modifier keys involved, such as `"Ctrl+Shift+G"`.

Return a tuple of strings that represent the hotkeys that will invoke each
action from a tuple of hotkey symbols when resolved against a specific
list of hotkey contexts.

---

# hou.isApprentice()

_Kind: unknown_



[hou](index.html)

# hou.isApprentice HOM function

Return whether the application is an apprentice (non-commercial) version.

`isApprentice()` → bool

Return whether the hou module is using an Apprentice license. Note that this
function returns True for both Apprentice and Apprentice HD.

|  |  |
| --- | --- |
| See also | - [hou.licenseCategory()](licenseCategory.html) - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationName()](applicationName.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) |

---

# hou.licenseCategory()

_Kind: unknown_



[hou](index.html)

# hou.licenseCategory HOM function

Return the category of license (Commercial, Apprentice, ApprenticeHD, etc.)
in use.

`licenseCategory()` → [hou.licenseCategoryType](licenseCategoryType.html "Enumeration of license category values.") enum value

|  |  |
| --- | --- |
| See also | - [hou.licenseCategoryType](licenseCategoryType.html) - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationName()](applicationName.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.isApprentice()](isApprentice.html) |

---

# hou.licenseCategoryType

_Kind: unknown_



[hou](index.html)

# hou.licenseCategoryType module

Enumeration of license category values.

## Values 

`hou.licenseCategoryType.Commercial`

`hou.licenseCategoryType.Indie`

`hou.licenseCategoryType.Education`

`hou.licenseCategoryType.ApprenticeHD`

`hou.licenseCategoryType.Apprentice`

---

# hou.logging package

_Kind: unknown_



Module containing functions and classes for logging warnings and errors.

Houdini’s logging system consists of sources and sinks. Sources generate and distribute log entries. Sinks receive log entries from sources, and do something with them. Sources are global, and identified by a unique name string (such as `Node Errors` which is a source that generates a log entry for every message, warning, or error generated by nodes). There can be any number of sinks created in a Houdini session, and each one can connect to a different set of sources. Thus you could create one sink that sends all node errors to a file, another sink that sends all rendering messages to a different file, and a third sink that captures in memory all log entries generated by any sink (the same source may be connected to multiple sinks). This system allows for fine grained control over which log entries are captured, and what is done with each log entry.

## API 

- [hou.logging.FileSink](FileSink.html)

  Represents a logging destination that writes log entries to a file.
- [hou.logging.LogEntry](LogEntry.html)

  Represents a single log message that is sent by a source to a sink.
- [hou.logging.MemorySink](MemorySink.html)

  Represents a logging destination that stores log entries in memory.
- [hou.logging.Sink](Sink.html)

  Represents a logging destination.
- [hou.logging.createSource()](createSource.html)

  Create a new logging source which can send out log entries generated in python.
- [hou.logging.defaultFileSink()](defaultFileSink.html)

  Return a shared file sink object owned by the current Houdini session.
- [hou.logging.defaultSink()](defaultSink.html)

  Return a shared memory sink object owned by the current Houdini session.
- [hou.logging.loadLogsFromFile()](loadLogsFromFile.html)

  Load a tuple of LogEntry objects saved in JSON format from a file.
- [hou.logging.log()](log.html)

  Send a LogEntry object to all log sinks connected to a logging source.
- [hou.logging.renderLogVerbosity()](renderLogVerbosity.html)

  Return the Karma logging verbosity level.
- [hou.logging.saveLogsToFile()](saveLogsToFile.html)

  Save a tuple of LogEntry objects to a file in JSON format.
- [hou.logging.setRenderLogVerbosity()](setRenderLogVerbosity.html)

  Set the Karma logging verbosity level.
- [hou.logging.sources()](sources.html)

  Return a tuple of all available log source names.

---

# hou.machineName()

_Kind: unknown_



[hou](index.html)

# hou.machineName HOM function

Returns the name of the computer used with this Houdini session.

This is the the name that Houdini recognizes as the current machine.
This is saved into HDAs, .hip files, and similar places.
The HOUDINI\_AUTHOR can be used to override this.

`machineName( alpha=True )` → `string`

`alpha`

If True (default) the function returns the machine name with alpha
characters only. Blank characters are replaced with underscores (\_).
If False, the function returns the machine name as is.

|  |  |
| --- | --- |
| See also | - [hou.userName()](userName.html) |

---

# hou.maxThreads()

_Kind: unknown_



[hou](index.html)

# hou.maxThreads HOM function

Returns the number of threads used for processing.

`maxThreads()` → `int`

When Houdini/hython is started, it uses all available processors on
the machine for multi-threaded processing, unless overridden by the
`-j` command line option or the [hou.setMaxThreads()](setMaxThreads.html "Sets the maximum number of threads to use for multi-processing.") function.

This function returns that maximum number of threads that Houdini/hython
will use.

|  |  |
| --- | --- |
| See also | - [hou.setMaxThreads()](setMaxThreads.html) |

---

# hou.numericData

_Kind: unknown_



[hou](index.html)

# hou.numericData module

Enumeration of numeric value types.

## Values 

`hou.numericData.Int8`

`hou.numericData.UInt8`

`hou.numericData.Int16`

`hou.numericData.Int32`

`hou.numericData.Int64`

`hou.numericData.Float16`

`hou.numericData.Float32`

`hou.numericData.Float64`

---

# hou.patternMatch()

_Kind: unknown_



[hou](index.html)

# hou.patternMatch HOM function

Deprecated, please use [hou.text.patternMatch](text.html#patternMatch).

---

# hou.releaseLicense()

_Kind: unknown_



[hou](index.html)

# hou.releaseLicense HOM function

Release the currently held Houdini license.

`releaseLicense()`

When you import the hou module into a Python shell, it will acquire a
Houdini license. This function exists so you can release that license
when you're done using the hou module. This way, you can have a long
running Python script that periodically uses Houdini without having to
hold a Houdini license for the entire duration of the script.

After you release the license, it will automatically be reacquired when
you access functions and objects from the hou module.

---

# hou.saveMode

_Kind: unknown_



[hou](index.html)

# hou.saveMode module

Enumeration of hip file save modes.

## Values 

`hou.saveMode.Text`

Save in an ASCII format that is friendly to version control and can be
viewed and edited as plain text. This format is compatible with Houdini 16
and above only and is only available with a full commercial license.

`hou.saveMode.Binary`

Traditional binary hip file format. This is both smaller and more
performant than the text format.

---

# hou.scaleFromMKS()

_Kind: unknown_



[hou](index.html)

# hou.scaleFromMKS HOM function

Returns the scale factor from Meters-Kilograms-Seconds units into
the Houdini session’s current units.

The provided dimensions specify the units and exponents of the units
to convert from. These use the tokens `kg`, `m`, and `s` to provide
the units of mass, distance, and time. Each unit should be suffixed
by a floating point exponent.

For example, area is `m2` and acceleration is `m1s-2`, while volume density
would be `kg1m-3`.

`scaleFromMKS(dimensions)` → float

---

# hou.scaleToMKS()

_Kind: unknown_



[hou](index.html)

# hou.scaleToMKS HOM function

Returns the scale factor from Meters-Kilograms-Seconds units into
the Houdini session’s current units.

The provided dimensions specify the units and exponents of the units
to convert from. These use the tokens `kg`, `m`, and `s` to provide
the units of mass, distance, and time. Each unit should be suffixed
by a floating point exponent.

For example, area is `m2` and acceleration is `m1s-2`, while volume density
would be `kg1m-3`.

`scaleToMKS(dimensions)` → float

---

# hou.session

_Kind: unknown_



[hou](index.html)

# hou.session module

This module is used to define custom classes, functions and
variables that can be called from within the current Houdini session. The
contents of this module are saved into the .hip file.

You can add your own custom definitions to this module and refer to them
anywhere python is used in Houdini. This includes shelf tools, parameter fields, callback scripts and the Python Shell pane. For example, if you write a `fooBar` method in the module, you can invoke it from your python code with `hou.session.fooBar()`.

To view and edit the contents of this module, choose **Windows ▸ Python Source Editor**. You can also read and write the module contents from HOM.

|  |  |
| --- | --- |
| See also | - [hou.appendSessionModuleSource()](appendSessionModuleSource.html) - [hou.sessionModuleSource()](sessionModuleSource.html) - [hou.setSessionModuleSource()](setSessionModuleSource.html) |

---

# hou.sessionModuleSource()

_Kind: unknown_



[hou](index.html)

# hou.sessionModuleSource HOM function

Returns the contents of the hou.session module.

`sessionModuleSource()` → string

|  |  |
| --- | --- |
| See also | - [hou.appendSessionModuleSource()](appendSessionModuleSource.html) - [hou.session](session.html) - [hou.setSessionModuleSource()](setSessionModuleSource.html) |

---

# hou.setChopExportConflictResolutionPattern()

_Kind: unknown_



[hou](index.html)

# hou.setChopExportConflictResolutionPattern HOM function

Sets a CHOP node path pattern to take precedence when exporting to
the same channel.

`setChopExportConflictResolutionPattern(string pattern)` → `None`

Sets a pattern for matching CHOP node paths that should take
precedence when there are other CHOPs that override the same channels
thus leading to conflicts.

---

# hou.setMaxThreads()

_Kind: unknown_



[hou](index.html)

# hou.setMaxThreads HOM function

Sets the maximum number of threads to use for multi-processing.

`setMaxThreads(max_threads)`

When Houdini/hython is started, it uses all available processors on
the machine for multi-threaded processing, unless overridden by the
`-j` command line option.

This function allows dynamically adjusting this setting at run-time.

Note that this function may only be called from the main thread.
If called from an expression that gets evaluated in a multi-threaded
context, or during other processing, it will throw an exception.

Warning

The effectiveness of this function differs on different platforms. Prefer
using the `-j` command line option setting the `HOUDINI_MAXTHREADS`
environment variable instead.

Warning

This function will have no effect if an CPU OpenCL driver is
installed, and possibly other situations as well.

|  |  |
| --- | --- |
| See also | - [hou.maxThreads()](maxThreads.html) |

---

# hou.setSessionModuleSource()

_Kind: unknown_



[hou](index.html)

# hou.setSessionModuleSource HOM function

Sets the contents of the hou.session module. The new contents is
made available immediately. You do not have to re-import hou.session.

`setSessionModuleSource(source)`

This function throws a hou.OperationFailed exception if it fails to update the
hou.session module. This can happen if the new contents has syntax errors.

|  |  |
| --- | --- |
| See also | - [hou.appendSessionModuleSource()](appendSessionModuleSource.html) - [hou.session](session.html) - [hou.setSessionModuleSource()](setSessionModuleSource.html) |

---

# hou.startHoudiniEngineDebugger()

_Kind: unknown_



[hou](index.html)

# hou.startHoudiniEngineDebugger HOM function

Starts a Houdini Engine debugging session in Houdini if no session is
currently active

`startHoudiniEngineDebugger(port)`
`startHoudiniEngineDebugger(pipeName)`

`port`

The port number that the debugging server should use

`pipeName`

The pipe name that the debugging server should use

## Examples 

```
>hou.startHoudiniEngineDebugger(9090)
>hou.startHoudiniEngineDebugger("hapi_debug_session")
```

---

# hou.thirdPartyLibraryVersions()

_Kind: unknown_



[hou](index.html)

# hou.thirdPartyLibraryVersions HOM function

Returns a dictionary describing the version of each third-party library used by Houdini.

`thirdPartyLibraryVersions()` → `dict` of `str` to `dict`

Returns a dictionary describing the version of each [third-party library](../../licenses/index.html) used by Houdini.

Each key is the name of a third-party library (e.g. `boost`), and the value is a dictionary containing information about that library’s version.
The library dictionary will always contain a `version` key, which is a string with a version number that changes when any update or patch is made to the library.
The dictionary may contain additional keys with further information for specific tools.

|  |  |
| --- | --- |
| See also | - [hou.applicationCompilationDate()](applicationCompilationDate.html) - [hou.applicationName()](applicationName.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.applicationVersionString()](applicationVersionString.html) - [hou.applicationPlatformInfo()](applicationPlatformInfo.html) - [hou.hdkAPIVersion()](hdkAPIVersion.html) - [hou.vdbVersionInfo()](vdbVersionInfo.html) - [hou.lop.usdVersionInfo](lop.html#usdVersionInfo) |

---

# hou.updateProgressAndCheckForInterrupt()

_Kind: unknown_



[hou](index.html)

# hou.updateProgressAndCheckForInterrupt HOM function

Deprecated: Use InterruptableOperation.

`updateProgressAndCheckForInterrupt(percentage=-1)` → `bool`

Warning

This is deprecated. Use [hou.InterruptableOperation](InterruptableOperation.html "Use this class to turn any Python code block into an interruptable operation.") instead.

Return `True` if the user pressed Escape and `False` otherwise.

`percentage`

An integer value containing the percentage complete to display in the
taskbar. If the percentage is -1, the taskbar will not display the
completion percentage.

You would typically call this function from inside a Python SOP, to let
the user of the SOP press escape to interrupt a long cook.

See [Define a new SOP type using Python](../pythonsop.html) for an example.

---

# hou.userName()

_Kind: unknown_



[hou](index.html)

# hou.userName HOM function

Returns the user name for the current Houdini session.

This is the the name that Houdini recognizes as the current user.
This is saved into HDAs, .hip files, and similar places.
The HOUDINI\_AUTHOR can be used to override this.

`userName( alpha=True )` → `string`

`alpha`

If True (default) the function returns the user name with alpha
characters only. Blank characters are replaced with underscores (\_).
If False, the function returns the user name as is.

|  |  |
| --- | --- |
| See also | - [hou.machineName()](machineName.html) |

---

# hou.vdbVersionInfo()

_Kind: unknown_



[hou](index.html)

# hou.vdbVersionInfo HOM function

Returns a dictionary about the version of VDB built into
Houdini.

`vdbVersionInfo()` → `dict` of `str` to `str`

Returns a dictionary holding information about the USD library built into
Houdini.

`vdbversion`

The VDB version number converted to a string. This is usually of
the form Major.Minor.Patch

`abiversion`

The VDB version number with the ABI it was built against. It is
most important that the ABI match with external libraries to
ensure VDBs can be passed between plugins.

`packageurl`

The URL of the git repository from which the VDB library was built.

`packagerevision`

The git commit hash code for the specific branch used to build the
VDB library.

|  |  |
| --- | --- |
| See also | - [hou.lop.usdVersionInfo](lop.html#usdVersionInfo) - [hou.thirdPartyLibraryVersions()](thirdPartyLibraryVersions.html) |

---

# hou.videoEncoders()

_Kind: unknown_



[hou](index.html)

# hou.videoEncoders HOM function

Returns the video encoders that are registered with a given driver and
optionally, which encoders are available on the current platform and license
type.

`videoEncoders(driver, available)` → `tuple` of `str`

The `driver` parameter must be a [hou.videoDriver](videoDriver.html "Enumeration of drivers that provide video functionality."). If `available` is
`True`, only the encoders that are available on the current platform and license
type are returned, otherwise all encoders are returned. If it is not specified,
it is interpreted as `False`.

```
>>> ffmpeg_encoders = hou.videoEncoders(hou.videoDriver.FFmpeg)
>>> available_ffmpeg_encoders = hou.videoEncoders(hou.videoDriver.FFmpeg, True)
```

|  |  |
| --- | --- |
| See also | - [hou.videoDriver](videoDriver.html) |

---
