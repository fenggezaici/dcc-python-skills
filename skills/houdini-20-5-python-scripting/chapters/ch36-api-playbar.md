# Playbar

# hou.channelListChangedReason

_Kind: unknown_



[hou](index.html)

# hou.channelListChangedReason module

Enumeration of the reasons the hou.playbarEvent.ChannelListChanged event can be triggered.

See the [`onPlaybackChangeEvent`](../python_states.html#ui_event_handlers) viewer state method.

## Values 

`hou.channelListChangedReason.Replaced`

Triggered when the channel list has been fully replaced.

`hou.channelListChangedReason.Filtered`

Triggered when the channel list has been filtered.

---

# hou.fps()

_Kind: unknown_



[hou](index.html)

# hou.fps HOM function

Return the number of frames per second.

`fps()` → float

This value is used when converting between frames and time.

|  |  |
| --- | --- |
| See also | - [hou.setFps()](setFps.html) - [hou.frame()](frame.html) - [hou.time()](time.html) |

---

# hou.frame()

_Kind: unknown_



[hou](index.html)

# hou.frame HOM function

Return the playbar’s current frame. Note that Houdini can be on a
fractional frame if fractional frames are enabled.

`frame(full_precision=False)` → `float`

Note that this function is equivalent to Hscript’s `$FF` variable. If you
want hscript’s `$F` variable, use [hou.intFrame()](intFrame.html "Return the playbar’s current frame, rounded to the nearest integer."), which rounds the frame
to the nearest integer.

To enable fractional frames, turn off the **Integer Frame Values** in the
**Global Animation Options** dialog.

This function rounds its output to 6 digits after the decimal point, just like
Hscript’s `$FF` variable does. To disable this rounding, pass `True` for the
‹full\_precision› parameter. Note, though, that because a Python float may not
be able to precisely represent a floating point value, and because Python does
not round numbers when it displays them, the frame number might end with
9999999999999 or 0000000000001 when you print it to the Python shell. When you
convert the number to a string, though, Python will round the value.

```
>>> 2.759
2.7589999999999999
>>> 2.757
2.7570000000000001
>>> str(2.759)
'2.759'
```

If Houdini is on a fractional frame and you
do not want the rounded value, use `hou.timeToFrame(hou.time())`.

```
>>> hou.setFrame(13.193)
>>> hou.frame()
13.193
>>> hou.timeToFrame(hou.time())
13.192999839782715
>>> hou.setFrame(2.759)
>>> hou.frame()
2.7589999999999999
>>> int(hou.frame())
2
>>> hou.intFrame()
3
```

|  |  |
| --- | --- |
| See also | - [hou.intFrame()](intFrame.html) - [hou.setFrame()](setFrame.html) - [hou.time()](time.html) - [hou.fps()](fps.html) |

---

# hou.frameToTime()

_Kind: unknown_



[hou](index.html)

# hou.frameToTime HOM function

Convert from a given frame value to a time value.

`frameToTime(frame)` → float

Calling this function is the same as evaluating `(frame - 1.0) /
hou.fps()`. Unlike hou.timeToFrame(), no rounding is performed.

|  |  |
| --- | --- |
| See also | - [hou.fps()](fps.html) - [hou.time()](time.html) - [hou.frame()](frame.html) |

---

# hou.intFrame()

_Kind: unknown_



[hou](index.html)

# hou.intFrame HOM function

Return the playbar’s current frame, rounded to the nearest integer.

`intFrame()` → `int`

Note that this function is equivalent to Hscript’s `$F` variable. If you
want Hscript’s `$FF` variable, use [hou.frame()](frame.html "Return the playbar’s current frame.  Note that Houdini can be on a
fractional frame if fractional frames are enabled.").

Note

Due to floating point rounding, values near the half way point between two integers may round differently (for example 10.5 or 32.5).

|  |  |
| --- | --- |
| See also | - [hou.frame()](frame.html) - [hou.setFrame()](setFrame.html) - [hou.time()](time.html) - [hou.fps()](fps.html) |

---

# hou.playMode

_Kind: unknown_



[hou](index.html)

# hou.playMode module

Enumeration of play modes for the main playbar in Houdini.

## Values 

`hou.playMode.Loop`

Play through the frame range and when reaching the end of the range loop back to the beginning and continue the playback.

`hou.playMode.Once`

Play through the frame range and when reaching the end of the range stop the playback.

`hou.playMode.Zigzag`

Play through the frame range and when reaching the end of the range reverse the playback. When the reverse playback reaches the beginning of the range, then continue playback in the forward direction, etc.

---

# hou.playbar

_Kind: unknown_



[hou](index.html)

# hou.playbar module

The animation playbar module.

## Functions 

`addEventCallback(callback)`

Register a Python callback to be called whenever a playbar event occurs (i.e. frame change, playback stopped).

callback

Any callable Python object that expects two arguments. The first argument is a [hou.playbarEvent](playbarEvent.html "Enumeration of the playbar events that can be handled by callback functions.") enum value and the second argument is a float storing the frame number of when the event took place.

```
def outputPlaybarEvent(event_type, frame):
    print "Playbar event", event_type, "at frame", frame

hou.playbar.addEventCallback(outputPlaybarEvent)
```

Register a Python callback to be called whenever a playbar event occurs (i.e.

`areKeysShown()` → `bool`

Return True if the display of keyframes in the playbar is turned on. Return False otherwise.

Return True if the display of keyframes in the playbar is turned on.

`areTicksShown()` → `bool`

Return True if the display of frame ticks in the playbar is turned on. Return False otherwise.

Return True if the display of frame ticks in the playbar is turned on.

`clearEventCallbacks()`

Remove all Python callbacks that have been registered with
[hou.playbar.addEventCallback](playbar.html#addEventCallback).

Remove all Python callbacks that have been registered with
hou.playbar.addEventCallback.

`eventCallbacks()` → `tuple` of callback

Return a tuple of all the Python callbacks that have been registered with
[hou.playbar.addEventCallback](playbar.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with
hou.playbar.addEventCallback.

`frameBookmark(bookmark)`

Frames the given bookmark by setting the playback range to the start and end time of that bookmark.

Frames the given bookmark by setting the playback range to the start and end time of that bookmark.

`frameIncrement()` → `float`

Return the frame increment step size.

Return the frame increment step size.

`frameRange()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a 2-tuple containing the start and end frame of the global time range.

Return a 2-tuple containing the start and end frame of the global time range.

`isAudioShown()` → `bool`

Return True if the display of audio in the playbar is turned on. Return False otherwise.

Return True if the display of audio in the playbar is turned on.

`isRangeSliderShown()` → `bool`

Return True if the display of the range slider in the playbar is turned on. Return False otherwise.

Return True if the display of the range slider in the playbar is turned on.

`isPlaying()` → `bool`

Return True if the playbar is playing. Return False otherwise.

Return True if the playbar is playing.

`isRangeRestricted()` → `bool`

Return true if playback is restricted to within the playbar’s start frame and end frame.

Return true if playback is restricted to within the playbar’s start frame and end frame.

`isRealTime()` → `bool`

Return True if realtime playback is turned on. Return False otherwise.

Return True if realtime playback is turned on.

`isRealTimeSkipping()` → `bool`

Return True if realtime playback skipping is turned on. Return False otherwise.

Return True if realtime playback skipping is turned on.

`jumpToNextKeyframe()`

Sets the frame to the time of the next scoped keyframe.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Sets the frame to the time of the next scoped keyframe.

`jumpToPreviousKeyframe()`

Sets the frame to the time of the previous scoped keyframe.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Sets the frame to the time of the previous scoped keyframe.

`moveToBottom()`

Move the playbar to the bottom of the desktop.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the user interface is not available.

Move the playbar to the bottom of the desktop.

`moveToPane(pane)`

Move the playbar to the bottom of the specified pane.

Raises [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.") if `pane` does not point to a valid pane.
Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the user interface is not available.

Move the playbar to the bottom of the specified pane.

`play()`

Play in the forward direction.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Play in the forward direction.

`playbackRange()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a 2-tuple containing the start and end frame of the playback range.

Return a 2-tuple containing the start and end frame of the playback range.

`playMode()` → [hou.playMode](playMode.html "Enumeration of play modes for the main playbar in Houdini.")

Return the playbar’s play mode.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Return the playbar’s play mode.

`realTimeFactor()` → `float`

Return the multiplier factor used when playing with realtime playback turned on.

Return the multiplier factor used when playing with realtime playback turned on.

`removeEventCallback(callback)`

Remove a Python callback that was previously registered with
[hou.playbar.addEventCallback](playbar.html#addEventCallback). See [hou.playbar.addEventCallback](playbar.html#addEventCallback)
for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback was not previously
registered.

Remove a Python callback that was previously registered with
hou.playbar.addEventCallback.

`reverse()`

Play in the reverse direction.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Play in the reverse direction.

`selectedKeyframes()` → dictionary of ([/hom/hou/hou.Parm.html](hou.Parm.html), tuple of [hou.BaseKeyframe](BaseKeyframe.html "Abstract base class for all keyframe class.")) pairs

Returns a dictionary of (hou.Parm, keyframes) which are currently selected
in the playbar.
TIP: Here is an example of how to scale the selected key values by 2:

```
keyframes = hou.playbar.selectedKeyframes()
for parm in keyframes.keys():
    for key in keyframes[parm]:
        key.setValue(2 * key.value())
        parm.setKeyframe(key)
```

Returns a dictionary of (hou.Parm, keyframes) which are currently selected
in the playbar.

`selectionRange()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") or None

This function exists for backwards compatibility.

Returns a 2-tuple containing the start and end frame of the selection range.
If there are multiple selections, the returned 2-tuple contains the start and end frame of the selection that occurs first on the playbar.
If there is no selection, then None is returned.

This function exists for backwards compatibility.

`selectionRanges()` → tuple of [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Returns a list of 2-tuples containing the start and end frame of each selection range.

Returns a list of 2-tuples containing the start and end frame of each selection range.

`setFrameIncrement(increment)`

Set the frame increment step size. This value is ignored when playing with realtime playback turned on.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Set the frame increment step size.

`setFrameRange(start, end)`

Set the global time range using frame numbers.

Set the global time range using frame numbers.

`setPlaybackRange(start, end)`

Set the playback range.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Set the playback range.

`setPlayMode(mode)`

Set the play mode to one of the following:

- hou.playMode.Loop - Loop to the start of the range when the playback slider reaches the end of the range.
- hou.playMode.Once - Stop playback when the slider reaches the end of the range.
- hou.playMode.Zigzag - Play in the forward direction until reaching the end of the playback range, then play in the reverse direction.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Set the play mode to one of the following:
hou.playMode.Loop - Loop to the start of the range when the playback slider reaches the end of the range.

`setRealTime(on)`

Turn realtime playback either on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn realtime playback either on or off.

`setRealTimeFactor(factor)`

Set the realtime playback multiplier. A multiplier value of less than 1 slows down the playback. A multiplier value of greater than 1 speeds up the playback. A multiplier value equal to 1 maintains realtime playback. The multiplier has no effect if realtime playback is turned off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Set the realtime playback multiplier.

`setRealTimeSkipping(on)`

Turn realtime playback skipping either on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn realtime playback skipping either on or off.

`setRestrictRange(on)`

Turn restriction on the playback range on or off. When the restriction is turned on, playback will remain with the start and end frames of the playback range.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn restriction on the playback range on or off.

`setTimeRange(start, end)`

Set the global time range using time in seconds.

Set the global time range using time in seconds.

`setUseIntegerFrames(on)`

Turn integer frame values on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn integer frame values on or off.

`showAudio(on)`

Turn display of audio on the playbar on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn display of audio on the playbar on or off.

`showKeys(on)`

Turn display of keyframes on the playbar on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn display of keyframes on the playbar on or off.

`showRangeSlider(on)`

Turn display of the range slider on the playbar on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn display of the range slider on the playbar on or off.

`showTicks(on)`

Turn display of the frame ticks on the playbar on or off.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Turn display of the frame ticks on the playbar on or off.

`stop()`

Stop playing.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the playbar is not available.

Stop playing.

`timelineRange()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a 2-tuple containing the start and end frames of the global frame range.

Return a 2-tuple containing the start and end frames of the global frame range.

`timeRange()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a 2-tuple containing the start and end times of the global time range.

Return a 2-tuple containing the start and end times of the global time range.

`usesIntegerFrames()` → `bool`

Return True if playback uses integer frame values. Return False otherwise.

Return True if playback uses integer frame values.

`channelList()` → [hou.ChannelList](ChannelList.html "A copy of a list of channels from Channel List or Animation Editor.")

Return a copy of the current channel list.

Return a copy of the current channel list.

`setChannelList([Hom:hou.ChannelList])`

Set the current channel list.

Set the current channel list.

`channelListFromSelection()` → [hou.ChannelList](ChannelList.html "A copy of a list of channels from Channel List or Animation Editor.")

Return a channel list from the selected nodes. This relies on the auto-add
to channel list flags.

Return a channel list from the selected nodes.

`channelListFromNodes(self,nodes)` → [hou.ChannelList](ChannelList.html "A copy of a list of channels from Channel List or Animation Editor.")

Return a channel list from the a list of nodes. This relies on the auto-add
to channel list flags.

Return a channel list from the a list of nodes.

`channelListFromParmTuples(self,parms)` → [hou.ChannelList](ChannelList.html "A copy of a list of channels from Channel List or Animation Editor.")

Return a channel list from the a list of parameter tuples. This relies on the auto-add
to channel list flags.

Return a channel list from the a list of parameter tuples.

`channelListFromParms(self,parms)` → [hou.ChannelList](ChannelList.html "A copy of a list of channels from Channel List or Animation Editor.")

Return a channel list from the a list of parameters. This relies on the auto-add
to channel list flags.

Return a channel list from the a list of parameters.

`isAnimBarShown()` → `bool`

Return whether or not the Animation Toolbar is currently displayed.

Return whether or not the Animation Toolbar is currently displayed.

`showAnimBar(show: bool)`

Shows or hides the Animation Toolbar.

Shows or hides the Animation Toolbar.

`animBar()`: → [hou.AnimBar](AnimBar.html "The animation toolbar lives above the playbar or at the bottom of the
animation editor, and consists of simple slider tools for easily manipulating animation curves.")

Return a [hou.AnimBar](AnimBar.html "The animation toolbar lives above the playbar or at the bottom of the
animation editor, and consists of simple slider tools for easily manipulating animation curves."), which provides control over the playbar’s
Animation Toolbar.

Return a hou.AnimBar, which provides control over the playbar’s
Animation Toolbar.

---

# hou.playbarEvent

_Kind: unknown_



[hou](index.html)

# hou.playbarEvent module

Enumeration of the playbar events that can be handled by callback functions.

See [hou.playbar.addEventCallback](playbar.html#addEventCallback).

## Values 

`hou.playbarEvent.Started`

This event is triggered when the playbar has started playback either in the forward or reverse direction.

`hou.playbarEvent.Stopped`

This event is triggered when running playback has stopped.

`hou.playbarEvent.FrameChanged`

This event is triggered when the playbar has changed to another frame and after the scene has been cooked for the new frame.

`hou.playbarEvent.GlobalFrameRangeChanged`

This event is triggered when the global frame range changes.

`hou.playbarEvent.PlaybackFrameRangeChanged`

This event is triggered when the playback range changes.

`hou.playbarEvent.ChannelListChanged`

This event is triggered when channels are added or removed from the Channel List.

---

# hou.setFps()

_Kind: unknown_



[hou](index.html)

# hou.setFps HOM function

Set the number of frames per second.

`setFps(fps, modify_frame_count = True, preserve_keyframes = False, preserve_frame_start = False)`

`fps`

Number of frames per second

`modify_frame_count`

Whether or not to adjust the number of frames to preserve the total time duration of the playback range.

`preserve_keyframes`

If true, keeps all keys on their current frames. Note that this will modify the speed of the animation.

`preserve_frame_start`

If true, adjusts the starting time of the playback in order to preserve the starting frame.
The ending frame will also be preserved if modify\_frame\_count is False.

|  |  |
| --- | --- |
| See also | - [hou.fps()](fps.html) |

---

# hou.setFrame()

_Kind: unknown_



[hou](index.html)

# hou.setFrame HOM function

Set the playbar’s current frame. Note that the frame may be a
fractional value.

`setFrame(frame)`

|  |  |
| --- | --- |
| See also | - [hou.time()](time.html) - [hou.setFrame()](setFrame.html) |

---

# hou.setTime()

_Kind: unknown_



[hou](index.html)

# hou.setTime HOM function

Set the playbar’s time.

`setTime(time)`

|  |  |
| --- | --- |
| See also | - [hou.time()](time.html) - [hou.setFrame()](setFrame.html) |

---

# hou.time()

_Kind: unknown_



[hou](index.html)

# hou.time HOM function

Return the playbar’s current time, in seconds of playback.

`time()` → float

Note that the time at frame 1 is 0s.

|  |  |
| --- | --- |
| See also | - [hou.setTime()](setTime.html) - [hou.frame()](frame.html) - [hou.fps()](fps.html) |

---

# hou.timeToFrame()

_Kind: unknown_



[hou](index.html)

# hou.timeToFrame HOM function

Convert from a given time value to a frame value, rounding the result
to a integer if it is close to an integer.

`timeToFrame(time, full_precision=False)` → float

Calling this function is equivalent to evaluating `time * hou.fps() + 1.0`.
When ‹full\_precision› is `False`, the result is rounded to 6 digits after the
decimal point.

|  |  |
| --- | --- |
| See also | - [hou.fps()](fps.html) - [hou.frame()](frame.html) - [hou.time()](time.html) |

---
