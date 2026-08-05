# viewer

# hou.promptMessageType

_Kind: unknown_



[hou](index.html)

# hou.promptMessageType module

Viewport Prompt Message Type

Defines the type of messages that can be used with [hou.SceneViewer.setPromptMessage](SceneViewer.html#setPromptMessage).

## Values 

`hou.promptMessageType.Error`

Specifies an error message displayed in bold red.

`hou.promptMessageType.Message`

Specifies a regular message displayed in black.

`hou.promptMessageType.Prompt`

Specifies a prompt message displayed in bold blue.

`hou.promptMessageType.Warning`

Specifies a warning message displayed in bold yellow.

---

# hou.scenePrimMask

_Kind: unknown_



[hou](index.html)

# hou.scenePrimMask module

Scene Graph Selection Mask

Defines the primitive types that can be selected by
`SceneViewer.selectSceneGraph()` if the caller wishes to override the current
scene viewer selection mask.

## Values 

`hou.scenePrimMask.All`

All primitive types can be selected.

`hou.scenePrimMask.Camera`

Only camera primitive types can be selected.

`hou.scenePrimMask.Geometry`

Only geometry primitive types can be selected.

`hou.scenePrimMask.Light`

Only light primitive types can be selected.

`hou.scenePrimMask.LightAndCamera`

Only light and camera primitive types can be selected.

`hou.scenePrimMask.ViewerSetting`

Use the viewer setting for the primitive selection mask (default).

---

# hou.snapSelectionMode

_Kind: unknown_



[hou](index.html)

# hou.snapSelectionMode module

Filter for primitive snapping in the LOPs viewer

Restricts the primitives that can be snapped to by their selection status. This only affects the LOP viewer.

## Values 

`hou.snapSelectionMode.SnapToAll`

Snapping is not restricted by selection; all primitives can be snapped.

`hou.snapSelectionMode.SnapToSelected`

Restrict snapping to only selected primitives. This can be useful to picking a pivot point on a primitive.

`hou.snapSelectionMode.SnapToNonSelected`

Restrict snapping to only non-selected primtives. This is normally used when transforming a selection, to avoid self-snapping.

---
