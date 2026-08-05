# Cooking

# hou.setUpdateMode()

_Kind: unknown_



[hou](index.html)

# hou.setUpdateMode HOM function

Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
displayed in the status bar.

`updateModeSetting()` → [hou.updateMode](updateMode.html "Enumeration of interface update modes.") enum value

Set Houdini’s cook update mode to a [hou.updateMode](updateMode.html "Enumeration of interface update modes.") enumerated value.
See [hou.updateModeSetting()](updateModeSetting.html "Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
displayed in the status bar.") for more information.

---

# hou.updateMode

_Kind: unknown_



[hou](index.html)

# hou.updateMode module

Enumeration of interface update modes.

See [hou.updateModeSetting()](updateModeSetting.html "Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
displayed in the status bar.").

## Values 

`hou.updateMode.AutoUpdate`

`hou.updateMode.OnMouseUp`

`hou.updateMode.Manual`

---

# hou.updateModeSetting()

_Kind: unknown_



[hou](index.html)

# hou.updateModeSetting HOM function

Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
displayed in the status bar.

`updateModeSetting()` → [hou.updateMode](updateMode.html "Enumeration of interface update modes.") enum value

Houdini’s update mode determines when it will recook its nodes after you
make parameter changes. When it is Auto Update, it will recook whenever
any parameter changes. When it is On Mouse Up, it will not recook while
you are tuning a parameter with a viewport or ladder handle until you
release the mouse. When it is Manual, it will only recook when you press
the update button in the status bar.

Note that this function is named updateModeSetting because
[hou.updateMode](updateMode.html "Enumeration of interface update modes.") refers to the submodule containing enumeration values.
This function used to be in the [hou.ui](ui.html "Module containing user interface related functions.") submodule, but it was moved
into the main `hou` module because it also applies to a non-graphical
Houdini.

```
>>> # Prevent Houdini from cooking any nodes.
>>> hou.setUpdateMode(hou.updateMode.Manual)
>>> hou.updateModeSetting()
hou.updateMode.Manual
```

|  |  |
| --- | --- |
| See also | - [hou.setUpdateMode()](setUpdateMode.html) - [hou.ui.triggerUpdate](ui.html#triggerUpdate) |

---
