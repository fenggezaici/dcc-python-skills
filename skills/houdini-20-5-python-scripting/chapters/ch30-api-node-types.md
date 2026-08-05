# Node types

# hou.ApexNodeTypeCategory

_Kind: unknown_



[hou](index.html)

# hou.ApexNodeTypeCategory class

Represents the node type category for APEX node types.

|  |  |
| --- | --- |
| Inheritance | - [hou.NodeTypeCategory](NodeTypeCategory.html)  - **hou.ApexNodeTypeCategory** |

This class specializes the generic [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") class for APEX
node types. There is only one APEX node type category, which is accessible by calling [hou.apexNodeTypeCategory](apexNodeTypeCategory.html). Note that this node type category does not appear in the list returned by [hou.nodeTypeCategories()](nodeTypeCategories.html "Return a dictionary where the keys are the category names (e.g. Object,
Sop) and the values are hou.NodeTypeCategory objects."), as that method only returns OP node type categories.

## 

## Methods from [hou.NodeTypeCategory](NodeTypeCategory.html) 

`label()` → `str`

Returns the descriptive of this node type category that appears in
network editor panes.

Returns the descriptive of this node type category that appears in
network editor panes.

`name()` → `str`

Returns the name of this node type category.

Returns the name of this node type category.

`nodeTypes()` → `dict` of `str` to [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return a dict mapping node type names to node types in this category.

For example, if this node type category is SOPs, the keys in the dictionary
would be “box”, “sphere”, “polyextrude”, “subdivide”, etc.

Note that the node types in this category may not all be instances of
the same class. For example, most node types in the SOP node type category
are instances of [hou.SopNodeType](SopNodeType.html "This kind of NodeType contains extra attributes specific to SOP nodes."), but some, like SHOP networks, CHOP
networks, etc. are not.

```
# Access the box SOP's node type.
hou.sopNodeTypeCategory().nodeTypes()['box']
```

```
def findNodeTypes(node_type_category, pattern):
    '''Return a list of node types in a particular node type category
       whose names match a pattern.'''
    import fnmatch

    return [node_type
        for node_type_name, node_type in node_type_category.nodeTypes().items()
        if fnmatch.fnmatch(node_type_name, pattern)]
```

See also [hou.nodeType()](nodeType_.html "Takes a category object and a name, or just a full name string, and returns the corresponding NodeType object.").

Return a dict mapping node type names to node types in this category.

`nodeType(type_name)` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or None

Returns a single node type that matched the provided type name. Returns
None if the type name doesn’t match a node type in this category.

Returns a single node type that matched the provided type name.

`hasSubNetworkType()` → `bool`

Return True if the category has a primary sub-network node type
and False otherwise. For example, this method returns True for the
Sop node type category that has the “subnet” node type as its primary
sub-network node type. The method returns False for the VopNet node type
category that does not have a primary sub-network node type but has
multiple sub-network node types such as “displace”, “surface” and “fog”.

Return True if the category has a primary sub-network node type
and False otherwise.

`subNetworkType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or None

Return the category’s primary sub-network node type or None if the
category has no primary sub-network node type.

Return the category’s primary sub-network node type or None if the
category has no primary sub-network node type.

`defaultColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color used to display a node of this type category in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set,
and no default color has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").

Return the color used to display a node of this type category in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set,
and no default color has been set for that node’s hou.NodeType.

`clearDefaultColors()`

Clear the default color assignment for every [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") in this
category. This method is faster than clearing the default for each node
type individually.

Clear the default color assignment for every hou.NodeType in this
category.

`setDefaultColor(color)`

Set the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set,
and no default color has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").
Pass None as the `color` parameter to revert to the standard default.

Set the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set,
and no default color has been set for that node’s hou.NodeType.

`defaultShape()` → `str`

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s hou.NodeType.

`clearDefaultShapes()`

Clear the default shape assignment for every [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") in this
category. This method is faster than clearing the default for each node
type individually.

Clear the default shape assignment for every hou.NodeType in this
category.

`setDefaultShape(shape)`

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").
Pass None as the `shape` parameter to revert to the standard default.

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s hou.NodeType.

`defaultWireStyle()` → `str`

Return the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

Return the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

`setDefaultWireStyle(wirestyle)`

Set the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category. The supported wiring
styles are `"rounded"` and the empty string (or `None`). An empty string
uses the default straight wiring style.

Set the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

---

# hou.NodeTypeCategory

_Kind: unknown_



[hou](index.html)

# hou.NodeTypeCategory class

Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).

|  |  |
| --- | --- |
| Inheritance | - **hou.NodeTypeCategory**   - [hou.ApexNodeTypeCategory](ApexNodeTypeCategory.html)   - [hou.OpNodeTypeCategory](OpNodeTypeCategory.html) |

Use [hou.nodeTypeCategories()](nodeTypeCategories.html "Return a dictionary where the keys are the category names (e.g. Object,
Sop) and the values are hou.NodeTypeCategory objects.") to get a dict of node type category names to
NodeTypeCategory objects. You can use [hou.objNodeTypeCategory()](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(/obj/model).type().category() is
hou.objectNodeTypeCategory()."),
[hou.sopNodeTypeCategory()](sopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini geometry (sop)
nodes."), etc. to directly access a particular node type
category.

See also [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") and [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)").

```
# Get the names of all the node type categories.
>>> hou.nodeTypeCategories().keys()
['Shop', 'Cop2', 'CopNet', 'ChopNet', 'Object', 'Driver',
'Chop', 'Sop', 'Manager', 'Vop', 'Director', 'Dop', 'VopNet']
```

## Methods 

`label()` → `str`

Returns the descriptive of this node type category that appears in
network editor panes.

Returns the descriptive of this node type category that appears in
network editor panes.

`name()` → `str`

Returns the name of this node type category.

Returns the name of this node type category.

`nodeTypes()` → `dict` of `str` to [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return a dict mapping node type names to node types in this category.

For example, if this node type category is SOPs, the keys in the dictionary
would be “box”, “sphere”, “polyextrude”, “subdivide”, etc.

Note that the node types in this category may not all be instances of
the same class. For example, most node types in the SOP node type category
are instances of [hou.SopNodeType](SopNodeType.html "This kind of NodeType contains extra attributes specific to SOP nodes."), but some, like SHOP networks, CHOP
networks, etc. are not.

```
# Access the box SOP's node type.
hou.sopNodeTypeCategory().nodeTypes()['box']
```

```
def findNodeTypes(node_type_category, pattern):
    '''Return a list of node types in a particular node type category
       whose names match a pattern.'''
    import fnmatch

    return [node_type
        for node_type_name, node_type in node_type_category.nodeTypes().items()
        if fnmatch.fnmatch(node_type_name, pattern)]
```

See also [hou.nodeType()](nodeType_.html "Takes a category object and a name, or just a full name string, and returns the corresponding NodeType object.").

Return a dict mapping node type names to node types in this category.

`nodeType(type_name)` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or None

Returns a single node type that matched the provided type name. Returns
None if the type name doesn’t match a node type in this category.

Returns a single node type that matched the provided type name.

`hasSubNetworkType()` → `bool`

Return True if the category has a primary sub-network node type
and False otherwise. For example, this method returns True for the
Sop node type category that has the “subnet” node type as its primary
sub-network node type. The method returns False for the VopNet node type
category that does not have a primary sub-network node type but has
multiple sub-network node types such as “displace”, “surface” and “fog”.

Return True if the category has a primary sub-network node type
and False otherwise.

`subNetworkType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or None

Return the category’s primary sub-network node type or None if the
category has no primary sub-network node type.

Return the category’s primary sub-network node type or None if the
category has no primary sub-network node type.

`defaultColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color used to display a node of this type category in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set,
and no default color has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").

Return the color used to display a node of this type category in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set,
and no default color has been set for that node’s hou.NodeType.

`clearDefaultColors()`

Clear the default color assignment for every [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") in this
category. This method is faster than clearing the default for each node
type individually.

Clear the default color assignment for every hou.NodeType in this
category.

`setDefaultColor(color)`

Set the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set,
and no default color has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").
Pass None as the `color` parameter to revert to the standard default.

Set the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set,
and no default color has been set for that node’s hou.NodeType.

`defaultShape()` → `str`

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s hou.NodeType.

`clearDefaultShapes()`

Clear the default shape assignment for every [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") in this
category. This method is faster than clearing the default for each node
type individually.

Clear the default shape assignment for every hou.NodeType in this
category.

`setDefaultShape(shape)`

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").
Pass None as the `shape` parameter to revert to the standard default.

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s hou.NodeType.

`defaultWireStyle()` → `str`

Return the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

Return the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

`setDefaultWireStyle(wirestyle)`

Set the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category. The supported wiring
styles are `"rounded"` and the empty string (or `None`). An empty string
uses the default straight wiring style.

Set the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

|  |  |
| --- | --- |
| See also | - [hou.nodeTypeCategories()](nodeTypeCategories.html) - [hou.objNodeTypeCategory()](objNodeTypeCategory.html) - [hou.sopNodeTypeCategory()](sopNodeTypeCategory.html) - [hou.dopNodeTypeCategory()](dopNodeTypeCategory.html) - [hou.copNodeTypeCategory()](copNodeTypeCategory.html) - [hou.cop2NodeTypeCategory()](cop2NodeTypeCategory.html) - [hou.shopNodeTypeCategory\_](shopNodeTypeCategory_.html) - [hou.vopNodeTypeCategory()](vopNodeTypeCategory.html) - [hou.ropNodeTypeCategory()](ropNodeTypeCategory.html) - [hou.chopNodeTypeCategory()](chopNodeTypeCategory.html) - [hou.cop2NetNodeTypeCategory()](cop2NetNodeTypeCategory.html) - [hou.vopNetNodeTypeCategory()](vopNetNodeTypeCategory.html) - [hou.chopNetNodeTypeCategory()](chopNetNodeTypeCategory.html) - [hou.managerNodeTypeCategory()](managerNodeTypeCategory.html) - [hou.rootNodeTypeCategory()](rootNodeTypeCategory.html) |

---

# hou.OpNodeTypeCategory

_Kind: unknown_



[hou](index.html)

# hou.OpNodeTypeCategory class

Represents a category of OP node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).

|  |  |
| --- | --- |
| Inheritance | - [hou.NodeTypeCategory](NodeTypeCategory.html)  - **hou.OpNodeTypeCategory** |

Use [hou.nodeTypeCategories()](nodeTypeCategories.html "Return a dictionary where the keys are the category names (e.g. Object,
Sop) and the values are hou.NodeTypeCategory objects.") to get a dict of node type category names to
NodeTypeCategory objects. You can use [hou.objNodeTypeCategory()](objNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(/obj/model).type().category() is
hou.objectNodeTypeCategory()."),
[hou.sopNodeTypeCategory()](sopNodeTypeCategory.html "Return the NodeTypeCategory instance for Houdini geometry (sop)
nodes."), etc. to directly access a particular node type
category.

See also [hou.OpNodeType](OpNodeType.html "Information common to all instances of a type of OP node.") and [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

## Methods 

`loadDSO(dso_path)`

Loads the HDK custom operator identified by the given file path for this
node type category. It will use the HOUDINI\_DSO\_PATH environment variable
to find it if necessary.

Loads the HDK custom operator identified by the given file path for this
node type category.

`createDigitalAsset(name=None, hda_file_name=None, description=None)` → `NodeType`

Create a digital asset in this category. Use
hou.Node.createDigitalAsset instead as the representative node
will setup the metadata properly.

name

The name of the node type that the new digital asset will define.
If `None`, nothing is done.

hda\_file\_name

The name of the hda file where Houdini will save the digital asset.
If `None` Houdini will use `$HOME/houdiniX.Y/hda/OPcustom.hda`.

description

The name that will appear in the tab menu. If None, Houdini will use
the name for the description.

Create a digital asset in this category.

`nodeVerbs()` → `dict` of `str` to [hou.SopVerb](SopVerb.html "Represents the code of a surface node.")

Return a dict mapping verb names to node verbs in this category.

Most verbs are named after their corresponding node type. Alternatively,
given a [hou.SopNode](SopNode.html "Represents a surface node."), one can use [hou.SopNode.verb](SopNode.html#verb) to extract
the verb.

Return a dict mapping verb names to node verbs in this category.

`nodeVerb(name)` → [hou.SopVerb](SopVerb.html "Represents the code of a surface node.") or None

Return a specific verb from the provided verb name. Returns None
if no matching verb is found.

Return a specific verb from the provided verb name.

`viewerStates(viewer_type)` → `tuple` of [hou.ViewerState](ViewerState.html "Describes an interactive state for a viewer pane.")

This method is not yet documented.

## Methods from [hou.NodeTypeCategory](NodeTypeCategory.html) 

`label()` → `str`

Returns the descriptive of this node type category that appears in
network editor panes.

Returns the descriptive of this node type category that appears in
network editor panes.

`name()` → `str`

Returns the name of this node type category.

Returns the name of this node type category.

`nodeTypes()` → `dict` of `str` to [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return a dict mapping node type names to node types in this category.

For example, if this node type category is SOPs, the keys in the dictionary
would be “box”, “sphere”, “polyextrude”, “subdivide”, etc.

Note that the node types in this category may not all be instances of
the same class. For example, most node types in the SOP node type category
are instances of [hou.SopNodeType](SopNodeType.html "This kind of NodeType contains extra attributes specific to SOP nodes."), but some, like SHOP networks, CHOP
networks, etc. are not.

```
# Access the box SOP's node type.
hou.sopNodeTypeCategory().nodeTypes()['box']
```

```
def findNodeTypes(node_type_category, pattern):
    '''Return a list of node types in a particular node type category
       whose names match a pattern.'''
    import fnmatch

    return [node_type
        for node_type_name, node_type in node_type_category.nodeTypes().items()
        if fnmatch.fnmatch(node_type_name, pattern)]
```

See also [hou.nodeType()](nodeType_.html "Takes a category object and a name, or just a full name string, and returns the corresponding NodeType object.").

Return a dict mapping node type names to node types in this category.

`nodeType(type_name)` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or None

Returns a single node type that matched the provided type name. Returns
None if the type name doesn’t match a node type in this category.

Returns a single node type that matched the provided type name.

`hasSubNetworkType()` → `bool`

Return True if the category has a primary sub-network node type
and False otherwise. For example, this method returns True for the
Sop node type category that has the “subnet” node type as its primary
sub-network node type. The method returns False for the VopNet node type
category that does not have a primary sub-network node type but has
multiple sub-network node types such as “displace”, “surface” and “fog”.

Return True if the category has a primary sub-network node type
and False otherwise.

`subNetworkType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or None

Return the category’s primary sub-network node type or None if the
category has no primary sub-network node type.

Return the category’s primary sub-network node type or None if the
category has no primary sub-network node type.

`defaultColor()` → [hou.Color](Color.html "Represents a color value.")

Return the color used to display a node of this type category in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set,
and no default color has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").

Return the color used to display a node of this type category in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set,
and no default color has been set for that node’s hou.NodeType.

`clearDefaultColors()`

Clear the default color assignment for every [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") in this
category. This method is faster than clearing the default for each node
type individually.

Clear the default color assignment for every hou.NodeType in this
category.

`setDefaultColor(color)`

Set the color used to display a node of this type in the
network view if the node’s [hou.nodeFlag.ColorDefault](nodeFlag/ColorDefault.html) flag is set,
and no default color has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").
Pass None as the `color` parameter to revert to the standard default.

Set the color used to display a node of this type in the
network view if the node’s hou.nodeFlag.ColorDefault flag is set,
and no default color has been set for that node’s hou.NodeType.

`defaultShape()` → `str`

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").

Return the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s hou.NodeType.

`clearDefaultShapes()`

Clear the default shape assignment for every [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") in this
category. This method is faster than clearing the default for each node
type individually.

Clear the default shape assignment for every hou.NodeType in this
category.

`setDefaultShape(shape)`

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.").
Pass None as the `shape` parameter to revert to the standard default.

Set the name of the shape used to display a node of this type in the
network view if no shape is explicitly assigned to the node,
and no default shape has been set for that node’s hou.NodeType.

`defaultWireStyle()` → `str`

Return the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

Return the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

`setDefaultWireStyle(wirestyle)`

Set the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category. The supported wiring
styles are `"rounded"` and the empty string (or `None`). An empty string
uses the default straight wiring style.

Set the name of the default wiring style used in networks consisting of
child nodes belonging to this node type category.

|  |  |
| --- | --- |
| See also | - [hou.nodeTypeCategories()](nodeTypeCategories.html) - [hou.objNodeTypeCategory()](objNodeTypeCategory.html) - [hou.sopNodeTypeCategory()](sopNodeTypeCategory.html) - [hou.dopNodeTypeCategory()](dopNodeTypeCategory.html) - [hou.copNodeTypeCategory()](copNodeTypeCategory.html) - [hou.cop2NodeTypeCategory()](cop2NodeTypeCategory.html) - [hou.shopNodeTypeCategory\_](shopNodeTypeCategory_.html) - [hou.vopNodeTypeCategory()](vopNodeTypeCategory.html) - [hou.ropNodeTypeCategory()](ropNodeTypeCategory.html) - [hou.chopNodeTypeCategory()](chopNodeTypeCategory.html) - [hou.cop2NetNodeTypeCategory()](cop2NetNodeTypeCategory.html) - [hou.vopNetNodeTypeCategory()](vopNetNodeTypeCategory.html) - [hou.chopNetNodeTypeCategory()](chopNetNodeTypeCategory.html) - [hou.managerNodeTypeCategory()](managerNodeTypeCategory.html) - [hou.rootNodeTypeCategory()](rootNodeTypeCategory.html) |

---

# hou.apexNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.apexNodeTypeCategory HOM function

Return the NodeTypeCategory instance for APEX nodes.

`apexNodeTypeCategory()` → NodeTypeCategory

---

# hou.chopNetNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.chopNetNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini channel container
(chopnet) nodes.

`chopNetNodeTypeCategory()` → NodeTypeCategory

---

# hou.chopNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.chopNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini channel (chop)
nodes.

`chopNodeTypeCategory()` → NodeTypeCategory

---

# hou.cop2NetNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.cop2NetNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini composite container
(cop2net) nodes.

`cop2NetNodeTypeCategory()` → NodeTypeCategory

---

# hou.cop2NodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.cop2NodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini composite (cop2)
nodes.

`cop2NodeTypeCategory()` → NodeTypeCategory

---

# hou.copNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.copNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini composite (cop)
nodes.

`copNodeTypeCategory()` → NodeTypeCategory

---

# hou.dataNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.dataNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini data nodes. These
nodes can never be instantiated, but exist to store namespaced data
inside of HDAs that doesn’t belong to a specific operator.

`dataNodeTypeCategory()` → NodeTypeCategory

---

# hou.dopNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.dopNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini dynamic (DOP)
nodes.

`dopNodeTypeCategory()` → NodeTypeCategory

---

# hou.lopNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.lopNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini lighting (lop) nodes.

`lopNodeTypeCategory()` → NodeTypeCategory

---

# hou.managerNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.managerNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini manager nodes. The
manager nodes are /obj, /out, /part, /ch, /shop, /img, and /vex.

`managerNodeTypeCategory()` → NodeTypeCategory

Note that some container node types, like the shop network node type,
are called managers in Houdini. The node type category for an instance
of those nodes will be the same as other nodes in that same network. For
example, a shop network in objects will be in the objects node type
category, while a shop network in a sop network will be in the geometry
node type category.

---

# hou.nodeTypeCategories()

_Kind: unknown_



[hou](index.html)

# hou.nodeTypeCategories HOM function

Return a dictionary where the keys are the category names (e.g. “Object”,
“Sop”) and the values are hou.NodeTypeCategory objects.

`nodeTypeCategories()` → dict of `str` to [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

---

# hou.objNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.objNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini object nodes. For
example, if /obj/model is an object then
hou.node(“/obj/model”).type().category() is
hou.objectNodeTypeCategory().

`objNodeTypeCategory()` → NodeTypeCategory

---

# hou.rootNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.rootNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini root (/) node. There
is only one instance of the root node, and it has its own node type
category.

`rootNodeTypeCategory()` → NodeTypeCategory

---

# hou.ropNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.ropNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini output (rop)
nodes.

`ropNodeTypeCategory()` → NodeTypeCategory

---

# hou.shopNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.shopNodeTypeCategory HOM function

Return the NodeTypeCategory object corresponding to shader (SHOP) nodes.

`shopNodeTypeCategory()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Be careful not to confuse this function with the class
[hou.ShopNodeTypeCategory](ShopNodeTypeCategory.html).

---

# hou.sopNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.sopNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini geometry (sop)
nodes.

`sopNodeTypeCategory()` → NodeTypeCategory

---

# hou.topNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.topNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini task (top) nodes.

`topNodeTypeCategory()` → NodeTypeCategory

---

# hou.vopNetNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.vopNetNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini vex builder
container (vopnet) nodes.

`vopNetNodeTypeCategory()` → NodeTypeCategory

---

# hou.vopNodeTypeCategory()

_Kind: unknown_



[hou](index.html)

# hou.vopNodeTypeCategory HOM function

Return the NodeTypeCategory instance for Houdini vex builder (VOP)
nodes.

`vopNodeTypeCategory()` → NodeTypeCategory

---
