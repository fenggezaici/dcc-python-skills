# Python viewer handles

# hou.Writing custom viewer handles in Python

_Kind: unknown_



[Python scripting](index.html)

# Writing custom viewer handles in Python

Viewer handles are custom handles for changing parameters interactively.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Installing a viewer handle in Houdini](#install)    - [Embedding a handle in an asset](#embedded)   - [Loading a handle from the Houdini path](#file) - [Implementing the handle](#impl)    - [Initializer](#init)   - [Event handlers](#handlers)      - [UI](#ui)     - [Drawing](#draw)     - [Lifecycle](#lifecycle)   - [Undo support](#handle_undo)   - [Utilities](#utilities) - [Examples](#examples) - [Using viewer handles](#usage) - [Inspecting viewer handles](#inspecting-viewer-handles) - [Debugging tips](#debug)    - [DebugAid](#debug_aid)   - [Reloading handles](#reloading-handles)   - [Debug context menu](#debug_menu) - [HOM API](#hom-api) |

Python viewer handles

[Python handle gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.")

## Overview 

Houdini lets you implement viewer handles in Python with extended capabilities to customize the workflow of Python states:

- Draw, pick, highlight handle components with [drawable gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.").
- Extend mouse control with [handle draggers](hou/ViewerHandleDragger.html "Represents a dragger usable with Python viewer handles.").
- Define parameters with [Houdini parameters](handle_events.html#parms), choose to export specific parameters to Python states.
- Create guide geometries with [geometry drawables](hou/GeometryDrawable.html "Advanced drawable for drawing guide geometries.").
- Respond to low-level mouse, keyboard, and tablet [events](handle_events.html "How to listen for and react to Viewer Handle events.").

- Respond to user interaction with [parameter settings](handle_events.html#parm_handler).
- Display custom [context menus](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.").
- Run in various [context-levels](hou/ViewerHandleTemplate.html#__init__).
- Wrap changes in [undo blocks](python_handles.html#handle_undo).

Use the [Viewer Handle Code Generator](../ref/windows/viewer_handle_codegen.html "Utility to generate Viewer Handle code.") to create source code from various sample sources. With the
Python handle source code in place and [registered](python_handles.html#file) in Houdini, Python states can use them in a generic
fashion through [handle bindings](state_handles.html "How to bind handles to your state and react to user interaction with the handles.").

## Installing a viewer handle in Houdini 

Python handles can be coded in Houdini with a [Python file module](python_handles.html#file) or embedded in an [HDA](python_handles.html#embedded).
Both of these methods require the Python handles to be installed in Houdini via a registration callback
similar to the one used for registering Python states.

The callback named `createViewerHandleTemplate` describes the content of the Python handle: its handle
type name, its parameters, its gadgets and so on. Houdini will use this information to create instances
of Python handles when they are needed by Python states. See [hou.ViewerHandleTemplate](hou/ViewerHandleTemplate.html "Class for registering a python viewer handle in Houdini.") for details
about how to describe the content of a Python handle.

Use the [Viewer Handle Code Generator](../ref/windows/viewer_handle_codegen.html "Utility to generate Viewer Handle code.") to create the handle skeleton code
along with the registration function. The code generator is available from the [Viewer Handle Browser](../ref/windows/viewer_handle_browser.html "The Viewer Handle Browser window lets you list and manage python viewer handles loaded in Houdini.")
window or from the [Handle script tab](../ref/windows/optype.html#viewer_handle) for *viewer handles* embedded in an HDA.

You can still create the code by yourself from scratch though, but the code generator will let you get
your Python handle up and running in no time with no syntax errors.

The registration process takes place either on startup or when using a registration API such as
[hou.ui.registerViewerHandle](hou/ui.html#registerViewerHandle) and [hou.ui.reloadViewerHandle](hou/ui.html#reloadViewerHandle).

A typical registration callback would look like this:

```
def createViewerHandleTemplate():
    """ This entry-point is mandatory for registering a viewer handle 
        in Houdini.
    """
    handle_type = 'viewer_handle_intro1'
    handle_label = 'Viewer Handle Intro1'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)

    # other bindings go here
    return template
```

Note

Python handles and Python states get installed pretty much at the same time when Houdini starts
up, but the order of registration between the two is not important. Houdini doesn’t require Python
handles to be installed before Python states can bind them. The registration phase only collects
the binding information between the Python handle parameters and the Python state node parameters.
These bindings are used later by Houdini when the Python state is entered at runtime, at this point
the proper validation kicks in and binding errors get processed if any.

### Embedding a handle in an asset 

These instructions demonstrate how to create a SOP asset for embedding a Python *viewer handle*.

1. At the Object level, use the `⇥ Tab` menu to create a [![](../icons/OBJ/geo.svg)Geo](../nodes/obj/geo.html "Container for the geometry operators (SOPs) that define a modeled
   object.") object.
2. Double-click the `geo1` node to dive into the Geometry network inside.
3. Use the `⇥ Tab` menu to create a Subnetwork node.
4. Right-click the `subnet1` node and choose **Digital Asset → Create New**.
5. Set the **Type Name** to `handle_demo`, the **Asset Label** to `Handle Demo`, and **Library Path** to `Embedded in .hip File`.

   Setting the library location to `Embedded` saves the asset with the current scene file instead of in an asset library.
6. Uncheck the **Author**, **Branch** and **Version** check box controls.
7. Open the [type properties](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") window for the asset. (Right click an instance of the asset type and choose **Type properties**).
8. Click the **Interactive|Handle Script** tab.
9. Click the **New…** button to generate the handle code.
10. Select the **Rotate** sample event handler and click **Accept**.
11. Click the **Apply** button to register the new handle.

The Handle script editor should display the code for a Python handle capable of rotating a geometry around an axis. The new handle
should be listed under the `Handle Demo` node in the the [Viewer Handle Browser tree](../ref/windows/viewer_handle_browser.html#tree).

To test the new handle, you need to create a viewer state to bind the handle.

1. Click the **Interactive|State Script** tab.
2. Click the **New…** button to generate the state code.
3. Enter `state_rotate_demo` as the **state’s name** in the **Name** field.
4. Select the **Static Handle** sample event handler and click **Accept**.
5. Replace this line

   `HANDLE_TYPENAME = "unknown"`

   with

   `HANDLE_TYPENAME = "handle_demo"`
6. Replace this line

   `template.bindHandleStatic( HANDLE_TYPENAME, HANDLE_NAME, [] )`

   with

   `template.bindHandleStatic( HANDLE_TYPENAME, HANDLE_NAME, [("ry","ry")] )`
7. Add a float parameter in the asset called `ry`.
8. Click **Accept**.

The new state `state_rotate_demo` should be listed in the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.") window. You can see the new `handle_demo`
entry by expanding the state browser’s node.

Now create a box geometry and add this channel `ch("../subnet1/ry")` to the box’s `Rotate Y` field.

Select the demo asset node in the network editor. Move the mouse into the scene viewer and press `Enter`. The handle should be drawn as
a green ring, pick and drag the ring to rotate the box.

### Loading a handle from the Houdini path 

The following instructions demonstrate how to create a Python handle module that automatically get registered by Houdini on startup.

1. Open the [Viewer Handle Browser](../ref/windows/viewer_handle_browser.html "The Viewer Handle Browser window lets you list and manage python viewer handles loaded in Houdini.") window with the **New Pane Tab Type ▸ Inspectors ▸ Viewer Handle Browser** menu.
2. Select the `Sop` category from the list menu in the browser toolbar.
3. Open the [Viewer Handle Code Generator](../ref/windows/viewer_handle_codegen.html "Utility to generate Viewer Handle code.") with the **File ▸ New Handle…** menu.
4. Enter `handle_demo` as the **handle’s name** in the **Name** field.
5. Select the gadget sample and click **Accept**.

A new Python handle file with sample code should be saved as `$HOUDINI_USER_PREF_DIR/viewer_handles/handle_demo.py` and listed in
the [Viewer Handle Browser tree](../ref/windows/viewer_handle_browser.html#tree) as `Handle demo`.

```
import hou
import resourceutils as ru
import viewerhandle.utils as hu

#Usage: Simple handle that does nothing but draws a handle gadget.

GADGET_PIVOT = "pivot"
SCALE = 250.0

class Handle(object):

    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)        

        # Utility class to support handle transform operations.
        self.xform_aid = hu.TransformAid(self,kwargs)

        # Here we store the gadget as a class attribute. This is 
        # optional though as gadgets are always available through the 
        # self.handle_gadgets attribute.
        color_options = ru.ColorOptions(self.scene_viewer)
        self.pivot = self.handle_gadgets[GADGET_PIVOT]
        self.pivot.setParams({"draw_color":color_options.colorFromName("HandlePivotColor")})

        # Assign a box geometry to the pivot gadget        
        sops = hou.sopNodeTypeCategory()
        verb = sops.nodeVerb("box")
        verb.setParms({"type":1, "scale":0.1, "divrate":(2,2,2)})
        pivot = hou.Geometry()
        verb.execute(pivot, [])
        self.pivot.setGeometry(pivot)
        self.pivot.show(True)

    def onDraw( self, kwargs ):        
        draw_handle = kwargs["draw_handle"]

        # draw the pivot gadget
        self.pivot.draw(draw_handle)

    def onDrawSetup(self, kwargs):
        """ Called prior to perform drawing, picking or locate operations. 
        """    

        # Scale the pivot gadget with a scale factor independent from the 
        # camera position.
        origin = hou.Vector3()
        scale = self.handle_context.scaleFactor(origin)*SCALE
        scales = [scale]*3

        xform = self.xform_aid.updateTransform(s=scales)
        self.pivot.setTransform(xform)

def createViewerHandleTemplate():
    """ Mandatory entry point to create and return the viewer handle 
        template to register. """

    handle_type = "handle_demo"
    handle_label = "Handle demo"
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)
    template.bindIcon("MISC_python")

    # Bind the drawable gadget to the handle.
    # Gadgets are basically geometry drawables used to define the handle 
    # components that can be manipulated interactively in the viewport.
    #
    # The gadgets are used by Houdini to perform common handle operations 
    # such as mouse locating and picking. 
    #
    # Gadget instances are created by Houdini and are made available to 
    # the Handle object via this data member:
    # self.handle_gadgets: dictionary of gadgets keyable by name.
    template.bindGadget( hou.drawableGeometryType.Face, GADGET_PIVOT )

    return template
```

To test the handle, follow these steps:

1. At the Object level, use the `⇥ Tab` menu to create a [![](../icons/OBJ/geo.svg)Geo](../nodes/obj/geo.html "Container for the geometry operators (SOPs) that define a modeled
   object.") object.
2. Double-click the `geo1` node to dive into the Geometry network inside.
3. Use the `⇥ Tab` menu to create a Subnetwork node.
4. Right-click the `subnet1` node and choose **Digital Asset → Create New**.
5. Set the **Type Name** to `state handle demo`, the **Asset Label** to `State Handle Demo`, and **Library Path** to `Embedded in .hip File`.

   Setting the library location to `Embedded` saves the asset with the current scene file instead of in an asset library.
6. Uncheck the **Author**, **Branch** and **Version** check box controls.
7. Open the [type properties](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") window for the asset. (Right click an instance of the asset type and choose **Type properties**).
8. Click the **Interactive|State Script** tab.
9. Click the **New…** button to generate the state code.
10. Select the **Static Handle** sample option and click **Accept**.
11. In the new state source code, set HANDLE\_TYPENAME with “handle\_demo” and click **Accept**.
12. Select the `state handle demo` node and hit enter in the viewer.

You should now have the Python handle demo activated with the pivot gadget at the origin.

## Implementing the handle 

This section cover the details for implementing Python handles. Implementing from scratch can be
error prone and challenging, consider using the [Viewer Handle Code Generator](../ref/windows/viewer_handle_codegen.html "Utility to generate Viewer Handle code.")
to create your Python handle. The code generator provides a variety of code samples you can use to
generate the skeleton code of a Python handle.

Creating a Python handle consists of implementing a python class, the next sections give an overview
of the supported class methods.

Note

Houdini provides a python module called `viewerhandle.utils` containing various documented utility functions
and classes to support the installation of viewer handles and to help you implementing your own handles.
The module is located under `$HHP/viewerhandle` folder.

Tip

The `$HHP` environment variable points to the sub-directory in Houdini’s installation containing its Python libraries, `$HFS/houdini/pythonX.Ylibs/`.

For more details about implementing specific functionalities, see the following pages:

Python viewer handles

- [Python handle gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.")
- [Python handle events](handle_events.html "How to listen for and react to Viewer Handle events.")

### Initializer 

`def __init__(self, **kwargs)`

The Python class `__init__` method is mandatory to initialize the Python handle class. Houdini expects
the method to take a `kwargs` dictionary as argument. The `kwargs` dictionary is pre-filled with the following key entries:

`handle_name`

The viewer handle type name set at registration.

`handle_label`

The Python handle label set at registration.

`handle_instance_name`

The handle instance name as specified by the Python state when binding the handle with
[hou.ViewerStateTemplate.bindHandle](hou/ViewerStateTemplate.html#bindHandle) or [hou.ViewerStateTemplate.bindHandleStatic](hou/ViewerStateTemplate.html#bindHandleStatic). Mostly used
to initialize an instance of [hou.Handle](hou/Handle.html "Gives access to an handle bound to a viewer state.") to reference a python handle implementation. See the SideFx HUD handles for an example.

`scene_viewer`

An instance of [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") representing the scene viewer the handle is running in.

`handle_context`

A [context object](hou/ViewerHandleContext.html "Represents the execution context of a Python viewer handle.") for accessing various contextual information
about the active handle.

`handle_gadgets`

A dictionary of [gadget](hou/GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") objects as defined with [hou.ViewerHandleTemplate.bindGadget](hou/ViewerHandleTemplate.html#bindGadget).
Use the gadget’s name as dictionary key to query the gadget object.

`handle_parms`

A dictionary containing the Python handle parameter and setting values. The dictionary is populated with the
information supplied with [hou.ViewerHandleTemplate.bindParameters](hou/ViewerHandleTemplate.html#bindParameters) and [hou.ViewerHandleTemplate.bindSettings](hou/ViewerHandleTemplate.html#bindSettings).
Use the parameter or setting’s name to query the dictionary values.

Note

You can store the content of the `kwargs` as attributes to the class in `__init__`. This allows you to access these entries directly
in your code without querying the `kwargs`.

```
def __init__(self, **kwargs)
    self.__dict__.update(kwargs)
    ...

def onActivate(self, kwargs):
    self.log("Handle parameters", self.handle_parms)
```

### Event handlers 

Several handlers are supported to react to Python handle events. All these event handlers are called
with a single dictionary argument (`kwargs`) containing specific values related to the event.

Here are the `kwargs` entries common to all handlers:

`handle_context`

A [context object](hou/ViewerHandleContext.html "Represents the execution context of a Python viewer handle.") for accessing various information about the active
handle. This cache is also available as a class attribute.

`handle_parms`

A writable dictionary containing the names representing the [parameters and settings](handle_events.html#parms) bound to the handle.

`<menu item name>`

Entries containing the states associated with menu items, using the menu item name as the key.

The following tables list all event handlers by category along with specific `kwargs` entries if any.

#### UI 

Here are the `kwargs` entries common to all UI event handlers:

`ui_event`

Contains a [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.") instance with information about the event (for example, for a mouse event, the current mouse coordinates and whether a button was clicked).

| Method name | Notes |
| --- | --- |
| `onMouseEvent` | Called when a Python handle gadget is located or picked and dragged. See [mouse handling](handle_events.html#mouse). |
| `onMouseIndirectEvent` | Called when the mouse is dragged with  from anywhere in the viewport. See [indirect mouse handling](handle_events.html#mouse_indirect). |
| `onMouseWheelEvent` | Called when a a mouse scroll occurs. [hou.UIEventDevice.mouseWheel](hou/UIEventDevice.html#mouseWheel) returns `-1` or `1` depending on the scroll direction. See [mouse wheel handling](handle_events.html#wheel). |
| `onKeyEvent` | Called when a key is pressed. See [reading the keyboard device](state_events.html#keybdevice) for more. |
| `onKeyTransitEvent` | Called when a key transition event occurs. See [reading the keyboard device](state_events.html#keybdevice) for more. |
| `onMenuAction` | Called when the user selects a context menu item. See Python state [context menus](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.") for handling context menus.  `menu_item`: Contains the selected menu item name.  Note  This handler doesn’t get a `ui_event` entry in its `kwargs`. |
| `onMenuPreOpen` | Called before a context menu is opened. See [updating context menu](state_menus.html#updating_menu).  `menu_states`: The root or sub menu state value.  `menu_item_states`: All menu item state values of the menu about to open. |
| `onParmChangeEvent` | Called when a handle parameter or setting has been changed. See [handle parameter handling](handle_events.html#parms).  `parm_name`: The parameter or setting name that changed.  `parm_value`: The new parameter or setting value. For multiple component parameters, `parm_value` is set as a list. |

#### Drawing 

| Method name | Notes |
| --- | --- |

These methods are called when drawing events are generated. See [handle drawing](handle_events.html#drawing).

|  |  |
| --- | --- |
| `onDraw` | Called when Houdini needs to redraw the Python handle. The method is called when:   - The user causes an interactive event such as a mouse move and a mouse-click. - Houdini is forced to redraw the current viewport. |
| `onDrawSetup` | Called before `onDraw`. Typically used to scale the handle geometry components before drawing. |

#### Lifecycle 

| Method name | Notes |
| --- | --- |
| `onActivate` | Called when the handle is set to active, which can happen when:   - the handle has been created. - the viewport gets the focus back. - after using the camera tool. |
| `onDeactivate` | Called when the handle gets deactivated, which can happen when:   - a different state is selected or the user exits Houdini. - the user starts using the camera tool or the volatile selector. - the viewport loses focus. |
| `onLoadSettings` | Called when the handle settings have been loaded by Houdini and are ready to be processed. This method is typically used for processing all settings in batch as opposed to `onParmChangeEvent` which is called when a change happens on a single setting. `onLoadSettings` is called after `OnActivate`. |

### Undo support 

Houdini automatically generates items on the undo stack for handle and node parameter changes. However, if
custom undo support is needed you can use the [hou.undos](hou/undos.html) module and undo methods on [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") to
group undoable operations into one single entry on the undo stack. See [state undo support](state_undo.html "How to make actions within your custom state undo-able.") for details.

### Utilities 

Houdini provides various utility classes to help with the Python handle implementation. For example, utilities
such as `ColorOptions` and [hou.SceneViewer.hudInfo](hou/SceneViewer/hudInfo.html) are designed to be coherant with the Houdini standard, it
is strongly suggested to use them. See the [Python handle demos](python_handles.html#examples) for examples how to use them.

- `viewerhandle.utils.TransformAid`:

  The `TransformAid` handles transform operations for Python handles. Methods such as `updateTransform`
  and `toScreen` will compensate for the handle’s object transform when the viewport is set to world space.
- `viewerhandle.utils.DebugAid`:

  A utility class to help [debugging](python_handles.html#debug) Python handles.
- `resourceutils.ColorOptions`:

  Utility class for accessing the Houdini color options. See [gadget drawables](handle_gadgets.html#using) for more details.
- `resourceutils.DisplayGroup`:

  This class allows drawables to be displayed as groups in the viewport. For instance, this can be useful
  if you want to make a group of handle gadgets visible in a cycling fashion, similar to the Houdini transform modes key `Y`.
- `resourceutils.CursorLabel`:

  Uses this class when you want to display some text label around the cursor. This is pretty handy
  for Python handles, have a look at the `move_tool_demo` handle for details how to use this class.
- `resourceutils.DebugMenu`:

  Used by Houdini for creating a debug menu entry in a Python handle context menu. The [Viewer Handle Code Generator](../ref/windows/viewer_handle_codegen.html "Utility to generate Viewer Handle code.")
  actually uses it to create the handle’s context menu.

## Examples 

In addition to the code generator samples, you can experiment with python handles through example scenes. These scenes are
distributed with the `viewer_handle_demo` package and are located under `$HFS/package/viewer_handle_demo/scenes`. Load the
package into Houdini before using the scenes by clicking the *File|Load Examples* menu in the
[Viewer Handle Browser](../ref/windows/viewer_handle_browser.html "The Viewer Handle Browser window lets you list and manage python viewer handles loaded in Houdini.")

The example scenes can be loaded from the *Demo Viewer Handle* shelf tools or with the *File|Open…* menu in the main menubar.

The `viewer_handle_intro.hip` scene gives an introduction to python handle implementation, the scene will guide
you through the basic features of python handles.

The `move_tool_demo.hip` scene provides a much more complete and complex implementation example of a
python handle for translating/rotating/scaling a geometry.

The python handle examples are available in the *Viewer Handle Browser*, make sure to look them up.

## Using viewer handles 

There is almost no difference between the workflow used for controlling Python handles and
built-in handles. For instance, users should be able to use the UI features below when using either
built-in or Python handles:

- ![](../icons/TOOLS/handles.svg) button to display Python handles.
- Handle Parameter Dialog to access parameters and settings.
- Persistent Handle Editor to enable Python handles as persistent.
- ![](../icons/TOOLS/snap.svg) dialog to set snapping options for [draggers](hou/ViewerHandleDragger.html "Represents a dragger usable with Python viewer handles.").
- Camera zooming ![](../icons/TOOLS/zoom.svg) to adjust the [Python handle scaling](hou/ViewerHandleContext.html#scaleFactor).
- Animate Python handle parameters with key frames ![](../icons/PLAYBAR/set_key.svg).

Note

The Handle Preference dialog, however, is not meant for Python handles as this dialog was
designed to control the Houdini built-in handle preferences. Some of these preferences could be
exposed for Python handles in the future as we see fit.

## Inspecting viewer handles 

Houdini lets you view all registered Python handles with the [Viewer Handle Browser](../ref/windows/viewer_handle_browser.html "The Viewer Handle Browser window lets you list and manage python viewer handles loaded in Houdini.") window. The browser is similar to
the Viewer State Browser and offers pretty much the same features:

- Tree for browsing registered handles.
- Console for logging messages.
- Various operations for dumping the active handle class attributes.
- Viewer Handle Code Generator
- Support for editing and loading Python handles.

## Debugging tips 

The debugging capabilities available for Python handles are pretty much similar to the Python states ones, see the [debugging tips section](python_states.html#debug)
to learn more about these features.

### DebugAid 

The utility class `viewerhandle.utils.DebugAid` provides debug support for Python handles. This utility is convenient for logging messages in the Python handle
browser but also provides all the logging features currently available in the browser as methods:

- Inspect the active Python handle.
- Add markers in the console.
- Enable a debug trace.
- Enable logging console
- Reload the running Python handle.

```
import traceback
from viewerhandle.utils import DebugAid

class Handle(object):
    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)
        self.dbg = DebugAid(self)

    def onEnter(self, kwargs):
        # Inspect the handle
        self.dbg.marker()
        self.dbg.inspect()

        # start a trace
        self.dbg.trace()

    def onMouseEvent(self, kwargs):
        # Log the mouse position
        ui_event = kwargs["ui_event"]
        device = ui_event.device()

        self.dbg.marker()
        self.dbg.log("Mouse position x=", device.mouseX(), "y=", device.mouseY())

        # Log the current Python call stack
        self.dbg.log(''.join(traceback.format_stack()))
```

### Reloading handles 

Reloading Python handle modules from Houdini improves the development cycle. There are several ways
to reload a Python handle:

- If your source code is opened with the Houdini Python file editor, hit the `Accept` button.
- From one of the Viewer Handle Browser menus such as the `Reload` context menu in the browser tree.
- [hou.ui.reloadViewerHandle](hou/ui.html#reloadViewerHandle)
- [`viewerhandle.utils.DebugAid.reload`](python_handles.html#debug_aid)
- From the [Python Handle editor](../ref/windows/optype.html#viewer_handle) if your handle is embedded in an HDA.

Note

Reloading a Python handle will automatically exit the running Python state if an instance of the handle is
being used.

### Debug context menu 

Another way of adding debugging capabilities to your Python handle is to use a debug context menu.
The code generator has an option to generate a debug menu which gives access to the following
[Viewer Handle Browser](../ref/windows/viewer_handle_browser.html "The Viewer Handle Browser window lets you list and manage python viewer handles loaded in Houdini.") debugging features:

- `Logging`

  Enable or disable console logging. If enabled, messages logged with `self.log` or with the
  `DebugAid` utility are sent to the console.
- `Clear`

  Clear the logging console.
- `Inspect`

  Dump the content of the underlying Python handle in the console.
- `Trace`

  Enable or disable a debug trace. If enabled, a trace of the active Python handle are logged in the console.
- `Marker`

  Add a marker in the console to discriminate messages.

The code generated will add the debug menu as a sub-menu. If you wish to add the debug menu as a flat
menu, you can modify the code in `createViewerHandleTemplate` like this:

```
menu = hou.ViewerStateMenu(handle_type + "_menu", handle_label)
...

# Replace this ...
menu.addMenu(hu.createDebugMenu(handle_type))

# ... with this code
hu.addDebugEntriesToMenu(handle_type, menu)

...
```

## HOM API 

Here are a few of the `HOM` API related to Python handles.

- [hou.Handle](hou/Handle.html "Gives access to an handle bound to a viewer state.")
- [hou.GadgetDrawable](hou/GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.")
- [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.")
- [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")
- [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.")
- [hou.ViewerHandleDragger](hou/ViewerHandleDragger.html "Represents a dragger usable with Python viewer handles.")
- [hou.ViewerHandleContext](hou/ViewerHandleContext.html "Represents the execution context of a Python viewer handle.")
- [hou.ViewerHandleTemplate](hou/ViewerHandleTemplate.html "Class for registering a python viewer handle in Houdini.")
- [hou.ViewerStateMenu](hou/ViewerStateMenu.html "Builds a context menu for a viewer state.")
- [hou.ui.openViewerHandleCodeGenDialog](hou/ui.html#openViewerHandleCodeGenDialog)
- [hou.ui.registerViewerHandle](hou/ui.html#registerViewerHandle)
- [hou.ui.registerViewerHandleFile](hou/ui.html#registerViewerHandleFile)
- [hou.ui.reloadViewerHandle](hou/ui.html#reloadViewerHandle)
- [hou.ui.reloadViewerHandles](hou/ui.html#reloadViewerHandles)
- [hou.ui.unregisterViewerHandle](hou/ui.html#unregisterViewerHandle)
- [hou.ui.unregisterViewerHandleFile](hou/ui.html#unregisterViewerHandleFile)

Python viewer handles

[Python handle gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.")

---

# hou.Python handle gadgets

_Kind: unknown_



[Python scripting](index.html)

# Python handle gadgets

How to render a Viewer Handle in the viewport with gadget drawables.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Gadget drawable](#gadget-drawable) - [Using gadget drawables](#using) - [Gadgets and parameters binding](#binding) |

Python viewer handles

[Writing custom viewer handles in Python](python_handles.html "Viewer handles are custom handles for changing parameters interactively.")

[Python handle events](handle_events.html "How to listen for and react to Viewer Handle events.")

## Overview 

(See [Viewer handles](python_handles.html "Viewer handles are custom handles for changing parameters interactively.") for the basics of how to implement a Python handle.)

A *Gadget* is a geometry representing a visual component of a Python handle. For example, in a custom
translate handle, a gadget could be used to represent the handle pivot for translating an object. In a
slider handle, a gadget is a knob to change a parameter. A Python handle will typically use one or
several gadgets to render its visuals.

## Gadget drawable 

The [hou.GadgetDrawable](hou/GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") class represents a Python handle’s gadget. A gadget drawable is basically
a specialized geometry drawable API with extra locating and picking functionalities that are essential
for Python handles to identify which object the user is picking or which object under the cursor is
pointing at.

Like geometry drawables, drawable gadgets can be set with any mesh geometries supported in Houdini,
either by using [verbs](../model/verbs.html "Many geometry (SOP) nodes allow you to use them in Python scripts to generate geometry programmatically.") or even a geometry generated by a SOP network. However, for
performance reasons, it’s best to assign Python handle gadgets with geometries defined through verbs.

Unlike geometry drawables, a gadget drawable must be [registered](hou/ViewerHandleTemplate.html#bindGadget)
first before use. With this information, Houdini can create the gadget instances of a Python handle
by itself and perform the low-level picking and locating operations on the gadget’s underlying geometry.

For convenience, the gadget instances created by Houdini are stored in the [`handle_gadgets`](python_handles.html#init)
attribute of the Python handle class.

## Using gadget drawables 

Using gadget drawables is no different than using geometry drawables. Houdini makes it easier for the developer by creating
the gadget objects automatically. A python handle implementation will typically set its gadgets with a geometry and a proper
set of parameter values.

```
import resourceutils as ru

def createViewerHandleTemplate():
    handle_type = 'handle_example'
    handle_label = 'Handle example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)
    template.bindIcon('$HFS/houdini/pic/minimizedicon.pic')

    # Register the gadgets
    template.bindGadget( hou.drawableGeometryType.Line, "line" )
    template.bindGadget( hou.drawableGeometryType.Point, "point" )

    return template

class Handle(object):

    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)

        # Set the gadgets with the Houdini standard colors
        self.color_options = ru.ColorOptions(self.scene_viewer)

        # Set the "line" gadget
        sops = hou.sopNodeTypeCategory()
        verb = sops.nodeVerb("box")
        verb.setParms({"type" : 1, "divrate":(2,2,2), "size":(0.9,0.9,0.9)})
        geo = hou.Geometry()
        verb.execute(geo, [])

        # Houdini uses `draw_color` for normal drawing, `pick_color` to draw the gadget when picking 
        # is enabled and `locate_color` for highlighting the gadget. 
        self.line = self.handle_gadgets["line"]
        self.line.setParams({"draw_color":self.color_options.colorFromName("YaxesColor")})
        self.line.setParams({"pick_color":self.color_options.colorFromName("PickedHandleColor")})
        self.line.setParams({"locate_color":self.color_options.colorFromName("HandleLocateColor", alpha_name="HandleLocateAlpha")})
        self.line.setGeometry(geo)

        # Set the "point" gadget
        self.point = self.handle_gadgets["point"]
        verb.setParms({"type" : 1, "divrate":(2,2,2)})
        verb.execute(geo, [])

        self.point.setParams({"draw_color":self.color_options.colorFromName("XaxesColor")})
        self.point.setParams({"pick_color":self.color_options.colorFromName("PickedHandleColor")})
        self.point.setParams({"locate_color":self.color_options.colorFromName("HandleLocateColor", alpha_name="HandleLocateAlpha")})
        self.point.setParams({"radius":7.0})
        self.point.setGeometry(geo)

    def onDraw(self, kwargs):
        # draw each gadget
        draw_handle = kwargs["draw_handle"]

        self.line.draw(draw_handle)
        self.point.draw(draw_handle)
```

The `__init_` function uses a `resourceutils.ColorOptions` attribute for setting gadget colors. `ColorOptions`
is a utility class for retrieving Houdini standard colors. It is strongly suggested to use this utility
for selecting color values and make your Python handle coherent with other Houdini builtin handles.
Colors fetched with `resourceutils.ColorOptions` will also follow the viewport color scheme when the
background theme is modified.

[](../videos/picking_locating.mp4)

Tip

The glow setting used for locating the handle component is set by default but can be customized with
the `locate_glow` param, see [hou.GadgetDrawable](hou/GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") for details.

## Gadgets and parameters binding 

As for any builtin handles, node parameters can be bound to python handles either interactively with the [Handle Bindings](../ref/windows/optype.html#handles) dialog or
programmatically with a [python state](hou/ViewerStateTemplate.html#bindHandleStatic). The gadgets used in a python handle implementation to interact visually with the bound
parameter(s) will then be enabled for drawing, interacting, etc.

But what if the user chooses to bound only some of the python handle parameters and leaves the rest unbound ? The gadgets that require these “`unbound`” parameters in
a python handle implementation are of no use by the user since they can’t modify parameters, we certainly don’t want the user to believe these gadgets are still usable in the
viewport.

What the python handle implementation should do in this case is to simply hide these `"unbound"` gadgets. The way for a python handle to know if a gadget is available or not at
runtime is to provide a list of required parameters with [hou.ViewerHandleTemplate.bindGadget](hou/ViewerHandleTemplate.html#bindGadget). With this information in hand, Houdini will be able to make a gadget
available when **all** its required parameters are bound or make it unavailable otherwise.

Registering a gadget with its list of required handle parameters is optional but strongly recommended. It will make your handle more dynamic and friendly to users.

Here’s a more advanced example to demonstrate the implementation of a python handle with `"binding aware"` gadgets.

Note

The example seems a bit intimidating but the code used in `onMouseEvent` is very repetitive. This is done on purpose to better show the detail of a python handle implementation.

```
import resourceutils as ru

def createViewerHandleTemplate():
    handle_type = kwargs["type"].definition().sections()["ViewerHandleName"].contents()    
    handle_label = 'Handle example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)
    template.bindIcon('$HFS/houdini/pic/minimizedicon.pic')

    # Register the handle parameters
    template.bindParameter( hou.parmTemplateType.Float, name="X", default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="Y", default_value=0.0 )

    # Register the gadgets with a list of required handle parameters
    template.bindGadget( hou.drawableGeometryType.Line, "x_gadget", parms=["X"] )
    template.bindGadget( hou.drawableGeometryType.Line, "y_gadget", parms=["Y"] )

    # Export the parameters to Houdini
    template.exportParameters(["X","Y"])

    return template

class Handle(object):

    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)

        self.current_pos = hou.Vector3()
        self.xy_dragger = hou.ViewerHandleDragger("xy_dragger")

        # Set the gadgets with the Houdini standard colors
        self.color_options = ru.ColorOptions(self.scene_viewer)

        # Initialize the gadgets only if they are available
        sop_cat = hou.sopNodeTypeCategory()

        self.x_gadget = self._gadget("x_gadget")
        if self.x_gadget:
            verb = sop_cat.nodeVerb("line")
            verb.setParms(
                {   "origin" : (0,0,0),
                    "dir" : (1,0,0),
                    "dist": 1.0,
                    "points": 2
                })
            geo = hou.Geometry()        
            verb.execute(geo, [])

            self.x_gadget.setParams({"draw_color":self.color_options.colorFromName("XaxesColor")})
            self.x_gadget.setGeometry(geo)

        self.y_gadget = self._gadget("y_gadget")
        if self.y_gadget:
            verb = sop_cat.nodeVerb("line")
            verb.setParms(
                {   "origin" : (0,0,0),
                    "dir" : (0,1,0),
                    "dist": 1.0,
                    "points": 2
                })
            geo = hou.Geometry()        
            verb.execute(geo, [])

            self.y_gadget.setParams({"draw_color":self.color_options.colorFromName("YaxesColor")})
            self.y_gadget.setGeometry(geo)

    def _gadget(self, gadget_name):
        try:
            return self.handle_gadgets[gadget_name]
        except:
            return None

    def _showGadget(self, value):
        if self.x_gadget:
            self.x_gadget.show(value)

        if self.y_gadget:
            self.y_gadget.show(value)

    def onActivate(self, kwargs):
        self._showGadget.show(True)

    def onDeactivate(self, kwargs):
        self._showGadget.show(False)

    def onMouseEvent(self, kwargs):

        ui_event = kwargs["ui_event"]
        reason = ui_event.reason()

        consumed = False

        # current_gadget_name should be set to None if the gadget is not available.
        current_gadget_name = self.handle_context.gadget()
        current_gadget = self._gadget(current_gadget_name)

        if current_gadget_name in ["x_gadget"]:

            # Handle the x gadget
            if reason == hou.uiEventReason.Start:

                # Move along x axis
                self.xy_dragger.startDragAlongLine(ui_event, self.current_pos, 
                    hou.Vector3(1, 0, 0))
                current_gadget.show(True)

                if self.y_gadget:
                    self.y_gadget.show(False)

            elif reason in [hou.uiEventReason.Changed, hou.uiEventReason.Active]:
                drag_values = self.xy_dragger.drag(ui_event)
                delta_pos = drag_values["delta_position"]

                # update the handle parms while dragging
                self.current_pos += delta_pos
                self.handle_parms["X"]["value"] += delta_pos[0]

                # update the gadget transform
                xform = current_gadget.transform() * hou.hmath.buildTranslate(delta_pos)
                current_gadget.setTransform(xform)

                if reason == hou.uiEventReason.Changed:
                    # ends dragging     
                    self.xy_dragger.endDrag()

                    if self.y_gadget:
                        xform = hou.hmath.buildTranslate(self.current_pos)
                        self.y_gadget.setTransform(xform)                                        
                        self.y_gadget.show(True)

            consumed = True

        elif current_gadget_name in ["y_gadget"]:

            # Handle the y gadget
            if reason == hou.uiEventReason.Start:

                # Move along y axis
                self.xy_dragger.startDragAlongLine(ui_event, self.current_pos, 
                    hou.Vector3(0, 1, 0))
                current_gadget.show(True)

                if self.x_gadget:
                    self.x_gadget.show(False)

            elif reason in [hou.uiEventReason.Changed, hou.uiEventReason.Active]:
                drag_values = self.xy_dragger.drag(ui_event)
                delta_pos = drag_values["delta_position"]

                # update the handle parms while dragging
                self.current_pos += delta_pos
                self.handle_parms["Y"]["value"] += delta_pos[1]

                # update the gadget transform
                xform = current_gadget.transform() * hou.hmath.buildTranslate(delta_pos)
                current_gadget.setTransform(xform)

                if reason == hou.uiEventReason.Changed:
                    # ends dragging
                    self.xy_dragger
                    self.xy_dragger.endDrag()

                    # update the x gadget line
                    if self.x_gadget:
                        xform = hou.hmath.buildTranslate(self.current_pos)
                        self.x_gadget.setTransform(xform)                    
                        self.x_gadget.show(True)

            consumed = True

        return consumed

    def onDraw(self, kwargs):
        # draw each gadget
        draw_handle = kwargs["draw_handle"]

        if self.x_gadget:
            self.x_gadget.draw(draw_handle)

        if self.y_gadget:
            self.y_gadget.draw(draw_handle)
```

The following example uses a modular approach to simplify the implementation of the previous example.

```
import resourceutils as ru

def createViewerHandleTemplate():
    handle_type = kwargs["type"].definition().sections()["ViewerHandleName"].contents()    
    handle_label = 'Handle modular example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)
    template.bindIcon('$HFS/houdini/pic/minimizedicon.pic')

    # Register the handle parameters
    template.bindParameter( hou.parmTemplateType.Float, name="X", default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="Y", default_value=0.0 )

    # Register the gadgets with a list of required handle parameters
    template.bindGadget( hou.drawableGeometryType.Line, "x_gadget", parms=["X"] )
    template.bindGadget( hou.drawableGeometryType.Line, "y_gadget", parms=["Y"] )

    # Export the parameters to Houdini
    template.exportParameters(["X","Y"])

    return template

class Handle(object):

    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)

        self.xform = hou.Matrix4(1)
        self.gadgets = []

        self.gadgets.append(LineGadget(self, self.scene_viewer, 
            {   "gadget_name": "x_gadget",
                "gadget_dir": hou.Vector3(1,0,0),
                "gadget_color": "XaxesColor",
                "parm_name": "X",
                "parm_index": 0
            })
        )

        self.gadgets.append(LineGadget(self, self.scene_viewer, 
            {   "gadget_name": "y_gadget",
                "gadget_dir": hou.Vector3(0,1,0),
                "gadget_color": "YaxesColor",
                "parm_name": "Y",
                "parm_index": 1
            })
        )

    def onActivate(self, kwargs):
        for gadget in self.gadgets:
            gadget.show(True)

    def onDeactivate(self, kwargs):
        for gadget in self.gadgets:
            gadget.show(False)

    def onDraw(self, kwargs):
        draw_handle = kwargs["draw_handle"]
        for gadget in self.gadgets:
            gadget.onDraw(draw_handle) 

    def onMouseEvent(self, kwargs):

        ui_event = kwargs["ui_event"]
        reason = ui_event.reason()
        current_gadget_name = self.handle_context.gadget()

        for gadget in self.gadgets:
            if reason == hou.uiEventReason.Start:
                gadget.onBeginInteracting(kwargs, current_gadget_name)

            elif reason in [hou.uiEventReason.Changed, hou.uiEventReason.Active]:
                gadget.onInteracting(kwargs, current_gadget_name)

                if reason == hou.uiEventReason.Changed:
                    gadget.onEndInteracting(kwargs, current_gadget_name)

        return True

class LineGadget(object):
    """ Implement the support for a line dragging gadget.
    """
    def __init__(self, handle, scene_viewer, parms):
        super(LineGadget,self).__init__()

        self.handle = handle
        self.scene_viewer = scene_viewer
        self.dragger = hou.ViewerHandleDragger("dragger")
        self.gadget_dir = parms["gadget_dir"]
        self.gadget_name = parms["gadget_name"]
        self.gadget_color = parms["gadget_color"]
        self.parm_name = parms["parm_name"]
        self.parm_index = parms["parm_index"]

        self.color_options = ru.ColorOptions(self.scene_viewer)

        # Initialize the gadget only if available        
        try:
            self.gadget = self.handle.handle_gadgets[self.gadget_name]
        except:
            self.gadget = None

        if self.gadget:
            sop_cat = hou.sopNodeTypeCategory()        
            verb = sop_cat.nodeVerb("line")
            verb.setParms(
                {   "origin" : (0,0,0),
                    "dir" : (self.gadget_dir[0],self.gadget_dir[1],self.gadget_dir[2]),
                    "dist": 1.0,
                    "points": 2
                })
            geo = hou.Geometry()        
            verb.execute(geo, [])

            self.gadget.setParams({"draw_color": self.color_options.colorFromName(self.gadget_color)})
            self.gadget.setGeometry(geo)

    def _accept(self, gadget_name):
        return gadget_name == self.gadget_name

    def show(self, value):
        try:
            self.gadget.show(value)
        except:
            pass

    def onBeginInteracting(self, kwargs, gadget_name):        
        if not self._accept(gadget_name):
            self.show(False)
            return False

        ui_event = kwargs["ui_event"]
        current_pos = self.handle.xform.extractTranslates()
        self.dragger.startDragAlongLine(ui_event, current_pos, self.gadget_dir)
        self.show(True)

        return True

    def onInteracting(self, kwargs, gadget_name):
        if not self._accept(gadget_name):
            return False

        ui_event = kwargs["ui_event"]
        drag_values = self.dragger.drag(ui_event)
        delta_pos = drag_values["delta_position"]

        self.handle.handle_parms[self.parm_name]["value"] += delta_pos[self.parm_index]

        # update the gadget transform
        xform = self.gadget.transform() * hou.hmath.buildTranslate(delta_pos)
        self.gadget.setTransform(xform)
        self.handle.xform = xform

        return True

    def onEndInteracting(self, kwargs, gadget_name):
        if not self._accept(gadget_name):
            if self.gadget:
                current_pos = self.handle.xform.extractTranslates()
                xform = hou.hmath.buildTranslate(current_pos)
                self.gadget.setTransform(xform)                    
                self.gadget.show(True)

            return False

        self.dragger.endDrag()

        return True

    def onDraw(self, draw_handle):
        try:
            self.gadget.draw(draw_handle)
        except:
            pass
```

Python viewer handles

[Writing custom viewer handles in Python](python_handles.html "Viewer handles are custom handles for changing parameters interactively.")

[Python handle events](handle_events.html "How to listen for and react to Viewer Handle events.")

---

# hou.Python handle events

_Kind: unknown_



[Python scripting](index.html)

# Python handle events

How to listen for and react to Viewer Handle events.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Mouse handling](#mouse-handling)    - [onMouseEvent](#mouse)   - [onMouseIndirectEvent](#mouse_indirect)   - [onMouseWheelEvent](#wheel) - [Parameters](#parms)    - [Responding to parameter changes](#parm_handler)   - [Accessing parameter values](#parm_values) - [Drawing](#drawing) |

Python viewer handles

[Python handle gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.")

## Overview 

(See [Viewer handles](python_handles.html "Viewer handles are custom handles for changing parameters interactively.") for the basics of how to implement a Python handle.)

To properly support node parameter changes interactively, Python handles should interpret
various low-level events like mouse moves, mouse clicks and parameter changes. Other UI events support
like keyboard and menu events is also possible, see the [input events](state_events.html#input_events)
documentation for more details.

## Mouse handling 

Houdini lets you handle mouse events with three different handlers: `onMouseEvent`,`onMouseIndirectEvent` and `onMouseWheelEvent`.

### onMouseEvent 

The handler is used for implementing most of your Python handle interactive workflow.

- `onMouseEvent` lets you handle ![](../icons/KEYS/LMB.svg "LMB") and ![](../icons/KEYS/MMB.svg "MMB") events when the mouse is over a [handle gadget](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.").
- `onMouseEvent` is always processed before the active state’s `onMouseEvent`.
- Use [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.") (`kwargs["ui_event"]`) to track down low-level mouse interactions, detect mouse downs, etc…
- Use [hou.ViewerHandleContext](hou/ViewerHandleContext.html "Represents the execution context of a Python viewer handle.") (`self.handle_context`) to access the state of a gadget.
- Before calling `onMouseEvent`, Houdini does a pass to find out which geometry is under the mouse and updates `self.handle_context`
  with the (active) gadget associated to the geometry. There is no need to implement a geometry intersection to find the gadget by yourself.
- The active gadget can then be accessed from `self.handle_context` in `onMouseEvent` to choose which action to execute.
- Python handle actions can be implemented with [hou.ViewerHandleDragger](hou/ViewerHandleDragger.html "Represents a dragger usable with Python viewer handles.") to constrain mouse movements along axes, planes or across the construction grid.

Here’s an example to demonstrate how to translate parameters with a handle dragger and gadget.

```
import viewerhandle.utils as hu

def createViewerHandleTemplate():
    handle_type = 'handle_example'
    handle_label = 'Handle example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)

    # Define the handle parameters
    template.bindParameter( hou.parmTemplateType.Float, name="tx", label="Tx", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="ty", label="Ty", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="tz", label="Tz", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )

    # Export all parameters
    template.exportParameters(["tx", "ty", "tz"])

    # Bind the pivot gadget
    template.bindGadget( hou.drawableGeometryType.Face, "pivot" )

    return template    

class Handle(base_class.Handle):
    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)

        # Creates a dragger for translating the handle
        self.translate_dragger = hou.ViewerHandleDragger("translate_dragger")

        # Utility class to support the handle transform operations
        self.xform_aid = hu.TransformAid(self, parm_names={"translate":["tx","ty","tz"]})

def onMouseEvent( self, kwargs ):
    """ Called when a gadget is picked and dragged.
    """

    # Get the active gadget being located or picked.
    if self.handle_context.gadget() == "pivot":

        ui_event = kwargs["ui_event"]
        reason = ui_event.reason()

        # The pivot gadget is what the user drags to change the translate parameters.
        if reason == hou.uiEventReason.Start:
            # Get the the handle tx,ty,tz parameters as a hou.Vector3 object
            handle_pos = self.xform_aid.parm3("translate")

            # Start the handle translate with a hou.ViewerHandleDragger object. 
            # The dragger has various methods for specialized operations such as 
            # dragging along a line or along a plane. Here we just move the pivot 
            # in world space.
            self.translate_dragger.startDrag(ui_event, handle_pos)

        elif reason in [hou.uiEventReason.Changed, hou.uiEventReason.Active]:
            # drag the pivot continously
            drag_values = self.translate_dragger.drag(ui_event)

            # Update the handle tx, ty, tz parameters with the position returned by the dragger.
            self.xform_aid.addToParm3("translate", drag_values["delta_position"])

            # Note: The transform will be computed in onDrawSetup.

            if reason == hou.uiEventReason.Changed:
                # We are done, exit the drag.
                self.translate_dragger.endDrag()                   

        # Consume the event
        return True

    return False
```

This implementation pattern is pretty generic and can be reused for most of your Python handles.
Since `onMouseEvent` is always called when a gadget is picked, there is no need to check if the mouse
is down first, instead you check which gadget is `active` and acts upon it.

`hou.uiEventReason.Start` tells us the mouse was pressed down, you need to setup the dragger at this
point by calling `startDrag` with the handle `translate` position [(xyz parameters)](handle_events.html#parms).

We should call the `drag` method when the UI event is set to `hou.uiEventReason.Changed` or `hou.uiEventReason.Active`,
and update the handle’s `translate` parameters with the delta value returned by the dragger. Once the mouse
has been released (`hou.uiEventReason.Changed`), we terminate the dragger with a call to `endDrag`.

You probably notice that `self.handle_context` is not explicitly created in the `__init__` function.
This is a class attribute created by Houdini, you don’t need to create one yourself. `self.handle_context`
is set with a `hou.ViewerHandleContext` object which holds the state of gadgets with regards to picking
and locating. This object is managed by Houdini to make sure it is constantly updated with the latest
contextual information.

### onMouseIndirectEvent 

This handler is used for handling ![](../icons/KEYS/MMB.svg "MMB") events if the mouse is not located over one of the python
handle gadgets.

- `onMouseIndirectEvent` is called for the handle closest to the mouse.
- Use [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.") (`kwargs["ui_event"]`) to track down low-level mouse interactions.
- Houdini will only call `onMouseIndirectEvent` for the following events: `hou.uiEventReason.Start`, `hou.uiEventReason.Active`, `hou.uiEventReason.Changed`.
- Dragging the mouse with ![](../icons/KEYS/LMB.svg "LMB") or ![](../icons/KEYS/RMB.svg "RMB") will not trigger the handler.
- `onMouseIndirectEvent` must return True when the event has been consumed.

This example demonstrates how to translate the handle by dragging the mouse with ![](../icons/KEYS/MMB.svg "MMB").

```
import viewerhandle.utils as hu

def createViewerHandleTemplate():
    handle_type = 'handle_example'
    handle_label = 'Handle example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)

    # Define the handle parameters
    template.bindParameter( hou.parmTemplateType.Float, name="tx", label="Tx", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="ty", label="Ty", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="tz", label="Tz", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )

    # Export all parameters
    template.exportParameters(["tx", "ty", "tz"])

    # Bind the pivot gadget
    template.bindGadget( hou.drawableGeometryType.Face, "pivot" )

    return template    

class Handle(base_class.Handle):
    PIVOT_SIZE = 0.3

    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)

        # Creates a dragger for translating the handle
        self.translate_dragger = hou.ViewerHandleDragger("translate_dragger")

        # Utility class to support the handle transform operations
        self.xform_aid = hu.TransformAid(self, parm_names={"translate":["tx","ty","tz"]})

        # Pivot gadget
        sops = hou.sopNodeTypeCategory()
        verb = sops.nodeVerb("box")
        psize = Handle.PIVOT_SIZE
        verb.setParms(
            {   "type" : 1,
                "size" : (psize,psize,psize),
                "divrate": (2,2,2)
            })
        pivot = hou.Geometry()
        verb.execute(pivot, [])
        self.pivot = self.handle_gadgets["pivot"]
        self.pivot.setGeometry(pivot)
        self.pivot.show(True)

def onMouseInteractEvent(self, kwargs):
    """ Called when the mouse is dragged with MMB.
    """

    ui_event = kwargs["ui_event"]
    reason = ui_event.reason()

    consumed = False        

    # The example moves the pivot when MMB is down. 
    #
    # The implementation is not that different from `onMouseEvent`. 
    #
    # We don't need to check for the active gadget as the mouse cannot 
    # be over a gadget when onMouseInteractEvent is called.
    #
    # Using a "constraint free" dragger will compute the handle position 
    # relative to the world space position under the mouse.

    if reason == hou.uiEventReason.Start:
        # Get the handle tx,ty,tz parameters as a hou.Vector3 object
        handle_pos = self.xform_aid.parm3("translate")

        # init the dragger
        self.translate_dragger.startDrag(ui_event, handle_pos)

        consumed = True

    elif reason in [hou.uiEventReason.Changed, hou.uiEventReason.Active]:
        # drag the pivot continously
        drag_values = self.translate_dragger.drag(ui_event)

        # Update the handle tx, ty, tz parameters with the position returned by the dragger.
        self.xform_aid.addToParm3("translate", drag_values["delta_position"])

        # Note: The transform will be computed in onDrawSetup.

        if reason == hou.uiEventReason.Changed:
            # We are done, exit the drag.
            self.translate_dragger.endDrag()

        consumed = True

    return consumed

def onMouseEvent( self, kwargs ):
    """ Called when a gadget is picked and dragged.
    """

    consumed = False        

    # Get the active gadget being located or picked.
    if self.handle_context.gadget() == "pivot":

        ui_event = kwargs["ui_event"]
        reason = ui_event.reason()

        # The pivot gadget is what the user drags to change the translate parameters.
        if reason == hou.uiEventReason.Start:
            # Get the the handle tx,ty,tz parameters as a hou.Vector3 object
            handle_pos = self.xform_aid.parm3("translate")

            # Start the handle translate with a hou.ViewerHandleDragger object. 
            # The dragger has various methods for specialized operations such as 
            # dragging along a line or along a plane. Here we just move the pivot 
            # in world space.
            self.translate_dragger.startDrag(ui_event, handle_pos)

            consumed = True

        elif reason in [hou.uiEventReason.Changed, hou.uiEventReason.Active]:
            # drag the pivot continously
            drag_values = self.translate_dragger.drag(ui_event)

            # Update the handle tx, ty, tz parameters with the position returned by the dragger.
            self.xform_aid.addToParm3("translate", drag_values["delta_position"])

            # Note: The transform will be computed in onDrawSetup.

            if reason == hou.uiEventReason.Changed:
                # We are done, exit the drag.
                self.translate_dragger.endDrag()                   

            consumed = True

    return consumed

def onDraw( self, kwargs ):
    self.pivot.draw(kwargs["draw_handle"])
```

### onMouseWheelEvent 

Responding to the mouse wheel is achieved with `onMouseWheelEvent`. This handler works pretty much the
same as the Python state [`onMouseWheelEvent`](state_events.html#wheel) handler.

There is an important difference between the two however. The Python handle’s `onMouseWheelEvent`
handler is only called on located gadgets, hence the mouse cursor should always be over a gadget for a
mouse wheel event to be fired. Sometimes, keeping the mouse over a located gadget can be finicky, so
you might want to design your Python handle accordingly, with either a dedicated or a stationary gadget
to enable a mouse wheel event.

Also, Houdini always call the Python handle’s `onMouseWheelEvent` before the Python state’s
`onMouseWheelEvent` handler. Make sure the Python handle’s `onMouseWheelEvent` consumes the event
to avoid processing the Python state’s handler by mistake.

## Parameters 

Parameters are an important part of a Python handle. Without parameters, a Python handle cannot be used
for changing node parameters in the viewport.

Defining the handle parameters is part of the registration process, use [hou.ViewerHandleTemplate.bindParameter](hou/ViewerHandleTemplate.html#bindParameter)
to add parameters to a Python handle template. All defined parameters can then be manipulated in the viewport
interactively only if they have been properly exported. Parameters are exported with
[hou.ViewerHandleTemplate.exportParameters](hou/ViewerHandleTemplate.html#exportParameters), this step allows Python states to [bind](state_handles.html "How to bind handles to your state and react to user interaction with the handles.")
a Python handle parameters to a node parameters. If you choose not to export a specific parameter, it
will not be available to the outside.

In addition to Python handle parameters, you can also add *setting* parameters to a Python handle with
[hou.ViewerHandleTemplate.bindSetting](hou/ViewerHandleTemplate.html#bindSetting). These `setting` parameters are typically used as configuration
settings for a Python handle. For instance, you might want to create a setting parameter to hold different
color values for a gadget or a scaling value, etc… Python handle parameters and settings can be modified
from the `Handle Parameter Dialog` and from the Python handle’s [`handle_parms`](python_handles.html#init)
class attribute. However, `setting` parameters are not exportable and therefore cannot be changed interactively
from the viewport.

Note

Parameter and setting values are saved with the scene and restored to the last saved value when the scene is loaded back.

### Responding to parameter changes 

Use the `onParmChangeEvent` handler to respond to parameter changes. Houdini calls the handler after
a Python handle’s parameter or setting parameter has been changed. For more details see [`onParmChangeEvent`](state_parameters.html "How to bind parameters to your state and react to parameter change.").

This sample demonstrates how to define the parameters of a Python handle and respond to parameter changes.

```
import viewerhandle.utils as hu

def createViewerHandleTemplate():
    handle_type = 'handle_example'
    handle_label = 'Handle example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)

    # Handle parameters are typically used for controlling gadgets and binding node parms.
    template.bindParameter( hou.parmTemplateType.Float, name="tx", label="Tx", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="ty", label="Ty", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="tz", label="Tz", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )

    # ... they also need to be exported, export only the ones you want Houdini to use. 
    # The exported parameters can be used in a python state for binding node parameters 
    # e.g. hou.ViewerStateTemplate.bindHandleStatic.
    template.exportParameters(["tx", "ty", "tz"])

    # Settings are parameters used for controlling the handle behavior.
    template.bindSetting( hou.parmTemplateType.Toggle, name="face", label="Face", default_value=True, align=True )
    template.bindSetting( hou.parmTemplateType.Toggle, name="wire", label="Wire", default_value=True, align=True )
    template.bindSetting( hou.parmTemplateType.Toggle, name="pivot", label="Pivot", default_value=True, align=True )
    template.bindSetting( hou.parmTemplateType.Toggle, name="knob", label="Knob", default_value=True, align=False )

    # Bind gadgets 
    template.bindGadget( hou.drawableGeometryType.Face, "pivot" )
    template.bindGadget( hou.drawableGeometryType.Face, "face" )
    template.bindGadget( hou.drawableGeometryType.Line, "wire" )
    template.bindGadget( hou.drawableGeometryType.Point, "knob" )

    return template    

class Handle(base_class.Handle):
    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)
        self.xform_aid = hu.TransformAid(self, parm_names={"translate":["tx","ty","tz"]})

        # skip gadget initialization for brevity

    def onParmChangeEvent(self, kwargs):
        """
        Called when a handle parameter or setting has changed.
        """
        parm_name = kwargs['parm_name']
        parm_value = kwargs['parm_value']

        if parm_name in ["tx","ty","tz"]:
            # update the handle transform with the new values
            self.xform_aid.updateTransform()
        elif parm_name == "face":
            kwargs["handle_gadgets"]["face"].show(parm_value)
        elif parm_name == "wire":
            kwargs["handle_gadgets"]["wire"].show(parm_value)
        elif parm_name == "pivot":
            kwargs["handle_gadgets"]["pivot"].show(parm_value)
        elif parm_name == "knob":
            kwargs["handle_gadgets"]["knob"].show(parm_value)

        # update the viewport
        self.scene_viewer.curViewport().draw()
```

### Accessing parameter values 

Python handle’s parameters and settings can be accessed from the [handle\_parms](python_handles.html#init)
dictionary. The dictionary is accessible from any Python handle handlers.

```
def createViewerHandleTemplate():
    handle_type = 'handle_example'
    handle_label = 'Handle example'
    handle_cat = [hou.sopNodeTypeCategory()]

    template = hou.ViewerHandleTemplate(handle_type, handle_label, handle_cat)
    template.bindFactory(Handle)

    # Handle parameters.
    template.bindParameter( hou.parmTemplateType.Float, name="tx", label="Tx", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="ty", label="Ty", 
        min_limit=-10.0, max_limit=10.0, default_value=1.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="tz", label="Tz", 
        min_limit=-10.0, max_limit=10.0, default_value=0.0 )
    template.bindParameter( hou.parmTemplateType.Float, name="float3"", label="Float 3", 
        min_limit=-10.0, max_limit=10.0, default_value=[1.0,1.0,1.0], num_components=3 )

    # Handle settings.
    template.bindSetting( hou.parmTemplateType.Toggle, name="ui_guides", label="Draw UI guides", default_value=True)

    return template    

class Handle(object):
    def __init__(self, **kwargs):
        self.__dict__.update(kwargs)

    def onActivate(self, kwargs):
        self.log("Handle tx parm value", kwargs["handle_parms"]["tx"]["value"])
        self.log("Handle ty parm value", kwargs["handle_parms"]["ty"]["value"])
        self.log("Handle tz parm value", kwargs["handle_parms"]["tz"]["value"])
        self.log("Handle float3 parm value", kwargs["handle_parms"]["float3"]["value"])
        self.log("UI guides value", kwargs["handle_parms"]["ui_guides"]["value"])

# output
'Handle tx parm value' 0.0 
'Handle ty parm value' 1.0 
'Handle tz parm value' 0.0 
'Handle float3 parm value' [1.0, 1.0, 1.0] 
'UI guides value' 1
```

## Drawing 

A Python handle uses up to 2 drawing handlers:

- `onDraw`:

  Used for drawing the Python handle gadgets and other drawables. It is pretty straight forward to
  implement and should basically delegate to the handle gadgets and drawables `draw` method. The handler
  is similar to the Python states [`onDraw`](python_states.html#draw) handler.
- `onDrawSetup`:

  Python handles need to be scaled dynamically in order to maintain a fixed size independent
  of the current camera position. `onDrawSetup` is typically used for computing the handle scale
  with the help of [hou.ViewerHandleContext.scaleFactor](hou/ViewerHandleContext.html#scaleFactor). With a newly computed scale value,
  Python handles should also update their transformation matrices along with their drawable guides
  transformation matrices.

```
def onDrawSetup(self, kwargs):
    # Use the current handle position to compute the scale value
    hpos = self.xform_aid.parm3("translate")

    # Compute the scale value 
    fixed_scale_value = 100.0
    scale = self.handle_context.scaleFactor(hpos)*fixed_scale_value

    # Rebuild the handle transform matrix with the new scale
    xform = self.xform_aid.updateTransform(s=[scale,scale,scale])

    # Update the gadgets transform
    kwargs["handle_gadgets"]["face"].setTransform(xform)
    kwargs["handle_gadgets"]["wire"].setTransform(xform)
    kwargs["handle_gadgets"]["pivot"].setTransform(xform)
    kwargs["handle_gadgets"]["knob"].setTransform(xform)
```

Python viewer handles

[Python handle gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables.")

---
