# Scripting

# hou.ScriptEvalContext

_Kind: unknown_



[hou](index.html)

# hou.ScriptEvalContext class

Use this to temporarily change the scripting evaluation context within a Python code block.

## Methods 

`__init__(node_or_parm)`

Constructs a new ScriptEvalContext context manager. When used inside a
`with` code block, node and parameter evaluations will use the argument to
resolve relative paths and for adding data dependencies. The code block
will also have its hou.pwd() modified accordingly.

When constructed with a node, it behaves the same as calling hou.setPwd()
and then restoring it to the old node when the code block ends. For
example,

```
with hou.scriptEvalContext(some_node):
    print hou.pwd() # prints path for some_node
```

is equivalent to,

```
old_node = hou.pwd()
hou.setPwd(some_node)
print hou.pwd() # prints path for some_node
hou.setPwd(old_node)
```

When constructed with a parameter, relative node and parameter paths inside
the code block will be resolved using the parameter’s owner node. Data
dependencies will be added from the referenced parameter or node to this
parameter. This changes what [hou.evaluatingParm()](evaluatingParm.html "Return the parameter that is currently evaluating.") will return. Here’s
an example:

```
with hou.scriptEvalContext(some_parameter):
    # prints path for some_parameter's owner node
    print hou.pwd()
    # prints path for some_parameter
    print hou.evaluatingParm()
    # adds data dependency from the sibling test to some_parameter
    x = ch("test")
```

Constructs a new ScriptEvalContext context manager.

`node()`

