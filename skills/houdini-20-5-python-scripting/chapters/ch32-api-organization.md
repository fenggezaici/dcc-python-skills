# Organization

# hou.ApexStickyNote

_Kind: unknown_



[hou](index.html)

# hou.ApexStickyNote class

Represents a sticky note in an APEX network.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - [hou.StickyNote](StickyNote.html)  - **hou.ApexStickyNote** |

## 

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

## Methods from [hou.StickyNote](StickyNote.html) 

`destroy()`

Remove and delete the sticky note.

Remove and delete the sticky note.

`drawBackground()` → `bool`

Returns whether the sticky note will draw a colored background and title
bar.

Returns whether the sticky note will draw a colored background and title
bar.

`isMinimized()` → `bool`

Returns whether the sticky note is minimized.

Returns whether the sticky note is minimized.

`minimizedSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
minimized.

`resize(vector2)`

Resizes a sticky note by the increments in the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").
Use `setSize()` to set the note’s absolute size.

Resizes a sticky note by the increments in the given hou.Vector2.

`restoredSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
not minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
not minimized.

`setBounds(bounds)`

Sets the size and position of this sticky note to the given
[hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") `bounds` argument. Equivalent to calling `setSize`
then `setPosition`.

Sets the size and position of this sticky note to the given
hou.BoundingRect bounds argument.

`setMinimized(on)`

Minimizes or restores the sticky note.

Minimizes or restores the sticky note.

`setDrawBackground(on)`

Turns on or off the drawing of the colored background for the text and the
title bar in the network editor. Turning this on makes the sticky note
easier to see. Turning it off allows the text to be less obtrusive.

Turns on or off the drawing of the colored background for the text and the
title bar in the network editor.

`setSize(size)`

Sets the size of this sticky note to the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
`size` parameter. Use `resize()` to set the note’s size relative to
its current size.

Sets the size of this sticky note to the given hou.Vector2
size parameter.

`setText(str)`

Sets the text of the sticky note.

Sets the text of the sticky note.

`setTextColor(color)`

Sets the color of the text of the sticky note. The `color` parameter
should be a [hou.Color](Color.html "Represents a color value.") object.

Sets the color of the text of the sticky note.

`setTextSize(size)`

Sets the size of the text of the sticky note. The `size` value specifies
the height (in network units) of the font.

Sets the size of the text of the sticky note.

`text()` → `str`

Return the text displayed in the sticky note.

Return the text displayed in the sticky note.

`textColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color of the text displayed in the sticky note.

Return the color of the text displayed in the sticky note.

`textSize()` → `float`

Return the size of the text displayed in the sticky note, expressed as the
height of the font in network units.

Return the size of the text displayed in the sticky note, expressed as the
height of the font in network units.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this object.

Returns a JSON-like structure representing this object.

`setFromData(data: dict[str, Any]) -> None`

Updates this object’s settings from the given data.

Updates this object’s settings from the given data.

---

# hou.NetworkBox

_Kind: unknown_



[hou](index.html)

# hou.NetworkBox class

Represents a network box.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - **hou.NetworkBox**   - [hou.OpNetworkBox](OpNetworkBox.html) |

To create a network box, use the [hou.Node.createNetworkBox](Node.html#createNetworkBox) method on
the node inside which you want to create the box. To get an existing
network box, use the [hou.Node.findNetworkBox](Node.html#findNetworkBox) method on the node
containing the network box. To get a list of all network boxes in a network,
use the [hou.Node.networkBoxes](Node.html#networkBoxes) method on the containing node.

## Methods 

`addItem(item)`

Adds a [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") of any kind to the network box.

Adds a hou.NetworkMovableItem of any kind to the network box.

`addNetworkBox(netbox)`

Adds a [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.NetworkDot to the network box.

`addNode(node)`

Adds a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.Node to the network box.

`addStickyNote(stickynote)`

Adds a [hou.StickyNote](StickyNote.html "Represents a sticky note.") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.StickyNote to the network box.

`addSubnetIndirectInput(indirect)`

Adds a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.SubnetIndirectInput to the network box.

`alpha()` → `float`

Return the alpha value used for drawing this network box. A negative value
indicates the network box should be drawn using the alpha value from the
UI configuration.

Return the alpha value used for drawing this network box.

`asCode(brief=False, recurse=False, save_box_contents=False, save_channels_only=False, save_creation_commands=False, save_keys_in_frames=False, save_parm_values_only=False, save_spare_parms=False, save_box_membership=True, function_name=None) -> string`

Prints the Python code necessary to recreate a network box.

See [hou.Node.asCode](Node.html#asCode) for information on the keyword arguments.

Prints the Python code necessary to recreate a network box.

`autoFit()` → `bool`

Returns the value of the auto fit flag on this network box.

Returns the value of the auto fit flag on this network box.

`comment()` → `str`

Returns the comment for this network box.

Returns the comment for this network box.

`destroy(destroy_contents=False)`

Remove and delete the network box, optionally deleting the nodes it
contains.

Remove and delete the network box, optionally deleting the nodes it
contains.

`fitAroundContents()`

Resizes the network box to fit its contents.

Resizes the network box to fit its contents.

`isMinimized()` → `bool`

Returns whether the network box is minimized.

Returns whether the network box is minimized.

`items(recurse=True)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Returns the items of any type inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the items of any type inside the network box.

`minimizedSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
minimized.

`nodes(recurse=True)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Returns the nodes inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the nodes inside the network box.

`networkBoxes(recurse=True)` → `tuple` of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Returns the network boxes inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the network boxes inside the network box.

`removeAllItems()`

Removes all items from the network box.

Removes all items from the network box.

`removeAllNodes()`

Removes all nodes from the network box.
This method if deprecated. Use [hou.NetworkBox.removaAllItems](NetworkBox.html#removaAllItems) or
[hou.NetworkBox.removeItems](NetworkBox.html#removeItems) instead.

Removes all nodes from the network box.

`removeItem(item)`

Removes the given item from the network box.

Removes the given item from the network box.

`removeNetworkBox(netbox)`

Removes the given network box from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given network box from the network box.

`removeNode(node)`

Removes the given node from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given node from the network box.

`removeStickyNote(stickynote)`

Removes the given sticky note from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given sticky note from the network box.

`removeSubnetIndirectInput(indirect)`

Removes the given indirect input from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given indirect input from the network box.

`resize(vector2)`

Resizes a network box by the increments in the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").
Use `setSize()` to set the box’s absolute size.

Resizes a network box by the increments in the given hou.Vector2.

`restoredSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
not minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
not minimized.

`setAutoFit(auto_fit)`

Set the value of the auto fit flag on this network box. The default value
is `False` which means the network box does not resize itself when nodes
that belong to the network box are moved outside the bounds of the box.
Setting this values to `True` enables this automatic resizing. The
Network View will draw the network box around its contents in either case,
even though the value returned by the `size()` method may return a
smaller value that does not encompass all of the contained items.

Set the value of the auto fit flag on this network box.

`setBounds(bounds)`

Sets the size and position of this network box to the given
[hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") `bounds` parameter. Similar to calling `setSize`
then `setPosition`, but the contents of the network box are not moved.
The supplied bounds are expanded if necessary to contain the box’s
children.

Sets the size and position of this network box to the given
hou.BoundingRect bounds parameter.

`setComment(comment)`

Set the comment string for this network box. This comment is visible in
the network editor and can be used to describe the purpose of the box.

Set the comment string for this network box.

`setMinimized(on)`

Minimizes or restores the network box.

Minimizes or restores the network box.

`setAlpha(alpha)`

Set the alpha of the network box. A negative value indicates the network
box should be drawn using the alpha value from the UI configuration.

Set the alpha of the network box.

`setSize(size)`

Sets the size of this network box to the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
`size` parameter. Use `resize()` to set the box’s size relative to
its current size.

Sets the size of this network box to the given hou.Vector2
size parameter.

`stickyNotes(recurse=True)` → `tuple` of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Returns the sticky notes inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the sticky notes inside the network box.

`subnetIndirectInputs(recurse=True)` → `tuple` of [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.")

Returns the subnet indirect inputs inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the subnet indirect inputs inside the network box.

## As data 

See [recipes](../../network/recipes.html "How to save parameter settings and groups of nodes so you can recreate them when needed.") for more information.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this object.

Returns a JSON-like structure representing this object.

`setFromData(data: dict[str, Any]) -> None`

Updates this object’s settings from the given data.

Updates this object’s settings from the given data.

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

---

# hou.NodeBundle

_Kind: unknown_



[hou](index.html)

# hou.NodeBundle class

A named set of nodes whose contents can be from different networks. A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.

Unlike node groups, the nodes in a bundle may be from different node networks.
For example, the same bundle may contain `/obj/geo1` and `/obj/subnet1/geo2`.
Node groups are primarily used to organize and display very large networks,
while node bundles are normally used to track which objects are lit by
a light, which objects are visible in a scene, etc.

There are two types of node bundles: regular and smart. You can add and remove
individual nodes to and from a regular bundle. The nodes in a smart bundle,
on the other hand, are determined from a pattern stored in the bundle.
As nodes matching the pattern are created or deleted in Houdini, the contents
of the bundle will update automatically. You can use
[hou.NodeBundle.pattern](NodeBundle.html#pattern) to determine if the bundle is a smart bundle
or a regular one.

When a node matches the pattern in a smart bundle, that node and its children
will be added to the bundle. For example, if the pattern in `"/obj/*"` and
`/obj/box_object1` is a geometry object, all the nodes inside
`/obj/box_object1` will be added to the bundle, recursively. Carets (`^`) in
the pattern can be used to remove nodes; for example, `"/obj/* ^/obj/geo1"`
will match everything in `/obj` except for `/obj/geo1`.

A bundle may also have a filter to specify what types of nodes may be in
the bundle. See [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") for the possible filters. If
you try to add a node to a regular bundle but the node does not match the
filter, Houdini will fail to add the node. For smart bundles, the filter
is applied after doing any pattern matching. For example, if the pattern
is `"/obj/*"` and the filter is `hou.nodeTypeFilter.Obj`, the bundle will
contain only the objects in `/obj`, without any SOPs, etc. inside them.
Because the pattern is applied recursively, however, any objects inside object
subnets will also be in the bundle.

To specify a bundle in a node parameter that expects a list of nodes, prefix
the bundle name with `@`. For example, you can enter `@bundle1` in the
light mask parameter of an object so it is lit by the nodes inside the bundle
named `bundle1`.

You can view and edit node bundles in Houdini’s Bundle List pane. Use
[hou.nodeBundle()](nodeBundle_.html "Given a node bundle name, return the corresponding NodeBundle object,
or None if there is not one with that name.") and [hou.nodeBundles()](nodeBundles.html "Return a tuple containing all the node bundles in the current session.") to access existing node
bundles, and [hou.addNodeBundle()](addNodeBundle.html "Create a new node bundle with the specified name.") to create a new bundle.

## Methods 

`name() -> str`

Return the name of the bundle.

Return the name of the bundle.

`setName(name)`

Change the name of the bundle.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the name contains non-alphanumeric
characters other than `_`, or if a bundle with that name already exists.

Change the name of the bundle.

`destroy()`

Remove this bundle.

Remove this bundle.

`pattern()` → `str` or `None`

Return None if this bundle is a regular bundle, or a string pattern if
the bundle is a smart bundle.

See the class documentation for more information on smart bundles. Note
that if a node matches the pattern, all its subchildren will be in the
bundle, as long as they match the filter. For example, if the pattern is
`"/obj/*"` and the filter is hou.nodeTypeFilter.NoFilter, the bundle will
contain all nodes under `/obj`, recursively.

Return None if this bundle is a regular bundle, or a string pattern if
the bundle is a smart bundle.

`setPattern(pattern_or_none)`

Change the pattern of this bundle.

Setting the pattern to None changes the bundle into a regular bundle. In
this case, the bundle’s contents are unchanged, but Houdini will no
longer do pattern matching to determine the bundle’s contents.

If the pattern is a string, the bundle becomes a smart bundle and its
contents immediately change to match the pattern. The bundle’s contents
will update as nodes are created and deleted in Houdini.

See [hou.NodeBundle.pattern](NodeBundle.html#pattern) and the class documentation for more
information.

Change the pattern of this bundle.

`findBestFilter()` → [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enum value

Return the most restrictive bundle filter that matches all the nodes in
the bundle.

See [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") for the possible filters.
`hou.nodeTypeFilter.NoFilter` is a special value to indicate that there
is no filtering.

Return the most restrictive bundle filter that matches all the nodes in
the bundle.

`filter()` → [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enum value

Return the bundle’s filter. For smart bundles, the filter is applied
after matching nodes to the pattern, and nodes whose types do not match
the filter are removed from the bundle.

See [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") for the possible filters.
`hou.nodeTypeFilter.NoFilter` is a special value to indicate that there
is no filtering.

See the class documentation for more information about
filtering.

Return the bundle’s filter.

`setFilter(node_type_filter)`

Set this bundle’s filter to a [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enumerated value.
Use `hou.nodeTypeFilter.NoFilter` to clear the filter.

See [hou.NodeBundle.filter](NodeBundle.html#filter) and the class documentation for more
information.

Set this bundle’s filter to a hou.nodeTypeFilter enumerated value.

`nodes()` → tuple of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Return a tuple of the nodes in this bundle.

Return a tuple of the nodes in this bundle.

`containsNode(node)` → `bool`

Return True if the node is in the bundle and False otherwise. `node` must
be a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object.

This method is a shortcut for `node in bundle.nodes()`. For bundles with
many nodes, this method will be slightly faster.

Return True if the node is in the bundle and False otherwise.

`addNode(node)`

Add a node to the bundle.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this bundle is a smart bundle, since
the contents of smart bundles are automatically determined by their pattern.

Add a node to the bundle.

`removeNode(node)`

Remove a node from the bundle.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this bundle is a smart bundle, since
the contents of smart bundles are automatically determined by their pattern.

Remove a node from the bundle.

`clear()`

Remove all nodes from the bundle.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this bundle is a smart bundle, since
the contents of smart bundles are automatically determined by their pattern.

Remove all nodes from the bundle.

`isSelected()` → `bool`

Return True if the bundle is selected in the bundle list pane and
False otherwise.

Return True if the bundle is selected in the bundle list pane and
False otherwise.

`setSelected(on, clear_all_selected=false)`

Select this bundle in the bundle list pane. If `clear_all_selected` is
True, only this bundle will remain selected. Otherwise, this bundle will
be added to the existing selection.

Select this bundle in the bundle list pane.

`convertToNormalBundle()`

Convert the bundle into a normal bundle. The smart bundle pattern is removed.

Do nothing if the bundle is already a normal bundle.

Convert the bundle into a normal bundle.

`convertToSmartBundle()`

Convert the bundle into a smart bundle. A regular expression is
constructed from the contents of the bundle and then set as the bundle
pattern.

Do nothing if the bundle is already a smart bundle.

Convert the bundle into a smart bundle.

---

# hou.NodeGroup

_Kind: unknown_



[hou](index.html)

# hou.NodeGroup class

Represents a node group.

In Houdini, a node group contains a set of nodes from the same network.
Each group is named, and you can edit a group’s contents from the network view pane by selecting **Tools** > **Show Groups** from its right-mouse menu.

A node bundle, on the other hand, may contain nodes from multiple networks,
and corresponds to a [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") object. You can edit a node bundle
from the bundle list pane.

## Methods 

`name()` → `str`

Returns the name of this group.

Returns the name of this group.

`parent()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Returns the network node containing this group.

Returns the network node containing this group.

`nodes()` → tuple of [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Return a tuple containing the nodes in this group.

Return a tuple containing the nodes in this group.

`addNode(node)`

Add a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") to this group.

If the node is already in the group, this method does nothing. If the node
is not in the correct network for this group, raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

Add a hou.OpNode to this group.

`removeNode(node)`

Remove a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") from this group.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node is not in the group.

Remove a hou.OpNode from this group.

`clear()`

Remove all nodes from this group.

Remove all nodes from this group.

`destroy()`

Delete this group. Does not delete the nodes that were contained in it.

Delete this group.

`asCode(save_creation_commands=False, function_name=None)` → `str`

Returns the Python code necessary to recreate this group.

save\_creation\_commands

Generate a creation script for the node group. If set to False (the
default), the generated script assumes that the node group already
exists. When set to True, the script will begin by creating the node
group.

function\_name

If a function\_name is specified, the output will be wrapped in a Python
function.

Returns the Python code necessary to recreate this group.

---

# hou.OpNetworkBox

_Kind: unknown_



[hou](index.html)

# hou.OpNetworkBox class

Represents a network box in an OP network.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - [hou.NetworkBox](NetworkBox.html)  - **hou.OpNetworkBox** |

## 

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

## Methods from [hou.NetworkBox](NetworkBox.html) 

`addItem(item)`

Adds a [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") of any kind to the network box.

Adds a hou.NetworkMovableItem of any kind to the network box.

`addNetworkBox(netbox)`

Adds a [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.NetworkDot to the network box.

`addNode(node)`

Adds a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.Node to the network box.

`addStickyNote(stickynote)`

Adds a [hou.StickyNote](StickyNote.html "Represents a sticky note.") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.StickyNote to the network box.

`addSubnetIndirectInput(indirect)`

Adds a [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.") to the network box.
This method is deprecated. Use [hou.NetworkBox.addItem](NetworkBox.html#addItem) instead.

Adds a hou.SubnetIndirectInput to the network box.

`alpha()` → `float`

Return the alpha value used for drawing this network box. A negative value
indicates the network box should be drawn using the alpha value from the
UI configuration.

Return the alpha value used for drawing this network box.

`asCode(brief=False, recurse=False, save_box_contents=False, save_channels_only=False, save_creation_commands=False, save_keys_in_frames=False, save_parm_values_only=False, save_spare_parms=False, save_box_membership=True, function_name=None) -> string`

Prints the Python code necessary to recreate a network box.

See [hou.Node.asCode](Node.html#asCode) for information on the keyword arguments.

Prints the Python code necessary to recreate a network box.

`autoFit()` → `bool`

Returns the value of the auto fit flag on this network box.

Returns the value of the auto fit flag on this network box.

`comment()` → `str`

Returns the comment for this network box.

Returns the comment for this network box.

`destroy(destroy_contents=False)`

Remove and delete the network box, optionally deleting the nodes it
contains.

Remove and delete the network box, optionally deleting the nodes it
contains.

`fitAroundContents()`

Resizes the network box to fit its contents.

Resizes the network box to fit its contents.

`isMinimized()` → `bool`

Returns whether the network box is minimized.

Returns whether the network box is minimized.

`items(recurse=True)` → `tuple` of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")

Returns the items of any type inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the items of any type inside the network box.

`minimizedSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
minimized.

`nodes(recurse=True)` → `tuple` of [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Returns the nodes inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the nodes inside the network box.

`networkBoxes(recurse=True)` → `tuple` of [hou.NetworkBox](NetworkBox.html "Represents a network box.")

Returns the network boxes inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the network boxes inside the network box.

`removeAllItems()`

Removes all items from the network box.

Removes all items from the network box.

`removeAllNodes()`

Removes all nodes from the network box.
This method if deprecated. Use [hou.NetworkBox.removaAllItems](NetworkBox.html#removaAllItems) or
[hou.NetworkBox.removeItems](NetworkBox.html#removeItems) instead.

Removes all nodes from the network box.

`removeItem(item)`

Removes the given item from the network box.

Removes the given item from the network box.

`removeNetworkBox(netbox)`

Removes the given network box from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given network box from the network box.

`removeNode(node)`

Removes the given node from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given node from the network box.

`removeStickyNote(stickynote)`

Removes the given sticky note from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given sticky note from the network box.

`removeSubnetIndirectInput(indirect)`

Removes the given indirect input from the network box.
This method if deprecated. Use [hou.NetworkBox.removeItem](NetworkBox.html#removeItem) instead.

Removes the given indirect input from the network box.

`resize(vector2)`

Resizes a network box by the increments in the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").
Use `setSize()` to set the box’s absolute size.

Resizes a network box by the increments in the given hou.Vector2.

`restoredSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
not minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
not minimized.

`setAutoFit(auto_fit)`

Set the value of the auto fit flag on this network box. The default value
is `False` which means the network box does not resize itself when nodes
that belong to the network box are moved outside the bounds of the box.
Setting this values to `True` enables this automatic resizing. The
Network View will draw the network box around its contents in either case,
even though the value returned by the `size()` method may return a
smaller value that does not encompass all of the contained items.

Set the value of the auto fit flag on this network box.

`setBounds(bounds)`

Sets the size and position of this network box to the given
[hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") `bounds` parameter. Similar to calling `setSize`
then `setPosition`, but the contents of the network box are not moved.
The supplied bounds are expanded if necessary to contain the box’s
children.

Sets the size and position of this network box to the given
hou.BoundingRect bounds parameter.

`setComment(comment)`

Set the comment string for this network box. This comment is visible in
the network editor and can be used to describe the purpose of the box.

Set the comment string for this network box.

`setMinimized(on)`

Minimizes or restores the network box.

Minimizes or restores the network box.

`setAlpha(alpha)`

Set the alpha of the network box. A negative value indicates the network
box should be drawn using the alpha value from the UI configuration.

Set the alpha of the network box.

`setSize(size)`

Sets the size of this network box to the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
`size` parameter. Use `resize()` to set the box’s size relative to
its current size.

Sets the size of this network box to the given hou.Vector2
size parameter.

`stickyNotes(recurse=True)` → `tuple` of [hou.StickyNote](StickyNote.html "Represents a sticky note.")

Returns the sticky notes inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the sticky notes inside the network box.

`subnetIndirectInputs(recurse=True)` → `tuple` of [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.")

Returns the subnet indirect inputs inside the network box.

recurse

If True, recurses down into nested network boxes.

Returns the subnet indirect inputs inside the network box.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this object.

Returns a JSON-like structure representing this object.

`setFromData(data: dict[str, Any]) -> None`

Updates this object’s settings from the given data.

Updates this object’s settings from the given data.

---

# hou.OpStickyNote

_Kind: unknown_



[hou](index.html)

# hou.OpStickyNote class

Represents a sticky note in an OP network.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - [hou.StickyNote](StickyNote.html)  - **hou.OpStickyNote** |

`asCode(self, brief=False, recurse=False, save_box_contents=False, save_channels_only=False, save_creation_commands=False, save_keys_in_frames=False, save_parm_values_only=False, save_spare_parms=False, save_box_membership=True, function_name=None)` → `str`

Prints the Python code necessary to recreate a sticky note.

See [hou.Node.asCode](Node.html#asCode) for information on the keyword arguments.

## 

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

## Methods from [hou.StickyNote](StickyNote.html) 

`destroy()`

Remove and delete the sticky note.

Remove and delete the sticky note.

`drawBackground()` → `bool`

Returns whether the sticky note will draw a colored background and title
bar.

Returns whether the sticky note will draw a colored background and title
bar.

`isMinimized()` → `bool`

Returns whether the sticky note is minimized.

Returns whether the sticky note is minimized.

`minimizedSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
minimized.

`resize(vector2)`

Resizes a sticky note by the increments in the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").
Use `setSize()` to set the note’s absolute size.

Resizes a sticky note by the increments in the given hou.Vector2.

`restoredSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
not minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
not minimized.

`setBounds(bounds)`

Sets the size and position of this sticky note to the given
[hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") `bounds` argument. Equivalent to calling `setSize`
then `setPosition`.

Sets the size and position of this sticky note to the given
hou.BoundingRect bounds argument.

`setMinimized(on)`

Minimizes or restores the sticky note.

Minimizes or restores the sticky note.

`setDrawBackground(on)`

Turns on or off the drawing of the colored background for the text and the
title bar in the network editor. Turning this on makes the sticky note
easier to see. Turning it off allows the text to be less obtrusive.

Turns on or off the drawing of the colored background for the text and the
title bar in the network editor.

`setSize(size)`

Sets the size of this sticky note to the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
`size` parameter. Use `resize()` to set the note’s size relative to
its current size.

Sets the size of this sticky note to the given hou.Vector2
size parameter.

`setText(str)`

Sets the text of the sticky note.

Sets the text of the sticky note.

`setTextColor(color)`

Sets the color of the text of the sticky note. The `color` parameter
should be a [hou.Color](Color.html "Represents a color value.") object.

Sets the color of the text of the sticky note.

`setTextSize(size)`

Sets the size of the text of the sticky note. The `size` value specifies
the height (in network units) of the font.

Sets the size of the text of the sticky note.

`text()` → `str`

Return the text displayed in the sticky note.

Return the text displayed in the sticky note.

`textColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color of the text displayed in the sticky note.

Return the color of the text displayed in the sticky note.

`textSize()` → `float`

Return the size of the text displayed in the sticky note, expressed as the
height of the font in network units.

Return the size of the text displayed in the sticky note, expressed as the
height of the font in network units.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this object.

Returns a JSON-like structure representing this object.

`setFromData(data: dict[str, Any]) -> None`

Updates this object’s settings from the given data.

Updates this object’s settings from the given data.

---

# hou.StickyNote

_Kind: unknown_



[hou](index.html)

# hou.StickyNote class

Represents a sticky note.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkItem](NetworkItem.html)  - [hou.NetworkMovableItem](NetworkMovableItem.html)  - **hou.StickyNote**   - [hou.ApexStickyNote](ApexStickyNote.html)   - [hou.OpStickyNote](OpStickyNote.html) |

To create a sticky note, use the [hou.Node.createStickyNote](Node.html#createStickyNote) method on
the node inside which you want to create the note. To get an existing
sticky note, use the [hou.Node.findStickyNote](Node.html#findStickyNote) method on the node
containing the sticky note. To get a list of all notes in a network,
use the [hou.Node.stickyNotes](Node.html#stickyNotes) method on the containing node.

## Methods 

`destroy()`

Remove and delete the sticky note.

Remove and delete the sticky note.

`drawBackground()` → `bool`

Returns whether the sticky note will draw a colored background and title
bar.

Returns whether the sticky note will draw a colored background and title
bar.

`isMinimized()` → `bool`

Returns whether the sticky note is minimized.

Returns whether the sticky note is minimized.

`minimizedSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
minimized.

`resize(vector2)`

Resizes a sticky note by the increments in the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").
Use `setSize()` to set the note’s absolute size.

Resizes a sticky note by the increments in the given hou.Vector2.

`restoredSize()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph if it is
not minimized. Returned as a `Vector2`.

Return the size of this item’s tile in the network editor graph if it is
not minimized.

`setBounds(bounds)`

Sets the size and position of this sticky note to the given
[hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") `bounds` argument. Equivalent to calling `setSize`
then `setPosition`.

Sets the size and position of this sticky note to the given
hou.BoundingRect bounds argument.

`setMinimized(on)`

Minimizes or restores the sticky note.

Minimizes or restores the sticky note.

`setDrawBackground(on)`

Turns on or off the drawing of the colored background for the text and the
title bar in the network editor. Turning this on makes the sticky note
easier to see. Turning it off allows the text to be less obtrusive.

Turns on or off the drawing of the colored background for the text and the
title bar in the network editor.

`setSize(size)`

Sets the size of this sticky note to the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
`size` parameter. Use `resize()` to set the note’s size relative to
its current size.

Sets the size of this sticky note to the given hou.Vector2
size parameter.

`setText(str)`

Sets the text of the sticky note.

Sets the text of the sticky note.

`setTextColor(color)`

Sets the color of the text of the sticky note. The `color` parameter
should be a [hou.Color](Color.html "Represents a color value.") object.

Sets the color of the text of the sticky note.

`setTextSize(size)`

Sets the size of the text of the sticky note. The `size` value specifies
the height (in network units) of the font.

Sets the size of the text of the sticky note.

`text()` → `str`

Return the text displayed in the sticky note.

Return the text displayed in the sticky note.

`textColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color of the text displayed in the sticky note.

Return the color of the text displayed in the sticky note.

`textSize()` → `float`

Return the size of the text displayed in the sticky note, expressed as the
height of the font in network units.

Return the size of the text displayed in the sticky note, expressed as the
height of the font in network units.

## As data 

See [recipes](../../network/recipes.html "How to save parameter settings and groups of nodes so you can recreate them when needed.") for more information.

`asData(**kwargs) -> dict[str, Any]`

Returns a JSON-like structure representing this object.

Returns a JSON-like structure representing this object.

`setFromData(data: dict[str, Any]) -> None`

Updates this object’s settings from the given data.

Updates this object’s settings from the given data.

## Methods from [hou.NetworkItem](NetworkItem.html) 

`networkItemType()` → [hou.networkItemType](networkItemType.html "<Summary>")

Return an enum value indicating what type of network item is represented
by this object. This value is equivalent to using the `isinstance` built in
Python function with the matching class
(for example [hou.networkItemType.Connection](networkItemType.html#Connection) is equivalent to
[hou.NodeConnection](NodeConnection.html "Represents a connection (wire) between two Nodes.")).

Return an enum value indicating what type of network item is represented
by this object.

## Methods from [hou.NetworkMovableItem](NetworkMovableItem.html) 

`name()` → `str`

Return this node’s name. See also [hou.NetworkMovableItem.path](NetworkMovableItem.html#path).

Return this node’s name.

`setName(name, unique_name=False)`

Set the name of this node. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the new
name contains characters other than letters, numbers, periods, dashes, or
underscores. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the node could not be
renamed (for example, another node already exists with the name, the node
is the root node or top-level manager (e.g. /obj), or the node is inside
a locked asset). If the unique\_name parameter is set to True, the
supplied name may be changed to ensure that it doesn’t match the name of
any existing node.

Set the name of this node.

`digitsInName()` → `int`

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

For example, the result is `102` for a node named `geo102`, and `34` for
a node named `light12to34`.

Return the value of the last set of digits inside the node’s name, or
0 if there are no digits.

`path()` → `str`

Return the full path (i.e. starting with `/`) of this node in the network.

Return the full path (i.e.

`relativePathTo(base_node)` → `str`

Return a relative path to another node object from this node.

```
>>> box1 = hou.node("/obj/box_object1/box1")
>>> sphere1 = hou.node("/obj/sphere_object1/sphere1")
>>> box1.relativePathTo(sphere1)
'../../sphere_object1/sphere1'
>>> hou.node("/obj").relativePathTo(box1)
'box_object1/box1'
>>> box1.relativePathTo(box1)
'.'
```

Return a relative path to another node object from this node.

`parent()` → [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)")

Return the node that contains this item.

Note that this method returns None if the item is the root node (i.e. `/`).

```
>>> hou.node("/obj/box_object1").parent()
<hou.Node at /obj>
>>> print hou.node("/").parent()
None
```

Return the node that contains this item.

`parentNetworkBox()` → [hou.NetworkBox](NetworkBox.html "Represents a network box.") or `None`

Returns the parent network box which contains this item, or None
if it is not inside a network box.

Returns the parent network box which contains this item, or None
if it is not inside a network box.

`isSelected()` → `bool`

Return whether this item is selected.

See also [hou.selectedNodes()](selectedNodes.html "Return a list of all selected nodes.").

Return whether this item is selected.

`isPicked()` → `bool`

Equivalent to calling [hou.NetworkMovableItem.isSelected](NetworkMovableItem.html#isSelected).

Equivalent to calling hou.NetworkMovableItem.isSelected.

`setSelected(on, clear_all_selected=False, show_asset_if_selected=False)`

Select or deselect this item, optionally deselecting all other selected
items in this network. If `show_asset_if_selected` is True, and this item
is a `Node`, then the panes will show the top-level asset of the selected
item instead.

Select or deselect this item, optionally deselecting all other selected
items in this network.

`setPicked(on)`

Equivalent to calling [hou.NetworkMovableItem.setSelected](NetworkMovableItem.html#setSelected) with
default values for all optional parameters.

Equivalent to calling hou.NetworkMovableItem.setSelected with
default values for all optional parameters.

`color()` → [hou.Color](Color.html "Represents a color value.")

Return the color of this item’s tile in the network editor.

Return the color of this item’s tile in the network editor.

`setColor(color)`

Sets the color of this item’s tile in the network editor to the
given [hou.Color](Color.html "Represents a color value.").

Sets the color of this item’s tile in the network editor to the
given hou.Color.

`sessionId()`

Returns an integer value that uniquely identifies this item
in a given Houdini session. This id is only guaranteed to be unique
in a single Houdini process. It is useful as a quick and easy way to
save a restore a reference to an item. It is also only unique for
a specific item subclass. So there may be a `Node` with the same
session id as a `NetworkBox`.

See [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
does not correspond to a valid node (e.g. if the node was deleted).") to turn a session id back into a node,
or [hou.networkBoxBySessionId()](networkBoxBySessionId.html "Given a network box’s session id, return a NetworkBox object. Return None if
the id does not correspond to a valid network box.") to turn a session id back into a
network box, or more generally, [hou.itemBySessionId()](itemBySessionId.html "Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.") to turn a
session id combined with an enum value indicating the item subclass
into an item of that type.

Returns an integer value that uniquely identifies this item
in a given Houdini session.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the position of this item’s tile in the network editor graph as
a `Vector2`. See also `move()` and `setPosition()`.

Return the position of this item’s tile in the network editor graph as
a Vector2.

`setPosition(vector2)`

Sets the position of this item’s tile in the network editor graph.
Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot have the given position.

Sets the position of this item’s tile in the network editor graph.

`move(vector2)`

Moves this item’s tile in the network editor graph by the increments in
the given [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.").

To position a item absolutely, use `setPosition()`.

To get the item’s current graph position, use `position()`.

Raises [hou.InvalidInput](InvalidInput.html "Raised if you try to set a node’s input to something invalid.") if the item cannot move to the position
specified.

Moves this item’s tile in the network editor graph by the increments in
the given hou.Vector2.

`shiftPosition(vector2)`

Equivalent to calling [hou.NetworkMovableItem.move](NetworkMovableItem.html#move).

Equivalent to calling hou.NetworkMovableItem.move.

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the size of this item’s tile in the network editor graph as a
`Vector2`.

Return the size of this item’s tile in the network editor graph as a
Vector2.

---

# hou.addNodeBundle()

_Kind: unknown_



[hou](index.html)

# hou.addNodeBundle HOM function

Create a new node bundle with the specified name.

`addNodeBundle(name = None)` → [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.")

See [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for more information about node bundles.

If name is `None`, a unique bundle name is generated automatically.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the name is not alphanumeric or
a bundle with that name already exists.

---

# hou.nodeBundle()

_Kind: unknown_



[hou](index.html)

# hou.nodeBundle HOM function

Given a node bundle name, return the corresponding NodeBundle object,
or None if there is not one with that name.

`nodeBundle(name)` → [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") or `None`

See [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for more information.

---

# hou.nodeBundles()

_Kind: unknown_



[hou](index.html)

# hou.nodeBundles HOM function

Return a tuple containing all the node bundles in the current session.

`nodeBundles()` → `tuple` of [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.")

See [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for more information.

---

# hou.nodeTypeFilter

_Kind: unknown_



[hou](index.html)

# hou.nodeTypeFilter module

Enumeration of available node type filters.

These filters are used by node bundles to limit the nodes in the bundle
based on type.

## Values 

`hou.nodeTypeFilter.NoFilter`

Any node

`hou.nodeTypeFilter.Sop`

Any SOP

`hou.nodeTypeFilter.Dop`

Any DOP

`hou.nodeTypeFilter.Chop`

Any CHOP

`hou.nodeTypeFilter.Chopnet`

Any CHOP Network

`hou.nodeTypeFilter.Cop2`

Any COP2

`hou.nodeTypeFilter.Copnet`

Any COP2 Network

`hou.nodeTypeFilter.Vop`

Any VOP

`hou.nodeTypeFilter.Vopnet`

Any VOP Network

`hou.nodeTypeFilter.Rop`

Any ROP

`hou.nodeTypeFilter.Lop`

Any LOP

`hou.nodeTypeFilter.Top`

Any TOP

`hou.nodeTypeFilter.Shop`

Any SHOP

`hou.nodeTypeFilter.Obj`

Any Object

`hou.nodeTypeFilter.ObjBone`

Object: Bone Only

`hou.nodeTypeFilter.ObjCamera`

Object: Camera Only

`hou.nodeTypeFilter.ObjFog`

Object: Fog Only

`hou.nodeTypeFilter.ObjGeometry`

Object: Geometry Only

`hou.nodeTypeFilter.ObjGeometryOrFog`

Object: Geometry and Fog Only

`hou.nodeTypeFilter.ObjLight`

Object: Light Only

`hou.nodeTypeFilter.ObjMuscle`

Object: Muscle Only

`hou.nodeTypeFilter.ObjSubnet`

Object: Muscle Only

`hou.nodeTypeFilter.ShopAtmosphere`

Shop: Atmosphere Only

`hou.nodeTypeFilter.ShopCVEX`

Shop: CVEX Only

`hou.nodeTypeFilter.ShopDisplacement`

Shop: Displacement Only

`hou.nodeTypeFilter.ShopImage3D`

Shop: Image3D Only

`hou.nodeTypeFilter.ShopInterior`

Shop: Interior Only

`hou.nodeTypeFilter.ShopLight`

Shop: Light Only

`hou.nodeTypeFilter.ShopLightShadow`

Shop: Light Shadow Only

`hou.nodeTypeFilter.ShopMaterial`

Shop: Material Only

`hou.nodeTypeFilter.ShopPhoton`

Shop: Photon Only

`hou.nodeTypeFilter.ShopProperties`

Shop: Properties Only

`hou.nodeTypeFilter.ShopSurface`

Shop: Surface Only

`hou.nodeTypeFilter.TopScheduler`

Top: Schedulers Only

`hou.nodeTypeFilter.TopPartitioner`

Top: Partitioners Only

`hou.nodeTypeFilter.TopProcessor`

Top: Processors Only

---

# hou.selectedNodeBundles()

_Kind: unknown_



[hou](index.html)

# hou.selectedNodeBundles HOM function

Return a tuple containing all the node bundles that are selected in the
bundle list pane.

`selectedNodeBundles()` → `tuple` of [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.")

This function is a shortcut for
`[bundle for bundle in hou.nodeBundles() if bundle.isSelected]`.

See [hou.NodeBundle](NodeBundle.html "A named set of nodes whose contents can be from different networks.  A
bundle’s contents may be fixed or may be determined from a pattern, and
the contents may be filtered by node type.") for more information about bundles.

---
