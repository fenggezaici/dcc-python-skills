# Radial menus

# hou.RadialItem

_Kind: unknown_



[hou](index.html)

# hou.RadialItem class

|  |  |
| --- | --- |
| Inheritance | - **hou.RadialItem**   - [hou.RadialScriptItem](RadialScriptItem.html)   - [hou.RadialSubmenu](RadialSubmenu.html) |

## Methods 

`type()` → [hou.radialItemType](radialItemType.html "Enumeration of types for radial menu items in Houdini.")

Returns this radial menu item’s type.

Returns this radial menu item’s type.

`destroy()`

This method is deprecated, and it has no effect. To remove an item from
a submenu, use [hou.ui.RadialSubmenu.remove](ui/RadialSubmenu.html#remove) instead. To unregister
a top-level menu, use [hou.ui.RadialMenu.destroy](ui/RadialMenu.html#destroy).

This method is deprecated, and it has no effect.

|  |  |
| --- | --- |
| See also | - [hou.ui.RadialMenu](ui/RadialMenu.html) - [hou.ui.RadialScriptItem](ui/RadialScriptItem.html) - [hou.ui.RadialSubmenu](ui/RadialSubmenu.html) |

---

# hou.RadialMenu

_Kind: unknown_



[hou](index.html)

# hou.RadialMenu class

|  |  |
| --- | --- |
| Inheritance | - [hou.RadialItem](RadialItem.html)  - [hou.RadialSubmenu](RadialSubmenu.html)  - **hou.RadialMenu** |

- Use [hou.ui.radialMenus](ui.html#radialMenus) or [hou.ui.radialMenu](ui.html#radialMenu) to get a reference to an existing menu.
- Use [hou.ui.createRadialMenu](ui.html#createRadialMenu) to create a new menu.

## Methods 

`name()` → `str`

Returns this radial menu’s name.

Returns this radial menu’s name.

`destroy()`

Deletes this radial menu. The menu will be unregistered.

Deletes this radial menu.

`categories()` → `str`

Returns a comma separated list of this radial menu’s categories.

Returns a comma separated list of this radial menu’s categories.

`setCategories(categories)`

Sets this radial menu’s categories (specified as a comma separated list).

Sets this radial menu’s categories (specified as a comma separated list).

`sourceFile()` → `str`

Returns the name of the file from which this radial menu was loaded or saved.

Returns the name of the file from which this radial menu was loaded or saved.

`save(filename)`

Saves this radial menu to the specified file.

Saves this radial menu to the specified file.

`root()` → [hou.RadialItem](RadialItem.html)

Returns the root menu item. For regular menus, [hou.ui.RadialSubmenu](ui/RadialSubmenu.html) will
be returned. For script menus, [hou.ui.RadialScriptItem](ui/RadialScriptItem.html) will be returned.

Returns the root menu item.

`label()` → `str`

This method is deprecated. Use `root().label()` instead

This method is deprecated.

`setLabel()`

This method is deprecated. Use `root().setLabel()` instead

This method is deprecated.

`shortcut()` → `str`

This method is deprecated. Use `root().shortcut()` instead

This method is deprecated.

`setShortcut()`

This method is deprecated. Use `root().setShortcut()` instead

This method is deprecated.

`item([Hom:hou.radialItemLocation])` → [hou.RadialItem](RadialItem.html)

This method is deprecated. Use `root().item()` instead.
Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the root is a script menu.

This method is deprecated.

`items()` → `dict` of [hou.radialItemLocation](radialItemLocation.html "Enumeration of locations for radial menu items in Houdini.") to [hou.RadialItem](RadialItem.html)

This method is deprecated. Use `root().items()` instead
Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the root is a script menu.

This method is deprecated.

`createSubmenu([Hom:hou.radialItemLocation], label=None)` → [hou.RadialSubmenu](RadialSubmenu.html)

This method is deprecated. Use `root().createSubmenu()` instead.
Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the root is a script menu.

This method is deprecated.

`createScriptItem([Hom:hou.radialItemLocation], label=None, icon=None, check=None, script=None)` → [hou.RadialScriptItem](RadialScriptItem.html)

This method is deprecated. Use `root().createScriptItem()` instead.
Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if the root is a script menu.

This method is deprecated.

## Methods from [hou.RadialItem](RadialItem.html) 

`type()` → [hou.radialItemType](radialItemType.html "Enumeration of types for radial menu items in Houdini.")

Returns this radial menu item’s type.

Returns this radial menu item’s type.

## Methods from [hou.RadialSubmenu](RadialSubmenu.html) 

`remove([Hom:hou.radialItemLocation])`

Removes the radial menu item at the specified location.

Removes the radial menu item at the specified location.

|  |  |
| --- | --- |
| See also | - [hou.ui.radialMenu](ui.html#radialMenu) - [hou.ui.radialMenus](ui.html#radialMenus) - [hou.ui.createRadialMenu](ui.html#createRadialMenu) - [hou.RadialItem](RadialItem.html) - [hou.RadialSubmenu](RadialSubmenu.html) - [hou.RadialScriptItem](RadialScriptItem.html) |

---

# hou.RadialScriptItem

_Kind: unknown_



[hou](index.html)

# hou.RadialScriptItem class

|  |  |
| --- | --- |
| Inheritance | - [hou.RadialItem](RadialItem.html)  - **hou.RadialScriptItem** |

## Methods 

`isSubmenu()` → `bool`

Returns whether this item is a submenu or action.

Returns whether this item is a submenu or action.

`label()` → `str`

Returns this radial menu item’s label.

Returns this radial menu item’s label.

`setLabel()`

Sets this radial menu item’s label.

Sets this radial menu item’s label.

`icon()` → `str`

Returns this radial menu item’s icon.

Returns this radial menu item’s icon.

`setIcon()`

Sets this radial menu item’s icon.

Sets this radial menu item’s icon.

`check()` → `str`

Returns a Python expression used to determine the radial menu item’s
checked state.

Returns a Python expression used to determine the radial menu item’s
checked state.

`setCheck()`

Sets the Python expression used to determine the radial menu item’s
checked state.

Sets the Python expression used to determine the radial menu item’s
checked state.

`script()` → `str`

Returns Python code that will be run when the radial menu item is activated.

Returns Python code that will be run when the radial menu item is activated.

`setScript()`

Sets the Python code that will be run when the radial menu item is
activated.

Sets the Python code that will be run when the radial menu item is
activated.

`shortcut()` → `str`

Returns a string description of the shortcut for selecting this radial menu
item.

Returns a string description of the shortcut for selecting this radial menu
item.

`setShortcut()`

Sets the shortcut for selecting this radial menu item.

Sets the shortcut for selecting this radial menu item.

`setActionCallback()`

Sets the callback that will be used this menu item is selected.

For dynamic menus (i.e., `self.isSubmenu()` must be `True`),
`radialmenu.setRadialMenu()` may be called in side the function.
Alternatively, either [hou.ui.injectRadialItem](ui/injectRadialItem.html) or
[hou.ui.injectRadialMenu](ui/injectRadialMenu.html) should be called to dynamically
populate the menu.

Note that this is only applicable to temporary items created via
[hou.ui.createRadialItem](ui/createRadialItem.html). For registered menu items, the script text
will be used.

Sets the callback that will be used this menu item is selected.

`setCheckCallback()`

Sets the callback to determine the item’s checked state. This is only
used if the item is an action (i.e., `self.isSubmenu()` returns `False`).

Note that this is only applicable to temporary items created via
[hou.ui.createRadialItem](ui/createRadialItem.html). For registered menu items, the script text
will be used.

Sets the callback to determine the item’s checked state.

## Methods from [hou.RadialItem](RadialItem.html) 

`type()` → [hou.radialItemType](radialItemType.html "Enumeration of types for radial menu items in Houdini.")

Returns this radial menu item’s type.

Returns this radial menu item’s type.

`destroy()`

This method is deprecated, and it has no effect. To remove an item from
a submenu, use [hou.ui.RadialSubmenu.remove](ui/RadialSubmenu.html#remove) instead. To unregister
a top-level menu, use [hou.ui.RadialMenu.destroy](ui/RadialMenu.html#destroy).

This method is deprecated, and it has no effect.

---

# hou.RadialSubmenu

_Kind: unknown_



[hou](index.html)

# hou.RadialSubmenu class

|  |  |
| --- | --- |
| Inheritance | - [hou.RadialItem](RadialItem.html)  - **hou.RadialSubmenu**   - [hou.RadialMenu](RadialMenu.html) |

## Methods 

`label()` → `str`

Returns this submenu’s label.

Returns this submenu’s label.

`setLabel()`

Sets this submenu’s label.

Sets this submenu’s label.

`shortcut()` → `str`

Returns a string description of the shortcut for selecting this submenu.

Returns a string description of the shortcut for selecting this submenu.

`setShortcut()`

Sets the shortcut for selecting this submenu.

Sets the shortcut for selecting this submenu.

`remove([Hom:hou.radialItemLocation])`

Removes the radial menu item at the specified location.

Removes the radial menu item at the specified location.

`item([Hom:hou.radialItemLocation])` → [hou.RadialItem](RadialItem.html)

Returns the radial menu item at the specified location.
Returns `None` if no radial menu item exists at the specified location.

Returns the radial menu item at the specified location.

`items()` → `dict` of [hou.radialItemLocation](radialItemLocation.html "Enumeration of locations for radial menu items in Houdini.") to [hou.RadialItem](RadialItem.html)

Returns a dict mapping radial item locations to radial menu items.

Returns a dict mapping radial item locations to radial menu items.

`createSubmenu([Hom:hou.radialItemLocation], label=None)` → [hou.RadialSubmenu](RadialSubmenu.html)

Creates a submenu at the specified location (replacing any existing radial
menu item) and initializing the submenu’s label. The new submenu is
returned.

Creates a submenu at the specified location (replacing any existing radial
menu item) and initializing the submenu’s label.

`createScriptItem([Hom:hou.radialItemLocation], label=None, icon=None, check=None, script=None)` → [hou.RadialScriptItem](RadialScriptItem.html)

Creates a script item at the specified location (replacing any existing
radial menu item) and initializing the script item’s label, icon,
expression specifying the checked state, and script executed when the item
is activated. The new script item is returned.

Creates a script item at the specified location (replacing any existing
radial menu item) and initializing the script item’s label, icon,
expression specifying the checked state, and script executed when the item
is activated.

## Methods from [hou.RadialItem](RadialItem.html) 

`type()` → [hou.radialItemType](radialItemType.html "Enumeration of types for radial menu items in Houdini.")

Returns this radial menu item’s type.

Returns this radial menu item’s type.

`destroy()`

This method is deprecated, and it has no effect. To remove an item from
a submenu, use [hou.ui.RadialSubmenu.remove](ui/RadialSubmenu.html#remove) instead. To unregister
a top-level menu, use [hou.ui.RadialMenu.destroy](ui/RadialMenu.html#destroy).

This method is deprecated, and it has no effect.

---

# hou.radialItemLocation

_Kind: unknown_



[hou](index.html)

# hou.radialItemLocation module

Enumeration of locations for radial menu items in Houdini.

## Values 

`hou.radialItemLocation.Top`

Specifies top location of a radial menu item.

`hou.radialItemLocation.TopLeft`

Specifies top left location of a radial menu item.

`hou.radialItemLocation.Left`

Specifies left location of a radial menu item.

`hou.radialItemLocation.BottomLeft`

Specifies bottom left location of a radial menu item.

`hou.radialItemLocation.Bottom`

Specifies bottom location of a radial menu item.

`hou.radialItemLocation.BottomRight`

Specifies bottom right location of a radial menu item.

`hou.radialItemLocation.Right`

Specifies right location of a radial menu item.

`hou.radialItemLocation.TopRight`

Specifies top right location of a radial menu item.

---

# hou.radialItemType

_Kind: unknown_



[hou](index.html)

# hou.radialItemType module

Enumeration of types for radial menu items in Houdini.

## Values 

`hou.radialItemType.Script`

Specifies a script radial menu item.

`hou.radialItemType.Submenu`

Specifies a submenu radial menu item.

---
