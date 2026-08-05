# Python viewer states

# hou.Writing custom viewer states in Python

_Kind: unknown_



[Python scripting](index.html)

# Writing custom viewer states in Python

A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview)    - [Limitations](#limitations) - [State names](#state-names) - [Tool + state vs. self-contained state](#tool-state-vs-self-contained-state) - [Installing a state in Houdini](#install)    - [Embedding a state in an asset](#embed)   - [Loading a state from the Houdini path](#file) - [Implementing the state](#impl)    - [Initializer (required)](#init)   - [Event handlers](#handlers)      - [Lifecycle event handlers](#lifecycle)     - [UI event handlers](#ui_event_handlers)     - [Handle event handlers](#dynamic_handle_handlers)     - [Selection event handlers](#selection_event_handlers)     - [Drag and Drop event handlers](#drag_drop_event_handlers)     - [Drawing event handlers](#draw) - [Inspecting viewer states](#inspecting-viewer-states) - [Debugging tips](#debug)    - [Tracing Python states execution](#tracing-python-states-execution)   - [log method](#log-method)   - [DebugAid](#debugaid)   - [Python print function](#python-print-function)   - [hou.SceneViewer.setPromptMessage](#hou-sceneviewer-setpromptmessage)   - [hou.ui.displayMessage](#hou-ui-displaymessage) - [Reloading states](#reloading-states) - [Debug context menu](#debug_menu) - [Examples](#examples) - [HOM API](#hom-api) |

Python viewer states

[Python state creating and editing nodes](state_node.html "How to implement a state that manipulates a node.")

## Overview 

Viewer states control interaction in the viewport. For example, the ![](../icons/TOOLS/rotate.svg) Rotate tool is a view state. The ![](../icons/TOOLS/handles.svg) Handles tool allows access to the viewer state associated with the current node. Houdini lets you [create](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") and [register](hou/ui.html#registerViewerState) your own custom view states in Python.

A custom state can, for example:

- [Display handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.") and let the user manipulate the handles to change parameters or settings.
- [Interact with geometry](state_events.html "How to listen for and respond to direct UI input.") to, for example, let you draw on a surface, or display information about what’s under the mouse cursor.
- [Display guide](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.") geometry.
- Respond to user interaction with [state parameters](state_parameters.html "How to bind parameters to your state and react to parameter change.").

- [Let the user select](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .") geometry.
- Display a [custom right-click menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.")
- Respond to low-level mouse, keyboard, and tablet [events](state_events.html "How to listen for and respond to direct UI input.").
- Wrap changes in [undo blocks](state_undo.html "How to make actions within your custom state undo-able.").
- Run across multiple [context-levels](hou/ViewerStateTemplate.html#__init__).

A [Houdini digital asset](../assets/index.html "Digital assets let you create reusable nodes and tools from existing networks.") can specify a state (for the ![](../icons/TOOLS/handles.svg) Handles tool to use when a node of that type is current). Eventually you will be able to programmatically enter a state by calling [hou.SceneViewer.setCurrentState](hou/SceneViewer.html#setCurrentState), for example in a shelf tool script (for tools that don’t create a node, such as an inspection tool).

To start playing with the code right away, see [implementing a state](python_states.html#impl) below, which shows how to implement, register, and launch a minimal viewer state.

Tip

To see viewer states in action, check out the demo scene and asset files under `$HH/viewer_states/examples`. These samples provide a detailed coverage of the viewer state features.

### Limitations 

- Currently Python states are available in the following contexts: **SOP** (geometry), **OBJ**, **DOP** and **LOP** levels.
- Handles cannot be bound to nodeless states.

## State names 

A state has an internal *name* and a human readable *label* that appears in the UI. If you create a new custom state, the internal name you choose must be unique: if two authors use the same state name, one of the states will fail to register. If you consider that a state or asset you create might someday be shared with other users/studios or even sold as a product, you should take the time to ensure proper uniqueness.

There is the additional complication that Houdini automatically creates generic states for each asset, so you can’t use the name of an existing node type as a state name.

- If the state is shared between more than one node, or not tied to a node, you must still ensure that the state name does not conflict with the generic state of any asset. The best way to do this is to incorporate the same namespace string you would use for an asset.

  For example, if you work at the Example.com movie studio and use `examplecom::` as the namespace prefix for your assets, when you want to create a “scrub” state, you would use the state name `examplecom::scrub`.
- State names do not have the same character restrictions as node type names and node names. A state name is more or less an arbitrary string.
- You may need to use the name as a file/directory name (for example, if you're [storing the code in a file](python_states.html#file))

## Tool + state vs. self-contained state 

Many, if not most “native” Houdini node states do not handle their own selection or create the node. Instead, they rely on a shelf tool script to ask for a selection and create the node. The state is then simply responsible for displaying handles.

You can use this workflow with a custom Python state as well, especially when the state is closely associated with an asset. You can [write a Shelf tool script](python_states.html#tool) to ask for a selection and create the node (and filling in the node’s **Group** field with the selection).

Alternatively, your state can be self contained: it can create a node when invoked from the viewer and have its own selector.

(If your state doesn’t require a node (for example, an inspector-type tool), see [writing nodeless state](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.") for more information.)

- If you need to ask for more than one type of selections (for example, “Select some curves” followed by “Select some points on those curves”), use a tool script. Currently, a Python state can only accept a single type of selection.
- If the code needs to know what’s in the selection *before* it creates the node, use a tool script.

See [working with a node](state_node.html "How to implement a state that manipulates a node.") for more information on manipulating a node instance in a state.

## Installing a state in Houdini 

The most convenient and easiest way of creating and installing a viewer state in Houdini is to use the [Viewer State Code Generator](../ref/windows/optype.html#viewer_state_codegen)
dialog. This code generator will get you a fully functional state in no time and will help you understand all the details involved in writing a viewer
state from scratch.

There are currently two ways to make a custom state available in Houdini: [embed](python_states.html#embed) the state’s code with an asset (HDA viewer state), or put a [Python file](python_states.html#file) containing
the code in the right directory on the Houdini path.

### Embedding a state in an asset 

For creating HDA viewer states, use the code generator available in the [Viewer State Editor](../ref/windows/optype.html#viewer_state) tab of the Operator Type Properties window.

The following instructions create an asset and a minimal state so you can try out the code.

1. Start with an asset you want to add a state to. To simplify the example, let’s start by using an OBJ asset.

   Note

   If you just want to start with a blank asset, you can follow these steps1 to create a SOP asset or these steps2 for an OBJ asset. The viewer state created
   with the code generator should work for both asset types.

   1

   To quickly create a “blank” SOP asset to experiment with:

   1. At the Object level, use the `⇥ Tab` menu to create a [![](../icons/OBJ/geo.svg)Geo](../nodes/obj/geo.html "Container for the geometry operators (SOPs) that define a modeled
      object.") object.
   2. Double-click the `geo1` node to dive into the Geometry network inside.
   3. Use the `⇥ Tab` menu to create a Subnetwork node.
   4. Right-click the `subnet1` node and choose **Digital Asset → Create New**.
   5. Set the **Type Name** to `statedemo`, the **Asset Label** to `State Demo`, and **Library Path** to `Embedded in .hip File`.

      Setting the library location to `Embedded` saves the asset with the current scene file instead of in an asset library.
   6. Uncheck the **Author**, **Branch** and **Version** check box controls.

   2

   To quickly create a “blank” OBJ asset to experiment with:

   1. At the Object level, use the `⇥ Tab` menu to create a Subnetwork node.
   2. Right-click the `subnet1` node and choose **Digital Asset → Create New**.
   3. Set the **Type Name** to `statedemo`, the **Asset Label** to `State Demo`, and **Library Path** to `Embedded in .hip File`.

      Setting the library location to `Embedded` saves the asset with the current scene file instead of in an asset library.
   4. Uncheck the **Author**, **Branch** and **Version** check box controls.
2. Open the [type properties](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") window for the asset. (Right click an instance of the asset type and choose **Type properties**).
3. Click the **Interactive|State Script** tab.
4. Click the **New…** button to generate the state code.
5. Select the **onMouseEvent** event handler and click **Accept**.

You should now have a functional state listed in the [Viewer State Browser tree](../ref/windows/viewer_state_browser.html#tree) as `Statedemo`.

```
import hou
import viewerstate.utils as su

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        """ Process mouse events
        """
        ui_event = kwargs["ui_event"]
        dev = ui_event.device()
        self.log("Mouse:", dev.mouseX(), dev.mouseY(), dev.isLeftButton())

        # Must return True to consume the event
        return False

def createViewerStateTemplate():
    """ Mandatory entry point to create and return the viewer state 
        template to register. """

    state_typename = kwargs["type"].definition().sections()["DefaultState"].contents()
    state_label = "Statedemo"
    state_cat = hou.objNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon(kwargs["type"].icon())

    return template
```

See [implementing a state](python_states.html#impl) below for more information on adding functionality to the state class.

To test the state, select the asset in the network editor. Move the mouse into the scene viewer and press `Enter`. The mouse coordinates should be logged in the Viewer State Browser console as you move the mouse.

### Loading a state from the Houdini path 

For creating file viewer states, use the code generator in the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.") window.

The following instructions create a file viewer state that can be “shared” between multiple assets. File viewer states are automatically registered by Houdini on startup.

1. Open the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.") window with the **New Pane Tab Type ▸ Viewer State Browser** menu.
2. Select the Object category from the toolbar.
3. Open the [Viewer State Code Generator](../ref/windows/optype.html#viewer_state_codegen) with the **File ▸ New State…** menu.
4. Enter `statedemo` as the **state’s name** in the **Name** field.
5. Select the **onMouseEvent** event handler and click **Accept**.

The new file viewer state should be saved as `$HOUDINI_USER_PREF_DIR/viewer_states/statedemo.py`, listed in the [Viewer State Browser tree](../ref/windows/viewer_state_browser.html#tree) as `Statedemo`.

You should now have a functional state listed in the [Viewer State Browser tree](../ref/windows/viewer_state_browser.html#tree) as `Statedemo`.

```
import hou
import viewerstate.utils as su

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        """ Process mouse events
        """
        ui_event = kwargs["ui_event"]
        dev = ui_event.device()
        self.log("Mouse:", dev.mouseX(), dev.mouseY(), dev.isLeftButton())

        # Must return True to consume the event
        return False

def createViewerStateTemplate():
    """ Mandatory entry point to create and return the viewer state 
        template to register. """

    state_typename = "statedemo"
    state_label = "Statedemo"
    state_cat = hou.objNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon("MISC_python")

    return template
```

To test the state, find an asset you want to add a state to, or create a blank SOP asset with these steps3 or these steps4 for an OBJ asset. To simplify the example, create an OBJ asset.

3

To quickly create a “blank” SOP asset to experiment with:

1. At the Object level, use the `⇥ Tab` menu to create a [![](../icons/OBJ/geo.svg)Geo](../nodes/obj/geo.html "Container for the geometry operators (SOPs) that define a modeled
   object.") object.
2. Double-click the `geo1` node to dive into the Geometry network inside.
3. Use the `⇥ Tab` menu to create a Subnetwork node.
4. Right-click the `subnet1` node and choose **Digital Asset → Create New**.
5. Set the **Type Name** to `statedemo`, the **Asset Label** to `State Demo`, and **Library Path** to `Embedded in .hip File`.

   Setting the library location to `Embedded` saves the asset with the current scene file instead of in an asset library.
6. Uncheck the **Author**, **Branch** and **Version** check box controls.

4

To quickly create a “blank” OBJ asset to experiment with:

1. At the Object level, use the `⇥ Tab` menu to create a Subnetwork node.
2. Right-click the `subnet1` node and choose **Digital Asset → Create New**.
3. Set the **Type Name** to `statedemo`, the **Asset Label** to `State Demo`, and **Library Path** to `Embedded in .hip File`.

   Setting the library location to `Embedded` saves the asset with the current scene file instead of in an asset library.
4. Uncheck the **Author**, **Branch** and **Version** check box controls.

1. Open the [type properties](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") window for the asset. (Right click an instance of the asset type and choose **Type properties**).
2. Click the **Node** tab.
3. Set the **Default state** field to the state name (for example, in the code above, this is `statedemo`).
4. At the bottom of the type properties window, click **Accept**.

   - If the asset was locked, Houdini will prompt you to unlock the asset so you can save your changes.
5. To start testing, select the asset in the network editor. Move the mouse into the scene viewer and press `Enter`. The mouse coordinates should be logged in the Viewer State Browser console as you move the mouse.

   - The toolbar at the top of the viewer should display the state’s label on the left.

On startup, Houdini will call `createViewerStateTemplate` to access the state template and perform the registration. If omitted, Houdini will simply skip the state registration.

See [implementing a state](python_states.html#impl) below for more information on adding functionality to the state class.

Tip

To reload a file state during a Houdini session, ![](../icons/KEYS/RMB.svg "RMB") on the state name listed in the Viewer State Browser tree and select **Reload** in
the context menu. This will allow you to test changes to your state without restarting Houdini.

You can also reload the state with python by calling [hou.ui.reloadViewerState](hou/ui.html#reloadViewerState) with the name of the state.

## Implementing the state 

The following section shows a high-level overview of the methods you can add to the class implementing your state.

Note

Houdini provides a python module called `viewerstate.utils` containing various documented utility functions
and classes to support the installation of viewer states and to help you implementing your own states. The
module is located under `$HHP/viewerstate` folder.

For guides to implementing specific functionality, see the following pages:

Python viewer states

- [Python state creating and editing nodes](state_node.html "How to implement a state that manipulates a node.")
- [Python state nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.")
- [Python state selections](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .")
- [Python state handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.")
- [Python state parameters](state_parameters.html "How to bind parameters to your state and react to parameter change.")
- [Python state guide geometry](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.")
- [Python state user interface events](state_events.html "How to listen for and respond to direct UI input.")
- [Python state context menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.")
- [Python state Drag and Drop](state_dragdrop.html "How to set up your state to respond to drag drop actions.")
- [Python states supporting undo](state_undo.html "How to make actions within your custom state undo-able.")
- [Python state info panels](hud_info.html "Your Python state can display an info panel displaying hotkey and mouse usage hints, as well as current settings.")

### Initializer (required) 

`def __init__(self, state_name, scene_viewer):`

`state_name`

The state name string this state was registered under.

`scene_viewer`

A [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") object representing the scene viewer the tool is operating in. This object has many useful methods you can use to implement your state, for example [hou.SceneViewer.currentGeometrySelection](hou/SceneViewer.html#currentGeometrySelection) and [hou.SceneViewer.setCurrentGeometrySelection](hou/SceneViewer.html#setCurrentGeometrySelection).

In general, you’ll just want to store the arguments in object attributes in case other methods need them:

```
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    # Event handlers
    # ...
```

### Event handlers 

Event handlers are called with a single argument, a dictionary containing various useful items. The dictionary will typically (but not always) contain the following items:

`node`

Contains a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance representing the node being operated on by the current state.

`Menu items`

A list of values associated with [menu items](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.") currently installed by the state. Use the menu item name as key to get the values.

`state_parms`

Contains the names representing the state parameters tied to the current state. This dictionary
is used for modifying the parameter states. See the details [here](state_parameters.html#state_parms).

`state_flags`

A dictionary containing various flags associated to the state. State flags can be set by all state handlers via their `kwargs` argument.

| Flag | Notes |
| --- | --- |
| `mouse_drag` | Controls whether a mouse drag event (with the  up) is generated or not. Mouse drag events are generated by default (`True`).  When `mouse_drag` is `False`, no mouse drag event is generated. If a selector is active, the selectable elements will not be highlighted.  If mouse drag events are not required by your state, consider setting `mouse_drag` to `False` to reduce the overhead.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onEnter( self, kwargs):         kwargs['state_flags']['mouse_drag'] = False         ... ``` |
| `redraw` | The flag triggers a redraw of the viewport on a mouse move or mouse wheel event when it’s set to `True`.  By default the viewport always redraw. To reduce performance issues with large scenes, `redraw` should be set to `False` when your state doesn’t require a redraw of the viewport.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onMouseEvent( self, kwargs):         kwargs['state_flags']['redraw'] = False         if __some_redraw_test__:             kwargs['state_flags']['redraw'] = True         ... ``` |
| `indirect_handle_drag` | When set to `True` (the default), this flag enables the handle indirect dragging from the viewport (with  down). When the flag is set to `False`, indirect handle dragging is disabled.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onEnter( self, kwargs):                             # Disable indirect handle dragging. Handle parms can                              # no longer be modified by dragging the MMB in the                             # viewport.         kwargs['state_flags']['indirect_handle_drag'] = False         ... ``` |
| `exit_on_node_select` | This flag determines whether the state is exited or remains active when a different node is selected. If set to True (which is the default behavior), the state exits when a different node is selected. If set to False, the state remains active even when a different node is selected. The `exit_on_node_select` flag can be used with both node-less and node-aware states.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onGenerate( self, kwargs):         # Set this node-less state to remains active when          # a node selection occurs.         kwargs['state_flags']['exit_on_node_select'] = False         ... ``` |

`interrupt_state`

The name of the state that is interrupting the python state when a
volatile state is activated, or an empty string.

The following tables list the event handlers you can define on your state class.

#### Lifecycle event handlers 

| Method name | Called by Houdini | Notes |
| --- | --- | --- |
| `onEnter` | state is entered from the network | This method is called when the state is activated by the user creating a new node, or selecting an existing node and pressing `Enter` in the viewport. |
| `onInterrupt` | state is interrupted | This method is called when:   - The window loses focus. - The pointer leaves the viewer (including moving over a menu). - The user pushes a “volatile” tool (for example, holding down `S` to enter the volatile selection tool).   Note: `kwargs['interrupt_state']` contains the name of the volative state that is interrupting your state. |
| `onExit` | state is about to be exited | This method is called when:   - The user or Houdini switches to a different tool. - The user closes the viewer or switches to a different pane tab. - The user exits Houdini.   Note: `kwargs['node']` may not be present if the node has been deleted. |
| `onResume` | interruption ends | This method is called when:   - The pointer re-enters the viewer. - The user pops back to this state from a “volatile” tool (for example, releasing `S` after using the volatile selection tool).   Note: `kwargs['interrupt_state']` contains the name of the volative state that interrupted your state. |
| `onGenerate` | state is entered without an existing node | This method is called when the state is activated by the user entering the state *not* from an existing node, for example a shelf tool script calling [hou.SceneViewer.setCurrentState](hou/SceneViewer.html#setCurrentState). See [nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.") for information on states that work without a node.  For states associated with assets, you could theoretically create a node in this method, however we strongly recommend creating the node in the [tool script](tool_script.html "How to write Python scripts for shelf/asset tools.") instead. See [working with a node in a Python state](state_node.html "How to implement a state that manipulates a node.") for more information.  The dictionary passed to this method does not contain the `node` item. You can get the network location corresponding to the viewer using [hou.SceneViewer.pwd](hou/SceneViewer.html#pwd). |

Additional notes:

- Houdini calls **either** `onEnter` (if the state should work on an existing node) **or** `onGenerate` (if the should create a new node) when the tool activates, never both. The dictionary passed to `onEnter` has a `node` item to access the existing node as a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object. See [editing nodes](state_node.html "How to implement a state that manipulates a node.") for more information.
- Houdini will call `onEnter`/`onGenerate` when the state begins, even if the mouse pointer is not over the viewer at the time. If you want to display screen visuals around the cursor, wait for an `onMouseEvent` call to show them.
- While the state is “interrupted” it does not receive [UI events](state_events.html "How to listen for and respond to direct UI input.").
- You cannot rely on every `onInterrupt` call being followed by a corresponding `onResume`. If the user exits the state while it’s interrupted, you will not receive an `onResume` call, just `onExit`.
- If the user opens the state’s context menu, when the pointer moves over the menu and leaves the menu you will receive `onInterrupt` and `onResume` events.
- If your state is current but interrupted because Houdini is in the background, and the user switches to Houdini, even if the mouse pointer is over the viewer, your state will not receive an `onResume` call until the user makes some input (such as moving the mouse).

#### UI event handlers 

See [UI event handling](state_events.html "How to listen for and respond to direct UI input.") for more information.

The dictionary passed to these methods has the following extra item:

`ui_event`

Contains a [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.") instance with information about the event (for example, for a mouse event, the current mouse coordinates and whether a button was clicked).

| Method name | Called by Houdini | Notes |
| --- | --- | --- |
| `onMouseEvent` | mouse moves/clicks | See [mouse handling](state_events.html#mouse). |
| `onMouseDoubleClickEvent` | Mouse double clicks | See [mouse handling](state_events.html#mouse). |
| `onMouseWheelEvent` | mouse wheel scroll | [hou.UIEventDevice.mouseWheel](hou/UIEventDevice.html#mouseWheel) returns `-1` or `1` depending on the scroll direction.  See [mouse wheel handling](state_events.html#wheel). |
| `onKeyEvent` | For key events | See [reading the keyboard device](state_events.html#keybdevice) for more. |
| `onKeyTransitEvent` | For key transition events | See [reading the keyboard device](state_events.html#keybdevice) for more. |
| `onMenuAction` | context menu choice | See [context menu handling](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu."). |
| `onMenuPreOpen` | update menu state | See [updating context menu](state_menus.html#updating_menu).  The handler `kwargs` argument contains the following items:  `menu`  The identifier of the menu to update.  `menu_states`  A dictionary of menu states holding update values. Use the `menu` value to index the dictionary. The value part holds a dictionary of states for the menu.  States supported  `enable`: Enables or disables a menu.  `value`: The value state is supported for **radio strip menus** only, it allows you to select the radio strip item with the menu item id (see [hou.ViewerStateMenu.addRadioStripItem](hou/ViewerStateMenu.html#addRadioStripItem)).  `menu_item_states`  A dictionary of menu item states holding update values. Use a menu item handle to index the dictionary. The value part holds a dictionary of states for the menu item.  States supported  `enable`: Enables or disables a menu item.  `label`: Changes the menu item label.  `visible`: Makes a menu item visible or not.  `value`: Corresponds to the menu item intrinsic state. For instance, `value` can be set to `True` to set a toggle menu item.  Note  `value` is only supported for toggle menu items. |
| `onParmChangeEvent` | State parameter events | See [state parameter handling](state_parameters.html "How to bind parameters to your state and react to parameter change."). |
| `onNodeChangeEvent` | Action or change occurs on the state’s node | Takes a dictionary argument similar to [hou.OpNode.addEventCallback](hou/OpNode.html#addEventCallback). The dictionary contains in particular:  `event_type`  The [node event type](hou/nodeEventType.html "Enumeration of types of events that can happen to nodes.")  `node`  The state’s [node object.](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")  `parm_tuple`  A [hou.ParmTuple](hou/ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique name within its node.") object containing the node parms (if any).  This handler is required by [hou.ViewerStateTemplate.bindNodeChangeEvent](hou/ViewerStateTemplate.html#bindNodeChangeEvent) and [hou.ViewerStateTemplate.bindNodeParmChangeEvent](hou/ViewerStateTemplate.html#bindNodeParmChangeEvent). |
| `onPlaybackChangeEvent` | Playbar change event occurs. | Takes a dictionary argument containing the event information similar to [hou.playbar.addEventCallback](hou/playbar.html#addEventCallback):  `event_type`  The [playbar event type](hou/playbarEvent.html "Enumeration of the playbar events that can be handled by callback functions.")  `frame`  A float number that specifies the frame when the event took place.  `reason`  A [hou.channelListChangedReason](hou/channelListChangedReason.html "Enumeration of the reasons the hou.playbarEvent.ChannelListChanged event can be triggered.") is present only when `event_type` is `hou.playbarEvent.ChannelListChanged`. This is either:   - `hou.channelListChangedReason.Replaced`, when the list is replaced entirely, or - `hou.channelListChangedReason.Filtered`, when the list is only filtered.  `onPlaybackChangeEvent` is required by [hou.ViewerStateTemplate.bindPlaybackChangeEvent](hou/ViewerStateTemplate.html#bindPlaybackChangeEvent). |
| `onCommand` | general purpose command events | Called by invoking [hou.SceneViewer.runStateCommand](hou/SceneViewer.html#runStateCommand). The handler `kwargs` argument contains the following items:  `command`  The command string identifier.  `command_args`  A `python` object holding the command specific arguments. |

Additional notes:

- `onCommand` is used for implementing specific actions on the state. For instance, you can use `onCommand`
  to set state parameters or to implement a custom notification mechanism. For details see [hou.SceneViewer.runStateCommand](hou/SceneViewer.html#runStateCommand).

#### Handle event handlers 

Houdini will call these methods if you have bound dynamic handles to your state. See [Python state handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.") for more information.

| Method name | Called by Houdini | Notes |
| --- | --- | --- |
| `onHandleToState` | user interaction with a handle | This lets you update node parameters (and/or the state/display) when a handle changes.  The dictionary passed to this method contains the following extra items:  `handle`  The string ID of the handle.  `parms`  A dictionary containing the new handle parameter values.  `mod_parms`  A list of of the names of parameters that changed.  `prev_parms`  A dictionary containing the previous handle parameter values. This can be useful for computing deltas.  `ui_event`  [hou.UIEvent](hou/UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") object to know about the handle status such as start dragging or stop dragging. |
| `onStateToHandle` | node parameters change | This lets you update handle parameters when node parameters change.  The dictionary passed to this method contains the following extra items:  `handle`  The string ID of the handle.  `parms`  A dictionary containing the new node parameter values. |
| `onBeginHandleToState` | start of user interaction with a handle | This lets you know when the user has started to manipulate a handle.  The dictionary passed to this method contains the following extra items:  `handle`  The string ID of the handle.  `ui_event`  [hou.UIEvent](hou/UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") object to know about the handle status such as start dragging or stop dragging. |
| `onEndHandleToState` | end of user interaction with a handle | This lets you know when the user has ended the manipulation a handle.  The dictionary passed to this method contains the following extra items:  `handle`  The string ID of the handle.  `ui_event`  [hou.UIEvent](hou/UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") object to know about the handle status such as start dragging or stop dragging. |

#### Selection event handlers 

Houdini will call these methods if you have bound selectors to your state. See [selection handling](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .") for more information.

| Method name | Called by Houdini | Notes |
| --- | --- | --- |
| `onStartSelection` | user starts selecting | The dictionary passed to this handler has the following item:  `name`  The name of the current active selector.  `drawable_mask`  A list of drawable names representing selectable drawables. This entry is not available if the active selector is not a [drawable selector](hou/ViewerStateTemplate.html#bindDrawableSelector). |
| `onSelection` | user selected geometry | The dictionary passed to this handler has the following extra items:  `selection`  A [hou.GeometrySelection](hou/GeometrySelection.html "Represents a component selection performed by the user in a viewport.") object representing the completed selection. This entry may not exist if the active selector is a drawable selector.  `drawable_selection`  If the active selector is a [drawable selector](hou/ViewerStateTemplate.html#bindDrawableSelector), the entry contains a python dictionary object representing the selected drawable components. This entry is not available if the active selector is not a drawable selector.  `name`  The name of the current active selector.  You should **Return True from this method** to signal your state “accepts” the current selection and stop the selector. If the method returns any other value (or doesn’t contain a `return` statement), the selector will remain active. |
| `onStopSelection` | user stops selecting | This is called when the state “accepts” a selection by returning `True` from `onSelection()`, or if the state [exits](python_states.html#lifecycle) before accepting a selection.  The dictionary passed to this handler has the following item:  `name`  The name of the current active selector. |
| `onLocateSelection` | user located drawable geometry | This handler is called when drawables are located with a [drawable selector](hou/ViewerStateTemplate.html#bindDrawableSelector). The `kwargs` dictionary passed to this handler has the following extra items:  `drawable_selection`  A python dictionary object representing the located drawable components.  `name`  The name of the current active selector. |

#### Drag and Drop event handlers 

Houdini calls the methods below for handling the `drag drop` events occurring in the viewer when a
python state is active. See [Drag and Drop handling](state_dragdrop.html "How to set up your state to respond to drag drop actions.") for more.

| Method name | Note |
| --- | --- |
| `onDragTest` | Called when the user initiates a `drag` event. |
| `onDropGetOptions` | Called to build a list of `drop` options to let the user chooses one. |
| `onDropAccept` | Handles the selected `drop` option. |

#### Drawing event handlers 

These methods are called when drawing events are generated. For instance, these methods would be implemented for processing [hou.AdvancedDrawable](hou/AdvancedDrawable.html "The base class for advanced drawables.") objects.

| Method name | Called by Houdini | Notes |
| --- | --- | --- |
| `onDraw` | drawing events | The method is called when:   - The user causes an interactive event such as a mouse move and a mouse-click. - Houdini is forced to redraw the current viewport. |
| `onDrawInterrupt` | drawing events | The method is called when:   - The user interrupts the state like for orbiting the view or scrubbing the timeline. - The mouse pointer leaves the viewer. - The window loses focus. |

Additional notes:

- `onDraw` is required for [advanced drawables](hou/AdvancedDrawable.html "The base class for advanced drawables."). The handle returned by `kwargs["draw_handle"]` must be passed to drawables for performing the render operation.

  ```
  def onDraw(self, kwargs):
      handle = kwargs['draw_handle']

      params = { 'translate': hou.Vector3(self.mouse_pos[0],self.mouse_pos[1],self.mouse_pos[2]) }
      self.cursor.render(handle, params )

      params = { 
          'translate': hou.Vector3(self.translate[0],self.translate[1],self.translate[2]),
          'color1': hou.Color(self.rgba[0],self.rgba[1],self.rgba[2],self.rgba[3]),
          'blur_width': self.blur_width
      }
      self.face_drawable.render(handle, params)
  ```
- `onDrawInterrupt` is optional and only used with [advanced drawables](hou/AdvancedDrawable.html "The base class for advanced drawables.") when drawing is required during a state interruption.

## Inspecting viewer states 

Houdini lets you view all registered viewer states with the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.") window. The browser can be opened via the Python Panel menu.

## Debugging tips 

Houdini provides some support for debugging python viewer states. The most useful is the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.")
which offers integrated tools for displaying debugging information in the browser console window. You can still use a more basic solution like the python print
function, but the browser offers more functionality with regards to debugging.

### Tracing Python states execution 

Tracing is a builtin tool that allows you to print debugging information in the browser console window during the execution of a python state. Tracing can be turn on from the browser
toolbar, and configured with the `Trace Options` dialog in the `File|Debug` menu. The options dialog let you choose the python state handlers you want to trace and the data to print
as the handlers get executed.

- The tracing support of the viewer state browser is a useful way of debugging python states without adding a
  single line of code to your python state.

### log method 

`log` is a method on your python state class and is similar to the python print function. Instead of printing to the standard output,
it prints messages to the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.") console. The methods has a [severity](hou/severityType.html "Enumeration of dialog message severities.") argument
you can use to print the message with a different background and text color.

- The browser lets you control when to log messages by toggling the `Debug log` button. This allows you to keep the `log` method call in your code
  instead of commenting out when debugging is not required.
- Houdini adds the `log` method dynamically to the python state after the object was created. `log` is
  therefore not yet available when `__init__` is called. The workaround is to use `viewerstate.utils.log`
  from `__init__` for logging messages in the Viewer State Browser console.

```
import traceback

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        # Log the mouse position
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        self.log("Mouse position x=", device.mouseX(), "y=", device.mouseY(), 
            severity=hou.severityType.ImportantMessage)

        # Log the current Python call stack
        self.log(''.join(traceback.format_stack()))
```

The browser console is Qt base and supports rich text formatting. With the use of HTLM-style tags, `self.log` can display text with a specific font, font size or color.

```
msg = "Lorem ipsum dolor sit amet."
self.log("<span style='color:#F0FF00; background:orange; font-size:50px;" \
    "font-family:arial narrow'>{}</span>".format(msg))

# Some characters are rich text sensitive. If you want to display 
# these characters without rich text parsing them, make sure to 
# use their escape forms to disable them.
msg = "<< Lorem ipsum dolor sit amet. >>"
msg = msg.replace("<", "&lt;")
msg = msg.replace(">", "&gt;")
self.log("<font color='#FF00FF'><b><i><u>{}<u/><i/></b><font/>".format(msg))
```

### DebugAid 

The utility class `viewerstate.utils.DebugAid` provides debugging support for viewer states. This utility provides a logging mechanism like `self.log` and
all the debugging features currently available in the viewer state browser as methods:

- Inspect the active viewer state.
- Add markers.
- Enable a debug trace.
- Enable logging console
- Reload the running viewer state.

See also [python handle DebugAid](python_handles.html#debug_aid).

```
import traceback
from viewerstate.utils import DebugAid

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self.dbg = DebugAid(self)

    def onEnter(self, kwargs):
        # Inspect the state
        self.dbg.marker()
        # inspect this viewer sate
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

### Python print function 

The most basic but still useful form of debugging is to print information, such as the contents of variables
as the script runs.

- The main advantage of using prints is that you can output a lot of information, including multi-line blocks of
  text (such as the current Python call stack), and scroll back to read it later.
- The python state code needs to be edited in order to add the print outs.

The output appears in a console window, or Houdini’s Python shell window, or the shell you started Houdini from, depending on how you started Houdini and what windows are open.

Tip

It’s a good idea to use `from __future__ import print` to get used to using `print` as a function instead of as a statement. The function is easier to use and has more functionality.

```
from __future__ import print
import traceback

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        # Print the mouse position
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        print("Mouse position x=", device.mouseX(), "y=", device.mouseY())

        # Print the current Python call stack
        traceback.print_stack()
```

### hou.SceneViewer.setPromptMessage 

The [hou.SceneViewer.setPromptMessage](hou/SceneViewer.html#setPromptMessage) and [hou.SceneViewer.clearPromptMessage](hou/SceneViewer.html#clearPromptMessage) functions let you display prompts for user interaction in the status line at the bottom of the main Houdini window. You can “abuse” these functions to display debugging information.

- The advantage of this method is that the information is front-and-center in the window as you interact with Houdini.
- The disadvantage is that the status line can only show one line of information at a time and when you change it the previous message is lost.

```
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        # Display the mouse position in the status line
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        message = "Mouse x=%d y=%d" % (device.mouseX(), device.mouseY())
        self.scene_viewer.setPromptMessage(message)
```

### hou.ui.displayMessage 

The [hou.ui.displayMessage](hou/ui.html#displayMessage) function pops up a message window and waits for the user to click OK or Cancel.

- This has a few advantages for debugging. One is that it pauses the script while it waits, which may be useful if you're trying to investigate changes that happen very quickly. It also lets you give some feedback to the script based on which button you click. Another is that the function has keyword arguments that let you attach a block of “details” text that is hidden by default but can be expanded. This is useful, for example, for displaying the current Python call stack.
- You probably don’t want to use this function in a loop, where it would be annoying to have to click to dismiss multiple message windows.

```
import traceback

import hou

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        # Only diplay the message on a click
        if device.isLeftButton():
            message = "Mouse x=%d y=%d" % (device.mouseX(), device.mouseY())

            # Get the call stack at this point in the script and format it
            # in a string so we can attach it to the message as "details"
            details = "".join(traceback.format_stack())

            # Display a message and wait for the user to click a button in
            # the message window
            clicked = hou.ui.displayMessage(
                message, buttons=("OK", "Error"),
                details_label="Current call stack",
                details=details
            )

            # If user clicked the "Error" button, raise an error
            if clicked == 1:
                raise Exception("Don't blame me!")
```

## Reloading states 

For states defined on disk, if the files on disk change, you can tell Houdini to reload the state
using [hou.ui.reloadViewerState](hou/ui.html#reloadViewerState). Use the [Viewer State Editor](../ref/windows/optype.html#viewer_state) to reload HDA embedded states.

## Debug context menu 

You can optionally use the `viewerstate.utils.createDebugMenu` utility for binding a debug menu to your viewer state. The debug menu gives access
to the [Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.") functionalities such as inspecting the active viewer state and logging debug messages
in the browser console.

The debug context menu contains the following items:

- `Logging`

  Enable or disable console logging. If enabled, messages logged with `self.log` are sent to the console.
- `Clear`

  Clear the logging console.
- `Inspect`

  Dump the content of the active viewer state object in the console.
- `Trace`

  Enable or disable a handler trace. If enabled, a trace of the active viewer state handlers are logged in the console.
- `Marker`

  Add a marker in the console to discriminate messages.

Note

The debug menu can only be used when an instance of the Viewer State Browser is active, otherwise the menu is disabled when it opens.

Here’s an example generated by the [Viewer State Code Generator](../ref/windows/optype.html#viewer_state_codegen) to demonstrate how to integrate the debug menu to your viewer state.

```
import hou
import viewerstate.utils as su

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMenuAction(self, kwargs):
        """ Callback implementing the actions of a bound menu. Called 
        when a menu item has been selected. 
        """

        menu_item = kwargs["menu_item"]
        state_parms = kwargs["state_parms"]

        # viewerstate.utils.onDebugMenuAction is mandatory to respond to 
        # the debug menu actions.
        su.onDebugMenuAction(kwargs)

    def onMenuPreOpen(self, kwargs):
        """ Implement this callback to update the menu content before 
        it is drawn. 
        """
        menu_states = kwargs["menu_states"]
        menu_item_states = kwargs["menu_item_states"]

        # viewerstate.utils.updateDebugMenu disables the debug menu if 
        # the Viewer State Browser is inactive.
        su.updateDebugMenu(kwargs)

def createViewerStateTemplate():
    """ Mandatory entry point to create and return the viewer state 
        template to register. """

    state_typename = kwargs["type"].definition().sections()["DefaultState"].contents()
    state_label = "Empty selection"
    state_cat = hou.sopNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon(kwargs["type"].icon())

    # Bind the state debug menu.
    template.bindMenu(su.createDebugMenu(state_typename, state_cat))

    return template
```

The code generated will add the debug menu as a sub-menu. If you wish to add the debug menu as a flat
menu, you can modify the code in `createViewerStateTemplate` like this:

```
menu = hou.ViewerStateMenu(handle_type + "_menu", state_label)
...

# Replace this ...
menu.addMenu(su.createDebugMenu(state_typename, state_cat))

# ... with this code
su.addDebugEntriesToMenu(state_typename, state_cat, menu)

...
```

## Examples 

The python state example scenes are distributed with the `viewer_state_demo` package, they are located under `$HFS/packages/viewer_state_demo/scenes`.
You must load the package into Houdini before using the scenes by clicking the *File|Load Examples* menu in the
[Viewer State Browser](../ref/windows/viewer_state_browser.html "The Viewer State Browser window lets you list and manage python viewer states loaded in Houdini.")

You can load the example scenes either with the *Demo Viewer State* shelf tools or with the *File|Open…* menu of the main menubar.

## HOM API 

Here are a few of the `HOM` API related to python viewer states.

- [hou.Drawable](hou/Drawable.html "The base class for drawables.")
- [hou.Handle](hou/Handle.html "Gives access to an handle bound to a viewer state.")
- [hou.HDAViewerStateModule](hou/HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
  of a python viewer state stored in a digital asset.")
- [hou.PluginHotkeyDefinitions](hou/PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.")
- [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.")
- [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")
- [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.")
- [hou.ViewerStateContext](hou/ViewerStateContext.html "Represents the execution context of a Python viewer state.")
- [hou.ViewerStateDragger](hou/ViewerStateDragger.html "Represents a dragger usable with Python viewer states.")
- [hou.ViewerStateMenu](hou/ViewerStateMenu.html "Builds a context menu for a viewer state.")
- [hou.ViewerStateTemplate](hou/ViewerStateTemplate.html "Contains attributes describing a custom viewer state (tool).")
- [hou.ui.openViewerStateCodeGenDialog](hou/ui.html#openViewerStateCodeGenDialog)
- [hou.ui.registerViewerState](hou/ui.html#registerViewerState)
- [hou.ui.registerViewerStateFile](hou/ui.html#registerViewerStateFile)
- [hou.ui.reloadViewerState](hou/ui.html#reloadViewerState)
- [hou.ui.reloadViewerStates](hou/ui.html#reloadViewerStates)
- [hou.ui.unregisterViewerState](hou/ui.html#unregisterViewerState)
- [hou.ui.unregisterViewerStateFile](hou/ui.html#unregisterViewerStateFile)

Python viewer states

[Python state creating and editing nodes](state_node.html "How to implement a state that manipulates a node.")

---

# hou.Python state creating and editing nodes

_Kind: unknown_



[Python scripting](index.html)

# Python state creating and editing nodes

How to implement a state that manipulates a node.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Tool script](#tool)    - [Context tab](#context-tab) - [Working with parameters in the custom state](#parms) - [Customizing the operation toolbar](#customizing-the-operation-toolbar) - [Example: Draw Points](#draw_points) |

Python viewer states

[Writing custom viewer states in Python](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.")

[Python state nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.")

## Overview 

(See [Python states](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for the basics of how to implement a custom viewer state.)

It’s possible for custom states to be “[nodeless](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.")”, operating the same whatever node is current. However, often you want a state to be tied to a specific asset, for editing that asset.

For example, you might have an asset that generates geometry showing a measuremeant in the scene (a line between two points and text showing the distance). The asset has two parameters for the positions of the measurement start and end points. You can make the asset easier to use by giving it a custom state that lets the user draw the measurement by dragging between two points in the viewer.

As part of implementing your custom state, you will need to [write a tool script](state_node.html#tool) that will create your node and enter your state, and have your state [manipulate parameters](state_node.html#parms) on the node based on user interaction.

In general, your should let the network inside your SOP asset do the work of creating/manipulating geometry. The HOM API does not currently have a lot of in-depth methods for working with geometry, whereas the SOP nodes represent an enourmous amount of highly sophisticated and efficient geometry code.

Note

The [state implementation interface](python_states.html#impl) has an `onGenerate()` method that in theory allows you to create a node from inside the state. However we strongly recommend you create the node in the [tool script](state_node.html#tool) and *then* enter the state.

## Tool script 

In the asset type properties window, you can define shelf tools associated with the asset on the **Tools** tab. When the user installs your asset, this tools become available to add to the shelf.

See [how to write a tool script](tool_script.html "How to write Python scripts for shelf/asset tools.") for basic information on writing tool scripts.

- The tool script is used when the user clicks the tool in the shelf, chooses the tool from the `⇥ Tab` menu in a viewer, or chooses the asset from the `⇥ Tab` menu in a
- **Currently, custom Python states are only available for SOP nodes**. In your shelf tool script, you should check whether the viewer is already at the SOP level, and if not, prompt the user to select a Geometry object to create your asset inside, or create a new Geometry object to contain the asset.
- The example below does not demonstrate asking for geometry selections as inputs for your SOP node. For information on selections, see [Python state selections](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .").

```
import stateutils
import soptoolutils

# Unlike asset event callbacks, the tool script does NOT get a reference
# to the asset type in kwargs["type"] (it does get the tool name in
# kwargs["toolname"]). So you either need to come up with a way to figure
# out the node name from the tool name, or simply embed the node name
# explicitly, like this.
nodetypename = "mynamespace::myasset::2.0"
# Use the "base" name of the asset to name new objects
basename = "myasset"

# Get a reference to the active pane; if this tool was launched from the tab
# menu in a network edtitor, pane will be a NetworkEditor
pane = stateutils.activePane(kwargs)
if isinstance(pane, hou.SceneViewer):
    network = pane.pwd()
    if network.childTypeCategory() != hou.sopNodeTypeCategory():
        # We're not already inside an object, so ask the user where they want
        # the new SOP
        objects = pane.selectObjects(
            prompt='Select objects',
            quick_select=False,
            use_existing_selection=True,
            allow_multisel=False,
            allowed_types=['geo']
        )
        if objects:
            # If the user selected more than one object, just take the first
            network = objects[0]
            # Jump into the object
            pane.setPwd(network)
        else:
            # The user pressed Enter without selecting an object, so create
            # a new object
            cname = basename + "_object1"
            network = hou.node("/obj").createNode("geo", node_name=cname)

        # Dive into the network
        pane.setPwd(network)

    # Create the new node in the selected network (the empty list represents
    # no component selections)
    newnode = stateutils.createFilterSop(kwargs, nodetypename, network, [])
    # Launch the default state associated with the node type (your custom
    # Python state, if you set up the asset correctly)
    pane.enterCurrentNodeState()
    # Alternatively, you could set your custom state explicitly like this
    # pane.setCurrentState("my_state_name")

else:
    # For interactions other than in a viewer, fall back to the low-level
    # function
    soptoolutils.genericTool(kwargs, nodetypename)
```

### Context tab 

By default, the tool embedded in an asset is only available in contexts where that node is allowed. So when you have a SOP asset, by default the tool that creates that asset is only available in SOP networks.

Even though it creates a SOP node in the end, the tool script above works at both the Object and SOP levels (because if it’s launched at the Object level it uses user input to dive into and existing or new Geometry node).

If your script can handle being called at the Object level in the viewer, you should change the tool’s defaults to allow it in both Object and SOP contexts:

1. In the Type Properties window for your asset, click the **Tools** tab.
2. With the default tool selected on the left, click the **Context** sub-tab on the right.
3. Inside the Context tab, click the **Viewer Pane** sub-tab.
4. Turn on **OBJ** and **SOP**.

## Working with parameters in the custom state 

- In most callback methods on the [state implementation](python_states.html#impl), you can get the current node (as a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object) using the `"node"` key in the dictionary passed to the callback method.
- Your state can read and set parameter values on your asset. This is how state allows the user to edit the asset interactively in the viewer.
- The standard way to let the user edit parameters interactively in your state is to [bind handles in your state](state_handles.html "How to bind handles to your state and react to user interaction with the handles.") to asset parameters. However, if you need to you can use the state’s lower-level [UI event interface](state_events.html "How to listen for and respond to direct UI input.") to craft custom interfaces based on mouse moves, mouse buttons, tablet pressure, what’s under the mouse pointer in the scene, and so on.

  As a silly example, the following method belongs to a state where when the left mouse button is pressed, it sets the node’s uniform scale parameter to `1.0`, while the middle mouse button sets the parameter to `2.0`.

  ```
  def onMouseEvent(self, kwargs):
      device = kwargs["uv_event"].device()
      node = kwargs["node"]

      if device.isLeftButton():
          node.parm("scale").set(1.0)
      elif device.isMiddleButton():
          node.parm("scale").set(2.0)
  ```
- You can add parameters to your asset that are invisible in the parameter interface, but your state can modify to drive interactive features in your asset network.

## Customizing the operation toolbar 

The operation toolbar (across the top of the viewer) shows settings related to the current state. You can specify that certain parameters from your asset should appear in the toolbar when the asset’s state is active. This lets you promote important/commonly used parameters up to a more prominent place in the interface, and make them available for interactive use even if the parameter editor is not visible.

| To... | Do this |
| --- | --- |
| Make a parameter appear in the operation toolbar | 1. Open the Type Properties window for the asset. 2. Click the **Parameters** tab. 3. Under **Existing parameters**, select the parameter. 4. Under **Parameter description**, set the **Show parm in** menu to “Main & Tool Dialogs + Toolbox”. |

Note

Native states can add controls to the operation toolbar that apply only to the interactive state (interactive settings), which don’t correspond to parameters on the node. Currently this is not possible in a custom Python state, but we hope to add it in a future version.

## Example: Draw Points 

We’ll create a simple SOP asset that lets you click geometry, or else the construction plane, to create a free point in space. The tool adds the point on mouse down, and lets you drag the point position while the button is held down.

The asset simply contains an Add SOP with its **Points** multiparm promoted up to the asset. The custom state then manipulates the multiparm (adding instances and setting their positions) to create the points.

- As an exercise for the reaser: how would you modify the code below so it draws a trail of points as the user drags, instead of moving a single point? You could have a parameter that specifies the closest distance consecutive points in a “stroke” can be. Hint: you can get the distance between two position vectors using [hou.Vector3.distanceTo](hou/Vector3.html#distanceTo).
- Note the use of `beginStateUndo()` and `endStateUndo()`. This makes each click/drag to add a point a single undo-able action, instead of each multiparm addition and each (re-)setting of the point coordinates being added as separate undo step. See [Python state undo](state_undo.html "How to make actions within your custom state undo-able.") for more information.

```
import stateutils

class DrawPoints(object):    
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        self._node = None
        self._pressed = False
        self._index = 0    

    def _point_count(self):
        multiparm = self._node.parm("points")
        # This is how you get the number of instances in a multiparm
        return multiparm.evalAsInt()

    def _insert_point(self):
        index = self._point_count()
        multiparm = self._node.parm("points")
        multiparm.insertMultiParmInstance(index)
        return index

    def _set(self, index, position):
        self._node.parm("usept%d" % index).set(1)
        self._node.parmTuple("pt%d" % index).set(position)

    def _start(self):
        if not self._pressed:
            self.scene_viewer.beginStateUndo("Add point")
            self._index = self._insert_point()
        self._pressed = True

    def _finish(self):
        if self._pressed:
            self.scene_viewer.endStateUndo()
        self._pressed = False

    def onMouseEvent(self, kwargs):
        node = self._node = kwargs["node"]
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        origin, direction = ui_event.ray()

        # Find intersection with geometry or ground
        intersected = -1
        inputs = node.inputs()
        # Only try intersecting geometry if this node has input
        if inputs and inputs[0]:
            geometry = inputs[0].geometry()
            intersected, position, _, _ = stateutils.sopGeometryIntersection(geometry, origin, direction)
        if intersected < 0:
            position = stateutils.cplaneIntersection(self.scene_viewer, origin, direction)

        # Create/move point if LMB is down
        if device.isLeftButton():
            self._start()
            self._set(self._index, position)
        else:
            self._finish()

    def onInterrupt(self, kwargs):
        self._finish()
```

For a working example, check out `$HH/viewer_states/example/add_point_demo.hip`. The demo uses an HDA embedded python state that let you create points with the mouse and highlight them with a sphere drawable.

You may also use the 'Add Point` sample of the [Viewer State Code Generator](../ref/windows/optype.html#viewer_state_codegen) to create a lighter version.

Python viewer states

[Writing custom viewer states in Python](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.")

[Python state nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.")

---

# hou.Python state nodeless states

_Kind: unknown_



[Python scripting](index.html)

# Python state nodeless states

How to implement a state that does not work on a specific node, like a viewer or inspector tool.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [How to](#how-to) - [Viewport methods](#viewport-methods) - [Example: Scrub tool](#example-scrub-tool) |

Python viewer states

[Python state creating and editing nodes](state_node.html "How to implement a state that manipulates a node.")

[Python state selections](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .")

## Overview 

(See [Python states](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for the basics of how to implement a custom viewer state.)

While some states may be intrinsically tied to an asset and [work by manipulating parameters on the asset](state_node.html "How to implement a state that manipulates a node."), you can write very useful states that are *nodeless*. These states can use the Python scripting API to inspect existing nodes/geometry, or manipulate other settings in Houdini.

For example:

- A state the displays the values of all primitive attributes on the polygon under the pointer.
- A state that lets you drag left or right to scrub along the timeline.
- A state that lets the user manipulate the view in a custom way.

## How to 

1. [Install and implement](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") your state.

   For a state that’s not tied to a specific node type, it makes sense to install the state code in a module in `$HOUDINI_USER_PREF_DIR/viewer_states/` that will be automatically registered at startup.

   It’s also fine to define your nodeless state with an asset, see [Embedding a state in an asset](python_states.html#embed).
2. Write a shelf tool script to launch the state.

   Note

   The script below setups a SOP-level inspector state. While this kind of inspector tool would typically be created at the Object level, it is still very useful to create SOP-level inspection tools.

   In your shelf tool script, you can check whether the viewer is already at the SOP level, and if not, prompt the user to select a Geometry object to work inside.

   ```
   import stateutils

   # We want to launch a SOP state, so we need to make sure the
   # viewer is at the SOP level first
   viewer = stateutils.findSceneViewer()
   network = viewer.pwd()
   if network.childTypeCategory() != hou.sopNodeTypeCategory():
       # We're not already inside an object, so ask the user for an object
       # to dive into
       objects = viewer.selectObjects(
           prompt='Select object',
           quick_select=False,
           use_existing_selection=True,
           allow_multisel=False,
           allowed_types=['geo']
       )
       if objects:
           # selectObjects returns a list, just take the first item
           network = objects[0]
           # Dive into the object
           viewer.setPwd(network)
       else:
           # The user pressed Enter without selecting an object
           raise hou.Error("You must select an object to use this tool")

   # Set the viewer's current state to my state
   viewer.setCurrentState("mystate")
   ```

   If your nodeless tool happens to be embedded with an asset, you can create this shelf tool in the asset’s **Tools** tab, so it becomes available to users when the asset is intalled.
3. Activating the state using `setCurrentState()` will call the state’s `onGenerate` method. You can use this method to display a prompt and set up the viewer if needed.

   ```
   class MyState(object):
       def __init__(self, scene_viewer, state_name):
           self.scene_viewer = scene_viewer
           self.state_name = state_name

       def onGenerate(self, kwargs):
           # Show a prompt to the user
           self.scene_viewer.setPromptMessage("Hover over primitives to show info")

           # Make the group selection box visible
           self.scene_viewer.setGroupListVisible(True)
   ```

## Viewport methods 

When Houdini instantiates your state class, it passes the initializer a [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") reference. You can get a reference to the current *viewport* using [hou.SceneViewer.curViewport](hou/SceneViewer.html#curViewport).

(A viewport is a specific view onto the geometry. The default viewer has a single viewport showing the Perspective view, however the user can set up different viewport arrangements, such as a “quad-view” showing Top, Front, Right, and Perspective viewports.)

The [hou.GeometryViewport](hou/GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.") object has useful methods for inspecting what’s under the mouse pointer, as well as changing the view.

## Example: Scrub tool 

This OBJ-level state lets you drag in the viewer to move forward/back along the timeline. You can use the context menu to choose between relative dragging and absolute positioning.

```
import hou

class ScrubState(object):
    def __init__(self, scene_viewer, state_name):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self._base_x = self._base_frame = None

    def onGenerate(self, kwargs):
        self.scene_viewer.setPromptMessage(
            "Drag left/right to scrub along timeline"
        )

    def onExit(self, kwargs):
        self.scene_viewer.clearPromptMessage()

    def _scrub_abs(self, x):
        # Take the absolute position of the mouse pointer (as a percentage
        # of the total viewer width) and move that far along the current
        # frame range

        width, _ = self.scene_viewer.contentSize()
        pct = x / float(width)
        start_frame, end_frame = hou.playbar.frameRange()
        frame = int((end_frame - start_frame) * pct + start_frame)
        hou.setFrame(frame)

    def _scrub_rel(self, x):
        # Use the difference between the mouse pointer's current position
        # and the previous position to calculate how many frames to move
        # forward/back

        if self._base_x is not None:
            delta = int((x - self._base_x) / 10.0)
            frame = max(0, self._base_frame + delta)
            hou.setFrame(frame)
        else:
            self._base_x = x
            self._base_frame = hou.intFrame()

    def onMouseEvent(self, kwargs):
        device = kwargs["ui_event"].device()
        if device.isLeftButton():
            x = device.mouseX()
            if kwargs["mode"] == "abs":
                self._scrub_abs(x)
            elif kwargs["mode"] == "rel":
                self._scrub_rel(x)
        else:
            self._base_x = None

template = hou.ViewerStateTemplate("scrub", "Scrub", hou.objNodeTypeCategory())
template.bindFactory(ScrubState)

menu = hou.ViewerStateMenu("scrub", "Scrub")
menu.addRadioStrip("mode", "Mode", "rel")
menu.addRadioStripItem("mode", "rel", "Relative")
menu.addRadioStripItem("mode", "abs", "Absolute")
template.bindMenu(menu)
```

To quickly try this tool, paste the code for the tool into the Houdini Source Editor window. Then in the Python Shell do the following:

```
>>> hou.ui.registerViewerState(hou.session.template)
>>> scene_viewer = hou.ui.paneTabOfType(hou.paneTabType.SceneViewer)
>>> scene_viewer.setCurrentState("scrub")
```

Python viewer states

[Python state creating and editing nodes](state_node.html "How to implement a state that manipulates a node.")

[Python state selections](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .")

---

# hou.Python state selections

_Kind: unknown_



[Python scripting](index.html)

# Python state selections

How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Manually scripting selection](#manual) - [Binding a geometry selector](#geo_selector) - [Binding an object selector](#obj_selector) - [Binding a drawable selector](#drawable_selector)    - [Drawable selection format](#drawable_selection) - [Binding entry selectors](#bindings) - [Handle volatile selection](#vol_selection) - [Handle existing selection](#existing_selection) - [Secure selection support](#secure_selection) |

Python viewer states

[Python state nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.")

[Python state handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.")

## Overview 

Often the workflow for a SOP filter node will allow the user to select components (such as polygons or points) for the node to work on. The tool may allow/require multiple selections, for example the “copy to points” tool takes the geometry to copy and the points to copy onto. These selections are then used to fill in “Group” parameters on the newly created node.

There are several ways to support selection for custom tools with Python states:

- [Manually script asking the user for each selection](state_selectors.html#manual). This is the traditional way that existing shelf tools work. We strongly suggest you use this method
- [Bind persistent geometry selectors](state_selectors.html#geo_selector). This makes the active Python state ask for a selection. When the user completes a selection you can accept the selection by returning `True` from the `onSelection()` callback. One or many geometry selectors can be added.
- [Bind persistent object selectors](state_selectors.html#obj_selector). Similar to geometry selectors but expect object selections instead. One or many object selectors can be added.
- [Bind drawable selectors](state_selectors.html#drawable_selector). Enable the python state to select geometries set on [drawables](state_guides.html#drawable-and-geometry-objects).
- [Bind one or more entry selectors](state_selectors.html#bindings). This is similar to manually scripting selections. This method is currently not recommended.

Advanced selection features for Python states:

- [Handle volatile selection](state_selectors.html#vol_selection). Support for accessing a volatile selection when a python state is active.
- [Handle existing selection](state_selectors.html#existing_selection). Accessing an existing selection when a python state is activated.
- [Secure selection support](state_selectors.html#secure_selection). Allows selectors to obey the viewer’s secure selection or not.

## Manually scripting selection 

This is traditional Houdini workflow where a shelf [tool script](tool_script.html "How to write Python scripts for shelf/asset tools.") (usually embedded with the asset it creates) asks for the selections using HOM scripting, then uses utility functions to create the node, then enters the node’s state.

See [tool script](tool_script.html "How to write Python scripts for shelf/asset tools.") for more information on writing tool scripts. See [Python states and nodes](state_node.html "How to implement a state that manipulates a node.") for more information on writing a custom Python state for an asset type.

```
import stateutils
import soptoolutils

pane = stateutils.activePane()
# Only run the selector script if we are in a viewer (not putting the node)
# down in a network editor
if isinstance(pane, hou.SceneViewer):
    # First we'll ask for the primitive(s) to copy
    source = stateutils.Selector(
        name="select_polys",
        geometry_types=[hou.geometryType.Primitives],
        prompt="Select primitive(s) to copy, then press Enter",
        primitive_types=[hou.primType.Polygon],
        # Which paramerer to fill with the prim nums
        group_parm_name="sourcegroup",
        # Which input on the new node to wire this selection to
        input_index=0,
        input_required=True,
    )
    # Then, we'll ask for the points to copy onto
    target = stateutils.Selector(
        name="select_points",
        geometry_types=[hou.geometryType.Points],
        prompt="Select points to copy onto, then press Enter",
        group_parm_name="targetgroup",
        # Remember to wire each selection into the correct input :)
        input_index=1,
        input_required=True,
    )

    # This function takes the list of Selector objects and prompts the user for
    # each selection
    container, selections = stateutils.runSelectors(
        pane, [source, target], allow_obj_selection=True
    )

    # This function takes the container and selections from runSelectors() and
    # creates the new node, taking into account merges and create-in-context
    newnode = stateutils.createFilterSop(
        kwargs, "$HDA_NAME", container, selections
    )
    # Finally enter the node's state
    pane.enterCurrentNodeState()

else:
    # For interactions other than in a viewer, fall back to the low-level
    # function
    soptoolutils.genericTool(kwargs, "$HDA_NAME")
```

## Binding a geometry selector 

You can use [hou.ViewerStateTemplate.bindGeometrySelector](hou/ViewerStateTemplate.html#bindGeometrySelector) to bind a single SOP-level selector that runs when the viewer enters your custom SOP state. When the user completes a selection, Houdini calls your state’s `onSelection()` callback method.

In the `onSelection()` method, you can get a `"selection"` item (a [hou.GeometrySelection](hou/GeometrySelection.html "Represents a component selection performed by the user in a viewport.") object) from the dictionary passed in. You can also get the current selector `"name"` from the dictionary. If you want to accept the selection, return `True` and the Houdini will end the selector and enter your state’s regular operation. You can return `False` to reject the selection, and the selector will continue to run.

This may be useful for [nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool."), for example a state that lets you select components from the display geometry then displays information about them.

Houdini lets you bind multiple geometry selectors, use [hou.SceneViewer.triggerStateSelector](hou/SceneViewer.html#triggerStateSelector) to start and stop individual selectors. Selectors are triggered by name which can be set at binding time.

See [Selection event handlers](python_states.html#selection_event_handlers) for details on the different selection handlers.

```
import hou

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onSelection(self, kwargs):
        sel = kwargs["selection"]
        sel_name = kwargs["name"]
        if sel_name == "selector1":
            # Only accept the selection if it contains three polygons
            are_prims = sel.geometryType() == hou.geometryType.Primitive
            are_all_polys = all(pt == hou.primType.Polygon for pt in sel.primitiveTypes())
            selection = sel.selections()[0]
            count = selection.numSelected()

            return are_prims and are_all_polys and count == 3

        count = 0
        if sel_name == "selector2":
            # selector2 support
            selection = sel.selections()[0]
            count = selection.numSelected()
        return count > 0

template = hou.ViewerStateTemplate(
    "mystate", "My State",
    hou.sopNodeTypeCategory()
)
template.bindFactory(MyState)

# selector #1
template.bindGeometrySelector(
    name="selector1",
    prompt="Select three polygons",
    quick_select=False,
    use_existing_selection=True,
    geometry_types=[hou.geometryType.Primitives],
    primitive_types=[hou.primType.Polygon],
    allow_other_sops=False
)

# selector #2
template.bindGeometrySelector(
    name="selector2",
    prompt="Select a primitive",
    quick_select=True,
    geometry_types=[hou.geometryType.Primitives]
)
```

See the help for [hou.ViewerStateTemplate.bindGeometrySelector](hou/ViewerStateTemplate.html#bindGeometrySelector) for information about the method’s arguments.

## Binding an object selector 

You can use [hou.ViewerStateTemplate.bindObjectSelector](hou/ViewerStateTemplate.html#bindObjectSelector) to bind a single OBJ-level selector that runs when the viewer enters your custom OBJ state. When the user completes a selection, Houdini calls your state’s `onSelection()` callback method.

In the `onSelection()` method, you can get a `"selection"` item (a list of [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") objects) from the dictionary passed in. If you want to accept the selection, return `True` and the Houdini will end the selector and enter your state’s regular operation. You can return `False` to reject the selection, and the selector will continue to run.

Houdini lets you bind multiple object selectors to your state, use [hou.SceneViewer.triggerStateSelector](hou/SceneViewer.html#triggerStateSelector) to start and stop individual selectors. Selectors are triggered by name which can be set at binding time.

```
class MyOBJState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onSelection(self, kwargs):
        cameras = kwargs["selection"]
        print "Number of cameras selected: ", len(cameras)

        return True

template = hou.ViewerStateTemplate("myOBJstate", "My OBJ State", hou.objNodeTypeCategory())
template.bindFactory(MyOBJState)

# Add a selector to select camera objects only
template.bindObjectSelector(
    prompt="Select camera object(s) and press Enter",
    quick_select=False,
    use_existing_selection=True,
    allowed_types=('*cam*',))
```

See the help for [hou.ViewerStateTemplate.bindObjectSelector](hou/ViewerStateTemplate.html#bindObjectSelector) for information about the method’s arguments.

## Binding a drawable selector 

A drawable selector allows you to select [hou.GeometryDrawable](hou/GeometryDrawable.html "Advanced drawable for drawing guide geometries.") and [hou.SimpleDrawable](hou/SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).") entities created by a python state. Use [hou.ViewerStateTemplate.bindDrawableSelector](hou/ViewerStateTemplate.html#bindDrawableSelector)
to bind a drawable selector to the python state.

A drawable selector is similar to a geometry or object selector in many aspects:

- Drawable components can be selected or located with the Houdini select tool options such as box selection and lasso selection.
- The selection and locating of drawable components is detected by Houdini.
- Can be bound to python states at registration time.
- The onSelection handler is called when a drawable selection occurs.

But it also differs from a regular selector:

- Python states are responsible for drawing the located and selected drawable elements.
- The onLocateSelection handler is called when drawable components are located (mouse is hovering over), this allows the python state to highlight a geometry component.
- Can only select drawable geometries, other scene geometries are just ignored when hovering the mouse over.
- Any drawable components can be selected regardless of the Select tool geometry mode menu.
- Secure selection setting doesn’t apply to a drawable selector.

Like for selectors such as geometry and object locators, the python state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection
formatted as a python dictionary containing the selected component indices. The `onLocateSelection` handler can be implemented by the python state plug-in to receive new drawable locate information when the
mouse hover over drawables. The new selections and locate information are stored in the `drawable_selection` entry of each handler `kwargs` dictionary.

### Drawable selection format 

The `onSelection` handler is called whenever drawable components are selected. The `onLocateSelection` handler is called whenever drawable components are located. Both handlers receive the drawable component
information in a python dictionary stored in the `drawable_selection` entry of the `kwargs`. The information is formatted as follows:

| Drawable dictionary | Component | Data |
| --- | --- | --- |
| drawable name | face | list of primitive indices on the drawable geometry. |
|  | line | list of point indices on the drawable geometry. First and second indices describes a line, third and fourth another line and so on. |
|  | point | list of point indices on the drawable geometry. |

A `drawable_selection` entry example:

```
{
    "box_lines" : {
          "line" : [5, 7, 6, 4, 7, 6, 7, 2, 3, 6],
    },
    "simple_tube" : {
          "face" : [3, 8, 7, 6, 5, 4],
          "line" : [4, 19, 3, 4, 5, 20, 4, 5, 6, 21, 5, 6, 7, 22, 6, 7],
          "point" : [8, 4, 5, 6, 7],
    },
    "tube_lines" : {
          "line" : [1, 16, 0, 1, 15, 0, 1, 2, 17, 16, 14, 29, 13, 14, 14, 0],
    },
    "tube_points" : {
          "point" : [17, 14, 2, 1, 0, 16],
    }
}
```

This example uses a drawable selector to highlight the points of located lines.

```
import hou

def createViewerStateTemplate():
    state_typename = "highlight_line_points"
    state_label = "Highlight Line Points Demo"
    state_cat = hou.sopNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon("MISC_python")

    template.bindDrawableSelector("Select a drawable component", 
        name="my_drawable_selector",
        auto_start=True, 
        drawable_mask=["box_lines"])

    return template

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        # A wireframe drawable box to locate
        self.box_lines = hou.GeometryDrawable(self.scene_viewer, 
            hou.drawableGeometryType.Line, "box_lines")
        self.box_lines.setParams({"color1":hou.Color(1,1,0)})

        # Drawable to highlight the points of the located lines.
        self.box_points_h = hou.GeometryDrawable(self.scene_viewer, 
            hou.drawableGeometryType.Point, "box_points_h")
        self.box_points_h.setParams({"color1":hou.Color(1,0,0), "radius":7, 
            "style":hou.drawableGeometryPointStyle.LinearSquare})

    def onEnter(self, kwargs):
        verb = hou.sopNodeTypeCategory().nodeVerb("box")
        verb.setParms({"type" : 1, "divrate":(5,5,5), "size":(3,3,3), "t": (0,1,0) })
        geo = hou.Geometry()
        verb.execute(geo, [])

        self.box_lines.setGeometry(geo)
        self.box_points_h.setGeometry(geo)

        self.box_lines.show(True)

    def onDraw( self, kwargs ):
        handle = kwargs["draw_handle"]
        self.box_lines.draw(handle)    
        self.box_points_h.draw(handle)    

    def onLocatedSelection(self, kwargs):
        self.box_points_h.show(False)

        # Iterate over the selection to set the points to highlight.
        for k,v in kwargs["drawable_selection"].items():

            if k == "box_lines":
                if "line" in v:
                    indices = v["line"]
                    self.box_points_h.setParams({"indices":indices})
                    self.box_points_h.show(True)

    def onStopSelection(self, kwargs):
        selector_name = kwargs["name"]

        if selector_name == "my_drawable_selector":
            # Clear the located components
            self.box_points_h.show(False)
```

See [Selection event handlers](python_states.html#selection_event_handlers) for details on the drawable selector handlers.

Your python state can also react to selection modifiers as selected in the Select tool menu (such as Add, Toggle and
Remove). This example colorizes the located components with regards to the selected modifier by using the
`viewerstate.utils.DrawableSelectorColors` class which provides the standard Houdini colors for modifiers.

```
import hou
import viewerstate.utils as su

class State(object):

    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self.selection = None

        # Manage the selector colors
        self.colors = su.DrawableSelectorColors(self.scene_viewer)            

        # Face drawable for picking/selection
        self.faces = hou.GeometryDrawable(self.scene_viewer, hou.drawableGeometryType.Face, 
                                        "faces")
        self.faces.setParams({"color1":(0,0,0,0.5)})

        # Face for highlights
        self.faces_h = hou.GeometryDrawable(self.scene_viewer, hou.drawableGeometryType.Face, 
                                        "faces_h")
        # Face for selection
        self.faces_s = hou.GeometryDrawable(self.scene_viewer, hou.drawableGeometryType.Face, 
                                        "faces_s")
        self.faces_s.setParams({"color1":self.colors["s"]})

        # Non-selectable line drawable
        self.lines = hou.GeometryDrawable(self.scene_viewer, hou.drawableGeometryType.Line, 
                                        "lines")
        self.lines.setParams({"color1":(1,1,1,0.5)})

    def onEnter(self, kwargs):
        verb = hou.sopNodeTypeCategory().nodeVerb('sphere')
        verb.setParms({"type" : 2, "rad":(1,1,1), "rows": 50, "cols": 50})
        geo = hou.Geometry()
        verb.execute(geo, [])

        self.faces.setGeometry(geo)        
        self.faces_h.setGeometry(geo)
        self.faces_s.setGeometry(geo)
        self.faces.show(True)

        self.lines.setGeometry(geo)
        self.lines.show(True)

    def onDraw( self, kwargs ):
        handle = kwargs["draw_handle"]
        self.faces.draw(handle)    
        self.faces_h.draw(handle)    
        self.faces_s.draw(handle)    

        self.lines.draw(handle)

    def onLocatedSelection(self, kwargs):        
        self.faces_h.show(False)

        # Iterate over the located faces to highlight.
        for k,v in kwargs["drawable_selection"].items():
            if k == "faces" and "face" in v:
                indices = v["face"]

                # Set the drawable with the face color to match the selected modifier
                self.faces_h.setParams({"indices":indices, "color1":self.colors["face"]})
                self.faces_h.show(True)

    def onSelection(self, kwargs):
        if "drawable_selection" in kwargs:
            self.selection = kwargs["drawable_selection"]

            self.faces_h.show(False)
            self.faces_s.show(False)

            if not self.selection:
                return

            # Iterate over the selected drawables to draw the selected 
            # faces.
            for k,v in self.selection.items():

                if k == "faces" and "face" in v:
                    indices = v["face"]
                    if len(indices):
                        self.faces_s.setParams({"indices":indices})
                        self.faces_s.show(True)

        return False

def createViewerStateTemplate():
    state_typename = kwargs["type"].definition().sections()["DefaultState"].contents()
    state_label = "Drawable selector modifier demo"
    state_cat = hou.sopNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon(kwargs["type"].icon())

    hk1 = su.hotkey(state_typename, "drawable selector", "1")

    template.bindDrawableSelector("Select a drawable component", 
        name="my_drawable_selector",
        auto_start=True, 
        drawable_mask=["faces"],
        hotkey=hk1)    

    return template
```

## Binding entry selectors 

**This method is currently not recommended**.

Theoretically, you can use [hou.ViewerStateTemplate.bindSelector](hou/ViewerStateTemplate.html#bindSelector) to bind one or more component selectors to your state, similar to using the `stateutils.Selector` objects and `stateutils.runSelectors()` in the script above. The state would run through these selectors and then let you create the node in the state’s `onGenerate()` callback.

However, we recommend you manually script the selections and creating the node using utility functions as described above.

## Handle volatile selection 

Volatile selection (i.e. selection via the `select` state) is supported with viewer states by simply
implementing the `onSelection` handler. This is the same handler you would normally implement when
binding a viewer state selector of a given [category](hou/NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") or a drawable selector.
But there is no need to bind any selectors to support the volatile selection. Details about selection handlers
can be found [here](python_states.html#selection_event_handlers).

When you terminate the volatile selection by tapping the `S` key, `onSelection` will be called with
the selected elements as input. Implementing the `onStartSelection` handler is fruitless for a volatile
selection as this callback is designed for python state selectors only and won’t get called before the
volatile selector has ended, same goes for the `onStopSelection`.

## Handle existing selection 

It is possible to access the current selection when a state is entered. If a selection already exists
when the state is entered, Houdini will pass the selected element(s) to the `onSelection` handler and
will consume the selection automatically.

Like for a volatile selection, there is no need to bind a selector for handling an existing selection,
just implementing `onSelection` will suffice. If one or more selectors are bound, Houdini will use
either the `auto_start` selector or the first one set with `use_existing_selector=True`.

## Secure selection support 

You can configure selectors to obey or change the current viewer’s **secure selection** when a selector
starts. Secure selection can be useful to prevent accidentally changing the selection when the user
meant to click a handle for instance.

Selectors can be registered with one of the following secure selection option:

- Obey: The selector follows the current viewer’s secure selection setting. This is the default option.
- On: The selector sets the current viewer’s secure selection to On when it starts. With this option,
  the previous viewer’s secure selection setting is restored when the state exits.
- Off: The selector sets the current viewer’s secure selection to Off when it starts. With this option,
  the previous viewer’s secure selection setting is restored when the state exits.
- Ignore: With this option a selector ignores the viewer’s secure selection setting and can always
  select elements.

When secure selection is on, the active selector is passive and the user cannot change the current
selection. When secure selection is off, the user can change the current selection.

For more details see:

- [hou.ViewerStateTemplate.bindGeometrySelector](hou/ViewerStateTemplate.html#bindGeometrySelector)
- [hou.ViewerStateTemplate.bindObjectSelector](hou/ViewerStateTemplate.html#bindObjectSelector)
- [hou.ViewerStateTemplate.bindDynamicsSelector](hou/ViewerStateTemplate.html#bindDynamicsSelector)
- [hou.ViewerStateTemplate.bindDynamicsPointSelector](hou/ViewerStateTemplate.html#bindDynamicsPointSelector)
- [hou.ViewerStateTemplate.bindDynamicsPolygonSelector](hou/ViewerStateTemplate.html#bindDynamicsPolygonSelector)
- [hou.SceneViewer.isSecureSelection](hou/SceneViewer.html#isSecureSelection)
- [hou.SceneViewer.setSecureSelection](hou/SceneViewer.html#setSecureSelection)

Python viewer states

[Python state nodeless states](state_nodeless.html "How to implement a state that does not work on a specific node, like a viewer or inspector tool.")

[Python state handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.")

---

# hou.Python state handles

_Kind: unknown_



[Python scripting](index.html)

# Python state handles

How to bind handles to your state and react to user interaction with the handles.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Static handles](#static-handles) - [Dynamic handles](#dynamic-handles)    - [onHandleToState](#handle_to_state)   - [onStateToHandle](#state_to_handle)   - [Extra notifications](#extra-notifications) - [Handle types](#handle_types)    - [Handle settings](#handle_settings)      - [HUD integer slider settings](#hudintslider)     - [HUD slider settings](#hudslider)     - [xform settings](#xform_settings)     - [boundingbox settings](#boundingbox_settings)     - [Handle snapping](#handle_snapping) |

Python viewer states

[Python state selections](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .")

[Python state parameters](state_parameters.html "How to bind parameters to your state and react to parameter change.")

## Overview 

The standard way to allow the user to interactively edit parameters by working in a node’s viewer state is by binding *handles* to node parameters.

Even though it’s possible to interpret lower-level [input device events](state_events.html#input_events), handles are likely still the main way you will set up user interaction in your state. Handles can be very powerful on their own, letting you specify a ready-made user interface for a wide variety of parameter setups. You can choose from a large library of different handles.

You *bind* handles to your state when the state template is created. Currently, you cannot dynamically create or destroy handles – you must specify ahead of time all the handles your state will need. However you can dynamically manipulate handles with [hou.Handle](hou/Handle.html "Gives access to an handle bound to a viewer state.").

## Static handles 

A *static* handle binding supports a simple 1:1 mapping of handle parameters to node parameters. This is often all you need, since handle parameters such as translate, rotation, scale, length, and so on, often correspond exactly to parameters you have on your node.

For each static handle you want to add to your state, call [hou.ViewerStateTemplate.bindHandleStatic](hou/ViewerStateTemplate.html#bindHandleStatic) with the name of the handle type, an internal name for the handle (each handle’s name must be unique amongst other handles in the tool), and a list of `("node_parm_name", "handle_parm_name")` tuples mapping node parameters to handle parameters.

You can run the example below in the Python Source Editor for a quick test:

```
import hou

class PythonMeasureState():
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

template = hou.ViewerStateTemplate(
    "pythonmeasure",
    "Python Measure",
    hou.sopNodeTypeCategory()
)
template.bindFactory(PythonMeasureState)

# Assume the asset this state is for has two translate
# parameters, "start" and "end"
template.bindHandleStatic(
    "xform", "start_handle",
    [("startx", "tx"), ("starty", "ty"), ("startz", "tz")]
)
template.bindHandleStatic(
    "xform", "end_handle",
    [("endx", "tx"), ("endy", "ty"), ("endz", "tz")]
)

hou.ui.registerViewerState(template)
```

## Dynamic handles 

Dynamic handle bindings let you decide in a [callback](python_states.html#dynamic_handle_handlers) function
how changes to a handle affect parameters on the node, or how changes to parameters on the node affect
handle parameters.

For each dynamic handle you want to add to your state, call [hou.ViewerStateTemplate.bindHandle](hou/ViewerStateTemplate.html#bindHandle)
with the name of the handle type, and an internal name for the handle (each handle’s name must be
unique amongst other handles in the tool).

Note

[hou.ViewerStateTemplate.bindHandle](hou/ViewerStateTemplate.html#bindHandle) takes a `cache_previous_parms` boolean argument.

If you pass `cache_previous_parms=True`, Houdini keeps track of the handle values and in the [handle callback](state_handles.html#handle_to_state) gives you both the *previous* and the *new* handle values. This can be useful if you want to track deltas, for example to see how fast the user is moving the handle.

If you pass `False` (the default), Houdini does not pass the previous values to the [handle callback](state_handles.html#handle_to_state).

You can run the example below in the Python Source Editor for a quick test:

```
from __future__ import print_function
import hou

class PythonTwistState():
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onHandleToState(self, kwargs):
        # Called when the user manipulates a handle

        handle_name = kwargs["handle"]
        parms = kwargs["parms"]
        prev_parms = kwargs["prev_parms"]

        print("User edited handle:", handle_name)
        for parm_name in kwargs["mod_parms"]:
            old_value = prev_parms[parm_name]
            new_value = parms[parm_name]
            print("%s was: %s now: %s" % (parm_name, old_value, new_value))

    def onStateToHandle(self, kwargs):
        # Called when the user changes parameter(s), so you can update
        # dynamic handles if necessary

        parms = kwargs["parms"]
        print("Parameters are now:", parms)
        for p in parms:
            print(p)

template = hou.ViewerStateTemplate(
    "pythontwist",
    "Python Twist",
    hou.sopNodeTypeCategory()
)
template.bindFactory(PythonTwistState)
template.bindHandle("xform", "twist_handle", cache_previous_parms=True)

hou.ui.registerViewerState(template)
```

The dictionary passed to the dynamic handle event methods contains the following standard items:

`node`

Contains a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance representing the node being operated on by the current state.

`Menu items`

A list of values associated with [menu items](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.") currently installed by the state. Use the menu item name as key to get the values.

`state_parms`

Contains the names representing the state parameters tied to the current state. This dictionary
is used for modifying the parameter states. See the details [here](state_parameters.html#state_parms).

`state_flags`

A dictionary containing various flags associated to the state. State flags can be set by all state handlers via their `kwargs` argument.

| Flag | Notes |
| --- | --- |
| `mouse_drag` | Controls whether a mouse drag event (with the  up) is generated or not. Mouse drag events are generated by default (`True`).  When `mouse_drag` is `False`, no mouse drag event is generated. If a selector is active, the selectable elements will not be highlighted.  If mouse drag events are not required by your state, consider setting `mouse_drag` to `False` to reduce the overhead.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onEnter( self, kwargs):         kwargs['state_flags']['mouse_drag'] = False         ... ``` |
| `redraw` | The flag triggers a redraw of the viewport on a mouse move or mouse wheel event when it’s set to `True`.  By default the viewport always redraw. To reduce performance issues with large scenes, `redraw` should be set to `False` when your state doesn’t require a redraw of the viewport.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onMouseEvent( self, kwargs):         kwargs['state_flags']['redraw'] = False         if __some_redraw_test__:             kwargs['state_flags']['redraw'] = True         ... ``` |
| `indirect_handle_drag` | When set to `True` (the default), this flag enables the handle indirect dragging from the viewport (with  down). When the flag is set to `False`, indirect handle dragging is disabled.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onEnter( self, kwargs):                             # Disable indirect handle dragging. Handle parms can                              # no longer be modified by dragging the MMB in the                             # viewport.         kwargs['state_flags']['indirect_handle_drag'] = False         ... ``` |
| `exit_on_node_select` | This flag determines whether the state is exited or remains active when a different node is selected. If set to True (which is the default behavior), the state exits when a different node is selected. If set to False, the state remains active even when a different node is selected. The `exit_on_node_select` flag can be used with both node-less and node-aware states.  ``` class MyState(object):     def __init__(self, state_name, scene_viewer):         self.state_name = state_name         self.scene_viewer = scene_viewer      def onGenerate( self, kwargs):         # Set this node-less state to remains active when          # a node selection occurs.         kwargs['state_flags']['exit_on_node_select'] = False         ... ``` |

`interrupt_state`

The name of the state that is interrupting the python state when a
volatile state is activated, or an empty string.

### onHandleToState 

This lets you update node parameters (and/or the state/display) when a handle changes.

The dictionary passed to this method contains the following extra items:

`handle`

The string ID of the handle.

`parms`

A dictionary containing the new handle parameter values.

`mod_parms`

A list of of the names of parameters that changed.

`prev_parms`

This key is **only present** if you passed `cache_previous_parms=True` to the [hou.ViewerStateTemplate.bindHandle](hou/ViewerStateTemplate.html#bindHandle) method.

This is a dictionary containing the previous handle parameter values.
This can be useful for computing deltas.

`ui_event`

A [hou.UIEvent](hou/UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") object to access the handle status. For instance, you can use the [hou.uiEventReason](hou/uiEventReason.html "Values representing reasons Houdini generated a particular UI event.") value returned by [hou.UIEvent.reason](hou/UIEvent.html#reason) to know if the user has started or finished dragging the handle.

These [hou.uiEventReason](hou/uiEventReason.html "Values representing reasons Houdini generated a particular UI event.") values have different meanings for `onHandleToState`:

- `uiEventReason.Active`: User is dragging the handle.
- `uiEventReason.Changed`: User has finished dragging the handle. `prev_parms` should contain the most recent handle values at this point.
- `uiEventReason.Start`: User has started dragging the handle.
- `uiEventReason.Picked`: Handle menu action, hotkey or mouse click. For instance, a Picked value is generated when clicking on a `HUD` slider.

### onStateToHandle 

This method is called separately *for each dynamic handle* bound to your state *whenever a parameter on the node changes*. It lets you update handle parameters to match changed node parameters.

The dictionary passed to this method contains the following extra items:

`handle`

The name of the handle.

`parms`

A dictionary mapping the handle’s parameter names to values. **You can change the values in this dictionary to edit the handle parameters**.

In this method you would read parameters from the node’s parameters, and do whatever dynamic updates of the handle’s parameters in `kwargs["parms"]` you want:

```
def onStateToHandle(self, kwargs):
    node = kwargs["node"]
    handle_parms = kwargs["parms"]
    if kwargs["handle"] == "my_angle":
        node_tx = node.parm("tx").evalAsFloat()
        handle_parms["tx"] = node_tx * 2
```

### Extra notifications 

Houdini provides special callbacks to notify the state when the user has started or ended the manipulation
of dynamic handles.

[`onBeginHandleToState`](python_states.html#dynamic_handle_handlers) is called right
before the `onHandleToState` callback. `onBeginHandleToState` could be used, for example, to
[open an undo block](hou/SceneViewer.html#beginStateUndo) and perform undoable operations while the
user manipulate the handle.

[`onEndHandleToState`](python_states.html#dynamic_handle_handlers) is called after `onHandleToState`
has been called. The callback can then be used to [close the undo block](hou/SceneViewer.html#endStateUndo)
that may have been opened in `onBeginHandleToState`.

## Handle types 

| Name | Description | Parameters |
| --- | --- | --- |
| `angle` | A position and rotation handle. | `input, onoff, px, py, pz, rx, ry, rz, scale, trs_order, tx, ty, tz, xyz_order` |
| `bboxvector` | Bounding Box Vector | `input, onoff, scale, twist, tx, ty, tz, vx, vy, vz` |
| `boundingbox` | Bounding Box | `centerx, centery, centerz, constant_scale, onoff, rx, ry, rz, sizex, sizey, sizez, uniform_scale` |
| `boundingrect` | Bounding Rectangle | `centerx, centery, centerz, constant_scale, onoff, orient, rx, ry, rz, sizex, sizey, sizez, uniform_scale` |
| `boundboundingbox` | Bounder Bounding Box | `bound_type, centerx, centery, centerz, constant_scale, onoff, orient, rx, ry, rz, sizex, sizey, sizez, uniform_scale` |
| `circle` | Circle Transform | `onoff, orient, rx, ry, rz, sx, sy, tx, ty, tz` |
| `clayxlate` | Clay Translate | `input, onoff, tx, ty, tz, u, v` |
| `curvepoint` | Curve Point Options | `keepingeo, pointlist` |
| `distance` | Distance | `dist, input, onoff, px, py, pz, vx, vy, vz` |
| `domain` | Domain | `input, onoff, u0, u1, v0, v1` |
| `edit` | Edit | `brushswitcher, dist, handle_group_pivot, input, inputtype, localspace, onoff, pivot_comp_rx, pivot_comp_ry, pivot_comp_rz, pivot_comp_shear_xy, pivot_comp_shear_xz, pivot_comp_shear_yz, pivot_comp_sx, pivot_comp_sy, pivot_comp_sz, pivot_comp_trs_order, pivot_comp_tx, pivot_comp_ty, pivot_comp_tz, pivot_comp_xyz_order, pivot_rx, pivot_ry, pivot_rz, px, py, pz, rx, ry, rz, shear_xy, shear_xz, shear_yz, switcher, sx, sy, sz, trs_order, tx, ty, tz, upx, upy, upz, xyz_order` |
| `extrude` | Extrude | `roup_pivot, grst_order , grx , gry , grz , gshear_xy , gshear_xz , gshear_yz , gsx , gsy , gsz , gtx , gty , gtz , gxyz_order , input, onoff, pivot_comp_in_obj_prexform, pivot_comp_rx, pivot_comp_ry, pivot_comp_rz, pivot_comp_shear_xy, pivot_comp_shear_xz, pivot_comp_shear_yz, pivot_comp_sx, pivot_comp_sy, pivot_comp_sz, pivot_comp_trs_order, pivot_comp_tx, pivot_comp_ty, pivot_comp_tz, pivot_comp_xyz_order, pivot_rx, pivot_ry, pivot_rz, px, py, pz, roffsetx, roffsety, roffsetz, rpivotx, rpivoty, rpivotz, rpostx, rposty, rpostz, rprex, rprey, rprez, rx, ry, rz, shear_xy, shear_xz, shear_yz, soffsetx, soffsety, soffsetz, spivotx, spivoty, spivotz, sx, sy, sz, trs_order, tx, ty, tz, uniform_scale, xyz_order` |
| `extrude2` | Extrude v2 | `input, onoff, pivot_comp_in_obj_prexform, pivot_comp_rx, pivot_comp_ry, pivot_comp_rz, pivot_comp_shear_xy, pivot_comp_shear_xz, pivot_comp_shear_yz, pivot_comp_sx, pivot_comp_sy, pivot_comp_sz, pivot_comp_trs_order, pivot_comp_tx, pivot_comp_ty, pivot_comp_tz, pivot_comp_xyz_order, pivot_rx, pivot_ry, pivot_rz, px, py, pz, roffsetx, roffsety, roffsetz, rpivotx, rpivoty, rpivotz, rpostx, rposty, rpostz, rprex, rprey, rprez, rx, ry, rz, shear_xy, shear_xz, shear_yz, soffsetx, soffsety, soffsetz, spivotx, spivoty, spivotz, sx, sy, sz, trs_order, tx, ty, tz, uniform_scale, xform_front, xyz_order` |
| `fallbackvector` | Vector with Fallback | `onoff, scale, useval, vx, vy, vz` |
| `hudintslider` | HUD Int Slider | `value, onoff`  [settings](state_handles.html#hudintslider) |
| `hudslider` | HUD Slider | `value, onoff`  [settings](state_handles.html#hudslider) |
| `isosegment0` | Isoparm Segment | `input , knotu, knotv, onoff, scale, useu, width` |
| `isosegment1` | Isoparm Segment | `input, onoff, knotu, knotv, scale, useu, width` |
| `mousewheelbump` | Mouse Wheel Bump | `onoff, value` |
| `mousewheelradius` | Mouse Wheel Radius | `radius` |
| `pasterange` | Paste Range | `input1, input2, onoff, u0, u1, v0, v1` |
| `peak` | Peak | `dist, input, onoff, radius, px, py, pz, vx, vy, vz` |
| `pill` | Pill | `botheight, botrx, botry, botrz, cbotheight, cbotrx, cbotry, cbotrz, colorb, colorg, colorr, corient, crx, cry, crz, csx, csy, csz, ctopheight, ctoprx, ctopry, ctoprz, ctx, cty, ctz, czfactor, orient, onoff, rigadjrx, rigadjry, rigadjrz, rigadjsx, rigadjsy, rigadjsz, rigadjtx, rigadjty, rigadjtz, rigadjzfactor, rx, ry, rz, topheight, toprx, topry, toprz, tx, ty, tz, x, y, z, zfactor` |
| `pivot` | Pivot | `input, onoff, tx, ty, tz` |
| `project` | Project | `axis, input, onoff, scale, twist, vx, vy, vz` |
| `softxform` | Soft Transformer | `input, localspace, onoff, pivot_comp_in_obj_prexform, pivot_comp_rx, pivot_comp_ry, pivot_comp_rz, pivot_comp_shear_xy, pivot_comp_shear_xz, pivot_comp_shear_yz, pivot_comp_sx, pivot_comp_sy, pivot_comp_sz, pivot_comp_trs_order, pivot_comp_tx, pivot_comp_ty, pivot_comp_tz, pivot_comp_xyz_order, pivot_rx, pivot_ry, pivot_rz, px, py, pz, roffsetx, roffsety, roffsetz, rpivotx, rpivoty, rpivotz, rpostx, rposty, rpostz, rprex, rprey, rprez, rx, ry, rz, shear_xy, shear_xz, shear_yz, soffsetx, soffsety, soffsetz, spivotx, spivoty, spivotz, sx, sy, sz, trs_order, tx, ty, tz, uniform_scale, upx, upy, upz, xyz_order` |
| `sphere` | Sphere Transformer | `onoff, orient, rx, ry, rz, sx, sy, sz, tx, ty, tz` |
| `translate` | Translate | `input, onoff, tx, ty, tz` |
| `torus` | Torus Transformer | `onoff, orient, rx, ry, rz, sx, sy, tx, ty, tz` |
| `tube` | Tube Transformer | `onoff, orient, rx, ry, rz, sx, sy, sz, tx, ty, tz` |
| `uisoparm` | U Isoparm | `input, k, onoff` |
| `uvedit` | UV Edit Manipulator | `input, onoff, px, py, rz, shear_xy, sx, sy, trs_order, tx, ty, xyz_order` |
| `uvedit_reversez` | Texture Transformer | `input, onoff, rz, sx, sy, tx, ty` |
| `uvpoint` | UV Point | `input, onoff, px, py, pz, rx, ry, rz, sx, sy, sz, u, v` |
| `uvproject` | UV Project Manipulator | `onoff, projtype, px, py, pz, rx, ry, rz, sx, sy, sz, torrad, trs_order, tx, ty, tz, xyz_order` |
| `uvrange` | UV Range Manipulator | `onoff, projtype, px, py, pz, rx, ry, rz, sx, sy, sz, torrad, trs_order, tx, ty, tz, u0, u1, v0, v1, xyz_order` |
| `uvxform` | UV Transform Manipulator | `group_pivot, input, onoff, px, py, rz, shear_xy, sx, sy, trs_order, tx, ty, xyz_order` |
| `uvunwrap` | UV Unwrap Manipulator | `input, onoff, projplanes, px, py, pz, ref_input, rx, ry, rz, trs_order, tx, ty, tz, xyz_order` |
| `vector` | Vector | `input, onoff, scale, twist, tx, ty, tz, vx, vy, vz` |
| `visoparm` | V Isoparm | `input, k, onoff` |
| `xform` | Transformer | `input, onoff, pivot_comp_in_obj_prexform, pivot_comp_rx, pivot_comp_ry, pivot_comp_rz, pivot_comp_shear_xy, pivot_comp_shear_xz, pivot_comp_shear_yz, pivot_comp_sx, pivot_comp_sy, pivot_comp_sz, pivot_comp_trs_order, pivot_comp_tx, pivot_comp_ty, pivot_comp_tz, pivot_comp_xyz_order, pivot_rx, pivot_ry, pivot_rz, px, py, pz, roffsetx, roffsety, roffsetz, rpivotx, rpivoty, rpivotz, rpostx, rposty, rpostz, rprex, rprey, rprez, rx, ry, rz, shear_xy, shear_xz, shear_yz, soffsetx, soffsety, soffsetz, spivotx, spivoty, spivotz, sx, sy, sz, trs_order, tx, ty, tz, uniform_scale, xyz_order` |

### Handle settings 

Settings are attributes for changing the handle behavior.

See also:

- [hou.Handle.applySettings](hou/Handle.html#applySettings)
- [hou.ViewerStateTemplate.bindHandle](hou/ViewerStateTemplate.html#bindHandle)
- [hou.ViewerStateTemplate.bindStaticHandle](hou/ViewerStateTemplate.html#bindStaticHandle)

#### HUD integer slider settings 

`hudharbourname('name')` Assigns the slider to a group. Sliders in the same group will dock together.

`hudharbourx(int)` Slider group X position.

`hudharboury(int)` Slider group Y position.

`hudnameside(int)` Label position: top(1), left(2), right(3), bottom(4)

`hudrangehigh(int)` Slider range high value.

`hudrangelow(int)` Slider range low value.

`hudlockhigh(int)` When set to 1, the slider’s high limit is set to `hudrangehigh` and cannot move beyond this value.

`hudlocklow(int)` When set to 1, the slider’s low limit is set to `hudrangelow` and cannot move below this value.

`hudvalueside(int)` Value position: top(1), left(2), right(3), bottom(4)

`hudx(int)` X position in the viewer pane.

`hudy(int)` Y position in the viewer pane.

`hudw(int)` Width

`hudh(int)` Height

#### HUD slider settings 

`hudharbourname('name')` Assigns the slider to a group. Sliders in the same group will dock together.

`hudharbourx(int)` Slider group X position.

`hudharboury(int)` Slider group Y position.

`hudnameside(int)` Label position: top(1), left(2), right(3), bottom(4)

`hudrangehigh(float)` Slider range high value.

`hudrangelow(float)` Slider range low value.

`hudlockhigh(int)` When set to 1, the slider’s high limit is set to `hudrangehigh` and cannot move beyond this value.

`hudlocklow(int)` When set to 1, the slider’s low limit is set to `hudrangelow` and cannot move below this value.

`hudvalueside(int)` Value position: top(1), left(2), right(3), bottom(4)

`hudx(int)` X position in the viewer pane.

`hudy(int)` Y position in the viewer pane.

`hudw(int)` Width

`hudh(int)` Height

#### xform settings 

`translate(int)` Enable (1) or disable (0) the `xform` translate mode.

`scale(int)` Enable (1) or disable (0) the `xform` scale mode.

`rotate(int)` Enable (1) or disable (0) the `xform` rotate mode.

`snap_to_selection(int)` Allow snapping to selected geometry components if set to 1. See details [here](state_handles.html#handle_snapping).

#### boundingbox settings 

`translate(int)` Enable (1) or disable (0) the `boundingbox` translate mode.

`rotate(int)` Enable (1) or disable (0) the `boundingbox` rotate mode.

`snap_to_selection(int)` Allows snapping to selected geometry components if set to 1. See details [here](state_handles.html#handle_snapping).

#### Handle snapping 

Most handles (e.g. xform, pivot, distance, boundingbox, etc…) want to avoid
snapping to selected components. The assumption is that these handles will be moving the selected geometry, so snapping the handle to that same geometry will
result in a bad feedback loop. In most situations, the selection we're talking
about here is the cook selection generated by the node.

Houdini can only distinguish between selected and unselected geometry components
when there is a selection present. When there is no selection present, Houdini
treats the entire geometry generated by a node bound to that handle as selected,
preventing the handle from snapping to it. The `snap_to_selection` setting is
used to control whether the handle should snap to selected components and can be
applied to handles with the usual APIs:

- [hou.Handle.applySettings](hou/Handle.html#applySettings)
- [hou.ViewerStateTemplate.bindHandle](hou/ViewerStateTemplate.html#bindHandle)
- [hou.ViewerStateTemplate.bindStaticHandle](hou/ViewerStateTemplate.html#bindStaticHandle)

Python viewer states

[Python state selections](state_selectors.html "How to allow the user to select geometry as part of working with your SOP node state or to select objects with your OBJ node state .")

[Python state parameters](state_parameters.html "How to bind parameters to your state and react to parameter change.")

---

# hou.Python state parameters

_Kind: unknown_



[Python scripting](index.html)

# Python state parameters

How to bind parameters to your state and react to parameter change.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Binding the parameter](#binding-the-parameter) - [Responding to parameter changes](#param_change) - [Updating the parameter UI](#param_update)    - [Callbacks with update capability](#callbacks-with-update-capability) |

Python viewer states

[Python state handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.")

[Python state guide geometry](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.")

## Overview 

State parameter are used for controlling the behavior of viewer states. For instance, you could use a float
parameter for scaling a guide geometry or define a button parameter to fire a specific script.
Parameters bound to a state can be modified in the `Parameter Dialog` and optionally in the
`Operation Toolbox Dialog` located above the viewport.

## Binding the parameter 

You can define one or multiple parameters during the state registration. [hou.ViewerStateTemplate.bindParameter](hou/ViewerStateTemplate.html#bindParameter)
let you add a parameter template to the state by defining settings like the parameter name, the data
type it holds, etc… The resulting template is used for instantiating the real parameter when a state
instance is created.

Below is the state implementation of the demo scene: `$HH/viewer_states/examples/state_parms_demo.hip`.
The scene is embedding an OBJ state which is using parameters to drive the drawing of text in the viewport.

Note: The `onParmChangeEvent` callback is explained [here](state_parameters.html#param_change) and the `state_parm` dictionary is explained [here](state_parameters.html#param_update).

```
import hou
import viewerstate.utils as su

# Define a menu parameter with predefined text size values that will only appear 
# in the Parameter dialog 
menu_item_info = [
    ('text_size_05', '0.5', 'BUTTONS_calc'), 
    ('text_size_1', '1.0', 'BUTTONS_calc'), 
    ('text_size_2', '2.0', 'BUTTONS_calc'), 
    ('text_size_5', '5.0', 'BUTTONS_calc')]

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer        
        self.text_scale = hou.Vector3()
        self.menu_item_dict = { menu_items[0]:float(menu_items[1]) for menu_items in menu_item_info}

        # drawable for drawing a text string in the viewport
        self.text_drawable = hou.TextDrawable(self.scene_viewer, 'text_drawable_name',
            params = {'margins': (10.0,10.0)} )
        self.text_drawable.show(True)

    def onEnter(self, kwargs):
        """
        Disable a few parameters when entering the state
        """
        node = kwargs['node']
        state_parms = kwargs['state_parms']

        # set the text scale 
        size = state_parms['text_size']['value']
        self.text_scale = hou.Vector3(size,size,size)

        # hide the text size preset menu and uncheck the toggle button
        state_parms['text_size_menu']['visible'] = False
        state_parms['enable_text_size_menu']['value'] = False

    def onParmChangeEvent(self, kwargs):
        """
        React to parameter changes
        """
        parm_name = kwargs['parm_name']
        parm_value = kwargs['parm_value']
        state_parms = kwargs['state_parms']

        if parm_name == 'text_size':
            # Set the text scale
            self.text_scale = hou.Vector3(parm_value,parm_value,parm_value)            
        elif parm_name == 'text_size_menu':
            # Set the size with the selected preset
            size = self.menu_item_dict[parm_value]
            self.text_scale = hou.Vector3(size,size,size)
            state_parms['text_size']['value'] = size
        elif parm_name == 'text_size_reset':
            # Reset the text size
            size = 1.0
            self.text_scale = hou.Vector3(size,size,size)
            state_parms['text_size']['value'] = size
        elif parm_name == 'enable_text_size_menu':
            # Enable or disable the text size menu
            state_parms['text_size_menu']['visible'] = parm_value

        # force a redraw of the text
        self.scene_viewer.curViewport().draw()

    def onDraw( self, kwargs ):
        # draw the text in the viewport lower left (default origin)
        handle = kwargs['draw_handle']
        state_parms = kwargs['state_parms']

        params = {
            'text': state_parms['text']['value'],
            'scale' : self.text_scale }

        self.text_drawable.draw( handle, params )

def createViewerStateTemplate():
    """ Mandatory entry point to create and return the viewer state 
        template to register. """

    state_typename = kwargs["type"].definition().sections()["DefaultState"].contents()
    state_label = "State parms demo"
    state_cat = hou.objNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon('$HFS/houdini/pic/minimizedicon.pic')

    # Define a string parameter to store the text to draw
    template.bindParameter( hou.parmTemplateType.String, name="text", label="Text",
        default_value="Lorem ipsum dolor sit amet." )

    # Define the text size float parameter with a min/max range
    template.bindParameter( hou.parmTemplateType.Float, name="text_size", 
        label="Text Size", min_limit=0.5, max_limit=5, 
        default_value=0.75 )

    # Define a button parameter to reset the text size with a factory value
    template.bindParameter( hou.parmTemplateType.Button, name="text_size_reset", 
        label="Reset Text Size" )

    # Define a toggle parameter to display/hide the text size preset menu
    template.bindParameter( hou.parmTemplateType.Toggle, name="enable_text_size_menu", 
        label="Enable Text Size Menu", default_value=True, align=True )

    # Define a menu parameter with cursor size preset values
    template.bindParameter( hou.parmTemplateType.Menu, name="text_size_menu", 
        label="Text Size Presets", default_value='text_size_1', 
        menu_items=menu_item_info, toolbox=False )

    return template
```

## Responding to parameter changes 

The `onParmChangeEvent` callback is used to react to parameter changes. Houdini will call the
function (if defined) after a parameter has been changed in a parameter dialog.

**onParmChangeEvent( self, kwargs )**

The callback takes a dictionary argument (`kwargs`) which contain the following items:

`parm_name`

The name of the parameter that was changed.

`parm_value`

The new value of the parameter. For [hou.parmTemplateType.Menu](hou/parmTemplateType.html#Menu) parameters, `parm_value` is
the new selected menu item while the value for [hou.parmTemplateType.Button](hou/parmTemplateType.html#Button) has simply no meaning.

For parameters defined with multiple components, `parm_value` is a list holding all component values. See
the `num_components` argument used when [binding a parameter](hou/ViewerStateTemplate.html#bindParameter).

Check out the `onParmChangeEvent` implementation of the [state example](state_parameters.html#binding-the-parameter).

## Updating the parameter UI 

Viewer state parameters have properties (or states) that can be modified to change their UI state.
Changing these properties dynamically will make your interface more efficient and user friendly. For
instance, you can grey out a parameter in the `Parameter dialog` by disabling the parameter or hide
it completely by changing its visibility property.

Parameter properties can be accessed from the `state_parms` dictionary via the callbacks `kwargs`
argument. The `state_parms` dictionary maps an entry to each state parameter name. Each of these
entries holds a dictionary which maps the parameter property values to these keys:

- `enable`: A bool value to enable or disable the parameter.
- `value`: The parameter value.
- `visibility`: A bool value to display or hide the parameter.

Look at the [`onParmChangeEvent`](state_parameters.html#binding-the-parameter) callback to see how to use parameter updates.

### Callbacks with update capability 

Most callbacks have access to `state_parms` and can update the properties of one or more parameters
in both the `Operation toolbox` and the `Parameter dialog`.

These callbacks however are restricted to read-only access:

- `onMouseEvent`
- `onDraw`
- `onDrawInterrupt`

Note

Changing the parameter properties from these callbacks is still possible but your changes will
not update the parameter UI states.

Python viewer states

[Python state handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.")

[Python state guide geometry](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.")

---

# hou.Python state guide geometry

_Kind: unknown_



[Python scripting](index.html)

# Python state guide geometry

How to display guide geometry in the viewport based on your state’s data and user interactions.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Drawable and geometry objects](#drawable-and-geometry-objects) - [Gadgets](#gadgets) - [Generating guide geometry](#generating-guide-geometry) - [Moving, rotating, and scaling guides](#xform) - [Support objects and functions](#functions) - [Compensating guide transforms](#world) - [Utility functions](#utility-functions)    - [Finding ancestor object node](#finding-ancestor-object-node) |

Python viewer states

[Python state parameters](state_parameters.html "How to bind parameters to your state and react to parameter change.")

[Python state user interface events](state_events.html "How to listen for and respond to direct UI input.")

## Overview 

(See [Python states](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for the basics of how to implement a custom viewer state.)

*Guide geometry* is 3D “user interface” geometry that only appears while your state is active – it is seaprate from the “real” geometry generated by a SOP network. For example, in a “wind force” node, the guide geometry might be an arrow to show the direction and strength of the wind force. In the brush node, the guide geometry is the ring showing the brush’s area of influence on the geometry.

Your state could have no guide geometry, or it might display simple geometry you can generate with [verbs](../model/verbs.html "Many geometry (SOP) nodes allow you to use them in Python scripts to generate geometry programmatically."), or it might display elaborate guides and previews by cooking geometry inside your asset.

## Drawable and geometry objects 

Houdini offers several drawable objects to let you display guide geometries. The geometry source can be a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object or a [hou.drawablePrimitive](hou/drawablePrimitive.html "Enumerator for the drawable primitive types.") value.

See the [Drawable object help](hou/Drawable.html "The base class for drawables.") to familiarize yourself with the API.

- The `Drawable` object keeps a reference to the `Geometry` object. If content of the underlying `Geometry` object changes, you do not need to recreate the `Drawable` object, it picks up the changes automatically.
- If you get the geometry from a SOP node using [hou.SopNode.geometry](hou/SopNode.html#geometry) or from a drawable using [hou.SimpleDrawable.geometry](hou/SimpleDrawable.html#geometry) or [hou.GeometryDrawable.geometry](hou/GeometryDrawable.html#geometry), the resulting `Geometry` object is a live, read-only reference to the node’s output. If the node’s output changes (for example, because it is driven by parameters on your asset), the contents of the `Geometry` object automatically update.
- Guide geometry is often drawn in wireframe with [hou.SimpleDrawable](hou/SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).") to distinguish it from “real” geometry. This is default display mode for the  `Simple Drawable` object. You can set the wireframe color using [hou.SimpleDrawable.setWireframeColor](hou/SimpleDrawable.html#setWireframeColor). You can change a Drawable object to shaded mode using [hou.SimpleDrawable.setDisplayMode](hou/SimpleDrawable.html#setDisplayMode).
- Guide geometry created with [hou.GeometryDrawable](hou/GeometryDrawable.html "Advanced drawable for drawing guide geometries.") is not displayed in wireframe by default, the API provides various options to display the geometry.
- Drawables are always drawn in world space. See [compensating guide transforms](state_guides.html#world) below for how to transform local coordinates into world space.
- If you need to animate guide geometry, it is much more efficient if you can achieve the effect you want by manipulating the Drawable’s transform, rather than recreating the Drawable over and over. See [positioning, rotating, and scaling guides](state_guides.html#xform) below.

  For example, if you want a sphere to track the mouse location on the ground plane, you should create the sphere once and move it by changing its transform, rather than creating a new drawable with the sphere in a different position for every mouse move.
- A reference to the Drawable object must exist for it to continue to appear in the viewer. You should store a reference to the drawable object on the [state implementation object](python_states.html#impl) to prevent it from being deleted by the Python garbage collector.
- The Drawable object may not appear the instant you first show the object. It will appear the next time the viewer redraws, for example when the user tumbles. You can force an individual viewport to redraw using [hou.GeometryViewport.draw](hou/GeometryViewport.html#draw):

  ```
  scene_viewer.curViewport().draw()
  ```

## Gadgets 

Python state [gadgets](hou/GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") are specialized geometry drawables designed to provide
visual support for picking and locating geometries. They can be used in various ways with Python states.
For example, you can use them to improve guide geometries or to create your own private custom handles
when the requirement of a full blown Python handle is not required.

The usage of Python state gadgets are similar to [Python handle gadgets](handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables."), you need
to register them first in order to be used. The registered gadget instances are created automatically
by Houdini and assigned to your Python state class as a dictionary attribute (`state_gadgets`) using
the gadget name as the key.

The code snippet below shows how gadgets can be used in a Python state. `onMouseEvent` handles the user
interaction by using [`self.state_context`](hou/ViewerStateContext.html "Represents the execution context of a Python viewer state."). There is one context per state
and it’s created by Houdini, you don’t need to create this type of object yourself. `self.state_context`
holds up the contextual information for the gadget being located or picked. `onMouseEvent` is simply
updating the mouse cursor with the `active` gadget name and its component identifiers.

`onDraw` simply updates the face gadget drawable with the geometry polygon located under the cursor.
Since `self.state_context` has already been updated by Houdini with the polygon id, the state
doesn’t need to perform a geometry intersection to locate the polygon.

```
def createViewerStateTemplate():
    """ Mandatory entry point to create and return the viewer state 
        template to register. """

    state_typename = kwargs["type"].definition().sections()["DefaultState"].contents()
    state_label = "State gadget test"
    state_cat = hou.sopNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon(kwargs["type"].icon())

    template.bindGadget( hou.drawableGeometryType.Line, "line_gadget", label="Line" )
    template.bindGadget( hou.drawableGeometryType.Face, "face_gadget", label="Face" )
    template.bindGadget( hou.drawableGeometryType.Point, "point_gadget", label="Point" )

    menu = hou.ViewerStateMenu(state_typename + "_menu", state_label)        
    menu.addActionItem("cycle", "Cycle Gadgets", hotkey=su.hotkey(state_typename, "cycle", "y"))
    template.bindMenu(menu)

    return template

class State(object):
    def __init__(self, state_name, scene_viewer):
        ...

    def onEnter(self, kwargs):
        """ Assign the node input geometry to gadgets
        """
        node = kwargs["node"]
        self.geometry = node.geometry()

        self.line_gadget = self.state_gadgets["line_gadget"]
        self.line_gadget.setGeometry(self.geometry)
        self.line_gadget.setParams({"draw_color":[.3,0,0,1], "locate_color":[1,0,0,1], "pick_color":[1,1,0,1], "line_width":2.0})
        self.line_gadget.show(True)

        self.face_gadget = self.state_gadgets["face_gadget"]
        self.face_gadget.setGeometry(self.geometry)
        self.face_gadget.setParams({"draw_color":[0,.3,0,1], "locate_color":[1,0,0,1],"pick_color":[1,1,0,1]})
        self.face_gadget.show(True)

        self.point_gadget = self.state_gadgets["point_gadget"]
        self.point_gadget.setGeometry(self.geometry)
        self.point_gadget.setParams({"draw_color":[0,0,.3,1], "locate_color":[0,0,1,1], "pick_color":[1,1,0,1], "radius":15.0})
        self.point_gadget.show(True)

    def onMouseEvent(self, kwargs):
        """ Computes the cursor text position and drawable geometry
        """
        # set the cursor label
        self.cursor.setParams(kwargs)

        ui_event = kwargs["ui_event"]

        gadget_name = self.state_context.gadget()
        if gadget_name in ["line_gadget", "face_gadget", "point_gadget"]:
            gadget = self.state_gadgets[gadget_name]

            label = self.state_context.gadgetLabel()
            c1 = self.state_context.component1()
            c2 = self.state_context.component2()

            self.cursor.setLabel("{} : {} {}".format(label, c1, c2 if c2 > -1 else ""))
            self.cursor.show(True)

        else:
            self.cursor.show(False)

        return True        

    def onDraw( self, kwargs ):
        """ This callback is used for rendering the drawables
        """
        handle = kwargs["draw_handle"]

        c1 = self.state_context.component1()

        gadget_name = self.state_context.gadget()
        if gadget_name == "face_gadget":
            self.face_gadget.setParams({"indices":[c1]})
        else:
            self.face_gadget.setParams({"indices":[]})

        self.face_gadget.draw(handle) 
        self.line_gadget.draw(handle) 
        self.point_gadget.draw(handle) 

        self.cursor.draw(handle)
```

Here’s a more complex code snippet to demonstrate the use of gadgets with [hou.ViewerStateDragger](hou/ViewerStateDragger.html "Represents a dragger usable with Python viewer states.")
for translating a geometry along the located polygon normal. The use of [hou.ViewerStateDragger](hou/ViewerStateDragger.html "Represents a dragger usable with Python viewer states.")
is similar to [hou.ViewerHandleDragger](hou/ViewerHandleDragger.html "Represents a dragger usable with Python viewer handles.") as covered [here](handle_events.html#mouse).

See `$HFS/Houdini/viewer_states/examples/state_gadget_demo.hip` for the complete demo.

```
def onMouseEvent(self, kwargs):

    # set the cursor label
    self.cursor.setParams(kwargs)

    ui_event = kwargs["ui_event"]

    gadget_name = self.state_context.gadget()
    if gadget_name in ["line_gadget", "face_gadget", "point_gadget"]:
        gadget = self.state_gadgets[gadget_name]
        label = self.state_context.gadgetLabel()
        c1 = self.state_context.component1()
        c2 = self.state_context.component2()

        # update the cursor with the active gadget info
        self.cursor.setLabel("{} : {} {}".format(label, c1, c2 if c2 > -1 else ""))
        self.cursor.show(True)

        if gadget_name == "face_gadget":

            reason = ui_event.reason()          
            if reason == hou.uiEventReason.Start:

                # setup the dragger to translate the geometry along the 
                # located polygon normal
                self.scene_viewer.beginStateUndo("Drag")

                # Get the line starting position and direction
                line_orig = hou.Vector3()
                normal = hou.Vector3()
                uvw = hou.Vector3()
                (rpos, rdir) = ui_event.ray()
                self.geometry.intersect(rpos, rdir, line_orig, normal, uvw)

                line_dir = self.geometry.prim(c1).normal()                    
                self.dragger.startDragAlongLine(ui_event, line_orig, line_dir)                    

                # Position the guide line 
                self.guide_line_points[0].setPosition(line_orig)
                self.guide_line_points[1].setPosition(line_orig + line_dir*0.3)

                # ... and the arrow
                rot_mat = hou.Vector3(0, 1, 0).matrixToRotateTo(line_dir)
                self.rotate = hou.hmath.buildRotate(rot_mat.extractRotates())

                xform = self.rotate
                xform *= hou.hmath.buildTranslate(self.guide_line_points[1].position())
                self.guide_arrow.setTransform(xform)

                self.guide_line.show(True)
                self.guide_arrow.show(True)

            elif reason in [hou.uiEventReason.Active, hou.uiEventReason.Changed]:
                # Get the latest dragger values
                drag_values = self.dragger.drag(ui_event)
                delta = drag_values["delta_position"]

                # update the translate parms
                self.tx.set(self.tx.eval() + delta[0])
                self.ty.set(self.ty.eval() + delta[1])
                self.tz.set(self.tz.eval() + delta[2])

                # update the guide geometry
                self.guide_line_points[0].setPosition(self.guide_line_points[0].position() + delta)
                self.guide_line_points[1].setPosition(self.guide_line_points[1].position() + delta)
                xform = self.rotate
                xform *= hou.hmath.buildTranslate(self.guide_line_points[1].position())
                self.guide_arrow.setTransform(xform)

                if reason == hou.uiEventReason.Changed:
                    # Done dragging
                    self.dragger.endDrag()
                    self.guide_line.show(False)
                    self.guide_arrow.show(False)

            if reason != hou.uiEventReason.Located:
                # Update the guide geometry data id
                self.guide_line_geo.findPointAttrib("P").incrementDataId()
                self.guide_line_geo.incrementModificationCounter()
                self.guide_arrow_geo.incrementModificationCounter()

            if reason == hou.uiEventReason.Changed:
                self.scene_viewer.endStateUndo()

    else:
        self.cursor.show(False)

    return True
```

## Generating guide geometry 

- For simple guides, you could build them programmatically by applying [SOP verbs](../model/verbs.html "Many geometry (SOP) nodes allow you to use them in Python scripts to generate geometry programmatically.") to an empty [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

  (Note that a verb *overwrites* the Geometry object you pass to `execute()`. To build up multiple generators, you need to `execute()` into a “buffer” Geometry and merge that into a “main” Geometry.)

  ```
  sops = hou.sopNodeTypeCategory()
  box = sops.nodeVerb("box")
  box.setParms({"scale": 0.25})

  geo = hou.Geometry()
  temp = hou.Geometry()

  for x in (-0.5, 0.5):
      for y in (-0.5, 0.5):
          for z in (-0.5, 0.5):
              box.setParms({
                  "t": hou.Vector3(x, y, z)
              })
              box.execute(temp, [])
              geo.merge(temp)
  ```

  You can use a [![](../icons/MISC/python.svg)Python SOP](../nodes/sop/python.html "Runs a Python snippet to modify the incoming geometry.") to preview, test, or debug your geometry generation script. It outputs a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object you build in the node’s **Python code** parameter.
- For more complex guides, if your state is associated with an asset, you can cook an arbitrary SOP node inside your asset to generate the guide geometry.

  This is especially powerful because you can usually set up the “guide geometry” network inside your asset to build the guides based on the asset’s parameter values, without having to script anything.

  When the state implementation class is instantiated, it doesn’t yet have a reference to your node, so you can’t reference nodes inside it. You should create the `Drawable` in the `onEnter()` method instead.

  ```
  class MyState(object):
      def __init__(self, state_name, scene_viewer):
          self.state_name = state_name
          self.scene_viewer = scene_viewer

          # We can't create the Drawable for our guide geometry here,
          # because we don't have a reference to the node yet
          self._guide = None

      def onEnter(self, kwargs):
          # This method gives us a reference to the node using this state
          node = kwargs["node"]
          # We'll assume it's our asset and cook some SOPs inside
          geo = node.node("guide_output").geometry()

          self._guide = hou.SimpleDrawable(
              self.scene_viewer, geo,
              self.state_name + "_guide"
          )
          self._guide.enable(True)
          self._guide.show(True)

      def onInterrupt(self, kwargs):
          self._guide.show(False)

      def onResume(self, kwargs):
          self._guide.show(True)
  ```
- You can, of course, cook *arbitrary* geometry nodes to generate guide geometry.

  For example, you can imagine a tool that lets you align one piece of geometry to another. You could script the selection of the primitives to align, then enter the state. The state could generate a guide `Geometry` object containing the selected primitives. As the user mouses over primitives to align to, you could display a preview of the alignment by drawing the guide geometry in wireframe in-place and aligned to the primitive under the mouse pointer.

Tip

The [![](../icons/MISC/generic.svg)Control SOP](../nodes/sop/control.html "Creates simple geometry for use as control shapes.") is a useful convenience for generating cursors, guides, and/or markers, such as jacks and crosshairs.

Note

Guide Geometry should consist only of closed polygon meshes. Other types of
geometry may not render correctly.

## Moving, rotating, and scaling guides 

- Setting a `Drawable` object’s transform with a [hou.Matrix4](hou/Matrix4.html "A 4×4 matrix of floating point values.") object will update its position, orientation, and scale the next time the viewer redraws.

  Remember to keep each piece of guide geometry you want to transform separately in separate `Drawable` objects.
- Unfortunately an introduction to linear algebra is beyond the scope of this documentation. The [hou.hmath](hou/hmath.html "Houdini and 3D related math functions.") module contains useful functions for building matrices, and the [hou.Matrix4](hou/Matrix4.html "A 4×4 matrix of floating point values.") object itself has useful methods. You should familiarize yourself with these functions.

  ```
  xform = hou.hmath.buildTranslate(1, 0, 0)  # type: Matrix4
  xform *= hou.hmath.buildRotate(90, 180, 45)
  xform *= hou.hmath.buildScale(0.25, 0.25, 0.25)
  drawable.setTransform(xform)
  ```

## Support objects and functions 

It is beyond the scope of this documentation to explain [linear algebra](http://en.wikipedia.org/wiki/Linear_algebra) and transformation matrices. However, when you have to work with matrices, you should be aware of the different objects and functions available to help.

Note

Houdini uses **row-major** matrices. This may be different than the way tutorials or textbooks describe transformation matrices.

- The [hou.Matrix4](hou/Matrix4.html "A 4×4 matrix of floating point values.") object represents a 4×4 matrix. It has utility methods such `inverted()` and `transposed()`.
- The [hou.Vector3](hou/Vector3.html "A sequence of 3 floating point values, with associated mathematical
  operations.") object is used to represent positions (translates), direction vectors, normals, scales, and Euler rotation angles. It has utility methods such as `dot()` and `cross()`.

  It also has a few utility methods related to specific uses. For example, if you have a position, you can get the `distanceTo()` or `angleTo()` another position. If you have a direction vector, you can get its `length()` or `lengthSquared()`.
- [hou.hmath.identityTransform](hou/hmath.html#identityTransform) creates a 4×4 identity matrix object.
- [hou.Matrix4.explode](hou/Matrix4.html#explode) extracts the different “parts” of a transform matrix. It returns a dictionary mapping “translate” to a Vector3 position, “rotate” to a Vector3 containing Euler angles in degrees, “scale” to a Vector3 containing scales, and so on.
- [hou.hmath.buildTransform](hou/hmath.html#buildTransform) creates a transformation Matrix4 from a dictionary like the one created by [hou.Matrix4.explode](hou/Matrix4.html#explode). Whatever keys you include (for example, `"transform"`, `"rotate"`, `"shear"`) will be used to build the matrix.
- [hou.hmath.buildTranslate](hou/hmath.html#buildTranslate), [hou.hmath.buildRotateAboutAxis](hou/hmath.html#buildRotateAboutAxis), [hou.hmath.buildRotate](hou/hmath.html#buildRotate), [hou.hmath.buildScale](hou/hmath.html#buildScale) each build a transformation Matrix4 containing only one “part”, for example, the translate, rotate, or scale. You can combine
- [hou.Matrix3.extractRotates](hou/Matrix3.html#extractRotates) extracts Euler angles in degrees from a 3×3 orientation matrix. [hou.Matrix4.extractRotationMatrix3](hou/Matrix4.html#extractRotationMatrix3) extracts a 3×3 orientation matrix from a 4×4 transformation matrix.

## Compensating guide transforms 

Drawable objects always interpret their transform in world space, but the ray you get in a SOP state is in local space. If the parent Geo object has the default transforms, there is no difference. However, if you try to display guide geometry based on SOP transforms, or based on the [pointing ray](hou/ViewerEvent.html#ray) (which is in local space), and the parent Geo is transformed, the guide geometry will appear in the wrong place.

To position guide geometry properly in world space, you should find the parent Geometry object and apply its transform before setting the transform of a Drawable object.

The general method for transforming local position and rotate/vector into world space is:

```
# Assume you have a local position and a local rotate
local_position = ...  # type: hou.Vector3()
local_rotate = ...  # type: hou.Vector3()

# Compensate for the Geo object's transform
parent = ancestorObject(kwargs["node"])
if parent:
    parent_xform = node.parent().worldTransform()
    world_pos = local_pos * parent_xform
    world_rotate = local_rotate.multiplyAsDir(parent_xform)
else:
    world_pos = local_pos
    world_rotate = local_rotate
```

As an example, here’s a simple state that displays a sphere “cursor” guide under the mouse pointer:

```
from stateutils import ancestorObject
from stateutils import sopGeometryIntersection
from stateutils import cplaneIntersection

class CursorState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        self._cursor = hou.SimpleDrawable(
            scene_viewer,
            hou.drawablePrimitive.Sphere,
            state_name + "_cursor"
        )
        self._cursor.enable(True)
        self._cursor.show(False)

    def onMouseEvent(self, kwargs):
        # Get the ray origin and direction in local space
        ui_event = kwargs["ui_event"]
        ray_origin, ray_dir = ui_event.ray()

        # Find the container Geo... this is often just node.parent(), but we need to
        # handle the case where the node is inside one or more subnets
        parent = ancestorObject(kwargs["node"])
        parent_xform = parent.worldTransform()

        intersected = -1
        if node.inputs() and node.inputs()[0]:
            # Grab the incoming geometry
            geometry = node.inputs()[0].geometry()

            # Intersect in local space
            intersected, position, _, _ = sopGeometryIntersection(geometry, ray_origin, ray_dir)

        if intersected >= 0:
            # Convert intersection to world space
            world_pos = position * parent_xform
        else:
            # Either there was no incoming geometry or the ray missed, so
            # try intersecting the construction plane

            # cplaneIntersection() works in world space, so first convert
            # our ray to world space
            ray_origin_world = ray_origin * parent_xform
            ray_dir_world = ray_dir.multiplyAsDir(parent_xform)

            # Intersect in world space
            world_pos = cplaneIntersection(self.scene_viewer, ray_origin_world, ray_dir_world)

        # Build a Matrix4 from the world space translate
        m = hou.hmath.buildTranslate(world_pos)
        self._cursor.setTransform(m)
        self._cursor.show(True)

    def onInterrupt(self, kwargs):
        # Don't show the cursor guide when the tool is paused
        self._cursor.show(False)
```

## Utility functions 

### Finding ancestor object node 

In a SOP state, you sometimes need to access methods or parameters on the Object node containing the SOP node (for example, to [compensate for object-level transformations](state_guides.html#world). The containing object node is often just `node.parent()`, but you need to handle the case where the node is inside one or more subnets.

Given a SOP node, the following function returns its closest Object node ancestor.

```
# In stateutils
def ancestorObject(sop_node):
    objs = hou.objNodeTypeCategory()
    if sop_node.type().category() == objs:
        return sop_node

    parent = sop_node.parent()
    while parent and parent.type().category() != objs:
        parent = parent.parent()

    if not parent or parent.type().category() != objs:
        raise ValueError("Node %r is not inside an Object node")

    return parent
```

Python viewer states

[Python state parameters](state_parameters.html "How to bind parameters to your state and react to parameter change.")

[Python state user interface events](state_events.html "How to listen for and respond to direct UI input.")

|  |  |
| --- | --- |
| See also | - [hou.Drawable](hou/Drawable.html) |

---

# hou.Python state user interface events

_Kind: unknown_



[Python scripting](index.html)

# Python state user interface events

How to listen for and respond to direct UI input.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Input events](#input_events)    - [Consuming input events](#consume) - [Reading the UI input device](#device) - [Left mouse button](#reason) - [Left mouse button double click](#double_click) - [Right mouse button](#right-mouse-button) - [Mouse wheel](#wheel) - [Reading the keyboard device](#keybdevice)    - [Consumer chain](#consumer-chain) - [Tablet](#tablet) - [Getting the pointing ray](#ray) - [Intersecting geometry](#geo) - [Snapping to Geometry](#snap) - [Interacting with the intersected primitive](#interacting-with-the-intersected-primitive) - [Intersecting a plane](#cplane) - [Flexible intersection](#flex) - [Compensating for parent transforms](#world) - [Interrupt and Resume events](#interrupt-and-resume-events) |

Python viewer states

[Python state guide geometry](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.")

[Python state context menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.")

## Overview 

(See [Python states](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for the basics of how to implement a custom viewer state.)

The standard way to allow user interaction with a node is to [bind handles](state_handles.html "How to bind handles to your state and react to user interaction with the handles.") to node parameters in a node’s state. Handles can be very powerful on their own, letting you specify a ready-made user interface for a wide variety of parameter setups.

However, sometimes you want the ability to interpret lower-level user input such as mouse moves, button presses, mouse wheel clicks, tablet tilt and pressure, and so on. You can implement the `onMouseEvent` callback to handle low-level events.

- While your state is active, in your mouse event handler you can get a *ray* (a directional line) from the mouse “into” the screen. You can intersect this [pointing ray](state_events.html#ray) with the geometry to know what is under the mouse pointer at that moment.
- To set up a right-click context menu for your custom state, see [Python state menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.").
- The [UI device object](state_events.html#device) has useful methods for detecting modifier keys and arrow keys. For information on capturing hotkeys, see [Python state menu hotkeys](state_menus.html#hotkeys)

## Input events 

The Python state implementation supports the following callback methods:

| Method | Called for |
| --- | --- |
| `onKeyEvent` | keyboard events | See [reading the keyboard device](state_events.html#keybdevice) below. |
| `onKeyTransitEvent` | keyboard keys transition events | See [reading the keyboard device](state_events.html#keybdevice) below. |
| `onMouseEvent` | input device moves/clicks | See [mouse handling](state_events.html#reason) below. |
| `onMouseDoubleClickEvent` | mouse double clicks | See [mouse double click handling](state_events.html#double_click) below. |
| `onMouseWheelEvent` | mouse wheel scroll | See [scroll wheel](state_events.html#wheel) below. |

The UIEvent object you get from the `"ui_event"` key of the dictionary passed to these callbacks has two useful methods: [hou.UIEvent.device](hou/UIEvent.html#device) returns a [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.") object that lets you read the state of the user input device. [hou.UIEvent.ray](hou/UIEvent.html#ray) returns a [pointing ray](state_events.html#ray) into the 3D scene.

### Consuming input events 

Python states have priority for processing mouse and keyboard events. All input event callbacks can optionally consume the received event by returning `True`, this tells Houdini to break the chain of
event consumers and to stop the event processing. Returning `False` marks the event as not consumed which is the default behavior.

Warning

Consuming an event may cause some troubles. For instance, if `onMouseEvent` returns True to indicate the event has been consumed, the active selector will not receive the mouse event and will break. Events consuming must be done with care.

## Reading the UI input device 

The [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.") returned by `kwargs["ui_event"].device()` in a UI event handler contains methods for getting the screen coordinates of the mouse within the view, the state of the mouse buttons and modifier keys, and also [tablet-specific data](state_events.html#tablet).

See the help for [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.") to see what data is available.

```
from __future__ import print_function

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        # Get the UI event
        ui_event = kwargs["ui_event"]
        # Get the UI device object
        device = ui_event.device()

        print("Screen X=", device.mouseX())
        print("Screen Y=", device.mouseY())
        print("LMB pressed=", device.isLeftButton())
        print("MMB pressed=", device.isMiddleButton())
        print("RMB pressed=", device.isRightButton())
        print("LMB released=", device.isLeftButtonReleased())
        print("MMB released=", device.isMiddleButtonReleased())
        print("RMB released=", device.isRightButtonReleased())
        print("Shift pressed=", device.isShiftKey())
        print("Ctrl pressed=", device.isCtrlKey())
        print("Alt/option pressed=", device.isAltKey())
```

## Left mouse button 

Instead of storing whether the left mouse button was pressed (using [hou.UIEventDevice.isLeftButton()](hou/UIEventDevice.html#isLeftButton())) in the last event
and comparing it to the current event to see if the mouse was pressed or dragged or released, you can call
[hou.UIEvent.reason](hou/UIEvent.html#reason) and check the [hou.uiEventReason](hou/uiEventReason.html "Values representing reasons Houdini generated a particular UI event.") value.

```
from __future__ import print_function

def onMouseEvent(self, kwargs):
    ui_event = kwargs["ui_event"]
    reason = ui_event.reason()
    if reason == hou.uiEventReason.Picked:
        print("LMB click")

    elif reason == hou.uiEventReason.Start:
        print("LMB was pressed down")

    elif reason == hou.uiEventReason.Active:
        print("Mouse dragged with LMB down")

    elif reason == hou.uiEventReason.Changed:
        print("LMB was released")
```

Other than mouse clicks/drags, the usual reason returned will be `hou.uiEventReason.Located` for a mouse move.

Tip

An alternative to [hou.uiEventReason.Changed](hou/uiEventReason.html#Changed) to see if the left mouse button was released is to call [hou.UIEventDevice.isLeftButtonReleased()](hou/UIEventDevice.html#isLeftButtonReleased()). To see
if the middle button was released call [hou.UIEventDevice.isMiddleButtonReleased()](hou/UIEventDevice.html#isMiddleButtonReleased()). For the right button call [hou.UIEventDevice.isRightButtonReleased()](hou/UIEventDevice.html#isRightButtonReleased())

## Left mouse button double click 

You can trap the ![](../icons/KEYS/LMB.svg "LMB") double click event with the `onMouseDoubleClickEvent` handler. This event is triggered when the left mouse button is depressed 2
times in a quick sequence. The handler is always called after `onMouseEvent` has been processed.

Warning

Like `onMouseEvent`, `onMouseDoubleClickEvent` is always processed before the active selector (if any). If `onMouseDoubleClickEvent` doesn’t consume the event (returns False),
the event is passed to the active selector. However, when `onMouseDoubleClickEvent` consumes the event (returns True), Houdini will not pass the event to the active
selector and will likely break.

## Right mouse button 

The right mouse button (**RMB**) event will not be processed by `onMouseEvent` if the python state has a
bound custom menu.

In the case where the python state has no bound custom menu, the **RMB** event is sent to `onMouseEvent`
if all these conditions are met:

- No handle is active in the viewport or, if there is one, the **RMB** event did not trigger the
  active handle menu.
- No selector is active.
- No geometry or object exists in the viewport or, if there is one, the **RMB** event did not trigger the geometry or object menu.

```
def onMouseEvent(self, kwargs):
    ui_event = kwargs["ui_event"]

    if ui_event.device().isLeftButton():
        self.log("LMB click")
    elif ui_event.device().isMiddleButton():
        self.log("MMB click")
    elif ui_event.device().isRightButton():
        self.log("RMB click")
        return True

    return False
```

## Mouse wheel 

If the user scrolls the mouse wheel vertically, Houdini calls your state’s `onMouseWheelEvent()` method (if it exists). You can then read the scroll value from the [device](state_events.html#device) using [hou.UIEventDevice.mouseWheel](hou/UIEventDevice.html#mouseWheel).

This API does not currently support scroll axes other than vertical.

```
from __future__ import print_function

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseWheelEvent(self, kwargs):
        # Get the UI device object
        device = kwargs["ui_event"].device()
        scroll = device.mouseWheel()
        print("Scroll=", scroll)
```

See the help for [hou.UIEventDevice.mouseWheel](hou/UIEventDevice.html#mouseWheel) for information about the number returned.

## Reading the keyboard device 

The `onKeyEvent` handler let you process keyboard events from single keys to key combinations with modifier keys. The [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")
returned by `kwargs["ui_event"].device()` gives access to the key being pressed and other useful information about the event.

Transitory key events, like up and down key transitions, are monitored with the `onKeyTransitEvent` handler. Use this method if you need to know
when a key was released or pressed down. See [hou.UIEventDevice.isKeyUp](hou/UIEventDevice.html#isKeyUp) and [hou.UIEventDevice.isKeyDown](hou/UIEventDevice.html#isKeyDown) for more.

```
def onKeyEvent(self, kwargs):
    ui_event = kwargs['ui_event']

    # Log some key event info in the Viewer State Browser console
    self.log( 'key string', ui_event.device().keyString() )
    self.log( 'key value', ui_event.device().keyValue() )
    self.log( 'isAutoRepeat', ui_event.device().isAutoRepeat() )

    # Use the key string to decide if the event should be consumed or not.
    # Store the pressed key for use in other handlers.
    self.key_pressed = ui_event.device().keyString()
    if self.key_pressed in ('a', 'shift a', 'ctrl g'):
        # returns True to consume the event
        return True

    # Consume the event only if the 'f', 'p' or 'v' key is held
    if ui_event.device().isAutoRepeat():            
        ascii_key = ui_event.device().keyValue()
        if ascii_key in (102, 112, 118):
            self.key_pressed = ui_event.device().keyString()
            return True

    self.key_pressed = None

    # return False if the event is not consumed
    return False
```

```
def onKeyTransitEvent(self, kwargs):
    ui_event = kwargs['ui_event']

    # Log the key state
    self.log( 'key', ui_event.device().keyString() )
    self.log( 'key up', ui_event.device().isKeyUp() )
    self.log( 'key down', ui_event.device().isKeyDown() )

    # return True to consume the key transition
        if ui_event.device().isKeyDown():
                return True
    return False
```

### Consumer chain 

The keyboard event consumer chain for python states is as follows

- `onKeyEvent`
- `onMenuAction`
- Active state selector

The python state has a first crack at the event with `onKeyEvent`, then with `onMenuAction` via a symbolic hotkey (if any). Lastly, the active
selector has a turn at consuming the event. `onKeyEvent` should return `True` if the event is consumed, otherwise the key could be consumed
a second time by `onMenuAction`.

## Tablet 

The [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.") returned by `kwargs["ui_event"].device()` in a UI event handler lets you check whether the user is using a tablet, and read tablet-specific intput data.

See the help for [hou.UIEventDevice](hou/UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.") to see what tablet-specific data is available.

```
from __future__ import print_function

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        # Get the UI event
        ui_event = kwargs["ui_event"]
        # Get the UI device object
        device = ui_event.device()

        print("Screen X=", device.mouseX())
        print("Screen Y=", device.mouseY())
        print("LMB pressed=", device.isLeftButton())
        print("MMB pressed=", device.isMiddleButton())
        print("RMB pressed=", device.isRightButton())
        print("Shift pressed=", device.isShiftKey())
        print("Ctrl pressed=", device.isCtrlKey())
        print("Alt/option pressed=", device.isAltKey())

        print("Angle=", device.tabletAngle())
        print("Pressure=", device.tabletPressure())
        print("Roll=", device.tabletRoll())
        print("Tilt=", device.tabletTilt())
```

## Getting the pointing ray 

- In the `onMouseEvent` handler, you can get a reference to the [hou.ViewerEvent](hou/ViewerEvent.html "Represents a user interface event specific to viewers.") object using `kwargs["ui_event"]`, and then call [hou.ViewerEvent.ray](hou/ViewerEvent.html#ray) to get a world-space origin and direction vector representing a “pointing ray” firing from the mouse pointer “into” the scene. You can use this to tell what’s under the mouse pointer in the 3D scene.

  ```
  class MyState(object):
      def __init__(self, state_name, scene_viewer):
          self.state_name = state_name
          self.scene_viewer = scene_viewer

      def onMouseEvent(self, kwargs):
          ui_event = kwargs["ui_event"]
          origin, direction = ui_event.ray()
  ```
- If you want the pointing ray to **take the current snapping controls into account**, use [hou.ViewerEvent.snappingRay](hou/ViewerEvent.html#snappingRay) instead of `ray()`. This method returns a dictionary containing `origin_point`, `direction`, and `snapped`, where the third item is a boolean indicating whether the ray was snapped. If `snapped` is `True`, then other values will be included in the dictionary which indicate what was snapped to. See [Snapping to Geometry](state_events.html#snap) for more information.

## Intersecting geometry 

You can check what geometry is under the pointer using [hou.Geometry.intersect](hou/Geometry.html#intersect). This method is a bit unusual in that it requires setting up C-style “output arguments”. You can make it slightly easier to use by wrapping it in a utility function:

```
# In viewerstate.utils
def sopGeometryIntersection(geometry, ray_origin, ray_dir):
    # Make objects for the intersect() method to modify
    position = hou.Vector3()
    normal = hou.Vector3()
    uvw = hou.Vector3()
    # Try intersecting the ray with the geometry
    intersected = geometry.intersect(
        ray_origin, ray_dir, position, normal, uvw
    )
    # Returns a tuple of four values:
    # - the primitive number of the primitive hit, or -1 if the ray didn't hit
    # - the 3D position of the intersection point (as Vector3)
    # - the normal of the ray to the hit primitive (as Vector3)
    # - the uvw coordinates of the intersection on the primitive (as Vector3)
    return intersected, position, normal, uvw
```

This function takes a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object, the ray origin, and the ray direction. You get the ray origin and direction from `kwargs["ui_event"].ray()` (see [above](state_events.html#ray)). For the geometry, you should generally use the *current node’s input geometry*.

Tip

**You should get a single reference to the geometry and hold onto it** rather than getting the geometry separately in each `onMouseEvent()`.

The reason is Houdini builds acceleration structures to make intersection faster when you call `Geometry.intersect()`. If you keep one reference to the geometry, you only pay this cost once, whereas if you get a new `Geometry` reference in each event, you have to pay this cost over and over, leading to slow performance.

```
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self._geometry = None

    def onEnter(self, kwargs):
        node = kwargs["node"]
        inputs = node.inputs()
        if inputs and inputs[0]:
            self._geometry = inputs[0].geometry()

    def onMouseEvent(self, kwargs):
        node = kwargs["node"]
        ui_event = kwargs["ui_event"]
        ray_origin, ray_dir = ui_event.ray()

        if self._geometry:
            hit, pos, norm, uvw = sopGeometryIntersection(
                self._geometry, ray_origin, ray_dir
            )
            # ...
```

Depending on the type of state you create, you might want to intersect a different geometry. For example, in an “inspector” state (not tied to a node), you might want to intersect the display geometry:

```
from stateutils import ancestorObject

network = ancestorObject(scene_viewer.pwd())
geometry = network.displayNode().geometry()
```

The `sopGeometryIntersection` function returns a tuple of four items:

| Type | Content |
| --- | --- |
| `int` | An integer representing the primitive number of the primitive hit by the ray. If the ray missed the geometry, this is `-1`. |
| [hou.Vector3](hou/Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The 3D coordinates of the intersection point. |
| [hou.Vector3](hou/Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The direction of the ray relative to the surface of the hit primitive at the intersection point. |
| [hou.Vector3](hou/Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The U, V (and W) coordinates of the intersection point across the surface of the hit primitive. |

(If the ray missed, the three vectors are left at their defaults: `0, 0, 0`.)

See [flexible intersection](state_events.html#flex) below for how to combine geometry intersection with construction plane intersection.

## Snapping to Geometry 

[hou.ViewerEvent.ray](hou/ViewerEvent.html#ray) is great for finding intersections with geometry or
the Houdini construction or reference planes.
But if you need to snap a ray position to geometry components then you need
[hou.ViewerEvent.snappingRay](hou/ViewerEvent.html#snappingRay).

[hou.ViewerEvent.snappingRay](hou/ViewerEvent.html#snappingRay) returns a dictionary containing the “pointing
ray” as well as information about the snap, if one occurred. It uses the
snapping options specified in the `Snap Options` dialog available in the
toolbar on the left of the Houdini viewer pane. If the `Snap Options` are not
enabled, [hou.ViewerEvent.snappingRay](hou/ViewerEvent.html#snappingRay) will not snap to anything.

For example, in an “inspector” state, you might want to check which point the
user is hovering near:

```
def onMouseEvent(self, kwargs):
    ui_event = kwargs["ui_event"]
    snap_dict = ui_event.snappingRay()

    if snap_dict["snapped"] and snap_dict["geo_type"] == hou.snappingPriority.GeoPoint:
        self.log("You snapped to a point:")
        self.log(snap_dict["point_index"])
```

If a state is only interested in a particular type of snapping, it can set the
snapping mode of the viewport with [hou.SceneViewer.snappingMode](hou/SceneViewer.html#snappingMode). Make
sure that the state reverts to the previous snapping mode when it is done:

```
def onEnter(self, kwargs):
    self._snap_mode = self.scene_viewer.snappingMode()
    self.scene_viewer.setSnappingMode(hou.snappingMode.Point)

def onInterrupt(self, kwargs):
    self.scene_viewer.setSnappingMode(self._snap_mode)

def onResume(self, kwargs):
    self._snap_mode = self.scene_viewer.snappingMode()
    self.scene_viewer.setSnappingMode(hou.snappingMode.Point)

def onExit(self, kwargs):
    self.scene_viewer.setSnappingMode(self._snap_mode)
```

## Interacting with the intersected primitive 

- If the first number returned by `sopGeometryIntersection()` is not `-1`, it is a primitive number. You can get a [hou.Prim](hou/Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
  geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
  primitive usually contains a set of Vertex objects, each of which references a
  Point object.") object for that primitive using [hou.Geometry.prim](hou/Geometry.html#prim).
- The object you get will often be a more specialized *subclass* of `Prim`. For example, if you ask for a polygon primitive, you will get a [hou.Polygon](hou/Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
  lines.") object.

  The best way to check what kind of primitive you have is to call [hou.Prim.type](hou/Prim.html#type) and check what kind of [hou.primType](hou/primType.html "Enumeration of primitive types.") value it returns.

  ```
  prim = geometry.prim(prim_num)
  if prim.type() != hou.primType.Polygon:
      raise hou.Error("This tool only works with polygons")
  ```
- The [hou.Prim](hou/Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
  geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
  primitive usually contains a set of Vertex objects, each of which references a
  Point object.")/[hou.Polygon](hou/Polygon.html "A Polygon is a kind of Face whose vertices are connected via straight
  lines.") object has lots of useful methods for inspecting the geometry. (Remember that the geometry you get from the scene is read-only.)

  For example:

  - Get the bounding box of the primitive ([hou.Prim.boundingBox](hou/Prim.html#boundingBox)).
  - Get the value of a primitive attribute ([hou.Prim.attribValue](hou/Prim.html#attribValue)).
  - Get references to the polygon’s vertices ([hou.Prim.vertices](hou/Prim.html#vertices)).
  - Use the `uvw` coordinates returned by `sopGeometryIntersection()` to look up the blended value of a point attribute at that location on the polygon surface ([hou.Prim.attribValueAtInterior](hou/Prim.html#attribValueAtInterior)).
- Note that some primitive, point, or vertex related methods might be on the [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object rather than on [hou.Prim](hou/Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
  geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
  primitive usually contains a set of Vertex objects, each of which references a
  Point object."), [hou.Point](hou/Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface."), or [hou.Vertex](hou/Vertex.html "Existing inside a Geometry object, a Vertex object is contained in
  exactly one Prim, and references exactly one Point.").

  For example, if you want a list of all current primitive attributes, that information is actually on the `Geometry` object ([hou.Geometry.primAttribs](hou/Geometry.html#primAttribs)).

## Intersecting a plane 

The [hou.hmath.intersectPlane](hou/hmath.html#intersectPlane) function lets you find the intersection position between a ray and an arbitrary plane.

The `intersectPlane` function expects the plane in the form of an origin and a normal vector. Often you will want to project the pointing ray onto the construction plane or reference plane. You can get the position and orientation of the construction or reference plane as a transformation matrix, but you will have to do some conversion to turn that into an origin and normal. The following function shows how to do the conversion and get the intersection with a plane object.

```
# In stateutils
def cplaneIntersection(scene_viewer, ray_origin, ray_dir):
    # Find the intersection between the pointing ray and the construction
    # plane. Returns a hou.Vector3 representing the point in world space,
    # or raises an exception if the ray does not hit the plane

    # Grab a reference to the construction plane
    cplane = scene_viewer.constructionPlane()
    # Get the construction plane's transform matrix
    xform = cplane.transform()  # type: hou.Matrix4

    # The "rest" position for the construction plane has origin=0, 0, 0
    # and normal=0, 0, 1. We can multiply the current transform matrix by
    # those vectors to get the current origin and normal.
    cplane_origin = hou.Vector3(0, 0, 0) * xform  # type: hou.Vector3
    cplane_normal = hou.Vector3(0, 0, 1) * xform.inverted().transposed()

    # Use convenience function in hmath to find intersection
    return hou.hmath.intersectPlane(
        cplane_origin, cplane_normal, ray_origin, ray_dir
    )

# Grab a reference to a scene viewer's construction plane.
# Note you could do scene_viewer.referencePlane() to get the
# reference plane instead.
cplane = scene_viewer.constructionPlane()
# Given a ray origin and direction, computer the intersection
# point with the construction plane
point = cplane_intersection(cplane, origin, direction)
```

## Flexible intersection 

For some tools, you might want to project onto geometry if it’s available, or onto the construction plane if the pointing ray doesn’t hit any geometry. For example:

```
from __future__ import print_function

from stateutils import sopGeometryIntersection

class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self._geometry = None

    def onEnter(self, kwargs):
        node = kwargs["node"]
        inputs = node.inputs()
        if inputs and inputs[0]:
            self._geometry = inputs[0].geometry()

    def onMouseEvent(self, kwargs):
        node = kwargs["node"]
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        origin, direction = ui_event.ray()

        intersected = -1
        inputs = node.inputs()
        if inputs and inputs[0]:
            # Only try intersecting geometry if the node has input
            intersected, position = sopGeometryIntersection(
                self._geometry, origin, direction
            )
        if intersected < 0:
            # Either there was no incoming geometry or the ray missed, so
            # try intersecting the construction plane
            position = cplaneIntersection(self.scene_viewer, origin, direction)

        print("position=", position)
```

## Compensating for parent transforms 

If you want to display [Drawable guide geometry](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.") based on the ray (for example, display a “cursor” guide in the scene showing the intersection position), you should transform local coordinates into world space.

See [compensating guide transforms](state_guides.html#world) for more information.

## Interrupt and Resume events 

| Method name | Called by Houdini | Notes |
| --- | --- | --- |
| `onInterrupt` | state is interrupted | This method is called when:   - The window loses focus. - The pointer leaves the viewer (including moving over a menu). - The user pushes a “volatile” tool (for example, holding down `S` to enter the volatile selection tool). |
| `onResume` | interruption ends | This method is called when:   - The pointer re-enters the viewer. - The user pops back to this state from a “volatile” tool (for example, releasing `S` after using the volatile selection tool). |

- If you're remembering and comparing the state of mouse buttons in the `onMouseEvent()` handler to tell if the mouse button is being held down, you should also implement `onInterrupt()` and make it act like the user releasing the mouse button.

  Note that, for the left mouse button, you don’t need to track its state manually, you can use [the UIEvent reason](state_events.html#reason).
- If you want to show something when the mouse pointer is in the viewer (for example a guide geometry preview under the mouse pointer), and hide it when the user is doing something else, you should hide in `onInterrupt()` but show in `onMouseEvent()` instead of `onResume()`. The state is active and the mouse pointer is in the viewer, by definition, when `onMouseEvent()` is called, and using `onMouseEvent()` instead of `onResume()` allows you to update what you're showing based on the mouse position if needed.

Python viewer states

[Python state guide geometry](state_guides.html "How to display guide geometry in the viewport based on your state’s data and user interactions.")

[Python state context menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.")

---

# hou.Python state context menu

_Kind: unknown_



[Python scripting](index.html)

# Python state context menu

How to set up your state’s context menu and respond to user interaction with the menu.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Building and binding the menu](#building-and-binding-the-menu) - [Responding to menu actions](#responding-to-menu-actions) - [Reading menu settings](#settings) - [Menu hotkeys](#hotkeys) - [Updating the menu](#updating_menu) |

Python viewer states

[Python state user interface events](state_events.html "How to listen for and respond to direct UI input.")

[Python state Drag and Drop](state_dragdrop.html "How to set up your state to respond to drag drop actions.")

## Overview 

You can use the [hou.ViewerStateMenu](hou/ViewerStateMenu.html "Builds a context menu for a viewer state.") object to build a custom context menu that appears when the user presses ![](../icons/KEYS/RMB.svg "RMB") while your state is active.

Optionally, you can manage the UI states of the custom context menu with the [`onMenuPreOpen` handler](python_states.html#ui_event_handlers).

## Building and binding the menu 

In the [code where you generate the state template](python_states.html#install), create the context menu using a [hou.ViewerStateMenu](hou/ViewerStateMenu.html "Builds a context menu for a viewer state.") object, then bind it to the template using [hou.ViewerStateTemplate.bindMenu](hou/ViewerStateTemplate.html#bindMenu).

```
from __future__ import print_function

# Class implementing the state behavior
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMenuAction(self, kwargs):
        print("You chose:", kwargs["menu_item"])

# Function to generate the state template, which describes the state and any
# menus, handles, selectors, etc. bound to it
def createViewerStateTemplate():
    # Create the template object
    template = hou.ViewerStateTemplate(
        "mystate", "My State", hou.sopNodeTypeCategory()
    )
    # Bind the implementation class
    template.bindFactory(MyState)

    # Create and bind context menu
    menu = hou.ViewerStateMenu('bend_menu', 'Bend')
    menu.addActionItem("first", "Action One")
    menu.addActionItem("second", "Action Two")
    menu.addActionItem("third", "Action Three")
    template.bindMenu(menu)

    return template
```

See the [hou.ViewerStateMenu](hou/ViewerStateMenu.html "Builds a context menu for a viewer state.") object for how to build the menu.

## Responding to menu actions 

When the user opens the menu and chooses an item, Houdini will call your state’s `onMenuAction` method. The dictionary passed to the method has a `menu_item` key contaning the ID of the selected menu item.

Tip

You may only want to track when action menu items are chosen and ignore the user changing “settings” (toggling checkboxes and changing radio selections). You can [read the current value of settings items](state_menus.html#settings) in other handler methods to use the settings to influence how the state works.

- For action menu items and toggle items, if the `menu_item` in the dictionary equals the ID you set on the item, the item was chosen.

  ```
  # When you create the menu
  menu = hou.ViewerStateMenu('bend_menu', 'Bend')
  menu.addActionItem("delete", "Delete Current")

  # ...

  # In the menu handler method
  def onMenuAction(self, kwargs):
      if kwargs["menu_item"] == "delete":
          # Code to implement the "delete" action
          # ...
  ```
- Instead of coding a tedious `if`/`else` tree for every action in your menu like this:

  ```
  def onMenuAction(self, kwargs):
      menu_item = kwargs["menu_item"]

      # This gets annoying to write and read if there are a lot of these
      if menu_item == "delete":
          # ...
      elif menu_item == "dup":
          # ...
      elif menu_item == "done":
          # ...
  ```

  You can use some Python magic to separate action handling into methods based on the menu item ID:

  ```
  # When you create the menu
  menu = hou.ViewerStateMenu('bend_menu', 'Bend')
  menu.addActionItem("delete", "Delete")
  menu.addActionItem("dup", "Duplicate")
  menu.addActionItem("done", "Finish")

  # ...

  # In the state class
  class MyState(object):
      def __init__(self, state_name, scene_viewer):
          self.state_name = state_name
          self.scene_viewer = scene_viewer

      def onMenuAction(self, kwargs):
          # Call a method with the same name as the chosen ID
          # (but prefix the method name with an underscore)
          menu_item = kwargs["menu_item"]
          method = getattr(self, "_" + menu_item)
          return method(kwargs)

      def _delete(self, kwargs):
          # ...

      def _dup(self, kwargs):
          # ...

      def _done(self, kwargs):
          # ...
  ```
- For toggle items, you can get the new on/off state of the toggle from the dictionary using the menu item’s ID as the key.

  ```
  # When you create the menu
  menu = hou.ViewerStateMenu('bend_menu', 'Bend')
  menu.addToggleItem("showpoints", "Show Points")

  # ...

  # In the menu handler method
  def onMenuAction(self, kwargs):
      if kwargs["menu_item"] == "showpoints":
          # Read the current state of the checkbox
          showpoints = kwargs["showpoints"]
  ```
- For radio strip items, if the `menu_item` in the dictionary equals the ID you set on the *radio strip* (not an individual radio item), an item from the that strip was chosen.

  You can get the new current item index from the dictionary using the strip ID as the key.

  ```
  # When you create the menu
  menu = hou.ViewerStateMenu('bend_menu', 'Bend')
  menu.addRadioStrip("deform_type", "Deformation Type", "bend")
  menu.addRadioStripItem("deform_type", "bend", "Bend")
  menu.addRadioStripItem("deform_type", "squash", "Squash")

  # ...

  # In the menu handler method
  def onMenuAction(self, kwargs):
      if kwargs["menu_item"] == "deform_type":
          # Get the index of the currently selected item
          current = kwargs["deform_type"]
  ```

## Reading menu settings 

Whenever you include checkbox menu items (using [hou.ViewerStateMenu.addToggleItem](hou/ViewerStateMenu.html#addToggleItem)) or radio button items (using [hou.ViewerStateMenu.addRadioStrip](hou/ViewerStateMenu.html#addRadioStrip)) in the context menu, Houdini passes the current state of those items in every `kwargs` dictionary passed to every event handler method.

This makes it easy to check a menu setting to change how you handle a certain event. In the following example, the `onMouseEvent` code checks menu settings to change how it interprets mouse clicks.

```
from __future__ import print_function

# Class implementing the state behavior
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(self, kwargs):
        ui_event = kwargs["ui_event"]
        if ui_event.device().isLeftButton():
            # Check if the "Bend" checkbox item in the menu is on
            if kwargs["bend"]:
                option = kwargs["bend_parm_option"]
                # ...
            else:
                # ...

# Function to generate the state's context menu
def create_menu():
    menu = hou.ViewerStateMenu('bend_menu', 'Bend')

    menu.addToggleItem( 'bend', 'Bend', True )

    menu.addSeparator()

    select_parm_menu = hou.ViewerStateMenu( 'select_parm_menu', 'Select Parm...' )
    select_parm_menu.addRadioStrip( 'bend_parm_option', 'Bend Parm', 0 )  
    select_parm_menu.addRadioStripItem( 'bend_parm_option', 'bend', 'Bend' )
    select_parm_menu.addRadioStripItem( 'bend_parm_option', 'twist', 'Twist' )
    select_parm_menu.addRadioStripItem( 'bend_parm_option', 'lengthscale', 'Length Scale' )
    select_parm_menu.addRadioStripItem( 'bend_parm_option', 'taper', 'Taper' )
    select_parm_menu.addRadioStripItem( 'bend_parm_option', 'squish', 'Squish' )

    menu.addMenu(select_parm_menu)

    return menu

# Function to generate the state template, which describes the state and any
# menus, handles, selectors, etc. bound to it
def createViewerStateTemplate():
    # Create the template object
    template = hou.ViewerStateTemplate(
        "mystate", "My State", hou.sopNodeTypeCategory()
    )
    # Bind the implementation class
    template.bindFactory(MyState)

    # Bind handles, selectors, menus...
    template.bindMenu(create_menu())

    return template
```

## Menu hotkeys 

Note

Under the new hotkey system introduced in Houdini 20.5, key assignments are
explicitly managed in contexts rather than an attribute of the action.

- Houdini uses symbols (such as `h.pane.gview.world.selectall`) to represent hotkey-able actions instead of the key itself (such as `shift+p`) so users can edit them using the [hotkey editor](../ref/windows/hotkey.html).

  When you build the state menu, you can create your own custom hotkey symbol, and assign it to menu items in the state context menu. This will allow users to assign a hotkey to the menu item.

  You’ll also want to create a custom hotkey context to store key assignments to these actions.
- The [hou.ViewerStateMenu.addActionItem](hou/ViewerStateMenu.html#addActionItem), [hou.ViewerStateMenu.addToggleItem](hou/ViewerStateMenu.html#addToggleItem), and [hou.ViewerStateMenu.addRadioStripItem](hou/ViewerStateMenu.html#addRadioStripItem) methods accept Houdini *hotkey symbol* strings as an optional argument.
- Hotkey symbols have a dotted prefix that specifies the *category* to which the symbol belongs. This is not to be confused with the *context* in which keys are assigned to a hotkey symbol, despite both having the same dotted format. Under the new hotkey system introduced in 20.5, the *context* and *category* are separate concepts. The same key can be assigned to different actions in different contexts.

  For a SOP viewer state, the prefix for your hotkeys will be:

  `h.pane.gview.state.sop.‹state_name›.`

  where ‹state\_name› is the internal name for the state you specify when you [create the state template](python_states.html#install).

  The same symbol is also typically used as the primary context for your state’s key assignments.
- You will add a name for the specific action to the end of the category to make a hotkey symbol. So, for example, if you want to specify a Delete hotkey, you could use the symbol:

  `h.pane.gview.state.sop.‹state_name›.delete`

```
import hou

# Create hotkey symbols.  This should be done through a definitons object that
# is later attached to the viewer state template.
definitions = hou.PluginHotkeyDefinitions()

# Need to create the hotkey context with addContext
key_context = "h.pane.gview.state.sop.mystate"
definitions.addContext(
    key_context, "mystate Operation",
    "These keys apply to the mystate operation."
)

# Need to create the hotkey category for our commands with addCommandCategory
key_category = "h.pane.gview.state.sop.mystate"
definitions.addCommandCategory(
    key_category, "mystate Operation",
    "These commands apply to the mystate operation."
)

# Call addCommand with the symbol, a name, and a description
del_key = key_category + ".delete"
definitions.addCommand(del_key, "Delete", "Delete the current change")
dup_key = key_category + ".duplicate"
definitions.addCommand(
    dup_key, "Duplicate", "Copies the current change into a new change"
)
end_key = key_category + ".finish"
definitions.addCommand(end_key, "Finish", "Saves the current change")

# Call addDefaultBinding to assign default keys in your context.
definitions.addDefaultBinding(key_context, del_key, ["Del"])
definitions.addDefaultBinding(key_context, dup_key, ["Ctrl+D"])
definitions.addDefaultBinding(key_context, end_key, [])

# Build the menu
menu = hou.ViewerStateMenu('bend_menu', 'Bend')
# Call add*Item methods with the hotkey symbol as an extra argument 
menu.addActionItem("delete", "Delete", del_key)
menu.addActionItem("dup", "Duplicate", dup_key)
menu.addActionItem("done", "Finish", end_key)
```

## Updating the menu 

To improve the workflow of your python state, you might want to update the context menu state dynamically. For instance, enabling/disabling a specific menu or menu item, or setting a toggle item check mark based on some other state in Houdini.

Use the [`onMenuPreOpen`](python_states.html#ui_event_handlers) handler for managing the UI states of a context menu. If `onMenuPreOpen` is implemented, Houdini will invoke it right before the menu is displayed, giving you a chance to perform the updates.

```
import hou

# State class implementation
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        # handle accessors
        self.hvector = hou.Handle(self.scene_viewer, 'Vector')
        self.hdist = hou.Handle(self.scene_viewer, 'Distance')
        self.hmodif = hou.Handle(self.scene_viewer, 'Modifier')
        self.hupdir = hou.Handle(self.scene_viewer, 'Up Direction')

    # Update menu and menu item states
    def onMenuPreOpen( self, kwargs ):
        menu_id = kwargs['menu']
        node = kwargs['node']
        menu_states = kwargs['menu_states']
        menu_item_states = kwargs['menu_item_states']

        if menu_id == 'handle_show_menu':
            # Updates the 'handle_show_menu' items with the handles visibility 
            # property.

            menu_item_states['show_distance_handle']['value'] = self.hdist.visible()
            menu_item_states['show_modifier_handle']['value'] = self.hmodif.visible()
            menu_item_states['show_up_direction_handle']['value'] = self.hupdir.visible()
            menu_item_states['show_vector_handle']['value'] = self.hvector.visible()

        elif menu_id == 'select_parm_menu':
            # Enables the 'select_parm_menu' menu

            menu_states['enable'] = True

        elif menu_id == 'bend_menu':
            # Enables 'bend_menu' toggle items if the matching node parameter 
            # is unlocked. Disables it otherwise.

            bend = node.parm('bend')
            squish = node.parm('squish')
            twist = node.parm('twist')
            lengthscale = node.parm('lengthscale')
            taper = node.parm('taper')

            menu_item_states['bend_toggle_item']['enable'] = not bend.isLocked()
            menu_item_states['squish_toggle_item']['enable'] = not squish.isLocked()
            menu_item_states['twist_toggle_item']['enable'] = not twist.isLocked()
            menu_item_states['lengthscale_toggle_item']['enable'] = not lengthscale.isLocked()
            menu_item_states['taper_toggle_item']['enable'] = not taper.isLocked()

        elif menu_id == 'bend_parm_radio':
            # Make the 'bend_parm_radio' menu read-only by disabling all items ...
            menu_states['enable'] = False

            # ... and selecting a radio item with the first unlocked parameter we found
            param = 'bend'
            if not node.parm('bend').isLocked():
                param = 'bend'
            elif not node.parm('squish').isLocked():
                param = 'squish'
            elif not node.parm('twist').isLocked():
                param = 'twist'
            elif not node.parm('lengthscale').isLocked():
                param = 'lengthscale'
            elif not node.parm('taper').isLocked():
                param = 'taper'

            # select the radio item with the unlocked parameter name
            menu_states['value'] = param

    # Menu action callback
    def onMenuAction( self, kwargs ):
        menu_item = kwargs['menu_item']

        if menu_item == 'show_vector_handle':
            self.hvector.show(kwargs['show_vector_handle'])
        elif menu_item == 'show_distance_handle':
            self.hdist.show(kwargs['show_distance_handle'])
        elif menu_item == 'show_up_direction_handle':
            self.hupdir.show(kwargs['show_up_direction_handle'])
        elif menu_item == 'show_modifier_handle':
            self.hmodif.show(kwargs['show_modifier_handle'])

    def onEnter( self, kwargs ):
        # we want to hide the modifier hud slider handle when entering the state
        self.hmodif.show( False );

# Create a custom context menu
def createContextMenu():
    menu = hou.ViewerStateMenu('bend_menu', 'Bend')

    menu.addToggleItem( 'bend_toggle_item', 'Bend', True )
    menu.addToggleItem( 'twist_toggle_item', 'Twist', False )
    menu.addToggleItem( 'lengthscale_toggle_item', 'Length Scale', False )
    menu.addToggleItem( 'taper_toggle_item', 'Taper', False )
    menu.addToggleItem( 'squish_toggle_item', 'Squish', False )

    menu.addSeparator()

    select_parm_menu = hou.ViewerStateMenu( 'select_parm_menu', 'Select Parm to Modulate...' )
    select_parm_menu.addRadioStrip( 'bend_parm_radio', 'Bend Parm', 'bend' )  
    select_parm_menu.addRadioStripItem( 'bend_parm_radio', 'bend', 'Bend' )
    select_parm_menu.addRadioStripItem( 'bend_parm_radio', 'lengthscale', 'Length Scale' )
    select_parm_menu.addRadioStripItem( 'bend_parm_radio', 'squish', 'Squish' )
    select_parm_menu.addRadioStripItem( 'bend_parm_radio', 'taper', 'Taper' )
    select_parm_menu.addRadioStripItem( 'bend_parm_radio', 'twist', 'Twist' )
    menu.addMenu(select_parm_menu)

    menu.addSeparator()

    # handle menu for handles
    handle_show_menu = hou.ViewerStateMenu( 'handle_show_menu', 'Show Handles...' )
    handle_show_menu.addToggleItem( 'show_distance_handle', 'Show Distance', True )
    handle_show_menu.addToggleItem( 'show_modifier_handle', 'Show Modifier', False )
    handle_show_menu.addToggleItem( 'show_up_direction_handle', 'Show Up Direction', True )
    handle_show_menu.addToggleItem( 'show_vector_handle', 'Show Vector', True )
    menu.addMenu(handle_show_menu)    

    menu.addSeparator()

    return menu

# Register the python state
def createViewerStateTemplate():
    # Create the template object
    template = hou.ViewerStateTemplate("mystate", "My State", hou.sopNodeTypeCategory())

    # Bind the implementation class
    template.bindFactory(MyState)

    # Register any hotkey definitions
    #hotkey_definitions = hou.PluginHotkeyDefinition()
    #template.bindHotkeyDefinitions(hotkey_definitions)

    # attach popupmenu to state
    template.bindMenu(createContextMenu())

    # bind the handles
    template.bindHandle( 'vector', 'Vector', cache_previous_parms=True )
    template.bindHandle( 'distance', 'Distance' )
    template.bindHandle( 'hudslider', 'Modifier', cache_previous_parms=True, 
        settings="hudrangelow(0) hudrangehigh(5) hudlocklow(0) hudlockhigh(5)" )
    template.bindHandleStatic( 'vector', 'Up Direction', 
        [
                        ('group', 'input'),
                        ('originx', 'tx'),
                        ('originy', 'ty'),
                        ('originz', 'tz'),
                        ('upx', 'vx'),
                        ('upy', 'vy'),
                        ('upz', 'vz')
                ]
    )

    return template
```

Python viewer states

[Python state user interface events](state_events.html "How to listen for and respond to direct UI input.")

[Python state Drag and Drop](state_dragdrop.html "How to set up your state to respond to drag drop actions.")

---

# hou.Python state Drag and Drop

_Kind: unknown_



[Python scripting](index.html)

# Python state Drag and Drop

How to set up your state to respond to `drag drop` actions.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Handling Drag and Drop events](#handling-drag-and-drop-events) |

Python viewer states

[Python state context menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.")

[Python states supporting undo](state_undo.html "How to make actions within your custom state undo-able.")

## Overview 

Houdini lets you turn the state into a `drag drop` receiver. This enables the state to react when
users drag and drop something onto the scene viewer.

## Handling Drag and Drop events 

As a result of the `drag` event initiated by the user, Houdini will call 3 callbacks sequentially
to handle the event. They are all mandatory and must be implemented for handling the event properly.

In order to access the information related to the `drag drop` event, you need to use these APIs:

- [hou.ui.hasDragSourceData](hou/ui.html#hasDragSourceData): to validate the supported type of the event source.
- [hou.ui.getDragSourceData](hou/ui.html#getDragSourceData): to access the data form the event source.

The `drag drop` event callbacks are listed below in order of execution.

| Name | Notes |
| --- | --- |
| `onDragTest` | Called by Houdini when an element is dragged into the viewer. The goal of this callback is to decide whether we are interested of handling the event or not. Returning `True` accepts the event and `False` rejects it. The event will be submittted to the next Houdini `drag drop` receivers if rejected. |
| `onDropGetOptions` | This callback is called when the dragged element is dropped onto the view. It lets you build a list of options representing the different `drop` actions to perform for this specific event. The callback is called only if `onDragTest` has accepted the event.  Houdini uses the option list to populate and display a menu for selecting a drop option. The menu is not displayed however if only one option was added. In this case the lone option is selected by default.  The dictionary passed to this callback contains these items:  `drop_options`  A dictionary representing the `drop` option list.  `ids`  An entry in the `drop_options` dictionary for storing a list of option identifiers.  `labels`  An entry in the `drop_options` dictionary for storing a list of option labels. |
| `onDropAccept` | Houdini calls this method with the selected `drop` option. The method must return `True` to accept the selection or `False` to reject it. The `drag drop` operation is aborted if the option is rejected.  The dictionary passed to this callback contains the following:  `drop_selection`  The selected option. |

Here’s a small code snippet to demonstrate the `drag drop` support. Check out the
`$HH/viewer_states/examples/state_dragdrop_demo.hip` scene for a more detailed example.

```
import hou
import viewerstate.utils as su

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onEnter(self,kwargs):
        self.scene_viewer.setPromptMessage( 
            'Drop a source file in the viewer', hou.promptMessageType.Prompt )

    def onDragTest( self, kwargs ):
        """ Accept text files only """

        if not hou.ui.hasDragSourceData('text/plain'):
            self.scene_viewer.setPromptMessage( 'Invalid drag drop source', 
                hou.promptMessageType.Error )
            return False

        # note: su.dragSourceFilepath returns the sanitized dragged file path
        su.log(su.dragSourceFilepath())

        return True

    def onDropGetOptions( self, kwargs ):
        """ Populate a drop option list with 3 items """

        kwargs['drop_options']['ids'] = ('option1', 'option2', 'option3')
        kwargs['drop_options']['labels'] = ('Option 1', 'Option 2', 'Option 3')

    def onDropAccept( self, kwargs ):
        """ Process the event with the selected option. """

        su.log( kwargs['drop_selection'] )

        return True
```

Python viewer states

[Python state context menu](state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.")

[Python states supporting undo](state_undo.html "How to make actions within your custom state undo-able.")

---

# hou.Python states supporting undo

_Kind: unknown_



[Python scripting](index.html)

# Python states supporting undo

How to make actions within your custom state undo-able.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Preventing scripted actions from appearing on the undo stack](#preventing-scripted-actions-from-appearing-on-the-undo-stack) - [Wrapping a series of user interactions in an undo block](#wrapping-a-series-of-user-interactions-in-an-undo-block) - [Wrapping serial statements in an undo block](#wrapping-serial-statements-in-an-undo-block) |

Python viewer states

[Python state Drag and Drop](state_dragdrop.html "How to set up your state to respond to drag drop actions.")

[Python state info panels](hud_info.html "Your Python state can display an info panel displaying hotkey and mouse usage hints, as well as current settings.")

## Overview 

Houdini automatically generates items on the undo stack for many scripted changes, such as editing the value of a parameter. However, these automatic undo items are quite fine grained.

You can specify what goes onto the undo stack in your state using the [hou.undos](hou/undos.html) module and methods on the `SceneViewer`.

## Preventing scripted actions from appearing on the undo stack 

Sometimes you might want to prevent scripted actions from being added to the undo stack. For example, your asset might have hidden parameters that only exist to support your custom state interaction. You don’t want changes to these hidden parameters to clog the undo stack.

Wrap the actions you don’t want on the undo stack in a `hou.undos.disabler()` manager:

```
with hou.undos.disabler():
    node.parm("guide_tx").set(position.x())
    node.parm("")
```

## Wrapping a series of user interactions in an undo block 

In a custom state, you will often perform scripted actions across many function calls that you want to wrap up into a single undo-able action.

For example, in a custom Python state for an asset you might continuously change a parameter on the node as the user drags the mouse in the viewer. You would want each drag to be a single undo-able action, but by default every single parameter value change within a drag will be an undoable item, making it tedious and annoying to undo an entire drag.

When the user starts performing an action which you want to be undo-able, call [hou.SceneViewer.beginStateUndo](hou/SceneViewer.html#beginStateUndo). The `beginStateUndo()` method takes a string argument which is the label you want to appear to the user for the undo-able action.

When the action is finished, call [hou.SceneViewer.endStateUndo](hou/SceneViewer.html#endStateUndo). All scripting between the two calls is bundled into a single undo-able action on the undo stack.

```
class DrawPoints(object):    
    # ...

    def _start(self):
        if not self._pressed:
            self.scene_viewer.beginStateUndo("Add point")
            self._index = self._insert_point()
        self._pressed = True

    def _finish(self):
        if self._pressed:
            self.scene_viewer.endStateUndo()
        self._pressed = False

    def onMouseEvent(self, kwargs):
        node = self._node = kwargs["node"]
        ui_event = kwargs["ui_event"]
        device = ui_event.device()
        origin, direction = ui_event.ray()

        # Find intersection with geometry or ground
        intersected = -1
        inputs = node.inputs()
        # Only try intersecting geometry if this node has input
        if inputs and inputs[0]:
            geometry = inputs[0].geometry()
            intersected, position, _, _ = stateutils.sopGeometryIntersection(geometry, origin, direction)
        if intersected < 0:
            position = stateutils.cplaneIntersection(self.scene_viewer, origin, direction)

        # Create/move point if LMB is down
        if device.isLeftButton():
            self._start()
            self._set(self._index, position)
        else:
            self._finish()

    def onInterrupt(self, kwargs):
        self._finish()

    # ...
```

## Wrapping serial statements in an undo block 

Within a single function, you will often perform a series of scripted actions that you want to appear to the user as one undo-able action. For example, in a tool script the creation of a new SOP node might involve several steps, including creating a container object, wiring the node into an existing network, moving the node in the network editor layout, and so on.

Wrap the actions you want to group together as one undo-able action in a `hou.undos.group()` manager. The `group()` function takes a string argument which is the label you want to appear to the user for the undo-able action:

```
with hou.undos.group("Creation of My Asset"):
    # Create a new container object for the asset
    container = hou.node("/obj").createNode("geo")
    container.createNode("myasset")
    container.moveToGoodPosition()
```

Python viewer states

[Python state Drag and Drop](state_dragdrop.html "How to set up your state to respond to drag drop actions.")

[Python state info panels](hud_info.html "Your Python state can display an info panel displaying hotkey and mouse usage hints, as well as current settings.")

---

# hou.Python state info panels

_Kind: unknown_



[Python scripting](index.html)

# Python state info panels

Your Python state can display an “info panel” displaying hotkey and mouse usage hints, as well as current settings.

|  |  |
| --- | --- |
| On this page | - [How to](#how-to) - [Template dictionary](#template)    - [Top level](#top-level)   - [Row objects](#row-objects)   - [`plain` row](#plain-row)   - [`divider` row](#divider-row)   - [`bargraph` row](#bargraph-row)   - [`choicegraph` row](#choicegraph-row)   - [`group` row](#group-row)   - [Specifying keys](#keys) - [Update values dictionary](#update) - [Row groups](#group) - [Style guide](#style) |

![](../images/ui/hud_info.jpg)

Note

This feature is currently experimental and the features and programming interface are subject to change.

## How to 

Call [hou.SceneViewer.hudInfo](hou/SceneViewer.html#hudInfo) to set up the info display with a [template dictionary](hud_info.html#template).

```
self.scene_viewer.hudInfo(template=Scene.HUD_TEMPLATE)
```

Note

Avoid calling `hou.SceneViewer.hudInfo` while initializing the state, the HUD setup should
be done in the `onEnter` callback.

```
class State(object):
    HUD_TEMPLATE = {
        "title": "Vellum Brush", "desc": "tool", "icon": "SOP_vellumbrush",
        "rows": [
            {"id": "shape", "label": "Brush Shape", "key": "B / Shift B"},
            {"id": "shape_g", "type": "choicegraph", "count": len(SHAPES)},
            {"id": "mode", "label": "Mode", "key": "1-6"},
            {"id": "mode_g", "type": "choicegraph", "count": len(MODES)},
            {"id": "radius", "label": "Radius", "key": "mousewheel"},
            {"id": "radius_g", "type": "bargraph"},
            {"id": "frozen", "label": "Frozen", "key": "F"},
            {"id": "setrest", "label": "Set rest state", "key": "H"},

            {"id": "modedev", "type": "divider"},
            {"id": "brush_act", "label": "Brush", "key": "LMB"},
            {"id": "sim_act", "label": "Simulate", "key": "Shift LMB"},
            {"id": "drag_act", "label": "Drag pins", "key": "MMB"},
            {"id": "add_act", "label": "Add pin", "key": "Shift MMB"},
            {"id": "del_act", "label": "Remove pin", "key": "Ctrl MMB"},
            {"id": "rot_act", "label": "Rotate pins", "key": "Ctrl Shift MMB"},
        ]
    }

    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
```

During your state’s operation, you can [update values and visibility of rows/groups](hud_info.html#update):

```
def onEnter(self, kwargs):
    # Set the HUD with a template. This is normally done once during the state's lifetime. 
    self.scene_viewer.hudInfo(template=Scene.HUD_TEMPLATE)

        # Update the HUD with new values
    updates = {
        "shape": self.current_spape_name,
        "shape_g": self.all_shape_names.index(self.current_shape_name)
        "mode": self.current_mode_name,
        "mode_g": self.all_mode_names.index(self.current_mode_name),
        "radius": "{:0.3f}".format(self.radius),
        "radius_g": self.radius / self.max_radius,
        "frozen": "true" if self.is_frozen else "false",
    }
    self.scene_viewer.hudInfo(values=updates)
```

## Template dictionary 

When you first call `hudInfo()`, you should supply a `template` argument, which is a JSON-like dictionary, with the following top level keys:

### Top level 

|  |  |  |
| --- | --- | --- |
| `"title"` | Optional, string | Displayed in large text at the top of the panel. This is usually the name of your node/state. |
| `"icon"` | Optional, string | A Houdini icon name, or file path. Displayed next to the title. |
| `"desc"` | Optional, string | Displayed in a fainter style after the title. |
| `"rows"` | Optional, list | A list of row dictionaries (see below). |

### Row objects 

Each dictionary in the `rows` list can have the following common keys:

|  |  |  |
| --- | --- | --- |
| `"id"` | Optional, string | You can use this to refer to this row in [updates](hud_info.html#update). If the row doesn’t have a value or you will never change it, you can leave this out. |
| `"type"` | Optional, string | How the row displays information, see the row types below. If this is absent, the row is `"plain"`. |
| `"visible"` | Optional, bool | Whether this row is shown in the info panel. |

- Different row types will can have additional keys, such as `"label"` and `"value"`.
- A special type of row is a [group](hud_info.html#group), which contains its own list of sub-rows. This lets you control the visibility of the group all at once. See [row groups](hud_info.html#group) for more information.

### `plain` row 

This is the main/usual type of row. You can use it to show the user a hotkey, or a value, or both.

`"label"`

|  |  |
| --- | --- |
| Optional, string | The text to display next to the key and/or value. |

`"value"`

|  |  |
| --- | --- |
| Optional, string | A value to display for the row. If you have a numeric value, you should format it as a string. |

`"key"`

|  |  |
| --- | --- |
| Optional, string | A key specification to display next to the row. See [specifying keys](hud_info.html#keys) below. |

`"wide"`

|  |  |
| --- | --- |
| Optional, bool | If this is `True`, the label uses the full width of the panel, taking up the extra space normally reserved for the key and value. This also turns on word wrap.  Note  You can only set this in the template, you cannot change this value with an update. |

For example, your state might have a “density” value that the user can control with the mouse wheel. To display this as a hint to the user, you could use the following row in the info template:

```
{ "id": "density", "label": "Density", "key": "mousewheel", "value": "0.0" }
```

### `divider` row 

This is a dividing space between “sections” of the panel.

For example:

```
{ "type": "divider" }
```

Note

In versions of Houdini before 20.0, the divider was drawn as a line with an optional label.
In Houdini 20.0 it was changed to be a blank space.

### `bargraph` row 

This appears as a “progress bar” type graph in the label column. Use this to display numeric information (such as “Radius” or “Alpha”).

Currently the value of this must always be from 0.0 to 1.0. Whatever scale or unit the “real” value you want to display is in, you must normalize it before you set it on the bargraph row.

This graph is almost always shown after a “plain” row showing the same information textually. See the [style guide](hud_info.html#style) below.

|  |  |  |
| --- | --- | --- |
| `"value"` | Optional, float | The fraction of the bar to fill, from 0.0 - 1.0. |

For example:

```
{ "type": "bargraph", "id": "alpha_g", "value": 0.25 }
```

### `choicegraph` row 

This row is graphically show the current value of a setting with only a few possible values (for example, the current mode, or the current geometry type). It displays a set of bar segments in the label column. The number of possible choices is specified using the `count` key in the template. The current value (from `0` to `count - 1`) controls which segment in the graph is “active”.

This graph is almost always shown after a “plain” row showing the same information textually. See the [style guide](hud_info.html#style) below.

|  |  |  |
| --- | --- | --- |
| `"count"` | Required, integer | The number of segments in the graph. |
| `"value"` | Optional, integer | The index of the segment that is “active”, from `0` to `count - 1`. |

For example:

```
{ "type": "choicegraph", "id": "mode_g", "value": 0 }
```

### `group` row 

This is a special type of “row” which groups together zero or more “sub-rows” so you can show or hide them as a group.

You can switch between a mutually-exclusive set of children by [updating](hud_info.html#update) `"current"`. Alternatively, you can directly control the visibility of the rows in the group by updating `"visible"`.

See [row groups](hud_info.html#group) below.

|  |  |  |
| --- | --- | --- |
| `"rows"` | List | List of dictionaries for this group’s sub-rows. |
| `"current"` | Optional, Integer or string or `None` | Takes an index into the sub-rows, or the ID of one of the items in `rows`. Shows the indicated item and hides the others. |
| `"visible"` | Optional, Boolean | Whether the items in this group are visible. |

For example:

```
{
    "type": "group", "id": "mode_pages",
    "rows": [
        ...
    ]
}
```

### Specifying keys 

The `key` field for a row is a string. It can be made up of the following parts.

- Single keys (or mouse buttons). For example, `A`, `5`, `LMB`.
- The following strings are replaced with unicode symbols or graphics: `backspace`, `del`, `esc`, `left`, `right`, `up`, `down`, `LMB`, `MMB`, `RMB`, `mousewheel`.
- Key combos: two or more single keys joined by +. For example `Ctrl + LMB`, `Ctrl + Shift + A`.
- Key range: a “start” and “end” key joined by -. For example `1-3`, `5-8`.
- Alternatives: separate keys/combos/ranges separated by /. For example `E / Shift + E / MMB`.

## Update values dictionary 

To update the values and/or visibility in the info panel, build an update dictionary and pass it to the [hou.SceneViewer.hudInfo](hou/SceneViewer.html#hudInfo) method’s `hud_values` keyword argument.

- The keys of the dictionary reference the `id` strings for items in the template.
- If the value is scalar (an int, float, or string), it is shorthand to set the row’s `value`.
- The value can be a dictionary of one or more keys and values to update specific options on the given row/group. For example, the `"visible"` option.

Tip

If your info panel displays values (not just hotkey hints), make sure to keep them up to date. You will usually have to update the info on enter, on resume, *and* whenever a parameter changes that affects the values (you will usually need to subscribe to parameter changes on the node using [hou.OpNode.addParmCallback](hou/OpNode.html#addParmCallback)).

For example:

```
updates = {
    # Shorthand to directly set the value:
    "shape": self.current_spape_name,
    # This is equivalent to:
    "mode": {"value": self.curent_mode_name},
    # Remember that values are always strings
    "radius": "{:0.3f}".format(self.radius),
    "frozen": "true" if self.is_frozen else "false",
    # Set the visibility of a row or group of rows:
    "tangents": {"visible": self.curve_type == "bezier"},
}
self.scene_viewer.hudInfo(hud_values=updates)
```

## Row groups 

Groups are useful for showing/hiding blocks of rows at a time.

- Set the “visible” key for a row or group to show or hide it.
- For a group, you can set the `"current"` key to the ID of an item in the group. Only that row/group will be visible, all others in the group will be hidden. This is useful for switching between “pages” of rows.

```
HUD_TEMPLATE = {
    "title": "Curve", "desc": "tool",
    "icon": "SOP_curve",
    "rows": [
        {
            "id": "mode", "label": "Mode",
            "key": "{}/{}/{}".format(ENTER_EDITMODE_KEY,
                                     ENTER_DRAWMODE_KEY,
                                     ENTER_AUTODRAWMODE_KEY)
         },
        {"id": "mode_g", "type": "choicegraph", "count": 3},
        {"id": "primtype", "label": "Curve Type"},
        {
            # This group lets us switch between different "pages" of
            # hints for the different modes
            "type": "group", "id": "mode_page",
            "rows": [
                {
                    "type": "group", "id": "edit",
                    "rows": [
                        {"label": "Drag entire curve",
                         "key": "Shift + LMB"},
                        {"label": "Insert a point", "key": "Ctrl + LMB"},
                    ]
                },
                {
                    "type": "group", "id": "draw",
                    "rows": [
                        {"label": "Insert a point (on curve)", "key": "Ctrl + LMB"},
                        {"label": "Finish curve", "key": '{}/{}'.format(FINISH_KEY, "MMB")},
                        {"label" : "Drag point (With no curve active)", "key" : "MMB"},
                        {"label": "Align point with previous point (hold)",
                         "key": "Shift"},
                        { "type" : "group", "id": "bezierdraw", 
                          "rows" : [
                            {"label": "Draw arc segment (hold)",
                             "key": CIRCLE_SEGMENT_KEY},
                            {"label": "Draw straight line segment (hold)",
                             "key": "Shift + Ctrl"}
                        ]}
                    ]
                },
                {
                    "type": "group", "id": "auto",
                    "rows": [
                        {"label": "Insert a point (on curve)", "key": "Ctrl + LMB"},
                        {"label": "Finish curve", "key": '{}/{}'.format(FINISH_KEY,"MMB")},
                        {"label" : "Drag point (With no curve active)", "key" : "MMB"},
                        {"label": "Click where curve should go"},
                        {"label": "Use more points in curvy areas"},
                        {"label": "Finish curve", "key": FINISH_KEY},
                    ]
                },
            ]
        },
        {
            # This group lets us hide this section for geometry types that
            # don't have tangents
            "type": "group", "id": "tangents",
            "rows": [
                {"type": "divider", "label": "Tangents"},
                {"label": "Set selected point type", "key": "1-3"},
                {"label": "Re-pull tangents (on point)",
                 "key": "Ctrl + LMB"},
                {"label": "Break tangent handle while dragging",
                 "key": "Ctrl"},
                {"label": "Lock tangent direction while dragging",
                 "key": "Shift + Ctrl"},
                {"label": "Snap tangents to 45 degree angles (hold)",
                 "key": "Shift"},
            ]
        },
        {"type": "divider", "label": "Common"},
        {"label": "Show Radial Menu", "key": RADIAL_MENU_KEY},
        {"label": "Toggle Transform Handle", "key": TRANSFORM_TOGGLE_KEY}
    ]
}

# Examples of updating values/visibility:
# Say the "mode" variable contains a string with the current mode (e.g "draw").
# The "mode_num" variable represents the current mode as a number, e.g. 0, 1, or 2.
# The block of tangent hints should only be visible if curve_type is "bezier".
updates = {
    "mode": mode,
    "mode_g": mode_num,
    "mode_page": {"current": mode},
    "tangents": {"visible": curve_type == "bezier"},
}
scene_viewer.hudInfo(hud_values=updates)
```

## Style guide 

- Do not put “prompts” in the info panel (e.g. “Click points to connect them”, “Select the objects you want to delete”, etc.). These types of messages can still be printed at the bottom of the viewer in the prompt area. The info panel is meant to surface “hidden” functionality and show useful hints/values.
- You don’t need to document absolutely everything your state can do in the info panel. Only show the commonly useful data/hints.
- The info panel is not meant to update its contents based on what is under the mouse pointer. It is for “always useful to know” tips/hints/hotkeys. It occupies a relatively large area so if it “animated” based on mouse movements it would be very distracting/annoying.
- Put indicators for the current “modes” at the top of the stack. For example, if a brush tools has a current “mode” (brush, smooth, erase) and a “space” (world, local, screen), those should be at the top.
- For a value that is numeric, or a value that represents a choice between a small (fewer than 10) number of alternatives, try to add a “graph” row below the “plain” row to also display the information graphically. Remember that you have to update the both the plain row and the graph row when the value changes.
- If there’s a key that cycles between modes, set that as the hotkey for the row showing the current mode: `"B"`. If there is a key to cycle forward and a key to cycle backwards, show them as alternatives: `"B / Shift + B"`. If there are separate keys for each mode, see if they can fit as alternatives: `"Q / R / T"`. If you can’t fit all the keys, consider not showing the keys for each mode, or showing separate key/hint rows for each mode.
- Try to sort the rows so hints with hotkeys come before hints without hotkeys. Intermixing rows with and without hotkeys tends to look messy.
- Key “ranges” are good for keeping the key column narrow. Normally, you would use them for keys with an obvious sequencing, such as `"1-9"`, or `"F5 - F8"`.
- Don’t include hints for actions that are common across all tools (for example, the modifier keys to add/remove/toggle selection, or `⌃ Ctrl` + `A` to select all).

---
