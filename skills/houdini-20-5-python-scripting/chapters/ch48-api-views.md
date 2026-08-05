# Views

# hou.AdvancedDrawable

_Kind: unknown_



[hou](index.html)

# hou.AdvancedDrawable class

The base class for advanced drawables.

|  |  |
| --- | --- |
| Inheritance | - [hou.Drawable](Drawable.html)  - **hou.AdvancedDrawable**   - [hou.GeometryDrawable](GeometryDrawable.html)   - [hou.GeometryDrawableGroup](GeometryDrawableGroup.html)   - [hou.TextDrawable](TextDrawable.html) |

This base class provides a common interface for drawables such as [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") and [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport.").
These are advanced drawables used by [custom python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for drawing text and guide geometries in the
viewport and, to convey visual information from the state to the user.

## Methods 

`setParams(params)`

Sets the parameters of the drawable. The settings will take effect in the viewport the next time
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw) is called.

`params`

A dictionary of parameters for setting the drawable options. Each drawable type uses a specific
set of parameters, detailed information can be found in the drawable derived class params documentation
such as [GeometryDrawable](GeometryDrawable.html#__init__) and [TextDrawable](TextDrawable.html#__init__).

The following are parameters common to all `hou.AdvancedDrawable` types:

|  |  |  |
| --- | --- | --- |
| `color1` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the main color of a drawable. This color is multiplied by the overlay stencil colors at the time of compositing. The default value is hou.Vector4(1, 1, 1, 1).  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), `color1` is the default foreground color for drawing the text. |
| `color2` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value for setting the glow color around the drawable generated matte. Defaults to hou.Vector4(0, 0, 0, 0.25).  For instance, `color2` can be used for drawing a glow around the generated matte for a face or point [drawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries."). |
| `fade_factor` | double | Value used as the occlusion factor of the overlay in areas occluded by the existing geometry as determined by the depth buffer. A fade factor of 1.0 means no distinction must be made and a value of 0.0 completely hides occluded parts. Defaults to 0. |
| `glow_width` | int | Sets the glow width value. For instance, this changes the glow width of line segments or text. Defaults to 0. |
| `highlight_mode` | [hou.drawableHighlightMode](drawableHighlightMode.html " Enumeration used with  to specify the highlight mode of a drawable matte. ") | Sets the mode for highlighting the generated matte of the drawable. Defaults to [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |
| `translate` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Position of the geometry in 3D space.  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), it’s the position of the text to display in viewport coordinates.  Defaults to hou.Vector3(0, 0, 0). |
| `rotation` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Rotation vector in degrees. Defaults to hou.Vector3(0, 0, 0). |
| `scale` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Scaling vector. Defaults to hou.Vector3(1, 1, 1). |
| `screen_space` | Sequence of doubles or ints | Assigns a 2D window to the viewport, in viewport coordinates, for drawing a geometry. The sequence defines the location and size of the window, and must contain the following values:   - X position (defaults to 0) - Y position (defaults to 0) - Width (defaults to 0) - Height (defaults to 0) - X margin (defaults to 0) - Y margin (defaults to 0) |
| `use_cd` | Bool | Specifies if the drawable should use the `Cd` attribute of the attached geometry (if any). If an `Alpha` attribute exists, the drawable will use it as well. Defaults to True. |
| `use_uv` | Bool | Specifies if the drawable should use the `Uv` attribute of the attached geometry (if any). Defaults to True. |

Sets the parameters of the drawable.

`draw(handle, params=None)`

Method implemented by leaf classes to support the drawing of elements in a viewport. This method should normally
be called from the python state [onDraw](../python_states.html#lifecycle) or
[onDrawInterrupt](../python_states.html#lifecycle) event to render the drawable in the current viewport.

`handle`

This is an opaque value created by Houdini to render the drawable. This `handle` value is passed
to the python state `onDraw` callback by Houdini and should be passed directly to the drawable object’s draw
method.

`params`

An optional dictionary of parameters for setting the drawable parameters. These are the same parameters
[hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) is using.

Method implemented by leaf classes to support the drawing of elements in a viewport.

## Methods from [hou.Drawable](Drawable.html) 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

|  |  |
| --- | --- |
| See also | - [hou.GeometryDrawable](GeometryDrawable.html) - [hou.GeometryDrawableGroup](GeometryDrawableGroup.html) - [hou.SimpleDrawable](SimpleDrawable.html) - [hou.TextDrawable](TextDrawable.html) |

---

# hou.ConstructionPlane

_Kind: unknown_



[hou](index.html)

# hou.ConstructionPlane class

The grid (a.k.a. construction plane) in the scene viewer pane tab.

## Methods 

`sceneViewer()` → [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.")

Return the scene viewer containing this plane.

Return the scene viewer containing this plane.

`isVisible()` → `bool`

Return whether the grid is visible in the viewer.

Return whether the grid is visible in the viewer.

`setIsVisible(on)`

Make this grid visible or invisible in the viewer.

Make this grid visible or invisible in the viewer.

`transform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Return the transformation matrix for this plane.

When the transformation matrix is the identity matrix, the plane’s
bottom-left corner is at the origin and it sits in the XY plane. In this
orientation, increasing the number of cells in x or the size of a cell in x
grows the plane outward from the origin along the x-axis. Similarly,
increasing the number of cells or size of a cell in y grows the plane along
the y-axis.

Note that the transformation matrix does not contain any scale information.
Use the [cellSize](ConstructionPlane.html#cellSize) and
[numberOfCells](ConstructionPlane.html#numberOfCells) methods to get the
size of the plane.

The following function will return the position of the center of the plane:

```
def origin(construction_plane):
    return hou.Vector3(0, 0, 0) * construction_plane.transform()
```

The following function will return the normal of the plane:

```
def normal(construction_plane):
    return hou.Vector3(0, 0, 1) * construction_plane.transform().inverted().transposed()
```

Return the transformation matrix for this plane.

`setTransform(matrix)`

Set the transformation matrix for this plane to a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

This matrix is used to translate and rotate the plane. See the
[transform](ConstructionPlane.html#transform) method for more information.

Note that scale information inside the transformation matrix is ignored.
Use the [setCellSize](ConstructionPlane.html#setCellSize) and
[setNumberOfCells](ConstructionPlane.html#setNumberOfCells) methods to
adjust the size of the plane.

The following function will change the position of the center of the plane:

```
def set_origin(construction_plane, new_origin):
    translation = hou.hmath.buildTranslate(hou.Vector3(new_origin) - origin(construction_plane))
    construction_plane.setTransform(construction_plane.transform() * translation)

def origin(construction_plane):
    return hou.Vector3(0, 0, 0) * construction_plane.transform()
```

The following function will change the normal of the plane:

```
def set_normal(construction_plane, normal_vector):
    existing_rotation = hou.Matrix4(construction_plane.transform().extractRotationMatrix3())
    rotation = existing_rotation * normal(construction_plane).matrixToRotateTo(normal_vector)
    translation = hou.hmath.buildTranslate(origin(construction_plane))
    construction_plane.setTransform(rotation * translation)

def normal(construction_plane):
    return hou.Vector3(0, 0, 1) * construction_plane.transform().inverted().transposed()

def origin(construction_plane):
    return hou.Vector3(0, 0, 0) * construction_plane.transform()
```

Set the transformation matrix for this plane to a hou.Matrix4.

`cellSize()` → `tuple` of `float`

Return the x and y sizes (width and height) of one cell in the grid of
cells. The return value is a tuple of two floats.

Return the x and y sizes (width and height) of one cell in the grid of
cells.

`setCellSize(size)`

Change the x and y sizes (width and height) of each cell in the grid of
cells. `size` is a sequence of two floats.

Changing the size of each cell will change the total size of the grid.

Change the x and y sizes (width and height) of each cell in the grid of
cells.

`numberOfCells()` → `tuple` of `int`

Return the number of cells in the x and y directions of the grid.
In other words, return the number of columns and rows.

Return the number of cells in the x and y directions of the grid.

`setNumberOfCells(number)`

Change the number of cells in the x and y directions of the grid.
`number` is a sequence of two integers.

Changing the number of cells will not change the size of each cell, so
it will change the size of the grid.

Change the number of cells in the x and y directions of the grid.

`numberOfCellsPerRulerLine()` → `tuple` of `int`

Return the number of cells in the x and y directions between ruler lines.
Ruler lines are darker than the normal lines drawn between grid cells.

Return the number of cells in the x and y directions between ruler lines.

`setNumberOfCellsPerRulerLine(number)`

Set the number of cells in the x and y directions between ruler lines.
`number` is a sequence of two integers.

For example if `number` is `(1, 1)`, Houdini will draw ruler lines
between every cell in the grid.

To turn off ruler lines entirely, call this method with values greater
than or equal to the number of cells in the grid.

Set the number of cells in the x and y directions between ruler lines.

---

# hou.ContextViewer

_Kind: unknown_



[hou](index.html)

# hou.ContextViewer class

A class representing a context viewer pane tab.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - [hou.PathBasedPaneTab](PathBasedPaneTab.html)  - **hou.ContextViewer** |

## Methods 

`compositorViewer()` → [hou.CompositorViewer](CompositorViewer.html "Minimal class representing a compositing view pane.")

Returns a CompositorViewer if the ContextViewer is displaying a compositor
viewer. If not, returns `None`.

Returns a CompositorViewer if the ContextViewer is displaying a compositor
viewer.

`sceneViewer()` → [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.")

Returns a SceneViewer if the ContextViewer is displaying a scene
viewer. If not, returns None.

Returns a SceneViewer if the ContextViewer is displaying a scene
viewer.

`findViewport(viewport_name)` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

Returns a GeometryViewport with the given `viewport_name` if the
ContextViewer is displaying a scene viewer. If not, returns None.

Returns a GeometryViewport with the given viewport\_name if the
ContextViewer is displaying a scene viewer.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

## Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html) 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

---

# hou.Drawable

_Kind: unknown_



[hou](index.html)

# hou.Drawable class

The base class for drawables.

|  |  |
| --- | --- |
| On this page | - [Tips and notes](#tips-and-notes) - [Methods](#methods) |
| Inheritance | - **hou.Drawable**   - [hou.AdvancedDrawable](AdvancedDrawable.html)   - [hou.SimpleDrawable](SimpleDrawable.html) |

This class provides a common interface to all drawable classes.

## Tips and notes 

- Houdini supports various drawables such as [hou.SimpleDrawable](SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry)."), [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") and [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport.").
- [hou.SimpleDrawable](SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).") and [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") represent extra geometry to draw in the viewer alongside user content (for example, as guide geometry).
- [hou.SimpleDrawable](SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).") is the most basic Houdini drawable class, it is easy to use as you just need to attach a
  geometry, enable it and Houdini will take care of drawing the geometry.
- [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries."), [hou.GadgetDrawable](GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") and [hou.GeometryDrawableGroup](GeometryDrawableGroup.html "A container of hou.GeometryDrawable objects.") also draw guide geometries but provide an API with advanced drawing capabilities.
- [hou.GadgetDrawable](GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") is similar to [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") but also allows you to identify located and picked geometries.
- [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport.") draws text in the viewport.
- Drawables are mostly used with [custom python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer."), you will generally store a reference to
  drawable objects on the [state implementation object](../python_states.html#impl).
- When you create a drawable object, it is hidden. You need to call `show(True)` for the attached element
  to appear. [hou.SimpleDrawable](SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).") requires an extra call to [hou.SimpleDrawable.enable](SimpleDrawable.html#enable) for the geometry to appear.
- The drawable element will appear in the viewer until the drawable object is hidden or deleted. If there are no references to the object, Python will
  automatically delete it during garbage collection, and the attached element will disappear. So, you need to make sure to keep a live reference to the
  object as long as you want it to appear.

## Methods 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

|  |  |
| --- | --- |
| See also | - [hou.AdvancedDrawable](AdvancedDrawable.html) - [hou.GadgetDrawable](GadgetDrawable.html) - [hou.GeometryDrawable](GeometryDrawable.html) - [hou.GeometryDrawableGroup](GeometryDrawableGroup.html) - [hou.SimpleDrawable](SimpleDrawable.html) - [hou.TextDrawable](TextDrawable.html) |

---

# hou.FlipbookSettings

_Kind: unknown_



[hou](index.html)

# hou.FlipbookSettings class

A collection of options for the viewport flipbook dialog.

The viewport flipbook has a set of options beyond the Display Options provided
by the viewport itself. This object contains all these settings.

- Use [hou.SceneViewer.flipbookSettings](SceneViewer.html#flipbookSettings) to get this object representing the current flipbook settings for the viewer. Changing the options on this object changes the settings for future interactive flipbooks generated from the viewer.
- You can also pass the settings object directly to [hou.SceneViewer.flipbook](SceneViewer.html#flipbook) to generate a flipbook using the current settings.
- To generate a flipbook using custom settings, first use [hou.SceneViewer.flipbookSettings](SceneViewer.html#flipbookSettings) to get the current settings, and call [hou.FlipbookSettings.stash](FlipbookSettings.html#stash) to create a copy (so changing the options won’t affect the viewer’s interactive options). Then modify the settings and pass the object to [hou.SceneViewer.flipbook](SceneViewer.html#flipbook).

  ```
  # Copy the viewer's current flipbook settings
  flipbook_options = scene.flipbookSettings().stash()

  # Change the settings however you need
  # (for example, set the frame range and output filename)
  flipbook_options.frameRange( (frame, frame) )
  flipbook_options.output(filename)

  # Generate the flipbook using the modified settings
  scene.flipbook(scene.curViewport(), flip_options)
  ```

## Methods 

## Copying 

`stash()` → `hou.FlipbookSettings`

Return a new copy of this FlipbookSettings object. Changes to this new
object will not update the flipbook dialog, but can be passed to
`hou.SceneViewer.flipbook()` as the settings to use.

Return a new copy of this FlipbookSettings object.

`copy(from_settings)`

Copy all settings in `from_settings` into this object.

Copy all settings in from\_settings into this object.

## File settings 

`outputToMPlay(out_mplay)`

Send images to an interactive MPlay sesion.

Send images to an interactive MPlay sesion.

`outputToMPlay()` → `bool`

Query if images are being sent to an interactive MPlay sesion.

Query if images are being sent to an interactive MPlay sesion.

`output(out_name)`

Set the filename sequence to render directly to files (for example, `"flip$F4.png"`). This can be used in conjunction with `outputToMPlay` to render simulataneously to MPlay and a file sequence.

Set the filename sequence to render directly to files (for example, "flip$F4.png").

`output()` → `str`

The current output destination for flipbooking.

The current output destination for flipbooking.

`audioFilename()` → `str`

Set the pathname of the audio file to use in the flipbook.

Set the pathname of the audio file to use in the flipbook.

`audioFilename(audio_file)`

The current audio file used by the flipbook.

The current audio file used by the flipbook.

## Resolution settings 

`useResolution(use_res)`

When on, use the resolution defined in the flipbook dialog for output
images. This can be further scaled by the `outputZoom`. When off, the
current size of the viewport is used.

When on, use the resolution defined in the flipbook dialog for output
images.

`useResolution()` → `bool`

Query if the resolution is defined by the flipbook dialog (`True`) or
by the current size of the viewport (`False`).

Query if the resolution is defined by the flipbook dialog (True) or
by the current size of the viewport (False).

`resolution(image_resolution)`

Set the resolution of images to render. `image_resolution` must be a tuple
of 2 ints, width and height, and each must be greater than one.

Set the resolution of images to render.

`resolution()` → tuple of `int`

Returns a 2-tuple of ints representing the width and height of the
flipbook dialog image output resolution. This is not used unless
`useResolution` is enabled.

Returns a 2-tuple of ints representing the width and height of the
flipbook dialog image output resolution.

`useSheetSize(use)`

When on, multiple frames are arranged in a grid to form the output image.
Use `sheetSize` to set or query the grid arrangement.

When on, multiple frames are arranged in a grid to form the output image.

`useSheetSize()` → `bool`

Query if the viewport captures will be arranged into a sheet (`True`) or
each frame will produce a different flipbook image (`False`).

Query if the viewport captures will be arranged into a sheet (True) or
each frame will produce a different flipbook image (False).

`sheetSize(sheet_size)`

Set the grid arrangement of frames in the output image, when the flipbook
is set to use the sheet size. `sheet_size` must be a tuple of 2 integers,
columns and rows, and each must be greater than zero.

Set the grid arrangement of frames in the output image, when the flipbook
is set to use the sheet size.

`sheetSize()` → tuple of `int`

Returns a 2-tuple of ints representing the number of columns and rows of
frames in each output image. This is not used unless `useSheetSize` is
enabled.

Returns a 2-tuple of ints representing the number of columns and rows of
frames in each output image.

`cropOutMaskOverlay(crop_mask)`

When enabled, the camera area is cropped out. This is only needed if the
viewport resolution doesn’t match the aspect ratio of the camera.

When enabled, the camera area is cropped out.

`cropOutMaskOverlay()` → `bool`

Query if the resulting image will be cropped to the camera area.

Query if the resulting image will be cropped to the camera area.

## Frame settings 

`frameRange(range)`

Set the frame range of the flipbook. `range` is a tuple of 2 ints containing
the start and end frame.

Set the frame range of the flipbook.

`frameRange()` → tuple of `double`

The current frame range of the flipbook, as a tuple of 2 ints (start, end).

The current frame range of the flipbook, as a tuple of 2 ints (start, end).

`frameIncrement(increment)`

Set the frame increment of the flipbook (normally 1.0).

Set the frame increment of the flipbook (normally 1.0).

`frameIncrement()` → `double`

The current frame increment of the flipbook.

The current frame increment of the flipbook.

`appendFramesToCurrent(enable)`

When enabled, new frames are appended to the existing flipbook instead of
overwriting the image with the corresponding frame.

When enabled, new frames are appended to the existing flipbook instead of
overwriting the image with the corresponding frame.

`appendFramesToCurrent()` → `bool`

The current state of the flipbook append mode, either Append (True) or
Overwrite (False).

The current state of the flipbook append mode, either Append (True) or
Overwrite (False).

`scopeChannelKeyframesOnly(enable)`

When enabled, only frames with scoped keyframes are rendered.

When enabled, only frames with scoped keyframes are rendered.

`scopeChannelKeyframesOnly()` → `bool`

The current state of scoped keyframe mode.

The current state of scoped keyframe mode.

`audioFrameStart(start)`

Set the start frame for the audio file. Together with `audioTimeOffset`,
this is used to synchronize the images with the audio. `audioTimeOffset`
seconds will be synchronized with `audioFrameStart` frames.

Set the start frame for the audio file.

`audioFrameStart()` → `double`

The frame where the audio will be playing `audioTimeOffset` seconds.

The frame where the audio will be playing audioTimeOffset seconds.

`audioTimeOffset(time)`

Sets the time offset of the audio file. Together with `audioFrameStart`
this is used to synchronize the images with the audio. `audioTimeOffset`
seconds will be synchronized with `audioFrameStart` frames.

Sets the time offset of the audio file.

`audioTimeOffset()` → `double`

The audio time that will be playing at `audioFrameStart` frames.

The audio time that will be playing at audioFrameStart frames.

`leaveFrameAtEnd(end)`

When enabled, the playbar frame is left at the last frame rendered by the flipbook. When disabled, the frame the playbar was on prior to the flipbook is restored.

When enabled, the playbar frame is left at the last frame rendered by the flipbook.

`leaveFrameAtEnd()` → `bool`

Query if the playbar frame is being left at the last frame (True) or restored to the previous frame (False).

Query if the playbar frame is being left at the last frame (True) or restored to the previous frame (False).

`fromAudioPanel(fromaudiopanel)`

Set the flipbook setting to use the audio settings from the Audio Panel.
This overrides audioTimeOffset, audioFrameStart and audioFile.

Set the flipbook setting to use the audio settings from the Audio Panel.

`fromAudioPanel()` → `bool`

When enabled, the flipbook gets it’s audio settings from the Audio Panel.

When enabled, the flipbook gets it’s audio settings from the Audio Panel.

## Visibility settings 

`visibleObjects(visible)`

Set the visibility list for objects. Only those objects matching the
list will be rendererd. Wildcards are accepted (eg. “/obj/geo\*”).

Set the visibility list for objects.

`visibleObjects()` → `str`

The current visibility list for objects to be rendered.

The current visibility list for objects to be rendered.

`visibleTypes(flipbookObjectType)`

Filter visible objects by their object type.

Visible

Show all visible object types as set in the **Visibility** menu.

GeoOnly

Show only geometry objects.

GeoExcluded

Show all visible object types except geometry objects.

AllObject

Show all object types, ignoring the visible object types in the **Visibility** menu.

Filter visible objects by their object type.

`visibleTypes()` → `hou.flipbookObjectType`

The current visible object types.

The current visible object types.

## Look settings 

`beautyPassOnly(enable)`

Allows everything in the viewport to be rendered (False), or just the
user geometry (True). When the beauty pass is rendered, a 16b linear
image is produced without any handles, grids, guides, and decorations.
Otherwise, ab 8b, 2.2 gamma image is produced of the entire contents of
the viewport.

Allows everything in the viewport to be rendered (False), or just the
user geometry (True).

`beautyPassOnly()` → `bool`

The current state of the beauty pass render flag.

The current state of the beauty pass render flag.

`renderAllViewports(all_views)`

Render all visible viewports (True), or only the currently selected one.

Render all visible viewports (True), or only the currently selected one.

`renderAllViewports()` → `bool`

Render all visible viewports (True), or only the currently selected one.

Render all visible viewports (True), or only the currently selected one.

`backgroundImage(image_file)`

Set the pathname of the background image or images.

Set the pathname of the background image or images.

`backgroundImage()` → `str`

The pathname of the background image or images.

The pathname of the background image or images.

`overrideGamma(override)`

When true, explicitly apply a gamma of `gamma` to the resulting images.
This is normally not needed since the gamma can be specified in the
viewport.

When true, explicitly apply a gamma of gamma to the resulting images.

`overrideGamma()` → `bool`

The current state of the gamma override.

The current state of the gamma override.

`gamma(gamma)`

The gamma value to be applied to the resulting flipbook images, if
`overrideGamma` is True.

The gamma value to be applied to the resulting flipbook images, if
overrideGamma is True.

`gamma()` → `double`

The current gamma value.

The current gamma value.

`overrideLUT(override)`

When true, explicitly apply a LUT (lookup table) to the resulting images.
This is normally not needed since the LUT can be specified in the viewport.

When true, explicitly apply a LUT (lookup table) to the resulting images.

`overrideLUT()` → `bool`

The current state of the LUT override.

The current state of the LUT override.

`LUT(lut_file)`

Sets the filename of the LUT applied to the resulting images, if
`overrideLUT` is enabled.

Sets the filename of the LUT applied to the resulting images, if
overrideLUT is enabled.

`LUT()` → `str`

The current LUT used for flipbooking.

The current LUT used for flipbooking.

`setUseFrameTimeLimit(limit)`

Enable the frame time limit for progressive renderers in LOPs.

Enable the frame time limit for progressive renderers in LOPs.

`useFrameTimeLimit()` → `bool`

The frame time limit for progressive renderers in LOPs.

The frame time limit for progressive renderers in LOPs.

`setFrameTimeLimit(t)`

Set the frame time limit for progressive renderers in LOPs, in seconds. Once this is exceeeded the flipbook will advance to the next frame.

Set the frame time limit for progressive renderers in LOPs, in seconds.

`frameTimeLimit()` → `double`

The frame time limit for progressive renderers in LOPs, in seconds. Once this is exceeeded the flipbook will advance to the next frame.

The frame time limit for progressive renderers in LOPs, in seconds.

`setUseFrameProgressLimit(limit)`

Enable the frame progress limit for progressive renderers in LOPs.

Enable the frame progress limit for progressive renderers in LOPs.

`useFrameProgressLimit()` → `bool`

The frame progress limit for progressive renderers in LOPs.

The frame progress limit for progressive renderers in LOPs.

`setFrameProgessLimit(t)`

Specify the frame progress limit for progressive renderers in LOPs, in percent. Once this is exceeeded the flipbook will advance to the next frame.

Specify the frame progress limit for progressive renderers in LOPs, in percent.

`frameProgressLimit()` → `double`

The frame progress limit for progressive renderers in LOPs, in percent. Once this is exceeeded the flipbook will advance to the next frame.

The frame progress limit for progressive renderers in LOPs, in percent.

`antialias(flipbookAntialias)`

Sets the antialiasing level of the flipbook:

- `hou.flipbookAntialias.UseViewportSetting`: Use the current viewport setting.
- `hou.flipbookAntialias.Off`: No antialiasing.
- `hou.flipbookAntialias.Fast`: Minimal 2-sample antialiasing.
- `hou.flipbookAntialias.Good`: 4-sample antialiasing.
- `hou.flipbookAntialias.HighQuality`: 8-sample antialiasing.

Sets the antialiasing level of the flipbook:

`antialias()` → `hou.flipbookAntialias`

Query the current flipbook antialiasing setting:

- `hou.flipbookAntialias.UseViewportSetting`: Use the current viewport setting.
- `hou.flipbookAntialias.Off`: No antialiasing.
- `hou.flipbookAntialias.Fast`: Minimal 2-sample antialiasing.
- `hou.flipbookAntialias.Good`: 4-sample antialiasing.
- `hou.flipbookAntialias.HighQuality`: 8-sample antialiasing.

Query the current flipbook antialiasing setting:

## MPlay settings 

`sessionLabel(label)`

Sets the session label when flipbooking to MPlay. This can be used to
route flipbooks to different MPlay sessions. Flipbooks with the same
label will go to the same MPlay flipbook session.

Sets the session label when flipbooking to MPlay.

`sessionLabel()` → `str`

The current flipbook session label.

The current flipbook session label.

`blockEditing(enable)`

When enabled, block editing mode is enabled in MPlay. This allows the
frames to be moved in MPlay and any changes exported back to Houdini.
`scopChannelKeyframesOnly` must be enabled as well.

When enabled, block editing mode is enabled in MPlay.

`blockEditing()` → `bool`

The current state of block editing mode.

The current state of block editing mode.

## Simulation settings 

`initializeSimulations(enable)`

When enabled, all simulations are re-initialized when the flipbook begins.

When enabled, all simulations are re-initialized when the flipbook begins.

`initializeSimulations()` → `bool`

The current state of simulation initialization. `True` indicates that
simulations will be reset, and `False` indicates that any cached results
will be used.

The current state of simulation initialization.

## Motion blur settings 

`useMotionBlur(enable)`

Turn on motion blur. Motion blur blends multiple subframes together to
produce the blurring effect. Flipbook generation will be slower because
of this.

Turn on motion blur.

`useMotionBlur()` → `bool`

Query if motion blur is enabled.

Query if motion blur is enabled.

`motionBlurSegments(frames)`

Set the number of subframes to be used when doing motion blur. More
subframes produces better results, but with additional rendering time.

Set the number of subframes to be used when doing motion blur.

`motionBlurSegments()` → `int`

Query the number of subframes currently used for motion blur.

Query the number of subframes currently used for motion blur.

`motionBlurFrameRange(flipbookMotionBlurBias)`

Set how the motion blur subframe window is chosen:

- `hou.flipbookMotionBlurBias.Centered`: Subframe range is centered around the currently rendering frame.
- `hou.flipbookMotionBlurBias.Forward`: Subframe range starts at the currently rendering frame.
- `hou.flipbookMotionBlurBias.Previous`: Subframe range ends at the currently rendering frame.

Set how the motion blur subframe window is chosen:

`motionBlurFrameRange()` → `hou.flipbookMotionBlurBias`

Query the subframe range for motion blur:

- `hou.flipbookMotionBlurBias.Centered`: Subframe range is centered around the currently rendering frame.
- `hou.flipbookMotionBlurBias.Forward`: Subframe range starts at the currently rendering frame.
- `hou.flipbookMotionBlurBias.Previous`: Subframe range ends at the currently rendering frame.

Query the subframe range for motion blur:

## Camera settings 

`shutterFromCamera(use_camera)`

Set if the shutter is source from the camera (`True`) or from the `shutter`
setting in the flipbook dialog (`False`).

Set if the shutter is source from the camera (True) or from the shutter
setting in the flipbook dialog (False).

`shutterFromCamera()` → `bool`

Query if the shutter is sourced from the camera or the flipbook dialog.

Query if the shutter is sourced from the camera or the flipbook dialog.

`shutter(frame_fraction)`

Set the value of the camera shutter for motion blur. 1.0 represents a
shutter of a full frame.

Set the value of the camera shutter for motion blur.

`shutter()` → `double`

Query the current camera shutter for motion blur.

Query the current camera shutter for motion blur.

`useDepthOfField(enable)`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`useDepthOfField()` → `bool`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`depthOfFieldFromCamera(use_camera)`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`depthOfFieldFromCamera()` → `bool`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`depthOfFieldQuality(num_images)`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`depthOfFieldQuality()` → `double`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`focusDistance(distance)`

Obsolete. Uses the setting on the camera.

Obsolete.

`focusDistance()` → `double`

Obsolete. Uses the setting on the camera.

Obsolete.

`aperture(aperture)`

Obsolete. Uses the setting on the camera.

Obsolete.

`aperture()` → `double`

Obsolete. Uses the setting on the camera.

Obsolete.

`fStop(f_stop)`

Obsolete. Uses the setting on the camera.

Obsolete.

`fStop()` → `double`

Obsolete. Use the DOF settings in `hou.GeometryViewportSettings`.

Obsolete.

`outputZoom(zoom)`

Set the output zoom level. Valid settings are 100, 75, 50, and 25.

Set the output zoom level.

`outputZoom()` → `int`

Query the output zoom level. Valid settings are 100, 75, 50, and 25.

Query the output zoom level.

---

# hou.GadgetContext

_Kind: unknown_



[hou](index.html)

# hou.GadgetContext class

The base class for a viewer resource gadget context.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods) |
| Inheritance | - **hou.GadgetContext**   - [hou.ViewerHandleContext](ViewerHandleContext.html)   - [hou.ViewerStateContext](ViewerStateContext.html) |

## Overview 

`hou.GadgetContext` provides a common interface to viewer resources such as
[Python viewer handles](../python_handles.html "Viewer handles are custom handles for changing parameters interactively.") and [Python viewer states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer."). It holds
relevant information about the [gadget drawables](GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") bound to the viewer resource
currently running in the viewport.

## Methods 

`gadget()` → `string`

Returns the name of the active gadget drawable. A gadget is active when it is picked or when the
mouse moves over the gadget geometry (located).

Returns the name of the active gadget drawable.

`gadgetLabel()` → `string`

The active gadget label name.

The active gadget label name.

`component1()` → `int`

A component id of the active gadget geometry. The id refers to either a polygon, a polygon vertex
or the start point of a line geometry. Returns -1 if no gadget is active.

A component id of the active gadget geometry.

`component2()` → `int`

A component id of the active gadget geometry. The returned id typically identifies the end point
of a line geometry. Returns -1 if no line geometry is picked or located or no gadget is active.

A component id of the active gadget geometry.

`isDrawing()` → `bool`

Returns True if the handle is in a drawing state which means no gadget is being picked or located.

Returns True if the handle is in a drawing state which means no gadget is being picked or located.

`isPicking()` → `bool`

Returns True if any gadget is being picked.

Returns True if any gadget is being picked.

`isLocating()` → `bool`

Returns True if any gadget is being located.

Returns True if any gadget is being located.

`isLocated(gadget_name)` → `bool`

Returns True if a given gadget is located.

`gadget_name`

Name of the gadget to test.

Returns True if a given gadget is located.

`isPicked(gadget_name)` → `bool`

Returns True if a given gadget is picked.

`gadget_name`

Name of the gadget to test.

Returns True if a given gadget is picked.

|  |  |
| --- | --- |
| See also | - [hou.ViewerStateContext](ViewerStateContext.html) - [hou.ViewerHandleContext](ViewerHandleContext.html) |

---

# hou.GadgetDrawable

_Kind: unknown_



[hou](index.html)

# hou.GadgetDrawable class

Represents a geometry drawable with picking and locating capabilities.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - - [Methods from [hou.Drawable](Drawable.html)](#methods-from-hou-drawable)   - [Methods from [hou.AdvancedDrawable](AdvancedDrawable.html)](#methods-from-hou-advanceddrawable)   - [Methods from [hou.GeometryDrawable](GeometryDrawable.html)](#methods-from-hou-geometrydrawable) |
| Inheritance | - [hou.Drawable](Drawable.html)  - [hou.AdvancedDrawable](AdvancedDrawable.html)  - [hou.GeometryDrawable](GeometryDrawable.html)  - **hou.GadgetDrawable** |

## Overview 

A gadget is a specialized geometry drawable with support for picking and locating its underlying geometry.
With gadget drawables you can specify a color to highlight the underlying geometry when the
gadget is picked (`pick_color`) or when the mouse is over the gadget (`locate_color`). You can of course
specify a drawing color (`draw_color`) which Houdini uses to draw the gadget when it’s neither picked or located.

Gadgets are used, for instance, as graphical components to provide the picking and locating functionality
for manipulating a [Python handle](../handle_gadgets.html "How to render a Viewer Handle in the viewport with gadget drawables."). This saves the python handle creator from writing code to implement this
complex functionality. Gadgets can also be used to support picking and locating in [Python states](../state_guides.html#gadgets) as well.

Houdini takes care of managing the creation of this type of object, you do not create gadgets yourself.

**List of parameters specific to gadget drawables**

| Parameter | Type | Description |
| --- | --- | --- |
| `draw_color` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the main color of a gadget drawable. This color is used when Houdini draws the gadget geometry in normal draw mode. |
| `pick_color` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the gadget pick color. Houdini uses this color to draw the underlying geometry when the gadget is picked. |
| `locate_color` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the gadget locate color. Houdini uses this color to draw the underlying geometry when the gadget is located. |

**Default values per gadget type**

The table below lists the gadget parameters default values for a given usage context. The color parameters
are set with the specific color from the current viewport color scheme, see [hou.GeometryViewportSettings.colorFromName](GeometryViewportSettings.html#colorFromName)
for details.

[hou.drawableGeometryType.Face](drawableGeometryType.html#Face)

| Parameter | Value | Context |
| --- | --- | --- |
| `draw_color` | `Guide1Color` | State |
|  | `HandleColor` | Handle |
| `pick_color` | `SelectedPrimColor` | State |
|  | `PickedHandleColor` | Handle |
| `locate_color` | `PrimLocateColor` with alpha `PrimLocateAlpha` | State |
|  | `HandleLocateColor` with alpha `HandleLocateAlpha` | Handle |
| `locate_highlight` | [hou.drawableHighlightMode.MatteOverGlow](drawableHighlightMode.html#MatteOverGlow) if located. | Handle |
| `locate_glow` | 3.0 | Handle |
| `fade_factor` | 0.8 |
| `highlight_mode` | [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |

[hou.drawableGeometryType.Line](drawableGeometryType.html#Line)

| Parameter | Value | Context |
| --- | --- | --- |
| `draw_color` | `HandleColor` |
| `pick_color` | `PickedHandleColor` |
| `locate_color` | `HandleLocateColor` with alpha `HandleLocateAlpha` |
| `locate_highlight` | [hou.drawableHighlightMode.MatteOverGlow](drawableHighlightMode.html#MatteOverGlow) if located. |
| `locate_glow` | 3.0 |
| `fade_factor` | 0.8 |
| `highlight_mode` | [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |

[hou.drawableGeometryType.Point](drawableGeometryType.html#Point)

| Parameter | Value | Context |
| --- | --- | --- |
| `draw_color` | `PointColor` | State |
|  | `HandleColor` | Handle |
| `pick_color` | `SelectedPointColor` | State |
|  | `PickedHandleColor` | Handle |
| `locate_color` | `PointLocateColor` with alpha `PointLocateAlpha` | State |
|  | `HandleLocateColor` with alpha `HandleLocateAlpha` | Handle |
| `locate_highlight` | [hou.drawableHighlightMode.MatteOverGlow](drawableHighlightMode.html#MatteOverGlow) if located. |
| `locate_glow` | 3.0 |
| `fade_factor` | 0.2 |
| `highlight_mode` | [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |

## 

## Methods from [hou.Drawable](Drawable.html) 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

## Methods from [hou.AdvancedDrawable](AdvancedDrawable.html) 

`setParams(params)`

Sets the parameters of the drawable. The settings will take effect in the viewport the next time
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw) is called.

`params`

A dictionary of parameters for setting the drawable options. Each drawable type uses a specific
set of parameters, detailed information can be found in the drawable derived class params documentation
such as [GeometryDrawable](GeometryDrawable.html#__init__) and [TextDrawable](TextDrawable.html#__init__).

The following are parameters common to all `hou.AdvancedDrawable` types:

|  |  |  |
| --- | --- | --- |
| `color1` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the main color of a drawable. This color is multiplied by the overlay stencil colors at the time of compositing. The default value is hou.Vector4(1, 1, 1, 1).  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), `color1` is the default foreground color for drawing the text. |
| `color2` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value for setting the glow color around the drawable generated matte. Defaults to hou.Vector4(0, 0, 0, 0.25).  For instance, `color2` can be used for drawing a glow around the generated matte for a face or point [drawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries."). |
| `fade_factor` | double | Value used as the occlusion factor of the overlay in areas occluded by the existing geometry as determined by the depth buffer. A fade factor of 1.0 means no distinction must be made and a value of 0.0 completely hides occluded parts. Defaults to 0. |
| `glow_width` | int | Sets the glow width value. For instance, this changes the glow width of line segments or text. Defaults to 0. |
| `highlight_mode` | [hou.drawableHighlightMode](drawableHighlightMode.html " Enumeration used with  to specify the highlight mode of a drawable matte. ") | Sets the mode for highlighting the generated matte of the drawable. Defaults to [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |
| `translate` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Position of the geometry in 3D space.  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), it’s the position of the text to display in viewport coordinates.  Defaults to hou.Vector3(0, 0, 0). |
| `rotation` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Rotation vector in degrees. Defaults to hou.Vector3(0, 0, 0). |
| `scale` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Scaling vector. Defaults to hou.Vector3(1, 1, 1). |
| `screen_space` | Sequence of doubles or ints | Assigns a 2D window to the viewport, in viewport coordinates, for drawing a geometry. The sequence defines the location and size of the window, and must contain the following values:   - X position (defaults to 0) - Y position (defaults to 0) - Width (defaults to 0) - Height (defaults to 0) - X margin (defaults to 0) - Y margin (defaults to 0) |
| `use_cd` | Bool | Specifies if the drawable should use the `Cd` attribute of the attached geometry (if any). If an `Alpha` attribute exists, the drawable will use it as well. Defaults to True. |
| `use_uv` | Bool | Specifies if the drawable should use the `Uv` attribute of the attached geometry (if any). Defaults to True. |

Sets the parameters of the drawable.

`draw(handle, params=None)`

Method implemented by leaf classes to support the drawing of elements in a viewport. This method should normally
be called from the python state [onDraw](../python_states.html#lifecycle) or
[onDrawInterrupt](../python_states.html#lifecycle) event to render the drawable in the current viewport.

`handle`

This is an opaque value created by Houdini to render the drawable. This `handle` value is passed
to the python state `onDraw` callback by Houdini and should be passed directly to the drawable object’s draw
method.

`params`

An optional dictionary of parameters for setting the drawable parameters. These are the same parameters
[hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) is using.

Method implemented by leaf classes to support the drawing of elements in a viewport.

## Methods from [hou.GeometryDrawable](GeometryDrawable.html) 

`__init__(scene_viewer, geo_type, name, label=None, geometry=None, params=None)`

Creates a new drawable object of a given highlight type. The new drawable is hidden by default.

`scene_viewer`

A [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") reference to the viewer the guide geometry will appear in.

`geo_type`

A [hou.drawableGeometryType](drawableGeometryType.html "Enumeration of Geometry Drawable types.") value for specifying the kind of drawable to create.

`name`

A string to identify this drawable object.

`label`

An optional string for the drawable label. Defaults to empty.

`geometry`

An optional [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing the geometry to draw.

`params`

An optional parameter dictionary for setting the drawable parameters. The parameters contained
in `params` must match the `geo_type` drawable being created or they will be ignored. These
are the same parameters you can use with [hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) and
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw).

Other common parameters are listed in [hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams).

| Common parameter | Type | Description |
| --- | --- | --- |
| `clip_plane` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") or sequence of 4 doubles | Vector representing a clip plane in world coordinates. `(a, b, c, d)` represents a plane `ax + by + cz + d = 0`, and geometry behind the plane is clipped. The default value is hou.Vector4(0, 0, 0, 0). Setting this param also enables the use of clip plane on this drawable. This can be enabled/disabled with [useClipPlane](GeometryDrawable.html#useClipPlane). |
| Line parameter | Type | Description |
| `line_width` | double | Sets the line width value. Defaults to 1.0. |
| `style` | [hou.drawableGeometryLineStyle](drawableGeometryLineStyle.html "Enumeration used with  to specify the style of lines to draw.") or sequence of 2 doubles | Sets the line style to draw: solid, dashed, or dotted. When passing in 2 doubles, the first value is the length of the dash in pixels and the second is the length of the gap between dashes in pixels. Defaults to [hou.drawableGeometryLineStyle.Plain](drawableGeometryLineStyle.html#Plain). |
| Face parameter | Type | Description |
| `backface_culling` | Bool | Enable or disable backface culling. Defaults to the current viewport Remove Backfaces display option. |
| `color_ramp_parm` | [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node and exists inside a parameter tuple.") | Sets the drawable with a color ramp object. If the ramp is enabled (i.e. `use_ramp_color`=True), the drawable hilites the geometry polygons with the ramp value settings along with a pre-existing `Cd` attribute on the geometry. Defaults to an `RGB` ramp object type.  The ramp works as a transformation on values from the `Cd`. It’s done per component, so, if your `Cd` doesn’t have the same value in all the three components, you won’t get the colors from the ramp.  The way it works is that the ramp ends up being a 1-dimensional OpenGL texture (512 pixels long). The drawable takes each component (R, G, B) of each fragment color and maps it linearly (using the `ramp_range` min and max values) into an index in (0…511) and reads off the corresponding color component from the texture and substitutes the `Cd` value with that value for that component.  If the value ends up out of min-max range, then depending on the `ramp_clamp` setting it either gets clamped to one of the two ends of the range, or is taken modulo the range interval (repeating cyclically), or is just blacked out. |
| `glyphe_scale` | double | A scale value for the face patterns. Default to 1.0. |
| `indices` | sequence of int | A list of indices representing the geometry faces to draw. All geometry faces are drawn by default. |
| `period` | double | A value for displaying faces in patterns based on the `style` option selected. Defaults to 0. |
| `style` | [hou.drawableGeometryFaceStyle](drawableGeometryFaceStyle.html "Enumeration used with  to specify the style of faces to draw.") | Sets the face style to draw. Defaults to [hou.drawableGeometryFaceStyle.Plain](drawableGeometryFaceStyle.html#Plain). |
| `ramp_clamp` | [hou.drawableRampClamp](drawableRampClamp.html "Enumeration used with  to specify how to wrap the texture generated when using a ramp color (similar to OpenGL texture settings).") | Sets the ramp clamp type for `color_ramp_parm`. Defaults to [hou.drawableRampClamp.Edge](drawableRampClamp.html#Edge). |
| `ramp_range` | [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical operations.") | Sets the minimum and maximum ramp value for `color_ramp_parm`. Defaults to hou.Vector2(-1,-1). |
| `reverse_winding` | Bool | Pick which side of a face to remove when backface culling is active. Defaults to False; |
| `use_color_ramp` | Bool | Enable the use of the color ramp if one is set on the drawable. Defaults to False. |
| Point parameter | Type | Description |
| `falloff_range` | [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical operations.") | Sets the falloff range value. Defaults to hou.Vector2(0, 0). |
| `indices` | sequence of int | A list of polygon point indices, only the points of the corresponding indices are drawn. If no indices are provided, all geometry points are drawn by default. |
| `num_rings` | int | Sets the number of rings around the point. Works with [hou.drawableGeometryPointStyle.RingsCircle](drawableGeometryPointStyle.html#RingsCircle) or [hou.drawableGeometryPointStyle.RingsSquare](drawableGeometryPointStyle.html#RingsSquare). Defaults to 0. |
| `radius` | double | Sets the point radius value. Defaults to 0.05. |
| `style` | [hou.drawableGeometryPointStyle](drawableGeometryPointStyle.html "Enumeration used with  to specify the style of points to draw.") | Sets the point style to draw. Ring styles work better when the max `falloff_range` value is > 0. Defaults to [hou.drawableGeometryPointStyle.LinearCircle](drawableGeometryPointStyle.html#LinearCircle). |
| Vector parameter | Type | Description |
| `indices` | sequence of int | A list of polygon point indices, only the vectors for the points of the corresponding indices are drawn. If no indices are provided, all vectors are drawn by default. |
| `bidirect` | Bool | Draws the vector segment with an arrow on both end. Defaults to False. |
| `length_scale` | double | Sets the length of the vector segment. Defaults to 1.0. |
| `vector_width` | int | Sets the width of the vector segment in pixel units. Defaults to 0. |
| `use_arrow` | Bool | Draws the vector segment with an arrow on one end. Defaults to False. |
| `base_fade_factor` | double | Fades the entire vector by this factor if the base point of the vector is occluded. Can be used in conjunction with `fade_factor` to achieve different levels of fading if the vector is occluded and the base of the vector is occluded, in which case the product of the two fade factors is used. Defaults to 0.25. |

Creates a new drawable object of a given highlight type.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the drawable’s geometry object. The returned geometry is `read-only`.

Returns the drawable’s geometry object.

`setGeometry(geometry)`

Sets the drawable with a new geometry. The changes will appear the next time the viewer redraws.

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

Sets the drawable with a new geometry.

`type()` → [hou.drawableGeometryType](drawableGeometryType.html "Enumeration of Geometry Drawable types.")

Returns the type of drawable as specified at creation time.

Returns the type of drawable as specified at creation time.

`useClipPlane(value)`

Enable or disable the clip plane while rendering this drawable. It is disabled by default.

`value`

`True` to enable the clip plane and `False` to disable it.

Enable or disable the clip plane while rendering this drawable.

|  |  |
| --- | --- |
| See also | - [hou.GadgetContext](GadgetContext.html) - [hou.ViewerHandleTemplate.bindGadget](ViewerHandleTemplate.html#bindGadget) - [hou.ViewerStateTemplate.bindGadget](ViewerStateTemplate.html#bindGadget) |

---

# hou.GeometryDrawable

_Kind: unknown_



[hou](index.html)

# hou.GeometryDrawable class

Advanced drawable for drawing guide geometries.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Methods from [hou.Drawable](Drawable.html)](#methods-from-hou-drawable)   - [Methods from [hou.AdvancedDrawable](AdvancedDrawable.html)](#methods-from-hou-advanceddrawable) |
| Inheritance | - [hou.Drawable](Drawable.html)  - [hou.AdvancedDrawable](AdvancedDrawable.html)  - **hou.GeometryDrawable**   - [hou.GadgetDrawable](GadgetDrawable.html) |

## Overview 

`hou.GeometryDrawable` lets you draw guide geometries like `hou.SimpleDrawable`, but offers more drawing options
with various kind of visualization effects. For instance, you can use a `hou.GeometryDrawable` object for drawing the
faces of the attached geometry, drawing points in different shapes, drawing lines or vectors. You may also use a
glow matte effect to highlight faces, lines, point radius, etc…

Like [hou.SimpleDrawable](SimpleDrawable.html "Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry)."), `hou.GeometryDrawable` uses mostly the same services for managing geometries in the
viewer without being part of the actual scene. Like [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), `hou.GeometryDrawable` is designed for
[python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") and requires the [onDraw](../python_states.html#lifecycle) handler for drawing its
attached geometry.

Note

`hou.GeometryDrawable` can only be used with polygon mesh geometries.

## Methods 

`__init__(scene_viewer, geo_type, name, label=None, geometry=None, params=None)`

Creates a new drawable object of a given highlight type. The new drawable is hidden by default.

`scene_viewer`

A [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") reference to the viewer the guide geometry will appear in.

`geo_type`

A [hou.drawableGeometryType](drawableGeometryType.html "Enumeration of Geometry Drawable types.") value for specifying the kind of drawable to create.

`name`

A string to identify this drawable object.

`label`

An optional string for the drawable label. Defaults to empty.

`geometry`

An optional [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing the geometry to draw.

`params`

An optional parameter dictionary for setting the drawable parameters. The parameters contained
in `params` must match the `geo_type` drawable being created or they will be ignored. These
are the same parameters you can use with [hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) and
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw).

Other common parameters are listed in [hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams).

| Common parameter | Type | Description |
| --- | --- | --- |
| `clip_plane` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") or sequence of 4 doubles | Vector representing a clip plane in world coordinates. `(a, b, c, d)` represents a plane `ax + by + cz + d = 0`, and geometry behind the plane is clipped. The default value is hou.Vector4(0, 0, 0, 0). Setting this param also enables the use of clip plane on this drawable. This can be enabled/disabled with [useClipPlane](GeometryDrawable.html#useClipPlane). |
| Line parameter | Type | Description |
| `line_width` | double | Sets the line width value. Defaults to 1.0. |
| `style` | [hou.drawableGeometryLineStyle](drawableGeometryLineStyle.html "Enumeration used with  to specify the style of lines to draw.") or sequence of 2 doubles | Sets the line style to draw: solid, dashed, or dotted. When passing in 2 doubles, the first value is the length of the dash in pixels and the second is the length of the gap between dashes in pixels. Defaults to [hou.drawableGeometryLineStyle.Plain](drawableGeometryLineStyle.html#Plain). |
| Face parameter | Type | Description |
| `backface_culling` | Bool | Enable or disable backface culling. Defaults to the current viewport Remove Backfaces display option. |
| `color_ramp_parm` | [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node and exists inside a parameter tuple.") | Sets the drawable with a color ramp object. If the ramp is enabled (i.e. `use_ramp_color`=True), the drawable hilites the geometry polygons with the ramp value settings along with a pre-existing `Cd` attribute on the geometry. Defaults to an `RGB` ramp object type.  The ramp works as a transformation on values from the `Cd`. It’s done per component, so, if your `Cd` doesn’t have the same value in all the three components, you won’t get the colors from the ramp.  The way it works is that the ramp ends up being a 1-dimensional OpenGL texture (512 pixels long). The drawable takes each component (R, G, B) of each fragment color and maps it linearly (using the `ramp_range` min and max values) into an index in (0…511) and reads off the corresponding color component from the texture and substitutes the `Cd` value with that value for that component.  If the value ends up out of min-max range, then depending on the `ramp_clamp` setting it either gets clamped to one of the two ends of the range, or is taken modulo the range interval (repeating cyclically), or is just blacked out. |
| `glyphe_scale` | double | A scale value for the face patterns. Default to 1.0. |
| `indices` | sequence of int | A list of indices representing the geometry faces to draw. All geometry faces are drawn by default. |
| `period` | double | A value for displaying faces in patterns based on the `style` option selected. Defaults to 0. |
| `style` | [hou.drawableGeometryFaceStyle](drawableGeometryFaceStyle.html "Enumeration used with  to specify the style of faces to draw.") | Sets the face style to draw. Defaults to [hou.drawableGeometryFaceStyle.Plain](drawableGeometryFaceStyle.html#Plain). |
| `ramp_clamp` | [hou.drawableRampClamp](drawableRampClamp.html "Enumeration used with  to specify how to wrap the texture generated when using a ramp color (similar to OpenGL texture settings).") | Sets the ramp clamp type for `color_ramp_parm`. Defaults to [hou.drawableRampClamp.Edge](drawableRampClamp.html#Edge). |
| `ramp_range` | [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical operations.") | Sets the minimum and maximum ramp value for `color_ramp_parm`. Defaults to hou.Vector2(-1,-1). |
| `reverse_winding` | Bool | Pick which side of a face to remove when backface culling is active. Defaults to False; |
| `use_color_ramp` | Bool | Enable the use of the color ramp if one is set on the drawable. Defaults to False. |
| Point parameter | Type | Description |
| `falloff_range` | [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical operations.") | Sets the falloff range value. Defaults to hou.Vector2(0, 0). |
| `indices` | sequence of int | A list of polygon point indices, only the points of the corresponding indices are drawn. If no indices are provided, all geometry points are drawn by default. |
| `num_rings` | int | Sets the number of rings around the point. Works with [hou.drawableGeometryPointStyle.RingsCircle](drawableGeometryPointStyle.html#RingsCircle) or [hou.drawableGeometryPointStyle.RingsSquare](drawableGeometryPointStyle.html#RingsSquare). Defaults to 0. |
| `radius` | double | Sets the point radius value. Defaults to 0.05. |
| `style` | [hou.drawableGeometryPointStyle](drawableGeometryPointStyle.html "Enumeration used with  to specify the style of points to draw.") | Sets the point style to draw. Ring styles work better when the max `falloff_range` value is > 0. Defaults to [hou.drawableGeometryPointStyle.LinearCircle](drawableGeometryPointStyle.html#LinearCircle). |
| Vector parameter | Type | Description |
| `indices` | sequence of int | A list of polygon point indices, only the vectors for the points of the corresponding indices are drawn. If no indices are provided, all vectors are drawn by default. |
| `bidirect` | Bool | Draws the vector segment with an arrow on both end. Defaults to False. |
| `length_scale` | double | Sets the length of the vector segment. Defaults to 1.0. |
| `vector_width` | int | Sets the width of the vector segment in pixel units. Defaults to 0. |
| `use_arrow` | Bool | Draws the vector segment with an arrow on one end. Defaults to False. |
| `base_fade_factor` | double | Fades the entire vector by this factor if the base point of the vector is occluded. Can be used in conjunction with `fade_factor` to achieve different levels of fading if the vector is occluded and the base of the vector is occluded, in which case the product of the two fade factors is used. Defaults to 0.25. |

Creates a new drawable object of a given highlight type.

`geometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the drawable’s geometry object. The returned geometry is `read-only`.

Returns the drawable’s geometry object.

`setGeometry(geometry)`

Sets the drawable with a new geometry. The changes will appear the next time the viewer redraws.

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

Sets the drawable with a new geometry.

`type()` → [hou.drawableGeometryType](drawableGeometryType.html "Enumeration of Geometry Drawable types.")

Returns the type of drawable as specified at creation time.

Returns the type of drawable as specified at creation time.

`useClipPlane(value)`

Enable or disable the clip plane while rendering this drawable. It is disabled by default.

`value`

`True` to enable the clip plane and `False` to disable it.

Enable or disable the clip plane while rendering this drawable.

## Methods from [hou.Drawable](Drawable.html) 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

## Methods from [hou.AdvancedDrawable](AdvancedDrawable.html) 

`setParams(params)`

Sets the parameters of the drawable. The settings will take effect in the viewport the next time
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw) is called.

`params`

A dictionary of parameters for setting the drawable options. Each drawable type uses a specific
set of parameters, detailed information can be found in the drawable derived class params documentation
such as [GeometryDrawable](GeometryDrawable.html#__init__) and [TextDrawable](TextDrawable.html#__init__).

The following are parameters common to all `hou.AdvancedDrawable` types:

|  |  |  |
| --- | --- | --- |
| `color1` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the main color of a drawable. This color is multiplied by the overlay stencil colors at the time of compositing. The default value is hou.Vector4(1, 1, 1, 1).  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), `color1` is the default foreground color for drawing the text. |
| `color2` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value for setting the glow color around the drawable generated matte. Defaults to hou.Vector4(0, 0, 0, 0.25).  For instance, `color2` can be used for drawing a glow around the generated matte for a face or point [drawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries."). |
| `fade_factor` | double | Value used as the occlusion factor of the overlay in areas occluded by the existing geometry as determined by the depth buffer. A fade factor of 1.0 means no distinction must be made and a value of 0.0 completely hides occluded parts. Defaults to 0. |
| `glow_width` | int | Sets the glow width value. For instance, this changes the glow width of line segments or text. Defaults to 0. |
| `highlight_mode` | [hou.drawableHighlightMode](drawableHighlightMode.html " Enumeration used with  to specify the highlight mode of a drawable matte. ") | Sets the mode for highlighting the generated matte of the drawable. Defaults to [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |
| `translate` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Position of the geometry in 3D space.  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), it’s the position of the text to display in viewport coordinates.  Defaults to hou.Vector3(0, 0, 0). |
| `rotation` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Rotation vector in degrees. Defaults to hou.Vector3(0, 0, 0). |
| `scale` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Scaling vector. Defaults to hou.Vector3(1, 1, 1). |
| `screen_space` | Sequence of doubles or ints | Assigns a 2D window to the viewport, in viewport coordinates, for drawing a geometry. The sequence defines the location and size of the window, and must contain the following values:   - X position (defaults to 0) - Y position (defaults to 0) - Width (defaults to 0) - Height (defaults to 0) - X margin (defaults to 0) - Y margin (defaults to 0) |
| `use_cd` | Bool | Specifies if the drawable should use the `Cd` attribute of the attached geometry (if any). If an `Alpha` attribute exists, the drawable will use it as well. Defaults to True. |
| `use_uv` | Bool | Specifies if the drawable should use the `Uv` attribute of the attached geometry (if any). Defaults to True. |

Sets the parameters of the drawable.

`draw(handle, params=None)`

Method implemented by leaf classes to support the drawing of elements in a viewport. This method should normally
be called from the python state [onDraw](../python_states.html#lifecycle) or
[onDrawInterrupt](../python_states.html#lifecycle) event to render the drawable in the current viewport.

`handle`

This is an opaque value created by Houdini to render the drawable. This `handle` value is passed
to the python state `onDraw` callback by Houdini and should be passed directly to the drawable object’s draw
method.

`params`

An optional dictionary of parameters for setting the drawable parameters. These are the same parameters
[hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) is using.

Method implemented by leaf classes to support the drawing of elements in a viewport.

|  |  |
| --- | --- |
| See also | - [hou.GeometryDrawableGroup](GeometryDrawableGroup.html) - [hou.SimpleDrawable](SimpleDrawable.html) - [hou.TextDrawable](TextDrawable.html) |

---

# hou.GeometryDrawableGroup

_Kind: unknown_



[hou](index.html)

# hou.GeometryDrawableGroup class

A container of `hou.GeometryDrawable` objects.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Methods from [hou.Drawable](Drawable.html)](#methods-from-hou-drawable)   - [Methods from [hou.AdvancedDrawable](AdvancedDrawable.html)](#methods-from-hou-advanceddrawable) |
| Inheritance | - [hou.Drawable](Drawable.html)  - [hou.AdvancedDrawable](AdvancedDrawable.html)  - **hou.GeometryDrawableGroup** |

## Overview 

`hou.GeometryDrawableGroup` acts as a regular [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") object which can contain several
`hou.GeometryDrawable` children. `hou.GeometryDrawableGroup` performs operations on its children in the order
they were added. You can also query specific children from `hou.GeometryDrawableGroup` for setting their
parameters individually.

Here’s an example that creates a group composed of two `hou.GeometryDrawable` objects.

```
import hou
import viewerstate.utils as su

class State(object):       
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        # create the geometry
        sops = hou.sopNodeTypeCategory()
        verb = sops.nodeVerb('tube')
        verb.setParms({
            "rad": (0.2, 0.4),
            "rows": 3,
            "cols": 6,
            'height': 1.0,
            "cap":True
        })

        geo = hou.Geometry()
        verb.execute(geo, [])

        # creates the drawable group              
        self.cursor = hou.GeometryDrawableGroup("cursor")

        # adds the drawables
        self.cursor.addDrawable( hou.GeometryDrawable( self.scene_viewer,
            hou.drawableGeometryType.Face, "face", params = {'color1' : (0.0,1.0,0.0,1.0)} ))
        self.cursor.addDrawable( hou.GeometryDrawable(self.scene_viewer, 
            hou.drawableGeometryType.Line, "line", params = {'color1' : (0,0,0,1.0)} ))

        # set the geometry on all children
        self.cursor.setGeometry(geo)
        self.cursor.show(False)

        self.cursor_pos = hou.Vector3()

    def onMouseEvent(self, kwargs):
        ui_event = kwargs["ui_event"]
        (origin, dir) = ui_event.ray()

        gi = su.GeometryIntersector(kwargs["node"].geometry())
        gi.intersect(origin, dir)

        if gi.intersected:        
            self.cursor_pos = gi.position
            self.cursor.show(True)
        else:
            self.cursor.show(False)

    def onDraw(self, kwargs):
        handle = kwargs['draw_handle']

        params = {
            'translate' : (self.cursor_pos[0], self.cursor_pos[1], self.cursor_pos[2]),            
            'line_width' : 0.25
        }

        self.cursor.draw( handle, params )
```

## Methods 

`__init__(name, label=None)`

Creates a new geometry drawable group object. The new object is empty and must be filled with
`hou.GeometryDrawable` objects to be useful.

`name`

Name of the drawable group.

`label`

An optional string for the drawable label. Defaults to empty.

Creates a new geometry drawable group object.

`addDrawable(geometry_drawable)`

Adds a [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") object at the end of the children.

`geometry_drawable`

The [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") to add.

Adds a hou.GeometryDrawable object at the end of the children.

`drawable(name)`: → [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.")

Returns a drawable by name.

Returns a drawable by name.

`drawables(): ->`list` of [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.")

Returns a list of all children.

Returns a list of all children.

`setGeometry(geometry)`

Sets all drawable children with a new geometry. The changes will appear the next time the viewer redraws.

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

Sets all drawable children with a new geometry.

`geometry()`: → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the drawable’s geometry object. The returned geometry is `read-only`.

Returns the drawable’s geometry object.

`useClipPlane(value)`

Enable or disable the clip plane on all drawables in this group. By default the clip plane for
all drawables are disabled.

`value`

`True` to enable the clip plane on all drawables and `False` to disable it.

Enable or disable the clip plane on all drawables in this group.

## Methods from [hou.Drawable](Drawable.html) 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

## Methods from [hou.AdvancedDrawable](AdvancedDrawable.html) 

`setParams(params)`

Sets the parameters of the drawable. The settings will take effect in the viewport the next time
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw) is called.

`params`

A dictionary of parameters for setting the drawable options. Each drawable type uses a specific
set of parameters, detailed information can be found in the drawable derived class params documentation
such as [GeometryDrawable](GeometryDrawable.html#__init__) and [TextDrawable](TextDrawable.html#__init__).

The following are parameters common to all `hou.AdvancedDrawable` types:

|  |  |  |
| --- | --- | --- |
| `color1` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the main color of a drawable. This color is multiplied by the overlay stencil colors at the time of compositing. The default value is hou.Vector4(1, 1, 1, 1).  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), `color1` is the default foreground color for drawing the text. |
| `color2` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value for setting the glow color around the drawable generated matte. Defaults to hou.Vector4(0, 0, 0, 0.25).  For instance, `color2` can be used for drawing a glow around the generated matte for a face or point [drawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries."). |
| `fade_factor` | double | Value used as the occlusion factor of the overlay in areas occluded by the existing geometry as determined by the depth buffer. A fade factor of 1.0 means no distinction must be made and a value of 0.0 completely hides occluded parts. Defaults to 0. |
| `glow_width` | int | Sets the glow width value. For instance, this changes the glow width of line segments or text. Defaults to 0. |
| `highlight_mode` | [hou.drawableHighlightMode](drawableHighlightMode.html " Enumeration used with  to specify the highlight mode of a drawable matte. ") | Sets the mode for highlighting the generated matte of the drawable. Defaults to [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |
| `translate` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Position of the geometry in 3D space.  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), it’s the position of the text to display in viewport coordinates.  Defaults to hou.Vector3(0, 0, 0). |
| `rotation` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Rotation vector in degrees. Defaults to hou.Vector3(0, 0, 0). |
| `scale` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Scaling vector. Defaults to hou.Vector3(1, 1, 1). |
| `screen_space` | Sequence of doubles or ints | Assigns a 2D window to the viewport, in viewport coordinates, for drawing a geometry. The sequence defines the location and size of the window, and must contain the following values:   - X position (defaults to 0) - Y position (defaults to 0) - Width (defaults to 0) - Height (defaults to 0) - X margin (defaults to 0) - Y margin (defaults to 0) |
| `use_cd` | Bool | Specifies if the drawable should use the `Cd` attribute of the attached geometry (if any). If an `Alpha` attribute exists, the drawable will use it as well. Defaults to True. |
| `use_uv` | Bool | Specifies if the drawable should use the `Uv` attribute of the attached geometry (if any). Defaults to True. |

Sets the parameters of the drawable.

`draw(handle, params=None)`

Method implemented by leaf classes to support the drawing of elements in a viewport. This method should normally
be called from the python state [onDraw](../python_states.html#lifecycle) or
[onDrawInterrupt](../python_states.html#lifecycle) event to render the drawable in the current viewport.

`handle`

This is an opaque value created by Houdini to render the drawable. This `handle` value is passed
to the python state `onDraw` callback by Houdini and should be passed directly to the drawable object’s draw
method.

`params`

An optional dictionary of parameters for setting the drawable parameters. These are the same parameters
[hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) is using.

Method implemented by leaf classes to support the drawing of elements in a viewport.

|  |  |
| --- | --- |
| See also | - [hou.GeometryDrawable](GeometryDrawable.html) |

---

# hou.GeometrySelection

_Kind: unknown_



[hou](index.html)

# hou.GeometrySelection class

Represents a component selection performed by the user in a viewport.

Calling [hou.SceneViewer.selectGeometry](SceneViewer.html#selectGeometry) waits for the user to perform a
selection in the viewport, and returns an object of this type representing
the elected components. The returned selection can be manipulated by
converting it to a specific component type, grown, or shrunk. Then the
selection can be converted to a string that can be used in a
[SOP node](SopNode.html "Represents a surface node.") group [parameter](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.").

If the selection contains components from more than one SOP, you can use the
[hou.GeometrySelection.mergedNode](GeometrySelection.html#mergedNode) function to create a Merge SOP and/or
Object Merge SOPs that brings all the referenced geometry into a single node.

## Methods 

`boundingBox() -> BoundingBox`

Returns the bounding box of the selected region.

Returns the bounding box of the selected region.

`connectivity() -> hou.connectivityType enum value`

Returns the [hou.connectivityType](connectivityType.html "Enumeration of connectivity types.") that has been set on this geometry
selection. Unless you call [hou.GeometrySelection.setConnectivity](GeometrySelection.html#setConnectivity),
this function will return the no connectivity value.

Returns the hou.connectivityType that has been set on this geometry
selection.

`geometryType() -> hou.geometryType enum value`

Returns the type of component that was selected.

Returns the type of component that was selected.

`mergedNode(parent, creator_name, force_keep_original_objects=False, display_original_objects=False) -> Node`

Creates a Merge SOP that combines all the SOPs referenced by the
selection. Most selections will only reference a single SOP in which
case no Merge SOP is required, and the selected SOP will be returned.

Creates a Merge SOP that combines all the SOPs referenced by the
selection.

`mergedSelectionString(empty_string_selects_all=True, force_numeric=False) -> string`

Returns a single string that can be used in group parameters of the
merged node returned by [hou.GeometrySelection.mergedNode](GeometrySelection.html#mergedNode). If all
components are selected from a single node this is equivalent to the
first string in the tuple returned by
[hou.GeometrySelection.selectionStrings](GeometrySelection.html#selectionStrings).

Returns a single string that can be used in group parameters of the
merged node returned by hou.GeometrySelection.mergedNode.

`shrinkSelection(checkuv = true)`

Removes components that are on the boundary of the selection.

Removes components that are on the boundary of the selection.

`growSelection()`

Expands the selection by adding all components that are connected to
components currently in the selection.

Expands the selection by adding all components that are connected to
components currently in the selection.

`needsMergedNode(parent) -> bool`

Returns true if a Merge SOP needs to be created in order to access all
components in the selection.

Returns true if a Merge SOP needs to be created in order to access all
components in the selection.

`nodes() -> tuple of Nodes`

Returns a tuple of all nodes referenced by the selection.

Returns a tuple of all nodes referenced by the selection.

`ordered() -> bool`

Returns true if this is an ordered selection. This means that the order
in which the user selected the components is preserved. To have an
ordered selection, the `ordered` parameter needs to have been set to
True when calling [hou.SceneViewer.geometrySelection](SceneViewer.html#geometrySelection).

Returns true if this is an ordered selection.

`orientedBoundingBox() -> OrientedBoundingBox`

Returns the oriented bounding box of the selected region.

Returns the oriented bounding box of the selected region.

`primitiveTypes() -> tuple of hou.primitiveType enum values`

Returns a tuple containing all [primitive types](primitiveType.html)
that are contained in the selection.

Returns a tuple containing all primitive types
that are contained in the selection.

`selections() -> tuple of [Hom:hou.Selection]`

Returns a tuple of component selection objects. These correspond to the
nodes returned by the nodes function.

Returns a tuple of component selection objects.

`selectionStrings(empty_string_selects_all=True, bool force_numeric=False) -> tuple of strings`

Returns a tuple of strings that can be used to refer to the selected
components in each SOP node referenced by the selection.

Returns a tuple of strings that can be used to refer to the selected
components in each SOP node referenced by the selection.

`setConnectivity(connectivity)`

Sets the type of connectivity to enforce when modifying the selection.
The current selection is also expanded so that all connected components
(using the supplied style of connectivity) become part of the selection.

Sets the type of connectivity to enforce when modifying the selection.

`setGeometryType(type)`

Changes the type of component contained in the selection, converting the
existing selection to the new component type.

Changes the type of component contained in the selection, converting the
existing selection to the new component type.

`setPrimitiveTypes(primitive_types)`

Sets the tuple of primitive types allowed in the selection. Any primitives
that are not of an allowed type are removed from the selection. Only has
an effect if this is a primitive selection.

Sets the tuple of primitive types allowed in the selection.

---

# hou.GeometrySpreadsheet

_Kind: unknown_



[hou](index.html)

# hou.GeometrySpreadsheet class

Represents a geometry spreadsheet pane tab.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - [hou.PathBasedPaneTab](PathBasedPaneTab.html)  - **hou.GeometrySpreadsheet** |

## Methods 

`cellText(row, col)` → `str`

Returns the text for the specified cell.

Returns the text for the specified cell.

`attribFilter()` → `str`

Returns the spreadsheet’s attribute filter pattern.

Returns the spreadsheet’s attribute filter pattern.

`setAttribFilter(filter)`

Sets the attribute filter pattern for the spreadsheet.

Sets the attribute filter pattern for the spreadsheet.

`attribFilterEnabled()` → `bool`

Return whether the attribute filter is enabled in the spreadsheet.

Return whether the attribute filter is enabled in the spreadsheet.

`setAttribFilterEnabled(enable)`

Toggles whether the attribute filter is enabled in the spreadsheet.

Toggles whether the attribute filter is enabled in the spreadsheet.

`attribType()` → [hou.attribType](attribType.html "Enumeration of geometry attribute types.")

Returns whether the spreadsheet is displaying point, vertex, primitive, or detail attributes.

Returns whether the spreadsheet is displaying point, vertex, primitive, or detail attributes.

`setAttribType(attrib_type)`

Sets whether the spreadsheet is displaying point, vertex, primitive, or detail attributes.

`attrib_type`

A [hou.attribType](attribType.html "Enumeration of geometry attribute types.") specifying the type of attribute to display.

Sets whether the spreadsheet is displaying point, vertex, primitive, or detail attributes.

`setAttribFilter(filter)`

Sets the attribute filter pattern for the spreadsheet.

Sets the attribute filter pattern for the spreadsheet.

`groupFilter()` → `str`

Returns the spreadsheet’s group filter pattern.

Returns the spreadsheet’s group filter pattern.

`setGroupFilter(group)`

Sets the group pattern for the spreadsheet.

Sets the group pattern for the spreadsheet.

`groupFilterEnabled()` → `bool`

Return whether the group filter is enabled in the spreadsheet.

Return whether the group filter is enabled in the spreadsheet.

`setGroupFilterEnabled(enable)`

Toggles whether the group filter is enabled in the spreadsheet.

Toggles whether the group filter is enabled in the spreadsheet.

`numColumns()` → `int`

Returns the number of columns in the geometry spreadsheet.

Returns the number of columns in the geometry spreadsheet.

`numRows()` → `int`

Returns the number of rows in the geometry spreadsheet.

Returns the number of rows in the geometry spreadsheet.

`viewOnlySelected()` → `bool`

Returns whether only the current selection’s elements are displayed.

Returns whether only the current selection’s elements are displayed.

`setViewOnlySelected(enable)`

Toggles whether only the current selection’s elements are displayed.

Toggles whether only the current selection’s elements are displayed.

`viewDecomposedMatrices()` → `bool`

Returns whether matrix values are decomposed into translation, rotation, scale, and shear components.

Returns whether matrix values are decomposed into translation, rotation, scale, and shear components.

`setViewDecomposedMatrices(enable)`

Toggles whether matrix values are decomposed into translation, rotation, scale, and shear components.

Toggles whether matrix values are decomposed into translation, rotation, scale, and shear components.

`sceneGraphTree()` → [hou.SceneGraphTree](SceneGraphTree.html) or `None`

Returns the scene graph tree pane that is embedded in the geometry spreadsheet pane when viewing the data for a LOP node.

Returns the scene graph tree pane that is embedded in the geometry spreadsheet pane when viewing the data for a LOP node.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

## Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html) 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

---

# hou.GeometryViewport

_Kind: unknown_



[hou](index.html)

# hou.GeometryViewport class

A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Viewport framing](#viewport-framing)   - [Viewpoint and cameras](#viewpoint-and-cameras)   - [Settings](#settings)   - [Selection](#selection)   - [Callbacks](#callbacks) |

## Overview 

A *viewer* is a type of pane that shows the scene. The viewer’s contents is conceptually divided into *viewports*. By default, the scene viewer shows a single viewport, the Perspective view. However, you can use the [view layout controls](../../basics/view.html) to, for example, split the view into four viewports (Perspective, Top, Front, and Right views). Viewports are the parts of the interface that actually display the scene to the user.

To access a viewport, you must first get a reference to a Scene Viewer pane tab. See the following methods:

[hou.ui.paneTabOfType](ui.html#paneTabOfType)

Use `hou.ui.paneTabOfType(hou.paneTabType.SceneViewer)` to get a reference to a Scene Viewer pane tab in the current pane layout. If the current layout has no Scene Viewer pane tab, this returns `None`.

To be more precise about which viewer you grab in a possible multi-viewer layout, see also [hou.ui.curDesktop](ui.html#curDesktop) to get a [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") object representing the current pane layout, and [hou.Desktop.sceneViewers](Desktop.html#sceneViewers) to get a list of scene viewer pane tabs in the current layout.

Once you have a reference to a [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") pane object, you can use it to access the viewer pane’s viewport or viewports. See the following methods:

[hou.SceneViewer.viewports](SceneViewer.html#viewports)

Returns a list of the viewports in the viewer pane.

[hou.SceneViewer.findViewport](SceneViewer.html#findViewport)

Gets a single viewport by name, for example `"Top"`.

[hou.SceneViewer.selectedViewport](SceneViewer.html#selectedViewport)

Gets the currently “selected” viewport. The user can select a viewport by pressing `Space` + `N` in the viewport. The view menus in the upper right corner are drawn brighter in the selected viewport.

## Methods 

## Viewport framing 

In general, *homing* resets the view direction to the default view, while *framing* keeps the current view direction and just moves the viewpoint.

`home()`

Moves/tumbles the viewport to the default view.

Moves/tumbles the viewport to the default view.

`homeAll()`

Moves/tumbles the view to show all geometry/objects (including templated geometry). See also [homeNonTemplated()](GeometryViewport.html#homeNonTemplated).

Moves/tumbles the view to show all geometry/objects (including templated geometry).

`homeSelected()`

Moves/tumbles the view to show the selected geometry/objects.

Moves/tumbles the view to show the selected geometry/objects.

`homeGrid()`

Homes the viewport on the grid.

Homes the viewport on the grid.

`homeNonTemplated()`

Moves/tumbles the view to show all *non-templated* geometry.

Moves/tumbles the view to show all non-templated geometry.

`homeBoundingBox(bbox, center_to_origin=False)`

Moves/tumbles the viewport to show an arbitrary area in the scene.

`bbox`

A [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.") representing the volume of space to focus on.

`center_to_origin`

Moves/tumbles the viewport to show an arbitrary area in the scene.

`frameAll()`

Moves the view to show all geometry/objects. See also [frameNonTemplates()](GeometryViewport.html#frameNonTemplated).

Moves the view to show all geometry/objects.

`frameBoundingBox(bbox)`

Moves the view to show an arbitrary area in the scene.

`bbox`

A [hou.BoundingBox](BoundingBox.html "An axis-aligned 3D rectangular region.") representing the volume of space to focus on.

Moves the view to show an arbitrary area in the scene.

`frameSelected()`

Moves the view to show the selected geometry/objects.

Moves the view to show the selected geometry/objects.

`frameGrid()`

Frames the view on the grid.

Frames the view on the grid.

`frameNonTemplated()`

Moves the view to show all *non-templated* geometry.

Moves the view to show all non-templated geometry.

## Viewpoint and cameras 

- Unlike some other 3D packages, in Houdini the view is not always linked to an actual Camera object. The *may* be “locked” to a camera (so changing the view tumbles/moves the camera), or it may be a “free” (“No camera”) view not tied to a camera, or it may be *temporarily* looking through a camera (or light), but the view is not locked to the camera (so changing the view will not affect the camera). The user interface for these settings is the camera menu in the top right corner of each viewport, and the ![](../../icons/VIEW/display_lock_camera.svg) Lock Camera button on the view toolbar.

  Most of the methods in this section are not affected by the difference. For example, if the view is “free”, the [defaultCamera()](GeometryViewport.html#defaultCamera) method will return an object that manipulates just the view, but if the view is locked to a camera, it will return an object that manipulates the linked camera.
- You can tell if the view is currently looking through a camera/light if the result of [camera()](GeometryViewport.html#camera) is not `None`. This does not tell you whether the view is locked to the camera or not.
- The following talks about the camera representing the “viewpoint” as a shorthand, however the viewport camera stores many settings besides the viewpoint position and direction, including pivot, aspect ratio, clipping planes, and so on.

`viewTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the view. To set the viewpoint programmatically, use [defaultCamera()](GeometryViewport.html#defaultCamera) to get a [hou.ViewportCamera](ViewportCamera.html) object and manipulate that.

Returns the transform matrix of the view.

`modelToGeometryTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform from the modeling space to the space of the points
in the geometry. When modeling at object level, this converts from the
object space into the SOP’s space. When modeling at the SOP level,
this is identity as the model space was the SOP space.

Returns the transform from the modeling space to the space of the points
in the geometry.

`cameraToModelTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Equivalent to viewTransform, this is the transform matrix of the view.
It converts from the camera’s space into the space that modeling is
currently being done at.

Equivalent to viewTransform, this is the transform matrix of the view.

`ndcToCameraTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform from normalized device coordinates to the
viewport camera’s space. This is often a projective transform,
so if used the resulting points will have to be dehomogenized by
dividing by w.

Returns the transform from normalized device coordinates to the
viewport camera’s space.

`viewportToNDCTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the matrix converting from the viewport pixel coordinates
to the normalized device coordinates. This is a two dimensional
scale and translate, so the z and w components are identity.

Returns the matrix converting from the viewport pixel coordinates
to the normalized device coordinates.

`windowToViewportTransform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the matrix converting from the window pixel viewport
coordinates to the viewport pixel coordinates. Window coordinates
are present in hou.ViewerEvent and are unaware of quad-view
viewports.

This is a two dimensional translate, so z and w components
are identity.

Returns the matrix converting from the window pixel viewport
coordinates to the viewport pixel coordinates.

`viewPivot()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") representing the view pivot as a point in world space.

Returns a hou.Vector3 representing the view pivot as a point in world space.

`resolutionInPixels()` → `2-tuple of int`

Returns the resolution of the viewport in pixels, as (width, height).

Returns the resolution of the viewport in pixels, as (width, height).

`camera()` → [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") or `None`

If the viewport is currently **looking through** a camera or light (not necessarily locked to it), this returns an object representing the camera/light’s node. Returns `None` if the viewport is not looking through a camera/light.

If the viewport is currently looking through a camera or light (not necessarily locked to it), this returns an object representing the camera/light’s node.

`cameraPath()` → `str`

Return the path to the camera that the viewport is looking through. If the viewport isn’t looking through a camera, return an empty string. In objects, this is the path of the camera object node. In LOPs, this is the USD primitive path.

Return the path to the camera that the viewport is looking through.

`saveViewToCamera(camera_node)`

Copies the viewpoint transform of the current view onto the transformation parameters of a camera or light node.

`camera_node`

A [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") object representing the node to save the view to.

Copies the viewpoint transform of the current view onto the transformation parameters of a camera or light node.

`setCamera(camera_node)`

Copies the viewport transform from the transformation parameters of a camera or light onto the current view. This is the same as choosing a camera/light from the **Look through** submenu in the viewport’s Camera menu.

`camera_node`

A [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") object representing the node to save the view from.

Copies the viewport transform from the transformation parameters of a camera or light onto the current view.

`defaultCamera()` → [hou.GeometryViewportCamera](GeometryViewportCamera.html)

Returns an object representing the viewport’s viewpoint. The returned object is “live” in that changing its settings will immediately change the view

If a camera/light is locked to the view, changing the settings of the `GeometryViewportCamera` will change the camera/light node’s parameters as well.

Instead of a live object, you can get a “disconnected” version of the viewpoint using [hou.GeometryViewportCamera.stash](GeometryViewportCamera.html#stash). This is a useful way to remember a certain viewpoint in code for later. You can restore a “stashed” camera using [setDefaultCamera()](GeometryViewport.html#setDefaultCamera).

```
# Remember the current view
cam = viewport.defaultCamera()
saved = cam.stash()

# Change the view somehow

# Restore the original view
viewport.setDefaultCamera(saved)
```

Returns an object representing the viewport’s viewpoint.

`setDefaultCamera(stashed_cam)`

Takes a [hou.GeometryViewportCamera](GeometryViewportCamera.html) and copies its values into this viewport.

Set the current camera settings of the viewport to the settings stored in `cam_setting`. If the viewport is looking through a camera and the view is not locked to the camera, it will be switched to “No camera”. If the view is locked to the camera, the camera object will be updated instead.

Takes a hou.GeometryViewportCamera and copies its values into this viewport.

`useDefaultCamera()`

Set the viewport camera to “No camera” and stop looking through a camera object (or light).

Set the viewport camera to No camera and stop looking through a camera object (or light).

`isCameraLockedToView()` → `bool`

Query to see if the camera is locked to the view. This returns the state of the camera lock only; this can be enabled without viewing through a camera.

Query to see if the camera is locked to the view.

`lockCameraToView()`

Set the viewport camera lock. When True, any changes to the view will affect the camera object being viewed though. When False, the camera will become disconnected from the viewport and revert to the default viewport camera when the user tumbles the view.
It is possible to enable this without the viewport looking through a camera, though view changes will not affect any objects until the user sets the viewport to look through a camera or light.

Set the viewport camera lock.

`isViewExportedToCameraContinuously()` → `bool`

Query to see if the view changes are exported to a locked camera continuously (True) or only on mouse release (False).

Query to see if the view changes are exported to a locked camera continuously (True) or only on mouse release (False).

`exportViewToCameraContinuously()`

Set whether the export of view changes to a locked camera happens continuously (True) or only on mouse release (False).

Set whether the export of view changes to a locked camera happens continuously (True) or only on mouse release (False).

`isActive2D()` → `bool`

Query if the viewport is currently displaying 2d geometry, often implying it is displaying UV information.

Query if the viewport is currently displaying 2d geometry, often implying it is displaying UV information.

`isActive3D()` → `bool`

Query if the viewport is currently displaying 3d geometry. This is the case for perspective and ortho viewports.

Query if the viewport is currently displaying 3d geometry.

`draw()`

Request that the viewport redraw. Multiple `draw()` calls within the same script will be merged into a single call.

Request that the viewport redraw.

## Settings 

`name()` → `str`

Query of the name of the viewport (`persp1`, `top1`, etc).

Query of the name of the viewport (persp1, top1, etc).

`changeName(str)`

Set the name of the viewport. Setting the name does not affect its type, so naming a perspective view `front` will be confusing. This is best used in conjunction with `changeType()`.

Set the name of the viewport.

`settings()` → [hou.GeometryViewportSettings](GeometryViewportSettings.html "A collection of settings controlling a viewport’s view of the scene (such as the view angle and whether different guides are displayed). Many of this object’s methods correspond to settings in the Display Options dialog.")

Returns the [hou.GeometryViewportSettings](GeometryViewportSettings.html "A collection of settings controlling a viewport’s view of the scene (such as the view angle and whether different guides are displayed). Many of this object’s methods correspond to settings in the Display Options dialog.") object for this viewport. By calling methods on that object, you can read/edit the viewport’s display options.

Returns the hou.GeometryViewportSettings object for this viewport.

`size()` → `tuple of` double

Returns the size of this viewport. The tuple elements are returned in viewport coordinates.

1. `X` position (lower left)
2. `Y` position (lower left)
3. `Width` dimension
4. `Height` dimension

Returns the size of this viewport.

`geometry()` → `tuple of` int

Returns the position and size of this viewport in the UI space. The tuple elements are returned
in viewport coordinates, relative to the lower-left corner position of the scene viewer.

1. `X` position (lower left)
2. `Y` position (lower left)
3. `Width` dimension
4. `Height` dimension

Returns the position and size of this viewport in the UI space.

`type()` → [hou.geometryViewportType](geometryViewportType.html "Enumeration of scene viewer viewport types.") enum value

Query the viewport type (UV, 3D, top, left, etc).

Query the viewport type (UV, 3D, top, left, etc).

`changeType([Hom:hou.geometryViewportType])`

Set the viewport type ([hou.geometryViewportType](geometryViewportType.html "Enumeration of scene viewer viewport types.")). This method
first attempts to restore a stashed view for the new viewport type, but
failing that, will home the viewport.

Set the viewport type (hou.geometryViewportType).

`usesConstructionPlane()` → `bool`

Returns whether this viewport uses the construction plane when it is on.

Returns whether this viewport uses the construction plane when it is on.

## Selection 

`queryNodeAtPixel(x, y, pick_templates=False)` → [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene."), [hou.SopNode](SopNode.html "Represents a surface node."), or `None`

Return the node draw at the specified pixel in the viewport, or `None` if
there is nothing there. The type of node returned depends on the level of
the viewer.

If pick\_templates is True then templated geometries will be included in the
query.

Return the node draw at the specified pixel in the viewport, or None if
there is nothing there.

`queryPrimAtPixel(node, x, y)` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") or `None`

Return the primitive drawn at the specified pixel in the viewport, or
`None` if there is nothing there. The primitive returned will be a
subclass of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.").

The parameter node is used to restrict the query to geometry within a
particular node. If node is None, then the query is unrestricted.

Return the primitive drawn at the specified pixel in the viewport, or
None if there is nothing there.

`queryInspectedGeometry()` → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") or `None`

Return the geometry currently being inspected in the viewport, or `None`
when nothing is being inspected or when called outside of an inspect
script.

Return the geometry currently being inspected in the viewport, or None
when nothing is being inspected or when called outside of an inspect
script.

`queryInspectedPrim()` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") or `None`

Return the primitive currently being inspected in the viewport, or `None`
when nothing is being inspected or when called outside of an inspect
script. The primitive returned will be a subclass of [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.").

Return the primitive currently being inspected in the viewport, or None
when nothing is being inspected or when called outside of an inspect
script.

`mapToScreen(position)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Convert world coordinates to viewport coordinates.

`position`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") containing a world space position.

Convert world coordinates to viewport coordinates.

`mapToWorld(x, y)` → tuple of ([hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."))

Convert viewport coordinates to world coordinates. Returns a ray (direction
vector and an origin point).

Convert viewport coordinates to world coordinates.

`mapFromMouseChop(x, y)` → tuple of (int, int)

Convert from the Mouse CHOP’s X and Y screen values (which range from `-1`
to `1`) to viewport coordinates, where `(0,0)` is the bottom left corner of
the viewport.

Convert from the Mouse CHOP’s X and Y screen values (which range from -1
to 1) to viewport coordinates, where (0,0) is the bottom left corner of
the viewport.

`queryWorldPositionAndNormal(x,y,selectionRestriction)` → tuple of ([hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), bool)

Look up the world position and normal of geometry at viewport coordinates `(x,y)` where `(0,0)` is the bottom left corner of the viewport. The returned tuple contains the position, normal, and a boolean flag that is `True` if there is geometry at that screen position. The `selectionRestriction` can optionally exclude selected or non-selected prims; it defaults to querying all prims.

Look up the world position and normal of geometry at viewport coordinates (x,y) where (0,0) is the bottom left corner of the viewport.

## Callbacks 

`addEventCallback(callback)`

Register a Python callback to be called whenever a viewport event occurs.

`callback`

Any callable Python object that expects keyworded arguments specific to an event type. This

callback can be used for any geometry viewport event type.

The kwargs contains the following:

- event\_type: A [viewport event](geometryViewportEvent.html "Enumeration of the geometry viewport events that can be handled by callback functions.").
- desktop: The desktop object holding the scene viewer.
- viewer: The scene viewer object pointing to the viewport.
- viewport: The viewport object that triggered the event.

```
import hou

def onViewportCB(**kwargs):
        event_type=kwargs['event_type']
        desktop=kwargs['desktop']
        viewer=kwargs['viewer']
        viewport=kwargs['viewport']

        print( "event type=",event_type )
        print( "desktop=",desktop )
        print( "viewer=",viewer )
        print( "viewport=",viewport )

        cam = viewport.camera()
if cam:
            print( "camera=%s\n\n"%(cam.name()) )

curSceneViewer = [item for item in hou.ui.curDesktop().currentPaneTabs() if item.type() == hou.paneTabType.SceneViewer][0]
curSceneViewer.curViewport().addEventCallback(onViewportCB)
```

Register a Python callback to be called whenever a viewport event occurs.

`clearEventCallbacks()`

Remove all Python callbacks that have been registered with [hou.GeometryViewport.addEventCallback](GeometryViewport.html#addEventCallback).

Remove all Python callbacks that have been registered with hou.GeometryViewport.addEventCallback.

`removeEventCallback(self,callback)`

Remove a specific Python callback that have been registered with [hou.GeometryViewport.addEventCallback](GeometryViewport.html#addEventCallback).

Remove a specific Python callback that have been registered with hou.GeometryViewport.addEventCallback.

`eventCallbacks()` → `tuple` of callbacks

Return a tuple of all the Python callbacks that have been registered with [hou.GeometryViewport.addEventCallback](GeometryViewport.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with hou.GeometryViewport.addEventCallback.

---

# hou.GeometryViewportBackground

_Kind: unknown_



[hou](index.html)

# hou.GeometryViewportBackground class

## Methods 

`setImageFile(file_path)`

Set the filename of the background image and set the background source to 'File'.

Set the filename of the background image and set the background source to 'File'.

`imageFile()` → `str`

Query the filename of the background image.

Query the filename of the background image.

`setImageCOP(op_path)`

Set the path to the Composite operator defining the background image and set the background source to 'COP'.

Set the path to the Composite operator defining the background image and set the background source to 'COP'.

`imageCOP()` → `str`

Query the operation path of the background image.

Query the operation path of the background image.

`sourceFromCOP(use_cop)`

Fetch the background image from a composite operator instead of a disk file. If `False`, a disk file is used.

Fetch the background image from a composite operator instead of a disk file.

`isCOPSource()` → `bool`

Query if the background image is sourced from a composite operator.

Query if the background image is sourced from a composite operator.

`isFileSource()` → `bool`

Query if the background image is sourced from a disk file.

Query if the background image is sourced from a disk file.

`setImageSource(file_or_op_path)`

Set the file or cop path, depending on the current background image source.

Set the file or cop path, depending on the current background image source.

`imageSource()` → `str`

Query the file or cop path, depending on the current background image source.

Query the file or cop path, depending on the current background image source.

`setAutoPlace(enable)`

Automatically fit the background image to the viewport. If `False`, use the manual offset and scale to position the image.

Automatically fit the background image to the viewport.

`autoPlace()` → `bool`

Query if the background image is automatically fit to the viewport.

Query if the background image is automatically fit to the viewport.

`setImageFitMode(mode)`

Sets how the auto-placed background image is fit to the viewport.

Sets how the auto-placed background image is fit to the viewport.

`imageFitMode()` → `hou.geometryViewportBackgroundImageFitMode`

Queries how the auto-placed background image is fit to the viewport.

Queries how the auto-placed background image is fit to the viewport.

`setEnvironmentMap(enable)`

Draw the background image as a 360 degree environment map, or a regular 2D image if set to `False`.

Draw the background image as a 360 degree environment map, or a regular 2D image if set to False.

`isEnvironmentMap()` → `bool`

Query if the background image is drawn as 360 degree environment map..

Query if the background image is drawn as 360 degree environment map..

`setImageOffset(offset)`

Set the background image offset, which is a 2-tuple of `float`. The values should be in the 0-1 range, representing fractions of the viewport width and height.

Set the background image offset, which is a 2-tuple of float.

`imageOffset()` → tuple of `float`

Query the background image offset.

Query the background image offset.

`setImageScale(scale)`

Set the background image scale, which is a 2-tuple of `float`. The values should be in the 0-1 range, representing fractions of the viewport width and height.

Set the background image scale, which is a 2-tuple of float.

`imageScale()` → tuple of `float`

Query the background image scale.

Query the background image scale.

`setOpacity(opacity)`

Set the opacity of the background image. A value of 1 makes it fully opaque, and smaller values turn it more transparent.

Set the opacity of the background image.

`opacity()` → `float`

Query the opacity of the background image.

Query the opacity of the background image.

`setBrightness(intensity)`

Set the intensity multiplier of the background image. A value of 1 keeps it at its original intensity, and values less than that dim it.

Set the intensity multiplier of the background image.

`brightness()` → `float`

Query the intensity multiplier of the background image.

Query the intensity multiplier of the background image.

---

# hou.GeometryViewportCamera

_Kind: unknown_



[hou](index.html)

# hou.GeometryViewportCamera class

## Methods 

`stash()` → `hou.GeometryViewportCamera`

Create a copy of the camera settings which can be used to store the view, usually so it can be restored later. Stashed camera settings are not connected to a viewport, so modifying them will have no effect on the viewport until it is passed to the viewport via `hou.GeometryViewport.setDefaultCamera()`.

Create a copy of the camera settings which can be used to store the view, usually so it can be restored later.

`setPerspective(perspective)`

Set the camera view to perspective (`True`) or orthographic (`False`). Fixed orthographics views cannot be changed to perspective (Top, Bottom, Left, Right, Front, and Back).

Set the camera view to perspective (True) or orthographic (False).

`isPerspective()` → `bool`

Query if the camara view uses a perspective projection.

Query if the camara view uses a perspective projection.

`isOrthographic()` → `bool`

Query if the camara view uses an orthographic projection.

Query if the camara view uses an orthographic projection.

`setAperture(ap)`

Set the aperture of the viewport camera. Throws an error if the viewport is looking though camera object and the view is not locked to that camera.

Set the aperture of the viewport camera.

`aperture()` → `float`

Query the aperture of the viewport camera (or current camera).

Query the aperture of the viewport camera (or current camera).

`setFocalLength(fl)`

Set the focal length of the viewport camera. Throws an error if the viewport is looking though camera object and the view is not locked to that camera.

Set the focal length of the viewport camera.

`focalLength()` → `float`

Query the focal length of the viewport camera (or current camera).

Query the focal length of the viewport camera (or current camera).

`focalUnitScale()` → `float`

Query the scale which needs to be applied to aperture and focal length due to the *Focal Units* parameter on the *Camera* object.

Query the scale which needs to be applied to aperture and focal length due to the Focal Units parameter on the Camera object.

`setAspectRatio(ar)`

Set the view aspect ratio of the viewport camera (16:9 would be 1.777). Throws an error if the viewport is looking though camera object and the view is not locked to that camera.

Set the view aspect ratio of the viewport camera (16:9 would be 1.777).

`aspectRatio()` → `float`

`setOrthoWidth(ow)`

Set the orthographic width of the viewport camera. Throws an error if the viewport is looking though camera object and the view is not locked to that camera. This has no effect on perspective cameras.

Set the orthographic width of the viewport camera.

`orthoWidth()` → `float`

`setRotation(mat)`

`rotation()` → `hou.Matrix3`

Query the rotation matrix of the viewport camera.

Query the rotation matrix of the viewport camera.

`setTranslation(xyz)`

`translation()` → 3-tuple of `float`

Query the translation (position) of the viewport camera.

Query the translation (position) of the viewport camera.

`setPivot(xyz)`

`pivot()` → 3-tuple of `float`

Query the pivot of the viewport camera.

Query the pivot of the viewport camera.

`setClipPlanes(near_far)`

`clipPlanes()` → 2-tuple of `float`

Query the clip planes of the viewport camera as (near,far).

Query the clip planes of the viewport camera as (near,far).

`setWindowOffset(xy)`

`windowOffset()` → 2-tuple of `float`

Query the window offset of the viewport, in (0,1) space.

Query the window offset of the viewport, in (0,1) space.

`setWindowSize(size)`

`windowSize()` → 2-tuple of `float`

Query the window size of the viewport, in (0,1) space.

Query the window size of the viewport, in (0,1) space.

---

# hou.GeometryViewportDisplaySet

_Kind: unknown_



[hou](index.html)

# hou.GeometryViewportDisplaySet class

A Display Set represents a group of 3D viewport display options that apply to a particular context of geometry.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods) |

## Overview 

In Houdini’s 3D viewer display options window, you can apply different display options to certain subsets of objects/geometry, for example selected objects, or the displayed SOP. This object represents a set of options that apply to one of these subsets. For example, you can set templated SOPs to display as wireframe:

```
# Get a reference to the geometry viewer
pane = hou.ui.curDesktop().paneTabOfType(hou.paneTabType.SceneViewer)

# Get the display settings
settings = pane.curViewport().settings()

# Get the GeometryViewportDisplaySet for objects
tmplset = settings.displaySet(hou.displaySetType.TemplateModel)

# Tell Houdini to show set the shading mode for this subset to wireframe
tmplset.setShadedMode(hou.glShadingType.Wire)
```

There are several subsets available:

|  |  |
| --- | --- |
| Objects | `hou.displaySetType.SceneObject`  Object nodes which are not selected or ghosted.  `hou.displaySetType.SelectedObject`  Object nodes which are selected.  `hou.displaySetType.GhostObject`  Object nodes which ghosted, which occurs when they are visible when at the SOP level and “Ghost Other Objects” is the current object mode, but are not the current object. |
| Geometry | `hou.displaySetType.DisplayModel`  SOP with the display flag. This takes precedence over TemplateModel and CurrentModel, if the SOP has either the template flag set or is selected.  `hou.displaySetType.CurrentModel`  SOP that is currently selected. This takes precedence over TemplateModel, if that SOP also has the template flag set.  `hou.displaySetType.TemplateModel`  SOP that has a template flag set. |

You can set the options in each display set independently of the other sets. You can also [link a subset to another](GeometryViewportDisplaySet.html#setLinkToDisplaySet), so this subset uses the linked set’s options.

## Methods 

`displaySetType()` → `hou.displaySetType`

Returns the geometry context this display set represents:

- `hou.displaySetType.SceneObject` - object nodes which are not
  selected or ghosted.
- `hou.displaySetType.SelectedObject` - object nodes which are selected.
- `hou.displaySetType.GhostObject` - object nodes which ghosted,
  which occurs when they are visible when at the SOP level and "Ghost Other
  Objects" is the current object mode, but are not the current object.
- `hou.displaySetType.DisplayModel` - SOP with the display flag. This
  takes precedence over TemplateModel and CurrentModel, if the SOP has
  either the template flag set or is selected.
- `hou.displaySetType.CurrentModel` - SOP that is currently selected. This
  takes precedence over TemplateModel, if that SOP also has the template
  flag set.
- `hou.displaySetType.TemplateModel` - SOP that has a template flag set.

Returns the geometry context this display set represents:

`isShowingPointMarkers()` → `bool`

Query if point markers are shown (blue dots at points).

Query if point markers are shown (blue dots at points).

`isShowingPointNumbers()` → `bool`

Query if point numbers are shown as text (blue point numbers, one per
point).

Query if point numbers are shown as text (blue point numbers, one per
point).

`isShowingPointNormals()` → `bool`

Query if point normals are shown.

If the point normals are blue, the geometry has point normals. If they
are dimmed, the model does not have normals and the normals shown have
been automatically generated for display. If no normals are shown, the
geometry has vertex normals. This query does not check for those
conditions, but just the current setting of the display option.

Query if point normals are shown.

`isShowingPointUVs()` → `bool`

Query if point texture coordinates are being shown, as text: “(u,v)”.

Query if point texture coordinates are being shown, as text: (u,v).

`isShowingPointPositions()` → `bool`

Query if 3D point positions are being shown, as text: “(x,y,z)”.

Query if 3D point positions are being shown, as text: (x,y,z).

`isShowingPointTrails()` → `bool`

Query if point trails are shown (based on the velocity `v` attribute).

Query if point trails are shown (based on the velocity v attribute).

`isShowingCoincidentPoints()` → `bool`

Query if coincident point detection is enabled (yellow points and a
duplicate count where coincident points are detected).

Query if coincident point detection is enabled (yellow points and a
duplicate count where coincident points are detected).

`isShowingPrimHulls()` → `bool`

Query if primitive hulls are shown. Only some primitives have hulls,
such as volumes, NURBS, crowd agents, and bezier curves.

Query if primitive hulls are shown.

`isShowingPrimNormals()` → `bool`

Query if the primitive face normals are shown. Only polygon-based
primitives have face normals.

Query if the primitive face normals are shown.

`isShowingPrimNumbers()` → `bool`

Query if primitive numbers are shown. The primitive numbers can be used to
specify primitives in primitive groups. The number is shown at the center
of the primitive.

Query if primitive numbers are shown.

`isShowingPrimBreakpoints()` → `bool`

Query if breakpoints are displayed. Breakpoints are only available on
NURBS and bezier surfaces and curves.

Query if breakpoints are displayed.

`isShowingPrimProfiles()` → `bool`

Query if profile curves are shown, on NURBS surfaces only.

Query if profile curves are shown, on NURBS surfaces only.

`isShowingPrimProfileNumbers()` → `bool`

Query if profile curve numbers are shown, on NURBS surfaces only. Each
profile curve has an index from 0 to #profiles-1.

Query if profile curve numbers are shown, on NURBS surfaces only.

`isShowingPrimBackfaces()` → `bool`

Query if backfacing polygons are tinted to distinguish them from front facing polygons.

Query if backfacing polygons are tinted to distinguish them from front facing polygons.

`isShowingVertexMarkers()` → `bool`

Query if vertex markers are shown. Vertex markers are inset into their
polygon slightly, for ease of selection and selection display. The markers
are small hollow squares. Not all primitive types have vertex markers.

Query if vertex markers are shown.

`isShowingVertexNumbers()` → `bool`

Query if vertex numbers are shown. Each vertex on a polygon or mesh is
numbered 0 to #edges-1.

Query if vertex numbers are shown.

`isShowingVertexNormals()` → `bool`

Query if vertex normals are shown. If the geometry does not have vertex
normals, they will not be shown. The base of the vertex normal is inset
slightly into its polygon to make it easier to see which polygon the normal
is influencing.

Query if vertex normals are shown.

`isShowingVertexUVs()` → `bool`

Query if vertex UV texture coordinates are shown. If the geometry does not
have vertex texture coordinates, no numbers will appear. The “(u,v)”
display is offset into the polygon to avoid overlapping with other vertex
UV coordinates at the same point.

Query if vertex UV texture coordinates are shown.

`isShowingUVBackfaces()` → `bool`

Query if UV Backface highlighting is enabled in the UV view.
Highlight polygons that are facing away, as the texture will appear
backwards on these polygons.

Query if UV Backface highlighting is enabled in the UV view.

`isShowingUVOverlap()` → `bool`

Query if the UV overlap is shown in the UV texture viewport. UV areas that
reuse the same UV coordinates will be highlighted.

Query if the UV overlap is shown in the UV texture viewport.

`showPointMarkers(on)`

Show or hide point markers.

Show or hide point markers.

`showPointNumbers(on)`

Show or hide point numbers.

Show or hide point numbers.

`showPointNormals(on)`

Show or hide point normals.

Show or hide point normals.

`showPointUVs(on)`

Show or hide point UVs. If the geometry does not have point UVs, nothing
will be displayed (ie. no UVs or vertex UVs).

Show or hide point UVs.

`showPointPositions(on)`

Show or hide point position text display, drawn by each point.

Show or hide point position text display, drawn by each point.

`showPointTrails(on)`

Show or hide point trails on all points. Geometry must have a velocity
attribute `v`.

Show or hide point trails on all points.

`showCoincidentPoints(on)`

Enable or disable coincident point detection. Orange points markers and a
duplicate count are placed where coincident points are detected.

Coincident point detection has affects viewport performance more
significantly than other markers. It is best used when zoomed in on an
area of the geometry for dense meshes, to avoid false positives.

Note

Coincident point detection has affects viewport performance more
significantly than other markers. It is best used when zoomed in on an
area of the geometry for dense meshes, to avoid false positives.

Enable or disable coincident point detection.

`showPrimHulls(on)`

Enable or disable primitive hulls. Only certain primitive types have hulls,
such as NURBS, volumes, agents, and bezier curves.

Enable or disable primitive hulls.

`showPrimNumbers(on)`

Enable or disable the display of primitive numbers, which are shown in
the middle of the primitive.

Enable or disable the display of primitive numbers, which are shown in
the middle of the primitive.

`showPrimNormals(on)`

Enable or disable primitive face normals. This shows the face normals of
polygons, not the value of a primitive `N` attribute.

Enable or disable primitive face normals.

`showPrimBreakpoints(on)`

Enable or disable breakpoints display. Breakpoints are only available on
NURBS and bezier surfaces and curves, and appear as hollow circles along
the isoparms.

Enable or disable breakpoints display.

`showPrimProfiles(on)`

Enable or disable profile curve display on NURBS surfaces.

Enable or disable profile curve display on NURBS surfaces.

`showPrimProfileNumbers(on)`

Enable or disable profile curve number display on NURBS surfaces. Each
profile on a NURBS surface has an index from 0 to #profiles-1.

Enable or disable profile curve number display on NURBS surfaces.

`showPrimBackfaces(on)`

Enable to tint backfacing polygons to distinguish them from front facing polygons.

Enable to tint backfacing polygons to distinguish them from front facing polygons.

`showVertexMarkers(on)`

Enable or disable vertex markers. Vertex markers are drawn as small squares
inset into its parent polygon slightly.

Enable or disable vertex markers.

`showVertexNumbers(on)`

Enable or disable vertex numbers. Vertex numbers are drawn as numbers
inset into its parent polygon slightly, ranging 0 to #edges-1.

Enable or disable vertex numbers.

`showVertexNormals(on)`

Enable or disable vertex normal display. Vertex normals are drawn inset
into its parent polygon slightly. The geometry must have vertex normals
to be shown (vertex `N`).

Enable or disable vertex normal display.

`showVertexUVs(on)`

Enable or disable vertex UV texture display. Vertex UVs are drawn inset
into its parent polygon. The geometry must have vertex texture coordinates
to be shown (vertex `uv`).

Enable or disable vertex UV texture display.

`showUVBackfaces(on)`

Enable or disable UV backface highlighting in the UV viewport.
Backfacing polygons would have the texture displayed on them backwards,
from the point of view of the background image in the UV viewport.

Enable or disable UV backface highlighting in the UV viewport.

`showUVOverlap(on)`

Enable or disable highlighting of UV overlap. Areas of the texture that
would be share the same UVs are highlighted.

Enable or disable highlighting of UV overlap.

`setPointMarkerVisibility(visibility)`

Controls how point markers are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only markers for selected points are
  shown.
- `hou.markerVisibility.AroundPointer`: Markers close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Markers under the mouse cursor are
  shown.

Controls how point markers are shown when displayed.

`setPointNumberVisibility(visibility)`

Controls how point numbers are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only numbers for selected points are
  shown.
- `hou.markerVisibility.AroundPointer`: Numbers close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Numbers under the mouse cursor are
  shown.

Controls how point numbers are shown when displayed.

`setPointNormalVisibility(visibility)`

Controls how point normals are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only normals for selected points are
  shown.
- `hou.markerVisibility.AroundPointer`: Normals close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Normals under the mouse cursor are
  shown.

Controls how point normals are shown when displayed.

`setPointUVVisibility(visibility)`

Controls how point UVs are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only UVs for selected points are
  shown.
- `hou.markerVisibility.AroundPointer`: UVs close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: UVs under the mouse cursor are
  shown.

Controls how point UVs are shown when displayed.

`setPointPositionVisibility(visibility)`

Controls how point positions are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only positions for selected points are
  shown.
- `hou.markerVisibility.AroundPointer`: Positions close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Positions under the mouse cursor are
  shown.

Controls how point positions are shown when displayed.

`setPointTrailVisibility(visibility)`

Controls how point trails are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only trails for selected points are
  shown.
- `hou.markerVisibility.AroundPointer`: Trails close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Trails under the mouse cursor are
  shown.

Controls how point trails are shown when displayed.

`setPrimNumberVisibility(visibility)`

Controls how primitive numbers are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only numbers for selected primitives are
  shown.
- `hou.markerVisibility.AroundPointer`: Numbers close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Numbers under the mouse cursor are
  shown.

Controls how primitive numbers are shown when displayed.

`setPrimNormalVisibility(visibility)`

Controls how primitive face normals are shown when displayed.

- `hou.markerVisibility.Always`: All are shown.
- `hou.markerVisibility.Selected`: Only normals for selected primitives are
  shown.
- `hou.markerVisibility.AroundPointer`: Normals close to the 3D point the
  mouse cursor is currently over are shown.
- `hou.markerVisibility.UnderPointer`: Normals under the mouse cursor are
  shown.

Controls how primitive face normals are shown when displayed.

`setPrimBreakpointVisibility(visibility)`

Controls how primitive breakpoints are shown when displayed.

Controls how primitive breakpoints are shown when displayed.

`setVertexMarkerVisibility(visibility)`

Controls how vertex markers are shown when displayed.

Controls how vertex markers are shown when displayed.

`setVertexNumberVisibility(visibility)`

Controls how vertex numbers are shown when displayed.

Controls how vertex numbers are shown when displayed.

`setVertexNormalVisibility(visibility)`

Controls how vertex normals are shown when displayed.

Controls how vertex normals are shown when displayed.

`setVertexUVVisibility(visibility)`

Controls how vertex normals are shown when displayed.

Controls how vertex normals are shown when displayed.

`pointMarkerVisibility()` → `hou.markerVisibility`

Query the visibility setting of point markers.

Query the visibility setting of point markers.

`pointNumberVisibility()` → `hou.markerVisibility`

Query the visibility setting of point numbers.

Query the visibility setting of point numbers.

`pointNormalVisibility()` → `hou.markerVisibility`

Query the visibility setting of point normals.

Query the visibility setting of point normals.

`pointUVVisibility()` → `hou.markerVisibility`

Query the visibility setting of point UVs.

Query the visibility setting of point UVs.

`pointPositionVisibility()` → `hou.markerVisibility`

Query the visibility setting of point UVs.

Query the visibility setting of point UVs.

`pointTrailVisibility()` → `hou.markerVisibility`

Query the visibility setting of point trails.

Query the visibility setting of point trails.

`primNumberVisibility()` → `hou.markerVisibility`

Query the visibility setting of primitive numbers.

Query the visibility setting of primitive numbers.

`primNormalVisibility()` → `hou.markerVisibility`

Query the visibility setting of primitive normals.

Query the visibility setting of primitive normals.

`primBreakpointVisibility()` → `hou.markerVisibility`

Query the visibility setting of primitive breakpoints.

Query the visibility setting of primitive breakpoints.

`vertexMarkerVisibility()` → `hou.markerVisibility`

Query the visibility setting of vertex markers.

Query the visibility setting of vertex markers.

`vertexNumberVisibility()` → `hou.markerVisibility`

Query the visibility setting of vertex numbers.

Query the visibility setting of vertex numbers.

`vertexNormalVisibility()` → `hou.markerVisibility`

Query the visibility setting of vertex normals.

Query the visibility setting of vertex normals.

`vertexUVVisibility()` → `hou.markerVisibility`

Query the visibility setting of vertex UVs.

Query the visibility setting of vertex UVs.

`shadedMode()` → `hou.glShadingType`

Query the shading mode of the display set (`hou.glShadingType`):

- `hou.glShadingType.WireBoundingBox`: no geometry, only bounding box outline
- `hou.glShadingType.ShadedBoundingBox`: no geometry, solid bounding box
- `hou.glShadingType.Wire`: wireframe
- `hou.glShadingType.WireGhost`: wireframe with muted hidden lines
- `hou.glShadingType.HiddenLineInvisible`: wireframe with hidden lines
- `hou.glShadingType.HiddenLineGhost`: wireframe with solid constant faces
- `hou.glShadingType.MatCap`: shaded with a MatCap texture, ignores other lighting and shading.
- `hou.glShadingType.MatCapWire`: shaded MatCap texture, outlined polygons
- `hou.glShadingType.Flat`: shaded with primitive face normals
- `hou.glShadingType.FlatWire`: shaded with primitive face normals, outlined polygons
- `hou.glShadingType.Smooth`: shaded with point or vertex normals
- `hou.glShadingType.SmoothWire`: shaded with point or vertex normals, outlined polygons

Query the shading mode of the display set (hou.glShadingType):

`isShadingModeLocked()` → `bool`

Query if the shading mode is locked. When locked, changing the shading mode
in the viewport will not affect the look of geometry in this display set.

Query if the shading mode is locked.

`isUsingGhostedLook()` → `bool`

Query if the display set is ghosted. Ghosted geometry appears translucent
so that geometry behind it can be easily seen.

Query if the display set is ghosted.

`isUsingFadedLook()` → `bool`

Query if the display set is faded. Faded geometry suppresses the display
of geometry color.

Query if the display set is faded.

`isUsingXRay()` → `bool`

Query if the display set is drawn with XRay. XRay geometry will appear as
a faded wireframe behind other geometry that occludes it.

Query if the display set is drawn with XRay.

`isUsingLighting()` → `bool`

Query if lighting is used for this display set. When off, the geometry is
displayed without any lighting (often much brighter).

Query if lighting is used for this display set.

`isUsingUVMap()` → `bool`

Query if a UV map texture is used for visualizing UVs when a model has UVs but no material assignment.

Query if a UV map texture is used for visualizing UVs when a model has UVs but no material assignment.

`boundaryMode()` → `hou.boundaryDisplay`

Query which viewport types display 3D boundaries (`hou.boundaryDisplay`).

- `hou.boundaryDisplay.Off`:

  No 3D boundaries are displayed.
- `hou.boundaryDisplay.On`:

  3D boundaries are shown in all viewports.
- `hou.boundaryDisplay.View3D`:

  3D boundaries are shown in 3D viewports only.
- `hou.boundaryDisplay.ViewUV`: .

  3D boundaries are shown in UV viewports only.

Query which viewport types display 3D boundaries (hou.boundaryDisplay).

`uvBoundaryMode()` → `hou.boundaryDisplay`

Query which viewport types display UV boundaries (`hou.boundaryDisplay`).

- `hou.boundaryDisplay.Off`:

  No UV boundaries are displayed.
- `hou.boundaryDisplay.On`:

  UV boundaries are shown in all viewports.
- `hou.boundaryDisplay.View3D`:

  UV boundaries are shown in 3D viewports only.
- `hou.boundaryDisplay.ViewUV`: .

  UV boundaries are shown in UV viewports only.

Query which viewport types display UV boundaries (hou.boundaryDisplay).

`isToolbarLinked()` → `bool`

Query if the display set is linked to the right viewport toolbar. When
linked, clicking a display option button on this toolbar will affect the
corresponding option in this display set.

Query if the display set is linked to the right viewport toolbar.

`linkedToDisplaySet()` → `hou.displaySetType`

A display set can be linked to another display set, so that all of its
options are taken from that linked set rather than its own. This method
returns the display set this set is linked to. If it is not linked to
another set, it will return the its own set.

A display set can be linked to another display set, so that all of its
options are taken from that linked set rather than its own.

`isUniqueDisplaySet()` → `bool`

A display set can be linked to another display set, so that all of its
options are taken from that linked set rather than its own. This method
returns True if the display set is unique, in that it is not linked to
another display set, and False if the set refers to another display set.

A display set can be linked to another display set, so that all of its
options are taken from that linked set rather than its own.

`setShadedMode(shaded_mode)`

Sets the shading mode for this display set:

- `hou.glShadingType.WireBoundingBox`: no geometry, only bounding box outline
- `hou.glShadingType.ShadedBoundingBox`: no geometry, solid bounding box
- `hou.glShadingType.Wire`: wireframe
- `hou.glShadingType.WireGhost`: wireframe with muted hidden lines
- `hou.glShadingType.HiddenLineInvisible`: wireframe with hidden lines
- `hou.glShadingType.HiddenLineGhost`: wireframe with solid constant faces
- `hou.glShadingType.Flat`: shaded with primitive face normals
- `hou.glShadingType.FlatWire`: shaded with primitive face normals, outlined polygons
- `hou.glShadingType.Smooth`: shaded with point or vertex normals
- `hou.glShadingType.SmoothWire`: shaded with point or vertex normals, outlined polygons

Sets the shading mode for this display set:

`setShadingModeLocked(on)`

Locks the shading mode so that it cannot be changed by the user using the
Shading Mode menu in the viewport or the wireframe toggle hotkey. Passing
`False` unlocks the display set so that it follows the viewport’s shading
mode.

Locks the shading mode so that it cannot be changed by the user using the
Shading Mode menu in the viewport or the wireframe toggle hotkey.

`useGhostedLook(on)`

Make all geometry in the display set appear ghosted - slightly translucent.
This allows geometry behind the ghosted to seen and de-emphasizes the
ghosted geometry in the viewport. This is normal used to direct focus to
other geometry (displayed SOP within an object, for example).

Make all geometry in the display set appear ghosted - slightly translucent.

`useFadedLook(on)`

Suppress geometry color (Cd attribute, point, primitive, or vertex) on the
geometry in the display set.

Suppress geometry color (Cd attribute, point, primitive, or vertex) on the
geometry in the display set.

`useXRay(on)`

Draw the geometry in the display set as XRay, which draws the geometry
normally if not occluded, and as a dimmed wireframe where occluded by other
geometry.

Draw the geometry in the display set as XRay, which draws the geometry
normally if not occluded, and as a dimmed wireframe where occluded by other
geometry.

`useUVMap(on)`

Use a UV map texture for visualizing UVs when a model has UVs but no material assignment.

Use a UV map texture for visualizing UVs when a model has UVs but no material assignment.

`useLighting(on)`

Enable lighting for the geometry in the display set. This works in
conjunction with the global lighting mode in the viewport. Both this option
and the global lighting mode must be set to a lighting mode in order to
see lighting (ie, enabling Lighting on this display set will not cause it
to be lit if the global viewport mode is “No Lighting”).

Enable lighting for the geometry in the display set.

`setBoundaryMode(hou.boundaryDisplay)`

Set the viewport types that highlight 3D boundaries for the geometry in the display set.

- `hou.boundaryDisplay.Off`:

  No 3D boundaries are displayed.
- `hou.boundaryDisplay.On`:

  3D boundaries are shown in all viewports.
- `hou.boundaryDisplay.View3D`:

  3D boundaries are shown in 3D viewports only.
- `hou.boundaryDisplay.ViewUV`: .

  3D boundaries are shown in UV viewports only.

Set the viewport types that highlight 3D boundaries for the geometry in the display set.

`setUVBoundaryMode(hou.boundaryDisplay)`

Set viewport types that highlight UV boundaries for the geometry in the display set.

- `hou.boundaryDisplay.Off`:

  No UV boundaries are displayed.
- `hou.boundaryDisplay.On`:

  UV boundaries are shown in all viewports.
- `hou.boundaryDisplay.View3D`:

  UV boundaries are shown in 3D viewports only.
- `hou.boundaryDisplay.ViewUV`: .

  UV boundaries are shown in UV viewports only.

Set viewport types that highlight UV boundaries for the geometry in the display set.

`setToolbarLinked(on)`

Link the display set’s options to the option toggles in the right viewport
toolbar. When linked, clicking a display option button on this toolbar
will affect the corresponding option in this display set.

Link the display set’s options to the option toggles in the right viewport
toolbar.

`setLinkToDisplaySet(view_display_set)`

Link this display set to the settings of another display set. This
display set’s option settings are then ignored, and the other sets
are used in their place. Linking a set to itself restores its own settings.

- `hou.displaySetType.SceneObject`
- `hou.displaySetType.SelectedObject`
- `hou.displaySetType.GhostObject`
- `hou.displaySetType.DisplayModel`
- `hou.displaySetType.CurrentModel`
- `hou.displaySetType.TemplateModel`

Link this display set to the settings of another display set.

`setUniqueDisplaySet(on)`

When True, remove any link from this display set to another display
set. Its own settings will be used. Passing False has no effect;
use `setLinkToDisplaySet` to link this set to another display set.

When True, remove any link from this display set to another display
set.

---

# hou.GeometryViewportSettings

_Kind: unknown_



[hou](index.html)

# hou.GeometryViewportSettings class

A collection of settings controlling a viewport’s view of the scene (such as the view angle and whether different guides are displayed). Many of this object’s methods correspond to settings in the Display Options dialog.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Camera](#camera)   - [Markers](#markers)   - [Guides](#guides)   - [Geometry](#geometry)   - [Scene](#scene)   - [Viewport](#viewport)   - [Effects](#effects)   - [Fog](#fog)   - [Grid](#grid)   - [Grid](#grid)   - [Background](#background)   - [Texture](#texture)   - [Optimize](#optimize) |

## Overview 

To access a viewport, you must first get a reference to a Scene Viewer pane tab. See the following methods:

[hou.ui.paneTabOfType](ui.html#paneTabOfType)

Use `hou.ui.paneTabOfType(hou.paneTabType.SceneViewer)` to get a reference to a Scene Viewer pane tab in the current pane layout. If the current layout has no Scene Viewer pane tab, this returns `None`.

To be more precise about which viewer you grab in a possible multi-viewer layout, see also [hou.ui.curDesktop](ui.html#curDesktop) to get a [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") object representing the current pane layout, and [hou.Desktop.sceneViewers](Desktop.html#sceneViewers) to get a list of scene viewer pane tabs in the current layout.

Once you have a reference to a [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") pane object, you can use it to access the viewer pane’s viewport or viewports. See the following methods:

[hou.SceneViewer.viewports](SceneViewer.html#viewports)

Returns a list of the viewports in the viewer pane.

[hou.SceneViewer.findViewport](SceneViewer.html#findViewport)

Gets a single viewport by name, for example `"Top"`.

[hou.SceneViewer.selectedViewport](SceneViewer.html#selectedViewport)

Gets the currently “selected” viewport. The user can select a viewport by pressing `Space` + `N` in the viewport. The view menus in the upper right corner are drawn brighter in the selected viewport.

You can then get a `GeometryViewportSettings` object for the viewport by calling [hou.GeometryViewport.settings](GeometryViewport.html#settings).

Tip

Some of the more commonly-used methods, such as setting the view to look through a camera, are duplicated on the [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.") object for convenience.

## Methods 

## Camera 

`setCamera(camera_node)`

Makes the viewport look through the given camera node.

Makes the viewport look through the given camera node.

`camera()` → ObjNode or None

Return the camera or light node that the viewport is looking through.
Return None if the viewport is not looking through a camera or light node.

Return the camera or light node that the viewport is looking through.

`saveViewToCamera(camera_node)`

Saves the viewport’s current view into the given camera node. It does this
by setting the camera’s transform parameters to match the viewport’s view
transform matrix.

Saves the viewport’s current view into the given camera node.

## Markers 

`displaySet(display_set)` → [hou.GeometryViewportDisplaySet](GeometryViewportDisplaySet.html "A Display Set represents a group of 3D viewport display options that apply to a particular context of geometry.")

Returns the [hou.GeometryViewportDisplaySet](GeometryViewportDisplaySet.html "A Display Set represents a group of 3D viewport display options that apply to a particular context of geometry.") object associated with `display_set`, which must be a type of [hou.displaySetType](displaySetType.html "Enum of viewport geometry contexts."). A display set describes a certain category of displayed geometry (for example, “templated geometry”, or “current (selected) geometry”). The associated `GeometryViewportDisplaySet` object lets you customize how that category of geometry is drawn in the viewport, for example wireframe/shaded, showing point numbers, and so on.

Returns the hou.GeometryViewportDisplaySet object associated with display\_set, which must be a type of hou.displaySetType.

`setUVMapTexture(uv)`

Set the file path of the texture map used to visualize UVs when geometry has a UV attribute but no material assigned.

Set the file path of the texture map used to visualize UVs when geometry has a UV attribute but no material assigned.

`uvMapTexture()` → `str`

Return the file path of the texture map used to visualize UVs when geometry has a UV attribute but no material assigned.

Return the file path of the texture map used to visualize UVs when geometry has a UV attribute but no material assigned.

`setUVMapScale(scale)`

Set the UV scaling factor for the UV Map when visualizing UVs. It defaults to 1.

Set the UV scaling factor for the UV Map when visualizing UVs.

`uvMapScale()` → `float`

Returns the UV scaling factor for the UV Map when visualizing UVs.

Returns the UV scaling factor for the UV Map when visualizing UVs.

## Guides 

`enableGuide(guide, on)`

Show or hide a guide. The guide argument must be a type of [hou.viewportGuide](viewportGuide.html "Viewport guides").

Show or hide a guide.

`guideEnabled(guide)` → `bool`

Test if a guide is visible. The guide argument must be a type of [hou.viewportGuide](viewportGuide.html "Viewport guides").

Test if a guide is visible.

`normalScale()` → `float`

Query the scale applied to the length of normal decorations.

Query the scale applied to the length of normal decorations.

`setNormalScale(normal_scale)`

Set a scale factor for the display of normals to increase or decrease
their length.

Set a scale factor for the display of normals to increase or decrease
their length.

`vectorScale()` → `float`

Query the scale applied to the length of vector decorations.

Query the scale applied to the length of vector decorations.

`setVectorScale(scale)`

Set the scale applied to vector decorations, to make them longer or
shorter.

Set the scale applied to vector decorations, to make them longer or
shorter.

`pointMarkerSize()` → `float`

Queries the size of point marker decorations, in pixels.

Queries the size of point marker decorations, in pixels.

`setPointMarkerSize(point_size)`

Set the size of point marker decorations, in pixels.

Set the size of point marker decorations, in pixels.

`originGnomonSize()` → `float`

Queries the world size of the gnomon axes that appear at the world origin.

Queries the world size of the gnomon axes that appear at the world origin.

`setOriginGnomonSize(size)`

Sets the world size of the gnomon axes that appear at the world origin.

Sets the world size of the gnomon axes that appear at the world origin.

`floatingGnomonSize()` → `float`

Queries the size of the gnomon axes that appear in the corner of the 3D viewport.

Queries the size of the gnomon axes that appear in the corner of the 3D viewport.

`setFloatingGnomonSize(size)`

Sets the world size of the gnomon axes that appear in the corner of the 3D viewport.

Sets the world size of the gnomon axes that appear in the corner of the 3D viewport.

`geometryInfo()` → `hou.viewportGeometryInfo`

Queries the current geometry information display setting:

- `hou.viewportGeometryInfo.Off`: No information displayed.
- `hou.viewportGeometryInfo.SelectedOnly`: only display information if something is selected.
- `hou.viewportGeometryInfo.Always`: Always display information.

Queries the current geometry information display setting:

`geometryInfo(hou.viewportGeometryInfo)`

Queries the current geometry information display setting:

- `hou.viewportGeometryInfo.Off`: No information displayed.
- `hou.viewportGeometryInfo.SelectedOnly`: only display information if something is selected.
- `hou.viewportGeometryInfo.Always`: Always display information.

Queries the current geometry information display setting:

`handleHighlight()` → `hou.viewportHandleHighlight`

Queries the size of the handle highlight when the mouse is over a handle part:

- `hou.viewportHandleHighlight.Off`: Handles do not show highlights.
- `hou.viewportHandleHighlight.Small`: Handles have a subtle highlight.
- `hou.viewportHandleHighlight.Normal`: Handles use their default highlight, which is twice the width of the small highlight.

Queries the size of the handle highlight when the mouse is over a handle part:

`handleHighlight(hou.viewportHandleHighlight)`

Sets the size of the handle highlight when the mouse is over a handle part:

- `hou.viewportHandleHighlight.Off`: Handles do not show highlights.
- `hou.viewportHandleHighlight.Small`: Handles have a subtle highlight.
- `hou.viewportHandleHighlight.Normal`: Handles use their default highlight, which is twice the width of the small highlight.

Sets the size of the handle highlight when the mouse is over a handle part:

`closureSelection()` → `hou.viewportClosureSelection`

Queries the current closure selection display. A Closure selection is shown
on a primitive when any part of that primitive is selected.

- `hou.viewportClosureSelection.Hide`: Do not show closure selections.
- `hou.viewportClosureSelection.HullPrimitives`: Only show closure selections on primitives that have hulls which are disconnected from the tessellated surface or curve (such as a NURBS surface).
- `hou.viewportClosureSelection.Show`: Show closure selections on all primitive types.

Queries the current closure selection display.

`closureSelection(hou.viewportClosureSelection)`

Change the closure selection display setting. A Closure selection is shown
on a primitive when any part of that primitive is selected.

- `hou.viewportClosureSelection.Hide`: Do not show closure selections.
- `hou.viewportClosureSelection.HullPrimitives`: Only show closure selections on primitives that have hulls which are disconnected from the tessellated surface or curve (such as a NURBS surface).
- `hou.viewportClosureSelection.Show`: Show closure selections on all primitive types.

Change the closure selection display setting.

`guideFontSize()` → `hou.viewportGuideFont`

Query the current size of the font used for text decorations.

- `hou.viewportGuideFont.Tiny`: Smallest font size available.
- `hou.viewportGuideFont.Small`: Slightly more compact font than medium.
- `hou.viewportGuideFont.Medium`: Default font size.
- `hou.viewportGuideFont.Large`: Large font size suitable for high DPI displays.

Query the current size of the font used for text decorations.

`guideFontSize(hou.viewportGuideFont)`

Query the current size of the font used for text decorations.

- `hou.viewportGuideFont.Tiny`: Smallest font size available.
- `hou.viewportGuideFont.Small`: Slightly more compact font than medium.
- `hou.viewportGuideFont.Medium`: Default font size.
- `hou.viewportGuideFont.Large`: Large font size suitable for high DPI displays.

Query the current size of the font used for text decorations.

`offsetVertexMarkers()` → `bool`

When enabled, vertex markers and normals are inset into the polygon so they can be selected independently when part of a seamless mesh. When disabled, the markers and normals are placed at the actual vertex, potentially overlapping.

When enabled, vertex markers and normals are inset into the polygon so they can be selected independently when part of a seamless mesh.

`setOffsetVertexMarkers(enable)`

When enabled, vertex markers and normals are inset into the polygon so they can be selected independently when part of a seamless mesh. When disabled, the markers and normals are placed at the actual vertex, potentially overlapping.

When enabled, vertex markers and normals are inset into the polygon so they can be selected independently when part of a seamless mesh.

## Geometry 

`levelOfDetail(value)`

Sets the level of detail used for tessellating geometry, such as NURBS
surfaces and curves, subdivision curves, primitive sphere, tubes, and
circles. 1 is the normal setting, 0 is very coarse, 2+ is finer

Sets the level of detail used for tessellating geometry, such as NURBS
surfaces and curves, subdivision curves, primitive sphere, tubes, and
circles.

`levelOfDetail()` → `double`

Query the current level of detail used for tessellating geometry.

Query the current level of detail used for tessellating geometry.

`volumeQuality(viewportVolumeQuality)`

Set the volume display quality.

- `hou.viewportVolumeQuality.VeryLow`: Very fast, low quality preview
- `hou.viewportVolumeQuality.Low`: Fewer slices than Normal for speed
- `hou.viewportVolumeQuality.Normal`: Good quality vs. speed setting.
- `hou.viewportVolumeQuality.High`: Large number of slices with jittering

Set the volume display quality.

`volumeQuality()` → `hou.viewportVolumeQuality`

Query the volume display quality.

- `hou.viewportVolumeQuality.VeryLow`: Very fast, low quality preview
- `hou.viewportVolumeQuality.Low`: Fewer slices than Normal for speed
- `hou.viewportVolumeQuality.Normal`: Good quality vs. speed setting.
- `hou.viewportVolumeQuality.High`: Large number of slices with jittering

Query the volume display quality.

`volumeAmbientShadows(shadows)`

Set the default intensity of self-shadowing for fog volumes from ambient
light sources. This default is overridden by the `volvis_ambientshadows`
detail attribute. Note that the default headlight is treated as an ambient
source by fog volumes.

Set the default intensity of self-shadowing for fog volumes from ambient
light sources.

`volumeAmbientShadows()` → `double`

Query the default intensity of self-shadowing for fog volumes from ambient
light sources.

Query the default intensity of self-shadowing for fog volumes from ambient
light sources.

`volumeBSplines(use_bsplines)`

Controls how the viewport reads volume values. Low resolution volumes may
appear blocky when use of b-spline interpolation is disabled. The argument
has to be one of the following options.

- `hou.viewportVolumeBSplines.Off`: the viewport will never use higher-order
  volume interpolation. This is the fastest to draw, but low resolution
  volumes may appear blocky in the viewport.
- `hou.viewportVolumeBSplines.NonInteractive`: the viewport will use the
  higher-order interpolation when not interacting with the viewport. This mode
  falls back to linear interpolation while interacting with the viewport to
  speed up draws.
- `hou.viewportVolumeBSplines.On`: the viewport will always use higher-order
  volume interpolation. This is the slowest, highest quality option.

Note

The equivalent setting in the
[viewport display options](../../ref/windows/displayopts_3d.html) can be found in
the **Geometry** tab and is labelled **Volume Filtering**.

Controls how the viewport reads volume values.

`volumeBSplines()` → `hou.viewportVolumeBSplines`

Query if higher order interpolation is used by the viewport to draw fog
volumes.

- `hou.viewportVolumeBSplines.Off`: the viewport will never use higher-order
  volume interpolation. This is the fastest to draw, but low resolution
  volumes may appear blocky in the viewport.
- `hou.viewportVolumeBSplines.NonInteractive`: the viewport will use the
  higher-order interpolation when not interacting with the viewport. This mode
  falls back to linear interpolation while interacting with the viewport to
  speed up draws.
- `hou.viewportVolumeBSplines.On`: the viewport will always use higher-order
  volume interpolation. This is the slowest, highest quality option.

Note

The equivalent setting in the
[viewport display options](../../ref/windows/displayopts_3d.html) can be found in
the **Geometry** tab and is labelled **Volume Filtering**.

Query if higher order interpolation is used by the viewport to draw fog
volumes.

`volumeWireAsPoints(as_points)`

Draw volumes as a point field when in wireframe modes if enabled,
wireframe bounding box only otherwise.

Draw volumes as a point field when in wireframe modes if enabled,
wireframe bounding box only otherwise.

`volumeWireAsPoints()` → `bool`

Query if volumes are currently drawn as a point field in wireframe.

Query if volumes are currently drawn as a point field in wireframe.

`polygonConvexQuality(quality)`

Set the polygon convexer quality to high quality (`true`) or fast (`false`).
High quality redoes the convexing if the topology or point positions change.
Fast only redoes the convexing if topology changes.

Set the polygon convexer quality to high quality (true) or fast (false).

`polygonConvexQuality()` → `bool`

Query the polygon convexing quality, `true` for high quality and `false`
for fast convexing.

Query the polygon convexing quality, true for high quality and false
for fast convexing.

`subdivsionLimit(limit_in_millions)`

Limit the subdivision levels so that no more than `limit\_in\_millions' polygons are produced by the subdivision. Lower values may be needed for weak graphics hardware.

Limit the subdivision levels so that no more than `limit\_in\_millions' polygons are produced by the subdivision.

`subdivsionLimit()` → `int`

Returns the current subdivision polygon limit, in millions of polygons.

Returns the current subdivision polygon limit, in millions of polygons.

`wireWidth(width)`

Set the width of lines drawn for wireframe and wire-over-shaded modes.
Lines in wireframe modes is limited to the line width range of the graphics
hardware. Polygon outlines in wire-over-shaded mode can be any width,
though very thick lines begin to show artifacts near vertices.

Set the width of lines drawn for wireframe and wire-over-shaded modes.

`wireWidth()` → `double`

Query the width of lines drawn for wireframe and wire-over-shaded modes.

Query the width of lines drawn for wireframe and wire-over-shaded modes.

`wireBlend(blend)`

Set the blend factor between wires and the surface in wire-over-shaded
modes. Values close to 0 produce very faint lines, values closer to 1
produce solid lines. This has no effect in pure wireframe modes.

Set the blend factor between wires and the surface in wire-over-shaded
modes.

`wireBlend()` → `double`

Query the blend factor between wires and the surface in wire-over-shaded
modes. Values close to 0 produce very faint lines, values closer to 1
produce solid lines.

Query the blend factor between wires and the surface in wire-over-shaded
modes.

`interiorWireAlpha(alpha)`

Set the dimness of the interior wires in a tet mesh. Outer wires are
drawn normally, inner wires are dimmed. This only affects tet meshes in
wireframe mode.

Set the dimness of the interior wires in a tet mesh.

`interiorWireAlpha()` → `double`

Query the dimness of the interior wires in a tet mesh. Outer wires are
drawn normally, inner wires are dimmed. This only affects tet meshes in
wireframe mode.

Query the dimness of the interior wires in a tet mesh.

`shadeOpenCurves(shade)`

Globally enable or disable shaded open curves. The object parameter
**Shade Open Curves in Viewport** must also be enabled in order for this
to affect curves in the object. When on, curves are drawn as ribbons with
their thickness driven by the `width` attribute. Otherwise they are drawn
as lines.

Globally enable or disable shaded open curves.

`shadeOpenCurves()` → `bool`

Query if shaded open curves are enabled or not.

Query if shaded open curves are enabled or not.

`selectWireframeAsSolid(as_solid)`

Enable or disable selection of wireframe polygons by their face. When on,
a wireframe polygon can be selected by clicking on its face even though
the face not actually drawn. When off, the polygon can only be selected
by clicking on or near its edges in wireframe mode.

Enable or disable selection of wireframe polygons by their face.

`selectWireframeAsSolid()` → `bool`

Query if selection of wireframe polygons is done by face (`true`) or
edge (`false`).

Query if selection of wireframe polygons is done by face (true) or
edge (false).

`setWireOverPackedGeo(wire_over_packed)`

Show polygon outlines on meshes in packed geometry when drawing a wire-over-shaded mode. Disabling this hides the outlines on packed geometry, making meshes appear as a single shape, which packed geometry technically is.

Show polygon outlines on meshes in packed geometry when drawing a wire-over-shaded mode.

`wireOverPackedGeo()` → `bool`

Query if polygon outlines are visible on packed geometry when a wire-over-shaded mode is active.

Query if polygon outlines are visible on packed geometry when a wire-over-shaded mode is active.

`particleDisplayType(viewportParticleDisplay)`

Set the default particle display.

- `hou.viewportParticleDisplay.Points`: Constant sized point marker, with the diameter specified by `particlePointSize`. This marker is unaffected by `pscale`.
- `hou.viewportParticleDisplay.Pixels`: Single pixel drawn for a particle.
- `hou.viewportParticleDisplay.Lines`: Streak trail plus marker.
- `hou.viewportParticleDisplay.Discs`: World-space circle, affected by `pscale` or `discSize`.

Set the default particle display.

`particleDisplayType()` → `hou.viewportParticleDisplay`

Query the default particle display.

- `hou.viewportParticleDisplay.Points`: Constant sized point marker, with the diameter specified by `particlePointSize`. This marker is unaffected by `pscale`.
- `hou.viewportParticleDisplay.Pixels`: Single pixel drawn for a particle.
- `hou.viewportParticleDisplay.Lines`: Streak trail plus marker.
- `hou.viewportParticleDisplay.Discs`: World-space circle, affected by `pscale` or `discSize`.

Query the default particle display.

`allowParticleSprites(sprites)`

Draw particles as sprites when sprite attributes are detected on the
particle (`sprite*` or `shop_materialpath`).

Draw particles as sprites when sprite attributes are detected on the
particle (sprite\* or shop\_materialpath).

`allowParticleSprites()` → `bool`

Query if particles are drawn as sprites when sprite attributes are
detected on the particle (`sprite*` or `shop_materialpath`).

Query if particles are drawn as sprites when sprite attributes are
detected on the particle (sprite\* or shop\_materialpath).

`particlePointSize(size)`

Set the point diameter for particles drawn as `Points` or `Lines`. This
is in screen pixels, not world space units.

Set the point diameter for particles drawn as Points or Lines.

`particlePointSize()` → `double`

Query the point diameter for particles drawn as `Points` or `Lines`.

Query the point diameter for particles drawn as Points or Lines.

`particleDiscSize(size)`

Set the disc diameter for particles drawn as `Discs` or `Sprites` if
the `pscale` attribute does not exist. This is specified in world-space
units.

Set the disc diameter for particles drawn as Discs or Sprites if
the pscale attribute does not exist.

`particleDiscSize()` → `double`

Query the disc diameter for particles drawn as `Discs` or `Sprites` if
the `pscale` attribute does not exist. This is specified in world-space
units.

Query the disc diameter for particles drawn as Discs or Sprites if
the pscale attribute does not exist.

`orientDiscToNormal(n_orient)`

Set if discs and sprites are oriented to the normal (`true`) or not.
The normal will be orthogonal to the disc (they will face in that
direction).

Set if discs and sprites are oriented to the normal (true) or not.

`orientDiscToNormal()` → `bool`

Queries if discs and sprites are oriented to the normal (`true`) or not.
The normal will be orthogonal to the disc (they will face in that
direction).

Queries if discs and sprites are oriented to the normal (true) or not.

`spriteTextureLimit(max_res)`

Set the maximum texture resolution for sprites. This is primarily a
performance vs. quality trade-off option. Larger sprites look better but
may cause slowdowns for large particle systems.

Set the maximum texture resolution for sprites.

`spriteTextureLimit()` → tuple of `int`

Query the maximum texture resolution for sprites. This is primarily a
performance vs. quality trade-off option. Larger sprites look better but
may cause slowdowns for large particle systems.

Query the maximum texture resolution for sprites.

`pointInstancing(enable)`

Enable or disable point instancing globally. Point instancing is done
with the [![](../../icons/OBJ/geo.svg)Instance Object](../../nodes/obj/instance.html "Instance Objects can instance other geometry, light, or even subnetworks of objects."). When enabled, geometry
will be instanced on the points of the instance object. When disabled,
the instanced objects' geometry will appear instead.

Enable or disable point instancing globally.

`pointInstancing()` → `bool`

Query if point instancing is globally enabled.

Query if point instancing is globally enabled.

`pointInstancingPercent(show_instances)`

Set the percentage of instances shown in the viewport for point instancing
(0-100%). Culled instances will be replaced by stand-in geometry,
specified by `instanceStandInGeometry`.

Set the percentage of instances shown in the viewport for point instancing
(0-100%).

`pointInstancingPercent()` → `double`

Query the percentage of instances shown in the viewport for point
instancing.

Query the percentage of instances shown in the viewport for point
instancing.

`pointInstancingLimit(millions_of_instances)`

Set a limit on the number of polygons that instancing geometry can generate,
in millions of polygons. Any instancing that produces more polygons than
this limit will have a certain percentage of instances culled to remain
below the limit. Culled instances are replaced by the stand-in geometry.
Setting this limit too high can cause the graphics driver to reset.

Set a limit on the number of polygons that instancing geometry can generate,
in millions of polygons.

`pointInstancingLimit()` → `int`

Query the current polygon limit for instancing.

Query the current polygon limit for instancing.

`instanceStandInGeometry(viewportStandInGeometry)`

Set the stand-in geometry for culled instances. This applies to both
instances culled by the instancing percent and the instancing polygon limit.

- `hou.viewportStandInGeometry.DisplayOff`: Show nothing for culled instances.
- `hou.viewportStandInGeometry.LocationMarker`: Show a location marker at the local space origin of each instanced.
- `hou.viewportStandInGeometry.BoundingBox`: Show the culled instances' bounding boxes.

Set the stand-in geometry for culled instances.

`instanceStandInGeometry()` → `hou.viewportStandInGeometry`

Query the current stand-in geometry for culled instances.

- `hou.viewportStandInGeometry.DisplayOff`: Show nothing for culled instances.
- `hou.viewportStandInGeometry.LocationMarker`: Show a location marker at the local space origin of each instanced.
- `hou.viewportStandInGeometry.BoundingBox`: Show the culled instances' bounding boxes.

Query the current stand-in geometry for culled instances.

`autoGenerateVertexNormals(vertex)`

Enable the generation of vertex normals on geometry without normals, instead
of point normals. This is recommended for geometry with hard edges, such
as boxes. If disabled, generate point normals instead (somewhat faster).

Enable the generation of vertex normals on geometry without normals, instead
of point normals.

`autoGenerateVertexNormals()` → `bool`

Query if vertex normals are produced when geometry is missing normals. If
false, point numbers are produced.

Query if vertex normals are produced when geometry is missing normals.

`vertexNormalCuspAngle(angle)`

Set the cusp angle for vertex normal generation. Any shared edge between
polygons will be considered a hard edge if the polygon faces differ by more
than this angle, otherwise the normals will be smooth over the edge.

Set the cusp angle for vertex normal generation.

`vertexNormalCuspAngle()` → `double`

Query the cusp angle for vertex normal generation. Any shared edge between
polygons will be considered a hard edge if the polygon faces differ by more
than this angle, otherwise the normals will be smooth over the edge.

Query the cusp angle for vertex normal generation.

`vertexNormalLimit(millions_of_polys)`

Set the polygon limit for generating vertex normals, in millions of
polygons. Vertex normals are more expensive to compute than point normals,
especially for large models. Any model with more polygons than the limit
will have point normals generated instead of vertex normals.

To work around this, either raise the limit or use a
[![](../../icons/SOP/normal.svg)Normal SOP](../../nodes/sop/normal.html "Computes surface normal attribute.") to generate vertex normals on the geometry.

Set the polygon limit for generating vertex normals, in millions of
polygons.

`vertexNormalLimit()` → `int`

Query the polygon limit for generating vertex normals, in millions of
polygons.

Query the polygon limit for generating vertex normals, in millions of
polygons.

## Scene 

`setSceneAntialias(aalevel)`

Sets the viewports full-scene antialiasing level to one of 1, 2, 4, 8, 16,
32, 64, or 128. This represents the number of samples rendered to produce a
higher quality image. Higher numbers produce better antialiasing, but
this can affect the viewport’s rendering performance. Some graphics hardware
only support a subset of these modes (eg. up to 8 or 32).

Sets the viewports full-scene antialiasing level to one of 1, 2, 4, 8, 16,
32, 64, or 128.

`sceneAntialias()`

Returns the number of samples used to antialias the viewport. Possible
values are 1 (no antialiasing), 2, 4 (default for most hardware), 8, 16,
32, 64, or 128.

Returns the number of samples used to antialias the viewport.

`setHdrRendering(hdr)`

Enable High Dynamic Range (HDR) rendering, which uses a 16b FP rendering surface. When off, regular 8b rendering is used.

Enable High Dynamic Range (HDR) rendering, which uses a 16b FP rendering surface.

`hdrRendering()` → `bool`

Queries if High Dynamic Range (HDR) rendering is enabled.

Queries if High Dynamic Range (HDR) rendering is enabled.

`setXrayDrawing(global_enable)`

Globally enable or disable X-ray drawing. Object must have their X-ray flag set in order to render as X-ray. X-ray causes the object to be visible when occluded.

Globally enable or disable X-ray drawing.

`xrayDrawing()` → `bool`

Query if X-ray drawing is enabled globally.

Query if X-ray drawing is enabled globally.

`setXrayQuality(quality)`

Enable high-quality X-ray rendering, which draws X-rayed objects as dimmed shaded surfaces when occluded, with up to 8 levels of overlap between X-rayed objects. This looks better but takes longer to render. Regular X-ray rendering displays X-ray objects as wireframe when occluded.

Enable high-quality X-ray rendering, which draws X-rayed objects as dimmed shaded surfaces when occluded, with up to 8 levels of overlap between X-rayed objects.

`xrayQuality()` → `bool`

Queries if high quality X-ray rendering is active.

Queries if high quality X-ray rendering is active.

`setXrayStrength(strength)`

Sets the strength of the occluded x-ray objects. Lower values make occluded X-ray objects dimmer.

Sets the strength of the occluded x-ray objects.

`xrayStrength()` → `double`

Query the strength of occluded x-ray objects.

Query the strength of occluded x-ray objects.

`setObjectOrigins(globel_enable)`

Globally allow object origins to be displayed. Object origins are enabled by setting the Origin flag on objects.

Globally allow object origins to be displayed.

`objectOrigins()` → `bool`

Query if object origin display is globally enabled.

Query if object origin display is globally enabled.

`setOnionSkinning(global_enable)`

Globally allow onion skinning to be displayed. Onion skinning is enabled on a per-object basis in the **Misc** tab of objects. This shows animation as a series of ghosted poses at other frames around the current frame.

Globally allow onion skinning to be displayed.

`onionSkinning()` → `bool`

Query if onion skinning is globally enabled.

Query if onion skinning is globally enabled.

`setOnionSkinFramesBeforeCount(num_frames)`

Set the number of onion skins before the current frame. Their spacing depends on the onion skin frame increment.

Set the number of onion skins before the current frame.

`onionSkinFramesBeforeCount()` → `int`

Queries the number of onion skins before the current frame.

Queries the number of onion skins before the current frame.

`setOnionSkinFramesBeforeTint(tint)`

Tint all onion skins that appear before the current frame with this color.

Tint all onion skins that appear before the current frame with this color.

`onionSkinFramesBeforeTint()` → tuple of `double`

Query the tint color of skins that appear before the current frame.

Query the tint color of skins that appear before the current frame.

`setOnionSkinFramesAfterCount(num_frames)`

Set the number of onion skins after the current frame. Their spacing depends on the onion skin frame increment.

Set the number of onion skins after the current frame.

`onionSkinFramesAfterCount()` → `int`

Queries the number of onion skins after the current frame.

Queries the number of onion skins after the current frame.

`setOnionSkinFramesAfterTint(tint)`

Tint all onion skins that appear after the current frame with this color.

Tint all onion skins that appear after the current frame with this color.

`onionSkinFramesAfterTint()` → tuple of `double`

Query the tint color of skins that appear after the current frame.

Query the tint color of skins that appear after the current frame.

`setOnionSkinFrameIncrement(frame_increment)`

Set the frame increment between onion skins. Using 1 will draw every frame around the current frame (`$F-2 $F-1 $F $F+1 $F+2`, while 5 would step by 5 (`$F-10 $F-5 $F $F+5 $F+10`).

Set the frame increment between onion skins.

`onionSkinFrameIncrement()` → `int`

Query the frame increment between onion skins.

Query the frame increment between onion skins.

`setOnionSkinOpacity(opacity)`

Set the opacity of the onion skins to make them more or less prominent.

Set the opacity of the onion skins to make them more or less prominent.

`onionSkinOpacity()` → `double`

Query the current onion skin opacity.

Query the current onion skin opacity.

`setSceneGamma(gamma)`

Set the gamma correction for the scene. This value should match the calibrated gamma of the display device.

Set the gamma correction for the scene.

`sceneGamma()` → `double`

Query the scene gamma correction.

Query the scene gamma correction.

`setUseSceneLUT(enable)`

Enable Lookup Table (LUT) color correction. A valid LUT file must also be present.

Enable Lookup Table (LUT) color correction.

`useSceneLUT()` → `bool`

Query if Lookup Table color correction is enabled. This will return `True` even no LUT file exists.

Query if Lookup Table color correction is enabled.

`setSceneLUT(lut_file)`

Specify a Lookup Table (LUT) file to use for color correction.

Specify a Lookup Table (LUT) file to use for color correction.

`sceneLUT()` → `str`

Query the current Lookup Table (LUT) file.

Query the current Lookup Table (LUT) file.

`setBackgroundImageGammaLUT(apply_to_bg)`

Apply gamma and Lookup Table (LUT) color correction to the background image.

Apply gamma and Lookup Table (LUT) color correction to the background image.

`backgroundImageGammaLUT()` → `bool`

Query if color correction is applied to the background image.

Query if color correction is applied to the background image.

`setDepthOfField(enable)`

Enable depth of field effect (also requires the viewport look through a camera with a non-zero fstop).

Enable depth of field effect (also requires the viewport look through a camera with a non-zero fstop).

`getDepthOfField()` → `bool`

Query if the Depth of Field setting is enabled.

Query if the Depth of Field setting is enabled.

`setDepthOfFieldBokeh(viewportDOFBokeh)`

Set the bokeh effect.

- `hou.viewportDOFBokeh.NoBokeh`:

  No additional bokeh effect.
- `hou.viewportDOFBokeh.Circular`:

  Circular bokeh (can also be oval if the aspect is adjusted).
- `hou.viewportDOFBokeh.Texture`:

  Use a texture, either from a image file or COP (using the `op:` syntax).

Set the bokeh effect.

`getDepthOfFieldBokeh()` → `hou.EnumValue`

Query the current bokeh effect state.

Query the current bokeh effect state.

`setDepthOfFieldBokehTexture(file_or_node)`

Set the path to an image file or COP node to use as the bokeh shape. COP references use the `op:` syntax.

Set the path to an image file or COP node to use as the bokeh shape.

`getDepthOfFieldBokehTexture()` → `str`

Return the file or COP path of the bokeh shape.

Return the file or COP path of the bokeh shape.

`setDepthOfFieldBokehBoost(boost)`

Boost the brightness of the image to produce more more and brighter bokeh shapes.

Boost the brightness of the image to produce more more and brighter bokeh shapes.

`getDepthOfFieldBokehBoost()` → `float`

Query the current bokeh boost.

Query the current bokeh boost.

`setDepthOfFieldBokehAspect(aspect)`

Set the aspect ratio (width/height) of the bokeh shape.

Set the aspect ratio (width/height) of the bokeh shape.

`getDepthOfFieldBokehAspect()` → `float`

Query the current bokeh aspect ratio.

Query the current bokeh aspect ratio.

## Viewport 

`showsName(show)`

Display the viewport name and menu in the upper right corner.

Display the viewport name and menu in the upper right corner.

`showName()` → `bool`

Query if the viewport name menu is displayed.

Query if the viewport name menu is displayed.

`showsCameraName(show)`

Display the camera name and menu in the upper right corner.

Display the camera name and menu in the upper right corner.

`showCameraName()` → `bool`

Query if the camera name menu is displayed.

Query if the camera name menu is displayed.

`showsStateStatus(show)`

Display any status messages of the current tool.

Display any status messages of the current tool.

`showBadges()` → `bool`

Query if viewport status badges are displayed. Badges are icons which present additional state information.

Query if viewport status badges are displayed.

`showsBadges(show)`

Display viewport status badges as icons beside the camera menu, which presents additional state information.

Display viewport status badges as icons beside the camera menu, which presents additional state information.

`showStateStatus()` → `bool`

Query if the tool status messages are displayed.

Query if the tool status messages are displayed.

`useAspectRatio(enable)`

Enforce a specific aspect ratio for the viewport, which will add bars if the viewport aspect ratio does not match.

Enforce a specific aspect ratio for the viewport, which will add bars if the viewport aspect ratio does not match.

`usingAspectRatio()` → `bool`

Query if a specific aspect ratio is being enforced.

Query if a specific aspect ratio is being enforced.

`setAspectRatio(aspect)`

Set the viewport aspect ratio (width/height).

Set the viewport aspect ratio (width/height).

`viewportType()` → [hou.geometryViewportType](geometryViewportType.html "Enumeration of scene viewer viewport types.") enum value

Query the viewport type (UV, 3D, top, left, etc).

Query the viewport type (UV, 3D, top, left, etc).

`aspectRatio()` → `float`

Query the viewport aspect ratio display option. Use `viewAspectRatio()` to query the current viewport aspect ratio.

Query the viewport aspect ratio display option.

`viewAspectRatio(masked)` → `float`

Query the actual viewport aspect ratio. If `masked` is `True`, return the aspect ratio of the area inside the camera mask, otherwise return the full viewport aspect ratio.

Query the actual viewport aspect ratio.

`setViewMaskOpacity(opacity)`

Set the opacity of the bars used to mask areas out the viewport outside the aspect ratio.

Set the opacity of the bars used to mask areas out the viewport outside the aspect ratio.

`viewMaskOpacity()` → `float`

Query the opacity of the bars used to mask areas out the viewport outside the aspect ratio.

Query the opacity of the bars used to mask areas out the viewport outside the aspect ratio.

`setStereoMode(viewportStereoMode)`

Set the stereo display mode when viewing through a stereo camera.

- `hou.viewportStereoMode.Anaglyph`:

  Anaglyph display of left/right as red/cyan.
- `hou.viewportStereoMode.HorizontalInterlace`:

  Interlace left and right on alternating scanlines. Only useful for 3D monitors which support this.
- `hou.viewportStereoMode.HorizontalInterlaceReverse`:

  Interlace left and right on alternating scanlines, swapping which scanlines are used for left and right.
- `hou.viewportStereoMode.QuadBufferGL`:

  Use OpenGL quad buffer stereo, generally only available on professional cards.

Set the stereo display mode when viewing through a stereo camera.

`stereoMode()` → `hou.viewportStereoMode`

Query the current stereo display mode.

Query the current stereo display mode.

`setHomeAutoAdjustsClip(viewportHomeClipMode)`

Set which camera clip planes are adjusted when performing a homing operation.

- `hou.viewportHomeClipMode.Neither`:

  Neither clip plane is adjusted.
- `hou.viewportHomeClipMode.FarOnly`:

  Only the far clip plane is adjusted.
- `hou.viewportHomeClipMode.NearOnly`:

  Only the near clip plane is adjusted.
- `hou.viewportHomeClipMode.NearAndFar`:

  Both clip planes are adjusted.

Set which camera clip planes are adjusted when performing a homing operation.

`homeAutoAdjustClip()` → `hou.viewportHomeClipMode`

Queries which camera clip planes are adjusted when performing a homing operation.

Queries which camera clip planes are adjusted when performing a homing operation.

`setClipPlanes(clip)`

Set the near and far camera clip planes from a 2-tuple.

Set the near and far camera clip planes from a 2-tuple.

`clipPlanes()` → tuple of `float`

Query the near and far camera clip planes, returning them in a 2-tuple.

Query the near and far camera clip planes, returning them in a 2-tuple.

`setMinHomeSize(min_size)`

Set the smallest area that viewport can home to, in world units.

Set the smallest area that viewport can home to, in world units.

`minHomeSize()` → `float`

Query the smallest area that viewport can home to, in world units.

Query the smallest area that viewport can home to, in world units.

`setUVDisplayAttribute(uv)`

Set the UV viewport to display attribute `uv`.

Set the UV viewport to display attribute uv.

`uvDisplayAttribute()` → `str`

Return the attribute currently displayed in the UV viewport.

Return the attribute currently displayed in the UV viewport.

`setUVAutoAttribute(detect)`

Enable (True) or disable the auto-detection of the displayed UV attribute’s
class. UV attributes can be either point or vertex. When enabled, the
display will switch to the attribute class of the displayed UV attribute.

Enable (True) or disable the auto-detection of the displayed UV attribute’s
class.

`uvAutoAttribute()` → `bool`

Return True if the UV viewport is auto-detecting the class of the displayed
UV attribute.

Return True if the UV viewport is auto-detecting the class of the displayed
UV attribute.

`setUVVertexType(is_vertex_uv)`

Set the class of the displayed UV attribute to **Point** or **Vertex**. If
this does not match the displayed UV attribute’s class then nothing will be
displayed.

Set the class of the displayed UV attribute to Point or Vertex.

`uvVertexType()` → `bool`

Return the class of the UV attribute, **Point** or **Vertex**. This returns
the viewport setting, and not the detected class of the current UV
attribute. If `uvAutoAttribute` is enabled, the class will be the same as
the currently displayed attribute, but if it is disabled it may be
different.

Return the class of the UV attribute, Point or Vertex.

## Effects 

`setLighting(viewportLighting)`

Set the global lighting mode for all viewports.

- `hou.viewportLighting.Off`:

  No lighting, constant shaded.
- `hou.viewportLighting.Headlight`:

  Basic lighting from a single directional light defined in the display options.
- `hou.viewportLighting.Normal`:

  Good quality lighting from up to 10 basic lights (area lights modeled as point lights, limited environment lights).
- `hou.viewportLighting.HighQuality`:

  High quality lighting from an unlimited number of lights including area, geometry, environment and ambient occlusion.
- `hou.viewportLighting.HighQualityWithShadows`:

  High quality lighting with shadows.

Set the global lighting mode for all viewports.

`lighting()` → `hou.viewportLighting`

Query the current global lighting mode.

Query the current global lighting mode.

`showDiffuse(enable)`

Enable diffuse contribution of lighting. When disabled, diffuse will not contribute to the final lit color. This can be used to debug lighting.

Enable diffuse contribution of lighting.

`showingDiffuse()` → `bool`

Query if diffuse lighting is enabled.

Query if diffuse lighting is enabled.

`showSpecular(enable)`

Enable specular highlights. When disabled, specular will not contribute to the final lit color. This will also disable most reflections. This can be used to debug lighting.

Enable specular highlights.

`showingSpecular()` → `bool`

Query if specular lighting is enabled.

Query if specular lighting is enabled.

`showAmbient(enable)`

Enable ambient lighting. When disabled, all ambient lights will not contribute to the final lit color. This can be used to debug lighting.

Enable ambient lighting.

`showingAmbient()` → `bool`

Query if ambient lighting is enabled.

Query if ambient lighting is enabled.

`showEmission(enable)`

Enable emissive lighting. Emission lighting comes from materials on geometry, not lights, so modifying the lights in the scene has no effect on it. This can be used to debug lighting.

Enable emissive lighting.

`showingEmission()` → `bool`

Query if emission lighting is enabled.

Query if emission lighting is enabled.

`setLightSampling(num_samples)`

Set the number of lighting samples to perform when doing high quality lighting for area and environment lights.

Set the number of lighting samples to perform when doing high quality lighting for area and environment lights.

`lightSampling()` → `int`

Query the number of lighting samples.

Query the number of lighting samples.

`setMaxLightSamples(samples)`

Set the maximum number of light samples to use, across all lights. If there are more lights than samples, at least 1 sample will be used for each light. Setting this to zero removes the limit and each light will use up to the number of samples defined by the **Light Sampling** display option. Not all lights use multiple samples.

Set the maximum number of light samples to use, across all lights.

`maxLightSamples()` → `int`

Return the maximum light samples, or zero if there is no limit.

Return the maximum light samples, or zero if there is no limit.

`setLightLimit(limit)`

Set the maximum number of lights to contribute to lighting in HQ Lighting. The brightest lights are taken first. Setting this to zero disables the limit.

Set the maximum number of lights to contribute to lighting in HQ Lighting.

`getLightLimit()` → `int`

Return the maximum number of lights to use in HQ Lighting, or zero if there is no light limit.

Return the maximum number of lights to use in HQ Lighting, or zero if there is no light limit.

`setHeadlightIntensity(intensity)`

Set the intensity of the headlight used in **Headlight** lighting mode.

Set the intensity of the headlight used in Headlight lighting mode.

`headlightIntensity()` → `double`

Query the intensity of the headlight.

Query the intensity of the headlight.

`setHeadlightDirection(dir)`

Set the direction of the headlight used in **Headlight** lighting mode.
This is expressed as a direction vector in camera space (the camera looks
down -Z).

Set the direction of the headlight used in Headlight lighting mode.

`headlightDirection()` → tuple of `double`

Query the vector direction of the headlight.

Query the vector direction of the headlight.

`setHeadlightSpecular(enable)`

Enable specular reflections when in **Headlight** lighting mode. Turning
this off results in purely diffuse lighting.

Enable specular reflections when in Headlight lighting mode.

`headlightSpecular()` → `bool`

Query if specular reflections are generated by the headlight.

Query if specular reflections are generated by the headlight.

`setHeadlightOcclusion(enable)`

Enables ambient occlusion when in headlight mode. This has no effect if a lighting mode other than headlight is active.

Enables ambient occlusion when in headlight mode.

`headlightOcclusion()` → `bool`

Query if ambient occlusion is active for headlight mode.

Query if ambient occlusion is active for headlight mode.

`showMaterials(enable)`

Enable materials on geometry from SHOPs or VOPs. When disabled, these material assignments are ignored and only the attributes on the geometry will affect shading.

Enable materials on geometry from SHOPs or VOPs.

`showingMaterials()` → `bool`

Query if materials are shown.

Query if materials are shown.

`showGeometryColor(enable)`

Enable contribution of the geometry `Cd` attribute to the material. When disabled, this is ignored. `Cd` multiplies both the material diffuse and ambient colors.

Enable contribution of the geometry Cd attribute to the material.

`showingGeometryColor()` → `bool`

Query if geometry `Cd` contributes to the material.

Query if geometry Cd contributes to the material.

`useTransparency(enable)`

Enable transparency rendering. When transparency is enabled, another pass handles areas of the geometry that have `Alpha` less than one (either due to an `Alpha` attribute or material opacity). When disabled, alpha is ignored and rendered as opaque.

Enable transparency rendering.

`usingTransparency()` → `bool`

Query if transparency rendering is enabled.

Query if transparency rendering is enabled.

`setTransparencyQuality(viewportTransparency)`

Set the quality of the transparency pass performed by the viewport.

- `hou.viewportTransparency.Cutout`:

  Fast test to render the transparent pixel as opaque (>0) or to discard it (0). This can be used for texture cards such as leaves. This doesn’t require an additional pass for transparency.
- `hou.viewportTransparency.Low`:

  Render transparent pixels in a separate pass. Only the front-most transparent pixel is rendered.
- `hou.viewportTransparency.Medium`:

  Render transparent pixels in an Order-Independent buffer of 8 samples, which is then sorted and composited together to do multi-layer transparency for up to 8 layers of overlapping transparency.
- `hou.viewportTransparency.High`:

  Render transparent pixels in an Order-Independent buffer of 16 samples, which is then sorted and composited together to do multi-layer transparency for up to 16 layers of overlapping transparency.

Set the quality of the transparency pass performed by the viewport.

`transparencyQuality()` → `hou.viewportTransparency`

Query the transparency quality.

Query the transparency quality.

`useDisplacement(enable)`

Enable displacement mapping for materials that have a displacement map. When disabled, the displacement map is ignored. This can have a significant hit for lower-end GPUs.

Enable displacement mapping for materials that have a displacement map.

`usingDisplacement()` → `bool`

Query if displacement mapping is allowed.

Query if displacement mapping is allowed.

`setDisplacementLevel(level)`

Set the level of detail for displacement mapping. Displacement mapping adaptively subdivides the geometry to provide finer detail. Higher values result in denser subdivision, while lower values produce lighter meshes. The default is 1.0.

Set the level of detail for displacement mapping.

`displacementLevel()` → `double`

Query the level of detail used for displacement mapping.

Query the level of detail used for displacement mapping.

`setDefaultMaterialDiffuse(tint)`

Set the diffuse color of the default material (used when no material assignment is present or **Show Materials** is disabled).

Set the diffuse color of the default material (used when no material assignment is present or Show Materials is disabled).

`defaultMaterialDiffuse()` → `hou.Color`

Query the default material’s diffuse color.

Query the default material’s diffuse color.

`setDefaultMaterialSpecular(tint)`

Set the specular color of the default material (used when no material assignment is present or **Show Materials** is disabled).

Set the specular color of the default material (used when no material assignment is present or Show Materials is disabled).

`defaultMaterialSpecular()` → `hou.Color`

Query the default material’s specular color.

Query the default material’s specular color.

`defaultMaterialAmbient(tint)`

Set the ambient color of the default material (used when no material assignment is present or **Show Materials** is disabled).

Set the ambient color of the default material (used when no material assignment is present or Show Materials is disabled).

`setDefaultMaterialAmbient()` → `hou.Color`

Query the default material’s ambient color.

Query the default material’s ambient color.

`defaultMaterialEmission(tint)`

Set the emission color of the default material (used when no material assignment is present or **Show Materials** is disabled).

Set the emission color of the default material (used when no material assignment is present or Show Materials is disabled).

`setDefaultMaterialEmission()` → `hou.Color`

Query the default material’s emission color.

Query the default material’s emission color.

`setAmbientOcclusion(enable)`

Enable an ambient occlusion pass in high quality lighting modes. This generates local occlusion shadows.

Enable an ambient occlusion pass in high quality lighting modes.

`setDefaultMaterialMatCapFile(filepath)`

Set the file path to a Material Capture (MatCap) texture for the MatCap default material. A MatCap texture encodes lighting and shading information, much like a lat-long environment map.

Set the file path to a Material Capture (MatCap) texture for the MatCap default material.

`getDefaultMaterialMatCapFile()` → `str`

Return the file path of the current MatCap texture.

Return the file path of the current MatCap texture.

`setDefaultMaterialMatCapIntensity(i)`

Set the intensity of the MatCap texture, which can be used to boost or dim the values in a MatCap texture file. This is a direct multiplier on the texture values.

Set the intensity of the MatCap texture, which can be used to boost or dim the values in a MatCap texture file.

`getDefaultMaterialMatCapIntensity()` → `float`

Return the MatCap texture intensity multiplier.

Return the MatCap texture intensity multiplier.

`setDefaultMaterialType(viewportDefaultMaterial)`

Set the default material type used when the geometry has to material assignment.

- `hou.viewportDefaultMaterial.Simple`:

  An untextured material with variable roughness and color settings for diffuse, specular, emission, and ambient values.
- `hou.viewportDefaultMaterial.MatCap`:

  A material that uses a MatCap texture (Material Capture) to define the lighting and shading of the surface rather than the lights in the scene.

Set the default material type used when the geometry has to material assignment.

`getDefaultMaterialType()` → `hou.EnumValue`

Return the default material type, either `Simple` or `MatCap`

Return the default material type, either Simple or MatCap

`ambientOcclusion()` → `bool`

Query if ambient occlusion is enabled. This can return true even if not in a high quality mode as this queries the raw display option value, not a reflection of whether the pass is active. If querying it the pass is active, the lighting mode should also be checked.

Query if ambient occlusion is enabled.

`setAmbientOcclusionLevel(level)`

Set the level of occlusion to generate, from 1-4. Higher levels produce a larger area of effect, while lower values produce fine detail.

Set the level of occlusion to generate, from 1-4.

`ambientOcclusionLevel()` → `int`

Return the current occlusion level for ambient occlusion.

Return the current occlusion level for ambient occlusion.

`setShadowQuality(viewportShadowQuality)`

Set the quality of shadow sampling in **High Quality Lighting with Shadows** lighting mode.

- `hou.viewportShadowQuality.Point`:

  Area lights are treated as point lights when generating and sampling shadow maps. This is the fastest option.
- `hou.viewportShadowQuality.PointAA`:

  Do some antialiasing of shadow edges. Treat area lights as point lights when generating and sampling shadow maps.
- `hou.viewportShadowQuality.Area`:

  Area lights generate multiple shadow maps which are sampled to generate an approximation of a blurred shadow from an area source.
- `hou.viewportShadowQuality.AreaAA`:

  Area lights generate multiple maps and antialias the shadow lookups.

Set the quality of shadow sampling in High Quality Lighting with Shadows lighting mode.

`shadowQuality()` → `hou.viewportShadowQuality`

Query the current shadow quality.

Query the current shadow quality.

`setShadowSensitivity(offset)`

Set the shadow bias to avoid self-shadowing. A 2-tuple is expected, with the first value setting the variable offset (depending on how parallel the surface is to the view direction) and the second a constant offset. Generally these don’t need to be changed from their default, but larger values reduce self shadowing but increase the risk of missing shadows for very close geometry.

Set the shadow bias to avoid self-shadowing.

`shadowSensitivity()` → tuple of `int`

Query the variable and constant shadow offsets, returned in a 2-tuple.

Query the variable and constant shadow offsets, returned in a 2-tuple.

`setShadowMapSize(size)`

Set the maximum shadow map size, in pixels. Larger maps will produce sharper shadows but increase memory usage. Shadow maps are always square.

Set the maximum shadow map size, in pixels.

`shadowMapSize()` → `int`

Query the maximum size of the shadow maps used by **High Quality Lighting with Shadows** lighting mode.

Query the maximum size of the shadow maps used by High Quality Lighting with Shadows lighting mode.

`setShadowMapSizeFromLight(enable)`

Set whether to use the shadow map size specified by the Shadow Map size parameter in the light object (clamped to the maximum size specified in the display options) or always use the maximum size.

Set whether to use the shadow map size specified by the Shadow Map size parameter in the light object (clamped to the maximum size specified in the display options) or always use the maximum size.

`shadowMapSizeFromLight()` → `bool`

Query if the shadow map size is defined by the light object.

Query if the shadow map size is defined by the light object.

`setShadowMapMem(mem_in_mb)`

Set the amount of VRAM to use for all shadowmaps, in MiB.

Set the amount of VRAM to use for all shadowmaps, in MiB.

`getShadowMapMem()` → `int`

Query the amount of VRAM used for shadowmaps, in MiB.

Query the amount of VRAM used for shadowmaps, in MiB.

`setShadowMapTime(time_in_sec)`

Set the time limit for generating shadowmaps in one redraw (in seconds). If more shadowmaps are left to generate, cause another redraw (and so on until all are complete).

Set the time limit for generating shadowmaps in one redraw (in seconds).

`getShadowMapTime()` → `int`

Return the time limit for generating shadowmaps within one redraw, in seconds.

Return the time limit for generating shadowmaps within one redraw, in seconds.

`useReflections(enable)`

Enable reflection mapping. Objects with reflective materials generate reflection maps of the scene around them, which can be quite expensive.

Enable reflection mapping.

`usingReflections()` → `bool`

Query if reflection mapping is enabled.

Query if reflection mapping is enabled.

`setHdrReflections(hdr_reflect)`

Enable High Dynamic Range (HDR) color buffers for the generated scene cubemap, which allows for higher contrast and bright spots in reflections.

Enable High Dynamic Range (HDR) color buffers for the generated scene cubemap, which allows for higher contrast and bright spots in reflections.

`hdrReflections()` → `bool`

Query if High Dynamic Range (HDR) color buffers are use for the scene cubemap.

Query if High Dynamic Range (HDR) color buffers are use for the scene cubemap.

`setReflectMapSize(size)`

Set the size of the cubemap used to store the surrounding scene as an environment map. Larger cubemaps produce sharper reflections but increase memory use.

Set the size of the cubemap used to store the surrounding scene as an environment map.

`reflectMapSize()` → `int`

Query the size of reflection cubemaps.

Query the size of reflection cubemaps.

`setMinReflectAmount(min_reflect)`

Set the minimum level of reflection required for a reflection cubemap to be generated for an object. This is based on the largest reflective value from all the materials assigned to the object. The larger this value, the more reflective an object must be to generate a reflection maps. A value of zero is not recommended, as all objects will generate a reflection map.

Set the minimum level of reflection required for a reflection cubemap to be generated for an object.

`minReflectAmount()` → `double`

Query the minimum reflection level required for a cubemap to be generated for an object.

Query the minimum reflection level required for a cubemap to be generated for an object.

`setFastInteractiveSampling(fast)`

When enabled, drops the number of samples used in HQ Lighting to improve performance when interacting with the viewer, which includes tumbling, moving handles, or playing the timeline. This may result in slightly different lighting while interacting with the viewer.

When enabled, drops the number of samples used in HQ Lighting to improve performance when interacting with the viewer, which includes tumbling, moving handles, or playing the timeline.

`fastInteractiveSampling()` → `bool`

Query if Fast Interactive Sampling is enabled on the viewer. This drops the number of samples used in HQ Lighting to improve performance when interacting with the viewer.

Query if Fast Interactive Sampling is enabled on the viewer.

## Fog 

`setUniformFog(enable)`

Draw an simple atmospheric fog effect in the viewport, based on distance and not affected by lighting.

Draw an simple atmospheric fog effect in the viewport, based on distance and not affected by lighting.

`getUniformFog()` → `bool`

Query if uniform fog is active.

Query if uniform fog is active.

`setUniformFogColor(color)`

Tints the generated fog so it can be made to look more like smog, haze, or dust.

Tints the generated fog so it can be made to look more like smog, haze, or dust.

`getUniformFogColor()` → tuple of `float`

Query the uniform fog color.

Query the uniform fog color.

`setUniformFogDensity(density)`

Factor that controls how dense the fog is. Must be a positive value.

Factor that controls how dense the fog is.

`getUniformFogDensity()` → `float`

Query the uniform fog density.

Query the uniform fog density.

`setUniformFogOpacity(opacity)`

An additional factor on the final fog result to make it heavier (>1.0) or lighter (<1.0). Must be zero or greater.

An additional factor on the final fog result to make it heavier (>1.0) or lighter (<1.0).

`getUniformFogOpacity()` → `float`

Query the fog opacity.

Query the fog opacity.

`setUniformFogDepthRange(range)`

For uniform fog, this is the depths where the fog begins and ends, in unit distance from the camera. All depths beyond the end are clamped to the end depth. Any depth before the fog start do not have fog applied. The fog start should be smaller than fog end, and both should be positive.

For uniform fog, this is the depths where the fog begins and ends, in unit distance from the camera.

`getUniformFogDepthRange()` → tuple of `float`

Query the uniform depth range (near,far).

Query the uniform depth range (near,far).

`setUniformFogHeightMode(viewportFogHeightMode)`

- `hou.viewportFogHeightMode.Off`:

  Height has no effect on the fog.
- `hou.viewportFogHeightMode.Above`:

  Fog only appears above the fog height.
- `hou.viewportFogHeightMode.Below`:

  Fog only appears below the fog height.

`getUniformFogHeightMode()` → `hou.EnumValue`

Query the uniform fog height mode.

Query the uniform fog height mode.

`setUniformFogHeight(h)`

Set the height where fog starts, in world units.

Set the height where fog starts, in world units.

`getUniformFogHeight()` → `float`

Query the uniform fog height.

Query the uniform fog height.

`setUniformFogHeightFalloff(h)`

Set the height of the fog transition area between no and uniform full fog, in world units.

Set the height of the fog transition area between no and uniform full fog, in world units.

`getUniformFogHeightFalloff()` → `float`

Query the uniform fog falloff.

Query the uniform fog falloff.

`setUniformFogDepthClip(depth)`

Anything beyond the depth clip value not have uniform fog applied. This is useful for preventing fog on skyboxes or other image-based background elements.

Anything beyond the depth clip value not have uniform fog applied.

`getUniformFogDepthClip()` → `float`

Query the depth clip value.

Query the depth clip value.

`setUniformFogUseSun(enable)`

Enable or disable simple lighting of uniform fog based on a distant light in the scene.

Enable or disable simple lighting of uniform fog based on a distant light in the scene.

`getUniformFogUseSun()` → `bool`

Query if the sun light is enabled for uniform fog.

Query if the sun light is enabled for uniform fog.

`setUniformFogSunBloom(bloom)`

Set the size of the light bloom around the sun (scattering).

Set the size of the light bloom around the sun (scattering).

`getUniformFogSunBloom()` → `float`

Query the sun bloom.

Query the sun bloom.

`setUniformFogSunIntensity(intensity)`

For uniform fog with the *Sun* enabled, this provides an additional intensity adjustment on the distant light’s color.

For uniform fog with the Sun enabled, this provides an additional intensity adjustment on the distant light’s color.

`getUniformFogSunIntensity()` → `float`

Query the sun light intensity modifier.

Query the sun light intensity modifier.

`setVolumeFog(enable)`

Draw an simple atmospheric fog effect in the viewport, based on distance and not affected by lighting.

Draw an simple atmospheric fog effect in the viewport, based on distance and not affected by lighting.

`getVolumeFog()` → `bool`

Query if volume fog is active.

Query if volume fog is active.

`setVolumeFogColor(color)`

Tints the generated fog so it can be made to look more like smog, haze, or dust.

Tints the generated fog so it can be made to look more like smog, haze, or dust.

`getVolumeFogColor()` → tuple of `float`

Query the volume fog color.

Query the volume fog color.

`setVolumeFogDensity(density)`

Factor that controls how dense the fog is. Must be a positive value.

Factor that controls how dense the fog is.

`getVolumeFogDensity()` → `float`

Query the volume fog density.

Query the volume fog density.

`setVolumeFogOpacity(opacity)`

An additional factor on the final fog result to make it heavier (>1.0) or lighter (<1.0). Must be zero or greater.

An additional factor on the final fog result to make it heavier (>1.0) or lighter (<1.0).

`getVolumeFogOpacity()` → `float`

Query the fog opacity.

Query the fog opacity.

`setVolumeFogDepthRange(range)`

For volume fog, this is the depths where the fog begins and ends, in unit distance from the camera. All depths beyond the end are clamped to the end depth. Any depth before the fog start do not have fog applied. The fog start should be smaller than fog end, and both should be positive.

For volume fog, this is the depths where the fog begins and ends, in unit distance from the camera.

`getVolumeFogDepthRange()` → tuple of `float`

Query the volume depth range (near,far).

Query the volume depth range (near,far).

`setVolumeFogHeightMode(viewportFogHeightMode)`

- `hou.viewportFogHeightMode.Off`:

  Height has no effect on the fog.
- `hou.viewportFogHeightMode.Above`:

  Fog only appears above the fog height.
- `hou.viewportFogHeightMode.Below`:

  Fog only appears below the fog height.

`getVolumeFogHeightMode()` → `hou.EnumValue`

Query the volume fog height mode.

Query the volume fog height mode.

`setVolumeFogHeight(h)`

Set the height where fog starts, in world units.

Set the height where fog starts, in world units.

`getVolumeFogHeight()` → `float`

Query the volume fog height.

Query the volume fog height.

`setVolumeFogHeightFalloff(h)`

Set the height of the fog transition area between no and volume full fog, in world units.

Set the height of the fog transition area between no and volume full fog, in world units.

`getVolumeFogHeightFalloff()` → `float`

Query the volume fog falloff.

Query the volume fog falloff.

`setVolumeFogQuality(viewportFogQuality)`

The quality determines the size of the volume used for fog lighting.

- `hou.viewportFogQuality.Low`:

  Small volume for fast drawing.
- `hou.viewportFogQuality.Medium`:

  Larger volume balanced for quality and speed.
- `hou.viewportFogQuality.High`:

  Very large volume for quality.

The quality determines the size of the volume used for fog lighting.

`getVolumeFogQuality()` → `hou.EnumValue`

Query the volume fog quality.

Query the volume fog quality.

`setVolumeFogLightIntensity(h)`

Set the default light intensity modifier for any lights without the `gl_fogintensity` property on them. Zero will cause only lights with that property to contribute to the lighting.

Set the default light intensity modifier for any lights without the gl\_fogintensity property on them.

`getVolumeFogLightIntensity()` → `float`

Query the volume light intensity modifier.

Query the volume light intensity modifier.

`setVolumeFogLightScattering(scatter)`

`getVolumeFogLightScattering()` → tuple of `float`

Query the volume light scattering (2-tuple).

Query the volume light scattering (2-tuple).

`setBloom(enable)`

Enable or disable the drawing of the bloom post-process effect which creates light bloom around very bright pixels.

Enable or disable the drawing of the bloom post-process effect which creates light bloom around very bright pixels.

`getBloom()` → `bool`

Query if bloom is enabled.

Query if bloom is enabled.

`setBloomScale(scale)`

Scale the radius of blooms. The size is initially based on the brightness of the pixel, and this multiplies that value.

Scale the radius of blooms.

`getBloomScale()` → `float`

Query the bloom scale.

Query the bloom scale.

`setBloomIntensity(i)`

Brighten or darken the blooms. The intensity is initially based on the brightness of the pixel, and this multiplies that value.

Brighten or darken the blooms.

`getBloomIntensity()` → `float`

Query the bloom intensity.

Query the bloom intensity.

`setBloomThreshold(i)`

Any pixels in the scene which are brighter than this threshold will have bloom applied to them (white being 1.0). Increasing this value reduces the amount of bloom generated.

Any pixels in the scene which are brighter than this threshold will have bloom applied to them (white being 1.0).

`getBloomThreshold()` → `float`

Query the bloom threshold.

Query the bloom threshold.

`setFogNode(node)`

Specify a node path which contains the fog parameters above. Any parameter that is found will override its corresponding display option. See [Fog Properties](../../props/viewport.html#fog). Passing `None` will clear the fog node and use the display option settings instead.

Specify a node path which contains the fog parameters above.

`getFogNode()` → `hou.OpNode`

Query the fog node override.

Query the fog node override.

## Grid 

## Grid 

`setDisplayOrthoGrid(enable)`

Display the grid in fixed orthographic views (Top, Left, Front, Bottom, Right, Back).

Display the grid in fixed orthographic views (Top, Left, Front, Bottom, Right, Back).

`displayOrthoGrid()` → `bool`

Query if the grid is displayed in fixed orthographic views.

Query if the grid is displayed in fixed orthographic views.

`setOrthoGridOffset(offset)`

Set the offset of the grid in fixed orthographic views, as a 3-tuple in world space.

Set the offset of the grid in fixed orthographic views, as a 3-tuple in world space.

`orthoGridOffset()` → tuple of `float`

Query the offset of the grid in fixed orthographic views.

Query the offset of the grid in fixed orthographic views.

`setOrthoGridSpacing(offset)`

Set the spacing of the grid lines in fixed orthographic views as a 2-tuple.

Set the spacing of the grid lines in fixed orthographic views as a 2-tuple.

`orthoGridSpacing()` → tuple of `float`

Query the spacing of the grid lines in fixed orthographic views as a 2-tuple.

Query the spacing of the grid lines in fixed orthographic views as a 2-tuple.

`setOrthoGridRuler(offset)`

Set the spacing of the grid numbers in fixed orthographic views as a 2-tuple.

Set the spacing of the grid numbers in fixed orthographic views as a 2-tuple.

`orthoGridRuler()` → tuple of `int`

Query the spacing of the grid numbers in fixed orthographic views as a 2-tuple.

Query the spacing of the grid numbers in fixed orthographic views as a 2-tuple.

`setOrthoRuler(viewportGridRuler)`

Where to display the grid numbers on the fixed orthographic view grid.

- `hou.viewportGridRuler.Hide`:

  Do not display.
- `hou.viewportGridRuler.MainAxis`:

  Display along the main axes at grid line intersections.
- `hou.viewportGridRuler.GridPoints`:

  Display on grid line intersections.

Where to display the grid numbers on the fixed orthographic view grid.

`orthoRuler()` → `hou.viewportGridRuler`

Query where the grid numbers are displayed on the fixed orthographic view grid.

- `hou.viewportGridRuler.Hide`:

  Not displayed.
- `hou.viewportGridRuler.MainAxis`:

  Displayed along the main axes at grid line intersections.
- `hou.viewportGridRuler.GridPoints`:

  Displayed on grid line intersections.

Query where the grid numbers are displayed on the fixed orthographic view grid.

`setUVReferenceGrid(enable)`

Display the grid in UV viewports.

Display the grid in UV viewports.

`uvReferenceGrid()` → `bool`

Query if the grid in UV viewports is displayed.

Query if the grid in UV viewports is displayed.

`setUVDisplayGridOverImage(enable)`

Display dots in a grid pattern over the background image.

Display dots in a grid pattern over the background image.

`uvReferenceGridOverImage()` → `bool`

Query if the dot grid is displayed.

Query if the dot grid is displayed.

`setUVGridPixelSpacing(offset)`

Set the spacing of the UV dot grid displayed over the background image.

Set the spacing of the UV dot grid displayed over the background image.

`uvGridPixelSpacing()` → tuple of `float`

Query the spacing of the UV dot grid displayed over background images.

Query the spacing of the UV dot grid displayed over background images.

`setUVGridPixelOffset(offset)`

Set the spacing, in pixels, of the dot grid.

Set the spacing, in pixels, of the dot grid.

`uvGridPixelOffset()` → tuple of `float`

Query the spacing of the dot grid in pixels.

Query the spacing of the dot grid in pixels.

`setClampUVGridToBackground(enable)`

Restrict the grid to the background image’s area.

Restrict the grid to the background image’s area.

`clampUVGridToBackground()` → `bool`

Query if the grid is restricted to the background image’s area.

Query if the grid is restricted to the background image’s area.

`setDisplayUVTileBoundaries(enable)`

Display the boundaries of UV tiles at integral U and V numbers.

Display the boundaries of UV tiles at integral U and V numbers.

`displayUVTileBoundaries()` → `bool`

Query if the boundaries of UV tiles are displayed.

Query if the boundaries of UV tiles are displayed.

## Background 

`setColorScheme(viewportColorScheme)`

Set the color scheme for the viewport.

- `hou.viewportColorScheme.Dark`:

  Black background.
- `hou.viewportColorScheme.Grey`:

  Light grey background.
- `hou.viewportColorScheme.Light`:

  Light blue gradient background.
- `hou.viewportColorScheme.DarkGrey`:

  Dark grey background.

Set the color scheme for the viewport.

`colorScheme()` → `hou.viewportColorScheme`

Query the current viewport color scheme.

- `hou.viewportColorScheme.Dark`:

  Black background.
- `hou.viewportColorScheme.Grey`:

  Light grey background.
- `hou.viewportColorScheme.Light`:

  Light blue gradient background.
- `hou.viewportColorScheme.DarkGrey`:

  Dark grey background.

Query the current viewport color scheme.

`colorFromName(colorName)` → `hou.Color`

Query a specific color from the current viewport color scheme. The valid
color names can be found in the color scheme configuration files in
`3DSceneColors`.

Query a specific color from the current viewport color scheme.

`alphaFromName(colorName)` → `double`

Query a specific alpha from the current viewport color scheme. The valid
alpha names can be found in the color scheme configuration files in
`3DSceneColors`.

Query a specific alpha from the current viewport color scheme.

`backgroundImage(viewportBGImageView, layer)` → `hou.GeometryViewportBGImage`

Access the background image parameters for the target view type. `layer` is currently not used but reserved for future use.

- `hou.viewportBGImageView.Perspective`:

  The 3D view not attached to a camera (“No cam”).
- `hou.viewportBGImageView.Camera`:

  The 3D view looking through a camera.
- `hou.viewportBGImageView.Top`:

  The orthographic top view.
- `hou.viewportBGImageView.Front`:

  The orthographic front view.
- `hou.viewportBGImageView.Right`:

  The orthographic right view.
- `hou.viewportBGImageView.Bottom`:

  The orthographic bottom view.
- `hou.viewportBGImageView.Back`:

  The orthographic back view.
- `hou.viewportBGImageView.Left`:

  The orthographic left view.
- `hou.viewportBGImageView.UV`:

  The UV texture viewport.

Access the background image parameters for the target view type.

`setDisplayBackgroundImage(enable)`

Globally enable background image display.

Globally enable background image display.

`displayBackgroundImage()` → `bool`

Query if background image display is globally enabled.

Query if background image display is globally enabled.

`setDisplayEnvironmentBackgroundImage(enable)`

Allow environment lights to show their environment maps as 360 degree background images.

Allow environment lights to show their environment maps as 360 degree background images.

`displayEnvironmentBackgroundImage()` → `bool`

Query if environment lights' environment maps are shown as 360 degree background images.

Query if environment lights' environment maps are shown as 360 degree background images.

`setFilterBackgroundImage(enable)`

Enable texture filtering of background images. When off, individual pixels are shown as blocks at high zoom levels rather than blended.

Enable texture filtering of background images.

`filterBackgroundImage()` → `bool`

Query if texture filtering of background images is enabled.

Query if texture filtering of background images is enabled.

`setApplyZoomToBackgroundImage(enable)`

Allow the camera zoom to affect the background image.

Allow the camera zoom to affect the background image.

`applyZoomToBackgroundImage()` → `bool`

Query if the camera zoom is affecting the background image.

Query if the camera zoom is affecting the background image.

`setBackgroundImageQuality(quality)`

Set the quality of the background image, from 0-100. Values less than 100 will scale down the resolution of the background image.

Set the quality of the background image, from 0-100.

`backgroundImageQuality()` → `int`

Query the quality of background image display, from 0-100.

Query the quality of background image display, from 0-100.

## Texture 

`setDisplayTextures(enable)`

Enable material texturing.

Enable material texturing.

`displayTextures()` → `bool`

Query if material texturing is enabled.

Query if material texturing is enabled.

`setDisplayTextureLayers(enable)`

Enable multiple texture layers when texturing. This causes an extra render of the geometry per texture layer.

Enable multiple texture layers when texturing.

`displayTextureLayers()` → `bool`

Query if multiple texture layers are rendered.

Query if multiple texture layers are rendered.

`setDisplayProjectedTextures(enable)`

Enable projected textures from spotlights with a valid texture.

Enable projected textures from spotlights with a valid texture.

`displayProjectedTextures()` → `bool`

Query if projected textures from spotlights are rendered.

Query if projected textures from spotlights are rendered.

`setTextureMipmapping(enable)`

Enable mipmapping for textures, improving display quality but increasing texture memory use by 50%.

Enable mipmapping for textures, improving display quality but increasing texture memory use by 50%.

`textureMipmapping()` → `bool`

Query if texture mipmapping is enabled.

Query if texture mipmapping is enabled.

`setTextureAnisotropicFilter(num_samples)`

Set the number of samples for anisotropic texture filtering. More samples produces better results for textures on polygons on an angle to the view direction.

Set the number of samples for anisotropic texture filtering.

`textureAnisotropicFilter()` → `int`

Query the number of samples used for anisotropic texture filtering.

Query the number of samples used for anisotropic texture filtering.

`setTextureCacheSize(size_in_mb)`

Set the size of the texture cache, in megabytes. The viewport will use as much texture memory as it needs, even if it exceeds this level, but textures will be culled once they are no longer used to remain within this limit.

Set the size of the texture cache, in megabytes.

`textureCacheSize()` → `int`

Query the texture cache size, in megabytes.

Query the texture cache size, in megabytes.

`setTextureMaxMemory(size_in_mb)`

Set the maximum size of a single texture, in megabytes. This prevents extremely large textures from starving the graphics hardware’s bandwidth (mostly by 3D textures).

Set the maximum size of a single texture, in megabytes.

`textureMaxMemory()` → `int`

Return the maximum size of a single texture, in megabytes.

Return the maximum size of a single texture, in megabytes.

`setTextureAutoReduce(enable)`

Enable auto-reduction of viewport textures. This attempts to scale down textures to fit within the texture cache.

Enable auto-reduction of viewport textures.

`textureAutoReduce()` → `bool`

Query if auto-reduction of viewport textures is enabled.

Query if auto-reduction of viewport textures is enabled.

`setTextureAutoReduce2D(enable)`

Allow auto-reduction of regular 2D textures.

Allow auto-reduction of regular 2D textures.

`textureAutoReduce2D()` → `bool`

Query if auto-reduction of regular 2D textures is allowed.

Query if auto-reduction of regular 2D textures is allowed.

`setTextureAutoReduce3D(enable)`

Allow auto-reduction of 3D textures (volumes).

Allow auto-reduction of 3D textures (volumes).

`textureAutoReduce3D()` → `bool`

Query if auto-reduction of 3D textures is allowed.

Query if auto-reduction of 3D textures is allowed.

`setTextureResLimit2D(enable)`

Limit the resolution of all 2D textures, so that the width and height cannot exceed the limit. Even if disabled, OpenGL has its own texture limits which will be applied (usually 8k or 16k).

Limit the resolution of all 2D textures, so that the width and height cannot exceed the limit.

`textureResLimit2D()` → `bool`

Query if 2D textures have their resolutions limited.

Query if 2D textures have their resolutions limited.

`setTextureMaxRes2D(res)`

Set the maximum resolution of a 2D texture. `res` is an integer 2-tuple of (width, height). OpenGL has its own limit, and setting this limit higher than that will have no effect. The image will be scaled to fit the limit if it exceeds it.

Set the maximum resolution of a 2D texture.

`textureMaxRes2D()` → 2-tuple of `int`

Return the maximum resolution for a 2D texture.

Return the maximum resolution for a 2D texture.

`setTextureBitDepthLimit2D(viewportTextureDepth)`

Set the maximum bit depth for a 2D texture. Textures with a bit depth higher than this will be downconverted to this bit depth. Textures with an equal or lower bit depth will not be converted.

- `hou.viewportTextureDepth.Compressed8`:

  Compressed, 8b SDR texture format. Smallest memory use.
- `hou.viewportTextureDepth.Fixed8`:

  8b SDR texture format. Good balance between memory and quality.
- `hou.viewportTextureDepth.HDR16`:

  16b HDR texture format. Excellent dynamic range, but more memory use and slower texturing performance.
- `hou.viewportTextureDepth.FullHDR`:

  32b HDR texture format. Extreme dynamic range, but very high memory use and slow texturing performance. Use with care.

Set the maximum bit depth for a 2D texture.

`textureBitDepthLimit2D()` → `hou.viewportTextureDepth`

Query the maximum bit depth for a 2D texture.

- `hou.viewportTextureDepth.Compressed8`:

  Compressed, 8b SDR texture format. Smallest memory use.
- `hou.viewportTextureDepth.Fixed8`:

  8b SDR texture format. Good balance between memory and quality.
- `hou.viewportTextureDepth.HDR16`:

  16b HDR texture format. Excellent dynamic range, but more memory use and slower texturing performance.
- `hou.viewportTextureDepth.FullHDR`:

  32b HDR texture format. Extreme dynamic range, but very high memory use and slow texturing performance. Use with care.

Query the maximum bit depth for a 2D texture.

`setTextureScale2D(scale)`

Uniformly downscale all 2D textures by this fraction (default 1.0, no scale).

Uniformly downscale all 2D textures by this fraction (default 1.0, no scale).

`textureScale2D()` → `float`

Query the uniform scale applied to 2D textures.

Query the uniform scale applied to 2D textures.

`setTextureResLimit3D(enable)`

Limit the resolution of all 3D textures (volumes), so that the width, height, and depth cannot exceed the limit. Even if disabled, OpenGL has its own texture limits which will be applied (usually 2k or 8k).

Limit the resolution of all 3D textures (volumes), so that the width, height, and depth cannot exceed the limit.

`textureResLimit3D()` → `bool`

Query if 3D textures have their resolutions limited.

Query if 3D textures have their resolutions limited.

`setTexture2DSettingsFor3D(enable)`

When enabled, use all the 2D texture settings for 3D textures.

When enabled, use all the 2D texture settings for 3D textures.

`texture2DSettingsFor3D()` → `bool`

Query if the 2D settings are used for 3D textures.

Query if the 2D settings are used for 3D textures.

`setTextureMaxRes3D(res)`

Set the maximum resolution of a 3D texture (volume). `res` is an integer 3-tuple of (width, height, depth). OpenGL has its own limit, and setting this limit higher than that will have no effect. The image will be scaled to fit the limit if it exceeds it.

Set the maximum resolution of a 3D texture (volume).

`textureMaxRes3D()` → 3-tuple of `int`

Query the maximum resolution of a 3D texture (volume).

Query the maximum resolution of a 3D texture (volume).

`setTextureBitDepthLimit3D(viewportTextureDepth)`

Set the maximum bit depth for a 3D texture (volume). Textures with a bit depth higher than this will be downconverted to this bit depth. Textures with an equal or lower bit depth will not be converted. 3D textures do not support compressed formats.

- `hou.viewportTextureDepth.Fixed8`:

  8b SDR texture format. Good balance between memory and quality.
- `hou.viewportTextureDepth.HDR16`:

  16b HDR texture format. Excellent dynamic range, but more memory use and slower texturing performance.
- `hou.viewportTextureDepth.FullHDR`:

  32b HDR texture format. Extreme dynamic range, but very high memory use and slow texturing performance. Use with care.

Set the maximum bit depth for a 3D texture (volume).

`textureBitDepthLimit3D()` → `hou.viewportTextureDepth`

Query the maximum bit depth of a 3D texture (volume).

- `hou.viewportTextureDepth.Fixed8`:

  8b SDR texture format. Good balance between memory and quality.
- `hou.viewportTextureDepth.HDR16`:

  16b HDR texture format. Excellent dynamic range, but more memory use and slower texturing performance.
- `hou.viewportTextureDepth.FullHDR`:

  32b HDR texture format. Extreme dynamic range, but very high memory use and slow texturing performance. Use with extreme care.

Query the maximum bit depth of a 3D texture (volume).

`setTextureScale3D(scale)`

Uniformly downscale all 3D textures (volumes) by this fraction (default 1.0, no scale).

Uniformly downscale all 3D textures (volumes) by this fraction (default 1.0, no scale).

`textureScale3D()` → `float`

Query the uniform scale applied to 3D textures (volumes).

Query the uniform scale applied to 3D textures (volumes).

## Optimize 

`useMaterialStylesheets(enable)`

Enable evaluation of material stylesheets for viewport material assignment.

Enable evaluation of material stylesheets for viewport material assignment.

`usingMaterialStylesheets()` → `bool`

Query if material stylesheet assignment is active.

Query if material stylesheet assignment is active.

`usePerPrimStylesheets(enable)`

Enable evaluation of per-primitive stylesheets.

Enable evaluation of per-primitive stylesheets.

`usingPerPrimStylesheets()` → `bool`

Query if per-primitive stylesheets are evaluated.

Query if per-primitive stylesheets are evaluated.

`usePackedStylesheets(enable)`

Enable assignment of material stylesheets to geometry within packed primitives.

Enable assignment of material stylesheets to geometry within packed primitives.

`usingPackedStylesheets()` → `bool`

Query if material stylesheet assignments are applied to geometry within packed primitives.

Query if material stylesheet assignments are applied to geometry within packed primitives.

`useMaterialOverrides(enable)`

Allow material overrides from material stylesheets and the `material_override` attribute.

Allow material overrides from material stylesheets and the material\_override attribute.

`usingMaterialOverrides()` → `bool`

Query if material overrides are being applied to material assignments.

Query if material overrides are being applied to material assignments.

`setSingleObjectMaterialLimit(num_materials)`

Set the maximum number of material variations for a single object.

Set the maximum number of material variations for a single object.

`singleObjectMaterialLimit()` → `int`

Query the maximum number of material variations for a single object.

Query the maximum number of material variations for a single object.

`setMaterialUpdate(viewportMaterialUpdate)`

Set the material assignment update frequency.

- `hou.viewportMaterialUpdate.Always`:

  Update assignments whenever needed.
- `hou.viewportMaterialUpdate.OffForPlayback`:

  Update assignments whenever needed, but not during playback.
- `hou.viewportMaterialUpdate.Manual`:

  Only update assignments when **Update Materials** is pressed.

Set the material assignment update frequency.

`materialUpdate()` → `hou.viewportMaterialUpdate`

Query the material assignment update frequency.

- `hou.viewportMaterialUpdate.Always`:

  Update assignments whenever needed.
- `hou.viewportMaterialUpdate.OffForPlayback`:

  Update assignments whenever needed, but not during playback.
- `hou.viewportMaterialUpdate.Manual`:

  Only update assignments when **Update Materials** is pressed.

Query the material assignment update frequency.

`setInteractiveMaterialUpdate(enable)`

Update materials when they are changed to reflect their new state. When disabled, **Update Materials** must be pressed manually for changes to be reflected in the viewport.

Update materials when they are changed to reflect their new state.

`interactiveMaterialUpdate()` → `bool`

Query if materials are updated when they change.

Query if materials are updated when they change.

`updateMaterials()`

Manually update all materials and material assignments.

Manually update all materials and material assignments.

`setVisibleObjects(uv)`

Set the mask for all visible objects in the viewport. Wildcards can be used.

Set the mask for all visible objects in the viewport.

`visibleObjects()` → `str`

Query the current visible object mask.

Query the current visible object mask.

`setRemoveBackfaces(enable)`

Cull polygons facing backwards instead of rasterizing them.

Cull polygons facing backwards instead of rasterizing them.

`removeBackfaces()` → `bool`

Query if backwards facing polygons are culled.

Query if backwards facing polygons are culled.

`setHullsOnly(enable)`

Draw only hulls for complex curves and surfaces like NURBS and Beziers.

Draw only hulls for complex curves and surfaces like NURBS and Beziers.

`hullsOnly()` → `bool`

Query if only hulls are drawn for complex curves and surfaces.

Query if only hulls are drawn for complex curves and surfaces.

`setDistanceBasedPackedCulling(enable)`

Enable culling of packed primitives when the polygon count of the visible objects in the frustum exceeds a certain amount, starting with the most distant.

Enable culling of packed primitives when the polygon count of the visible objects in the frustum exceeds a certain amount, starting with the most distant.

`distanceBasedPackedCulling()` → `bool`

Query if packed primitive culling is enabled.

Query if packed primitive culling is enabled.

`setScenePolygonLimit(millions_of_polygons)`

Set the maximum number of polygons in the view frustum, in millions, before the viewport begins culling packed primitives.

Set the maximum number of polygons in the view frustum, in millions, before the viewport begins culling packed primitives.

`scenePolygonLimit()` → `int`

Query the maximum allowed number of polygons in the view frustum, in millions of polygons.

Query the maximum allowed number of polygons in the view frustum, in millions of polygons.

`setPackedBoundingBoxMode(viewportPackedBoxMode)`

Define how culled packed primitives are displayed.

- `hou.viewportPackedBoxMode.NoDisplay`:

  Culled packed primitives are not displayed at all.
- `hou.viewportPackedBoxMode.Wireframe`:

  A wireframe bounding box replaces the packed primitive.
- `hou.viewportPackedBoxMode.Shaded`:

  A shaded bounding box replaces the packed primitive.
- `hou.viewportPackedBoxMode.CurrentShadingMode`:

  A bounding box replaces the packed primitive, drawn wireframe in wireframe shading modes and shaded otherwise.

Define how culled packed primitives are displayed.

`packedBoundingBoxMode()` → `hou.viewportPackedBoxMode`

Query how culled packed primitives are displayed.

- `hou.viewportPackedBoxMode.NoDisplay`:

  Culled packed primitives are not displayed at all.
- `hou.viewportPackedBoxMode.Wireframe`:

  A wireframe bounding box replaces the packed primitive.
- `hou.viewportPackedBoxMode.Shaded`:

  A shaded bounding box replaces the packed primitive.
- `hou.viewportPackedBoxMode.CurrentShadingMode`:

  A bounding box replaces the packed primitive, drawn wireframe in wireframe shading modes and shaded otherwise.

Query how culled packed primitives are displayed.

`setOptimizeGeometry(enable)`

Optimize packed geometry when loaded to make it faster for display (triangulating and splitting meshes).

Optimize packed geometry when loaded to make it faster for display (triangulating and splitting meshes).

`optimizeGeometry()` → `bool`

Query if packed geometry is optimized.

Query if packed geometry is optimized.

`setAgentLODReduction(enable)`

Enable the use of multiple levels of detail for crowd agents, each LOD level being half the polygon count of the previous level.

Enable the use of multiple levels of detail for crowd agents, each LOD level being half the polygon count of the previous level.

`agentLODReduction()` → `bool`

Query if multiple levels of detail (LOD) are generated for crowd agents.

Query if multiple levels of detail (LOD) are generated for crowd agents.

`setAgentLODReductionBias(reduce_bias)`

Set the LOD balance from Performance (0) to Quality (10), which biases which LOD levels are chosen.

Set the LOD balance from Performance (0) to Quality (10), which biases which LOD levels are chosen.

`agentLODReductionBias()` → `int`

Query the LOD bias for agents.

Query the LOD bias for agents.

`setAgentShapePointCutoff(num_points)`

Set the minimum number of points in an agent LOD level. If an LOD level would go below this number, it is not generated.

Set the minimum number of points in an agent LOD level.

`agentShapePointCutoff()` → `int`

Query the minimum number of points in an agent LOD level.

Query the minimum number of points in an agent LOD level.

`setMaxLODLevels(num_levels)`

Set the maximum number of levels to generate for an agent. This will be the original model plus this number.

Set the maximum number of levels to generate for an agent.

`maxLODLevels()` → `int`

Query the maximum number of levels generated for an agent.

Query the maximum number of levels generated for an agent.

`setBaseLODLevel(base_level)`

Set the level to use as the full level of detail model, generally 0 (the original agent model). For very heavy poly count agents, this can be set to higher values to reduce the polygon count of the highest level of detail model.

Set the level to use as the full level of detail model, generally 0 (the original agent model).

`baseLODLevel()` → `int`

Query the base level of detail.

Query the base level of detail.

`setSingleBoneDeform(viewportAgentBoneDeform)`

Set the complexity of bone-based deformation on agents.

- `hou.viewportAgentBoneDeform.Always`:

  Only use 1 bone to deform on all agent instances (the one with the most influence).
- `hou.viewportAgentBoneDeform.ReducedLOD`:

  Use up to 4 bones to deform the highest LOD agent instances, and 1 bone on all the reduced LOD instances.
- `hou.viewportAgentBoneDeform.Disabled`:

  Use up to 4 bones to deform on all agent instances.

Set the complexity of bone-based deformation on agents.

`singleBoneDeform()` → `hou.viewportAgentBoneDeform`

Query the complexity of bone-based deformation on agents.

- `hou.viewportAgentBoneDeform.Always`:

  Only use 1 bone to deform on all agent instances (the one with the most influence).
- `hou.viewportAgentBoneDeform.ReducedLOD`:

  Use up to 4 bones to deform the highest LOD agent instances, and 1 bone on all the reduced LOD instances.
- `hou.viewportAgentBoneDeform.Disabled`:

  Use up to 4 bones to deform on all agent instances.

Query the complexity of bone-based deformation on agents.

`setAgentWireframe(viewportAgentWireframe)`

Set the appearance of agents in wireframe mode.

- `hou.viewportAgentWireframe.Bone`:

  Agents are rendered as bone-based skeletons.
- `hou.viewportAgentWireframe.Line`:

  Agents are rendered as line-based skeletons.

Set the appearance of agents in wireframe mode.

`agentWireframe()` → `hou.viewportAgentWireframe`

Query the appearance of agents in wireframe mode.

- `hou.viewportAgentWireframe.Bone`:

  Agents are rendered as bone-based skeletons.
- `hou.viewportAgentWireframe.Line`:

  Agents are rendered as line-based skeletons.

Query the appearance of agents in wireframe mode.

`setAgentBlendShapes(enable)`

Enable the display of blend shapes for crowd agents.

Enable the display of blend shapes for crowd agents.

`agentBlendShapes()` → `bool`

Query if blend shape display is enabled for crowd agents.

Query if blend shape display is enabled for crowd agents.

---

# hou.Handle

_Kind: unknown_



[hou](index.html)

# hou.Handle class

Gives access to an handle bound to a viewer state.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods) |

## Overview 

The `Handle` class lets you manipulate handles bound to [viewer states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.").

## Methods 

`__init__(scene_viewer, name)`

Creates an object for accessing a handle of a given name. [hou.Handle](Handle.html "Gives access to an handle bound to a viewer state.") is typically used
with python viewer states.

Warning

Handle objects are typically created from a python viewer state constructor. However, calling
methods on `Handle` objects must be done once the state has been entered, exceptions will be
raised otherwise.

`scene_viewer`

A [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") object referencing the scene viewer where the handle is going to be used. Exception is thrown if the scene viewer is not compatible.

`name`

A string to identify the handle object. The name corresponds to the handle’s name used at binding time. See [hou.ViewerStateTemplate.bindHandle](ViewerStateTemplate.html#bindHandle) or
[hou.ViewerStateTemplate.bindStaticHandle](ViewerStateTemplate.html#bindStaticHandle) for details.

```
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self.handle = hou.Handle(scene_viewer, "Transform")

# Create a template to describe the state and its bindings
template = hou.ViewerStateTemplate("mystate", "My Custom State", hou.sopNodeTypeCategory())
template.bindFactory(MyState)
template.bindHandle("xform", "Transform")
```

Creates an object for accessing a handle of a given name.

`name()`: → `string`

The name of this handle.

The name of this handle.

`label()`: → `string`

The label of this handle for UI display purposes.

The label of this handle for UI display purposes.

`show(value)`

Shows or hides the handle.

`value`

`Bool` value, `True` to show the handle, `False` to hide it.

Shows or hides the handle.

`type()`: → `string`

Returns the type name of the handle. The return value corresponds to the type used for binding the handle. See [hou.ViewerStateTemplate.bindHandle](ViewerStateTemplate.html#bindHandle) or
[hou.ViewerStateTemplate.bindStaticHandle](ViewerStateTemplate.html#bindStaticHandle) for details.

Returns the type name of the handle.

`update(immediate, node_update=False, force_update=False)`

Updates the handle if the value in any of its parameters has changed. Useful if a change made to a viewer state requires one of its handle to get updated. For [dynamic handles](../state_handles.html#dynamic-handles), this will trigger a call to the `onStateToHandle` callback, allowing the viewer state to update the proper handle parameter(s).

`immediate`

Controls when the update is performed. If False, the update is delayed until Houdini is on idle.
If True, the update is performed immediately. Defaults to False.

`node_update`

Calling `update` updates the handle parms by default. Set `node_update` to `True` to update the state node parms bound to the handle instead.

Note

This flag is supported for python viewer handles only.

`force_update`

Forces the underlying handle to update (default to False). Typically used with HUD handles to refresh their UI.

Note

This flag is supported for python viewer handles only.

Updates the handle if the value in any of its parameters has changed.

`visible()`: → `bool`

Returns `True` if the handle is visible, `False` otherwise.

Returns True if the handle is visible, False otherwise.

`isValid()`: → `bool`

Returns `True` if the handle has been created properly, `False` otherwise.

Returns True if the handle has been created properly, False otherwise.

`isActive()`: → `bool`

Returns `True` if the handle has been activated, `False` otherwise. This method indicates the handle has been initialized and activated by the current state.

Returns True if the handle has been activated, False otherwise.

`enableParms(parm_names)`

Dynamically enables the parms of this handle specified with `parm_names`. If `handle_parms` is
empty (default), all handle parms are enabled.

Raises exception if the handle is not bound dynamically to a viewer state.

Note

Some handles like `xform` may not display its components right away when enabled. This can
happen if the components were previously disabled. For instance, disabling the rotation (rx,ry,rz)
and re-enabling it again will not restore the previous rotate mode to display the rotation knobs.
Restoring the rotate mode must rather be achieved by cycling the `Y` key or by calling
[hou.Handle.applySetting](Handle.html#applySetting).

See also [hou.Handle.disableParms](Handle.html#disableParms).

`parm_names`

A list of names specifying the handle parms to enable. `parm_names` must contain the handle
parm names as described [here](../state_handles.html#handle_types). Exception is raised if
`parm_names` contains unknown parm names.

Dynamically enables the parms of this handle specified with parm\_names.

`disableParms(parm_names)`

This method does the opposite of [hou.Handle.enableParms](Handle.html#enableParms) and dynamically disables the
handle parms specified in `parm_names`. If `handle_parms` is empty (default), all handle parms
are disabled.

Raises exception if the handle is not bound dynamically to a viewer state.

`parm_names`

A list of names specifying the handle parms to disable. `parm_names` must contain the handle
parm names as described [here](../state_handles.html#handle_types). Exception is raised if
`parm_names` contains unknown parm names.

This method does the opposite of hou.Handle.enableParms and dynamically disables the
handle parms specified in parm\_names.

`applySettings(settings)`

Apply one or more [settings](../state_handles.html#handle_settings) to this handle.

`settings`

A string containing the handle specific settings. Multiple settings must be space separated.

Apply one or more settings to this handle.

`isPersistent()`: → `bool`

Returns `True` if the handle is a [persistent handle](../../basics/handles.html#persist), `False` otherwise.

Returns True if the handle is a persistent handle, False otherwise.

`makePersistent(value)`

Turns this handle to a [persistent handle](../../basics/handles.html#persist) to make it visible when the node’s handle is not selected.

`value`

If `True`, the handle is set as a persistent handle. If `False`, the handle is set to non-persistent and will only be visible when the node is selected.

Note

HUD handles, like [HUD handles](../../basics/hud_handles.html) for parameters, are deleted and removed from the viewer if `value` is `False`.

Turns this handle to a persistent handle to make it visible when the node’s handle is not selected.

`parmPaths()`: → `list of string`

Returns all parm paths mapped to this handle. A parm path is useful for creating a `hou.Parm` object.

Returns all parm paths mapped to this handle.

`nodePath(index)`: → `string`

Returns the node path for this handle.

`index`

The node index. Defaults to 0.

Returns the node path for this handle.

`info()`: → `string`

Returns a JSON dictionary string representing the python handle definition for this handle. Returns an
empty string if the underlying handle type is not a python handle.

See also [hou.ui.viewerHandleInfo](ui.html#viewerHandleInfo)

Returns a JSON dictionary string representing the python handle definition for this handle.

`isDynamic()`: → `bool`

Returns `True` if the handle is bound to a [python state dynamically](ViewerStateTemplate.html#bindHandle).

Returns True if the handle is bound to a python state dynamically.

`makeAsDefault()`

Make the current handle parms values the new default for the underlying handle type.

Make the current handle parms values the new default for the underlying handle type.

`revertToDefault()`

Set the current handle parms values with the handle default values.

Set the current handle parms values with the handle default values.

`revertToFactoryDefault()`

Set the current handle parms values with the parms default values of the node definition.
NOTE

This method overwrites the current handle parms default values as well.

`exportToHDA()`

Adds the handle and its parms to the currently open digital asset editor.

Adds the handle and its parms to the currently open digital asset editor.

`exportParmsToHDA()`

Adds the handle parms to the currently open digital asset editor.

Adds the handle parms to the currently open digital asset editor.

`beginUndo()`

Opens an undo block to perform undoable operations with the underlying handle. All operations performed after

Opens an undo block to perform undoable operations with the underlying handle.

`endUndo()`

Closes an undo block previously opened with [hou.Handle.beginUndo](Handle.html#beginUndo).

Closes an undo block previously opened with hou.Handle.beginUndo.

---

# hou.PluginHotkeyDefinitions

_Kind: unknown_



[hou](index.html)

# hou.PluginHotkeyDefinitions class

Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods) |

## Overview 

The `PluginHotkeyDefinitions` class lets you build a set of hotkey definitions for a [viewer state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") and its menu.

## Methods 

`__init__()`

Creates a [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object.

```
definitions = hou.PluginHotkeyDefinitions()
```

Creates a hou.PluginHotkeyDefinitions object.

`addCommandCategory(symbol, label, description)`

Adds a command category under which new commands will be added. Command
categories define a tree structure for organizing commands. In Houdini
20, the hotkey context and command category are one and the same.

`symbol`

A string containing a full dotted hotkey symbol representing the category. For example:

```
h.pane.gview.state.sop.my_state
```

`label`

A human readable title for the category. For example, “Demo State Operation”.

`description`

A human readable description of the category. This should generally be one to three sentences of help text for the category.

Adds a command category under which new commands will be added.

`addCommand(symbol, label, description)`

Adds a hotkey symbol that represents an action or command.

`symbol`

A string containing a full dotted hotkey symbol.

`label`

A human readable title for the action. For example, “Delete Selected”.

`description`

A human readable description of the action. This should generally be one to three sentences of help text for the action.

Adds a hotkey symbol that represents an action or command.

`addContext(symbol, label, description)`

Adds a context to contain bindings of keys to actions. In Houdini 20, this
is unused as key bindings are associated solely with the command.

`symbol`

A string containing a full dotted hotkey symbol representing the context. For example:

```
h.pane.gview.state.sop.my_state
```

`label`

A human readable title for the context. For example, “Demo State Operation”.

`description`

A human readable description of the context. This should generally be one to three sentences of help text for the context.

Adds a context to contain bindings of keys to actions.

`addDefaultBinding(context, command, assignments, bool apply_platform_modifier_mappings = True)`

Adds a default binding assigning keys to a given command in a given
context. In Houdini 20, where key bindings are associated solely with
the command, only the bindings where the parent command category is
specified as the context are used.

`context`

A string containing a full dotted context symbol representing the contextin which to create the binding. For example:

```
h.pane.gview.state.sop.my_state
```

`command`

A string containing a full dotted hotkey symbol representing the command for the binding. For example:

```
h.pane.gview.state.sop.my_state.do_something
```

`assignments`

An optional list of shortcut strings to be used as the default assignments for this command in this context.

`apply_platform_modifier_mappings`

When True, performs any modifier mappings that apply to the current
platform.

On OSX, this replaces Ctrl+ with Cmd+.

Adds a default binding assigning keys to a given command in a given
context.

`containsCommandCategory(symbol)` → `bool`

Returns whether this hotkey definitions object contains the specified command category.

`symbol`

A string containing a full dotted hotkey symbol representing the category. For example:

```
h.pane.gview.state.sop.my_state
```

Returns whether this hotkey definitions object contains the specified command category.

`containsCommand(symbol)` → `bool`

Returns whether this hotkey definitions object contains the specified command.

`symbol`

A string containing a full dotted hotkey symbol representing the command. For example:

```
h.pane.gview.state.sop.my_state.do_something
```

Returns whether this hotkey definitions object contains the specified command.

`containsContext(symbol)` → `bool`

Returns whether this hotkey definitions object contains the specified context.

`symbol`

A string containing a full dotted hotkey symbol representing the context. For example:

```
h.pane.gview.state.sop.my_state
```

Returns whether this hotkey definitions object contains the specified context.

`containsDefaultBinding(context, command)` → `bool`

Returns whether this hotkey definitions object contains a default binding for the specified command in the specified context.

`context`

A string containing a full dotted hotkey symbol representing the context. For example:

```
h.pane.gview.state.sop.my_state
```

`command`

A string containing a full dotted hotkey symbol representing the command for the binding. For example:

```
h.pane.gview.state.sop.my_state.do_something
```

Returns whether this hotkey definitions object contains a default binding for the specified command in the specified context.

---

# hou.ReferencePlane

_Kind: unknown_



[hou](index.html)

# hou.ReferencePlane class

The reference grid (a.k.a. reference plane) in the scene viewer pane tab.

## Methods 

`sceneViewer()` → [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.")

Return the scene viewer containing this plane.

Return the scene viewer containing this plane.

`isVisible()` → `bool`

Return whether the grid is visible in the viewer.

Return whether the grid is visible in the viewer.

`setIsVisible(on)`

Make this grid visible or invisible in the viewer.

Make this grid visible or invisible in the viewer.

`transform()` → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Return the transformation matrix for this plane.

When the transformation matrix is the identity matrix, the plane’s
bottom-left corner is at the origin and it sits in the XY plane. In this
orientation, increasing the number of cells in x or the size of a cell in x
grows the plane outward from the origin along the x-axis. Similarly,
increasing the number of cells or size of a cell in y grows the plane along
the y-axis.

Note that the transformation matrix does not contain any scale information.
The reference plane extends to infinity.

The following function will return the normal of the plane:

```
def normal(reference_plane):
    return hou.Vector3(0, 0, 1) * reference_plane.transform().inverted().transposed()
```

Return the transformation matrix for this plane.

`setTransform(matrix)`

Set the transformation matrix for this plane to a [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.").

This matrix is used to translate and rotate the plane. See the
[transform](ReferencePlane.html#transform) method for more information.

Note that scale information inside the transformation matrix is ignored.

The following function will change the position of the origin of the plane:

```
def set_origin(reference_plane, new_origin):
    translation = hou.hmath.buildTranslate(hou.Vector3(new_origin) - origin(reference_plane))
    reference_plane.setTransform(reference_plane.transform() * translation)

def origin(reference_plane):
    return hou.Vector3(0, 0, 0) * reference_plane.transform()
```

The following function will change the normal of the plane:

```
def set_normal(reference_plane, normal_vector):
    existing_rotation = hou.Matrix4(reference_plane.transform().extractRotationMatrix3())
    rotation = existing_rotation * normal(reference_plane).matrixToRotateTo(normal_vector)
    translation = hou.hmath.buildTranslate(origin(reference_plane))
    reference_plane.setTransform(rotation * translation)

def normal(reference_plane):
    return hou.Vector3(0, 0, 1) * reference_plane.transform().inverted().transposed()

def origin(reference_plane):
    return hou.Vector3(0, 0, 0) * reference_plane.transform()
```

Set the transformation matrix for this plane to a hou.Matrix4.

`cellSize()` → `tuple` of `float`

Return the x and y sizes (width and height) of one cell in the grid of
cells. The return value is a tuple of two floats.

Return the x and y sizes (width and height) of one cell in the grid of
cells.

`setCellSize(size)`

Change the x and y sizes (width and height) of each cell in the grid of
cells. `size` is a sequence of two floats.

Changing the size of each cell will change the total size of the grid.

Change the x and y sizes (width and height) of each cell in the grid of
cells.

`numberOfCellsPerRulerLine()` → `tuple` of `int`

Return the number of cells in the x and y directions between ruler lines.
Ruler lines are darker than the normal lines drawn between grid cells.

Return the number of cells in the x and y directions between ruler lines.

`setNumberOfCellsPerRulerLine(number)`

Set the number of cells in the x and y directions between ruler lines.
`number` is a sequence of two integers.

For example if `number` is `(1, 1)`, Houdini will draw ruler lines
between every cell in the grid.

To turn off ruler lines entirely, call this method with `(0, 0)`.

Set the number of cells in the x and y directions between ruler lines.

---

# hou.SceneViewer

_Kind: unknown_



[hou](index.html)

# hou.SceneViewer class

Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Current selection](#current-selection)   - [Current Highlight](#current-highlight)   - [Prompting for a selection](#prompting-for-a-selection)   - [Viewer state](#viewer-state)   - [Modeling](#modeling)   - [Split views](#viewport_methods)   - [Snapping](#snapping)   - [View options](#view-options)   - [LOP Viewer Options](#lop-viewer-options)   - [Group list](#group-list)   - [Memories and snapshots](#memories-and-snapshots)   - [Quick renders and flipbooks](#quick-renders-and-flipbooks)   - [Window](#window)   - [Color Correction](#color-correction)   - [Toolbars](#toolbars)   - [Interaction](#interaction)   - [Metadata](#metadata)   - [Callbacks](#callbacks)   - [Methods from [hou.PaneTab](PaneTab.html)](#methods-from-hou-panetab)   - [Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html)](#methods-from-hou-pathbasedpanetab) |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - [hou.PathBasedPaneTab](PathBasedPaneTab.html)  - **hou.SceneViewer** |

## Overview 

A *viewer* is a type of pane that shows the scene. The viewer’s contents is conceptually divided into *viewports*. By default, the scene viewer shows a single viewport, the Perspective view. However, you can use the [view layout controls](../../basics/view.html) to, for example, split the view into four viewports (Perspective, Top, Front, and Right views). Viewports are the parts of the interface that actually display the scene to the user.

To get a reference to a scene viewer, see the following methods:

[hou.ui.paneTabOfType](ui.html#paneTabOfType)

Use `hou.ui.paneTabOfType(hou.paneTabType.SceneViewer)` to get a Scene Viewer pane tab in the current pane layout. If the current layout has no Scene Viewer pane tab, this returns `None`.

To be more precise about which viewer you grab in a possible multi-viewer layout, see also [hou.ui.curDesktop](ui.html#curDesktop) to get a [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") object representing the current pane layout, and [hou.Desktop.sceneViewers](Desktop.html#sceneViewers) to get a list of scene viewer pane tabs in the current layout.

## Methods 

## Current selection 

`currentGeometrySelection()` → [hou.GeometrySelection](GeometrySelection.html "Represents a component selection performed by the user in a viewport.")

Returns the current geometry selection if the viewer is in a geometry
select mode and otherwise returns None.

Returns the current geometry selection if the viewer is in a geometry
select mode and otherwise returns None.

`setCurrentGeometrySelection(geometry_type, nodes, selections)`

Replaces a current geometry selection if the viewer is in a geometry
select mode and otherwise raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available."). Any of the
specified selections not matching geometry\_type will be automatically
converted to that type where possible.

Replaces a current geometry selection if the viewer is in a geometry
select mode and otherwise raises hou.NotAvailable.

`currentSceneGraphSelection()` → tuple of string

Returns a tuple of scene graph paths for primitives selection in the
scene viewer.

Returns a tuple of scene graph paths for primitives selection in the
scene viewer.

`setCurrentSceneGraphSelection(selection, fix_selection_paths=True)`

Set the current scene graph primitive selection. Set `fix_selection_paths`
to `True` to automatically fix empty or invalid paths in the `selection`.
Otherwise invalid paths raise [hou.ValueError](ValueError.html).

Set the current scene graph primitive selection.

`currentGeometrySelectionParm()` → string

Returns the current geometry selection parameter string if the viewer is
doing a scripted selection. This holds the `select_parm` argument given to methods
such as `selectGeometry`.

Returns the current geometry selection parameter string if the viewer is
doing a scripted selection.

## Current Highlight 

`sceneGraphHighlight()` → tuple of string

Returns which prims in the viewport are highlighted.

Returns which prims in the viewport are highlighted.

`setSceneGraphHighlight(selection)`

Highlight the named prims in the viewport. Passing an empty list will clear the highlight.
This does not affect selection.

Highlight the named prims in the viewport.

## Prompting for a selection 

`selectObjects(prompt='Select objects', sel_index=0, allow_drag=False, quick_select=False, use_existing_selection=True, allow_multisel=True, allowed_types=('*',), icon=None, label=None, prior_selection_paths=[], prior_selection_ids=[], prior_selections=[], toolbox_templategroup=None, toolbox1_templategroup=None, select_parm="")` → tuple of Nodes

This method is not yet documented.

`selectGeometry(prompt='Select geometry', sel_index=0, allow_drag=False, quick_select=False, use_existing_selection=True, initial_selection = None, initial_selection_type = None, ordered=False, geometry_types=(), primitive_types=(), allow_obj_sel=True, icon=None, label=None, prior_selection_paths=[], prior_selection_ids=[], prior_selections=[], allow_other_sops=True, consume_selections=True, toolbox_templategroup=None, toolbox1_templategroup=None, confirm_existing=False, pick_at_obj_level=False, select_parm="")` → GeometrySelection

This method is not yet documented.

`selectPositions(prompt='Click to specify a position', number_of_positions=1, min_number_of_positions=-1, connect_positions=True, show_coordinates=True, bbox=BoundingBox(), position_type=positionType.WorldSpace, icon=None, label=None, toolbox_templategroup=None, toolbox1_templategroup=None, select_parm="")` → tuple of Vector3s

This method is not yet documented.

`selectOrientedPositions(prompt='Click to specify a position', number_of_positions=1, min_number_of_positions=-1, connect_positions=True, show_coordinates=True, bbox=BoundingBox(),icon=None, label=None, toolbox_templategroup=None, toolbox1_templategroup=None, select_parm="")` → tuple of (Vector3, Matrix3) tuples

This method is very similar to [hou.SceneViewer.selectPositions](SceneViewer.html#selectPositions), except the position type
is always world space, and instead of a tuple of positions this returns a tuple
of `(position, orientation)` pairs, with the position a [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")
and the orientation a [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.").
This allows you to prompt the user for oriented position, respecting possible orientation aids such as
[the construction plane](../../model/aids.html#cplane) and
[alignment](../../model/aids.html#align).

This method is very similar to hou.SceneViewer.selectPositions, except the position type
is always world space, and instead of a tuple of positions this returns a tuple
of (position, orientation) pairs, with the position a hou.Vector3
and the orientation a hou.Matrix3.

`selectDynamics(prompt='Select dynamics objects', sel_index=0, allow_objects=True, allow_modifiers=False, quick_select=False, use_existing_selection=True, allow_multisel=True, icon=None, label=None, prior_selection_paths=[], prior_selection_ids=[], prior_selections=[], toolbox_templategroup=None, toolbox1_templategroup=None, select_parm="")` → tuple of [hou.DopData](DopData.html "A piece of data stored inside a DOP network’s simulation.")

This method is not yet documented.

`selectDynamicsPoints(prompt='Select dynamics points', sel_index=0, quick_select=False, use_existing_selection=True, allow_multisel=True, only_select_points=True, object_based_point_selection=False, use_last_selected_object=False, icon=None, label=None, prior_selection_paths=[], prior_selection_ids=[], prior_selections=[], toolbox_templategroup=None, toolbox1_templategroup=None, select_parm="")` → tuple of ([hou.DopData](DopData.html "A piece of data stored inside a DOP network’s simulation."), [hou.GeometrySelection](GeometrySelection.html "Represents a component selection performed by the user in a viewport."))

This method is not yet documented.

`selectDynamicsPolygons(prompt='Select dynamics polygons', sel_index=0, quick_select=False, use_existing_selection=True, object_based_point_selection=False, use_last_selected_object=False, icon=None, label=None, prior_selection_paths=[], prior_selection_ids=[], prior_selections=[], toolbox_templategroup=None, toolbox1_templategroup=None, select_parm="")` → tuple of ([hou.DopData](DopData.html "A piece of data stored inside a DOP network’s simulation."), [hou.GeometrySelection](GeometrySelection.html "Represents a component selection performed by the user in a viewport."))

This method is not yet documented.

`selectSceneGraph(prompt='Select primitives', preselection=[], prim_mask=hou.scenePrimMask.ViewerSetting, quick_select=False, use_existing_selection=True, confirm_existing=False, allow_multisel=True, allow_drag=True, propagate_selection=True, path_prefix_mask='', prim_kind='', validate_selection_for_node=None, select_parm='', allow_kind_mismatch=hou.optionalBool.NoOpinion, allow_instance_proxies=hou.optionalBool.NoOpinion, fix_preselection_paths=True)` → tuple of string

This method is not yet documented.

`selectSceneGraphInstances(prompt='Select point instances', preselection=[], quick_select=False, use_existing_selection=True, confirm_existing=False, allow_multisel=True, allow_drag=True, path_prefix_mask="", instance_level=0, instance_indices_only=False, validate_selection_for_node=None, select_parm="")` → tuple of string

This method is not yet documented.

`stageSerial()` → int

Integer that is increased every time the Scene Graph View data is modified.
Only count on this number to be bigger when changes occur, and not
necessarily incremented by 1.

Integer that is increased every time the Scene Graph View data is modified.

`locateSceneGraphPrim(x, y)` → (float, string)

Find the primitive located at at the specified pixel coordinates. Returns a tuple of screen depth at the hit location and primitive path. Returns (-1, “”) when no primitive is found.

Find the primitive located at at the specified pixel coordinates.

## Viewer state 

`currentState()` → string

Returns the name of the viewer’s current tool state.

Returns the name of the viewer’s current tool state.

`setCurrentState(state, wait_for_exit=False, generate=hou.stateGenerateMode.Insert, request_new_on_generate=True, ex_situ_generate=False)`

Sets the current tool state of the viewer.
If wait\_for\_exit is True, then the function will not return until the
viewer exits the tool.

generate

A [hou.stateGenerateMode](stateGenerateMode.html "Enumeration of possible node generation modes by states.") enumeration value to specify how a new
node should be generated, inserted inline or into a new branch.

request\_new\_on\_generate

Some states reuse the current node whenever possible. Setting this
argument to True requests that such states generate a new node.

ex\_situ\_generate

Some states do things like initialize their selectors from stashed
temporary selections or cook selections during generation. Such
actions make sense when the state is launched in situ, but are not
desired if the script first changed network levels or displayed nodes
so that the viewer context the state starts with differs from the one
the user sees when triggering the script. Setting this argument to
True tells the state not to assume that the viewer context at the time
of generation matches what the user expects.

Sets the current tool state of the viewer.

`enterCurrentNodeState(wait_for_exit=False)`

Enters the viewer into the node-specific tool state of the last selected
node.
If wait\_for\_exit is True, then the function will not return until the
viewer exits the tool.

Enters the viewer into the node-specific tool state of the last selected
node.

`enterViewState(wait_for_exit=False)`

Enters the viewer into view tool state.
If wait\_for\_exit is True, then the function will not return until the
viewer exits the tool.

Enters the viewer into view tool state.

`enterTranslateToolState(wait_for_exit=False)`

Enters the viewer into translate tool state.
This is available only for the node contexts that support the move tools.
If wait\_for\_exit is True, then the function will not return until the
viewer exits the tool.

Enters the viewer into translate tool state.

`enterRotateToolState(wait_for_exit=False)`

Enters the viewer into rotate tool state.
This is available only for the node contexts that support the move tools.
If wait\_for\_exit is True, then the function will not return until the
viewer exits the tool.

Enters the viewer into rotate tool state.

`enterScaleToolState(wait_for_exit=False)`

Enters the viewer into scale tool state.
This is available only for the node contexts that support the move tools.
If wait\_for\_exit is True, then the function will not return until the
viewer exits the tool.

Enters the viewer into scale tool state.

`beginStateUndo(label)`

Opens an undo block to perform undoable operations with the current viewer
state. All operations performed after the opening will appear as one single
operation on the undo stack. Use [hou.SceneViewer.endStateUndo](SceneViewer.html#endStateUndo) to close an open block.

`beginStateUndo` and `endStateUndo` can be used for managing an undo block that begins in
one function but ends in another one. Only one undo block is supported for a sequence of
undoable operations. Exceptions will be raised if a call to a second `beginStateUndo` is
detected before the undo block is closed by `endStateUndo`.

Python state example of a valid undo block:

```
def onMouseEvent(self, kwargs):
    ui_event = kwargs["ui_event"]
    node = kwargs["node"]
    if ui_event.reason() == hou.uiEventReason.Start:
        # left mouse button pressed
        self.scale = node.parent().parm("scale").evalAsFloat()
        self.scene_viewer.beginStateUndo('scale')

    if ui_event.reason() == hou.uiEventReason.Active:
        # left mouse button down while the mouse is moving
        self.scale *= 1.01
        node.parent().parm("scale").set(self.scale)

    if ui_event.reason() == hou.uiEventReason.Changed:
        # left mouse button released
        self.scene_viewer.endStateUndo()
```

Example of a non-valid undo block that raises an exception:

```
def onMouseEvent(self, kwargs):
    ui_event = kwargs["ui_event"]
    node = kwargs["node"]
    if ui_event.reason() == hou.uiEventReason.Start:
        # left mouse button pressed
        self.tx = node.parent().parm("tx").evalAsFloat()
        self.scale = node.parent().parm("scale").evalAsFloat()
        self.scene_viewer.beginStateUndo('scale')

    if ui_event.reason() == hou.uiEventReason.Active:
        # left mouse button down while the mouse is moving
        self.scale *= 1.01
        node.parent().parm("scale").set(self.scale)

        self.scene_viewer.beginStateUndo('move x')
        self.tx += 0.2
        node.parent().parm("tx").set(self.tx)
        self.scene_viewer.endStateUndo()

    if ui_event.reason() == hou.uiEventReason.Changed:
        # left mouse button released
        self.scene_viewer.endStateUndo()
```

`label`

The label of the undo block used for displaying the undo operation in the Edit menu. An exception is raised if the label is empty.

Opens an undo block to perform undoable operations with the current viewer
state.

`endStateUndo()`

Closes an undo block previously opened with [hou.SceneViewer.beginStateUndo](SceneViewer.html#beginStateUndo).

`endStateUndo` will raise an exception if called before `beginStateUndo`.

Closes an undo block previously opened with hou.SceneViewer.beginStateUndo.

`showHandle(name, value)`

Shows or hides a display handle linked to the current tool state. This API is typically used with [Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") and can be called from any python state callbacks – with one small caveat. Avoid calling `showHandle` from the python state constructor, doing so will lead to a runtime error.

See also [hou.Handle.show](Handle.html#show).

`name`

The name of the handle as specified with [hou.ViewerStateTemplate.bindHandle](ViewerStateTemplate.html#bindHandle)

`value`

`Bool` value, `True` to show the handle, `False` to hide it.

Shows or hides a display handle linked to the current tool state.

`bindViewerHandle(handle_type, name, settings=None, cache_previous_parms=False, handle_parms=None)`

Binds a dynamic viewer handle to the current viewer state similarly to [hou.ViewerStateTemplate.bindHandle](ViewerStateTemplate.html#bindHandle). Unlike `bindHandle` though, this method creates and
initializes the handle in a dynamic fashion, there is no need to register in advance the handle with the viewer state. You can call `bindViewerHandle`
from almost anywhere in Houdini (from the viewer state handlers, from a python script, etc…), however it can only be called while the viewer state is running.

To remove the viewer handles added with `bindViewerHandle`, use [hou.SceneViewer.unbindViewerHandle](SceneViewer.html#unbindViewerHandle). Houdini will take care of removing automatically all viewer
handles added with `bindViewerHandle` when the state exits, there is no need do it by yourself.

This method works only with python states, an exception is raised if the state is not a python state.

`handle_type`

A string naming the type of handle. See [State handle types](../state_handles.html#handle-types) for a list of handle types to choose from.

`name`

A string to use to identify the handle. Each binding’s name must be unique *within this state*. Trying to bind the same name more than once will raise an exception.

`settings`

A string containing specific [settings](../state_handles.html#handle_settings) of the handle. Multiple settings must be space separated.

`cache_previous_parms`

If True, the handle retains a record of previous values. This can be useful if you want your code to calculate deltas as the user moves the handle, for example to know how fast the user is dragging the handle.

`handle_parms`

An array of handle parm names to specify the parms to enable, only the parms contained in the array will be available to the python state callbacks.
All handle parms are enabled when `handle_parms` is empty (default).

Binds a dynamic viewer handle to the current viewer state similarly to hou.ViewerStateTemplate.bindHandle.

`bindViewerHandleStatic(handle_type, name, bindings, settings=None)`

Binds a static viewer handle to the current viewer state similarly to [hou.ViewerStateTemplate.bindHandleStatic](ViewerStateTemplate.html#bindHandleStatic). Unlike `bindHandleStatic` though, this method creates and
initializes the handle in a dynamic fashion, there is no need to register in advance the handle with the viewer state. You can call `bindViewerHandleStatic`
from almost anywhere in Houdini (from the viewer state handlers, from a python script, etc…), however it can only be called while the viewer state is running.

To remove the viewer handles added with `bindViewerHandleStatic`, use [hou.SceneViewer.unbindViewerHandle](SceneViewer.html#unbindViewerHandle). Houdini will take care of removing automatically all viewer
handles added with `bindViewerHandleStatic` when the state exits, there is no need do it by yourself.

This method works only with python states, an exception is raised if the state is not a python state.

`handle_type`

A string naming the type of handle.

`name`

A unique string to use to identify the handle. Each binding’s name must be unique *within this state*. Trying to bind the same name more than once will raise an exception.

`bindings`

A list of `("node_parm_name", "handle_parm_name")` tuples. This binds the parts of the handle to individual parameters on the node.

`settings`

A string containing specific [settings](../state_handles.html#handle_settings) of a handle. Multiple settings must be space separated.

Binds a static viewer handle to the current viewer state similarly to hou.ViewerStateTemplate.bindHandleStatic.

`unbindViewerHandle(name)`

Removes a viewer handle from the current python state. `unbindViewerHandle` can only unbind the viewer handles that were dynamically added with [hou.SceneViewer.bindViewerHandle](SceneViewer.html#bindViewerHandle) or
[hou.SceneViewer.bindViewerHandleStatic](SceneViewer.html#bindViewerHandleStatic). An exception is raised if the viewer handle to unbind is a state registered viewer handle.

This method works only with python states, an exception is raised if the state is not a python state.

`name`

The viewer handle name to unbind. This is the name used when binding the handle with `bindViewerHandle` or `bindViewerHandleStatic`.

Removes a viewer handle from the current python state.

`openVisualizerEditor(visualizer)`

If the provided ViewportVisualizer exists, open the interactive
visualizer editor dialog for that visualizer.

If the provided ViewportVisualizer exists, open the interactive
visualizer editor dialog for that visualizer.

`openOptionDialog(path, label)`

Opens Display Options dialog and highlight the specified label.

`path`

A colon-separated string that specifies the tab and group(s) the label
belongs to. E.g, “Geometry:Volume Quality”.

`label`

The label to be highlighted.

Opens Display Options dialog and highlight the specified label.

`triggerStateSelector(action, name=None)`

Triggers an action on a selector of the current state. The state must be a [Python state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") type or an exception is thrown.

`action`

The type of action to trigger as specified with [hou.triggerSelectorAction](triggerSelectorAction.html "Enumerator representing the type of action a state selector can perform if triggered with .").

`name`

The name of a selector to trigger, should match the name used for registering the selector, see [hou.ViewerStateTemplate.bindGeometrySelector](ViewerStateTemplate.html#bindGeometrySelector)
or [hou.ViewerStateTemplate.bindObjectSelector](ViewerStateTemplate.html#bindObjectSelector) for details.

The value can be empty (default) in which case the state first registered selector is triggered. An exception is thrown if `name` is not a known selector.

Triggers an action on a selector of the current state.

`currentStateSelector()` → `string`

Returns the name of the current state selector. If no selector is active, an empty string is returned. The state must be a [Python state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") type or an exception is thrown.

Returns the name of the current state selector.

`runStateCommand(name, args=None)`

Executes a command implemented by the active python state. A state command can be invoked by specifying a name identifier along with input arguments.

An exception is thrown if the state is not a [Python state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") type or the state is not running.

`name`

The command name identifier.

`args`

A `python` object holding the command specific arguments. Defaults to None.

An implementation example of a state command.

```
import hou
import viewerstate.utils as su

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer    
        self.text_size = 5
        self.text_color = 'yellow'

        # drawable for drawing a text string in the viewport
        self.text_drawable = hou.TextDrawable(self.scene_viewer, 'text_drawable_name',
            params = {'margins': (10.0,-10.0), 
                'origin' : hou.drawableTextOrigin.UpperLeft,
                'multi_line' : True} )
        self.text_drawable.show(True)

    def onCommand( self, kwargs ):        
        # Command to update the viewport text 
        name = kwargs['command']
        args = kwargs['command_args']
        state_parms = kwargs['state_parms']

        if name == 'update_text':
            # update settings
            state_parms['text']['value'] = args['text'];
            self.text_color = args['color']
            self.text_size = args['size']
            # force a viewport redraw
            self.scene_viewer.curViewport().draw()

    def onDraw( self, kwargs ):
        # Draw the text in the viewport upper left
        handle = kwargs['draw_handle']
        state_parms = kwargs['state_parms']

        (x,y,width,height) = self.scene_viewer.curViewport().size()
        text = '<font color="%s", size=%d>%s</font>' % (self.text_color, 
            self.text_size, state_parms['text']['value'])        
        self.text_drawable.draw( handle, params = {'text': text, 'translate': (0.0, height, 0.0)} )

def registerState():
    state_typename = kwargs['type'].definition().sections()['DefaultState'].contents() 
    state_label = "State command demo"
    state_cat = hou.objNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)

    template.bindFactory(State)

    template.bindParameter( hou.parmTemplateType.String, name="text", label="Text",
        default_value="Lorem ipsum dolor sit amet." )

    hou.ui.registerViewerState(template)    

def unregisterState():
    state_typename = kwargs['type'].definition().sections()['DefaultState'].contents() 
    try:
        hou.ui.unregisterViewerState(state_typename)
    except hou.StateNotRegistered:
        pass
    except:
        raise
```

Here’s how to invoke the command.

```
import toolutils

args = { 'text': text, 'color': color, 'size': size }
toolutils.sceneViewer().runStateCommand( 'update_text', args = args )
```

Executes a command implemented by the active python state.

`geometryVisibility(sop_node)`

Return `False` if setGeometryVisibility was called to hide the geometry or `True` otherwise.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the geometry isn’t in the current viewport.

Return False if setGeometryVisibility was called to hide the geometry or True otherwise.

`setGeometryVisibility(sop_node, on)`

Control a viewport visibility override for a given geometry node.
This can be used by a Python State to temporary hide the viewport geometry
when a state draws an alternate visualization using drawables.
The viewport geometry visibility doesn’t persist and is reverted to `True`
when switching the display flag or reselecting nodes.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the geometry isn’t in the current viewport.

Control a viewport visibility override for a given geometry node.

`selectDrawableGeometry(drawable_selection, selection_modifier=hou.pickModifier.Replace)`

Performs a drawable geometry selection. This method works only when a [drawable selector](ViewerStateTemplate.html#bindDrawableSelector) is running, it
can be called either from the python state [implementing the selector](../state_selectors.html#drawable_selector) or from a regular python script. Calling this method
will trigger the python state’s [`onSelection`](../python_states.html#selection_event_handlers) handler.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no drawable selector is running or [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the input arguments are invalid.

`drawable_selection`

A dictionary describing the drawable elements to select, the content of the dictionary is described [here](../state_selectors.html#drawable_selection).

`selection_modifier`

The selection modifier for the selection. Defaults to [hou.pickModifier.Replace](pickModifier.html#Replace).

Performs a drawable geometry selection.

## Modeling 

`constructionPlane()` → [hou.ConstructionPlane](ConstructionPlane.html "The grid (a.k.a. construction plane) in the scene viewer pane tab.")

Return the construction plane (or grid) in the perspective viewport of
this viewer.

See [hou.ConstructionPlane](ConstructionPlane.html "The grid (a.k.a. construction plane) in the scene viewer pane tab.") for more information.

Return the construction plane (or grid) in the perspective viewport of
this viewer.

`referencePlane()` → [hou.ReferencePlane](ReferencePlane.html "The reference grid (a.k.a. reference plane) in the scene viewer pane tab.")

Return the reference plane (or grid) in the perspective viewport of
this viewer.

See [hou.ReferencePlane](ReferencePlane.html "The reference grid (a.k.a. reference plane) in the scene viewer pane tab.") for more information.

Return the reference plane (or grid) in the perspective viewport of
this viewer.

`showCurrentSopGeometry(value)`

Set the geometry display flag, on or off, on the current SOP node. When the flag is on, the
viewport displays the geometry attached to the node, or hides when it’s off. The flag is
on by default when a SOP state enters.

Consider this scenario, the display flag is set to true on a downstream node, but an upstream
node is selected. When you enter the node’s state, normally the viewport will show the upstream
node’s geometry in wireframe, but the display node in shaded. In some cases, the state wants to
set parameters on the selected node whose result is best visualized in the downstream node. In
this case, `showCurrentSopGeometry` can be used to turn off the display of the upstream node’s
geometry.

Note

For SOP Python states, Houdini remembers the current node’s geometry display flag when the
state enters and will set it back to its original value when the state exits.

See [hou.SceneViewer.isShowingCurrentSopGeometry](SceneViewer.html#isShowingCurrentSopGeometry).

Set the geometry display flag, on or off, on the current SOP node.

`isShowingCurrentSopGeometry(value)` → bool

Returns the current node’s geometry display flag. See [hou.SceneViewer.showCurrentSopGeometry](SceneViewer.html#showCurrentSopGeometry).

Returns the current node’s geometry display flag.

## Split views 

`viewports()` → tuple of [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")s

This method is not yet documented.

`findViewport(name)` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

This method is not yet documented.

`curViewport()` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

Returns this viewer’s current viewport. The current viewport is the one
containing the mouse cursor. If the cursor is not in a viewport, then the
selected, or active, viewport is returned.

Returns this viewer’s current viewport.

`selectedViewport()` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

Returns this viewer’s selected viewport. Viewports can be selected by holding `Space` and pressing the `N` key.

Returns this viewer’s selected viewport.

`viewportLayout()` → [hou.geometryViewportLayout](geometryViewportLayout.html "Enumeration of viewport layouts.")

Returns the current viewport layout as a [hou.geometryViewportLayout](geometryViewportLayout.html "Enumeration of viewport layouts.") value.

Returns the current viewport layout as a hou.geometryViewportLayout value.

`setViewportLayout(layout, single=-1)`

Sets the viewer’s viewport layout.

`layout`

A [hou.geometryViewportLayout](geometryViewportLayout.html "Enumeration of viewport layouts.") value. For example, to set the viewer to show four viewports at the corners:

```
viewer_pane.setViewportLayout(hou.geometryViewportLayout.Quad)
```

`single`

If you specify the [/hom/hou/hou.geometryViewportLayout.html#Single](hou.geometryViewportLayout.html#Single) layout, this argument lets you specify which of the four viewports from the quad view to show as the single

|  |  |
| --- | --- |
| `-1` | Use the current viewport (the viewport the mouse is/was over). |
| `0` | Use the top-left viewport from the quad layout (usually the Top view). |
| `1` | Use the top-right viewport from the quad layout (usually the Perspective view). |
| `2` | Use the bottom-left viewport from the quad layout (usually the Front view). |
| `3` | Use the bottom-right viewport from the quad layout (usually the Right view). |

Sets the viewer’s viewport layout.

`setPromptMessage(msg, msg_type=promptMessageType.Prompt)`

Sets the viewport to display a message at the bottom of the screen.

`msg`

Text message to display.

`msg_type`

A [hou.promptMessageType](promptMessageType.html "Viewport Prompt Message Type") value representing the type of message to display. Defaults to [hou.promptMessageType.Prompt](promptMessageType.html#Prompt).

Sets the viewport to display a message at the bottom of the screen.

`clearPromptMessage()`

Clear the prompt message previously set with [hou.SceneViewer.setPromptMessage](SceneViewer.html#setPromptMessage).

Clear the prompt message previously set with hou.SceneViewer.setPromptMessage.

`flashMessage(imagefile, msg, duration=1.0, [Hom:hou.GeometryViewport] = None)`

Flashes a message in the upper left corner of the scene viewer. The image file specified will be scaled and placed before the message. It will fade out over the specified duration in seconds. An optional hou.GeometryViewport can be used to draw in a specific viewport of the viewer.

Flashes a message in the upper left corner of the scene viewer.

`hudInfo(show=-1, state=None, template=None, values=None, panel=hou.hudPanel.ToolInfo, terminate=False, update_hotkey_bindings=False)`

Creates, updates, or controls a read-only heads-up-display panel in the viewer. The HUD panel extends across viewport divisions.

This interface is experimental and subject to change. See [Python state info panels](../hud_info.html "Your Python state can display an info panel displaying hotkey and mouse usage hints, as well as current settings.") for more information.

- Houdini will automatically clear the HUD panel when the tool/state changes.
- Houdini will automatically hide/show the panel when the user presses `⇧ Shift` + `F1`.

`show`

Show the HUD if True or hide it if False. This option is a tri-state option and is ignored by default.

`state`

Specifies the display state for the [hou.hudPanel.ToolInfo](hudPanel.html#ToolInfo) panel. See [hou.hudInfoState](hudInfoState.html "Enumeration of states for controling the  panel.") for details.

`template`

A dictionary describing the HUD template to format the information to display.

`values`

A dictionary of values for updating the information displayed by the HUD.

`panel`

Identifier for specifying the layout and home location of the HUD. Defaults to [hou.hudPanel.ToolInfo](hudPanel.html#ToolInfo).

`terminate`

Delete the HUD identified with `panel` and remove it from the viewport if currently displayed, other arguments are ignored. Defaults to False.

`update_hotkey_bindings`

Will redo the lookup of keys bound to hotkey symbols when True.

See [viewer HUD info panels](../hud_info.html "Your Python state can display an info panel displaying hotkey and mouse usage hints, as well as current settings.") for more information.

Creates, updates, or controls a read-only heads-up-display panel in the viewer.

`hotkeyAssignments(hotkey_symbols)` → `tuple` of `tuple` of `str`

Return a tuple of strings that represent the hotkeys currently assigned to
each action associated with a tuple of hotkey symbols. The key strings are
of the form returned by the [hou.ui.hotkeys](ui.html#hotkeys) method, which is a
combination of the symbol on the key, and any modifier keys involved, such
as `"Ctrl+Shift+G"`.

Return a tuple of strings that represent the hotkeys currently assigned to
each action associated with a tuple of hotkey symbols.

## Snapping 

`snappingMode()`

This method is not yet documented.

`setSnappingMode(snapping_mode)`

This method is not yet documented.

`isSnappingToCurrentGeometry()`

Returns whether snapping to current geometry is enabled for the current
snapping mode.

Returns whether snapping to current geometry is enabled for the current
snapping mode.

`setSnapToCurrentGeometry(on)`

Sets whether or not snapping to current geometry is enabled for the current
snapping mode.

Sets whether or not snapping to current geometry is enabled for the current
snapping mode.

`isSnappingToTemplates()`

This method is not yet documented.

`setSnapToTemplates(on)`

This method is not yet documented.

`isSnappingToOtherObjects()`

This method is not yet documented.

`setSnapToOtherObjects(on)`

This method is not yet documented.

`isSnappingToGuides()` → `bool`

Returns whether snapping to guides is enabled for the current snapping mode.

Returns whether snapping to guides is enabled for the current snapping mode.

`setSnapToGuides(on)`

Sets whether or not snapping to guides is enabled for the current snapping
mode.

Sets whether or not snapping to guides is enabled for the current snapping
mode.

`isDepthSnapping()`

This method is not yet documented.

`setDepthSnapping(on)`

This method is not yet documented.

`isOrientingOnSnap()`

This method is not yet documented.

`setOrientOnSnap(on)`

This method is not yet documented.

`snappingGravity()`: → `float`

Returns the gravity value for the current snapping mode.

Returns the gravity value for the current snapping mode.

`snappingPriorities()`: → tuple of [hou.snappingPriority](snappingPriority.html "Enumeration of snapping priority.") values

Returns a tuple of [hou.snappingPriority](snappingPriority.html "Enumeration of snapping priority.") values for the current snapping
mode. The values are sorted in order of priority (descending) as set in the
[Snap options](../../ref/windows/snapoptions.html) window. Returns an empty tuple if the
mode has no priorities.

Returns a tuple of hou.snappingPriority values for the current snapping
mode.

## View options 

`isPickingVisibleGeometry()`

Returns true if the viewer is configured to only pick visible components
when performing an area-based selection. This option corresponds to the
matching check box in the component selection button’s context menu.

Returns true if the viewer is configured to only pick visible components
when performing an area-based selection.

`setPickingVisibleGeometry(on)`

Turns on or off the option to select only visible components when
performing area-based selections such as box or brush picking.

Turns on or off the option to select only visible components when
performing area-based selections such as box or brush picking.

`isPickingContainedGeometry()`

Returns true if the viewer is configured to only pick fully contained
components when performing an area-based selection. This option corresponds
to the matching check box in the component selection button’s context menu.

Returns true if the viewer is configured to only pick fully contained
components when performing an area-based selection.

`setPickingContainedGeometry(on)`

Turns on or off the option to select only fully contained components when
performing area-based selections such as box or brush picking.

Turns on or off the option to select only fully contained components when
performing area-based selections such as box or brush picking.

`selectionMode()`

Returns the selection mode of the viewer of type [hou.selectionMode](selectionMode.html "Enumeration of selection modes.").

Returns the selection mode of the viewer of type hou.selectionMode.

`setSelectionMode(selection_mode)`

Sets the selection mode of this view.
The value for 'selection\_mode' must be from [hou.selectionMode](selectionMode.html "Enumeration of selection modes.").

Sets the selection mode of this view.

`isGroupPicking()`

Returns true if group, attribute, or connectivity information will be used
to automatically expand selections made in this viewer. This option
corresponds to the matching check box in the component selection
button’s context menu.

Returns true if group, attribute, or connectivity information will be used
to automatically expand selections made in this viewer.

`setGroupPicking(on)`

Turns on or off the group, attribute, or connectivity based picking. When
turned on, the group list gadget is automatically made visible.

Turns on or off the group, attribute, or connectivity based picking.

`isWholeGeometryPicking()`

Returns true if selections made in this viewer will automatically expand
to include the whole geometry. This option corresponds to the matching
check box in the component selection button’s context menu.

Returns true if selections made in this viewer will automatically expand
to include the whole geometry.

`setWholeGeometryPicking(on)`

Turns on or off the option to expand selections made in this viewer to
include the entire geometry.

Turns on or off the option to expand selections made in this viewer to
include the entire geometry.

`isSecureSelection()`

Returns true if secure selection is turned on in this viewer. This option
corresponds to the secure selection option in the select tool’s context
menu.

Returns true if secure selection is turned on in this viewer.

`setSecureSelection(on)`

Turns on or off the secure selection option in this viewer.

Turns on or off the secure selection option in this viewer.

`isPickingCurrentNode()`

Returns true if selections made in this viewer will pick from the Current
SOP. If not, the pick occurs on the Display SOP. This option corresponds
to the current/display option in the component selection button’s context
menu.

Returns true if selections made in this viewer will pick from the Current
SOP.

`setPickingCurrentNode(on)`

Tells this viewer whether picks should be made on the Current SOP or
on the Display SOP.

Tells this viewer whether picks should be made on the Current SOP or
on the Display SOP.

`pickGeometryType()`

Returns the type of geometry that will be picked in this viewer. This
option corresponds to the component types selectable in the component
selection button’s context menu.

Returns the type of geometry that will be picked in this viewer.

`setPickGeometryType(geometry_type)`

Sets the type of geometry that will be picked in this viewer. This
value can be changed at any time by the user, or when a selector is
invoked.

Sets the type of geometry that will be picked in this viewer.

`pickStyle()`

Returns the style of area picking currently being used by this viewer.
This option corresponds to the picking style specified in the select
tool’s context menu.

Returns the style of area picking currently being used by this viewer.

`setPickStyle(style)`

Sets the style of area picking to be used by this viewer.

Sets the style of area picking to be used by this viewer.

`pickModifier()`

Returns the manner in which additional selection are combined with the
existing selection. Consider using [hou.SceneViewer.toolPickModifier](SceneViewer.html#toolPickModifier)
instead if you want the pick modifer as selected in the select tool menu.

Returns the manner in which additional selection are combined with the
existing selection.

`setPickModifier(modifier)`

Sets the method used to modify the existing selection when a new selection
is made. Modifier keys can still be used to alter this behavior. Only the
default operation (with no modifier keys) is affected by this setting.
Note that the select state will revert to the default pick modifier upon
termination, so to make your change persist beyond this you will also need
to change this default using `setDefaultPickModifier()`.

Sets the method used to modify the existing selection when a new selection
is made.

`defaultPickModifier()`

Returns the default pick modifier to which Houdini will revert after a
select state terminates.

Returns the default pick modifier to which Houdini will revert after a
select state terminates.

`setDefaultPickModifier(modifier)`

Sets the default pick modifier to which Houdini will revert after a select
state terminates.

Sets the default pick modifier to which Houdini will revert after a select
state terminates.

`pickFacing()`

Returns a value indicating whether the user is able to pick front facing
components, back facing components, or both. This option corresponds to
the front and back facing options in the component selection button’s
context menu.

Returns a value indicating whether the user is able to pick front facing
components, back facing components, or both.

`setPickFacing(facing)`

Sets the option of whether to restrict selection to front facing, back
facing, or either type of components.

Sets the option of whether to restrict selection to front facing, back
facing, or either type of components.

`activePickModifier()`

This method is similar to [hou.SceneViewer.pickModifier](SceneViewer.html#pickModifier) but
returns the pick modifier as selected in the select tool menu.

This method is similar to hou.SceneViewer.pickModifier but
returns the pick modifier as selected in the select tool menu.

`isCreateInContext() -> bool`

This method is not yet documented.

`isWorldSpaceLocal() -> bool`

Returns true if values that would normally be in world space are actually
in the local space of the current object. This includes things like the
return values of `selectPositions()`, `hou.GeometryViewport::mapToScreen()`,
`hou.GeometryViewport::mapToWorld(),` `hou.GeometryViewport().viewPivot()`,
etc.

Returns true if values that would normally be in world space are actually
in the local space of the current object.

## LOP Viewer Options 

`isViewingSceneGraph()` → `bool`

Returns `True` if the scene viewer is viewing a USD stage in LOPs.

Returns True if the scene viewer is viewing a USD stage in LOPs.

`stage()` → `Usd.Stage`

Returns the USD stage being displayed, if the scene viewer is viewing LOPs.

Returns the USD stage being displayed, if the scene viewer is viewing LOPs.

`setShowGeometry(show)`

Show or hide the scene geometry when viewing LOPs.

Show or hide the scene geometry when viewing LOPs.

`showGeometry()` → `bool`

Query if the scene geometry is displayed when viewing LOPs.

Query if the scene geometry is displayed when viewing LOPs.

`setShowCameras(show)`

Show or hide the camera guides when viewing LOPs.

Show or hide the camera guides when viewing LOPs.

`showCameras()` → `bool`

Query if the camera guides are displayed when viewing LOPs.

Query if the camera guides are displayed when viewing LOPs.

`setShowLights(show)`

Show or hide the light guides when viewing LOPs.

Show or hide the light guides when viewing LOPs.

`showLights()` → `bool`

Query if the light guides are displayed when viewing LOPs.

Query if the light guides are displayed when viewing LOPs.

`setShowSelection(show)`

Show the selection highlight when viewing LOPs.

Show the selection highlight when viewing LOPs.

`showSelection()` → `bool`

Query if the selection highlight is displayed when viewing LOPs.

Query if the selection highlight is displayed when viewing LOPs.

`showRenderStats()` → `bool`

Query if the renderer statistics are shown when viewing LOPs. Not all renderers may provide this information.

Query if the renderer statistics are shown when viewing LOPs.

`showRenderStats(show)`

Show or hide the renderer statistics are shown when viewing LOPs.

Show or hide the renderer statistics are shown when viewing LOPs.

`showRenderTime()` → `bool`

Query if the render time and progress is shown when viewing LOPs. Not all renderers may provide this information.

Query if the render time and progress is shown when viewing LOPs.

`showRenderStats(show)`

Query if the renderer time and progress are shown when viewing LOPs.

Query if the renderer time and progress are shown when viewing LOPs.

`setSelectionKind(kind)`

Set the kind of primitive selection to be performed. 'kind' can be one of the USD primitive kinds (component, subcomponent, model, group, assembly, leaf primitive) or a custom kind. An exception is thrown if kind is not recognized. Case sensitivity is ignored. This will set the selection mode to primitive selection if point instance selection was active.

Set the kind of primitive selection to be performed.

`selectionKind()` → `str`

Query the current primitive kind that would be selected if the user entered the select state. This will return a null string if leaf primitives would be selected.

Query the current primitive kind that would be selected if the user entered the select state.

`setSelectionAllowKindMismatch(allow)`

Allow selection operations to return primitives that do not match the current `selectionKind`. When set to `False`, primitives returned from a selection will always be of the requested kind, even if this means that a user selection returns no results. For example, if the `selectionKind` is `assembly`, and the user click on a mesh that is part of a `component` model, but that `component` is not inside an `assembly`, nothing will be selected. When set to `True`, the `selectionKind` is treated as a hint rather than a requirement. In this mode, the user’s selection will always return something, even if that means violating the requested `selectionKind`. In the previously given example, the selection operation would return the `group` primitive closest to the root of the hierarchy. Or if the `component` is not in a `group`, the `component` prim would be returned. Or if the user clicked on a primitive that is not part of a USD model hierarchy at all (such as a Camera primitive), the leaf primitive would be returned.

Allow selection operations to return primitives that do not match the current selectionKind.

`selectionAllowKindMismatch()`

Query the current state of the flag indicating whether selection operations can return primitives that do not match the current `selectionKind`.

Query the current state of the flag indicating whether selection operations can return primitives that do not match the current selectionKind.

`setSelectionAllowInstanceProxies(allow)`

Allow selection operations to return instance proxy primitives. If set to `True`, instance proxy primitives are selected and returned from a selection operation exactly like any other primitive. If `False`, then before applying the `selectionKind` requirement each leaf primitive in a selection operation is traversed upwards through the hierarchy until a non-instance proxy primitive is found. Then the `selectionKind` requirement is enforced starting from this instance root primitive.

Many LOP operations are not allowed on instance proxy primitives (since opinions expressed on such primitives are ignored by the USD composition system). So it is often useful to prevent the user from selecting such unsupported primitives in the first place.

Allow selection operations to return instance proxy primitives.

`selectionAllowInstanceProxies()`

Query the state of the flag indicating if selections may return instance proxy primitives.

Query the state of the flag indicating if selections may return instance proxy primitives.

`setSelectionAllowHiddenPrims(allow)`

Allow selection operations to return hidden primitives. If set to `True`, hidden primitives can be selected and returned from a selection operation. If `False`, then before applying the `selectionKind` requirement each leaf primitive in a selection operation is traversed upwards through the hierarchy until a non-hidden primitive is found. Then the `selectionKind` requirement is enforced.

A hidden primitive is one that has been marked with special metadata in the scene graph tree. Hidden primitives are not normally displayed in the scene graph tree, and so it is usually desirable to also prevent them from being directly selected in the viewer. The hidden flag is often used specifically to control primitive selection to ensure that transforms and other edits occur only at desirable locations in the scene graph hierarchy, acoording to the conventions of your pipeline.

Allow selection operations to return hidden primitives.

`selectionAllowHiddenPrims()`

Query the state of the flag indicating if selections may return hidden primitives.

Query the state of the flag indicating if selections may return hidden primitives.

`setSelectionPointInstances(topmost)`

Switches to point instance selection mode. If 'topmost' is 'True', the topmost point instance will be selected when selecting nested instances. Otherwise the bottommost point instance (leaf instance) will be selected. If point instances are not nested, 'topmost' has no effect.

Switches to point instance selection mode.

`isSelectingPointInstances()` → `bool`

Return `True` if the current selection state is selecting point instances, or `False` if it is selecting primitives.

Return True if the current selection state is selecting point instances, or False if it is selecting primitives.

`isSelectingTopmostInstance()` → `bool`

Query if the instance selection mode is selecting the topmost instance level (`True`) or the leaf instance level (`False`).

Query if the instance selection mode is selecting the topmost instance level (True) or the leaf instance level (False).

`hydraRenderers()` → tuple of `str`

Query the list of renderers that are available to LOPs.

Query the list of renderers that are available to LOPs.

`setHydraRenderer(ren_name)`

Set the current renderer in LOPs.

Set the current renderer in LOPs.

`currentHydraRenderer()` → `str`

Query the current renderer in LOPs.

Query the current renderer in LOPs.

`isRendererPaused()` → `bool`

Return `True` if the active LOP render delegate has been paused.

Return True if the active LOP render delegate has been paused.

`setRendererPaused(paused)`

Pauses or resumes the active LOPs render delegate. This is equivalent to
choosing the `Pause Render` or `Resume Render` menu items in the viewport’s
renderer menu.

Pauses or resumes the active LOPs render delegate.

`restartRenderer()`

Restart the current renderer in LOPs, which causes the scene to be rebuilt
from scratch.

Restart the current renderer in LOPs, which causes the scene to be rebuilt
from scratch.

`resetViewportCamera()`

Reset the native viewport camera to a default state. This clears any
camera settings inherited from the most recently chosen USD camera.

This method is equivalent to selecting `Reset Native Viewport Camera`
in the viewport’s camera menu.

Reset the native viewport camera to a default state.

`showProxyPurpose(show_proxy, renderer = None)`

Show (`True`) or hide prims tagged with the **Proxy** purpose in LOPs.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is set.
Otherwise renderer is a string indicating the name of the renderer.

Show (True) or hide prims tagged with the Proxy purpose in LOPs.

`showGuidePurpose(show_guide, renderer = None)`

Show (`True`) or hide prims tagged with the **Guide** purpose in LOPs.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is set.
Otherwise renderer is a string indicating the name of the renderer.

Show (True) or hide prims tagged with the Guide purpose in LOPs.

`showRenderPurpose(show_render, renderer = None)`

Show (`True`) or hide prims tagged with the **Render** purpose in LOPs.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is set.
Otherwise renderer is a string indicating the name of the renderer.

Show (True) or hide prims tagged with the Render purpose in LOPs.

`useViewportOverrides(use_overrides, renderer = None)`

Control whether the viewer should apply overrides (such as draw mode
and visibility) set in the scene graph tree.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is set.
Otherwise renderer is a string indicating the name of the renderer.

Control whether the viewer should apply overrides (such as draw mode
and visibility) set in the scene graph tree.

`useViewportLoadMasks(use_loadmasks, renderer = None)`

Control whether the viewer should apply load masks (such as payload
loading) set in the scene graph tree.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is set.
Otherwise renderer is a string indicating the name of the renderer.

Control whether the viewer should apply load masks (such as payload
loading) set in the scene graph tree.

`usePostLayers(use_postlayers, renderer = None)`

Control whether the viewer should apply post-layers from the LOP Network.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is set.
Otherwise renderer is a string indicating the name of the renderer.

Control whether the viewer should apply post-layers from the LOP Network.

`showingProxyPurpose(renderer = None)` → `bool`

Return `True` if prims with the **Proxy** purpose are being shown in LOPs.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is returned.
Otherwise renderer is a string indicating the name of the renderer.

Return True if prims with the Proxy purpose are being shown in LOPs.

`showingGuidePurpose(renderer = None)` → `bool`

Return `True` if prims with the **Guide** purpose are being shown in LOPs.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is returned.
Otherwise renderer is a string indicating the name of the renderer.

Return True if prims with the Guide purpose are being shown in LOPs.

`showingRenderPurpose(renderer = None)` → `bool`

Return `True` if prims with the **Render** purpose are being shown in LOPs.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is returned.
Otherwise renderer is a string indicating the name of the renderer.

Return True if prims with the Render purpose are being shown in LOPs.

`usingViewportOverrides(renderer = None)` → `bool`

Return `True` if the viewer is applying overrides (such as draw mode
and visibility) set in the scene graph tree.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is returned.
Otherwise renderer is a string indicating the name of the renderer.

Return True if the viewer is applying overrides (such as draw mode
and visibility) set in the scene graph tree.

`usingViewportLoadMasks(renderer = None)` → `bool`

Return `True` if the viewer is applying load masks (such as payload
loading) set in the scene graph tree.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is returned.
Otherwise renderer is a string indicating the name of the renderer.

Return True if the viewer is applying load masks (such as payload
loading) set in the scene graph tree.

`usingPostLayers(renderer = None)` → `bool`

Return `True` if the viewer is applying post-layers set on the LOP Network.

This value is stored separately for each renderer. If `renderer` is
`None`, the value for the currently selected renderer is returned.
Otherwise renderer is a string indicating the name of the renderer.

Return True if the viewer is applying post-layers set on the LOP Network.

`stageControlsPlaybar()` → `bool`

Return `True` if the metadata from the stage shown in this viewer is used
to control the playbar range and playback rate. Otherwise return `False`.

Return True if the metadata from the stage shown in this viewer is used
to control the playbar range and playback rate.

`setStageControlsPlaybar(controls_playbar)`

Specify whether the metadata from the stage shown in this viewer should be
used to set the playbar range and playback rate. Only one viewer may have
this option enabled at a time. Turning it on for one viewer will turn it
off for all other viewers.

If enabled, the stage’s `StartTimeCode`, `EndTimeCode`, and
`TimeCodesPerSecond` values are used to set the start frame, and frame, and
FPS options of the playbar respectively. The playbar step option is set to
a value of `TimeCodesPerSecond`/`FramesPerSecond` from the stage metadata.

The Houdini playbar more closely corresponds to the USD concept of
“timecodes” than “frames”. This makes it much easier to author animated
USD data.

Specify whether the metadata from the stage shown in this viewer should be
used to set the playbar range and playback rate.

`sceneGraphStageLocked()` → `bool`

Return `True` if the viewer’s USD stage is locked to its current state, so
that it does not update when changes are made to the LOP Network. This is
similar to the Manual Update Mode, but only affects this viewer pane. All
other Houdini panes, such as the Scene Graph Tree or Scene Graph Details
will continue to update with new stage contents from the LOP network.

Return True if the viewer’s USD stage is locked to its current state, so
that it does not update when changes are made to the LOP Network.

`setSceneGraphStageLocked(locked)`

Set the flag indicating that this viewer should not update its stage
contents in response to changes in the LOP Network.

Set the flag indicating that this viewer should not update its stage
contents in response to changes in the LOP Network.

## Group list 

`isGroupListVisible()`

Returns true if the group list gadget has been turned on for this viewer.
This function only refers to the option to show the group list when not
selecting groups in the viewer. In that case the group list will be
visible, but this function may still return False.

Returns true if the group list gadget has been turned on for this viewer.

`setGroupListVisible(on)`

Turns on or off the group list gadget for this viewer.

Turns on or off the group list gadget for this viewer.

`isGroupListColoringGeometry()`

Returns true if the group list gadget is configured to color geometry in
the viewer based on group membership or attribute value.

Returns true if the group list gadget is configured to color geometry in
the viewer based on group membership or attribute value.

`setGroupListColoringGeometry(on)`

Turns on or off the group list gadget to coloring of geometry in
the viewer based on group membership or attribute value.

Turns on or off the group list gadget to coloring of geometry in
the viewer based on group membership or attribute value.

`isGroupListShowingEmptyGroups()`

Returns true if the group list gadget is including empty groups in its
list.

Returns true if the group list gadget is including empty groups in its
list.

`setGroupListShowingEmptyGroups(on)`

Turns on or off the display of empty groups in the group list gadget.

Turns on or off the display of empty groups in the group list gadget.

`isGroupListShowingOnlyPreSelectedGroups()`

Returns true if the group list is showing only groups that contain one or
more selected or pre-selected components.

Returns true if the group list is showing only groups that contain one or
more selected or pre-selected components.

`setGroupListShowingOnlyPreSelectedGroups(on)`

Turns on or off the trimming of the group list to show only groups that
contain one or more selected or pre-selected components.

Turns on or off the trimming of the group list to show only groups that
contain one or more selected or pre-selected components.

`isGroupListCondensingPathHierarchies()`

Returns true if the group list will condense the hierarchy of groups
defined by a string attribute representing a path.

Returns true if the group list will condense the hierarchy of groups
defined by a string attribute representing a path.

`setGroupListCondensingPathHierarchies(on)`

Turns on or off the condensing of the hierarchy in the group list.
This applies to components grouped by string attributes representing
a path. Turning this option on can fit more information into the
list, but can make it harder to distinguish levels in the hierarchy.

Turns on or off the condensing of the hierarchy in the group list.

`groupListSize()`

Returns the width and height in inches of the group list gadget.

Returns the width and height in inches of the group list gadget.

`setGroupListSize(width, height)`

Sets the size in inches of the group list gadget.

Sets the size in inches of the group list gadget.

`groupListType()`

Returns the type of component listed in the group list gadget.

Returns the type of component listed in the group list gadget.

`setGroupListType(group_list_type)`

Sets the type of component listed in the group list gadget. This can
be set to a specific component type or to follow the current component
selection type.

Sets the type of component listed in the group list gadget.

`groupListMask()`

Returns true if the group list gadget has been turned on for this viewer.

Returns true if the group list gadget has been turned on for this viewer.

`setGroupListMask(mask)`

Sets the mask value in the group list gadget for this viewer. This can
be a filter applied to the component groups, or an attribute name (starting
with an @ character), or a connectivity type.

Sets the mask value in the group list gadget for this viewer.

## Memories and snapshots 

## Quick renders and flipbooks 

`flipbookSettings()` → [hou.FlipbookSettings](FlipbookSettings.html "A collection of options for the viewport flipbook dialog.")

Access to the flipbook dialog settings, which can be queried, set, or
copied.

Access to the flipbook dialog settings, which can be queried, set, or
copied.

`flipbook(viewport=None, settings=None, open_dialog=False)`

Capture a [flipbook](../../anim/flipbook.html). A flipbook creates a quick preview animation by taking consecutive screenshots of a viewport at each frame.

Launch a flipbook for `viewport` if specified or the current viewport if
`viewport` is not. Optionally a [hou.FlipbookSettings](FlipbookSettings.html "A collection of options for the viewport flipbook dialog.") object can be passed to
`settings` which will override the current settings. This override will
only affect the current flipbook and not change the dialog settings.
If `open_dialog` is True, the flipbook dialog is presented to the user,
otherwise a flipbook is launched immediately.

Capture a flipbook.

## Window 

`qtWindow()` → `QtWidgets.QWidget`

Create and return a new Qt Window for the scene viewer.

![](../../images/ui/3d_view_qtwindow.jpg)

The returned window is parented to the [main Qt window](Hom.hou.qt.html#mainWindow) and can be used for
parenting a Qt widget like a dialog or a window.

Create and return a new Qt Window for the scene viewer.

`geometry()` → `tuple of` int

Returns the position and size of the viewer in the UI space. The tuple elements are returned
in viewport coordinates, relative to the lower-left corner position of the main window.

1. `X` position (lower left)
2. `Y` position (lower left)
3. `Width` dimension
4. `Height` dimension

Returns the position and size of the viewer in the UI space.

## Color Correction 

These functions set or query the OpenColorIO settings for the viewer (see [OpenColorIO Support](../../io/ocio.html)).

`usingOCIO()` → `bool`

Query if OpenColorIO is being used for color correction in the viewer.

Query if OpenColorIO is being used for color correction in the viewer.

`setUsingOCIO(enable)`

Enable or disable OpenColorIO for color correction in the viewer.

Enable or disable OpenColorIO for color correction in the viewer.

`setOCIODisplayView(display="", view="")`

Set the OpenColorIO display name, view name, or both. The display and view
together define the output colorspace for the viewer, and any number of
color transforms (Looks) to be performed on the linear viewport image.

Set the OpenColorIO display name, view name, or both.

`getOCIODisplay()` → `str`

Return the current OpenColorIO display used for color correction.

Return the current OpenColorIO display used for color correction.

`getOCIOView()` → `str`

Return the current OpenColorIO view used for color correction.

Return the current OpenColorIO view used for color correction.

## Toolbars 

`showOperationBar(self,show)`

Show or hide the Operation Toolbar at the top of the viewport.

Show or hide the Operation Toolbar at the top of the viewport.

`isShowingOperationBar()` → `bool`

Return True if the Operation Toolbar is shown at the top of the viewport.

Return True if the Operation Toolbar is shown at the top of the viewport.

`showColorCorrectionBar(self,show)`

Show or hide the Color Correct Toolbar at the bottom of the viewport.

Show or hide the Color Correct Toolbar at the bottom of the viewport.

`isShowingColorCorrectionBar()` → `bool`

Return True if the Color Correction Toolbar is shown at the bottom of the viewport.

Return True if the Color Correction Toolbar is shown at the bottom of the viewport.

`showMemoryBar(self,show)`

Show or hide the Memory Toolbar at the bottom of the viewport.

Show or hide the Memory Toolbar at the bottom of the viewport.

`isShowingMemoryBar()` → `bool`

Return True if the Memory Toolbar is shown at the bottom of the viewport.

Return True if the Memory Toolbar is shown at the bottom of the viewport.

`showDisplayOptionsBar(self,show)`

Show or hide the Display Options Toolbar to the right side of the viewport.

Show or hide the Display Options Toolbar to the right side of the viewport.

`isShowingDisplayOptionsBar()` → `bool`

Return True if the Display Options Toolbar is shown to the right side of the viewport.

Return True if the Display Options Toolbar is shown to the right side of the viewport.

`showSelectionBar(self,show)`

Show or hide the Selection Toolbar to the left side of the viewport.

Show or hide the Selection Toolbar to the left side of the viewport.

`isShowingSelectionBar()` → `bool`

Return True if the Selection Toolbar is shown to the left side of the viewport.

Return True if the Selection Toolbar is shown to the left side of the viewport.

`setIncludeColorCorrectionBar(self,on)`

Include the optional Color Correction Toolbar at the bottom of the viewport.

Include the optional Color Correction Toolbar at the bottom of the viewport.

`includeColorCorrectionBar()` → `bool`

Return True if optional Color Correction Toolbar is included at the bottom of the viewport.

Return True if optional Color Correction Toolbar is included at the bottom of the viewport.

`setIncludeMemoryBar(self,on)`

Include the optional Memory Toolbar at the bottom of the viewport.

Include the optional Memory Toolbar at the bottom of the viewport.

`includeMemoryBar()` → `bool`

Return True if optional Memory Toolbar is included at the bottom of the viewport.

Return True if optional Memory Toolbar is included at the bottom of the viewport.

## Interaction 

`runShelfTool(tool_name)`

Run the named shelf tool in the current viewport.

Run the named shelf tool in the current viewport.

`displayRadialMenu(name)`

Launch the named radial menu in the current viewport.

Launch the named radial menu in the current viewport.

## Metadata 

`viewerType()` → `hou.stateViewerType` enum value

Returns the type of the viewer, either `Scene` for a viewer looking at Objects, SOPs, or DOPs; or `SceneGraph` for a viewer looking at LOPs.

Returns the type of the viewer, either Scene for a viewer looking at Objects, SOPs, or DOPs; or SceneGraph for a viewer looking at LOPs.

`fullName()` → str

Returns the full name of the viewer formatted as **desktop.name.category**

```
# Full name of a viewer in the technical desktop looking at Objects, SOPs or DOPs 
Technical.panetab2.world

# Full name of a viewer in the technical desktop looking at LOPs 
Technical.panetab2.solaris
```

Returns the full name of the viewer formatted as desktop.name.category

## Callbacks 

`addEventCallback(callback)`

Register a Python callback to be called whenever [viewer](sceneViewerEvent.html "Enumeration of the UI events a scene viewer can listen to via a callback.") and [geometry viewport](geometryViewportEvent.html "Enumeration of the geometry viewport events that can be handled by callback functions.") events occur.

`callback`

Any callable Python object that expects keyworded arguments specific to an event type. A single callback can listen to all viewer events.

The callback is called with a dictionary containing these items:

- event\_type: The [viewer event](geometryViewportEvent.html "Enumeration of the geometry viewport events that can be handled by callback functions.").
- desktop: The desktop object holding the scene viewer.
- viewer: The scene viewer object listening to this event.

Extra items are available for specific events:

| Item name | Description | Events |
| --- | --- | --- |
| `viewport` | The selected viewport object | `hou.sceneViewerEvent.SelectedViewportChanged` |
| `state_name` | The state name | `hou.sceneViewerEvent.BeginResize, hou.sceneViewerEvent.EndResize, hou.sceneViewerEvent.Resizing, hou.sceneViewerEvent.SizeChanged, hou.sceneViewerEvent.LayoutChanged, hou.sceneViewerEvent.ColorSchemeChanged, hou.sceneViewerEvent.ViewerActivated, hou.sceneViewerEvent.ViewerDeactivated, hou.sceneViewerEvent.ViewerTerminated, hou.sceneViewerEvent.StateInterrupted, hou.sceneViewerEvent.StateResumed, hou.sceneViewerEvent.StateEntered, hou.sceneViewerEvent.StateExited` |
| `volatile_state_name` | The state name which is interrupting the current state or resuming the interrupted state. | `hou.sceneViewerEvent.StateInterrupted, hou.sceneViewerEvent.StateResumed` |
| `pref_name` | Preference name | `hou.sceneViewerEvent.PrefChanged` |
| `pref_registry_name` | The registry name containing the preference. | `hou.sceneViewerEvent.PrefChanged` |

```
def onViewerCB(**kwargs):
        event_type=kwargs['event_type']
        desktop=kwargs['desktop']
        viewer=kwargs['viewer']

        print( "event type=",event_type )
        print( "desktop=",desktop )
        print( "viewer=",viewer )

curSceneViewer = [item for item in hou.ui.curDesktop().currentPaneTabs() if item.type() == hou.paneTabType.SceneViewer][0]
curSceneViewer.addEventCallback(onViewerCB)
```

Register a Python callback to be called whenever viewer and geometry viewport events occur.

`clearEventCallbacks()`

Remove all Python callbacks that have been registered with [hou.sceneViewerEvent.addEventCallback](sceneViewerEvent.html#addEventCallback).

Remove all Python callbacks that have been registered with hou.sceneViewerEvent.addEventCallback.

`removeEventCallback(self,callback)`

Remove a specific Python callback that have been registered with [hou.sceneViewerEvent.addEventCallback](sceneViewerEvent.html#addEventCallback).

Remove a specific Python callback that have been registered with hou.sceneViewerEvent.addEventCallback.

`eventCallbacks()` → `tuple` of callbacks

Return a tuple of all the Python callbacks that have been registered with [hou.sceneViewerEvent.addEventCallback](sceneViewerEvent.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with hou.sceneViewerEvent.addEventCallback.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

## Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html) 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

---

# hou.Selector

_Kind: unknown_



[hou](index.html)

# hou.Selector class

Describes how Houdini should prompt the user to choose geometry in the
viewport when creating a new SOP node instance.

Use [hou.SopNodeType.addSelector](SopNodeType.html#addSelector) to create a selector and add it to
a SOP node type. When the user creates a new instance of a node type in
the viewer, Houdini will invoke all of its selectors sequentially. Each
selector prompts the user to select geometry. When all selectors have
been invoked, Houdini creates the new node and each selector connects
its input nodes and fills in any group parameters on the node to match what
was selected.

## Methods 

`nodeType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return the node type that this selector is attached to.

Return the node type that this selector is attached to.

`destroy()`

Remove this selector from its node type.

See also [hou.SopNodeType.addSelector](SopNodeType.html#addSelector).

Remove this selector from its node type.

`name()` → `str`

Return the name of this selector. The name is unique within the node type
it is attached to.

Return the name of this selector.

`selectorType()` → `str`

Return the name of the type of selector to use. Different selectors have
different behaviors. For example “prims” will select only primitives
and is used, for example, by the cookie SOP. “points” will select
only points, and is used by SOPs like the point SOP. “everything”
will select any geometry, and is used for SOPs like “xform” and
“blast”.

See [hou.SopNodeType.selectors](SopNodeType.html#selectors) for example code that returns all the
available selector types.

Return the name of the type of selector to use.

`prompt()` → `str`

A string to display at the bottom of the viewer to instruct the user
what to select.

A string to display at the bottom of the viewer to instruct the user
what to select.

`primitiveTypes()` → `tuple` of [hou.primType](primType.html "Enumeration of primitive types.") enum values

Return a sequence of [hou.primType](primType.html "Enumeration of primitive types.") enumeration values to specify what
primitive types are allowed.

Note that if you pass an empty sequence for the `primitive_types` parameter
in [hou.SopNodeType.addSelector](SopNodeType.html#addSelector) and then call this method on
the newly-created selector, this method will return a tuple of all
primitive types.

Return a sequence of hou.primType enumeration values to specify what
primitive types are allowed.

`groupParmName()` → `str`

Return the name of the SOP node parameter containing the group field.
The selector will set this parameter to the string representing the
points, primitives, edges, etc. chosen by the user in the viewer.
It is typically named “group”.

Return the name of the SOP node parameter containing the group field.

`groupTypeParmName()` → `str`

Return the name of the SOP node parameter containing the menu of geometry
types. If the selector can select multiple geometry types (e.g.
points or primitives), it will set this parameter to match the type
of geometry the user chose. The transform SOP, for example, has
a Group Type parameter that tells it how to interpret the string in
the Group parameter. For such selectors, the parameter is typically
named “grouptype”. For selectors that do not allow multiple geometry
types, this parameter is usually “”.

Return the name of the SOP node parameter containing the menu of geometry
types.

`inputIndex()` → `int`

Return the index of the input connector on the SOP node where the selector
should wire input SOPs. A cookie SOP, for example, has two input
connectors and one selector for each input connector.

Return the index of the input connector on the SOP node where the selector
should wire input SOPs.

`inputRequired()` → `bool`

Return whether or not this input is required or optional. If the user does
not select any geometry and the input is not required, the selector will
not connect anything to its input connector.

Return whether or not this input is required or optional.

`allowDragging()` → `bool`

Return whether the user is allowed to select the geometry and begin
manipulating the handles with a single mouse click. A transform SOP,
for example, lets you select the geometry and drag it right away.
Dragging the geometry forces the selector to finish immediately,
the selector connects the input and sets the group parameter, and
subsequent mouse movements are passed to the handle which translates
the geometry by changing parameter values.

Return whether the user is allowed to select the geometry and begin
manipulating the handles with a single mouse click.

`emptyStringSelectsAll()` → `bool`

Return whether or not use an empty string in the group parameter if the
user selects all the geometry. If False, Houdini will place an asterisk
(`*`) in the group parameter when the user selects all the geometry. Most
SOPs use an empty string.

Return whether or not use an empty string in the group parameter if the
user selects all the geometry.

`extraInfo()` → `str`

Returns an optional extra info string that contains additional settings.

Returns an optional extra info string that contains additional settings.

`geometryTypes() ->` `tuple` of [hou.geometryType](geometryType.html "Enumeration of geometry component types.") enum values

Return a tuple of [hou.geometryType](geometryType.html "Enumeration of geometry component types.") enumeration values. This
tuple describes which geometry entities (e.g. points, primitives, edges,
etc.) the selector allows. Note that this list is a property of the
selector type and you cannot specify it when creating a new selector.
Instead, you must choose a selector type with the desired geometry types.

See [hou.SopNodeType.selectors](SopNodeType.html#selectors) for a function that returns a list of
all the selector types. The following function will return the geometry
types for a particular selector type.

```
def geometryTypesForSelectorType(selector_type):
    '''Given a selector type name, return the tuple of geometry types it
       will select.'''
    # First find a node type that uses this selector.
    for node_type in hou.sopNodeTypeCategory().nodeTypes().values():
        # Skip manager nodes, like shopnets, ropnets, etc.
        if not isinstance(node_type, hou.SopNodeType):
            continue

        for selector in node_type.selectors():
            if selector_type == selector.selectorType():
                return selector.geometryTypes()

    # The selector type name is invalid.
    raise hou.OperationFailed("Invalid selector type")
```

Return a tuple of hou.geometryType enumeration values.

`groupTypeParmValues()` → `tuple` of `int`

Return a tuple of indices mapping geometry types to indices on the geometry
type parameter menu.

Whether or not a selector is ordered is a property of the selector type,
and you cannot specify it when creating a new selector. Instead, you must
choose the appropriate selector type. For example, the “everything”
selector can select primitives, primitive groups, points, point groups,
edges, and breakpoints. It sets a group type menu parameter to match the
type of selection, and this menu must have the entries “Guess from Group”,
“Breakpoints”, “Edges”, “Points”, and “Primitives”. For an “everything”
selector, this method returns (4, 4, 3, 3, 2, 1), mapping the geometry
element types to 0-based entries in the menu. For example, if the user
selects edges, the selector will look up the fifth element (2) and set the
menu parameter to the item at index 2 (“Edges”).

The length of the tuple of ints is the same as `len(self.geometryTypes)`.
If this selector is not intended to work with a menu parameter, each
value in the tuple will be -1.

See also [hou.Selector.geometryTypes](Selector.html#geometryTypes).

Return a tuple of indices mapping geometry types to indices on the geometry
type parameter menu.

`ordered()` → `bool`

Return whether or not this selector preserves the order in which the user
selected the geometry.

For example, the selector is for points and the user clicks on points 1, 0,
and 2, in that order, an ordered selector will set the SOP’s group parameter
to `"1 0 2"`, while an unordered selector will set it to `"0-2"`. For
SOPs where the order of the group selector matters, use ordered selectors.

Whether or not a selector is ordered is a property of the selector type,
and you cannot specify it when creating a new selector. Instead, you must
choose the appropriate selector type. For example, “prims” is an unordered
selector type, but “ordered\_prims” is ordered. See
[hou.Selector.geometryTypes](Selector.html#geometryTypes) for a function that can be adapted to
determine if a selector is ordered, and see [hou.SopNodeType.selectors](SopNodeType.html#selectors)
for a function to list all the selector types.

Return whether or not this selector preserves the order in which the user
selected the geometry.

---

# hou.SimpleDrawable

_Kind: unknown_



[hou](index.html)

# hou.SimpleDrawable class

Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Tips and notes](#tips-and-notes) - [Methods](#methods)    - [Methods from [hou.Drawable](Drawable.html)](#methods-from-hou-drawable) |
| Inheritance | - [hou.Drawable](Drawable.html)  - **hou.SimpleDrawable** |

## Overview 

You can attach geometry to a viewer in a Drawable object, causing the geometry to appear in the viewer
even though the geometry is not actually part of the scene. This is useful to show *guide geometry* in
a [custom Python state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.").

`hou.SimpleDrawable` basic support is ideal for simple guide geometries. For an advanced API for creating
and drawing guide geometries, see [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") and [hou.GeometryDrawableGroup](GeometryDrawableGroup.html "A container of hou.GeometryDrawable objects.").

```
import hou
# Create an empty geometry object
geo = hou.Geometry()
# Get the verb from the Box node
box_verb = hou.sopNodeTypeCategory().nodeVerb("box")
# Set the verb's parameters
box_verb.setParms({
    "t": hou.Vector3(0.5, 0.5, -0.5),
    "scale": 0.5,
})
# Execute the verb and put its output in the Geometry object
box_verb.execute(geo, [])

# Grab a reference to the viewer
scene_viewer = hou.ui.paneTabOfType(hou.paneTabType.SceneViewer)
# Create a Drawable object
drawable = hou.SimpleDrawable(scene_viewer, geo, "my_guide")
# Set the Drawable display mode as wireframe (this is the default)
drawable.setDisplayMode(hou.drawableDisplayMode.WireframeMode)
# Enable and show the drawable geometry
drawable.enable(True)
drawable.show(True)
# Tumble the view to see the geometry
```

```
import hou
# Create a geometry from the Sphere node
sphere_verb = hou.sopNodeTypeCategory().nodeVerb("sphere")
geo = hou.Geometry()
sphere_verb.execute(geo, [])

# Add color and alpha attributes to the sphere
color_attrib = geo.addAttrib(hou.attribType.Prim, "Cd", (1.0, 1.0, 1.0))
alpha_attrib = geo.addAttrib(hou.attribType.Prim, "Alpha", 1.0)

color = hou.Color(1.0, 0.0, 0.0)
for prim in geo.prims():
    prim.setAttribValue(color_attrib, color.rgb())
    prim.setAttribValue(alpha_attrib, 0.7)

# Create a Drawable object
scene_viewer = hou.ui.paneTabOfType(hou.paneTabType.SceneViewer)
drawable = hou.SimpleDrawable(scene_viewer, geo, "my_sphere")   
# Set the Drawable display mode with the current viewport shading mode
drawable.setDisplayMode(hou.drawableDisplayMode.CurrentViewportMode)
# Set the size of the sphere
drawable.setTransform(hou.hmath.buildScale(0.5, 0.5, 0.5))
drawable.enable(True)
drawable.show(True)
```

## Tips and notes 

- The SimpleDrawable object keeps a reference to the Geometry object you pass. You can change the Geometry object’s contents and the next time the viewer redraws it will draw the new contents.
- When you create the SimpleDrawable object, it is disabled and hidden. You need to call `enable(True)` and then `show(True)` for the geometry to appear.
- Even after they are activated and shown, SimpleDrawable geometry does not appear in the viewer until the next redraw (for example, when the user changes the view).

  You can force an individual viewport to redraw using [hou.GeometryViewport.draw](GeometryViewport.html#draw).

  ```
  scene_viewer.curViewport().draw()
  ```
- You can generate the contents of a Geometry object from scratch using verbs, or grab a copy of the output of a SOP node using [hou.SopNode.geometry](SopNode.html#geometry).
- You can also use [hou.drawablePrimitive](drawablePrimitive.html "Enumerator for the drawable primitive types.") to specify a `built-in` shape to generate the content of a SimpleDrawable object.
- `enabling`/`disabling` a drawable may cause performances issues if performed too often, especially with large geometries. It’s good practice to use `show` instead of `enable` for hiding and showing a drawable.
- It’s also good practice to `disable` drawables when they are not actively used in a viewer.
- Add a Vertex or Point **uv** attribute to the `hou.SimpleDrawable` geometry to draw in the **UV view**:

  ```
  sops = hou.sopNodeTypeCategory()        
  verb = sops.nodeVerb("sphere")
  verb.setParms(parms)
  geo = hou.Geometry()
  verb.execute(geo, [])

  # add uv vertex attribute to the drawable.
  geo.addAttrib(hou.attribType.Vertex, "uv", (0,0))            

  # add color and alpha attributes
  color_attrib = geo.addAttrib(hou.attribType.Prim, "Cd", (1.0, 1.0, 1.0))
  for prim in geo.prims():
      prim.setAttribValue(color_attrib, StrokeCursor.COLOR.rgb())

  # create a wireframe brush
  brush = hou.SimpleDrawable(self.scene_viewer, geo, '%s_%s' % (self.state_name, "sphere"))
  brush.setDisplayMode(hou.drawableDisplayMode.WireframeMode)
  ```

## Methods 

`__init__(scene_viewer, geometry, name)`

Creates a drawable object for drawing a geometry in a viewport. The new drawable is hidden and disabled by default.

`scene_viewer`

A [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") reference to the viewer the guide geometry will appear in.

`geometry`

Either a [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object containing the geometry to draw, or a [hou.drawablePrimitive](drawablePrimitive.html "Enumerator for the drawable primitive types.") value specifying a shape to draw.

`name`

A string to identify this drawable object. This should be unique across all drawables in the current session.

In a custom state, you can base the SimpleDrawable’s name on the state name to try to ensure uniqueness. For example:

```
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        geo = hou.Geometry()
        verb = hou.sopNodeTypeCategory().nodeVerb("box")
        verb.execute(geo, [])
        self._box = hou.SimpleDrawable(
            self.scene_viewer, geo,
            # Use the state name as the basis for the drawable's name
            self.state_name + "_box"
        )
```

Creates a drawable object for drawing a geometry in a viewport.

`enable(self,value)`

Enables or disables the drawing of the geometry. This method is typically called first for the `show` method to take effect.

`value`

`True` to enable or `False` to disable the drawing.

Enables or disables the drawing of the geometry.

`enabled(self,value)` → `bool`

Returns True if the drawable is enabled or not.

Returns True if the drawable is enabled or not.

`setDisplayMode(mode)`

Sets the display mode of the geometry.

`mode`

A [hou.drawableDisplayMode](drawableDisplayMode.html "Enumerator for the drawable display mode.") value.

Sets the display mode of the geometry.

`displayMode()`: → [hou.drawableDisplayMode](drawableDisplayMode.html "Enumerator for the drawable display mode.")

Returns the display mode of the geometry.

Returns the display mode of the geometry.

`setXray(value)`

Sets the xray rendering flag on the drawable.

`value`

`True` to enable or `False` to disable xray rendering.

Sets the xray rendering flag on the drawable.

`isXray()`: → `bool`

Returns True if the drawable will render with xray rendering.

Returns True if the drawable will render with xray rendering.

`setShowMaterials(value)`

Enables or disables materials for the drawable. The drawable geometry must have a valid shop\_materialpath attribute.

`value`

`True` to enable or `False` to disable materials.

Enables or disables materials for the drawable.

`isShowMaterials()`: → `bool`

Returns True if the drawable is drawn with materials.

Returns True if the drawable is drawn with materials.

`setCastShadows(value)`

Enables or disables the shadow casting flag for the drawable.

`value`

`True` to enable or `False` to disable shadow casting.

Enables or disables the shadow casting flag for the drawable.

`isCastShadows()`: → `bool`

Returns True if the drawable is set to cast shadows.

Returns True if the drawable is set to cast shadows.

`setWireframeColor(color)`

Updates the color of the geometry when the drawable display mode is set to [hou.drawableDisplayMode.WireframeMode](drawableDisplayMode.html#WireframeMode). The change will appear the next time the viewer redraws.

`color`

A [hou.Color](Color.html "Represents a color value.") value to specify the primitive color.

Updates the color of the geometry when the drawable display mode is set to hou.drawableDisplayMode.WireframeMode.

`wireframeColor()` → [hou.Color](Color.html "Represents a color value.")

Returns the current wireframe color.

Returns the current wireframe color.

`setUseWireframeColor(value)`

Turns on or off usage of the drawable’s wireframe color. The default is True. The change will appear the next time the viewer redraws.

`value`

`True` to turn on or `False` to turn off wireframe color usage.

Turns on or off usage of the drawable’s wireframe color.

`useWireframeColor()` → `bool`

Returns whether the current wireframe color is being used.

Returns whether the current wireframe color is being used.

`setGeometry(geometry)`

Sets the drawable with a new geometry. The changes will appear the next time the viewer redraws.

`geometry`

A [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.

Sets the drawable with a new geometry.

`geometry()`: → [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.")

Returns the drawable’s geometry object. The returned geometry is `read-only`.

Returns the drawable’s geometry object.

`setVisibleInViewport(viewport)`

Restricts the drawable to be only visible in `viewport`. The drawable can be made visible in more than one viewport by calling this once per viewport.

Restricts the drawable to be only visible in viewport.

`setVisibleInAllViewports()`

Remove all per-viewport visibility restrictions, so that the drawable is shown in all viewports.

Remove all per-viewport visibility restrictions, so that the drawable is shown in all viewports.

`isVisibleInViewport(viewport)` → `bool`

Query to see if this drawable is visible in `viewport`.

Query to see if this drawable is visible in viewport.

`setDrawOutline(value)`

Turns on or off the outline drawing flag for the drawable.

`value`

`True` to turn on or `False` to turn off outline drawing.

Turns on or off the outline drawing flag for the drawable.

`isDrawOutline()`: → `bool`

Returns True if the drawable is set to have outlines.

Returns True if the drawable is set to have outlines.

`setOutlineColor(color)`

Updates the color of the outline of the drawable. Outlines are only displayed if the flag on the drawable has been turned on.

`color`

A [hou.Color](Color.html "Represents a color value.") value to specify the outline color in RGB (Alpha is set to 1), or a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.") value to specify the outline color in RGBA.

Updates the color of the outline of the drawable.

`outlineColor()` → [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations.")

Returns the outline color of the drawable in RGBA format.

Returns the outline color of the drawable in RGBA format.

`setSeparateOutline(value)`

Turns on or off the separate outline drawing flag for the drawable.
By default, when multiple outlined objects overlap, only the silhouette of their combination is outlined. Use this flag to outline each object separately.
Note: Separate outlines are expensive and can impact performance.

`value`

`True` to turn on or `False` to turn off separate outline drawing.

Turns on or off the separate outline drawing flag for the drawable.

`isSeparateOutline()`: → `bool`

Returns True if the drawable is set to have separate outlines.

Returns True if the drawable is set to have separate outlines.

`setOutlineOnly(value)`

Turns on or off the outline only flag on the drawable.
When outline only is turned on, only the outline of the drawable is drawn, and the drawable itself is not drawn.

`value`

`True` to turn on or `False` to turn off outline only drawing.

Turns on or off the outline only flag on the drawable.

`isOutlineOnly()`: → `bool`

Returns True if the drawable is set to only have its outline drawn.

Returns True if the drawable is set to only have its outline drawn.

`setIsControl(value)`

Flags the drawable as control geometry, so that it is not affected by
certain shading modes nor has decorations or visualizers drawn for it.

Flags the drawable as control geometry, so that it is not affected by
certain shading modes nor has decorations or visualizers drawn for it.

`isControl()`: → `bool`

Query if a drawable has been flaged as control geometry.

Query if a drawable has been flaged as control geometry.

## Methods from [hou.Drawable](Drawable.html) 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

|  |  |
| --- | --- |
| See also | - [hou.TextDrawable](TextDrawable.html) - [hou.GeometryDrawable](GeometryDrawable.html) - [hou.GeometryDrawableGroup](GeometryDrawableGroup.html) |

---

# hou.TextDrawable

_Kind: unknown_



[hou](index.html)

# hou.TextDrawable class

A drawable object to render text in the viewport.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Methods from [hou.Drawable](Drawable.html)](#methods-from-hou-drawable)   - [Methods from [hou.AdvancedDrawable](AdvancedDrawable.html)](#methods-from-hou-advanceddrawable) |
| Inheritance | - [hou.Drawable](Drawable.html)  - [hou.AdvancedDrawable](AdvancedDrawable.html)  - **hou.TextDrawable** |

## Overview 

A text drawable is designed for [custom Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") and is used for drawing text
elements in the viewport in viewport coordinates. For instance, you can use a text drawable to display
directives for guiding the user or for displaying technical information.

`hou.TextDrawable` lets you translate, rotate and scale the text in 2D space with viewport coordinates.
The lower left corner of the viewport is the base point coordinate (0,0).

Here’s an example for displaying text in the upper left corner of the viewport.

```
import hou

class State(object):       
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        # Create an empty text drawable
        self.text_drawable = hou.TextDrawable(self.scene_viewer, 'text_drawable_name')

        # Display the text on the next viewport redraw
        self.text_drawable.show(True)

    def onDraw( self, kwargs ):
        # draw the text in the viewport upper left
        handle = kwargs['draw_handle']

        (x,y,width,height) = self.scene_viewer.curViewport().size()
        margin = 10
        params = { 
            'text': 'First line<br>Second line<br>Third line',
            'multi_line' : True,
            'color1' : hou.Color(1.0,0.0,0.0),
            'translate' : hou.Vector3(0, height, 0),
            'origin' : hou.drawableTextOrigin.UpperLeft,
            'margins': hou.Vector2(margin, -margin) }

        self.text_drawable.draw( handle, params )
```

An example to display text at the cursor position.

```
import hou

class State(object):       
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

        # Create the text drawable 
        self.text_cursor = hou.TextDrawable(self.scene_viewer, 'text_cursor')

        # Display the text on the next viewport redraw
        self.text_cursor.show(True)

    def onMouseEvent(self, kwargs):
        # Compute the mouse position in screen coordinates
        ui_event = kwargs["ui_event"]
        (origin, dir) = ui_event.ray()
        self.mouse_screen = self.scene_viewer.curViewport().mapToScreen(origin)   

    def onDraw( self, kwargs ):
        # draw the text in the viewport upper left
        handle = kwargs['draw_handle']

        params = {
            'text': '<font color="yellow">x=%.2f, y=%.2f</font>' % (self.mouse_screen[0], self.mouse_screen[1]),
            'translate' : hou.Vector3(self.mouse_screen[0],self.mouse_screen[1], 0.0) }

        self.text_cursor.draw( handle, params )
```

## Methods 

`__init__(scene_viewer, name, label=None, params=None)`

Creates a text drawable object. The new drawable is hidden by default.

`scene_viewer`

A [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") reference to the viewer the text will appear in.

`name`

A string to identify this drawable object.

`label`

An optional string for the drawable label. Defaults to empty.

`params`

An optional parameter dictionary for setting the drawable parameters. These parameters are
also be used with [hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw) or [hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams).

Other drawable common parameters are documented [here](AdvancedDrawable.html#setParams).

| Parameter | Type | Description |
| --- | --- | --- |
| `color1` | [hou.Color](Color.html "Represents a color value.") | Default foreground color for drawing the text. This value can be overridden with the text `<font>` token. Defaults to hou.Color(1, 1, 1). |
| `multi_line` | Bool | Draws the text on multiple lines if formatted with line breaks `<br>`. Defaults to False. |
| `origin` | [hou.drawableTextOrigin](drawableTextOrigin.html "Enumeration used with  to specify the reference point of the text within its bounding box.") | Origin point for placing the text within its bounding box. Defaults to [hou.drawableTextOrigin.BottomLeft](drawableTextOrigin.html#BottomLeft). |
| `text` | String | The text to draw. A small subset of HTML 4.0 tokens is available for formatting the text:   - <b> : Bold - <i> : Italic - <font `[size]` `[color]`> : Font change - <br> : Line break (equivalent to \n) - <sub> : Subscript - <sup> : Superscript |
| `margins` | [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical operations.") or sequence of 2 double values | Specifies the x and y margins of the text 2D bounding box, in viewport coordinates. Defaults to 0.0. |

Creates a text drawable object.

`size(text)` → `tuple of` double

Computes the width and height of a `text` string for the drawable font and returns the values in a tuple:

1. `Width` (dimension in pixels).
2. `Height` (dimension in pixels).

Computes the width and height of a text string for the drawable font and returns the values in a tuple:

## Methods from [hou.Drawable](Drawable.html) 

`name()`

The name of this drawable.

The name of this drawable.

`label()`

The label of this drawable.

The label of this drawable.

`setLabel(label)`

Set the label for this drawable.

Set the label for this drawable.

`show(value)`

Displays or hides the element attached to this drawable in the viewport. The element will appear the next time the viewer redraws.

`value`

`True` to show the element or `False` to hide it.

Displays or hides the element attached to this drawable in the viewport.

`visible()` → `bool`

Returns True if the drawable is visible or not.

Returns True if the drawable is visible or not.

`setTransform(xform)`

Sets the transform matrix of the element attached to this drawable. The changes will appear the next time the viewer redraws.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix to set the element’s translation, rotation, and scale.

Sets the transform matrix of the element attached to this drawable.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the element attached to the drawable.

Returns the transform matrix of the element attached to the drawable.

## Methods from [hou.AdvancedDrawable](AdvancedDrawable.html) 

`setParams(params)`

Sets the parameters of the drawable. The settings will take effect in the viewport the next time
[hou.AdvancedDrawable.draw](AdvancedDrawable.html#draw) is called.

`params`

A dictionary of parameters for setting the drawable options. Each drawable type uses a specific
set of parameters, detailed information can be found in the drawable derived class params documentation
such as [GeometryDrawable](GeometryDrawable.html#__init__) and [TextDrawable](TextDrawable.html#__init__).

The following are parameters common to all `hou.AdvancedDrawable` types:

|  |  |  |
| --- | --- | --- |
| `color1` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value used as the main color of a drawable. This color is multiplied by the overlay stencil colors at the time of compositing. The default value is hou.Vector4(1, 1, 1, 1).  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), `color1` is the default foreground color for drawing the text. |
| `color2` | [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical operations.") | Vector representing an `rgba` value for setting the glow color around the drawable generated matte. Defaults to hou.Vector4(0, 0, 0, 0.25).  For instance, `color2` can be used for drawing a glow around the generated matte for a face or point [drawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries."). |
| `fade_factor` | double | Value used as the occlusion factor of the overlay in areas occluded by the existing geometry as determined by the depth buffer. A fade factor of 1.0 means no distinction must be made and a value of 0.0 completely hides occluded parts. Defaults to 0. |
| `glow_width` | int | Sets the glow width value. For instance, this changes the glow width of line segments or text. Defaults to 0. |
| `highlight_mode` | [hou.drawableHighlightMode](drawableHighlightMode.html " Enumeration used with  to specify the highlight mode of a drawable matte. ") | Sets the mode for highlighting the generated matte of the drawable. Defaults to [hou.drawableHighlightMode.Matte](drawableHighlightMode.html#Matte). |
| `translate` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Position of the geometry in 3D space.  For [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport."), it’s the position of the text to display in viewport coordinates.  Defaults to hou.Vector3(0, 0, 0). |
| `rotation` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Rotation vector in degrees. Defaults to hou.Vector3(0, 0, 0). |
| `scale` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") or sequence of 3 doubles | Scaling vector. Defaults to hou.Vector3(1, 1, 1). |
| `screen_space` | Sequence of doubles or ints | Assigns a 2D window to the viewport, in viewport coordinates, for drawing a geometry. The sequence defines the location and size of the window, and must contain the following values:   - X position (defaults to 0) - Y position (defaults to 0) - Width (defaults to 0) - Height (defaults to 0) - X margin (defaults to 0) - Y margin (defaults to 0) |
| `use_cd` | Bool | Specifies if the drawable should use the `Cd` attribute of the attached geometry (if any). If an `Alpha` attribute exists, the drawable will use it as well. Defaults to True. |
| `use_uv` | Bool | Specifies if the drawable should use the `Uv` attribute of the attached geometry (if any). Defaults to True. |

Sets the parameters of the drawable.

`draw(handle, params=None)`

Method implemented by leaf classes to support the drawing of elements in a viewport. This method should normally
be called from the python state [onDraw](../python_states.html#lifecycle) or
[onDrawInterrupt](../python_states.html#lifecycle) event to render the drawable in the current viewport.

`handle`

This is an opaque value created by Houdini to render the drawable. This `handle` value is passed
to the python state `onDraw` callback by Houdini and should be passed directly to the drawable object’s draw
method.

`params`

An optional dictionary of parameters for setting the drawable parameters. These are the same parameters
[hou.AdvancedDrawable.setParams](AdvancedDrawable.html#setParams) is using.

Method implemented by leaf classes to support the drawing of elements in a viewport.

|  |  |
| --- | --- |
| See also | - [hou.GeometryDrawable](GeometryDrawable.html) - [hou.GeometryDrawableGroup](GeometryDrawableGroup.html) - [hou.SimpleDrawable](SimpleDrawable.html) |

---

# hou.UIEvent

_Kind: unknown_



[hou](index.html)

# hou.UIEvent class

Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.

|  |  |
| --- | --- |
| Inheritance | - **hou.UIEvent**   - [hou.ViewerEvent](ViewerEvent.html) |

`hou.UIEvent` provides information to interact with user input and is used with [Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer."). You do not instantiate this type of object yourself.

## Methods 

`device()` → [hou.UIEventDevice](UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")

Returns an object containing input-device-specific event data.
For example, if this is a mouse click event, you can use `event.device().mouseX()` to get the X coordinate in screen space, and `event.device().isLeftButton()` to check whether the left mouse button was pressed.

```
if ui_event.device().isLeftButton():
    ...
```

Returns an object containing input-device-specific event data.

`hasQueuedEvents()` → `bool`

Returns true if this event contains queued device events.

Returns true if this event contains queued device events.

`queuedEvents()` → `list` of [hou.UIEventDevice](UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")

If [hou.UIEvent.hasQueuedEvents](UIEvent.html#hasQueuedEvents) returns True, this method returns the list of queued input device events.

If hou.UIEvent.hasQueuedEvents returns True, this method returns the list of queued input device events.

`value()` → obj

Returns the `value` payload of this event. You can tell the type of this value by calling [hou.UIEvent.valueType](UIEvent.html#valueType).

Returns the value payload of this event.

`valueType()` → [hou.uiEventValueType](uiEventValueType.html "Enumerator for UI event value types.")

Returns an [enum value](uiEventValueType.html "Enumerator for UI event value types.") corresponding to the event value’s type, or `hou.uiEventValueType.NoType` if the event contains no single scalar value.

Returns an enum value corresponding to the event value’s type, or hou.uiEventValueType.NoType if the event contains no single scalar value.

`reason()` → [hou.uiEventReason](uiEventReason.html "Values representing reasons Houdini generated a particular UI event.")

For events related to state changes, returns an [enum value](uiEventReason.html "Values representing reasons Houdini generated a particular UI event.") representing the type of state change that triggered the event.

For events related to state changes, returns an enum value representing the type of state change that triggered the event.

|  |  |
| --- | --- |
| See also | - [hou.ViewerEvent](ViewerEvent.html) |

---

# hou.UIEventDevice

_Kind: unknown_



[hou](index.html)

# hou.UIEventDevice class

Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.

Do not instantiate this object yourself.
You can get a `UIEventDevice` object from a [hou.UIEvent](UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") using [hou.UIEvent.device](UIEvent.html#device).
For more information see [Python state UI events](../python_states.html#ui_event_handlers).

## Methods 

`time()`: → double

Returns the time in seconds relative to the event.

Returns the time in seconds relative to the event.

## Keyboard 

The following methods are usable only when a keyboard event has been generated.

`isAltKey()` → `bool`

Returns True if an Alt/Option key was pressed.

Returns True if an Alt/Option key was pressed.

`isAutoRepeat()` → `bool`

Returns True if the held key was auto-repeating.

Returns True if the held key was auto-repeating.

`isCapsLock()` → `bool`

Returns True if the Caps Lock key was pressed.

Returns True if the Caps Lock key was pressed.

`isCtrlKey()` → `bool`

Returns True if the Control key was pressed.

Returns True if the Control key was pressed.

`isKeyPad()` → `bool`

Returns True if the pressed key was on the number pad.

Returns True if the pressed key was on the number pad.

`isShiftKey()` → `bool`

Returns True if the a Shift key was pressed.

Returns True if the a Shift key was pressed.

`isArrowDown()` → `bool`

Returns True if the Down arrow key was pressed.

Returns True if the Down arrow key was pressed.

`isArrowLeft()` → `bool`

Returns True if the Left arrow key was pressed.

Returns True if the Left arrow key was pressed.

`isArrowRight()` → `bool`

Returns True if the Right arrow key was pressed.

Returns True if the Right arrow key was pressed.

`isArrowUp()` → `bool`

Returns True if the Up arrow key was pressed.

Returns True if the Up arrow key was pressed.

`isFunctionKey()` → `bool`

Returns True if a function key was pressed.

Returns True if a function key was pressed.

`isKeyPressed()` → `bool`

Returns True if any key was pressed.

Returns True if any key was pressed.

`isKeyDown()` → `bool`

Returns True if a key was pressed. This method is used to detect a key down transition with a
with a Python state’s [`onKeyTransitEvent` method](../state_events.html#keybdevice).

Returns True if a key was pressed.

`isKeyUp()` → `bool`

Returns True if a pressed key was released. This method is used to detect a key up transition
with a Python state’s [`onKeyTransitEvent` method](../state_events.html#keybdevice).

Returns True if a pressed key was released.

`keyValue()` → `int`

Returns the ascii code for the key being pressed. If modifiers, such as `shift` and `ctrl`, are pressed
with a key, `keyValue` returns only the ascii code of the key, unlike [hou.UIEvent.value](UIEvent.html#value) which
returns the encoded value of the keys combination.

Returns the ascii code for the key being pressed.

`keyString()` → `string`

Returns the `string` representation of the key being pressed. The return value can also contain modifier symbols, joined with the plus character.

Few examples:

| Key(s) pressed | Return value |
| --- | --- |
| `a` | a |
| `<carriage return>` | Enter |
| `<tab space>` | Tab |
| `<back space>` | Backspace |
| `<esc>` | Esc |
| `<Ctrl Space>` | Ctrl+Space |
| `<Shift a>` | Shift+a |
| `<Ctrl Shift a>` | Ctrl+Shift+a |
| `<Alt Ctrl a>` | Alt+Ctrl+a |

Returns the string representation of the key being pressed.

`modifierString()` → `string`

Returns the `string` representation of the modifier keys being pressed.

The return value contains only modifier symbols. The key pressed, if not itself a modifier, is ignored.

Few examples:

| Key(s) pressed | Return value |
| --- | --- |
| `<Shift>` | shift |
| `<Ctrl Shift>` | Ctrl+Shift |
| `<Alt Shift>` | Alt+Shift |

Returns the string representation of the modifier keys being pressed.

## Mouse 

These methods track the mouse states when a mouse event is generated.
See [`onMouseEvent` method](../python_states.html#ui_event_handlers) for more.

`isLeftButton()` → `bool`

Returns True if the ![](../../icons/KEYS/LMB.svg "LMB") left mouse button was pressed.

Returns True if the left mouse button was pressed.

`isMiddleButton()` → `bool`

Returns True if the ![](../../icons/KEYS/MMB.svg "MMB") middle mouse button was pressed.

Returns True if the middle mouse button was pressed.

`isRightButton()` → `bool`

Returns True if the ![](../../icons/KEYS/RMB.svg "RMB") right mouse button was pressed.

Returns True if the right mouse button was pressed.

`isLeftButtonReleased()` → `bool`

Returns True if the ![](../../icons/KEYS/LMB.svg "LMB") left mouse button was released.

Returns True if the left mouse button was released.

`isMiddleButtonReleased()` → `bool`

Returns True if the ![](../../icons/KEYS/MMB.svg "MMB") middle mouse button was released.

Returns True if the middle mouse button was released.

`isRightButtonReleased()` → `bool`

Returns True if the ![](../../icons/KEYS/RMB.svg "RMB") right mouse button was released.

Note

The method returns False if a custom menu is defined by the python state even if the button was released.

Returns True if the right mouse button was released.

`mouseX()` → int

Returns the horizontal mouse position in screen coordinates, counting from the left edge of the view.

Returns the horizontal mouse position in screen coordinates, counting from the left edge of the view.

`mouseY()` → int

Returns the vertical mouse position in screen coordinates, counting from the bottom edge of the view.

Returns the vertical mouse position in screen coordinates, counting from the bottom edge of the view.

## Mouse wheel 

Mouse wheel methods can be used when a mouse wheel event is generated.
See [`onMouseWheelEvent` method](../python_states.html#ui_event_handlers) for more.

Note

This API does not currently support scroll axes other than vertical.

`mouseWheel()` → int

The result is negative if the wheel was rotated up and positive if it was rotated down.

Different mice will produce different outputs:

- Mice with “clicky” wheels will generally output a `-1` or `+1` event for each click (at least that is the intention).
- Mice with “free spinning” wheels, or touch sensitive surfaces (such as the Apple Magic Mouse), will produce a wider range of values. Small/slow scrolling might trigger a mouse wheel event but this method returns `0`, whereas big/fast scrolling can produce higher numbers for each event, up to around `7`, with the numbers increasing as the user “throws” the wheel and decreasing as it slows.

The result is negative if the wheel was rotated up and positive if it was rotated down.

## Tablet 

These methods track tablet events.

Note

There is no specific event handler for tablet events, [onMouseEvent](../python_states.html#ui_event_handlers) is used instead.

Warning

Some tablet hardware may not support all these methods.

`isTablet()` → `bool`

Returns False, even if the event was generated by a tablet stylus.
Future versions may be able to distinguish tablet and non-tablet events.

Returns False, even if the event was generated by a tablet stylus.

`tabletAngle()` → double

Returns tablet stylus angle value.

Returns tablet stylus angle value.

`tabletPressure()` → double

Returns the tablet pressure value.

Returns the tablet pressure value.

`tabletRoll()` → double

Returns the tablet stylus roll value.

Returns the tablet stylus roll value.

`tabletTilt()` → double

Returns the tablet stylus tilt value.

Returns the tablet stylus tilt value.

---

# hou.ViewerDragger

_Kind: unknown_



[hou](index.html)

# hou.ViewerDragger class

A mechanism to support interactive dragging operations.

|  |  |
| --- | --- |
| Inheritance | - **hou.ViewerDragger**   - [hou.ViewerHandleDragger](ViewerHandleDragger.html)   - [hou.ViewerStateDragger](ViewerStateDragger.html) |

The `hou.ViewerDragger` class provides various methods to help implementing mouse dragging functionality
without worrying about many details like constraining the mouse movement or making sure drag coordinates
are computed relative to a specific origin.

`hou.ViewerDragger` is an abstract base class for [hou.ViewerHandleDragger](ViewerHandleDragger.html "Represents a dragger usable with Python viewer handles.") and [hou.ViewerStateDragger](ViewerStateDragger.html "Represents a dragger usable with Python viewer states."),
these are the classes you must use to instantiate a dragger.

A dragger operation can be divided in three parts:

1. **start**: This step configures the dragger for a specific drag operation.
2. **drag**: This actually executes the drag operation interactively as configured in step #1.
3. **end**: Ends the operation and cleanup the dragger.

Drag operations like translating a geometry along a plane, along a line or rotating a geometry around an axis
can all be accomplished with a dragger.

## Methods 

`startDrag(ui_event, start_pos)`

Enables the dragger for moving the mouse anywhere in the viewport from a specific position.

`NOTE`

When invoking `startDrag` from [onMouseIndirectEvent](../python_handles.html#init) with ![](../../icons/KEYS/MMB.svg "MMB"), the dragger computes the
handle position relative to the world-space position under the mouse.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is typically the object
Houdini passes to a python handle or python state’s `onMouseEvent`.

`start_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object describing the start position of the drag operation. For instance,
this could be a python handle pivot.

Enables the dragger for moving the mouse anywhere in the viewport from a specific position.

`startDragAcrossFloor(ui_event, start_pos, mouse_offset)`

This method enables the dragger to move the mouse along the construction plane or the viewport
reference plane grid.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini
passes to the python handle `onMouseEvent` handler.

`start_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object describing the start position of the drag operation.

This method enables the dragger to move the mouse along the construction plane or the viewport
reference plane grid.

`startDragAlongLine(ui_event, line_origin, line_dir)`

Configures the dragger to move the mouse along a line defined with a start point and a direction
vector. When the line is picked and the mouse is moving, the dragger will constrain the mouse
movement in the direction of the line.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini passes
to the python handle `onMouseEvent` handler.

`line_origin`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the start position of the line.

`line_dir`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the direction the line is pointing.

Configures the dragger to move the mouse along a line defined with a start point and a direction
vector.

`startDragAlongPlane(ui_event, plane_point, plane_normal)`

Configures the dragger to move the mouse along a plane defined with an origin point and a normal
vector. When the `LMB` is down and the mouse is moving, the dragger will constrain the mouse
position to the plane.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini passes
to the python handle `onMouseEvent` handler.

`plane_point`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object defining a point on the plane.

`plane_normal`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the plane normal.

Configures the dragger to move the mouse along a plane defined with an origin point and a normal
vector.

`startDragRotate(ui_event, center_pos, radius, rotate_axis, orient)`

Configures the dragger to drag a “ring” around an axis.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini
passes to the python handle `onMouseEvent` handler.

`center_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the center of the rotation.

`radius`

The radius of the rotation ring.

`rotate_axis`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") vector representing the axis of rotation. This is typically a normalized
vector used as the rotation plane normal.

`orient`

A [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") object representing the orientation matrix of the axis.

Configures the dragger to drag a ring around an axis.

`drag(ui_event)` → `(dictionary)`

Performs a drag operation based on the `start` method previously called. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the dragger was not initialized with a `start` method.

Call this method when the mouse is being dragged. All dragger operations are done in world space
and can perform snapping (except for `rotation`) if the ![](../../icons/TOOLS/snap.svg) dialog has the option enabled.

The method returns a dictionary containing the resulting values for these operations: [XYZ Drag](ViewerDragger.html#startDrag),
[Drag Across Floor](ViewerDragger.html#startDragAcrossFloor), [Drag Along Line](ViewerDragger.html#startDragAlongLine),
[Drag Along Plane](ViewerDragger.html#startDragAlongPlane):

| Value | Description |
| --- | --- |
| `delta_position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the delta mouse position related to the drag start position. |
| `position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the absolute mouse position in world coordinates. |

This dictionary is returned for the [Drag Rotate](ViewerDragger.html#startDragRotate) operation:

| Value | Description |
| --- | --- |
| `delta_angle` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the delta angle in radians related to the rotation start position. |
| `angle` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the total angle in radians related to the rotation start position. |
| `rotate_position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the rotation ring absolute position related to the rotation start position. |
| `delta_rotate_matrix` | A [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") matrix representing the delta rotation matrix related to the `orient` matrix. |

Performs a drag operation based on the start method previously called.

`endDrag()`

Ends the current drag operation by releasing any drag cache and other settings performed by the dragger.

Ends the current drag operation by releasing any drag cache and other settings performed by the dragger.

`valid()` → bool

Returns True if the dragger is ready to use or False otherwise. One of the dragger `start` methods
must be called first to make a dragger usable.

Returns True if the dragger is ready to use or False otherwise.

`name()` → str

Returns the name of the dragger.

Returns the name of the dragger.

`position()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the absolute mouse position of the current drag operation. The returned value is relevant for these operations:
[XYZ Drag](ViewerDragger.html#startDrag), [Drag Across Floor](ViewerDragger.html#startDragAcrossFloor),
[Drag Along Line](ViewerDragger.html#startDragAlongLine), [Drag Along Plane](ViewerDragger.html#startDragAlongPlane).

Returns the absolute mouse position of the current drag operation.

`startPosition()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start position used for configuring the current drag operation. For the [Drag Rotate](ViewerDragger.html#startDragRotate)
operation, the returned value refers to the center of rotation.

Returns the start position used for configuring the current drag operation.

`startDirection()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start direction used for configuring the current drag operation.

For the [Drag Rotate](ViewerDragger.html#startDragRotate) operation, the returned value
refers to the direction vector “pointing ray” corresponding to the [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.")'s mouse
coordinates in screen space.

Returns the start direction used for configuring the current drag operation.

`startRotatePosition()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start position on the rotation ring for the [Drag Rotate](ViewerDragger.html#startDragRotate) operation.

Returns the start position on the rotation ring for the Drag Rotate operation.

`viewport()` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

Returns the current viewport.

Returns the current viewport.

`enableModifierKeys(enable)`

Set whether this dragger uses modifier keys to change the dragging behavior. When enabled, the `Ctrl+Shift` modifier key combo will restrict the XYZ drag to 45 degree axes in screen space, and if a construction plane is active, the `Shift` modifier key is used to change the distance from the dragger to the contruction plane.

Set whether this dragger uses modifier keys to change the dragging behavior.

|  |  |
| --- | --- |
| See also | - [hou.ViewerHandleDragger](ViewerHandleDragger.html) - [hou.ViewerStateDragger](ViewerStateDragger.html) |

---

# hou.ViewerEvent

_Kind: unknown_



[hou](index.html)

# hou.ViewerEvent class

Represents a user interface event specific to viewers.

|  |  |
| --- | --- |
| Inheritance | - [hou.UIEvent](UIEvent.html)  - **hou.ViewerEvent** |

`hou.ViewerEvent` objects are used with [Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer."). Houdini [will call event handlers with a dictionary](../python_states.html#handlers) containing various useful data, including a `ui_event` key containing a `ViewerEvent` object. You do not instantiate this type of object yourself.
See [Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for more information.

`hou.ViewerEvent` is a specialized [hou.UIEvent](UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") class that you can used for accessing ray coordinates in a viewer.

## Methods 

`ray()` → `(origin_point, direction)`

Returns a tuple of two [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") objects representing the origin point and a direction vector of a “pointing ray” in 3D world space corresponding to the underlying [hou.UIEventDevice](UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")'s mouse coordinates in screen space.

The resulting ray can be used to shoot into the scene that passes through whatever is under the mouse. The method puts the ray origin at the mouse screen coordinates on the near plane and then maps the camera space position to world space.
For a perspective projection, the near plane part of the frustum is usually small in world space, so the origin point will be pretty close to the camera position.

Returns a tuple of two hou.Vector3 objects representing the origin point and a direction vector of a pointing ray in 3D world space corresponding to the underlying hou.UIEventDevice's mouse coordinates in screen space.

`snappingRay()` → `dict`

Same as [hou.ViewerEvent.ray](ViewerEvent.html#ray), but the returned original point may be
snapped with respect to scene geometry, the Houdini construction or the
reference plane. Snapping is performed using the settings from the snapping
options window available on the left side of the viewport. The dictionary
contains the following key/value pairs:

| Key | Type | Description |
| --- | --- | --- |
| `snapped` | Bool | True if the user snapped to scene geometry, to the Houdini construction plane, or to the reference plane in the viewport. |
| `origin_point` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The origin of a “pointing ray” in 3D world space corresponding to the mouse coordinates in screen space. If `snapped` is True, the `origin_point` is the position on the camera plane such that if you sent a “pointing ray” through that point, it would hit the component that was snapped to. This may not necessarily be the position directly under the mouse cursor. |
| `direction` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The direction vector of a “pointing ray” in 3D world space corresponding to the mouse coordinates in screen space. It may be moved from the actual mouse position if `snapped` is True. |
| `snap_pos` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The position that was snapped to, in 3D world space. This key is only included if `snapped` is True. |
| `geo_type` | [hou.snappingPriority](snappingPriority.html "Enumeration of snapping priority.") | The type of geometry which was snapped to. This key is only included if `snapped` is True. Note that only geometry types that are set in the Snapping Options Window can be snapped to. |
| `node_id` | int | The session node id of the node whose geometry has been snapped to. The node itself can be retrieved by calling hou.nodebySessionId(). |
| `prim_index` | int | The primitive number corresponding to the snapped geometry. This is only included in the dictionary if `geo_type` is one of `GeoPrim`, `BreakPoint`, `PrimGuidePoint`, or `PrimGuideEdge`. |
| `point_index` | int | The point number corresponding to the snapped geometry. This is only included in the dictionary if `geo_type` is `GeoPoint`. |
| `edge_point_index1` | int | The first endpoint of the snapped edge. This is only included in the dictionary if `geo_type` is one of `GeoEdge` or `Midpoint`. |
| `edge_point_index2` | int | The second endpoint of the snapped edge. This is only included in the dictionary if `geo_type` is one of `GeoEdge` or `Midpoint`. |
| `breakpoint_u` | int | The first coordinate of the snapped breakpoint. This is only included in the dictionary if `geo_type` is `BreakPoint`. |
| `breakpoint_v` | int | The second coordinate of the snapped breakpoint. This is only included in the dictionary if `geo_type` is `BreakPoint`. |
| `guide_index` | int | The index of the guide corresponding to the snapped geometry. This is only included in the dictionary if `geo_type` is one of `PrimGuidePoint` or `PrimGuideEdge`. |
| `grid_pos` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The position on the grid of the snapped geometry. This is only included in the dictionary if `geo_type` is either `GridPoint` or `GridEdge`. |
| `start_pos` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The position on the grid of the first endpoint of the snapped edge. This is only included in the dictionary if `geo_type` is `GridEdge`. |
| `end_pos` | [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") | The position on the grid of the second endpoint of the snapped edge. This is only included in the dictionary if `geo_type` is `GridEdge`. |

Note

`snapped` will always be False if snapping is not enabled in the
viewport. See [hou.SceneViewer.setSnappingMode](SceneViewer/setSnappingMode.html) to change the
current snapping mode.

Same as hou.ViewerEvent.ray, but the returned original point may be
snapped with respect to scene geometry, the Houdini construction or the
reference plane.

`screenToRay(scrx, scry)` → `(origin_point, direction)`

Returns a tuple of two [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") objects representing the origin point and a direction vector of a “pointing ray” in 3D world space corresponding to the provided mouse coordinates in screen space.

Returns a tuple of two hou.Vector3 objects representing the origin point and a direction vector of a pointing ray in 3D world space corresponding to the provided mouse coordinates in screen space.

`curViewport()` → `hou.GeometryViewport`

Returns the viewport this event occurred within.

Returns the viewport this event occurred within.

## Methods from [hou.UIEvent](UIEvent.html) 

`device()` → [hou.UIEventDevice](UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")

Returns an object containing input-device-specific event data.
For example, if this is a mouse click event, you can use `event.device().mouseX()` to get the X coordinate in screen space, and `event.device().isLeftButton()` to check whether the left mouse button was pressed.

```
if ui_event.device().isLeftButton():
    ...
```

Returns an object containing input-device-specific event data.

`hasQueuedEvents()` → `bool`

Returns true if this event contains queued device events.

Returns true if this event contains queued device events.

`queuedEvents()` → `list` of [hou.UIEventDevice](UIEventDevice.html "Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.")

If [hou.UIEvent.hasQueuedEvents](UIEvent.html#hasQueuedEvents) returns True, this method returns the list of queued input device events.

If hou.UIEvent.hasQueuedEvents returns True, this method returns the list of queued input device events.

`value()` → obj

Returns the `value` payload of this event. You can tell the type of this value by calling [hou.UIEvent.valueType](UIEvent.html#valueType).

Returns the value payload of this event.

`valueType()` → [hou.uiEventValueType](uiEventValueType.html "Enumerator for UI event value types.")

Returns an [enum value](uiEventValueType.html "Enumerator for UI event value types.") corresponding to the event value’s type, or `hou.uiEventValueType.NoType` if the event contains no single scalar value.

Returns an enum value corresponding to the event value’s type, or hou.uiEventValueType.NoType if the event contains no single scalar value.

`reason()` → [hou.uiEventReason](uiEventReason.html "Values representing reasons Houdini generated a particular UI event.")

For events related to state changes, returns an [enum value](uiEventReason.html "Values representing reasons Houdini generated a particular UI event.") representing the type of state change that triggered the event.

For events related to state changes, returns an enum value representing the type of state change that triggered the event.

|  |  |
| --- | --- |
| See also | - [hou.ViewerHandleDragger](ViewerHandleDragger.html) - [hou.ViewerStateDragger](ViewerStateDragger.html) |

---

# hou.ViewerHandleContext

_Kind: unknown_



[hou](index.html)

# hou.ViewerHandleContext class

Represents the execution context of a [Python viewer handle](../python_handles.html "Viewer handles are custom handles for changing parameters interactively.").

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods)    - [Methods from [hou.GadgetContext](GadgetContext.html)](#methods-from-hou-gadgetcontext) |
| Inheritance | - [hou.GadgetContext](GadgetContext.html)  - **hou.ViewerHandleContext** |

## Overview 

A `hou.ViewerHandleContext` holds the state related to the running viewer handle. A Viewer handle
context holds the information about the viewer handle gadgets (see [hou.GadgetContext](GadgetContext.html "The base class for a viewer resource gadget context.")) and about
the viewer handle itself, such as the parms states.

## Methods 

`isParameterEnabled(parm_name)` → `bool`

`parm_name`

Returns `True` if a given parm name is enabled. The returned
value is typically used in the handle implementation for enabling
or disabling (hide) the functionality that may depend on this parm.

`scaleFactor(ref_position)` → `double`

This method returns a scale factor that can be used to maintain a fixed scale size of the handle gadgets
when zooming in or out. `scaleFactor` is normally used in [onDrawSetup](../python_handles.html#draw).

`ref_position`

A reference position (related to the handle) used for computing
the scale factor. This could be the handle’s pivot position
(if one exists) or any other relevant position. If omitted, the
reference position is (0,0,0).

This method returns a scale factor that can be used to maintain a fixed scale size of the handle gadgets
when zooming in or out.

`scaleValue()` → `double`

Returns the [handle scale](../../ref/windows/mainprefs.html#handles) preference value. The handle scale is computed
proportionally to the current viewport size and can be used to scale up handle gadgets to a preferred size.
You would normally call `scaleValue` from [onDrawSetup](../python_handles.html#draw).

Returns the handle scale preference value.

`objectWorldTransform()` → `[hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the world space transform of the handle’s parent object.

Returns the world space transform of the handle’s parent object.

`objectLocalTransform()` → `[hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the local space transform of the handle’s parent object.

Returns the local space transform of the handle’s parent object.

## Methods from [hou.GadgetContext](GadgetContext.html) 

`gadget()` → `string`

Returns the name of the active gadget drawable. A gadget is active when it is picked or when the
mouse moves over the gadget geometry (located).

Returns the name of the active gadget drawable.

`gadgetLabel()` → `string`

The active gadget label name.

The active gadget label name.

`component1()` → `int`

A component id of the active gadget geometry. The id refers to either a polygon, a polygon vertex
or the start point of a line geometry. Returns -1 if no gadget is active.

A component id of the active gadget geometry.

`component2()` → `int`

A component id of the active gadget geometry. The returned id typically identifies the end point
of a line geometry. Returns -1 if no line geometry is picked or located or no gadget is active.

A component id of the active gadget geometry.

`isDrawing()` → `bool`

Returns True if the handle is in a drawing state which means no gadget is being picked or located.

Returns True if the handle is in a drawing state which means no gadget is being picked or located.

`isPicking()` → `bool`

Returns True if any gadget is being picked.

Returns True if any gadget is being picked.

`isLocating()` → `bool`

Returns True if any gadget is being located.

Returns True if any gadget is being located.

`isLocated(gadget_name)` → `bool`

Returns True if a given gadget is located.

`gadget_name`

Name of the gadget to test.

Returns True if a given gadget is located.

`isPicked(gadget_name)` → `bool`

Returns True if a given gadget is picked.

`gadget_name`

Name of the gadget to test.

Returns True if a given gadget is picked.

|  |  |
| --- | --- |
| See also | - [hou.ViewerHandleTemplate](ViewerHandleTemplate.html) |

---

# hou.ViewerHandleDragger

_Kind: unknown_



[hou](index.html)

# hou.ViewerHandleDragger class

Represents a dragger usable with [Python viewer handles](../python_handles.html "Viewer handles are custom handles for changing parameters interactively.").

|  |  |
| --- | --- |
| Inheritance | - [hou.ViewerDragger](ViewerDragger.html)  - **hou.ViewerHandleDragger** |

You will typically implement drag operations in the viewer handle `onMouseEvent` handler. The example
below demonstrates how to translate the geometry bound to a viewer handle by dragging the handle’s pivot.

```
import hou

def __init__(self, **kwargs):
    self.__dict__.update(kwargs)

    #creates the handle dragger
    self.handle_dragger = hou.ViewerHandleDragger("dragger")

def onMouseEvent( self, kwargs ):
    """ Called when a gadget is being picked and dragged.
    """

    # The handle context containing pick/locate info on the active gadget
    hcontext = self.handle_context

    # The handle parameters
    hparms = kwargs["handle_parms"]

    # Tegular mouse event info
    ui_event = kwargs["ui_event"]
    reason = ui_event.reason()

    if hcontext.gadget() == Handle.GADGET_PIVOT:
        # The pivot is used by the user to move the handle.
        if reason == hou.uiEventReason.Start:
            # Get the current translation values from the handle 
            # parameters
            handle_pos = hou.Vector3(hparms["tx"]["value"], hparms["ty"]["value"],
                hparms["tz"]["value"])

            # Start the handle translate from the current handle pivot position. 
            self.handle_dragger.startDrag(ui_event, handle_pos)

        elif reason == hou.uiEventReason.Changed or reason == hou.uiEventReason.Active:            
            # drag the bound geometry interactively (while the LMB is down).
            drag_values = self.handle_dragger.drag(ui_event)

            # Update the handle parameters with the delta position returned by 
            # the dragger.
            hparms["tx"]["value"] += drag_values["delta_position"][0]
            hparms["ty"]["value"] += drag_values["delta_position"][1]
            hparms["tz"]["value"] += drag_values["delta_position"][2]

            # Set the handle transform matrix
            self.xform = hu.updateTransform(self.xform, t=[hparms["tx"]["value"], 
                hparms["ty"]["value"], hparms["tz"]["value"]])

            if reason == hou.uiEventReason.Changed:
                # We are done, exit the drag.
                self.handle_dragger.endDrag()                   

        # Consume the event
        return True

    return False
```

## Methods 

`__init__(name)`

Creates a viewer handle dragger object.

`name`

A name to identify the dragger.

Creates a viewer handle dragger object.

## Methods from [hou.ViewerDragger](ViewerDragger.html) 

`startDrag(ui_event, start_pos)`

Enables the dragger for moving the mouse anywhere in the viewport from a specific position.

`NOTE`

When invoking `startDrag` from [onMouseIndirectEvent](../python_handles.html#init) with ![](../../icons/KEYS/MMB.svg "MMB"), the dragger computes the
handle position relative to the world-space position under the mouse.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is typically the object
Houdini passes to a python handle or python state’s `onMouseEvent`.

`start_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object describing the start position of the drag operation. For instance,
this could be a python handle pivot.

Enables the dragger for moving the mouse anywhere in the viewport from a specific position.

`startDragAcrossFloor(ui_event, start_pos, mouse_offset)`

This method enables the dragger to move the mouse along the construction plane or the viewport
reference plane grid.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini
passes to the python handle `onMouseEvent` handler.

`start_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object describing the start position of the drag operation.

This method enables the dragger to move the mouse along the construction plane or the viewport
reference plane grid.

`startDragAlongLine(ui_event, line_origin, line_dir)`

Configures the dragger to move the mouse along a line defined with a start point and a direction
vector. When the line is picked and the mouse is moving, the dragger will constrain the mouse
movement in the direction of the line.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini passes
to the python handle `onMouseEvent` handler.

`line_origin`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the start position of the line.

`line_dir`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the direction the line is pointing.

Configures the dragger to move the mouse along a line defined with a start point and a direction
vector.

`startDragAlongPlane(ui_event, plane_point, plane_normal)`

Configures the dragger to move the mouse along a plane defined with an origin point and a normal
vector. When the `LMB` is down and the mouse is moving, the dragger will constrain the mouse
position to the plane.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini passes
to the python handle `onMouseEvent` handler.

`plane_point`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object defining a point on the plane.

`plane_normal`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the plane normal.

Configures the dragger to move the mouse along a plane defined with an origin point and a normal
vector.

`startDragRotate(ui_event, center_pos, radius, rotate_axis, orient)`

Configures the dragger to drag a “ring” around an axis.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini
passes to the python handle `onMouseEvent` handler.

`center_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the center of the rotation.

`radius`

The radius of the rotation ring.

`rotate_axis`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") vector representing the axis of rotation. This is typically a normalized
vector used as the rotation plane normal.

`orient`

A [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") object representing the orientation matrix of the axis.

Configures the dragger to drag a ring around an axis.

`drag(ui_event)` → `(dictionary)`

Performs a drag operation based on the `start` method previously called. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the dragger was not initialized with a `start` method.

Call this method when the mouse is being dragged. All dragger operations are done in world space
and can perform snapping (except for `rotation`) if the ![](../../icons/TOOLS/snap.svg) dialog has the option enabled.

The method returns a dictionary containing the resulting values for these operations: [XYZ Drag](ViewerDragger.html#startDrag),
[Drag Across Floor](ViewerDragger.html#startDragAcrossFloor), [Drag Along Line](ViewerDragger.html#startDragAlongLine),
[Drag Along Plane](ViewerDragger.html#startDragAlongPlane):

| Value | Description |
| --- | --- |
| `delta_position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the delta mouse position related to the drag start position. |
| `position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the absolute mouse position in world coordinates. |

This dictionary is returned for the [Drag Rotate](ViewerDragger.html#startDragRotate) operation:

| Value | Description |
| --- | --- |
| `delta_angle` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the delta angle in radians related to the rotation start position. |
| `angle` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the total angle in radians related to the rotation start position. |
| `rotate_position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the rotation ring absolute position related to the rotation start position. |
| `delta_rotate_matrix` | A [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") matrix representing the delta rotation matrix related to the `orient` matrix. |

Performs a drag operation based on the start method previously called.

`endDrag()`

Ends the current drag operation by releasing any drag cache and other settings performed by the dragger.

Ends the current drag operation by releasing any drag cache and other settings performed by the dragger.

`valid()` → bool

Returns True if the dragger is ready to use or False otherwise. One of the dragger `start` methods
must be called first to make a dragger usable.

Returns True if the dragger is ready to use or False otherwise.

`name()` → str

Returns the name of the dragger.

Returns the name of the dragger.

`position()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the absolute mouse position of the current drag operation. The returned value is relevant for these operations:
[XYZ Drag](ViewerDragger.html#startDrag), [Drag Across Floor](ViewerDragger.html#startDragAcrossFloor),
[Drag Along Line](ViewerDragger.html#startDragAlongLine), [Drag Along Plane](ViewerDragger.html#startDragAlongPlane).

Returns the absolute mouse position of the current drag operation.

`startPosition()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start position used for configuring the current drag operation. For the [Drag Rotate](ViewerDragger.html#startDragRotate)
operation, the returned value refers to the center of rotation.

Returns the start position used for configuring the current drag operation.

`startDirection()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start direction used for configuring the current drag operation.

For the [Drag Rotate](ViewerDragger.html#startDragRotate) operation, the returned value
refers to the direction vector “pointing ray” corresponding to the [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.")'s mouse
coordinates in screen space.

Returns the start direction used for configuring the current drag operation.

`startRotatePosition()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start position on the rotation ring for the [Drag Rotate](ViewerDragger.html#startDragRotate) operation.

Returns the start position on the rotation ring for the Drag Rotate operation.

`viewport()` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

Returns the current viewport.

Returns the current viewport.

`enableModifierKeys(enable)`

Set whether this dragger uses modifier keys to change the dragging behavior. When enabled, the `Ctrl+Shift` modifier key combo will restrict the XYZ drag to 45 degree axes in screen space, and if a construction plane is active, the `Shift` modifier key is used to change the distance from the dragger to the contruction plane.

Set whether this dragger uses modifier keys to change the dragging behavior.

|  |  |
| --- | --- |
| See also | - [hou.ViewerHandleContext](ViewerHandleContext.html) - [hou.ViewerStateDragger](ViewerStateDragger.html) |

---

# hou.ViewerHandleTemplate

_Kind: unknown_



[hou](index.html)

# hou.ViewerHandleTemplate class

Class for registering a python viewer handle in Houdini.

This class is used for defining a python viewer handle template. Use this class to set the configuration
and create the handle bindings like gadgets, parameters and context menu in order to create the template.
Houdini uses this template for registering the viewer handle and to create instances of the viewer handle.

See [Python handles](../python_handles.html "Viewer handles are custom handles for changing parameters interactively.") for more details on how to create your python viewer handles.

## Methods 

`__init__(name, label, categories)`

Creates a new instance of `ViewerHandleTemplate` representing a viewer handle type.

A viewer handle is identified by a name and a list of categories such as `SOP` and `OBJ`. The name
is the custom type of the viewer handle and must be unique. The list of categories specifies in
which context(s) the viewer handle can be used.

`name`

A unique name to define the handle type.

`label`

A string representing the handle descriptive name.

`categories`

A list of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") objects to describe the context(s) supported by the handle.

Here’s the list of the supported contexts:

- [hou.sopNodeTypeCategory()](sopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini geometry (sop)
  nodes.")
- [hou.objNodeTypeCategory()](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
  example, if /obj/model is an object then
  hou.node(/obj/model).type().category() is
  hou.objectNodeTypeCategory().")
- [hou.lopNodeTypeCategory()](lopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini lighting (lop) nodes.")
- [hou.dopNodeTypeCategory()](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
  nodes.")

Use the functions below for adding the contexts to the `categories` list.

For SOP states use:

```
hou.sopNodeTypeCategory()
```

For OBJ states use:

```
hou.objNodeTypeCategory()
```

For LOP states use:

```
hou.lopNodeTypeCategory()
```

For DOP states use:

```
hou.dopNodeTypeCategory()
```

Creates a new instance of ViewerHandleTemplate representing a viewer handle type.

`typeName()` → `str`

Returns the handle type name.

Returns the handle type name.

`categories()` → `list` of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Returns the list of supported contexts for this template.

Returns the list of supported contexts for this template.

`bindFactory(callable)`

Takes a callable object (such as a class or function) that returns the [viewer handle class](../python_handles.html#impl).

Takes a callable object (such as a class or function) that returns the viewer handle class.

`bindGadget(drawable_type, gadget_name, gadget_label=None, parms=None)`

Binds a [gadget drawable](GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") to a viewer handle. A gadget is a special geometry
drawable which provides visual interaction support to viewer handles with picking and locating
capabilities. Gadget drawable instances are created by Houdini, you don’t create objects of this
type by yourself. See [hou.ViewerHandleTemplate.bindFactory](ViewerHandleTemplate.html#bindFactory) for details on how to access the
gadgets in a viewer handle class.

`geometry_drawable_type`

The gadget geometry type. The following types are supported:

- [hou.drawableGeometryType.Face](drawableGeometryType.html#Face)
- [hou.drawableGeometryType.Line](drawableGeometryType.html#Line)
- [hou.drawableGeometryType.Point](drawableGeometryType.html#Point)

`gadget_name`

The gadget name string identifier.

`gadget_label`

An optional description name. Defaults to None.

`parms`

A list of handle parameter names the gadget requires for visual interaction. Houdini will make the gadget available
to the python handle’s [handle\_gadgets](../python_handles.html#init) dictionary only when **all** its required parameters are
bound to an asset. For instance, if the gadget requires parms X and Y and all of them are bound, the gadget will be
made available when the handle is activated. However, if only parm X is bound, the gadget will not be available at all.
This means the gadget will not be part of `handle_gadgets`. In this case, the python handle implementation should make
sure to not access an [unbound gadget](../handle_gadgets.html#binding).

Defaults to None.

Binds a gadget drawable to a viewer handle.

`bindMenu(menu)`

Attaches a context menu to this viewer handle. You can only bind one single context menu per template.

`menu`

The [hou.ViewerStateMenu](ViewerStateMenu.html "Builds a context menu for a viewer state.") object to add.

Attaches a context menu to this viewer handle.

`bindParameter(param_type, name, label=None, default_value=None, num_components=1, min_limit=0, max_limit=1, visible=True)`

Defines a viewer handle visual parameter. A viewer handle implementation can expose these parameters
to Houdini so users can change them visually through its gadgets. You can also change these parameters
from the Handle dialog (with the 'P' hotkey or from the viewport context menu). This
workflow however is mostly used for debugging purposes.

A viewer handle should implement the `onParmChangeEvent` handler to react to parameter changes.
See [viewer handle event handlers](../python_handles.html#handler) for details.

`name`

The parameter name identifier. The name cannot be empty and must be unique within the handle.

`default_value`

The default value of the parameter. This is the value Houdini uses to initialize the parameter.
The value type should ideally match `param_type` but Houdini will do its best to convert the
type appropriately. Defaults to None.

`label`

The parameter label. If sets to `None` (default), the label is set with the parameter name.

`min_limit`

Describes the minimum value the parameter can be set with. Defaults to 0.
Used with the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`max_limit`

Describes the maximum value the parameter can be set with. Defaults to 1.
Used with the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`num_components`

Specifies the number of components to create for the parameter template. A maximum of 3 components is allowed, the default number of component is 1. Exceptions are raised if the value is invalid.

`num_components` > 1 is supported for the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`param_type`

The viewer handle parameter type. These types are supported:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

An exception is raised for other types.

`visible`

Controls whether the parameter is visible or not in the Handle Parameter Dialog. Defaults to True.

Note

If the parameter is not [exported](ViewerHandleTemplate.html#exportParameters), Houdini will mark it as invisible regardless of the `visible` argument setting.

Defines a viewer handle visual parameter.

`bindSetting(param_type, name, label=None, menu_as_button_strip=False, menu_items=None, num_components=1, default_value=None, min_limit=0, max_limit=1, align=False)`

Binds a setting parameter to a viewer handle. A setting is a non-visual parameter typically used
for configuring or setting a viewer handle workflow. They are accessible from the Handle dialog.

A viewer handle should implement the `onParmChangeEvent` handler to react to setting parameter
changes. See [viewer handle event handlers](../python_handles.html#handler) for details.

`align`

Specifies how the parameter is aligned in the `Handle Dialog`. If True, the parameter is
aligned horizontally with the next bound parameter. If False, the parameter is displayed below
the previous one. Defaults to False.

`default_value`

The default value of the parameter. This is the value Houdini uses to initialize the parameter.
The value type should ideally match `param_type` but Houdini will do its best to convert the
type appropriately. Defaults to None.

|  |  |
| --- | --- |
| Parameter type | Value type |
| [hou.parmTemplateType.Button](parmTemplateType.html#Button) | The value is ignored. |
| [hou.parmTemplateType.Menu](parmTemplateType.html#Menu) | Menu item identifier as defined with `menu_items`. |
| [hou.parmTemplateType.Toggle](parmTemplateType.html#Toggle) | Toggle state as a bool or int. |

`name`

The parameter string identifier. The name cannot be empty and must be unique in the handle
template or an exception is raised.

`label`

The parameter label. If sets to `None` (default), the label is set with the parameter name.

`menu_as_button_strip`

If True, the [hou.parmTemplateType.Menu](parmTemplateType.html#Menu) parameter is set to use a button strip widget
to display the menu items. Buttons are displayed with the menu item icons, if any, or with
the menu item labels otherwise. `menu_as_button_strip` defaults to False and is ignored for
other types.

`menu_items`

A list of string tuples for defining the items of a [hou.parmTemplateType.Menu](parmTemplateType.html#Menu)
parameter. `menu_items` is ignored for other parameter types.

The tuple can contain 2 or 3 elements:

- Item 0: the menu item identifier.
- Item 1: the menu item label.
- Item 2: the menu item icon name (optional).

`min_limit`

Describes the minimum value the parameter can be set in the UI dialog. Defaults to 0.
Used with the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`max_limit`

Describes the maximum value the parameter can be set in the UI dialog. Defaults to 1.
Used with the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`num_components`

Specifies the number of components to create for the parameter template. Defaults to 1. Exceptions are raised if the value is invalid.

`num_components` > 1 is supported for the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)
- [hou.parmTemplateType.String](parmTemplateType.html#String)

`param_type`

The type of parameter to bind. The following types are supported:

- [hou.parmTemplateType.Button](parmTemplateType.html#Button)
- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)
- [hou.parmTemplateType.Menu](parmTemplateType.html#Menu)
- [hou.parmTemplateType.Separator](parmTemplateType.html#Separator)
- [hou.parmTemplateType.String](parmTemplateType.html#String)
- [hou.parmTemplateType.Toggle](parmTemplateType.html#Toggle)

An exception is raised for other types.

Binds a setting parameter to a viewer handle.

`bindIcon(icon_name)`

Sets the icon image of this viewer handle.

`icon_name`

The name of the icon. Defaults to `MISC_python`. The icon name can be specified as follows:

- As a single name.
- As a path to the image icon file on disk. There is no convention for where to put icon
  files on disk.

  eg.

  ```
  template.bindIcon("$HOUDINI_USER_PREF_DIR/config/Icons/myicon.pic")
  ```

Sets the icon image of this viewer handle.

`exportParameters(params)`

Exposes specific viewer handle parameters to Houdini. Exported parameters can be used by viewer
states for binding dynamically or statically viewer handles.

`params`

List of parameters defined with [hou.ViewerHandleTemplate.bindParameter](ViewerHandleTemplate.html#bindParameter).

Exposes specific viewer handle parameters to Houdini.

`bindHotkeyDefinitions(definitions)`

Binds a hotkey definitions object to this viewer handle that defines the hotkey commands and contexts implemented by the handle. You can only bind one such definitions object per template.

`definitions`

The [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object to add.

Binds a hotkey definitions object to this viewer handle that defines the hotkey commands and contexts implemented by the handle.

|  |  |
| --- | --- |
| See also | - [hou.ViewerHandleContext](ViewerHandleContext.html) - [hou.ViewerHandleDragger](ViewerHandleDragger.html) |

---

# hou.ViewerState

_Kind: unknown_



[hou](index.html)

# hou.ViewerState class

Describes an interactive state for a viewer pane.

Viewer panes such as a Scene Viewer or Compositor Viewer can enter specific
“states”. A state controls the available handles, mouse interactions, and in
some cases node creation or deletion based on user interaction with the
viewer pane. This class does not represent a running state in a viewer, but
instead describes a state that can be entered with methods such as
[hou.SceneViewer.setCurrentState](SceneViewer.html#setCurrentState) or
[hou.CompositorViewer.setCurrentState](CompositorViewer.html#setCurrentState).

Each node type that can be displayed in a viewer pane will have an associated
viewer state (though not all viewer states need to be associated with a node
type). This node type specific viewer state is used to create new instances or
edit existing instances of the node type in a viewer pane.

The list of viewer states associated with a given node type category is
returned from the [hou.NodeTypeCategory.viewerStates](NodeTypeCategory.html#viewerStates) method.

## Methods 

`categories()` → `tuple` of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Return the node type category for the nodes that are associated with this
state.

Return the node type category for the nodes that are associated with this
state.

`description()` → string

Return the brief name of the state that appears in the upper left corner
of the viewer pane when this state is active.

Return the brief name of the state that appears in the upper left corner
of the viewer pane when this state is active.

`icon()` → string

Return the icon for the state that appears in the upper left corner
of the viewer pane when this state is active.

Return the icon for the state that appears in the upper left corner
of the viewer pane when this state is active.

`isHidden()` → `bool`

Returns whether this state is “hidden”. A hidden state has no shelf
tool and is not available on the Tab menu.

Returns whether this state is hidden.

`name()` → string

Return the internal name of this state, which is the string that must be
passed to the `setCurrentState()` method of the viewer pane to enter this
state.

Return the internal name of this state, which is the string that must be
passed to the setCurrentState() method of the viewer pane to enter this
state.

`nodeType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or `None`

Return the node type associated with this state. May return None if this
state is not associated with a particular node type, such as the SOP or
Object View states which are used for panning and tumbling in a scene
viewer pane.

Return the node type associated with this state.

`hotkey()` → string

Return the hotkey associated with this state.

Return the hotkey associated with this state.

`parmTemplates()` → [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.")

Return the parameter templates associated with this state.

Return the parameter templates associated with this state.

---

# hou.ViewerStateContext

_Kind: unknown_



[hou](index.html)

# hou.ViewerStateContext class

Represents the execution context of a [Python viewer state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.").

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - - [Methods from [hou.GadgetContext](GadgetContext.html)](#methods-from-hou-gadgetcontext) |
| Inheritance | - [hou.GadgetContext](GadgetContext.html)  - **hou.ViewerStateContext** |

## Overview 

A `hou.ViewerStateContext` holds the contextual information related to the running viewer state such as
the [gadget drawable](GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") bindings.

## 

## Methods from [hou.GadgetContext](GadgetContext.html) 

`gadget()` → `string`

Returns the name of the active gadget drawable. A gadget is active when it is picked or when the
mouse moves over the gadget geometry (located).

Returns the name of the active gadget drawable.

`gadgetLabel()` → `string`

The active gadget label name.

The active gadget label name.

`component1()` → `int`

A component id of the active gadget geometry. The id refers to either a polygon, a polygon vertex
or the start point of a line geometry. Returns -1 if no gadget is active.

A component id of the active gadget geometry.

`component2()` → `int`

A component id of the active gadget geometry. The returned id typically identifies the end point
of a line geometry. Returns -1 if no line geometry is picked or located or no gadget is active.

A component id of the active gadget geometry.

`isDrawing()` → `bool`

Returns True if the handle is in a drawing state which means no gadget is being picked or located.

Returns True if the handle is in a drawing state which means no gadget is being picked or located.

`isPicking()` → `bool`

Returns True if any gadget is being picked.

Returns True if any gadget is being picked.

`isLocating()` → `bool`

Returns True if any gadget is being located.

Returns True if any gadget is being located.

`isLocated(gadget_name)` → `bool`

Returns True if a given gadget is located.

`gadget_name`

Name of the gadget to test.

Returns True if a given gadget is located.

`isPicked(gadget_name)` → `bool`

Returns True if a given gadget is picked.

`gadget_name`

Name of the gadget to test.

Returns True if a given gadget is picked.

|  |  |
| --- | --- |
| See also | - [hou.ViewerStateTemplate.bindGadget](ViewerStateTemplate.html#bindGadget) - [hou.ViewerHandleContext](ViewerHandleContext.html) |

---

# hou.ViewerStateDragger

_Kind: unknown_



[hou](index.html)

# hou.ViewerStateDragger class

Represents a dragger usable with [Python viewer states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.").

|  |  |
| --- | --- |
| Inheritance | - [hou.ViewerDragger](ViewerDragger.html)  - **hou.ViewerStateDragger** |

## Methods 

`__init__(name, xform=hou.Matrix4(1.0), inv_xform=hou.Matrix4(1.0))`

Creates a python state dragger object. The dragger can be set with transforms to correctly deal
with coordinate space changes. See [hou.ViewerDragger](ViewerDragger.html "A mechanism to support interactive dragging operations.") for more details on viewer draggers.

`name`

A name to identify the dragger.

`xform`

An optional transform used by the dragger to convert local coordinates to world space. Defaults to identity matrix.

`inv_xform`

An optional inverse transform used by the dragger to convert world coordinates to local space. Defaults to identity matrix.

Creates a python state dragger object.

`setTransform(xform)`

Sets the transform matrix for this dragger.

`xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix.

Sets the transform matrix for this dragger.

`transform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the transform matrix of the dragger.

Returns the transform matrix of the dragger.

`setInverseTransform(inv_xform)`

Sets the inverse transform matrix for this dragger.

`inv_xform`

A [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.") transformation matrix.

Sets the inverse transform matrix for this dragger.

`inverseTransform()`: → [hou.Matrix4](Matrix4.html "A 4×4 matrix of floating point values.")

Returns the inverse transform matrix of the dragger.

Returns the inverse transform matrix of the dragger.

## Methods from [hou.ViewerDragger](ViewerDragger.html) 

`startDrag(ui_event, start_pos)`

Enables the dragger for moving the mouse anywhere in the viewport from a specific position.

`NOTE`

When invoking `startDrag` from [onMouseIndirectEvent](../python_handles.html#init) with ![](../../icons/KEYS/MMB.svg "MMB"), the dragger computes the
handle position relative to the world-space position under the mouse.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is typically the object
Houdini passes to a python handle or python state’s `onMouseEvent`.

`start_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object describing the start position of the drag operation. For instance,
this could be a python handle pivot.

Enables the dragger for moving the mouse anywhere in the viewport from a specific position.

`startDragAcrossFloor(ui_event, start_pos, mouse_offset)`

This method enables the dragger to move the mouse along the construction plane or the viewport
reference plane grid.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini
passes to the python handle `onMouseEvent` handler.

`start_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object describing the start position of the drag operation.

This method enables the dragger to move the mouse along the construction plane or the viewport
reference plane grid.

`startDragAlongLine(ui_event, line_origin, line_dir)`

Configures the dragger to move the mouse along a line defined with a start point and a direction
vector. When the line is picked and the mouse is moving, the dragger will constrain the mouse
movement in the direction of the line.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini passes
to the python handle `onMouseEvent` handler.

`line_origin`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the start position of the line.

`line_dir`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the direction the line is pointing.

Configures the dragger to move the mouse along a line defined with a start point and a direction
vector.

`startDragAlongPlane(ui_event, plane_point, plane_normal)`

Configures the dragger to move the mouse along a plane defined with an origin point and a normal
vector. When the `LMB` is down and the mouse is moving, the dragger will constrain the mouse
position to the plane.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini passes
to the python handle `onMouseEvent` handler.

`plane_point`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object defining a point on the plane.

`plane_normal`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object to define the plane normal.

Configures the dragger to move the mouse along a plane defined with an origin point and a normal
vector.

`startDragRotate(ui_event, center_pos, radius, rotate_axis, orient)`

Configures the dragger to drag a “ring” around an axis.

`ui_event`

A [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.") object holding UI event information. This is the object Houdini
passes to the python handle `onMouseEvent` handler.

`center_pos`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") object representing the center of the rotation.

`radius`

The radius of the rotation ring.

`rotate_axis`

A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.") vector representing the axis of rotation. This is typically a normalized
vector used as the rotation plane normal.

`orient`

A [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") object representing the orientation matrix of the axis.

Configures the dragger to drag a ring around an axis.

`drag(ui_event)` → `(dictionary)`

Performs a drag operation based on the `start` method previously called. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the dragger was not initialized with a `start` method.

Call this method when the mouse is being dragged. All dragger operations are done in world space
and can perform snapping (except for `rotation`) if the ![](../../icons/TOOLS/snap.svg) dialog has the option enabled.

The method returns a dictionary containing the resulting values for these operations: [XYZ Drag](ViewerDragger.html#startDrag),
[Drag Across Floor](ViewerDragger.html#startDragAcrossFloor), [Drag Along Line](ViewerDragger.html#startDragAlongLine),
[Drag Along Plane](ViewerDragger.html#startDragAlongPlane):

| Value | Description |
| --- | --- |
| `delta_position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the delta mouse position related to the drag start position. |
| `position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the absolute mouse position in world coordinates. |

This dictionary is returned for the [Drag Rotate](ViewerDragger.html#startDragRotate) operation:

| Value | Description |
| --- | --- |
| `delta_angle` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the delta angle in radians related to the rotation start position. |
| `angle` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the total angle in radians related to the rotation start position. |
| `rotate_position` | A [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical operations.") vector representing the rotation ring absolute position related to the rotation start position. |
| `delta_rotate_matrix` | A [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values.") matrix representing the delta rotation matrix related to the `orient` matrix. |

Performs a drag operation based on the start method previously called.

`endDrag()`

Ends the current drag operation by releasing any drag cache and other settings performed by the dragger.

Ends the current drag operation by releasing any drag cache and other settings performed by the dragger.

`valid()` → bool

Returns True if the dragger is ready to use or False otherwise. One of the dragger `start` methods
must be called first to make a dragger usable.

Returns True if the dragger is ready to use or False otherwise.

`name()` → str

Returns the name of the dragger.

Returns the name of the dragger.

`position()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the absolute mouse position of the current drag operation. The returned value is relevant for these operations:
[XYZ Drag](ViewerDragger.html#startDrag), [Drag Across Floor](ViewerDragger.html#startDragAcrossFloor),
[Drag Along Line](ViewerDragger.html#startDragAlongLine), [Drag Along Plane](ViewerDragger.html#startDragAlongPlane).

Returns the absolute mouse position of the current drag operation.

`startPosition()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start position used for configuring the current drag operation. For the [Drag Rotate](ViewerDragger.html#startDragRotate)
operation, the returned value refers to the center of rotation.

Returns the start position used for configuring the current drag operation.

`startDirection()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start direction used for configuring the current drag operation.

For the [Drag Rotate](ViewerDragger.html#startDragRotate) operation, the returned value
refers to the direction vector “pointing ray” corresponding to the [hou.ViewerEvent](ViewerEvent.html "Represents a user interface event specific to viewers.")'s mouse
coordinates in screen space.

Returns the start direction used for configuring the current drag operation.

`startRotatePosition()` → [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations.")

Returns the start position on the rotation ring for the [Drag Rotate](ViewerDragger.html#startDragRotate) operation.

Returns the start position on the rotation ring for the Drag Rotate operation.

`viewport()` → [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.")

Returns the current viewport.

Returns the current viewport.

`enableModifierKeys(enable)`

Set whether this dragger uses modifier keys to change the dragging behavior. When enabled, the `Ctrl+Shift` modifier key combo will restrict the XYZ drag to 45 degree axes in screen space, and if a construction plane is active, the `Shift` modifier key is used to change the distance from the dragger to the contruction plane.

Set whether this dragger uses modifier keys to change the dragging behavior.

|  |  |
| --- | --- |
| See also | - [hou.ViewerStateContext](ViewerStateContext.html) - [hou.ViewerHandleDragger](ViewerHandleDragger.html) |

---

# hou.ViewerStateMenu

_Kind: unknown_



[hou](index.html)

# hou.ViewerStateMenu class

Builds a context menu for a viewer state.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Methods](#methods) |

## Overview 

The `ViewerStateMenu` class lets you build a context menu for a [viewer state](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer."). This class is also represents sub-menus of the top-level context menu.

Currently you can add the following items to the menu

- Toggle (checkbox) item: represents a setting you can turn on or off
- Radio strip: represents a choice of several mutually exclusive items.
- Action item: represents an action to preform. You implement the action in the state’s [onMenuAction](../state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.") method.
- Separator item: creates a visual separation between groups of items in the menu.

Hotkeys, registered using a [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object, can be added to toggle, action and radio strip menu items.

See [setting up viewer state context menus](../state_menus.html "How to set up your state’s context menu and respond to user interaction with the menu.") for more information.

The following example shows how to implement and bind a menu to a `sop` viewer state.

```
from __future__ import print_function
import hou

class ExampleState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    # the menu callback
    def onMenuAction(self, kwargs):
        action = kwargs["menu_item"]
        if action == 'toggle1':
            print("Set toggle 1 to", kwargs["toggle1"])

        elif action == 'toggle2':
            print("Set toggle 2 to", kwargs["toggle2"])

        elif action == 'action':
            print("Chose action 1")

        elif action == 'radio_strip':
            print("Set the radio strip to", kwargs["radio_strip"])

        elif action == 'submenu_toggle1':
            print("Set the submenu toggle to", kwargs["submenu_toggle1"])

def createViewerStateTemplate(state_type, state_label):     
    template = hou.ViewerStateTemplate(
        state_type, state_label, hou.sopNodeTypeCategory()
    )
    template.bindFactory(ExampleState)

    # add some hotkey definitions
    hotkey_definitions = hou.PluginHotkeyDefinitions()

    example_context = "h.pane.gview.state.sop.example"
    hotkey_definitions.addContext(example_context, "Example Operation", "These keys apply to the Example operations")
    example_category = "h.pane.gview.state.sop.example"
    hotkey_definitions.addCommandCategory(example_category, "Example Operation", "These commands apply to the Example operations")

    h1 = example_category + 'h1'
    hotkey_definitions.addCommand(h1, 'example 1', 'example 1')
    hotkey_definitions.addDefaultBinding(example_context, h1, ['1'])

    h2 = example_category + 'h2'
    hotkey_definitions.addCommand(h2, 'example 2', 'example 2')
    hotkey_definition.addDefaultBinding(example_context, h2, ['2'])

    h3 = example_category + 'h3'
    hotkey_definitions.addCommand(h3, 'example 3', 'example 3')
    hotkey_definitions.addDefaultBinding(example_context, h3, ['3'])

    h4 = example_category + 'h3'
    hotkey_definitions.addCommand(h4, 'example 4', 'example 4')
    hotkey_definitions.addDefaultBinding(example_context, h4, ['4'])

    # define the state popupmenu
    m = hou.ViewerStateMenu('menu', 'Example')

    m.addSeparator()
    m.addToggleItem( 'toggle1', 'Toggle1', True, hotkey=h1 )
    m.addToggleItem( 'toggle2', 'Toggle2', False )
    m.addSeparator()
    m.addActionItem( 'action', 'Action1', hotkey=h2 )
    m.addSeparator()
    m.addRadioStrip( 'radio_strip', 'Radio', "radio_item1" )
    m.addRadioStripItem( 'radio_strip', 'radio_item1', 'Radio1', hotkey=h3 )
    m.addRadioStripItem( 'radio_strip', 'radio_item2', 'Radio2', hotkey=h4 )
    m.addSeparator()
    subm = hou.ViewerStateMenu('submenu', 'More Example...')
    subm.addToggleItem( 'submenu_toggle1', 'Sub toggle1', True )
    m.addMenu( subm )
    m.addSeparator()

    # attach popupmenu to state
    template.bindMenu(m)

    # attach the hotkey definitions to state
    template.bindHotkeyDefinitions(hotkey_definitions)

    return t
```

## Methods 

`__init__(id, label)`

Creates a [hou.ViewerStateMenu](ViewerStateMenu.html "Builds a context menu for a viewer state.") object.

`id`

A unique string ID for the menu. This is not currently used for the top level state context menu.

`label`

The menu name as it will appear in the interface. This is not currently used for the top level state context menu.

```
# The ID and label for the top menu are not used, but you should give
# them meaningful values anyway
menu = hou.ViewerStateMenu("menu", "State Menu")
```

Creates a hou.ViewerStateMenu object.

`addActionItem(id, label, hotkey='')`

Adds an action item to this menu.

`id`

A unique name to identify the menu item. When this item is chosen by the user, this ID will be passed to the `onMenuAction` method in the arguments dictionary as `kwargs["menu_item"]`.

`label`

Menu item label displayed in the menu.

`hotkey`

An optional hotkey ID string to associate with this menu item. You can use [hou.hotkeys.addCommand](hotkeys.html#addCommand) to create a custom hotkey.

```
menu = hou.ViewerStateMenu("menu", "State Menu")
menu.addActionItem("delete", "Delete")
```

Adds an action item to this menu.

`addToggleItem(id, label, default, hotkey='' )`

Adds a toggle menu item to this menu.

`id`

A unique string ID for this item.

`label`

The menu item text as it will appear in the menu.

`default`

Whether the item is on or off by default when the menu is created.

`hotkey`

An optional hotkey ID string to associate with this menu item. You can use [hou.hotkeys.addCommand](hotkeys.html#addCommand) to create a custom hotkey.

```
menu = hou.ViewerStateMenu("menu", "State Menu")
menu.addToggleItem("show_points", "Show Points", True)
menu.addToggleItem("show_point_nums", "Show Point Numbers", False
```

Adds a toggle menu item to this menu.

`addSeparator()`

Adds a separator menu item.

```
menu = hou.ViewerStateMenu("menu", "State Menu")
menu.addActionItem("delete", "Delete")
menu.addSeparator()
menu.addToggleItem("show_points", "Show Points", True)
menu.addToggleItem("show_point_nums", "Show Point Numbers", False)
```

Adds a separator menu item.

`addRadioStrip(id, label, default)`

Prepares the menu to accept a group of mutually exclusive “radio button” items.

`id`

A unique string ID for the strip. All menu items added to the group with `addRadioStripItem()` will have this string as their first argument.

`label`

A title displayed above the group in the menu.

`default`

A radio item id as specified with [hou.ViewerStateMenu.addRadioStripItem](ViewerStateMenu.html#addRadioStripItem) representing the default choice when the menu is created.

```
menu = hou.ViewerStateMenu("menu", "State Menu")
menu.addRadioStrip("deform_type", "Deformation", "bend")
menu.addRadioStripItem("deform_type", "bend", "Bend")
menu.addRadioStripItem("deform_type", "squash", "Squash")
```

Prepares the menu to accept a group of mutually exclusive radio button items.

`addRadioStripItem(strip_id, id, label, hotkey='')`

Adds an menu item to a radio strip menu.

`strip_id`

The string ID of the radio strip (created with `addRadioStrip()`). All items that share the same `strip_id` are mutually exclusive.

`id`

A unique string ID for this item.

`label`

The menu item text as it will appear in the menu.

`hotkey`

An optional hotkey ID string to associate with this menu item. You can use [hou.hotkeys.addCommand](hotkeys.html#addCommand) to create a custom hotkey.

```
menu = hou.ViewerStateMenu("menu", "State Menu")
menu.addRadioStrip("deform_type", "Deformation", "bend")
menu.addRadioStripItem("deform_type", "bend", "Bend")
menu.addRadioStripItem("deform_type", "squash", "Squash")
```

Adds an menu item to a radio strip menu.

`addMenu(submenu)`

Adds a `ViewerStateMenu` object as a submenu.

```
menu = hou.ViewerStateMenu("menu", "State Menu")
menu.addActionItem("delete", "Delete")
menu.addSeparator()
submenu = hou.ViwerStateMenu("options", "Options")
submenu.addToggleItem("show_points", "Show Points", True)
submenu.addToggleItem("show_point_nums", "Show Point Numbers", False)
menu.addMenu(submenu)
```

Adds a ViewerStateMenu object as a submenu.

---

# hou.ViewerStateTemplate

_Kind: unknown_



[hou](index.html)

# hou.ViewerStateTemplate class

Contains attributes describing a custom viewer state (tool).

Viewer states control interaction in the viewport. For example, the ![](../../icons/TOOLS/rotate.svg) Rotate tool is a view state. The ![](../../icons/TOOLS/handles.svg) Handles tool allows access to the state associated with the current node. Houdini lets you [create](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") and [register](ui.html#registerViewerState) your own custom view states in Python.

This object describes a custom state, including its implementation class and bindings (e.g. menus, handles, hotkeys, selectors, etc…). You supply an instance of this object when registering a custom state, and Houdini uses
it to create concrete instances of the state.

```
import hou

# Create a class implementing the state callbacks
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

# Create a template to describe the state and its bindings
template = hou.ViewerStateTemplate(
    "mystate", "My Custom State",
    hou.sopNodeTypeCategory()
)
template.bindFactory(MyState)
template.bindHandleStatic(
    "rotate", "rot",
    [("rx", "x"), ("ry", "y"), ("rz", "z")]
)

# Register the template with Houdini
hou.ui.registerViewerState(my_template)
```

For information on how to create your own custom view states, see [Python states](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.").

## Methods 

`__init__(state_name, state_label, node_type_category, contexts=None)`

Creates a new instance of `ViewerStateTemplate` representing a unique custom state type.

`ViewerStateTemplate` is identified by a name and a category type. The name is the custom type of the
state. The category specifies the context-level that Houdini uses to run the state. If you want your state to run across
multiple context-levels, additional contexts can be added with the `contexts` parameter. Therefore, when the state is
active and the user switches to a new context, Houdini will reuse the current state instance, provided the new context
matches one of the state contexts.

This example demonstrates how to register an `OBJ` state which can run in the `SOP` and `CHOP` contexts as well:

```
import hou

# Create a class implementing the state callbacks
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

# Create a template to describe the state and its bindings
state_name = "mystate"
state_label = "My Custom State"
node_type_category = hou.objNodeTypeCategory()
extra_contexts = [hou.sopNodeTypeCategory(), hou.chopNodeTypeCategory()]
template = hou.ViewerStateTemplate(
    state_name, state_label, node_type_category, contexts=extra_contexts )
template.bindFactory(MyState)

# Register the template with Houdini
hou.ui.registerViewerState(my_template)
```

`state_name`

A unique string to identify the viewer state.

`state_label`

A human-readable name for the state, for display in the user interface.

`node_type_category`

An instance of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs)."). For SOPs use the result of:

```
hou.sopNodeTypeCategory()
```

For OBJ states use:

```
hou.objNodeTypeCategory()
```

For LOP states use:

```
hou.lopNodeTypeCategory()
```

For DOP states use:

```
hou.dopNodeTypeCategory()
```

`contexts`

A list of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") objects to specify additional context-levels for the state.

Choose any of the following types to add to `contexts`:

- [hou.chopNodeTypeCategory()](chopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini channel (chop)
  nodes.")
- [hou.copNodeTypeCategory()](copNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini composite (cop)
  nodes.")
- [hou.cop2NodeTypeCategory()](cop2NodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini composite (cop2)
  nodes.")
- [hou.dopNodeTypeCategory()](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
  nodes.")
- [hou.objNodeTypeCategory()](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
  example, if /obj/model is an object then
  hou.node(/obj/model).type().category() is
  hou.objectNodeTypeCategory().")
- [hou.sopNodeTypeCategory()](sopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini geometry (sop)
  nodes.")
- [hou.topNodeTypeCategory()](topNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini task (top) nodes.")

**Note:** An exception will be thrown if unsupported types are used.
**Note:** [hou.lopNodeTypeCategory()](lopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini lighting (lop) nodes.") doesn’t support extra contexts and cannot be used as such.

Creates a new instance of ViewerStateTemplate representing a unique custom state type.

`typeName()` → `str`

Returns a unique string used to identify the viewer state.

Returns a unique string used to identify the viewer state.

`categoryName()` → `str`

Returns the name of the node type category of the state which you can use for creating the proper [category object](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).").

Returns the name of the node type category of the state which you can use for creating the proper category object.

`contexts()` → `list` of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Returns the list of [contexts](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") in which the state can be used.

Returns the list of contexts in which the state can be used.

`bindFactory(callable)`

Takes a callable object (such as a class or function) that returns an [implementation of the state interface](../ptyhon_states.html#impl).
Usually this will be a class (a Python class is a callable object which returns an instance of the class). The callable should accept
two arguments: a string containing the name of the state, and a [hou.SceneViewer](SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") object representing the current viewer.

```
class MyState(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer

    def onMouseEvent(sefl, kwargs):
        ui_event = kwargs["ui_event"]

def createViewerTemplate(*args):
    template = hou.ViewerStateTemplate("mystate", "My State", hou.sopNodeTypeCategory())
    template.bindFactory(MyState)
    return template
```

Takes a callable object (such as a class or function) that returns an implementation of the state interface.

`bindHandle(handle_type, name, settings=None, cache_previous_parms=False, handle_parms=None)`

Dynamically binds a handle to the state (see also [bindHandleStatic()](ViewerStateTemplate.html#bindHandleStatic) and [hou.SceneViewer.bindViewerHandle](SceneViewer.html#bindViewerHandle)). While a static binding binds a handle to a parameter *unconditionally* ahead of time, this method gives you more flexibility, allowing you to choose in a callback function at runtime what parameter to bind to, or to bind to multiple parameters.

If you do know ahead of time that you need to bind a certain handle to a certain parameter (which is usually the case), use `bindHandleStatic()` instead since it is more straightforward.

The following binds a `vector` handle and enables only the rotation vector (`vx`) and the `twist` parms. The rest of the handle parms will be disabled along with their UI controls.

```
t = hou.ViewerStateTemplate('my_state', 'my_state_label', hou.sopNodeTypeCategory())
t.bindHandle( 'vector', 'Vector', handle_parms=["vx","vy","vz","twist"] )
```

This will bind a HUD slider with specific settings for the value and lock limits.

```
t = hou.ViewerStateTemplate('my_state', 'my_state_label', hou.sopNodeTypeCategory())
t.bindHandle( 'hudslider', 'Modifier', cache_previous_parms=True, 
    settings="hudrangelow(0) hudrangehigh(5) hudlocklow(0) hudlockhigh(5)" )
```

`handle_type`

A string naming the type of handle. See [State handle types](../state_handles.html#handle-types) for a list of handle types to choose from.

`name`

A string to use to identify the handle. Each binding’s name must be unique *within this state*. Trying to bind the same name more than once will raise an exception.

`settings`

A string containing specific [settings](../state_handles.html#handle_settings) of the handle. Multiple settings must be space separated.

`cache_previous_parms`

If True, the handle retains a record of previous values. This can be useful if you want your code to calculate deltas as the user moves the handle, for example to know how fast the user is dragging the handle.

`handle_parms`

An array of handle parm names to specify the parms to enable, only the parms contained in the array will be available to the python state callbacks.
All handle parms are enabled when `handle_parms` is empty (default).

Dynamically binds a handle to the state (see also bindHandleStatic() and hou.SceneViewer.bindViewerHandle).

`bindHandleStatic(handle_type, name, bindings, settings=None)`

Binds a handle to the node parameters driven by the viewer state. Dragging the handle will automatically update the bound parameter(s). See also [bindHandle()](ViewerStateTemplate.html#bindHandle) and [hou.SceneViewer.bindViewerHandleStatic](SceneViewer.html#bindViewerHandleStatic).

```
t = hou.ViewerStateTemplate('my_state', 'my_state_label', hou.sopNodeTypeCategory())
...
t.bindHandleStatic( 'vector', 'Up Direction', 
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
```

`handle_type`

A string naming the type of handle.

`name`

A unique string to use to identify the handle. Each binding’s name must be unique *within this state*. Trying to bind the same name more than once will raise an exception.

`bindings`

A list of `("node_parm_name", "handle_parm_name")` tuples. This binds the parts of the handle to individual parameters on the node.

`settings`

A string containing specific [settings](../state_handles.html#handle_settings) of a handle. Multiple settings must be space separated.

Binds a handle to the node parameters driven by the viewer state.

`bindGeometrySelector(prompt, allow_drag=False, quick_select=True, auto_start=True, toolbox=True, use_existing_selection=True, consume_selection=True, secure_selection=hou.secureSelectionOption.Obey, initial_selection="", initial_selection_type=hou.geometryType.Primitives, ordered=False, geometry_types=[], primitive_types=[], allow_other_sops=False, hotkey="", name="")`

Binds a geometry selector to a [SOP](sopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini geometry (sop)
nodes.") viewer state. This selector is used for selecting geometry elements when the underlying viewer state is active.
This selector can only be used in a scene viewer, exception is thrown otherwise at registration ([hou.ui.registerViewerStateTemplate](ui.html#registerViewerStateTemplate)).

Multiple geometry selectors can be bound to a viewer state. However, other selector types cannot be mixed, exception is thrown otherwise.

The viewer state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection as a [hou.GeometrySelection](GeometrySelection.html "Represents a component selection performed by the user in a viewport.") stored in the `selection` entry of the input
`kwargs` dictionary. The return value can be `True` to stop the selection tool or `False` to keep it running. Pressing `Enter` also terminates the selector.

`allow_drag`

Determines whether selecting a component with a single mouse click completes the selection. This is typically used to prevent a multiple component selection. Defaults to False.

`allow_other_sops`

Allow selecting components on geometry from other geometry nodes visible in the viewport. Defaults to `False`.

`auto_start`

If `True` (the default), starts the selector when the viewer state is activated. If `False`, you must specify a `hotkey` argument that activates the selector.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`consume_selection`

If True (default), clears the current selection when the selector is deactivated.

`geometry_types`

An array of [hou.geometryType](geometryType.html "Enumeration of geometry component types.") values representing the component types the user can select. The default is an empty list, the selector follows the Geometry Select Mode.

`hotkey`

An optional hotkey which acts as a switch for starting or stopping the selector. The default is an empty string.

`initial_selection`

When `use_existing_selection` is `False`, this is a string of [component group syntax](../../model/groups.html#manual) representing what to set the selection to when the state is activated. The default is no selection.

`initial_selection_type`

A [hou.geometryType](geometryType.html "Enumeration of geometry component types.") value, representing the type of components specified by the `initial_selection` argument. The default is None, the selector follows the Geometry Select Mode.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`ordered`

If this is `True`, Houdini returns the components in the selection in the order the user selected them. The default is `False`, meaning the order of the components you get is unrelated to the order they were selected.

Only set this to `True` if for some reason you need to distinguish, for example, the first primitive the user clicked, or the last, or that kind of thing.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

`primitive_types`

A list of [hou.primType](primType.html "Enumeration of primitive types.") values representing the primitive types the user can select. An empty list (default) allows selecting all types.

`quick_select`

If this is `True`, the state’s selection event is called whenever the selection changes. If this is `False`, Houdini waits for the user to finish selection by pressing `Enter` before it notifies the state about the new selection.

`secure_selection`

This option is used to configure the selector for secure selection. By default, the selector always obey the current viewer’s secure selection setting.
For more details see [Secure selection support](../state_selectors.html#secure_selection) and [hou.secureSelectionOption](secureSelectionOption.html "Enumeration of the secure selection options used by viewer state selectors.").

`use_existing_selection`

If this is `True`, and a component selection exists when the user activates the state, Houdini will call `onSelection` with that selection. If this is `False`, Houdini will clear any existing selection and ask for a new selection.

Binds a geometry selector to a SOP viewer state.

`bindObjectSelector(prompt, quick_select=True, auto_start=True, toolbox=True, use_existing_selection=True, allow_multisel=True, secure_selection=hou.secureSelectionOption.Obey, allowed_types=('*',), hotkey="", name="")`

Binds an object selector to a [OBJ](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(/obj/model).type().category() is
hou.objectNodeTypeCategory().") viewer state. This selector is used for selecting objects when the underlying viewer state is active. This selector can only be used in a
scene viewer, exception is thrown otherwise at registration ([hou.ui.registerViewerStateTemplate](ui.html#registerViewerStateTemplate)).

Multiple object selectors can be bound to a viewer state. However, other selector types cannot be mixed with [OBJ](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(/obj/model).type().category() is
hou.objectNodeTypeCategory().") selectors, exception is thrown otherwise.

The viewer state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection as a list of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") objects stored in
the `selection` entry of the input `kwargs` dictionary. The return value can be `True` to stop the selection tool or `False` to keep it running. Pressing `Enter` also terminates the selector.

`allowed_types`

A list of strings to specify one or multiple object types the user can select. For instance, add `geo` to `allowed_types` to select geometry objects only. Patterns such as `*` can be used to select any objects or more restrictive patterns
such as `*cam*` for selecting any camera objects. All available object types can be obtained with [hou.objNodeTypeCategory.nodeTypes](objNodeTypeCategory.html#nodeTypes). Defaults to `*`.

`auto_start`

If `True` (the default), start the selector when the viewer state is activated. If `False`, you must specify a `hotkey` argument that activates the selector.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`hotkey`

An optional hotkey which acts as a switch for starting or stopping the selector. The default is `None`.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

`quick_select`

If this is `True`, the state’s selection event is called whenever the selection changes. If this is `False`, Houdini waits for the user to finish selection by pressing `Enter` before it notifies the state about the new selection. Defaults to `True`.

`secure_selection`

This option is used to configure the selector for secure selection. By default, the selector always obey the current viewer’s secure selection setting.
For more details see [Secure selection support](../state_selectors.html#secure_selection) and [hou.secureSelectionOption](secureSelectionOption.html "Enumeration of the secure selection options used by viewer state selectors.").

`use_existing_selection`

If this is `True`, and a component selection exists when the user activates the state, Houdini will call `onSelection` with that selection. If this is `False`, Houdini will clear any existing selection and ask for a new selection. Defaults to `True`.

Binds an object selector to a OBJ viewer state.

`bindSceneGraphSelector(prompt, allow_drag=True, quick_select=True, auto_start=True, toolbox=True, use_existing_selection=True, secure_selection=hou.secureSelectionOption.Obey, consume_selection=False, allow_multisel=True, prior_selection_paths=None, prim_mask=None, path_prefix_mask=None, prim_kind=None, hotkey="", name="")`

Binds a scene graph selector to a [SOP](sopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini geometry (sop)
nodes.") viewer state. This selector is used for selecting scene graph elements when the underlying viewer state is active.
This selector can only be bound used in a scene graph viewer, exception is thrown otherwise at registration ([hou.ui.registerViewerStateTemplate](ui.html#registerViewerStateTemplate)).

Multiple scene graph selectors can be bound to a viewer state. However, other selector types cannot be mixed with scene graph selectors, exception is thrown otherwise.

The viewer state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection as a list of element
paths stored in the `selection` entry of the input `kwargs` dictionary. The return value can be `True` to keep running the selection tool or `False` to stop it. Pressing `Enter` also terminates the selector.

`allow_drag`

Allows the selection to be completed with a single mouse click. Defaults to True.

`allow_multisel`

Allows the tool to select multiple elements. Defaults to True.

`auto_start`

Start the selector when the viewer state is activated. True by default.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`consume_selection`

If True, clears the current selection when the selector is deactivated. Defaults to `False`.

`hotkey`

An optional hotkey which acts as a toggle switch for starting or stopping the selector. No hotkey by default.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`path_prefix_mask`

Filter out selectable elements by a name prefix. Empty by default.

`prim_kind`

Primitive kind to highlight. Empty by default.

`prim_mask`

Filter mask for the selection ([hou.scenePrimMask](scenePrimMask.html "Scene Graph Selection Mask")). Defaults to [hou.scenePrimMask.ViewerSetting](scenePrimMask.html#ViewerSetting)

`prior_selection_paths`

Array of element paths to pre-select.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

`quick_select`

Configure the selector to use quick selections. When True the selection callback is called automatically for each selection, if False the user must hit 'enter' to complete the selection. Defaults to True.

`secure_selection`

This option is used to configure the selector for secure selection. By default, the selector always obey the current viewer’s secure selection setting.
For more details see [Secure selection support](../state_selectors.html#secure_selection) and [hou.secureSelectionOption](secureSelectionOption.html "Enumeration of the secure selection options used by viewer state selectors.").

`use_existing_selection`

If True, the selector uses the existing selection. Defaults to True.

Binds a scene graph selector to a SOP viewer state.

`bindDynamicsSelector(prompt, allow_objects=True, allow_modifiers=False, quick_select=True, auto_start=True, toolbox=True, use_existing_selection=True, secure_selection=hou.secureSelectionOption.Obey, allow_multisel=True, hotkey="", name="")`

Binds a dynamics selector to a [DOP](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.") viewer state. This selector is used for selecting dynamics objects and modifiers when the underlying viewer state is active.
This selector can only be used in a scene viewer, exception is thrown otherwise at registration ([hou.ui.registerViewerStateTemplate](ui.html#registerViewerStateTemplate)).

Multiple dynamics, point and polygon selectors can be bound to a viewer state. However, other selector types cannot be mixed with [DOP](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.") selectors, exception is thrown otherwise.

The viewer state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection as a list of [hou.DopData](DopData.html "A piece of data stored inside a DOP network’s simulation.") objects stored in the `selection` entry of the input
`kwargs` dictionary. The return value can be `True` to stop the selection tool or `False` to keep it running. Pressing `Enter` also terminates the selector.

`allow_modifiers`

Allows the tool to select simulation modifiers. Exception is thrown if `allow_modifiers` and `allow_objects` are both set to False. Default to False.

`allow_multisel`

Allows the tool to select multiple elements. Defaults to True.

`allow_objects`

Allows object selection. Exception is thrown if `allow_modifiers` and `allow_objects` are both set to False. Defaults to True.

`auto_start`

If `True` (the default), start the selector when the viewer state is activated. If `False`, you must specify a `hotkey` argument that activates the selector.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`hotkey`

An optional hotkey which acts as a switch for starting or stopping the selector. The default is `None`.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

`quick_select`

If this is `True`, the state’s selection event is called whenever the selection changes. If this is `False`, Houdini waits for the user to finish selection by pressing `Enter` before it notifies the state about the new selection.

`secure_selection`

This option is used to configure the selector for secure selection. By default, the selector always obey the current viewer’s secure selection setting.
For more details see [Secure selection support](../state_selectors.html#secure_selection) and [hou.secureSelectionOption](secureSelectionOption.html "Enumeration of the secure selection options used by viewer state selectors.").

`use_existing_selection`

If this is `True`, and a component selection exists when the user activates the state, Houdini will call `onSelection` with that selection. If this is `False`, Houdini will clear any existing selection and ask for a new selection.

Binds a dynamics selector to a DOP viewer state.

`bindDynamicsPointSelector(prompt, allow_objects=True, allow_modifiers=False, quick_select=True, auto_start=True, toolbox=True, use_existing_selection=True, secure_selection=hou.secureSelectionOption.Obey, allow_multisel=True, only_select_points=True, object_based_point_selection=False, use_last_selected_object=False, hotkey="", name="")`

Binds a dynamics point selector to a [DOP](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.") viewer state. This selector is used for selecting point elements when the underlying viewer state is active.
This selector can only be used in a scene viewer, exception is thrown otherwise at registration ([hou.ui.registerViewerStateTemplate](ui.html#registerViewerStateTemplate)).

Multiple dynamics, polygon and point selectors can be bound to a viewer state. However, other selector types cannot be mixed with [DOP](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.") selectors, exception is thrown otherwise.

The viewer state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection as a list of ([hou.DopData](DopData.html "A piece of data stored inside a DOP network’s simulation."),[hou.GeometrySelection](GeometrySelection.html "Represents a component selection performed by the user in a viewport.")) tuples stored in the `selection` entry of the input
`kwargs` dictionary. The return value can be `True` to stop the selection tool or `False` to keep it running. Pressing `Enter` also terminates the selector.

`allow_modifiers`

Allows the tool to select simulation modifiers. Default to False.

`allow_multisel`

Allows the tool to select multiple elements. Defaults to True.

`allow_objects`

Allows object selection. Defaults to True.

`auto_start`

If `True` (the default), start the selector when the viewer state is activated. If `False`, you must specify a `hotkey` argument that activates the selector.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`hotkey`

An optional hotkey which acts as a switch for starting or stopping the selector. The default is `None`.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`object_based_point_selection`

Force selection of points on the currently selected object instead of the default selection of points on the closest object. Default to False.

`only_select_points`

Default to True.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

`quick_select`

If this is `True`, the state’s selection event is called whenever the selection changes. If this is `False`, Houdini waits for the user to finish selection by pressing `Enter` before it notifies the state about the new selection.

`secure_selection`

This option is used to configure the selector for secure selection. By default, the selector always obey the current viewer’s secure selection setting.
For more details see [Secure selection support](../state_selectors.html#secure_selection) and [hou.secureSelectionOption](secureSelectionOption.html "Enumeration of the secure selection options used by viewer state selectors.").

`use_existing_selection`

If this is `True`, and a component selection exists when the user activates the state, Houdini will call `onSelection` with that selection. If this is `False`, Houdini will clear any existing selection and ask for a new selection.

`use_last_selected_object`

Force point selection to only be possible on the specified object and do not allow selection of a different object. Default to False.

Binds a dynamics point selector to a DOP viewer state.

`bindDynamicsPolygonSelector(prompt, quick_select=True, auto_start=True, toolbox=True, use_existing_selection=True, object_based_point_selection=False, secure_selection=hou.secureSelectionOption.Obey, use_last_selected_object=False, hotkey="", name="")`

Binds a dynamics polygon selector to a [DOP](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.") viewer state. This selector is used for selecting polygon elements when the underlying viewer state is active.
This selector can only be used in a scene viewer, exception is thrown otherwise at registration ([hou.ui.registerViewerStateTemplate](ui.html#registerViewerStateTemplate)).

Multiple dynamics, point and polygon selectors can be bound to a viewer state. However, other selector types cannot be mixed with [DOP](dopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.") selectors, exception is thrown otherwise.

The viewer state plug-in can implement the `onSelection` method to receive new selections. `onSelection` gets the new selection as a list of ([hou.DopData](DopData.html "A piece of data stored inside a DOP network’s simulation."),[hou.GeometrySelection](GeometrySelection.html "Represents a component selection performed by the user in a viewport.")) tuples stored in the `selection` entry of the input
`kwargs` dictionary. The return value can be `True` to stop the selection tool or `False` to keep it running. Pressing `Enter` also terminates the selector.

`auto_start`

If `True` (the default), start the selector when the viewer state is activated. If `False`, you must specify a `hotkey` argument that activates the selector.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`hotkey`

An optional hotkey which acts as a switch for starting or stopping the selector. The default is `None`.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`object_based_point_selection`

Force selection of points on the currently selected object instead of the default selection of points on the closest object. Default to False.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

`quick_select`

If this is `True`, the state’s selection event is called whenever the selection changes. If this is `False`, Houdini waits for the user to finish selection by pressing `Enter` before it notifies the state about the new selection.

`secure_selection`

This option is used to configure the selector for secure selection. By default, the selector always obey the current viewer’s secure selection setting.
For more details see [Secure selection support](../state_selectors.html#secure_selection) and [hou.secureSelectionOption](secureSelectionOption.html "Enumeration of the secure selection options used by viewer state selectors.").

`use_existing_selection`

If this is `True`, and a component selection exists when the user activates the state, Houdini will call `onSelection` with that selection. If this is `False`, Houdini will clear any existing selection and ask for a new selection.

`use_last_selected_object`

Force polygon selection to only be possible on the specified object and do not allow selection of a different object. Default to False.

Binds a dynamics polygon selector to a DOP viewer state.

`bindSelector(name, selector_type, prompt, primitive_types=None, group_parm_name=None, input_index=0, input_required=True, allow_dragging=True)`

Binds a selector to the digital asset tied to this viewer state. You can bind multiple selectors to the same viewer state.

These selectors are typically used by the shelf tool of the digital asset to create new instances of the `SOP` nodes. Houdini will
invoke all bounded selectors, wait for the user to select geometries, and then connect the input `SOP`s and fill in group parameters
to match what was selected.

This kind of selector is different from the ones created with [hou.ViewerStateTemplate.bindGeometrySelector](ViewerStateTemplate.html#bindGeometrySelector) or [hou.ViewerStateTemplate.bindObjectSelector](ViewerStateTemplate.html#bindObjectSelector). They are strictly used by Houdini and cannot be triggered with [hou.SceneViewer.triggerStateSelector](SceneViewer.html#triggerStateSelector).

`name`

A unique selector name identifier.

`selector_type`

The type of the selector to bind. The following types are supported:

| Type | Description |
| --- | --- |
| `prims` | Select only primitives. |
| `points` | Select only points. |
| `edges` | Select only edges. |
| `everything` | Select any geometries. |

`prompt`

Prompt displayed in the viewport to instruct the user what to select. The prompt is mandatory.

`primitive_types`

Specify the type of selectable primitives ([hou.primType](primType.html "Enumeration of primitive types.")). Defaults to all types.

`group_parm_name`

The name of the SOP node parameter containing the group field. The selector will set this parameter to the string representing the
points, primitives, edges, etc. chosen by the user in the viewer. If None, the selector will look for a parameter named “group”.

`input_index`

The index of the input connector on the `SOP` node where the selector should wire input `SOP`s. A cookie `SOP`, for example, has two input
connectors. It has two selectors, one for each input connector. Defaults to 0.

`input_required`

Specify if an input is required or not. If the user does not select any geometry and the input is not required, the selector will
not wire anything to its input connector. Defaults to True.

`allow_dragging`

Determines if click-and-drag operations are allowed. Click-and-drag operations select the geometry and begin manipulating the handles with a
single mouse drag. Dragging the geometry forces the selector to finish immediately, the selector connects the input and sets the group parameter,
and subsequent mouse movements are passed to the handle which translates the geometry by changing parameter values. Defaults to True.

Binds a selector to the digital asset tied to this viewer state.

`bindDrawableSelector(prompt, auto_start=True, toolbox=True, drawable_mask=[], hotkey="", name="")`

Binds a drawable selector to a viewer state to select drawable components such as points, faces and lines. Drawable selectors are supported for the
SOP, OBJ and LOP contexts. The selector selects components of drawables created by the viewer state, a mask can be used to make specific drawables
selectable. Drawables created by the viewer state not in the mask are ignored by the selector.

A selection event is triggered whenever the selection changes, the `onSelection` handler can be implemented by the viewer state plug-in to receive new
selections. The locate information is sent to the viewer state whenever the mouse is positioned over drawable components, the `onLocateSelection` handler
can be implemented by the viewer state plug-in to receive new drawable locate information. The viewer state typically uses these handlers for drawing the
located and selected drawable components. See [Binding a drawable selector](../state_selectors.html#drawable_selector) for more details.

`auto_start`

If `True` (the default), starts the selector when the viewer state is activated. If `False`, you must specify a `hotkey` argument that activates the selector.

`toolbox`

If `True` (the default), the selector toolbox is displayed when the selector is activated. If `False`, the selector toolbox will be hidden.

`hotkey`

An optional hotkey which acts as a switch for starting or stopping the selector. The default is an empty string.

`name`

Optional name identifier (None by default) for the selector, must be unique within the viewer state. The name is used for [triggering](SceneViewer.html#triggerStateSelector) selector operations.

`drawable_mask`

A list of drawable names representing selectable drawables. By default (empty list) all drawables created by a python state are selectable.

`prompt`

Prompt displayed in the viewport when the selector is active. The prompt is mandatory.

Binds a drawable selector to a viewer state to select drawable components such as points, faces and lines.

`bindMenu(menu)`

Attaches a context menu to this viewer state. You can only bind one single context menu per template.

`menu`

The [hou.ViewerStateMenu](ViewerStateMenu.html "Builds a context menu for a viewer state.") object to add.

Attaches a context menu to this viewer state.

`bindParameter(param_type, name=None, label=None, menu_as_button_strip=False, menu_items=[], num_components=1, default_value=None, min_limit=0, max_limit=1, align=False, toolbox=True, hide_label=False, button_icon=None)`

Creates a parameter template for a viewer state. The template describes a parameter with settings
such as the name or the data it holds. See [state parameters](../state_parameters.html "How to bind parameters to your state and react to parameter change.") for more details
on how to use them.

`align`

Specifies how the parameter is aligned in the `Parameter Dialog`. If True, the parameter is
aligned horizontally with the next bound parameter. if False, the parameter is displayed below
the previous one. Defaults to False.

`button_icon`

The name of an icon to display for a [/hom/hou/button parameter template.html](button parameter template.html)(Hom:hou.parmTemplateType#Button).
This parameter is ignored for other parameter template types. The parameter is empty by default.

`default_value`

The default value of the parameter. This is the value Houdini uses to initialize the parameter.
The value type should ideally match `param_type` but Houdini will do its best to convert the
type appropriately. Defaults to None.

|  |  |
| --- | --- |
| Parameter type | Value type |
| [hou.parmTemplateType.Button](parmTemplateType.html#Button) | The value is ignored. |
| [hou.parmTemplateType.Menu](parmTemplateType.html#Menu) | Menu item identifier as defined with `menu_items`. |
| [hou.parmTemplateType.Toggle](parmTemplateType.html#Toggle) | Toggle state as a bool or int. |

`hide_label`

A boolean value. If `True`, the label associated with this parameter template will be hidden in the user interface. Defaults to `False`.

`name`

The parameter string identifier. The name cannot be empty and must be unique within the state
or an exception is raised.

`label`

The parameter label. If sets to `None` (default), the label is set with the parameter name.

`menu_as_button_strip`

If True, the [hou.parmTemplateType.Menu](parmTemplateType.html#Menu) parameter is set to use a button strip widget
to display the menu items. Buttons are displayed with the menu item icons, if any, or with
the menu item labels otherwise. `menu_as_button_strip` defaults to False and is ignored for
other types.

`menu_items`

A list of string tuples for defining the items of a [hou.parmTemplateType.Menu](parmTemplateType.html#Menu)
parameter. `menu_items` is ignored for other parameter types.

The tuple can contain 2 or 3 elements:

- Item 0: the menu item identifier.
- Item 1: the menu item label.
- Item 2: the menu item icon name (optional).

`min_limit`

Describes the minimum value the parameter can be set in the UI dialog. Defaults to 0.
Used with the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`max_limit`

Describes the maximum value the parameter can be set in the UI dialog. Defaults to 1.
Used with the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)

`num_components`

Specifies the number of components to create for the parameter template. Defaults to 1. Exceptions are raised if the value is invalid.

`num_components` > 1 is supported for the following types:

- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)
- [hou.parmTemplateType.String](parmTemplateType.html#String)

`param_type`

The type of parameter to bind. The following types are supported:

- [hou.parmTemplateType.Button](parmTemplateType.html#Button)
- [hou.parmTemplateType.Int](parmTemplateType.html#Int)
- [hou.parmTemplateType.Float](parmTemplateType.html#Float)
- [hou.parmTemplateType.Menu](parmTemplateType.html#Menu)
- [hou.parmTemplateType.Separator](parmTemplateType.html#Separator)
- [hou.parmTemplateType.String](parmTemplateType.html#String)
- [hou.parmTemplateType.Toggle](parmTemplateType.html#Toggle)

An exception is raised for other types.

`toolbox`

The parameter is always displayed in the `Parameter Dialog` but you can set this flag to display
the parameter in the `Operation Toolbox` as well.

Creates a parameter template for a viewer state.

`bindIcon(icon_name)`

Sets the icon image of this viewer state.

`icon_name`

The name of the icon. Defaults to `MISC_python`. The icon name can be specified as follows:

- As a single name.
- As a path to the image icon file on disk. There is no convention for where to put icon
  files on disk.

  eg.

  ```
  template.bindIcon("$HOUDINI_USER_PREF_DIR/config/Icons/myicon.pic")
  ```
- As an `opdef` path if the viewer state is implemented in a `Digital Asset`.

  eg.

  ```
  template.bindIcon("opdef:/Object/myop?myicon.pic")
  ```

Sets the icon image of this viewer state.

`bindSupportsSelectionChange(supports_change)`

Indicates to the LOP Viewer pane that this state can handle USD primitive selection changes. The state for the [![](../../icons/LOP/edit.svg)Edit LOP](../../nodes/lop/edit.html "Interactively transforms prims in the viewer. Can use physics collisions to position props realistically.") is a good example of such a state. Changing the primitive selection in the scene graph tree causes this node to move the handle to the new selection’s centroid and start manipulating the newly selected primitives.

Indicates to the LOP Viewer pane that this state can handle USD primitive selection changes.

`bindSupportsMoveTool(supports_movetool)`

Indicates to the LOP Viewer pane that this state can provide a “move tool” for the currently selected primitives. The state for the [![](../../icons/LOP/edit.svg)Edit LOP](../../nodes/lop/edit.html "Interactively transforms prims in the viewer. Can use physics collisions to position props realistically.") is a good example of such a state.

Indicates to the LOP Viewer pane that this state can provide a move tool for the currently selected primitives.

`bindGadget(drawable_type, gadget_name, gadget_label=None)`

Lets you bind a [gadget drawable](GadgetDrawable.html "Represents a geometry drawable with picking and locating capabilities.") to a viewer state. A gadget is a special
geometry drawable which provides visual interaction support for picking and locating the underlying
gadget’s geometry.

Houdini uses the binding info to create the gadget drawable instances, you don’t create objects
of this type by yourself. The gadget instances are stored in a dictionary, accessible with the
`state_gadgets` class attribute. Use the gadget name to query `self.state_gadgets` for a specific
gadget.

Note

`self.state_gadgets` cannot not be accessed from the class `__init__` method, but you can
use it however from any other class methods.

Houdini provides the picking and locating support, you don’t have to implement anything specific
to locate or pick a gadget component. [hou.ViewerStateContext](ViewerStateContext.html "Represents the execution context of a Python viewer state.") is used by Houdini to store
the active gadget picking and locating information, this context is created by Houdini and
accessible with the `state_context` class attribute.

```
import viewerstate.utils as su

def createViewerStateTemplate():

    state_typename = "state gadgets"
    state_label = "State gadgets"
    state_cat = hou.sopNodeTypeCategory()

    template = hou.ViewerStateTemplate(state_typename, state_label, state_cat)
    template.bindFactory(State)
    template.bindIcon(kwargs["type"].icon())

    template.bindGadget( hou.drawableGeometryType.Line, "line_gadget", label="Line" )
    template.bindGadget( hou.drawableGeometryType.Face, "face_gadget", label="Face" )
    template.bindGadget( hou.drawableGeometryType.Point, "point_gadget", label="Point" )

    return template

class State(object):
    def __init__(self, state_name, scene_viewer):
        self.state_name = state_name
        self.scene_viewer = scene_viewer
        self.cursor = su.CursorLabel(scene_viewer)        

def onEnter(self, kwargs):
    """ Initializes the gadget drawables and assign them to class 
        attributes.
    """
    node = kwargs["node"]
    self.geometry = node.geometry()

    self.line_gadget = self.state_gadgets["line_gadget"]
    self.line_gadget.setGeometry(self.geometry)
    self.line_gadget.setParams({"draw_color":[.3,0,0,1], "locate_color":[1,0,0,1], "pick_color":[1,1,0,1], 
        "line_width":2.0})
    self.line_gadget.show(True)            

    self.face_gadget = self.state_gadgets["face_gadget"]
    self.face_gadget.setGeometry(self.geometry)
    self.face_gadget.setParams({"draw_color":[0,.3,0,1], "locate_color":[1,0,0,1],"pick_color":[1,1,0,1]})
    self.face_gadget.show(True)            

    self.point_gadget = self.state_gadgets["point_gadget"]
    self.point_gadget.setGeometry(self.geometry)
    self.point_gadget.setParams({"draw_color":[0,0,.3,1], "locate_color":[0,0,1,1], "pick_color":[1,1,0,1], 
        "radius":15.0})
    self.point_gadget.show(True)            

def onMouseEvent(self, kwargs):
    """ Computes the cursor text position and drawable geometry
    """
    # init the cursor with the mouse kwargs
    self.cursor.setParams(kwargs)

    # Use the active gadget information to set the cursor label.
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
    handle = kwargs["draw_handle"]
    self.line_gadget.draw(handle) 
    self.face_gadget.draw(handle) 
    self.point_gadget.draw(handle)
```

`geometry_drawable_type`

The gadget geometry type. The following types are supported:

- [hou.drawableGeometryType.Face](drawableGeometryType.html#Face)
- [hou.drawableGeometryType.Line](drawableGeometryType.html#Line)
- [hou.drawableGeometryType.Point](drawableGeometryType.html#Point)

`gadget_name`

The gadget name string identifier.

`gadget_label`

An optional description name. Defaults to None.

Lets you bind a gadget drawable to a viewer state.

`bindNodeChangeEvent(event_types)`

Binds an event handler to the state for listening to a particular event that occurs on the state’s node
instance. [onNodeChangeEvent](../python_states.html#node_event_handler) must be implemented by the state
to respond to events.

Binding a node event is similar to [hou.OpNode.addEventCallback](OpNode.html#addEventCallback), but there is no need to provide
a callback or to remove it by yourself when the state exits, Houdini takes care of it for
you.

`event_types`

A list of [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") enumeration values describing the event types to listen to.

An error is raised if the list is empty.

Binds an event handler to the state for listening to a particular event that occurs on the state’s node
instance.

`bindNodeParmChangeEvent(parm_names)`

Binds an event handler to the state for listening to parm changes occuring on the state’s node. [onNodeChangeEvent](../python_states.html#ui_event_handler)
must be implemented by the state to respond to parm events. This method is similar to [hou.OpNode.addParmCallback](OpNode.html#addParmCallback), it’s
considered more efficient than `bindNodeChangeEvent` as Houdini will trigger `onNodeChangeEvent` only for the changes
that occurs for the parms you want to track.

`parm_names`

A list of node parm names used by Houdini for filtering out the parm changes that occur on the state’s
node. Only the changes that match the parms specified in `parm_names` are sent to [onNodeChangeEvent](../python_states.html#node_event_handler).

An error is raised if the list is empty.

Binds an event handler to the state for listening to parm changes occuring on the state’s node.

`bindPlaybackChangeEvent()`

Binds an event handler to the state for listening to playbar events such as [hou.playbarEvent.Started](playbarEvent.html#Started)
and [hou.playbarEvent.FrameChanged](playbarEvent.html#FrameChanged). The state must implement [onPlaybackChangeEvent](../python_states.html#ui_event_handlers)
to respond to playback events. `bindPlaybackChangeEvent` is similar to [hou.playbar.addEventCallback`](playbar.html#addEventCallback`) but
you don’t need to provide a callback or to remove it when the state exits, Houdini takes care of it for you.

Binds an event handler to the state for listening to playbar events such as hou.playbarEvent.Started
and hou.playbarEvent.FrameChanged.

`bindHotkeyDefinitions(definitions)`

Binds a hotkey definitions object to this viewer state that defines the hotkey commands and contexts implemented by the state. You can only bind one such definitions object per template.

`definitions`

The [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html "Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.") object to add.

Binds a hotkey definitions object to this viewer state that defines the hotkey commands and contexts implemented by the state.

---

# hou.ViewportVisualizer

_Kind: unknown_



[hou](index.html)

# hou.ViewportVisualizer class

Represents a viewport visualizer.

You can create a new visualizer by calling [hou.viewportVisualizers.createVisualizer](viewportVisualizers.html#createVisualizer).
You can get a list of registered visualizers by calling [hou.viewportVisualizers.visualizers](viewportVisualizers.html#visualizers).

## Methods 

`name()` → `string`

Return the visualizer’s unique identifier.

Return the visualizer’s unique identifier.

`setName(name)`

Set the visualizer’s unique identifier.

Set the visualizer’s unique identifier.

`label()` → `string`

Return the visualizer’s user-friendly label.

Return the visualizer’s user-friendly label.

`setLabel(label)`

Set the visualizer’s user-friendly label.

Set the visualizer’s user-friendly label.

`icon()` → `string`

Return the name of the visualizer’s icon.

Return the name of the visualizer’s icon.

`setIcon(icon)`

Set the visualizer’s icon. `icon` must be the icon name.

Set the visualizer’s icon.

`isActive(viewport=None)` → `bool`

If this is a Common or Scene visualizer then return True if it is active
for the specified viewport or False otherwise. The `viewport` argument
must be a [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.") object.

If this is a Node visualizer then return True if it is active for all
viewports and False otherwise.

Raise `TypeError` if this is a Node visualizer and the `viewport`
argument is not None. Node visualizers are either active in all viewports
or none of them. They cannot be activated for a specific viewport.

Raise `TypeError` if this is either a Common or Scene visualizer
and the `viewport` argument is None.

If this is a Common or Scene visualizer then return True if it is active
for the specified viewport or False otherwise.

`setIsActive(on, viewport=None)`

If this is a Common or Scene visualizer then set whether it is active
or not for a specified viewport. The `viewport` argument must be a
[hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.") object.

If this is a Node visualizer then set whether it is active or not
for all viewports.

Raise `TypeError` if this is a Node visualizer and the `viewport`
argument is not None. Node visualizers are either active in all viewports
or none of them. They cannot be activated for a specific viewport.

Raise `TypeError` if this is either a Common or Scene visualizer
and the `viewport` argument is None.

If this is a Common or Scene visualizer then set whether it is active
or not for a specified viewport.

`type()` → [hou.ViewportVisualizerType](ViewportVisualizerType.html "
Represents a viewport visualizer type.
")

Return the visualizer’s type.

Return the visualizer’s type.

`setType(type)`

Sets the visualizer’s type. This essentially recreates the visualizer and rebuilds its customizable parameters. Call [hou.ViewportVisualizer.parmNames](ViewportVisualizer.html#parmNames) to get a list of the parameters.

Sets the visualizer’s type.

`category()` → [hou.viewportVisualizerCategory](viewportVisualizerCategory.html "Enumeration of the different categories of viewport visualizers.")

Return the category that the visualizer belongs to.

Return the category that the visualizer belongs to.

`categoryNode()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Return the node that the visualizer is installed on. This only applies if the visualizer belongs to the `Node` category.

Return None if the visualizer belongs to either the `Common` or `Scene` category.

Return the node that the visualizer is installed on.

`scope()` → [hou.viewportVisualizerScope](viewportVisualizerScope.html "Enumeration of the different scopes of viewport visualizers.")

Return the scope of geometries that the visualizer affects.

Return the scope of geometries that the visualizer affects.

`setScope(scope)`

Set the scope of geometries that the visualizer affects.

This method does nothing if the visualizer belongs to the `Common` or `Scene` because the scope is always global.

Set the scope of geometries that the visualizer affects.

`isShownInToolbar()` → `bool`

Return True if the visualizer appears in the viewer pane’s toolbar. Return False otherwise.

Return True if the visualizer appears in the viewer pane’s toolbar.

`showInToolbar(on)`

Set whether the visualizer appears in the viewer pane’s toolbar.

Set whether the visualizer appears in the viewer pane’s toolbar.

`isActiveWhenUnselected()` → `bool`

Return True if the visualizer is applied when the geometry is unselected. Return False otherwise.

Return True if the visualizer is applied when the geometry is unselected.

`setIsActiveWhenUnselected(on)`

Set whether the visualizer is applied when the geometry is unselected.

Set whether the visualizer is applied when the geometry is unselected.

`isActiveWhenSelected()` → `bool`

Return True if the visualizer is applied when the geometry is selected. Return False otherwise.

Return True if the visualizer is applied when the geometry is selected.

`setIsActiveWhenSelected(on)`

Set whether the visualizer is applied when the geometry is selected.

Set whether the visualizer is applied when the geometry is selected.

`isActiveWhenGhosted()` → `bool`

Return True if the visualizer is applied when the geometry is ghosted. Return False otherwise.

Return True if the visualizer is applied when the geometry is ghosted.

`setIsActiveWhenGhosted(on)`

Set whether the visualizer is applied when the geometry is ghosted.

Set whether the visualizer is applied when the geometry is ghosted.

`isActiveWhenDisplayed()` → `bool`

Return True if the visualizer is applied when the geometry is displayed. Return False otherwise.

Return True if the visualizer is applied when the geometry is displayed.

`setIsActiveWhenDisplayed(on)`

Set whether the visualizer is applied when the geometry is displayed.

Set whether the visualizer is applied when the geometry is displayed.

`isActiveWhenCurrent()` → `bool`

Return True if the visualizer is applied when the geometry is the current geometry. Return False otherwise.

Return True if the visualizer is applied when the geometry is the current geometry.

`setIsActiveWhenCurrent(on)`

Set whether the visualizer is applied when the geometry is the current geometry.

Set whether the visualizer is applied when the geometry is the current geometry.

`isActiveWhenTemplated()` → `bool`

Return True if the visualizer is applied when the geometry is templated.

Return True if the visualizer is applied when the geometry is templated.

`setIsActiveWhenTemplated(on)`

Set whether the visualizer is applied when the geometry is templated.

Set whether the visualizer is applied when the geometry is templated.

`parmNames()` → tuple of `string`

Return a tuple of the visualizer’s customizable parameters. Note that the parameters can change when either the visualizer’s type changes or one of the parameters changes (for example changing the Color Type parameter on a color visualizer).

Return a tuple of the visualizer’s customizable parameters.

`evalParm(parm_name)` → `int`, `float`, or `str`

Evaluate the specified parameter and return the result.

Evaluate the specified parameter and return the result.

`evalParmAsFloat(parm_name)` → `float`

Evaluate the specified parameter and return the result as a
float.

Raise `TypeError` if the value cannot be converted to a float.

Evaluate the specified parameter and return the result as a
float.

`evalParmAsInt(parm_name)` → `int`

Evaluate the specified parameter and return the result as an
integer.

Raise `TypeError` if the value cannot be converted to a integer.

Evaluate the specified parameter and return the result as an
integer.

`evalParmAsString(parm_name)` → `int`

Evaluate the specified parameter and return the result as a
string.

Raise `TypeError` if the value cannot be converted to a string.

Evaluate the specified parameter and return the result as a
string.

`evalParmAsRamp()` → [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.")

Evalute the specified parameter and return the result as a
ramp.

Raises `TypeError` if the parameter is not a ramp.

Evalute the specified parameter and return the result as a
ramp.

`setParm(parm_name, value)`

Set the specified parameter’s value.

Pass in a [hou.Ramp](Ramp.html "A Ramp represents a function that yields either floating point values or
colors.  You can evaluate this function between 0.0 and 1.0, and the function’s
shape is determined by a sequence of values at key positions between 0.0 and
1.0.") object, as the parameter value, to set the value
of a ramp parameter. The ramp object’s type needs to match the target
ramp’s type.

Raise `TypeError` if the type of `value` does not match the
type of the specified parameter.

Set the specified parameter’s value.

`destroy()`

Delete this viewport visualizer.

If you call methods on a visualizer instance after it has been destroyed,
Houdini will raise [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.").

Delete this viewport visualizer.

---

# hou.ViewportVisualizerType

_Kind: unknown_



[hou](index.html)

# hou.ViewportVisualizerType class

Represents a viewport visualizer type.

## Methods 

`name()` → `string`

Return the visualizer type’s unique identifier.

Return the visualizer type’s unique identifier.

`description()` → `string`

Return a brief description of the visualizer type.

Return a brief description of the visualizer type.

`icon()` → `string`

Return the name of the type’s icon.

Return the name of the type’s icon.

---

# hou.boundaryDisplay

_Kind: unknown_



[hou](index.html)

# hou.boundaryDisplay module

Enum for viewport boundary overlay.

Boundaries are used to show the edges of polygon mesh islands, for either position or UV coordinates.

## Values 

`hou.boundaryDisplay.Off`

The boundary is disabled.

`hou.boundaryDisplay.View3D`

The boundary is shown in 3D viewports only.

`hou.boundaryDisplay.ViewUV`

The boundary is shown in UV viewports only.

`hou.boundaryDisplay.On`

The boundary is shown in all viewports.

---

# hou.connectivityType

_Kind: unknown_



[hou](index.html)

# hou.connectivityType module

Enumeration of connectivity types.

## Values 

`hou.connectivityType.NoConnectivity`

`hou.connectivityType.Texture`

`hou.connectivityType.Position`

---

# hou.displaySetType

_Kind: unknown_



[hou](index.html)

# hou.displaySetType module

Enum of viewport geometry contexts.

There are several contexts for controlling shading and marker display which allow geometries from different operators to be distinguished from one another.

## Values 

`hou.displaySetType.SceneObject`

Objects which are displayed but not selected, when the scene is viewing objects.

`hou.displaySetType.SelectedObject`

Objects which are displayed and selected, when the scene is viewing objects.

`hou.displaySetType.GhostObject`

Objects which are not the currently edited object when **Ghost other Objects** display mode is active.

`hou.displaySetType.DisplayModel`

The currently displayed surface operater when editing an object.

`hou.displaySetType.CurrentModel`

The currently selected surface operater when editing an object.

`hou.displaySetType.TemplateModel`

Surface operaters that have their template flag set when editing an object.

---

# hou.drawableGeometryFaceStyle

_Kind: unknown_



[hou](index.html)

# hou.drawableGeometryFaceStyle module

Enumeration used with [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") to specify the style of faces to draw.

## Values 

`hou.drawableGeometryFaceStyle.Plain`

Regular face

`hou.drawableGeometryFaceStyle.Checker`

Draws faces in a checker patterm.

`hou.drawableGeometryFaceStyle.Circle`

Draws faces in a circle patterm.

`hou.drawableGeometryFaceStyle.Columns`

Draws faces in columns.

`hou.drawableGeometryFaceStyle.Rows`

Draws faces in rows.

---

# hou.drawableGeometryLineStyle

_Kind: unknown_



[hou](index.html)

# hou.drawableGeometryLineStyle module

Enumeration used with [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") to specify the style of lines to draw.

## Values 

`hou.drawableGeometryLineStyle.Plain`

Regular line.

`hou.drawableGeometryLineStyle.Dash1`

Draw half of the line.

`hou.drawableGeometryLineStyle.Dash2`

Draw one third of the line.

`hou.drawableGeometryLineStyle.Dash3`

Draw one quarter of the line.

`hou.drawableGeometryLineStyle.Dot1`

Draw a continuous line of dots.

`hou.drawableGeometryLineStyle.Dot2`

Draw every second dot.

`hou.drawableGeometryLineStyle.Dot3`

Draw every fourth dot.

`hou.drawableGeometryLineStyle.Dot4`

Draw every eighth dot.

---

# hou.drawableGeometryType

_Kind: unknown_



[hou](index.html)

# hou.drawableGeometryType module

Enumeration of Geometry Drawable types.

See [hou.AdvancedDrawable](AdvancedDrawable.html "The base class for advanced drawables.")
See [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.")

## Values 

`hou.drawableGeometryType.Face`

Face drawable type. This drawable allows you to highlight the polygons of the attached geometry.

`hou.drawableGeometryType.Line`

Line drawable type. This drawable allows you to highlight the polygon edges of the attached geometry.

`hou.drawableGeometryType.Point`

Point drawable type. This drawable allows you to highlight the polygon vertices of the attached geometry.

`hou.drawableGeometryType.Vector`

Vector drawable type. This drawable works with point geometries and allows you to draw vectors at each point. Note that a point attribute `N` is required for the Vector drawable type.

---

# hou.drawableHighlightMode

_Kind: unknown_



[hou](index.html)

# hou.drawableHighlightMode module

Enumeration used with [hou.AdvancedDrawable](AdvancedDrawable.html "The base class for advanced drawables.") to specify the highlight mode of a drawable matte.

## Values 

`hou.drawableHighlightMode.Glow`

Display the drawable with a glow by using the `color2` parameter.

`hou.drawableHighlightMode.Matte`

Display the drawable matte only by using the `color1` parameter.

`hou.drawableHighlightMode.GlowMinusMatte`

Display a glow around the drawable without drawing the matte, typically used to draw a silhouette.

`hou.drawableHighlightMode.MatteOverGlow`

Display the matte over the glow.

`hou.drawableHighlightMode.Transparent`

Make the drawable completely transparent. Useful to hide parts of other drawables.

---

# hou.drawableRampClamp

_Kind: unknown_



[hou](index.html)

# hou.drawableRampClamp module

Enumeration used with [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") to specify how to wrap the texture generated when using a ramp color (similar to `OpenGL` texture settings).

## Values 

`hou.drawableRampClamp.Border`

Border texture clamping.

`hou.drawableRampClamp.Edge`

Edge texture clamping.

`hou.drawableRampClamp.Mirror`

Mirror repeat texture clamping.

`hou.drawableRampClamp.Repeat`

Repeat texture clamping.

---

# hou.flipbookAntialias

_Kind: unknown_



[hou](index.html)

# hou.flipbookAntialias module

Enum values for flipbook antialiasing settings.

See [hou.FlipbookSettings.antialias](FlipbookSettings.html#antialias).

## Values 

`hou.flipbookAntialias.UseViewportSetting`

Use the current viewport’s antialiasing setting.

`hou.flipbookAntialias.Off`

No antialiasing.

`hou.flipbookAntialias.Fast`

Fast 2-sample antialiasing.

`hou.flipbookAntialias.Good`

4-sample antialiasing.

`hou.flipbookAntialias.HighQuality`

High-quality 8-sample antialiasing.

---

# hou.flipbookMotionBlurBias

_Kind: unknown_



[hou](index.html)

# hou.flipbookMotionBlurBias module

Enum values used to specify the motion blur subframe range.

See [hou.FlipbookSettings.motionBlurFrameRange](FlipbookSettings.html#motionBlurFrameRange).

## Values 

`hou.flipbookMotionBlurBias.Centered`

Subframe range is centered around the currently rendering frame.

`hou.flipbookMotionBlurBias.Forward`

Subframe range begins at the currently rendering frame.

`hou.flipbookMotionBlurBias.Previous`

Subframe range ends at the currently rendering frame.

---

# hou.flipbookObjectType

_Kind: unknown_



[hou](index.html)

# hou.flipbookObjectType module

Enum values for setting the flipbook’s visible object types.

Used by FlipbookSettings.visibleTypes() to set the visible object types when doing a flipbook.

## Values 

`hou.flipbookObjectType.Visible`

All object types that are currently visible will be rendered.

`hou.flipbookObjectType.GeoOnly`

Only geometry objects will be rendered, which excludes bone, muscle, null, camera, light, and blend objects.

`hou.flipbookObjectType.GeoExcluded`

All object types other than Geometry that are currently visible will be rendered.

`hou.flipbookObjectType.AllObjects`

All object types will be rendered, even if their type is not currently visible.

---

# hou.geometryViewportBackgroundImageFitMode

_Kind: unknown_



[hou](index.html)

# hou.geometryViewportBackgroundImageFitMode module

Enumeration of image fit modes.

## Values 

`hou.geometryViewportBackgroundImageFitMode.Horizontal`

`hou.geometryViewportBackgroundImageFitMode.Vertical`

`hou.geometryViewportBackgroundImageFitMode.Fill`

`hou.geometryViewportBackgroundImageFitMode.Scale`

---

# hou.geometryViewportEvent

_Kind: unknown_



[hou](index.html)

# hou.geometryViewportEvent module

Enumeration of the geometry viewport events that can be handled by callback functions.

See [hou.GeometryViewport.addEventCallback](GeometryViewport.html#addEventCallback).

## Values 

`hou.geometryViewportEvent.CameraSwitched`

This event is triggered when the viewport camera has been switched to a different one.

---

# hou.geometryViewportLayout

_Kind: unknown_



[hou](index.html)

# hou.geometryViewportLayout module

Enumeration of viewport layouts.

```
# Get a reference to the 3D viewer pane tab
desktop = hou.ui.curDesktop()
viewer = desktop.paneTabOfType(hou.paneTabType.SceneViewer)

# Get the current layout
current_layout = viewer.viewportLayout()
# Change the layout to "quad view"
viewer.setViewportLayout(hou.geometryViewportLayout.)
```

See the [viewport methods on the SceneViewer object](SceneViewer.html#viewport_methods).

## Values 

`hou.geometryViewportLayout.DoubleSide`

![](../../icons/VIEW/layout_2side.svg)

`hou.geometryViewportLayout.DoubleStack`

![](../../icons/VIEW/layout_2stacked.svg)

`hou.geometryViewportLayout.Quad`

![](../../icons/VIEW/layout_4.svg)

`hou.geometryViewportLayout.QuadBottomSplit`

![](../../icons/VIEW/layout_4bottom.svg)

`hou.geometryViewportLayout.QuadLeftSplit`

![](../../icons/VIEW/layout_4left.svg)

`hou.geometryViewportLayout.Single`

![](../../icons/VIEW/layout_single.svg)

`hou.geometryViewportLayout.TripleBottomSplit`

![](../../icons/VIEW/layout_3bottom.svg)

`hou.geometryViewportLayout.TripleLeftSplit`

![](../../icons/VIEW/layout_3left.svg)

---

# hou.geometryViewportType

_Kind: unknown_



[hou](index.html)

# hou.geometryViewportType module

Enumeration of scene viewer viewport types.

## Values 

`hou.geometryViewportType.Perspective`

`hou.geometryViewportType.Top`

`hou.geometryViewportType.Bottom`

`hou.geometryViewportType.Front`

`hou.geometryViewportType.Back`

`hou.geometryViewportType.Right`

`hou.geometryViewportType.Left`

`hou.geometryViewportType.UV`

---

# hou.glShadingType

_Kind: unknown_



[hou](index.html)

# hou.glShadingType module

Enum for viewport shading modes

## Values 

`hou.glShadingType.WireBoundingBox`

Objects displayed as wireframe bounding boxes.

`hou.glShadingType.ShadedBoundingBox`

Objects displayed as solid bounding boxes.

`hou.glShadingType.Wire`

Geometry displayed as regular wireframe.

`hou.glShadingType.WireGhost`

Geometry displayed as wireframe with occluded wires dimmed.

`hou.glShadingType.HiddenLineGhost`

Geometry displayed as wireframe with constant filled polygons.

`hou.glShadingType.HiddenLineInvisible`

Geometry displayed as wireframe hidden occluded wires.

`hou.glShadingType.MatCap`

Geometry displayed with a Material Capture texture (MatCap) which replaces the usual lighting and shading.

`hou.glShadingType.MatCapWire`

Geometry displayed with a Material Capture texture (MatCap) which replaces the usual lighting and shading, with outlined polygons.

`hou.glShadingType.Flat`

Geometry displayed as lit, but with flat shaded polygons.

`hou.glShadingType.FlatWire`

Geometry displayed as lit, but with flat shaded, outlined polygons.

`hou.glShadingType.Smooth`

Geometry displayed as shaded and lit.

`hou.glShadingType.SmoothWire`

Geometry displayed as shaded and lit with outlined polygons.

---

# hou.groupListType

_Kind: unknown_



[hou](index.html)

# hou.groupListType module

Enumeration of group list types.

## Values 

`hou.groupListType.Points`

`hou.groupListType.Vertices`

`hou.groupListType.Edges`

`hou.groupListType.Breakpoints`

`hou.groupListType.Primitives`

`hou.groupListType.MatchPickType`

---

# hou.handleOrientToNormalAxis

_Kind: unknown_



[hou](index.html)

# hou.handleOrientToNormalAxis module

Enumeration of handle axes that can be aligned to a geometry normal.

See [hou.ui.handleOrientToNormalAxis](ui.html#handleOrientToNormalAxis) for more information.

## Values 

`hou.handleOrientToNormalAxis.Y`

`hou.handleOrientToNormalAxis.Z`

---

# hou.hudInfoState

_Kind: unknown_



[hou](index.html)

# hou.hudInfoState module

Enumeration of states for controling the [hou.hudPanel.ToolInfo](hudPanel.html#ToolInfo) panel.

See [hou.SceneViewer.hudInfo](SceneViewer.html#hudInfo).

## Values 

`hou.hudInfoState.Maximize`

Use this state to maximize the panel display.

`hou.hudInfoState.Minimize`

Use this state to minimize the panel display.

`hou.hudInfoState.Toggle`

Switch between the Minimize and Maximize state.

`hou.hudInfoState.NoState`

Not a valid state.

---

# hou.hudPanel

_Kind: unknown_



[hou](index.html)

# hou.hudPanel module

Enumeration to identify the HUD panel types.

See [hou.SceneViewer.hudInfo](SceneViewer.html#hudInfo).

## Values 

`hou.hudPanel.ToolInfo`

Panel for displaying settings and usage hints for the running state. The HUD is located at the viewport top-left.

`hou.hudPanel.User`

Displays user-defined information. The User HUD is located at the viewport bottom-left.

`hou.hudPanel.NoPanel`

Not a valid panel.

---

# hou.markerVisibility

_Kind: unknown_



[hou](index.html)

# hou.markerVisibility module

Enum of visibility options for marker visualizers.

## Values 

`hou.markerVisibility.Always`

Display the markers without restriction.

`hou.markerVisibility.Selected`

Only display the marker if its component is selected.

`hou.markerVisibility.AroundPointer`

Display markers around the mouse pointer in 3D space.

`hou.markerVisibility.UnderPointer`

Display markers under the mouse pointer in screen space.

---

# hou.orientUpAxis

_Kind: unknown_



[hou](index.html)

# hou.orientUpAxis module

Enumeration of global orientation mode.

See [hou.ui.orientationUpAxis](ui.html#orientationUpAxis) for more information.

## Values 

`hou.orientUpAxis.Y`

`hou.orientUpAxis.Z`

---

# hou.parameterInterfaceTabType

_Kind: unknown_



[hou](index.html)

# hou.parameterInterfaceTabType module

Enum values for selecting a specific parameter source tab in the parameter
interface dialog.

See [hou.ui.openParameterInterfaceDialog](ui/openParameterInterfaceDialog.html).

## Values 

`hou.parameterInterfaceTabType.ParameterTypes`

The tab that provides a flat list of all available parameter types.

`hou.parameterInterfaceTabType.RenderProperties`

The Render Properties tab, containing options parameters for controlling
object rendering.

`hou.parameterInterfaceTabType.NodeProperties`

The Node Properties tab, which contains definitions for spare parameters
commonly used on specific node types.

`hou.parameterInterfaceTabType.NodeParameters`

The Node Parameters tab, which displays a tree view of the current hip
file, and all parameters on all existing nodes.

`hou.parameterInterfaceTabType.UsdProperties`

The USD Properties tab which lists the current USD stage, all concrete
USD schemas, and custom properties for every supported USD property
data type.

---

# hou.pickFacing

_Kind: unknown_



[hou](index.html)

# hou.pickFacing module

Enumeration for describing the facing direction of pickable components.

## Values 

`hou.pickFacing.Front`

`hou.pickFacing.Back`

`hou.pickFacing.FrontAndBack`

---

# hou.pickModifier

_Kind: unknown_



[hou](index.html)

# hou.pickModifier module

Enumeration of methods for modifying selections with new components.

## Values 

`hou.pickModifier.Add`

`hou.pickModifier.Toggle`

`hou.pickModifier.Remove`

`hou.pickModifier.Replace`

`hou.pickModifier.Intersect`

---

# hou.pickStyle

_Kind: unknown_



[hou](index.html)

# hou.pickStyle module

Enumeration of pick styles.

## Values 

`hou.pickStyle.Box`

`hou.pickStyle.Lasso`

`hou.pickStyle.Brush`

`hou.pickStyle.Laser`

---

# hou.positionType

_Kind: unknown_



[hou](index.html)

# hou.positionType module

Enumeration of spaces.

## Values 

`hou.positionType.WorldSpace`

`hou.positionType.ViewportXY`

`hou.positionType.ViewportUV`

---

# hou.resourceType

_Kind: unknown_



[hou](index.html)

# hou.resourceType module

Enumeration of resources such as viewer states and viewer handles.

See [hou.ui.addResourceEventCallback](ui.html#addResourceEventCallback)

## Values 

`hou.resourceType.ViewerState`

Viewer State resource.

`hou.resourceType.ViewerHandle`

Viewer Handle resource.

`hou.resourceType.Package`

Package resource.

`hou.resourceType.NoType`

Not a valid type.

---

# hou.sceneViewerEvent

_Kind: unknown_



[hou](index.html)

# hou.sceneViewerEvent module

Enumeration of the UI events a scene viewer can listen to via a callback.

See [hou.SceneViewer.addEventCallback](SceneViewer.html#addEventCallback).

## Values 

`hou.sceneViewerEvent.BeginResize`

Sent when the user has started resizing a viewer window when dragging the viewer frame.

`hou.sceneViewerEvent.EndResize`

This event is sent when the user has ended resizing a viewer window when dragging the viewer frame.

`hou.sceneViewerEvent.Resizing`

This event is sent whenever a viewer window is being resized interactively.

`hou.sceneViewerEvent.SizeChanged`

This event is sent whenever a viewer window size has changed.

`hou.sceneViewerEvent.LayoutChanged`

Sent when the viewport layout has been changed.

`hou.sceneViewerEvent.ColorSchemeChanged`

Sent when the viewer color scheme has changed. The color scheme can be changed in the [Display options](../../ref/windows/displayopts_3d.html#background-tab).

`hou.sceneViewerEvent.SelectedViewportChanged`

Sent when a viewport has been selected. Viewports can be selected by holding `Space` and pressing the `N` key.

`hou.sceneViewerEvent.ViewerActivated`

Sent when a viewer panel tab is selected.

`hou.sceneViewerEvent.ViewerDeactivated`

Sent when a viewer panel tab is deselected.

`hou.sceneViewerEvent.ViewerTerminated`

Sent when a viewer is terminated as a result of a pane, pane tab or floating panel being closed.

`hou.sceneViewerEvent.StateInterrupted`

Sent when a viewer state is interrupted. Moving the mouse outside a viewer will trigger this event.

`hou.sceneViewerEvent.StateResumed`

Sent when a viewer state is resumed. Moving the mouse inside a viewer will trigger this event.

`hou.sceneViewerEvent.StateEntered`

Sent when a viewer state has entered.

`hou.sceneViewerEvent.StateExited`

Sent when a viewer state has exited.

`hou.sceneViewerEvent.PrefChanged`

Sent when a preference has been changed.

---

# hou.selectionMode

_Kind: unknown_



[hou](index.html)

# hou.selectionMode module

Enumeration of selection modes.

See [hou.SceneViewer.selectionMode](SceneViewer.html#selectionMode).

## Values 

`hou.selectionMode.Object`

`hou.selectionMode.Geometry`

`hou.selectionMode.Dynamics`

---

# hou.snappingMode

_Kind: unknown_



[hou](index.html)

# hou.snappingMode module

Enumeration of snapping modes.

See [hou.SceneViewer.snappingMode](SceneViewer.html#snappingMode).

## Values 

`hou.snappingMode.Off`

`hou.snappingMode.Grid`

`hou.snappingMode.Prim`

`hou.snappingMode.Point`

`hou.snappingMode.Multi`

---

# hou.snappingPriority

_Kind: unknown_



[hou](index.html)

# hou.snappingPriority module

Enumeration of snapping priority.

See [hou.SceneViewer.snappingPriority](SceneViewer.html#snappingPriority).

## Values 

`hou.snappingPriority.GeoEdge`

Edge between two GeoPoints

`hou.snappingPriority.GeoPoint`

Point on a geometry

`hou.snappingPriority.Midpoint`

Midpoint of a GeoEdge

`hou.snappingPriority.GeoPrim`

Primitive on a geometry

`hou.snappingPriority.Breakpoint`

Control point on a NURBS curve or surface

`hou.snappingPriority.GridPoint`

Point on the construction plane, reference plane, or on the grid in the
ortho/uv viewports

`hou.snappingPriority.GridEdge`

Edge of the construction plane, reference plane, or of the grid in the
ortho/uv viewports

`hou.snappingPriority.PrimGuidePoint`

Point on the guide geometry for a primitive sphere/tube/etc.

`hou.snappingPriority.PrimGuideEdge`

Edge on the guide geometry for a primitive sphere/tube/etc.

---

# hou.viewportAgentBoneDeform

_Kind: unknown_



[hou](index.html)

# hou.viewportAgentBoneDeform module

Enum for deforming agent quality

Defines the quality vs. performance tradeoff for deforming agent geometry.

## Values 

`hou.viewportAgentBoneDeform.Always`

Only use 1 bone to deform on all agent instances (the one with the most influence).

`hou.viewportAgentBoneDeform.Disabled`

Use up to 4 bones to deform the highest LOD agent instances, and 1 bone on all the reduced LOD instances.

`hou.viewportAgentBoneDeform.ReducedLOD`

Use up to 4 bones to deform on all agent instances.

---

# hou.viewportAgentWireframe

_Kind: unknown_



[hou](index.html)

# hou.viewportAgentWireframe module

Enum for agent wireframe mode display

The look of agents in wireframe mode.

## Values 

`hou.viewportAgentWireframe.Bone`

Agents are rendered as bone-based skeletons.

`hou.viewportAgentWireframe.Line`

Agents are rendered as line-based skeletons.

---

# hou.viewportBGImageView

_Kind: unknown_



[hou](index.html)

# hou.viewportBGImageView module

Background image view target for the viewport display options

Selects a view target when choosing which background image to edit in GeometryViewportSettings.

## Values 

`hou.viewportBGImageView.Perspective`

The 3D view not attached to a camera (“No cam”).

`hou.viewportBGImageView.Camera`

The 3D view looking through a camera.

`hou.viewportBGImageView.Top`

The orthographic top view.

`hou.viewportBGImageView.Front`

The orthographic front view.

`hou.viewportBGImageView.Right`

The orthographic right view.

`hou.viewportBGImageView.Bottom`

The orthographic bottom view.

`hou.viewportBGImageView.Back`

The orthographic back view.

`hou.viewportBGImageView.Left`

The orthographic left view.

`hou.viewportBGImageView.UV`

The UV texture viewport.

---

# hou.viewportClosureSelection

_Kind: unknown_



[hou](index.html)

# hou.viewportClosureSelection module

Viewport highlight of primitives with selected components

When components of a primitive are selected (points, vertices, edges), the primitive can be highlighted as well to indicate which primitives will be affected by the current selection.

## Values 

`hou.viewportClosureSelection.Hide`

Primitives are not highlighted.

`hou.viewportClosureSelection.HullPrimitives`

Only primitives whose points and edges reside on separate hull geometry will be highlighted when those are selected (NURBS surfaces, Bezier surfaces).

`hou.viewportClosureSelection.Show`

Highlight all primitives whose points, edges, or vertices belong to the current selection.

---

# hou.viewportColorScheme

_Kind: unknown_



[hou](index.html)

# hou.viewportColorScheme module

Viewport Color Schemes

List of available color schemes for the viewport.

## Values 

`hou.viewportColorScheme.Dark`

Solid black backaground.

`hou.viewportColorScheme.Grey`

Solid grey background.

`hou.viewportColorScheme.Light`

Light blue gradient background.

`hou.viewportColorScheme.DarkGrey`

Light blue gradient background.

---

# hou.viewportDOFBokeh

_Kind: unknown_



[hou](index.html)

# hou.viewportDOFBokeh module

Viewport Depth of Field Bokeh Shape

Defines the shape of the depth of field bokeh in the viewport.

## Values 

`hou.viewportDOFBokeh.NoBokeh`

No extra bokeh effect.

`hou.viewportDOFBokeh.Circular`

Circular or oval bokeh.

`hou.viewportDOFBokeh.Texture`

Shape defined by a texture (image file or COP).

---

# hou.viewportDefaultMaterial

_Kind: unknown_



[hou](index.html)

# hou.viewportDefaultMaterial module

The default material shader for the 3D viewer

This enum is used by `GeometryViewportSettings.setDefaultMaterialType()` to select the GLSL shader used when no materials are assigned to geometry.

## Values 

`hou.viewportDefaultMaterial.Simple`

An untextured material with variable roughness and color settings for diffuse, specular, emission, and ambient values.

`hou.viewportDefaultMaterial.MatCap`

A material that uses a MatCap texture (Material Capture) to define the lighting and shading of the surface rather than the lights in the scene.

---

# hou.viewportFogHeightMode

_Kind: unknown_



[hou](index.html)

# hou.viewportFogHeightMode module

Viewport fog layer modes

Defines the types of fog layering available for viewport fog.

## Values 

`hou.viewportFogHeightMode.Off`

No layering; fog is the same density regardless of height.

`hou.viewportFogHeightMode.Above`

Fog exists only above a given height.

`hou.viewportFogHeightMode.Below`

Fog exists only below a given height.

---

# hou.viewportFogQuality

_Kind: unknown_



[hou](index.html)

# hou.viewportFogQuality module

Viewport volume fog quality

Defines the quality settings for volumetric fog in the viewport.

## Values 

`hou.viewportFogQuality.Low`

Uses a small volume for fog lighting. Fast but low quality.

`hou.viewportFogQuality.Medium`

Uses a bigger volume for fog lighting. Balanced between quality and speed.

`hou.viewportFogQuality.High`

Uses a large volume for fog lighting. Slow but good quality.

`hou.viewportFogQuality.VeryHigh`

Uses a large volume for fog lighting. Slowest but best quality.

---

# hou.viewportGeometryInfo

_Kind: unknown_



[hou](index.html)

# hou.viewportGeometryInfo module

Geometry information display state

The state of the geometry information displayed in the lower right corner of the viewport. This information takes additional time to generate.

## Values 

`hou.viewportGeometryInfo.Off`

Do not show geometry information.

`hou.viewportGeometryInfo.SelectedOnly`

Only show information when a selection is present.

`hou.viewportGeometryInfo.AlwaysOn`

Always show information on the displayed geometry.

---

# hou.viewportGridRuler

_Kind: unknown_



[hou](index.html)

# hou.viewportGridRuler module

Enum for grid numbering on viewport grids.

Specifies where the grid numbering occurs on viewport grids.

## Values 

`hou.viewportGridRuler.Hide`

No grid numbers are displayed.

`hou.viewportGridRuler.MainAxis`

Numbers appear along the max axes at grid line intersections.

`hou.viewportGridRuler.GridPoints`

Numbers appear at grid line intersections.

---

# hou.viewportGuide

_Kind: unknown_



[hou](index.html)

# hou.viewportGuide module

Viewport guides

List of viewport guides that can be queried, enabled or disabled.

## Values 

`hou.viewportGuide.CameraMask`

The mask which dims out areas outside the camera aspect ratio.

`hou.viewportGuide.CurrentGeometry`

Geometry from the current modelling operator (SOP)

`hou.viewportGuide.DisplayNodes`

Geometry from the currently displayed modelling operator (SOP)

`hou.viewportGuide.FieldGuide`

`hou.viewportGuide.FillSelections`

Polygon selections are highlighted with a solid color rather than just an outline when in Wire-Over shading modes.

`hou.viewportGuide.FloatingGnomon`

Show the orientation axes in the lower left corner of the viewport.

`hou.viewportGuide.FollowSelection`

Show point or vertex markers when point or selection is active.

`hou.viewportGuide.GroupList`

Show the group list in the top right corner of the viewport.

`hou.viewportGuide.IKCriticalZone`

Show the critical zone for IK bones.

`hou.viewportGuide.NodeGuides`

Show any node guides that are available.

`hou.viewportGuide.NodeHandles`

Show any handles that are available.

`hou.viewportGuide.ObjectNames`

Show object names for visible objects.

`hou.viewportGuide.ObjectPaths`

Show full objects paths for visible objects. Object names must be displayed.

`hou.viewportGuide.ObjectSelection`

Show object selections.

`hou.viewportGuide.OriginGnomon`

Show the axes at the world origin.

`hou.viewportGuide.ParticleGnomon`

Show axes per particle.

`hou.viewportGuide.SafeArea`

Show the safe area overlay for broadcast.

`hou.viewportGuide.SelectableTemplates`

Show geometry from modelling operators with their selectable template flags set.

`hou.viewportGuide.ShowDrawTime`

Show the time to update and render the viewport.

`hou.viewportGuide.TemplateGeometry`

Show geometry from modelling operators with their template flags set.

`hou.viewportGuide.ViewPivot`

Show the camera pivot where tumbling will rotate about.

`hou.viewportGuide.XYPlane`

Show a grid along the XY plane.

`hou.viewportGuide.XZPlane`

Show a grid along the XZ plane.

`hou.viewportGuide.YZPlane`

Show a grid along the YZ plane.

---

# hou.viewportGuideFont

_Kind: unknown_



[hou](index.html)

# hou.viewportGuideFont module

Viewport font sizes for visualizer text

Font sizes for displaying text-based visualizers.

## Values 

`hou.viewportGuideFont.Tiny`

Tiny font.

`hou.viewportGuideFont.Small`

Small font.

`hou.viewportGuideFont.Medium`

The just right font.

`hou.viewportGuideFont.Large`

Largest font.

---

# hou.viewportHandleHighlight

_Kind: unknown_



[hou](index.html)

# hou.viewportHandleHighlight module

Handle highlight size

Highlight size when moving the mouse over a handle.

## Values 

`hou.viewportHandleHighlight.Off`

Don’t display any highlights.

`hou.viewportHandleHighlight.Small`

Show a half-width highlight.

`hou.viewportHandleHighlight.Normal`

Show a full highlight.

---

# hou.viewportHomeClipMode

_Kind: unknown_



[hou](index.html)

# hou.viewportHomeClipMode module

Automatic viewport clip plane adjustment during homing

Homing the viewport can adjust the viewport’s near and far clip planes to adapt to what is being homed onto, so that geometry is fully visible in the viewport.

## Values 

`hou.viewportHomeClipMode.Neither`

No clip planes are adjusted.

`hou.viewportHomeClipMode.NearOnly`

Only the near clip plane is adjusted. Far is left as is.

`hou.viewportHomeClipMode.FarOnly`

Only the far clip plane is adjusted. Near is left as is.

`hou.viewportHomeClipMode.NearAndFar`

Both clip planes are adjusted.

---

# hou.viewportLighting

_Kind: unknown_



[hou](index.html)

# hou.viewportLighting module

Lighting modes for the viewport

The viewport renderer supports several global lighting modes, from no lighting whatsoever to full lighting with shadows.

## Values 

`hou.viewportLighting.Off`

No lighting, constant shaded.

`hou.viewportLighting.Headlight`

Basic lighting from a single directional light defined in the display options.

`hou.viewportLighting.Normal`

Good quality lighting from up to 10 basic lights (area lights modeled as point lights, limited environment lights).

`hou.viewportLighting.HighQuality`

High quality lighting from an unlimited number of lights including area, geometry, environment and ambient occlusion.

`hou.viewportLighting.HighQualityWithShadows`

High quality lighting with shadows.

---

# hou.viewportMaterialUpdate

_Kind: unknown_



[hou](index.html)

# hou.viewportMaterialUpdate module

Enum for the update frequency of viewport material assignments

When material assignments are re-evaluated for a displayed object.

## Values 

`hou.viewportMaterialUpdate.Always`

Update assignments whenever needeed.

`hou.viewportMaterialUpdate.Manual`

Only update assignments when **Update Materials** is pressed.

`hou.viewportMaterialUpdate.OffForPlayback`

Update assignments whenever needed, but not during playback.

---

# hou.viewportPackedBoxMode

_Kind: unknown_



[hou](index.html)

# hou.viewportPackedBoxMode module

Enum for the culled packed geometry display mode.

Defines how culled packed primitives are displayed in the viewport.

## Values 

`hou.viewportPackedBoxMode.NoDisplay`

Culled packed primitives are not displayed at all.

`hou.viewportPackedBoxMode.Wireframe`

A wireframe bounding box replaces the packed primitive.

`hou.viewportPackedBoxMode.Shaded`

A shaded bounding box replaces the packed primitive.

`hou.viewportPackedBoxMode.CurrentShadingMode`

A bounding box replaces the packed primitive, drawn wireframe in wireframe shading modes and shaded otherwise.

---

# hou.viewportParticleDisplay

_Kind: unknown_



[hou](index.html)

# hou.viewportParticleDisplay module

Viewport display option for particle display visualization.

Specifies the visualization for particles and points in the viewport.

## Values 

`hou.viewportParticleDisplay.Points`

Fixed size points in screen space.

`hou.viewportParticleDisplay.Lines`

Points with streaks indicating velocity.

`hou.viewportParticleDisplay.Pixels`

Single pixel particle (fixed size)

`hou.viewportParticleDisplay.Discs`

Circular disc, variable world size.

`hou.viewportParticleDisplay.Spheres`

Spheres which have material assignments and lighting, variable world size.

---

# hou.viewportShadowQuality

_Kind: unknown_



[hou](index.html)

# hou.viewportShadowQuality module

The quality of shadows produced in the viewport

The viewport renderer can do various amounts of shadowmap sampling to produce a higher quality result.

## Values 

`hou.viewportShadowQuality.Point`

Area lights are treated as point lights when generating and sampling shadow maps. This is the fastest option.

`hou.viewportShadowQuality.PointAA`

Do some antialiasing of shadow edges. Treat area lights as point lights when generating and sampling shadow maps.

`hou.viewportShadowQuality.Area`

Area lights generate multiple shadow maps which are sampled to generate an approximation of a blurred shadow from an area source.

`hou.viewportShadowQuality.AreaAA`

Area lights generate multiple maps and antialias the shadow lookups.

---

# hou.viewportStandInGeometry

_Kind: unknown_



[hou](index.html)

# hou.viewportStandInGeometry module

Replacement geometry for instances culled in the viewport.

When using point instancing, instances can be culled because of the
**Point Instancing Percent**, or the **Instancing Limit** display
options. Culled instances can be replaced by a marker or bounding box,
or completely hidden.

## Values 

`hou.viewportStandInGeometry.DisplayOff`

Don’t show anything for culled instances.

`hou.viewportStandInGeometry.LocationMarker`

Show a point marker at the local space origin of the instance.

`hou.viewportStandInGeometry.BoundingBox`

Show the bounding box of the culled instance.

---

# hou.viewportStereoMode

_Kind: unknown_



[hou](index.html)

# hou.viewportStereoMode module

Stereoscopic viewport display modes

The stereoscopic viewport display modes available when viewing through a stereo camera rig.

## Values 

`hou.viewportStereoMode.Anaglyph`

Anaglyph display of left/right as red/cyan.

`hou.viewportStereoMode.HorizontalInterlace`

Interlace left and right on alternating scanlines. Only useful for 3D monitors which support this.

`hou.viewportStereoMode.HorizontalInterlaceReverse`

Interlace left and right on alternating scanlines, swapping which scanlines are used for left and right.

`hou.viewportStereoMode.QuadBufferGL`

Use OpenGL quad buffer stereo, generally only available on professional cards.

---

# hou.viewportTextureDepth

_Kind: unknown_



[hou](index.html)

# hou.viewportTextureDepth module

Enum for the viewport texture bit depth limit

Specifies the maximum bit depth that can be used for textures in the viewport.

## Values 

`hou.viewportTextureDepth.Compressed8`

Compressed, 8b SDR texture format. Smallest memory use.

`hou.viewportTextureDepth.Fixed8`

8b SDR texture format. Good balance between memory and quality.

`hou.viewportTextureDepth.FullHDR`

16b HDR texture format. Excellent dynamic range, but more memory use and slower texturing performance.

`hou.viewportTextureDepth.HDR16`

32b HDR texture format. Extreme dynamic range, but very high memory use and slow texturing performance. Use with care.

---

# hou.viewportTransparency

_Kind: unknown_



[hou](index.html)

# hou.viewportTransparency module

Transparency rendering quality for the viewport

Quality levels for rendering objects with transparency in the viewport.

## Values 

`hou.viewportTransparency.Cutout`

Fast test to render the transparent pixel as opaque (>0) or to discard it (0). This can be used for texture cards such as leaves. This doesn’t require an additional pass for transparency.

`hou.viewportTransparency.Low`

Render transparent pixels in a separate pass. Only the front-most transparent pixel is rendered.

`hou.viewportTransparency.Medium`

Render transparent pixels in an Order-Independent buffer of 8 samples, which is then sorted and composited together to do multi-layer transparency for up to 8 layers of overlapping transparency.

`hou.viewportTransparency.High`

Render transparent pixels in an Order-Independent buffer of 16 samples, which is then sorted and composited together to do multi-layer transparency for up to 16 layers of overlapping transparency.

---

# hou.viewportVisualizerCategory

_Kind: unknown_



[hou](index.html)

# hou.viewportVisualizerCategory module

Enumeration of the different categories of viewport visualizers.

## Values 

`hou.viewportVisualizerCategory.Common`

Viewport visualizers in the common category are available across all scene files.

`hou.viewportVisualizerCategory.Scene`

Viewport visualizers in the scene category are saved to the scene file and are only available in the specific scene file in which they are created or saved.

`hou.viewportVisualizerCategory.Node`

Node visualizers are installed on individual nodes in Houdini and have a limited scope.

---

# hou.viewportVisualizerEventType

_Kind: unknown_



[hou](index.html)

# hou.viewportVisualizerEventType module

Enumeration of types of events that can happen to viewport visualizers.

Viewport visualizer callbacks let you run code when events occur on visualizers in individual categories. See [hou.viewportVisualizers.addEventCallback](viewportVisualizers.html#addEventCallback).

For all event types, the callback is called with an `event_type` keyword argument (containing one of the values below, indicating the type of event that occurred).

Some event types pass additional keyword arguments to the callback function, as noted below.

## Values 

`hou.viewportVisualizerEventType.VisualizerCreated`

Runs after a new visualizer is created.

**Extra keyword argument**: `visualizer` ([hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
"))

`hou.viewportVisualizerEventType.VisualizerDeleted`

Runs *after* a visualizer has been removed from a category, but *before* it has been deleted. You cannot cancel the deletion.

**Extra keyword argument**: `visualizer` ([hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
"))

`hou.viewportVisualizerEventType.VisualizerMountChanged`

Runs after a visualizer setting related to its mount, like the name or the scope, has changed.

**Extra keyword argument**: `visualizer` ([hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
"))

`hou.viewportVisualizerEventType.VisualizerParmsChanged`

Runs after a visualizer’s parameters have changed.

**Extra keyword argument**: `visualizer` ([hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
"))

`hou.viewportVisualizerEventType.VisualizerFlagsChanged`

Runs after a visualizer’s flags have changed.

**Extra keyword argument**: `visualizer` ([hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
"))

`hou.viewportVisualizerEventType.VisualizerActiveChanged`

Runs after a visualizer’s active state has changed.

**Extra keyword argument**: `visualizer` ([hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
"))

`hou.viewportVisualizerEventType.CategoryActiveChanged`

Runs after a visualizer category’s active state has changed.

**Extra keyword argument**: `category` ([hou.ViewportVisualizerCategory](ViewportVisualizerCategory.html))
**Extra keyword argument**: `category_node` ([hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini."))

`hou.viewportVisualizerEventType.CategoryDeleted`

Runs after a visualizer category has been destroyed.

**Extra keyword argument**: `category` ([hou.ViewportVisualizerCategory](ViewportVisualizerCategory.html))
**Extra keyword argument**: `category_node` ([hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini."))

---

# hou.viewportVisualizerScope

_Kind: unknown_



[hou](index.html)

# hou.viewportVisualizerScope module

Enumeration of the different scopes of viewport visualizers.

## Values 

`hou.viewportVisualizerScope.NodeOnly`

The visualizer affects only the geometry produced by the node on which it is installed. This value only applies to visualizers in the [hou.viewportVisualizerCategory.Node](viewportVisualizerCategory.html#Node) category.

`hou.viewportVisualizerScope.SameNetworkTypeDescendents`

The visualizer affects only the geometries produced by the node and its descendent nodes of the same network type. This value only applies to visualizers in the [hou.viewportVisualizerCategory.Node](viewportVisualizerCategory.html#Node) category.

`hou.viewportVisualizerScope.AllDescendents`

The visualizer affects the geometries produced by the node and its descendent nodes regardless of the network type. This value only applies to visualizers in the [hou.viewportVisualizerCategory.Node](viewportVisualizerCategory.html#Node) category.

`hou.viewportVisualizerScope.Global`

The visualizer affects any geometry that is displayed in the viewport. This value only applies to visualizers in the [hou.viewportVisualizerCategory.Common](viewportVisualizerCategory.html#Common) and [hou.viewportVisualizerCategory.Scene](viewportVisualizerCategory.html#Scene) categories.

---

# hou.viewportVisualizers

_Kind: unknown_



[hou](index.html)

# hou.viewportVisualizers module

Module containing viewport visualizer functionality.

## Functions 

`visualizers(category=hou.viewportVisualizerCategory.Common, node=None)` → tuple of [hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
")

Return a tuple of viewport visualizers registered with Houdini for the given category.

The `category` argument must be a [hou.viewportVisualizerCategory](viewportVisualizerCategory.html "Enumeration of the different categories of viewport visualizers.") enum value. If the category is set to Node, then the `node` argument must be specified.

Raise `TypeError` if the category is set to Common or Scene and the `node` argument is also set.
Raise `TypeError` if the category is set to Node and the `node` argument is set to None.

Return a tuple of viewport visualizers registered with Houdini for the given category.

`visualizerBySessionId(session_id)` → [hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
")

Given a visualizer’s session id, return a ViewportVisualizer object. Return None if the id does not correspond to a valid visualizer.

Note

This function is for internal use by Houdini and isn’t usually necessary for scripting Houdini or creating tools.

Given a visualizer’s session id, return a ViewportVisualizer object.

`createVisualizer(type, category=hou.viewportVisualizerCategory.Common, node=None)` → [hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
")

Create a new viewport visualizer for the specified type.

The `type` argument must be a [hou.ViewportVisualizerType](ViewportVisualizerType.html "
Represents a viewport visualizer type.
"). You can retrieve a visualizer type by calling [hou.viewportVisualizers.types](viewportVisualizers.html#types) or [hou.viewportVisualizers.type](viewportVisualizers.html#type).

The `category` argument must be a [hou.viewportVisualizerCategory](viewportVisualizerCategory.html "Enumeration of the different categories of viewport visualizers.") enum value. If the category is set to Node, then the `node` argument must be specified.

Raise `TypeError` if the category is set to Common or Scene and the `node` argument is also set.
Raise `TypeError` if the category is set to Node and the `node` argument is set to None.

Create a new viewport visualizer for the specified type.

`copyVisualizer(source)` → [hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
")

Create a duplicate of the specified source visualizer.

Create a duplicate of the specified source visualizer.

`types()` → tuple of [hou.ViewportVisualizerType](ViewportVisualizerType.html "
Represents a viewport visualizer type.
")

Return a tuple of visualizer types registered with Houdini.

Return a tuple of visualizer types registered with Houdini.

`type(name)` → [hou.ViewportVisualizerType](ViewportVisualizerType.html "
Represents a viewport visualizer type.
")

Return the visualizer type registered with the specified name. Return None
if no such type exists.

Return the visualizer type registered with the specified name.

`isCategoryActive(category, node=None, viewport=None)` → `bool`

Return True if the visualizer category is active and False otherwise. For Common and Scene categories return True if it is active for the specified viewport. The `viewport` argument must be a [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.").

Raise `TypeError` if `category` is set to Common or Scene and the `node` argument is also set.
Raise `TypeError` if `category` is set to Node and the `node` argument is set to None.
Raise `TypeError` if both the `node` and `viewport` arguments are set. Node visualizers are either active in all viewports or none of them. They cannot be activated for a specific viewport.

Return True if the visualizer category is active and False otherwise.

`setIsCategoryActive(on, category, node=None, viewport=None)` → `bool`

Set the activation state of the specified visualizer category. For Common and Scene categories the activation state must be set for a specific viewport. The `viewport` argument must be a [hou.GeometryViewport](GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.").

Raise `TypeError` if `category` is set to Common or Scene and the `node` argument is also set.
Raise `TypeError` if `category` is set to Node and the `node` argument is set to None.
Raise `TypeError` if both the `node` and `viewport` arguments are set. Node visualizers are either active in all viewports or none of them. They cannot be activated for a specific viewport.

Set the activation state of the specified visualizer category.

`addEventCallback(event_types, callback, category=hou.viewportVisualizerCategory.Common, node=None)`

Register a Python callback that Houdini will call whenever a particular action, or event, occurs related to a particular visualizer category.

`event_types`

A sequence of [hou.viewportVisualizerEventType](viewportVisualizerEventType.html "Enumeration of types of events that can happen to viewport visualizers.") enumeration values describing the event types that will cause Houdini to call the `callback` function.

`callback`

A callable Python object, such as a function or bound method. Houdini will call this function whenever one of the event types in `event_types` occurs.

Houdini calls the function with an `event_type` keyword argument containing the [hou.nodeEventType](nodeEventType.html "Enumeration of types of events that can happen to nodes.") value corresponding to the event that triggered the callback.

Houdini will pass additional keyword arguments depending on the event type. For example, in a callback for the `VisualizerParmsChanged` event, Houdini will pass a `visualizer` keyword argument containing a [hou.ViewportVisualizer](ViewportVisualizer.html "
Represents a viewport visualizer.
") reference to the visualizer that changed. See [hou.viewportVisualizerEventType](viewportVisualizerEventType.html "Enumeration of types of events that can happen to viewport visualizers.") for the extra arguments (if any) passed for each event type.

You can add `**kwargs` to the argument list to accept all keyword arguments, to allow the same callback to be used for different events, or to be safe from future changes:

```
def event_callback(event_type, **kwargs):
    ...
```

Note

If you try to add the exact same callback function more than once, Houdini will still only call the function only once in response to an event. However, it may be useful to “add” the same function if you want to register it with different `event_types`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the `event_types` list argument is
empty.

The following example shows to set up a function that’s called whenever any parameter on a visualizer in the Common category changes:

```
def parm_changed(event_type, **kwargs):
    print("The parms have changed on ", kwargs['visualizer'])

hou.viewportVisualizers.addEventCallback((hou.viewportVisualizerEventType.VisualizeParmsChanged.NameChanged, ), parm_changed)
```

See also [hou.viewportVisualizers.removeEventCallback](viewportVisualizers.html#removeEventCallback) and [hou.viewportVisualizers.removeAllEventCallbacks](viewportVisualizers.html#removeAllEventCallbacks).

Register a Python callback that Houdini will call whenever a particular action, or event, occurs related to a particular visualizer category.

`removeEventCallback(event_types, callback, category=hou.viewportVisualizerCategory.Common, node=None)`

Given a callback that was previously added on this category and a sequence
of [hou.viewportVisualizerEventType](viewportVisualizerEventType.html "Enumeration of types of events that can happen to viewport visualizers.") enumerated values, remove those event
types from the set of event types for the callback. If the remaining set
of event types is empty, the callback will be removed entirely from this
node.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback had not been previously
added.

See [hou.viewportVisualizers.addEventCallback](viewportVisualizers.html#addEventCallback) for more information.

Given a callback that was previously added on this category and a sequence
of hou.viewportVisualizerEventType enumerated values, remove those event
types from the set of event types for the callback.

`removeAllEventCallbacks(category=hou.viewportVisualizerCategory.Common, node=None)`

Remove all event callbacks for all event types from this category.

See [hou.viewportVisualizers.addEventCallback](viewportVisualizers.html#addEventCallback) for more information.

Remove all event callbacks for all event types from this category.

`eventCallbacks(category=hou.viewportVisualizerCategory.Common, node=None)` → `tuple` of (`tuple` of [hou.viewportVisualizersEvent](viewportVisualizersEvent.html), callback)

Return a tuple of all the Python callbacks that have been registered with
this category with calls to [hou.viewportVisualizers.addEventCallback](viewportVisualizers.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with
this category with calls to hou.viewportVisualizers.addEventCallback.

---

# hou.viewportVolumeBSplines

_Kind: unknown_



[hou](index.html)

# hou.viewportVolumeBSplines module

Display options for viewport volume sampling quality

When displaying fog volumes, the viewport can sample the underlying textures
using either fast trilinear interpolation or slower (but smoother) b-spline
interpolation. This enumeration contains the various sampling modes supported
by the viewport.

Note

The equivalent setting in the
[viewport display options](../../ref/windows/displayopts_3d.html) can be found in the
**Geometry** tab and is labelled **Volume Filtering**.

## Values 

`hou.viewportVolumeBSplines.Off`

The viewport will never use higher-order volume interpolation. This is the
fastest to draw, but low resolution volumes may appear blocky in the
viewport.

`hou.viewportVolumeBSplines.NonInteractive`

The viewport will use the higher-order interpolation when not interacting
with the viewport. This mode falls back to linear interpolation while
interacting with the viewport to speed up draws.

`hou.viewportVolumeBSplines.On`

The viewport will always use higher-order volume interpolation. This is the
slowest, highest quality option.

---

# hou.viewportVolumeQuality

_Kind: unknown_



[hou](index.html)

# hou.viewportVolumeQuality module

Display options for viewport volume rendering quality

Volume display in the viewport can be an expensive drawing operation. The
volume quality can be adjusted to provide better viewport performance or
better volume quality.

## Values 

`hou.viewportVolumeQuality.VeryLow`

Quick volume preview.

`hou.viewportVolumeQuality.Low`

Minor quality loss for performance.

`hou.viewportVolumeQuality.Normal`

Balanced quality/performance setting.

`hou.viewportVolumeQuality.High`

Jittered, high quality volume with more passes.

---
