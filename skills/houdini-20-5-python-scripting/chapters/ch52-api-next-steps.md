# Next steps

# HOM Cookbook

_Kind: unknown_



These examples demonstrate simple uses of the [Houdini’s Python scripting API](../index.html "How to script Houdini using Python and the Houdini Object Model.").

## Subtopics 

- [HOM cookbook Wrapper library](composite.html)
- [HOM cookbook Open and inspect a scene file](hipfile.html)
- [HOM Cookbook Nodes and wiring](nodes.html)
- [HOM cookbook Interactive objects](pickscript.html)
- [HOM cookbook Python COP](pythoncop2.html)
- [HOM cookbook Python object](pythonobj.html)
- [HOM Cookbook Python SOPs](pythonsop.html)
- [HOM cookbook Qt](qt.html)
- [HOM Cookbook wxPython](wxpython.html)
- [HOM cookbook Object transforms and parenting](xform.html)

---

# hou.Per-node user-defined data

_Kind: unknown_



[Python scripting](index.html)

# Per-node user-defined data

You can use HOM to store and retrieve arbitrary data on individual nodes.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [User data example](#user-data-example) - [Showing custom fields in the node info window](#showing-custom-fields-in-the-node-info-window) - [Cached user data example](#cached-user-data-example) - [Tips](#tips) |

## Overview 

Sometimes you need to store extra information on individual nodes. For example, you may want to…

- Associate scene-level nodes with production database entries or asset tags.
- Attach additional versioning information beyond what is already stored by Houdini.
- Tag nodes as having been operated on by some tool to avoid unnecessary work.

Methods on the [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object let you get/set/delete values in user data dictionaries. Houdini has two different types of user data on nodes. They differ in whether or not they are saved with the scene file, and what types of values are allowed.

| Persistence | Values | Methods |
| --- | --- | --- |
| Saved with scene file | String only | - [hou.OpNode.setUserData](hou/OpNode.html#setUserData) - [hou.OpNode.userData](hou/OpNode.html#userData) - [hou.OpNode.userDataDict](hou/OpNode.html#userDataDict) - [hou.OpNode.destroyUserData](hou/OpNode.html#destroyUserData) |
| Not saved with scene file | Any object | - [hou.OpNode.setCachedUserData](hou/OpNode.html#setCachedUserData) - [hou.OpNode.cachedUserData](hou/OpNode.html#cachedUserData) - [hou.OpNode.cachedUserDataDict](hou/OpNode.html#cachedUserDataDict) - [hou.OpNode.destroyCachedUserData](hou/OpNode.html#destroyCachedUserData) |

The “cached” user data dictionary is useful for nodes implemented in Python to save computed values between cooks to avoid recomputing them.

## User data example 

```
>>> import time
>>> # Get a node instance
>>> n = hou.node("/obj/sphere1")
>>> # Put a name/value on the node
>>> n.setUserData("last_indexed", str(time.time()))
>>> # Get the named value back from the node
>>> n.userData("last_indexed")
1260572254.21
>>> # Get a dictionary of all name/value pairs on the node
>>> n.userDataDict()
{'last_indexed': '1260572254.21'}
>>> # Accessing a non-existent name returns None
>>> print n.userData("foo")
None
>>> # Remove a value from the node
>>> n.destroyUserData("last_indexed")
```

The contents of the string can be structured data such as XML, JSON, compressed
binary data, or pickled Python objects, however you are responsible for encoding
and decoding structured data to/from simple strings.

For example, here are two functions you could use to store compressed JSON
representations of Python values:

```
import zlib
import hutil.json

def setCompressedJSON(node, data):
    node.setUserData(
        "acme_studio", zlib.compress(hutil.json.utf8Dumps(data)))

def compressedJSON(node):
    str_data = node.userData("acme_studio")
    if str_data is None:
        return None
    return hutil.json.utf8Loads(zlib.decompress(str_data))
```

```
>>> n = hou.node("/obj/geo1")
>>> setNodeData(n, {"version": 1, "database_id": 1723})
>>> print nodeData(n)["database_id"]
1723
```

## Showing custom fields in the node info window 

- If you prefix a user data key with `nodeinfo_`, the key (without the prefix) and the value will be shown as a custom field in the [node info popup window](../network/nodes.html#info).
- If a `nodeinfo_` key ends with `_node`, the value will be treated as a node path and become a clickable link to go to that node.
- If a `nodeinfo_` key ends with `_url`, the value will be treated as a URL and become a clickable link to open that URL in a browser tab.

## Cached user data example 

The following example code would exist in the **Cook** tab of a node type
(e.g. a SOP) implemented using Python. It avoids unnecessarily reparsing a
configuration file between subsequent cooks.

```
def cook(node):
    config_file_name = node.evalParm("configfile")
    if node.cachedUserData("config_file_name") != config_file_name:
        config = ConfigParser.RawConfigParser()
        config.read(config_file_name)
        node.setCachedUserData("config", config)
        node.setCachedUserData("config_file_name", config_file_name)
    else:
        config = node.cachedUserData("config")

    # Use the configuration values and perform the cook.
    #value = config.getfloat("foo")
    # ...

cook(hou.pwd())
```

## Tips 

- Trying to get a non-existent value returns `None` rather than raising a `KeyError`. Since the cached dictionary allows storing `None` as a value, you may need to check whether the key exists using `key in node.cachedUserDataDict()` to tell the difference.
- To remove a value from a node, use [hou.OpNode.destroyUserData](hou/OpNode.html#destroyUserData) or [hou.OpNode.destroyCachedUserData](hou/OpNode.html#destroyCachedUserData). Doing `del node.userDataDict()["foo"]` will *not* change the values on the nodes.
- If you're storing structured data in a user data value (for example, as a JSON string), consider adding a “version” key to the data so you can tell which version of the data structure you're working with. Experience shows this comes in handy when you need to change or extend the stored format.

|  |  |
| --- | --- |
| See also | - [hou.OpNode.userData](hou/OpNode.html#userData) - [hou.OpNode.setUserData](hou/OpNode.html#setUserData) - [hou.OpNode.userDataDict](hou/OpNode.html#userDataDict) - [hou.OpNode.destroyDataDict](hou/OpNode.html#destroyDataDict) - [hou.OpNode.cachedUserData](hou/OpNode.html#cachedUserData) - [hou.OpNode.setCachedUserData](hou/OpNode.html#setCachedUserData) - [hou.OpNode.cachedUserDataDict](hou/OpNode.html#cachedUserDataDict) - [hou.OpNode.destroyCachedDataDict](hou/OpNode.html#destroyCachedDataDict) |

---

# hou.Define a geometry node (SOP) using Python

_Kind: unknown_



[Python scripting](index.html)

# Define a geometry node (SOP) using Python

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Creating a new node type](#node_type) - [Writing the code](#writing-the-code) - [Making the SOP interruptible](#making_interruptable) - [SOP Errors and Warnings](#errors_and_warnings) - [Creating local variables for new attributes](#local_variables) - [Profiling the SOP code](#profiling) - [Writing Part of the SOP in C++](#writing-part-of-the-sop-in-c) - [Storing your Code Outside a Digital Asset](#external_source) |

## Overview 

- If you want to define a new, reusable geometry node using Python, see “creating a new node type” below.
- If you just want to script a one-off change, you can use the [![](../icons/MISC/python.svg)Python SOP](../nodes/sop/python.html "Runs a Python snippet to modify the incoming geometry.") to run a Python snippet on geometry without having to create a new node type.

Note

Do not set node parameters inside a Python SOP. This creates
broken dependencies and causes many issues.

## Creating a new node type 

1. Choose **File ▸ New Asset**.
2. Set the **Operator Definition** to `python`, then set **Network type** to **Geometry**.
3. Use the **Save to library** option to set an OTL library file to save the new node type into.
4. Click **Accept**.

   The [type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") appears.
5. Use the [options in the type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") to define the interface for your new node type.
6. Click the **Code** tab to view and edit the Python script that defines the SOP’s behavior.

Tip

If you need to edit the script after closing the type properties window, right-click an instance of the node and choose **Type properties**.

## Writing the code 

To get the node’s incoming geometry, use

```
geo = hou.pwd().geometry()
```

The `hou.pwd()` function returns the currently cooking [Node](hou/SopNode.html "Represents a surface node."), and the `geometry()` method returns a [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object. If an input SOP
is connected to the first input of the Python SOP, Houdini copies the input
SOP’s geometry into the Python SOP’s geometry before running the Python code.

Tip

To get the geometry from an input other than the first, use the `inputs()` method of [Node](hou/SopNode.html "Represents a surface node.") to get the input nodes, and then the `geometry()` method of one of those nodes to get its geometry.

```
this_node = hou.pwd()
inputs = this_node.inputs()

# Get the geometry from the second input
# (first input=0, second input=1, third=2, etc.)
second_input_geo = inputs[1].geometry()
```

You can then call methods on the geometry object (`geo` in this example) to modify the outgoing geometry. See the documentation for the [hou.Geometry](hou/Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object for how to manipulate the geometry.

For example, to add a polygon to the geometry:

```
poly = geo.createPolygon()
for position in (0,0,0), (1,0,0), (0,1,0):
    point = geo.createPoint()
    point.setPosition(position)
    poly.addVertex(point)
```

If you want to create a “source” node rather than a “filter” node, simply set the node’s number of inputs to 0 in the type properties. Calling `hou.pwd().geometry()` will return an empty geometry you can add to.

## Making the SOP interruptible 

If the node takes a long time to cook when given large input
geometry, you may want to be able to interrupt its cooking by pressing Escape.
To make your SOP interruptible, periodically call
[hou.updateProgressAndCheckForInterrupt()](hou/updateProgressAndCheckForInterrupt.html "Deprecated: Use InterruptableOperation."). For example, you can press
Escape to stop this SOP from cooking further:

```
geo = hou.pwd().geometry()

# Evaluate the "t" parameter to see how much to translate each point.
translation = hou.Vector3(hou.parmTuple("t").eval())

for point in geo.points():
    # Set the new position for each point.
    point.setPosition(point.position() + translation)

    # Check if the user pressed Escape.
    if hou.updateProgressAndCheckForInterrupt():
        break
```

## SOP Errors and Warnings 

If your Python surface node generates an exception, the node will turn red
with an error and you can view the stack trace of the error by middle-clicking
on it.

If you would like to generate an error message to the user that doesn’t contain
a Python stack trace, raise a [hou.NodeError](hou/NodeError.html "Raise this exception in a Python node to signal that the node is in error.") exception. For example,
running

```
raise hou.NodeError("Invalid parameter settings")
```

will turn the node red with an error message of `"Invalid parameter settings"`.
Similarly, you can add node warnings by raising instances of
[hou.NodeWarning](hou/NodeWarning.html "Raise this exception in a Python node to signal that the node has a warning.").

## Creating local variables for new attributes 

[hou.Geometry.addAttrib](hou/Geometry.html#addAttrib) contains a parameter to control whether Houdini
creates a local variable for newly added attributes. There is no need to
modify the varmap attribute directly.

## Profiling the SOP code 

You can profile your Python surface node with Python’s `cProfile` module.

Tip

If you are on Ubuntu, use `aptitude` to install `python-profiler` since the standard library is missing pstats in Ubuntu.

You should write your surface node’s script so the work is done inside a function, instead of a bunch of statements at the top level, for example:

```
def cook():
    poly = geo.createPolygon()
    for position in (0,0,0), (1,0,0), (0,1,0):
        point = geo.createPoint()
        point.setPosition(position)
        poly.addVertex(point)

cook()
```

Import `cProfile` and use `cProfile.runctx` to call your function instead of calling it directly:

```
def cook():
    poly = geo.createPolygon()
    for position in (0,0,0), (1,0,0), (0,1,0):
        point = geo.createPoint()
        point.setPosition(position)
        poly.addVertex(point)

cProfile.runctx('cook()', globals(), locals())
```

This will print a summary of your script’s run time to the Python shell when the node cooks.

## Writing Part of the SOP in C++ 

See [Extending HOM with C++](extendingwithcpp.html) to see how to easily write a
portion of your SOP in C++.

## Storing your Code Outside a Digital Asset 

You may want to store your source code outside of your digital asset in
order to manage it under a version control system. It is possible to use
the Type Properties dialog to set up your asset’s parameters and then inject
the Python source code into the `otl` file.

You can use the following function to update your digital asset to use the
Python source code from a file:

```
def loadPythonSourceIntoAsset(otl_file_path, node_type_name, source_file_path):
    # Load the Python source code.
    source_file = open(source_file_path, "rb")
    source = source_file.read()
    source_file.close()

    # Find the asset definition in the otl file.
    definitions = [definition
        for definition in hou.hda.definitionsInFile(otl_file_path)
        if definition.nodeTypeName() == node_type_name]
    assert(len(definitions) == 1)
    definition = definitions[0]

    # Store the source code into the PythonCook section of the asset.
    definition.addSection("PythonCook", source)
```

TODO: Document how to use geo.globPoints(), geo.globPrims(), etc. to implement

---

# hou.Define a compositing node (COP) using Python

_Kind: unknown_



[Python scripting](index.html)

# Define a compositing node (COP) using Python

|  |  |
| --- | --- |
| On this page | - [How to](#how-to) - [Writing COP Filters](#writing-cop-filters) - [Writing COP Generators](#writing-cop-generators) - [Example COP Nodes](#example-cop-nodes) - [Processing Pixel Data Efficiently](#processing-pixel-data-efficiently) - [Writing Part of the COP in C++](#using_cpp) - [Accessing Non-Interleaved Pixel Data](#non_interleaved_data) - [Working With Different Image Depths](#different_image_depths) - [COP Errors and Warnings](#errors_and_warnings) - [Special Function Names Used by COPs](#special_function_names) |

Old network

As of Houdini 20.5, use [Copernicus nodes](../nodes/cop/index.html "COP nodes provide real-time image manipulation within a 3D space.") instead of Compositing nodes. Though both networks still exist, the Compositing network is now designated as `COP Network - Old`. The Compositing network and its nodes will be deprecated and then removed in a future Houdini release.

## How to 

1. Choose **File ▸ New Asset**.
2. Set **Definition** to `Python`, then set **Network type** to **Compositing Filter** or **Compositing Generator**.
3. Use the **Save to library** option to set an OTL library file to save the new node type into.
4. Click **Accept**.

   The [type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") appears.
5. Use the [options in the type properties window](../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") to define the interface for your new node type.
6. Click the **Code** tab to view and edit the Python code that defines the COP’s behavior.

Tip

If you need to edit the code after closing the type properties window,
right-click an instance of the node and choose **Type properties**.

## Writing COP Filters 

A Python COP filter produces new image data based on image data from one or
more input nodes. Each node in COPs stores a number of image planes, and
each plane is cooked separately. Every COP has a `C` (color) and an `A`
(alpha) plane, but a cop may create more planes. Image planes in COPs are
cooked on demand, so some planes may not cook unless the viewer or an output
COP asks for those planes.

Writing a COP node type using Python is different than writing, say, a SOP or
Object node type in Python. While Python SOPs and Objects evaluate the Python
code in the **Code** tab whenever the node cooks, Python COPs instead call
specially-named functions defined in the **Code** tab.

When writing a Python COP filter, provide definitions of the following
functions in the **Code** tab:

`output_planes_to_cook(cop_node)`

This function is required. It must return a sequence of strings containing
the names of the image planes that this COP cooks.

Planes that are not listed in the result but are present in the first
input COP node will be passed through unmodified. All COPs have both
`C` and `A` planes, so if one or both of these planes are not listed in
the result they will be passed through from the first input.

Planes that are listed in the result but are not in the input node will
be created. Note that these special planes will not cook until they are
needed, such as when they are displayed in the viewer.

`required_input_planes(cop_node, output_plane)`

This function is required for COP filters. It must return a sequence of
strings identifying the input numbers and the plane names required in order
for this node to cook. The return sequence must have an even number of
strings, with the even elements containing the input numbers and the odd
elements containing the plane names.

For example, this function could return `("0", "C", "0", "A", "1", "C")`
to indicate that planes `C` and `A` are required from the first input
and plane `C` is needed from the second input.

`cook(cop_node, plane, resolution)`

This function is required. It is called multiple times, once for each
plane cooked by this node.

`plane` is the name of the plane being cooked. `resolution` is a sequence
of two integers specifying the resolution of the planes in this node.

To get the contents of a plane in an input node, call
[hou.Cop2Node.allPixels](hou/Cop2Node.html#allPixels) or [hou.Cop2Node.allPixelsAsString](hou/Cop2Node.html#allPixelsAsString). The
former returns a sequence of floats, while the latter is faster and
returns a binary string containing the image data in the requested format.

If you call `allPixels` or `allPixelsAsString` on an input and plane that
was not returned by your `required_input_planes` function, Houdini will
raise a [hou.OperationFailed](hou/OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception.

After computing the pixel data for the plane, call
[hou.Cop2Node.setPixelsOfCookingPlane](hou/Cop2Node.html#setPixelsOfCookingPlane) or
[hou.Cop2Node.setPixelsOfCookingPlaneFromString](hou/Cop2Node.html#setPixelsOfCookingPlaneFromString).

`resolution(cop_node)`

You only need to implement this function if your COP changes the image
resolution. By default, your COP will use the resolution of its first
input.

This function must return a sequence of two integers for the width and
height of the image. Note that the resolution of the image cannot vary
with time. COPs requires that all frames in an image sequence have the
same resolution.

`depth(cop_node, plane)`

You only need to implement this function if you want to change the image
depth of an existing plane or you want the depth of a new plane to be
something other than 32-bit float. By default, your COP will not change
plane depths and any planes it creates will be 32-bit float.

This function must return a [hou.imageDepth](hou/imageDepth.html "Enumeration of image depths (data formats) for representing the pixels in an
image plane.") enumerated value to
indicate the depth for the given plane to cook.

`frame_range(cop_node)`

You only need to implement this function if your COP changes the frame
range information. By default, your COP will use the frame range of its
first input.

This function may return `None` to indicate that it produces a still
image. Otherwise, it must return a tuple of two integers indicating the
start frame and number of frames.

`remap_frame(cop_node, frame)`

You only need to implement this function if your COP modifies timing
information. Given a frame number in this node’s frame range, this
function returns the corresponding frame number in the input node’s frame
range. This function lets you shift, scale, and warp the timing
information.

If you implement this function, be sure to also implement `frame_range`
to return the correct range.

Notes:

- When calling `allPixels\[AsString\]` or
  `setPixelsOfCookingPlane\[FromString\]`, scanlines are ordered with the
  bottom scanline first.
- You must pass in the correct data size to `setPixelsOfCookingPlane*`, or
  Houdini will raise a [hou.OperationFailed](hou/OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. This function
  can accept interleaved data or set the red, green, and blue components in
  three separate calls. See [hou.Cop2Node.setPixelsOfCookingPlane](hou/Cop2Node.html#setPixelsOfCookingPlane) for
  more information.
- `allPixels` returns each component (e.g. red, green, blue, alpha, etc.) in
  each pixel of the input image planes as a 32-bit float value, regardless of
  the bit depth the input cop uses to store the data. For example, if the
  input cop stores the “C” plane as an 8-bit unsigned value for the red
  component, another 8-bit value for the green, and another for the blue,
  asking for the “C” plane of the input using `allPixels` will return a 32-bit
  float red component, a 32-bit float blue, and so on.
- `allPixelsAsString` can return each component in each pixel of an input image
  plane in any of the image depths supported by the compositor: 8-bit integer,
  16-bit integer, 32-bit integer, 16-bit float, or 32-bit float. To request
  a particular bit depth, set the depth parameter to a [hou.imageDepth](hou/imageDepth.html "Enumeration of image depths (data formats) for representing the pixels in an
  image plane.")
  enumerated value. If the depth parameter is not specified, the image depth
  will be the same as the plane being cooked by the COP.
- If your cop says that it cooks a plane by listing it in the return value
  from `output_planes_to_cook` but does not call `setPixelsOfCookingPlane*`
  from the `cook` function, Houdini will fill all the pixels of the missing
  component(s) with zeros.
- Python COPs only allow you to get and set pixels in the frame, not in the
  full canvas area. In COPs, the frame is the visible region of the plane and
  corresponds to the image’s resolution. However, a node can store additional
  pixels outside the frame, and the region of all possible pixels is called the
  canvas. For example, if you use a transform cop to move the pixels off to
  the right of the frame, then use another transform cop to move pixels back
  left, the original pixels will appear in the frame. The reason is that the
  first transform cop’s canvas extends beyond the frame, so it can cook the
  pixels outside the frame when the second transform cop asks for them.
  To make Python COPs simpler, their canvas is always the same size as the
  frame, and they can only ask for input data that lies within the input’s
  frame.
- You cannot access pixel data from a cop that is not an input to your node.
  In other words, do not call `allPixels*` on a COP node that is not an input
  to your Python COP.
- If your Python COP has multiple inputs and there may be gaps in the
  connected inputs, use the [hou.Node.inputConnectors](hou/Node.html#inputConnectors) method. For example,
  if your COP has a maximum of 2 inputs but a minimum of 0, it is possible
  for the first input to be disconnected and the second to be connected. If
  you call [hou.Node.inputs](hou/Node.html#inputs) it will return only one entry. The following
  code lets you access an input even when there are gaps:

  ```
  input_connections = cop_node.inputConnectors()[input_index]
  if len(input_connections) == 0:
      input_node = None
  else:
      input_node = input_connection[0].inputNode()
  ```

## Writing COP Generators 

The difference between a generator and a filter is simply the minimum number of
inputs. The same Python COP node type can act as both a filter and a
generator. For this section, a generator is simply a COP node without an
input and with a minimum number of inputs of zero.

Python COP generators usually override the `output_planes_to_cook`,
`resolution`, `depth`, and `cook` methods.

If Python COP generators do not override `resolution`, the resolution will
be 1×1. If they do not override `frame_range`, they will generate a still
image. If they do not return the “C” and “A” planes from
`output_planes_to_cook`, Houdini will still call `cook` with those plane names.

By default, planes created by Python COP generators are always 32-bit float.
However, by providing a `depth` function you can make them return any of the
image depths supported by the compositor.

## Example COP Nodes 

This Python COP generator produces a constant color and can take an optional
input. When an input is connected, the resolution parameter is ignored and it
uses the resolution of the input.

```
def output_planes_to_cook(cop_node):
    return ("C", "A")

def required_input_planes(cop_node, output_plane):
    return ()

def resolution(cop_node):
    # If we don't have an input, use the value of the resolution parameter.
    if len(cop_node.inputs()) == 0:
        return cop_node.parmTuple("resolution").eval()

    # Use the resolution of the first connected input.
    input = cop_node.inputs()[0]
    return (input.xRes(), input.yRes())

def cook(cop_node, plane, resolution):
    num_pixels = resolution[0] * resolution[1]
    rgba = cop_node.parmTuple("color").eval()
    pixel = (rgba[3:] if plane == "A" else rgba[:3])
    cop_node.setPixelsOfCookingPlane(pixel * num_pixels)
```

The following Python COP filter does not process any image data, but instead
shifts the input sequence by the specified number of frames and then stretches
the timing by the specified scale factor. It assumes the node has the
following parameters:

frameshift

the number of frames to shift the input sequence

framescale

the scale factor to apply to the number of frames

```
import math

def frame_range(cop_node):
    input = cop_node.inputs()[0]
    if input.isSingleImage():
        return None

    start_frame = int(input.sequenceStartFrame() + cop_node.evalParm("frameshift"))
    length_in_frames = int(math.floor(
        input.sequenceFrameLength() * cop_node.evalParm("framescale")))
    return (start_frame, length_in_frames)

def remap_frame(cop_node, frame):
    """Return the frame number in the input required to cook the given frame
    in this node.
    """
    input = cop_node.inputs()[0]
    input_start_frame = input.sequenceStartFrame()
    frame_scale = cop_node.evalParm("framescale")
    frame_shift = cop_node.evalParm("frameshift")

    original_index_in_input = frame - input_start_frame
    remapped_frame_in_input = ((original_index_in_input / frame_scale) +
        input_start_frame - frame_shift)
    return remapped_frame_in_input

def output_planes_to_cook(cop_node):
    # By returning that no planes are cooked, they will be passed through
    # from the input.
    return ()

def cook(cop_node, plane, resolution):
    pass
```

For a more complicated example that uses the
[numpy](http://numpy.sourceforge.net) module (included with Houdini)
to composite the same foreground
image in multiple locations over a background, see the
[Multi Stamp Python COP](cb/pythoncop2.html) example from the
[HOM cookbook](cb/index.html "These examples demonstrate simple uses of the Houdini’s Python scripting API.").

## Processing Pixel Data Efficiently 

Python’s overhead when constructing a list or tuple of many floats can be slow.
So, when possible, it is better to use [hou.Cop2Node.allPixelsAsString](hou/Cop2Node.html#allPixelsAsString)
instead of [hou.Cop2Node.allPixels](hou/Cop2Node.html#allPixels). Using Python’s
[array](http://docs.python.org/library/array.html) module, you can efficiently
convert the string data into a sequence of 32-bit floats, as illustrated by the
following code:

```
import array
str_data = input_cop_node.allPixelsAsString("C")
float_data = array.array("f", str_data)
```

Similarly, it is more efficient to call
[hou.Cop2Node.setPixelsOfCookingPlaneFromString](hou/Cop2Node.html#setPixelsOfCookingPlaneFromString) instead of calling
[hou.Cop2Node.setPixelsOfCookingPlane](hou/Cop2Node.html#setPixelsOfCookingPlane) with a list or tuple of floats.
While you could convert from an array into a string by calling
`float_data.tostring()`, `setPixelsOfCookingPlaneFromString` can accept
the array object directly:

```
cop_node.setPixelsOfCookingPlaneFromString(float_data)
```

Houdini includes the [numpy](http://numpy.scipy.org/) library. You can
use it to reinterpret the contents of a binary string as a sequence of
32-bit floats, without having to construct a new copy of the data:

```
import numpy
str_data = input_cop_node.allPixelsAsString("C")
read_only_float_data = numpy.frombuffer(str_data, dtype=numpy.float32)
```

String data that has been reinterpreted as float data is read-only. If you
want to make a copy of the data to modify it, though, simply call `copy()`
on it:

```
writable_float_data = read_only_float_data.copy()
```

To convert the numpy array into a string, you could write
`str(writable_float_data.data)`. However, you can pass the numpy array
directly into `setPixelsOfCookingPlaneFromString`:

```
cop_node.setPixelsOfCookingPlaneFromString(writable_float_data)
```

Processing one pixel at a time inside a Python loop can be slow. `numpy`'s
arrays provide efficient ways to operate on multiple pixels without requiring
Python’s looping constructs. The following example implements a node that
brightens the pixels in an image. It assumes the COP has a float parameter
named `bright`.

```
import numpy

def output_planes_to_cook(cop_node):
    return ("C",)

def required_input_planes(cop_node, output_plane):
    if output_plane == "C":
        return ("0", "C")
    return ()

def cook(cop_node, plane, resolution):
    input = cop_node.inputs()[0]

    if resolution != (input.xRes(), input.yRes()):
        # Houdini may request to cook the COP node at resolutions other
        # than the input node's resolution.  For example, Houdini may
        # request a lower resolution for a preview image of the COP node data.
        # We currently cannot create a preview image so do nothing and just
        # return.
        return

    # Grab the pixels from the corresponding plane in the input, then build
    # a numpy array from the data.
    pixels = numpy.frombuffer(
        input.allPixelsAsString(plane), dtype=numpy.float32).reshape(
        resolution[1], resolution[0], 3).copy()

    # Use numpy to scale all values by the brightness.
    pixels *= cop_node.evalParm("bright")

    # Store the contents of the numpy array back into the pixel data.
    cop_node.setPixelsOfCookingPlaneFromString(pixels.data)
```

## Writing Part of the COP in C++ 

Houdini’s [inlinecpp](extendingwithcpp.html) module lets you easily write a portion
of your COP in C++.

If you construct an `array.array` object containing the image data from an
input plane, you can pass the address of the array’s underlying buffer into a
C++ function and modify the contents of the array with C++ code. The
`buffer_info` method of array objects will return an `(address, length)` tuple
for the underlying buffer, and you can pass the address into an inlinecpp C++
function expecting a `float *`.

The following example also brightens the pixels in an image, using C++
code instead of the numpy module. It assumes the COP has a float parameter
named `bright`.

```
import array
import inlinecpp

def output_planes_to_cook(cop_node):
    return ("C",)

def required_input_planes(cop_node, output_plane):
    if output_plane == "C":
        return ("0", "C")
    return ()

def cook(cop_node, plane, resolution):
    input = cop_node.inputs()[0]

    if resolution != (input.xRes(), input.yRes()):
        # Houdini may request to cook the COP node at resolutions other
        # than the input node's resolution.  For example, Houdini may
        # request a lower resolution for a preview image of the COP node data.
        # We currently cannot create a preview image so do nothing and just
        # return.
        return

    color_pixels = array.array("f", input.allPixelsAsString(plane))

    cpp_lib = inlinecpp.createLibrary("py_brighten_cop", function_sources=["""
    void brighten(float *color_pixels, int num_pixels, float amount)
    {
        for (int i=0; i<num_pixels; ++i)
        {
            color_pixels[0] *= amount;
            color_pixels[1] *= amount;
            color_pixels[2] *= amount;
            color_pixels += 3;
        }
    }
    """])
    cpp_lib.brighten(
        color_pixels.buffer_info()[0], resolution[0] * resolution[1],
        cop_node.evalParm("bright"))

    cop_node.setPixelsOfCookingPlaneFromString(color_pixels)
```

To get the address of the data of a `numpy` array, simply call `.ctypes.data`
on the `numpy` array. To use `numpy` instead of the `array` module in the above
example, create the `numpy` array with:

```
color_pixels = numpy.array(input.allPixelsAsString("C", dtype=numpy.float32))
```

and call the C++ function with:

```
cpp_lib.brighten(color_pixels.ctypes.data, cop_node.evalParm("bright"),
    resolution[0] * resolution[1])
```

## Accessing Non-Interleaved Pixel Data 

Note that the examples presented here use interleaved data (the color data is
stored as a sequence of `RGBRGBRGB...`). However some algorithms are easier
to write using non-interleaved data (`RRR...`, `GGG...`, `BBB...`), and it
is possible to ask the input cop2 for data in this format and to set the cooked
data using this format.

The following example brightens the pixels of the input plane by operating on
one component at a time:

```
import array
import inlinecpp

def output_planes_to_cook(cop_node):
    return ("C",)

def required_input_planes(cop_node, output_plane):
    if output_plane == "C":
        return ("0", "C")
    return ()

def cook(cop_node, plane, resolution):
    input = cop_node.inputs()[0]

    if resolution != (input.xRes(), input.yRes()):
        # Houdini may request to cook the COP node at resolutions other
        # than the input node's resolution.  For example, Houdini may
        # request a lower resolution for a preview image of the COP node data.
        # We currently cannot create a preview image so do nothing and just
        # return.
        return

    component_values_dict = dict(
        (component, array.array(
            "f", input.allPixelsAsString(plane, component)))
        for component in input.components(plane))

    cpp_lib = inlinecpp.createLibrary("py_brighten_cop", function_sources=["""
    void brighten(float *component_values, int num_pixels, float amount)
    {
        for (int i=0; i<num_pixels; ++i)
            component_values[i] *= amount;
    }
    """])

    for component, component_values in component_values_dict.items():
        cpp_lib.brighten(
            component_values.buffer_info()[0], resolution[0] * resolution[1],
            cop_node.evalParm("bright"))
        cop_node.setPixelsOfCookingPlaneFromString(component_values, component)
```

## Working With Different Image Depths 

The following simple example COP converts all input image planes to the
format specified in a menu parameter. It assumes the menu parameter is
named “depth” and that it has the values “Int8”, “Int16”, “Int32”, “Float16”,
or “Float32”. (Note that Houdini already provides a convert COP to convert
the image depth.)

```
import inlinecpp

def output_planes_to_cook(cop_node):
    return cop_node.inputs()[0].planes()

def required_input_planes(cop_node, output_plane):
    return ("0", output_plane)

def depth(cop_node, plane):
    return getattr(hou.imageDepth, cop_node.parm("depth").evalAsString())

def cook(cop_node, plane, resolution):
    # If we don't specify a particular depth when calling allPixelsAsString,
    # it will convert the input plane depth into the depth of the cooking
    # plane (which is determined by the return value from the depth function
    # above).
    input = cop_node.inputs()[0]

    if resolution != (input.xRes(), input.yRes()):
        # Houdini may request to cook the COP node at resolutions other
        # than the input node's resolution.  For example, Houdini may
        # request a lower resolution for a preview image of the COP node data.
        # We currently cannot create a preview image so do nothing and just
        # return.
        return

    pixels = input.allPixelsAsString(plane)
    cop_node.setPixelsOfCookingPlaneFromString(pixels)
```

The following example illustrates how to preserve the depth of input planes.
Each input plane is converted to 32-bit float point data while the Python COP
processes it, and the result is converted back into the depth of the input
plane.

```
import numpy

def input_of(cop_node):
    return cop_node.inputs()[0]

def output_planes_to_cook(cop_node):
    input_planes = input_of(cop_node).planes()
    return [plane for plane in cop_node.evalParm("planes").split()
        if plane in input_planes]

def required_input_planes(cop_node, output_plane):
    return ("0", output_plane)

def depth(cop_node, plane):
    return input_of(cop_node).depth(plane)

def cook(cop_node, plane, resolution):
    input = input_of(cop_node)

    if resolution != (input.xRes(), input.yRes()):
        # Houdini may request to cook the COP node at resolutions other
        # than the input node's resolution.  For example, Houdini may
        # request a lower resolution for a preview image of the COP node data.
        # We currently cannot create a preview image so do nothing and just
        # return.
        return

    pixels = numpy.frombuffer(
        input.allPixelsAsString(plane, depth=hou.imageDepth.Float32),
        dtype=numpy.float32)

    # Perform some operation here to modify the contents of pixels.

    cop_node.setPixelsOfCookingPlaneFromString(
        pixels, depth=hou.imageDepth.Float32)
```

The following table lists the array format specifiers corresponding to
the different image depths supported in COPs:

| Houdini enum value | array module format string | `numpy` module format constant | `numpy` module format string |
| --- | --- | --- | --- |
| [hou.imageDepth.Int8](hou/imageDepth.html#Int8) | `"B"` | `numpy.uint8` | `"u1"` |
| [hou.imageDepth.Int16](hou/imageDepth.html#Int16) | `"H"` | `numpy.uint16` | `"u2"` |
| [hou.imageDepth.Int32](hou/imageDepth.html#Int32) | `"I"` | `numpy.uint32` | `"u4"` |
| [hou.imageDepth.Float16](hou/imageDepth.html#Float16) | *NA* | `numpy.float16` | `"f2"` (numpy 1.5.1+) |
| [hou.imageDepth.Float32](hou/imageDepth.html#Float32) | `"f"` | `numpy.float32` | `"f4"` |

The following example illustrates how to create a `numpy` array of the input
plane in its native format, for manipulation with `numpy`:

```
import numpy

def input_of(cop_node):
    return cop_node.inputs()[0]

def output_planes_to_cook(cop_node):
    input_planes = input_of(cop_node).planes()
    return [plane for plane in cop_node.evalParm("planes").split()
        if plane in input_planes]

def required_input_planes(cop_node, output_plane):
    return ("0", output_plane)

def depth(cop_node, plane):
    return input_of(cop_node).depth(plane)

depths_to_numpy_types = {
    hou.imageDepth.Int8: numpy.uint8,
    hou.imageDepth.Int16: numpy.uint16,
    hou.imageDepth.Int32: numpy.uint32,
    hou.imageDepth.Float16: numpy.float16,
    hou.imageDepth.Float32: numpy.float32
}

def cook(cop_node, plane, resolution):
    input = input_of(cop_node)

    if resolution != (input.xRes(), input.yRes()):
        # Houdini may request to cook the COP node at resolutions other
        # than the input node's resolution.  For example, Houdini may
        # request a lower resolution for a preview image of the COP node data.
        # We currently cannot create a preview image so do nothing and just
        # return.
        return

    pixels = numpy.frombuffer(
        input.allPixelsAsString(plane),
        dtype=depths_to_numpy_types[input.depth(plane)]).copy()

    # Perform some operation here to modify the contents of pixels.

    cop_node.setPixelsOfCookingPlaneFromString(pixels)
```

## COP Errors and Warnings 

If your Python COP node generates an exception, the node will turn red with an
error and you can view the stack trace of the error by middle-clicking on it.

If you would like to generate an error message to the user that doesn’t contain
a Python stack trace, raise a [hou.NodeError](hou/NodeError.html "Raise this exception in a Python node to signal that the node is in error.") exception. For example,
running

```
raise hou.NodeError("Invalid parameter settings")
```

will turn the node red with an error message of `"Invalid parameter settings"`.
Similarly, you can add node warnings by raising instances of
[hou.NodeWarning](hou/NodeWarning.html "Raise this exception in a Python node to signal that the node has a warning.").

## Special Function Names Used by COPs 

For reference, here are the functions with special meaning:

- `output_planes_to_cook(cop_node)`
- `required_input_planes(cop_node, output_plane)`
- `cook(cop_node, plane, resolution)`
- `remap_frame(cop_node, frame)`
- `resolution(cop_node)`
- `output_planes_to_cook(cop_node)`
- `depth(cop_node, plane)`
- `frame_range(cop_node)`

---

# hou.Scripting Houdini from web pages

_Kind: unknown_



[Python scripting](index.html)

# Scripting Houdini from web pages

HTML pages viewed in the embedded browser can use a special JavaScript object to interact with Houdini.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Initializing](#initializing) - [How to](#how-to) - [Tips and tricks](#tips-and-tricks) - [Running Python code from JavaScript in the old Qt4 browser (deprecated)](#running-python-code-from-javascript-in-the-old-qt4-browser-deprecated) |

Note

The method for calling Python from Javascript code changed in Houdini 16 due to Houdini switching to the Qt5 UI library. Scripts written to use the `window.Python` object will need to be rewritten to initialize the bridge and use the asynchronous callback style for expressions.

## Overview 

When you view a page in the embedded browser, the JavaScript on that page can use the `window.Python` JavaScript object to execute Python code and interact with Houdini. **This only works in the embedded browser**.

This lets you set up HTML interfaces that can read information from and change the Houdini scene.

For example:

```
// Javascript

if (window.Python) {
    // Run a Python statement that saves the current scene
    Python.runStatements("__import__('hou').hipFile.save()");
}
```

## Initializing 

Before running Python code from JavaScript some initialization is required in
the web page.

1. Load the `qwebchannel.js` file in your web page, for example:

   ```
   <head>
       <script language="javascript" src="/path/to/qwebchannel.js"></script>
   </head>
   ```

   You can get a copy of `qwebchannel.js` from `$HHP/bookish/static/js` and install it in your web server.
2. When the page is loaded, create the web channel communication object in JavaScript:

   ```
   window.onload = function() {
       if (!qt || !qt.webChannelTransport) {
           // The web channel transport does not exist so we must not
           // be running in the embedded browser.
           return;
       }

       new QWebChannel(qt.webChannelTransport, function(channel) {
           // Assign the Python bridge to the window object 
           // to make it globally available.
           window.Python = channel.objects.Python;

           // (Optional) Make Python calls during page load here...
           window.Python.runStatements("print 'Hello World.'");
       });
   }
   ```

## How to 

Unlike the Qt4 version, calls to the Javascript bridge in Qt5 are *asynchronous*: they return immediately instead of waiting until the Python code runs. To get the result of a Python expression, you need to register a callback function.

Run Python statements

```
if (window.Python) {
    window.Python.runStatements("__import__('hou').setFrame(5)");
}
```

The Javascript call will return immediately and Python will do the work asynchronously. You can register a callback to do something when the Python finishes:

```
window.Python.runStatements(
    "__import__('hou').setFrame(5)",
    function() {
        alert("Frame is set!");
    }
);
```

Run a Python expression that returns a string

To get the result of the expression, you must pass a callback function. The bridge will call the function with the result when the Python code is finished.

```
if (window.Python) {
    window.Python.runStringExpression(
        "__import__('hou').node('/obj/geo1').path()",
        function(result) {
            alert("Path=" + result);
        }
    );
}
```

Run a Python expression that returns an integer

```
if (window.Python) {
    window.Python.runIntExpression(
        "__import__('hou').intFrame()",
        function(result) {
            alert("Integer Frame=" + result);
        }
    );
}
```

Run a Python expression that returns a floating point number

```
if (window.Python) {
    window.Python.runFloatExpression(
        "__import__('hou').time()",
        function(result) {
            alert("Time=" + result);
        }
    );
}
```

## Tips and tricks 

- See the Python language definition for the difference between executing statements and evaluating and expression. The main differences are that with statements, you can have more than one statement, they can include control flow (for example, `if`, `for`), and they don’t return a value.
- `hou` is not automatically available in the executed Python code. You need to import it as part of the code.
- There is essentially **no error handling**. If an exception occurs on the Python side, the Javascript functions simply return the empty string or zero (depending on the method).

## Running Python code from JavaScript in the old Qt4 browser (deprecated) 

This section is for informational purposes only.

- In a Qt4 build, you don’t need to initialize the Javascript bridge. The Qt4 embedded browser automatically creates the `window.Python` object.
- In the Qt4 bridge, calls return *synchronously*, instead of using callbacks.

`window.Python.runStatements(String)` → `null`

Executes the given string as one or more Python statements. You can separate statements with newlines or the `;` character.

`window.Python.runStringExpression(String)` → `String`

Evaluates the given string as a Python expression and returns the result as a JavaScript string.

`window.Python.runIntExpression(string)` → `Number`

Evaluates the given string as a Python expression and returns the result as a whole number (JavaScript has no distinction between ints and floats).

`window.Python.runFloatExpression(string)` → `Number`

Evaluates the given string as a Python expression and returns the result as a possibly fractional number (JavaScript has no distinction between ints and floats).

---

# hou.Command-Line Scripting

_Kind: unknown_



[Python scripting](index.html)

# Command-Line Scripting

|  |  |
| --- | --- |
| On this page | - [Accessing `hou` from a Regular Python Shell](#accessing-hou-from-a-regular-python-shell) - [Licensing](#licensing)    - [`hython`](#hython) |

## Accessing `hou` from a Regular Python Shell 

You can integrate Houdini into your Python scripts by importing the `hou`
module in a regular Python shell. The first time you import `hou`, Python
will load all of Houdini’s libraries and initialize an empty Houdini
session. The `hou` module effectively stores a Houdini session, and you can
load into that session from a hip file, inspect that file from your script,
and input and output information to and from nodes in that session.

To import the `hou` module, you first need to instruct Python to search
`$HFS/houdini/pythonX.Ylibs` for Python modules. This can be accomplished
either by appending the path to the PYTHONPATH environment variable
before starting Python, or by appending the path to `sys.path` in Python.

Tip

The $HHP environment variable is a convenience variable that
point to `$HFS/houdini/pythonX.Ylibs`. It is set when sourcing
the `houdini_setup` script.

The following Python snippet imports the `hou` module into a standard Python
shell. The snippet assumes that the `houdini_setup` script was sourced
beforehand.

```
def enableHouModule():
    '''Set up the environment so that "import hou" works.'''
    import sys, os

    # Importing hou will load Houdini's libraries and initialize Houdini.
    # This will cause Houdini to load any HDK extensions written in C++.
    # These extensions need to link against Houdini's libraries,
    # so the symbols from Houdini's libraries must be visible to other
    # libraries that Houdini loads.  To make the symbols visible, we add the
    # RTLD_GLOBAL dlopen flag.
    if hasattr(sys, "setdlopenflags"):
        old_dlopen_flags = sys.getdlopenflags()
        sys.setdlopenflags(old_dlopen_flags | os.RTLD_GLOBAL)

    # For Windows only.
    # Add %HFS%/bin to the DLL search path so that Python can locate
    # the hou module's Houdini library dependencies.  Note that 
    # os.add_dll_directory() does not exist in older Python versions.
    # Python 3.7 users are expected to add %HFS%/bin to the PATH environment
    # variable instead prior to launching Python.
    if sys.platform == "win32" and hasattr(os, "add_dll_directory"):
        os.add_dll_directory("{}/bin".format(os.environ["HFS"]))

    try:
        import hou
    except ImportError:
        # If the hou module could not be imported, then add 
        # $HFS/houdini/pythonX.Ylibs to sys.path so Python can locate the
        # hou module.
        sys.path.append(os.environ['HHP'])
        import hou
    finally:
        # Reset dlopen flags back to their original value.
        if hasattr(sys, "setdlopenflags"):
            sys.setdlopenflags(old_dlopen_flags)

enableHouModule()
import hou
```

Note

If you do not run `source houdini_setup`, you must set the HFS
and/or HHP environment variables manually.

Note

On Windows, you must add `%HFS%/bin` to the DLL search path by calling
`os.add_dll_directory()` prior to importing the hou module. This enables
Python to locate the hou module’s Houdini library dependencies.

In Python 3.7, `os.add_dll_directory()` does not exist. Add `%HFS%/bin`
to the PATH environment variable before Python is launched instead.

Note

When you import the `hou` module, the Houdini initialization
scripts 123.cmd/123.py and 456.cmd/456.py will run.

Note

On Linux, you may encounter a warning about JE Malloc not being
configured. JE Malloc helps improve memory performance in Houdini’s
operations.

To configure JE Malloc, preload the jemalloc library when
starting Python. For example:

```
LD_PRELOAD="$HFS/dsolib/libjemalloc.so" python
```

You can alternatively disable the JE Malloc warning by setting
`HOUDINI_DISABLE_JEMALLOCTEST=1` in the environment before importing the
`hou` module.

Note

On macOS, you may encounter “symbol not found” errors when importing the
hou module. In that case, you can pre-emptively load the Houdini libraries
before the hou module is imported by setting the DYLD\_INSERT\_LIBRARIES
variable in the environment before launching Python. For example:

```
export DYLD_INSERT_LIBRARIES=/Applications/Houdini/HoudiniX.Y.ZZZ/Current/Version/Houdini
```

## Licensing 

When you import the `hou` module, Python will check out a license. By
default, it will use a Houdini Batch license, and use a Houdini FX
license if no batch license could be found. If you want it to use a
Houdini license, you can set the HOUDINI\_SCRIPT\_LICENSE variable
to `hescape` before importing the hou module. You can also set this
variable from within your Python script with
`os.environ['HOUDINI_SCRIPT_LICENSE'] = 'hescape'`.

By default, the `hou` module will not return the Houdini license until the
Python interpreter exits. However, if you have a long running Python
script and want to quickly acquire and release a license, you can call
[hou.releaseLicense()](hou/releaseLicense.html "Release the currently held Houdini license.") when you are done with the `hou` module. Subsequent
calls into the `hou` module will reacquire the license. Note that Houdini’s
session data and libraries will not be unloaded from memory until Python exits.

The `hou` module, when imported by Python or Houdini, will loop through the
directories in $HOUDINI\_PATH, and for each directory found, append that
directory plus `/scripts/python` to `sys.path`. For example, you can put your Python
modules in the directory `$HOUDINI_USER_PREF_DIR/scripts/python` and they will be
in the Python search path after you import `hou`.

### `hython` 

Hython is a Python shell that ships with Houdini that is slightly
different from the standard Python shell in the following ways:

- It automatically adds `$HHP` to `sys.path` and
  imports the `hou` module when it starts up.
- You can pass .hip files on the command line and it will load them.
- It supports tab completion, and you can press tab twice to list possible
  completions (on Linux and Mac).
- You can run hscript commands from an interactive shell by prefixing them with
  `%`.
- It can receive and handle Houdini openport commands while waiting for console
  input when you start it with the `-b` option.

By default, hython does not listen in the background for and run commands sent
to [openport](../commands/openport.html "Opens a communication port to Houdini.") sockets, but you can enable this behavior with the `-b`
option. When listening for openport events, hython uses a different mechanism
to read command-line input than the standard Python one. Note that this
other mechanism may leave the console in a bad state if hython forks into the
background or exits prematurely, and it can behave strangely when editing lines
that wrap.

---

# hou.Node search

_Kind: unknown_



[Python scripting](index.html)

# Node search

You can programmatically find nodes using the same code as the Find dialog in the network editor.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Parsing queries](#parsing-queries) - [Constructing Matcher objects](#constructing-matcher-objects) - [Matcher classes](#matcher-classes) |

## Overview 

The code that implements node search in the network editor’s [Find window](../network/find.html "How to use the Find dialog to find nodes based on various criteria.") is available for scripting in the `nodesearch` package.

The package uses “Matcher” objects to find matching nodes. A matcher has the following methods:

`Matcher.nodes(network, ignore_case=False, recursive=False, recurse_in_locked_nodes=True)` → `list` of [hou.OpNode](hou/OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")

Starting at the given network, returns a list of `hou.OpNode` instances representing the matching nodes.

`network`

A hou.OpNode object representing the network to search inside.

`ignore_case`

If this is True, any string-comparing the matcher does will be case-
insensitive. The default is False.

`recursive`

If this is True, recursively search inside container nodes as well.
The default is False.

`recurse_in_locked_nodes`

If recursive is True and this is True, the matcher will search inside
locked assets. The default is True.

`Matcher.matches(node, ignore_case=False)` → `bool`

Returns `True` if the given node matches, or `False` if the node does not
match.

## Parsing queries 

You can parse a query string (like in the freeform text box at the top of the find window) into a matcher using this function:

```
import hou
from nodesearch import parser

# Create a matcher that finds nodes whose name starts with time_
# and whose X translation is > 1
matcher = parser.parse_query("time_* tx:>1")

network = hou.node("/obj/")
for node in matcher.nodes(network, recursive=True):
    ...
```

The `select()` high-level function automatically parses the query string for you and selects the nodes in the network editor.

```
from nodesearch import parser

# You can optionally supply which network editor pane to use; otherwise
# the function will just find one
editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
# If you don't supply a network, the function will use the current network
# of the editor
network = hou.node("/obj/geo1")

# frame=True pans and zooms the editor to center on the selected nodes
parser.select("time_* tx:>1", editor=editor, network=network, frame=True)
```

## Constructing Matcher objects 

You can also manually construct a matcher (this is like using the “Add condition” controls in the find window):

```
import hou
import nodesearch

# Create a matcher that finds nodes whose name starts with time_
name_matcher = nodesearch.Name("time_*")

# Create a matcher that finds nodes whose Translation X value is greater
#    than 10
parm_matcher = nodesearch.Parm("tx", ">", 1.0)

# A matcher that must match both sub-conditions
both_matcher = nodesearch.Group([name_matcher, parm_matcher])

# A matcher that can match either sub-condition
either_matcher = nodesearch.Group([name_mater, parm_matcher], intersect=False)
```

`parser.select()` also works with a constructed Matcher object using the `query=` keyword argument:

```
parser.select(query=both_matcher, editor=editor, network=network, frame=False)
```

## Matcher classes 

You can use the following Matcher subclasses to construct a matcher:

`nodesearch.All()`

Matches all nodes.

Query string equivalent: `*`

`nodesearch.Null()`

Never matches any node.

`nodesearch.Name(name, exact=False)`

Matches nodes by their individual names in the network editor (for
example, `sphere1`).

```
matcher = nodesearch.Name("foo")
```

`name`

The name string to match. If exact=True, only matches nodes with this
exact name. If exact=False, matches nodes whose names contain this
substring.

`exact`

Whether to match the exact name. The default is False, which matches a
substring within the name.

Query string equivalent: `foo`

`nodesearch.Parm(name, op, value)`

Matches nodes where a given parameter value compares true with a target
value.

For example, to match nodes whose translate Y is greater than or equal to
10:

```
matcher = nodesearch.Parm("ty", ">=", 10)
```

`name`

The internal name of the parameter to match. You can view the internal
name of a parameter by hovering over its label in the parameter
editor.

`op`

A string specifying how to compare the target value to the parameter
value. For numeric parameters, this should be one of `"<"`, `">"`, `"<="`,
`"=<"`, `">="`, `"=>"`, `"="`, `"=="`, or `"!="`.

For string parameters, you can use `"="`/`"=="` or the special
operators `"|="` or `"~="`. `"|="` checks if the target value is a substring
of the parameter value. `"~="` treats the target string as a pattern and
try to match it with the parameter value.

`value`

The “target” value to compare with the each node’s parameter value.

Query string equivalent: `ty:>=10`

`nodesearch.RawParm(name, value, is_pattern=False, exact=False)`

Matches nodes where the raw string contents of a parameter match a target
string. The “raw” value of a parameter does expand variables or evaluate
expressions.

Use this, for example, if you want to find usages of a certain expression
function:

```
matcher = nodesearch.RawParm("ch(")
```

`is_pattern`

If this is True, the matcher treats the target string as a pattern,
instead of looking for it as a substring.

`exact`

If this is True, the parameter contents must match the target string
exactly. The default is False, meaning the target matches if it is a
substring of the parameter contents. (Ignored if is\_pattern=True.)

Query string equivalent: `group~="ch("`

`nodesearch.State(name, boolean)`

Matches nodes that have or don’t have a certain flag/status.

For example:

```
# To match bypassed nodes:
matcher = nodesearch.State("bypass", True)
# To find nodes that have errors:
matcher = nodesearch.State("error", True)
# To find nodes that have descriptive parameter display turned off:
matcher = nodesearch.State("displaydescriptivename", False)
```

`name`

A string representing the flag/status to check for.

This can be the internal name of a node flag: audio, bypass,
colordefault, compress, current, debug, display, displaycomment,
displaydescriptivename, export, expose, footprint, highlight,
inoutdetaillow, inoutdetailmedium, inoutdetailhigh, material, lock,
softlock, origin, pick, render, selectable, template, unload, visible,
xray.

You can also search for the following statuses: “comment” (the node’s
comment field has content), “warning” (the node has a warning),
“error” (the node has an error).

`boolean`

Whether the given flag/status should be on or off.

Query string equivalent: `+bypass +error -displaydescriptivename`

`nodesearch.NodeType(typename, typecat=None, exact=False)`

Matches nodes of a specific type (for example, Copy SOP, or Geometry
Object).

For example:

```
# Match any type with "vex" in its internal name
matcher = nodesearch.NodeType("vex")
# Match any SOP with vex in its internal name
matcher = nodesearch.NodeType("vex", hou.sopNodeTypeCategory())
# Only match nodes with an exact name
matcher = nodesearch.NodeType("examplecom::character::2.0", "Sop")
```

`typename`

If exact=True, the exact internal name of a node type. If exact=False,
matches a substring in a type name.

`exact`

Whether to match the exact type name. The default is False, which
matches a substring within the type name.

Query string equivalent: `'vex 'Sop/vex`

`nodesearch.ParameterState(condition)`

Matches nodes that have a parameter in a certain condition.

The condition is a string with one of the following values:

`"off_default_parm"` – the node has a parameter that has a value other than
its default.

`"spare_parm"` – the node has at least one spare parameter.

`"animated_parm"` – the node has a time-dependent parameter.

`"expression_parm"` – the node has a parameter driven by an expression.

Query string equivalent: `@off_default_parm @spare_parm`

`nodesearch.Not(matcher)`

Reverses the meaning of the specified matcher, so this matcher matches any
nodes the child matcher *doesn’t* match.

Query string equivalent: `NOT _keep_`

`nodesearch.Input(matcher)`

Matches nodes that have nodes that match the specified matcher as input.

`nodesearch.Output(matcher)`

Matches nodes that have nodes that match the specified match as output.

`nodesearch.Group(submatchers, intersect=True)`

Groups matchers together with an “and” or “or” relationship.

If `intersect=True`, only matches nodes which all the sub-matchers match.
Query string equivalent: `(a & b & c)`.

If `intersect=False`, matches nodes which any of the sub-matchers match.
Query string equivalent: `(a | b | c)`.

```
matcher = nodesearch.Group([matcher1, matcher2, matcher3], intersect=False)
```

---
