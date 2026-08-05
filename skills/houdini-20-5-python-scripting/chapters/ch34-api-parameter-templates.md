# Parameter templates

# hou.ButtonParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.ButtonParmTemplate class

Describes a parameter tuple containing a button.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.ButtonParmTemplate** |

## Methods 

`__init__(name, label, disable_when=None, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={})`

Creates a new ButtonParmTemplate instance.

Construct a new ButtonParmTemplate.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

Creates a new ButtonParmTemplate instance.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.DataParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.DataParmTemplate class

Describes a parameter tuple containing data values.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.DataParmTemplate** |

## Methods 

`__init__(name, label, num_components, look=hou.parmLook.Regular, naming_scheme=hou.parmNamingScheme.XYZW, disable_when=None, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression=(), default_expression_language=())`

Construct a new DataParmTemplate.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

num\_components

See [hou.ParmTemplate.numComponents](ParmTemplate.html#numComponents) for more information.

look

See [hou.ParmTemplate.look](ParmTemplate.html#look) for more information.

naming\_scheme

See [hou.ParmTemplate.namingScheme](ParmTemplate.html#namingScheme) for more information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](DataParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](DataParmTemplate.html#defaultExpressionLanguage) method for more information.

Construct a new DataParmTemplate.

`defaultExpression()` → tuple of strings

Return the default expression for new parameter instances.

The default expression takes precedence over the default value.
If a component has no default expression (i.e. an empty string),
then the default value is used for new parameter instances.

Note that the default expression language is needed
to interpret the meaning of the default expression.

For example, suppose this parm template is named “t”, the naming scheme
is XYZW, it has 3 components, the default value is (1.0, 2.0, 3.0),
the default expression is (“$F”, “hou.frame()”, “”) and the default
expression language is (`hou.scriptLanguage.Hscript`,
`hou.scriptLanguage.Python`, `hou.scriptLanguage.Hscript`).
Then the corresponding parm tuple instance on a node would be named “t”
and would contain parameters “tx”, “ty”, “tz”. When the node is created,
“tx” would have a default Hscript expression of “$F”, “ty” would have
a default Python expression of “hou.frame()”, and “tz” would have a
default value of 3.0.

Return the default expression for new parameter instances.

`dataParmType()` → [hou.dataParmType](dataParmType.html "Enumeration of data parameter types.") enum value

Return the type of this data parameter. This type determines whether
the parameter stores geometry data or a JSON map structure.

See [hou.dataParmType](dataParmType.html "Enumeration of data parameter types.") for more information.

Return the type of this data parameter.

`setDataParmType(data_parm_type)`

Set the type of this data parameter to a [hou.dataParmType](dataParmType.html "Enumeration of data parameter types.") enum
value.

See the `dataParmType` method for more information.

Set the type of this data parameter to a hou.dataParmType enum
value.

`setDefaultExpression(default_expression)`

Set the default expression for new parameter instances to a sequence
of strings.

See the [hou.DataParmTemplate.defaultExpression](DataParmTemplate.html#defaultExpression) method
for more information. Note that if the number of strings in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing
expressions will become the empty string.

Set the default expression for new parameter instances to a sequence
of strings.

`defaultExpressionLanguage()` → tuple of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language for new parameter instances.

The default expression language only applies if the default expression
is set. If the default expression of a component is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language for new parameter instances.

`setDefaultExpressionLanguage(default_expression_language)`

Set the default expression language for new parameter instances
to a sequence of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values.

See the `defaultExpressionLanguage` method for more information.
Note that if the number of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing expression languages
will become [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Set the default expression language for new parameter instances
to a sequence of hou.scriptLanguage values.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.FloatParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.FloatParmTemplate class

Describes a parameter tuple containing floating point values.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.FloatParmTemplate** |

## Methods 

`__init__(name, label, num_components, default_value=(), min=0.0, max=10.0, min_is_strict=False, max_is_strict=False, look=hou.parmLook.Regular, naming_scheme=hou.parmNamingScheme.XYZW, disable_when=None, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression=(), default_expression_language=())`

Construct a new FloatParmTemplate.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

num\_components

See [hou.ParmTemplate.numComponents](ParmTemplate.html#numComponents) for more information.

default\_value

See the [defaultValue](FloatParmTemplate.html#defaultValue) method
for more information.

min

See the [minValue](FloatParmTemplate.html#minValue) method
for more information.

max

See the [maxValue](FloatParmTemplate.html#maxValue) method
for more information.

min\_is\_strict

See the [minIsStrict](FloatParmTemplate.html#minIsStrict) method
for more information.

max\_is\_strict

See the [maxIsStrict](FloatParmTemplate.html#maxIsStrict) method
for more information.

look

See [hou.ParmTemplate.look](ParmTemplate.html#look) for more information.

naming\_scheme

See [hou.ParmTemplate.namingScheme](ParmTemplate.html#namingScheme) for more information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](FloatParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](FloatParmTemplate.html#defaultExpressionLanguage) method for more information.

Construct a new FloatParmTemplate.

`defaultValue()` → tuple of `float`

Return the default value for new parameter instances.

For example, suppose this parm template is named “t”, the naming scheme is
XYZW, it has 3 components, and the default value is (1.0, 2.0, 3.0).
The corresponding parm tuple instance on a node would be named “t” and
would contain parameters “tx”, “ty”, and “tz”. When the node is created,
“tx” would be 1.0, “ty” would be 2.0, and “tz” would be 3.0.

Return the default value for new parameter instances.

`setDefaultValue(tuple_of_default_values)`

Set the default value for new parameter instances to a sequence of floats.

See the `defaultValue` method for more information. Note that if the
number of floats in the sequence is different from the number of components
in the parm template, any extra values will be discarded and any missing
values will become zeros.

Set the default value for new parameter instances to a sequence of floats.

`defaultExpression()` → tuple of strings

Return the default expression for new parameter instances.

The default expression takes precedence over the default value.
If a component has no default expression (i.e. an empty string),
then the default value is used for new parameter instances.

Note that the default expression language is needed
to interpret the meaning of the default expression.

For example, suppose this parm template is named “t”, the naming scheme
is XYZW, it has 3 components, the default value is (1.0, 2.0, 3.0),
the default expression is (“$F”, “hou.frame()”, “”) and the default
expression language is (`hou.scriptLanguage.Hscript`,
`hou.scriptLanguage.Python`, `hou.scriptLanguage.Hscript`).
Then the corresponding parm tuple instance on a node would be named “t”
and would contain parameters “tx”, “ty”, “tz”. When the node is created,
“tx” would have a default Hscript expression of “$F”, “ty” would have
a default Python expression of “hou.frame()”, and “tz” would have a
default value of 3.0.

Return the default expression for new parameter instances.

`setDefaultExpression(tuple_of_default_expressions)`

Set the default expression for new parameter instances to a sequence
of strings.

See the [hou.FloatParmTemplate.defaultExpression](FloatParmTemplate.html#defaultExpression) method
for more information. Note that if the number of strings in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing
expressions will become the empty string.

Set the default expression for new parameter instances to a sequence
of strings.

`defaultExpressionLanguage()` → tuple of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language for new parameter instances.

The default expression language only applies if the default expression
is set. If the default expression of a component is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language for new parameter instances.

`setDefaultExpressionLanguage(tuple_of_default_expression_languages)`

Set the default expression language for new parameter instances
to a sequence of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values.

See the `defaultExpressionLanguage` method for more information.
Note that if the number of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing expression languages
will become [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Set the default expression language for new parameter instances
to a sequence of hou.scriptLanguage values.

`minValue()` → `float`

Return the minimum value of the parameter.

See also the [minIsStrict](FloatParmTemplate.html#minIsStrict) method.

Return the minimum value of the parameter.

`setMinValue(min_value)`

Set the minimum value of the parameter.

See the `minValue` method for more information.

Set the minimum value of the parameter.

`maxValue()` → `float`

Return the minimum value of the parameter.

See also the [minIsStrict](FloatParmTemplate.html#maxIsStrict) method.

Return the minimum value of the parameter.

`setMaxValue(max_value)`

Set the maximum value of the parameter.

See the `maxValue` method for more information.

Set the maximum value of the parameter.

`minIsStrict()` → `bool`

Return whether the minimum value is strictly enforced.

If a minimum value is not strictly enforced, the slider will not let you
change the value below the minimum, but you can set the value to be lower
than the minimum by typing it in, changing it via [hou.Parm.setValue](Parm.html#setValue),
or using the ladder handle.

If it is strictly enforced and you try to change it below the minimum value
using any mechanism, Houdini will set it to the minimum value.

See also the [minValue](FloatParmTemplate.html#minValue) method.

Return whether the minimum value is strictly enforced.

`setMinIsStrict(on)`

Set whether the minimum value is strictly enforced.

See the `minIsStrict` method for more information.

Set whether the minimum value is strictly enforced.

`maxIsStrict()` → `bool`

Return whether the maximum value is strictly enforced.

See the [minIsStrict](FloatParmTemplate.html#minIsStrict) method for
more information.

Return whether the maximum value is strictly enforced.

`setMaxIsStrict(on)`

Set whether the maximum value is strictly enforced.

See the `maxIsStrict` method for more information.

Set whether the maximum value is strictly enforced.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.FolderParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.FolderParmTemplate class

Describes a folder in a parameter dialog.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.FolderParmTemplate** |

Unlike all other [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") subclasses, a folder does not
correspond to an individual [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node."). Instead, the set of adjacent
folders form a folder set, and there is one parameter for this set that
controls which folder is currently visible. These folder sets correspond to
[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.") objects.

Folder parm template objects are useful when manipulating the parameter
interface of a node or a digital asset definition. Unlike folder set
parm templates, they contain the parm templates inside the folder. They also
let you add, remove, or hide an individual folder or move it from set one to
another using [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") objects. Doing these individual
folder-level operations is not possible with folder set parm templates.

Note that folder parm templates are also used to represent multiparm blocks,
much like the ‹Type Properties› dialog does. The folder parm template’s
[hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") determines whether it is a folder or a multiparm block.
Unlike folder parm templates, which do not correspond directly to parameter
instances, a multiparm parm template does correspond to an integer parameter
that controls the number of instances of the multiparm.

## Methods 

`__init__(name, label, parm_templates=(), folder_type=hou.folderType.Tabs, is_hidden=False, ends_tab_group=False, tags={}, conditionals={}, tab_conditionals={})`

Create a new folder parm template.

`name`

The internal name of the parm template. Normally, parm template names
correspond directly to parm tuples on nodes. However, because folder
sets, not folders, correspond directly to parm tuples, the name used
for the folder set parm tuple is the name of the first folder parm
template in the set of adjacent folder parm templates.

`label`

The name of the folder that is displayed in the parameter dialog.

`parm_templates`

A sequence of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") subclass objects for the
parameters inside the folder. Folders may be nested in other folders
by putting FolderParmTemplates in this sequence.

`folder_type`

A [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enumerated value controlling whether the
parameter is a folder or a multiparm block. This value controls the
look of the folder/multiparm instance.

`is_hidden`

Whether or not this folder is hidden.

`ends_tab_group`

If `True`, this folder will be the last in the folder set, even if
the next parameter is also a folder. In that case, the next parameter
will begin a new folder set.

`tags`

A dictionary of extra information attached to the parm template.

`conditionals`

A dictionary that specifies conditionals (i.e. disable when, hide when)
on the parameter template. For folder tab parameters these
conditionals affect the entire folder set.

The dictionary maps [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") types to conditional strings.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
‹Operator Type Properties window› help for more information on
conditional strings.

`tab_conditionals`

A dictionary that specifies conditionals (i.e. disable when, hide when)
on the parameter template. These conditionals affect only the folder
tab generated by this parameter template and not the entire
folder set.

The dictionary maps [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") types to conditional strings.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
‹Operator Type Properties window› help for more information on
conditional strings.

[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") is raised if tab conditionals are specified
for multi-parameter templates or import blocks.

Create a new folder parm template.

`parmTemplates()` → tuple of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a tuple of copies of the parm templates stored inside this folder.

Because copies are returned, you cannot change the contents of the
parm templates inside this folder by modifying the parm templates returned.
Instead, use methods in [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") to modify parm
templates in this folder.

Return a tuple of copies of the parm templates stored inside this folder.

`addParmTemplate(parm_template)`

Append a parm template to the end of the list of parm templates inside
the folder.

Note that [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") provides a number of methods to
insert parm templates inside folders, including
[hou.ParmTemplateGroup.appendToFolder](ParmTemplateGroup.html#appendToFolder).

Append a parm template to the end of the list of parm templates inside
the folder.

`setParmTemplates(parm_templates)`

Replace the parm templates inside this folder with a new sequence of parm
templates.

Replace the parm templates inside this folder with a new sequence of parm
templates.

`folderType()` → [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enum value

Return the type of folder. Note that the folder may actually be a
multiparm block.

Return the type of folder.

`setFolderType(folder_type)`

Set the type of folder to a [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enum value.

Set the type of folder to a hou.folderType enum value.

`isActualFolder()` → `bool`

Return whether or not this parm template corresponds to an actual folder,
as opposed to a multiparm or import block.

This method can be implemented as follows:

```
def isActualFolder(self):
    return self.folderType() in (
        hou.folderType.Tabs, hou.folderType.RadioButtons)
```

Return whether or not this parm template corresponds to an actual folder,
as opposed to a multiparm or import block.

`defaultValue()` → `int`

Return the integer default value.

The default value is only used for folders that are multiparm blocks, and
controls the default number of multiparm instances in newly created nodes.

Return the integer default value.

`setDefaultValue(tuple_of_default_values)`

Set the default value to an integer.

The default value is only used for folders that are multiparm blocks. See
the [defaultValue](FolderParmTemplate.html#defaultValue) method for more
information.

Set the default value to an integer.

`tabConditionals()` → `dict of [Hom:hou.parmCondType] enum value to string`

Returns the set of conditionals that affect the folder tab generated
by this parameter template. The conditionals correspond to the
`Tab disable when` and `Tab hide when` properties that appear
Edit Parameter Interface window for folder parameters.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
‹Operator Type Properties window› help for more information on
conditional strings.

This method returns an empty dictionary if this parameter template
is for a multi-parameter or import block.

Returns the set of conditionals that affect the folder tab generated
by this parameter template.

`setTabConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type
that affects the folder tab generated by this parameter template.
The string consists of rules on how this parameter’s folder tab’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
‹Operator Type Properties window› help for more information on
conditional strings.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if this parameter template is
for a multi-parameter or import block.

Set a conditional string of the given hou.parmCondType type
that affects the folder tab generated by this parameter template.

`endsTabGroup()` → `bool`

Return whether this folder will be the last in the folder set, even if
the next parameter is also a folder. In that case, the next parameter
will begin a new folder set.

This parameter only has meaning if the parm template is for an actual
folder and not for a multiparm block.

Return whether this folder will be the last in the folder set, even if
the next parameter is also a folder.

`setEndsTabGroup(on)`

Set the flag to indicate whether or not the folder tab is the last one in the folder set. If the flag is set to `True` and the next parameter is also a folder, then that next folder will begin a new folder set.

This parameter only has meaning if the parm template is for an actual folder and not for a multiparm block.

Set the flag to indicate whether or not the folder tab is the last one in the folder set.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.FolderSetParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.FolderSetParmTemplate class

Describes a set of folders.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.FolderSetParmTemplate** |

A folder set is a group of adjacent folders, and only one of those folders
can be displayed at a time. A folder set corresponds to one parameter, and
the value of that parameter determines which folder is displayed.

Note that there is also a [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") class. Folder sets
are used when there is a mapping to a parameter; for example, asking a
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") for its parm template may return a folder set, but it
will never return a folder. Folder parm templates are used by
[hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") because they easily let you add, remove, and
move individual folders, and they let you easily place parameters inside
folders. Attempting to place folder set parm templates in
[hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") objects will raise [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.").

## Methods 

`__init__(name, folder_names, folder_type=hou.folderType.Tabs, tags={})`

Create a new FolderSetParmTemplate instance.

`name`

The name that parm tuple instances of this parm template will be given.

`folder_names`

A sequence of strings of the names of the folders in the set. These
names are displayed in the parameter dialog.

`folder_type`

A [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enumerated value controlling the type of folder.
Note that multiparm folder types are not allowed for folder sets.

`tags`

A dictionary of extra information attached to the parm template.

Create a new FolderSetParmTemplate instance.

`folderNames()` → tuple of `str`

Return the names of the folders in this set.

When [hou.Parm.evalAsString](Parm.html#evalAsString) is called on a folder parameter, it will
return one of these folder names.

Return the names of the folders in this set.

`setFolderNames(folder_names)`

Set the names of the folders in this set to the given sequence of strings.

See the [folderNames](FolderSetParmTemplate.html#folderNames) method
for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `folder_names` is an empty sequence.

Set the names of the folders in this set to the given sequence of strings.

`folderType()` → [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enum value

Return the type of folder.

Return the type of folder.

`setFolderType(folder_type)`

Set the type of folder to a [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enum value.

Raises `TypeError` if the folder type is for a multiparm or import block.

Set the type of folder to a hou.folderType enum value.

`folderStyle()` → [hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") enum value

This method is deprecated. It is an alias for the folderType method.

This method is deprecated.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.IntParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.IntParmTemplate class

Describes a parameter tuple containing integer values.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.IntParmTemplate** |

Note that integer parameters may also be menu parameters. Integer parameters
with menus are conceptually the same as parameters derived from [hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.").

## Methods 

`__init__(name, label, num_components, default_value=(), min=0, max=10, min_is_strict=False, max_is_strict=False, look=hou.parmLook.Regular, naming_scheme=hou.parmNamingScheme.XYZW, menu_items=(), menu_labels=(), icon_names=(), item_generator_script=None, item_generator_script_language=None, menu_type=hou.menuType.Normal, disable_when=None, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression=(), default_expression_language=())`

Construct a new IntParmTemplate.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

num\_components

See [hou.ParmTemplate.numComponents](ParmTemplate.html#numComponents) for more information.

default\_value

See the [defaultValue](IntParmTemplate.html#defaultValue) method
for more information.

min

See the [minValue](IntParmTemplate.html#minValue) method
for more information.

max

See the [maxValue](IntParmTemplate.html#maxValue) method
for more information.

min\_is\_strict

See the [minIsStrict](IntParmTemplate.html#minIsStrict) method
for more information.

max\_is\_strict

See the [maxIsStrict](IntParmTemplate.html#maxIsStrict) method
for more information.

look

See [hou.ParmTemplate.look](ParmTemplate.html#look) for more information.

naming\_scheme

See [hou.ParmTemplate.namingScheme](ParmTemplate.html#namingScheme) for more information.

menu\_items

See the [menuItems](IntParmTemplate.html#menuItems) method
for more information. Note that `num_components` must be `1` if
menu items are supplied.

menu\_labels

See the [menuLabels](IntParmTemplate.html#menuLabels) method
for more information.

If this parameter is not given, it defaults to the value of
the `menu_items` parameter.

icon\_names

See the [iconNames](IntParmTemplate.html#iconNames) method
for more information.

If this parameter is an empty tuple, the menu will not contain icons.

item\_generator\_script

See the
[itemGeneratorScript](IntParmTemplate.html#itemGeneratorScript)
method for more information. Note that `num_components` must be `1` if
a script is given.

item\_generator\_script\_language

See the
[itemGeneratorScriptLanguage](IntParmTemplate.html#itemGeneratorScriptLanguage)
method for more information. If this parameter is `None` it defaults
to [hou.scriptLanguage.Python](scriptLanguage.html "Enumeration of available script languages.").

menu\_type

See the [menuType](IntParmTemplate.html#menuType) method for more
information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](IntParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](IntParmTemplate.html#defaultExpressionLanguage) method for more information.

Construct a new IntParmTemplate.

`defaultValue()` → tuple of `int`

Return the default value for new parameter instances.

For example, suppose this parm template is named “divisions”, the naming
scheme is XYZW, it has 3 components, and the default value is (10, 20, 30).
The corresponding parm tuple instance on a node would be named “divisions”
and would contain parameters “divisionsx”, “divisionsy”, and “divisionsz”.
When the node is created, “divisionsx” would be 10, “divisionsy” would be
20, and “divisionsz” would be 30.

Return the default value for new parameter instances.

`setDefaultValue(tuple_of_default_values)`

Set the default value for new parameter instances to a sequence of ints.

See the `defaultValue` method for more information. Note that if the
number of ints in the sequence is different from the number of components
in the parm template, any extra values will be discarded and any missing
values will become zeros.

Set the default value for new parameter instances to a sequence of ints.

`defaultExpression()` → tuple of strings

Return the default expression for new parameter instances.

The default expression takes precedence over the default value.
If a component has no default expression (i.e. an empty string),
then the default value is used for new parameter instances.

Note that the default expression language is needed
to interpret the meaning of the default expression.

For example, suppose this parm template is named “divisions”,
the naming scheme is XYZW, it has 3 components, the default value
is (10, 20, 30), the default expression is (“$F”, “hou.frame()”, “”)
and the default expression language is (`hou.scriptLanguage.Hscript`,
`hou.scriptLanguage.Python`, `hou.scriptLanguage.Hscript`).
Then the corresponding parm tuple instance on a node would be named
“divisions” and would contain parameters “divisionsx”, “divisionsy”,
“divisionsz”. When the node is created,
“divisionsx” would have a default Hscript expression of “$F”,
“divisionsy” would have a default Python expression of “hou.frame()”,
and “divisionsz” would have a default value of 30.

Return the default expression for new parameter instances.

`setDefaultExpression(tuple_of_default_expressions)`

Set the default expression for new parameter instances to a sequence
of strings.

See the [hou.IntParmTemplate.defaultExpression](IntParmTemplate.html#defaultExpression) method
for more information. Note that if the number of strings in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing
expressions will become the empty string.

Set the default expression for new parameter instances to a sequence
of strings.

`defaultExpressionLanguage()` → tuple of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language for new parameter instances.

The default expression language only applies if the default expression
is set. If the default expression of a component is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language for new parameter instances.

`setDefaultExpressionLanguage(tuple_of_default_expression_languages)`

Set the default expression language for new parameter instances
to a sequence of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values.

See the `defaultExpressionLanguage` method for more information.
Note that if the number of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing expression languages
will become [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Set the default expression language for new parameter instances
to a sequence of hou.scriptLanguage values.

`minValue()` → `int`

Return the minimum value of the parameter.

See also the [minIsStrict](IntParmTemplate.html#minIsStrict) method.

Return the minimum value of the parameter.

`setMinValue(min_value)`

Set the minimum value of the parameter.

See the `minValue` method for more information.

Set the minimum value of the parameter.

`maxValue()` → `int`

Return the minimum value of the parameter.

See also the [minIsStrict](IntParmTemplate.html#maxIsStrict) method.

Return the minimum value of the parameter.

`setMaxValue(max_value)`

Set the maximum value of the parameter.

See the `maxValue` method for more information.

Set the maximum value of the parameter.

`minIsStrict()` → `bool`

Returns whether the minimum value is strictly enforced.

If a minimum value is not strictly enforced, the slider will not let you
change the value below the minimum, but you can set the value to be lower
than the minimum by typing it in, changing it via [hou.Parm.setValue](Parm.html#setValue),
or using the ladder handle.

If it is strictly enforced and you try to change it below the minimum value
using any mechanism, Houdini will set it to the minimum value.

See also the [minValue](IntParmTemplate.html#minValue) method.

Returns whether the minimum value is strictly enforced.

`setMinIsStrict(on)`

Set whether the minimum value is strictly enforced.

See the `minIsStrict` method for more information.

Set whether the minimum value is strictly enforced.

`maxIsStrict()` → `bool`

Return whether the maximum value is strictly enforced.

See the [minIsStrict](IntParmTemplate.html#minIsStrict) method for
more information.

Return whether the maximum value is strictly enforced.

`setMaxIsStrict(on)`

Set whether the maximum value is strictly enforced.

See the `maxIsStrict` method for more information.

Set whether the maximum value is strictly enforced.

`menuItems()` → `tuple` of `str`

Return the tuple of internal menu names. If this integer does not use a
menu, returns an empty tuple.

These internal menu names are not displayed in the UI, but they can be
passed to [hou.Parm.set](Parm.html#set).

Return the tuple of internal menu names.

`setMenuItems(menu_items)`

Set the internal menu names to the given sequence of strings.

See the [menuItems](IntParmTemplate.html#menuItems) method for more
information.

If the new number of menu items is less than the old number, the menu
labels will be shortened and the default value will be modified if it is
out of range.

Set the internal menu names to the given sequence of strings.

`menuLabels()` → `tuple` of `str`

Return the tuple of menu labels displayed in the UI. These labels are
used when this parm template uses a menu.

Return the tuple of menu labels displayed in the UI.

`setMenuLabels(menu_labels)`

Set the menu labels displayed in the UI to the given sequence of strings.

If the number of menu labels is less than the number of menu items,
Houdini uses the internal menu item names for the missing labels. If
the number of labels is more than the number of menu items, Houdini
discards the extra labels.

If you want to change both the menu items and menu labels, be sure to
change the menu items first.

Set the menu labels displayed in the UI to the given sequence of strings.

`iconNames()` → `tuple` of `str`

Return the tuple of icons corresponding to the menu items.
If there are no icons, returns a tuple of empty strings.

These icons are used when this parm template uses a menu.

Return the tuple of icons corresponding to the menu items.

`setIconNames(icon_names)`

Set the icon names to the given sequence of strings.

Set the icon names to the given sequence of strings.

`itemGeneratorScript()` → `str`

Return the script used to generate menu items, or an empty string if
there is no such script.

This script is used when this parm template uses a menu.

Note that if the item generator script language is
[hou.scriptLanguage.Python](scriptLanguage.html "Enumeration of available script languages."), this script may be
either a single-line Python expression or a multi-line body of a Python
function.

Return the script used to generate menu items, or an empty string if
there is no such script.

`setItemGeneratorScript(item_generator_script)`

Set the script used to generate menu items.

See the `itemGeneratorScript` method for more information.

Set the script used to generate menu items.

`itemGeneratorScriptLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the script used to generate menu items, or an empty string if
there is no such script.

Return the script used to generate menu items, or an empty string if
there is no such script.

`setItemGeneratorScriptLanguage(language)`

Set the script language used to generate menu items to a
[hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the `itemGeneratorScriptLanguage` method for more information.

Set the script language used to generate menu items to a
hou.scriptLanguage enum value.

`menuType()` → [hou.menuType](menuType.html "Enumeration of parameter menu types.") enum value

Return the type of menu. See [hou.menuType](menuType.html "Enumeration of parameter menu types.") for more information.

Return the type of menu.

`setMenuType(menu_type)`

Set the type of menu to a [hou.menuType](menuType.html "Enumeration of parameter menu types.") enum value.

See the `menuType` method for more information.

Set the type of menu to a hou.menuType enum value.

`menuUseToken()` → `bool`

Return whether the parameter is set to the token value instead of
the index.

See also the `setMenuUseToken` method.

Return whether the parameter is set to the token value instead of
the index.

`setMenuUseToken(on)`

Set whether the parameter is set to the token value instead of
the index.

See also the `menuUseToken` method.

Set whether the parameter is set to the token value instead of
the index.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.LabelParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.LabelParmTemplate class

Describes a label parameter. Unlike most other parameters, labels do not
store parameter values.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.LabelParmTemplate** |

## Methods 

`__init__(name, label, column_labels=(), is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, tags={})`

Create a new LabelParmTemplate instance.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

column\_labels

See the [setColumnLabels](LabelParmTemplate.html#setColumnLabels)
method for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

Note that the number of components in a label parm template corresponds
to the number of column labels.

Create a new LabelParmTemplate instance.

`columnLabels()` → `tuple` of `str`

Return the tuple of strings of column labels. Normally, label parm
templates do not have any column labels. However, they may have these
extra labels that are displayed in addition to the main label.

Note that the number of components in a label parm template corresponds
to the number of column labels.

Return the tuple of strings of column labels.

`setColumnLabels(column_labels)`

Set the column labels to a sequence of strings.

The parameter editor in the ‹Type Properties Dialog› always has at least
one column label, so if you supply an empty sequence there will be one
column label that is an empty string.

See the [columnLabels](LabelParmTemplate.html#columnLabels) method for
more information.

Set the column labels to a sequence of strings.

`labelParmType()` → [hou.labelParmType](labelParmType.html "Enumeration of label parameter types.")

Returns the label parm type for this parm template.

Returns the label parm type for this parm template.

`setLabelParmType(label_parm_type)`

Sets the label parm type to a [hou.labelParmType](labelParmType.html "Enumeration of label parameter types.") enum value.

Sets the label parm type to a hou.labelParmType enum value.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.MenuParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.MenuParmTemplate class

Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.MenuParmTemplate** |

## Methods 

`__init__(name, label, menu_items, menu_labels=(), default_value=0, icon_names=(), item_generator_script='', item_generator_script_language=None, disable_when=None, menu_type=hou.menuType.Normal, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression="", default_expression_language=hou.scriptLanguage.Hscript, store_default_value_as_string=False, menu_use_token=False, is_button_strip=False, strip_uses_icons=False)`

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

menu\_items

See the [menuItems](MenuParmTemplate.html#menuItems) method
for more information.

menu\_labels

See the [menuLabels](MenuParmTemplate.html#menuLabels) method
for more information.

If this parameter is not given, it defaults to the value of
the `menu_items` parameter.

default\_value

See the [defaultValue](MenuParmTemplate.html#defaultValue) method
for more information.

icon\_names

See the [iconNames](MenuParmTemplate.html#iconNames) method
for more information.

If this parameter is an empty tuple, the menu will not contain icons.

item\_generator\_script

See the
[itemGeneratorScript](MenuParmTemplate.html#itemGeneratorScript)
method for more information.

item\_generator\_script\_language

See the
[itemGeneratorScriptLanguage](MenuParmTemplate.html#itemGeneratorScriptLanguage)
method for more information. If this parameter is `None` it defaults
to [hou.scriptLanguage.Python](scriptLanguage.html "Enumeration of available script languages.").

menu\_type

See the [menuType](MenuParmTemplate.html#menuType) method for more
information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](MenuParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](MenuParmTemplate.html#defaultExpressionLanguage) method for more information.

store\_default\_value\_as\_string

If set to True then the template stores the chosen default string
instead of the default index in dialog scripts and other parameter
formats internal to Houdini.
menu\_use\_token:
See the [menuUseToken](MenuParmTemplate.html#menuUseToken) method
for more information.

is\_button\_strip

See [hou.ParmTemplate.isButtonStrip](ParmTemplate.html#isButtonStrip) for more information.

strip\_uses\_icons

See [hou.ParmTemplate.isIconStrip](ParmTemplate.html#isIconStrip) for more information.

Note that MenuParmTemplates have only one component.

`menuItems()` → `tuple` of `str`

Return the tuple of internal menu names.

These internal menu names are not displayed in the UI, but they can be
passed to [hou.Parm.set](Parm.html#set) and will be returned by
[hou.Parm.evalAsString](Parm.html#evalAsString) for menu parameters.

Return the tuple of internal menu names.

`setMenuItems(menu_items)`

Set the internal menu names to the given sequence of strings.

See the [menuItems](MenuParmTemplate.html#menuItems) method for more
information.

If the new number of menu items is less than the old number, the menu
labels will be shortened and the default value will be modified if it is
out of range.

Set the internal menu names to the given sequence of strings.

`menuLabels()` → `tuple` of `str`

Return the tuple of menu labels displayed in the UI.

Return the tuple of menu labels displayed in the UI.

`setMenuLabels(menu_labels)`

Set the menu labels displayed in the UI to the given sequence of strings.

If the number of menu labels is less than the number of menu items,
Houdini uses the internal menu item names for the missing labels. If
the number of labels is more than the number of menu items, Houdini
discards the extra labels.

If you want to change both the menu items and menu labels, be sure to
change the menu items first.

Set the menu labels displayed in the UI to the given sequence of strings.

`defaultValue()` → `int`

Return the index of the default menu item.

See also the
[defaultValueAsString](MenuParmTemplate.html#defaultValueAsString)
method.

Return the index of the default menu item.

`setDefaultValue(default_value)`

Set the index of the default menu item.

Note that if this index is out of range of the menu item entries, it will be
adjusted. If the menu is driven by a script, i.e. the [itemGeneratorScript](MenuParmTemplate.html#itemGeneratorScript)
is set to a non-empty value, the default value is not adjusted.

Set the index of the default menu item.

`defaultExpression()` → `string`

Return the expression, which when evaluated, returns the index
of the default menu item.

The default expression takes precedence
over the default value. If the default expression is not set
(i.e. an empty string), then the default value is used instead.

Note that the default expression language is needed
to interpret the meaning of the default expression.

Return the expression, which when evaluated, returns the index
of the default menu item.

`setDefaultExpression(default_expression)`

Set the default expression, which when evaluated, returns the index
of the default menu item.

If `default_expression` is the empty string,
then the default expression is unset.

Set the default expression, which when evaluated, returns the index
of the default menu item.

`defaultExpressionLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language.

The default expression language only applies if the default expression
is set. If the default expression is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language.

`setDefaultExpressionLanguage(default_expression_language)`

Set the default expression language.

See the `defaultExpressionLanguage` method for more information.

Set the default expression language.

`defaultValueAsString()` → `str`

Return the internal name of the default menu item.

This method could be implemented as follows:

```
def defaultValueAsString(self):
    return self.menuItems()[self.defaultValue()]
```

Return the internal name of the default menu item.

`iconNames()` → `tuple` of `str`

Return the tuple of icons corresponding to the menu items.
If there are no icons, returns a tuple of empty strings.

Return the tuple of icons corresponding to the menu items.

`setIconNames(icon_names)`

Set the icon names to the given sequence of strings.

Set the icon names to the given sequence of strings.

`itemGeneratorScript()` → `str`

Return the script used to generate menu items, or an empty string if
there is no such script.

Note that if the item generator script language is
[hou.scriptLanguage.Python](scriptLanguage.html "Enumeration of available script languages."), this script may be
either a single-line Python expression or a multi-line body of a Python
function.

Return the script used to generate menu items, or an empty string if
there is no such script.

`setItemGeneratorScript(item_generator_script)`

Set the script used to generate menu items.

See the `itemGeneratorScript` method for more information.

Set the script used to generate menu items.

`itemGeneratorScriptLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the programming language for the script that generates menu items.

Return the programming language for the script that generates menu items.

`setItemGeneratorScriptLanguage(language)`

Set the script language used to generate menu items to a
[hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the `itemGeneratorScriptLanguage` method for more information.

Set the script language used to generate menu items to a
hou.scriptLanguage enum value.

`menuType()` → [hou.menuType](menuType.html "Enumeration of parameter menu types.") enum value

Return the type of menu. Note that some menu types only apply to string
parameters with menus, so the meaningful menu types for MenuParmTemplates
are [hou.menuType.Normal](menuType.html "Enumeration of parameter menu types.") (for standard menus) and
[hou.menuType.Mini](menuType.html "Enumeration of parameter menu types.") for menus that only display a dropdown
arrow. See [hou.menuType](menuType.html "Enumeration of parameter menu types.") for more information.

Return the type of menu.

`setMenuType(menu_type)`

Set the type of menu to a [hou.menuType](menuType.html "Enumeration of parameter menu types.") enum value.

See the `menuType` method for more information.

Set the type of menu to a hou.menuType enum value.

`menuUseToken()` → `bool`

Return whether the parameter is set to the token value instead of
the index.

See also the `setMenuUseToken` method.

Return whether the parameter is set to the token value instead of
the index.

`setMenuUseToken(on)`

Set whether the parameter is set to the token value instead of
the index.

See also the `menuUseToken` method.

Set whether the parameter is set to the token value instead of
the index.

`setAsMenu()`

Turn back the parameter to a default menu drop down.

See also the `setAsButtonStrip`, `setAsIconStrip` methods.

Turn back the parameter to a default menu drop down.

`isMenu()` → `bool`

Return whether the parameter is set to use the drop down menu widget.

Return whether the parameter is set to use the drop down menu widget.

`setAsButtonStrip()`

Set the parameter to use a Button Strip widget.

See also the `setAsMenu`, `setAsIconStrip` methods.

Set the parameter to use a Button Strip widget.

`isButtonStrip()` → `bool`

Return whether the parameter is set to use the button strip widget.

Return whether the parameter is set to use the button strip widget.

`setAsIconStrip()`

Set the parameter to use a Icon Strip widget.

See also the `setAsMenu`, `setAsButtonStrip` methods.

Set the parameter to use a Icon Strip widget.

`isIconStrip()` → `bool`

Return whether the parameter is set to use the icon strip widget.

Return whether the parameter is set to use the icon strip widget.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.ParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.ParmTemplate class

Describes a parameter tuple (its name, type, etc.). This is base class for
all parameter templates.

|  |  |
| --- | --- |
| Inheritance | - **hou.ParmTemplate**   - [hou.ButtonParmTemplate](ButtonParmTemplate.html)   - [hou.DataParmTemplate](DataParmTemplate.html)   - [hou.FloatParmTemplate](FloatParmTemplate.html)   - [hou.FolderParmTemplate](FolderParmTemplate.html)   - [hou.FolderSetParmTemplate](FolderSetParmTemplate.html)   - [hou.IntParmTemplate](IntParmTemplate.html)   - [hou.LabelParmTemplate](LabelParmTemplate.html)   - [hou.MenuParmTemplate](MenuParmTemplate.html)   - [hou.RampParmTemplate](RampParmTemplate.html)   - [hou.SeparatorParmTemplate](SeparatorParmTemplate.html)   - [hou.StringParmTemplate](StringParmTemplate.html)   - [hou.ToggleParmTemplate](ToggleParmTemplate.html) |

ParmTemplates are most often used when describing a parameter in a digital
asset definition’s parameter interface or when describing an individual
node’s parameter layout (including its spare parameters). A ParmTemplate
describes a parameter and the type of data it holds, but it does not store the
current value of a parameter; only [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects actually store parameter values. You can think of
a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") as an instance of a ParmTemplate. For example,
the `"t"` parm tuple on geometry objects can be described by a
[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.") – it has a label of `"Transform"`, a data type of
[hou.parmData.Float](parmData.html#Float), 3 components, a naming scheme of
[hou.parmNamingScheme.XYZW](parmNamingScheme.html#XYZW), etc. Each geometry object node has a
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") named `"t"` that uses this ParmTemplate.

Note that ParmTemplate objects are just data containers, and they have no
live relationship with objects in Houdini. For example, a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.")
object corresponds directly to a node in Houdini, and if the node is renamed
in Houdini [hou.Node.name](Node.html#name) will return the new name. ParmTemplates,
on the other hand, do not have a live relationship. Creating a ParmTemplate
based on a spare parameter or asset definition parameter will simply copy the
information into the ParmTemplate object, and modifying the object will
not affect the spare parameter/asset parameter.

Note also that ParmTemplate objects are always instances of a subclass of this
class, so you cannot construct an instance of this class directly.

To manipulate the parameters of a digital asset, you can retrieve the asset’s
current set of ParmTemplates into a [hou.ParmTemplateGroup](ParmTemplateGroup.html "A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.") using
[hou.HDADefinition.parmTemplateGroup](HDADefinition.html#parmTemplateGroup). You can then modify the group,
adding parameters to it and replacing parameters in it, and save the group
back to the asset definition with [hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup).
Similarly, you can change a node’s parameter layout with
[hou.OpNode.parmTemplateGroup](OpNode.html#parmTemplateGroup) and [hou.OpNode.setParmTemplateGroup](OpNode.html#setParmTemplateGroup).

You can also ask a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") for its ParmTemplate in order to find
out information about the parameter, such as allowed ranges of values, the
label displayed to the user in the parameter pane, the parameter’s popup
help, etc.

## Methods 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.ParmTemplateGroup

_Kind: unknown_



[hou](index.html)

# hou.ParmTemplateGroup class

A group of parameter templates used to represent the parameter layout of
a node or the parameters in a digital asset definition.

This class stores a group of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects. You can create an
empty group, create a group from a sequence of parm templates, or create a
group from the parameter definitions of a digital asset or from a particular
node’s current parameter layout. Similarly, you can set an asset’s parameters
or a node’s parameter interface to the contents of a parameter group.

You can get an asset’s parm templates with
[hou.HDADefinition.parmTemplateGroup](HDADefinition.html#parmTemplateGroup) and set them with
[hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup). Similarly, you can get an
individual node’s parameter definition with [hou.OpNode.parmTemplateGroup](OpNode.html#parmTemplateGroup)
and set it with [hou.OpNode.setParmTemplateGroup](OpNode.html#setParmTemplateGroup). When setting a node’s
parameter interface, any parms that are not in the node’s type’s set of parms
will be added as spare parameters. Similarly, if parameters in the node’s type
are not present in the group, they will be automatically added at the end
and made invisible. Also, if they exist but the types, labels, looks, naming
schemes, etc are different, Houdini will discard all changes you attempt to
make to these reserved parameters except for visibility settings.

It is important to understand the difference between folder parm templates and
folder set parm templates when using ParmTemplateGroups. Folder sets
correspond directly to [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects – there is one parm tuple
(that contains one parm) for each set of folders, and changing the value
of that parm changes which folder is displayed. Individual Folders, on the
other hand, do not directly correspond to [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects, but they
are used in Houdini’s ‹Type Properties› dialog and they make it easy to add
individual folders and control which parameters are inside a folder.
Unlike a [hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders."), a [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") stores
the set of parm templates inside that folder. When a node or definition’s
parameters are set to the contents of a parm template group, the folder sets
are determined and the parm tuple name for the set is the name of the first
folder in that set. The names of the other folders in the set are not used.

ParmTemplateGroups use folder parm templates instead of folder set parm
templates. Attempting to add a FolderSetParmTemplate to a group will raise
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes."). Asking a parm tuple for its parm template, on the
other hand, may return a folder set but will never return a folder.
Previously, folder parameter templates and parm template groups did not exist,
so the only way to add folders were with special methods like
[hou.HDADefinition.addParmFolder](HDADefinition.html#addParmFolder) and [hou.OpNode.addSpareParmFolder](OpNode.html#addSpareParmFolder).
Now that that they exist, you may create folders by passing folder parm
templates to [hou.HDADefinition.addParmTuple](HDADefinition.html#addParmTuple) and
[hou.OpNode.addSpareParmTuple](OpNode.html#addSpareParmTuple). However, using parm template groups is
preferred over calling these methods.

Note that folder parm templates are also used to represent multiparm blocks,
much like the ‹Type Properties› dialog does. The folder parm template’s
[hou.folderType](folderType.html "Enumeration of folder types for FolderParmTemplates.") determines whether it is a folder or a multiparm block.
Unlike folder parm templates, which do not correspond directly to parameter
instances, a multiparm parm template does correspond to an integer parameter
that controls the number of instances of the multiparm.

Note

ParmTemplateGroups store their own copy of the parm templates. Asking for the parm templates in a group will return a copy of the parm templates; modifying those copies will not change the contents of the group. For example, to change a parameter in a group you cannot simply call [find](ParmTemplateGroup.html#find) and modify the [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") it returned. Instead, you must call [replace](ParmTemplateGroup.html#replace) after making modifications to the parameter.

Parm template copies returned by the the ParmTemplateGroup can be used as arguments to methods that accept parm templates as layout placeholders (i.e. [insertBefore](ParmTemplateGroup.html#insertBefore), [insertAfter](ParmTemplateGroup.html#insertAfter), [appendToFolder](ParmTemplateGroup.html#appendToFolder), etc.). However, changes made to the ParmTemplateGroup will invalidate any previously returned parm template copies as layout placeholders. In that case, you need to obtain new parm template copies from the group.

## Methods 

`__init__(parm_templates=())`

Create a new group from an optional sequence of parm templates. If none
are passed in, the new group will be empty.

Because groups and folder parm templates can both be constructed using
a sequence of contained parm templates, it is possible to construct a
parm template group with parameters inside folders using a single
expression. The following example creates a group with two folders
and with parameters inside each of those folders:

```
>>> group = hou.ParmTemplateGroup((
... hou.FolderParmTemplate("folder", "Physical", (
...     hou.FloatParmTemplate("mass", "Mass", 1),
...     hou.FloatParmTemplate("density", "Density", 1),
... )),
... hou.FolderParmTemplate("folder", "Divisions", (
...     hou.FloatParmTemplate("divisions", "Divisions", 3),
...     hou.ToggleParmTemplate("laser", "Laser Scan", default_value=True),
... )),
... ))
>>> group.entries()
(<hou.FolderParmTemplate name='folder' label='Physical' folder_style=Tabs>,
<hou.FolderParmTemplate name= 'folder' label='Divisions' folder_style=Tabs>)
>>> group.entries()[0].parmTemplates()[0]
<hou.FloatParmTemplate name='mass' label='Mass' length=1 naming_scheme=XYZW look=Regular default_value=(0,)>
>>> group.entriesWithoutFolders()
(<hou.FloatParmTemplate name='mass' label='Mass' length=1 naming_scheme=XYZW look=Regular default_value=(0,)>,
 <hou.FloatParmTemplate name='density' label='Density' length=1 naming_scheme=XYZW look=Regular default_value=(0,)>,
  <hou.FloatParmTemplate name='divisions' label='Divisions' length=3 naming_scheme=XYZW look=Regular default_value=(0,0,0)>,
   <hou.ToggleParmTemplate name='laser' label='Laser Scan' default_value=True>)
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if any of the parm templates in the
sequence are [hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.") objects.

Create a new group from an optional sequence of parm templates.

`find(name)` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") or `None`

Search in this group for a parm template whose name matches the specified
one. Return a copy of the parm template or `None` if no match was found.

Note that this function returns a copy of the parm template stored in this
group. Modifying the copy will not affect the parameters in this group.
The following example shows how to use the `find` and `replace` methods to
modify the `"pos"` parm template in the group:

```
>>> parm_template = group.find("pos")
>>> parm_template.setLabel("Position")
>>> group.replace("pos", parm_template)
```

If you created the group from existing parameters, folder parm templates in
the same folder set will share the same name, so searching for a folder
using this method may return the first folder in the folder set. To
instead search for a folder by its folder label, use
[findFolder](ParmTemplateGroup.html#findFolder).

Note that, in general, the group does not prevent you from adding two
parameters with the same name. In this case, searching for a parameter
with this name will return the first one. Note, though, that when
when setting this group to a node or asset definition’s parms, either
the duplicate parameters will be renamed on an exception will be raised.
See the `rename_conflicting_parms` parameter to
[hou.HDADefinition.setParmTemplateGroup](HDADefinition.html#setParmTemplateGroup) for more information.

Search in this group for a parm template whose name matches the specified
one.

`findIndices(name_or_parm_template)` → tuple of `int`

Search in this group for a parm template and return a tuple of integers
corresponding to the indices of the parm in the group. Return an empty
tuple if no match was found.

`name_or_parm_template`

Either the name of the parm template or another [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")
object to compare against when searching for a match.

If the parm template was found and it is not inside any folders, the
result tuple will contain a single integer with the index of the parm
template. Otherwise, the first entry will be the index of a folder inside
the group, the next will be an index of a folder inside that folder, and
so on until the last index is an index of a parm template inside a folder.

See also
[findIndicesForFolder](ParmTemplateGroup.html#findIndicesForFolder).

Search in this group for a parm template and return a tuple of integers
corresponding to the indices of the parm in the group.

`findFolder(label_or_labels)` → [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") or `None`

Search in this group for a folder parm template with the given label.
Return a copy of the [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") or `None` if the
folder wasn’t found.

`label_or_labels`

Either a string containing the folder’s label or a tuple of strings
containing the labels of containing folders as well as the folder’s
label.

Note that a folder parm template’s label is what appears in the interface
in the parameter dialog. The folder parm template’s name is used to
determine the name of the parm tuple for the folder set, if the folder is
the first in the folder set. See the documentation for this class for
more information.

Search in this group for a folder parm template with the given label.

`findIndicesForFolder(label_or_labels)` → tuple of `int`

Search in this group for a folder parm template with the given label.
Return an empty tuple if no match was found.

See [findFolder](ParmTemplateGroup.html#findFolder) for a description of
the parameter and [findIndices](ParmTemplateGroup.html#findIndices) for a
description of the return value.

Note that this method does not accept a parm template. However, if you
have a folder parm template and want to find its indices, simply call
[findIndices](ParmTemplateGroup.html#findIndices) on the folder parm
template.

Search in this group for a folder parm template with the given label.

`entryAtIndices(indices)` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Given a sequence of integer indices return a copy of the
[hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") object at that location. The indices are of
the format returned by [findIndices](ParmTemplateGroup.html#findIndices).

Like the [hou.ParmTemplate.find](ParmTemplate.html#find) and [hou.ParmTemplate.entries](ParmTemplate.html#entries)
methods, this method returns a copy of the parm template stored inside
this group. Modifying the copied parm template will not affect the
contents of this group. Use [replace](ParmTemplateGroup.html#replace) to
change a parm template.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the indices are invalid, including when
the indices sequence is empty.

This method could be implemented as follows:

```
def entryAtIndices(self, indices):
    if len(indices) == 0:
        raise hou.OperationFailed("Invalid indices")
    parm_template = self.entries()[indices[0]]

    # If there are multiple indices then we should have just looked up
    # a folder parm template.
    for index in indices[1:]:
        parm_template = parm_template.parmTemplates()[index]
    return parm_template
```

Given a sequence of integer indices return a copy of the
hou.ParmTemplate object at that location.

`containingFolder(name_or_parm_template)` → [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

Return a copy of the [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") in this group containing
a parm template.

`name_or_parm_template`

Either the name of the parm template or another [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")
object to compare against when searching for a match.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parameter is not inside the
group or is not inside a folder.

Return a copy of the hou.FolderParmTemplate in this group containing
a parm template.

`containingFolderIndices(name_or_parm_template_or_indices)` → tuple of `int`

Return the indices of the folder in this group containing a given parm
template. Return an empty tuple if no match was found.

See [replace](ParmTemplateGroup.html#replace) for a description of the
parameter and [findIndices](ParmTemplateGroup.html#findIndices) for a
description of the return value.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parameter is not inside the
group or is not inside a folder.

Return the indices of the folder in this group containing a given parm
template.

`entries()` → tuple of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a tuple containing copies of the parm templates inside this group.

Note that folders are returned as [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") objects,
and each folder parm template contains the parm templates inside it.
Use [hou.FolderParmTemplate.parmTemplates](FolderParmTemplate.html#parmTemplates) to access the elements in
a folder.

The following example creates a function named `allParmTemplates` that
returns a single sequence of parm templates, including folders, for
all parm templates in the group:

```
def allParmTemplates(group_or_folder):
    for parm_template in group_or_folder.parmTemplates():
        yield parm_template

    # Note that we don't want to return parm templates inside multiparm
    # blocks, so we verify that the folder parm template is actually
    # for a folder.
        if (parm_template.type() == hou.parmTemplateType.Folder and
        parm_template.isActualFolder()):
            for sub_parm_template in allParmTemplates(parm_template):
                yield sub_parm_template
```

See also the [parmTemplates](ParmTemplateGroup.html#parmTemplates)
method.

Return a tuple containing copies of the parm templates inside this group.

`parmTemplates()` → tuple of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

This method is simply an alias for the
[entries](ParmTemplateGroup.html#entries) method.

It makes it easier to search down through a parm template group for items
nested in folders, since the [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") class also has
a method named `parmTemplates`. The following example shows how to look
up the labels for a folder parameter given its indices:

```
def folderLabels(parm_template_group, indices):
    container = parm_template_group
    result = []
    for index in indices:
        container = container.parmTemplates()[index]
        result.append(container.label())
    return result
```

This method is simply an alias for the
entries method.

`entriesWithoutFolders()` → tuple of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a tuple containing all the non-folder parm templates inside this
group. The output is the flattened set of parm templates in the group,
and includes the non-folder parms inside folders.

Like [entries](ParmTemplateGroup.html#entries), this method returns a copy
of the parm templates inside this group.

Note that this function does not return parm templates for entries inside
multiparm blocks.

Also see the [entries](ParmTemplateGroup.html#entries) method for the
example function `allParmTemplates`.

Return a tuple containing all the non-folder parm templates inside this
group.

`replace(name_or_parm_template_or_indices, parm_template)`

Replace a parm template inside this group with another parm template.

`name_or_parm_template_or_indices`

Either the name of the parm template being replaced, a copy of the parm
template, or a tuple of integer indices that identify the parm template
and any containing folders.

This method changes the contents of this group. Note that it stores a
copy of the parm template in the group, so future changes to the parm
template passed in will not affect the group.

See the [find](ParmTemplateGroup.html#find) method for a simple example
of how to use this method.

Note that parm templates for reserved parameters (for example, the
transform parameters in object-level digital assets) can be replaced
in the parm template group, but all aspects of reserved parameters except
for their visibility and join settings will be restored to their defaults
when you save this group to a node or asset definition.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parm template doesn’t exist.

Replace a parm template inside this group with another parm template.

`insertBefore(name_or_parm_template_or_indices, parm_template)`

Insert a parm template inside this group before an existing one. The
new parm template will be in the same folder as the existing one.

See [replace](ParmTemplateGroup.html#replace) for a description of the
name/parm template/indices parameter.

Use [appendToFolder](ParmTemplateGroup.html#appendToFolder) to add an
entry to a empty folder. Use [append](ParmTemplateGroup.html#append) to
add an entry to an empty parm template group.

Insert a parm template inside this group before an existing one.

`insertAfter(name_or_parm_template_or_indices, parm_template)`

Insert a parm template inside this group after an existing one. The
new parm template will be in the same folder as the existing one.

See [replace](ParmTemplateGroup.html#replace) for a description of the
name/ parm template/indices parameter.

Use [appendToFolder](ParmTemplateGroup.html#appendToFolder) to add an
entry to a empty folder. Use [append](ParmTemplateGroup.html#append) to
add an entry to an empty parm template group.

Insert a parm template inside this group after an existing one.

`append(parm_template)`

Add a parm template after all existing parm templates, outside of
any folder.

See also [appendToFolder](ParmTemplateGroup.html#appendToFolder).

Add a parm template after all existing parm templates, outside of
any folder.

`addParmTemplate(parm_template)`

This method is simply an alias for the
[append](ParmTemplateGroup.html#append) method.

It makes it easier to treat parm template groups and
[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") objects uniformly, since
[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.") has an
[addParmTemplate](FolderParmTemplate.html#addParmTemplate) method.

This method is simply an alias for the
append method.

`appendToFolder(label_or_labels_or_parm_template_or_indices, parm_template)`

Add a parm template to the bottom of an existing folder.

Note that you cannot add to a folder by simply looking up the folder parm
template and calling [hou.FolderParmTemplate.addParmTemplate](FolderParmTemplate.html#addParmTemplate) on it,
because asking for a folder will return a deep copy. The parm templates
inside the copied folder will be separate from those inside this group,
and modifying the folder will not affect the group. Consider the following
example:

```
>>> folder = group.findFolder("Transform")
# "folder" now has its own copy of the parms inside it.
>>> folder.addParmTemplate(new_parm_template)
# "folder"'s parm templates are updated, but the group's parm templates are
# unchanged.

>>> group.appendToFolder(folder, new_parm_template)
# The group is modified.  "folder"'s contents are unchanged.
```

Add a parm template to the bottom of an existing folder.

`remove(name_or_parm_template_or_indices)`

Remove a parm template from the group. Note that if you remove a folder,
all of the parm templates in the folder are also removed.

See [replace](ParmTemplateGroup.html#replace) for a description of the
name/parm template/indices parameter.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the parm template could not be found.

Remove a parm template from the group.

`hide(name_or_parm_template_or_indices, on)`

Hide a parameter by making it invisible. The parameter still exists in
the group, but parameter dialogs will not display it.

See [replace](ParmTemplateGroup.html#replace) for a description of the
name/parm template/indices parameter.

This method could be implemented as follows:

```
def hide(self, name_or_parm_template_or_indices, on):
    parm_template = self.find(name_or_parm_template_or_indices)
    parm_template.hide(on)
    self.replace(name_or_parm_template_or_indices, parm_template)
```

See also [hideFolder](ParmTemplateGroup.html#hideFolder) and
[hou.ParmTemplate.hide](ParmTemplate.html#hide).

Hide a parameter by making it invisible.

`hideFolder(label_or_labels, on)`

Hide a folder and all the parameters in it.

You may pass in either a string containing a single folder name or
a sequence of strings to identify a nested folder. For example,
the sequence `("Render", "Dicing")` identifies the `Dicing` folder inside
the `Render` folder. The folder is hidden if `on` is `True` and unhidden
if it is `False`.

The following example hides the Transform parameter in a geometry object:

```
>>> group = geo_node.parmTemplateGroup()
>>> group.hideFolder("Transform", True)
>>> geo_node.setParmTemplateGroup(group)
```

The following example hides the Dicing folder inside the Render folder
on a geometry object:

```
>>> group = geo_node.parmTemplateGroup()
>>> group.hideFolder(("Render", "Dicing"), True)
>>> geo_node.setParmTemplateGroup(group)
```

This method could be implemented as follows:

```
def hideFolder(self, label_or_labels, on):
    self.hide(self.findFolder(label_or_labels), on)
```

See also [hide](ParmTemplateGroup.html#hide).

Hide a folder and all the parameters in it.

`isHidden(name_or_parm_template_or_indices)` → `bool`

Return whether the given parameter is itself hidden or lies inside
a hidden folder.

See [replace](ParmTemplateGroup.html#replace) for a description of the
name/parm template/indices parameter.

Note that if the parameter is inside a hidden folder but the parameter is
not marked as hidden, calling [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden)
on the parm template will return `False`, while this method will return
`True`.

Return whether the given parameter is itself hidden or lies inside
a hidden folder.

`isFolderHidden(label_or_labels)` → `bool`

Return whether a folder or one of its containing folders is hidden.

Note that if a folder is inside a hidden folder but this folder is
not marked as hidden, calling [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden)
on the folder parm template will return `False`, while this method will
return `True`.

You may pass in either a string containing a single folder name or
a sequence of strings to identify a nested folder. For example,
the sequence `("Render", "Dicing")` identifies the `Dicing` folder inside
the `Render` folder. The folder is hidden if `on` is `True` and unhidden
if it is `False`.

Return whether a folder or one of its containing folders is hidden.

`clear()`

Remove all parm templates from this group.

Remove all parm templates from this group.

`asDialogScript(rename_conflicting_parms=False, full_info=False, script_name=None, script_label=None, script_tags={})` → `str`

Return a string containing the dialog script file contents corresponding
to this parm template group.

Houdini saves parameter definitions in this format when saving digital
asset definitions (in the `DialogScript` section of the digital asset) and
when saving parameter layouts of nodes.

The default behavior for reserved parameters is to output `baseparm`
tokens for reserved parameters so that it is resistant to changes in their
definition. To change this, use `full_info=True`.

The `script_name`, `script_label` and `script_tags` parameters specify
additional data that is saved to the dialog script header as the `name`,
`label`, and `parmtag` options respectively. The `script_tags` dictionary
should map strings to strings. Each entry is saved to the dialog script as
a separate `parmtag`. The interpretation of these additional header
elements depends on where this dialog script is being used. When used to
provide the parameter definitions for an HDA, these elements are ignored.
But when using the dialog script as a source of render properties, these
additional elements will be used to filter and categorize the properties
in the Edit Parameter Interface window.

Return a string containing the dialog script file contents corresponding
to this parm template group.

`setToDialogScript(dialog_script)`

Set the contents of this group to match the parameters defined by the
given dialog script string.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if there is an error in the dialog script
contents.

Set the contents of this group to match the parameters defined by the
given dialog script string.

`asCode(function_name=None, variable_name=None)` → `str`

Return Python code that will recreate this group.

`function_name`

If not `None`, the returned code will create a Python function.

`variable_name`

The name of the variable that will be assigned the newly-created
parm template group.

Return Python code that will recreate this group.

`sourceNode()` → [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") or `None`

Return the node that the parameter template group was generated from.
If the group was not generated from a node, then return None.

Raises [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.") if the source node has been destroyed.

Return the node that the parameter template group was generated from.

`sourceNodeType()` → [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") or `None`

Return the node type that the parameter template group was generated from.
If the group was not generated from a node type, then return None.

Raises [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.") if the source node type has been
destroyed.

Return the node type that the parameter template group was generated from.

`name()` → `str`

Return the internal name recorded to this object, either through a call to
`setName`, or loaded from a dialog script using the `setToDialogScript`
method.

Return the internal name recorded to this object, either through a call to
setName, or loaded from a dialog script using the setToDialogScript
method.

`setName(name)`

Set the internal name for this parameter group. This information is written
to the output of `asDialogScript` if the `script_name` parameter is left at
the default value of `None`.

Set the internal name for this parameter group.

`label()` → `str`

Return the label recorded to this object, either through a call to
`setLabel`, or loaded from a dialog script using the `setToDialogScript`
method.

Return the label recorded to this object, either through a call to
setLabel, or loaded from a dialog script using the setToDialogScript
method.

`setLabel(label)`

Set the label for this parameter group. This information is written
to the output of `asDialogScript` if the `script_label` parameter is left at
the default value of `None`.

Set the label for this parameter group.

---

# hou.RampParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.RampParmTemplate class

Parameter template for a ramp parameter.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.RampParmTemplate** |

## Methods 

`__init__(name, label, ramp_parm_type, default_value=2, default_basis=None, show_controls=True, color_type=None, disable_when=None, is_hidden=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression_language=hou.scriptLanguage.Hscript)`

Construct a new RampParmTemplate.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

ramp\_parm\_type

See the [parmType](RampParmTemplate.html#parmType) method
for more information.

default\_value

The default number of ramp keys in new ramp parameter instances. See
the [defaultValue](RampParmTemplate.html#defaultValue) method for
more information.

default\_basis

See the [defaultBasis](RampParmTemplate.html#defaultBasis) method
for more information. If this parameter is not specified it defaults
to [hou.rampBasis.Linear](rampBasis.html "Enumeration of ramp interpolation types.").

The following example uses a Catmull-Rom basis:

```
r = hou.RampParmTemplate(
    "myRamp", "My Ramp", hou.rampParmType.Color,
    default_basis=hou.rampBasis.CatmullRom)
```

show\_controls

See the [showsControls](RampParmTemplate.html#showsControls) method
for more information.

color\_type

See the [colorType](RampParmTemplate.html#colorType) method
for more information. If this parameter is not specified it defaults
to [hou.colorType.RGB](colorType.html "Enumeration of color spaces.").

The following example uses an L\*a\*b\* color space:

```
r = hou.RampParmTemplate(
    "myRamp", "My Ramp", hou.rampParmType.Color,
    color_type=hou.colorType.LAB)
```

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](RampParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](RampParmTemplate.html#defaultExpressionLanguage) method for more information.

Construct a new RampParmTemplate.

`defaultValue()` → `int`

Return this is the default number of ramp keys in new ramp parameter
instances.

Return this is the default number of ramp keys in new ramp parameter
instances.

`setDefaultValue(default_value)`

Set the default number of ramp keys to be used in new ramp parameter
instances.

Set the default number of ramp keys to be used in new ramp parameter
instances.

`defaultExpression()` → `string`

Return the expression, which when evaluated, returns the number
of ramp keys to be used in new ramp parameter instances.

The default expression takes precedence
over the default value. If the default expression is not set
(i.e. an empty string), then the default value is used instead.

Note that the default expression language is needed
to interpret the meaning of the default expression.

Return the expression, which when evaluated, returns the number
of ramp keys to be used in new ramp parameter instances.

`setDefaultExpression(default_expression)`

Set the default expression, which when evaluated, returns the number
of ramp keys to be used in new ramp parameter instances.

If `default_expression` is the empty string,
then the default expression is unset.

Set the default expression, which when evaluated, returns the number
of ramp keys to be used in new ramp parameter instances.

`defaultExpressionLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language.

The default expression language only applies if the default expression
is set. If the default expression is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language.

`setDefaultExpressionLanguage(default_expression_language)`

Set the default expression language.

See the `defaultExpressionLanguage` method for more information.

Set the default expression language.

`showsControls()` → `bool`

Return whether new instances of this ramp parameter have the controls
expanded by default. The user may later expand or collapse the ramp
controls on the parameter.

Return whether new instances of this ramp parameter have the controls
expanded by default.

`setShowsControls(on)`

Set whether new instances of this ramp parameter have the controls
expanded by default.

Set whether new instances of this ramp parameter have the controls
expanded by default.

`parmType()` → [hou.rampParmType](rampParmType.html "Enumeration of ramp types.") enum value

Returns the type of this ramp parameter template. Ramps may evaluate to
either a float or a color.

Returns the type of this ramp parameter template.

`setParmType(ramp_parm_type)`

Set the type of this ramp to a [hou.rampParmType](rampParmType.html "Enumeration of ramp types.") enum value.

Set the type of this ramp to a hou.rampParmType enum value.

`defaultBasis()` → [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") enum value

The basis function used to control how values are interpolated between
ramp keys. This value may be `None` to denote
[hou.rampBasis.Linear](rampBasis.html "Enumeration of ramp interpolation types."). This is merely a convenience
wrapper for the ramp parameter specific tag and a value of None means that
the tag does not exist.

See [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") for more information.

The basis function used to control how values are interpolated between
ramp keys.

`setDefaultBasis(ramp_basis)`

Set the basis function used to control how values are interpolated between
ramp keys. `ramp_basis` is a [hou.rampBasis](rampBasis.html "Enumeration of ramp interpolation types.") enum value.
This is a convenience wrapper for the creating ramp parameter specific tag.

Set the basis function used to control how values are interpolated between
ramp keys.

`colorType()` → [hou.colorType](colorType.html "Enumeration of color spaces.") enum value

The color space in which to interpolate color ramp keys.

See [hou.colorType](colorType.html "Enumeration of color spaces.") for more information on color spaces.

The color space in which to interpolate color ramp keys.

`setColorType(color_type)`

Set the color space in which to interpolate color ramp keys to a
[hou.colorType](colorType.html "Enumeration of color spaces.") enum value.

Set the color space in which to interpolate color ramp keys to a
hou.colorType enum value.

`parmTemplates()` → tuple of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a tuple of copies of the ramp instance parm templates.

Return a tuple of copies of the ramp instance parm templates.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.SeparatorParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.SeparatorParmTemplate class

Template for a separator parameter. Separators are just lines
between parameters and do not store any parameter values.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.SeparatorParmTemplate** |

## Methods 

`__init__(name, is_hidden=False, tags={})`

Creates a new SeparatorParmTemplate instance.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

Creates a new SeparatorParmTemplate instance.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.StringParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.StringParmTemplate class

Describes a parameter tuple containing string values. These values can
be arbitrary strings or references to files or nodes

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.StringParmTemplate** |

Note that string parameters may also be menu parameters. String parameters
with menus are different from [hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.") objects because
menu parm templates evaluate to integers.

## Methods 

`__init__(name, label, num_components, default_value=(), naming_scheme=hou.parmNamingScheme.Base1, string_type=hou.stringParmType.Regular, file_type=hou.fileType.Any, menu_items=(), menu_labels=(), icon_names=(), item_generator_script=None, item_generator_script_language=None, menu_type=hou.menuType.Normal, disable_when=None, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression=(), default_expression_language=())`

Construct a new StringParmTemplate.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.

num\_components

See [hou.ParmTemplate.numComponents](ParmTemplate.html#numComponents) for more information.

default\_value

See the [defaultValue](StringParmTemplate.html#defaultValue) method
for more information.

string\_type

See the [stringType](StringParmTemplate.html#stringType) method
for more information. This parameter determines whether the parm
template is for arbitrary strings, node references, or file references.

file\_type

See the [fileType](StringParmTemplate.html#fileType) method
for more information. This parameter determines the file type
when `string_type` is [hou.stringParmType.FileReference](stringParmType.html#FileReference).

look

See [hou.ParmTemplate.look](ParmTemplate.html#look) for more information.

naming\_scheme

See [hou.ParmTemplate.namingScheme](ParmTemplate.html#namingScheme) for more information.

menu\_items

See the [menuItems](StringParmTemplate.html#menuItems) method
for more information. Note that `num_components` must be `1` if
menu items are supplied.

menu\_labels

See the [menuLabels](StringParmTemplate.html#menuLabels) method
for more information.

If this parameter is not given, it defaults to the value of
the `menu_items` parameter.

icon\_names

See the [iconNames](StringParmTemplate.html#iconNames) method
for more information.

If this parameter is an empty tuple, the menu will not contain icons.

item\_generator\_script

See the
[itemGeneratorScript](StringParmTemplate.html#itemGeneratorScript)
method for more information. for more information. Note that
`num_components` must be `1` if a script is given.

item\_generator\_script\_language

See the
[itemGeneratorScriptLanguage](StringParmTemplate.html#itemGeneratorScriptLanguage)
method for more information. If this parameter is `None` it defaults
to [hou.scriptLanguage.Python](scriptLanguage.html "Enumeration of available script languages.").

menu\_type

See the [menuType](StringParmTemplate.html#menuType) method for more
information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](StringParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](StringParmTemplate.html#defaultExpressionLanguage) method for more information.

Construct a new StringParmTemplate.

`defaultValue()` → tuple of `str`

Return the default value for new parameter instances.

The number of strings in the return value is the same as the number of
components in the parm template.

Return the default value for new parameter instances.

`setDefaultValue(tuple_of_default_values)`

Set the default value for new parameter instances to a sequence of strings.

See the `defaultValue` method for more information. Note that if the
number of strings in the sequence is different from the number of
components in the parm template, any extra values will be discarded and any
missing values will become the last value in the sequence or an empty
string if the sequence is empty.

Set the default value for new parameter instances to a sequence of strings.

`defaultExpression()` → tuple of strings

Return the default expression for new parameter instances.

The default expression takes precedence over the default value.
If a component has no default expression (i.e. an empty string),
then the default value is used for new parameter instances.

Note that the default expression language is needed
to interpret the meaning of the default expression.

Return the default expression for new parameter instances.

`setDefaultExpression(tuple_of_default_expressions)`

Set the default expression for new parameter instances to a sequence
of strings.

See the [hou.StringParmTemplate.defaultExpression](StringParmTemplate.html#defaultExpression) method
for more information. Note that if the number of strings in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing
expressions will become the empty string.

Set the default expression for new parameter instances to a sequence
of strings.

`defaultExpressionLanguage()` → tuple of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language for new parameter instances.

The default expression language only applies if the default expression
is set. If the default expression of a component is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language for new parameter instances.

`setDefaultExpressionLanguage(tuple_of_default_expression_languages)`

Set the default expression language for new parameter instances
to a sequence of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values.

See the `defaultExpressionLanguage` method for more information.
Note that if the number of [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") values in the sequence
is different from the number of components in the parm template,
any extra values will be discarded and any missing expression languages
will become [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Set the default expression language for new parameter instances
to a sequence of hou.scriptLanguage values.

`stringType()` → [hou.stringParmType](stringParmType.html "Enumeration of string parameter types.") enum value

Return the type of this string parameter. This type determines whether
the parameter has special selection controls to choose a file path or
the paths to one or more nodes.

See [hou.stringParmType](stringParmType.html "Enumeration of string parameter types.") for more information.

Return the type of this string parameter.

`setStringType(string_type)`

Set the type of this string parameter to a [hou.stringParmType](stringParmType.html "Enumeration of string parameter types.") enum
value.

See the `stringType` method for more information.

Set the type of this string parameter to a hou.stringParmType enum
value.

`fileType()` → [hou.fileType](fileType.html "Enumeration of file types.") enum value

Return the file type of this string parameter. The file type applies
only when stringType() == [hou.stringParmType.FileReference](stringParmType.html#FileReference). Only
[hou.fileType.Any](fileType.html#Any), [hou.fileType.Image](fileType.html#Image), and
[hou.fileType.Geometry](fileType.html#Geometry) are supported by dialog scripts.

See [hou.fileType](fileType.html "Enumeration of file types.") for more information.

Return the file type of this string parameter.

`setFileType(file_type)`

Set the type of this string parameter to a [hou.fileType](fileType.html "Enumeration of file types.") enum
value.

See the `fileType` method for more information.

Set the type of this string parameter to a hou.fileType enum
value.

`menuItems()` → `tuple` of `str`

Return the tuple of internal menu names. If this string does not use a
menu, returns an empty tuple.

These internal menu names are not displayed in the UI, but they can be
passed to [hou.Parm.set](Parm.html#set) and will be returned by
[hou.Parm.evalAsString](Parm.html#evalAsString) for menu parameters.

Return the tuple of internal menu names.

`setMenuItems(menu_items)`

Set the internal menu names to the given sequence of strings.

See the [menuItems](StringParmTemplate.html#menuItems) method for more
information.

If the new number of menu items is less than the old number, the menu
labels will be shortened and the default value will be modified if it is
out of range.

Set the internal menu names to the given sequence of strings.

`menuLabels()` → `tuple` of `str`

Return the tuple of menu labels displayed in the UI. These labels are
used when this parm template uses a menu.

Return the tuple of menu labels displayed in the UI.

`setMenuLabels(menu_labels)`

Set the menu labels displayed in the UI to the given sequence of strings.

If the number of menu labels is less than the number of menu items,
Houdini uses the internal menu item names for the missing labels. If
the number of labels is more than the number of menu items, Houdini
discards the extra labels.

If you want to change both the menu items and menu labels, be sure to
change the menu items first.

Set the menu labels displayed in the UI to the given sequence of strings.

`iconNames()` → `tuple` of `str`

Return the tuple of icons corresponding to the menu items.
If there are no icons, returns a tuple of empty strings.

These icons are used when this parm template uses a menu.

Return the tuple of icons corresponding to the menu items.

`setIconNames(icon_names)`

Set the icon names to the given sequence of strings.

Set the icon names to the given sequence of strings.

`itemGeneratorScript()` → `str`

Return the script used to generate menu items, or an empty string if
there is no such script.

This script is used when this parm template uses a menu.

Note that if the item generator script language is
[hou.scriptLanguage.Python](scriptLanguage.html "Enumeration of available script languages."), this script may be
either a single-line Python expression or a multi-line body of a Python
function.

Return the script used to generate menu items, or an empty string if
there is no such script.

`setItemGeneratorScript(item_generator_script)`

Set the script used to generate menu items.

See the `itemGeneratorScript` method for more information.

Set the script used to generate menu items.

`itemGeneratorScriptLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the script used to generate menu items, or an empty string if
there is no such script.

Return the script used to generate menu items, or an empty string if
there is no such script.

`setItemGeneratorScriptLanguage(language)`

Set the script language used to generate menu items to a
[hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the `itemGeneratorScriptLanguage` method for more information.

Set the script language used to generate menu items to a
hou.scriptLanguage enum value.

`menuType()` → [hou.menuType](menuType.html "Enumeration of parameter menu types.") enum value

Return the type of menu. See [hou.menuType](menuType.html "Enumeration of parameter menu types.") for more information.

Return the type of menu.

`setMenuType(menu_type)`

Set the type of menu to a [hou.menuType](menuType.html "Enumeration of parameter menu types.") enum value.

See the `menuType` method for more information.

Set the type of menu to a hou.menuType enum value.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.ToggleParmTemplate

_Kind: unknown_



[hou](index.html)

# hou.ToggleParmTemplate class

Describes a parameter tuple containing a checkbox.

|  |  |
| --- | --- |
| Inheritance | - [hou.ParmTemplate](ParmTemplate.html)  - **hou.ToggleParmTemplate** |

## Methods 

`__init__(name, label, default_value=False, disable_when=None, is_hidden=False, is_label_hidden=False, join_with_next=False, help=None, script_callback=None, script_callback_language=hou.scriptLanguage.Hscript, tags={}, default_expression="", default_expression_language=hou.scriptLanguage.Hscript)`

Creates a new ToggleParmTemplate instance.

name

See [hou.ParmTemplate.name](ParmTemplate.html#name) for more information.

label

See [hou.ParmTemplate.label](ParmTemplate.html#label) for more information.
See the [defaultValue](ToggleParmTemplate.html#defaultValue) method
for more information.

disable\_when

See [hou.ParmTemplate.disableWhen](ParmTemplate.html#disableWhen) for more information.

is\_hidden

See [hou.ParmTemplate.isHidden](ParmTemplate.html#isHidden) for more information.

is\_label\_hidden

See [hou.ParmTemplate.isLabelHidden](ParmTemplate.html#isLabelHidden) for more information.

join\_with\_next

See [hou.ParmTemplate.joinsWithNext](ParmTemplate.html#joinsWithNext) for more information.

help

See [hou.ParmTemplate.help](ParmTemplate.html#help) for more information.

script\_callback

See [hou.ParmTemplate.scriptCallback](ParmTemplate.html#scriptCallback) for more information.

script\_callback\_language

See [hou.ParmTemplate.scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage) for more information.

tags

See [hou.ParmTemplate.tags](ParmTemplate.html#tags) for more information.

default\_expression

See the [defaultExpression](ToggleParmTemplate.html#defaultExpression)
method for more information.

default\_expression\_language

See the [defaultExpressionLanguage](ToggleParmTemplate.html#defaultExpressionLanguage) method for more information.

Note that ToggleParmTemplates have only one component. Unlike float,
integer, and string parm templates, the default value is a single bool
and not a tuple.

Creates a new ToggleParmTemplate instance.

`defaultValue()` → `bool`

Returns the default value for new parameter instances.

Note that ToggleParmTemplates have only one component. Unlike float,
integer, and string parm templates, the default value is a single bool
and not a tuple.

Returns the default value for new parameter instances.

`setDefaultValue(default_value)`

Set the default value for new parameter instances. The `default_value`
should be `True` or `False`.

Set the default value for new parameter instances.

`defaultExpression()` → `string`

Return the expression, which when evaluated, returns the initial
value of the toggle.

The default expression takes precedence
over the default value. If the default expression is not set
(i.e. an empty string), then the default value is used instead.

Note that the default expression language is needed
to interpret the meaning of the default expression.

Return the expression, which when evaluated, returns the initial
value of the toggle.

`setDefaultExpression(default_expression)`

Set the default expression, which when evaluated, returns the initial
value of the toggle.

If `default_expression` is the empty string,
then the default expression is unset.

Set the default expression, which when evaluated, returns the initial
value of the toggle.

`defaultExpressionLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.")

Return the default expression language.

The default expression language only applies if the default expression
is set. If the default expression is not set,
then the expression language is set to [hou.scriptLanguage.Hscript](scriptLanguage.html#Hscript).

Return the default expression language.

`setDefaultExpressionLanguage(default_expression_language)`

Set the default expression language.

See the `defaultExpressionLanguage` method for more information.

Set the default expression language.

## Methods from [hou.ParmTemplate](ParmTemplate.html) 

`clone()` → [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.")

Return a copy of this parm template.

This method can be called on an instance of a ParmTemplate subclass and an
instance of the subclass is properly returned.

Return a copy of this parm template.

`name()` → string

Return the internal name of the parm template. This is the name that
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") objects created from this parm template will have.

Tha names of [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects inside a multiparm block will
have a “#” at the end of their name which will be replaced by the
multiparm instance number when an the [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") object is
instantiated.

Note that the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside ParmTuples based
off this ParmTemplate are determined by this name, the number of components
in this parm template, and the naming scheme. See the
[namingScheme](ParmTemplate.html#namingScheme) method for more
information.

Return the internal name of the parm template.

`setName(name)`

Change the internal name of this parm template. Remember that
ParmTemplates just store data, so the name change will not have any effect
unless this parm template is later used to modify a parameter layout in
Houdini.

Parameters inside a multiparm block must have a “#” at the end of their
name which will be replaced by the multiparm’s instance number.

Change the internal name of this parm template.

`label()` → string

Return the name of the parameter tuple that is displayed in the parameter
pane.

Return the name of the parameter tuple that is displayed in the parameter
pane.

`setLabel(label)`

Change the name of the label that is displayed in the parameter pane.

Change the name of the label that is displayed in the parameter pane.

`type()` → [hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enum value

Return the enumerated value identifying the type of this parameter.

Remember that ParmTemplate objects are always instances of a subclass of
this class. The following table shows the mapping between
[hou.parmTemplateType](parmTemplateType.html "Enumeration of parameter template types.") enumeration values and ParmTemplate subclasses:

Enumerated Value

ParmTemplate Subclass

[hou.parmTemplateType.Int](parmTemplateType.html "Enumeration of parameter template types.")

[hou.IntParmTemplate](IntParmTemplate.html "Describes a parameter tuple containing integer values.")

[hou.parmTemplateType.Float](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")

[hou.parmTemplateType.String](parmTemplateType.html "Enumeration of parameter template types.")

[hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes")

[hou.parmTemplateType.Toggle](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ToggleParmTemplate](ToggleParmTemplate.html "Describes a parameter tuple containing a checkbox.")

[hou.parmTemplateType.Menu](parmTemplateType.html "Enumeration of parameter template types.")

[hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.")

[hou.parmTemplateType.Button](parmTemplateType.html "Enumeration of parameter template types.")

[hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")

[hou.parmTemplateType.FolderSet](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderSetParmTemplate](FolderSetParmTemplate.html "Describes a set of folders.")

[hou.parmTemplateType.Folder](parmTemplateType.html "Enumeration of parameter template types.")

[hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.")

[hou.parmTemplateType.Separator](parmTemplateType.html "Enumeration of parameter template types.")

[hou.SeparatorParmTemplate](SeparatorParmTemplate.html "Template for a separator parameter.  Separators are just lines
between parameters and do not store any parameter values.")

[hou.parmTemplateType.Label](parmTemplateType.html "Enumeration of parameter template types.")

[hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.")

[hou.parmTemplateType.Ramp](parmTemplateType.html "Enumeration of parameter template types.")

[hou.RampParmTemplate](RampParmTemplate.html "Parameter template for a ramp parameter.")

Return the enumerated value identifying the type of this parameter.

`dataType()` → [hou.parmData](parmData.html "Enumeration of parameter data types.") enum value

Return the data type stored in [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") instances inside
[hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances corresponding to this ParmTemplate.

For example, suppose this parm tuple is a [hou.FloatParmTemplate](FloatParmTemplate.html "Describes a parameter tuple containing floating point values.")
with 3 components. The corresponding [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") will have 3
[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside it, and each will store a floating point
value. In this example, this method would return
[hou.parmData.Float](parmData.html "Enumeration of parameter data types.").

Return the data type stored in hou.Parm instances inside
hou.ParmTuple instances corresponding to this ParmTemplate.

`numComponents()` → int

Return the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances
of this ParmTemplate.

For example, if this parm template has 3 components, there will be
3 parameter fields displayed in the parameter pane and there will be
3 [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") based off this parm
template.

Return the number of values stored inside hou.ParmTuple instances
of this ParmTemplate.

`setNumComponents(num_components)` → int

Set the number of values stored inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") instances of
this ParmTemplate.

Note that some ParmTemplate subclasses only support one component, so
calling this method with a value other than 1 may raise a
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") exception. Also, changing the number of
components may automatically change the size of the tuple of default values
for some ParmTemplate subclasses.

Set the number of values stored inside hou.ParmTuple instances of
this ParmTemplate.

`namingScheme()` → [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

For example, if the naming scheme is
[hou.parmNamingScheme.XYZW](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") and the parm template
is named `"foo"` and has 3 components, the parameters will be named
`"foox"`, `"fooy"`, and `"fooz"`. On the other hand, if the naming scheme
was [hou.parmNamingScheme.Base1](parmNamingScheme.html "Enumeration of available naming schemes for a parameter."), the parameters
would be named `"foo1"`, `"foo2"`, and `"foo3"`.

Note that when the parm template only has 1 component, the parm name is
the same as the parm tuple name.

See [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") for more information.

Return the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate.

`setNamingScheme(naming_scheme)`

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a [hou.parmNamingScheme](parmNamingScheme.html "Enumeration of available naming schemes for a parameter.") enum value.

See the `namingScheme` method for more information.

Set the naming scheme used to name parameters inside the parm tuple for
this ParmTemplate to a hou.parmNamingScheme enum value.

`look()` → [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value

Return the look of this parameter in the parameter pane. For example,
a tuple of 3 floats can be displayed as a 3D vector or as an RGB color.

See [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") for more information.

Return the look of this parameter in the parameter pane.

`setLook(look)`

Set the look of this parameter to a [hou.parmLook](parmLook.html "Enumeration of available looks for a parameter") enum value.

See the `look` method for more information.

Set the look of this parameter to a hou.parmLook enum value.

`help()` → `str`

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Return the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`setHelp(help)`

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

Set the help that Houdini displays when you hover over the parameter
label in the parameter pane.

`isHidden()` → `bool`

Return whether this parameter is hidden in the parameter pane.

Return whether this parameter is hidden in the parameter pane.

`hide(on)`

Marks this parameter as visible or invisible in the parameter pane.

Note that hidden parameters still exist, and can be evaluated,
channel-referenced, etc. They simply will not be displayed in the
parameter pane.

Marks this parameter as visible or invisible in the parameter pane.

`isLabelHidden()` → `bool`

Return whether the label for this parameter is hidden in the parameter
pane.

Return whether the label for this parameter is hidden in the parameter
pane.

`hideLabel(on)`

Hide or show the label for this parameter in the parameter pane.

Hide or show the label for this parameter in the parameter pane.

`joinsWithNext()` → `bool`

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Return whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`joinWithNext()` → `bool`

This method is deprecated in favor of the
[joinsWithNext](ParmTemplate.html#joinsWithNext) method.

This method is deprecated in favor of the
joinsWithNext method.

`setJoinWithNext(on)`

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

Sets whether this parameter is displayed on the same line as the next
parameter in the parameter pane.

`disableWhen()` → `str`

This method is deprecated in favor of the
[conditionals](ParmTemplate.html#conditionals) method.

This method is deprecated in favor of the
conditionals method.

`setDisableWhen(disable_when)`

This method is deprecated in favor of the
[setConditional](ParmTemplate.html#setConditional) method.

This method is deprecated in favor of the
setConditional method.

`conditionals()` → `dict` of [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") enum value to `str`

Returns the set of conditionals currently affecting this parameter.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Returns the set of conditionals currently affecting this parameter.

`setConditional(type, conditional)`

Set a conditional string of the given [hou.parmCondType](parmCondType.html "Enumeration of available parameter conditional types.") type for this
parameter. This string consists of rules on how this parameter’s display
behaves when other parameters change.

See the [Conditionals](../../ref/windows/optype.html#conditionals) section of the
[Operator Type Properties window help](../../ref/windows/optype.html "The type properties window lets you edit the metadata and parameter interface of a digital asset node type.") for more information on this
string.

Set a conditional string of the given hou.parmCondType type for this
parameter.

`tags() -> dict of string to string`

Return a dictionary of extra data stored in the parm template.

Houdini uses this dictionary to attach arbitrary data to parm templates.
The keys in this dictionary vary depending on the ParmTemplate type
and its use.

Return a dictionary of extra data stored in the parm template.

`scriptCallback()` → `str`

Return the contents of the script that Houdini runs when this parameter
changes. This script is most commonly used in [hou.ButtonParmTemplate](ButtonParmTemplate.html "Describes a parameter tuple containing a button.")
objects to respond to the button being pressed.

Note that Houdini uses the tags dictionary to store the script callback
information.

Return the contents of the script that Houdini runs when this parameter
changes.

`setScriptCallback(script_callback)`

Set the callback script to the given string. This script runs in response
to a parameter change.

See the [scriptCallback](ParmTemplate.html#scriptCallback) method for
more information.

Set the callback script to the given string.

`scriptCallbackLanguage()` → [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value

Return the language of the script that Houdini runs when this parameter
changes.

Note that Houdini uses the tags dictionary to store the script callback
information.

See also the [scriptCallback](ParmTemplate.html#scriptCallback) method.

Return the language of the script that Houdini runs when this parameter
changes.

`setScriptCallbackLanguage(script_callback_language)`

Set the script callback language to a [hou.scriptLanguage](scriptLanguage.html "Enumeration of available script languages.") enum value.

See the [scriptCallbackLanguage](ParmTemplate.html#scriptCallbackLanguage)
method for more information.

Set the script callback language to a hou.scriptLanguage enum value.

`setTags(tags)`

Set the dictionary of extra data stored in this parm template.

See the [tags](ParmTemplate.html#tags) method for more information.

Set the dictionary of extra data stored in this parm template.

`asCode(function_name=None, variable_name=None)` → `str`

Return a string containing Python statements that can be executed to
recreate the parameter template. To run the string, use Python’s
`compile`, or `execfile` functions or the `exec` statement.

`function_name`

If ‹function\_name› is specified, then the code returned creates a
Python function with the given name. ‹function\_name› must be a
non-zero length string consisting of only alphanumeric and underscore
characters. Any invalid characters are internally converted to
underscores.

The function returns a reference to the newly created parameter
template object.

`variable_name`

The name of a Python variable that the result code will assign to.
If `None`, Houdini uses the variable name `"hou_parm_template"`.

Here is an example of saving the output to a file and then loading
it back into Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the output script to a file.
code = parm_template.asCode()
source_file = open("create_parm_template.py", "w")
source_file.write(code)
source_file.close()

# Execute the script.  The new parameter template will be stored 
# in the 'hou_parm_template' variable.
execfile("create_parm_template.py")

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Here is an example of saving the output into a function in a file and then
calling it from Houdini:

```
# Get a reference to the target parameter template.
node = hou.node("/obj/geo1")
parm_template = node.parm("tx").parmTemplate()

# Execute asCode and write the function definition to a file.
code = parm_template.asCode(function_name="createParmTemplate")
source_file = open("parmtemplatelib.py", "w")
source_file.write(code)
source_file.close()

# Call the function definition.
import parmtemplatelib
hou_parm_template = parmtemplatelib.createParmTemplate()

# Add a spare parameter to the node using the saved parameter
# template.
node.addSpareParmTuple(hou_parm_template)
```

Return a string containing Python statements that can be executed to
recreate the parameter template.

---

# hou.dataParmType

_Kind: unknown_



[hou](index.html)

# hou.dataParmType module

Enumeration of data parameter types.

A [hou.DataParmTemplate](DataParmTemplate.html "Describes a parameter tuple containing data values.") is set to one of these types to specify
whether a data parameter will hold geometry data or a key-value dictionary structure.

## Values 

`hou.dataParmType.Geometry`

`hou.dataParmType.KeyValueDictionary`

---

# hou.folderType

_Kind: unknown_



[hou](index.html)

# hou.folderType module

Enumeration of folder types for FolderParmTemplates.

See also [hou.FolderParmTemplate](FolderParmTemplate.html "Describes a folder in a parameter dialog.").

## Values 

`hou.folderType.Collapsible`

A folder that expands and collapses to show and hide its contents
respectively.

`hou.folderType.Simple`

A simple folder for organizing parameters in the form of a group box.

`hou.folderType.Tabs`

A normal folder represented by a tab.

`hou.folderType.RadioButtons`

A folder with a radio button. The open folder is the selected radio button
in the set of buttons.

`hou.folderType.MultiparmBlock`

A block of multiparms. The user can add or remove instances of this
parameter block.

`hou.folderType.ScrollingMultiparmBlock`

A multiparm block inside a smaller region with scroll bars.

`hou.folderType.TabbedMultiparmBlock`

A multiparm block where each instance of the parameters in the block appears
in its own tab.

`hou.folderType.ImportBlock`

A block containing parameters imported from another node.

---

# hou.labelParmType

_Kind: unknown_



[hou](index.html)

# hou.labelParmType module

Enumeration of label parameter types.

A [hou.LabelParmTemplate](LabelParmTemplate.html "Describes a label parameter.  Unlike most other parameters, labels do not
store parameter values.") is set to one of these types to specify
whether a label parameter will be a plain label, a heading, or a multi-line message block.

## Values 

`hou.labelParmType.Heading`

`hou.labelParmType.Label`

`hou.labelParmType.Message`

---

# hou.menuType

_Kind: unknown_



[hou](index.html)

# hou.menuType module

Enumeration of parameter menu types.

See also [hou.MenuParmTemplate](MenuParmTemplate.html "Describes a menu parameter containing evaluating to integer values.
Note that StringParmTemplates may also have menus.") and [hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes").

## Values 

`hou.menuType.Normal`

A standard menu that displays the currently selected menu item.

`hou.menuType.Mini`

A condensed menu that only displays a dropdown arrow. Houdini lets you
choose a menu entry when you click on this arrow.

`hou.menuType.ControlNextParameter`

A standard menu that displays the currently selected menu item. This menu
always joins horizontally to the next parameter and is displayed without a
label. However unlike simply turning off the label and joining to the next
parameter, the layout of the next parameter is such that a series of
parameters preceded by menus of this type will align in a much more
appealing way.

`hou.menuType.StringReplace`

A menu that also displays an input field. Selecting an entry from this
menu will replace the contents of the field with the menu item. This
type of menu only has meaning for string parameters.

`hou.menuType.StringToggle`

A menu that also displays an input field. Selecting an entry from this
menu will add the menu item to the field if it was not already there, and
will remove it from the field it if was. This type of menu only has
meaning for string parameters.

---

# hou.parmData

_Kind: unknown_



[hou](index.html)

# hou.parmData module

Enumeration of parameter data types.

## Values 

`hou.parmData.Int`

`hou.parmData.Float`

`hou.parmData.String`

`hou.parmData.Ramp`

---

# hou.parmLook

_Kind: unknown_



[hou](index.html)

# hou.parmLook module

Enumeration of available looks for a parameter

These looks are used by [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects and control the
user interface of the parameter in parameter editors.

## Values 

`hou.parmLook.Regular`

The default parameter look.

`hou.parmLook.Logarithmic`

The parameter displays a slider that changes the value on a
logarithmic scale.

`hou.parmLook.Angle`

The parameter has an arc control to enter an angle.

If you use this look, set your parameter’s naming scheme to
[hou.parmNamingScheme.Base1](parmNamingScheme.html#Base1).

`hou.parmLook.Vector`

The parameter has a handle beside the label to edit the vector
direction.

If you use this look, set your parameter’s naming scheme to
[hou.parmNamingScheme.XYZW](parmNamingScheme.html#XYZW).

`hou.parmLook.ColorSquare`

The parameter has a square button beside the label to display the
current color. You can click on the square to edit the color.

If you use this look, set your parameter’s naming scheme to
[hou.parmNamingScheme.RGBA](parmNamingScheme.html#RGBA).

`hou.parmLook.HueCircle`

The parameter has a hue circle with a pie-shaped region, like the
keying nodes in COPs have.

`hou.parmLook.CRGBAPlaneChooser`

The parameter has an RGBA mask, with buttons to toggle the red, green, blue, and alpha planes.

---

# hou.parmNamingScheme

_Kind: unknown_



[hou](index.html)

# hou.parmNamingScheme module

Enumeration of available naming schemes for a parameter.

These naming schemes are stored inside [hou.ParmTemplate](ParmTemplate.html "Describes a parameter tuple (its name, type, etc.).  This is base class for
all parameter templates.") objects and
determine the names of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") objects inside [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")
objects.

The number of components in the parm template determines the number of parms
inside the parm tuple. If this number is 1, the parm name is the same as
the parm tuple name. If the naming scheme is Base1, the number of components
may be more than 4. Otherwise, the component may have from 2 components up
to the maximum number allowed by the naming scheme.

The following restrictions exist on naming schemes:

- You cannot use the following naming schemes when editing the parameter
  interface on a node or a digital asset: MinMax, MaxMin, StartEnd, BeginEnd,
  XYWH. However, some built-in node types use parameters with these naming
  schemes, so asking these node types for their parm templates may return
  ones using these naming schemes.
- String and toggle parameters only support the Base1 naming scheme.
- Parameters with the [hou.parmLook.Vector](parmLook.html "Enumeration of available looks for a parameter") look must use
  the XYZW naming scheme.
- Parameters with the [hou.parmLook.Angle](parmLook.html "Enumeration of available looks for a parameter") look must use
  the Base1 naming scheme.
- Parameters with the [hou.parmLook.ColorSquare](parmLook.html "Enumeration of available looks for a parameter") look must
  use an RGBA naming scheme.

The example names below are for a parm template named `"foo"`:

## Values 

`hou.parmNamingScheme.Base1`

`"foo1"`, `"foo2"`, `"foo3"`, …

`hou.parmNamingScheme.XYZW`

`"foox"`, `"fooy"`, `"fooz"`, `"foow"`

`hou.parmNamingScheme.XYWH`

`"foox"`, `"fooy"`, `"foow"`, `"fooh"`

`hou.parmNamingScheme.UVW`

`"foou"`, `"foov"`, `"foow"`

`hou.parmNamingScheme.RGBA`

`"foor"`, `"foog"`, `"foob"`, `"fooa"`

`hou.parmNamingScheme.MinMax`

`"foomin"`, `"foomax"`

`hou.parmNamingScheme.MaxMin`

`"foomax"`, `"foomin"`

`hou.parmNamingScheme.StartEnd`

`"foostart"`, `"fooend"`

`hou.parmNamingScheme.BeginEnd`

`"foobegin"`, `"fooend"`

---

# hou.parmTemplateType

_Kind: unknown_



[hou](index.html)

# hou.parmTemplateType module

Enumeration of parameter template types.

## Values 

`hou.parmTemplateType.Int`

`hou.parmTemplateType.Float`

`hou.parmTemplateType.String`

`hou.parmTemplateType.Toggle`

`hou.parmTemplateType.Menu`

`hou.parmTemplateType.Button`

`hou.parmTemplateType.FolderSet`

`hou.parmTemplateType.Folder`

`hou.parmTemplateType.Separator`

`hou.parmTemplateType.Label`

`hou.parmTemplateType.Ramp`

`hou.parmTemplateType.Data`

---

# hou.stringParmType

_Kind: unknown_



[hou](index.html)

# hou.stringParmType module

Enumeration of string parameter types.

A [hou.StringParmTemplate](StringParmTemplate.html "Describes a parameter tuple containing string values.  These values can
be arbitrary strings or references to files or nodes") is set to one of these types to specify
whether a string parameter will hold an arbitrary string, a reference to
a file, a reference to a node, or a reference to multiple nodes.

## Values 

`hou.stringParmType.Regular`

`hou.stringParmType.FileReference`

`hou.stringParmType.NodeReference`

`hou.stringParmType.NodeReferenceList`

---
