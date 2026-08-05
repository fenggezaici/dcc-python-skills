# Digital assets

# hou.HDADefinition

_Kind: unknown_



[hou](index.html)

# hou.HDADefinition class

Represents the definition of a houdini digital asset (HDA).

A digital asset definition defines a node type and exists inside an hda file.
The node type is implemented in terms of other nodes wired together inside
a subnet. These nodes inside the subnet are called the definition’s contents.

An hda file contains one or more digital asset definitions, and installing an
hda file installs all the definitions in the file. When a digital asset
definition is installed, the node type it defines is added to Houdini. Note
that you can access an HDADefinition without installing it.

A digital asset’s algorithm is determined by the nodes inside it. To edit
those nodes you create an instance of the digital asset, unlock it, modify the
contents, and save the definition. New digital asset instances are normally
locked, meaning that they are read-only, and they automatically update when the
asset’s definition changes. An unlocked instance is editable, does not update
when the definition changes, and you can save its contents to change the
definition.

To unlock a node, select **Allow Editing of Contents** or call
[hou.OpNode.allowEditingOfContents](OpNode.html#allowEditingOfContents). To save the contents of an unlocked
node to the definition, select **Save Operator Type** or call
[hou.HDADefinition.updateFromNode](HDADefinition.html#updateFromNode). To revert an unlocked instance back to
the last saved definition and change it back into a locked instance, select
**Match Current Definition** or call [hou.OpNode.matchCurrentDefinition](OpNode.html#matchCurrentDefinition).

See also [hou.hda](hda.html "Module containing functions related to Houdini Digital Assets.") and [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).").

## Methods 

## Type 

`nodeType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.")

Return the node type defined by this digital asset. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the digital asset is not installed.

Return the node type defined by this digital asset.

`nodeTypeCategory()` → [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")

Return the node type category (e.g. Objects, SOPs, DOPs, etc.) for the
node type defined by this digital asset. See [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).")
for more information.

It is safe to call this method if the digital asset is not installed. If
the digital asset is installed, this method is equivalent to
`self.nodeType().category()`.

Return the node type category (e.g.

`nodeTypeName()` → `str`

Return the name of the node type defined by this digital asset. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the digital asset is not installed.

If the digital asset is installed, this method is a shortcut for
`self.nodeType().name()`.

Return the name of the node type defined by this digital asset.

## Library file 

`libraryFilePath()` → `str`

Return the path to the hda file containing the digital asset’s definition.

Note that it is possible to save an asset with a hip file, without storing
it in an hda file. In this case, this method returns `"Embedded"`.

Return the path to the hda file containing the digital asset’s definition.

`isInstalled()` → `bool`

Return whether this definition is installed in Houdini.

It is possible to access HDADefinition objects in hda files that are not
installed with [hou.hda.definitionsInFile](hda.html#definitionsInFile).

See also [hou.hda.installFile](hda.html#installFile).

Return whether this definition is installed in Houdini.

## Updating and saving 

`enableCreateBackups(create_backups)`

Sets whether or not backup files should be created each time the HDA is
modified, e.g. if a section is added or removed, if the icon is changed, etc.

Sets whether or not backup files should be created each time the HDA is
modified, e.g.

`isCreateBackupsEnabled()` → `bool`

Returns `true` if the HDA Definition creates backup files on disk when
modified.

Returns true if the HDA Definition creates backup files on disk when
modified.

`updateFromNode(node)`

Update and save the definition to match the contents of a given unlocked
instance of the asset. Calling this method is the same as selecting
**Save Operator Type** on the node’s menu.

```
def saveUnlockedNodes():
    '''Look through all the nodes in the file for unlocked digital asset
       instances and save and lock them.'''
    for node in hou.node("/").allSubChildren():
        if node.type().definition() is None or node.matchesCurrentDefinition():
            continue

        node.type().definition().updateFromNode(node)
        node.matchCurrentDefinition()
```

Update and save the definition to match the contents of a given unlocked
instance of the asset.

`save(file_name, template_node=None, options=None, black_box=False, create_backup=True)`

Save the definition into an hda file.

file\_name

Where to save the definition. To save to the current hda file, use
the return value from [hou.HDADefinition.libraryFilePath](HDADefinition.html#libraryFilePath).

template\_node

Either `None` or a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object containing an unlocked instance
of the digital asset that defines the definition’s new contents.
If `None`, this method does not update the definition’s contents.

options

Either `None` or a [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).") object that specifies extra
behaviors of the definition. If template\_node is not `None`, the
compressContents, lockContents, saveSpareParms, and
makeInitialParmsDefaults values of the [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).") object
are used. Otherwise, only the compressContents value is used.

black\_box

If True, then the asset is saved as a “black box” asset that cannot be
unlocked or edited. This parameter only applies if the `template_node`
parameter is not `None`. The contents of the template node are compiled
and saved into the black box asset.

create\_backup

Create a backup before modifying existing hda files.

See also [hou.HDADefinition.updateFromNode](HDADefinition.html#updateFromNode) for a way to save an
unlocked node’s definition to the current hda file. See also
[hou.HDADefinition.copyToHDAFile](HDADefinition.html#copyToHDAFile).

Save the definition into an hda file.

`copyToHDAFile(file_name, new_name=None, new_menu_name=None)`

Copy this definition into an hda file.

file\_name

The hda file where the definition will be saved. If the file does
not already exist, it will be created. If it already contains
a definition for this node type, it will be overwritten.

new\_name

The new name of the node type. If None, the definition will be
saved as the existing node type name. See also
[hou.NodeType.name](NodeType.html#name).

new\_menu\_name

The new description of the node type that appears in the tab menu.
If None, Houdini will use the existing description. Note that the
node type name must be unique within the hda file, so saving the
definition with a new description to an hda file containing a
definition with the old node name will still overwrite the existing
definition. See also [hou.NodeType.description](NodeType.html#description).

Copy this definition into an hda file.

## Metadata 

`version()` → `str`

Return the user-defined version string. By default, the version is
an empty string. It is up to you how you use this version information;
it is passed to the [Sync Node Version](../../ref/windows/optype.html#events)
event handler script for performing parameter upgrades.

Return the user-defined version string.

`setVersion(version)`

Set the user-defined version string. See [hou.HDADefinition.version](HDADefinition.html#version)
for more information.

Set the user-defined version string.

`comment()` → `str`

Return the user-defined comment string. It is up to you how you use
the comment; it is not used by Houdini.

Return the user-defined comment string.

`setComment(comment)`

Set the user-defined comment. See [hou.HDADefinition.comment](HDADefinition.html#comment)
for more information.

Set the user-defined comment.

`description()` → `str`

Return the description for this definition’s node type. Houdini uses this
description for user interface elements such as the TAB menu.
This description is also called the operator label in Houdini.

See also [hou.NodeType.description](NodeType.html#description).

Return the description for this definition’s node type.

`setDescription(description)`

Set the description for this definition’s node type. Houdini uses this
description for user interface elements such as the TAB menu.
This description is also called the operator label in Houdini.

See also [hou.HDADefinition.description](HDADefinition.html#description) and
[hou.NodeType.description](NodeType.html#description).

Set the description for this definition’s node type.

`icon()` → `str`

Return the name or path of the icon for this definition’s node type.
Note that Houdini uses its search path to locate icons, so you do not need
to pass in a full path.

See also [hou.NodeType.icon](NodeType.html#icon).

Return the name or path of the icon for this definition’s node type.

`setIcon(icon)`

Set the icon for this definition’s node type. See
[hou.HDADefinition.icon](HDADefinition.html#icon) for more information.

Set the icon for this definition’s node type.

`modificationTime()` → int

Return the time when the definition was last modified. This time is
returned as a POSIX timestamp, such as is returned by `time.time()`.

```
>>> import time
>>> time.ctime(hou.nodeType(hou.objNodeTypeCategory(), "toon_character").
...     definition().modificationTime())
'Thu Nov  6 18:22:38 2008'
```

Return the time when the definition was last modified.

`setModificationTime(time=-1)`

Set the modification time for the definition to the given POSIX timestamp.
If the time parameter is negative, uses the current time.

See also [hou.HDADefinition.modificationTime](HDADefinition.html#modificationTime).

Set the modification time for the definition to the given POSIX timestamp.

`isCurrent()` → `bool`

Return whether this definition is the one currently in use by Houdini.

This example shows how you can access other definitions for the same node
type:

```
def otherDefinitions(definition):
    '''Given an HDADefinition object, return the other loaded definitions
       for the same node type.'''
    # Look through all the loaded hda files for definitions providing
    # the same node type.
    result = []
    for hda_file in hou.hda.loadedFiles():
        # Skip the hda file containing the definition that was passed in.
        if hda_file == definition.libraryFilePath():
            continue

        for other_definition in hou.hda.definitionsInFile(hda_file):
            if other_definition.nodeType() == definition.nodeType():
                result.append(other_definition)
    return result
```

```
# Print the paths to hda files providing other definitions for a digital asset instance.
>>> for other_definition in otherDefinitions(hou.node("/obj/my_hda1").type().definition()):
...     print other_definition.libraryFilePath()
/path/to/file1.hda
/path/to/file2.hda
```

Return whether this definition is the one currently in use by Houdini.

`isPreferred()` → `bool`

Return whether this definition is preferred.

After loading hda files, Houdini uses a set of rules to resolve conflicts
when it encounters multiple definitions for the same node type (e.g.
preferring the most recent hda file, preferring definitions embedded in the
hip file, etc.). When these rules do not use the definition you want, you
can override them by explicitly marking a definition as preferred. Houdini
saves this list of preferred definitions with the hip file. Marking a
definition as not preferred will remove it from this list, and the normal
rules will apply again.

Return whether this definition is preferred.

`setIsPreferred(preferred)`

Set whether this definition is preferred. See
[hou.HDADefinition.isPreferred](HDADefinition.html#isPreferred) for more information.

Set whether this definition is preferred.

`embeddedHelp()` → `str`

Return the help text embedded in the digital asset. Return an empty string
if no embedded help exists.

Embedded help typically comes from the **Help** tab of the operator
type properties window, but it may also come from a dialog script.

Return the help text embedded in the digital asset.

`userInfo()` → `str`

Return a string containing user specified information about the
asset definition.

Return a string containing user specified information about the
asset definition.

`setUserInfo(extra_info)`

Set user information about the asset definition. This info isn’t
used by Houdini so it can contain any text.

Set user information about the asset definition.

`options()` → [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).")

Return a [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).") object for the options stored in this
digital asset. See [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).") for more information.

Return a hou.HDAOptions object for the options stored in this
digital asset.

`setOptions(options)`

Set this digital asset definition’s options to the data in a
[hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).") object. See [hou.HDAOptions](HDAOptions.html "Stores miscellaneous options about a houdini digital asset (HDA).") for more
information.

Set this digital asset definition’s options to the data in a
hou.HDAOptions object.

`extraInfo()` → `str`

Return a string storing extra information about the asset definition that
isn’t stored elsewhere, like the representative node, guide geometry,
whether default parameters are hidden, etc.

See also [hou.HDADefinition.representativeNodePath](HDADefinition.html#representativeNodePath) and
[hou.HDADefinition.hideDefaultParameters](HDADefinition.html#hideDefaultParameters) to more easily retrieve
some portions of the extra info.

Return a string storing extra information about the asset definition that
isn’t stored elsewhere, like the representative node, guide geometry,
whether default parameters are hidden, etc.

`setExtraInfo(extra_info)`

Set extra information about the asset definition that isn’t stored
elsewhere, like the representative node, guide geometry, etc. This string
is encoded in a specific format, so it is recommended that you only
call this method with values returned from
[hou.HDADefinition.extraInfo](HDADefinition.html#extraInfo).

Set extra information about the asset definition that isn’t stored
elsewhere, like the representative node, guide geometry, etc.

`extraInfoValue(key)` → `str`

Return a string with the extra information item stored under known key `key`.

See also [hou.HDADefinition.extraInfo](HDADefinition.html#extraInfo).

Return a string with the extra information item stored under known key key.

`representativeNodePath()` → `str`

Return the contents of the **Representative Node** field on the **Basic**
tab of the **Type Properties** dialog.

For object-level digital assets that contain other object nodes, it is
possible to make Houdini treat your digital asset like a camera or light
by choosing a node inside the asset to represent it. For example, if
you choose a camera inside the asset as the representative node, instances
of the digital asset will appear in the viewport’s list of camera objects.

Note that this value is also stored in the string returned by
[hou.HDADefinition.extraInfo](HDADefinition.html#extraInfo).

Return the contents of the Representative Node field on the Basic
tab of the Type Properties dialog.

## Deletion 

`destroy()`

Uninstall this definition and *delete it from the hda file*. Any node
instances of this asset will warn that they are using an incomplete
asset definition.

See also [hou.hda.uninstallFile](hda.html#uninstallFile).

Uninstall this definition and delete it from the hda file.

## Embedded files 

`sections()` → `dict` of `str` to [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.")

Return a dictionary mapping section names to [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.") objects.
See [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.") for more information on sections.

Return a dictionary mapping section names to hou.HDASection objects.

`hasSection(name)` → `bool`

Return True if the HDA definition contains a section with the specified
name and False otherwise.

See [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.") for more information on sections.

Return True if the HDA definition contains a section with the specified
name and False otherwise.

`addSection(name, contents="", compression_type=hou.compressionType.NoCompression)` → [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.")

Create a new section with the specified contents. If a section already
exists with this name, changes the existing contents to the new contents.
Note that the contents may contain binary data. Also note that section
names may contain '/'.

You can optionally specify a compression type, [hou.compressionType](compressionType.html "Enumeration of compression types."),
to compress the contents. Note that you must specify the same compression
type when reading the contents back to decompress them.

For Python 3, the contents can be either a `str` object for plain text
data or a `bytes` object for binary data.

See [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.") for more information on sections. To remove
a section, use [hou.HDASection.destroy](HDASection.html#destroy).

Sections can have associated properties stored in the [hou.HDADefinition.extraFileOptions](HDADefinition.html#extraFileOptions).

```
def addSectionFromFile(hda_definition, section_name, file_name):
    '''Add a section whose contents come from a file.  If the section
       already exists, replace its contents.'''
    section_file = open(file_name, "r")
    hda_definition.addSection(section_name, section_file.read())
    section_file.close()
```

Create a new section with the specified contents.

`removeSection(name)`

Remove an existing section. Only remove sections that you explicitly
added. Do not remove the special sections that Houdini uses to store the
contents of the digital asset definition, or Houdini will generate errors
or strange side effects.

See [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.") for more information on sections. Note that
[hou.HDASection.destroy](HDASection.html#destroy) will also remove a section.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no such section exists in the
definition.

Remove an existing section.

`extraFileOptions()` → `dict` of `str` to `bool`, `int`, `float`, `str`

Return a dictionary containing the extra options attached to sections
in the asset’s definition. For example, event handler scripts such as
OnCreated are stored as sections inside the asset, and extra metadata
in this dictionary determines whether Houdini runs these scripts as
Python as as Hscript.

These is one dictionary for the entire asset, and keys in this dictionary
are usually of the form section\_name/option\_name. For example, if the
OnCreated section is marked as containing Python code, this dictionary will
contain “OnCreated/IsPython” set to True.

Note that the contents of this dictionary are saved in the ExtraFileOptions
section and are encoded in a binary format.

See also [hou.HDADefinition.setExtraFileOption](HDADefinition.html#setExtraFileOption) and
[hou.HDADefinition.removeExtraFileOption](HDADefinition.html#removeExtraFileOption).

Return a dictionary containing the extra options attached to sections
in the asset’s definition.

`setExtraFileOption(name, value, type_hint = hou.fieldType::NoSuchField)`

Set an entry in the dictionary of extra file options. See
[hou.HDADefinition.extraFileOptions](HDADefinition.html#extraFileOptions) for more information.

name

The name of the option to set.

value

An integer, float, string, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."),
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), [hou.Quaternion](Quaternion.html "A representation of a 3D rotation (or orientation).  You can smoothly
interpolate between two rotation values by interpolating between two
quaternions."), [hou.Matrix3](Matrix3.html "A 3×3 matrix of floating point values."),
[hou.matrix4](matrix4.html), or sequence of numbers.

type\_hint

Used to determine the exact [hou.fieldType](fieldType.html "Enumeration of field types.") desired when the
specified value type is not enough to unambiguously determine it.

The following example function marks an section, such as OnCreated, as
containing Python code:

```
def markSectionAsPython(definition, section_name):
    definition.setExtraFileOption(section_name + "/IsPython", True)
```

Set an entry in the dictionary of extra file options.

`removeExtraFileOption(name)`

Remove an entry in the dictionary of extra file options. See
[hou.HDADefinition.extraFileOptions](HDADefinition.html#extraFileOptions) for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is no entry in the dictionary
with this name.

Remove an entry in the dictionary of extra file options.

`uncompressedContents()` → `str`

Return a string containing the data of the uncompressed `Contents` section.

The `Contents` section consists of data in the CPIO format representing the
child nodes used to create a node instance of the HDA.

Prefer [hou.HDADefinition.binaryUncompressedContents](HDADefinition.html#binaryUncompressedContents) to this as the
`Contents` can contain packets of binary data.

See also [hou.HDADefinition.parsedContents](HDADefinition.html#parsedContents).

Return a string containing the data of the uncompressed Contents section.

`binaryUncompressedContents()` → `str`

Return a `bytes` object containing the data of the uncompressed `Contents`
section.

The `Contents` section consists of data in the CPIO format representing the
child nodes used to create a node instance of the HDA.

Prefer this to [hou.HDADefinition.uncompressedContents](HDADefinition.html#uncompressedContents) as the
`Contents` can contain packets of binary data.

See also [hou.HDADefinition.parsedContents](HDADefinition.html#parsedContents).

Return a bytes object containing the data of the uncompressed Contents
section.

`parsedContents()` → `tuple` of `(str, str)`

Return a list of (name, value) pairs of the parsed from the `Contents` section.

The `Contents` section consists of the child nodes used to create a node
instance of the HDA.

See also [hou.HDADefinition.uncompressedContents](HDADefinition.html#uncompressedContents).

Return a list of (name, value) pairs of the parsed from the Contents section.

## Inputs and outputs 

`minNumInputs()` → `int`

Return the minimum number of connected inputs that node instances of this
digital asset can have. If these inputs are not connected, the node will
generate an error.

See also [hou.NodeType.minNumInputs](NodeType.html#minNumInputs).

Return the minimum number of connected inputs that node instances of this
digital asset can have.

`setMinNumInputs(min_num_inputs)`

Set the minimum number of connected inputs that node instances of this
digital asset must have. `min_num_inputs` must be between 0 and 4,
inclusive. If a node does not have the minimum number of inputs, it will
generate an error.

Set the minimum number of connected inputs that node instances of this
digital asset must have.

`maxNumInputs()` → `int`

Return the maximum number of inputs that node instances of this digital
asset can have. Return a number greater than 4 if this node type can
accept an unlimited number of inputs.

See also [hou.NodeType.maxNumInputs](NodeType.html#maxNumInputs).

Return the maximum number of inputs that node instances of this digital
asset can have.

`setMaxNumInputs(max_num_inputs)`

Set the maximum number of inputs that node instances of this digital
asset may have. This number must be greater than or equal to the minimum
number of inputs. If it is 5 or greater, Houdini will use a merge
SOP-style input connector that allows an unlimited number of inputs.
Otherwise, the node will have between 0 and 4 input connectors, each of
which may or may not be connected, that correspond to the subnet indirect
inputs inside the digital asset.

See [hou.Node.inputConnectors](Node.html#inputConnectors) and [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.")
for more information on input connectors and subnet indirect inputs.

Set the maximum number of inputs that node instances of this digital
asset may have.

`maxNumOutputs()` → `int`

Return the maximum number of outputs that node instances of this digital
asset can have.

See also [hou.NodeType.maxNumOutputs](NodeType.html#maxNumOutputs).

Return the maximum number of outputs that node instances of this digital
asset can have.

`setMaxNumOutputs(max_num_outputs)`

Set the maximum number of outputs that node instances of this digital
asset may have.

Set the maximum number of outputs that node instances of this digital
asset may have.

## Parameters 

`hideDefaultParameters()` → `bool`

Return whether the parameters that are common to nodes types in this node
type category are hidden or not. For example, nearly all objects have
common translation, rotation, scale, etc. parameters, and object level
digital assets have these parameters by default. If hidden, though,
these parameters are still there but are not displayed to the user.

Note that this value is also stored in the string returned by
[hou.HDADefinition.extraInfo](HDADefinition.html#extraInfo).

Return whether the parameters that are common to nodes types in this node
type category are hidden or not.

`parmTemplateGroup()` → [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.")

Return the group of parm templates corresponding to this asset definition’s
parameter interface.

You can edit the parameter layout for this asset by getting the current
parameter group, modifying it, and calling
[setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup) with it.

See [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") for more information.

Return the group of parm templates corresponding to this asset definition’s
parameter interface.

`setParmTemplateGroup(parm_template_group, rename_conflicting_parms=False, create_backup=True)`

Change the parameters for this digital asset.

`parm_template_group`:
A [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") object containing the new parameter
layout.

`rename_conflicting_parms`

If `True`, parameters in the group with the same parm tuple names will
be automatically renamed. If `False` and there are parms with the same
name, this method raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

`create_backup`

Create a backup before saving the definition the its hda file.

This method is preferred over the other parameter-related methods in this
class ([addParmTuple](HDADefinition.html#addParmTuple),
[removeParmTuple](HDADefinition.html#removeParmTuple),
[replaceParmTuple](HDADefinition.html#replaceParmTuple),
[addParmFolder](HDADefinition.html#addParmFolder),
[removeParmFolder](HDADefinition.html#removeParmFolder)) because it lets
you more easily make manipulate parameters. It is also faster when making
many parameter changes because the other methods resave the hda file after
each change.

See [hou.OpNode.setParmTemplateGroup](OpNode.html#setParmTemplateGroup) to change the parameter interface
of an individual node.

Change the parameters for this digital asset.

`addParmFolder(folder_name, in_folder=(), parm_name=None, create_missing_folders=False)`

Adds a folder to this node type’s parameters.

folder\_name

The name of the folder that is displayed in the parameter dialog.

in\_folder

A sequence of folder name strings to indicate where the folder should
go. If this sequence is empty, the folder will go in top level set
of folders. It it is, for example, `("Transform",)`, the folder is
added inside the Transform folder. If it is `("Transform", "Options")`,
it will go inside the Options folder inside the Transform folder.

parm\_name

The name of the underlying parameter tuple corresponding to the set of
folders. For example, the folders in a set might be named Transform,
Subnet, and Controls, and these correspond to one parameter tuple
named, say, `'stdswitcher0'`. The value of the parameter in this tuple
is the index of the folder that is open.

If this is the first folder to go in the set, `parm_name` is used as the
parameter name. Otherwise, it is ignored and Houdini uses the
parameter name of the first folder in the set.

If this is the first folder in the set and parm\_name is None, it will
default to `'folder0'`. If parm\_name is already in use, Houdini
automatically generates a unique name.

create\_missing\_folders

Whether Houdini should create folders specified in `in_folder` that
do not already exist. If this parameter is True, you can use this
method to add nested folders in one call.

Note that you can add folders by passing a [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")
to the `addSpareParmTuple` method, so this method is deprecated. Note
also that `addSpareParmTuple` is deprecated in favor of
`setParmTemplateGroup`.

See also the `removeParmFolder` and `addParmTuple` methods.

This method is deprecated in favor of `setParmTemplateGroup`.

Adds a folder to this node type’s parameters.

`removeParmFolder(folder)`

Remove an empty folder from this node type’s parameters.

folder

A *sequence of folder names*. For example, to remove the Output
folder, pass in `("Output",)` and not `"Output"`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the folder does not exist or it is not
empty. Use [hou.HDADefinition.removeParmTuple](HDADefinition.html#removeParmTuple) to remove all the
parameters inside the folder before calling this method.

See also `addParmFolder`, [hou.ParmTemplateGroup.remove](ParmTemplateGroup.html#remove), and
[hou.ParmTemplateGroup.findFolder](ParmTemplateGroup.html#findFolder).

This method is deprecated in favor of
[hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).

Remove an empty folder from this node type’s parameters.

`addParmTuple(parm_template, in_folder=(), create_missing_folders=False)`

Add a parameter tuple to this node type’s parameters. Houdini places the
new parameter at the bottom of the parameters in a particular folder.

parm\_template

An instance of a [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") subclass that describes the
parameter.

in\_folder

A sequence of folder name strings to tell Houdini which folder to
put the parameter in. If this sequence is empty, the parameter will go
in top level set of folders. It it is, for example, `("Transform",)`,
the parameter is added inside the Transform folder. If it is
`("Transform", "Options")`, it will go inside the Options folder inside
the Transform folder.

create\_missing\_folders

Whether Houdini should create folders specified in `in_folder` that
do not already exist. If this parameter is True, you can create
folders without having to call [hou.HDADefinition.addParmFolder](HDADefinition.html#addParmFolder).

Note that this method can add a single folder by passing a
[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") for `parm_template`.

See also [hou.HDADefinition.replaceParmTuple](HDADefinition.html#replaceParmTuple).

This method is deprecated in favor of
[hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).

Add a parameter tuple to this node type’s parameters.

`removeParmTuple(name)`

Remove a parameter tuple from this node type’s parameters.

See also [hou.HDADefinition.addParmTuple](HDADefinition.html#addParmTuple) and
[hou.HDADefinition.removeParmFolder](HDADefinition.html#removeParmFolder).

This method is deprecated in favor of
[hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).

Remove a parameter tuple from this node type’s parameters.

`replaceParmTuple(parm_tuple_name, parm_template)`

Replace an existing parameter tuple with a new one. The old parameter
tuple is removed and the new one is added in its place.

parm\_tuple\_name

The name of the parameter tuple to replace. Raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no parameter tuple exists with this name.

parm\_template

A [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") describing the new parameter tuple.

The new parameter tuple may or may not have the same name as the old one.
By providing a parameter tuple with the same name, you can modify an
existing parameter tuple. The following example function changes the
definition of the asset to make a parameter tuple visible or invisible
in all nodes of that type.

To show or hide a parameter in just one instance of a node, use
[hou.ParmTuple.hide](ParmTuple.html#hide).

To change a spare parameter on a node, use
[hou.OpNode.replaceSpareParmTuple](OpNode.html#replaceSpareParmTuple) or [hou.OpNode.setParmTemplateGroup](OpNode.html#setParmTemplateGroup).

This method is deprecated in favor of
[hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).

Replace an existing parameter tuple with a new one.

## Misc 

`compileCodeSection(source_section, destination_section)`

This function is deprecated. Compiled VEX code should no longer be stored
inside of an HDA.

This function is deprecated.

`tools()` → `dict` of `str` to [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Returns a dictionary mapping from the internal name of tool defined in
definition’s shelf section to a corresponding [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") object.
The dictionary does not contain tools that are defined elsewhere.

Note

If you only want to get a single tool by its internal name,
use the [hou.shelves.tool](shelves.html#tool) function.
Using `shelves.tool(name)` is *much* faster that constructing
this dictionary and then pulling a single tool out of it.

Returns a dictionary mapping from the internal name of tool defined in
definition’s shelf section to a corresponding hou.Tool object.

---

# hou.HDAModule

_Kind: unknown_



[hou](index.html)

# hou.HDAModule class

User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.

In Python, a module lets you organize functions, classes, and constants into a
common namespace. For example, `os` is a module and `os.getcwd` is a function
inside that module, and you access the contents of a module by looking up
Python attributes on it.

An HDAModule is a Python module that is associated with a particular digital
asset type. It lets you store a library of Python code in one location
in your asset, and you can invoke that code from parameters, event handlers,
and callbacks inside that asset.

The module’s source code is stored in the **Python Module** section of the
**Scripts** tab in the **Type Properties** dialog. For example, suppose the
digit asset is an object named `gear` and the Python Module section contains
the following:

```
def position():
    return (hou.frame() * 1.2, 0.0, 3.2)

def onButtonPress():
    print "you pressed the button"

def onLoaded():
    print "onLoaded section running"
```

Unlike regular Python modules, which you access by name, you access a digital
asset’s Python module by calling [hou.NodeType.hdaModule](NodeType.html#hdaModule) on its node type.
For example, suppose you created an object-level digital asset named gear and
put the above code in its Python Module section. You could then access the
contents of the Python module as follows:

```
>>> node_type = hou.nodeType(hou.objNodeTypeCategory(), "gear")
>>> node_type.hdaModule().position()
(1.2, 0.0, 3.2)
>>> node_type.hdaModule().onButtonPress()
you pressed the button
```

One use for the Python module is drive parameter expressions on nodes inside
the digital asset. For example, suppose `/obj/gear1` is an instance of the
digital asset and `/obj/gear1/geo1` is a node inside the asset. You could put
the following inside `geo1`'s `tx` parameter expression:

```
hou.node("..").type().hdaModule().position()[0]
```

For convenience, you can also access the module from a node instance of the
digital asset using [hou.OpNode.hdaModule](OpNode.html#hdaModule). So, you could simplify the
above expression to:

```
hou.node("..").hdaModule().position()[0]
```

And since you don’t need to use the `hou.` prefix inside expressions, you
could further simplify it to:

```
node("..").hdaModule().position()[0]
```

The following example shows how you might run code in the module from the
Callback Script field of a button parameter:

```
hou.pwd().hdaModule().onButtonPress()
```

In an event handler script, such as On Loaded, you can use the `kwargs` dict
to access the node type:

```
kwargs["type"].hdaModule().onLoaded()
```

Note that Houdini creates a local `kwargs` dict that’s accessible from
the Python Module, too. It contains one entry with the key `"type"`, to give
you access to the [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") defined by the digital asset.

If you find that a digital asset has too much Python code to store in one
module, it’s possible to create submodules. For example, if you want to
create a submodule named `bar`, put its source code in a new digital asset
section (say, `"bar_PythonModule"`). Then, from the Python Module section, you
can write the following:

```
import toolutils
bar = toolutils.createModuleFromSection("bar", kwargs["type"], "bar_PythonModule")
```

Note

New to Houdini 18.0, the `createModuleFromSection` function expects the
code in the HDA section to have Python 3 style print statements.

In general this means that print statements in the HDA section must
have the arguments enclosed in parentheses.

For example

```
print("Hello world!")
```

instead of

```
print "Hello world!"
```

`bar` now appears as a submodule of the main module. If, for example, the
`bar_PythonModule` section contains:

```
def foo():
    return 3.2
```

then you could write the following from a parameter on the digital asset node:

```
pwd().hdaModule().bar.foo()
```

Note that the Python Module code is stored in a section of the digital asset
named `"PythonModule"`. For example, you can get a string containing that
source code using
`node_type.definition().sections()["PythonModule"].contents()`.

##

---

# hou.HDAOptions

_Kind: unknown_



[hou](index.html)

# hou.HDAOptions class

Stores miscellaneous options about a houdini digital asset (HDA).

The contents of this object correspond to some of the checkboxes on the
**Basic** tab of the **Type Properties** dialog. These values are stored
in the `TypePropertiesOptions` section of a digital asset definition.

Call [hou.HDADefinition.options](HDADefinition.html#options) to get an HDAOptions instance. Note
that an instance of this class is simply a data structure, and is not
associated with an particular digital asset instance. In other words,
changing the values inside this object will not change the digital asset.
To save these values to the digital asset definition, call
[hou.HDADefinition.setOptions](HDADefinition.html#setOptions).

```
>>> node = hou.node("/obj/my_digital_asset1")
>>> definition = node.type().definition()
>>> print definition.sections()['TypePropertiesOptions'].contents()
ParmsFromVfl := 0;
PrefixDroppedParmName := 1;
UseDSParms := 1;
ForbidOutsideParms := 1;
LockContents := 1;
SaveSpareParms := 0; # <-- Currently 0
CheckExternal := 1;
GzipContents := 1;
MakeDefault := 1;
PrefixDroppedParmLabel := 1;
UnlockOnCreate := 0;

>>> options = definition.options()
>>> options.saveSpareParms()
False
>>> options.setSaveSpareParms(True)
>>> definition.setOptions(options)
>>> print definition.sections()['TypePropertiesOptions'].contents()
ParmsFromVfl := 0;
PrefixDroppedParmName := 1;
UseDSParms := 1;
ForbidOutsideParms := 1;
LockContents := 1;
SaveSpareParms := 1; # <-- Now 1
CheckExternal := 1;
GzipContents := 1;
MakeDefault := 1;
PrefixDroppedParmLabel := 1;
UnlockOnCreate := 0;
```

## Methods 

`__init__()`

Create an HDAOptions object with default settings.

See the class documentation for more information.

Create an HDAOptions object with default settings.

`checkForExternalLinks()` → `bool`

Return whether the Check for External Node References option is set.

If set, this option changes all absolute node references inside the digital
asset into relative references.

Return whether the Check for External Node References option is set.

`setCheckForExternalLinks(check_for_external_links)`

Sets the Check for External Node References option. See
[hou.HDAOptions.checkForExternalLinks](HDAOptions.html#checkForExternalLinks) for more information.

Sets the Check for External Node References option.

`forbidOutsideParms()` → `bool`

Return whether the Forbid Linking Parameters from Outside this Subnet
option is set.

When set, this option does not allow you to drag parameters from nodes
outside the contents of the digital asset.

Return whether the Forbid Linking Parameters from Outside this Subnet
option is set.

`setForbidOutsideParms(forbid_outside_parms)`

Sets the Forbid Linking Parameters from Outside this Subnet option. See
[hou.HDAOptions.forbidOutsideParms](HDAOptions.html#forbidOutsideParms) for more information.

Sets the Forbid Linking Parameters from Outside this Subnet option.

`lockContents()` → `bool`

Return whether the Save Contents as Locked option is on.

When this option is not set, Houdini will use a creation script to store
the contents of the digital asset instead of storing the node data.
A creation script cannot store extra data like locked SOPs, edit SOP
information, paint SOP information, etc.

If this option is not set, new instances of the digital asset will be
locked, so the user can edit the contents. However, you probably do not
ever want to turn this option off. Instead, if you want to lock new
instances of the digital asset, see [hou.HDAOptions.unlockNewInstances](HDAOptions.html#unlockNewInstances).

Return whether the Save Contents as Locked option is on.

`setLockContents(lock_contents)`

Sets the Save Contents as Locked option. See
[hou.HDAOptions.lockContents](HDAOptions.html#lockContents) for more information.

Sets the Save Contents as Locked option.

`unlockNewInstances()` → `bool`

Return whether the Unlock New Nodes on Creation option is set.

When this option is set, Houdini will unlock new instances of the digital
asset when they are created. Note that this option only has effect
when the result of [hou.HDAOptions.lockContents](HDAOptions.html#lockContents) is `True`.

Return whether the Unlock New Nodes on Creation option is set.

`setUnlockNewInstances(unlock_new_instances)`

Sets the Unlock New Nodes on Creation option. See
[hou.HDAOptions.unlockNewInstances](HDAOptions.html#unlockNewInstances) for more information.

Sets the Unlock New Nodes on Creation option.

`compressContents()` → `bool`

Return whether the Compress Contents option is on.

When this option is set, Houdini compresses the contents of the asset
definition to reduce the size of the .hda file. Note that this option only
as effect when the result of [hou.HDAOptions.lockContents](HDAOptions.html#lockContents) is `True`.

Return whether the Compress Contents option is on.

`setCompressContents(compress_contents)`

Sets the Compress Contents option. See
[hou.HDAOptions.compressContents](HDAOptions.html#compressContents) for more information.

Sets the Compress Contents option.

`makeInitialParmsDefaults()` → `bool`

Return whether the Save Defaults as Initial Parameters option is on.

When set, this option uses the default values of the original parameters as
the initial values for new nodes, instead of their current values.

Return whether the Save Defaults as Initial Parameters option is on.

`setMakeInitialParmsDefaults(make_initial_parms_defaults)`

Sets the Save Defaults as Initial Parameters option. See
[hou.HDAOptions.makeInitialParmsDefaults](HDAOptions.html#makeInitialParmsDefaults) for more information.

Sets the Save Defaults as Initial Parameters option.

`saveInitialParmsAndContents()` → `bool`

Return whether the Save Initial Contents and Parameters option is on.

When this option is set, Houdini saves any parameter values and node
contents referenced by the digital asset to be saved as part of the asset’s
definition.

Return whether the Save Initial Contents and Parameters option is on.

`setSaveInitialParmsAndContents(save_initial_parms_and_contents)`

Set the Save Initial Contents and Parameters option. See
[hou.HDAOptions.saveInitialParmsAndContents](HDAOptions.html#saveInitialParmsAndContents) for more information.

Set the Save Initial Contents and Parameters option.

`saveSpareParms()` → `bool`

Return the Save Spare Parameters option.

When set, this option will add code into the asset creation script to
recreate the node’s current spare parameters. New node instances of the
digital asset will contain the same spare parameters as those on the
representative node.

Return the Save Spare Parameters option.

`setSaveSpareParms(save_spare_parms)`

Set the Save Spare Parameters option. See
[hou.HDAOptions.saveSpareParms](HDAOptions.html#saveSpareParms) for more information.

Set the Save Spare Parameters option.

`saveCachedCode()` → `bool`

Return the Save Cached Code option.

When set, this option will save cached code for applicable definitions,
such as digital assets defined by VOP networks that generate VEX code.
With this option on, the compiled code will be saved to the HDA section(s)
and will be used for shaders, etc, without the need to recompile the
network. This can save significant amounts of time for complex shaders.

Return the Save Cached Code option.

`setSaveCachedCode(save_cached_code)`

Set the Save Cached Code option. See
[hou.HDAOptions.saveCachedCode](HDAOptions.html#saveCachedCode) for more information.

Set the Save Cached Code option.

`parametersFromVexCode()` → `bool`

Return whether the Get Properties from VEX Code option is on.

When this option is set, most properties and parameters of the operator
come from pragma statements in the VEX source code.

Return whether the Get Properties from VEX Code option is on.

`setParametersFromVexCode(parameters_from_vex_code)`

Sets the Get Properties from VEX Code option. See
[hou.HDAOptions.parametersFromVexCode](HDAOptions.html#parametersFromVexCode) for more information.

Sets the Get Properties from VEX Code option.

`prefixDroppedParmNames()` → `bool`

Return whether the Prefix Dropped Parameter Names option is on.

When this option is set, Houdini will not include a prefix on parameter
names when you drag and drop parameters into the **Existing Parameters**
areas of the **Parameters** tab of the **Type Properties** dialog.

See also [hou.HDAOptions.prefixDroppedParmLabels](HDAOptions.html#prefixDroppedParmLabels).

Return whether the Prefix Dropped Parameter Names option is on.

`setPrefixDroppedParmNames(prefix_dropped_parm_names)`

Sets the Prefix Dropped Parameter Names option. See
[hou.HDAOptions.prefixDroppedParmNames](HDAOptions.html#prefixDroppedParmNames) for more information.

Sets the Prefix Dropped Parameter Names option.

`prefixDroppedParmLabels()` → `bool`

Return whether the Prefix Dropped Parameter Labels option is on.

When this option is set, Houdini will not include a prefix on parameter
labels when you drag and drop parameters into the **Existing Parameters**
areas of the **Parameters** tab of the **Type Properties** dialog.

See also [hou.HDAOptions.prefixDroppedParmNames](HDAOptions.html#prefixDroppedParmNames).

Return whether the Prefix Dropped Parameter Labels option is on.

`setPrefixDroppedParmLabels(prefix_dropped_parm_labels)`

Sets the Prefix Dropped Parameter Labels option. See
[hou.HDAOptions.prefixDroppedParmLabels](HDAOptions.html#prefixDroppedParmLabels) for more information.

Sets the Prefix Dropped Parameter Labels option.

---

# hou.HDASection

_Kind: unknown_



[hou](index.html)

# hou.HDASection class

Represents a “section” of data stored along with a digital asset.

A digital asset stores its contents in a number of different pieces of data
called sections. Each section is named and contains an arbitrarily sized
piece of data, often textual. Each section is like a file embedded inside
the definition, and Houdini uses specially named sections to store the node
contents, list of parameters, etc. You can embed your own data into a digital
asset by putting it inside a section.

Any parameter in Houdini that references a file can also reference a section
inside a digital asset. For example, if `car` is an object-level digital
asset and the section is named `"texture.jpg"`, you can reference
that texture with `opdef:/Object/car?texture.jpg`. Note that [hou.readFile()](readFile.html "Read a file, returning the contents in a string.  Supports regular files,
opdef: and oplib: paths, and http URLs.")
also supports this `opdef:` syntax.

By moving files into digital asset sections, you can build self-contained
digital assets that can be distributed via a single hda file.

Note that section names may contain '/'.

## Methods 

`name()` → `str`

Return the name of this section.

Note that is is not possible to rename a section, but the following
function will emulate renaming:

```
def renameSection(section):
    '''Rename a section by removing it and creating a new one.  Return the new section.'''
    new_section = section.definition().addSection(new_name, section.contents())
    section.destroy()
    return new_section
```

Return the name of this section.

`definition()` → [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).")

Return the digital asset definition containing this section.

Return the digital asset definition containing this section.

`contents(compressionType=hou.compressionType.NoCompression)` → `str`

Return a string containing the contents of this section.

You can optionally specify a compression type, [hou.compressionType](compressionType.html "Enumeration of compression types."),
to decompress the contents.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if a compression type is specified and the
contents are not compressed by that type.

```
def saveSectionToFile(section, file_name):
    '''Given a section, save it to a file.'''
    section_file = file(file_name, "w")
    section_file.write(section.contents())
    section_file.close()
```

Return a string containing the contents of this section.

`binaryContents(compressionType=hou.compressionType.NoCompression)` → `bytes`

Only available in Python 3.

Similar to [hou.HDASection.contents](HDASection.html#contents) but return a `bytes` object
instead. Ideal for sections containing binary data.

```
def saveBinarySectionToFile(section, file_name):
    '''Given a section, save it to a file.'''
    section_file = file(file_name, "wb")
    section_file.write(section.binaryContents())
    section_file.close()
```

Only available in Python 3.

`size()` → `int`

Return the number of bytes in the contents. This method is a shortcut
for `len(self.contents())`.

Return the number of bytes in the contents.

`setContents(contents, compressionType=hou.compressionType.NoCompression)`

Set the contents of this section to the given string. A section may
contain binary information, like bgeo files, images, etc.

You can optionally specify a compression type, [hou.compressionType](compressionType.html "Enumeration of compression types."),
to compress the contents. Note that you must specify the same compression
type when reading the contents back to decompress them.

For Python 3, the contents can be either a `str` object for plain text
data or a `bytes` for binary data.

See [hou.HDADefinition.addSection](HDADefinition.html#addSection) for an example of how to create
a section from a file on disk.

Set the contents of this section to the given string.

`destroy()`

Remove this section from the HDA definition. You can also remove a section
with [hou.HDADefinition.removeSection](HDADefinition.html#removeSection), and this method is equivalent
to `self.definition().removeSection(self.name())`.

Only remove sections that you explicitly added. Do not remove the special
sections that Houdini uses to store the contents of the digital asset
definition, or Houdini will generate errors or strange side effects.

To add a section, use [hou.HDADefinition.addSection](HDADefinition.html#addSection).

Remove this section from the HDA definition.

`modificationTime()` → int

Return the time when the section was last modified. This time is returned
as a POSIX timestamp, such as is returned by `time.time()`.

```
>>> hou.nodeType(hou.cop2NodeTypeCategory(), "colorwheel").definition()
<hou.HDADefinition of Cop2 colorwheel in /opt/hfs9.5/houdini/hda/OPlibCop2.hda>
>>> definition = hou.nodeType(hou.cop2NodeTypeCategory(), "colorwheel").definition()
>>> definition.sections().keys()
['VflCode', 'DialogScript', 'VexCode']
>>> section = definition.sections()['VflCode']
>>> section.modificationTime()
1177535169
>>> import datetime, time
>>> datetime.datetime.fromtimestamp(section.modificationTime())
datetime.datetime(2007, 4, 25, 17, 6, 9)
>>> time.ctime(section.modificationTime())
'Wed Apr 25 17:06:09 2007'
```

Return the time when the section was last modified.

---

# hou.HDAViewerHandleModule

_Kind: unknown_



[hou](index.html)

# hou.HDAViewerHandleModule class

User-defined Python module containing the implementation and registration code
of a python viewer handle stored in a digital asset.

`HDAViewerHandleModule` is similar to [hou.HDAViewerStateModule](HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer state stored in a digital asset.") but dedicated for python viewer
handles. It is mainly used to access the python viewer handle module that is associated with a
particular digital asset type. You don’t normally need `HDAViewerHandleModule` for using python
handles though, this object is typically used by Houdini for registering the python handles embedded
in the digital asset.

The python handle state module’s source code is stored in the **ViewerHandle Module** section of the
**Interactive**|**Handle Script** tab in the **Type Properties** dialog. The source code can be
edited with the Handle script editor.

See [hou.OpNode.hdaViewerHandleModule](OpNode.html#hdaViewerHandleModule) and [hou.NodeType.hdaViewerHandleModule](NodeType.html#hdaViewerHandleModule) for creating
`HDAViewerHandleModule` instances.

##

---

# hou.HDAViewerStateModule

_Kind: unknown_



[hou](index.html)

# hou.HDAViewerStateModule class

User-defined Python module containing the implementation and registration code
of a python viewer state stored in a digital asset.

`HDAViewerStateModule` is similar to [hou.HDAModule](HDAModule.html "User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.") but dedicated for python viewer
states. It is mainly used to access the python viewer state module that
is associated with a particular digital asset type. You don’t normally need
`HDAViewerStateModule` for using python states though, this object is typically used by
Houdini for registering the python states embedded in the digital asset.

The python viewer state module’s source code is stored in the **ViewerState Module** section of the
**Interactive**|**State Script** tab in the **Type Properties** dialog. The source
code can be edited with the State script editor.

See [hou.OpNode.hdaViewerStateModule](OpNode.html#hdaViewerStateModule) and [hou.NodeType.hdaViewerStateModule](NodeType.html#hdaViewerStateModule) for creating
`HDAViewerStateModule` instances.

##

---

# hou.hda

_Kind: unknown_



[hou](index.html)

# hou.hda module

Module containing functions related to Houdini Digital Assets.

## Functions 

`definitionsInFile(file_path)` → `tuple` of [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).")

Return all the digital asset definitions inside an hda file. See
[hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).") for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `file_path` does not refer to a valid
hda file.

```
# Print the node types defined by digital assets in $HOME/houdiniX.Y/hda/OPcustom.hda:
>>> import os
>>> my_hda_file = "%s/hda/OPcustom.hda" % hou.homeHoudiniDirectory()
>>> for definition in hou.hda.definitionsInFile(my_hda_file):
...     print definition.nodeTypeCategory().name() + "/" + definition.nodeTypeName()
Sop/gcoggeo
Sop/gCogFlatGeo
Sop/gDivideAtCentroid
Object/gAxle
Object/gCog
```

Return all the digital asset definitions inside an hda file.

`installFile(file_path, oplibraries_file=None, change_oplibraries_file=True, force_use_assets=False)`

Install all the node types defined in an hda file into the current Houdini
session. This function is equivalent to **File ▸ Install Digital Asset
Library…** in Houdini.

file\_path

The hda file to load.

oplibraries\_file

The path to an OPlibraries file or `None`. OPlibraries files are text
files containing lists of hda files to load on startup. When Houdini
starts up it reads all the OPlibraries files it finds in the Houdini
path and loads all the hda files listed in them. By creating
OPlibraries files in `$HOME/houdiniX.Y`, `$HSITE/houdiniX.Y`, `$JOB`, etc.
you can create libraries that are specific to a particular user,
studio, job, etc.

This parameter is only meaningful when `change_oplibraries_file` is
`True`.

Note that OPlibraries are only used when the **Use OPlibraries files to
find HDAS** checkbox in the **Configuration** tab of the **Operator
Type Manager** is checked.

If `None` or “Current HIP File”, the hda file is loaded only into the
current Houdini session. The file name will also be saved in the Hip
file so that when the same Hip file is loaded, the hda file will
also be loaded automatically.

If “Scanned Asset Library Directories”, this is equivalent to the
installation menu entry in the Install Digital Asset Library dialog.

change\_oplibraries\_file

When `oplibraries_file` is not `None` and this parameter is `True`,
Houdini will modify the OPlibraries file, adding the hda file to it.

force\_use\_assets

When `True`, ensure that the definitions inside the hda file are
current. If they would not otherwise provide the current definition,
they are marked as preferred to ensure they are current. See
[hou.HDADefinition.isPreferred](HDADefinition.html#isPreferred) for more information.

Note that, if you do not store the path to the hda file in an OPlibraries
file, Houdini will store it in the current Houdini session. So, when you
load a hip file, it will try to load the hda files that it references.

Install all the node types defined in an hda file into the current Houdini
session.

`uninstallFile(file_path, oplibraries_file=None, change_oplibraries_file=True)`

Uninstall an hda file and all the node type definitions it provides from
the current Houdini session. The hda file and its contents on disk are
unchanged.

You can set `file_path` to the special name `"Embedded"` to refer to the
digital assets embedded in the current hip file. The following example
removes any embedded digital asset definitions from the current Houdini
session:

```
hou.hda.uninstallFile("Embedded")
```

If `oplibraries_file` is not `None` and `change_oplibraries_file` is
`True`, Houdini will remove the path to the hda from the specified
OPlibraries file. See [hou.hda.installFile](hda.html#installFile) for more information
about these parameters.

If all the definitions of a node type are uninstalled, any instances
of that node type will warn that they are using an incomplete asset
definition. They will, however, retain their parameter values as spare
parameters. Installing an hda file with the missing node type will
restore those node instances and remove the warnings.

See also [hou.HDADefinition.destroy](HDADefinition.html#destroy).

Uninstall an hda file and all the node type definitions it provides from
the current Houdini session.

`reloadFile(file_path)`

Reload the contents of an hda file, loading any updated digital asset
definitions inside it.

You only need to call this function if an hda file was modified from
outside the current Houdini session.

Reload the contents of an hda file, loading any updated digital asset
definitions inside it.

`installFiles(file_paths, oplibraries_file=None, change_oplibraries_file=True, force_use_assets=False)`

Batch install all the node types defined in the list of hda files into the
current Houdini session. This function is equivalent to **File ▸ Install
Digital Asset Library…** in Houdini.

file\_paths

The list of hda files to install.

See [hou.hda.installFile](hda.html#installFile) for more information about installing
files.

Batch install all the node types defined in the list of hda files into the
current Houdini session.

`uninstallFiles(file_paths, oplibraries_file=None, change_oplibraries_file=True)`

Batch uninstall a list of hda file and all the node type definitions it
provides from the current Houdini session. The hda files and their
contents on disk are unchanged.

file\_paths

The list of hda files to uninstall.

See [hou.hda.uninstallFile](hda.html#uninstallFile) for more information about uninstalling
files.

See also [hou.HDADefinition.destroy](HDADefinition.html#destroy).

Batch uninstall a list of hda file and all the node type definitions it
provides from the current Houdini session.

`reloadFiles(file_paths)`

Batch reload the contents of a list of hda file, loading any updated
digital asset definitions inside them.

You only need to call this function if the hda files were modified from
outside the current Houdini session.

file\_paths

The list of hda files to reload.

See also [hou.hda.reloadFile](hda.html#reloadFile).

Batch reload the contents of a list of hda file, loading any updated
digital asset definitions inside them.

`reloadAllFiles(rescan=True)`

Reload the digital asset files and update asset definitions
in the current session.

If the `rescan` is true, Houdini will check the hda directories for any new
hda files and load them too.

See also [hou.hda.reloadFile](hda.html#reloadFile).

Reload the digital asset files and update asset definitions
in the current session.

`reloadNamespaceOrder()`

Check `HOUDINI_OPNAMESPACE_HIERARCHY` environment variable and
rebuild the node type preference order that determines the node type
to use when only unqualified root name is used in scripts, or, when
Tab menu settings specify to show only a single preferred entry among
several potential choices from different namespaces.

Check HOUDINI\_OPNAMESPACE\_HIERARCHY environment variable and
rebuild the node type preference order that determines the node type
to use when only unqualified root name is used in scripts, or, when
Tab menu settings specify to show only a single preferred entry among
several potential choices from different namespaces.

`loadedFiles()` → `tuple` of `str`

Return a tuple of paths to the hda files that are loaded into the current
Houdini session.

This method is can be approximately implemented as follows:

```
def loadedFiles():
    '''Return a list of hda files loaded into this Houdini session.'''
    # Look through all the node types, and for those that have digital
    # asset definitions, remember the hda file containing the definition.
    result = []
    for category in hou.nodeTypeCategories().values():
        for node_type in category.nodeTypes().values():
            definition = node_type.definition()
            if definition is None:
                continue
            if definition.libraryFilePath() not in result:
                result.append(definition.libraryFilePath())
    return result
```

See [hou.HDADefinition.isCurrent](HDADefinition.html#isCurrent) for an example.

Return a tuple of paths to the hda files that are loaded into the current
Houdini session.

`expandToDirectory(file_path, directory_path)`

Expand the contents of the hda file in `file_path` into the directory
`directory_path`. If the directory does not already exist it is created.

When expanding an hda file, Houdini puts each digital asset definition in
the file into its own directory. As well, it puts each section inside a
definition into its own file. Each directory inside the expanded file tree
contains a `Sections.List` file that maps the actual file or directory
names into the section names, since section names may contain characters
that cannot occur in directory or file names. See [hou.HDASection](HDASection.html "Represents a section of data stored along with a digital asset.") for
more information about sections.

This function provides an easy way to inspect and modify the contents of
an hda file. See also [hou.hda.collapseFromDirectory](hda.html#collapseFromDirectory).

Expand the contents of the hda file in file\_path into the directory
directory\_path.

`collapseFromDirectory(file_path, directory_path)`

Given a directory that contains a previously expanded hda file, collapse
it into the hda file specified by `file_path`.

This function provides the inverse of [hou.hda.expandToDirectory](hda.html#expandToDirectory).

Given a directory that contains a previously expanded hda file, collapse
it into the hda file specified by file\_path.

`renameSource(oplibraries_file, source_name=None)`

Give a name to an OPlibraries file. This name appears in the **Operator
Type Manager**'s list of OPlibraries file. If `source_name` is `None`,
the name is removed from the OPlibraries file.

If the `oplibraries_file` does not already exist, it is created.

See [hou.hda.installFile](hda.html#installFile) for more information about OPlibraries files.

Give a name to an OPlibraries file.

`componentsFromFullNodeTypeName(node_type_name)` → `tuple` of `str`

Returns a tuple of operator type name components that constitute the
full node type name. The components in the tuple appear in the following
order:
scope network type, node type namespace, node type core name, and version.

```
>>> # Parse the full name into components
>>> hou.hda.componentsFromFullNodeTypeName('MyUserNamespace::MyHDA::2.5')
('', 'MyUserNamespace', 'MyHDA', '2.5')
>>> hou.hda.componentsFromFullNodeTypeName('Sop/foreach::MyCounterHDA')
('Sop/foreach', '', 'MyCounterHDA', '')
```

Returns a tuple of operator type name components that constitute the
full node type name.

`fullNodeTypeNameFromComponents(scope_node_type, name_space, name, version)` → `str`

Returns a full node type name build out of the given components.
The arguments represent the following components:
scope network type, node type namespace, node type core name, and version.

```
>>> # Compose the node type full name from components
>>> hou.hda.fullNodeTypeNameFromComponents('', 'userA', 'sphere', '')
'userA::sphere'
>>> hou.hda.fullNodeTypeNameFromComponents('', 'userB', 'myHda', '2.6')
'userB::myHda::2.6'
>>> hou.hda.fullNodeTypeNameFromComponents('Sop/foreach', '', 'MyCounterHDA', '')
'Sop/foreach::MyCounterHDA'
```

Returns a full node type name build out of the given components.

`reloadHDAModule(hda_module)`

Reload the code in the PythonModule section corresponding to `hda_module`.
`hda_module` must be an [hou.HDAModule](HDAModule.html "User-defined Python module containing functions, classes, and constants
that are stored with and accessed from a digital asset.") object.

For example this code reloads and re-executes the code in the PythonModule
section of the HDA definition for the 'foobar' node:

```
hou.hda.reloadHDAModule(hou.node("/obj/foobar").hdaModule())
```

Reload the code in the PythonModule section corresponding to hda\_module.

`reloadHDAViewerStateModule(hda_module)`

Reload the code in the ViewerStateModule section corresponding to `hda_module`.
`hda_module` must be an [hou.HDAViewerStateModule](HDAViewerStateModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer state stored in a digital asset.") object.

For example this code reloads the viewer state code in the ViewerStateModule
section of the HDA definition for the 'foobar' node:

```
hou.hda.reloadHDAViewerStateModule(hou.node("/obj/foobar").hdaViewerStateModule())
```

Reload the code in the ViewerStateModule section corresponding to hda\_module.

`reloadHDAViewerHandleModule(hda_module)`

Reload the code in the ViewerHandleModule section of `hda_module`.
`hda_module` must be an [hou.HDAViewerHandleModule](HDAViewerHandleModule.html "User-defined Python module containing the implementation and registration code 
of a python viewer handle stored in a digital asset.") object.

This example shows how to reload the code in the ViewerHandleModule section of the HDA
definition for the 'xyz' node:

```
hou.hda.reloadHDAViewerHandleModule(hou.node("/obj/xyz").hdaViewerHandleModule())
```

Reload the code in the ViewerHandleModule section of hda\_module.

`safeguardHDAs()` → `bool`

Return True if the Safeguard Operator Definitions configuration option is
turned on. When safeguarding is turned on then no digital asset definition
can be modified in the Houdini session.

Return True if the Safeguard Operator Definitions configuration option is
turned on.

`setSafeguardHDAs(on)`

Set whether the Safeguard Operator Definitions configuration option should
be turned on or off. The `on` argument must be either True of False.

Set whether the Safeguard Operator Definitions configuration option should
be turned on or off.

## Callbacks 

`setStateEventCallback(hda_globals, state_name, event_name, callback)`

Register a Python callback that the given state will call whenever a
particular event (or action) occurs on the node of a particular type.
This static method will add a special dictionary to hda\_globals.
NOTE:
This must be called from inside a Python Module section with
`hda_globals = globals()`.

```
def callback():
    print "in callback"
hou.hda.setStateEventCallback(globals(), 'objmirror', 'mirror', callback)
```

This code will cause the Mirror shelf tool to invoke `callback` when the
object which has the associated Python Module.

State Callbacks

`objmirror`

`isWorldSpace()`

Returns a bool indicating whether the mirror occurs in world
space.

`mirror(kwargs)`

Performs mirroring on `kwargs['node']` using the scale vector
`kwargs['scale']`.

Register a Python callback that the given state will call whenever a
particular event (or action) occurs on the node of a particular type.

`addEventCallback(event_types, callback)`

Register a Python callback that Houdini will call whenever a particular
action, or event, occurs with digital asset libraries.

Callbacks only persist for the current session. For example, they are not saved to the `.hip` file. If you want persistent callbacks in every session, you can add them in code in `pythonrc.py` (runs on startup) or `456.py` (runs when the user opens a `.hip` file). See [where to add Python scripting](../locations.html "Various places in Houdini where you can customize behavior using Python scripting.") for more information.

`event_types`

A sequence of [hou.hdaEventType](hdaEventType.html "Enumeration of types of events that can happen for digital asset libraries.") enumeration values describing the event types that will cause Houdini to call the `callback` function.

`callback`

A callable Python object, such as a function or bound method. Houdini will call this function whenever one of the event types in `event_types` occurs.

Houdini calls the function with an `event_type` keyword argument containing the [hou.hdaEventType](hdaEventType.html "Enumeration of types of events that can happen for digital asset libraries.") value corresponding to the event that triggered the callback.

Houdini will pass additional keyword arguments depending on the event type. For example, in a callback for the `LibraryInstalled` or `LibraryUninstalled` events, Houdini will pass a `library_path` keyword argument containing the path of the `.hda` file that was installed or uninstalled. See [hou.hdaEventType](hdaEventType.html "Enumeration of types of events that can happen for digital asset libraries.") for the additional arguments passed for each event type.

You can add `**kwargs` to the argument list to accept all keyword arguments, to allow the same callback to be used for different events, or to be safe from future changes:

```
def event_callback(event_type, **kwargs):
    ...
```

Note

If you try to add the exact same callback function more than once, Houdini will still only call the function only once in response to an event. However, it may be useful to “add” the same function if you want to register it with different `event_types`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the `event_types` list argument is
empty.

The following example shows to set up a function that’s called whenever a new asset is added to Houdini:

```
def hda_event(event_type, asset_definition, **kwargs):
    label = asset_definition.description()
    library_path = asset_definition.libraryFilePath()
    print("New asset %s in %s" % (label, library_path))

hou.hda.addEventCallback((hou.hdaEventType.AssetCreated, ), hda_event)
```

See also [hou.hda.removeEventCallback](hda.html#removeEventCallback) and [hou.hda.removeAllEventCallbacks](hda.html#removeAllEventCallbacks).

Register a Python callback that Houdini will call whenever a particular
action, or event, occurs with digital asset libraries.

`removeEventCallback(event_types, callback)`

Given a callback that was previously added and a sequence
of [hou.hdaEventType](hdaEventType.html "Enumeration of types of events that can happen for digital asset libraries.") enumerated values, remove those event types from
the set of event types for the callback. If the remaining set of event
types is empty, the callback will be removed entirely.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the `event_types` list argument is
empty.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback had not been previously
added.

See [hou.hda.addEventCallback](hda.html#addEventCallback) for more information.

Given a callback that was previously added and a sequence
of hou.hdaEventType enumerated values, remove those event types from
the set of event types for the callback.

`removeAllEventCallbacks()`

Remove all event callbacks for all event types.

See [hou.hda.addEventCallback](hda.html#addEventCallback) for more information.

Remove all event callbacks for all event types.

`eventCallbacks()` → `tuple` of (`tuple` of [hou.hdaEventType](hdaEventType.html "Enumeration of types of events that can happen for digital asset libraries."), callback)

Return a tuple of all the Python callbacks that have been registered with
calls to [hou.hda.addEventCallback](hda.html#addEventCallback).

Return a tuple of all the Python callbacks that have been registered with
calls to hou.hda.addEventCallback.

`defaultFileExtension()` → `str`

Returns the default hda file extension for the current session based on the taint.

Returns the default hda file extension for the current session based on the taint.

---

# hou.hdaDefinition()

_Kind: unknown_



[hou](index.html)

# hou.hdaDefinition HOM function

Given a node type category, operator name and digital asset library path, return an HDADefinition object. Return None if no such installed digital asset definition matches the arguments.

`hdaDefinition(node_type_category, name, lib_path)` → [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).") or `None`

Be careful not to confuse this function with the class [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).").

Example:

```
# Return the HDA definition for a SOP digital asset named 'foo'
# that is located in the '/tmp/bar.hda' library.
hou.hdaDefinition(hou.sopNodeTypeCategory(), 'foo', '/tmp/bar.hda')
```

|  |  |
| --- | --- |
| See also | - [hou.hda](hda.html) |

---

# hou.hdaEventType

_Kind: unknown_



[hou](index.html)

# hou.hdaEventType module

Enumeration of types of events that can happen for digital asset libraries.

See [hou.hda.addEventCallback](hda.html#addEventCallback).

Note

The `AssetCreated` and `AssetDeleted` events do not fire when a library file is installed or uninstalled.

## Values 

`hou.hdaEventType.AssetCreated`

A new asset was created (using the **Create Digital Asset** context menu item in the network editor or through HOM).

The callback function is called with this event type and the following additional argument:

`asset_definition`

An [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).") object representing the newly created asset.

`hou.hdaEventType.AssetDeleted`

An asset was deleted (using the Asset Manager UI or through HOM). Note that the asset no longer exists when this event type occurs.

The callback function is called with this event type and the following additional arguments:

`asset_name`

A string containing the name of the deleted asset.

`library_path`

A string containing the file path of the asset library (`.hda`) file that contained the asset.

`node_type_category`

A [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") representing the type category (for example, Object, SOP, DOP) of the deleted asset.

`hou.hdaEventType.AssetSaved`

An asset was saved.

The callback function is called with this event type and the following additional argument:

`asset_definition`

An [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).") object representing the saved asset.

`hou.hdaEventType.BeforeAssetCreated`

A new asset is about to be created (using the **Create Digital Asset** context menu item in the network editor or through HOM).

The callback function is called with this event type and the following additional argument:

`asset_name`

A string containing the name of the asset to be created.

`library_path`

A string containing the file path of the asset library (`.hda`) file that will contain the asset.

`node_type_category`

A [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") representing the type category (for example, Object, SOP, DOP) of the asset to be created.

`hou.hdaEventType.BeforeAssetDeleted`

An asset is about to be deleted (using the Asset Manager UI or through HOM). Note that the asset still exists when this event occurs.

The callback function is called with this event type and the following additional arguments:

`asset_definition`

An [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).") object representing the asset to be deleted.

`hou.hdaEventType.BeforeAssetSaved`

An asset is about to be saved.

The callback function is called with this event type and the following additional argument:

`asset_definition`

An [hou.HDADefinition](HDADefinition.html "Represents the definition of a houdini digital asset (HDA).") object representing the asset to be saved.

`hou.hdaEventType.LibraryInstalled`

A digital asset library has been installed into the current Houdini
session.

The callback function is called with this event type and the following additional argument:

`library_path`

The file path to the installed asset library (`.hda`) file.

`hou.hdaEventType.LibraryUninstalled`

A digital asset library has been uninstalled from the current Houdini
session.

The callback function is called with this event type and the following additional argument:

`library_path`

The file path to the uninstalled asset library (`.hda`) file.

---

# hou.hdaLicenseType

_Kind: unknown_



[hou](index.html)

# hou.hdaLicenseType module

Enumeration of digital asset license permission levels.

## Values 

`hou.hdaLicenseType.Execute`

`hou.hdaLicenseType.Read`

`hou.hdaLicenseType.Full`

---
