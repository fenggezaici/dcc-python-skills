# Performance

# hou.PerfMonEvent

_Kind: unknown_



[hou](index.html)

# hou.PerfMonEvent class

Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.

Note that all methods in this class may raise an [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception if the event was not actually recorded in the Performance Monitor. This can happen if [hou.perfMon.startEvent](perfMon.html#startEvent) or [hou.perfMon.startCookEvent](perfMon.html#startCookEvent) was called when the Performance Monitor was not recording.

Note

HOM performance monitor submodules, classes and methods report time and
memory statistics in milliseconds and bytes respectively.

Note

The stopTime(), memory() and time() methods have been removed. Memory and
time values are now returned by the stop() method.

## Methods 

`id()` → `int`

Return the event’s unique identifier which is used internally by the performance monitor.

This method is deprecated.

Return the event’s unique identifier which is used internally by the performance monitor.

`isAutoNestEnabled()` → `bool`

Return True if the event will automatically 'nest' other events that are started and stopped while this event is running. When the event is stopped, it will decrement the times and memory of its nested events from its total time and memory. That way, the event’s total time and memory will reflect the work performed in the event itself and not in any of its nested events.

Return True if the event will automatically 'nest' other events that are started and stopped while this event is running.

`isRunning()` → `bool`

Return true if the event is running, that is, if the event has
been started but not stopped.

Return true if the event is running, that is, if the event has
been started but not stopped.

`isTiming()` → `bool`

This method is deprecated in favor of `isRunning`.

This method is deprecated in favor of isRunning.

`name()` → `str`

Return the event name.

This method is deprecated.

Return the event name.

`object()` → `str`

Return the object that the event applies to. Return None if the event is not associated with an object.

Return the object that the event applies to.

`startTime()` → `float`

Return the start time of the event in milliseconds since the epoch date.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the event does not contain any time data. This can happen if the event was started when the Performance Monitor was not recording any time statistics.

Return the start time of the event in milliseconds since the epoch date.

`stop()`

Stop the event timer and return a 2-tuple, (<time>, <memory>), containing
the event’s elapsed time and memory growth.

The elapsed time is the number of milliseconds that the event was timing
for. The memory growth is the increase in memory usage by Houdini (in
bytes) from when the event started and when it stopped.

If the event was not recording memory, then the returned memory value is
0.0. Likewise, if the event was not recording time, then the returned time
value is 0.0.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the event is already stopped.

Stop the event timer and return a 2-tuple, (, ), containing
the event’s elapsed time and memory growth.

|  |  |
| --- | --- |
| See also | - [hou.perfMon](perfMon.html) - [hou.PerfMonProfile](PerfMonProfile.html) - [hou.PerfMonRecordOptions](PerfMonRecordOptions.html) - [Performance monitor pane](../../ref/panes/perfmon.html) |

---

# hou.PerfMonProfile

_Kind: unknown_



[hou](index.html)

# hou.PerfMonProfile class

Represents a performance monitor profile.

Note

HOM performance monitor submodules, classes and methods report time and
memory statistics in milliseconds and bytes respectively.

## Methods 

`cancel()`

Stop the profile from recording timed events and remove it from the performance monitor.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is not active, that is, the profile is neither recording nor paused.

Stop the profile from recording timed events and remove it from the performance monitor.

`exportAsCSV(file_path)`

Export the profile statistics to disk using a comma-separated (CSV) format. The exported .csv file can be loaded into a spreadsheet application such as Microsoft Excel and used to generate graphs.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is still active or if the .csv file could not be written to disk (i.e. permission problems).

Export the profile statistics to disk using a comma-separated (CSV) format.

`id()` → `int`

Return the profile’s unique identifier which is used internally by the performance monitor.

Return the profile’s unique identifier which is used internally by the performance monitor.

`isActive()` → `bool`

Return True if the profile is either recording events or is paused.

Return True if the profile is either recording events or is paused.

`isRecordingCookStats()` → `bool`

Return True if the profile is recording cook events and statistics.

Return True if the profile is recording cook events and statistics.

`isRecordingPDGCookStats()` → `bool`

Return True if the profile is recording PDG node cook events and statistics.

Return True if the profile is recording PDG node cook events and statistics.

`isRecordingDrawStats()` → `bool`

Return True if the profile is recording draw events and statistics.

Return True if the profile is recording draw events and statistics.

`isRecordingErrors()` → `bool`

Return True if the profile is recording errors.

Return True if the profile is recording errors.

`isRecordingFrameStats()` → `bool`

Return True if the profile is recording frame events and statistics.

Return True if the profile is recording frame events and statistics.

`isRecordingGPUDrawStats()` → `bool`

Return True if the profile is recording GPU draw events and statistics.

Return True if the profile is recording GPU draw events and statistics.

`isRecordingRenderStats()` → `bool`

Return True if the profile is recording statistics related to rendering.

Return True if the profile is recording statistics related to rendering.

`isRecordingScriptStats()` → `bool`

Return True if the profile is recording script events and statistics.

Return True if the profile is recording script events and statistics.

`isRecordingSolveStats()` → `bool`

Return True if the profile is recording simulation solver events and statistics.

Return True if the profile is recording simulation solver events and statistics.

`isRecordingThreadStats()` → `bool`

Return True if the profile is recording thread statistics.

Return True if the profile is recording thread statistics.

`isRecordingViewportStats()` → `bool`

Return True if the profile is recording viewport events and statistics.

Return True if the profile is recording viewport events and statistics.

`isPaused()` → `bool`

Return True if the profile is paused from recording.

Return True if the profile is paused from recording.

`pause()`

Pause the profile from recording events and statistics.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is stopped or already paused.

Pause the profile from recording events and statistics.

`resume()`

Unpause the profile so that it can record events and statistics.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is stopped or is already recording (i.e. not paused).

Unpause the profile so that it can record events and statistics.

`save(file_path)`

This method is deprecated in favor of [hou.perfMon.saveProfile](perfMon.html#saveProfile).

This method is deprecated in favor of hou.perfMon.saveProfile.

`stats()`

Return the profile statistics in JSON format.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is still active and has not generated any statistics.

Return the profile statistics in JSON format.

`stop()`

Stop the profile from recording and generate statistics for the events that it has already recorded.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is not active.

Stop the profile from recording and generate statistics for the events that it has already recorded.

`title()` → `str`

Return the profile title.

Return the profile title.

|  |  |
| --- | --- |
| See also | - [hou.perfMon](perfMon.html) - [hou.PerfMonEvent](PerfMonEvent.html) - [hou.PerfMonRecordOptions](PerfMonRecordOptions.html) - [Performance monitor pane](../../ref/panes/perfmon.html) |

---

# hou.PerfMonRecordOptions

_Kind: unknown_



[hou](index.html)

# hou.PerfMonRecordOptions class

Represents the set of options used by the Performance Monitor and specifies the type of statistics to be recorded in a profile.

## Methods 

`recordCookStats()` → `bool`

Return True if cook statistics should be recorded.

Return True if cook statistics should be recorded.

`recordPDGCookStats()` → `bool`

Return True if PDG node and work item cook statistics should be recorded.

Return True if PDG node and work item cook statistics should be recorded.

`recordDrawStats()` → `bool`

Return True if node draw statistics should be recorded.

Return True if node draw statistics should be recorded.

`recordErrors()` → `bool`

Return True if warnings and errors should be recorded.

Return True if warnings and errors should be recorded.

`recordFrameStats()` → `bool`

Return True if frame statistics should be recorded.

Return True if frame statistics should be recorded.

`recordGPUDrawStats()` → `bool`

Return True if node GPU draw statistics should be recorded.

Return True if node GPU draw statistics should be recorded.

`recordMemoryStats()` → `bool`

Return True if memory statistics should be recorded.

Return True if memory statistics should be recorded.

`recordPaneStats()` → `bool`

Return True if non-viewport pane statistics should be recorded.

Return True if non-viewport pane statistics should be recorded.

`recordRenderStats()` → `bool`

Return True if Mantra render statistics should be recorded.

Return True if Mantra render statistics should be recorded.

`recordScriptStats()` → `bool`

Return True if hscript and Python script statistics should be recorded.

Return True if hscript and Python script statistics should be recorded.

`recordSolveStats()` → `bool`

Return True if DOP solver statistics should be recorded.

Return True if DOP solver statistics should be recorded.

`recordThreadStats()` → `bool`

Return True if thread statistics should be recorded.

Return True if thread statistics should be recorded.

`recordViewportStats()` → `bool`

Return True if viewport statistics should be recorded.

Return True if viewport statistics should be recorded.

`setRecordCookStats(record)`

Turn the recording of cook statistics on or off.

Turn the recording of cook statistics on or off.

`setRecordPDGCookStats(record)`

Turn the recording of PDG node cook statistics on or off.

Turn the recording of PDG node cook statistics on or off.

`setRecordDrawStats(record)`

Turn the recording of node draw statistics on or off.

Turn the recording of node draw statistics on or off.

`setRecordErrors(record)`

Turn the recording of warnings and errors on or off.

Turn the recording of warnings and errors on or off.

`setRecordFrameStats(record)`

Turn the recording of frame statistics on or off.

Turn the recording of frame statistics on or off.

`setRecordGPUDrawStats(record)`

Turn the recording of node GPU draw statistics on or off.

Turn the recording of node GPU draw statistics on or off.

`setRecordMemoryStats(record)`

Turn the recording of memory statistics on or off.

Turn the recording of memory statistics on or off.

`setRecordPaneStats(record)`

Turn the recording of non-viewport pane statistics on or off.

Turn the recording of non-viewport pane statistics on or off.

`setRecordRenderStats(record)`

Turn the recording of Mantra render statistics on or off.

Turn the recording of Mantra render statistics on or off.

`setRecordScriptStats(record)`

Turn the recording of hscript and Python statistics on or off.

Turn the recording of hscript and Python statistics on or off.

`setRecordSolveStats(record)`

Turn the recording of DOP solver statistics on or off.

Turn the recording of DOP solver statistics on or off.

`setRecordThreadStats(record)`

Turn the recording of thread statistics on or off.

Turn the recording of thread statistics on or off.

`setRecordViewportStats(record)`

Turn the recording of viewport statistics on or off.

Turn the recording of viewport statistics on or off.

|  |  |
| --- | --- |
| See also | - [hou.perfMon](perfMon.html) - [hou.PerfMonProfile](PerfMonProfile.html) - [Performance monitor pane](../../ref/panes/perfmon.html) |

---

# hou.perfMon

_Kind: unknown_



[hou](index.html)

# hou.perfMon module

Module containing performance monitor related functions.

Note

HOM performance monitor submodules, classes and methods report time and
memory statistics in milliseconds and bytes respectively.

## Functions 

`isRecording()` → `bool`

Return True if the performance monitor is recording Houdini events.

Return True if the performance monitor is recording Houdini events.

`loadProfile(file_path)` → [hou.PerfMonProfile](PerfMonProfile.html "Represents a performance monitor profile.")

Load a profile from disk and return the loaded profile.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `file_path` points to a file that does not exist or is not a valid Houdini performance monitor profile file.

Load a profile from disk and return the loaded profile.

`saveProfile(profile, file_path)`

Save the profile to disk.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the profile is still active or if the file could not be written to disk (i.e. permission problems).

Save the profile to disk.

`activeProfile()` → [hou.PerfMonProfile](PerfMonProfile.html "Represents a performance monitor profile.") or `None`

Return the profile currently visible in the performance monitor pane, or

Return the profile currently visible in the performance monitor pane, or

`None` if no profile is active.

`startCookEvent(description, node)` → [hou.PerfMonEvent](PerfMonEvent.html "Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.")

Create an event that is related to node cooking and start it. When the event is stopped, it will be logged by the performance monitor and added to any profiles that are recording cook or memory statistics.

Use this function to time code blocks and measure memory growth in the Code section of Python operators.

Return the cook event.

`description`

The description of the event that you are timing. For example, this can be a function name or a description of a code block.

`node`

The node that the timed event applies to. This must be a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object. When calling startCookEvent() from within the Code section of a Python operator, set `node` to the current node (i.e. `hou.pwd()`).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `description` is an empty string or if `node` does not exist.

Create an event that is related to node cooking and start it.

`startEvent(description, auto_nest_events=True)` → [hou.PerfMonEvent](PerfMonEvent.html "Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.")

Create a generic event and start it. When the event is stopped, it will be logged by the performance monitor and added to any profiles that are recording script or memory statistics.

Use this function to time and measure memory growth in generic scripts, functions or code blocks.

Return the new event.

`description`

The description of the event that you are starting. For example, this can be a function name or a script name or a description of a code block.

`auto_nest_events`

If set to True, the event will automatically 'nest' other events that are started and stopped while this event is running. When the event is stopped, it will decrement the times and memory of its nested events from its total time and memory. That way, the event’s total time and memory will reflect the work performed in the event itself and not in any of its nested events.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `description` is an empty string.

Create a generic event and start it.

`startProfile(title, options=None)` → [hou.PerfMonProfile](PerfMonProfile.html "Represents a performance monitor profile.")

Create a new profile and start it so that it can record events. When the profile is stopped, it will generate statistics for the events that it recorded.

`options`

A [hou.PerfMonRecordOptions](PerfMonRecordOptions.html "Represents the set of options used by the Performance Monitor and specifies the type of statistics to be recorded in a profile.") object that specifies the types of Houdini events and statistics to record. If None is passed in or if the `options` argument is not specified, then the profile will record all events and statistics.

Create a new profile and start it so that it can record events.

`startPaneEvent(panetype, operation)` → [hou.PerfMonEvent](PerfMonEvent.html "Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.")

Create an event that is related to the operation of a scriped pane and start it. When the event is stopped, it will be logged by the performance monitor and added to any profiles that are recording cook or memory statistics.

Use this function to time code blocks and measure memory growth in the code for python panels.

Return the cook event.

`panetype`

A description of the python panel running this code.

`operation`

The specific operation being timed by this event.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if either `panetype` or `operation` are empty strings.

Create an event that is related to the operation of a scriped pane and start it.

`startTimedCookEvent(description, node)` → [hou.PerfMonEvent](PerfMonEvent.html "Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.")

This method is deprecated in favor of `startCookEvent`.

This method is deprecated in favor of startCookEvent.

`startTimedEvent(description, auto_nest_events=True)` → [hou.PerfMonEvent](PerfMonEvent.html "Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.")

This method is deprecated in favor of `startEvent`.

This method is deprecated in favor of startEvent.

## Example 

Here is a simple example for starting a new profile, recording a couple of timed events and generating statistics for the events:

```
import hou

# Start a new profile.
# The profile automatically starts recording.
profile = hou.perfMon.startProfile("My Profile")

# Start an event.
event = hou.perfMon.startEvent("Code Block 1")

# PERFORM WORK FOR 'Code Block 1' HERE...

# Stop the event.
event.stop()

# Start another event.
another_event = hou.perfMon.startEvent("Code Block 2")

# PERFORM WORK FOR 'Code Block 2' HERE...

# Stop the event.
another_event.stop()

# Stop the profile.
# The profile automatically generates statistics for the recorded events.
# You can now view the profile statistics in the Performance Monitor panetab.
profile.stop()

# Print the profile statistics in JSON format.
print profile.stats()

# Save the profile to disk.
profile.save("myProfile.hperf")
```

|  |  |
| --- | --- |
| See also | - [hou.PerfMonProfile](PerfMonProfile.html) - [hou.PerfMonEvent](PerfMonEvent.html) - [hou.PerfMonRecordOptions](PerfMonRecordOptions.html) - [Performance monitor pane](../../ref/panes/perfmon.html) |

---