Return the [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") for this context.

Return the hou.OpNode for this context.

`parm()`

Return the [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") for this context. Returns `None` if this context
was created from a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

- [hou.evaluatingParm()](evaluatingParm.html)

Return the hou.Parm for this context.

---

# hou.ShellIO

_Kind: unknown_



[hou](index.html)

# hou.ShellIO class

A proxy object that replaces Python’s `stdin`, `stdout`, and `stderr` streams within Houdini.

This class is mostly an implementation detail of how Houdini replaces Python’s standard streams with versions that allow Python input and output in Houdini windows and pane tabs.

The methods that might be useful outside of internal SideFX scripts are [addCloseCallback()](ShellIO.html#addCloseCallback), [removeCloseCallback()](ShellIO.html#removeCloseCallback), and [callbacks()](ShellIO.html#callbacks). These let you register functions that Houdini calls when the Python shell window or pane tab is closed (the equivalent of `atexit()` scripts in regular Python).

The other methods should be considered internal implementation details, and you should not use them.

## Methods 

`addDataForReading(data)`

`addEOFForReading()`

`addCloseCallback(callback)`

Register a Python callback to be called whenever the last Houdini
Python Shell is closed.

The argument is a callable object that expects no parameters.

```
def cleanup():
    # Here is where you would run your cleanup code when
    # the Python shell has closed.
    pass

hou.ui.shellIO().addCloseCallback(cleanup)
```

You might use this function to cleanly terminate any mechanisms that
are dependent on the Python shell. For example, you can register
a callback which disables an object from logging output messages to
the shell.

Register a Python callback to be called whenever the last Houdini
Python Shell is closed.

`closeCallbacks()` → `tuple` of callback

Return a tuple of all the Python callbacks that have been registered with
[hou.ShellIO.addCloseCallback](ShellIO.html#addCloseCallback).

Return a tuple of all the Python callbacks that have been registered with
hou.ShellIO.addCloseCallback.

`getAndClearWrittenData()` → string

`interruptShellThread()`

`isatty()` → `bool`

Implemented as part of the “file-like object” interface.

Implemented as part of the file-like object interface.

`isWaitingForCommand()` → bool

`readline(size=-1)` → string

Implemented as part of the “file-like object” interface.

Implemented as part of the file-like object interface.

`removeCloseCallback(callback)`

Remove a Python callback that was previously registered with
[hou.ShellIO.addCloseCallback](ShellIO.html#addCloseCallback). See [hou.ShellIO.addCloseCallback](ShellIO.html#addCloseCallback)
for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback was not previously
registered.

Remove a Python callback that was previously registered with
hou.ShellIO.addCloseCallback.

`setIsWaitingForCommand(on)`

`write(data)`

Implemented as part of the “file-like object” interface.

Implemented as part of the file-like object interface.

---

# hou.data

_Kind: unknown_



[hou](index.html)

# hou.data module

Functions for working with recipes.

See [recipes](../../network/recipes.html "How to save parameter settings and groups of nodes so you can recreate them when needed.") for more information.

## Functions 

## Recipes 

`saveNodePresetRecipe(name: str, label: str, location: str, node: hou.OpNode, nodetype_patterns: str="", comment: str="", nodes_only=False, children=False, editables=False, inputs=False, outputs=False, position=False, flags=True, parms: Union[bool, Sequence[hou.ParmTuple], Sequence[str]] = True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, verbose=False) -> None`

Saves parameters from a node as a preset recipe.
To apply parameters saved in a recipe, use [hou.data.applyNodePresetRecipe](data.html#applyNodePresetRecipe).

`name`

The internal name for the Data asset to store the recipe in.

`label`

The label for the recipe, used in menus where the user can select the recipe.

`location`

A string representing the path to the asset library (`.hda` file) to save the recipe asset into. Alternatively, if you use an `opdef:` path, such as `opdef:/Sop/my_asset` to reference an existing asset, Houdini will save the new recipe asset into the same library file as the referenced asset.

If you use the special string `Embedded`, the asset will be saved as part of the current scene file. This is sometimes useful for sharing a self-contained, working scene file.

`node`

A [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance to save data from.

`nodetype_patterns`

Houdini will show this as an available preset for node *types* whose internal name (**with category**, as in the string returned by [hou.NodeType.nameWithCategory](NodeType.html#nameWithCategory)) matches this pattern. See [Target node patterns](../../network/recipes.html#pattern) for more information. If this is empty, the recipe uses a pattern that only matches the node type of the `node` argument.

`children`

If this is `False`, the recipe only captures the top level nodes, ignoring nodes inside subnets and unlocked assets.

`editables`

If this is `False`, the recipe ignores nodes inside editable dive target networks inside assets.

`inputs`

If this is `True`, the recipe captures input connections.

`outputs`

If this is `True`, the recipe captures output connections.

`position`

If this is `True`, the recipe captures the node position.

`parms`

If this is `True`, the recipe captures any non-default parameter values, and spare parameters (depending on the `default_parmvalues` and `spareparms` arguments). If this is `False`, the recipe does not capture any parameters. Alternatively, you can specify a list of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") or [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances, or strings representing names of parameters to capture.

See [common save options](data.html#common_save) below.

Saves parameters from a node as a preset recipe.

`applyNodePresetRecipe(name: str, node: hou.OpNode, parmsTrue, parmtemplates=True, children=True, editables=True, skip_notes=True)` → `dict[str, Any]`

Applies the recipe specified by `name` to the given [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance.

`name`

The internal name of the recipe to apply to `node`.

`node`

A [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance to apply the recipe to.

See [common apply options](data.html#common_apply) below.

Returns a dictionary containing information about how the recreated contents of the recipe.

Applies the recipe specified by name to the given hou.OpNode instance.

`saveDecorationRecipe(name: str, label: str, location: str, central_node: [hou.OpNode], decorator_items: Collection[hou.NetworkItem], nodetype_patterns="", comment="", generic_tags: Sequence[hou.NetworkItem]=None, selected_node: hou.NetworkMovableItem=None, nodes_only=False, central_children=False, children=True, central_editables=False, editables=True, flags=False, central_parms: Union[bool, Sequence[hou.ParmTuple], Sequence[str]]=True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, verbose=False) -> None`

Saves a set of network items as a [decoration recipe](../../network/recipes.html#decoration).
To apply a saved decoration recipe, use [hou.data.applyDecorationRecipe](data.html#applyDecorationRecipe).

`name`

The internal name for the Data asset to store the recipe in.

`label`

The label for the recipe, used in menus where the user can select the recipe.

`location`

A string representing the path to the asset library (`.hda` file) to save the recipe asset into. Alternatively, if you use an `opdef:` path, such as `opdef:/Sop/my_asset` to reference an existing asset, Houdini will save the new recipe asset into the same library file as the referenced asset.

If you use the special string `Embedded`, the asset will be saved as part of the current scene file. This is sometimes useful for sharing a self-contained, working scene file.

`central_node`

A `[Hom:hou.OpNode]` instance to use as the “central” node of the decoration. See [decoration recipes](../../network/recipes.html#decoration) for more information.

`decorator_items`

A collection of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") instances to capture as the contents of the recipe.

`nodetype_patterns`

Houdini will show this as an available preset for node *types* whose internal name (**with category**, as in the string returned by [hou.NodeType.nameWithCategory](NodeType.html#nameWithCategory)) matches this pattern. See [Target node patterns](../../network/recipes.html#pattern) for more information. If this is empty, the recipe uses a pattern that only matches the node type of the `node` argument.

`children`

Whether to recursively save the contents of subnetworks and unlocked assets *other than* the central node.

`central_children`

Whether to recursively save the contents of the central node (if it is a subnetwork or unlocked asset).

`editables`

Whether to save the contents of editable dive targets inside assets *other than* the central node.

`central_editables`

Whether to save the contents of editable dive targets inside the central node, if any.

`parms`

Whether to save parameter values on nodes *other than* the central node.

`central_parms`

If this is `True`, the recipe captures any non-default parameter values, and spare parameters (depending on the `default_parmvalues` and `spareparms` arguments). If this is `False`, the recipe does not capture any parameters. Alternatively, you can specify a list of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") or [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances, or strings representing names of parameters to capture.

See [common save options](data.html#common_save) below.

Saves a set of network items as a decoration recipe.

`applyDecorationRecipe(name: str, central_node: hou.OpNode, insert_mode=False, parms=True, parmtemplates=True, children=True, editables=True, skip_notes=True) -> dict[str, Any]`

Applies the decoration recipe specified by `name` to the given [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance.

`name`

The internal name of the recipe to apply to `node`.

`central_node`

The “target” [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance to apply the decoration to. Parameters saved from the central node in the recipe are applied to this node, and decoration items from the recipe are recreated around it.

`insert_mode`

Rewire existing connections into and out of the given node.

See [common apply options](data.html#common_apply) below.

Applies the decoration recipe specified by name to the given hou.OpNode instance.

`saveTabToolRecipe(name: str, label: str, location: str, anchor_node: hou.Node, items: Sequence[hou.NetworkMovableItem]=None, tab_submenu="Recipes", icon="BUTTONS_recipe", comment="", generic_tags: Sequence[hou.NetworkMovableItem] = None, selected_node: hou.NetworkMovableItem = None, nodes_only=False, central_children=False, children=True, central_editables=False, editables=True, flags: bool=False, central_parms: Union[bool, Sequence[hou.ParmTuple], Sequence[str]] = True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, verbose=False) -> None`

`name`

The internal name for the Data asset to store the recipe in.

`label`

The label for the recipe, used in menus where the user can select the recipe.

`location`

A string representing the path to the asset library (`.hda` file) to save the recipe asset into. Alternatively, if you use an `opdef:` path, such as `opdef:/Sop/my_asset` to reference an existing asset, Houdini will save the new recipe asset into the same library file as the referenced asset.

If you use the special string `Embedded`, the asset will be saved as part of the current scene file. This is sometimes useful for sharing a self-contained, working scene file.

`anchor_node`

A [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") instance to include as part of the recipe. When you drop the tool in a network later, the position you choose is applied to this node, and the other items in the recipe are positioned relative to it.

`items`

A collection of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") instances to include in the tool recipe.

`tab_submenu`

The label of the category submenu in which the new tool should appear on the tab menu. You can have the tool appear in multiple submenus by entering multiple menu labels separated by commas. For example, `File IO, Recipes` will make the tool appear in both the **File IO** and **Recipes** submenus of the tab menu.

`children`

Whether to recursively save the contents of subnetworks and unlocked assets *other than* the central node.

`central_children`

Whether to recursively save the contents of the central node (if it is a subnetwork or unlocked asset).

`editables`

Whether to save the contents of editable dive targets inside assets *other than* the central node.

`central_editables`

Whether to save the contents of editable dive targets inside the central node, if any.

`parms`

Whether to save parameter values on nodes *other than* the central node.

`central_parms`

If this is `True`, the recipe captures any non-default parameter values, and spare parameters (depending on the `default_parmvalues` and `spareparms` arguments). If this is `False`, the recipe does not capture any parameters. Alternatively, you can specify a list of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") or [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances, or strings representing names of parameters to capture.

See [common save options](data.html#common_save) below.

`applyTabToolRecipe(name: str, kwargs: dict[str, Any], parms=True, parmtemplates=True, children=True, editables=True, skip_notes=True) -> dict[str, Any]`

Recreates the contents of a tool recipe, as if the user had chosen the recipe from the tab menu in a network editor.

`name`

The internal name of the recipe to apply to `node`.

`kwargs`

A dictionary containing arguments to pass to the tool script when it runs. Normally this is created by Houdini when the user chooses a tool from the tab menu, but to run the recipe programmatically you must create this dictionary yourself. The dictionary should contain the following keys:

`pane`

A [hou.NetworkEditor](NetworkEditor.html "Represents a Network Editor panetab.") instance in which to run the tool.

`inputs`

An optional sequence of node names. If non-empty, this simulates the user starting an output wire and then choosing the tool from the tab menu, or dropping the tool on an existing wire.

`outputs`

An optional sequence of node names. If non-empty, this simulates starting an input wire and then choosing the tool from the tab menu, or dropping the tool on an existing wire.

`nodepositionx`, `nodepositiony`

The network editor position at which to create the tool contents. This simulates the user clicking the position after choosing the tool.

See [common apply options](data.html#common_apply) below.

Recreates the contents of a tool recipe, as if the user had chosen the recipe from the tab menu in a network editor.

### Common recipe save options 

`comment`

Optional comment string to associate with the recipe.

`flags`

If this is `True`, the recipe captures flag states.

`nodes_only`

If this is `True`, the recipe only saves nodes, ignoring sticky notes, network boxes, and dots.

`generic_tags`

(For tool and decoration recipes.) A collection of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") instances. When you later call [hou.data.applyDecorationRecipe](data.html#applyDecorationRecipe), and items listed in this collection are recreated as part of the the recipe, a mapping of their original name to their new name is included in the dictionary returned by `applyDecorationRecipe()`, so you can get the recreated versions of individual items by name.

`selected_node`

(For tool and decoration recipes.) An optional [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") instance. Specifies which item should be selected after applying the recipe.

`spareparms`

If this is `True`, the recipe captures any [spare parameters](../../network/spare.html "How to add extra parameters to an individual node.") on the node.

`parms_as_brief`

Normally, the recipe stores parameters in a compact form where possible. If this is `False`, it stores all parameters with full structure. This option mainly exists for debugging.

`default_parmvalues`

Normally, when `parms` is `True`, the recipe only captures parameters with non-default values. If this is `True`, the recipe also captures parameters set to the default value. If the `parms` argument is a list of parameters to capture, this is ignored.

`evaluate_parmvalues`

If this is `True`, the recipe captures the evaluated value of the parameters at the current time (including expanding variables in strings), instead of capturing expressions and keyframe animation.

`parmtemplates`

If this is `"spare_only"`, the recipe only captures parameter template data for spare parameters so it can recreate them. If this is `"all"`, the recipe captures template data for all parameters. This option mainly exists for debugging.

`metadata`

If this is `True`, the recipe captures additional information about the node.

`verbose`

Normally, the recipe does not capture options that can be inferred, such as options at their default value. If this is `True`, the recipe captures every setting. This option mainly exists for debugging.

### Common recipe apply options 

`parms`

If this is `False`, do not apply any parameter data stored in the recipe to the node.

`parmtemplates`

If this is `False`, do not apply any template settings or recreate any spare parameters stored in the recipe.

`children`

If this is `False`, do not recursively recreate any child network data stored in the recipe.

`editables`

If this is `False`, do not recreate the contents of any editable dive targets stored in the recipe.

`skip_notes`

If this is `True`, do not recreate any sticky notes stored in the recipe.

## As data functions 

`dataFromParms(parms: Sequence[hou.ParmTuple], values=True, parms:Union[bool, Sequence[hou.ParmTuple], Sequence[str]] = True, default_values=False, evaluate_values=False, locked=True, brief=True, multiparm_instances=True, metadata=False, callback: Callable = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the given list of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects.

Returns a JSON-like data structure representing the given list of hou.ParmTuple objects.

`selectedItemsAsData(nodes_only=False, children=True, editables=True, inputs=True, outputs=False, position=True, flags=True, parms=True, spareparms=True, parms_as_brief=True, default_parmvalues=False, evaluate_parmvalues=False, parmtemplates="spare_only", metadata=False, callback: Callable = None, anchor_position: hou.Vector2 = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the currently selected network items.

Returns a JSON-like data structure representing the currently selected network items.

`itemsAsData(items: Sequence[hou.NetworkMovableItems], nodes_only=False, children=True, editables=True, inputs=True, position=True, flags=True, parms=True, anchor_position: hou.Vector2 = None) -> dict[str, Any]`

Returns a JSON-like data structure representing the given network items.

Returns a JSON-like data structure representing the given network items.

`createItemsFromData(parent: hou.OpNode, data: dict[str, Any], external_connections=True, start_position: hou.Vector2 = None) -> dict[str, hou.NetworkMovableItem]`

Given a network node and JSON-like data structure as returned by `hou.data.itemsAsData()`, recreate the data items inside the network. Returns a dictionary mapping the names of the original captured items to the corresponding recreated items.

Given a network node and JSON-like data structure as returned by hou.data.itemsAsData(), recreate the data items inside the network.

`clusterItemsAsData(items: Sequence[hou.NetworkMovableItems], start_tags: Union[bool, Sequence[hou.NetworkMovableItems]] = True, end_tags: Union[bool, Sequence[hou.NetworkMovableItems]] = True, Union[bool, Sequence[hou.NetworkMovableItems]] = False, target_childen=False, target_editables=False, target_parms=True, action_behavior="default") -> dict[str, Any]`

Returns a JSON-like data structure representing the given network items. The returned dictionary includes what would be returned by `hou.data.itemsAsData()` in a key, along with various other properties related to the given items.

Returns a JSON-like data structure representing the given network items.

`createClusterItemsFromData(parent: hou.OpNode, data: dict[str, Any], target_node: hou.Node = None, clear_content=False, external_connections=False, create_exteriors=False) -> dict[str, Any]`

Given a network node and JSON-like data structure as returned by `hou.data.clusterItemsAsData()`, recreate the data items inside the network. Returns a dictionary containing information about how the items were recreated.

Given a network node and JSON-like data structure as returned by hou.data.clusterItemsAsData(), recreate the data items inside the network.

|  |  |
| --- | --- |
| See also | - [Recipes](../../network/recipes.html) - [Data-related HOM methods](../../network/recipes.html#hom) |

---

# hou.decode()

_Kind: unknown_



[hou](index.html)

# hou.decode HOM function

Decodes a variable or geometry attribute name that was previously encoded.

`decode(str) -> str`

This method is deprecated in favor of [hou.text.decode](text.html#decode).

---

# hou.encode()

_Kind: unknown_



[hou](index.html)

# hou.encode HOM function

Encodes any string into a valid variable or geometry attribute name.

`encode(str) -> str`

This method is deprecated in favor of [hou.text.encode](text.html#encode).

---

# hou.expandString()

_Kind: unknown_



[hou](index.html)

# hou.expandString HOM function

Expands global variables and expressions in a string at the current frame.

`expandString(str) -> str`

This method is deprecated in favor of [hou.text.expandString](text.html#expandString).

---

# hou.expandStringAtFrame()

_Kind: unknown_



[hou](index.html)

# hou.expandStringAtFrame HOM function

Expands global variables and expressions in a string at a given frame.

`expandStringAtFrame(str, frame_number) -> str`

This method is deprecated in favor of [hou.text.expandStringAtFrame](text.html#expandStringAtFrame).

---

# hou.expressionGlobals()

_Kind: unknown_



[hou](index.html)

# hou.expressionGlobals HOM function

Return the globals dictionary used by the parameter expression evaluation
namespace.

`expressionGlobals()` → dict

When Houdini evaluates a Python expression inside a parameter, it uses a
separate namespace. This way, Houdini can run `from hou import *` and
`from hou.session import *` in that namespace, allowing you to drop the
`hou.` and `hou.session.` prefixes in your expressions, and the global
namespace does not get polluted.

In Python, namespaces are stored as dictionaries. This function returns the
dictionary for the Python parameter expression namespace. It is analogous to
the builtin `globals` function, which returns you the dictionary for the
current namespace.

You might use this function from the `pythonrc.py` file to set up Python
functions that can be called from any Python parameter expression. For
example, if you put your functions in a module called `expr`, you might
put the following in `pythonrc.py`:

```
import expr
hou.expressionGlobals()['expr'] = expr
```

Then, from a Python expression, you could write `expr.foo()`, where `foo` is
a function defined in your `expr` module.

You can also use this dictionary with Python’s `exec` statement. The following
example also imports the `expr` module into the both the global and expression
namespaces:

```
code = compile("import expr", "<generated_code>", "exec")
exec code
exec code in hou.expressionGlobals()
```

See [Python Parameter Expressions](../expressions.html "You can write parameter expressions in Python instead of the default Hscript expression language.") for more information on
using Python expressions in parameters.
See [startup scripts](../locations.html#startup) for more information about
`pythonrc.py`.

---

# hou.getEnvConfigValue()

_Kind: unknown_



[hou](index.html)

# hou.getEnvConfigValue HOM function

Return the value of the specified Houdini environment variable as Houdini will treat it.

`getEnvConfigValue(name, default_value=None)` → `str`

Return the value of the specified Houdini environment variable as Houdini will
treat it. This is essentially a wrapper around [hou.getenv()](getenv.html "Return the value of the specified Houdini environment variable.") that treats
managed Houdini environment variables as a special case to return the default
value that will be used by Houdini if the environment variable does not exist
or a clamped value if it does exist but exceeds the allowed bounds. It will
return `default_value` if the environment variable does not exist and is not
a managed Houdini environment variable for which we have a known default.

Note that for unset path variables this will not typically reflect the paths
that Houdini will end up using in their place.

|  |  |
| --- | --- |
| See also | - [hou.getenv()](getenv.html) - [hou.putenv()](putenv.html) - [hou.unsetenv()](unsetenv.html) |

---

# hou.getenv()

_Kind: unknown_



[hou](index.html)

# hou.getenv HOM function

Return the value of the specified Houdini environment variable.

`getenv(name, default_value=None)` → `str`

Return the value of the specified Houdini environment variable. Return `default_value` if the environment variable does not exist.

Consider using [hou.getEnvConfigValue()](getEnvConfigValue.html "Return the value of the specified Houdini environment variable as Houdini will treat it.") instead for environment variables
that Houdini recognizes and manages.

|  |  |
| --- | --- |
| See also | - [hou.getEnvConfigValue()](getEnvConfigValue.html) - [hou.putenv()](putenv.html) - [hou.unsetenv()](unsetenv.html) |

---

# hou.helpServerUrl()

_Kind: unknown_



[hou](index.html)

# hou.helpServerUrl HOM function

Return the base URL for all Houdini help pages.

`helpServerUrl()` → string

---

# hou.hscript()

_Kind: unknown_



[hou](index.html)

# hou.hscript HOM function

Executes an HScript command

`hscript(command)` → tuple of strings

Returns a tuple of two strings: the regular output of the executed command,
and the error output.

You can specify multiple commands using `;` or `\n` as the separator.

---

# hou.hscriptCommandHelp()

_Kind: unknown_



[hou](index.html)

# hou.hscriptCommandHelp HOM function

Return the text help of an hscript command. This function is used to
help re-implement hscript commands in Python.

`hscriptCommandHelp(command_name)` → string

---

# hou.hscriptExpandString()

_Kind: unknown_



[hou](index.html)

# hou.hscriptExpandString HOM function

Deprecated: Use expandString.

`hscriptExpandString(str) -> string`

Warning

This is deprecated. Use [hou.text.expandString](text.html#expandString) instead.

|  |  |
| --- | --- |
| See also | - [hou.expandString()](expandString.html) |

---

# hou.hscriptExpression()

_Kind: unknown_



[hou](index.html)

# hou.hscriptExpression HOM function

Evaluate an Hscript expression.

`hscriptExpression(expression_string)` → `float`, `str`, or `tuple`

Given an expression string, this function evaluates it as though it was an
HScript expression on a parameter. The return type depends on the expression.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the expression is invalid or generates an
error occur during evaluation.

```
>>> hou.hscriptExpression("$HIP")
'/path/to/hip/directory'
>>> hou.hscriptExpression("$F")
1.0
>>> hou.hscriptExpression('vector("[1, 2, 3]")')
(1.0, 2.0, 3.0)
>>> hou.hscriptExpression('matrix("[[1, 2][3, 4]]")')
((1.0, 2.0), (3.0, 4.0))
>>> hou.hscriptExpression("hello")
'hello'
>>> hou.hscriptExpression("'hello'")
'hello'
>>> hou.hscriptExpression("'hello' + ' world'")
'hello world'
>>> hou.hscriptExpression('"$F"')
'1'
>>> hou.hscriptExpression("'$F'")
'$F'
```

This function is somewhat similar to [hou.expandString()](expandString.html "Expands global variables and expressions in a string at the current frame."), however,
expandString will replace the portions of the string containing variables,
leaving the rest of the string unchanged. If the variable is unknown, it will
not do any expansion.

```
>>> hou.expandString("$HOME")
'/home/me'
>>> hou.expandString("HOME is $HOME")
'HOME is /home/me'
>>> hou.hscriptExpression("HOME is $HOME")
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 19331, in hscriptExpression
    return _hou.hscriptExpression(*args)
OperationFailed: The attempted operation failed.
Syntax error - extra tokens detected in expression
>>> hou.expandString("$F")
'1'
>>> hou.expandString('"$F"')
'"1"'
>>> hou.hscriptExpression("$GARBAGE")
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 19331, in hscriptExpression
    return _hou.hscriptExpression(*args)
OperationFailed: The attempted operation failed.
Undefined variable
>>> hou.expandString("$GARBAGE")
'$GARBAGE'
>>> hou.hscript("echo -n $GARBAGE")[0]
''
>>> hou.expandString("")
''
>>> hou.hscriptExpression("")
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 19331, in hscriptExpression
    return _hou.hscriptExpression(*args)
OperationFailed: The attempted operation failed.
Invalid expression
```

|  |  |
| --- | --- |
| See also | - [hou.hscriptFloatExpression()](hscriptFloatExpression.html) - [hou.hscriptStringExpression()](hscriptStringExpression.html) - [hou.hscriptVectorExpression()](hscriptVectorExpression.html) - [hou.hscriptMatrixExpression()](hscriptMatrixExpression.html) - [hou.expandString()](expandString.html) - [hou.expandStringAtFrame()](expandStringAtFrame.html) |

---

# hou.hscriptFloatExpression()

_Kind: unknown_



[hou](index.html)

# hou.hscriptFloatExpression HOM function

Evaluate an Hscript expression as a float.

`hscriptFloatExpression(expression)` → float

This function will force the return type to be a float.

Most of the time, you want to use [hou.hscriptExpression()](hscriptExpression.html "Evaluate an Hscript expression.") over this
function. See it for more examples.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the expression is invalid or generates an
error occur during evaluation.

If the expression contains variables, Houdini will attempt to evaluate them
as floats, and use the value 0.0 if they cannot be converted to floats.
However, if the expression definitely evaluates to a string that does not
start with a number, this function raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

```
>>> hou.hscriptFloatExpression("3")
3.0
>>> hou.hscriptFloatExpression("'3'")
3.0
>>> hou.hscriptFloatExpression("'3X'")
3.0
>>> hou.hscriptFloatExpression("'X3'")
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 9359, in hscriptFloatExpression
    return _hou.hscriptFloatExpression(*args)
OperationFailed: The attempted operation failed.
Bad data type for function or operation
>>> hou.hscriptFloatExpression("3X")
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 9359, in hscriptFloatExpression
    return _hou.hscriptFloatExpression(*args)
OperationFailed: The attempted operation failed.
Syntax error - extra tokens detected in expression
>>> hou.hscriptFloatExpression("$F")
1.0
>>> hou.hscriptFloatExpression('"$F"')
1.0
>>> hou.hscriptFloatExpression("$HOME")
0.0
>>> hou.hscriptFloatExpression('"$HOME"')
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 9359, in hscriptFloatExpression
    return _hou.hscriptFloatExpression(*args)
OperationFailed: The attempted operation failed.
Bad data type for function or operation
>>> hou.hscriptFloatExpression("'$F'")
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/opt/hfs10.5/houdini/python2.5libs/hou.py", line 9359, in hscriptFloatExpression
    return _hou.hscriptFloatExpression(*args)
OperationFailed: The attempted operation failed.
Bad data type for function or operation
```

|  |  |
| --- | --- |
| See also | - [hou.hscriptExpression()](hscriptExpression.html) - [hou.hscriptStringExpression()](hscriptStringExpression.html) - [hou.hscriptVectorExpression()](hscriptVectorExpression.html) - [hou.hscriptMatrixExpression()](hscriptMatrixExpression.html) |

---

# hou.hscriptMatrixExpression()

_Kind: unknown_



[hou](index.html)

# hou.hscriptMatrixExpression HOM function

Evaluate an Hscript expression as a matrix.

`hscriptMatrixExpression(expression)` → tuple of tuple of floats

This function will force the return type to be an Hscript matrix.
Because Hscript matrices can be be of different sizes, the value is
returned as a tuple of tuples of floats. If you know the matrix is a
particular size, you can construct a Matrix3/Matrix4 out of the return
value.

Most of the time, you want to use [hou.hscriptExpression()](hscriptExpression.html "Evaluate an Hscript expression.") over this
function.

```
xform = hou.Matrix4(hou.hscriptMatrixExpression('doptransform("/obj/dopnet1", "obj0", "Geometry")'))
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the expression is invalid or generates an
error during evaluation.

|  |  |
| --- | --- |
| See also | - [hou.hscriptExpression()](hscriptExpression.html) - [hou.hscriptFloatExpression()](hscriptFloatExpression.html) - [hou.hscriptStringExpression()](hscriptStringExpression.html) - [hou.hscriptVectorExpression()](hscriptVectorExpression.html) - [hou.Matrix3](Matrix3.html) - [hou.Matrix4](Matrix4.html) |

---

# hou.hscriptStringExpression()

_Kind: unknown_



[hou](index.html)

# hou.hscriptStringExpression HOM function

Evaluate an Hscript expression as a string.

`hscriptStringExpression(expression)` → string

This function will force the return type to be a string. If the expression
does not evaluate to a string, this function returns its string representation.

Most of the time, you want to use [hou.hscriptExpression()](hscriptExpression.html "Evaluate an Hscript expression.") over this
function. See it for more examples.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the expression is invalid or generates an
error occur during evaluation.

```
>>> hou.hscriptStringExpression("3")
'3'
>>> hou.hscriptStringExpression('"3"')
'3'
>>> hou.hscriptStringExpression("$F")
'1'
>>> hou.hscriptStringExpression('vector("[1, 2, 3]")')
'[1,2,3]'
```

|  |  |
| --- | --- |
| See also | - [hou.hscriptExpression()](hscriptExpression.html) - [hou.hscriptFloatExpression()](hscriptFloatExpression.html) - [hou.hscriptVectorExpression()](hscriptVectorExpression.html) - [hou.hscriptMatrixExpression()](hscriptMatrixExpression.html) |

---

# hou.hscriptVectorExpression()

_Kind: unknown_



[hou](index.html)

# hou.hscriptVectorExpression HOM function

Evaluate an Hscript expression as a vector.

`hscriptVectorExpression(expression)` → tuple of floats

This function will force the return type to be an Hscript vector.
Because Hscript vectors can be be of different lengths, the value is
returned as a tuple of floats. If you know the vector is a particular
length, you can construct a Vector2/Vector3/Vector4 out of the return
value.

Most of the time, you want to use [hou.hscriptExpression()](hscriptExpression.html "Evaluate an Hscript expression.") over this
function.

```
vector = hou.Vector3(hou.hscriptVectorExpression('vtorigin("/obj/geo1", "/obj/geo2")'))
print vector.length()
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the expression is invalid or generates an
error occur during evaluation.

|  |  |
| --- | --- |
| See also | - [hou.hscriptExpression()](hscriptExpression.html) - [hou.hscriptFloatExpression()](hscriptFloatExpression.html) - [hou.hscriptStringExpression()](hscriptStringExpression.html) - [hou.hscriptMatrixExpression()](hscriptMatrixExpression.html) - [hou.Vector2](Vector2.html) - [hou.Vector3](Vector3.html) - [hou.Vector4](Vector4.html) |

---

# hou.incrementNumberedString()

_Kind: unknown_



[hou](index.html)

# hou.incrementNumberedString HOM function

Increments the number in a string, or appends a number to the string.

`incrementNumberedString(str) -> str`

This method is deprecated in favor of [hou.text.incrementNumberedString](text.html#incrementNumberedString).

---

# hou.putenv()

_Kind: unknown_



[hou](index.html)

# hou.putenv HOM function

Set the value of the specified Houdini environment variable.

`putenv(name, value)`

Set the value of the specified Houdini environment variable.

|  |  |
| --- | --- |
| See also | - [hou.getenv()](getenv.html) - [hou.unsetenv()](unsetenv.html) |

---

# hou.registerOpdefPath()

_Kind: unknown_



[hou](index.html)

# hou.registerOpdefPath HOM function

Tells Houdini’s web server to use the specified prefix as a handler to serve opdef requests.

`registerOpdefPath("/opdef", "server_name", port="")`

When the server receives a request whose path starts with `prefix`, the server will respond with the corresponding opdef section data. The `port` can be optionally specified if the handler should run off a port other than the main server port.

Call this function before you call [/hom/hou/run.html](run.html), not from a URL handler.

For example, if you do this:

```
hou.registerOpdefPath("/opdef")
```

…and the client requests this server path:

```
/opdef/obj/geo?Help
```

…then the server will automatically serve the section `Help` from the `geo` node.

Note

If a URL handler has a URL more specific (matches more path parts) than the opdef path prefix, the server will use the handler instead of opdef lookup.

For example, even if you registered the opdef from above, if the client requested `/opdef/geo/foo.bgeo` and you have a dynamic handler for `/opdef/geo`, the server would use the handler instead of using the opdef handler.

This might be useful if you need a few dynamically generated opdef handlers mixed in with the static opdef handler. However, it’s usually best to avoid the confusion and keep opdef resources separate from dynamic resources, such as by using the default `/opdef` prefix for opdef section requests.

|  |  |
| --- | --- |
| See also | - [hwebserver](hwebserver.html) |

---

# hou.unsetenv()

_Kind: unknown_



[hou](index.html)

# hou.unsetenv HOM function

Unset the specified Houdini environment variable.

`unsetenv(name)`

Unset the specified Houdini environment variable.

|  |  |
| --- | --- |
| See also | - [hou.getenv()](getenv.html) - [hou.putenv()](putenv.html) |

---
