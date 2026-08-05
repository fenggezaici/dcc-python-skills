# Guru level

# hou.RPC

_Kind: unknown_



[Python scripting](index.html)

# RPC

You can control Houdini through HOM scripting from another Python session across the network.

|  |  |
| --- | --- |
| On this page | - [How to](#how-to) - [Notes](#notes) |

## How to 

1. Houdini does not open an RPC port by default. You must start the RPC server in Houdini before you can connect to it from another computer:

   ```
   import hrpyc
   hrpyc.start_server()
   ```

   - By default, it listens on port `18811`. To set the port number, call `hrpyc.start_server(port=‹portnum›)`.
   - The RPC server will run in a separate thread, waiting for RPC calls from other processes. If you want the server to run in the main thread, call `hrpyc.start_server(use_thread=False)`.
2. Then, in a Python session in another process or on another computer (for example, in a Maya Python shell), connect to the RPC server:

   ```
   connection, hou = hrpyc.import_remote_module()
   ```

   `connection` is an object representing the network connection. If this object is deleted or goes out of scope and is garbage collected, the connection will be closed, so you should keep a reference to it as long as you want the connection to stay open.

   `hou` is an object that acts like the `hou` package in Houdini. You use it as if you had imported `hou` into `hython` or a Python shell in Houdini:

   ```
   node = hou.node("/obj/sphere1")
   node.parm("scale").set(2.0)
   ```

Please read the notes below for important information.

## Notes 

- `hrpyc` is a very thin wrapper around the [rpyc library](https://pypi.org/project/rpyc/). It is limited to the capabilities provided by the third-party library.
- The library works by proxying objects and functions. When the remote side calls a function or method, the proxy object sends the request across the network and the Houdini side sends back the result.

  `rpyc` proxy object do *not* support Python operators (the library does not proxy special methods such as `__eq__`). For example, you can’t compare two `hou.OpNode` proxies on the remote side to see if they are the same node, because the proxies do not support the equality operator:

  ```
  # This will fail
  node1 == node2
  ```

  Instead you should rework your code so you compare plain Python results of function/method calls instead of the proxied objects themselves:

  ```
  # This will work
  node1.path() == node2.path()
  ```
- The RPC server **does not do any authentication**. If you want to use RPC, you should ensure your IT setup (for example, a firewall) prevents unauthorized access to the server port.

---

# hou.Extending the network editor

_Kind: unknown_



[Python scripting](index.html)

# Extending the network editor

|  |  |
| --- | --- |
| On this page | - [Event types](#event-types) - [Helper classes](#helper-classes) - [Coordinate spaces](#coordinate-spaces) - [Intercepting events globally](#intercepting-events-globally) - [Intercepting events for an HDA](#intercepting-events-for-an-hda) - [Examples](#examples) |

Almost all user interactions with the network editor are handled by python
code defined in `$HHP`, in a collection of modules
with names that start with `nodegraph`. Every user action and various
application generated events are sent to this python code for processing.

Tip

The `$HHP` environment variable points to the sub-directory in Houdini’s installation containing its Python libraries, `$HFS/houdini/pythonX.Ylibs/`.

The basic organization of the code is that all events are passed to the
current context module (`nodegraph.py` by default), to a function named
`handleEvent()`. It is possible to change the current context by calling
[hou.NetworkEditor.pushEventContext](hou/NetworkEditor.html#pushEventContext). This method is free to do whatever
it wants with the event. The approach used in `nodegraph.py` is to pass this
event to a python coroutine, which uses a yield statement inside a loop to
effectively pause execution of the routine until the next event arrives. The
use of a coroutine in this way allows the code to easily maintain state from
one event to the next without using global variables. The use of the yield
statement also lets the code be written as a simple loop, where the arrival of
each event automatically resumes the code where it left off.

Within the event handling loop in the coroutine, certain special events (like
hitting Escape, or events indicating the user has switched networks) are
handled directly in the loop. User events (like pressing a button on the
mouse) are sent to a function called `createEventHandler`. The purpose of this
function is to identify the start of a user operation (such as connecting two
nodes together, or moving a node), usually (but not necessarily) indicated by
a keyboard event or a mouse button press. When a user operation is started,
this function will return an `EventHandler` object (defined in
`nodegraphbase.py`). Future events are sent directly to this event handler
object’s `handleEvent()` method, which, like `createEventHandler`, also
returns an `EventHandler` object. If the user operation is completed (often
because the user releases the mouse button that started the operation),
`handleEvent` will return `None`, and the next user event will call
`createEventHandler` to look for the start of another user operation. If the
user operation is still ongoing (often indicated by an event like a mouse
drag), this method will return `self`, so that it continues to receive events.
Or in some cases a different `EventHandler` object may be returned, indicating
that the user operation has become more specialized, or morphed into a
different operation. Whatever the reason, this new `EventHandler` will start
receiving events as they come in.

## Event types 

Each event sent to the `handleEvent` function will be one of the event types
defined in the `$HHP/canvaseventtypes.py` module.

`InitializationEvent`

Sent once to each network editor when it is first created in the Houdini
interface.

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event. `initialization` is the only value that
appears in this class.

`ContextEvent`

Sent when the network editor changes to a different network
location (such as moving from `/obj` to `/obj/geo1`).

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event. `context` is the only value that
appears in this class.

`oldcontext`

A string containing the full path to the previous network.

`context`

A string containing the full path to the new network.

`ContextClearEvent`

Sent when the user clears the currently loaded hip file
either by starting a new file or loading a different hip file. Gives the
network editor a chance to clear any data that is specific to the hip file.

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event. `contextclear` is the only value that
appears in this class.

`context`

A string containing the full path to the current network.

`MouseEvent`

Sent when the user moves the mouse, presses or releases a mouse
button, moves the scroll wheel, or double clicks a mouse button.

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event.

`mouseenter`

The mouse cursor entered the network editor pane.

`mousemove`

The mouse cursor moved within the network editor pane.

`mouseexit`

The mouse cursor left the network editor pane.

`mousedown`

A mouse button was pressed.

`mousedrag`

The mouse cursor moved while the button is still pressed.

`mouseup`

The mouse button was released.

`doubleclick`

The mouse button was double clicked. This event will always follow
a mouse down, mouse up, and another mouse down event. A second
mouse up event will follow when the mouse button is released the
second time.

`mousewheel`

The mouse wheel was turned.

`mousepos`

A [hou.Vector2](hou/Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") object holding the current position of the mouse
cursor in screen coordinates.

`mousestartpos`

If a mouse button is currently pressed, this is a [hou.Vector2](hou/Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
object holding the position of the mouse when the mouse button was
pressed.

`mousestate`

A `MouseState` object indicating the current state of the mouse
buttons.

`dragging`

A `bool` value which will be `True` if a mouse button is pressed, and
with the button pressed the mouse has moved far enough that the user
can be assumed to be performing a drag operation. This value should
remain `False` if the user presses a mouse button, and accidentally
moves the mouse by a few pixels (a common problem with tablet input).

`modifierstate`

A `ModifierState` object indicating the current state of the keyboard
modifier keys.

`located`

A `NetworkComponent` object that describes the user interface gadget
under the mouse.

`selected`

If a mouse button is currently pressed, this is a `NetworkComponent`
object that describes the user interface gadget under the mouse when
the mouse button was pressed.

`wheelvalue`

An integer that will be zero unless this is a `mousewheel` event, in
which case this value will indicate the magnitude and direction of the
mouse wheel movement.

`time`

Returns the window system’s timestamp for this event.
The timestamp is in seconds since some arbitrary point in time such as
the time when the system started.

`KeyboardEvent`

Sent when the user hits a key on the keyboard. It is also
possible to register certain keys to generate separate key up and key down
events instead of key hit events, which is necessary to implement volatile
states.

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event.

`keyhit`

A key has been pressed on the keyboard. If the key is held down
long enough, a series of key hit events may be generated based on
your configured key repeat rate.

`menukeyhit`

A menu item was selected, where the menu item has an
associated hotkey symbol (even if no hotkey is assigned). This is
how the network editor handles events from the menu at the top of
the pane.

`parentkeyhit`

A special case of hitting a key or a menu item on the
network editor pane when the pane is in List Mode. This means the
network itself is not visible, but the key is still given the
chance to be processed by the network editor code.

`keydown`

A key registered as a volatile key using
[hou.NetworkEditor.setVolatileKeys](hou/NetworkEditor.html#setVolatileKeys) has been pressed.

`keyup`

A key registered as a volatile key using
[hou.NetworkEditor.setVolatileKeys](hou/NetworkEditor.html#setVolatileKeys) has been released.

`key`

A string indicating the key that was pressed. This string may be a
description of the key itself (`Shift+H` or `Ctrl+T`) if the event is
generated by pressing an actual key on the keyboard. It may instead be
a hotkey symbol (`h.pane.wsheet.jump`) if this event was generated by
selecting a menu item. The `nodegraphdisplay.setKeyPrompt()` function
is useful for testing keys against hotkey symbols (as well as prompting
the user with text at the bottom of the pane indicating what key was
hit).

`rawkey`

A string indicating the raw key that was pressed. This string will be a
description of the key itself (`Shift+H` or `Ctrl+T`) if the event is
generated by pressing an actual key on the keyboard. Otherwise it will
be the empty string.

In the future `key` may well be a hotkey symbol even when the event is
generated by pressing an actual key on the keyboard. This string will
continue to be the description of the actual key itself.

`modifierstate`

A `ModifierState` object indicating the current state of the keyboard
modifier keys.

`located`

A `NetworkComponent` object that describes the user interface gadget
under the mouse when the key is pressed.

`mousepos`

A [hou.Vector2](hou/Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") object holding the current position of the mouse
cursor in screen coordinates.

`mousestate`

A `MouseState` object indicating the current state of the mouse
buttons.

`time`

Returns the window system’s timestamp for this event.
The timestamp is in seconds since some arbitrary point in time such as
the time when the system started.

`TimerEvent`

Sent when the time interval elapses following a call to
[hou.NetworkEditor.scheduleTimerEvent](hou/NetworkEditor.html#scheduleTimerEvent).

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event. `timer` is the only value that
appears in this class.

`timerid`

The unique integer identifier for the timer returned by the
[hou.NetworkEditor.scheduleTimerEvent](hou/NetworkEditor.html#scheduleTimerEvent) call that started the timer.

`ValueEvent`

Sent when the user finishes editing an input field brought up
in the network editor through a call to
[hou.NetworkEditor.openNameEditor](hou/NetworkEditor.html#openNameEditor),
[hou.NetworkEditor.openCommentEditor](hou/NetworkEditor.html#openCommentEditor), or
[hou.NetworkEditor.openNoteEditor](hou/NetworkEditor.html#openNoteEditor).

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event. `editvalue` is the only value that
appears in this class.

`valueid`

The unique integer identifier for the input field returned by the
call that opened it.

`value`

The final string value in the input field.

`ModalUIEvent`

Sent when a Houdini UI gadget (generally the Tab menu) is
opened or closed over the network editor.

`editor`

The [hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") receiving the event.

`eventtype`

A string describing the event.

`startmodalui`

The menu has just opened.

`endmodalui`

The menu has closed.

`interfacename`

The name of the interface gadget that is opened or closed. Currently
the only value will be `TabMenu`.

## Helper classes 

Several of the events defined above make use of helper classes for describing
interface components under the mouse, or the current state of mouse buttons.
These classes are also defined in
`$HHP/canvaseventtypes.py`.

`MouseState`

Describes the state of all mouse buttons.

`lmb`

A `bool` value set to `True` if the left mouse button is pressed.

`mmb`

A `bool` value set to `True` if the middle mouse button is pressed.

`rmb`

A `bool` value set to `True` if the right mouse button is pressed.

`ModifierState`

Describes the state of all modifier keys on the keyboard.

`alt`

A `bool` value set to `True` if one of the `Alt` keys is pressed.

`ctrl`

A `bool` value set to `True` if one of the `Ctrl` keys is pressed.

`shift`

A `bool` value set to `True` if one of the `Shift` keys is pressed.

`NetworkComponent`

Describes a UI element that appears in the network editor pane.

`item`

The [hou.NetworkItem](hou/NetworkItem.html "The base class for all visible elements within a network.") of which the UI element is a part. This may
be a [hou.Node](hou/Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)"), [hou.NodeConnection](hou/NodeConnection.html "Represents a connection (wire) between two Nodes."), or any other
[hou.NetworkItem](hou/NetworkItem.html "The base class for all visible elements within a network.") subclass.

`name`

A string describing the specific UI element. The available values
depend on the type of object in the `item` field.

`index`

An integer that further refines the UI element. For example, if the
`item` is a [hou.Node](hou/Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)"), and the `name` is `input` (indicating an
input connector), the `index` will indicate which input connector.

## Coordinate spaces 

There are two coordinates systems used by the network editor. One is the
“network” coordinates. This is the native coordinate system of a network. In
this system, node tiles are generally about one unit wide.
[hou.Node.position](hou/Node.html#position) returns the location of the lower left corner of the
node in network coordinates.

The other coordinate system is the screen coordinate system. In this system,
`(0, 0)` is the lower left corner of the network editor pane, and one unit is
one pixel.

Almost all methods and data that don’t have “screen” or “mouse” in their name
are expressed in network coordinates. And there are methods on
[hou.NetworkEditor](hou/NetworkEditor.html "Represents a Network Editor panetab.") to translate from one to the other. So
[hou.NetworkEditor.posToScreen](hou/NetworkEditor.html#posToScreen) converts a position in network coordinates
into the equivalent position in screen coordinates.
[hou.NetworkEditor.visibleBounds](hou/NetworkEditor.html#visibleBounds) returns the visible area of the network
editor in network coordinates, and [hou.NetworkEditor.screenBounds](hou/NetworkEditor.html#screenBounds)
returns the bounds in screen coordinates. When you pan around the network
editor, your screen bounds are unchanged, but your visible bounds will change.

## Intercepting events globally 

The first opportunity for customizing the behavior of the network editor is
provided by the `createEventHandler` function. Before even looking at the
event, the event will be sent to `nodegraphhooks.createEventHandler()`. The
default implementation of this function returns a value indicating that the
events should be processed normally. However you can create a new
`nodegraphhooks` module in your python path such that it is found before the
one in `$HHP`. In most environments, `$HOUDINI_USER_PREF_DIR/pythonX.Ylibs`
will work. You then have the opportunity to
intercept any event, as long as there is no user operation in progress (if an
`EventHandler` is already active, you do not have the chance to intercept those
events).

This function is passed an event object, and a `pending_actions` parameter
which can generally be ignored. It must return a tuple consisting of a
`EventHandler` object or `None`, followed by a `bool` value indicating whether
the event was handled. In the case of events like keyboard key presses, where
the user operation is completed by the single event, you will return `(None,True)` to indicate that there is no `EventHandler` set up, but that further processing of the event should not occur.

In addition to custom handling of hotkeys, another common use for hooking
would be to modify the behavior of certain operations (such as dragging nodes
with certain modifier keys to do something other than simply moving the
nodes). In this case you want most of the node behaviors to remain intact, but
you want to customize the user operation under certain circumstances. The best
way to accomplish this is by creating a subclass of one of the many
`EventHandler` subclasses that already exist in the network editor control
modules. Within the `handleEvent` method of the subclass, most events can
defer to the base class, but specific events can be intercepted to change the
behavior as desired.

## Intercepting events for an HDA 

You may also define a `createEventHandler` function inside the `PythonModule`
of an HDA. This function takes the same parameters and returns the same values
as the global hook function, but is only called when the event from the user
is a mouse event on some part of a node tile for an instance of your HDA. This
allows you to provide specialized behaviors when interacting with your HDA
(such as customizing the double click event to dive to a specific location
within the node). Because the `PythonModule` is part of the HDA definition,
these custom behaviors will show up anywhere that you install the HDA without
having to modify the global hook function.

## Examples 

The following code will modify the behavior of the hotkey for diving into a
node so that it dives into the node under the mouse instead of the current
node. This code should be placed in
`$HOUDINI_USER_PREF_DIR/pythonX.Ylibs/nodegraphhooks.py`:

```
import hou
from canvaseventtypes import *
import nodegraphdisplay as display
import nodegraphview as view

def createEventHandler(uievent, pending_actions):
    if isinstance(uievent, KeyboardEvent) and \
       uievent.eventtype == 'keyhit':
        # This is a key hit event. Check for the 'dive in' key.
        editor = uievent.editor
        if display.setKeyPrompt(editor, uievent, 'h.pane.wsheet.jump'):
            # Find the node under the mouse.
            pos = uievent.mousepos
            items = editor.networkItemsInBox(pos, pos, for_select = True)
            for (item, name, index) in items:
                if isinstance(item, hou.Node) and item.isNetwork():
                    view.diveIntoNode(editor, item)
                    break
            # We handled this event, but don't need to return an event handler
            # because this is a one-off event. We don't care what happens next.
            return None, True

    return None, False
```

The following code will intercept the `⌃ Ctrl` + `⇧ Shift` + `H` key to set the network
editor to a fixed zoom level, with the current node positioned under the
mouse. This code should be placed in
`$HOUDINI_USER_PREF_DIR/pythonX.Ylibs/nodegraphhooks.py`:

```
from canvaseventtypes import *

def createEventHandler(uievent, pending_actions):
    if isinstance(uievent, KeyboardEvent) and \
       uievent.eventtype == 'keyhit' and \
       uievent.key == 'Ctrl+Shift+H':
        # Get the current bounds.
        screenbounds = uievent.editor.screenBounds()
        bounds = uievent.editor.visibleBounds()
        # Figure out how much we need to scale the current bounds to get to
        # a zoom level of 100 pixels per network editor unit.
        currentzoom = screenbounds.size().x() / bounds.size().x()
        desiredzoom = 100.0
        scale = currentzoom / desiredzoom

        # Get the current node.
        currentnode = uievent.editor.currentNode()
        if currentnode is not None:
            mousepos = uievent.mousepos
            mousepos = uievent.editor.posFromScreen(mousepos)
            noderect = uievent.editor.itemRect(currentnode)
            # Do the zoom centered at the mouse position.
            zoomcenter = mousepos
            bounds.translate(-zoomcenter)
            bounds.scale((scale, scale))
            bounds.translate(zoomcenter)
            # Move the view so the current node is under the mouse.
            bounds.translate(noderect.center() - mousepos)
            # Set the new bounds.
            uievent.editor.setVisibleBounds(bounds)

        # We handled this event, but don't need to return an event handler
        # because this is a one-off event. We don't care what happens next.
        return None, True

    return None, False
```

The following code demonstrates the creation of an `EventHandler` subclass to
override the behavior of a double click event on a node. Instead of diving
into the node, it does nothing. This is unlikely to be a desirable change as a
global hook, but might be useful as part of a `PythonModule` in a specific
HDA:

```
import hou
import nodegraph
from canvaseventtypes import *

class NoDiveNodeMouseHandler(nodegraph.NodeMouseHandler):
    def handleEvent(self, uievent, pending_actions):
        if isinstance(uievent, MouseEvent) and \
           uievent.eventtype == 'doubleclick':
            return None

        return nodegraph.NodeMouseHandler.handleEvent(
            self, uievent, pending_actions)

def createEventHandler(uievent, pending_actions):
    if isinstance(uievent, MouseEvent) and \
       uievent.eventtype == 'mousedown' and \
       isinstance(uievent.selected.item, hou.Node):
        return NoDiveNodeMouseHandler(uievent), True

    return None, False
```

---

# hou.Extending the hou Module Using C++

_Kind: unknown_



[Python scripting](index.html)

# Extending the hou Module Using C++

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Usage](#usage) - [Compiler Errors and Warnings](#errors_and_warnings) - [Allowed Parameter Types](#parm_types) - [Allowed Return Types](#return_types) - [Returning Strings](#returning_strings) - [Returning Binary Data](#returning_binary_data) - [Custom Return Types](#custom_return_types)    - [Returning Structs With Array Members](#returning_structs_with_array_members)   - [Returning Arrays](#returning_arrays)   - [Nesting Structures and Arrays](#nesting_structures_and_arrays) - [Array Parameters](#array_parameters)    - [Filling Arrays](#filling_arrays)   - [Constructing Arrays From Binary Data](#constructing_arrays_from_binary_data)   - [Modifying Arrays](#modifying_arrays)   - [Arrays of Structures](#arrays_of_structures) - [Python SOPs](#python_sops) - [Extending [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") Classes](#extending_hou_classes) - [Python COPs](#python_cops) - [Raising Exceptions](#raising_exceptions) - [Returning hou Objects](#returning_hou_objects) - [Distributing Your Compiled Library](#distributing) - [Storing your Code Outside a Digital Asset](#external_source) - [Fixing Crashes](#external_source) |

## Overview 

Houdini provides a module named `inlinecpp` that lets you write functions in
C++ that are accessible from Python. Your C++ source code appears inline in
your Python source code, and is automatically compiled into a library for you.
This library is automatically loaded, and has the benefits that the code won’t
be compiled when the library already exists, and the library won’t be reloaded
when it’s already loaded.

The `inlinecpp` module provides easy access to the C++ HDK (Houdini Development
Kit) from Python with only a minimal amount of code. Consider this example
that allows you to call `UT_String`'s `multiMatch` method from Python:

```
>>> import inlinecpp
>>> mymodule = inlinecpp.createLibrary(
...     name="cpp_string_library",
...     includes="#include <UT/UT_String.h>",
...     function_sources=[
... """
... bool matchesPattern(const char *str, const char *pattern)
... {
...     return UT_String(str).multiMatch(pattern);
... }
... """])
...
>>> string = "one"
>>> for pattern in "o*", "x*", "^o*":
...     print repr(string), "matches", repr(pattern), ":",
...     print mymodule.matchesPattern(string, pattern)
...
'one' matches 'o*' : True
'one' matches 'x*' : False
'one' matches '^o*' : False
```

This module also allows you to convert between Python objects in the [hou](hou.html)
module and the corresponding C++ HDK objects, giving you access to methods
available in the HDK but not in [hou](hou.html). In this example, a
[hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object is automatically converted to `const GU_Detail *`:

```
>>> geomodule = inlinecpp.createLibrary("cpp_geo_methods",
...     includes="#include <GU/GU_Detail.h>",
...     function_sources=["""
... int numPoints(const GU_Detail *gdp)
... { return gdp->getNumPoints(); }"""])
...
>>> geo = hou.node("/obj").createNode("geo").displayNode().geometry()
>>> geomodule.numPoints(geo)
80
```

This module also lets you extend [hou](hou.html) classes using C++:

```
>>> inlinecpp.extendClass(hou.Geometry, "cpp_geo_methods", function_sources=["""
... int numPoints(const GU_Detail *gdp)
... { return gdp->getNumPoints(); }"""])
...
>>> geo = hou.node("/obj").createNode("geo").displayNode().geometry()
>>> geo.numPoints()
80
```

Tip

Be careful extending the [hou](hou.html) classes, since users of your extensions
may not differentiate between methods provided by Houdini and methods
provided by your extensions, and may be confused when using Houdini without
your extensions. You may want to name the methods you add with a common
prefix to make it clear they are extensions.

## Usage 

The following functions are available in the `inlinecpp` module:

```
createLibrary(name, includes="", function_sources=(), debug=False,
              catch_crashes=None, acquire_hom_lock=False, structs=(),
              include_dirs=(), link_dirs=(), link_libs=())
```

This returns a module-like object.

Create a library of C++ functions from C++ source, returning it if
it’s already loaded, compiling it only if it hasn’t already been compiled.

`name`

A unique name used to build the shared object file’s name. Be careful
not to reuse the same name, or inlinecpp will delete the library when
it encounters Python code that creates another library with the same name,
leading to wasted time because of unnecessary recompilations.

`includes`

A string containing #include lines to go before your functions. You
can also put helper functions in this string that can be called from
your functions but are not exposed to Python.

`function_sources`

A sequence of strings, with each string containing the source code
to one of your functions. The string must begin with the signature
for your function so it can be parsed out.

`debug`

If True, the code will be compiled with debug information. If True
and you do not specify a value for catch\_crashes, Houdini will also
attempt to convert crashes in your C++ code into Python RuntimeError
exceptions.

`catch_crashes`

If True, Houdini will attempt to catch crashes in your C++ code and
convert them into Python RuntimeError exceptions containing a C++ stack
trace. There is no guarantee that Houdini can always recover from
crashes in your C++ code, so Houdini may still crash even if this
parameter is set to True. Setting this parameter to None (the default)
will make it use the same setting as the debug parameter.

`acquire_hom_lock`

If True, the code will be automatically modified to use a HOM\_AutoLock,
to ensure threadsafe access to the C++ object when the Python code
is being run in a separate thread. If your code modifies Houdini’s
internal state, set this parameter to True.

`structs`

A sequence of descriptions of C structures that can be used as return
values. Each structure description is a pair, where the first element
is the name of the structure and the second is a sequence of member
descriptions. Each member description is a pair of strings containing
the member name and type.

Note that, instead of a sequence of member descriptions, the second
element of a struct description may be a string. In this case,
the type will be a typedef. These typedefs are useful to create
type names for arrays of values.

The details of this parameter are discussed
[below](extendingwithcpp.html#custom_return_types).

`include_dirs`

A sequence of extra directory paths to be used to search for include
files. These paths are passed as -I options to the hcustom command
when compiling the C++ code.

`link_dirs`

A sequence of extra directory paths to be used to search for shared or
static libraries that the C++ code links against. These paths are
passed as -L options to the hcustom command.

`link_libs`

A sequence of names of extra libraries that the C++ code needs to link
against. These library names are passed as -l options to the hcustom
command.

`extendClass(cls, library_name, includes="", function_sources=(), debug=False, catch_crashes=None, structs=(), include_dirs=(), link_dirs=(), link_libs=())`

Extend a hou class by adding methods implemented in C++.

cls is the hou module class you're extending. The rest of the arguments
are the same as for createLibrary, except `acquire_hom_lock` is always `True`.
Note that this function automatically adds a `#include` line for the underlying
C++ class.

The first parameter to your C++ functions must be a pointer to a C++ object
corresponding to the hou object.

## Compiler Errors and Warnings 

`inlinecpp` uses the `hcustom` HDK tool to compile and link your C++ code. If
your C++ code fails to compile, it raises an `inlinecpp.CompilerError`
exception containing the full output from `hcustom`, including the compiler
errors.

Since `inlinecpp` uses `hcustom`, you must have set up your environment to use
the HDK. On Windows, you need to have Microsoft Visual Studio C++ (either
Express or Professional Edition) installed. You can optionally have the
`MSVCDir` environment variable set to control which compiler `inlinecpp` uses,
but if it is not set `inlinecpp` will try to automatically set it for you. On
Linux and Mac, you should not need to do anything to set up the compiler
environment.

If your code compiled, you can check to see if there were any compiler warnings
by calling the `_compiler_output` method on the object returned by
`createLibrary`. For example:

```
>>> mymodule = inlinecpp.createLibrary("test", function_sources=["""
... int doubleIt(int value)
... {
...     int x;
...     return value * 2;
... }
... """])
...
>>> print mymodule._compiler_output()
Making /home/user/houdiniX.Y/inlinecpp/test_Linux_x86_64_10.5.313_PM3a6t3irKe+jdb113yHpw.o and
/home/user/houdiniX.Y/inlinecpp/test_Linux_x86_64_10.5.313_PM3a6t3irKe+jdb113yHpw.so from
/home/user/houdiniX.Y/inlinecpp/test_Linux_x86_64_10.5.313_PM3a6t3irKe+jdb113yHpw.C
/home/user/houdiniX.Y/inlinecpp/test_Linux_x86_64_10.5.313_PM3a6t3irKe+jdb113yHpw.C: In function int doubleIt(int):
/home/user/houdiniX.Y/inlinecpp/test_Linux_x86_64_10.5.313_PM3a6t3irKe+jdb113yHpw.C:8: warning: unused variable x
```

Note that if `createLibrary` did not need to compile the library because it was
already compiled, calling `_compiler_output` will force the library to compile.

## Allowed Parameter Types 

Your C++ functions may only use certain parameter types. Valid parameter types
are:

`int`

pass something that can be converted to a Python int

`float`

pass something that can be converted to a Python float

`double`

pass something that can be converted to a Python float

`const char *`

pass a Python str object

`bool`

pass something that can be converted to a Python bool

`GU_Detail *`

pass a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object from inside a Python SOP

`const GU_Detail *`

pass a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object

`OP_Node *`

pass a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object

`CHOP_Node *`

pass a [hou.ChopNode](hou/ChopNode.html "Class representing a CHOP node.") object

`COP2_Node *`

pass a [hou.Cop2Node](hou/Cop2Node.html "Represents a compositing node.") object

`DOP_Node *`

pass a [hou.DopNode](hou/DopNode.html "Represents a dynamics node.") object

`LOP_Node *`

pass a [hou.LopNode](hou/LopNode.html "Represents a lighting node.") object

`OBJ_Node *`

pass a [hou.ObjNode](hou/ObjNode.html "An instance of an object node in the Houdini scene.") object

`ROP_Node *`

pass a [hou.RopNode](hou/RopNode.html "Represents a render output node.") object

`SHOP_Node *`

pass a [hou.ShopNode](hou/ShopNode.html "The base class for all SHOP nodes in Houdini.  An instance of this class
corresponds to exactly one instance of a node in Houdini.") object

`SOP_Node *`

pass a [hou.SopNode](hou/SopNode.html "Represents a surface node.") object

`VOP_Node *`

pass a [hou.VopNode](hou/VopNode.html "Represents a VOP (VEX Operator) node.") object

`VOPNET_Node *`

pass a [hou.VopNetNode](hou/VopNetNode.html) object

`OP_Operator *`

pass a [hou.NodeType](hou/NodeType.html "Information common to all instances of a type of node, such as the parameters.") object

`OP_OperatorTable *`

pass a [hou.NodeTypeCategory](hou/NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") object

`PRM_Tuple *`

pass a [hou.ParmTuple](hou/ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object

`CL_Track *`

pass a [hou.Track](hou/Track.html) object

`SIM_Data *`

pass a [hou.DopData](hou/DopData.html "A piece of data stored inside a DOP network’s simulation.") object

`UT_Vector2D *`

pass a [hou.Vector2](hou/Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") object

`UT_Vector3D *`

pass a [hou.Vector3](hou/Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object

`UT_Vector4D *`

pass a [hou.Vector4](hou/Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") object

`UT_DMatrix3 *`

pass a [hou.Matrix3](hou/Matrix3.html "A 3×3 matrix of floating point values.") object

`UT_DMatrix4 *`

pass a [hou.Matrix4](hou/Matrix4.html "A 4×4 matrix of floating point values.") object

`UT_BoundingBox *`

pass a [hou.BoundingBox](hou/BoundingBox.html "An axis-aligned 3D rectangular region.") object

`UT_Color *`

pass a [hou.Color](hou/Color.html "Represents a color value.") object

`UT_QuaternionD *`

pass a [hou.Quaternion](hou/Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions.") object

`UT_Ramp *`

pass a [hou.Ramp](hou/Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.") object

The following details are important to note:

- If your function receives a `GU_Detail *`, you must pass in a
  [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object that is not read-only, otherwise `inlinecpp` will
  raise a [hou.GeometryPermissionError](hou/GeometryPermissionError.html "Raised if you try to modify SOP geometry from outside of a Python SOP.") exception when you call your
  function. In other words, only use a `GU_Detail *` for functions being
  called from a Python SOP where you can modify the geometry. For functions
  that do not modify the geometry, use a `const GU_Detail *` parameter.
- If you use a parameter type other than the ones listed above, inlinecpp
  will convert the Python object passed in to a `void *`. For example,
  if you have a parameter type of `int *` you may pass in a Python integer
  containing an address of an integer array.
- Do not modify the contents of a Python string from C++ code by receiving a
  string as a `char *` and changing the data. Strings in Python are immutable,
  and changing a string’s contents risks invalidating Python’s internal state
  and crashing Houdini.

## Allowed Return Types 

The following return types are provided by default:

`void`

converted to `None`

`int`

converted to a Python `int`

`float`

converted to a Python `float`

`double`

converted to a Python `float`

`const char *`

converted to a Python `str` (return a null-terminated string that will not
be freed

`char *`

converted to a Python `str` (return a null-terminated string that will be
freed with `free()`)

`bool`

converted to `True` or `False`

`inlinecpp::String`

converted to a Python 3 `str`, or a Python 2 `unicode` (construct with a `std::string`)

`inlinecpp::BinaryString`

converted to a Python 3 `bytes`, or a Python 2 `str` (construct with a `std::string`)

The following details are important to note:

- The best way for your functions to return a string is to return an
  inlinecpp::BinaryString (see [below](extendingwithcpp.html#returning_strings)
  for details). However, your functions can also return strings by returning
  pointers to a null-terminated character array. The return type of your
  function determines if the array is freed after converting it to a Python
  string. If the return type is `const char *`, the array is not freed. If it
  is `char *`, the array is freed using `free()`. There is no way to free the
  character array with `delete []`, so if the array was allocated with `new`,
  return the `strdup`'d result and `delete` the array from your function.

You may also easily create your own return types. See
[below](extendingwithcpp.html#custom_return_types) for details.

## Returning Strings 

The easiest way to return a string is for your C++ function to return an
inlinecpp::String and then construct that String from a
std::string. The following example returns a string containing a node’s
deletion script:

```
node_utilities = inlinecpp.createLibrary("node_utilities",
    acquire_hom_lock=True,
    includes="#include <OP/OP_Node.h>",
    function_sources=["""
inlinecpp::String deletion_script(OP_Node *node)
{
    return node->getDelScript().toStdString();
}
"""])
```

Sometimes your C++ code will need to return a null-terminated C-style string.
If this C-style string is owned by local variables inside the function and
will be freed when the function returns, you need to return a copy of the
string. There are a two ways to return such a copy. The first is simply to
construct a std::string from the C-style string, and return an
inlinecpp::String. The second is to return an inlinecpp::String
and construct it using the inlinecpp::as\_string function, avoiding
the construction of the std::string, as illustrated below:

```
node_utilities = inlinecpp.createLibrary("node_utilities",
    acquire_hom_lock=True,
    includes="#include <OP/OP_Node.h>",
    function_sources=["""
inlinecpp::String deletion_script(OP_Node *node)
{
    return inlinecpp::as_string(node->getDelScript().nonNullBuffer());
}
"""])
```

If your C++ code needs to return a C-style string that will not be freed when
the function returns and does not need to be returned by the caller, you
can simply use a return type of `const char *` (not `char *`). When returning
large strings, this approach is more efficient than returning
inlinecpp::String because it avoids an unnecesary copying of the data.
Note that Python will create a copy of the string, so it’s ok if the C-style
string’s contents change after your function returns. Here is an example:

```
example_lib = inlinecpp.createLibrary("example_lib",
    includes="#include <unistd.h>",
    function_sources=["""
const char *user_name()
{
    return getlogin();
}
"""])
```

Finally, if your C++ code needs to return a C-style string that does need to
be freed, use a return type of `char *` (not `const char *`). Note that
inlinecpp will call `free()` on the data, not delete `[]`; if you need to delete
the array, create a copy of it into a std::string, delete the array, and return
the std::string as an inlinecpp::String. The following (artificial)
example illustrates how to return a string that will be freed:

```
example_lib = inlinecpp.createLibrary("example_lib",
    function_sources=["""
char *simple_string()
{
    return strdup("hello world");
}
"""])
```

## Returning Binary Data 

If your C++ code needs to return arbitrary binary data, you can return
an `inlinecpp::BinaryString` that is converted into a Python `bytes` object. For example,
if you need to return a string that may contain null characters, you can
call the `set` method of an `inlinecpp::BinaryString` object, passing in a
`const char *` pointer to the data and the size in bytes. Here is an example:

```
example_lib = inlinecpp.createLibrary("example_lib",
    function_sources=["""
inlinecpp::BinaryString build_binary_data()
{
    char binary_data[] = "embedded\0null\0characters";
    inlinecpp::BinaryString result;
    result.set(binary_data, 24);
    return result;
}
"""])
```

You can also use `inlinecpp::BinaryString` to return the binary representation
of an array of ints, floats, or doubles. Simply store the values in a
`std::vector` of the appropriate type and construct the `inlinecpp::BinaryString`
from the `std::vector` by calling `inlinecpp::as_binary_string`, as in the
following example. Using Python’s `array` module you can easily convert the
string back into an array of the appropriate type. (Note that it is possible
to return an array without having to use `inlinecpp::BinaryString` by using
[array return types](extendingwithcpp.html#returning_arrays).)

```
import array

example_lib = inlinecpp.createLibrary("example_lib",
    function_sources=["""
inlinecpp::BinaryString build_int_array()
{
    std::vector<int> values(10);
    for (int i=0; i<10; ++i)
        values[i] = i;
    return inlinecpp::as_binary_string(values);
}
"""])

>>> data = example_lib.build_int_array()
>>> int_array = array.array("i", data)
>>> for value in int_array:
...     print value
```

Finally, if you need to return a dynamically-allocated array of ints, floats,
or doubles, simply call inlinecpp::BinaryString’s `set` method using a pointer
to the first element in the array and the size of the array, in bytes.
(Note that a simpler approach is possible is possible with [array return
types](extendingwithcpp.html#returning_arrays).)

```
example_lib = inlinecpp.createLibrary("example_lib",
    function_sources=["""
inlinecpp::BinaryString build_int_array()
{
    int *values = new int[10];
    for (int i=0; i<10; ++i)
        values[i] = i;

    inlinecpp::BinaryString result;
    result.set((const char *)values, 10 * sizeof(int));
    delete [] values;
    return result;
}
"""])
```

## Custom Return Types 

In addition to the [default return types](extendingwithcpp.html#return_types)
and [string return types](extendingwithcpp.html#returning_strings) listed above,
it is possible to return structures and arrays that are nicely converted into
objects and sequences in Python.

To use such return types, pass the `structs` parameter into
[createLibrary](extendingwithcpp.html#usage) with a description of the C++
structures you would like to return from the functions in your library. Set
this parameter to a sequence of descriptions, where each element in the
sequence is a pair of values. The first element in the pair is the name of the
structure, and the second is a sequence of member descriptions. Each member
description is a pair of strings containing the member name and type. Member
types may be one of the format characters used by Python’s
[struct](http://docs.python.org/library/struct.html) module (e.g. `i` for
integer, `d` for double, `f` for float, `c` for character, etc.).

The following example creates a structure named `Position2D` with two double
members named `x` and `y`, and returns the position of a node.

```
>>> node_utilities = inlinecpp.createLibrary(
...     acquire_hom_lock=True,
...     name="node_utilities",
...     includes="#include <OP/OP_Node.h>",
...     structs=[("Position2D", (
...         ("x", "d"),
...         ("y", "d"),
...     ))],
...     function_sources=["""
... Position2D node_position(OP_Node *node)
... {
...     Position2D result;
...     result.x = node->getX();
...     result.y = node->getY();
...     return result;
... }
... """])
...
>>> geo_node = hou.node("/obj").createNode("geo")
>>> geo_node.setPosition((3.5, 4.5))
>>> print geo_node.position()
[3.5, 4.5]
>>> position = node_utilities.node_position(geo_node)
>>> print position
<inlinecpp.Position2D object at 0x7f10e7cf0d90>
>>> print position.x
3.5
>>> print position.y
4.5
```

From the previous example, note that structs are initialized in C++ by creating
a struct instance and assigning to the individual members.

### Returning Structs With Array Members 

Member type strings may also be preceded by a `*`, to indicate an array of
those elements. For example, `*i` is an array of integers. The following
example shows how to return two arrays of numbers:

```
example_lib = inlinecpp.createLibrary(
    "example_lib",
    structs=[("ArrayPair", (
        ("ints", "*i"),
        ("doubles", "*d"),
    ))],
    function_sources=["""
ArrayPair build_array_pair()
{
    std::vector<int> ints;
    ints.push_back(2);
    ints.push_back(4);

    std::vector<double> doubles;
    doubles.push_back(1.5);
    doubles.push_back(3.5);

    ArrayPair result;
    result.ints.set(ints);
    result.doubles.set(doubles);
    return result;
}
"""])

>>> array_pair = example_lib.build_array_pair()
>>> print array_pair.ints[0]
2
>>> print array_pair.doubles[1]
3.5
>>> print zip(array_pair.ints, array_pair.doubles)
[(2, 1.5), (4, 3.5)]
```

The above example called the set method of the array members, passing in
a std::vector. You can pass the following values into the set method:

- a std::vector
- a pointer and a number of elements
- a std::string (only if the array is an array of characters)
- a std::vector of std::vectors (only if the array is an array of arrays)
- a std::vector<std::string> (only if the array is an array of arrays of
  characters)

### Returning Arrays 

Instead of a sequence of member descriptions, the second element of a structure
description pair may also be a string. In this case, inlinecpp creates a
typedef, and such typedefs are useful when returning arrays of values. The
following example shows how to return an array of integers corresponding to
the node ids of the global node selection:

```
node_utilities = inlinecpp.createLibrary(
    "node_utilities",
    acquire_hom_lock=True,
    includes="""
        #include <OP/OP_Director.h>
        #include <UT/UT_StdUtil.h>
    """,
    structs=[("IntArray", "*i")],
    function_sources=["""
IntArray ids_of_selected_nodes()
{
    std::vector<int> ids;
    const OP_ItemIdList& picked_ids = OPgetDirector()->getPickedItemIds();
    for (auto&& pid : picked_ids)
        ids.emplace_back(pid.myItemId);
    return ids;
}
"""])

def selected_nodes():
    return [hou.nodeBySessionId(node_id)
        for node_id in node_utilities.ids_of_selected_nodes()]
```

Note that the above example did not create an IntArray object, call the
set method on it, and return it. Instead, you can simply construct the
IntArray object from a std::vector. Any set of parameters that can be passed
into the set method of an array may also be passed into the constructor.
(Structs that are not arrays, however, do not have constructors, so you must
assign to each element of the struct.)

Note that you can also call the `set` method on an array object, passing in
a pointer to the first element and the number of elements:

```
example_lib = inlinecpp.createLibrary("example_lib",
    structs=[("IntArray", "*i")],
    function_sources=["""
IntArray build_int_array()
{
    int *values = new int[10];
    for (int i=0; i<10; ++i)
        values[i] = i;

    IntArray result;
    result.set(values, 10);
    delete [] values;
    return result;
}
"""])
```

The following example illustrates how to return an array of strings by
returning an array of arrays of characters:

```
example_lib = inlinecpp.createLibrary("example_lib",
    structs=[("StringArray", "**c")],
    function_sources=["""
StringArray build_string_array()
{
    std::vector<std::string> result;
    result.push_back("one");
    result.push_back("two");
    return result;
}
"""])

>>> example_lib.build_string_array()
('one', 'two')
```

### Nesting Structures and Arrays 

In addition to format characters, member types may use the name of an earlier
type in the sequence of structs, or an array of such types. With this
approach, you can nest structs or arrays of structs inside other structs.

For example, the following sequence creates a `Point` struct with two
integer members `x` and `y`, and a `Data` struct containing members named
`tolerance` (a double), `single_point` (a Point), and `points` (an
array of Points. A C++ function returns a `Data` value that is automatically
converted into a Python object.

```
example_lib = inlinecpp.createLibrary(
    "example_lib",
    structs=(
        ("Point", (
            ("x", "i"),
            ("y", "i"),
        )),
        ("Data", (
            ("tolerance", "d"),
            ("single_point", "Point"),
            ("points", "*Point"),
        )),
    ),
    function_sources=["""
Data build_nested_struct()
{
    std::vector<Point> points;
    for (int i=0; i<5; ++i)
    {
        Point point;
        point.x = i;
        point.y = i + 1;
        points.push_back(point);
    }

    Data result;
    result.tolerance = 0.01;
    result.single_point.x = 4;
    result.single_point.y = 6;
    result.points.set(points);
    return result;
}
"""])

>>> result = example_lib.build_nested_struct()
>>> print result.tolerance
0.01
>>> print result.single_point.x
4
>>> print result.points[2].y
3
```

You can also create typedefs that are arrays of structs, or even arrays of
arrays of structs. The following example shows how to return an array of array
of structures, where each structure contains two integers named `prim_id` and
`vertex_id`. It creates a function that receives a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object
and, for each point in it, returns the vertices (as primitive and vertex ids)
that reference that point.

```
point_ref_utils = inlinecpp.createLibrary(
    "point_ref_utils",
    acquire_hom_lock=True,
    structs=(
        ("ReferencingVertex", (
            ("prim_id", "i"),
            ("vertex_id", "i"),
        )),
        ("ReferencesToPoint", "*ReferencingVertex"),
        ("ReferencesToAllPoints", "*ReferencesToPoint"),
    ),  
    includes="""
#include <GU/GU_Detail.h>
#include <GB/GB_PointRef.h>

int vertex_index(GB_Vertex &vertex, GB_Primitive &prim)
{   
    GEO_Vertex &geo_vertex = dynamic_cast<GEO_Vertex &>(vertex);
    GEO_Primitive &geo_prim = dynamic_cast<GEO_Primitive &>(prim);
    int num_vertices = geo_prim.getVertexCount();
    for (int i=0; i<num_vertices; ++i)
    {
        if (geo_prim.getDetail().getVertexMap() == geo_vertex.getIndexMap()
            && geo_prim.getVertexOffset(i) == geo_vertex.getMapOffset())
        {
            return i; 
        }
    }
    return -1;
}   
""",
    function_sources=["""
ReferencesToAllPoints vertices_referencing_points(const GU_Detail *gdp)
{   
    GB_PointRefArray point_ref_array(gdp, /*group=*/NULL);

    std::vector<ReferencesToPoint> references_to_points;
    for (int i=0; i<point_ref_array.entries(); ++i)
    {       
        std::vector<ReferencingVertex> referencing_vertices;
        for (const GB_PointRef *ref = point_ref_array(i); ref; ref=ref->next)
        {   
            ReferencingVertex referencing_vertex;
            referencing_vertex.prim_id = ref->prim->getNum();
            referencing_vertex.vertex_id = vertex_index(*ref->vtx, *ref->prim);
            referencing_vertices.push_back(referencing_vertex);
        }
        references_to_points.push_back(referencing_vertices);
    }
    return references_to_points;
}
"""])

def vertices_referencing_points(geo):
    """Return a list of values, with one entry per point in the geometry.
    Each entry in the list is a list of vertices, each of which references
    the corresponding point.
    """
    vertices_for_each_point = []
    for references_to_point in point_ref_utils.vertices_referencing_points(geo):
        vertices = []
        for reference_to_point in references_to_point:
            prim = geo.iterPrims()[reference_to_point.prim_id]
            vertices.append(prim.vertex(reference_to_point.vertex_id))
        vertices_for_each_point.append(vertices)
    return vertices_for_each_point

>>> geo = hou.node("/obj").createNode("geo").createNode("box").geometry()
>>> for point, vertices in zip(geo.points(), vertices_referencing_points(geo)):
...     print point
...     for vertex in vertices:
...         print "    ", vertex
```

## Array Parameters 

### Filling Arrays 

When using inlinecpp, you will often you will use C++ code to fill the contents
of an array for later use in Python. For example, a generator COP using
Python might use C++ to compute the contents of all pixels and use Python
to evaluate node parameters and store the pixels into the COP.

```
cpp_lib = inlinecpp.createLibrary("example", function_sources=["""
void fill_array(float *array, int length)
{
    for (int i=0; i<length; ++i)
        array[i] = i;
}
"""])

length = 10

# The following code illustrates how to use the array module that ships with
# Python to create an array and then pass it into the C++ function.
import array
a = array.array("f", [0] * length)
cpp_lib.fill_array(a.buffer_info()[0], len(a))
print a

# The following code shows how to use Python's numpy module to do the
# same thing:
import numpy
a = numpy.zeros(length, dtype=numpy.float32)
cpp_lib.fill_array(a.ctypes.data, len(a))
print a

# Since the C++ code does not require the array contents to be initialized,
# it is faster with very large arrays to use numpy.empty instead of numpy.zero:
a = numpy.empty(length, dtype=numpy.float32)
cpp_lib.fill_array(a.ctypes.data, len(a))
print a
```

Note the following:

- The numpy module has many more features than the array module. However, the
  array module ships with all Python distributions while numpy does not. You
  may need to install numpy to use it.
- For many operations, you can use numpy to modify the contents of the array,
  and you may not need to use inlinecpp at all.
- numpy.zeros will initialize all entries in the array to zero, while
  numpy.empty will leave the array contents uninitialized.
- `"f"` tells the array module to create an array of 32-bit floats. Similarly,
  `numpy.float32` (or `"f4"`) tells numpy to create an array of 32-bit floats.
  `"d"` tells the array module to use 64-bit doubles, and `numpy.float64` (or
  `"f8"`) tells numpy to do the same.
- The buffer\_info method on an array.array returns a tuple of two integers: the
  address of the raw array and its size in bytes, so you can pass the first
  value of the tuple into a C++ function expecting a pointer to the array.
  Similarly, the ctypes.data attribute on a numpy.array object contains a
  pointer to the raw data in a numpy array.
- The C++ function cannot tell the length of the array from just the pointer to
  the first element, so you must pass in the length as a parameter.
- For large arrays, the numpy module is more efficient than the array module
  because the latter does not provide an efficient way to create an array of
  zeros or an array with uninitialized values. Instead, the array module
  needs you to first construct a temporary list by writing `[0] * length` and
  then initialize the array with the contents of the list. While Python is
  optimized to contruct lists of small integers (like zero), it is still
  time consuming to do so and then construct array objects from them when
  working with very large arrays.

Tip

On Linux and Mac OS, Houdini tries to use the Python distribution available
on your computer. So, to install numpy you should only need to install
it on your system’s Python distribution and Houdini will pick it up.
However, on Windows Houdini uses a Python distribution that ships with
Houdini. To use numpy from Houdini you must install it into the
appropriate Python directory in $HFS (for example, $HFS/python26).

Both array.arrays and numpy.arrays behave like Python sequences: you can
iterate over them and index into them from Python. If necessary, you can
convert them into binary strings, too. With array.arrays, write

```
a.tostring()
```

and with numpy.arrays, write

```
str(a.data)
```

You can pass these strings into methods such as
[hou.Cop2Node.setPixelsOfCookingPlaneFromString](hou/Cop2Node.html#setPixelsOfCookingPlaneFromString),
[hou.Geometry.setPointFloatAttribValuesFromString](hou/Geometry.html#setPointFloatAttribValuesFromString), and
[hou.Volume.setAllVoxelsFromString](hou/Volume.html#setAllVoxelsFromString). However, note that you can also
pass in array.array or numpy.array objects into these methods directly, without
first converting them to strings. Doing so is more efficient because it avoids
unnecessarily allocating memory and copying the data.

### Constructing Arrays From Binary Data 

You can easily construct arrays from binary string data returned by Houdini.
For example, using the array.array function you might write:

```
a = array.array("f", geo.pointFloatAttribValuesAsString("P"))
```

and using the numpy.frombuffer function you might write:

```
a = numpy.frombuffer(geo.pointFloatAttribValuesAsString("P"), dtype=numpy.float32)
# Note that a is read-only.
```

or

```
a = numpy.frombuffer(geo.pointFloatAttribValuesAsString("P"), dtype=numpy.float32).copy()
# The contents of a may be modified.
```

Note the following:

- arrays created with the array module are always readable and writable.
  However, arrays created with numpy are sometimes both readable and writable
  and at other times only readable. When creating an array with numpy.zeros
  or numpy.empty, or by calling the copy method on an existing array, the
  returned array is always writable. However, when creating a numpy array
  using frombuffer, numpy does not create a copy of the data and the array
  is read-only.

### Modifying Arrays 

The following example Python SOP shows how to create an array from binary data
returned by Houdini, modify the contents of the array in C++, and then send the
data back to Houdini:

```
import inlinecpp
cpp_module = inlinecpp.createLibrary("example", function_sources=["""
void modify_point_positions(float *point_positions, int num_points)
{
    // Add 0.5 to the y-component of each point.
    for (int point_num=0; point_num < num_points; ++point_num)
    {
        point_positions[1] += 0.5;
        point_positions += 3;
    }
}
"""])

geo = hou.pwd().geometry()
num_points = len(geo.iterPoints())

# The following code uses the array module to modify the positions:
import array
positions = array.array("f", geo.pointFloatAttribValuesAsString("P"))
cpp_module.modify_point_positions(positions.buffer_info()[0], num_points)
geo.setPointFloatAttribValuesFromString("P", positions)

# The following code uses numpy to modify the positions again:
import numpy
positions = numpy.frombuffer(geo.pointFloatAttribValuesAsString("P"), dtype=numpy.float32).copy()
cpp_module.modify_point_positions(positions.ctypes.data, num_points)
geo.setPointFloatAttribValuesFromString("P", positions)
```

### Arrays of Structures 

Numpy’s structured arrays provide a mechanism to pass an array of structures
to a C++ function that can be received as an array of structs. The following
example evaluates the P (position) and Cd (diffuse color) attributes of all
points into two numpy arrays, combines the arrays into one, and passes the raw
array data into a C++ function. The C++ function receives it as an array of
structures where each array element contains x, y, z, red, green, and blue
float values.

```
import numpy
import inlinecpp

geo = hou.pwd().geometry()
num_points = len(geo.iterPoints())

positions_array = numpy.frombuffer(
    geo.pointFloatAttribValuesAsString("P"), dtype="f4,f4,f4")
positions_array.dtype.names = ("x", "y", "z")

colors_array = numpy.frombuffer(
    geo.pointFloatAttribValuesAsString("Cd"), dtype="f4,f4,f4")
colors_array.dtype.names = ("red", "green", "blue")

attribs_array = numpy.empty(num_points, dtype="f4,f4,f4,f4,f4,f4")
attribs_array.dtype.names = ("x", "y", "z", "red", "green", "blue")
for component in "x", "y", "z":
    attribs_array[component] = positions_array[component]
for component in "red", "green", "blue":
    attribs_array[component] = colors_array[component]

cpp_lib = inlinecpp.createLibrary("example",
    includes="""
#pragma pack(push, 1)
struct AttribValues {
    float x;
    float y;
    float z;
    float red;
    float green;
    float blue;
};
#pragma pack(pop)
""",
    function_sources=["""
void process_attribs(AttribValues *attrib_values_array, int length)
{
    for (int i=0; i<length; ++i)
    {
        AttribValues &values = attrib_values_array[i];

        // Do something here to analyze the attribute values.
        cout << values.x << ", " << values.y << ", " << values.z << " "
             << values.red << ", " << values.green << ", " << values.blue
             << endl;
    }
}
"""])

cpp_lib.process_attribs(attribs_array.ctypes.data, len(attribs_array))
```

Note the following:

- If the dtype parameter to numpy.frombuffer is a comma-separated string,
  numpy will create a structured array. `"f4"` is equivalent to
  `numpy.float32`.
- numpy.empty allocates an array of the correct size and with the correct
  fields, but will not initialize the data.
- You can create a view on one field of the array by using the field name as
  the index into the array. Using these views, you can assign from an
  array containing all values for one field into one field in the destination
  array.
- If you create an inlinecpp C++ function with a parameter type it does not
  know, it will treat the type as a pointer. So, By passing in the address
  of numpy array data containing 24 bytes per element, you can receive it
  as a C++ array of those elements by creating a C++ struct that is 24 bytes
  in size and whose field line up with the numpy fields.
- The C++ compiler may add padding between structure elements to make them
  line up to particular byte boundaries. Use the #pragma pack macros above
  to ensure that no padding is added to the structures.
- Numpy’s structured arrays provide nice sorting mechanisms that let you
  order elements according by the different field values.

## Python SOPs 

`inlinecpp` is very useful when writing a Python SOP, since it gives you
access to high level operations available in the C++ GU\_Detail class.
As well, it can be used to accelerate slow loops by re-implementing them
in C++. This approach combines the benefits of using the Type Properties
dialog to create your parameters (so you do not have to use C++
`PRM_Templates`) with the performance of a C++ implementation.

Here is an example of the code inside a Python SOP that clips geometry along
a plane. It assumes a parameter for the normal (a vector of 3 floats called
`normal`) and a parameter for the distance along that normal (a float
called `distance`) and it creates a plane with that normal, offset from the
origin by that distance, and clips the geometry with the plane.

```
import inlinecpp

geofuncs = inlinecpp.createLibrary(
    "example_clip_sop_library",
    acquire_hom_lock=True,
    includes="""
#include <GU/GU_Detail.h>
#include <GQ/GQ_Detail.h>
""",
    function_sources=["""
void clip(GU_Detail *gdp, float nx, float ny, float nz, float distance)
{
    GQ_Detail *gqd = new GQ_Detail(gdp);
    UT_Vector3 normal(nx, ny, nz);
    gqd->clip(normal, distance, 0);
    delete gqd;
}
"""])

nx, ny, nz = hou.parmTuple("normal").eval()
geofuncs.clip(hou.pwd().geometry(), nx, ny, nz, hou.ch("distance"))
```

Also see the HDK for examples comparing the same SOP written using pure Python
code, Python with `inlinecpp`, and pure C++ using the HDK. In those examples,
the `inlinecpp` version is just as fast as the HDK version but requires much
less code and is much easier to use because of automatic compilation.

Here is another example that adds a `destroyMe` method to [hou.Attrib](hou/Attrib.html "This class stores information about a Geometry attribute.")
(note that [hou.Attrib.destroy](hou/Attrib.html#destroy) already exists):

```
import types

geomodule = inlinecpp.createLibrary("geomodule",
    acquire_hom_lock=True,
    includes="""
        #include <GU/GU_Detail.h>

        template <typename T>
        bool delete_attribute(GU_Detail *gdp, T &attrib_dict, const char *name)
        {
            GB_Attribute *attrib = attrib_dict.find(name);
            if (!attrib)
                return false;
            gdp.destroyAttribute(attrib->getOwner(), attrib->getName());
            return true;
        }
    """, function_sources=[ """
        int delete_point_attribute(GU_Detail *gdp, const char *name)
        { return delete_attribute(gdp, gdp->pointAttribs(), name); }
    """, """
        int delete_prim_attribute(GU_Detail *gdp, const char *name)
        { return delete_attribute(gdp, gdp->primitiveAttribs(), name); }
    """, """
        int delete_vertex_attribute(GU_Detail *gdp, const char *name)
        { return delete_attribute(gdp, gdp->vertexAttribs(), name); }
    """, """
        int delete_global_attribute(GU_Detail *gdp, const char *name)
        { return delete_attribute(gdp, gdp->attribs(), name); }
    """])

attrib_type_to_delete_function = {
    hou.attribType.Point: geomodule.delete_point_attribute,
    hou.attribType.Prim: geomodule.delete_prim_attribute,
    hou.attribType.Vertex: geomodule.delete_vertex_attribute,
    hou.attribType.Global: geomodule.delete_global_attribute,
}

def destroyAttrib(attrib):
    return attrib_type_to_delete_function[attrib.type()](attrib.geometry(), attrib.name())

hou.Attrib.destroyMe = types.MethodType(destroyAttrib, None, hou.Attrib)
```

## Extending [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.) An instance of this class corresponds to exactly one instance of a node in Houdini.") Classes 

The following examples illustrate how to extend the [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") class or
its subclasses:

This first example adds a method called expandGroupPattern that receives
a pattern string and returns a comma-separated list of names of children
nodes in groups matching that pattern.

```
>>> inlinecpp.extendClass(hou.OpNode, "cpp_node_methods", function_sources=["""
... inlinecpp::BinaryString expandGroupPattern(OP_Node *node, const char *pattern)
... {
...     UT_String result;
...     node->expandGroupPattern(pattern, result);
...     return result.toStdString();
... }"""])
...
>>> hou.node("/obj").expandGroupPattern("@group1")
'geo1,geo2,geo3'
```

This second example adds a setSelectable method to object node objects. (Note
that this method is already available as
[hou.ObjNode.setSelectableInViewport](hou/ObjNode.html#setSelectableInViewport)).

```
inlinecpp.extendClass(
    hou.ObjNode,
    "node_methods",
    includes="#include <UT/UT_UndoManager.h>",
    function_sources=["""
void setSelectable(OBJ_Node *obj_node, bool selectable)
{
    if (!obj_node->canAccess(PRM_WRITE_OK))
        return;

    UT_AutoUndoBlock undo_block("Setting selectable flag", ANYLEVEL);
    obj_node->setPickable(selectable);
}
"""])
```

## Python COPs 

For examples of how to use inlinecpp in Python COPs, see
[Writing Part of the COP in C++](pythoncop2.html#using_cpp) in the Python
COPs|/hom/pythoncop2] section.

## Raising Exceptions 

Your C++ source code cannot raise exceptions to Python. However, one technique
to raise exceptions is to have your C++ functions return a code, and then
create a wrapper Python function that checks the code and raises an exception
if necessary. Here is the same example from above that raises a
[hou.PermissionError](hou/PermissionError.html) exception.

```
import types

cpp_node_methods = inlinecpp.createLibrary(
    "node_methods",
    acquire_hom_lock=True,
    includes="""
#include <OBJ/OBJ_Node.h>
#include <UT/UT_UndoManager.h>
""",
    function_sources=["""
bool setObjectSelectable(OBJ_Node *obj_node, bool selectable)
{
    if (!obj_node->canAccess(PRM_WRITE_OK))
        return false;

    UT_AutoUndoBlock undo_block("Setting selectable flag", ANYLEVEL);
    obj_node->setPickable(selectable);
    return true;
}
"""])

def setObjectSelectable(obj_node, selectable):
    if not cpp_node_methods.setObjectSelectable(obj_node, selectable):
        raise hou.PermissionError()

hou.ObjNode.setSelectable = types.MethodType(setObjectSelectable, None, hou.ObjNode)
```

## Returning hou Objects 

You cannot return something from your C++ function that gets automatically
convert to a corresponding [hou](hou.html) object. However, you can use a Python
wrapper function to do the conversion for you.

For example, `OP_Node::getParmsThatReference` takes a parameter name and
returns a `UT_PtrArray` of `PRM_Parm` pointers. You can create a Python
function that receives a [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") object and returns a sequence of
[hou.ParmTuple](hou/ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects as follows:

```
parm_reference_lib = inlinecpp.createLibrary(
    "parm_reference_lib",
    acquire_hom_lock=True,
    structs=[("StringArray", "**c")],
    includes="""
#include <OP/OP_Node.h>
#include <PRM/PRM_Parm.h>

// This helper function is not called from Python directly:
static std::string get_parm_tuple_path(PRM_Parm &parm_tuple)
{
    UT_String result;
    parm_tuple.getParmOwner()->getFullPath(result);
    result += "/";
    result += parm_tuple.getToken();
    return result.toStdString();
}
""",
    function_sources=["""
StringArray get_parm_tuples_referencing(OP_Node *node, const char *parm_name)
{
    std::vector<std::string> result;
    UT_PtrArray<PRM_Parm *> parm_tuples;
    UT_IntArray component_indices;
    node->getParmsThatReference(parm_name, parm_tuples, component_indices);

    // Even though we're returned an array of component indices, they'll often
    // be -1, so we can't use them.
    for (int i=0; i<parm_tuples.entries(); ++i)
        result.push_back(get_parm_tuple_path(*parm_tuples(i)));

    return result;
}
"""])

def parm_tuples_referencing(parm):
    return [hou.parmTuple(parm_tuple_path)
        for parm_tuple_path in parm_reference_lib.get_parm_tuples_referencing(
            parm.node(), parm.name())]
```

The C++ function in this example returns a space-separated string that is
split into a list of strings, and then converted into a list of
[hou.ParmTuple](hou/ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects.

Note that this example creates a helper function that is not exposed to Python
by putting its source code in the `includes` parameter.

## Distributing Your Compiled Library 

If you want to distribute your compiled library without worrying whether the
user has a proper compiler environment set up, simply distribute the shared
object (`.so`/`.dll`/`.dylib`) file from your `$HOME/houdiniX.Y/inlinecpp`
directory that `inlinecpp` created. As long as the user doesn’t modify your
C++ source code, the checksum will be the same and the file name of the shared
object file file will be the same.

Houdini will look in all inlinecpp subdirectories of `$HOUDINI_PATH` when
looking for the shared object, so you can put the shared library at any point
in your `$HOUDINI_PATH`.

To determine the path to the shared file, you can call the `_shared_object_path`
method of the module-like object. For example:

```
>>> mymodule = inlinecpp.createLibrary("test", function_sources=["""
... int doubleIt(int value) { return value * 2; }"""])
...
>>> mymodule._shared_object_path()
'/home/user/houdiniX.Y/inlinecpp/test_Linux_x86_64_11.0.313_3ypEJvodbs1QT4FjWEVmmg.so'
```

The library will have different names for different platforms and
architectures, so you can distribute multiple shared objects to support
multiple platforms without having to worry about conflicts between shared
object names.

## Storing your Code Outside a Digital Asset 

See the [Python SOP](pythonsop.html#external_source) documentation for an example of
how to store your Python source code outside of a digital asset, to make it
easier to edit and manage under a version control system.

## Fixing Crashes 

Your C++ code runs inside the Houdini process, so a bug in your code can easily
crash Houdini. By passing `debug=True` when creating your library, Houdini
will compile your code without optimization and with debug symbols, making it
easier for you to debug your code by attaching a standard debugger to Houdini.

By default, if you pass `debug=True` and do not specify a value for the
`catch_crashes` parameter, Houdini will attempt to recover from a crash in
your C++ source code and convert it into a Python `RuntimeError` exception
containing a C++ stack trace. For example, the following code crashes because
it dereferences a null pointer:

```
>>> mymodule = inlinecpp.createLibrary("crasher", debug=True, function_sources=["""
... void crash()
... {
...     int *p = 0;
...     *p = 3;
... }
... """])
>>> mymodule.crash()
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs/houdini/python3.9libs/inlinecpp.py", line 620, in __call__
    return self._call_c_function(*args)
  File "/opt/hfs/houdini/python3.9libs/inlinecpp.py", line 589, in call_c_function_and_catch_crashes
    return hou.runCallbackAndCatchCrashes(lambda: c_function(*args))
RuntimeError: Traceback from crash:
pyHandleCrash
UT_Signal::UT_ComboSignalHandler::operator()(int, siginfo*, void*) const
UT_Signal::processSignal(int, siginfo*, void*)
_L_unlock_15 (??:0)
crash (crasher_Linux_x86_64_10.5.313_fpk9yUhcRwBJ8R5BAVtGwQ.C:9)
ffi_call_unix64+0x4c
ffi_call+0x214
_CallProc+0x352
<unknown>
```

Note that the Python portion of the traceback has the most recent call last
followed by the exception, and the exception contains the C++ stack trace
with the most recent call first.

The relevant line of the trace is `crash
(crasher_Linux_x86_64_10.5.313_fpk9yUhcRwBJ8R5BAVtGwQ.C:9)`, telling you to
look at line 9 of `$HOME/houdiniX.Y/inlinecpp/crasher_Linux_x86_64_10.5.313_fpk9yUhcRwBJ8R5BAVtGwQ.C`. If you look at that file you’ll see something like:

```
#include <UT/UT_DSOVersion.h>
#include <HOM/HOM_Module.h>

extern "C" {

void crash()
{
    int *p = 0;
    *p = 3;
}

}
```

The statement on line 9 is a null pointer dereference.

By by default, crash handling is enabled if and only if `debug=True`. You can
control whether crash handling is enabled independent of the `debug` setting
by passing a value for the `catch_crashes` parameter.

---

# hou.Alembic extension functions

_Kind: unknown_



[Python scripting](index.html)

# Alembic extension functions

Utility functions for extracting information from Alembic files.

|  |  |
| --- | --- |
| On this page | - [Tips](#tips) - [Common arguments](#common-arguments) - [Functions](#functions) |

Unresolved

These functions are not part of “HOM proper”. They are not under the `hou` package and are not integrated into the object model. Future versions of Houdini may have better integrated support for working with Alembic data in Python.

To use the functions in this module, launch `hython` and import `_alembic_hom_extensions`.

```
>>> import _alembic_hom_extensions as abc
>>> print abc.alembicGetSceneHierarchy("panda.abc", "/")
('ABC', 'unknown', (('Geo', 'cxform', ...
```

## Tips 

- Importing this module *does not* use a Houdini license.
- While the functions work with file paths, they don’t open and close the files every time a function is called. The code keeps an internal cache of open Alembic files to make repeated calls on the same file efficient.
- The tuple of 16 floats returned by `getLocalXform` and `getWorldXform` can be directly passed to the [hou.Matrix4](hou/Matrix4.html "A 4×4 matrix of floating point values.") constructor to create a [hou.Matrix4](hou/Matrix4.html "A 4×4 matrix of floating point values.") representation of the transform.

## Common arguments 

`abcPath`

A file path to the Alembic file.

`objectPath`

The path within the alembic file to the object.

`name`

The name of the attribute to read.

`sampleTime`

The animation time at which to compute the value. This is a fractional value in seconds. If you have a frame number you must divide by the frames-per-second before passing it to the function.

## Functions 

`alembicArbGeometry(abcPath, objectPath, name, sampleTime)` → `(value, isConstant, scope)`

Gets the value of an object attribute. Returns `None` or a tuple of the value of the attribute; a boolean indicating whether the attribute is constant over time; and a string indicating the scope of the attribute: `varying`, `vertex`, `facevarying`, `uniform`, `constant`, or `unknown`.

Gets the value of an object attribute.

`alembicBoundingBox(abcPath, objectPath, sampleTime)` → `(value, isConstant)`

Gets the bounding box of an object. Returns `None` or a tuple of a bbox tuple and a boolean:

- The bounding box as a tuple of 6 floats.
- The bounding box is an optional property of the Xform and the Root node. If it doesn’t exist on the given object path, the retval will be None.
- The second item is `True` if the bounding box is constant over time.

Gets the bounding box of an object.

`alembicClearArchiveCache()`

Clears the internal cache of open Alembic files.

Clears the internal cache of open Alembic files.

`alembicGetArchiveMaxCacheSize()` → `int`

Returns the maximum number of Alembic files to keep open in the cache. You can set this limit using [alembicSetArchiveMaxCacheSize](abc_extensions.html#alembicSetArchiveMaxCacheSize).

Returns the maximum number of Alembic files to keep open in the cache.

`alembicGetCameraDict(abcPath, objectPath, sampleTime)` → `dict`

Returns a dictionary of camera parameters for the given object.

Returns a dictionary of camera parameters for the given object.

`alembicGetObjectPathListForMenu(abcPath, objectPath, sampleTime)` → `tuple`

Returns a tuple of strings in the form expected for menu callbacks, where each object is represented as a token/label pair.

Returns a tuple of strings in the form expected for menu callbacks, where each object is represented as a token/label pair.

`alembicGetSceneHierarchy(abcPath, objectPath)` → `(object_name, object_type, children)`

Returns a hierarchy of tuples, where each tuple is in the form

```
item = ("object_name", "object_type", (item, ...))
```

The `object_type` may be one of:

`cxform`

A constant transform node.

`xform`

An animated transform node.

`camera`

A camera node.

`polymesh`

A polygonal mesh shape node.

`subdmesh`

A subdivision surface shape node.

`faceset`

A face set shape node.

`curves`

A curves shape node.

`points`

A points shape node.

`nupatch`

A NuPatch shape node.

`unknown`

An unknown node type.

Returns a hierarchy of tuples, where each tuple is in the form

`alembicSetArchiveMaxCacheSize(number_of_files)`

Sets the maximum number of files to keep open in the cache.

Sets the maximum number of files to keep open in the cache.

`abc.alembicTimeRange(abcPath)`

Returns the time range of the given Alembic file.

Returns the time range of the given Alembic file.

`alembicUserProperty(abcPath, objectPath, name, sampleTime)` → `(value, isConstant)`

Gets the value of a user property. Returns `None` or a tuple of the value of the attribute and a boolean indicating whether the attribute is constant over time.

Gets the value of a user property.

`alembicUserPropertyMetadata(abcPath, objectPath, sampleTime)` → `value`

Returns None or a JSON dictionary containing a map of user property
names –> user property metadata.

Returns None or a JSON dictionary containing a map of user property
names –> user property metadata.

`alembicUserPropertyValues(abcPath, objectPath, sampleTime)` → `value`

Returns None or a JSON dictionary containing a map of user property
names –> user property values.

Returns None or a JSON dictionary containing a map of user property
names –> user property values.

`alembicUserPropertyValuesAndMetadata(abcPath, objectPath, sampleTime)` → `(values, metadata)`

Returns a tuple of JSON ditionaries. The first contains a map of user
property names to user property values, the second a dictionary of user
property names to user property metadata which is used to interpret the
first dictionary.

Returns a tuple of JSON ditionaries.

`alembicVisibility(abcPath, objectPath, sampleTime, check_ancestor=False)` → `(value, isConstant)`

Gets the visibility of an object. Returns `None` or a tuple of an integer and a boolean:

- The first item is `0` for hidden, `1` for visible, or `-1` for “use the parent object’s visibility”.
- The second item is `True` if the visibility is constant over time.

If you pass `check_ancestor=True`, the function will check the visibility of ancestor objects to return a known value (`0` or `1`) instead of `-1` as the first item.

Gets the visibility of an object.

`getLocalXform(abcPath, objectPath, sampleTime)` → `(xform, isConstant, inherits)`

Gets the local transform of an object. Returns a tuple of:

- The transform as a tuple of 16 floats.
- A boolean indicating whether the attribute is constant over time.
- A boolean indicating whether the object inherits its transform from its parent. If this is `False`, the object is disconnected from the transform hierarchy.

Gets the local transform of an object.

`getWorldXform(abcPath, objectPath, sampleTime)` → `(xform, isConstant, inherits)`

Gets the world transform of an object. Returns a tuple of:

- The transform as a tuple of 16 floats.
- A boolean indicating whether the attribute is constant over time.
- A boolean indicating whether the object inherits its transform from its parent. If this is `False`, the object is disconnected from the transform hierarchy.

Gets the world transform of an object.

---
