# Exceptions

# hou.Error

_Kind: unknown_



[hou](index.html)

# hou.Error class

Base class for all exceptions in the `hou` module.

|  |  |
| --- | --- |
| Inheritance | - **hou.Error**   - [hou.GeometryPermissionError](GeometryPermissionError.html)   - [hou.HandleNotRegistered](HandleNotRegistered.html)   - [hou.InitScriptFailed](InitScriptFailed.html)   - [hou.InvalidInput](InvalidInput.html)   - [hou.InvalidNodeType](InvalidNodeType.html)   - [hou.InvalidOutput](InvalidOutput.html)   - [hou.InvalidSize](InvalidSize.html)   - [hou.KeyframeValueNotSet](KeyframeValueNotSet.html)   - [hou.LicenseError](LicenseError.html)   - [hou.LoadWarning](LoadWarning.html)   - [hou.MatchDefinitionError](MatchDefinitionError.html)   - [hou.NameConflict](NameConflict.html)   - [hou.NodeError](NodeError.html)   - [hou.NodeWarning](NodeWarning.html)   - [hou.NotAvailable](NotAvailable.html)   - [hou.ObjectWasDeleted](ObjectWasDeleted.html)   - [hou.OperationFailed](OperationFailed.html)   - [hou.OperationInterrupted](OperationInterrupted.html)   - [hou.PermissionError](PermissionError.html)   - [hou.StateNotRegistered](StateNotRegistered.html)   - [hou.SystemExit](SystemExit.html)   - [hou.TypeConflict](TypeConflict.html) |

You can check if an exception instance is a Houdini-specific exception using `isinstance(ex, hou.Error)`.

You can catch all Houdini-specific exceptions in an `except` statement using `except hou.Error:`.

## Methods 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.GeometryPermissionError

_Kind: unknown_



[hou](index.html)

# hou.GeometryPermissionError class

