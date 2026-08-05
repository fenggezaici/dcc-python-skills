# Getting started

# hou.HOM introduction

_Kind: unknown_



[Python scripting](index.html)

# HOM introduction

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Getting Started](#getting-started) - [Loading Hip Files](#loading-hip-files) - [Accessing Nodes](#accessing-nodes) - [Working with Animated Parameters and Keyframes](#working-with-animated-parameters-and-keyframes) - [Working with Objects and Transformations](#working-with-objects-and-transformations) - [Where to find error messages](#where-to-find-error-messages) - [Interpreting Python error messages](#interpreting-python-error-messages) - [Tips](#tips) |

## Overview 

Here’s a quick example of how to use HOM to accomplish a simple
task in Houdini. Don’t worry if you don’t understand the details
of this example – it will give you a flavor of what scripting
Houdini is like.

Choose **Windows ▸ Python Shell** to open an interactive
Python Shell window.

```
# Print out a tree of all the nodes in the scene:
>>> def print_tree(node, indent=0):
...     for child in node.children():
...         print (" " * indent + child.name())
...         print_tree(child, indent + 3)
... # Press Enter to finish the definition

>>> print_tree(hou.node('/'))
obj
   cam1
      file1
      properties
         standard
out
part
ch
shop
img
   img1
vex
```

## Getting Started 

When you open Houdini’s Python shell, you’ll notice it greets you with
the `>>>` prompt and waits for you to enter Python expressions or
statements. Even if you don’t plan on writing large Python scripts, the
Python shell is invaluable as a handy calculator:

```
>>> 2 + 2
4
>>> 0.03 * 25.1
0.753
>>> min(hou.frame(), 7) * 3
3.0
```

What is hou.frame(), you might ask? Houdini’s Python API is implemented in
a module named `hou`, short for Houdini. Just like `os.getcwd` is a function
in the `os` module, `hou.frame` is a function in the `hou` module, and it
returns the current frame number. Note that you don’t need to write `import
hou` to use the hou module, since Houdini automatically imports the hou module
when it starts up.

Press Ctrl+D to close a floating Python shell window. See the main menu
for the shortcut to open the floating Python shell window.

Python shells can be inside panes if you don’t want to use a floating
window.

In the Python shell, `Home` and `⌃ Ctrl` + `A` will move to the beginning of the
line, `End` and `⌃ Ctrl` + `E` will move to the end, and up and down will navigate
through the history.

You can’t use `⌃ Ctrl` + `C` to copy from the Python shell, since Ctrl+C will
send a KeyboardInterrupt exception. To copy text from a Python shell,
right-click and select Copy.

## Loading Hip Files 

Use the [hou.hipFile](hou/hipFile.html "Functions for working with the current scene (.hip) file.") submodule to save/load the current session to/from
hip files. Note that [hou.hipFile.load](hou/hipFile.html#load) will throw a [hou.LoadWarning](hou/LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings.")
exception if there were warnings, even though the file was loaded successfully.
The following code will print out warnings and continue the rest of the
script.

```
# Print out load warnings, but continue on a successful load.
try:
    hou.hipFile.load("myfile.hip")
except hou.LoadWarning as e:
    print(e)
```

## Accessing Nodes 

Because Houdini is designed around nodes (e.g. SOPs, DOPs, Object nodes, etc.),
you're likely to manipulate them in scripts. Here’s a brief primer to get
started.

The [hou.node](hou/node_.html "Given a path string, return a Node object.  Return None if the path does not
refer to a node.") function takes a path to a node and returns a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")
object, or None if the path is invalid.

```
# Empty out the current session.
>>> hou.hipFile.clear()

>>> hou.node('/obj')
<hou.OpNode at /obj>
>>> # hou.node returned a hou.OpNode object corresponding to the /obj node

>>> n = hou.node('/asdfasdf')
>>> # The node path was invalid, so n will be the None object.
>>> print(n)
None

>>> g = hou.node('/obj').createNode('geo')
>>> g
<hou.ObjNode of type geo at /obj/geo1>
>>> # g is hou.OpNode object corresponding to the newly created /obj/geo1 node.
>>> # Note that g is actually a hou.ObjNode instance, which is a subclass of
>>> # hou.OpNode.

>>> # The parm method on hou.OpNode objects returns a hou.Parm object (or None
>>> # if the parameter name is invalid).
>>> tx = g.parm('tx')
>>> tx
<hou.Parm tx in /obj/geo1>

>>> # Evaluate the parameter and change its value.
>>> tx.eval()
0.0
>>> tx.set(3.5)
>>> tx.eval()
3.5

>>> hou.node('/obj/geo1').parm('tx').eval()
3.5
>>> # hou.parm is a shortcut to access a parm directly.
>>> hou.parm('/obj/geo1/tx').eval()
3.5
>>> # hou.evalParm is a shortcut to evaluate a parameter.
>>> hou.evalParm('/obj/geo1/tx')
3.5
>>> # hou.ch is exactly the same as hou.evalParm.
>>> hou.ch('/obj/geo1/tx')
3.5

>>> # hou.Parm.name returns the name of the parameter, and hou.OpNode.parms
>>> # Returns a tuple of all the Node's parameters.
>>> [p.name() for p in g.parms()]
['stdswitcher1', 'stdswitcher2', 'stdswitcher3', 'stdswitcher4', 'keeppos',
'pre_xform', 'xOrd', 'rOrd', 'tx', 'ty', 'tz', 'rx', 'ry', 'rz', 'sx', 'sy',
'sz', 'px', 'py', 'pz', 'scale', 'lookatpath', 'lookup', 'pathobjpath',
'roll', 'pos', 'uparmtype', 'pathorient', 'upx', 'upy', 'upz', 'bank',
'shop_materialpath', 'shop_materialopts', 'tdisplay', 'display',
'use_dcolor', 'dcolorr', 'dcolorg', 'dcolorb', 'picking', 'pickscript',
'caching', 'vport_shadeopen', 'vport_displayassubdiv', 'vm_phantom',
'vm_renderable', 'folder01', 'folder02', 'folder03', 'folder04',
'categories', 'reflectmask', 'lightmask', 'geo_velocityblur',
'vm_shadingquality', 'vm_rayshadingquality', 'vm_rmbackface',
'shop_geometrypath', 'vm_rendersubd', 'vm_renderpoints', 'vm_metavolume',
'vm_coving', 'vm_computeN']

>>> # hou.Parm tuples correspond to parameter groupings:
>>> t = g.parmTuple('t')
>>> t
<hou.ParmTuple t in /obj/geo1>
>>> tuple(t)
(<hou.Parm tx in /obj/geo1>, <hou.Parm ty in /obj/geo1>, <hou.Parm tz in /obj/geo1>)
>>> t.eval()
(3.5, 0.0, 0.0)
>>> t.set((1.0, 2.0, 3.0))
>>> t.eval()
(1.0, 2.0, 3.0)

>>> # Build a simple sop network.
>>> hou.hipFile.clear()
>>> geo = hou.node('/obj').createNode('geo')
>>> box = geo.createNode('box')
>>> subd = geo.createNode('subdivide')
>>> subd.parm('iterations').set(3)
>>> subd.setFirstInput(box)
>>> subd.moveToGoodPosition() # Move the node tiles to avoid overlaps.
>>> subd.setDisplayFlag(True)
>>> subd.setRenderFlag(True)
>>> subd.setCurrent(True, clear_all_selected=True)
```

## Working with Animated Parameters and Keyframes 

When you hear the term “animated parameter”, you typically think of keyframed
values and bezier curves and the animation graph editor. Recall from earlier,
though, that parameters with expressions are also considered animated
parameters. All animated parameters have at least one keyframe, and each
keyframe has an expression. Typical parameters with expressions simply have
one keyframe whose expression is something like `sin($F)` or `cos(time())`,
while typical animation curves have multiple keyframes whose expressions are
something like `bezier()`.

So how does a function like `bezier()` evaluate to different values at
different times? Clearly there are no parameters passed to bezier that
vary from time to time, and there are no keyframe or slope values passed
in. The answer is that keyframes store more than just an expression.
A keyframe stores those values, slopes, and accelerations, and certain
functions, like bezier, access those values for the current keyframe and
the next one. For keyframes with expressions like `sin($F)`, those
extra values are not set and are not used.

Each keyframe has an associated time. Using that time and the number of
frames per second, you can derive the keyframe’s frame. You can think of
the expression as being active *between* keyframes: Houdini evaluates the
expression between its keyframe and the *next* keyframe. If there is no
next keyframe, most animation functions (e.g. [bezier](hou/bezier.html "Evaluate a Bezier interpolation spline for an animated parameter
using the left keyframe’s outgoing value, tangent, and acceleration and
the right keyframe’s incoming value, tangent, and acceleration."),
[cubic](hou/cubic.html "Smooth curve between the left keyframe’s outgoing slope and the
right’s incoming slope."), etc.) simply evaluate to their keyframe’s value. For
the times before the first keyframe, the parameter evaluates to the value
at the first keyframe’s time.

[hou.Parm.keyframes](hou/Parm.html#keyframes)
values, slopes, and accelerations

- If you set the in value and the (out) value is not set, it will be
  set to the same value. Setting the in value breaks the tie between
  the values. If neither of the in or (out) values are set, they
  are considered tied.
- for example, to set a keyframe with the current value and slope, do not
  set the value or slope in the keyframe
- or, to automatically determine the slopes, set a keyframe with the slope not
  set
- times and expressions
- in and out/values
- tied values
- asCode()
- same syntax between Hscript expressions and Python

## Working with Objects and Transformations 

- worldTransform(), setWorldTransform()
- matrices, exploding
- column vectors for transforms (p  **T1**  T2), not (T2  **T1**  p)
- see the object\_xform cookbook example

## Where to find error messages 

- For the shelf/tab menu: in the details section of the popup window.
- For HDA callbacks: in the console.
- For `123.py`/`456.py`: in the console.
- For parameters: ![](../icons/KEYS/MMB.svg "MMB") on node.
- For Python-based nodes: ![](../icons/KEYS/MMB.svg "MMB") on node.

## Interpreting Python error messages 

When Python code generates an unhandled exception, it will display a traceback
of the call stack where the exception was raised. By looking at the last
entry in the traceback, you can find the line of code that raised the
exception.

For example, if there was spelling error in the implementation of
`fixFilePrefixes`, you might see the following traceback.

```
>>> hou.session.fixFilePrefix(hou.node('/'), '/home/luke/project', '$HIP')
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "hou.session", line 12, in fixFilePrefix
NameError: global name 'to_prefix' is not defined
```

The last line of the traceback displays the string representation of the
exception. The most common exceptions the hou module is likely to raise
are [hou.OperationFailed](hou/OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes."), [hou.PermissionError](hou/PermissionError.html),
[hou.LoadWarning](hou/LoadWarning.html "Exception class for when loading a hip file in Houdini generates warnings."), and [hou.ObjectWasDeleted](hou/ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted."). A list of all exception
types defined in the hou module can be found in the
[reference documentation](hou/index.html "Module containing all the sub-modules, classes, and functions to access Houdini.").

Tip

The Python source editor, multi-line expression editor, shelf script
editor, and HDA script editors show the line number in the bottom-right
corner, helping to locate the line that raised an exception.

## Tips 

- Drag a node from the network editor into the Python shell to paste a
  hou.node expression. You may find this easier if the Python shell is
  inside a pane.
- Use variables to store hou.OpNode, hou.Parm, and hou.ParmTuple objects
  instead of calling hou.node and hou.parm over and over again.
- Use the output from [hou.OpNode.asCode](hou/OpNode.html#asCode) to help learn the parts of
  the HOM API that create nodes and set parameters and keyframes.

---

# hou.Python parameter expressions

_Kind: unknown_



[Python scripting](index.html)

# Python parameter expressions

You can write parameter expressions in Python instead of the default Hscript expression language.

|  |  |
| --- | --- |
| On this page | - [Setting the parameter expression language](#set) - [Local Variables](#local-variables) - [String Parameter Expressions](#string-parameter-expressions) - [Single and multi-line parameter expressions](#single-and-multi-line-parameter-expressions) - [Evaluation context](#evaluation-context) - [Vector Parameter Expressions](#vector-parameter-expressions) |

## Setting the parameter expression language 

You can mix-and-match expressions in different languages (HScript or Python) on the same node. Parameters that use a different language from the node’s default language are highlighted in pink.

| To... | Do this |
| --- | --- |
| Globally set the default language for new expressions | Choose **Edit ▸ Preferences ▸ Scripting** and set the **Expression language** option. |
| Change the language of an animated parameter | Right-click the parameter and choose **Expression ▸ Change language to ‹X›**. |

Most expressions are not equivalent between the two languages, so changing the language will cause an error until you change the expression. However, several commonly used expression functions such as [hou.ch()](hou/ch.html "The same as evalParm(). Provided for backward compatibility."), [hou.bezier()](hou/bezier.html "Evaluate a Bezier interpolation spline for an animated parameter
using the left keyframe’s outgoing value, tangent, and acceleration and
the right keyframe’s incoming value, tangent, and acceleration."), and [hou.cubic()](hou/cubic.html "Smooth curve between the left keyframe’s outgoing slope and the
right’s incoming slope.") are designed to use the same syntax as in Hscript.

## Local Variables 

- To access the values of Hscript local variables in Python, use `lvar("name")` ([hou.lvar()](hou/lvar.html "Return the value of a node’s local variable.  Call this function from
  expressions inside node parameters.")). For example, to get `$TX`, use `lvar("TX")`.

  The [hou.lvar()](hou/lvar.html "Return the value of a node’s local variable.  Call this function from
  expressions inside node parameters.") function cannot access Hscript global variables (use [hou.expandString()](hou/expandString.html "Expands global variables and expressions in a string at the current frame.")).
- Many SOPs evaluate parameter expressions separately for each primitive or point, with the local variables changed on each iteration. To write these kinds of expressions in Python without using `lvar()`, use `pwd().curPoint()` or `pwd().curPrim()` to operate on the current [hou.Point](hou/Point.html "Represents a point on a geometry primitive, such as a polygon or NURBS surface.") or [hou.Prim](hou/Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
  geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
  primitive usually contains a set of Vertex objects, each of which references a
  Point object.") object.

  For example, instead of `lvar("Cr")`, you could use `curPoint().attribValue("C")[0]`. While this is more verbose, it is more flexible, allowing you to access information on the point/primitive that may not be available in local variables.

## String Parameter Expressions 

For plain values of text parameters, Houdini will do *string expansion* on the value. For example it will expand `image$F.pic` to `image1.pic`. However, if you use an expression to generate the string, Houdini will *not* expand the result, so you need to do the equivalent of string expansion in the expression. For example `"image%d.pic" % frame()`.

## Single and multi-line parameter expressions 

Single line parameter expressions are evaluated as Python expressions.

If you use `⌃ Ctrl` + `E` in a parameter to open the multi-line editor and create a multi-line parameter expression, it is evaluated as a *function body* and **must use return**.

For example, a single line expression could be `ch("ty") + 2`. A multi-line parameter script would be something like (note the use of the `return` statement):

```
if ch("ty") == 0:
    return 0
if ch("ty") < 0:
    return ch("tx")
return ch("tz")
```

You have the full power of Python in the parameter scripts. However, beware that Houdini may
evaluate the parameter more often than you expect.

Note

The function [hou.pwd()](hou/pwd.html "If called from an evaluating parm, return the node containing the parm.
Otherwise, return Houdini’s global current node.  You can change this current
node with hou.cd") will return the node containing the expression (i.e., the node on which the expression is being evaluated), and not Houdini’s current node. Similarly, [hou.phm()](hou/phm.html "A shortcut for hou.pwd().hdaModule().") will return the python module associated with the definition of the node containing the expression.

You can also use relative parameter and node references in parameter expressions in functions such as [hou.ch()](hou/ch.html "The same as evalParm(). Provided for backward compatibility."), [ch](../expressions/ch.html "Returns the value of a parameter."), and [hou.evalParm()](hou/evalParm.html "Evaluate a parameter, given either an absolute or a relative path to
it. Relative path searches are done from the node returned by . This
function is a shortcut for hou.parm(path).eval().").

Use `hou.pwd().parm( expandString('$CH') )` to access the [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") being evaluated. The `$CH` global variable returns the channel name.

## Evaluation context 

- Houdini runs Python parameter expressions/scripts in a context separate from the global namespace you use in the Python shell, so you don’t have to worry about global Python variables affecting parameter expressions, and vice-versa.

  If you actually want to access a global variable from a Python parameter expression, you can import `__main__` to get access to Houdini’s global Python namespace. For example, to access the `foo` variable in the global namespace in a parameter expression, use `__import__("__main__").foo`.
- Python parameter expressions/scripts don’t need to prepend `hou.` to HOM function/class names, or `hou.session.` for objects in the [session module](locations.html#session). You can also call common math functions from Python’s `math` module.

  Basically, they run in a context with the following imports:

  ```
  from hou import *
  from hou.session import *
  from math import (
      acos, asin, atan, atan2, ceil, cos, cosh, degrees, exp, fabs,
      floor, log, log10, pow, radians, sin, sinh, sqrt, tan, tanh
  )
  ```
- You can modify the parameter expression context using [hou.expressionGlobals()](hou/expressionGlobals.html "Return the globals dictionary used by the parameter expression evaluation
  namespace."). For example, to make a custom function available to all parameter expressions:

  ```
  # This would go in a startup script like $HOUDINI_USER_PREF_DIR/pythonX.Ylibs/pythonrc.py

  # Add a clamp function to the parameter context
  def clamp(value, min, max):
      return (min if value < min else (max if value > max else value))
  hou.expressionGlobals()["clamp"] = clamp

  # Make a pi variable available in the parameter context
  from math import pi
  hou.expressionGlobals()["pi"] = math.pi
  ```
- In a parameter expression, the `pwd()` function ([hou.pwd()](hou/pwd.html "If called from an evaluating parm, return the node containing the parm.
  Otherwise, return Houdini’s global current node.  You can change this current
  node with hou.cd")) will return the node containing the expression, not Houdini’s current node. Similarly, [hou.phm()](hou/phm.html "A shortcut for hou.pwd().hdaModule().") will return the python module associated with the definition of the node containing the expression. You can also use relative parameter and node references in parameter expressions in functions such as [hou.ch()](hou/ch.html "The same as evalParm(). Provided for backward compatibility.") and [hou.evalParm()](hou/evalParm.html "Evaluate a parameter, given either an absolute or a relative path to
  it. Relative path searches are done from the node returned by . This
  function is a shortcut for hou.parm(path).eval().").

## Vector Parameter Expressions 

It is convenient to have expressions be aware of the channel’s vector index
since expressions are applied individually on vector components.

```
vec_id = pwd().parm( expandString('$CH') ).componentIndex()
return vtorigin("/obj/obj1","/obj/obj2")[vec_id]
```

|  |  |
| --- | --- |
| See also | - [Spare parameters](../network/spare.html) - [Expression cookbook](../ref/expression_cookbook.html) - [Custom expression functions](../network/expression_functions.html) |

---

# hou.Python script locations

_Kind: unknown_



[Python scripting](index.html)

# Python script locations

Various places in Houdini where you can customize behavior using Python scripting.

|  |  |
| --- | --- |
| On this page | - [General tips](#general-tips) - [How to refer to code in other locations in your scripts](#call) - [Startup scripts](#startup) - [Run scripts before and/or after saving the scene (.hip) file](#run-scripts-before-and-or-after-saving-the-scene-hip-file) - [Scene file event callbacks](#scene_events) - [Parameter expressions](#parameter-expressions) - [Session module](#session) - [Asset modules](#asset_modules) - [Modules on disk](#disk) - [Digital asset event handlers](#asset_events)    - [Event types](#event-types)   - [Script variables](#node_event_kwargs)   - [Node event handler files](#node_event_files) - [Individual node event handlers](#node_instance_events) - [General asset event handlers](#general_asset_events) - [Shelf tool scripts](#tool_script) - [Parameter callback scripts](#parameter_callback_scripts) - [Parameter menu scripts](#parameter_menu_scripts) - [Scripting button/icon strip parameters](#button_strip_scripts) - [Key-value parameter button scripts](#keyvalue_button_scripts) - [Background processes](#background) - [Tips](#tips) |

## General tips 

- If you need to check whether some code ran, the easiest way is to call [hou.ui.displayMessage](hou/ui.html#displayMessage):

  ```
  import hou
  hou.ui.displayMessage("I ran! I ran so far away!")
  ```

  You can also use this to display the values of variables. For example, to see what’s in the `kwargs` global variable in an event handler:

  ```
  import hou
  hou.ui.displayMessage(repr(kwargs))
  ```
- You can share code between handlers by putting it in a [module on disk](locations.html#disk) and calling it from the handler script. For example, the handler script might just pass the `kwargs` to a common function:

  ```
  import companyutils

  companyutils.on_created(kwargs)
  ```
- Houdini has a very large, powerful (but verbose) set of APIs. Browsing through what’s available in the [API reference](hou/index.html "Module containing all the sub-modules, classes, and functions to access Houdini.") will help you discover what’s possible with scripting.
- In general, Houdini looks for “scripts” (usually callback scripts) on disk under `HOUDINI_PATH/scripts/`, while modules you would import are under `HOUDINI_PATH/scripts/python/` or `HOUDINI_PATH/pythonX.Ylibs`.

## How to refer to code in other locations in your scripts 

Python files on disk

See [how to import modules on disk](locations.html#disk).

In the current `.hip` file’s [session module](locations.html#session)

Use `hou.session` to refer to the current file’s session module.

In the current node’s Python module

You can [create a default Python module](locations.html#asset_modules) in a [custom node type](../assets/index.html "Digital assets let you create reusable nodes and tools from existing networks.") to hold code related to the node type. Then elsewhere you can get a reference to the node type’s Python module using [hou.OpNode.hdaModule](hou/OpNode.html#hdaModule) (or [hou.NodeType.hdaModule](hou/NodeType.html#hdaModule)).

For example, in a [button parameter’s callback script](locations.html#parameter_callback_scripts) or [asset event script](locations.html#asset_events):

```
# In a callback script, kwargs["node"] contains a reference to the current node
nodeutils = kwargs["node"].hdaModule()

nodeutils.my_function()
```

## Startup scripts 

Houdini will look for these directories/files in the directories specified on the [Houdini path](../basics/houdinipath.html).

|  |  |
| --- | --- |
| `pythonX.Ylibs/pythonrc.py` | Houdini will find any files matching this pattern in the [Houdini path](../basics/houdinipath.html) and run them at startup. **Houdini runs this script (if it exists) very early in the startup sequence**, before the UI is available and before assets are loaded. If you don’t need the UI or assets, or if you want to configure the UI or asset loading before it starts, you can use this script. Otherwise, use `ready.py` or `uiready.py` instead.  For example, `$HOUDINI_USER_PREF_DIR/pythonX.Ylibs/pythonrc.py` for your personal script. |
| `pythonX.Ylibs/ready.py` | Houdini will find any files matching this pattern in the [Houdini path](../basics/config.html#path) and run them at startup after all non-graphical components of Houdini has been loaded.  For example, `$HOUDINI_USER_PREF_DIR/pythonX.Ylibs/ready.py` for your personal script, or `$HSITE/houdiniX.Y/pythonX.Ylibs/ready.py` for a studio-wide script.  Note  The difference between `pythonrc.py` and `ready.py` is that `pythonrc.py` executes **before** HDAs are loaded and `ready.py` executes **after** HDAs are loaded. |
| `pythonX.Ylibs/uiready.py` | Houdini will find any files matching this pattern in the [Houdini path](../basics/houdinipath.html) and run them after the UI is ready. You should use this script to set up interactive since when it runs the UI and UI scripting is available, and Houdini has loaded . Houdini **only runs this script (if it exists) in interactive sessions**. If your code needs assets to be loaded, but you want it available in both Houdini, batch mode, and `hython`, use `ready.py` instead.  For example, `$HOUDINI_USER_PREF_DIR/pythonX.Ylibs/uiready.py` for your personal script. |
| `scripts/123.py` | Houdini runs this script when it is started *without* a scene (`.hip`) file. Houdini will only run the *first* `123.py` script it finds in the path. This is useful for customizing the empty scene, for example if you want to start every scene with a default lighting rig.  This is the Python equivalent of the `123.cmd` Hscript file. If `123.cmd` and `123.py` both exist, Houdini will *only* run `123.py`.  Note  Only Houdini FX runs `123.py`. Houdini Core runs `houdinicore.py` instead of `123.py` on startup. Both `123.py` and `houdinicore.py` serve the same purpose but for different products. |
| `scripts/456.py` | Houdini runs this script whenever a scene file is loaded (including when Houdini starts up with a scene file).  This is the Python equivalent of the `456.cmd` Hscript file. |
| `scripts/‹category›/` `‹nodename›_‹eventtype›.py` | See [node event scripts](locations.html#events) below. |

Note

You need to restart Houdini to have it recognize new scripts. However, you can change existing scripts without needing to restart Houdini.

## Run scripts before and/or after saving the scene (.hip) file 

Houdini lets you run scripts before and/or after a save. This can be useful to update asset management and source control tools whenever a save occurs.

- Before Houdini saves the scene file, it will run `HOUDINI_PATH/scripts/beforescenesave.py` if it exists.
- After Houdini attempts to save the scene file, it will run `HOUDINI_PATH/scripts/afterscenesave.py` if it exists.

Tip

These scripts are useful because they're automatically global (they run for any scene file you work on), and they're easy to set up. On the other hand, they're difficult to set up programmatically, and they only relate to saving.

The more general/fine-grained way to react to scene file events is to set up a [scene file event handler](locations.html#scene_events).

The scripts run in a context containing a global dictionary named `kwargs`. This dictionary contains the following items:

`file` (`str`)

The path to the scene file *will be* saved to. (In `beforescenesave.py`, a file may or may not already exist there).

`autosave` (`bool`)

Contains `True` if this save was triggered by the autosave timer. If this is `False`, this is a “regular” save caused by the user.

`success` (`bool`)

(`afterscenesave.py` only) Contains `True` if Houdini was able to save to the file.

Note

Houdini might not actually be able to save the file at the given path (for example, if the user doesn’t have the proper permissions), so the file still may not exist when `afterscenesave.py` runs, or may not contain updated data. You should check `kwargs["success"]` in the script before you assume the file contains the saved data.

The following example automatically “stages” the file for commit in `git` when it’s saved:

```
# afterscenesave.py
import subprocess

# Only run the command if the save succeeded and it's
# not an autosave
if kwargs["success"] and not kwargs["autosave"]:
    # Pass the scene file path to the git command
    subprocess.call("git", "add", kwargs["file"])
```

## Scene file event callbacks 

You can register a callback function that Houdini will call whenever a the scene file changes. Houdini calls the function with one argument. The argument is a [hou.hipFileEventType](hou/hipFileEventType.html "Enumeration of the hip file event types that can be handled by callback functions.") object representing the type of event that occurred.

Instead of subscribing to a specific event, the script will be called for every event, and you need to check the event type to see if it’s an event you're interested in. This is usually more convenient for scene events, since you will often share code between reactions to several events.

In the script, you can use the functions in the [hou.hipFile](hou/hipFile.html "Functions for working with the current scene (.hip) file.") module to get information about the current scene file. Each file operation (New file, Open file, Import file, Save) has corresponding “Before” and “After” event types, so you can read the scene file’s values before and/or after the change.

For example, to run some code every time a new scene file is loaded:

```
def scene_was_loaded(event_type):
    if event_type == hou.hipFileEventType.AfterLoad:
        print("The user loaded", hou.hipFile.path())
```

## Parameter expressions 

See [Python parameter expressions](expressions.html "You can write parameter expressions in Python instead of the default Hscript expression language.").

## Session module 

Houdini keeps a Python module associated with the scene file. You can edit it using **Window ▸ Python source editor**. This gives you a convenient place to store functions, classes, and objects specific to the scene file, and automatically have them saved and loaded with the scene file.

When the scene file is loaded (or when you edit the source code), the module source code is evaluated and the module is available to other Python code as `hou.session`.

For example, you write a `log_deletion()` function in the Python source editor, then call it from an [asset deletion callback](locations.html#asset_events) like this:

```
hou.session.log_deletion()
```

You can programmatically modify the `hou.session` source code using the [hou.appendSessionModuleSource()](hou/appendSessionModuleSource.html "Appends the given source code to the hou.session module.  The appended
code is made available immediately.  You do not have to re-import hou.session.
") function. The source code is saved with the scene file.

Note

Any dynamic changes you make the the module object once it’s loaded into memory (for example `hou.session.x = "foo"`) are **not** saved with the scene file. Only the module source code is saved with the scene file.

## Asset modules 

Each [digital asset](../assets/index.html "Digital assets let you create reusable nodes and tools from existing networks.") type has a Python module, similar to the scene file’s `hou.session` module. You can use this module to store functions, classes, and objects specific to the asset type.

The module source code is stored in a section of the asset named `PythonModule` (on the **Extra files** tab of the [type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.")). You can create this section manually, or Houdini will create it automatically if you create a “Python Module” event handler on the **Scripts** tab.

In the HDA module’s code, you can get a reference to the HDA’s node type using:

```
nodetype = kwargs["type"]
```

You can access the module using the [hou.NodeType.hdaModule](hou/NodeType.html#hdaModule) method (if you have a `NodeType` object) or the [hou.OpNode.hdaModule](hou/OpNode.html#hdaModule) method (if you nave a `Node` object). For example, to call a `myfunc` function on the `myasset` object type:

```
hou.nodeType(hou.objNodeTypeCategory(), "myasset").hdaModule().my_function()
```

Python expressions on nodes inside the asset definition can access the `PythonModule`
through relative references. For example, a Python parameter expression on a node in the asset’s definition subnetwork could use `hou.node("..").hdaModule().foo()`.

If you have so much Python code inside an asset that you want to organize it into multiple modules, you can create other HDA sections to store those modules. For example, you could create a `FooModule` section containing Python code. Then in the main `PythonModule` section, use the following code to import the contents of `FooModule` as `foo`:

```
import toolutils
foo = toolutils.createModuleFromSection('bar', kwargs['type'], 'FooModule')
```

## Modules on disk 

Houdini automatically adds any `$HOUDINI_PATH/pythonX.Xlibs` directories to the Python path, meaning packages and modules inside those directories can be imported in Python code.

To make packages and modules in other locations available to python, use the `$PYTHONPATH` environment variable, or modify the `sys.path` list in Python.

For example, to import the module in `$HOUDINI_USER_PREF_DIR/pythonX.Ylibs/mystuff.py`:

```
import mystuff

mystuff.my_function()
```

If you are trying to keep your script to a single line (for example, in a parameter expression or callback), you can use Python’s built-in `__import__` function to return the module and immediately access its attributes:

```
__import__("mystuff").my_function()
```

## Digital asset event handlers 

You can write [Digital asset](../assets/index.html "Digital assets let you create reusable nodes and tools from existing networks.") event handlers in Python. After you create an event handler on the **Scripts** page of the [type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") (for example “On Created”), make sure **Edit as** is set to “Python”.

The event script can access the event parameters in a global dictionary variable called `kwargs`. For example, to get the [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object involved in the event, use `kwargs["node"]`.

See [how to reference embedded files](locations.html#access_contents) for information on how to refer to the embedded scripts wherever Houdini expects a filename.

Tip

These handlers let you set up scripts that run when an event happens for a *specific node type*. You can also set up [general asset event handlers](locations.html#general_asset_events) which run when *any* asset or asset library is loaded or unloaded.

Note

The default language when creating a handler in the type properties interface is now Python, however, if you **create a handler section through scripting**, its default language will still be HScript.

To set the default language of an asset section to Python through script, use the [HDADefinition.setExtraFileOption](HDADefinition.html#setExtraFileOption) method to set the option `‹EventName›/IsPython` to `True`:

```
on_created_body = """
from my_studio import register_stats
register_stats.createdSpecialNode()
"""

# Get a reference to the asset definition
hdadef = hou.nodeType("mystudio::Sop/flamingo::2.0").definition()
# Create the event handler section on the asset
hdadef.addSection('OnCreated', on_created_body)
# Set the "IsPython" option on the section
hdadef.setExtraFileOption("OnCreated/IsPython", True)
```

### Event types 

The following events can trigger scripts.

|  |  |
| --- | --- |
| Before First Create (`PreFirstCreate`) | Runs when the *first instance* of a node type is created in a scene. *This includes when Houdini is creating nodes as it loads a scene file from disk*.  For example, if a scene has no geometry objects, when you add one, this would trigger the `PreFirstCreate` handler for the geometry object type. If you then added another geometry object, the event would *not* trigger.  This can be useful for setting up an environment necessary for one or more instances of the asset to work. For example, copying texture maps to required locations, or setting environment variables.   - In the script you can check if the node is being created because Houdini is loading a file using the [hou.hipFile.isLoadingHipFile](hou/hipFile.html#isLoadingHipFile) function. - The user cannot undo the actions performed in this script. You may want to include corresponding code in a `PostLastDelete` handler (see below) to undo changes made by this script. |
| On Created (`OnCreated`) | Runs after the user creates a new instance of a node type (*not* when a scene file loads, see `OnLoaded` below).  You can use this, for example, to make changes to a node that Houdini will automatically save (for example, add [spare parameters](../network/spare.html "How to add extra parameters to an individual node.")). |
| On Loaded (`OnLoaded`) | Runs after an instance of a node type is created as Houdini loads a scene file from disk (*not* when a user creates a node in the network editor, see `OnCreated` above). This also runs when pasting nodes from the clipboard.  This does *not* run when loading the node as *part of the contents of another asset*. If you need to do something when a node inside an asset loads, you must put that code in the asset’s load handler.  This runs on each node *after* all nodes are loaded, so the script will see the complete scene. |
| On Updated (`OnUpdated`) | Runs for each instance of an asset when the asset updates because the shared definition changed. |
| On Deleted (`OnDeleted`) | Runs before an instance of a node type is deleted (while the node still exists). *This includes when Houdini is “unloading” the node* because the user is starting a new file, opening a file, or quitting.   - In the script you can check if the node is being deleted because Houdini is unloading the scene using the [hou.hipFile.isShuttingDown](hou/hipFile.html#isShuttingDown) function (despite the name, this function returns `True` when Houdini is starting a new file or opening a file as well as when it is quitting). - Unrelated to this event handler, each node instance can have its own individual “deletion script”. The user can edit this (HScript command language only) script in the parameter editor using  **▸ Edit deletion script**. The `OnDeleted` handler runs *before* the node’s individual “deletion script” if it exists. |
| After Last Delete (`PostLastDelete`) | Runs after the *last instance* of a node type is deleted in a scene. *This includes when Houdini is “unloading” the node* because the user is starting a new file, opening a file, or quitting.  This can be useful to clean up changes made in a `PreFirstCreate` script (see above).   - The user cannot undo actions performed in this script. - In the script you can check if the node is being deleted because Houdini is unloading the scene using the [hou.hipFile.isShuttingDown](hou/hipFile.html#isShuttingDown) function (despite the name, this function returns `True` when Houdini is starting a new file or opening a file as well as when it is quitting). |
| On Input Changed (`OnInputChanged`) | Runs when an input on a node of this type is connected, disconnected, or switched. The script can use `kwargs["input_index"]` to get the number (starting from 0) of the input that changed. |
| On Name Changed (`OnNameChanged`) | Runs after the user changes the name of a node of this type. The script can use `kwargs["old_name"]` to get the previous name string.  This can be useful, for example, if you are somehow indexing nodes by their names or paths in some external storage, to keep the external index up-to-date. |
| On Install (`OnInstall`) | Runs when this node type is installed into the session.  Note that saving changes to an HDA node type triggers the On Uninstall and On Install scripts since the old HDA node type is uninstalled first before the new HDA node type with the latest changes is installed. |
| On Uninstall (`OnUninstall`) | Runs when this node type is uninstalled from the session.  Note that saving changes to an HDA node type triggers the On Uninstall and On Install scripts since the old HDA node type is uninstalled first before the new HDA node type with the latest changes is installed. |
| Sync Node Version (`SyncNodeVersion`) | This is part of the older versioning system, allowing you to write an “upgrade” handler that can automatically convert old versions of a node to the latest version. This system may be useful for small-scale, backwards-compatible changes such as adding new parameters. See [the two types of asset versioning](../assets/versioning_systems.html "For historical reasons, Houdini supports two different systems for versioning assets, that support different use cases. You can use either or both at the same time.") for more information.  This runs when an asset instance loads and notices the asset’s **Version** field has changed since the scene file was saved. It runs after a node’s parameters are loaded and resolved, but before the `OnLoaded` or `OnUpdated` event handlers.  The script can get the old and current version strings in `kwargs["old_version"]` and `kwargs["current_version"]`.  The handler then does the work of changing the node (using the reference in `kwargs["node"]`) to match the current version. This means you must update the script every time you update the asset.  (You can trigger a node’s upgrade script manually using [hou.OpNode.syncNodeVersionIfNeeded](hou/OpNode.html#syncNodeVersionIfNeeded).) |

### Script variables 

The handler scripts run in an environment with a global `kwargs` dictionary. The following table shows what items are available in the dictionary for the various event types:

| Key | Value | Events |
| --- | --- | --- |
| `node` | A [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") reference to the node instance | `OnCreated`, `OnUpdated`, `OnInputChanged`, `OnNameChanged`, `OnDeleted`, `SyncNodeVersion` |
| `type` | A [hou.NodeType](hou/NodeType.html "Information common to all instances of a type of node, such as the parameters.") reference to the node type | `OnLoaded`, `PreFirstCreate`, `OnCreated`, `OnUpdated`, `OnInputChanged`, `OnNameChanged`, `OnDeleted`, `PostLastDelete`, `UpgradeLoadedParms`, `PythonModule` |
| `old_name` | A string containing the old name of the HDA instance. | `OnNameChanged` |
| `input_index` | The index of the input that was connected/disconnected. | `OnInputChanged` |
| `current_version` | The current HDA version string. | `SyncNodeVersion` |
| `old_version` | The HDA version string that the node was last saved with. | `SyncNodeVersion` |

### Node event handler files 

You can put event handler scripts in files in the Houdini path instead of/in addition to embedding them in assets. To respond to an event on a digital asset, you probably just want to use the built-in [event handler](locations.html#asset_events) support in the [type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type."). However, using script files can have the following benefits:

- These on-disk event scripts work for both assets *and built-in node types*.
- You can install “global” event handler files that run for *any* node type.

Houdini looks for files matching the following patterns:

- Files matching the pattern `HOUDINI_PATH/scripts/‹category›/‹nodename›_‹event›.py` (for example, `$HOUDINI_USER_PREF_DIR/scripts/obj/geo_OnCreated.py`) will run when the given event type occurs to a node of the given type.

  For complex node type names with namespaces and/or versions, replace any `::` separators in the name with **single hyphens**.

  For example, if the node type name is `edu.toronto3d::foo::2.0`, you would use a filename like `edu.toronto3d-foo-2.0_OnCreated.py`.
- Files matching the pattern `HOUDINI_PATH/scripts/‹event›.py` run when the given event type occurs to *any* node.

Note

The script path uses the “directory” form for node categories, not the “table” form. For example, `obj` not `Object`, `sop` not `Sop`, `out` not `Rop`. These different forms are an unfortunate historical inconsistency in Houdini.

An event script file will run in an environment with a built-in `kwargs` global dictionary variable. To get the [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object for the newly created node in the script, `kwargs["node"]`. See [script variables](locations.html#node_event_kwargs) above for information on the items available in the dictionary.

Note

Houdini will also find files matching `HOUDINI_PATH/scripts/‹category›/‹nodename›.py` (no event suffix, for example `$HOUDINI_USER_PREF_DIR/scripts/obj/geo.py`). This is a factory node’s “creation script”, which is (confusingly) not the same as a node’s `OnCreated` handler.

Old documentation or tutorials may refer to this type of file as a way to run code when a node is created. However, this does not work with digital assets. **You should now use an OnCreated event script instead**. Consider the “creation script” an internal implementation detail subject to change without notice.

## Individual node event handlers 

You can set up event handlers on *individual node instances*. Unlike [asset events](locations.html#asset_events), which trigger when the event happens for *any instance of the asset*, these handlers only run when an event happens to the *specific node* you set them up on.

See [hou.OpNode.addEventCallback](hou/OpNode.html#addEventCallback) for how to set up an event handler on a node. See [hou.nodeEventType](hou/nodeEventType.html "Enumeration of types of events that can happen to nodes.") for the types of events you can react to.

## General asset event handlers 

You can set up handlers for changes to *asset libraries*. For example, when an asset is created or deleted, or an asset library is installed or uninstalled.

See [hou.hda.addEventCallback](hou/hda.html#addEventCallback) for how to set up an asset library event handler. See [hou.hdaEventType](hou/hdaEventType.html "Enumeration of types of events that can happen for digital asset libraries.") for the types of events you can react to.

## Shelf tool scripts 

You write the script that runs when the user clicks a shelf tool in Python. See [how to write a tool script](tool_script.html "How to write Python scripts for shelf/asset tools.") for more information.

## Parameter callback scripts 

You can write Python scripts that are called whenever the value of a parameter on a node changes.

**If the default callback language is ![](../icons/BUTTONS/hscript.svg) HScript, remember to change it to ![](../icons/MISC/python.svg) Python**.

The event script can access the event parameters in a global dictionary variable called `kwargs`. For example, to get the [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object containing the parameter, use `kwargs["node"]`, and to get the [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") object of the parameter, use `kwargs["parm"]`.

Tip

The most convenient way to implement a callback script is to write one line of Python that calls the “real” callback function in your [asset’s Python module](locations.html#asset_modules) and passes it the `kwargs` dictionary.

For example, you can make a `my_callback` function in the asset module that takes the dictionary of options and a `hou.OpNode` object representing the current node instance. Then set the parameter’s Python **Callback** line to call the function from the module using the following:

```
hou.pwd().hm().my_callback(kwargs, hou.pwd())
```

([hou.pwd()](hou/pwd.html "If called from an evaluating parm, return the node containing the parm.
Otherwise, return Houdini’s global current node.  You can change this current
node with hou.cd") returns the node which is currently cooking. [hou.OpNode.hm](hou/OpNode.html#hm) returns an asset’s Python module.)

The following table lists the contents of the `kwargs` dictionary for parameter callbacks:

|  |  |
| --- | --- |
| `parm` | The [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node and exists inside a parameter tuple.") object whose callback script was invoked. |
| `node` | The [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object containing the parameter. |
| `parm_name` | The name of the [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node and exists inside a parameter tuple."). This value is the same as `kwargs['parm'].name()`. |
| `script_parm` | The name of the [hou.ParmTuple](hou/ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique name within its node.") containing the parameter. This is the same as `kwargs['parm'].tuple().name()`. This key is `script_parm` instead of something more meaningful for backwards compatibility with Hscript. |
| `script_value` | The value of the parameter. This entry is the same as `kwargs['parm'].eval()`. |
| `script_value0`, `script_value1`, … | The values of the parameter tuple. These entries are the same as `[p.eval() for p in kwargs['parm'].tuple()]`. |
| `script_multiparm_index` | The number of the multiparm, if the parameter is an instance of a multiparm (otherwise `-1`). Note that the “First Instance” parameter on the multiparm’s folder block list determines where to start numbering multiparms. Typically, the first multiparm is numbered 1, the second 2, and so on. |
| `script_multiparm_nesting` | If this parameter is not an instance of a multiparm, this value is `0`. If it is a multiparm instance but the instance is not contained inside other multiparm instances, the value is `1`. Otherwise, if the multiparm instance is nested inside one level of multiparm instances it returns the number of nesting levels. |
| `script_multiparm_index2`, …, `script_multiparm_indexN` | These values are only available if `script_multiparm_nesting` is 2 or higher. These values correspond to the multiparm instance numbers of the outer multiparm instances. For example, if multiparm instance 3 is nested inside instance 5 which is inside instance 4, `script_multiparm_index` will be 3, `script_multiparm_index2` will be 5, and `script_multiparm_index3` will be 4. |

## Parameter menu scripts 

You can use Python to generate dynamic parameter menus.

Tip

Houdini runs this script whenever the user opens the menu, and when the parameter is evaluated, so make it as simple and fast as possible.

If a Python menu script contains only one line, Houdini evaluates it as a Python expression. If it contains multiple lines, Houdini evaluates it as a function body and you must use `return` to return the list. This behavior is the same as for Python parameter expressions.

The script must return a flat list of strings, where the even items are tokens and the odd items are labels. For example:

```
["1", "Light", "50", "Medium", "100", "Heavy"]
```

Tip

You're probably used to working with pairs of values in Python using tuples, like this:

```
pairs = [("1", "Light"), ("50", "Medium"), ("100", "Heavy")]
```

You can work that way when generating and working with the list, and then convert to the “flat” list Houdini requires at the end using this trick:

```
return [item for sublist in pairs for item in sublist]
# -> ["1", "Light", "50", "Medium", "100", "Heavy"]
```

For example, to generate a menu of Object-level digital assets using Python:

```
result = []
for tool in hou.shelves.tools().values():
    node_type_name = tool.toolMenuOpType(hou.paneTabType.NetworkEditor)
    if (node_type_name.startswith("Object/") and
            'Digital Assets' in tool.toolMenuLocations()):
        result.append(tool.name())
        result.append(tool.label())
return result
```

In an asset, you can put the code that generates the menu into a function in the asset’s `PythonModule` section (for example, a `generate_menu` function) and call that function in the menu script `hou.pwd().hdaModule().generate_menu()`.

The menu script can access the calling parameter in a global dictionary variable called `kwargs`. For example, to get the [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object containing the parameter, use `kwargs["node"]`, and to get the [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") object of the parameter, use `kwargs["parm"]`.

The following table lists the contents of the `kwargs` dictionary for parameter callbacks:

|  |  |
| --- | --- |
| `parm` | The [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node and exists inside a parameter tuple.") object whose callback script was invoked. |
| `node` | The [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object containing the parameter. |
| `script_multiparm_index` | The number of the multiparm, if the parameter is an instance of a multiparm (otherwise `-1`). Note that the “First Instance” parameter on the multiparm’s folder block list determines where to start numbering multiparms. Typically, the first multiparm is numbered 1, the second 2, and so on. |
| `script_multiparm_nesting` | If this parameter is not an instance of a multiparm, this value is `0`. If it is a multiparm instance but the instance is not contained inside other multiparm instances, the value is `1`. Otherwise, if the multiparm instance is nested inside one level of multiparm instances it returns the number of nesting levels. |
| `script_multiparm_index2`, …, `script_multiparm_indexN` | These values are only available if `script_multiparm_nesting` is 2 or higher. These values correspond to the multiparm instance numbers of the outer multiparm instances. For example, if multiparm instance 3 is nested inside instance 5 which is inside instance 4, `script_multiparm_index` will be 3, `script_multiparm_index2` will be 5, and `script_multiparm_index3` will be 4. |

## Scripting button/icon strip parameters 

You can create “button strip” and “icon strip” parameters (either [on an asset](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") or as [spare parameters](../network/spare.html "How to add extra parameters to an individual node.")). You can use these to provide a strip of clickable action buttons, or a strip of mutually exclusive options you can select from, or a strip of independent options you can individually turn on or off.

- When you create a strip parameter, you set whether it is “Normal” (mutually exclusive: only one item can be selected at a time) or “Toggle” (each item can be turned on or off individually).
- Reading the value of a “Normal” strip is straightforward. [hou.Parm.eval](hou/Parm.html#eval) will return the index of the selected item (starting from 0).

  To translate the index into the corresponding token you set up for each item in the menu, you can get the list of tokens from the parameter template and then index into that list:

  ```
  def get_selected_token(parm):
      # Read which item is currently selected
      selected = parm.eval()

      # Get the list of menu tokens from the parameter template
      tokens = parm.parmTemplate().menuItems()

      # Return the token corresponding to the selected item
      return tokens[selected]

  # In a parameter callback script...
  token = get_selected_token(kwargs["parm"])
  ```
- Reading the value of a “Toggle” strip returns a [bit field](http://en.wikipedia.org/wiki/Bit_field). This is a number where each “bit” in the number’s binary representation encodes the on/off state of a button in the strip.

  If you're not a hardcore programmer that probably sounds very technical, but all you need are some utility functions like the ones below to translate a bit field into a more usable form.

  ```
  # The general form to test if the "bit" at position n is "on"
  # in a number is:
  # number & (1 << n)

  def strip_to_tokens(parm):
      # Takes a reference to a button/icon strip parameter
      # instance and returns a list of tokens corresponding
      # to the buttons that are on

      bitfield = parm.eval()
      tokens = parm.parmTemplate().menuItems()
      return [token for n, token in enumerate(tokens) if bitfield & (1 << n)]

  def is_n_selected(bitfield, n):
      # Returns True if the nth position (starting at zero)
      # is "on" in the bitfield

      return bitfield & (1 << n)

  def bitfield_to_list(bitfield, size=32):
      # Takes a bitfield and returns a list of booleans
      # (True or False) indicating whether each position
      # is "on" or "off" in the bitfield.
      # ("size" is the number of buttons in the strip.)

      return [bitfield & (1 << n) for n in range(size)]
  ```
- Working with the value of a “toggle” strip in an expression would be extremely difficult. If for some reason you need the settings of a toggle strip to drive an expression, a workaround would be give the strip a callback script that sets a simple value on a hidden parameter based on the strip settings. Then reference the hidden parameter in the expression instead of the strip.
- To make a button/icon strip that acts more like a toolbar of action items, make a “Toggle” strip, then give it a callback script that reads which item was turned on, performs some action based on that, *and then immediately turns the option off again*.

  For example:

  ```
  import math

  # A button strip callback strip that makes the buttons act like
  # action buttons. This script assumes the menu type is set to "Toggle". 

  # Read which button was turned on
  parm = kwargs["parm"]
  bitfield = parm.eval()
  # Only one item in the bitfield should be selected, so the base-2
  # log of the bitfield should give us the index of the selected button
  selected_index = int(math.log(bitfield, 2))

  # Do something here based on which button was clicked

  # Clear the selected button. Setting the parameter's bitfield value
  # to zero turns off every button.
  parm.set(0)
  ```

## Key-value parameter button scripts 

You can use Python to generate a new key-value pair for a key-value parameter when the user clicks a button. This script can present an interface for the user to choose a preset (for example, using [hou.ui.selectFromList](hou/ui.html#selectFromList) or [hou.ui.selectFromTree](hou/ui.html#selectFromTree)). It must return a `(key, value)` tuple.

If the value in the field is one line, it is treated as a Python expression and evaluated. If it has more than one line, it is treated as if it was the body of a function and must use a `return` statement at the end to return a value. This is consistent with other parameter callbacks.

- The script can return return non-string values in the tuple. Houdini will convert them to strings.
- The script runs in an environment containing a `kwargs` global dictionary variable. `kwargs["node"]` contains a [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") for the node. `kwargs["parm"]` contains a [hou.Parm](hou/Parm.html "A parameter in a node.  Each parameter has a unique name within its node
  and exists inside a parameter tuple.") reference for the key-value parameter.
- If the user cancels choosing, the script should return empty strings in the tuple `("", "")`.
- We recommend you define a function to handle the callback in the [asset’s Python module](locations.html#asset_modules).

  For example, you can put this function in the asset’s Python module:

  ```
  def choose_env_variable():
      """
      Lets the user choose an environment variable name and returns
      the name and value to the key-value parameter.
      """

      # Grab the environment variable dictionary from the OS
      import os
      names = os.environ.keys()
      # Use a Houdini UI function to ask the user to choose from the list
      results = hou.ui.selectFromList(names)
      if not results:
          # The user didn't choose anything
          return ("", "")
      # We only support choosing one item; if the user picked more than
      # one item, just use the first
      chosen_index = results[0]
      # hou.ui.selectFromList() returns the number of the chosen item;
      # translate that back into a name
      chosen_name = names[chosen_index]
      # Return a tuple of the variable name and the value of that variable
      return (chosen_name, os.environ[chosen_name])
  ```

  Then you could call it using this in the **Chooser callback** field:

  ```
  kwargs["node"].hdaModule().choose_env_variable()
  ```

  If the callback function needs the node and/or parameter reference, you can pass them to the function:

  ```
  kwargs["node"].hm().choose_env_variable(kwargs["node"], kwargs["parm"])
  ```
- Note that the callback does not *need* to interactively ask the user to choose something. You could have a button that adds a key-value pair based on current conditions.

  For example, you could put this in the **Chooser callback** field:

  ```
  (hou.frame(), hou.time())
  ```

  When a user clicked the button, this Python expression would evaluate to a tuple containing the current frame number and current time.

## Background processes 

You can set up Python code to execute “in the background” while the user is working.

- You can use [hou.ui.addEventLoopCallback](hou/ui.html#addEventLoopCallback) to set up a function that Houdini calls whenever the UI is not busy.

  The callback function will be called *very often* (around 20 times a second). The function should be very fast to run so it doesn’t slow down the UI.
- You can use a Qt `QTimer` object to schedule code to run in the future. That code can itself set up another `QTimer` if you want some code to execute at a certain interval.

## Tips 

- You can use [hou.findFile()](hou/findFile.html "Search the Houdini path for a specified file, returning the first match
  found. The filename specified should be relative to the Houdini directory.") to search for filenames in the Houdini path.
- To read content from an embedded file inside an asset, use [hou.HDADefinition.sections](hou/HDADefinition.html#sections) to get a dictionary of section names to `HDASection` objects, then use [hou.HDASection.contents](hou/HDASection.html#contents) to get the section contents.

  For example, to read the contents of an embedded file named `example` in the `my_asset` object:

  ```
  objects = hou.nodeTypeCategories()["Object"]
  my_asset = objects.nodeTypes()["my_asset"]
  my_asset_def = my_asset.definition()
  section = my_asset_def.sections()["example"]
  contents = section.contents()
  ```

  As a shortcut, you can use Houdini’s support for reading asset sections as if they were files using an `opdef:` path:

  ```
  content = hou.readFile("opdef:Object/my_asset?example")
  ```
- To access Python variables in the global scope from `hou.session`, import `__main__`. For example, if `x` is a variable in the global scope, you can access it as `__main__.x`.

  You can use this approach to access Python global variables from parameter expressions, HDA Python modules, Python button callbacks, shelf scripts, and so on.

|  |  |
| --- | --- |
| See also | - [The Houdini path](../basics/houdinipath.html) |

---

# hou.Tool scripts

_Kind: unknown_



[Python scripting](index.html)

# Tool scripts

How to write Python scripts for shelf/asset tools.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Notes](#notes) - [Arguments](#arguments) - [Utility functions](#utils) - [How to](#howto)    - [Get a scene viewer](#scene_viewer)   - [Put down a generator SOP node](#put-down-a-generator-sop-node)   - [Put down a filter node](#filter)   - [Prompt the user for a position, multiple positions, or a path](#get_position)   - [Modify node parameters](#modify-node-parameters)   - [Detect what network context the tool is called in](#detect-what-network-context-the-tool-is-called-in)   - [Manipulate the current viewport](#manipulate-the-current-viewport) |

## Overview 

A tool script runs when you click a shelf tool or choose a tool from a tab menu in a viewer or network editor. Tools can do something simple, like change a setting, or perform complex actions like running scripted interactions with the user and using the results to create nodes.

There are two places in Houdini you can write tool scripts:

- In an asset, you can embed tools for creating and/or editing the asset inside the asset. The user can add custom tools to their shelf tabs. The tool script is also used to create the asset node in the viewer or the network editor.
- You can create custom tools directly on the shelf (not embedded in an asset). This script may create or a node or perform any other actions possible through Python scripting.

## Notes 

- When you create an asset, Houdini gives it a default tool with a generic script that handles basic interaction. You don’t need to modify the script unless you want to customize how the tool interacts with the user (see also [Python states](python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.")).
- When you drag a node onto the shelf, Houdini automatically creates a shelf item to create that type of node. It does **not** use your default tool script in the new shelf tool, but instead uses a generic script. If your asset has a tool with custom interaction, you should add that tool to the shelf instead of dragging the node. See [how to customize the shelf](../shelf/customize.html "How to change the look of the shelf, change and rearrange its contents, and create your own shelf tools.") for more information.
- While running shelf scripts Houdini is still “Live”. This is most noticeable if you acquire DOP Objects and then change the DOP Network. After changing the DOP Network, the current frame will recook and invalidate your DOP Objects.

  To avoid recooking the current frame, you can call [hou.setSimulationEnabled()](hou/setSimulationEnabled.html) to disable the simulation for the duration of your operation. Make sure you record the initial simulation state ([hou.simulationEnabled()](hou/simulationEnabled.html)) before turning it off, and restore it at the end of the script.

## Arguments 

When Houdini calls your script, it adds a dictionary variable named `kwargs` to the script’s context. This dictionary contains the following keys:

| Key | Type | Description |
| --- | --- | --- |
| `pane` | [hou.PathBasedPaneTab](hou/PathBasedPaneTab.html) subclass | The pane in which the tool was invoked.   - If the tool was invoked in a Scene Viewer, this will be [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout."). - You must also handle the case where the user invoked the tool from a *Context* Viewer (a viewer type that adapts to the current network). In that case - If the tool was invoked from the shelf, this is `None`. In this case, if you need a viewer your script will have to find one, for example with `hou.ui.paneTabOfType(hou.paneTabTypes.SceneViewer)`.   See the `scene_viewer()` [utility function](tool_script.html#scene_viewer) below for a function to get a scene viewer no matter what the value of `pane` is. |
| `viewport` | [hou.GeometryViewport](hou/GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.") | The viewport in which the tool was invoked. If the tool was not invoked in a Scene Viewer (or Context Viewer viewing geometry), this will be `None`. |
| `panename` | `str` | The name of the pane in which the tool was invoked (see `pane` above). |
| `toolname` | `str` | The internal name of this tool. |
| `shiftclick` | `bool` | Whether the user was holding `⇧ Shift` when they clicked the tool (or selected it from the `⇥ Tab` menu). |
| `ctrlclick` | `bool` | Whether the user was holding `⌃ Ctrl` when they clicked the tool (or selected it from the `⇥ Tab` menu). |
| `altclick` | `bool` | Whether the user was holding `Alt` (`⌥ Option` on Mac) when they clicked the tool (or selected it from the `⇥ Tab` menu). |
| `cmdclick` | `bool` | **Mac only**. Whether the user was holding `⌘` when they clicked the tool (or selected it from the `⇥ Tab` menu). |
| `requestnew` | `bool` | Indicates whether the tool should create a new instance of the node (the usual), or re-use an existing node (for example, the [Edit SOP](../nodes/sop/edit.html "Edits points, edges, or faces interactively.") and [UV Edit SOP](../nodes/sop/uvedit.html "Lets you interactively move UVs in the texture view.") nodes are capable of this). |
| `branch` | `bool` | Whether to create the new node in a branch instead of appending to the current display node. |
| `autoplace` | `bool` | If this is `True`, the tool should place the node in the network without asking the user for a position. (This is separate from checking if `⌃ Ctrl`/`⌘` were pressed.)  This is set when a tool is invoked in way that has no concept of placement or modifier clicks, for example dragging a node from the Tool Palette in the network editor. |
| `bbox` | [hou.BoundingBox](hou/BoundingBox.html "An axis-aligned 3D rectangular region.") | **May not be present**. If this value is in the dictionary, it contains a bounding box you can use to represent an object, for the purpose of [placing](tool_script.html#get_position).  This value does not come from Houdini but instead is set for a tool by the `bbox` attribute in a `.shelf` file. (Houdini uses this internally to record a `bbox` value for the shape tools based on the geometry they create.) |
| `inputs` | `list` of `tuples` of [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") and `int` | A list of nodes and output connector indices that should be wired into the inputs of the new node. This list will be non-empty if the user presses  or  on a node output, which lets the user choose a node to wire from that output.  For backwards compatibility, the `kwargs` dict also has `inputnodename` and `outputindex`, which were used previously when only one input node could be specified. |
| `inputnodename` | `str` | The name of a node to wire into the new node’s input, or `""` (the empty string). See `inputs` above. |
| `outputindex` | `int` | The index of a the output on `inputnodename` to wire into the new node’s input, or `-1`. See `inputs` above. |
| `outputs` | `list` of `tuples` of [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") and `int` | A list of nodes and input connector indices that should be wired into the output of the new node. This list will be non-empty if the user presses  or  on a node input, which lets the user choose a node to wire into that input.  For backwards compatibility, the `kwargs` dict also has `outputnodename` and `inputindex`, which were used previously when only one output node could be specified. |
| `outputnodename` | `str` | The name of a node to wire into the new node’s output, or `""` (the empty string). See `outputs` above. |
| `inputindex` | `int` | The index of a the input on `outputnodename` to wire into the new node’s input, or `-1`. See `inputs` above. |

## Utility functions 

The current API for building tool scripts is very low level (for example, each script is responsible for manually checking the world up, orienting to the construction plane, checking modifier keys, wiring nodes into the correct place, and more). We want to make this much easier though a higher-level HOM API in future versions of Houdini.

For now, we provide the `stateutils` module in an attempt to abstract some of the details. You can see usages of the functions in the [how to](tool_script.html#howto) section. The functions in `stateutils` are geared toward scripting SOP assets.

“Factory” Houdini shelf tools use a variety of internal libraries (`toolutils`, `soputils`, `doputils`, and others). These libraries are undocumented, do not provide good examples of Python usage, and are subject to change/deletion without notice. The plan is to replace them with a higher-level HOM API as mentioned above. However, currently it is sometimes necessary to call functions from those libraries. In the “how to” section below, the code snippets will sometimes call these functions when the user is not interacting in a viewer.

## How to 

### Get a scene viewer 

There are a few utility functions for getting a reference to the active pane or a [hou.SceneViewer](hou/SceneViewer.html "Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.") instance. These account for edge cases like context viewers that are viewing the scene.

```
# In a tool script
import stateutils

# Get the currently active pane. If kwargs["pane"] is None (like if the script
# is run from a shelf tool), this will call findSceneViewer() to find a
# SceneViewer. Otherwise this might be another pane type, such as a
# hou.NetworkEditor if the tool was selected in the network editor. You should
# check the type before assuming it's a SceneViewer.
pane = stateutils.activePane(kwargs)

# Get a hou.SceneViewer. If kwargs["pane"] is a SceneViewer, this returns
# that, otherwise it uses findSceneViewer() to find any SceneViewer it can.
scene_viewer = stateutils.activeSceneViewer(kwargs['pane'])

# This looks for visible scene viewers first, then falls back to finding a
# viewer that is not visible and making it the current tab. May raise
# hou.NotAvailble if there really is no SceneViewer in the desktop.
scene_viewer = stateutils.findSceneViewer()
```

### Put down a generator SOP node 

A *generator* SOP is one which generates data without any input (as opposed to modifying an incoming node).

```
# In a tool script
import soptoolutils
import stateutils

pane = stateutils.activePane(kwargs)
if isinstance(pane, hou.SceneViewer):
    # This function asks for a position (or auto-places if the user ctrl/cmd-
    # clicked), then creates a Geometry object and puts your SOP inside (also
    # handles "create in context" setting)
    stateutils.createGeneratorSop(
        kwargs, "$HDA_NAME", prompt="Select where to put the new thing"
    )
else:
    # For interactions other than in a viewer, fall back to the low-level
    # function
    soptoolutils.genericTool(kwargs, "$NODE_NAME")
```

### Put down a filter node 

A *filter* node is one which takes one or more inputs, modifies them, and outputs the result.

The following shows how you could implement a tool script for the traditional `Copy to Points` SOP.

```
# In a tool script
import soptoolutils
import stateutils

pane = stateutils.activePane(kwargs)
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

Here’s a simpler example where the script prompts the user to select an object (or proceeds if the viewer is already inside an object), and then creates the new node in that object, without any component selection. If the user presses `Enter` without selecting a Geometry object, the tool creates a new object for itself. This might be useful for a node that can add geometry to its input but doesn’t modify a selection.

```
# In a tool script
import soptoolutils
import stateutils

_, _, basename, _ = hou.hda.componentsFromFullNodeTypeName("$HDA_NAME")

pane = stateutils.activePane(kwargs)
if isinstance(pane, hou.SceneViewer):
    # Instead of using runSelectors(), which lets the user select components,
    # we'll just ask for an object if needed
    container = pane.pwd()
    if container.childTypeCategory() != hou.sopNodeTypeCategory():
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
            container = objects[0]
            # Jump into the object
            pane.setPwd(container)
        else:
            # The user pressed Enter without selecting an object, so create
            # a new object
            cname = basename + "_object1"
            container = hou.node("/obj").createNode("geo", node_name=cname)

        # Dive into the container
        pane.setPwd(container)

    # Create the new node in the selected container (the empty list represents
    # no component selections)
    newnode = stateutils.createFilterSop(kwargs, "$HDA_NAME", [])
    # Finally enter the node's state
    pane.enterCurrentNodeState()

else:
    # For interactions other than in a viewer, fall back to the low-level
    # function
    soptoolutils.genericTool(kwargs, "$HDA_NAME")
```

Notes:

- If the `allow_obj_selection` argument to `stateutils.runSelectors()` is `True` (the default), and the user starts the tool at the object level, the script will allow the user to select whole objects (rather than components). If the argument is `False`, if the user starts at the object level, the script will prompt the user to select an object and then dive inside and request a component selection.
- If you want to run the selectors associated with a traditional Houdini node (for example, a node inside your asset), you can get a list of its selectors using [hou.NodeType.selectors](hou/NodeType.html#selectors).

  ```
  selectors = nodetype.selectors()
  container, selections = runSelectors(scene_viewer, selectors)
  ```
- When writing your own custom prompt text, remember to tell the user to press Enter to finish the selection.
- If you try to test the scene\_viewer.selectXXX methods in the Python Shell window, it may seem to freeze or not do anything. This is because the prompt only appears when the mouse is over the viewer.

### Prompt the user for a position, multiple positions, or a path 

To ask the user for a location, as when you place new geometry using the tools on the **Create** shelf tab.

For tools with a “placement” phase (for example, the Sphere tool which lets you place a new sphere in the scene), whether to skip placement and just pick a “natural” placement. (For example, for the sphere tool, this places the sphere at the origin. For the Camera tool, this positions the camera to match the current view). The user invokes “auto-placement” by `⌃ Ctrl`-clicking on Linux/Windows or `⌘`-clicking on Mac. You should check both:

```
import stateutils

# The selectPositions() method of the hou.SceneViewer object lets you prompt
# the user for a certain number of positions (using the min_number_of_positions
# and number_of_positions keywords), optionally connecting multiple positions
# (for example when prompting for a path), displaying a bounding box (when
# prompting to place geometry), etc.

scene_viewer = stateutils.activeSceneViewer(kwargs['pane'])
if kwargs['ctrlclick'] or kwargs['cmdclick']:
    position, orientation = \
        stateutils.defaultPositionAndOrientation(scene_viewer)
else:
    # The result is a tuple of Vector3 objects.
    positions = scene_viewer.selectPositions(
        prompt='Click to specify a position',
        number_of_positions=1,
        min_number_of_positions=-1,
        connect_positions=True,
        show_coordinates=True,
        bbox=kwargs.get("bbox", BoundingBox()),
        position_type=positionType.WorldSpace,
        icon=None,
        label=None
    )
    position = positions[0]
```

See the help for [hou.SceneViewer.selectPositions](hou/SceneViewer.html#selectPositions), [hou.BoundingBox](hou/BoundingBox.html "An axis-aligned 3D rectangular region."), and [hou.positionType](hou/positionType.html "Enumeration of spaces.").

### Modify node parameters 

```
# Get a list of all parameters on a node
all_parms = my_cam.parms()

# Get the current value of a parameter
current_lookat = my_cam.parm("lookat").get()

# Set the value of a parameter
my_cam.parm("lookat").set("/obj/torus1")
```

Tip

The argument to the `Node.parm()` method is the *internal* name of the parameter. To find out the internal name of a parameter, hover over its label in the parameter editor. The internal name appears in a tooltip.

### Detect what network context the tool is called in 

You might want to make a tool that works inside two or more different network types. For example, the ![](../icons/COMMON/delete.svg) Delete action on the **Modify** shelf tab works at both the object level, where it deletes the selected object, and at the geometry level, where it creates a [![](../icons/SOP/blast.svg)Blast surface node](../nodes/sop/blast.html "Deletes primitives, points, edges or breakpoints.").

There are a few ways you could write this part of your script. One is to follow the code used by the Delete action’s script:

```
# In a tool script
import stateutils

# Find out current context. Returns the active pane when the tool/action was
# called. If there is not an active pane when the tool/action is called, this
# returns None.
scene_viewer = stateutils.active_scene_viewer(kwargs['pane'])

# If the active pane is not a scene viewer, raise an error
if not scene_viewer
   raise hou.Error("The tool was not invoked in the scene viewer.")

# Get the network context of the viewer.
child_type = active_pane.pwd().childTypeCategory()

if child_type == hou.objNodeTypeCategory():
    ...
elif child_type == hou.sopNodeTypeCategory():
    ...
elif child_type == hou.dopNodeTypeCategory():
    ...
```

### Manipulate the current viewport 

To get the current viewport…

```
import stateutils

# Get the scene viewer
scene_viewer = stateutils.find_scene_viewer()

# Get the current viewport
viewport =  scene_viewer.curViewport()
```

Calling the `settings()` method on the [GeometryViewport](hou/GeometryViewport.html "A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.") object returns a [GeometryViewportSettings](hou/GeometryViewportSettings.html "A collection of settings controlling a viewport’s view of the scene (such as the view angle and whether different guides are displayed). Many of this object’s methods correspond to settings in the Display Options dialog.") object. This object has a ton of methods for getting and setting information about the viewport.

```
# Get the viewport's settings object
settings = viewport.settings()
```

Among the most useful methods on the settings object are `viewTransform()` and `setViewTransform()`, which get and set the viewport’s transformation matrix respectively. You can

To set the viewport to look through a camera, use…

```
viewport.setCamera(camera_node)
```

To get the camera node that a viewport is currently looking through…

```
# Returns None if not looking through a camera
viewport.settings().camera()
```

There’s a special method on viewports to copy their view to a camera or light, so you can copy the ctrl-click behavior of the standard tools on the **Lights and Cameras** shelf tab…

```
viewport.saveViewToCamera(cam_or_light_object)
```

---
