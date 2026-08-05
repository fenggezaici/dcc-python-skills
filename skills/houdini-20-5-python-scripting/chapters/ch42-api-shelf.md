# Shelf

# hou.Shelf

_Kind: unknown_



[hou](index.html)

# hou.Shelf class

Represents a tab of shelf tools.

|  |  |
| --- | --- |
| Inheritance | - [hou.ShelfElement](ShelfElement.html)  - **hou.Shelf** |

You can’t instantiate this object directly, call [hou.shelves.newShelf](shelves.html#newShelf) instead.

## Methods 

`destroy()`

Removes this shelf tab from Houdini and deletes it from the
shelf defintion file.

Removes this shelf tab from Houdini and deletes it from the
shelf defintion file.

`setTools(tools)`

Replaces the current contents of the shelf with the given list of
[hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects.

Replaces the current contents of the shelf with the given list of
hou.Tool objects.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Returns the tools on this shelf tab.

Returns the tools on this shelf tab.

## Methods from [hou.ShelfElement](ShelfElement.html) 

`setFilePath(file_path)`

Sets the path string for where this object’s definition is stored.

Sets the path string for where this object’s definition is stored.

`filePath()` → `str`

Returns the file that contains the definition of this object.

Returns the file that contains the definition of this object.

`fileLocation()` → `str`

Returns the file location description in a human readable format.
For example, it is a file path for disk files, and information about an HDA
if the element is stored in an HDA tool section.

Returns the file location description in a human readable format.

`setName(name)`

Sets this object’s internal name. This is how you refer to the object in
scripts.

The name has similar rules to naming Houdini nodes: it must not
start with a number, and can only contain letters, numbers, an underscores.

For example, if a Tool objects name is `foo`, you can get a reference
to it using:

```
footool = shelves.tool("foo")
```

Sets this object’s internal name.

`name()` → `str`

Returns the internal name of this object.

Multiple objects may have the same name (for example, two
different assets might both provide a `hammer` tool), but only one will
be active at a time in a Houdini session.

Returns the internal name of this object.

`setLabel(label)`

Sets the object’s human-readable label. This is what’s displayed in the
UI.

Sets the object’s human-readable label.

`label()` → `str`

Returns the object’s human-readable label.

Returns the object’s human-readable label.

`setReadOnly(on)`

```
# Get a reference to a tool
t = hou.shelves.tool("geometry_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)
```

# Get a reference to a tool
t = hou.shelves.tool("geometry\_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)

`isReadOnly()` → `bool`

Returns `True` if the element is read-only (can’t be edited).

Returns True if the element is read-only (can’t be edited).

---

# hou.ShelfDock

_Kind: unknown_



[hou](index.html)

# hou.ShelfDock class

Represents the shelf area at the top of the screen, within which
shelf sets and shelf tabs exist.

The shelf docking area on any given desktop has space for any number of shelf
sets, each of which may contain shelf tabs.

## Methods 

`iconsize()` → (`int`, `int`)

Returns the height and width, in pixels, of the icons in the shelf at the
current “Display Tools As” setting.

Returns the height and width, in pixels, of the icons in the shelf at the
current Display Tools As setting.

`shelfSets()` → tuple of [hou.ShelfSet](ShelfSet.html "Represents a collection of shelf tabs.")

Returns a list of the shelf sets in the current shelf dock.

Returns a list of the shelf sets in the current shelf dock.

`show(on)`

Show or hide the shelf dock by uncollapsing or collapsing its stow bar.

Show or hide the shelf dock by uncollapsing or collapsing its stow bar.

|  |  |
| --- | --- |
| See also | - [hou.Desktop](Desktop.html) |

---

# hou.ShelfElement

_Kind: unknown_



[hou](index.html)

# hou.ShelfElement class

Superclass of shelf tools, shelf tabs, and shelf sets.

|  |  |
| --- | --- |
| Inheritance | - **hou.ShelfElement**   - [hou.Shelf](Shelf.html)   - [hou.ShelfSet](ShelfSet.html)   - [hou.Tool](Tool.html) |

## Methods 

`setFilePath(file_path)`

Sets the path string for where this object’s definition is stored.

Sets the path string for where this object’s definition is stored.

`filePath()` → `str`

Returns the file that contains the definition of this object.

Returns the file that contains the definition of this object.

`fileLocation()` → `str`

Returns the file location description in a human readable format.
For example, it is a file path for disk files, and information about an HDA
if the element is stored in an HDA tool section.

Returns the file location description in a human readable format.

`setName(name)`

Sets this object’s internal name. This is how you refer to the object in
scripts.

The name has similar rules to naming Houdini nodes: it must not
start with a number, and can only contain letters, numbers, an underscores.

For example, if a Tool objects name is `foo`, you can get a reference
to it using:

```
footool = shelves.tool("foo")
```

Sets this object’s internal name.

`name()` → `str`

Returns the internal name of this object.

Multiple objects may have the same name (for example, two
different assets might both provide a `hammer` tool), but only one will
be active at a time in a Houdini session.

Returns the internal name of this object.

`setLabel(label)`

Sets the object’s human-readable label. This is what’s displayed in the
UI.

Sets the object’s human-readable label.

`label()` → `str`

Returns the object’s human-readable label.

Returns the object’s human-readable label.

`setReadOnly(on)`

```
# Get a reference to a tool
t = hou.shelves.tool("geometry_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)
```

# Get a reference to a tool
t = hou.shelves.tool("geometry\_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)

`isReadOnly()` → `bool`

Returns `True` if the element is read-only (can’t be edited).

Returns True if the element is read-only (can’t be edited).

---

# hou.ShelfSet

_Kind: unknown_



[hou](index.html)

# hou.ShelfSet class

Represents a collection of shelf tabs.

|  |  |
| --- | --- |
| Inheritance | - [hou.ShelfElement](ShelfElement.html)  - **hou.ShelfSet** |

You can’t instantiate this object directly, call [hou.shelves.newShelfSet](shelves.html#newShelfSet) instead.

## Methods 

`destroy()`

Removes this shelf set from Houdini and deletes it from the shelf
definition file.

Removes this shelf set from Houdini and deletes it from the shelf
definition file.

`setShelves(shelves)`

Replaces the current contents of the shelf with the given list of
[hou.Shelf](Shelf.html "Represents a tab of shelf tools.") objects.

Replaces the current contents of the shelf with the given list of
hou.Shelf objects.

`shelves()` → `tuple` of [hou.Shelf](Shelf.html "Represents a tab of shelf tools.")

Returns the shelf tabs in this shelf set.

Returns the shelf tabs in this shelf set.

## Methods from [hou.ShelfElement](ShelfElement.html) 

`setFilePath(file_path)`

Sets the path string for where this object’s definition is stored.

Sets the path string for where this object’s definition is stored.

`filePath()` → `str`

Returns the file that contains the definition of this object.

Returns the file that contains the definition of this object.

`fileLocation()` → `str`

Returns the file location description in a human readable format.
For example, it is a file path for disk files, and information about an HDA
if the element is stored in an HDA tool section.

Returns the file location description in a human readable format.

`setName(name)`

Sets this object’s internal name. This is how you refer to the object in
scripts.

The name has similar rules to naming Houdini nodes: it must not
start with a number, and can only contain letters, numbers, an underscores.

For example, if a Tool objects name is `foo`, you can get a reference
to it using:

```
footool = shelves.tool("foo")
```

Sets this object’s internal name.

`name()` → `str`

Returns the internal name of this object.

Multiple objects may have the same name (for example, two
different assets might both provide a `hammer` tool), but only one will
be active at a time in a Houdini session.

Returns the internal name of this object.

`setLabel(label)`

Sets the object’s human-readable label. This is what’s displayed in the
UI.

Sets the object’s human-readable label.

`label()` → `str`

Returns the object’s human-readable label.

Returns the object’s human-readable label.

`setReadOnly(on)`

```
# Get a reference to a tool
t = hou.shelves.tool("geometry_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)
```

# Get a reference to a tool
t = hou.shelves.tool("geometry\_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)

`isReadOnly()` → `bool`

Returns `True` if the element is read-only (can’t be edited).

Returns True if the element is read-only (can’t be edited).

---

# hou.Tool

_Kind: unknown_



[hou](index.html)

# hou.Tool class

Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.

|  |  |
| --- | --- |
| Inheritance | - [hou.ShelfElement](ShelfElement.html)  - **hou.Tool** |

You can’t instantiate this object directly, call [hou.shelves.newTool](shelves.html#newTool) instead.

## Methods 

## General 

`destroy()`

Deletes the tool from Houdini session and removes its definition
from the file it’s stored in.

Deletes the tool from Houdini session and removes its definition
from the file it’s stored in.

`setData(script='', language=hou.scriptLanguage.Python, icon='', help='', help_url='', network_categories=(), viewer_categories=(), cop_viewer_categories=(), network_op_type='', viewer_op_type='', locations=())`

Convenience method for setting multiple options at once, rather than
calling multiple `set` methods.
Sets various options on the tool based on optional keyword arguments you pass.

```
# Get a tool
t = shelves.tool("geometry_sphere")
# Set the tool's icon and help URL
t.setData(icon="SOP_sphere", help_url="tool:sphere")
```

Convenience method for setting multiple options at once, rather than
calling multiple set methods.

## Help and icon 

`setHelp(help)`

Sets the tool’s help text. Houdini will parse this as [wiki text](../../help/format.html)
and display it in the help viewer when the user requests help for this tool.
To have the help viewer go to a URL instead, use [setHelpURL](Tool.html#setHelpURL).

Sets the tool’s help text.

`help()` → `str`

Returns the tool’s help text.

Returns the tool’s help text.

`setHelpURL(help_url)`

Sets a URL the help viewer should go to when the user requests help for this tool.
If this is not empty, Hoduini will open this URL in the help viewer
instead of parsing and displaying the contents of `Tool.help()`.

Sets a URL the help viewer should go to when the user requests help for this tool.

`helpURL()` → `str`

Returns the URL pointing to this tool’s help.

Returns the URL pointing to this tool’s help.

`setIcon(icon)`

Sets a new icon string for the tool. The string can contain a file path or
URL pointing to an SVG file or an image file Houdini knows how to load.
You can use an `opdef:` path to refer to an icon file inside an asset.

Sets a new icon string for the tool.

`icon()` → `str`

Returns the tool’s icon string.

Returns the tool’s icon string.

`keywords()` → `Sequence[str]`

Returns the keywords associated with this tool. You can set the keywords for a tool using `setKeywords()`.
Currently the keywords are not used by Houdini, but may be useful for scripted user/studio tools.

Returns the keywords associated with this tool.

`setKeywords(keywords: Sequence[str])`

The argument is a list or tuple of strings representing the keywords for this tool.
Be careful not to pass a string because Python will interpret it as a list of single-character keywords.
Houdini makes no effort to avoid duplicate keywords.

These strings correspond to the **Keywords** field in the tool editing window.
Internally, the keywords are stored as a list of strings.
But if a user edits the **Keyword** field in the UI, Houdini splits the text at commas to get the keyword list.
This means you can get strange results if you use this method to store keywords that contain commas.
The commas will be preserved until the user edits the keywords in the UI,
then any commas within keywords will be re-interpreted as separators, and the list of keywords will change.

The argument is a list or tuple of strings representing the keywords for this tool.

## Script 

`setScript(script)`

Sets the text of the script to run when the user clicks the tool
in the shelf. See [how to write a tool script](../tool_script.html "How to write Python scripts for shelf/asset tools.")
for information on the global variables available to the script
and tips for common tasks.

Sets the text of the script to run when the user clicks the tool
in the shelf.

`script()` → `str`

Returns the text of the script that runs when the user clicks the tool.

Returns the text of the script that runs when the user clicks the tool.

`setLanguage(language)`

Sets a new language for the script, where ‹language› is a value from the
[hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") module (usually `hou.scriptLanguage.Python`).

```
t = shelves.tool("tool_1")
t.setLanguage(hou.scriptLanguage.Hscript)
t.setScript("message hello")
```

Note

We **highly** recommend writing scripts in Python rather than Hscript.

Sets a new language for the script, where language is a value from the
hou.scriptLanguage module (usually hou.scriptLanguage.Python).

`language()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Returns a value representing the language in which the tool script is written.

```
>>> t = shelves.tool("geometry_sphere")
>>> t.language() == hou.scriptLanguage.Python
True
```

Returns a value representing the language in which the tool script is written.

## Categorization 

`setToolLocations(locations)`

Sets the description of the places that the tool should show up in the UI.
Eg, a tool could be configured to be included in the network pane’s TAB menu
but not in the viewport pane’s TAB menu.

Sets the description of the places that the tool should show up in the UI.

`setToolMenuCategories(pane_type, categories)`

Set the tool categories. The categories are used to further control the
visibility of the tool. For example, some tools specify “Mantra” or
“RenderMan” as keywords, and they show up in the TAB menu only if the
specified renderer is configured as active in the preferences pane.

Set the tool categories.

`setToolMenuOpType(pane_type, op_type)`

Sets the operator type to be associated with the tool. The tool will
show up in the TAB menu only if the operator can be created. For example,
some operator types are scoped only to a particular parent, thus the
tool that creates nodes of this type makes sense only inside that parent.

Sets the operator type to be associated with the tool.

`toolMenuCategories(pane_type)` → tuple of [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Returns the categories specified for the tool.

Returns the categories specified for the tool.

`toolMenuLocations()` → tuple of `str`

Returns the submenus of the TAB menu in which the tool is included.

Returns the submenus of the TAB menu in which the tool is included.

`toolMenuOpType(pane_type)` → `str`

Returns the operator type associated with this tool.

Returns the operator type associated with this tool.

## Methods from [hou.ShelfElement](ShelfElement.html) 

`setFilePath(file_path)`

Sets the path string for where this object’s definition is stored.

Sets the path string for where this object’s definition is stored.

`filePath()` → `str`

Returns the file that contains the definition of this object.

Returns the file that contains the definition of this object.

`fileLocation()` → `str`

Returns the file location description in a human readable format.
For example, it is a file path for disk files, and information about an HDA
if the element is stored in an HDA tool section.

Returns the file location description in a human readable format.

`setName(name)`

Sets this object’s internal name. This is how you refer to the object in
scripts.

The name has similar rules to naming Houdini nodes: it must not
start with a number, and can only contain letters, numbers, an underscores.

For example, if a Tool objects name is `foo`, you can get a reference
to it using:

```
footool = shelves.tool("foo")
```

Sets this object’s internal name.

`name()` → `str`

Returns the internal name of this object.

Multiple objects may have the same name (for example, two
different assets might both provide a `hammer` tool), but only one will
be active at a time in a Houdini session.

Returns the internal name of this object.

`setLabel(label)`

Sets the object’s human-readable label. This is what’s displayed in the
UI.

Sets the object’s human-readable label.

`label()` → `str`

Returns the object’s human-readable label.

Returns the object’s human-readable label.

`setReadOnly(on)`

```
# Get a reference to a tool
t = hou.shelves.tool("geometry_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)
```

# Get a reference to a tool
t = hou.shelves.tool("geometry\_sphere")
# Prevent the tool from being modified
t.setReadOnly(True)
# Allow the tool to be modified
t.setReadOnly(False)

`isReadOnly()` → `bool`

Returns `True` if the element is read-only (can’t be edited).

Returns True if the element is read-only (can’t be edited).

---

# hou.shelves

_Kind: unknown_



[hou](index.html)

# hou.shelves module

Contains functions for working with shelf tabs and shelf tools.

## Functions 

`defaultFilePath()` → `str`

This method is not yet documented.

`newShelf(file_path=None, name=None, label=None)` → [hou.Shelf](Shelf.html "Represents a tab of shelf tools.")

Returns a new [hou.Shelf](Shelf.html "Represents a tab of shelf tools.") object using the provided options.
You must use this function to create new shelf tabs, you can’t
instantiate the `Shelf` class directly.

Returns a new hou.Shelf object using the provided options.

`newShelfSet(file_path=None, name=None, label=None)` → [hou.ShelfSet](ShelfSet.html "Represents a collection of shelf tabs.")

Returns a new [hou.ShelfSet](ShelfSet.html "Represents a collection of shelf tabs.") object using the provided options.
You must use this function to create new shelf sets, you can’t
instantiate the `ShelfSet` class directly.

Returns a new hou.ShelfSet object using the provided options.

`newTool(file_path=None, name=None, label=None, script=None, language=hou.scriptLanguage.Python, icon=None, help=None, help_url=None, network_categories=(), viewer_categories=(), cop_viewer_categories=(), network_op_type=None, viewer_op_type=None, locations=(), hda_definition=None)` → [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Returns a new [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") object using the provided options.
You must use this function to create new shelf tabs, you can’t
instantiate the `Tool` class directly.

Returns a new hou.Tool object using the provided options.

`loadFile(file_path)`

Reads a shelf file and adds any shelves and tools defined in that file
to Houdini.

Reads a shelf file and adds any shelves and tools defined in that file
to Houdini.

`reloadShelfFiles()`

Reloading the shelf files found in the search path and update the
shelf UI with any changed information.

Reloading the shelf files found in the search path and update the
shelf UI with any changed information.

`runningTool()` → [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") or `None`

This method is not yet documented.

`shelfSets()` → `dict` of `str` to [hou.ShelfSet](ShelfSet.html "Represents a collection of shelf tabs.")

Returns a dictionary mapping the internal name of every known shelf
tab to a corresponding [hou.Shelf](Shelf.html "Represents a tab of shelf tools.") object.

Returns a dictionary mapping the internal name of every known shelf
tab to a corresponding hou.Shelf object.

`shelves()` → `dict` of `str` to [hou.Shelf](Shelf.html "Represents a tab of shelf tools.")

Returns a dictionary mapping the internal name of every known shelf
tab to a corresponding [hou.Shelf](Shelf.html "Represents a tab of shelf tools.") object.

Returns a dictionary mapping the internal name of every known shelf
tab to a corresponding hou.Shelf object.

`tools()` → `dict` of `str` to [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Returns a dictionary mapping the internal name of every known tool to
a corresponding [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") object.

Note

If you only want to get a single tool by its internal name,
use the [tool](shelves.html#tool) function. Using `shelves.tool(name)` is
*much* faster that constructing this dictionary and then
pulling a single tool out of it.

Returns a dictionary mapping the internal name of every known tool to
a corresponding hou.Tool object.

`tool(tool_name)` → [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") or `None`

Gets a reference to a [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") by its internal name.

```
>>> hou.shelves.tool("geometry_sphere")
<hou.Tool 'geometry_sphere'>
```

Gets a reference to a hou.Tool by its internal name.

`beginChangeBlock()`

Prevents Houdini from automatically rewriting shelf information files until
[endChangeBlock](shelves.html#endChangeBlock) is called.

Normally, many shelf editing functions and methods cause Houdini to rewrite
the shelf definition files with the new information. If you're changing
a lot of shelves/tools at once, it could be quite slow as each individual
change is written separately.

To speed up “batch” changes, call `beginChangeBlock()` first, then perform
the edits, then call `endChangeBlock()`. This delays rewriting the shelf
files until the end when all changes are written at once.

Warning

Always use Python exception handling to ensure the change block is
closed. Otherwise, subsequent edits in the entire Houdini session
will not be saved to file, if an exception is thrown in the middle
of the change block.

```
# Change the icon of every tool to MISC_angry_fruit_salad.
# DON'T ACTUALLY DO THIS!

# First, turn off writing changes
hou.shelves.beginChangeBlock()
try:
    for shelf in hou.shelves.shelves().values():
        for tool in shelf.tools():
            tool.setIcon("MISC/angry_fruit_salad")
finally:
    # Finish the change block and write all the changes to disk
    hou.shelves.endChangeBlock()
```

Each call to `beginChangeBlock` must have a matching call to `endChangeBlock`
or Houdini will never actually write your changes to disk.

Prevents Houdini from automatically rewriting shelf information files until
endChangeBlock is called.

`endChangeBlock()`

See [beginChangeBlock](shelves.html#beginChangeBlock) above.

See beginChangeBlock above.

---