Raised if you try to modify SOP geometry from outside of a Python SOP.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - - [Methods from [hou.Error](Error.html)](#methods-from-hou-error) |
| Inheritance | - [hou.Error](Error.html)  - **hou.GeometryPermissionError** |

## Overview 

- Outside of the cook process, you can create your own [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object and use methods and [node verbs](../../model/compile.html "You can mark a chain of compilable SOPs as a compiled block which can execute much faster in parallel.") to manipulate the geometry.
- When you get a `Geometry` object reference to the output of a geometry node (SOP), that reference is read-only (it represents the cached output of the node an so can’t be changed). You can read/inspect the geometry. To modify the geometry, you must make a writable copy first.
- If try to modify a `Geometry` object from SOPs outside of a Python SOP, Houdini will raise this error.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.HandleNotRegistered

_Kind: unknown_



[hou](index.html)

# hou.HandleNotRegistered class

Raised if you try to use a custom handle that is not registered with the system.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.HandleNotRegistered** |

See [Python handles](../python_handles.html "Viewer handles are custom handles for changing parameters interactively.") for more information.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.InitScriptFailed

_Kind: unknown_



[hou](index.html)

# hou.InitScriptFailed class

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.InitScriptFailed** |

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.InvalidGeometry

_Kind: unknown_



[hou](index.html)

# hou.InvalidGeometry class

Exception raised when you try to access a reference to SOP Geometry that has since failed to cook.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Tips and notes](#tips-and-notes) - - [Methods from [hou.Error](Error.html)](#methods-from-hou-error) |
| Inheritance | - [hou.Error](Error.html)  - [hou.OperationFailed](OperationFailed.html)  - **hou.InvalidGeometry** |

## Overview 

For example, you might take a reference to a geometry node’s output:

```
>>> mygeo = hou.node("/obj/geo1/sphere1").geometry()
```

If after you take the reference something changes which causes the node to recook, and the recook fails, the geometry referred to by `mygeo` is now invalid. Trying to access it will raise this exception.

```
>>> points = mygeo.points()
hou.InvalidGeometry: ...
```

## Tips and notes 

- If you call `.geometry()` on a node that’s currently in error, you will get `None` instead of an invalid [hou.Geometry](Geometry.html "A Geometry object contains the points and primitives that define a 3D geometric shape.  For example, each SOP node in Houdini generates a single Geometry object.") object.
- You can check if a `Geometry` object is valid before you use it with [hou.Geometry.isValid](Geometry.html#isValid).

  ```
  if mygeo.isValid():
      points = mygeo.points()
  ```
- A Geometry reference turning invalid might happen if you grab geometry in code “outside” the cooking mechanism. If your code runs *as part of* the cook (for example, in a Python SOP), a valid `Geometry` reference should stay valid for the duration of your script.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.InvalidInput

_Kind: unknown_



[hou](index.html)

# hou.InvalidInput class

Raised if you try to set a node’s input to something invalid.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.InvalidInput** |

The [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") API has various methods for wiring and un-wiring inputs and outputs in the network.
If you try to wire an object into a node input that is not a node or is not allowed to be wired to that input, Houdini will raise this exception.

Note that Houdini does allow certain wiring operations you might expect to fail (such as looping a node’s output back into its own input) but then immediately flags them as errors in the network editor.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.InvalidNodeType

_Kind: unknown_



[hou](index.html)

# hou.InvalidNodeType class

Raised if you try to call a method on a Node that doesn’t support it.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.InvalidNodeType** |

Even though subclassing generally makes it so methods only appear on objects that support them, there are node types that have optional features, or node types that might work differently from “normal” nodes (such as subnetworks and managers).

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.InvalidOutput

_Kind: unknown_



[hou](index.html)

# hou.InvalidOutput class

Raised if you try to set a node’s output to something invalid.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.InvalidOutput** |

The [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") API has various methods for wiring and un-wiring inputs and outputs in the network.
If you try to wire an object into a node output that is not a node or is not allowed to be wired to that output, Houdini will raise this exception.

Note that Houdini does allow certain wiring operations you might expect to fail (such as looping a node’s output back into its own output) but then immediately flags them as errors in the network editor.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.InvalidSize

_Kind: unknown_



[hou](index.html)

# hou.InvalidSize class

Raised when you pass a sequence of the wrong length to a function.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.InvalidSize** |

There are occasionally methods in the HOM API where you must pass a sequence of values of an exact length… such as one value for each point in a geometry. If the sequence you pass to the method is the wrong size, Houdini raises this exception.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.KeyframeValueNotSet

_Kind: unknown_



[hou](index.html)

# hou.KeyframeValueNotSet class

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.KeyframeValueNotSet** |

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.LicenseError

_Kind: unknown_



[hou](index.html)

# hou.LicenseError class

Raised when a licensing error occurs. For instance when trying to access a feature or component without the appropriate license.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - - [Methods from [hou.Error](Error.html)](#methods-from-hou-error) |
| Inheritance | - [hou.Error](Error.html)  - **hou.LicenseError** |

## Overview 

For example, MPM tools are only available to be created with a Houdini FX license. Attempting to create a node of that type using Houdini Core will raise this error:

```
>>> node = hou.node("/obj/geo1")
>>> newnode = node.createNode("mpmcollider")
Traceback (most recent call last):
...
hou.LicenseError: Not available in current session.
```

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.LoadWarning

_Kind: unknown_



[hou](index.html)

# hou.LoadWarning class

Exception class for when loading a hip file in Houdini generates warnings.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.LoadWarning** |

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.MatchDefinitionError

_Kind: unknown_



[hou](index.html)

# hou.MatchDefinitionError class

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.MatchDefinitionError** |

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.NameConflict

_Kind: unknown_



[hou](index.html)

# hou.NameConflict class

Exception raised when a name conflict is detected during an operation.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.NameConflict** |

Often, Houdini can resolve name conflicts automatically (for example, if you try to create a node named `sphere1` and a node with that name already exists, by default most API calls will create a node named `sphere2` instead). In cases where a naming conflict prevents an API call from working, and it can’t be automatically resolved (or automatic resolution is an option you have disabled in an argument), Houdini will raise this exception.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.NodeError

_Kind: unknown_



[hou](index.html)

# hou.NodeError class

Raise this exception in a Python node to signal that the node is in error.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Example](#example) - - [Methods from [hou.Error](Error.html)](#methods-from-hou-error) |
| Inheritance | - [hou.Error](Error.html)  - **hou.NodeError** |

## Overview 

This is different from other exceptions that are typically raised by the system when something goes wrong, such as invalid inputs to a method call. This is an exception you, the author of a Python SOP, or Python Object, or Python LOP, etc., raise in the node’s implementation script to set messages/warnings/errors on the node.

Errors, warnings, and messages are part of a node’s user interface. They show up in the network editor, parameter editor, and info window.

- Errors signal to the node’s user that the node has encountered an error. For example, invalid inputs or parameter values.
- Warnings signal that the node was able to cook, but there was a problem the user might want to check. For example, a missing texture.

See [Writing Python SOPs](../pythonsop.html) for more information.

Tip

To mark the node with a *warning* instead of an *error*, raise [hou.NodeWarning](NodeWarning.html "Raise this exception in a Python node to signal that the node has a warning.") instead.

## Example 

If you're writing a Python SOP, you might depend on information in an external file, specified by a parameter on the node:

```
thisnode = hou.pwd()
filepath = thisnode.parm("file").evalAsString()
content = hou.readFile(filepath)
# ...
```

If the file doesn’t exist, you should raise this exception to signal to Houdini that the node could not cook, and specify an error message to help the user correct the problem:

```
import os.path

thisnode = hou.pwd()
filepath = thisnode.parm("file").evalAsString()

if not os.path.exists(filepath):
    raise hou.NodeError("File {} does not exist".format(filepath))

content = hou.readFile()
# ...
```

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

|  |  |
| --- | --- |
| See also | - [hou.NodeWarning](NodeWarning.html) |

---

# hou.NodeWarning

_Kind: unknown_



[hou](index.html)

# hou.NodeWarning class

Raise this exception in a Python node to signal that the node has a warning.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Example](#example) - - [Methods from [hou.Error](Error.html)](#methods-from-hou-error) |
| Inheritance | - [hou.Error](Error.html)  - **hou.NodeWarning** |

## Overview 

This is different from other exceptions that are typically raised by the system when something goes wrong, such as invalid inputs to a method call. This is an exception you, the author of a Python SOP, or Python Object, or Python LOP, etc., raise in the node’s implementation script to set messages/warnings/errors on the node.

Errors, warnings, and messages are part of a node’s user interface. They show up in the network editor, parameter editor, and info window.

- Errors signal to the node’s user that the node has encountered an error. For example, invalid inputs or parameter values.
- Warnings signal that the node was able to cook, but there was a problem the user might want to check. For example, a missing texture.

See [Writing Python SOPs](../pythonsop.html) for more information.

Tip

To mark the node with an *error* instead of a *warning*, raise [hou.NodeError](NodeError.html "Raise this exception in a Python node to signal that the node is in error.") instead.

Note

Raise a warning exception at the *end* of the script, so the node script otherwise completes cooking.

## Example 

If you're writing a Python SOP, you might use the content of an external file (referenced in a parameter on the node), even though the node can work without the file:

```
import os.path

thisnode = hou.pwd()
filepath = thisnode.parm("file").evalAsString()
content = hou.readFile()
if content:
    # Use the file contents
    # ...

# Continue script operation
# ...

# At the end of the script, raise any warning that might have
# come up during the script
if not content:
    raise NodeWarning("The texture file is missing or empty")
```

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

|  |  |
| --- | --- |
| See also | - [hou.NodeWarning](NodeWarning.html) |

---

# hou.NotAvailable

_Kind: unknown_



[hou](index.html)

# hou.NotAvailable class

Raised when you try to call an API function/method that is not available.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.NotAvailable** |

A certain HOM function, class, or method may not be available due to Houdini running with a limited license.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.ObjectWasDeleted

_Kind: unknown_



[hou](index.html)

# hou.ObjectWasDeleted class

Raised when you try to access a reference to an object that has since been deleted.

|  |  |
| --- | --- |
| On this page | - [Overview](#overview) - [Tips and tricks](#tips-and-tricks) - - [Methods from [hou.Error](Error.html)](#methods-from-hou-error) |
| Inheritance | - [hou.Error](Error.html)  - **hou.ObjectWasDeleted** |

## Overview 

For example, you might take a reference to a node:

```
>>> node = hou.node("/obj/geo1/sphere1")
```

If that node is later deleted, and then you try to use your reference to the deleted node, Houdini will raise this error:

```
>>> path = node.path()
hou.ObjectWasDeleted: ...
```

## Tips and tricks 

- There is no way to check if a reference is still valid, other than to try an operation and catch this error.
- If you want to keep a long-ish term reference to a node, you might find it more convenient to instead keep a reference to the node’s unique integer ID for the node in this session ([hou.Node.sessionId](Node.html#sessionId)). Then, when you want to use the node again, call [hou.nodeBySessionId()](nodeBySessionId.html "Given a node’s session id, return a Node object.  Return None if the id
  does not correspond to a valid node (e.g. if the node was deleted).") with the ID. It will return a reference to the node, or `None` if the node has since been deleted.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.OperationFailed

_Kind: unknown_



[hou](index.html)

# hou.OperationFailed class

Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.OperationFailed**   - [hou.InvalidGeometry](InvalidGeometry.html) |

There are many ways for things to go wrong in Houdini. In general, types of errors only have a dedicated exception class if we anticipate a script author might need to detect that particular type of error in an exception handler, and take appropriate action.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.OperationInterrupted

_Kind: unknown_



[hou](index.html)

# hou.OperationInterrupted class

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.OperationInterrupted** |

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.PermissionError

_Kind: unknown_



[hou](index.html)

# hou.PermissionError class

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.PermissionError** |

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.StateNotRegistered

_Kind: unknown_



[hou](index.html)

# hou.StateNotRegistered class

Raised if you try to unregister a Python state that was never registered.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.StateNotRegistered** |

See [Python States](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for more information.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.SystemExit

_Kind: unknown_



[hou](index.html)

# hou.SystemExit class

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.SystemExit** |

Tip

Raising this exception yourself will have no effect. Call [hou.exit()](exit.html "Exits Houdini, returning the exit code to the operating system. If
suppress_save_prompt is false, this function asks the user if he/she
wants to save. If the user presses Cancel, the exit will be canceled
and the next statement will execute.") to tell Houdini to quit.

## Methods 

`code()` → `int`

The exit code Houdini will return to the OS when it exits.

The exit code Houdini will return to the OS when it exits.

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.TypeConflict

_Kind: unknown_



[hou](index.html)

# hou.TypeConflict class

Raised if a type conflict occurs during an operation. For instance, type conflicts may occur during the registration of a python state or python handle.

|  |  |
| --- | --- |
| Inheritance | - [hou.Error](Error.html)  - **hou.TypeConflict** |

See [Python States](../python_states.html "A viewer state controls how to interpret mouse movements, clicks, keys, and so on in the viewer.") for more information.

## 

## Methods from [hou.Error](Error.html) 

`description()` → `str`

Return a description of the class of exception. The description is
not related to the exception instance.

Return a description of the class of exception.

`exceptionTypeName()` → `str`

Return the name of the exception type. Instances of different
subclasses of hou.Error will return different names. Instances of the
base class will return `"Error"`.

You can also use `str(e.__class__)` to get the name of the subclass.

Return the name of the exception type.

`instanceMessage()` → `str`

Return a message specific to the exception instance.

Return a message specific to the exception instance.

---

# hou.assertTrue()

_Kind: unknown_



[hou](index.html)

# hou.assertTrue HOM function

Given a truthy condition, if the condition is False then raise an
AssertionError. If the condition is True, then do nothing.

`assertTrue(true_or_false_condition)` → `None`

If the condition is False then the function raises an `AssertionError` if the
environment variable `HOUDINI_ENABLE_HOM_ASSERTS` is set to 1.

```
def my_division(a, b):
    hou.assertTrue(b > 0)
    return a/b
```

---
