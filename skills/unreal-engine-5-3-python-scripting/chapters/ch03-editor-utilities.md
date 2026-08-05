# Editor Utilities

## ActorActionUtility

Base class for all actor action-related utilities
Any functions/events that are exposed on derived classes that have the correct signature will be
included as menu options when right-clicking on a group of actors in the level editor.

**C++ Source:**

- **Module**: Blutility
- **File**: ActorActionUtility.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``supported_classes`` (Array[Class]):  [Read-Write] For simple Asset Action's you should fill out the supported class here.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_supported_class

x.get_supported_class() -> type(Class)
Get Supported Class
deprecated: If you were just returning a single class add it to the SupportedClasses array (you can find it listed in the Class Defaults).  If you were doing complex logic to simulate having multiple classes act as filters, add them to the SupportedClasses array.  If you were doing 'other' logic, you'll need to do that upon action execution.

Returns:
    type(Class):

#### get_supported_classes

x.get_supported_classes() -> Array[Class]
Gets the statically determined supported classes, these classes are used as a first pass filter when determining
if we can utilize this asset utility action on the asset.

Returns:
    Array[Class]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run

x.run() -> None
Standard function to execute

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AssetActionUtility

Base class for all asset action-related utilities
Any functions/events that are exposed on derived classes that have the correct signature will be
included as menu options when right-clicking on a group of assets in the content browser.

**C++ Source:**

- **Module**: Blutility
- **File**: AssetActionUtility.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``supported_classes`` (Array[Class]):  [Read-Write] The supported classes controls the list of classes that may be operated on by all of the asset functions in this
  utility class.
- ``supported_conditions`` (Array[AssetActionSupportCondition]):  [Read-Write] The supported conditions for any asset to use these utility functions.  Note: all of these conditions must pass
  in sequence.  So if you have earlier failure conditions you want to be run first, put them first in the list,
  if those fail, their failure reason will be handled first.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_supported_class

x.get_supported_class() -> type(Class)
Get Supported Class
deprecated: If you were just returning a single class add it to the SupportedClasses array (you can find it listed in the Class Defaults).  If you were doing complex logic to simulate having multiple classes act as filters, add them to the SupportedClasses array.  If you were doing 'other' logic, you'll need to do that upon action execution.

Returns:
    type(Class):

#### get_supported_classes

x.get_supported_classes() -> Array[Class]
Gets the statically determined supported classes, these classes are used as a first pass filter when determining
if we can utilize this asset utility action on the asset.

Returns:
    Array[Class]:

#### is_action_for_blueprints

x.is_action_for_blueprints() -> bool
Returns whether or not this action is designed to work specifically on Blueprints (true) or on all assets (false).
If true, GetSupportedClass() is treated as a filter against the Parent Class of selected Blueprint assets

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run

x.run() -> None
Standard function to execute

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AssetEditorSubsystem

UAssetEditorSubsystem

**C++ Source:**

- **Module**: UnrealEd
- **File**: AssetEditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### close_all_editors_for_asset

x.close_all_editors_for_asset(asset) -> int32
Close all active editors for the supplied asset and return the number of asset editors that were closed

Args:
    asset (Object): 

Returns:
    int32:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### open_editor_for_assets

x.open_editor_for_assets(assets, opened_method=AssetTypeActivationOpenedMethod.EDIT) -> bool
Tries to open an editor for all of the specified assets.
If any of the assets are already open, it will not create a new editor for them.
If all assets are of the same type, the supporting AssetTypeAction (if it exists) is responsible for the details of how to handle opening multiple assets at once.

Args:
    assets (Array[Object]): 
    opened_method (AssetTypeActivationOpenedMethod): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## BlueprintEditorLibrary

Blueprint Editor Library

**C++ Source:**

- **Module**: BlueprintEditorLibrary
- **File**: BlueprintEditorLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_function_graph

X.add_function_graph(blueprint, func_name="NewFunction") -> EdGraph
Adds a function to the given blueprint

Args:
    blueprint (Blueprint): The blueprint to add the function to
    func_name (str): Name of the function to add

Returns:
    EdGraph: UEdGraph*

#### compile_blueprint

X.compile_blueprint(blueprint) -> None
Compiles the given blueprint.

Args:
    blueprint (Blueprint): Blueprint to compile

#### find_event_graph

X.find_event_graph(blueprint) -> EdGraph
Finds the event graph of the given blueprint. Null if it doesn't have one. This will only return
the primary event graph of the blueprint (the graph named "EventGraph").

Args:
    blueprint (Blueprint): Blueprint to search for the event graph on

Returns:
    EdGraph: UEdGraph*             Event graph of the blueprint if it has one, null if it doesn't have one

#### find_graph

X.find_graph(blueprint, graph_name) -> EdGraph
Finds the graph with the given name on the blueprint. Null if it doesn't have one.

Args:
    blueprint (Blueprint): Blueprint to search
    graph_name (Name): The name of the graph to search for

Returns:
    EdGraph: UEdGraph*             Pointer to the graph with the given name, null if not found

#### generated_class

X.generated_class(blueprint_obj) -> type(Class)
Gets the class generated when this blueprint is compiled

Args:
    blueprint_obj (Blueprint): The blueprint object

Returns:
    type(Class): UClass*                      The generated class

#### get_blueprint_asset

X.get_blueprint_asset(object) -> Blueprint
Casts the provided Object to a Blueprint - the root asset type of a blueprint asset. Note
that the blueprint asset itself is editor only and not present in cooked assets.

Args:
    object (Object): The object we need to get the UBlueprint from

Returns:
    Blueprint: UBlueprint*   The blueprint type of the given object, nullptr if the object is not a blueprint.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### refresh_all_open_blueprint_editors

X.refresh_all_open_blueprint_editors() -> None
Refresh any open blueprint editors

#### refresh_open_editors_for_blueprint

X.refresh_open_editors_for_blueprint(bp) -> None
Attempt to refresh any open blueprint editors for the given asset

Args:
    bp (Blueprint):

#### remove_function_graph

X.remove_function_graph(blueprint, func_name) -> None
Deletes the function of the given name on this blueprint. Does NOT replace function call sites.

Args:
    blueprint (Blueprint): The blueprint to remove the function from
    func_name (Name): The name of the function to remove

#### remove_graph

X.remove_graph(blueprint, graph) -> None
Removes the given graph from the blueprint if possible

Args:
    blueprint (Blueprint): The blueprint the graph will be removed from
    graph (EdGraph): The graph to remove

#### remove_unused_nodes

X.remove_unused_nodes(blueprint) -> None
Remove any nodes in this blueprint that have no connections made to them.

Args:
    blueprint (Blueprint): The blueprint to remove the nodes from

#### remove_unused_variables

X.remove_unused_variables(blueprint) -> int32
Deletes any unused blueprint created variables the given blueprint.
An Unused variable is any BP variable that is not referenced in any
blueprint graphs

Args:
    blueprint (Blueprint): Blueprint that you would like to remove variables from

Returns:
    int32: Number of variables removed

#### rename_graph

X.rename_graph(graph, new_name_str="NewGraph") -> None
Attempts to rename the given graph with a new name

Args:
    graph (EdGraph): The graph to rename
    new_name_str (str): The new name of the graph

#### reparent_blueprint

X.reparent_blueprint(blueprint, new_parent_class) -> None
Attempts to reparent the given blueprint to the new chosen parent class.

Args:
    blueprint (Blueprint): Blueprint that you would like to reparent
    new_parent_class (type(Class)): The new parent class to use

#### replace_variable_references

X.replace_variable_references(blueprint, old_var_name, new_var_name) -> None
Replace any references of variables with the OldVarName to references of those with the NewVarName if possible

Args:
    blueprint (Blueprint): Blueprint to replace the variable references on
    old_var_name (Name): The variable you want replaced
    new_var_name (Name): The new variable that will be used in the old one's place

#### set_blueprint_variable_expose_on_spawn

X.set_blueprint_variable_expose_on_spawn(blueprint, variable_name, expose_on_spawn) -> None
Sets "Expose On Spawn" to true/false on a Blueprint variable

Args:
    blueprint (Blueprint): The blueprint object
    variable_name (Name): The variable name
    expose_on_spawn (bool): Set to true to expose on spawn

#### set_blueprint_variable_expose_to_cinematics

X.set_blueprint_variable_expose_to_cinematics(blueprint, variable_name, expose_to_cinematics) -> None
Sets "Expose To Cinematics" to true/false on a Blueprint variable

Args:
    blueprint (Blueprint): The blueprint object
    variable_name (Name): The variable name
    expose_to_cinematics (bool): Set to true to expose to cinematics

#### set_blueprint_variable_instance_editable

X.set_blueprint_variable_instance_editable(blueprint, variable_name, instance_editable) -> None
Sets "Instance Editable" to true/false on a Blueprint variable

Args:
    blueprint (Blueprint): The blueprint object
    variable_name (Name): The variable name
    instance_editable (bool): Toggle InstanceEditable

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### upgrade_operator_nodes

X.upgrade_operator_nodes(blueprint) -> None
Replace any old operator nodes (float + float, vector + float, int + vector, etc)
with the newer Promotable Operator version of the node. Preserve any connections the
original node had to the newer version of the node.

Args:
    blueprint (Blueprint): Blueprint to upgrade


---

## DataLayerEditorSubsystem

Data Layer Editor Subsystem

**C++ Source:**

- **Module**: DataLayerEditor
- **File**: DataLayerEditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_actor_to_data_layer

x.add_actor_to_data_layer(actor, data_layer) -> bool
Adds the actor to the DataLayer.

Args:
    actor (Actor): The actor to add to the DataLayer
    data_layer (DataLayerInstance): The DataLayer to add the actor to

Returns:
    bool: true if the actor was added.  false is returned if the actor already belongs to the DataLayer.

#### add_actor_to_data_layers

x.add_actor_to_data_layers(actor, data_layers) -> bool
Adds the provided actor to the DataLayers.

Args:
    actor (Actor): The actor to add to the provided DataLayers
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.

Returns:
    bool: true if the actor was added to at least one of the provided DataLayers.

#### add_actors_to_data_layer

x.add_actors_to_data_layer(actors, data_layer) -> bool
Add the actors to the DataLayer

Args:
    actors (Array[Actor]): The actors to add to the DataLayer
    data_layer (DataLayerInstance): The DataLayer to add to

Returns:
    bool: true if at least one actor was added to the DataLayer.  false is returned if all the actors already belonged to the DataLayer.

#### add_actors_to_data_layers

x.add_actors_to_data_layers(actors, data_layers) -> bool
Add the actors to the DataLayers

Args:
    actors (Array[Actor]): The actors to add to the DataLayers
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.

Returns:
    bool: true if at least one actor was added to at least one DataLayer.  false is returned if all the actors already belonged to all specified DataLayers.

#### add_selected_actors_to_data_layer

x.add_selected_actors_to_data_layer(data_layer) -> bool
Adds selected actors to the DataLayer.

Args:
    data_layer (DataLayerInstance): A DataLayer.

Returns:
    bool: true if at least one actor was added.  false is returned if all selected actors already belong to the DataLayer.

#### add_selected_actors_to_data_layers

x.add_selected_actors_to_data_layers(data_layers) -> bool
Adds selected actors to the DataLayers.

Args:
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.

Returns:
    bool: true if at least one actor was added.  false is returned if all selected actors already belong to the DataLayers.

#### append_actors_from_data_layer

x.append_actors_from_data_layer(data_layer) -> Array[Actor]
Appends all the actors associated with the specified DataLayer.

Args:
    data_layer (DataLayerInstance): The DataLayer to find actors for.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): The list to append the found actors to.

#### append_actors_from_data_layers

x.append_actors_from_data_layers(data_layers) -> Array[Actor]
Appends all the actors associated with ANY of the specified DataLayers.

Args:
    data_layers (Array[DataLayerInstance]): The DataLayers to find actors for.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): The list to append the found actors to.

#### create_data_layer

x.create_data_layer(parent_data_layer=None) -> DataLayerInstance
Create Data Layer

Args:
    parent_data_layer (DataLayerInstance): 

Returns:
    DataLayerInstance:

#### create_data_layer_instance

x.create_data_layer_instance(parameters) -> DataLayerInstance
Creates a UDataLayerInstance Object

Args:
    parameters (DataLayerCreationParameters): The Data Layer Instance creation parameters

Returns:
    DataLayerInstance: The newly created UDataLayerInstance Object

#### delete_data_layer

x.delete_data_layer(data_layer_to_delete) -> None
Deletes the provided DataLayer

Args:
    data_layer_to_delete (DataLayerInstance): A valid DataLayer

#### delete_data_layers

x.delete_data_layers(data_layers_to_delete) -> None
Deletes all of the provided DataLayers

Args:
    data_layers_to_delete (Array[DataLayerInstance]): A valid list of DataLayer.

#### get_actors_from_data_layer

x.get_actors_from_data_layer(data_layer) -> Array[Actor]
Gets all the actors associated with the specified DataLayer. Analog to AppendActorsFromDataLayer but it returns rather than appends the actors.

Args:
    data_layer (DataLayerInstance): The DataLayer to find actors for.

Returns:
    Array[Actor]: The list to assign the found actors to.

#### get_actors_from_data_layers

x.get_actors_from_data_layers(data_layers) -> Array[Actor]
Gets all the actors associated with ANY of the specified DataLayers. Analog to AppendActorsFromDataLayers but it returns rather than appends the actors.

Args:
    data_layers (Array[DataLayerInstance]): The DataLayers to find actors for.

Returns:
    Array[Actor]: The list to assign the found actors to.

#### get_all_data_layers

x.get_all_data_layers() -> Array[DataLayerInstance]
Returns all Data Layers

Returns:
    Array[DataLayerInstance]:

#### get_data_layer

x.get_data_layer(actor_data_layer) -> DataLayerInstance
Get Data Layer

Args:
    actor_data_layer (ActorDataLayer): 

Returns:
    DataLayerInstance:

#### get_data_layer_from_label

x.get_data_layer_from_label(data_layer_label) -> DataLayerInstance
Get Data Layer from Label

Args:
    data_layer_label (Name): 

Returns:
    DataLayerInstance:

#### get_data_layer_instance

x.get_data_layer_instance(data_layer_asset) -> DataLayerInstance
Gets the UDataLayerInstance associated to the DataLayerAsset

Args:
    data_layer_asset (DataLayerAsset): The DataLayerAsset associated to the UDataLayerInstance

Returns:
    DataLayerInstance: The UDataLayerInstance of the provided DataLayerAsset

#### get_data_layer_instances

x.get_data_layer_instances(data_layer_assets) -> Array[DataLayerInstance]
Gets the UDataLayerInstances associated to the each DataLayerAssets

Args:
    data_layer_assets (Array[DataLayerAsset]): The array of DataLayerAssets associated to UDataLayerInstances

Returns:
    Array[DataLayerInstance]: The array of UDataLayerInstances corresponding to a DataLayerAsset in the DataLayerAssets array

#### is_actor_valid_for_data_layer

x.is_actor_valid_for_data_layer(actor) -> bool
Checks to see if the specified actor is in an appropriate state to interact with DataLayers

Args:
    actor (Actor): The actor to validate

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### make_all_data_layers_visible

x.make_all_data_layers_visible() -> None
Set the visibility of all DataLayers to true

#### remove_actor_from_all_data_layers

x.remove_actor_from_all_data_layers(actor) -> bool
Removes an actor from all DataLayers.

Args:
    actor (Actor): The actor to modify

Returns:
    bool: true if the actor was changed.

#### remove_actor_from_data_layer

x.remove_actor_from_data_layer(actor, data_layer_to_remove) -> bool
Removes an actor from the specified DataLayer.

Args:
    actor (Actor): The actor to remove from the provided DataLayer
    data_layer_to_remove (DataLayerInstance): The DataLayer to remove the actor from

Returns:
    bool: true if the actor was removed from the DataLayer.  false is returned if the actor already belonged to the DataLayer.

#### remove_actor_from_data_layers

x.remove_actor_from_data_layers(actor, data_layers) -> bool
Removes the provided actor from the DataLayers.

Args:
    actor (Actor): The actor to remove from the provided DataLayers
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.

Returns:
    bool: true if the actor was removed from at least one of the provided DataLayers.

#### remove_actors_from_all_data_layers

x.remove_actors_from_all_data_layers(actors) -> bool
Removes an actor from all DataLayers.

Args:
    actors (Array[Actor]): 

Returns:
    bool: true if any actor was changed.

#### remove_actors_from_data_layer

x.remove_actors_from_data_layer(actors, data_layer) -> bool
Removes the actors from the specified DataLayer.

Args:
    actors (Array[Actor]): The actors to remove from the provided DataLayer
    data_layer (DataLayerInstance): 

Returns:
    bool: true if at least one actor was removed from the DataLayer.  false is returned if all the actors already belonged to the DataLayer.

#### remove_actors_from_data_layers

x.remove_actors_from_data_layers(actors, data_layers) -> bool
Remove the actors from the DataLayers

Args:
    actors (Array[Actor]): The actors to remove to the DataLayers
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.

Returns:
    bool: true if at least one actor was removed from at least one DataLayer.  false is returned if none of the actors belonged to any of the specified DataLayers.

#### remove_selected_actors_from_data_layer

x.remove_selected_actors_from_data_layer(data_layer) -> bool
Removes the selected actors from the DataLayer.

Args:
    data_layer (DataLayerInstance): A DataLayer.

Returns:
    bool: true if at least one actor was added.  false is returned if all selected actors already belong to the DataLayer.

#### remove_selected_actors_from_data_layers

x.remove_selected_actors_from_data_layers(data_layers) -> bool
Removes selected actors from the DataLayers.

Args:
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.

Returns:
    bool: true if at least one actor was removed.

#### rename_data_layer

x.rename_data_layer(data_layer, new_data_layer_label) -> bool
Rename Data Layer

Args:
    data_layer (DataLayerInstance): 
    new_data_layer_label (Name): 

Returns:
    bool:

#### select_actors_in_data_layer

x.select_actors_in_data_layer(data_layer, select, notify, select_even_if_hidden=False) -> bool
Selects/de-selects actors belonging to the DataLayer.

Args:
    data_layer (DataLayerInstance): A valid DataLayer.
    select (bool): If true actors are selected; if false, actors are deselected.
    notify (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified.
    select_even_if_hidden (bool): [optional]      If true even hidden actors will be selected; if false, hidden actors won't be selected.

Returns:
    bool: true if at least one actor was selected/deselected.

#### select_actors_in_data_layers

x.select_actors_in_data_layers(data_layers, select, notify, select_even_if_hidden=False) -> bool
Selects/de-selects actors belonging to the DataLayers.

Args:
    data_layers (Array[DataLayerInstance]): A valid list of DataLayers.
    select (bool): If true actors are selected; if false, actors are deselected.
    notify (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified
    select_even_if_hidden (bool): [optional]      If true even hidden actors will be selected; if false, hidden actors won't be selected.

Returns:
    bool: true if at least one actor was selected/deselected.

#### set_data_layer_is_dynamically_loaded_in_editor

x.set_data_layer_is_dynamically_loaded_in_editor(data_layer, is_loaded_in_editor, is_from_user_change) -> bool
Set Data Layer Is Dynamically Loaded in Editor
deprecated: Use SetDataLayerIsLoadedInEditor instead

Args:
    data_layer (DataLayer): 
    is_loaded_in_editor (bool): 
    is_from_user_change (bool): 

Returns:
    bool:

#### set_data_layer_is_loaded_in_editor

x.set_data_layer_is_loaded_in_editor(data_layer, is_loaded_in_editor, is_from_user_change) -> bool
Changes the DataLayer's IsLoadedInEditor flag to the provided state

Args:
    data_layer (DataLayerInstance): The DataLayer to affect.
    is_loaded_in_editor (bool): The new value of the flag IsLoadedInEditor. If True, the Editor loading will consider this DataLayer to load or not an Actor part of this DataLayer. An Actor will not be loaded in the Editor if all its DataLayers are not LoadedInEditor.
    is_from_user_change (bool): If this change originates from a user change or not.

Returns:
    bool:

#### set_data_layer_visibility

x.set_data_layer_visibility(data_layer, is_visible) -> None
Changes the DataLayer's visibility to the provided state

Args:
    data_layer (DataLayerInstance): The DataLayer to affect.
    is_visible (bool): If true the DataLayer will be visible; if false, the DataLayer will not be visible.

#### set_data_layers_is_dynamically_loaded_in_editor

x.set_data_layers_is_dynamically_loaded_in_editor(data_layers, is_loaded_in_editor, is_from_user_change) -> bool
Set Data Layers Is Dynamically Loaded in Editor
deprecated: Use SetDataLayersIsLoadedInEditor instead

Args:
    data_layers (Array[DataLayer]): 
    is_loaded_in_editor (bool): 
    is_from_user_change (bool): 

Returns:
    bool:

#### set_data_layers_is_loaded_in_editor

x.set_data_layers_is_loaded_in_editor(data_layers, is_loaded_in_editor, is_from_user_change) -> bool
Changes the IsLoadedInEditor flag of the DataLayers to the provided state

Args:
    data_layers (Array[DataLayerInstance]): The DataLayers to affect
    is_loaded_in_editor (bool): The new value of the flag IsLoadedInEditor. If True, the Editor loading will consider this DataLayer to load or not an Actor part of this DataLayer. An Actor will not be loaded in the Editor if all its DataLayers are not LoadedInEditor.
    is_from_user_change (bool): If this change originates from a user change or not.

Returns:
    bool:

#### set_data_layers_visibility

x.set_data_layers_visibility(data_layers, is_visible) -> None
Changes visibility of the DataLayers to the provided state

Args:
    data_layers (Array[DataLayerInstance]): The DataLayers to affect
    is_visible (bool): If true the DataLayers will be visible; if false, the DataLayers will not be visible

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_parent_data_layer

x.set_parent_data_layer(data_layer, parent_data_layer) -> bool
Sets a Parent DataLayer for a specified DataLayer

Args:
    data_layer (DataLayerInstance): The child DataLayer.
    parent_data_layer (DataLayerInstance): The parent DataLayer.

Returns:
    bool: true if succeeded, false if failed.

#### toggle_data_layer_is_dynamically_loaded_in_editor

x.toggle_data_layer_is_dynamically_loaded_in_editor(data_layer, is_from_user_change) -> bool
Toggle Data Layer Is Dynamically Loaded in Editor
deprecated: Use ToggleDataLayerIsLoadedInEditor instead

Args:
    data_layer (DataLayer): 
    is_from_user_change (bool): 

Returns:
    bool:

#### toggle_data_layer_is_loaded_in_editor

x.toggle_data_layer_is_loaded_in_editor(data_layer, is_from_user_change) -> bool
Toggles the DataLayer's IsLoadedInEditor flag

Args:
    data_layer (DataLayerInstance): The DataLayer to affect
    is_from_user_change (bool): If this change originates from a user change or not.

Returns:
    bool:

#### toggle_data_layer_visibility

x.toggle_data_layer_visibility(data_layer) -> None
Toggles the DataLayer's visibility

Args:
    data_layer (DataLayerInstance): The DataLayer to affect

#### toggle_data_layers_is_dynamically_loaded_in_editor

x.toggle_data_layers_is_dynamically_loaded_in_editor(data_layers, is_from_user_change) -> bool
Toggle Data Layers Is Dynamically Loaded in Editor
deprecated: Use ToggleDataLayersIsLoadedInEditor instead

Args:
    data_layers (Array[DataLayer]): 
    is_from_user_change (bool): 

Returns:
    bool:

#### toggle_data_layers_is_loaded_in_editor

x.toggle_data_layers_is_loaded_in_editor(data_layers, is_from_user_change) -> bool
Toggles the IsLoadedInEditor flag of all of the DataLayers

Args:
    data_layers (Array[DataLayerInstance]): The DataLayers to affect
    is_from_user_change (bool): If this change originates from a user change or not.

Returns:
    bool:

#### toggle_data_layers_visibility

x.toggle_data_layers_visibility(data_layers) -> None
Toggles the visibility of all of the DataLayers

Args:
    data_layers (Array[DataLayerInstance]): The DataLayers to affect

#### update_actor_all_views_visibility

x.update_actor_all_views_visibility(actor) -> None
Update Actor All Views Visibility
deprecated: Per-view Data Layer visibility was removed.

Args:
    actor (Actor):

#### update_actor_visibility

x.update_actor_visibility(actor, notify_selection_change, redraw_viewports) -> (out_selection_changed=bool, out_actor_modified=bool) or None
Updates the provided actors visibility in the viewports

Args:
    actor (Actor): Actor to update
    notify_selection_change (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified
    redraw_viewports (bool): If true the viewports will be redrawn; if false, they will not

Returns:
    tuple or None: 

    out_selection_changed (bool): [OUT]      Whether the Editors selection changed

    out_actor_modified (bool): [OUT]         Whether the actor was modified

#### update_all_actors_visibility

x.update_all_actors_visibility(notify_selection_change, redraw_viewports) -> bool
Updates the visibility of all actors in the viewports

Args:
    notify_selection_change (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified
    redraw_viewports (bool): If true the viewports will be redrawn; if false, they will not

Returns:
    bool:

#### update_all_view_visibility

x.update_all_view_visibility(data_layer_that_changed) -> None
Update All View Visibility
deprecated: Per-view Data Layer visibility was removed.

Args:
    data_layer_that_changed (DataLayer):


---

## DataLayerSubsystem

This class is deprecated, it has been replaced by DataLayerManager.

**C++ Source:**

- **Module**: Engine
- **File**: DataLayerSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_data_layer_runtime_state_changed`` (OnDataLayerRuntimeStateChanged):  [Read-Write]

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_active_data_layer_names

x.get_active_data_layer_names() -> Set[Name]
Get Active Data Layer Names
deprecated: GetActiveDataLayerNames will be removed.

Returns:
    Set[Name]:

#### get_data_layer

x.get_data_layer(data_layer) -> DataLayerInstance
Get Data Layer
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceFromAsset in DataLayerManager

Args:
    data_layer (ActorDataLayer): 

Returns:
    DataLayerInstance:

#### get_data_layer_effective_runtime_state

x.get_data_layer_effective_runtime_state(data_layer) -> DataLayerRuntimeState
Get Data Layer Effective Runtime State
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceEffectiveRuntimeState in DataLayerManager

Args:
    data_layer (ActorDataLayer): 

Returns:
    DataLayerRuntimeState:

#### get_data_layer_effective_runtime_state_by_label

x.get_data_layer_effective_runtime_state_by_label(data_layer_label) -> DataLayerRuntimeState
Get Data Layer Effective Runtime State by Label
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceEffectiveRuntimeState in DataLayerManager

Args:
    data_layer_label (Name): 

Returns:
    DataLayerRuntimeState:

#### get_data_layer_from_label

x.get_data_layer_from_label(data_layer_label) -> DataLayerInstance
Get Data Layer from Label
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceFromAsset in DataLayerManager

Args:
    data_layer_label (Name): 

Returns:
    DataLayerInstance:

#### get_data_layer_from_name

x.get_data_layer_from_name(data_layer_name) -> DataLayerInstance
Get Data Layer from Name
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceFromAsset in DataLayerManager

Args:
    data_layer_name (Name): 

Returns:
    DataLayerInstance:

#### get_data_layer_instance_effective_runtime_state

x.get_data_layer_instance_effective_runtime_state(data_layer_asset) -> DataLayerRuntimeState
Get Data Layer Instance Effective Runtime State
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer_asset (DataLayerAsset): 

Returns:
    DataLayerRuntimeState:

#### get_data_layer_instance_from_asset

x.get_data_layer_instance_from_asset(data_layer_asset) -> DataLayerInstance
Get Data Layer Instance from Asset
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer_asset (DataLayerAsset): 

Returns:
    DataLayerInstance:

#### get_data_layer_instance_runtime_state

x.get_data_layer_instance_runtime_state(data_layer_asset) -> DataLayerRuntimeState
Get Data Layer Instance Runtime State
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer_asset (DataLayerAsset): 

Returns:
    DataLayerRuntimeState:

#### get_data_layer_runtime_state

x.get_data_layer_runtime_state(data_layer) -> DataLayerRuntimeState
Get Data Layer Runtime State
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceRuntimeState in DataLayerManager

Args:
    data_layer (ActorDataLayer): 

Returns:
    DataLayerRuntimeState:

#### get_data_layer_runtime_state_by_label

x.get_data_layer_runtime_state_by_label(data_layer_label) -> DataLayerRuntimeState
Get Data Layer Runtime State by Label
deprecated: DataLayerSubsystem is deprecated, use GetDataLayerInstanceRuntimeState in DataLayerManager

Args:
    data_layer_label (Name): 

Returns:
    DataLayerRuntimeState:

#### get_data_layer_state

x.get_data_layer_state(data_layer) -> DataLayerStateType
Get Data Layer State
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer (ActorDataLayer): 

Returns:
    DataLayerStateType:

#### get_data_layer_state_by_label

x.get_data_layer_state_by_label(data_layer_label) -> DataLayerStateType
Get Data Layer State by Label
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer_label (Name): 

Returns:
    DataLayerStateType:

#### get_loaded_data_layer_names

x.get_loaded_data_layer_names() -> Set[Name]
Get Loaded Data Layer Names
deprecated: GetLoadedDataLayerNames will be removed.

Returns:
    Set[Name]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### on_data_layer_runtime_state_changed

(OnDataLayerRuntimeStateChanged):  [Read-Write]

#### on_data_layer_state_changed

deprecated: 'on_data_layer_state_changed' was renamed to 'on_data_layer_runtime_state_changed'.

#### set_data_layer_instance_runtime_state

x.set_data_layer_instance_runtime_state(data_layer_asset, state, is_recursive=False) -> None
Set Data Layer Instance Runtime State
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer_asset (DataLayerAsset): 
    state (DataLayerRuntimeState): 
    is_recursive (bool):

#### set_data_layer_runtime_state

x.set_data_layer_runtime_state(data_layer, state, is_recursive=False) -> None
Set Data Layer Runtime State

Args:
    data_layer (ActorDataLayer): 
    state (DataLayerRuntimeState): 
    is_recursive (bool):

#### set_data_layer_runtime_state_by_label

x.set_data_layer_runtime_state_by_label(data_layer_label, state, is_recursive=False) -> None
Set Data Layer Runtime State by Label

Args:
    data_layer_label (Name): 
    state (DataLayerRuntimeState): 
    is_recursive (bool):

#### set_data_layer_state

x.set_data_layer_state(data_layer, state) -> None
Set Data Layer State
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer (ActorDataLayer): 
    state (DataLayerStateType):

#### set_data_layer_state_by_label

x.set_data_layer_state_by_label(data_layer_label, state) -> None
Set Data Layer State by Label
deprecated: DataLayerSubsystem is deprecated, use the equivalent function in DataLayerManager

Args:
    data_layer_label (Name): 
    state (DataLayerStateType):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## EditorActorSubsystem

UEditorActorUtilitiesSubsystem
Subsystem for exposing actor related utilities to scripts,

**C++ Source:**

- **Module**: UnrealEd
- **File**: EditorActorSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_delete_actors_begin`` (OnDeleteActorsBegin):  [Read-Write]
- ``on_delete_actors_end`` (OnDeleteActorsEnd):  [Read-Write]
- ``on_duplicate_actors_begin`` (OnEditCutActorsBegin):  [Read-Write]
- ``on_duplicate_actors_end`` (OnDuplicateActorsEnd):  [Read-Write]
- ``on_edit_copy_actors_begin`` (OnEditCopyActorsBegin):  [Read-Write]
- ``on_edit_copy_actors_end`` (OnEditCopyActorsEnd):  [Read-Write]
- ``on_edit_cut_actors_begin`` (OnEditCutActorsBegin):  [Read-Write]
- ``on_edit_cut_actors_end`` (OnEditCutActorsEnd):  [Read-Write]
- ``on_edit_paste_actors_begin`` (OnEditPasteActorsBegin):  [Read-Write]
- ``on_edit_paste_actors_end`` (OnEditPasteActorsEnd):  [Read-Write]
- ``on_new_actors_dropped`` (OnEditNewActorsDropped):  [Read-Write]
- ``on_new_actors_placed`` (OnEditNewActorsPlaced):  [Read-Write]

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### clear_actor_selection_set

x.clear_actor_selection_set() -> None
Remove all actors from the selection set

#### convert_actors

x.convert_actors(actors, actor_class, static_mesh_package_path) -> Array[Actor]
Replace in the level all Actors provided with a new actor of type ActorClass. Destroy all Actors provided.

Args:
    actors (Array[Actor]): List of Actors to replace.
    actor_class (type(Class)): Class/Blueprint of the new actor that will be spawn.
    static_mesh_package_path (str): If the list contains Brushes and it is requested to change them to StaticMesh, StaticMeshPackagePath is the package path to where the StaticMesh will be created. ie. /Game/MyFolder/

Returns:
    Array[Actor]:

#### delete_selected_actors

x.delete_selected_actors(world) -> None
Delete all the selected actors in the given world

Args:
    world (World): The world the actors are selected in.

#### destroy_actor

x.destroy_actor(actor_to_destroy) -> bool
Destroy the actor from the world editor. Notify the Editor that the actor got destroyed.

Args:
    actor_to_destroy (Actor): Actor to destroy.

Returns:
    bool: True if the operation succeeds.

#### destroy_actors

x.destroy_actors(actors_to_destroy) -> bool
Destroy the actors from the world editor. Notify the Editor that the actor got destroyed.

Args:
    actors_to_destroy (Array[Actor]): Actors to destroy.

Returns:
    bool: True if the operation succeeds.

#### duplicate_actor

x.duplicate_actor(actor_to_duplicate, to_world=None, offset=[0.000000, 0.000000, 0.000000]) -> Actor
Duplicate an actor from the world editor.

Args:
    actor_to_duplicate (Actor): Actor to duplicate.
    to_world (World): World to place the duplicated actor in.
    offset (Vector): Translation to offset duplicated actor by.

Returns:
    Actor: The duplicated actor, or none if it didn't succeed

#### duplicate_actors

x.duplicate_actors(actors_to_duplicate, to_world=None, offset=[0.000000, 0.000000, 0.000000]) -> Array[Actor]
Duplicate actors from the world editor.

Args:
    actors_to_duplicate (Array[Actor]): Actors to duplicate.
    to_world (World): World to place the duplicated actors in. *
    offset (Vector): Translation to offset duplicated actors by.

Returns:
    Array[Actor]: The duplicated actors, or empty if it didn't succeed

#### duplicate_selected_actors

x.duplicate_selected_actors(world) -> None
Duplicate all the selected actors in the given world

Args:
    world (World): The world the actors are selected in.

#### get_actor_reference

x.get_actor_reference(path_to_actor) -> Actor
Attempts to find the actor specified by PathToActor in the current editor world

Args:
    path_to_actor (str): The path to the actor (e.g. PersistentLevel.PlayerStart)

Returns:
    Actor: A reference to the actor, or none if it wasn't found

#### get_all_level_actors

x.get_all_level_actors() -> Array[Actor]
Find all loaded Actors in the world editor. Exclude actor that are pending kill, in PIE, PreviewEditor, ...

Returns:
    Array[Actor]: List of found Actors

#### get_all_level_actors_components

x.get_all_level_actors_components() -> Array[ActorComponent]
Find all loaded ActorComponent own by an actor in the world editor. Exclude actor that are pending kill, in PIE, PreviewEditor, ...

Returns:
    Array[ActorComponent]: List of found ActorComponent

#### get_selected_level_actors

x.get_selected_level_actors() -> Array[Actor]
Find all loaded Actors that are selected in the world editor. Exclude actor that are pending kill, in PIE, PreviewEditor, ...

Returns:
    Array[Actor]: List of found Actors

#### invert_selection

x.invert_selection(world) -> None
Invert the selection in the given world

Args:
    world (World): The world the selection is in.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### on_delete_actors_begin

(OnDeleteActorsBegin):  [Read-Write]

#### on_delete_actors_end

(OnDeleteActorsEnd):  [Read-Write]

#### on_duplicate_actors_begin

(OnEditCutActorsBegin):  [Read-Write]

#### on_duplicate_actors_end

(OnDuplicateActorsEnd):  [Read-Write]

#### on_edit_copy_actors_begin

(OnEditCopyActorsBegin):  [Read-Write]

#### on_edit_copy_actors_end

(OnEditCopyActorsEnd):  [Read-Write]

#### on_edit_cut_actors_begin

(OnEditCutActorsBegin):  [Read-Write]

#### on_edit_cut_actors_end

(OnEditCutActorsEnd):  [Read-Write]

#### on_edit_paste_actors_begin

(OnEditPasteActorsBegin):  [Read-Write]

#### on_edit_paste_actors_end

(OnEditPasteActorsEnd):  [Read-Write]

#### on_new_actors_dropped

(OnEditNewActorsDropped):  [Read-Write]

#### on_new_actors_placed

(OnEditNewActorsPlaced):  [Read-Write]

#### select_all

x.select_all(world) -> None
Select all actors and BSP models in the given world, except those which are hidden

Args:
    world (World): The world the actors are to be selected in.

#### select_all_children

x.select_all_children(recurse_children) -> None
Select all children actors of the current selection.

Args:
    recurse_children (bool): True to recurse through all descendants of the children

#### select_nothing

x.select_nothing() -> None
Selects nothing in the editor (another way to clear the selection)

#### set_actor_selection_state

x.set_actor_selection_state(actor, should_be_selected) -> None
Set the selection state for the selected actor

Args:
    actor (Actor): 
    should_be_selected (bool):

#### set_actor_transform

x.set_actor_transform(actor, world_transform) -> bool
Sets the world transform of the given actor, if possible.

Args:
    actor (Actor): 
    world_transform (Transform): 

Returns:
    bool: false if the world transform could not be set.

#### set_component_transform

x.set_component_transform(scene_component, world_transform) -> bool
Sets the world transform of the given component, if possible.

Args:
    scene_component (SceneComponent): 
    world_transform (Transform): 

Returns:
    bool: false if the world transform could not be set.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_selected_level_actors

x.set_selected_level_actors(actors_to_select) -> None
Clear the current world editor selection and select the provided actors. Exclude actor that are pending kill, in PIE, PreviewEditor, ...

Args:
    actors_to_select (Array[Actor]): Actor that should be selected in the world editor.

#### spawn_actor_from_class

x.spawn_actor_from_class(actor_class, location, rotation=[0.000000, 0.000000, 0.000000], transient=False) -> Actor
Create an actor and place it in the world editor. Can be created from a Blueprint or a Class.
The actor will be created in the current level and will be selected.

Args:
    actor_class (type(Class)): Asset to attempt to use for an actor to place.
    location (Vector): Location of the new actor.
    rotation (Rotator): 
    transient (bool): 

Returns:
    Actor: The created actor.

#### spawn_actor_from_object

x.spawn_actor_from_object(object_to_use, location, rotation=[0.000000, 0.000000, 0.000000], transient=False) -> Actor
Create an actor and place it in the world editor. The Actor can be created from a Factory, Archetype, Blueprint, Class or an Asset.
The actor will be created in the current level and will be selected.

Args:
    object_to_use (Object): Asset to attempt to use for an actor to place.
    location (Vector): Location of the new actor.
    rotation (Rotator): 
    transient (bool): 

Returns:
    Actor: The created actor.


---

## EditorAssetLibrary

Utility class to do most of the common functionalities with the ContentBrowser.
The AssetRegistryHelpers class has more complex utilities. Use FindAssetData to get a FAssetData from an Asset Path.
The Asset Path can be represented by
            ie. (Reference/Text Path)       StaticMesh'/Game/MyFolder/MyAsset.MyAsset'
            ie. (Full Name)                         StaticMesh /Game/MyFolder/MyAsset.MyAsset
            ie. (Path Name)                         /Game/MyFolder/MyAsset.MyAsset
            ie. (Package Name)                      /Game/MyFolder/MyAsset
The Directory Path can be represented by
            ie. /Game/MyNewFolder/
            ie. /Game/MyNewFolder
All operations can be slow. The editor should not be in play in editor mode. It will not work on assets of the type level.

**C++ Source:**

- **Plugin**: EditorScriptingUtilities
- **Module**: EditorScriptingUtilities
- **File**: EditorAssetLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### checkout_asset

X.checkout_asset(asset_to_checkout) -> bool
Checkout the asset from the Content Browser.

Args:
    asset_to_checkout (str): Asset Path of the asset that we want to checkout.

Returns:
    bool: True if the operation succeeds.

#### checkout_directory

X.checkout_directory(directory_path, recursive=True) -> bool
Checkout assets from the Content Browser. It will load the assets if needed.
All objects that are in the directory will be checkout. Assets will be loaded before being checkout.

Args:
    directory_path (str): Directory of the assets that to checkout.
    recursive (bool): If the AssetPath is a folder, the search will be recursive and will checkout the asset in the sub folders.

Returns:
    bool: True if the operation succeeds.

#### checkout_loaded_asset

X.checkout_loaded_asset(asset_to_checkout) -> bool
Checkout the asset from the Content Browser.

Args:
    asset_to_checkout (Object): Asset to checkout.

Returns:
    bool: True if the operation succeeds.

#### checkout_loaded_assets

X.checkout_loaded_assets(assets_to_checkout) -> bool
Checkout the assets from the Content Browser.

Args:
    assets_to_checkout (Array[Object]): 

Returns:
    bool: True if the operation succeeds.

#### consolidate_assets

X.consolidate_assets(asset_to_consolidate_to, assets_to_consolidate) -> bool
Consolidates an asset by replacing all references/uses of the provided AssetsToConsolidate with references to AssetToConsolidateTo.
This is useful when you want all references of assets to be replaced by a single asset.
The function first attempts to directly replace all relevant references located within objects that are already loaded and in memory.
Next, it deletes the AssetsToConsolidate, leaving behind object redirectors to AssetToConsolidateTo.
note: The AssetsToConsolidate are DELETED by this function.
note: Modified objects will be saved if the operation succeeds.

Args:
    asset_to_consolidate_to (Object): Asset to which all references of the AssetsToConsolidate will instead refer to after this operation completes.
    assets_to_consolidate (Array[Object]): All references to these assets will be modified to reference AssetToConsolidateTo instead.

Returns:
    bool: True if the operation succeeds.

#### delete_asset

X.delete_asset(asset_path_to_delete) -> bool
Delete the package the assets live in. All objects that live in the package will be deleted.
This is a Force Delete. It doesn't check if the asset has references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the file as deleted. The Asset will be loaded before being deleted.

Args:
    asset_path_to_delete (str): Asset Path of the asset that we want to delete.

Returns:
    bool: True if the operation succeeds.

#### delete_directory

X.delete_directory(directory_path) -> bool
Delete the packages inside a directory. If the directory is then empty, delete the directory.
This is a Force Delete. It doesn't check if the assets have references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the file as deleted. Assets will be loaded before being deleted.
The search is always recursive. It will try to delete the sub folders.

Args:
    directory_path (str): Directory that will be mark for delete and deleted.

Returns:
    bool: True if the operation succeeds.

#### delete_loaded_asset

X.delete_loaded_asset(asset_to_delete) -> bool
Delete an asset from the Content Browser that is already loaded.
This is a Force Delete. It doesn't check if the asset has references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the file as deleted.

Args:
    asset_to_delete (Object): Asset that we want to delete.

Returns:
    bool: True if the operation succeeds.

#### delete_loaded_assets

X.delete_loaded_assets(assets_to_delete) -> bool
Delete assets from the Content Browser that are already loaded.
This is a Force Delete. It doesn't check if the assets have references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the files as deleted.

Args:
    assets_to_delete (Array[Object]): Assets that we want to delete.

Returns:
    bool: True if the operation succeeds.

#### do_assets_exist

X.do_assets_exist(asset_paths) -> bool
Check if the assets exist in the Content Browser.

Args:
    asset_paths (Array[str]): Asset Path of the assets (that are not a level).

Returns:
    bool: True if they exist and it is valid.

#### does_asset_exist

X.does_asset_exist(asset_path) -> bool
Check if the asset exists in the Content Browser.

Args:
    asset_path (str): Asset Path of the asset (that is not a level).

Returns:
    bool: True if it does exist and it is valid.

#### does_directory_exist

X.does_directory_exist(directory_path) -> bool
Check is the directory exist in the Content Browser.

Args:
    directory_path (str): Long Path Name of the directory.

Returns:
    bool: True if it does exist and it is valid.

#### does_directory_have_assets

X.does_directory_have_assets(directory_path, recursive=True) -> bool
Check if there any asset that exist in the directory.

Args:
    directory_path (str): Long Path Name of the directory.
    recursive (bool): 

Returns:
    bool: True if there is any assets.

#### duplicate_asset

X.duplicate_asset(source_asset_path, destination_asset_path) -> Object
Duplicate an asset from the Content Browser. Will try to checkout the file. The Asset will be loaded before being duplicated.

Args:
    source_asset_path (str): Asset Path of the asset that we want to copy from.
    destination_asset_path (str): Asset Path of the duplicated asset.

Returns:
    Object: The duplicated object if the operation succeeds.

#### duplicate_directory

X.duplicate_directory(source_directory_path, destination_directory_path) -> bool
Duplicate asset from the Content Browser that are in the folder.
Will try to checkout the files. The Assets will be loaded before being duplicated.

Args:
    source_directory_path (str): Directory of the assets that we want to duplicate from.
    destination_directory_path (str): Directory of the duplicated asset.

Returns:
    bool: True if the operation succeeds.

#### duplicate_loaded_asset

X.duplicate_loaded_asset(source_asset, destination_asset_path) -> Object
Duplicate an asset from the Content Browser that is already loaded. Will try to checkout the file.

Args:
    source_asset (Object): Asset that we want to copy from.
    destination_asset_path (str): Asset Path of the duplicated asset.

Returns:
    Object: The duplicated object if the operation succeeds

#### find_asset_data

X.find_asset_data(asset_path) -> AssetData
Return the AssetData for the Asset that can then be used with the more complex lib AssetRegistryHelpers.

Args:
    asset_path (str): Asset Path we are trying to find.

Returns:
    AssetData: The AssetData found.

#### find_package_referencers_for_asset

X.find_package_referencers_for_asset(asset_path, load_assets_to_confirm=False) -> Array[str]
Find Package Referencers for an asset. Only Soft and Hard dependencies would be looked for.
Soft are dependencies which don't need to be loaded for the object to be used.
Had are dependencies which are required for correct usage of the source asset and must be loaded at the same time.
Other references may exist. The asset may be currently used in memory by another asset, by the editor or by code.
Package dependencies are cached with the asset. False positive can happen until all the assets are loaded and re-saved.

Args:
    asset_path (str): Asset Path of the asset that we are looking for (that is not a level).
    load_assets_to_confirm (bool): The asset and the referencers will be loaded (if not a level) to confirm the dependencies.

Returns:
    Array[str]: The package path of the referencers.

#### get_metadata_tag

X.get_metadata_tag(object, tag) -> str
Get the value associated with the given tag of a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.
    tag (Name): The tag to find in the metadata.

Returns:
    str: The string value associated with the tag.

#### get_metadata_tag_values

X.get_metadata_tag_values(object) -> Map[Name, str]
Get all tags/values of a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.

Returns:
    Map[Name, str]: The list of all Tags and Values.

#### get_path_name_for_loaded_asset

X.get_path_name_for_loaded_asset(loaded_asset) -> str
Return a valid AssetPath for a loaded asset. The asset need to be a valid asset in the Content Browser.
Similar to GetPathName(). The format will be: /Game/MyFolder/MyAsset.MyAsset

Args:
    loaded_asset (Object): Loaded Asset that exist in the Content Browser.

Returns:
    str: If valid, the asset Path of the loaded asset.

#### get_tag_values

X.get_tag_values(asset_path) -> Map[Name, str]
Gets all TagValues (from Asset Registry) associated with an (unloaded) asset as strings value.

Args:
    asset_path (str): Asset Path we are trying to find.

Returns:
    Map[Name, str]: The list of all TagName & TagValue.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### list_asset_by_tag_value

X.list_asset_by_tag_value(tag_name, tag_value) -> Array[str]
Return the list of all the assets that have the pair of Tag/Value.

Args:
    tag_name (Name): The tag associated with the assets requested.
    tag_value (str): The value associated with the assets requested.

Returns:
    Array[str]: The list of asset found.

#### list_assets

X.list_assets(directory_path, recursive=True, include_folder=False) -> Array[str]
Return the list of all the assets found in the DirectoryPath.

Args:
    directory_path (str): Directory path of the asset we want the list from.
    recursive (bool): The search will be recursive and will look in sub folders.
    include_folder (bool): The result will include folders name.

Returns:
    Array[str]: The list of asset found.

#### load_asset

X.load_asset(asset_path) -> Object
Load an asset from the Content Browser. It will verify if the object is already loaded and only load it if it's necessary.

Args:
    asset_path (str): Asset Path of the asset (that is not a level).

Returns:
    Object: Found or loaded asset.

#### load_blueprint_class

X.load_blueprint_class(asset_path) -> type(Class)
Load a Blueprint asset from the Content Browser and return its generated class. It will verify if the object is already loaded and only load it if it's necessary.

Args:
    asset_path (str): Asset Path of the Blueprint asset.

Returns:
    type(Class): Found or loaded class.

#### make_directory

X.make_directory(directory_path) -> bool
Create the directory on disk and in the Content Browser.

Args:
    directory_path (str): Long Path Name of the directory.

Returns:
    bool: True if the operation succeeds.

#### remove_metadata_tag

X.remove_metadata_tag(object, tag) -> None
Remove the given tag from a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.
    tag (Name): The tag to remove from the metadata.

#### rename_asset

X.rename_asset(source_asset_path, destination_asset_path) -> bool
Rename an asset from the Content Browser. Equivalent to a Move operation.
Will try to checkout the file. The Asset will be loaded before being renamed.

Args:
    source_asset_path (str): Asset Path of the asset that we want to copy from.
    destination_asset_path (str): Asset Path of the renamed asset.

Returns:
    bool: True if the operation succeeds.

#### rename_directory

X.rename_directory(source_directory_path, destination_directory_path) -> bool
Rename assets from the Content Browser that are in the folder.
Equivalent to a Move operation. Will try to checkout the files. The Assets will be loaded before being renamed.

Args:
    source_directory_path (str): Directory of the assets that we want to rename from.
    destination_directory_path (str): Directory of the renamed asset.

Returns:
    bool: True if the operation succeeds.

#### rename_loaded_asset

X.rename_loaded_asset(source_asset, destination_asset_path) -> bool
Rename an asset from the Content Browser that is already loaded.
Equivalent to a Move operation. Will try to checkout the files.

Args:
    source_asset (Object): Asset that we want to copy from.
    destination_asset_path (str): Asset Path of the duplicated asset.

Returns:
    bool: True if the operation succeeds.

#### save_asset

X.save_asset(asset_to_save, only_if_is_dirty=True) -> bool
Save the packages the assets live in. All objects that live in the package will be saved.
Will try to checkout the file first. The Asset will be loaded before being saved.

Args:
    asset_to_save (str): 
    only_if_is_dirty (bool): Only checkout/save the asset if it's dirty.

Returns:
    bool: True if the operation succeeds.

#### save_directory

X.save_directory(directory_path, only_if_is_dirty=True, recursive=True) -> bool
Save the packages the assets live in inside the directory. All objects that are in the directory will be saved.
Will try to checkout the file first. Assets will be loaded before being saved.

Args:
    directory_path (str): Directory that will be checked out and saved.
    only_if_is_dirty (bool): Only checkout asset that are dirty.
    recursive (bool): The search will be recursive and it will save the asset in the sub folders.

Returns:
    bool: True if the operation succeeds.

#### save_loaded_asset

X.save_loaded_asset(asset_to_save, only_if_is_dirty=True) -> bool
Save the packages the assets live in. All objects that live in the package will be saved. Will try to checkout the file.

Args:
    asset_to_save (Object): Asset that we want to save.
    only_if_is_dirty (bool): Only checkout asset that are dirty.

Returns:
    bool: True if the operation succeeds.

#### save_loaded_assets

X.save_loaded_assets(assets_to_save, only_if_is_dirty=True) -> bool
Save the packages the assets live in. All objects that live in the package will be saved. Will try to checkout the files.

Args:
    assets_to_save (Array[Object]): 
    only_if_is_dirty (bool): Only checkout asset that are dirty.

Returns:
    bool: True if the operation succeeds.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_metadata_tag

X.set_metadata_tag(object, tag, value) -> None
Set the value associated with a given tag of a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.
    tag (Name): The tag to set in the metadata.
    value (str): The string value to associate with the tag.

#### sync_browser_to_objects

X.sync_browser_to_objects(asset_paths) -> None
Sync the Content Browser to the given asset(s)

Args:
    asset_paths (Array[str]): The list of asset paths to sync to in the Content Browser


---

## EditorAssetSubsystem

UEditorAssetSubsystem
Subsystem for exposing asset related utilities to scripts.
Asset Paths can be represented in the following ways:
             (Reference/Text Path)   StaticMesh'/Game/MyFolder/MyAsset.MyAsset'
             (Full Name)                             StaticMesh /Game/MyFolder/MyAsset.MyAsset
             (Path Name)                             /Game/MyFolder/MyAsset.MyAsset
             (Package Name)                  /Game/MyFolder/MyAsset
Directory Paths can be represented in the following ways:
             /Game/MyNewFolder/
             /Game/MyNewFolder

**C++ Source:**

- **Module**: UnrealEd
- **File**: EditorAssetSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_on_extract_asset_from_file

x.add_on_extract_asset_from_file(delegate) -> None
Call this to add a callback to extract an asset from a file,
for example from a drag and drop operation.

Args:
    delegate (OnExtractAssetFromFileDynamic):

#### checkout_asset

x.checkout_asset(asset_to_checkout) -> bool
Checkout an asset.

Args:
    asset_to_checkout (str): Asset Path of the asset that we want to checkout.

Returns:
    bool: True if the operation succeeds.

#### checkout_directory

x.checkout_directory(directory_path, recursive=True) -> bool
Checkout all assets in a directory. It will load the assets if needed.
All objects that are in the directory will be checked out. Assets will be loaded before being checked out.

Args:
    directory_path (str): Directory of the assets to be checked out.
    recursive (bool): If the AssetPath is a folder, the search will be recursive and will checkout the assets in the sub folders.

Returns:
    bool: True if the operation succeeds.

#### checkout_loaded_asset

x.checkout_loaded_asset(asset_to_checkout) -> bool
Checkout the asset corresponding to an object.

Args:
    asset_to_checkout (Object): Asset to checkout.

Returns:
    bool: True if the operation succeeds.

#### checkout_loaded_assets

x.checkout_loaded_assets(assets_to_checkout) -> bool
Checkout the assets.

Args:
    assets_to_checkout (Array[Object]): Assets to checkout.

Returns:
    bool: True if the operation succeeds.

#### consolidate_assets

x.consolidate_assets(asset_to_consolidate_to, assets_to_consolidate) -> bool
Consolidates assets by replacing all references/uses of the provided AssetsToConsolidate with references to AssetToConsolidateTo.
This is useful when you want all references of assets to be replaced by a single asset.
The function first attempts to directly replace all relevant references located within objects that are already loaded and in memory.
Next, it deletes the AssetsToConsolidate, leaving behind object redirectors to AssetToConsolidateTo.
note: The AssetsToConsolidate are DELETED by this function.
note: Modified objects will be saved if the operation succeeds.

Args:
    asset_to_consolidate_to (Object): Asset to which all references of the AssetsToConsolidate will instead refer to after this operation completes.
    assets_to_consolidate (Array[Object]): All references to these assets will be modified to reference AssetToConsolidateTo instead.

Returns:
    bool: True if the operation succeeds.

#### delete_asset

x.delete_asset(asset_path_to_delete) -> bool
Delete the package an asset is in. All objects in the package will be deleted.
This is a Force Delete. It does not check if the asset has references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the file as deleted. The Asset will be loaded before being deleted.

Args:
    asset_path_to_delete (str): Asset Path of the asset to delete.

Returns:
    bool: True if the operation succeeds.

#### delete_directory

x.delete_directory(directory_path) -> bool
Delete the packages inside a directory. If the directory is then empty, delete the directory.
This is a Force Delete. It does not check if the assets have references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the file as deleted. Assets will be loaded before being deleted.
The search is always recursive. It will try to delete the sub folders.

Args:
    directory_path (str): Directory that will be marked for deletion and deleted.

Returns:
    bool: True if the operation succeeds.

#### delete_loaded_asset

x.delete_loaded_asset(asset_to_delete) -> bool
Delete an asset that is already loaded.
This is a Force Delete. It does not check if the asset has references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the file as deleted.

Args:
    asset_to_delete (Object): Asset to delete.

Returns:
    bool: True if the operation succeeds.

#### delete_loaded_assets

x.delete_loaded_assets(assets_to_delete) -> bool
Delete assets that are already loaded.
This is a Force Delete. It does not check if the assets have references in other Levels or by Actors.
It will close all the asset editors and may clear the Transaction buffer (Undo History).
Will try to mark the files as deleted.

Args:
    assets_to_delete (Array[Object]): Loaded assets to delete.

Returns:
    bool: True if the operation succeeds.

#### do_assets_exist

x.do_assets_exist(asset_paths) -> bool
Check if assets exist in the Asset Registry.

Args:
    asset_paths (Array[str]): Asset Paths of the assets to check for existence.

Returns:
    bool: True if all assets exist and are valid.

#### does_asset_exist

x.does_asset_exist(asset_path) -> bool
Check if an asset exists in the Asset Registry.

Args:
    asset_path (str): Asset Path to check for existence.

Returns:
    bool: True if the asset exists and is valid.

#### does_directory_contain_assets

x.does_directory_contain_assets(directory_path, recursive=True) -> bool
Check if a directory contains any assets.

Args:
    directory_path (str): Long Path Name of the directory.
    recursive (bool): 

Returns:
    bool: True if there is any assets.

#### does_directory_exist

x.does_directory_exist(directory_path) -> bool
Check if a directory exists.

Args:
    directory_path (str): Long Path Name of the directory.

Returns:
    bool: True if it does exist and it is valid.

#### duplicate_asset

x.duplicate_asset(source_asset_path, destination_asset_path) -> Object
Duplicate an asset. Will try to checkout the file. The Asset will be loaded before being duplicated.

Args:
    source_asset_path (str): Asset Path of the asset that we want to copy from.
    destination_asset_path (str): Asset Path of the duplicated asset.

Returns:
    Object: The duplicated object if the operation succeeds.

#### duplicate_directory

x.duplicate_directory(source_directory_path, destination_directory_path) -> bool
Duplicate a directory and the assets in it.
Will try to checkout the files. The Assets will be loaded before being duplicated.

Args:
    source_directory_path (str): Directory of the assets that we want to duplicate from.
    destination_directory_path (str): Directory of the duplicated asset.

Returns:
    bool: The duplicated object if the operation succeeds.

#### duplicate_loaded_asset

x.duplicate_loaded_asset(source_asset, destination_asset_path) -> Object
Duplicate an asset that is already loaded. Will try to checkout the file.

Args:
    source_asset (Object): Asset that we want to copy from.
    destination_asset_path (str): Asset Path of the duplicated asset.

Returns:
    Object: The duplicated object if the operation succeeds

#### find_asset_data

x.find_asset_data(asset_path) -> AssetData
Return the AssetData for the Asset that can then be used with AssetRegistryHelpers.

Args:
    asset_path (str): Asset Path to retrieve data from.

Returns:
    AssetData: The AssetData found.

#### find_package_referencers_for_asset

x.find_package_referencers_for_asset(asset_path, load_assets_to_confirm=False) -> Array[str]
Find Package Referencers for an asset. Only Soft and Hard dependencies will be looked for.
Soft are dependencies which don't need to be loaded for the object to be used.
Hard are dependencies which are required for correct usage of the source asset and must be loaded at the same time.
Other references may exist. The asset may be currently used in memory by another asset, by the editor or by code.
Package dependencies are cached with the asset. False positives can happen until all the assets are loaded and re-saved.

Args:
    asset_path (str): Asset Path of the asset that we are looking for.
    load_assets_to_confirm (bool): Whether the asset and any potential referencers will be loaded to confirm the dependencies.

Returns:
    Array[str]: The package paths of the referencers.

#### get_metadata_tag

x.get_metadata_tag(object, tag) -> str
Get the value associated with the given tag of a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.
    tag (Name): The tag to find in the metadata.

Returns:
    str: The string value associated with the tag.

#### get_metadata_tag_values

x.get_metadata_tag_values(object) -> Map[Name, str]
Get all tags/values of a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.

Returns:
    Map[Name, str]: The list of all Tags and Values.

#### get_path_name_for_loaded_asset

x.get_path_name_for_loaded_asset(loaded_asset) -> str
Return a valid AssetPath for a loaded asset.
Similar to GetPathName(). The format will be: /Game/MyFolder/MyAsset.MyAsset

Args:
    loaded_asset (Object): The loaded asset to get the path of.

Returns:
    str: If valid, the asset Path of the loaded asset.

#### get_tag_values

x.get_tag_values(asset_path) -> Map[Name, str]
Gets all TagValues (from Asset Registry) associated with an (unloaded) asset as strings value.

Args:
    asset_path (str): Asset Path we are trying to find.

Returns:
    Map[Name, str]: The list of all TagNames & TagValues.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### list_assets

x.list_assets(directory_path, recursive=True, include_folder=False) -> Array[str]
Return the list of all the assets found in the DirectoryPath.

Args:
    directory_path (str): Directory path of the asset we want the list from.
    recursive (bool): The search will be recursive and will look in sub folders.
    include_folder (bool): The result will include folders name.

Returns:
    Array[str]: The list of assets found.

#### list_assets_by_tag_value

x.list_assets_by_tag_value(tag_name, tag_value) -> Array[str]
Return the list of all the assets that have the pair of Tag/Value.

Args:
    tag_name (Name): The tag associated with the assets requested.
    tag_value (str): The value associated with the assets requested.

Returns:
    Array[str]: The list of assets found.

#### load_asset

x.load_asset(asset_path) -> Object
Load an asset. It will verify if the object is already loaded and only load it if it's necessary.

Args:
    asset_path (str): Asset Path of the asset to load

Returns:
    Object: Found or loaded asset.

#### load_blueprint_class

x.load_blueprint_class(asset_path) -> type(Class)
Load a Blueprint asset and return its generated class. It will verify if the object is already loaded and only load it if it's necessary.

Args:
    asset_path (str): Asset Path of the Blueprint asset.

Returns:
    type(Class): Found or loaded class.

#### make_directory

x.make_directory(directory_path) -> bool
Create a directory on disk.

Args:
    directory_path (str): Long Path Name of the directory.

Returns:
    bool: True if the operation succeeds.

#### remove_metadata_tag

x.remove_metadata_tag(object, tag) -> None
Remove the given tag from a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.
    tag (Name): The tag to remove from the metadata.

#### remove_on_extract_asset_from_file

x.remove_on_extract_asset_from_file(delegate) -> None
Call this to remove a callback added with AddOnExtractAssetFromFile.

Args:
    delegate (OnExtractAssetFromFileDynamic):

#### rename_asset

x.rename_asset(source_asset_path, destination_asset_path) -> bool
Rename an asset. Equivalent to a Move operation.
Will try to checkout the file. The Asset will be loaded before being renamed.

Args:
    source_asset_path (str): Asset Path of the asset that we want to copy from.
    destination_asset_path (str): Asset Path of the renamed asset.

Returns:
    bool: True if the operation succeeds.

#### rename_directory

x.rename_directory(source_directory_path, destination_directory_path) -> bool
Rename a directory. Equivalent to a Move operation moving all contained assets.
Will try to checkout the files. The Assets will be loaded before being renamed.

Args:
    source_directory_path (str): Directory of the assets that we want to rename from.
    destination_directory_path (str): Directory of the renamed asset.

Returns:
    bool: True if the operation succeeds.

#### rename_loaded_asset

x.rename_loaded_asset(source_asset, destination_asset_path) -> bool
Rename an asset that is already loaded. Equivalent to a Move operation.
Will try to checkout the file.

Args:
    source_asset (Object): Asset that we want to copy from.
    destination_asset_path (str): Asset Path of the duplicated asset.

Returns:
    bool: True if the operation succeeds.

#### save_asset

x.save_asset(asset_to_save, only_if_is_dirty=True) -> bool
Save the packages the assets live in. All objects that live in the package will be saved.
Will try to checkout the file first. The Asset will be loaded before being saved.

Args:
    asset_to_save (str): Asset Path of the asset that we want to save.
    only_if_is_dirty (bool): Only checkout/save the asset if it's dirty.

Returns:
    bool: True if the operation succeeds.

#### save_directory

x.save_directory(directory_path, only_if_is_dirty=True, recursive=True) -> bool
Save the packages the assets live in inside the directory. All objects that are in the directory will be saved.
Will try to checkout the file first. Assets will be loaded before being saved.

Args:
    directory_path (str): Directory that will be checked out and saved.
    only_if_is_dirty (bool): Only checkout asset that are dirty.
    recursive (bool): The search will be recursive and it will save the asset in the sub folders.

Returns:
    bool: True if the operation succeeds.

#### save_loaded_asset

x.save_loaded_asset(asset_to_save, only_if_is_dirty=True) -> bool
Save the package the asset lives in. All objects that live in the package will be saved. Will try to checkout the file.

Args:
    asset_to_save (Object): Asset that we want to save.
    only_if_is_dirty (bool): Only checkout asset that are dirty.

Returns:
    bool: True if the operation succeeds.

#### save_loaded_assets

x.save_loaded_assets(assets_to_save, only_if_is_dirty=True) -> bool
Save the packages the assets live in. All objects that live in the packages will be saved. Will try to checkout the files.

Args:
    assets_to_save (Array[Object]): Assets that we want to save.
    only_if_is_dirty (bool): Only checkout asset that are dirty.

Returns:
    bool: True if the operation succeeds.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_metadata_tag

x.set_metadata_tag(object, tag, value) -> None
Set the value associated with a given tag of a loaded asset's metadata.

Args:
    object (Object): The object from which to retrieve the metadata.
    tag (Name): The tag to set in the metadata.
    value (str): The string value to associate with the tag.


---

## EditorFilterLibrary

Utility class to filter a list of objects. Object should be in the World Editor.

**C++ Source:**

- **Plugin**: EditorScriptingUtilities
- **Module**: EditorScriptingUtilities
- **File**: EditorFilterLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### by_actor_label

X.by_actor_label(target_array, name_sub_string, string_match=EditorScriptingStringMatchType.CONTAINS, filter_type=EditorScriptingFilterType.INCLUDE, ignore_case=True) -> Array[Actor]
Filter the array based on the Actor's label (what we see in the editor)

Args:
    target_array (Array[Actor]): Array of Actor to filter. The array will not change.
    name_sub_string (str): The text the Actor's Label.
    string_match (EditorScriptingStringMatchType): Contains the NameSubString OR matches with the wildcard *? OR exactly the same value.
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.
    ignore_case (bool): Determines case sensitivity options for string comparisons.

Returns:
    Array[Actor]: The filtered list.

#### by_actor_tag

X.by_actor_tag(target_array, tag, filter_type=EditorScriptingFilterType.INCLUDE) -> Array[Actor]
Filter the array by Tag the Actor contains

Args:
    target_array (Array[Actor]): Array of Actor to filter. The array will not change.
    tag (Name): The exact name of the Tag the actor contains.
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.

Returns:
    Array[Actor]: The filtered list.

#### by_class

X.by_class(target_array, object_class, filter_type=EditorScriptingFilterType.INCLUDE) -> Array[Object]
Filter the array based on the Object's class.

Args:
    target_array (Array[Object]): Array of Object to filter. The array will not change.
    object_class (type(Class)): The Class of the object.
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.

Returns:
    Array[Object]: The filtered list.

#### by_id_name

X.by_id_name(target_array, name_sub_string, string_match=EditorScriptingStringMatchType.CONTAINS, filter_type=EditorScriptingFilterType.INCLUDE) -> Array[Object]
Filter the array based on the Object's ID name.

Args:
    target_array (Array[Object]): Array of Object to filter. The array will not change.
    name_sub_string (str): The text the Object's ID name.
    string_match (EditorScriptingStringMatchType): Contains the NameSubString OR matches with the wildcard *? OR exactly the same value.
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.

Returns:
    Array[Object]: The filtered list.

#### by_layer

X.by_layer(target_array, layer_name, filter_type=EditorScriptingFilterType.INCLUDE) -> Array[Actor]
Filter the array by Layer the Actor belongs to.

Args:
    target_array (Array[Actor]): Array of Actor to filter. The array will not change.
    layer_name (Name): The exact name of the Layer the actor belongs to.
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.

Returns:
    Array[Actor]: The filtered list.

#### by_level_name

X.by_level_name(target_array, level_name, filter_type=EditorScriptingFilterType.INCLUDE) -> Array[Actor]
Filter the array by Level the Actor belongs to.

Args:
    target_array (Array[Actor]): Array of Actor to filter. The array will not change.
    level_name (Name): The name of the Level the actor belongs to (same name as in the ContentBrowser).
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.

Returns:
    Array[Actor]: The filtered list.

#### by_selection

X.by_selection(target_array, filter_type=EditorScriptingFilterType.INCLUDE) -> Array[Actor]
Filter the array based on Object's selection.

Args:
    target_array (Array[Actor]): Array of Object to filter. The array will not change.
    filter_type (EditorScriptingFilterType): Should include or not the array's item if it respects the condition.

Returns:
    Array[Actor]: The filtered list.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## EditorLevelLibrary

Utility class to do most of the common functionalities in the World Editor.
The editor should not be in play in editor mode.

**C++ Source:**

- **Plugin**: EditorScriptingUtilities
- **Module**: EditorScriptingUtilities
- **File**: EditorLevelLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### clear_actor_selection_set

X.clear_actor_selection_set() -> None
Clear Actor Selection Set
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

#### convert_actors

X.convert_actors(actors, actor_class, static_mesh_package_path) -> Array[Actor]
Convert Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Args:
    actors (Array[Actor]): 
    actor_class (type(Class)): 
    static_mesh_package_path (str): 

Returns:
    Array[Actor]:

#### create_proxy_mesh_actor

X.create_proxy_mesh_actor(actors_to_merge, merge_options) -> StaticMeshActor or None
Create Proxy Mesh Actor
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    actors_to_merge (Array[StaticMeshActor]): 
    merge_options (CreateProxyMeshActorOptions): 

Returns:
    StaticMeshActor or None: 

    out_merged_actor (StaticMeshActor):

#### destroy_actor

X.destroy_actor(actor_to_destroy) -> bool
Destroy Actor
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Args:
    actor_to_destroy (Actor): 

Returns:
    bool:

#### editor_end_play

X.editor_end_play() -> None
Editor End Play

#### editor_invalidate_viewports

X.editor_invalidate_viewports() -> None
Editor Invalidate Viewports
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

#### editor_play_simulate

X.editor_play_simulate() -> None
Editor Play Simulate
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

#### editor_set_game_view

X.editor_set_game_view(game_view) -> None
Editor Set Game View
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Args:
    game_view (bool):

#### eject_pilot_level_actor

X.eject_pilot_level_actor() -> None
Eject Pilot Level Actor
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

#### get_actor_reference

X.get_actor_reference(path_to_actor) -> Actor
Get Actor Reference
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Args:
    path_to_actor (str): 

Returns:
    Actor:

#### get_all_level_actors

X.get_all_level_actors() -> Array[Actor]
Get All Level Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Returns:
    Array[Actor]:

#### get_all_level_actors_components

X.get_all_level_actors_components() -> Array[ActorComponent]
Get All Level Actors Components
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Returns:
    Array[ActorComponent]:

#### get_editor_world

X.get_editor_world() -> World
Get Editor World
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Unreal Editor Subsystem

Returns:
    World:

#### get_game_world

X.get_game_world() -> World
Get Game World
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Unreal Editor Subsystem

Returns:
    World:

#### get_level_viewport_camera_info

X.get_level_viewport_camera_info() -> (camera_location=Vector, camera_rotation=Rotator) or None
Get Level Viewport Camera Info
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Unreal Editor Subsystem

Returns:
    tuple or None: 

    camera_location (Vector): 

    camera_rotation (Rotator):

#### get_pie_worlds

X.get_pie_worlds(include_dedicated_server) -> Array[World]
Get PIEWorlds

Args:
    include_dedicated_server (bool): 

Returns:
    Array[World]:

#### get_selected_level_actors

X.get_selected_level_actors() -> Array[Actor]
Get Selected Level Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Returns:
    Array[Actor]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### join_static_mesh_actors

X.join_static_mesh_actors(actors_to_join, join_options) -> Actor
Join Static Mesh Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    actors_to_join (Array[StaticMeshActor]): 
    join_options (JoinStaticMeshActorsOptions): 

Returns:
    Actor:

#### load_level

X.load_level(asset_path) -> bool
Load Level
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Args:
    asset_path (str): 

Returns:
    bool:

#### merge_static_mesh_actors

X.merge_static_mesh_actors(actors_to_merge, merge_options) -> StaticMeshActor or None
Merge Static Mesh Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    actors_to_merge (Array[StaticMeshActor]): 
    merge_options (MergeStaticMeshActorsOptions): 

Returns:
    StaticMeshActor or None: 

    out_merged_actor (StaticMeshActor):

#### new_level

X.new_level(asset_path) -> bool
New Level
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Args:
    asset_path (str): 

Returns:
    bool:

#### new_level_from_template

X.new_level_from_template(asset_path, template_asset_path) -> bool
New Level from Template
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Args:
    asset_path (str): 
    template_asset_path (str): 

Returns:
    bool:

#### pilot_level_actor

X.pilot_level_actor(actor_to_pilot) -> None
Pilot Level Actor
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Args:
    actor_to_pilot (Actor):

#### replace_mesh_components_materials

X.replace_mesh_components_materials(mesh_components, material_to_be_replaced, new_material) -> None
Replace Mesh Components Materials
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    mesh_components (Array[MeshComponent]): 
    material_to_be_replaced (MaterialInterface): 
    new_material (MaterialInterface):

#### replace_mesh_components_materials_on_actors

X.replace_mesh_components_materials_on_actors(actors, material_to_be_replaced, new_material) -> None
Replace Mesh Components Materials on Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    actors (Array[Actor]): 
    material_to_be_replaced (MaterialInterface): 
    new_material (MaterialInterface):

#### replace_mesh_components_meshes

X.replace_mesh_components_meshes(mesh_components, mesh_to_be_replaced, new_mesh) -> None
Replace Mesh Components Meshes
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    mesh_components (Array[StaticMeshComponent]): 
    mesh_to_be_replaced (StaticMesh): 
    new_mesh (StaticMesh):

#### replace_mesh_components_meshes_on_actors

X.replace_mesh_components_meshes_on_actors(actors, mesh_to_be_replaced, new_mesh) -> None
Replace Mesh Components Meshes on Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    actors (Array[Actor]): 
    mesh_to_be_replaced (StaticMesh): 
    new_mesh (StaticMesh):

#### replace_selected_actors

X.replace_selected_actors(asset_path) -> None
Replaces the selected Actors with the same number of a different kind of Actor using the specified factory to spawn the new Actors
note that only Location, Rotation, Drawscale, Drawscale3D, Tag, and Group are copied from the old Actors

Args:
    asset_path (str):

#### save_all_dirty_levels

X.save_all_dirty_levels() -> bool
Save All Dirty Levels
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Returns:
    bool:

#### save_current_level

X.save_current_level() -> bool
Save Current Level
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Returns:
    bool:

#### select_nothing

X.select_nothing() -> None
Select Nothing
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

#### set_actor_selection_state

X.set_actor_selection_state(actor, should_be_selected) -> None
Set Actor Selection State
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Args:
    actor (Actor): 
    should_be_selected (bool):

#### set_current_level_by_name

X.set_current_level_by_name(level_name) -> bool
Set Current Level by Name
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Level Editor Subsystem

Args:
    level_name (Name): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_level_viewport_camera_info

X.set_level_viewport_camera_info(camera_location, camera_rotation) -> None
Set Level Viewport Camera Info
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Unreal Editor Subsystem

Args:
    camera_location (Vector): 
    camera_rotation (Rotator):

#### set_selected_level_actors

X.set_selected_level_actors(actors_to_select) -> None
Set Selected Level Actors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Editor Actor Utilities Subsystem

Args:
    actors_to_select (Array[Actor]):

#### spawn_actor_from_class

X.spawn_actor_from_class(actor_class, location, rotation=[0.000000, 0.000000, 0.000000], transient=False) -> Actor
Spawn Actor from Class

Args:
    actor_class (type(Class)): 
    location (Vector): 
    rotation (Rotator): 
    transient (bool): 

Returns:
    Actor:

#### spawn_actor_from_object

X.spawn_actor_from_object(object_to_use, location, rotation=[0.000000, 0.000000, 0.000000], transient=False) -> Actor
Spawn Actor from Object

Args:
    object_to_use (Object): 
    location (Vector): 
    rotation (Rotator): 
    transient (bool): 

Returns:
    Actor:


---

## EditorPythonScripting

Utility class for Python scripting functionality.

**C++ Source:**

- **Plugin**: EditorScriptingUtilities
- **Module**: EditorScriptingUtilities
- **File**: EditorPythonScriptingLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_keep_python_script_alive

X.get_keep_python_script_alive() -> bool
Returns the value of the bKeepPythonScriptAlive flag.

If this is false (default), it will close the editor during the next tick (when executing a Python script in the editor-environment using the UnrealEditor-Cmd commandline tool).
If this is true, it will not close the editor by itself, and you will have to close it manually, either by setting this value to false again, or by calling a function like unreal.SystemLibrary.quit_editor().

Returns:
    bool: The current value of the bKeepPythonScriptAlive flag.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_keep_python_script_alive

X.set_keep_python_script_alive(new_keep_alive) -> None
Sets the bKeepPythonScriptAlive flag.

If this is false (default), it will close the editor during the next tick (when executing a Python script in the editor-environment using the UnrealEditor-Cmd commandline tool).
If this is true, it will not close the editor by itself, and you will have to close it manually, either by setting this value to false again, or by calling a function like unreal.SystemLibrary.quit_editor().

Args:
    new_keep_alive (bool): The new value of the bKeepPythonScriptAlive flag.


---

## EditorSkeletalMeshLibrary

Utility class to altering and analyzing a SkeletalMesh and use the common functionalities of the SkeletalMesh Editor.
The editor should not be in play in editor mode.

**C++ Source:**

- **Plugin**: EditorScriptingUtilities
- **Module**: EditorScriptingUtilities
- **File**: EditorSkeletalMeshLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_physics_asset

X.create_physics_asset(skeletal_mesh) -> PhysicsAsset
This function creates a PhysicsAsset for the given SkeletalMesh with the same settings as if it were created through FBX import

Args:
    skeletal_mesh (SkeletalMesh): 

Returns:
    PhysicsAsset:

#### get_lod_build_settings

X.get_lod_build_settings(skeletal_mesh, lod_index) -> SkeletalMeshBuildSettings
Get Lod Build Settings
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 
    lod_index (int32): 

Returns:
    SkeletalMeshBuildSettings: 

    out_build_options (SkeletalMeshBuildSettings):

#### get_lod_count

X.get_lod_count(skeletal_mesh) -> int32
Get LODCount
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 

Returns:
    int32:

#### get_num_verts

X.get_num_verts(skeletal_mesh, lod_index) -> int32
Get Num Verts
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 
    lod_index (int32): 

Returns:
    int32:

#### import_lod

X.import_lod(base_mesh, lod_index, source_filename) -> int32
Import LOD
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    base_mesh (SkeletalMesh): 
    lod_index (int32): 
    source_filename (str): 

Returns:
    int32:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### regenerate_lod

X.regenerate_lod(skeletal_mesh, new_lod_count=0, regenerate_even_if_imported=False, generate_base_lod=False) -> bool
Regenerate LOD
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 
    new_lod_count (int32): 
    regenerate_even_if_imported (bool): 
    generate_base_lod (bool): 

Returns:
    bool:

#### reimport_all_custom_lo_ds

X.reimport_all_custom_lo_ds(skeletal_mesh) -> bool
Reimport All Custom LODs
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 

Returns:
    bool:

#### remove_lo_ds

X.remove_lo_ds(skeletal_mesh, to_remove_lo_ds) -> bool
Remove all the specified LODs. This function will remove all the valid LODs in the list.
Valid LOD is any LOD greater then 0 that exist in the skeletalmesh. We cannot remove the base LOD 0.

Args:
    skeletal_mesh (SkeletalMesh): The mesh inside which we are renaming a socket
    to_remove_lo_ds (Array[int32]): The LODs we need to remove

Returns:
    bool: true if the successfully remove all the LODs. False otherwise, but evedn if it return false it will have removed all valid LODs.

#### rename_socket

X.rename_socket(skeletal_mesh, old_name, new_name) -> bool
Rename Socket
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 
    old_name (Name): 
    new_name (Name): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_lod_build_settings

X.set_lod_build_settings(skeletal_mesh, lod_index, build_options) -> None
Set Lod Build Settings
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Skeletal Mesh Editor Subsystem

Args:
    skeletal_mesh (SkeletalMesh): 
    lod_index (int32): 
    build_options (SkeletalMeshBuildSettings):

#### strip_lod_geometry

X.strip_lod_geometry(skeletal_mesh, lod_index, texture_mask, threshold) -> bool
This function will strip all triangle in the specified LOD that don't have any UV area pointing on a black pixel in the TextureMask.
We use the UVChannel 0 to find the pixels in the texture.

Args:
    skeletal_mesh (SkeletalMesh): 
    lod_index (int32): 
    texture_mask (Texture2D): 
    threshold (float): 

Returns:
    bool:


---

## EditorStaticMeshLibrary

Utility class to altering and analyzing a StaticMesh and use the common functionalities of the Mesh Editor.
The editor should not be in play in editor mode.

**C++ Source:**

- **Plugin**: EditorScriptingUtilities
- **Module**: EditorScriptingUtilities
- **File**: EditorStaticMeshLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_simple_collisions

X.add_simple_collisions(static_mesh, shape_type) -> int32
Add Simple Collisions
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    shape_type (ScriptCollisionShapeType): 

Returns:
    int32:

#### add_simple_collisions_with_notification

X.add_simple_collisions_with_notification(static_mesh, shape_type, apply_changes) -> int32
Add Simple Collisions with Notification
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    shape_type (ScriptCollisionShapeType): 
    apply_changes (bool): 

Returns:
    int32:

#### add_uv_channel

X.add_uv_channel(static_mesh, lod_index) -> bool
Add UVChannel
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 

Returns:
    bool:

#### bulk_set_convex_decomposition_collisions

X.bulk_set_convex_decomposition_collisions(static_meshes, hull_count, max_hull_verts, hull_precision) -> bool
Bulk Set Convex Decomposition Collisions
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_meshes (Array[StaticMesh]): 
    hull_count (int32): 
    max_hull_verts (int32): 
    hull_precision (int32): 

Returns:
    bool:

#### bulk_set_convex_decomposition_collisions_with_notification

X.bulk_set_convex_decomposition_collisions_with_notification(static_meshes, hull_count, max_hull_verts, hull_precision, apply_changes) -> bool
Bulk Set Convex Decomposition Collisions with Notification
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_meshes (Array[StaticMesh]): 
    hull_count (int32): 
    max_hull_verts (int32): 
    hull_precision (int32): 
    apply_changes (bool): 

Returns:
    bool:

#### enable_section_cast_shadow

X.enable_section_cast_shadow(static_mesh, cast_shadow, lod_index, section_index) -> None
Enable Section Cast Shadow
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    cast_shadow (bool): 
    lod_index (int32): 
    section_index (int32):

#### enable_section_collision

X.enable_section_collision(static_mesh, collision_enabled, lod_index, section_index) -> None
Enable Section Collision
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    collision_enabled (bool): 
    lod_index (int32): 
    section_index (int32):

#### generate_box_uv_channel

X.generate_box_uv_channel(static_mesh, lod_index, uv_channel_index, position, orientation, size) -> bool
Generate Box UVChannel
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    uv_channel_index (int32): 
    position (Vector): 
    orientation (Rotator): 
    size (Vector): 

Returns:
    bool:

#### generate_cylindrical_uv_channel

X.generate_cylindrical_uv_channel(static_mesh, lod_index, uv_channel_index, position, orientation, tiling) -> bool
Generate Cylindrical UVChannel
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    uv_channel_index (int32): 
    position (Vector): 
    orientation (Rotator): 
    tiling (Vector2D): 

Returns:
    bool:

#### generate_planar_uv_channel

X.generate_planar_uv_channel(static_mesh, lod_index, uv_channel_index, position, orientation, tiling) -> bool
Generate Planar UVChannel
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    uv_channel_index (int32): 
    position (Vector): 
    orientation (Rotator): 
    tiling (Vector2D): 

Returns:
    bool:

#### get_collision_complexity

X.get_collision_complexity(static_mesh) -> CollisionTraceFlag
Get Collision Complexity
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    CollisionTraceFlag:

#### get_convex_collision_count

X.get_convex_collision_count(static_mesh) -> int32
Get Convex Collision Count
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    int32:

#### get_lod_build_settings

X.get_lod_build_settings(static_mesh, lod_index) -> MeshBuildSettings
Get Lod Build Settings
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 

Returns:
    MeshBuildSettings: 

    out_build_options (MeshBuildSettings):

#### get_lod_count

X.get_lod_count(static_mesh) -> int32
Get Lod Count
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    int32:

#### get_lod_reduction_settings

X.get_lod_reduction_settings(static_mesh, lod_index) -> MeshReductionSettings
Get Lod Reduction Settings
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 

Returns:
    MeshReductionSettings: 

    out_reduction_options (MeshReductionSettings):

#### get_lod_screen_sizes

X.get_lod_screen_sizes(static_mesh) -> Array[float]
Get Lod Screen Sizes
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    Array[float]:

#### get_num_uv_channels

X.get_num_uv_channels(static_mesh, lod_index) -> int32
Get Num UVChannels
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 

Returns:
    int32:

#### get_number_materials

X.get_number_materials(static_mesh) -> int32
Get Number Materials
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    int32:

#### get_number_verts

X.get_number_verts(static_mesh, lod_index) -> int32
Get Number Verts
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 

Returns:
    int32:

#### get_simple_collision_count

X.get_simple_collision_count(static_mesh) -> int32
Get Simple Collision Count
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    int32:

#### has_instance_vertex_colors

X.has_instance_vertex_colors(static_mesh_component) -> bool
Has Instance Vertex Colors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh_component (StaticMeshComponent): 

Returns:
    bool:

#### has_vertex_colors

X.has_vertex_colors(static_mesh) -> bool
Has Vertex Colors
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    bool:

#### import_lod

X.import_lod(base_static_mesh, lod_index, source_filename) -> int32
Import LOD
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    base_static_mesh (StaticMesh): 
    lod_index (int32): 
    source_filename (str): 

Returns:
    int32:

#### insert_uv_channel

X.insert_uv_channel(static_mesh, lod_index, uv_channel_index) -> bool
Insert UVChannel
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    uv_channel_index (int32): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_section_collision_enabled

X.is_section_collision_enabled(static_mesh, lod_index, section_index) -> bool
Is Section Collision Enabled
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    section_index (int32): 

Returns:
    bool:

#### reimport_all_custom_lo_ds

X.reimport_all_custom_lo_ds(static_mesh) -> bool
Reimport All Custom LODs
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    bool:

#### remove_collisions

X.remove_collisions(static_mesh) -> bool
Remove Collisions
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    bool:

#### remove_collisions_with_notification

X.remove_collisions_with_notification(static_mesh, apply_changes) -> bool
Remove Collisions with Notification
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    apply_changes (bool): 

Returns:
    bool:

#### remove_lods

X.remove_lods(static_mesh) -> bool
Remove Lods
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 

Returns:
    bool:

#### remove_uv_channel

X.remove_uv_channel(static_mesh, lod_index, uv_channel_index) -> bool
Remove UVChannel
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    uv_channel_index (int32): 

Returns:
    bool:

#### set_allow_cpu_access

X.set_allow_cpu_access(static_mesh, allow_cpu_access) -> None
Set Allow CPUAccess
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    allow_cpu_access (bool):

#### set_convex_decomposition_collisions

X.set_convex_decomposition_collisions(static_mesh, hull_count, max_hull_verts, hull_precision) -> bool
Set Convex Decomposition Collisions
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    hull_count (int32): 
    max_hull_verts (int32): 
    hull_precision (int32): 

Returns:
    bool:

#### set_convex_decomposition_collisions_with_notification

X.set_convex_decomposition_collisions_with_notification(static_mesh, hull_count, max_hull_verts, hull_precision, apply_changes) -> bool
Set Convex Decomposition Collisions with Notification
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    hull_count (int32): 
    max_hull_verts (int32): 
    hull_precision (int32): 
    apply_changes (bool): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_generate_lightmap_uv

X.set_generate_lightmap_uv(static_mesh, generate_lightmap_u_vs) -> bool
Set Generate Lightmap UVs
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    generate_lightmap_u_vs (bool): 

Returns:
    bool:

#### set_lod_build_settings

X.set_lod_build_settings(static_mesh, lod_index, build_options) -> None
Set Lod Build Settings
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    build_options (MeshBuildSettings):

#### set_lod_from_static_mesh

X.set_lod_from_static_mesh(destination_static_mesh, destination_lod_index, source_static_mesh, source_lod_index, reuse_existing_material_slots) -> int32
Set Lod from Static Mesh
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    destination_static_mesh (StaticMesh): 
    destination_lod_index (int32): 
    source_static_mesh (StaticMesh): 
    source_lod_index (int32): 
    reuse_existing_material_slots (bool): 

Returns:
    int32:

#### set_lod_reduction_settings

X.set_lod_reduction_settings(static_mesh, lod_index, reduction_options) -> None
Set Lod Reduction Settings
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    lod_index (int32): 
    reduction_options (MeshReductionSettings):

#### set_lods

X.set_lods(static_mesh, reduction_options) -> int32
Set Lods
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    reduction_options (StaticMeshReductionOptions): 

Returns:
    int32:

#### set_lods_with_notification

X.set_lods_with_notification(static_mesh, reduction_options, apply_changes) -> int32
Set Lods with Notification
deprecated: The Editor Scripting Utilities Plugin is deprecated - Use the function in Static Mesh Editor Subsystem

Args:
    static_mesh (StaticMesh): 
    reduction_options (StaticMeshReductionOptions): 
    apply_changes (bool): 

Returns:
    int32:


---

## EditorSubsystem

UEditorSubsystem
Base class for auto instanced and initialized systems that share the lifetime of the Editor

UEditorSubsystems are dynamic and will be initialized when the module is loaded if necessary.
This means that after StartupModule() is called on the module containing a subsystem,
the subsystem collection with instantiate and initialize the subsystem automatically.
If the subsystem collection is created post module load then the instances will be created at
collection initialization time.

**C++ Source:**

- **Module**: EditorSubsystem
- **File**: EditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## EditorUtilityLibrary

Expose editor utility functions to Blutilities

**C++ Source:**

- **Module**: Blutility
- **File**: EditorUtilityLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_editor_utility_widget

X.convert_to_editor_utility_widget(widget_bp) -> None
Convert to Editor Utility Widget

Args:
    widget_bp (WidgetBlueprint):

#### get_actor_reference

x.get_actor_reference(path_to_actor) -> Actor
Attempts to find the actor specified by PathToActor in the current editor world

Args:
    path_to_actor (str): The path to the actor (e.g. PersistentLevel.PlayerStart)

Returns:
    Actor: A reference to the actor, or none if it wasn't found

#### get_current_content_browser_item_path

X.get_current_content_browser_item_path() -> ContentBrowserItemPath
Gets the current content browser path if one is open, whether it is internal or virtual.

Returns:
    ContentBrowserItemPath:

#### get_current_content_browser_path

X.get_current_content_browser_path() -> str or None
Attempts to get the path for the active content browser, returns false if there is no active content browser
or if it was a virtual path

Returns:
    str or None: Whether a path was successfully returned

    out_path (str): The returned path if successfully found

#### get_selected_asset_data

X.get_selected_asset_data() -> Array[AssetData]
Gets the set of currently selected asset data

Returns:
    Array[AssetData]:

#### get_selected_assets

X.get_selected_assets() -> Array[Object]
Gets the set of currently selected assets

Returns:
    Array[Object]:

#### get_selected_assets_of_class

X.get_selected_assets_of_class(asset_class) -> Array[Object]
Get Selected Assets Of Class

Args:
    asset_class (type(Class)): 

Returns:
    Array[Object]:

#### get_selected_blueprint_classes

X.get_selected_blueprint_classes() -> Array[type(Class)]
Gets the set of currently selected classes

Returns:
    Array[type(Class)]:

#### get_selected_folder_paths

X.get_selected_folder_paths() -> Array[str]
Gets the path to the currently selected folder in the content browser

Returns:
    Array[str]:

#### get_selected_path_view_folder_paths

X.get_selected_path_view_folder_paths() -> Array[str]
Returns the folders that are selected in the path view for the content browser

Returns:
    Array[str]:

#### get_selection_bounds

X.get_selection_bounds() -> (origin=Vector, box_extent=Vector, sphere_radius=float)
Get Selection Bounds

Returns:
    tuple: 

    origin (Vector): 

    box_extent (Vector): 

    sphere_radius (float):

#### get_selection_set

X.get_selection_set() -> Array[Actor]
Get Selection Set

Returns:
    Array[Actor]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### rename_asset

X.rename_asset(asset, new_name) -> None
Renames an asset (cannot move folders)

Args:
    asset (Object): 
    new_name (str):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### sync_browser_to_folders

X.sync_browser_to_folders(folder_list) -> None
Sync the Content Browser to the given folder(s)

Args:
    folder_list (Array[str]): The list of folders to sync to in the Content Browser


---

## EditorUtilitySubsystem

Editor Utility Subsystem

**C++ Source:**

- **Module**: Blutility
- **File**: EditorUtilitySubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_begin_pie`` (OnEditorUtilityPIEEvent):  [Read-Write] Expose Begin PIE to blueprints.
- ``on_end_pie`` (OnEditorUtilityPIEEvent):  [Read-Write] Expose End PIE to blueprints.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### can_run

x.can_run(asset) -> bool
Can Run

Args:
    asset (Object): 

Returns:
    bool:

#### close_tab_by_id

x.close_tab_by_id(new_tab_id) -> bool
Given an ID for a tab, try to find and close an existing tab. Returns true if it found a tab to close.

Args:
    new_tab_id (Name): 

Returns:
    bool:

#### does_tab_exist

x.does_tab_exist(new_tab_id) -> bool
Given an ID for a tab, try to find an existing tab. Returns true if it found a tab.

Args:
    new_tab_id (Name): 

Returns:
    bool:

#### find_utility_widget_from_blueprint

x.find_utility_widget_from_blueprint(blueprint) -> EditorUtilityWidget
Given an editor utility widget blueprint, get the widget it creates. This will return a null pointer if the widget is not currently in a tab.

Args:
    blueprint (EditorUtilityWidgetBlueprint): 

Returns:
    EditorUtilityWidget:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### on_begin_pie

(OnEditorUtilityPIEEvent):  [Read-Write] Expose Begin PIE to blueprints.

#### on_end_pie

(OnEditorUtilityPIEEvent):  [Read-Write] Expose End PIE to blueprints.

#### register_and_execute_task

x.register_and_execute_task(new_task, optional_parent_task=None) -> None
Register and Execute Task

Args:
    new_task (EditorUtilityTask): 
    optional_parent_task (EditorUtilityTask):

#### register_tab_and_get_id

x.register_tab_and_get_id(blueprint) -> Name
Register Tab and Get ID

Args:
    blueprint (EditorUtilityWidgetBlueprint): 

Returns:
    Name: 

    new_tab_id (Name):

#### release_instance_of_asset

x.release_instance_of_asset(asset) -> None
Allow startup object to be garbage collected

Args:
    asset (Object):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### spawn_and_register_tab

x.spawn_and_register_tab(blueprint) -> EditorUtilityWidget
Spawn and Register Tab

Args:
    blueprint (EditorUtilityWidgetBlueprint): 

Returns:
    EditorUtilityWidget:

#### spawn_and_register_tab_and_get_id

x.spawn_and_register_tab_and_get_id(blueprint) -> (EditorUtilityWidget, new_tab_id=Name)
Spawn and Register Tab and Get ID

Args:
    blueprint (EditorUtilityWidgetBlueprint): 

Returns:
    Name: 

    new_tab_id (Name):

#### spawn_and_register_tab_with_id

x.spawn_and_register_tab_with_id(blueprint, tab_id) -> EditorUtilityWidget
Unlike SpawnAndRegisterTabAndGetID allows spawn tab while providing TabID from Python scripts or BP

Args:
    blueprint (EditorUtilityWidgetBlueprint): 
    tab_id (Name): 

Returns:
    EditorUtilityWidget:

#### spawn_registered_tab_by_id

x.spawn_registered_tab_by_id(new_tab_id) -> bool
Given an ID for a tab, try to find a tab spawner that matches, and then spawn a tab. Returns true if it was able to find a matching tab spawner

Args:
    new_tab_id (Name): 

Returns:
    bool:

#### try_run

x.try_run(asset) -> bool
Try Run

Args:
    asset (Object): 

Returns:
    bool:

#### unregister_tab_by_id

x.unregister_tab_by_id(tab_id) -> bool
Given an ID for a tab, try to close and unregister a tab that was registered through this subsystem

Args:
    tab_id (Name): 

Returns:
    bool:


---

## EditorUtilityWidget

Editor Utility Widget

**C++ Source:**

- **Module**: Blutility
- **File**: EditorUtilityWidget.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``accessible_behavior`` (SlateAccessibleBehavior):  [Read-Write] Whether or not the widget is accessible, and how to describe it. If set to custom, additional customization options will appear.
- ``accessible_summary_behavior`` (SlateAccessibleBehavior):  [Read-Write] How to describe this widget when it's being presented through a summary of a parent widget. If set to custom, additional customization options will appear.
- ``accessible_summary_text`` (Text):  [Read-Write] When AccessibleSummaryBehavior is set to Custom, this is the text that will be used to describe the widget.
- ``accessible_text`` (Text):  [Read-Write] When AccessibleBehavior is set to Custom, this is the text that will be used to describe the widget.
- ``always_reregister_with_windows_menu`` (bool):  [Read-Write] Should this widget always be re-added to the windows menu once it's opened
- ``auto_run_default_action`` (bool):  [Read-Write] Should this blueprint automatically run OnDefaultActionClicked, or should it open up a details panel to edit properties and/or offer multiple buttons
- ``can_children_be_accessible`` (bool):  [Read-Write] Whether or not children of this widget can appear as distinct accessible widgets.
- ``clipping`` (WidgetClipping):  [Read-Write] Controls how the clipping behavior of this widget.  Normally content that overflows the
  bounds of the widget continues rendering.  Enabling clipping prevents that overflowing content
  from being seen.
  
  NOTE: Elements in different clipping spaces can not be batched together, and so there is a
  performance cost to clipping.  Do not enable clipping unless a panel actually needs to prevent
  content from showing up outside its bounds.
- ``color_and_opacity`` (LinearColor):  [Read-Write] The color and opacity of this widget.  Tints all child widgets.
- ``cursor`` (MouseCursor):  [Read-Write] The cursor to show when the mouse is over the widget
- ``desired_focus_widget`` (WidgetChild):  [Read-Write]
- ``flow_direction_preference`` (FlowDirectionPreference):  [Read-Write] Allows you to set a new flow direction
- ``foreground_color`` (SlateColor):  [Read-Write] The foreground color of the widget, this is inherited by sub widgets.  Any color property
  that is marked as inherit will use this color.
- ``help_text`` (str):  [Read-Write]
- ``is_enabled`` (bool):  [Read-Write] Sets whether this widget can be modified interactively by the user
- ``is_focusable`` (bool):  [Read-Write] Setting this flag to true, allows this widget to accept focus when clicked, or when navigated to.
- ``is_volatile`` (bool):  [Read-Write] If true prevents the widget or its child's geometry or layout information from being cached.  If this widget
  changes every frame, but you want it to still be in an invalidation panel you should make it as volatile
  instead of invalidating it every frame, which would prevent the invalidation panel from actually
  ever caching anything.
- ``navigation`` (WidgetNavigation):  [Read-Write] The navigation object for this widget is optionally created if the user has configured custom
  navigation rules for this widget in the widget designer.  Those rules determine how navigation transitions
  can occur between widgets.
- ``on_visibility_changed`` (OnVisibilityChangedEvent):  [Read-Write] Called when the visibility has changed
- ``override_accessible_defaults`` (bool):  [Read-Write] Override all of the default accessibility behavior and text for this widget.
- ``override_cursor`` (bool):  [Read-Write]
- ``padding`` (Margin):  [Read-Write] The padding area around the content.
- ``pixel_snapping`` (WidgetPixelSnapping):  [Read-Write] If the widget will draw snapped to the nearest pixel.  Improves clarity but might cause visibile stepping in animation
- ``preview_background`` (Texture2D):  [Read-Write] A preview background that you can use when designing the UI to get a sense of scale on the screen.  Use
  a texture with a screenshot of your game in it, for example if you were designing a HUD.
- ``priority`` (int32):  [Read-Write]
- ``render_opacity`` (float):  [Read-Write] The opacity of the widget
- ``render_transform`` (WidgetTransform):  [Read-Write] The render transform of the widget allows for arbitrary 2D transforms to be applied to the widget.
- ``render_transform_pivot`` (Vector2D):  [Read-Write] The render transform pivot controls the location about which transforms are applied.
  This value is a normalized coordinate about which things like rotations will occur.
- ``slot`` (PanelSlot):  [Read-Write] The parent slot of the UWidget.  Allows us to easily inline edit the layout controlling this widget.
- ``stop_action`` (bool):  [Read-Write]
- ``tab_display_name`` (Text):  [Read-Write] The display name for tabs spawned with this widget
- ``tick_frequency`` (WidgetTickFrequency):  [Read-Write] This widget is allowed to tick. If this is unchecked tick will never be called, animations will not play correctly, and latent actions will not execute.
  Uncheck this for performance reasons only
- ``tool_tip_text`` (Text):  [Read-Write] Tooltip text to show when the user hovers over the widget with the mouse
- ``tool_tip_widget`` (Widget):  [Read-Only] Tooltip widget to show when the user hovers over the widget with the mouse
- ``visibility`` (SlateVisibility):  [Read-Write] The visibility of the widget

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_extension

x.add_extension(extension_type) -> UserWidgetExtension
Add the extension of the requested type.

Args:
    extension_type (type(Class)): 

Returns:
    UserWidgetExtension:

#### add_field_value_changed_delegate

x.add_field_value_changed_delegate(field_id, delegate) -> None
K2 Add Field Value Changed Delegate

Args:
    field_id (FieldNotificationId): 
    delegate (FieldValueChangedDynamicDelegate):

#### add_to_player_screen

x.add_to_player_screen(z_order=0) -> bool
Adds the widget to the game's viewport in a section dedicated to the player.  This is valuable in a split screen
game where you need to only show a widget over a player's portion of the viewport.

Args:
    z_order (int32): The higher the number, the more on top this widget will be.

Returns:
    bool:

#### add_to_viewport

x.add_to_viewport(z_order=0) -> None
Adds it to the game's viewport and fills the entire screen, unless SetDesiredSizeInViewport is called
to explicitly set the size.

Args:
    z_order (int32): The higher the number, the more on top this widget will be.

#### auto_run_default_action

(bool):  [Read-Only] Should this blueprint automatically run OnDefaultActionClicked, or should it open up a details panel to edit properties and/or offer multiple buttons

#### bind_to_animation_event

x.bind_to_animation_event(animation, delegate, animation_event, user_tag="None") -> None
Allows binding to a specific animation's event.

Args:
    animation (WidgetAnimation): the animation to listen for starting or finishing.
    delegate (WidgetAnimationDynamicEvent): the delegate to call when the animation's state changes
    animation_event (WidgetAnimationEvent): the event to watch for.
    user_tag (Name): Scopes the delegate to only be called when the animation completes with a specific tag set on it when it was played.

#### bind_to_animation_finished

x.bind_to_animation_finished(animation, delegate) -> None
Bind an animation finished delegate.

Args:
    animation (WidgetAnimation): the animation to listen for starting or finishing.
    delegate (WidgetAnimationDynamicEvent): the delegate to call when the animation's state changes

#### bind_to_animation_started

x.bind_to_animation_started(animation, delegate) -> None
Bind an animation started delegate.

Args:
    animation (WidgetAnimation): the animation to listen for starting or finishing.
    delegate (WidgetAnimationDynamicEvent): the delegate to call when the animation's state changes

#### broadcast_field_value_changed

x.broadcast_field_value_changed(field_id) -> None
K2 Broadcast Field Value Changed

Args:
    field_id (FieldNotificationId):

#### call_method

call_method(self, name: str, *args: Any, **kwargs: Mapping[str, object]) -> Any -- call a method on this object via Unreal reflection using the given ordered (tuple) or named (dict) argument data - allows calling methods that don't have Python glue

#### cancel_latent_actions

x.cancel_latent_actions() -> None
Cancels any pending Delays or timer callbacks for this widget.

#### cast

cast(cls: Type[_T], object: object) -> _T -- cast the given object to this Unreal object type or raise an exception if the cast is not possible

#### clip_to_bounds

deprecated: 'clip_to_bounds' was renamed to 'clipping'.

#### clipping

(WidgetClipping):  [Read-Write] Controls how the clipping behavior of this widget.  Normally content that overflows the
bounds of the widget continues rendering.  Enabling clipping prevents that overflowing content
from being seen.

NOTE: Elements in different clipping spaces can not be batched together, and so there is a
performance cost to clipping.  Do not enable clipping unless a panel actually needs to prevent
content from showing up outside its bounds.

#### color_and_opacity

(LinearColor):  [Read-Write] The color and opacity of this widget.  Tints all child widgets.

#### construct

x.construct() -> None
Called after the underlying slate widget is constructed.  Depending on how the slate object is used
this event may be called multiple times due to adding and removing from the hierarchy.
If you need a true called-once-when-created event, use OnInitialized.

#### cursor

(MouseCursor):  [Read-Write] The cursor to show when the mouse is over the widget

#### destruct

x.destruct() -> None
Called when a widget is no longer referenced causing the slate resource to destroyed.  Just like
Construct this event can be called multiple times.

#### flow_direction_preference

(FlowDirectionPreference):  [Read-Write] Allows you to set a new flow direction

#### flush_animations

x.flush_animations() -> None
Flushes all animations on all widgets to guarantee that any queued updates are processed before this call returns

#### force_layout_prepass

x.force_layout_prepass() -> None
Forces a pre-pass.  A pre-pass caches the desired size of the widget hierarchy owned by this widget.
One pre-pass already happens for every widget before Tick occurs.  You only need to perform another
pre-pass if you are adding child widgets this frame and want them to immediately be visible this frame.

#### force_volatile

x.force_volatile(force) -> None
Sets the forced volatility of the widget.

Args:
    force (bool):

#### foreground_color

(SlateColor):  [Read-Write] The foreground color of the widget, this is inherited by sub widgets.  Any color property
that is marked as inherit will use this color.

#### get_accessible_summary_text

x.get_accessible_summary_text() -> Text
Gets the accessible summary text from the underlying Slate accessible widget.

Returns:
    Text: The accessible summary text of the underlying Slate accessible widget. Returns an empty text if accessibility is dsabled or the underlying accessible widget is invalid.

#### get_accessible_text

x.get_accessible_text() -> Text
Gets the accessible text from the underlying Slate accessible widget

Returns:
    Text: The accessible text of the underlying Slate accessible widget. Returns an empty text if accessibility is dsabled or the underlying accessible widget is invalid.

#### get_alignment_in_viewport

x.get_alignment_in_viewport() -> Vector2D
Get Alignment in Viewport

Returns:
    Vector2D:

#### get_anchors_in_viewport

x.get_anchors_in_viewport() -> Anchors
Get Anchors in Viewport

Returns:
    Anchors:

#### get_animation_current_time

x.get_animation_current_time(animation) -> float
Gets the current time of the animation in this widget

Args:
    animation (WidgetAnimation): 

Returns:
    float: the current time of the animation.

#### get_cached_geometry

x.get_cached_geometry() -> Geometry
Gets the last geometry used to Tick the widget.  This data may not exist yet if this call happens prior to
the widget having been ticked/painted, or it may be out of date, or a frame behind.

We recommend not to use this data unless there's no other way to solve your problem.  Normally in Slate we
try and handle these issues by making a dependent widget part of the hierarchy, as to avoid frame behind
or what are referred to as hysteresis problems, both caused by depending on geometry from the previous frame
being used to advise how to layout a dependent object the current frame.

Returns:
    Geometry:

#### get_class

get_class(self) -> Class -- get the Unreal class of this instance

#### get_clipping

x.get_clipping() -> WidgetClipping
Gets the clipping state of this widget.

Returns:
    WidgetClipping:

#### get_default_object

get_default_object(cls: Type[_T]) -> _T -- get the Unreal class default object (CDO) of this type

#### get_desired_size

x.get_desired_size() -> Vector2D
Gets the widgets desired size.
NOTE: The underlying Slate widget must exist and be valid, also at least one pre-pass must
      have occurred before this value will be of any use.

Returns:
    Vector2D: The widget's desired size

#### get_editor_property

get_editor_property(self, name: str) -> object -- get the value of any property visible to the editor

#### get_extension

x.get_extension(extension_type) -> UserWidgetExtension
Find the first extension of the requested type.

Args:
    extension_type (type(Class)): 

Returns:
    UserWidgetExtension:

#### get_extensions

x.get_extensions(extension_type) -> Array[UserWidgetExtension]
Find the extensions of the requested type.

Args:
    extension_type (type(Class)): 

Returns:
    Array[UserWidgetExtension]:

#### get_fname

get_fname(self) -> Name -- get the name of this instance

#### get_full_name

get_full_name(self) -> str -- get the full name (class name + full path) of this instance

#### get_game_instance

x.get_game_instance() -> GameInstance
Gets the game instance associated with this UI.

Returns:
    GameInstance: a pointer to the owning game instance

#### get_is_enabled

x.get_is_enabled() -> bool
Gets the current enabled status of the widget

Returns:
    bool:

#### get_is_visible

x.get_is_visible() -> bool
Get Is Visible
deprecated: Use IsInViewport instead

Returns:
    bool:

#### get_name

get_name(self) -> str -- get the name of this instance

#### get_opacity

deprecated: 'get_opacity' was renamed to 'get_render_opacity'.

#### get_outer

get_outer(self) -> Any -- get the outer object from this instance (if any)

#### get_outermost

get_outermost(self) -> Package -- get the outermost object (the package) from this instance

#### get_owning_local_player

x.get_owning_local_player() -> LocalPlayer
Gets the local player associated with this UI.

Returns:
    LocalPlayer: The owning local player.

#### get_owning_player

x.get_owning_player() -> PlayerController
Gets the player controller associated with this UI.

Returns:
    PlayerController: The player controller that owns the UI.

#### get_owning_player_camera_manager

x.get_owning_player_camera_manager() -> PlayerCameraManager
Gets the player camera manager associated with this UI.

Returns:
    PlayerCameraManager: Gets the owning player camera manager that's owned by the player controller assigned to this widget.

#### get_owning_player_pawn

x.get_owning_player_pawn() -> Pawn
Gets the player pawn associated with this UI.

Returns:
    Pawn: Gets the owning player pawn that's owned by the player controller assigned to this widget.

#### get_package

get_package(self) -> Package -- get the package directly associated with this instance

#### get_paint_space_geometry

x.get_paint_space_geometry() -> Geometry
Get Paint Space Geometry

Returns:
    Geometry:

#### get_parent

x.get_parent() -> PanelWidget
Gets the parent widget

Returns:
    PanelWidget:

#### get_path_name

get_path_name(self) -> str -- get the path name of this instance

#### get_render_opacity

x.get_render_opacity() -> float
Gets the current visibility of the widget.

Returns:
    float:

#### get_render_transform_angle

x.get_render_transform_angle() -> float
Get Render Transform Angle

Returns:
    float:

#### get_tick_space_geometry

x.get_tick_space_geometry() -> Geometry
Get Tick Space Geometry

Returns:
    Geometry:

#### get_typed_outer

get_typed_outer(self, type: Union[Class, type]) -> Any -- get the first outer object of the given type from this instance (if any)

#### get_visibility

x.get_visibility() -> SlateVisibility
Gets the current visibility of the widget.

Returns:
    SlateVisibility:

#### get_world

get_world(self) -> Optional[World] -- get the world associated with this instance (if any)

#### has_any_user_focus

x.has_any_user_focus() -> bool
Returns true if this widget is focused by any user.

Returns:
    bool:

#### has_focused_descendants

x.has_focused_descendants() -> bool
Returns true if any descendant widget is focused by any user.

Returns:
    bool:

#### has_keyboard_focus

x.has_keyboard_focus() -> bool
Checks to see if this widget currently has the keyboard focus

Returns:
    bool: True if this widget has keyboard focus

#### has_mouse_capture

x.has_mouse_capture() -> bool
Checks to see if this widget is the current mouse captor

Returns:
    bool: True if this widget has captured the mouse

#### has_mouse_capture_by_user

x.has_mouse_capture_by_user(user_index, pointer_index=-1) -> bool
Checks to see if this widget is the current mouse captor

Args:
    user_index (int32): 
    pointer_index (int32): 

Returns:
    bool: True if this widget has captured the mouse with given user and pointer

#### has_user_focus

x.has_user_focus(player_controller) -> bool
Returns true if this widget is focused by a specific user.

Args:
    player_controller (PlayerController): 

Returns:
    bool:

#### has_user_focused_descendants

x.has_user_focused_descendants(player_controller) -> bool
Returns true if any descendant widget is focused by a specific user.

Args:
    player_controller (PlayerController): 

Returns:
    bool:

#### help_text

(str):  [Read-Write]

#### invalidate_layout_and_volatility

x.invalidate_layout_and_volatility() -> None
Invalidates the widget from the view of a layout caching widget that may own this widget.
will force the owning widget to redraw and cache children on the next paint pass.

#### is_animation_playing

x.is_animation_playing(animation) -> bool
Gets whether an animation is currently playing on this widget.

Args:
    animation (WidgetAnimation): The animation to check the playback status of

Returns:
    bool: True if the animation is currently playing

#### is_animation_playing_forward

x.is_animation_playing_forward(animation) -> bool
returns true if the animation is currently playing forward, false otherwise.

Args:
    animation (WidgetAnimation): The playing animation that we want to know about

Returns:
    bool:

#### is_any_animation_playing

x.is_any_animation_playing() -> bool


Returns:
    bool: True if any animation is currently playing

#### is_enabled

(bool):  [Read-Write] Sets whether this widget can be modified interactively by the user

#### is_focusable

(bool):  [Read-Write] Setting this flag to true, allows this widget to accept focus when clicked, or when navigated to.

#### is_hovered

x.is_hovered() -> bool
Returns true if the widget is currently being hovered by a pointer device

Returns:
    bool:

#### is_in_viewport

x.is_in_viewport() -> bool


Returns:
    bool: true if the widget was added to the viewport using AddToViewport or AddToPlayerScreen.

#### is_interactable

x.is_interactable() -> bool
Gets a value indicating if the widget is interactive.

Returns:
    bool:

#### is_listening_for_input_action

x.is_listening_for_input_action(action_name) -> bool
Checks if the action has a registered callback with the input component.

Args:
    action_name (Name): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_playing_animation

x.is_playing_animation() -> bool
Are we currently playing any animations?

Returns:
    bool:

#### is_rendered

x.is_rendered() -> bool
Returns true if the widget is Visible, HitTestInvisible or SelfHitTestInvisible and the Render Opacity is greater than 0.

Returns:
    bool:

#### is_visible

x.is_visible() -> bool
Returns true if the widget is Visible, HitTestInvisible or SelfHitTestInvisible.

Returns:
    bool:

#### is_volatile

(bool):  [Read-Only] If true prevents the widget or its child's geometry or layout information from being cached.  If this widget
changes every frame, but you want it to still be in an invalidation panel you should make it as volatile
instead of invalidating it every frame, which would prevent the invalidation panel from actually
ever caching anything.

#### listen_for_input_action

x.listen_for_input_action(action_name, event_type, consume, callback) -> None
Listens for a particular Player Input Action by name.  This requires that those actions are being executed, and
that we're not currently in UI-Only Input Mode.

Args:
    action_name (Name): 
    event_type (InputEventType): 
    consume (bool): 
    callback (OnInputAction):

#### modify

modify(self, always_mark_dirty: bool = True) -> bool -- inform that this instance is about to be modified (tracks changes for undo/redo if transactional)

#### navigation

(WidgetNavigation):  [Read-Only] The navigation object for this widget is optionally created if the user has configured custom
navigation rules for this widget in the widget designer.  Those rules determine how navigation transitions
can occur between widgets.

#### on_added_to_focus_path

x.on_added_to_focus_path(focus_event) -> None
If focus is gained on on this widget or on a child widget and this widget is added
to the focus path, and wasn't previously part of it, this event is called.

Args:
    focus_event (FocusEvent): FocusEvent

#### on_analog_value_changed

x.on_analog_value_changed(my_geometry, analog_input_event) -> EventReply
Called when an analog value changes on a button that supports analog

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    analog_input_event (AnalogInputEvent): Analog Event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_animation_finished

x.on_animation_finished(animation) -> None
Called when an animation has either played all the way through or is stopped

Args:
    animation (WidgetAnimation): The animation that has finished playing

#### on_animation_started

x.on_animation_started(animation) -> None
Called when an animation is started.

Args:
    animation (WidgetAnimation): the animation that started

#### on_default_action_clicked

deprecated: 'on_default_action_clicked' was renamed to 'run'.

#### on_drag_cancelled

x.on_drag_cancelled(pointer_event, operation) -> None
Called when the user cancels the drag operation, typically when they simply release the mouse button after
beginning a drag operation, but failing to complete the drag.

Args:
    pointer_event (PointerEvent): Last mouse event from when the drag was canceled.
    operation (DragDropOperation): The drag operation that was canceled.

#### on_drag_detected

x.on_drag_detected(my_geometry, pointer_event) -> DragDropOperation
Called when Slate detects that a widget started to be dragged.

Args:
    my_geometry (Geometry): 
    pointer_event (PointerEvent): MouseMove that triggered the drag

Returns:
    DragDropOperation: 

    operation (DragDropOperation): The drag operation that was detected.

#### on_drag_enter

x.on_drag_enter(my_geometry, pointer_event, operation) -> None
Called during drag and drop when the drag enters the widget.

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    pointer_event (PointerEvent): The mouse event from when the drag entered the widget.
    operation (DragDropOperation): The drag operation that entered the widget.

#### on_drag_leave

x.on_drag_leave(pointer_event, operation) -> None
Called during drag and drop when the drag leaves the widget.

Args:
    pointer_event (PointerEvent): The mouse event from when the drag left the widget.
    operation (DragDropOperation): The drag operation that entered the widget.

#### on_drag_over

x.on_drag_over(my_geometry, pointer_event, operation) -> bool
Called during drag and drop when the the mouse is being dragged over a widget.

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    pointer_event (PointerEvent): The mouse event from when the drag occurred over the widget.
    operation (DragDropOperation): The drag operation over the widget.

Returns:
    bool: 'true' to indicate that you handled the drag over operation.  Returning 'false' will cause the operation to continue to bubble up.

#### on_drop

x.on_drop(my_geometry, pointer_event, operation) -> bool
Called when the user is dropping something onto a widget.  Ends the drag and drop operation, even if no widget handles this.

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    pointer_event (PointerEvent): The mouse event from when the drag occurred over the widget.
    operation (DragDropOperation): The drag operation over the widget.

Returns:
    bool: 'true' to indicate you handled the drop operation.

#### on_focus_lost

x.on_focus_lost(focus_event) -> None
Called when this widget loses focus.  This event does not bubble.

Args:
    focus_event (FocusEvent): FocusEvent

#### on_focus_received

x.on_focus_received(my_geometry, focus_event) -> EventReply
Called when keyboard focus is given to this widget.  This event does not bubble.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    focus_event (FocusEvent): FocusEvent

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_initialized

x.on_initialized() -> None
Called once only at game time on non-template instances.
While Construct/Destruct pertain to the underlying Slate, this is called only once for the UUserWidget.
If you have one-time things to establish up-front (like binding callbacks to events on BindWidget properties), do so here.

#### on_key_char

x.on_key_char(my_geometry, character_event) -> EventReply
Called after a character is entered while this widget has focus

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    character_event (CharacterEvent): Character event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_key_down

x.on_key_down(my_geometry, key_event) -> EventReply
Called after a key (keyboard, controller, ...) is pressed when this widget has focus (this event bubbles if not handled)

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    key_event (KeyEvent): Key event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_key_up

x.on_key_up(my_geometry, key_event) -> EventReply
Called after a key (keyboard, controller, ...) is released when this widget has focus

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    key_event (KeyEvent): Key event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_motion_detected

x.on_motion_detected(my_geometry, motion_event) -> EventReply
Called when motion is detected (controller or device)
e.g. Someone tilts or shakes their controller.

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    motion_event (MotionEvent): 

Returns:
    EventReply:

#### on_mouse_button_double_click

x.on_mouse_button_double_click(my_geometry, mouse_event) -> EventReply
Called when a mouse button is double clicked.  Override this in derived classes.

Args:
    my_geometry (Geometry): Widget geometry
    mouse_event (PointerEvent): Mouse button event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_mouse_button_down

x.on_mouse_button_down(my_geometry, mouse_event) -> EventReply
The system calls this method to notify the widget that a mouse button was pressed within it. This event is bubbled.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    mouse_event (PointerEvent): Information about the input event

Returns:
    EventReply: Whether the event was handled along with possible requests for the system to take action.

#### on_mouse_button_up

x.on_mouse_button_up(my_geometry, mouse_event) -> EventReply
The system calls this method to notify the widget that a mouse button was release within it. This event is bubbled.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    mouse_event (PointerEvent): Information about the input event

Returns:
    EventReply: Whether the event was handled along with possible requests for the system to take action.

#### on_mouse_capture_lost

x.on_mouse_capture_lost() -> None
Called when mouse capture is lost if it was owned by this widget.

#### on_mouse_enter

x.on_mouse_enter(my_geometry, mouse_event) -> None
The system will use this event to notify a widget that the cursor has entered it. This event is NOT bubbled.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    mouse_event (PointerEvent): Information about the input event

#### on_mouse_leave

x.on_mouse_leave(mouse_event) -> None
The system will use this event to notify a widget that the cursor has left it. This event is NOT bubbled.

Args:
    mouse_event (PointerEvent): Information about the input event

#### on_mouse_move

x.on_mouse_move(my_geometry, mouse_event) -> EventReply
The system calls this method to notify the widget that a mouse moved within it. This event is bubbled.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    mouse_event (PointerEvent): Information about the input event

Returns:
    EventReply: Whether the event was handled along with possible requests for the system to take action.

#### on_mouse_wheel

x.on_mouse_wheel(my_geometry, mouse_event) -> EventReply
Called when the mouse wheel is spun. This event is bubbled.

Args:
    my_geometry (Geometry): 
    mouse_event (PointerEvent): Mouse event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_paint

x.on_paint(context) -> PaintContext
On Paint

Args:
    context (PaintContext): 

Returns:
    PaintContext: 

    context (PaintContext):

#### on_preview_key_down

x.on_preview_key_down(my_geometry, key_event) -> EventReply
Called after a key (keyboard, controller, ...) is pressed when this widget or a child of this widget has focus
If a widget handles this event, OnKeyDown will *not* be passed to the focused widget.

This event is primarily to allow parent widgets to consume an event before a child widget processes
it and it should be used only when there is no better design alternative.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    key_event (KeyEvent): Key event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_preview_mouse_button_down

x.on_preview_mouse_button_down(my_geometry, mouse_event) -> EventReply
Just like OnMouseButtonDown, but tunnels instead of bubbling.
If this event is handled, OnMouseButtonDown will not be sent.

Use this event sparingly as preview events generally make UIs more
difficult to reason about.

Args:
    my_geometry (Geometry): The Geometry of the widget receiving the event
    mouse_event (PointerEvent): Information about the input event

Returns:
    EventReply: Whether the event was handled along with possible requests for the system to take action.

#### on_removed_from_focus_path

x.on_removed_from_focus_path(focus_event) -> None
If focus is lost on on this widget or on a child widget and this widget is
no longer part of the focus path.

Args:
    focus_event (FocusEvent): FocusEvent

#### on_touch_ended

x.on_touch_ended(my_geometry, touch_event) -> EventReply
Called when a touchpad touch is ended (finger lifted)

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    touch_event (PointerEvent): The touch event generated

Returns:
    EventReply:

#### on_touch_force_changed

x.on_touch_force_changed(my_geometry, touch_event) -> EventReply
Called when a touchpad force has changed (user pressed down harder or let up)

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    touch_event (PointerEvent): The touch event generated

Returns:
    EventReply:

#### on_touch_gesture

x.on_touch_gesture(my_geometry, gesture_event) -> EventReply
Called when the user performs a gesture on trackpad. This event is bubbled.

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    gesture_event (PointerEvent): gesture event

Returns:
    EventReply: Returns whether the event was handled, along with other possible actions

#### on_touch_moved

x.on_touch_moved(my_geometry, touch_event) -> EventReply
Called when a touchpad touch is moved  (finger moved)

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    touch_event (PointerEvent): The touch event generated

Returns:
    EventReply:

#### on_touch_started

x.on_touch_started(my_geometry, touch_event) -> EventReply
Called when a touchpad touch is started (finger down)

Args:
    my_geometry (Geometry): The geometry of the widget receiving the event.
    touch_event (PointerEvent): The touch event generated

Returns:
    EventReply:

#### on_visibility_changed

(OnVisibilityChangedEvent):  [Read-Write] Called when the visibility has changed

#### opacity

deprecated: 'opacity' was renamed to 'render_opacity'.

#### padding

(Margin):  [Read-Write] The padding area around the content.

#### pause_animation

x.pause_animation(animation) -> float
Pauses an already running animation in this widget

Args:
    animation (WidgetAnimation): 

Returns:
    float: the time point the animation was at when it was paused, relative to its start position.  Use this as the StartAtTime when you trigger PlayAnimation.

#### pixel_snapping

(WidgetPixelSnapping):  [Read-Write] If the widget will draw snapped to the nearest pixel.  Improves clarity but might cause visibile stepping in animation

#### play_animation

x.play_animation(animation, start_at_time=0.000000, num_loops_to_play=1, play_mode=UMGSequencePlayMode.FORWARD, playback_speed=1.000000, restore_state=False) -> UMGSequencePlayer
Plays an animation in this widget a specified number of times

Args:
    animation (WidgetAnimation): The animation to play
    start_at_time (float): The time in the animation from which to start playing, relative to the start position. For looped animations, this will only affect the first playback of the animation.
    num_loops_to_play (int32): The number of times to loop this animation (0 to loop indefinitely)
    play_mode (UMGSequencePlayMode): Specifies the playback mode
    playback_speed (float): The speed at which the animation should play
    restore_state (bool): Restores widgets to their pre-animated state when the animation stops

Returns:
    UMGSequencePlayer:

#### play_animation_at_time

deprecated: 'play_animation_at_time' was renamed to 'play_animation'.

#### play_animation_forward

x.play_animation_forward(animation, playback_speed=1.000000, restore_state=False) -> UMGSequencePlayer
Plays an animation on this widget relative to it's current state forward.  You should use this version in situations where
say a user can click a button and that causes a panel to slide out, and you want to reverse that same animation to begin sliding
in the opposite direction.

Args:
    animation (WidgetAnimation): The animation to play
    playback_speed (float): The speed at which the animation should play
    restore_state (bool): Restores widgets to their pre-animated state when the animation stops

Returns:
    UMGSequencePlayer:

#### play_animation_reverse

x.play_animation_reverse(animation, playback_speed=1.000000, restore_state=False) -> UMGSequencePlayer
Plays an animation on this widget relative to it's current state in reverse.  You should use this version in situations where
say a user can click a button and that causes a panel to slide out, and you want to reverse that same animation to begin sliding
in the opposite direction.

Args:
    animation (WidgetAnimation): The animation to play
    playback_speed (float): The speed at which the animation should play
    restore_state (bool): Restores widgets to their pre-animated state when the animation stops

Returns:
    UMGSequencePlayer:

#### play_animation_time_range

x.play_animation_time_range(animation, start_at_time=0.000000, end_at_time=0.000000, num_loops_to_play=1, play_mode=UMGSequencePlayMode.FORWARD, playback_speed=1.000000, restore_state=False) -> UMGSequencePlayer
Plays an animation in this widget a specified number of times stopping at a specified time

Args:
    animation (WidgetAnimation): The animation to play
    start_at_time (float): The time in the animation from which to start playing, relative to the start position. For looped animations, this will only affect the first playback of the animation.
    end_at_time (float): The absolute time in the animation where to stop, this is only considered in the last loop.
    num_loops_to_play (int32): The number of times to loop this animation (0 to loop indefinitely)
    play_mode (UMGSequencePlayMode): Specifies the playback mode
    playback_speed (float): The speed at which the animation should play
    restore_state (bool): Restores widgets to their pre-animated state when the animation stops

Returns:
    UMGSequencePlayer:

#### play_animation_to

deprecated: 'play_animation_to' was renamed to 'play_animation_time_range'.

#### play_sound

x.play_sound(sound_to_play) -> None
Plays a sound through the UI
deprecated: Use the UGameplayStatics::PlaySound2D instead.

Args:
    sound_to_play (SoundBase):

#### pre_construct

x.pre_construct(is_design_time) -> None
Called by both the game and the editor.  Allows users to run initial setup for their widgets to better preview
the setup in the designer and since generally that same setup code is required at runtime, it's called there
as well.

**WARNING**
This is intended purely for cosmetic updates using locally owned data, you can not safely access any game related
state, if you call something that doesn't expect to be run at editor time, you may crash the editor.

In the event you save the asset with blueprint code that causes a crash on evaluation.  You can turn off
PreConstruct evaluation in the Widget Designer settings in the Editor Preferences.

Args:
    is_design_time (bool):

#### priority

(int32):  [Read-Write]

#### register_input_component

x.register_input_component() -> None
ListenForInputAction will automatically Register an Input Component with the player input system.
If you however, want to Pause and Resume, listening for a set of actions, the best way is to use
UnregisterInputComponent to pause, and RegisterInputComponent to resume listening.

#### remove_extension

x.remove_extension(extension) -> None
Remove the extension.

Args:
    extension (UserWidgetExtension):

#### remove_extensions

x.remove_extensions(extension_type) -> None
Remove all extensions of the requested type.

Args:
    extension_type (type(Class)):

#### remove_field_value_changed_delegate

x.remove_field_value_changed_delegate(field_id, delegate) -> None
K2 Remove Field Value Changed Delegate

Args:
    field_id (FieldNotificationId): 
    delegate (FieldValueChangedDynamicDelegate):

#### remove_from_parent

x.remove_from_parent() -> None
Removes the widget from its parent widget.  If this widget was added to the player's screen or the viewport
it will also be removed from those containers.

#### remove_from_viewport

x.remove_from_viewport() -> None
Remove from Viewport
deprecated: Use RemoveFromParent instead

#### rename

rename(self, name: Union[Name, str]="None", outer: Optional[Object]=None) -> bool -- rename this instance and/or change its outer

#### render_opacity

(float):  [Read-Write] The opacity of the widget

#### render_transform

(WidgetTransform):  [Read-Write] The render transform of the widget allows for arbitrary 2D transforms to be applied to the widget.

#### render_transform_pivot

(Vector2D):  [Read-Write] The render transform pivot controls the location about which transforms are applied.
This value is a normalized coordinate about which things like rotations will occur.

#### reset_cursor

x.reset_cursor() -> None
Resets the cursor to use on the widget, removing any customization for it.

#### reverse_animation

x.reverse_animation(animation) -> None
If an animation is playing, this function will reverse the playback.

Args:
    animation (WidgetAnimation): The playing animation that we want to reverse

#### run

x.run() -> None
The default action called when the widget is invoked if bAutoRunDefaultAction=true (it is never called otherwise)

#### set_alignment_in_viewport

x.set_alignment_in_viewport(alignment) -> None
Set Alignment in Viewport

Args:
    alignment (Vector2D):

#### set_all_navigation_rules

x.set_all_navigation_rules(rule, widget_to_focus) -> None
Sets the widget navigation rules for all directions. This can only be called on widgets that are in a widget tree.

Args:
    rule (UINavigationRule): The rule to use when navigation is taking place
    widget_to_focus (Name): When using the Explicit rule, focus on this widget

#### set_anchors_in_viewport

x.set_anchors_in_viewport(anchors) -> None
Set Anchors in Viewport

Args:
    anchors (Anchors):

#### set_animation_current_time

x.set_animation_current_time(animation, time) -> None
Sets the current time of the animation in this widget. Does not change state.

Args:
    animation (WidgetAnimation): 
    time (float):

#### set_clipping

x.set_clipping(clipping) -> None
Sets the clipping state of this widget.

Args:
    clipping (WidgetClipping):

#### set_color_and_opacity

x.set_color_and_opacity(color_and_opacity) -> None
Sets the tint of the widget, this affects all child widgets.

Args:
    color_and_opacity (LinearColor): The tint to apply to all child widgets.

#### set_cursor

x.set_cursor(cursor) -> None
Sets the cursor to show over the widget.

Args:
    cursor (MouseCursor):

#### set_desired_size_in_viewport

x.set_desired_size_in_viewport(size) -> None
Set Desired Size in Viewport

Args:
    size (Vector2D):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_editor_property

set_editor_property(self, name: str, value: object, notify_mode: PropertyAccessChangeNotifyMode=PropertyAccessChangeNotifyMode.DEFAULT) -> None -- set the value of any property visible to the editor, ensuring that the pre/post change notifications are called

#### set_focus

x.set_focus() -> None
Sets the focus to this widget for the owning user

#### set_foreground_color

x.set_foreground_color(foreground_color) -> None
Sets the foreground color of the widget, this is inherited by sub widgets.  Any color property
that is marked as inherit will use this color.

Args:
    foreground_color (SlateColor): The foreground color.

#### set_input_action_blocking

x.set_input_action_blocking(should_block) -> None
Set Input Action Blocking

Args:
    should_block (bool):

#### set_input_action_priority

x.set_input_action_priority(new_priority) -> None
Set Input Action Priority

Args:
    new_priority (int32):

#### set_is_enabled

x.set_is_enabled(is_enabled) -> None
Sets the current enabled status of the widget

Args:
    is_enabled (bool):

#### set_keyboard_focus

x.set_keyboard_focus() -> None
Sets the focus to this widget.

#### set_navigation_rule

x.set_navigation_rule(direction, rule, widget_to_focus) -> None
Set Navigation Rule
deprecated: Function 'SetNavigationRule' is deprecated.

Args:
    direction (UINavigation): 
    rule (UINavigationRule): 
    widget_to_focus (Name):

#### set_navigation_rule_base

x.set_navigation_rule_base(direction, rule) -> None
Sets the widget navigation rules for a specific direction. This can only be called on widgets that are in a widget tree. This works only for non Explicit, non Custom and non CustomBoundary Rules.

Args:
    direction (UINavigation): 
    rule (UINavigationRule): The rule to use when navigation is taking place

#### set_navigation_rule_custom

x.set_navigation_rule_custom(direction, custom_delegate) -> None
Sets the widget navigation rules for a specific direction. This can only be called on widgets that are in a widget tree. This works only for Custom Rule.

Args:
    direction (UINavigation): 
    custom_delegate (CustomWidgetNavigationDelegate): Custom Delegate that will be called

#### set_navigation_rule_custom_boundary

x.set_navigation_rule_custom_boundary(direction, custom_delegate) -> None
Sets the widget navigation rules for a specific direction. This can only be called on widgets that are in a widget tree. This works only for CustomBoundary Rule.

Args:
    direction (UINavigation): 
    custom_delegate (CustomWidgetNavigationDelegate): Custom Delegate that will be called

#### set_navigation_rule_explicit

x.set_navigation_rule_explicit(direction, widget) -> None
Sets the widget navigation rules for a specific direction. This can only be called on widgets that are in a widget tree. This works only for Explicit Rule.

Args:
    direction (UINavigation): 
    widget (Widget): Focus on this widget instance

#### set_num_loops_to_play

x.set_num_loops_to_play(animation, num_loops_to_play) -> None
Changes the number of loops to play given a playing animation

Args:
    animation (WidgetAnimation): The animation that is already playing
    num_loops_to_play (int32): The number of loops to play. (0 to loop indefinitely)

#### set_opacity

deprecated: 'set_opacity' was renamed to 'set_render_opacity'.

#### set_owning_player

x.set_owning_player(local_player_controller) -> None
Sets the local player associated with this UI via PlayerController reference.

Args:
    local_player_controller (PlayerController): The PlayerController of the local player you want to be the conceptual owner of this UI.

#### set_padding

x.set_padding(padding) -> None
Sets the padding for the user widget, putting a larger gap between the widget border and it's root widget.

Args:
    padding (Margin):

#### set_playback_speed

x.set_playback_speed(animation, playback_speed=1.000000) -> None
Changes the playback rate of a playing animation

Args:
    animation (WidgetAnimation): The animation that is already playing
    playback_speed (float):

#### set_position_in_viewport

x.set_position_in_viewport(position, remove_dpi_scale=True) -> None
Sets the widgets position in the viewport.

Args:
    position (Vector2D): The 2D position to set the widget to in the viewport.
    remove_dpi_scale (bool): If you've already calculated inverse DPI, set this to false. Otherwise inverse DPI is applied to the position so that when the location is scaled by DPI, it ends up in the expected position.

#### set_render_angle

deprecated: 'set_render_angle' was renamed to 'set_render_transform_angle'.

#### set_render_opacity

x.set_render_opacity(opacity) -> None
Sets the visibility of the widget.

Args:
    opacity (float):

#### set_render_scale

x.set_render_scale(scale) -> None
Set Render Scale

Args:
    scale (Vector2D):

#### set_render_shear

x.set_render_shear(shear) -> None
Set Render Shear

Args:
    shear (Vector2D):

#### set_render_transform

x.set_render_transform(transform) -> None
Set Render Transform

Args:
    transform (WidgetTransform):

#### set_render_transform_angle

x.set_render_transform_angle(angle) -> None
Set Render Transform Angle

Args:
    angle (float):

#### set_render_transform_pivot

x.set_render_transform_pivot(pivot) -> None
Set Render Transform Pivot

Args:
    pivot (Vector2D):

#### set_render_translation

x.set_render_translation(translation) -> None
Set Render Translation

Args:
    translation (Vector2D):

#### set_tool_tip

x.set_tool_tip(widget) -> None
Sets a custom widget as the tooltip of the widget.

Args:
    widget (Widget):

#### set_tool_tip_text

x.set_tool_tip_text(tool_tip_text) -> None
Sets the tooltip text for the widget.

Args:
    tool_tip_text (Text):

#### set_user_focus

x.set_user_focus(player_controller) -> None
Sets the focus to this widget for a specific user (if setting focus for the owning user, prefer SetFocus())

Args:
    player_controller (PlayerController):

#### set_visibility

x.set_visibility(visibility) -> None
Sets the visibility of the widget.

Args:
    visibility (SlateVisibility):

#### slot

(PanelSlot):  [Read-Only] The parent slot of the UWidget.  Allows us to easily inline edit the layout controlling this widget.

#### static_class

static_class(cls) -> Class -- get the Unreal class of this type

#### stop_action

(bool):  [Read-Write]

#### stop_all_animations

x.stop_all_animations() -> None
Stop All actively running animations.

#### stop_animation

x.stop_animation(animation) -> None
Stops an already running animation in this widget

Args:
    animation (WidgetAnimation):

#### stop_animations_and_latent_actions

x.stop_animations_and_latent_actions() -> None
Cancels any pending Delays or timer callbacks for this widget, and stops all active animations on the widget.

#### stop_listening_for_all_input_actions

x.stop_listening_for_all_input_actions() -> None
Stops listening to all input actions, and unregisters the input component with the player controller.

#### stop_listening_for_input_action

x.stop_listening_for_input_action(action_name, event_type) -> None
Removes the binding for a particular action's callback.

Args:
    action_name (Name): 
    event_type (InputEventType):

#### tab_display_name

(Text):  [Read-Write] The display name for tabs spawned with this widget

#### tick

x.tick(my_geometry, delta_time) -> None
Ticks this widget.  Override in derived classes, but always call the parent implementation.

Args:
    my_geometry (Geometry): The space allotted for this widget
    delta_time (float): Real time passed since last tick

#### tick_frequency

(WidgetTickFrequency):  [Read-Only] This widget is allowed to tick. If this is unchecked tick will never be called, animations will not play correctly, and latent actions will not execute.
Uncheck this for performance reasons only

#### tool_tip_text

(Text):  [Read-Write] Tooltip text to show when the user hovers over the widget with the mouse

#### tool_tip_widget

(Widget):  [Read-Only] Tooltip widget to show when the user hovers over the widget with the mouse

#### unbind_all_from_animation_finished

x.unbind_all_from_animation_finished(animation) -> None
Unbind All from Animation Finished

Args:
    animation (WidgetAnimation):

#### unbind_all_from_animation_started

x.unbind_all_from_animation_started(animation) -> None
Unbind All from Animation Started

Args:
    animation (WidgetAnimation):

#### unbind_from_animation_finished

x.unbind_from_animation_finished(animation, delegate) -> None
Unbind an animation finished delegate.

Args:
    animation (WidgetAnimation): the animation to listen for starting or finishing.
    delegate (WidgetAnimationDynamicEvent): the delegate to call when the animation's state changes

#### unbind_from_animation_started

x.unbind_from_animation_started(animation, delegate) -> None
Unbind an animation started delegate.

Args:
    animation (WidgetAnimation): the animation to listen for starting or finishing.
    delegate (WidgetAnimationDynamicEvent): the delegate to call when the animation's state changes

#### unregister_input_component

x.unregister_input_component() -> None
StopListeningForAllInputActions will automatically Register an Input Component with the player input system.
If you however, want to Pause and Resume, listening for a set of actions, the best way is to use
UnregisterInputComponent to pause, and RegisterInputComponent to resume listening.

#### visibility

(SlateVisibility):  [Read-Write] The visibility of the widget

#### visiblity

deprecated: 'visiblity' was renamed to 'visibility'.


---

## EditorUtilityWidgetBlueprint

Editor Utility Widget Blueprint

**C++ Source:**

- **Module**: Blutility
- **File**: EditorUtilityWidgetBlueprint.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``blueprint_category`` (str):  [Read-Write] The category of the Blueprint, used to organize this Blueprint class when displayed in palette windows
- ``blueprint_description`` (str):  [Read-Write] Shows up in the content browser tooltip when the blueprint is hovered
- ``blueprint_display_name`` (str):  [Read-Write] Overrides the BP's display name in the editor UI
- ``blueprint_namespace`` (str):  [Read-Write] The namespace of this blueprint (if set, the Blueprint will be treated differently for the context menu)
- ``compile_mode`` (BlueprintCompileMode):  [Read-Write] The mode that will be used when compiling this class.
- ``deprecate`` (bool):  [Read-Write] Deprecates the Blueprint, marking the generated class with the CLASS_Deprecated flag
- ``generate_abstract_class`` (bool):  [Read-Write] Whether or not this blueprint's class is a abstract class or not.  Should set CLASS_Abstract in the KismetCompiler.
- ``generate_const_class`` (bool):  [Read-Write] Whether or not this blueprint's class is a const class or not.  Should set CLASS_Const in the KismetCompiler.
- ``hide_categories`` (Array[str]):  [Read-Write] Additional HideCategories. These are added to HideCategories from parent.
- ``is_enabled_in_debugging`` (bool):  [Read-Write] Should the widget be enabled when debugging BP
- ``is_enabled_in_pie`` (bool):  [Read-Write] Should the widget be enabled when running PIE
- ``run_construction_script_in_sequencer`` (bool):  [Read-Write] whether or not you want to continuously rerun the construction script for an actor in sequencer
- ``run_construction_script_on_drag`` (bool):  [Read-Write] whether or not you want to continuously rerun the construction script for an actor as you drag it in the editor, or only when the drag operation is complete
- ``should_cook_property_guids_value`` (ShouldCookBlueprintPropertyGuids):  [Read-Write] Whether to include the property GUIDs for the generated class in a cooked build.
  note: This option may slightly increase memory usage in a cooked build, but can avoid needing to add CoreRedirect data for Blueprint classes stored within SaveGame archives.
- ``thumbnail_custom_size`` (Vector2D):  [Read-Write]
- ``thumbnail_image`` (Texture2D):  [Read-Write]
- ``thumbnail_info`` (ThumbnailInfo):  [Read-Only] Information for thumbnail rendering
- ``thumbnail_size_mode`` (ThumbnailPreviewSizeMode):  [Read-Write]

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### call_method

call_method(self, name: str, *args: Any, **kwargs: Mapping[str, object]) -> Any -- call a method on this object via Unreal reflection using the given ordered (tuple) or named (dict) argument data - allows calling methods that don't have Python glue

#### cast

cast(cls: Type[_T], object: object) -> _T -- cast the given object to this Unreal object type or raise an exception if the cast is not possible

#### generated_class

x.generated_class() -> type(Class)
Gets the class generated when this blueprint is compiled

Returns:
    type(Class): UClass*                      The generated class

#### get_class

get_class(self) -> Class -- get the Unreal class of this instance

#### get_default_object

get_default_object(cls: Type[_T]) -> _T -- get the Unreal class default object (CDO) of this type

#### get_editor_property

get_editor_property(self, name: str) -> object -- get the value of any property visible to the editor

#### get_fname

get_fname(self) -> Name -- get the name of this instance

#### get_full_name

get_full_name(self) -> str -- get the full name (class name + full path) of this instance

#### get_name

get_name(self) -> str -- get the name of this instance

#### get_outer

get_outer(self) -> Any -- get the outer object from this instance (if any)

#### get_outermost

get_outermost(self) -> Package -- get the outermost object (the package) from this instance

#### get_package

get_package(self) -> Package -- get the package directly associated with this instance

#### get_path_name

get_path_name(self) -> str -- get the path name of this instance

#### get_typed_outer

get_typed_outer(self, type: Union[Class, type]) -> Any -- get the first outer object of the given type from this instance (if any)

#### get_world

get_world(self) -> Optional[World] -- get the world associated with this instance (if any)

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### modify

modify(self, always_mark_dirty: bool = True) -> bool -- inform that this instance is about to be modified (tracks changes for undo/redo if transactional)

#### rename

rename(self, name: Union[Name, str]="None", outer: Optional[Object]=None) -> bool -- rename this instance and/or change its outer

#### set_blueprint_variable_expose_on_spawn

x.set_blueprint_variable_expose_on_spawn(variable_name, expose_on_spawn) -> None
Sets "Expose On Spawn" to true/false on a Blueprint variable

Args:
    variable_name (Name): The variable name
    expose_on_spawn (bool): Set to true to expose on spawn

#### set_blueprint_variable_expose_to_cinematics

x.set_blueprint_variable_expose_to_cinematics(variable_name, expose_to_cinematics) -> None
Sets "Expose To Cinematics" to true/false on a Blueprint variable

Args:
    variable_name (Name): The variable name
    expose_to_cinematics (bool): Set to true to expose to cinematics

#### set_blueprint_variable_instance_editable

x.set_blueprint_variable_instance_editable(variable_name, instance_editable) -> None
Sets "Instance Editable" to true/false on a Blueprint variable

Args:
    variable_name (Name): The variable name
    instance_editable (bool): Toggle InstanceEditable

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_editor_property

set_editor_property(self, name: str, value: object, notify_mode: PropertyAccessChangeNotifyMode=PropertyAccessChangeNotifyMode.DEFAULT) -> None -- set the value of any property visible to the editor, ensuring that the pre/post change notifications are called

#### static_class

static_class(cls) -> Class -- get the Unreal class of this type


---

## EditorValidatorSubsystem

UEditorValidatorSubsystem manages all the asset validation in the engine.
The first validation handled is UObject::IsDataValid and its overridden functions.
Those validations require custom classes and are most suited to project-specific
classes. The next validation set is of all registered UEditorValidationBases.
These validators have a function to determine if they can validate a given asset,
and if they are currently enabled. They are good candidates for validating engine
classes or very specific project logic.

**C++ Source:**

- **Plugin**: DataValidation
- **Module**: DataValidation
- **File**: EditorValidatorSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``validate_on_save`` (bool):  [Read-Write] Whether it should validate assets on save inside the editor
  deprecated: Use bValidateOnSave on UDataValidationSettings instead.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_validator

x.add_validator(validator) -> None
* Adds a validator to the list, making sure it is a unique instance

Args:
    validator (EditorValidatorBase):

#### is_asset_valid

x.is_asset_valid(asset_data, validation_usecase) -> (DataValidationResult, validation_errors=Array[Text], validation_warnings=Array[Text])


Args:
    asset_data (AssetData): 
    validation_usecase (DataValidationUsecase): 

Returns:
    tuple: Returns Valid if the object pointed to by AssetData contains valid data; returns Invalid if the object contains invalid data or does not exist; returns NotValidated if no validations was performed on the object

    validation_errors (Array[Text]): 

    validation_warnings (Array[Text]):

#### is_object_valid

x.is_object_valid(object, validation_usecase) -> (DataValidationResult, validation_errors=Array[Text], validation_warnings=Array[Text])


Args:
    object (Object): 
    validation_usecase (DataValidationUsecase): 

Returns:
    tuple: Returns Valid if the object contains valid data; returns Invalid if the object contains invalid data; returns NotValidated if no validations was performed on the object

    validation_errors (Array[Text]): 

    validation_warnings (Array[Text]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### validate_assets

x.validate_assets(asset_data_list, skip_excluded_directories=True, show_if_no_failures=True) -> int32
Validate Assets
deprecated: Use ValidateAssetsWithSettings instead

Args:
    asset_data_list (Array[AssetData]): 
    skip_excluded_directories (bool): 
    show_if_no_failures (bool): 

Returns:
    int32:

#### validate_assets_with_settings

x.validate_assets_with_settings(asset_data_list, settings) -> (int32, out_results=ValidateAssetsResults)
Called to validate assets from either the UI or a commandlet

Args:
    asset_data_list (Array[AssetData]): 
    settings (ValidateAssetsSettings): Structure passing context and settings for ValidateAssetsWithSettings

Returns:
    ValidateAssetsResults: Number of assets with validation failures or warnings

    out_results (ValidateAssetsResults): More detailed information about the results of the validate assets command

#### validate_on_save

(bool):  [Read-Write] Whether it should validate assets on save inside the editor
deprecated: Use bValidateOnSave on UDataValidationSettings instead.


---

## EnhancedInputEditorSubsystem

The Enhanced Input Editor Subsystem can be used to process input outside of PIE within the editor.
Calling StartConsumingInput will allow the input preprocessor to drive Input Action delegates
to be fired in the editor.

This allows you to hook up Input Action delegates in Editor Utilities to make editor tools driven by
input.

**C++ Source:**

- **Plugin**: EnhancedInput
- **Module**: InputEditor
- **File**: EnhancedInputEditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_mapping_context

x.add_mapping_context(mapping_context, priority, options=[True, False, False]) -> None
Add a control mapping context.

Args:
    mapping_context (InputMappingContext): A set of key to action mappings to apply to this player
    priority (int32): Higher priority mappings will be applied first and, if they consume input, will block lower priority mappings.
    options (ModifyContextOptions): Options to consider when adding this mapping context.

#### add_player_mappable_config

x.add_player_mappable_config(config, options=[True, False, False]) -> None
Add Player Mappable Config
deprecated: AddPlayerMappableConfig has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    config (PlayerMappableInputConfig): 
    options (ModifyContextOptions):

#### add_player_mapped_key

deprecated: 'add_player_mapped_key' was renamed to 'k2_add_player_mapped_key_in_slot'.

#### clear_all_mappings

x.clear_all_mappings() -> None
Remove all applied mapping contexts.

#### get_all_player_mappable_action_key_mappings

x.get_all_player_mappable_action_key_mappings() -> Array[EnhancedActionKeyMapping]
Get an array of the currently applied key mappings that are marked as Player Mappable.

Returns:
    Array[EnhancedActionKeyMapping]:

#### get_all_player_mapped_keys

x.get_all_player_mapped_keys(mapping_name) -> Array[Key]
Get All Player Mapped Keys
deprecated: GetAllPlayerMappedKeys has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    mapping_name (Name): 

Returns:
    Array[Key]:

#### get_player_mapped_key

deprecated: 'get_player_mapped_key' was renamed to 'k2_get_player_mapped_key_in_slot'.

#### get_user_settings

x.get_user_settings() -> EnhancedInputUserSettings
Get User Settings

Returns:
    EnhancedInputUserSettings:

#### has_mapping_context

x.has_mapping_context(mapping_context) -> int32 or None
Check if a mapping context is applied to this subsystem's owner.

Args:
    mapping_context (InputMappingContext): The mapping context to search for on the subsystem's owner.

Returns:
    int32 or None: True if the mapping context is applied

    out_found_priority (int32): The priority of the mapping context if it is applied. -1 if the context is not applied

#### inject_input_for_action

x.inject_input_for_action(action, raw_value, modifiers, triggers) -> None
Input simulation via injection. Runs modifiers and triggers delegates as if the input had come through the underlying input system as FKeys.
Applies action modifiers and triggers on top.

Args:
    action (InputAction): The Input Action to set inject input for
    raw_value (InputActionValue): The value to set the action to
    modifiers (Array[InputModifier]): The modifiers to apply to the injected input.
    triggers (Array[InputTrigger]): The triggers to apply to the injected input.

#### inject_input_for_player_mapping

x.inject_input_for_player_mapping(mapping_name, raw_value, modifiers, triggers) -> None
Input simulation via injection. Runs modifiers and triggers delegates as if the input had come through the underlying input system as FKeys.
Applies action modifiers and triggers on top.

Args:
    mapping_name (Name): The name of the player mapping that can be used for look up an associated UInputAction object.
    raw_value (InputActionValue): The value to set the action to
    modifiers (Array[InputModifier]): The modifiers to apply to the injected input.
    triggers (Array[InputTrigger]): The triggers to apply to the injected input.

#### inject_input_vector_for_action

x.inject_input_vector_for_action(action, value, modifiers, triggers) -> None
Input simulation via injection. Runs modifiers and triggers delegates as if the input had come through the underlying input system as FKeys.
Applies action modifiers and triggers on top.

Args:
    action (InputAction): The Input Action to set inject input for
    value (Vector): The value to set the action to (the type will be controlled by the Action)
    modifiers (Array[InputModifier]): The modifiers to apply to the injected input.
    triggers (Array[InputTrigger]): The triggers to apply to the injected input.

#### inject_input_vector_for_player_mapping

x.inject_input_vector_for_player_mapping(mapping_name, value, modifiers, triggers) -> None
Input simulation via injection. Runs modifiers and triggers delegates as if the input had come through the underlying input system as FKeys.
Applies action modifiers and triggers on top.

Args:
    mapping_name (Name): The name of the player mapping that can be used for look up an associated UInputAction object.
    value (Vector): The value to set the action to (the type will be controlled by the Action)
    modifiers (Array[InputModifier]): The modifiers to apply to the injected input.
    triggers (Array[InputTrigger]): The triggers to apply to the injected input.

#### is_consuming_input

x.is_consuming_input() -> bool
Returns true if this subsystem is currently consuming input

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### k2_add_player_mapped_key_in_slot

x.k2_add_player_mapped_key_in_slot(mapping_name, new_key, key_slot=[0], options=[True, False, False]) -> int32
K2 Add Player Mapped Key in Slot
deprecated: AddPlayerMappedKeyInSlot has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    mapping_name (Name): 
    new_key (Key): 
    key_slot (PlayerMappableKeySlotData): 
    options (ModifyContextOptions): 

Returns:
    int32:

#### k2_get_player_mapped_key_in_slot

x.k2_get_player_mapped_key_in_slot(mapping_name, key_slot=[0]) -> Key
K2 Get Player Mapped Key in Slot
deprecated: K2_GetPlayerMappedKeyInSlot has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    mapping_name (Name): 
    key_slot (PlayerMappableKeySlotData): 

Returns:
    Key:

#### k2_remove_player_mapped_key_in_slot

x.k2_remove_player_mapped_key_in_slot(mapping_name, key_slot=[0], options=[True, False, False]) -> int32
Removes player mapped key in the KeySlot for mapping of MappingName.
Requests a rebuild of the player mappings.
deprecated: K2_RemovePlayerMappedKeyInSlot has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    mapping_name (Name): 
    key_slot (PlayerMappableKeySlotData): 
    options (ModifyContextOptions): 

Returns:
    int32: The number of mappings that have been removed

#### pop_input_component

x.pop_input_component(input_component) -> bool
Removes this input component onto the stack to be processed by this subsystem's tick function

Args:
    input_component (InputComponent): 

Returns:
    bool:

#### push_input_component

x.push_input_component(input_component) -> None
Pushes this input component onto the stack to be processed by this subsystem's tick function

Args:
    input_component (InputComponent):

#### query_keys_mapped_to_action

x.query_keys_mapped_to_action(action) -> Array[Key]
Returns the keys mapped to the given action in the active input mapping contexts.

Args:
    action (InputAction): 

Returns:
    Array[Key]:

#### query_map_key_in_active_context_set

x.query_map_key_in_active_context_set(input_context, action, key, blocking_issues) -> (MappingQueryResult, out_issues=Array[MappingQueryIssue])
= DefaultMappingIssues::StandardFatal

Args:
    input_context (InputMappingContext): 
    action (InputAction): 
    key (Key): 
    blocking_issues (MappingQueryIssueFlag): 

Returns:
    Array[MappingQueryIssue]: 

    out_issues (Array[MappingQueryIssue]):

#### query_map_key_in_context_set

x.query_map_key_in_context_set(prioritized_active_contexts, input_context, action, key, blocking_issues) -> (MappingQueryResult, out_issues=Array[MappingQueryIssue])
= DefaultMappingIssues::StandardFatal

Args:
    prioritized_active_contexts (Array[InputMappingContext]): 
    input_context (InputMappingContext): 
    action (InputAction): 
    key (Key): 
    blocking_issues (MappingQueryIssueFlag): 

Returns:
    Array[MappingQueryIssue]: 

    out_issues (Array[MappingQueryIssue]):

#### remove_all_player_mapped_keys

x.remove_all_player_mapped_keys(options=[True, False, False]) -> None
Remove All Player Mapped Keys
deprecated: RemoveAllPlayerMappedKeys has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    options (ModifyContextOptions):

#### remove_all_player_mapped_keys_for_mapping

x.remove_all_player_mapped_keys_for_mapping(mapping_name, options=[True, False, False]) -> int32
Remove All Player Mapped Keys for Mapping
deprecated: RemoveAllPlayerMappedKeysForMapping has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    mapping_name (Name): 
    options (ModifyContextOptions): 

Returns:
    int32:

#### remove_mapping_context

x.remove_mapping_context(mapping_context, options=[True, False, False]) -> None
Remove a specific control context.
This is safe to call even if the context is not applied.

Args:
    mapping_context (InputMappingContext): Context to remove from the player
    options (ModifyContextOptions): Options to consider when removing this input mapping context

#### remove_player_mappable_config

x.remove_player_mappable_config(config, options=[True, False, False]) -> None
Remove Player Mappable Config
deprecated: RemovePlayerMappableConfig has been deprecated, please use UEnhancedInputUserSettings instead.

Args:
    config (PlayerMappableInputConfig): 
    options (ModifyContextOptions):

#### remove_player_mapped_key

deprecated: 'remove_player_mapped_key' was renamed to 'k2_remove_player_mapped_key_in_slot'.

#### request_rebuild_control_mappings

x.request_rebuild_control_mappings(options=[True, False, False], rebuild_type=InputMappingRebuildType.REBUILD) -> None
Flag player for reapplication of all mapping contexts at the end of this frame.
This is called automatically when adding or removing mappings contexts.

Args:
    options (ModifyContextOptions): Options to consider when removing this input mapping context
    rebuild_type (InputMappingRebuildType):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### start_consuming_input

x.start_consuming_input() -> None
Start the consumption of input messages in this subsystem. This is required to have any Input Action delegates be fired.

#### start_continuous_input_injection_for_action

x.start_continuous_input_injection_for_action(action, raw_value, modifiers, triggers) -> None
Starts simulation of input via injection. This injects the given input every tick until it is stopped with StopContinuousInputInjectionForAction.

Args:
    action (InputAction): The Input Action to set inject input for
    raw_value (InputActionValue): The value to set the action to (the type will be controlled by the Action)
    modifiers (Array[InputModifier]): The modifiers to apply to the injected input.
    triggers (Array[InputTrigger]): The triggers to apply to the injected input.

#### start_continuous_input_injection_for_player_mapping

x.start_continuous_input_injection_for_player_mapping(mapping_name, raw_value, modifiers, triggers) -> None
Starts simulation of input via injection. This injects the given input every tick until it is stopped with StopContinuousInputInjectionForAction.

Args:
    mapping_name (Name): The name of the player mapping that can be used for look up an associated UInputAction object.
    raw_value (InputActionValue): The value to set the action to (the type will be controlled by the Action)
    modifiers (Array[InputModifier]): The modifiers to apply to the injected input.
    triggers (Array[InputTrigger]): The triggers to apply to the injected input.

#### stop_consuming_input

x.stop_consuming_input() -> None
Tells this subsystem to stop ticking and consuming any input. This will stop any Input Action Delegates from being called.

#### stop_continuous_input_injection_for_action

x.stop_continuous_input_injection_for_action(action) -> None
Stops continuous input injection for the given action.

Args:
    action (InputAction): The action to stop injecting input for

#### stop_continuous_input_injection_for_player_mapping

x.stop_continuous_input_injection_for_player_mapping(mapping_name) -> None
Stops continuous input injection for the given player mapping name.

Args:
    mapping_name (Name): The name of the player mapping that can be used for look up an associated UInputAction object.


---

## FunctionalTestUtilityLibrary

Used to expose C++ functions to tests that we don't want to make BP accessible
in the engine itself.

**C++ Source:**

- **Module**: FunctionalTesting
- **File**: FunctionalTestUtilityLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### trace_channel_test_util

X.trace_channel_test_util(world_context_object, batch_options, start, end, sphere_capsule_radius, capsule_half_height, box_half_size, orientation, trace_channel, object_types, profile_name, trace_complex, actors_to_ignore, ignore_self=True, draw_debug_type, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> TraceQueryTestResults
Helper function to trace and permute many options at once

Args:
    world_context_object (Object): 
    batch_options (TraceChannelTestBatchOptions): 
    start (Vector): 
    end (Vector): 
    sphere_capsule_radius (float): 
    capsule_half_height (float): 
    box_half_size (Vector): 
    orientation (Rotator): 
    trace_channel (TraceTypeQuery): 
    object_types (Array[ObjectTypeQuery]): 
    profile_name (Name): 
    trace_complex (bool): 
    actors_to_ignore (Array[Actor]): 
    ignore_self (bool): 
    draw_debug_type (DrawDebugTrace): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    TraceQueryTestResults:


---

## LayersSubsystem

Layers Subsystem

**C++ Source:**

- **Module**: UnrealEd
- **File**: LayersSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_actor_to_layer

x.add_actor_to_layer(actor, layer_name) -> bool
Adds the actor to the named layer.

Args:
    actor (Actor): The actor to add to the named layer
    layer_name (Name): The name of the layer to add the actor to

Returns:
    bool: true if the actor was added.  false is returned if the actor already belongs to the layer.

#### add_actor_to_layers

x.add_actor_to_layers(actor, layer_names) -> bool
Adds the provided actor to the named layers.

Args:
    actor (Actor): The actor to add to the provided layers
    layer_names (Array[Name]): A valid list of layer names.

Returns:
    bool: true if the actor was added to at least one of the provided layers.

#### add_actors_to_layer

x.add_actors_to_layer(actors, layer_name) -> bool
Add the actors to the named layer

Args:
    actors (Array[Actor]): The actors to add to the named layer
    layer_name (Name): The name of the layer to add to

Returns:
    bool: true if at least one actor was added to the layer.  false is returned if all the actors already belonged to the layer.

#### add_actors_to_layers

x.add_actors_to_layers(actors, layer_names) -> bool
Add the actors to the named layers

Args:
    actors (Array[Actor]): The actors to add to the named layers
    layer_names (Array[Name]): A valid list of layer names.

Returns:
    bool: true if at least one actor was added to at least one layer.  false is returned if all the actors already belonged to all specified layers.

#### add_all_layer_names_to

x.add_all_layer_names_to() -> Array[Name]
Gets all known layers and appends their names to the provide array

Returns:
    Array[Name]: 

    out_layer_names (Array[Name]):

#### add_all_layers_to

x.add_all_layers_to() -> Array[Layer]
Gets all known layers and appends them to the provided array

Returns:
    Array[Layer]: 

    out_layers (Array[Layer]):

#### add_level_layer_information

x.add_level_layer_information(level) -> None
Aggregates any information regarding layers associated with the level and it contents

Args:
    level (Level): The process

#### add_selected_actors_to_layer

x.add_selected_actors_to_layer(layer_name) -> bool
Adds selected actors to the named layer.

Args:
    layer_name (Name): A layer name.

Returns:
    bool: true if at least one actor was added.  false is returned if all selected actors already belong to the named layer.

#### add_selected_actors_to_layers

x.add_selected_actors_to_layers(layer_names) -> bool
Adds selected actors to the named layers.

Args:
    layer_names (Array[Name]): A valid list of layer names.

Returns:
    bool: true if at least one actor was added.  false is returned if all selected actors already belong to the named layers.

#### append_actors_from_layer

x.append_actors_from_layer(layer_name) -> Array[Actor]
Appends all the actors associated with the specified layer.

Args:
    layer_name (Name): The layer to find actors for.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): The list to append the found actors to.

#### append_actors_from_layers

x.append_actors_from_layers(layer_names) -> Array[Actor]
Appends all the actors associated with ANY of the specified layers.

Args:
    layer_names (Array[Name]): The layers to find actors for.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): The list to append the found actors to.

#### create_layer

x.create_layer(layer_name) -> Layer
Creates a ULayer Object for the named layer

Args:
    layer_name (Name): The name of the layer to create

Returns:
    Layer: The newly created ULayer Object for the named layer

#### delete_layer

x.delete_layer(layer_to_delete) -> None
Deletes the provided layer, disassociating all actors from them

Args:
    layer_to_delete (Name): A valid layer name

#### delete_layers

x.delete_layers(layers_to_delete) -> None
Deletes all of the provided layers, disassociating all actors from them

Args:
    layers_to_delete (Array[Name]): A valid list of layer names.

#### disassociate_actor_from_layers

x.disassociate_actor_from_layers(actor) -> bool
Disassociates an Actor's layers from the layer system, general used before deleting the Actor

Args:
    actor (Actor): The actor to disassociate from the layer system

Returns:
    bool:

#### disassociate_actors_from_layers

x.disassociate_actors_from_layers(actors) -> bool
Disassociates actors from the layer system, generally used before deleting the Actors

Args:
    actors (Array[Actor]): The actors to disassociate from the layer system

Returns:
    bool:

#### editor_map_change

x.editor_map_change() -> None
Delegate handler for FEditorDelegates::MapChange. It internally calls LayersChanged.Broadcast.

#### editor_refresh_layer_browser

x.editor_refresh_layer_browser() -> None
Delegate handler for FEditorDelegates::RefreshLayerBrowser. It internally calls UpdateAllActorsVisibility to refresh the actors of each layer.

#### get_actors_from_layer

x.get_actors_from_layer(layer_name) -> Array[Actor]
Gets all the actors associated with the specified layer. Analog to AppendActorsFromLayer but it returns rather than appends the actors.

Args:
    layer_name (Name): The layer to find actors for.

Returns:
    Array[Actor]: The list to assign the found actors to.

#### get_actors_from_layers

x.get_actors_from_layers(layer_names) -> Array[Actor]
Gets all the actors associated with ANY of the specified layers. Analog to AppendActorsFromLayers but it returns rather than appends the actors.

Args:
    layer_names (Array[Name]): The layers to find actors for.

Returns:
    Array[Actor]: The list to assign the found actors to.

#### get_layer

x.get_layer(layer_name) -> Layer
Gets the ULayer Object of the named layer

Args:
    layer_name (Name): The name of the layer whose ULayer Object is returned

Returns:
    Layer: The ULayer Object of the provided layer name

#### get_selected_actors

x.get_selected_actors() -> Array[Actor]
Find and return the selected actors.

Returns:
    Array[Actor]: The selected AActor's as a TArray.

#### initialize_new_actor_layers

x.initialize_new_actor_layers(actor) -> bool
Synchronizes an newly created Actor's layers with the layer system

Args:
    actor (Actor): The actor to initialize

Returns:
    bool:

#### is_actor_valid_for_layer

x.is_actor_valid_for_layer(actor) -> bool
Checks to see if the specified actor is in an appropriate state to interact with layers

Args:
    actor (Actor): The actor to validate

Returns:
    bool:

#### is_layer

x.is_layer(layer_name) -> bool
Checks whether the ULayer Object of the provided layer name exists.

Args:
    layer_name (Name): The name of the layer whose ULayer Object to retrieve

Returns:
    bool: If true a valid ULayer Object was found; if false, a valid ULayer object was not found

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### make_all_layers_visible

x.make_all_layers_visible() -> None
Set the visibility of all layers to true

#### remove_actor_from_layer

x.remove_actor_from_layer(actor, layer_to_remove, update_stats=True) -> bool
Removes an actor from the specified layer.

Args:
    actor (Actor): The actor to remove from the provided layer
    layer_to_remove (Name): The name of the layer to remove the actor from
    update_stats (bool): 

Returns:
    bool: true if the actor was removed from the layer.  false is returned if the actor already belonged to the layer.

#### remove_actor_from_layers

x.remove_actor_from_layers(actor, layer_names, update_stats=True) -> bool
Removes the provided actor from the named layers.

Args:
    actor (Actor): The actor to remove from the provided layers
    layer_names (Array[Name]): A valid list of layer names.
    update_stats (bool): 

Returns:
    bool: true if the actor was removed from at least one of the provided layers.

#### remove_actors_from_layer

x.remove_actors_from_layer(actors, layer_name, update_stats=True) -> bool
Removes the actors from the specified layer.

Args:
    actors (Array[Actor]): The actors to remove from the provided layer
    layer_name (Name): 
    update_stats (bool): 

Returns:
    bool: true if at least one actor was removed from the layer.  false is returned if all the actors already belonged to the layer.

#### remove_actors_from_layers

x.remove_actors_from_layers(actors, layer_names, update_stats=True) -> bool
Remove the actors to the named layers

Args:
    actors (Array[Actor]): The actors to remove to the named layers
    layer_names (Array[Name]): A valid list of layer names.
    update_stats (bool): 

Returns:
    bool: true if at least one actor was removed from at least one layer.  false is returned if none of the actors belonged to any of the specified layers.

#### remove_level_layer_information

x.remove_level_layer_information(level) -> None
Purges any information regarding layers associated with the level and it contents

Args:
    level (Level): The process

#### remove_selected_actors_from_layer

x.remove_selected_actors_from_layer(layer_name) -> bool
Removes the selected actors from the named layer.

Args:
    layer_name (Name): A layer name.

Returns:
    bool: true if at least one actor was added.  false is returned if all selected actors already belong to the named layer.

#### remove_selected_actors_from_layers

x.remove_selected_actors_from_layers(layer_names) -> bool
Removes selected actors from the named layers.

Args:
    layer_names (Array[Name]): A valid list of layer names.

Returns:
    bool: true if at least one actor was removed.

#### rename_layer

x.rename_layer(original_layer_name, new_layer_name) -> bool
Renames the provided originally named layer to the provided new name

Args:
    original_layer_name (Name): The name of the layer to be renamed
    new_layer_name (Name): The new name for the layer to be renamed

Returns:
    bool:

#### select_actors_in_layer

x.select_actors_in_layer(layer_name, select, notify, select_even_if_hidden=False) -> bool
Selects/de-selects actors belonging to the named layer.

Args:
    layer_name (Name): A valid layer name.
    select (bool): If true actors are selected; if false, actors are deselected.
    notify (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified.
    select_even_if_hidden (bool): [optional]      If true even hidden actors will be selected; if false, hidden actors won't be selected.

Returns:
    bool: true if at least one actor was selected/deselected.

#### select_actors_in_layers

x.select_actors_in_layers(layer_names, select, notify, select_even_if_hidden=False) -> bool
Selects/de-selects actors belonging to the named layers.

Args:
    layer_names (Array[Name]): A valid list of layer names.
    select (bool): If true actors are selected; if false, actors are deselected.
    notify (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified
    select_even_if_hidden (bool): [optional]      If true even hidden actors will be selected; if false, hidden actors won't be selected.

Returns:
    bool: true if at least one actor was selected/deselected.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_layer_visibility

x.set_layer_visibility(layer_name, is_visible) -> None
Changes the named layer's visibility to the provided state

Args:
    layer_name (Name): The name of the layer to affect.
    is_visible (bool): If true the layer will be visible; if false, the layer will not be visible.

#### set_layers_visibility

x.set_layers_visibility(layer_names, is_visible) -> None
Changes visibility of the named layers to the provided state

Args:
    layer_names (Array[Name]): The names of the layers to affect
    is_visible (bool): If true the layers will be visible; if false, the layers will not be visible

#### toggle_layer_visibility

x.toggle_layer_visibility(layer_name) -> None
Toggles the named layer's visibility

Args:
    layer_name (Name): The name of the layer to affect

#### toggle_layers_visibility

x.toggle_layers_visibility(layer_names) -> None
Toggles the visibility of all of the named layers

Args:
    layer_names (Array[Name]): The names of the layers to affect

#### try_get_layer

x.try_get_layer(layer_name) -> Layer or None
Attempts to get the ULayer Object of the provided layer name.

Args:
    layer_name (Name): The name of the layer whose ULayer Object to retrieve

Returns:
    Layer or None: If true a valid ULayer Object was found and set to OutLayer; if false, a valid ULayer object was not found and invalid set to OutLayer

    out_layer (Layer):

#### update_actor_all_views_visibility

x.update_actor_all_views_visibility(actor) -> None
Updates per-view visibility for the given actor for all views

Args:
    actor (Actor): Actor to update

#### update_actor_visibility

x.update_actor_visibility(actor, notify_selection_change, redraw_viewports) -> (out_selection_changed=bool, out_actor_modified=bool) or None
Updates the provided actors visibility in the viewports

Args:
    actor (Actor): Actor to update
    notify_selection_change (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified
    redraw_viewports (bool): If true the viewports will be redrawn; if false, they will not

Returns:
    tuple or None: 

    out_selection_changed (bool): [OUT]      Whether the Editors selection changed

    out_actor_modified (bool): [OUT]         Whether the actor was modified

#### update_all_actors_visibility

x.update_all_actors_visibility(notify_selection_change, redraw_viewports) -> bool
Updates the visibility of all actors in the viewports

Args:
    notify_selection_change (bool): If true the Editor is notified of the selection change; if false, the Editor will not be notified
    redraw_viewports (bool): If true the viewports will be redrawn; if false, they will not

Returns:
    bool:

#### update_all_view_visibility

x.update_all_view_visibility(layer_that_changed) -> None
Updates the visibility for all actors for all views.

Args:
    layer_that_changed (Name): If one layer was changed (toggled in view pop-up, etc), then we only need to modify actors that use that layer.


---

## LevelEditorContextMenuContext

Level Editor Context Menu Context

**C++ Source:**

- **Module**: LevelEditor
- **File**: LevelEditorMenuContext.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``context_type`` (LevelEditorMenuContext):  [Read-Only]
- ``current_selection`` (TypedElementSelectionSet):  [Read-Only]
- ``cursor_world_location`` (Vector):  [Read-Only]
- ``hit_proxy_actor`` (Actor):  [Read-Only] If the ContextType is Viewport this property can be set to the HitProxy actor that triggered the ContextMenu.
- ``selected_components`` (Array[ActorComponent]):  [Read-Only]

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### context_type

(LevelEditorMenuContext):  [Read-Only]

#### current_selection

(TypedElementSelectionSet):  [Read-Only]

#### cursor_world_location

(Vector):  [Read-Only]

#### get_hit_proxy_element

x.get_hit_proxy_element() -> ScriptTypedElementHandle
Get Script Hit Proxy Element

Returns:
    ScriptTypedElementHandle:

#### hit_proxy_actor

(Actor):  [Read-Only] If the ContextType is Viewport this property can be set to the HitProxy actor that triggered the ContextMenu.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### selected_components

(Array[ActorComponent]):  [Read-Only]

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LevelEditorMenuContext

Enum to describe what a level editor context menu should be built for

**C++ Source:**

- **Module**: LevelEditor
- **File**: LevelEditorMenuContext.h

### Members

#### MAIN_MENU

Enum to describe what a level editor context menu should be built for

**C++ Source:**

- **Module**: LevelEditor
- **File**: LevelEditorMenuContext.h

#### SCENE_OUTLINER

Enum to describe what a level editor context menu should be built for

**C++ Source:**

- **Module**: LevelEditor
- **File**: LevelEditorMenuContext.h

#### VIEWPORT

Enum to describe what a level editor context menu should be built for

**C++ Source:**

- **Module**: LevelEditor
- **File**: LevelEditorMenuContext.h

#### get_display_name

get_display_name(self) -> Text -- get the UMETA display name of this type in the current culture

#### name

The name of this enum entry

#### static_enum

static_enum(cls) -> Enum -- get the Unreal enum of this type

#### value

The numeric value of this enum entry


---

## LevelEditorSubsystem

ULevelEditorSubsystem
Subsystem for exposing Level Editor related functionality to scripts

**C++ Source:**

- **Module**: LevelEditor
- **File**: LevelEditorSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_editor_camera_moved`` (OnLevelEditorEditorCameraMoved):  [Read-Write] Expose EditorCameraMoved to blueprints
- ``on_map_changed`` (OnLevelEditorMapChanged):  [Read-Write] Expose MapChanged to blueprints. Note: This executes too early for some editor scripting, consider using OnMapOpened if this doesn't work for you.
- ``on_map_opened`` (OnLevelEditorMapOpened):  [Read-Write] Expose MapOpened to blueprints
- ``on_post_save_world`` (OnLevelEditorPostSaveWorld):  [Read-Write] Expose PostSaveWorld to blueprints
- ``on_pre_save_world`` (OnLevelEditorPreSaveWorld):  [Read-Write] Expose PreSaveWorld to blueprints

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### build_light_maps

x.build_light_maps(quality=LightingBuildQuality.QUALITY_PRODUCTION, with_reflection_captures=False) -> bool
Build Light Maps and optionally the reflection captures.

Args:
    quality (LightingBuildQuality): One of the enum LightingBuildQuality value. Default is Quality_Production.
    with_reflection_captures (bool): Build the related reflection captures after building the light maps.

Returns:
    bool: True if build was successful.

#### editor_get_game_view

x.editor_get_game_view(viewport_config_key="None") -> bool
Editor Get Game View

Args:
    viewport_config_key (Name): 

Returns:
    bool:

#### editor_invalidate_viewports

x.editor_invalidate_viewports() -> None
Editor Invalidate Viewports

#### editor_play_simulate

x.editor_play_simulate() -> None
Editor Play Simulate

#### editor_request_end_play

x.editor_request_end_play() -> None
Editor Request End Play

#### editor_set_game_view

x.editor_set_game_view(game_view, viewport_config_key="None") -> None
Editor Set Game View

Args:
    game_view (bool): 
    viewport_config_key (Name):

#### eject_pilot_level_actor

x.eject_pilot_level_actor(viewport_config_key="None") -> None
Eject Pilot Level Actor

Args:
    viewport_config_key (Name):

#### get_active_viewport_config_key

x.get_active_viewport_config_key() -> Name
Get Active Viewport Config Key

Returns:
    Name:

#### get_allows_cinematic_control

x.get_allows_cinematic_control(viewport_config_key="None") -> bool
Get Allows Cinematic Control

Args:
    viewport_config_key (Name): 

Returns:
    bool:

#### get_current_level

x.get_current_level() -> Level
Get the current level used by the world editor.

Returns:
    Level: The current level

#### get_pilot_level_actor

x.get_pilot_level_actor(viewport_config_key="None") -> Actor
Get Pilot Level Actor

Args:
    viewport_config_key (Name): 

Returns:
    Actor:

#### get_selection_set

x.get_selection_set() -> TypedElementSelectionSet
Get the selection set for the current world, you can use this to track
and create changes to the level editor's selection

Returns:
    TypedElementSelectionSet:

#### get_viewport_config_keys

x.get_viewport_config_keys() -> Array[Name]
Get Viewport Config Keys

Returns:
    Array[Name]:

#### is_in_play_in_editor

x.is_in_play_in_editor() -> bool
Is in Play in Editor

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### load_level

x.load_level(asset_path) -> bool
Close the current Persistent Level (without saving it). Loads the specified level.

Args:
    asset_path (str): Asset Path of the level to be loaded. ie. /Game/MyFolder/MyAsset

Returns:
    bool: True if the operation succeeds.

#### new_level

x.new_level(asset_path) -> bool
Close the current Persistent Level (without saving it). Create a new blank Level and save it. Load the new created level.

Args:
    asset_path (str): Asset Path of where the level will be saved. ie. /Game/MyFolder/MyAsset

Returns:
    bool: True if the operation succeeds.

#### new_level_from_template

x.new_level_from_template(asset_path, template_asset_path) -> bool
Close the current Persistent Level (without saving it). Create a new Level base on another level and save it. Load the new created level.

Args:
    asset_path (str): Asset Path of where the level will be saved. ie. /Game/MyFolder/MyAsset
    template_asset_path (str): Level to be used as Template. ie. /Game/MyFolder/MyAsset

Returns:
    bool: True if the operation succeeds.

#### on_editor_camera_moved

(OnLevelEditorEditorCameraMoved):  [Read-Write] Expose EditorCameraMoved to blueprints

#### on_map_changed

(OnLevelEditorMapChanged):  [Read-Write] Expose MapChanged to blueprints. Note: This executes too early for some editor scripting, consider using OnMapOpened if this doesn't work for you.

#### on_map_opened

(OnLevelEditorMapOpened):  [Read-Write] Expose MapOpened to blueprints

#### on_post_save_world

(OnLevelEditorPostSaveWorld):  [Read-Write] Expose PostSaveWorld to blueprints

#### on_pre_save_world

(OnLevelEditorPreSaveWorld):  [Read-Write] Expose PreSaveWorld to blueprints

#### pilot_level_actor

x.pilot_level_actor(actor_to_pilot, viewport_config_key="None") -> None
Pilot Level Actor

Args:
    actor_to_pilot (Actor): 
    viewport_config_key (Name):

#### save_all_dirty_levels

x.save_all_dirty_levels() -> bool
Saves all Level currently loaded by the World Editor.

Returns:
    bool: True if the operation succeeds.

#### save_current_level

x.save_current_level() -> bool
Saves the specified Level. Must already be saved at lease once to have a valid path.

Returns:
    bool: True if the operation succeeds.

#### set_allows_cinematic_control

x.set_allows_cinematic_control(allow, viewport_config_key="None") -> None
Set Allows Cinematic Control

Args:
    allow (bool): 
    viewport_config_key (Name):

#### set_current_level_by_name

x.set_current_level_by_name(level_name) -> bool
Set the current level used by the world editor.
If more than one level shares the same name, the first one encounter of that level name will be used.

Args:
    level_name (Name): The name of the Level the actor belongs to (same name as in the ContentBrowser).

Returns:
    bool: True if the operation succeeds.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LevelSequenceEditorBlueprintLibrary

Level Sequence Editor Blueprint Library

**C++ Source:**

- **Plugin**: LevelSequenceEditor
- **Module**: LevelSequenceEditor
- **File**: LevelSequenceEditorBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### close_level_sequence

X.close_level_sequence() -> None
* Close

#### delete_color_for_channels

X.delete_color_for_channels(class_) -> str
Delete for specified channel idendified by it's class and identifier.

Args:
    class_ (type(Class)): 

Returns:
    str: 

    identifier (str):

#### empty_selection

X.empty_selection() -> None
Empties the current selection.

#### focus_level_sequence

X.focus_level_sequence(sub_section) -> None
* Focus/view the sequence associated to the given sub sequence section.

Args:
    sub_section (MovieSceneSubSection):

#### focus_parent_sequence

X.focus_parent_sequence() -> None
* Focus/view the parent sequence, popping out of the current sub sequence section.

#### get_bound_objects

X.get_bound_objects(object_binding) -> Array[Object]
Get the object bound to the given binding ID with the current level sequence editor

Args:
    object_binding (MovieSceneObjectBindingID): 

Returns:
    Array[Object]:

#### get_current_level_sequence

X.get_current_level_sequence() -> LevelSequence
* Get the currently opened root level sequence asset

Returns:
    LevelSequence:

#### get_current_local_time

X.get_current_local_time() -> int32
Get the current local playback position in frames

Returns:
    int32:

#### get_current_time

X.get_current_time() -> int32
Get the current global playback position in frames

Returns:
    int32:

#### get_custom_color_for_channel

X.get_custom_color_for_channel(class_, identifier) -> LinearColor
Get custom color for specified channel idendified by it's class and identifier,if none exists will return white

Args:
    class_ (type(Class)): 
    identifier (str): 

Returns:
    LinearColor:

#### get_focused_level_sequence

X.get_focused_level_sequence() -> LevelSequence
* Get the currently focused/viewed level sequence asset if there is a hierarchy of sequences.

Returns:
    LevelSequence:

#### get_playback_speed

X.get_playback_speed() -> float
Get playback speed of the current level sequence

Returns:
    float:

#### get_selected_bindings

X.get_selected_bindings() -> Array[MovieSceneBindingProxy]
Gets the currently selected object bindings

Returns:
    Array[MovieSceneBindingProxy]:

#### get_selected_channels

X.get_selected_channels() -> Array[SequencerChannelProxy]
Gets the currently selected channels.

Returns:
    Array[SequencerChannelProxy]:

#### get_selected_folders

X.get_selected_folders() -> Array[MovieSceneFolder]
Gets the currently selected folders.

Returns:
    Array[MovieSceneFolder]:

#### get_selected_objects

X.get_selected_objects() -> Array[Guid]
Get Selected Objects
deprecated: GetSelectedObjects is deprecated, please use GetSelectedBindings which returns an array of FMovieSceneBindingProxy

Returns:
    Array[Guid]:

#### get_selected_sections

X.get_selected_sections() -> Array[MovieSceneSection]
Gets the currently selected sections.

Returns:
    Array[MovieSceneSection]:

#### get_selected_tracks

X.get_selected_tracks() -> Array[MovieSceneTrack]
Gets the currently selected tracks.

Returns:
    Array[MovieSceneTrack]:

#### get_selection_range_end

X.get_selection_range_end() -> int32
Get the selection range end frame.

Returns:
    int32:

#### get_selection_range_start

X.get_selection_range_start() -> int32
Get the selection range start frame.

Returns:
    int32:

#### get_sub_sequence_hierarchy

X.get_sub_sequence_hierarchy() -> Array[MovieSceneSubSection]
* Get the current sub section hierarchy from the current sequence to the section associated with the focused sequence.

Returns:
    Array[MovieSceneSubSection]:

#### get_track_filter_names

X.get_track_filter_names() -> Array[Text]
Gets all the available track filter names

Returns:
    Array[Text]:

#### has_custom_color_for_channel

X.has_custom_color_for_channel(class_, identifier) -> bool
Get if a custom color for specified channel idendified by it's class and identifier exists

Args:
    class_ (type(Class)): 
    identifier (str): 

Returns:
    bool:

#### is_camera_cut_locked_to_viewport

X.is_camera_cut_locked_to_viewport() -> bool
Check whether the lock for the viewport to the camera cuts is enabled.

Returns:
    bool:

#### is_level_sequence_locked

X.is_level_sequence_locked() -> bool
Check whether the current level sequence and its descendants are locked for editing.

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_playing

X.is_playing() -> bool
Check whether the sequence is actively playing.

Returns:
    bool:

#### is_track_filter_enabled

X.is_track_filter_enabled(track_filter_name) -> bool
Gets whether the specified track filter is on/off

Args:
    track_filter_name (Text): 

Returns:
    bool:

#### open_level_sequence

X.open_level_sequence(level_sequence) -> bool
* Open a level sequence asset

Args:
    level_sequence (LevelSequence): 

Returns:
    bool:

#### pause

X.pause() -> None
Pause the current level sequence

#### play

X.play() -> None
Play the current level sequence

#### play_to

X.play_to(playback_params) -> None
Play from the current time to the requested time in frames

Args:
    playback_params (MovieSceneSequencePlaybackParams):

#### refresh_current_level_sequence

X.refresh_current_level_sequence() -> None
Refresh Sequencer UI.

#### select_bindings

X.select_bindings(object_bindings) -> None
Select bindings

Args:
    object_bindings (Array[MovieSceneBindingProxy]):

#### select_channels

X.select_channels(channels) -> None
Select channels

Args:
    channels (Array[SequencerChannelProxy]):

#### select_folders

X.select_folders(folders) -> None
Select folders

Args:
    folders (Array[MovieSceneFolder]):

#### select_objects

X.select_objects(object_binding) -> None
Select Objects
deprecated: SelectObjects is deprecated, please use SelectBindings which takes an FMovieSceneBindingProxy

Args:
    object_binding (Array[Guid]):

#### select_sections

X.select_sections(sections) -> None
Select sections

Args:
    sections (Array[MovieSceneSection]):

#### select_tracks

X.select_tracks(tracks) -> None
Select tracks

Args:
    tracks (Array[MovieSceneTrack]):

#### set_current_local_time

X.set_current_local_time(new_frame) -> None
Set local playback position for the current level sequence in frames

Args:
    new_frame (int32):

#### set_current_time

X.set_current_time(new_frame) -> None
Set global playback position for the current level sequence in frames

Args:
    new_frame (int32):

#### set_custom_color_for_channel

X.set_custom_color_for_channel(class_, identifier, new_color) -> None
Set Custom Color for specified channel idendified by it's class and identifier. This will be stored in editor user preferences.

Args:
    class_ (type(Class)): 
    identifier (str): 
    new_color (LinearColor):

#### set_custom_color_for_channels

X.set_custom_color_for_channels(class_, identifiers, new_colors) -> None
Set Custom Color for specified channels idendified by it's class and identifiers. This will be stored in editor user preferences.

Args:
    class_ (type(Class)): 
    identifiers (Array[str]): 
    new_colors (Array[LinearColor]):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_lock_camera_cut_to_viewport

X.set_lock_camera_cut_to_viewport(lock) -> None
Sets the lock for the viewport to the camera cuts.

Args:
    lock (bool):

#### set_lock_level_sequence

X.set_lock_level_sequence(lock) -> None
Sets the lock for the current level sequence and its descendants for editing.

Args:
    lock (bool):

#### set_playback_speed

X.set_playback_speed(new_playback_speed) -> None
Set playback speed of the current level sequence

Args:
    new_playback_speed (float):

#### set_random_color_for_channels

X.set_random_color_for_channels(class_, identifiers) -> None
Set Random Colors for specified channels idendified by it's class and identifiers. This will be stored in editor user preferences.

Args:
    class_ (type(Class)): 
    identifiers (Array[str]):

#### set_selection_range_end

X.set_selection_range_end(new_frame) -> None
Set the selection range end frame.

Args:
    new_frame (int32):

#### set_selection_range_start

X.set_selection_range_start(new_frame) -> None
Set the selection range start frame.

Args:
    new_frame (int32):

#### set_track_filter_enabled

X.set_track_filter_enabled(track_filter_name, enabled) -> None
Sets the specified track filter to be on or off

Args:
    track_filter_name (Text): 
    enabled (bool):


---

## LevelSequenceEditorSubsystem

ULevelSequenceEditorSubsystem
Subsystem for level sequence editor related utilities to scripts

**C++ Source:**

- **Plugin**: LevelSequenceEditor
- **Module**: LevelSequenceEditor
- **File**: LevelSequenceEditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_actors

x.add_actors(actors) -> Array[MovieSceneBindingProxy]
Add existing actors to Sequencer. Tracks will be automatically added based on default track settings.

Args:
    actors (Array[Actor]): 

Returns:
    Array[MovieSceneBindingProxy]:

#### add_actors_to_binding

x.add_actors_to_binding(actors, object_binding) -> None
Assigns the given actors to the binding

Args:
    actors (Array[Actor]): 
    object_binding (MovieSceneBindingProxy):

#### bake_transform

x.bake_transform(object_bindings, bake_in_time, bake_out_time, bake_interval, params=[SequenceTimeUnit.DISPLAY_RATE]) -> None
Bake Transform

Args:
    object_bindings (Array[MovieSceneBindingProxy]): 
    bake_in_time (FrameTime): 
    bake_out_time (FrameTime): 
    bake_interval (FrameTime): 
    params (MovieSceneScriptingParams):

#### bake_transform_with_settings

x.bake_transform_with_settings(object_bindings, settings, params=[SequenceTimeUnit.DISPLAY_RATE]) -> bool
Bake Transform with Settings

Args:
    object_bindings (Array[MovieSceneBindingProxy]): 
    settings (BakingAnimationKeySettings): 
    params (MovieSceneScriptingParams): 

Returns:
    bool:

#### convert_to_possessable

x.convert_to_possessable(object_binding) -> MovieSceneBindingProxy
Convert to possessable

Args:
    object_binding (MovieSceneBindingProxy): 

Returns:
    MovieSceneBindingProxy:

#### convert_to_spawnable

x.convert_to_spawnable(object_binding) -> Array[MovieSceneBindingProxy]
Convert to spawnable. If there are multiple objects assigned to the possessable, multiple spawnables will be created.

Args:
    object_binding (MovieSceneBindingProxy): 

Returns:
    Array[MovieSceneBindingProxy]:

#### copy_bindings

x.copy_bindings(bindings) -> str
Copy bindings
The copied bindings will be saved to the clipboard as well as assigned to the ExportedText string.
The ExportedTest string can be used in conjunction with PasteBindings if, for example, pasting copy/pasting multiple
bindings without relying on a single clipboard.

Args:
    bindings (Array[MovieSceneBindingProxy]): 

Returns:
    str: 

    exported_text (str):

#### copy_folders

x.copy_folders(folders) -> str
Copy folders
The copied folders will be saved to the clipboard as well as assigned to the ExportedText string.
The ExportedTest string can be used in conjunction with PasteFolders if, for example, pasting copy/pasting multiple
folders without relying on a single clipboard.

Args:
    folders (Array[MovieSceneFolder]): 

Returns:
    str: 

    exported_text (str):

#### copy_sections

x.copy_sections(sections) -> str
Copy sections
The copied sections will be saved to the clipboard as well as assigned to the ExportedText string.
The ExportedTest string can be used in conjunction with PasteSections if, for example, pasting copy/pasting multiple
sections without relying on a single clipboard.

Args:
    sections (Array[MovieSceneSection]): 

Returns:
    str: 

    exported_text (str):

#### copy_tracks

x.copy_tracks(tracks) -> str
Copy tracks
The copied tracks will be saved to the clipboard as well as assigned to the ExportedText string.
The ExportedTest string can be used in conjunction with PasteTracks if, for example, pasting copy/pasting multiple
tracks without relying on a single clipboard.

Args:
    tracks (Array[MovieSceneTrack]): 

Returns:
    str: 

    exported_text (str):

#### create_camera

x.create_camera(spawnable) -> (MovieSceneBindingProxy, out_actor=CineCameraActor)
Create a cine camera actor and add it to Sequencer

Args:
    spawnable (bool): 

Returns:
    CineCameraActor: 

    out_actor (CineCameraActor):

#### fix_actor_references

x.fix_actor_references() -> None
Attempts to automatically fix up broken actor references in the current scene

#### get_scripting_layer

x.get_scripting_layer() -> SequencerScriptingLayer
Retrieve the outliner

Returns:
    SequencerScriptingLayer:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### paste_bindings

x.paste_bindings(text_to_import, paste_bindings_params) -> Array[MovieSceneBindingProxy] or None
Paste bindings
Paste bindings from the given TextToImport string (used in conjunction with CopyBindings).
If TextToImport is empty, the contents of the clipboard will be used.

Args:
    text_to_import (str): 
    paste_bindings_params (MovieScenePasteBindingsParams): 

Returns:
    Array[MovieSceneBindingProxy] or None: 

    out_object_bindings (Array[MovieSceneBindingProxy]):

#### paste_folders

x.paste_folders(text_to_import, paste_folders_params) -> Array[MovieSceneFolder] or None
Paste folders
Paste folders from the given TextToImport string (used in conjunction with CopyFolders).
If TextToImport is empty, the contents of the clipboard will be used.

Args:
    text_to_import (str): 
    paste_folders_params (MovieScenePasteFoldersParams): 

Returns:
    Array[MovieSceneFolder] or None: 

    out_folders (Array[MovieSceneFolder]):

#### paste_sections

x.paste_sections(text_to_import, paste_sections_params) -> Array[MovieSceneSection] or None
Paste sections
Paste sections from the given TextToImport string (used in conjunction with CopySections).
If TextToImport is empty, the contents of the clipboard will be used.

Args:
    text_to_import (str): 
    paste_sections_params (MovieScenePasteSectionsParams): 

Returns:
    Array[MovieSceneSection] or None: 

    out_sections (Array[MovieSceneSection]):

#### paste_tracks

x.paste_tracks(text_to_import, paste_tracks_params) -> Array[MovieSceneTrack] or None
Paste tracks
Paste tracks from the given TextToImport string (used in conjunction with CopyTracks).
If TextToImport is empty, the contents of the clipboard will be used.

Args:
    text_to_import (str): 
    paste_tracks_params (MovieScenePasteTracksParams): 

Returns:
    Array[MovieSceneTrack] or None: 

    out_tracks (Array[MovieSceneTrack]):

#### rebind_component

x.rebind_component(component_bindings, component_name) -> None
Rebind the component binding to the requested component

Args:
    component_bindings (Array[MovieSceneBindingProxy]): 
    component_name (Name):

#### remove_actors_from_binding

x.remove_actors_from_binding(actors, object_binding) -> None
Removes the given actors from the binding

Args:
    actors (Array[Actor]): 
    object_binding (MovieSceneBindingProxy):

#### remove_all_bindings

x.remove_all_bindings(object_binding) -> None
Remove all bound actors from this track

Args:
    object_binding (MovieSceneBindingProxy):

#### remove_invalid_bindings

x.remove_invalid_bindings(object_binding) -> None
Remove missing objects bound to this track

Args:
    object_binding (MovieSceneBindingProxy):

#### replace_binding_with_actors

x.replace_binding_with_actors(actors, object_binding) -> None
Replaces the binding with the given actors

Args:
    actors (Array[Actor]): 
    object_binding (MovieSceneBindingProxy):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### snap_sections_to_timeline_using_source_timecode

x.snap_sections_to_timeline_using_source_timecode(sections) -> None
Snap sections to timeline using source timecode

Args:
    sections (Array[MovieSceneSection]):

#### sync_sections_using_source_timecode

x.sync_sections_using_source_timecode(sections) -> None
Sync section using source timecode

Args:
    sections (Array[MovieSceneSection]):


---

## MetaSoundEditorSubsystem

The subsystem in charge of editor MetaSound functionality

**C++ Source:**

- **Plugin**: Metasound
- **Module**: MetasoundEditor
- **File**: MetasoundEditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### build_to_asset

x.build_to_asset(builder, author, asset_name, package_path, template_sound_wave=None) -> (MetaSoundDocumentInterface, out_result=MetaSoundBuilderResult)
Build the given builder to a MetaSound asset

Args:
    builder (MetaSoundBuilderBase): 
    author (str): Sets the author on the given builder's document.
    asset_name (str): Name of the asset to build.
    package_path (str): Path of package to build asset to.
    template_sound_wave (SoundWave): SoundWave settings such as attenuation, modulation, and sound class will be copied from the optional TemplateSoundWave. For preset builders, TemplateSoundWave will override the template values from the referenced asset.

Returns:
    MetaSoundBuilderResult: 

    out_result (MetaSoundBuilderResult):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_node_location

x.set_node_location(builder, node, location) -> MetaSoundBuilderResult
Sets the visual location to InLocation of a given node InNode of a given builder's document.

Args:
    builder (MetaSoundBuilderBase): 
    node (MetaSoundNodeHandle): 
    location (Vector2D): 

Returns:
    MetaSoundBuilderResult: 

    out_result (MetaSoundBuilderResult):


---

## MotionExtractorUtilityLibrary

Motion Extractor Utility Library

**C++ Source:**

- **Plugin**: AnimationModifierLibrary
- **Module**: AnimationModifierLibrary
- **File**: MotionExtractorUtilities.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### generate_curve_name

X.generate_curve_name(bone_name, motion_type, axis) -> Name
Generates a curve name based on input settings.

Args:
    bone_name (Name): The name of the bone
    motion_type (MotionExtractor_MotionType): What type of motion this curve represents (translation, rotation, speed, etc.)
    axis (MotionExtractor_Axis): Which axis/axes the motion for this curve was extracted from

Returns:
    Name:

#### get_desired_value

X.get_desired_value(bone_transform, last_bone_transform, delta_time, motion_type, axis) -> float
Returns the desired value from the extracted poses based on input settings.

Args:
    bone_transform (Transform): Current frame's bone transform
    last_bone_transform (Transform): Last frame's bone transform. Unused when not calculating speeds.
    delta_time (float): Time step used between current and last bone transforms. Unused when not calculating speeds.
    motion_type (MotionExtractor_MotionType): What type of motion to extract (translation, rotation, speed, etc.)
    axis (MotionExtractor_Axis): Which axis/axes to extract motion from

Returns:
    float:

#### get_moving_ranges_from_root_motion

X.get_moving_ranges_from_root_motion(anim_sequence, stop_speed_threshold=10.000000, sample_rate=120.000000) -> Array[Vector2D]
Returns the ranges (X/Start to Y/End) in the specified animation sequence where the animation is considered moving.

Args:
    anim_sequence (AnimSequence): Anim sequence to check
    stop_speed_threshold (float): Root motion speed over which the animation is considered moving.
    sample_rate (float): Sample rate of the animation. It's recommended to use high values if the animation has very sudden direction changes.

Returns:
    Array[Vector2D]:

#### get_stopped_ranges_from_root_motion

X.get_stopped_ranges_from_root_motion(anim_sequence, stop_speed_threshold=10.000000, sample_rate=120.000000) -> Array[Vector2D]
Returns the ranges (X/Start to Y/End) in the specified animation sequence where the animation is considered stopped.

Args:
    anim_sequence (AnimSequence): Anim sequence to check
    stop_speed_threshold (float): Root motion speed under which the animation is considered stopped.
    sample_rate (float): Sample rate of the animation. It's recommended to use high values if the animation has very sudden direction changes.

Returns:
    Array[Vector2D]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ProceduralFoliageEditorLibrary

Procedural Foliage Editor Library

**C++ Source:**

- **Module**: FoliageEdit
- **File**: ProceduralFoliageEditorLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### clear_procedural_foliage_components

X.clear_procedural_foliage_components(procedural_foliage_components) -> None
Clear Procedural Foliage Components

Args:
    procedural_foliage_components (Array[ProceduralFoliageComponent]):

#### clear_procedural_foliage_volumes

X.clear_procedural_foliage_volumes(procedural_foliage_volumes) -> None
Clear Procedural Foliage Volumes

Args:
    procedural_foliage_volumes (Array[ProceduralFoliageVolume]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### resimulate_procedural_foliage_components

X.resimulate_procedural_foliage_components(procedural_foliage_components) -> None
Resimulate Procedural Foliage Components

Args:
    procedural_foliage_components (Array[ProceduralFoliageComponent]):

#### resimulate_procedural_foliage_volumes

X.resimulate_procedural_foliage_volumes(procedural_foliage_volumes) -> None
Resimulate Procedural Foliage Volumes

Args:
    procedural_foliage_volumes (Array[ProceduralFoliageVolume]):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## SubobjectDataSubsystem

The Subobject Data Subsystem will produce the reflected subobject data
based on a given root object. A root object can be anything, an actor
instance clicked on via the level editor, a UBlueprint* by opening an asset,
or something piped in from python or other scripting languages.

**C++ Source:**

- **Module**: SubobjectDataInterface
- **File**: SubobjectDataSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_new_subobject

x.add_new_subobject(params) -> (SubobjectDataHandle, fail_reason=Text)
Add a new subobject as a child to the given parent object

Args:
    params (AddNewSubobjectParams): Options to consider when adding this subobject

Returns:
    Text: FSubobjectDataHandle          Handle to the newly created subobject, Invalid handle if creation failed

    fail_reason (Text):

#### attach_subobject

x.attach_subobject(owner_handle, child_to_add_handle) -> bool
Add the given subobject to a new owner. This will remove the subobject from its previous
owner if necessary.

Args:
    owner_handle (SubobjectDataHandle): The new owner to attach to
    child_to_add_handle (SubobjectDataHandle): Handle to the subobject that will become a child of the owner

Returns:
    bool: true if the child was added successfully

#### can_copy_subobjects

x.can_copy_subobjects(handles) -> bool
Returns true if the given array of handles represents subobjects that
can be copied.

Args:
    handles (Array[SubobjectDataHandle]): 

Returns:
    bool:

#### can_paste_subobjects

x.can_paste_subobjects(root_handle, bp_context=None) -> bool
Can Paste Subobjects

Args:
    root_handle (SubobjectDataHandle): 
    bp_context (Blueprint): 

Returns:
    bool:

#### change_subobject_class

x.change_subobject_class(handle, new_class) -> bool
Attempts to change the subclass of a native component

Args:
    handle (SubobjectDataHandle): Handle to the subobject to change class of
    new_class (type(Class)): The new class that is desired for the given subobject

Returns:
    bool: True if the class change was successful, false otherwise.

#### copy_subobjects

x.copy_subobjects(handles, bp_context) -> None
Copy Subobjects

Args:
    handles (Array[SubobjectDataHandle]): 
    bp_context (Blueprint):

#### create_new_bp_component

X.create_new_bp_component(component_class, new_class_path, new_class_name) -> type(Class)
Creates a new Blueprint component from the specified class type
The user will be prompted to pick a new subclass name and a blueprint asset will be created

Args:
    component_class (type(Class)): 
    new_class_path (str): 
    new_class_name (str): 

Returns:
    type(Class): The new class that was created

#### create_new_cpp_component

X.create_new_cpp_component(component_class, new_class_path, new_class_name) -> type(Class)
Creates a new C++ component from the specified class type
The user will be prompted to pick a new subclass name and code will be recompiled

Args:
    component_class (type(Class)): 
    new_class_path (str): 
    new_class_name (str): 

Returns:
    type(Class): The new class that was created

#### delete_subobject

x.delete_subobject(context_handle, subobject_to_delete, bp_context=None) -> int32
Attempts to delete the given subobject from its blueprint context

Args:
    context_handle (SubobjectDataHandle): The owning context of the subobjects that should be removed
    subobject_to_delete (SubobjectDataHandle): The subobject handles that should be deleted
    bp_context (Blueprint): The blueprint context for the given

Returns:
    int32: The number of subobjects successfully deleted

#### delete_subobjects

x.delete_subobjects(context_handle, subobjects_to_delete, bp_context=None) -> int32
Attempts to delete the given array of subobjects from their context

Args:
    context_handle (SubobjectDataHandle): The owning context of the subobjects that should be removed
    subobjects_to_delete (Array[SubobjectDataHandle]): Array of subobject handles that should be deleted
    bp_context (Blueprint): The blueprint context for the given

Returns:
    int32: The number of subobjects successfully deleted

#### detach_subobject

x.detach_subobject(owner_handle, child_to_remove) -> bool
Remove the child subobject from the owner

Args:
    owner_handle (SubobjectDataHandle): 
    child_to_remove (SubobjectDataHandle): 

Returns:
    bool: True if the child was successfully removed.

#### find_handle_for_object

x.find_handle_for_object(context, object_to_find, bp_context=None) -> SubobjectDataHandle
Attempt to find an existing handle for the given object.

Args:
    context (SubobjectDataHandle): The context that the object to find is within
    object_to_find (Object): The object that you want to find the handle for within the context
    bp_context (Blueprint): 

Returns:
    SubobjectDataHandle: FSubobjectDataHandle  The subobject handle for the object, Invalid handle if not found.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_valid_rename

x.is_valid_rename(handle, new_text) -> Text or None
Returns true if the given new text is a valid option to rename the
subobject with the given handle. Populates the OutErrorMessage if
it is not valid.

Args:
    handle (SubobjectDataHandle): Handle to the subobject that is being checked
    new_text (Text): The new name that is desired

Returns:
    Text or None: True if the rename is valid

    out_error_message (Text): The reasoning for an invalid name

#### k2_delete_subobject_from_instance

x.k2_delete_subobject_from_instance(context_handle, subobject_to_delete) -> int32
Attempts to delete the given subobject from its context

Args:
    context_handle (SubobjectDataHandle): The owning context of the subobjects that should be removed
    subobject_to_delete (SubobjectDataHandle): The subobject handles that should be deleted

Returns:
    int32: The number of subobjects successfully deleted

#### k2_delete_subobjects_from_instance

x.k2_delete_subobjects_from_instance(context_handle, subobjects_to_delete) -> int32
Attempts to delete the given array of subobjects from their context

Args:
    context_handle (SubobjectDataHandle): The owning context of the subobjects that should be removed
    subobjects_to_delete (Array[SubobjectDataHandle]): Array of subobject handles that should be deleted

Returns:
    int32: The number of subobjects successfully deleted

#### k2_find_subobject_data_from_handle

x.k2_find_subobject_data_from_handle(handle) -> SubobjectData or None
Attempt to find the subobject data for a given handle. OutData will only
be valid if the function returns true.

Args:
    handle (SubobjectDataHandle): Handle of the subobject data you want to acquire

Returns:
    SubobjectData or None: bool          true if the data was found

    out_data (SubobjectData): Reference to the subobject data to populate

#### k2_gather_subobject_data_for_blueprint

x.k2_gather_subobject_data_for_blueprint(context) -> Array[SubobjectDataHandle]
Gather all subobjects that the given Blueprint context has. Populates an array of
handles that will have the given context and all it's subobjects.

Args:
    context (Blueprint): Object to gather subobjects for

Returns:
    Array[SubobjectDataHandle]: 

    out_array (Array[SubobjectDataHandle]): Array to populate (will be emptied first)

#### k2_gather_subobject_data_for_instance

x.k2_gather_subobject_data_for_instance(context) -> Array[SubobjectDataHandle]
Gather all subobjects that the given actor instance has. Populates an array of
handles that will have the given context and all it's subobjects.

Args:
    context (Actor): Object to gather subobjects for

Returns:
    Array[SubobjectDataHandle]: 

    out_array (Array[SubobjectDataHandle]): Array to populate (will be emptied first)

#### make_new_scene_root

x.make_new_scene_root(context, new_scene_root, bp_context) -> bool
Make New Scene Root

Args:
    context (SubobjectDataHandle): 
    new_scene_root (SubobjectDataHandle): 
    bp_context (Blueprint): 

Returns:
    bool:

#### rename_subobject

x.rename_subobject(handle, new_name) -> bool
Attempts to rename the given subobject to the new name.

Args:
    handle (SubobjectDataHandle): Handle to the subobject to rename
    new_name (Text): The new name that is desired for the given subobject

Returns:
    bool: True if the rename was successful, false otherwise.

#### rename_subobject_member_variable

X.rename_subobject_member_variable(bp_context, handle, new_name) -> None
Rename Subobject Member Variable

Args:
    bp_context (Blueprint): 
    handle (SubobjectDataHandle): 
    new_name (Name):

#### reparent_subobject

x.reparent_subobject(params, to_reparent_handle) -> bool
Attempts to reparent the given subobject to the new parent

Args:
    params (ReparentSubobjectParams): 
    to_reparent_handle (SubobjectDataHandle): The handle of the subobject that will get moved

Returns:
    bool: True if the reparent was successful, false otherwise.

#### reparent_subobjects

x.reparent_subobjects(params, handles_to_move) -> bool
Attempts to reparent all subobjects in the HandlesToMove array to the new parent handle.

Args:
    params (ReparentSubobjectParams): 
    handles_to_move (Array[SubobjectDataHandle]): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ToolMenuContextExtensions

Tool Menu Context Extensions

**C++ Source:**

- **Module**: ToolMenus
- **File**: ToolMenusBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### find_by_class

X.find_by_class(context, class_) -> Object
Find by Class

Args:
    context (ToolMenuContext): 
    class_ (type(Class)): 

Returns:
    Object:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ToolMenuEntryExtensions

Tool Menu Entry Extensions

**C++ Source:**

- **Module**: ToolMenus
- **File**: ToolMenusBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_label

X.get_label(target) -> Text
Get Label

Args:
    target (ToolMenuEntry): 

Returns:
    Text:

#### get_tool_tip

X.get_tool_tip(target) -> Text
Get Tool Tip

Args:
    target (ToolMenuEntry): 

Returns:
    Text:

#### init_menu_entry

X.init_menu_entry(owner, name, label, tool_tip, command_type, custom_command_type, command_string) -> ToolMenuEntry
Init Menu Entry

Args:
    owner (Name): 
    name (Name): 
    label (Text): 
    tool_tip (Text): 
    command_type (ToolMenuStringCommandType): 
    custom_command_type (Name): 
    command_string (str): 

Returns:
    ToolMenuEntry:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_icon

X.set_icon(target, style_set_name, style_name="None", small_style_name="None") -> ToolMenuEntry
Set Icon

Args:
    target (ToolMenuEntry): 
    style_set_name (Name): 
    style_name (Name): 
    small_style_name (Name): 

Returns:
    ToolMenuEntry: 

    target (ToolMenuEntry):

#### set_label

X.set_label(target, label) -> ToolMenuEntry
Set Label

Args:
    target (ToolMenuEntry): 
    label (Text): 

Returns:
    ToolMenuEntry: 

    target (ToolMenuEntry):

#### set_string_command

X.set_string_command(target, type, custom_type, string) -> ToolMenuEntry
Set String Command

Args:
    target (ToolMenuEntry): 
    type (ToolMenuStringCommandType): 
    custom_type (Name): 
    string (str): 

Returns:
    ToolMenuEntry: 

    target (ToolMenuEntry):

#### set_tool_tip

X.set_tool_tip(target, tool_tip) -> ToolMenuEntry
Set Tool Tip

Args:
    target (ToolMenuEntry): 
    tool_tip (Text): 

Returns:
    ToolMenuEntry: 

    target (ToolMenuEntry):


---

## ToolMenuSectionExtensions

Tool Menu Section Extensions

**C++ Source:**

- **Module**: ToolMenus
- **File**: ToolMenusBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_entry

X.add_entry(section, args) -> ToolMenuSection
Add Entry

Args:
    section (ToolMenuSection): 
    args (ToolMenuEntry): 

Returns:
    ToolMenuSection: 

    section (ToolMenuSection):

#### add_entry_object

X.add_entry_object(section, object) -> ToolMenuSection
Add Entry Object

Args:
    section (ToolMenuSection): 
    object (ToolMenuEntryScript): 

Returns:
    ToolMenuSection: 

    section (ToolMenuSection):

#### get_label

X.get_label(section) -> Text
Get Label

Args:
    section (ToolMenuSection): 

Returns:
    Text:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_label

X.set_label(section, label) -> ToolMenuSection
Set Label

Args:
    section (ToolMenuSection): 
    label (Text): 

Returns:
    ToolMenuSection: 

    section (ToolMenuSection):


---

## TypedElementAssetDataInterface

Typed Element Asset Data Interface

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementAssetDataInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_all_referenced_asset_datas

x.get_all_referenced_asset_datas(element_handle) -> Array[AssetData]
Returns any asset datas for content objects referenced by handle.
If the given handle itself has valid asset data, it should be returned as the last element of the array.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    Array[AssetData]: An array of valid asset datas.

#### get_asset_data

x.get_asset_data(element_handle) -> AssetData
Returns the asset data for the given handle, if it exists.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    AssetData:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementChildInclusionMethod

ETyped Element Child Inclusion Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

### Members

#### IMMEDIATE

ETyped Element Child Inclusion Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

#### NONE

ETyped Element Child Inclusion Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

#### RECURSIVE

ETyped Element Child Inclusion Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

#### get_display_name

get_display_name(self) -> Text -- get the UMETA display name of this type in the current culture

#### name

The name of this enum entry

#### static_enum

static_enum(cls) -> Enum -- get the Unreal enum of this type

#### value

The numeric value of this enum entry


---

## TypedElementCommonActions

A utility to handle higher-level common actions, but default via UTypedElementWorldInterface,
but asset editors can customize this behavior via FTypedElementCommonActionsCustomization.

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementCommonActions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### copy_normalized_elements

x.copy_normalized_elements(element_list) -> bool
* Copy any elements from the given selection set that can be copied into the clipboard.
*
note: This list should have been pre-normalized via UTypedElementSelectionSet::GetNormalizedSelection or UTypedElementSelectionSet::GetNormalizedElementList.

Args:
    element_list (TypedElementList): 

Returns:
    bool:

#### copy_normalized_elements_to_string

x.copy_normalized_elements_to_string(element_list) -> str or None
* Copy any elements from the given selection set that can be copied into the clipboard.
*
note: This list should have been pre-normalized via UTypedElementSelectionSet::GetNormalizedSelection or UTypedElementSelectionSet::GetNormalizedElementList.

Args:
    element_list (TypedElementList): 

Returns:
    str or None: 

    output_string (str):

#### copy_selected_elements

x.copy_selected_elements(selection_set) -> bool
Copy any elements from the given selection set that can be copied into the clipboard
note: Internally this just calls CopyNormalizedElements on the result of UTypedElementSelectionSet::GetNormalizedSelection.

Args:
    selection_set (TypedElementSelectionSet): 

Returns:
    bool:

#### copy_selected_elements_to_string

x.copy_selected_elements_to_string(selection_set) -> str or None
Copy any elements from the given selection set that can be copied into the string
note: Internally this just calls CopyNormalizedElements on the result of UTypedElementSelectionSet::GetNormalizedSelection.

Args:
    selection_set (TypedElementSelectionSet): 

Returns:
    str or None: 

    output_string (str):

#### delete_normalized_elements

x.delete_normalized_elements(element_list, world, selection_set, deletion_options) -> bool
Delete any elements from the given list that can be deleted.
note: This list should have been pre-normalized via UTypedElementSelectionSet::GetNormalizedSelection or UTypedElementSelectionSet::GetNormalizedElementList.

Args:
    element_list (TypedElementList): 
    world (World): 
    selection_set (TypedElementSelectionSet): 
    deletion_options (TypedElementDeletionOptions): 

Returns:
    bool:

#### delete_selected_elements

x.delete_selected_elements(selection_set, world, deletion_options) -> bool
Delete any elements from the given selection set that can be deleted.
note: Internally this just calls DeleteNormalizedElements on the result of UTypedElementSelectionSet::GetNormalizedSelection.

Args:
    selection_set (TypedElementSelectionSet): 
    world (World): 
    deletion_options (TypedElementDeletionOptions): 

Returns:
    bool:

#### duplicate_normalized_elements

x.duplicate_normalized_elements(element_list, world, location_offset) -> Array[ScriptTypedElementHandle]
Duplicate any elements from the given list that can be duplicated.
note: This list should have been pre-normalized via UTypedElementSelectionSet::GetNormalizedSelection or UTypedElementSelectionSet::GetNormalizedElementList.

Args:
    element_list (TypedElementList): 
    world (World): 
    location_offset (Vector): 

Returns:
    Array[ScriptTypedElementHandle]:

#### duplicate_selected_elements

x.duplicate_selected_elements(selection_set, world, location_offset) -> Array[ScriptTypedElementHandle]
Duplicate any elements from the given selection set that can be duplicated.
note: Internally this just calls DuplicateNormalizedElements on the result of UTypedElementSelectionSet::GetNormalizedSelection.

Args:
    selection_set (TypedElementSelectionSet): 
    world (World): 
    location_offset (Vector): 

Returns:
    Array[ScriptTypedElementHandle]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### paste_elements

x.paste_elements(selection_set, world, paste_option) -> Array[ScriptTypedElementHandle]
Paste any elements from the clipboard
note: Internally this just calls PasteNormalizedElements on the result of UTypedElementSelectionSet::GetNormalizedSelection.

Args:
    selection_set (TypedElementSelectionSet): 
    world (World): 
    paste_option (TypedElementPasteOptions): 

Returns:
    Array[ScriptTypedElementHandle]:

#### paste_elements_from_string

x.paste_elements_from_string(selection_set, world, paste_option, input_string) -> Array[ScriptTypedElementHandle]
Paste any elements from the given string
note: Internally this just calls PasteNormalizedElements on the result of UTypedElementSelectionSet::GetNormalizedSelection.

Args:
    selection_set (TypedElementSelectionSet): 
    world (World): 
    paste_option (TypedElementPasteOptions): 
    input_string (str): 

Returns:
    Array[ScriptTypedElementHandle]:

#### paste_normalized_elements

x.paste_normalized_elements(element_list, world, paste_option) -> Array[ScriptTypedElementHandle]
Paste any elements from the clipboard
note: This list should have been pre-normalized via UTypedElementSelectionSet::GetNormalizedSelection or UTypedElementSelectionSet::GetNormalizedElementList.

Args:
    element_list (TypedElementList): 
    world (World): 
    paste_option (TypedElementPasteOptions): 

Returns:
    Array[ScriptTypedElementHandle]:

#### paste_normalized_elements_from_string

x.paste_normalized_elements_from_string(element_list, world, paste_option, input_string) -> Array[ScriptTypedElementHandle]
Paste any elements from the given string
note: This list should have been pre-normalized via UTypedElementSelectionSet::GetNormalizedSelection or UTypedElementSelectionSet::GetNormalizedElementList.

Args:
    element_list (TypedElementList): 
    world (World): 
    paste_option (TypedElementPasteOptions): 
    input_string (str): 

Returns:
    Array[ScriptTypedElementHandle]:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementDeletionOptions

Typed Element Deletion Options

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementWorldInterface.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``verify_deletion_can_happen`` (bool):  [Read-Write]
- ``warn_about_references`` (bool):  [Read-Write]
- ``warn_about_soft_references`` (bool):  [Read-Write]

### Members

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### copy

copy(self) -> Any -- copy this Unreal struct

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties

#### verify_deletion_can_happen

(bool):  [Read-Write]

#### warn_about_references

(bool):  [Read-Write]

#### warn_about_soft_references

(bool):  [Read-Write]


---

## TypedElementHandleLibrary

Script exposure for FScriptTypedElementHandle.

**C++ Source:**

- **Module**: TypedElementFramework
- **File**: TypedElementHandle.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### equal

X.equal(lhs, rhs) -> bool
Are these two handles equal?

Args:
    lhs (ScriptTypedElementHandle): 
    rhs (ScriptTypedElementHandle): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_set

X.is_set(element_handle) -> bool
Has this handle been initialized to a valid element?

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### not_equal

X.not_equal(lhs, rhs) -> bool
Are these two handles not equal?

Args:
    lhs (ScriptTypedElementHandle): 
    rhs (ScriptTypedElementHandle): 

Returns:
    bool:

#### release

X.release(element_handle) -> ScriptTypedElementHandle
Release this handle and set it back to an empty state.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    ScriptTypedElementHandle: 

    element_handle (ScriptTypedElementHandle):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementHierarchyInterface

Typed Element Hierarchy Interface

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementHierarchyInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_child_elements

x.get_child_elements(element_handle, allow_create=True) -> Array[ScriptTypedElementHandle]
Get the logical children of this element, if any.
eg) An actor might return its component, or an ISM component might return its static mesh instances.
note: Appends to OutElementHandles.

Args:
    element_handle (ScriptTypedElementHandle): 
    allow_create (bool): 

Returns:
    Array[ScriptTypedElementHandle]: 

    out_element_handles (Array[ScriptTypedElementHandle]):

#### get_parent_element

x.get_parent_element(element_handle, allow_create=True) -> ScriptTypedElementHandle
Get the logical parent of this element, if any.
eg) A component might return its actor, or a static mesh instance might return its ISM component.

Args:
    element_handle (ScriptTypedElementHandle): 
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementIsSelectedOptions

Typed Element Is Selected Options

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``allow_indirect`` (bool):  [Read-Write]

### Members

#### allow_indirect

(bool):  [Read-Write]

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### copy

copy(self) -> Any -- copy this Unreal struct

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties


---

## TypedElementList

A list of script element handles (proxy to a FScriptTypedElementList instance).
Provides high-level access to groups of elements, including accessing elements that implement specific interfaces.

Note: the script list proxy use should be avoided when not using it for the script exposure apis.
The weak model for the handles come with an additional cost to the runtime performance and the memory usage.

**C++ Source:**

- **Module**: TypedElementFramework
- **File**: TypedElementListProxy.h

### Members

#### add

x.add(element_handle) -> bool
Add the given element handle to this element list, if it isn't already in the list.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool: True if the element handle was added, false if it is already in the list.

#### append

x.append(element_handles) -> None
Append the given element handles to this element list.

Args:
    element_handles (Array[ScriptTypedElementHandle]):

#### append_list

x.append_list(other_element_list) -> None
Append the another element list to this element list.

Args:
    other_element_list (TypedElementList):

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### clone

x.clone() -> TypedElementList
Clone this list instance.
note: Only copies elements; does not copy any bindings!

Returns:
    TypedElementList:

#### contains

x.contains(element_handle) -> bool
Does this element list contain an entry for the given element handle?

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### copy

copy(self) -> Any -- copy this Unreal struct

#### count_elements

x.count_elements(base_interface_type=None) -> int32
Count the number of elements in this list, optionally filtering to elements that implement the given interface.

Args:
    base_interface_type (type(Class)): 

Returns:
    int32:

#### count_elements_of_type

x.count_elements_of_type(element_type_name) -> int32
Count the number of elements in this list of the given type.

Args:
    element_type_name (Name): 

Returns:
    int32:

#### empty

x.empty(slack=0) -> None
Remove all entries from this element list, potentially leaving space allocated for the given number of entries.

Args:
    slack (int32):

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### get_element_handle_at

x.get_element_handle_at(index) -> ScriptTypedElementHandle
Get the element handle at the given index.
note: Use IsValidIndex to test for validity.

Args:
    index (int32): 

Returns:
    ScriptTypedElementHandle:

#### get_element_handles

x.get_element_handles(base_interface_type) -> Array[ScriptTypedElementHandle]
Get the handle of every element in this list, optionally filtering to elements that implement the given interface.

Args:
    base_interface_type (type(Class)): 

Returns:
    Array[ScriptTypedElementHandle]:

#### get_element_interface

x.get_element_interface(element_handle, base_interface_type) -> Object
Get the element interface from the given handle.

Args:
    element_handle (ScriptTypedElementHandle): 
    base_interface_type (type(Class)): 

Returns:
    Object:

#### has_elements

x.has_elements(base_interface_type=None) -> bool
Test whether there are elements in this list, optionally filtering to elements that implement the given interface.

Args:
    base_interface_type (type(Class)): 

Returns:
    bool:

#### has_elements_of_type

x.has_elements_of_type(element_type_name) -> bool
Test whether there are elements in this list of the given type.

Args:
    element_type_name (Name): 

Returns:
    bool:

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### is_valid_index

x.is_valid_index(index) -> bool
Is the given index a valid entry within this element list?

Args:
    index (int32): 

Returns:
    bool:

#### num

x.num() -> int32
Get the number of entries within this element list.

Returns:
    int32:

#### remove

x.remove(element_handle) -> bool
Remove the given element handle from this element list, if it is in the list.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool: True if the element handle was removed, false if it isn't in the list.

#### reserve

x.reserve(size) -> None
Pre-allocate enough memory in this element list to store the given number of entries.

Args:
    size (int32):

#### reset

x.reset() -> None
Remove all entries from this element list, preserving existing allocations.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### shrink

x.shrink() -> None
Shrink this element list storage to avoid slack.

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties


---

## TypedElementListLibrary

Typed Element List Library

**C++ Source:**

- **Module**: TypedElementFramework
- **File**: TypedElementListLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add

X.add(element_list, element_handle) -> bool
Add the given element handle to this element list, if it isn't already in the list.

Args:
    element_list (TypedElementList): 
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool: True if the element handle was added, false if it is already in the list.

#### append

X.append(element_list, element_handles) -> None
Append the given element handles to this element list.

Args:
    element_list (TypedElementList): 
    element_handles (Array[ScriptTypedElementHandle]):

#### append_list

X.append_list(element_list, other_element_list) -> None
Append the another element list to this element list.

Args:
    element_list (TypedElementList): 
    other_element_list (TypedElementList):

#### clone

X.clone(element_list) -> TypedElementList
Clone this list instance.
note: Only copies elements; does not copy any bindings!

Args:
    element_list (TypedElementList): 

Returns:
    TypedElementList:

#### contains

X.contains(element_list, element_handle) -> bool
Does this element list contain an entry for the given element handle?

Args:
    element_list (TypedElementList): 
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### count_elements

X.count_elements(element_list, base_interface_type=None) -> int32
Count the number of elements in this list, optionally filtering to elements that implement the given interface.

Args:
    element_list (TypedElementList): 
    base_interface_type (type(Class)): 

Returns:
    int32:

#### count_elements_of_type

X.count_elements_of_type(element_list, element_type_name) -> int32
Count the number of elements in this list of the given type.

Args:
    element_list (TypedElementList): 
    element_type_name (Name): 

Returns:
    int32:

#### create_element_list

X.create_element_list(registry) -> TypedElementList
Create an empty list of elements associated with the given registry.

Args:
    registry (TypedElementRegistry): 

Returns:
    TypedElementList:

#### empty

X.empty(element_list, slack=0) -> None
Remove all entries from this element list, potentially leaving space allocated for the given number of entries.

Args:
    element_list (TypedElementList): 
    slack (int32):

#### get_element_handle_at

X.get_element_handle_at(element_list, index) -> ScriptTypedElementHandle
Get the element handle at the given index.
note: Use IsValidIndex to test for validity.

Args:
    element_list (TypedElementList): 
    index (int32): 

Returns:
    ScriptTypedElementHandle:

#### get_element_handles

X.get_element_handles(element_list, base_interface_type) -> Array[ScriptTypedElementHandle]
Get the handle of every element in this list, optionally filtering to elements that implement the given interface.

Args:
    element_list (TypedElementList): 
    base_interface_type (type(Class)): 

Returns:
    Array[ScriptTypedElementHandle]:

#### get_element_interface

X.get_element_interface(element_list, element_handle, base_interface_type) -> Object
Get the element interface from the given handle.

Args:
    element_list (TypedElementList): 
    element_handle (ScriptTypedElementHandle): 
    base_interface_type (type(Class)): 

Returns:
    Object:

#### has_elements

X.has_elements(element_list, base_interface_type=None) -> bool
Test whether there are elements in this list, optionally filtering to elements that implement the given interface.

Args:
    element_list (TypedElementList): 
    base_interface_type (type(Class)): 

Returns:
    bool:

#### has_elements_of_type

X.has_elements_of_type(element_list, element_type_name) -> bool
Test whether there are elements in this list of the given type.

Args:
    element_list (TypedElementList): 
    element_type_name (Name): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_valid_index

X.is_valid_index(element_list, index) -> bool
Is the given index a valid entry within this element list?

Args:
    element_list (TypedElementList): 
    index (int32): 

Returns:
    bool:

#### num

X.num(element_list) -> int32
Get the number of entries within this element list.

Args:
    element_list (TypedElementList): 

Returns:
    int32:

#### remove

X.remove(element_list, element_handle) -> bool
Remove the given element handle from this element list, if it is in the list.

Args:
    element_list (TypedElementList): 
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool: True if the element handle was removed, false if it isn't in the list.

#### reserve

X.reserve(element_list, size) -> None
Pre-allocate enough memory in this element list to store the given number of entries.

Args:
    element_list (TypedElementList): 
    size (int32):

#### reset

X.reset(element_list) -> None
Remove all entries from this element list, preserving existing allocations.

Args:
    element_list (TypedElementList):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### shrink

X.shrink(element_list) -> None
Shrink this element list storage to avoid slack.

Args:
    element_list (TypedElementList):


---

## TypedElementObjectInterface

Typed Element Object Interface

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementObjectInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_object

x.get_object(element_handle) -> Object
Get the object instance that this handle represents, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    Object:

#### get_object_class

x.get_object_class(element_handle) -> type(Class)
Gets the object instance's class that the handle represents, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    type(Class):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementPasteOptions

Typed Element Paste Options

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementCommonActions.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``paste_at_location`` (bool):  [Read-Write]
- ``paste_location`` (Vector):  [Read-Write]
- ``selection_set_to_modify`` (TypedElementSelectionSet):  [Read-Write] If provided the SelectionSet selection will only contains the newly added elements

### Members

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### copy

copy(self) -> Any -- copy this Unreal struct

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### paste_at_location

(bool):  [Read-Write]

#### paste_location

(Vector):  [Read-Write]

#### selection_set_to_modify

(TypedElementSelectionSet):  [Read-Write] If provided the SelectionSet selection will only contains the newly added elements

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties


---

## TypedElementPrimitiveCustomDataInterface

Typed Element Primitive Custom Data Interface

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementPrimitiveCustomDataInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_custom_data

x.set_custom_data(element_handle, custom_data_floats, mark_render_state_dirty=False) -> None
Sets all Primitive's CustomData values

Args:
    element_handle (ScriptTypedElementHandle): 
    custom_data_floats (Array[float]): 
    mark_render_state_dirty (bool):

#### set_custom_data_value

x.set_custom_data_value(element_handle, custom_data_index, custom_data_value, mark_render_state_dirty=False) -> None
Sets a single Primitive's CustomData value

Args:
    element_handle (ScriptTypedElementHandle): 
    custom_data_index (int32): 
    custom_data_value (float): 
    mark_render_state_dirty (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementRegistry

Registry of element types and their associated interfaces, along with the elements that represent their instances.

**C++ Source:**

- **Module**: TypedElementFramework
- **File**: TypedElementRegistry.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_element_list

x.create_element_list() -> TypedElementList
Create an empty list of elements associated with the given registry.

Returns:
    TypedElementList:

#### get_default_typed_element_registry

X.get_default_typed_element_registry() -> TypedElementRegistry
Get the singleton instance of the registry used in most cases.

Returns:
    TypedElementRegistry:

#### get_element_interface

x.get_element_interface(element_handle, base_interface_type) -> Object
Get the element interface supported by the given handle, or null if there is no support for this interface or if the handle is invalid.

Args:
    element_handle (ScriptTypedElementHandle): 
    base_interface_type (type(Class)): 

Returns:
    Object:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementSelectionInterface

Typed Element Selection Interface

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### allow_selection_modifiers

x.allow_selection_modifiers(element_handle, selection_set) -> bool
Test to see whether selection modifiers (Ctrl or Shift) are allowed while selecting this element.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_set (TypedElementList): 

Returns:
    bool:

#### can_deselect_element

x.can_deselect_element(element_handle, selection_options) -> bool
Test to see whether the given element can be deselected.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool:

#### can_select_element

x.can_select_element(element_handle, selection_options) -> bool
Test to see whether the given element can be selected.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool:

#### deselect_element

x.deselect_element(element_handle, selection_set, selection_options) -> bool
Attempt to deselect the given element.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_set (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### get_selection_element

x.get_selection_element(element_handle, current_selection, selection_method) -> ScriptTypedElementHandle
Given an element, return the element that should actually perform a selection operation.

Args:
    element_handle (ScriptTypedElementHandle): 
    current_selection (TypedElementList): 
    selection_method (TypedElementSelectionMethod): 

Returns:
    ScriptTypedElementHandle:

#### is_element_selected

x.is_element_selected(element_handle, selection_set, selection_options) -> bool
Test to see whether the given element is currently considered selected.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_set (TypedElementList): 
    selection_options (TypedElementIsSelectedOptions): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### select_element

x.select_element(element_handle, selection_set, selection_options) -> bool
Attempt to select the given element.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_set (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TypedElementSelectionMethod

ETyped Element Selection Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

### Members

#### PRIMARY

ETyped Element Selection Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

#### SECONDARY

ETyped Element Selection Method

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

#### get_display_name

get_display_name(self) -> Text -- get the UMETA display name of this type in the current culture

#### name

The name of this enum entry

#### static_enum

static_enum(cls) -> Enum -- get the Unreal enum of this type

#### value

The numeric value of this enum entry


---

## TypedElementSelectionNormalizationOptions

Typed Element Selection Normalization Options

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionSet.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``expand_groups`` (bool):  [Read-Write]
- ``follow_attachment`` (bool):  [Read-Write]

### Members

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### copy

copy(self) -> Any -- copy this Unreal struct

#### expand_groups

(bool):  [Read-Write]

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### follow_attachment

(bool):  [Read-Write]

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties


---

## TypedElementSelectionOptions

Typed Element Selection Options

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionInterface.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``allow_groups`` (bool):  [Read-Write]
- ``allow_hidden`` (bool):  [Read-Write]
- ``allow_legacy_notifications`` (bool):  [Read-Write]
- ``child_element_inclusion_method`` (TypedElementChildInclusionMethod):  [Read-Write]
- ``warn_if_locked`` (bool):  [Read-Write]

### Members

#### allow_groups

(bool):  [Read-Write]

#### allow_hidden

(bool):  [Read-Write]

#### allow_legacy_notifications

(bool):  [Read-Write]

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### child_element_inclusion_method

(TypedElementChildInclusionMethod):  [Read-Write]

#### copy

copy(self) -> Any -- copy this Unreal struct

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties

#### warn_if_locked

(bool):  [Read-Write]


---

## TypedElementSelectionSet

A wrapper around an element list that ensures mutation goes via the selection
interfaces, as well as providing some utilities for batching operations.

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionSet.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_pre_selection_change`` (OnPreChangeDynamic):  [Read-Write] Delegate that is invoked whenever the underlying element list is potentially about to change.
- ``on_selection_change`` (OnChangeDynamic):  [Read-Write] Delegate that is invoked whenever the underlying element list has been changed.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### allow_selection_modifiers

x.allow_selection_modifiers(element_handle) -> bool
Test to see whether selection modifiers (Ctrl or Shift) are allowed while selecting this element.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### can_deselect_element

x.can_deselect_element(element_handle, selection_options) -> bool
Test to see whether the given element can be deselected.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool:

#### can_select_element

x.can_select_element(element_handle, selection_options) -> bool
Test to see whether the given element can be selected.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool:

#### clear_selection

x.clear_selection(selection_options) -> bool
Clear the current selection.

Args:
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### count_selected_elements

x.count_selected_elements(base_interface_type=None) -> int32
Count the number of selected elements, optionally filtering to elements that implement the given interface.

Args:
    base_interface_type (type(Class)): 

Returns:
    int32:

#### count_selected_objects

x.count_selected_objects(required_class=None) -> int32
Count the number of selected objects.

Args:
    required_class (type(Class)): 

Returns:
    int32:

#### deselect_element

x.deselect_element(element_handle, selection_options) -> bool
Attempt to deselect the given element.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### deselect_elements

x.deselect_elements(element_handles, selection_options) -> bool
Attempt to deselect the given elements.

Args:
    element_handles (Array[ScriptTypedElementHandle]): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### deselect_elements_from_list

x.deselect_elements_from_list(element_list, selection_options) -> bool
Attempt to deselect the given elements.

Args:
    element_list (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### get_bottom_selected_object

x.get_bottom_selected_object(required_class=None) -> Object
Get the last selected object of the given type.

Args:
    required_class (type(Class)): 

Returns:
    Object:

#### get_current_selection_state

x.get_current_selection_state() -> TypedElementSelectionSetState
Serializes the current selection set.
The calling code is responsible for storing any state information. The selection set can be returned to a prior state using RestoreSelectionState.

Returns:
    TypedElementSelectionSetState: the current state of the selection set.

#### get_normalized_element_list

x.get_normalized_element_list(element_list, normalization_options) -> TypedElementList
Get a normalized version of the given element list that can be used to perform operations like gizmo manipulation, deletion, copying, etc.
This will do things like expand out groups, and resolve any parent<->child elements so that duplication operations aren't performed on both the parent and the child.

Args:
    element_list (TypedElementList): 
    normalization_options (TypedElementSelectionNormalizationOptions): 

Returns:
    TypedElementList:

#### get_normalized_selection

x.get_normalized_selection(normalization_options) -> TypedElementList
Get a normalized version of this selection set that can be used to perform operations like gizmo manipulation, deletion, copying, etc.
This will do things like expand out groups, and resolve any parent<->child elements so that duplication operations aren't performed on both the parent and the child.

Args:
    normalization_options (TypedElementSelectionNormalizationOptions): 

Returns:
    TypedElementList:

#### get_num_selected_elements

x.get_num_selected_elements() -> int32
Get the number of selected elements.

Returns:
    int32:

#### get_selected_element_handles

x.get_selected_element_handles(base_interface_type=None) -> Array[ScriptTypedElementHandle]
Get the handle of every selected element, optionally filtering to elements that implement the given interface.

Args:
    base_interface_type (type(Class)): 

Returns:
    Array[ScriptTypedElementHandle]:

#### get_selected_objects

x.get_selected_objects(required_class=None) -> Array[Object]
Get the array of selected objects from the currently selected elements.

Args:
    required_class (type(Class)): 

Returns:
    Array[Object]:

#### get_selection_element

x.get_selection_element(element_handle, selection_method) -> ScriptTypedElementHandle
Given an element, return the element that should actually perform a selection operation.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_method (TypedElementSelectionMethod): 

Returns:
    ScriptTypedElementHandle:

#### get_top_selected_object

x.get_top_selected_object(required_class=None) -> Object
Get the first selected object of the given type.

Args:
    required_class (type(Class)): 

Returns:
    Object:

#### has_selected_elements

x.has_selected_elements(base_interface_type=None) -> bool
Test whether there selected elements, optionally filtering to elements that implement the given interface.

Args:
    base_interface_type (type(Class)): 

Returns:
    bool:

#### has_selected_objects

x.has_selected_objects(required_class=None) -> bool
Test whether there are any selected objects.

Args:
    required_class (type(Class)): 

Returns:
    bool:

#### is_element_selected

x.is_element_selected(element_handle, selection_options) -> bool
Test to see whether the given element is currently considered selected.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementIsSelectedOptions): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### on_pre_selection_change

(OnPreChangeDynamic):  [Read-Write] Delegate that is invoked whenever the underlying element list is potentially about to change.

#### on_selection_change

(OnChangeDynamic):  [Read-Write] Delegate that is invoked whenever the underlying element list has been changed.

#### restore_selection_state

x.restore_selection_state(selection_state) -> None
Restores the selection set from the given state.
The calling code is responsible for managing any undo state.

Args:
    selection_state (TypedElementSelectionSetState):

#### select_element

x.select_element(element_handle, selection_options) -> bool
Attempt to select the given element.

Args:
    element_handle (ScriptTypedElementHandle): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### select_elements

x.select_elements(element_handles, selection_options) -> bool
Attempt to select the given elements.

Args:
    element_handles (Array[ScriptTypedElementHandle]): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### select_elements_from_list

x.select_elements_from_list(element_list, selection_options) -> bool
Attempt to select the given elements.

Args:
    element_list (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_selection

x.set_selection(element_handles, selection_options) -> bool
Attempt to make the selection the given elements.
note: Equivalent to calling ClearSelection then SelectElements, but happens in a single batch.

Args:
    element_handles (Array[ScriptTypedElementHandle]): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### set_selection_from_list

x.set_selection_from_list(element_list, selection_options) -> bool
Attempt to make the selection the given elements.
note: Equivalent to calling ClearSelection then SelectElements, but happens in a single batch.

Args:
    element_list (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.


---

## TypedElementSelectionSetLibrary

Library of functions for the scripting of Typed Elements that use both a selection set and a element list

Note: These functions should only be used for scripting purposes only as they come at higher performance cost then their non script implementation

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionSetLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### deselect_elements_from_list

X.deselect_elements_from_list(selection_set, element_list, selection_options) -> bool
Attempt to deselect the given elements.

Args:
    selection_set (TypedElementSelectionSet): 
    element_list (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### get_normalized_element_list

X.get_normalized_element_list(selection_set, element_list, normalization_options) -> TypedElementList
Get a normalized version of the given element list that can be used to perform operations like gizmo manipulation, deletion, copying, etc.
This will do things like expand out groups, and resolve any parent<->child elements so that duplication operations aren't performed on both the parent and the child.

Args:
    selection_set (TypedElementSelectionSet): 
    element_list (TypedElementList): 
    normalization_options (TypedElementSelectionNormalizationOptions): 

Returns:
    TypedElementList:

#### get_normalized_selection

X.get_normalized_selection(selection_set, normalization_options) -> TypedElementList
Get a normalized version of this selection set that can be used to perform operations like gizmo manipulation, deletion, copying, etc.
This will do things like expand out groups, and resolve any parent<->child elements so that duplication operations aren't performed on both the parent and the child.

Args:
    selection_set (TypedElementSelectionSet): 
    normalization_options (TypedElementSelectionNormalizationOptions): 

Returns:
    TypedElementList:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### select_elements_from_list

X.select_elements_from_list(selection_set, element_list, selection_options) -> bool
Attempt to select the given elements.

Args:
    selection_set (TypedElementSelectionSet): 
    element_list (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_selection_from_list

X.set_selection_from_list(selection_set, element_list, selection_options) -> bool
Attempt to make the selection the given elements.
note: Equivalent to calling ClearSelection then SelectElements, but happens in a single batch.

Args:
    selection_set (TypedElementSelectionSet): 
    element_list (TypedElementList): 
    selection_options (TypedElementSelectionOptions): 

Returns:
    bool: True if the selection was changed, false otherwise.


---

## TypedElementSelectionSetState

Typed Element Selection Set State

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionSet.h

### Members

#### assign

assign(self, other: object) -> None -- assign the value of this Unreal struct to value of the given object

#### copy

copy(self) -> Any -- copy this Unreal struct

#### export_text

export_text(self) -> str -- exports the content of the Unreal struct of this type

#### import_text

import_text(self, content: str) -> bool -- imports the provided string into the Unreal struct

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### static_struct

static_struct(cls) -> ScriptStruct -- get the Unreal struct of this type

#### to_tuple

to_tuple(self) -> Tuple[object, ...] -- break this Unreal struct into a tuple of its properties


---

## TypedElementSelectionSet_OnChangeDynamic

On Change Dynamic  Delegate Signature

Args:
    selection_set (TypedElementSelectionSet):

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionSet.h

### Members

#### add_callable

add_callable(self, callable: Callable[..., Any]) -> None -- add a binding to a Python callable to the invocation list of this Unreal delegate

#### add_callable_unique

add_callable_unique(self, callable: Callable[..., Any]) -> None -- add a unique binding to a Python callable to the invocation list of this Unreal delegate

#### add_function

add_function(self, obj: Object, name: Union[Name, str]) -> None -- add a binding to a named Unreal function on the given object instance to the invocation list of this Unreal delegate

#### add_function_unique

add_function_unique(self, obj: Object, name: Union[Name, str]) -> None -- add a unique binding to a named Unreal function on the given object instance to the invocation list of this Unreal delegate

#### broadcast

x.broadcast(*args: Any) -> None -- invoke this Unreal multicast delegate

#### clear

x.clear() -> None -- clear the invocation list of this Unreal delegate

#### contains_callable

contains_callable(self, callable: Callable[..., Any]) -> bool -- does the invocation list of this Unreal delegate contain a binding to a Python callable

#### contains_function

contains_function(self, obj: Object, name: Union[Name, str]) -> bool -- does the invocation list of this Unreal delegate contain a binding to a named Unreal function on the given object instance

#### copy

copy(self) -> Any -- copy this Unreal delegate

#### is_bound

is_bound(self) -> bool -- is this Unreal delegate bound to something?

#### remove_callable

remove_callable(self, callable: Callable[..., Any]) -> None -- remove a binding to a Python callable from the invocation list of this Unreal delegate

#### remove_function

remove_function(self, obj: Object, name: Union[Name, str]) -> None -- remove a binding to a named Unreal function on the given object instance from the invocation list of this Unreal delegate

#### remove_object

remove_object(self, obj: Object) -> None -- remove all bindings for the given object instance from the invocation list of this Unreal delegate


---

## TypedElementSelectionSet_OnPreChangeDynamic

On Pre Change Dynamic  Delegate Signature

Args:
    selection_set (TypedElementSelectionSet):

**C++ Source:**

- **Module**: TypedElementRuntime
- **File**: TypedElementSelectionSet.h

### Members

#### add_callable

add_callable(self, callable: Callable[..., Any]) -> None -- add a binding to a Python callable to the invocation list of this Unreal delegate

#### add_callable_unique

add_callable_unique(self, callable: Callable[..., Any]) -> None -- add a unique binding to a Python callable to the invocation list of this Unreal delegate

#### add_function

add_function(self, obj: Object, name: Union[Name, str]) -> None -- add a binding to a named Unreal function on the given object instance to the invocation list of this Unreal delegate

#### add_function_unique

add_function_unique(self, obj: Object, name: Union[Name, str]) -> None -- add a unique binding to a named Unreal function on the given object instance to the invocation list of this Unreal delegate

#### broadcast

x.broadcast(*args: Any) -> None -- invoke this Unreal multicast delegate

#### clear

x.clear() -> None -- clear the invocation list of this Unreal delegate

#### contains_callable

contains_callable(self, callable: Callable[..., Any]) -> bool -- does the invocation list of this Unreal delegate contain a binding to a Python callable

#### contains_function

contains_function(self, obj: Object, name: Union[Name, str]) -> bool -- does the invocation list of this Unreal delegate contain a binding to a named Unreal function on the given object instance

#### copy

copy(self) -> Any -- copy this Unreal delegate

#### is_bound

is_bound(self) -> bool -- is this Unreal delegate bound to something?

#### remove_callable

remove_callable(self, callable: Callable[..., Any]) -> None -- remove a binding to a Python callable from the invocation list of this Unreal delegate

#### remove_function

remove_function(self, obj: Object, name: Union[Name, str]) -> None -- remove a binding to a named Unreal function on the given object instance from the invocation list of this Unreal delegate

#### remove_object

remove_object(self, obj: Object) -> None -- remove all bindings for the given object instance from the invocation list of this Unreal delegate


---

## TypedElementWorldInterface

Typed Element World Interface

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementWorldInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### can_delete_element

x.can_delete_element(element_handle) -> bool
Can the given element be deleted?

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### can_duplicate_element

x.can_duplicate_element(element_handle) -> bool
Can the given element be duplicated?

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### can_edit_element

x.can_edit_element(element_handle) -> bool
Can this element actually be edited in the world?

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### can_move_element

x.can_move_element(element_handle, world_type) -> bool
Can the given element be moved within the world?

Args:
    element_handle (ScriptTypedElementHandle): 
    world_type (TypedElementWorldType): 

Returns:
    bool:

#### can_promote_element

x.can_promote_element(element_handle) -> bool
Can the element be promoted
Generally available when the element is a lighter representation of another element.
Like an instance for example.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### delete_element

x.delete_element(element_handle, world, selection_set, deletion_options) -> bool
Delete the given element.
note: Default version calls DeleteElements with a single element.

Args:
    element_handle (ScriptTypedElementHandle): 
    world (World): 
    selection_set (TypedElementSelectionSet): 
    deletion_options (TypedElementDeletionOptions): 

Returns:
    bool:

#### duplicate_element

x.duplicate_element(element_handle, world, location_offset) -> ScriptTypedElementHandle
Duplicate the given element.
note: Default version calls DuplicateElements with a single element.

Args:
    element_handle (ScriptTypedElementHandle): 
    world (World): 
    location_offset (Vector): 

Returns:
    ScriptTypedElementHandle:

#### get_bounds

x.get_bounds(element_handle) -> BoxSphereBounds or None
Get the bounds of this element, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    BoxSphereBounds or None: 

    out_bounds (BoxSphereBounds):

#### get_owner_level

x.get_owner_level(element_handle) -> Level
Get the owner level associated with this element, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    Level:

#### get_owner_world

x.get_owner_world(element_handle) -> World
Get the owner world associated with this element, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    World:

#### get_pivot_offset

x.get_pivot_offset(element_handle) -> Vector or None
Get the local space offset of this element that should be added to its pivot location, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    Vector or None: 

    out_pivot_offset (Vector):

#### get_relative_transform

x.get_relative_transform(element_handle) -> Transform or None
Get the transform of this element relative to its parent, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    Transform or None: 

    out_transform (Transform):

#### get_world_transform

x.get_world_transform(element_handle) -> Transform or None
Get the transform of this element within its owner world, if any.

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    Transform or None: 

    out_transform (Transform):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_template_element

x.is_template_element(element_handle) -> bool
Is this element considered a template within its world (eg, a CDO or archetype).

Args:
    element_handle (ScriptTypedElementHandle): 

Returns:
    bool:

#### notify_movement_ended

x.notify_movement_ended(element_handle) -> None
Notify that this element is done being moved.

Args:
    element_handle (ScriptTypedElementHandle):

#### notify_movement_ongoing

x.notify_movement_ongoing(element_handle) -> None
Notify that this element is currently being moved.

Args:
    element_handle (ScriptTypedElementHandle):

#### notify_movement_started

x.notify_movement_started(element_handle) -> None
Notify that this element is about to be moved.

Args:
    element_handle (ScriptTypedElementHandle):

#### promote_element

x.promote_element(element_handle, override_world=None) -> ScriptTypedElementHandle
Promote an element when possible
Generally available when the element is a lighter representation of another element.
Like an instance for example.

Args:
    element_handle (ScriptTypedElementHandle): 
    override_world (World): Override the world in which the promotion might create new elements. Leave it to null to use the world from the handle.

Returns:
    ScriptTypedElementHandle:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_pivot_offset

x.set_pivot_offset(element_handle, pivot_offset) -> bool
Attempt to set the local space offset of this element that should be added to its pivot location.

Args:
    element_handle (ScriptTypedElementHandle): 
    pivot_offset (Vector): 

Returns:
    bool:

#### set_relative_transform

x.set_relative_transform(element_handle, transform) -> bool
Attempt to set the transform of this element relative to its parent.

Args:
    element_handle (ScriptTypedElementHandle): 
    transform (Transform): 

Returns:
    bool:

#### set_world_transform

x.set_world_transform(element_handle, transform) -> bool
Attempt to set the transform of this element within its owner world.

Args:
    element_handle (ScriptTypedElementHandle): 
    transform (Transform): 

Returns:
    bool:


---

## TypedElementWorldType

ETyped Element World Type

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementWorldInterface.h

### Members

#### EDITOR

ETyped Element World Type

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementWorldInterface.h

#### GAME

ETyped Element World Type

**C++ Source:**

- **Module**: Engine
- **File**: TypedElementWorldInterface.h

#### get_display_name

get_display_name(self) -> Text -- get the UMETA display name of this type in the current culture

#### name

The name of this enum entry

#### static_enum

static_enum(cls) -> Enum -- get the Unreal enum of this type

#### value

The numeric value of this enum entry


---

## UnrealEditorSubsystem

UUnrealEditorSubsystem
Subsystem for exposing editor functionality to scripts

**C++ Source:**

- **Module**: UnrealEd
- **File**: UnrealEditorSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_editor_world

x.get_editor_world() -> World
Find the World in the world editor. It can then be used as WorldContext by other libraries like GameplayStatics.

Returns:
    World: The World used by the world editor.

#### get_game_world

x.get_game_world() -> World
Get Game World

Returns:
    World:

#### get_level_viewport_camera_info

x.get_level_viewport_camera_info() -> (camera_location=Vector, camera_rotation=Rotator) or None
Gets information about the camera position for the primary level editor viewport.  In non-editor builds, these will be zeroed
In the UnrealEd module instead of Level Editor as it uses FLevelEditorViewportClient which is in this module

Returns:
    tuple or None: Whether or not we were able to get a camera for a level editing viewport

    camera_location (Vector): (out) Current location of the level editing viewport camera, or zero if none found

    camera_rotation (Rotator): (out) Current rotation of the level editing viewport camera, or zero if none found

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_level_viewport_camera_info

x.set_level_viewport_camera_info(camera_location, camera_rotation) -> None
Sets information about the camera position for the primary level editor viewport.
In the UnrealEd module instead of Level Editor as it uses FLevelEditorViewportClient which is in this module

Args:
    camera_location (Vector): Location the camera will be moved to.
    camera_rotation (Rotator): Rotation the camera will be set to.


---

## VariantManagerLibrary

Library of functions that can be used by the Python API to trigger VariantManager operations

**C++ Source:**

- **Plugin**: VariantManager
- **Module**: VariantManager
- **File**: VariantManagerBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_actor_binding

X.add_actor_binding(variant, actor) -> None
Binds the Actor to the Variant, internally creating a VariantObjectBinding

Args:
    variant (Variant): 
    actor (Actor):

#### add_dependency

X.add_dependency(variant, dependency) -> (int32, dependency=VariantDependency)
Add Dependency

Args:
    variant (Variant): 
    dependency (VariantDependency): 

Returns:
    VariantDependency: 

    dependency (VariantDependency):

#### add_variant

X.add_variant(variant_set, variant) -> None
Adds Variant to the VariantSet's list of Variants

Args:
    variant_set (VariantSet): 
    variant (Variant):

#### add_variant_set

X.add_variant_set(level_variant_sets, variant_set) -> None
Adds VariantSet to the LevelVariantSets' list of VariantSets

Args:
    level_variant_sets (LevelVariantSets): 
    variant_set (VariantSet):

#### apply

X.apply(prop_val) -> None
Applies the recorded data from PropVal to the actor from which it was captured

Args:
    prop_val (PropertyValue):

#### capture_property

X.capture_property(variant, actor, property_path) -> PropertyValue
Finds the actor binding to Actor within Variant and tries capturing a property with PropertyPath
Returns the captured UPropertyValue if succeeded or nullptr if it failed.

Args:
    variant (Variant): 
    actor (Actor): 
    property_path (str): 

Returns:
    PropertyValue:

#### create_level_variant_sets_actor

X.create_level_variant_sets_actor(level_variant_sets_asset) -> LevelVariantSetsActor
Creates a new ALevelVariantSetsActor in the current scene and assigns LevelVariantSetsAsset to it

Args:
    level_variant_sets_asset (LevelVariantSets): 

Returns:
    LevelVariantSetsActor:

#### create_level_variant_sets_asset

X.create_level_variant_sets_asset(asset_name, asset_path) -> LevelVariantSets
Creates a new LevelVariantSetsAsset named AssetName (e.g. 'MyLevelVariantSets') in the content path AssetPath (e.g. '/Game')

Args:
    asset_name (str): 
    asset_path (str): 

Returns:
    LevelVariantSets:

#### delete_dependency

X.delete_dependency(variant, index) -> None
Delete Dependency

Args:
    variant (Variant): 
    index (int32):

#### get_capturable_properties

X.get_capturable_properties(actor_or_class) -> Array[str]
Returns a property path for all the properties we can capture for an actor. Will also
handle receiving the actor's class instead.

Args:
    actor_or_class (Object): 

Returns:
    Array[str]:

#### get_captured_properties

X.get_captured_properties(variant, actor) -> Array[PropertyValue]
Returns which properties have been captured for this actor in Variant

Args:
    variant (Variant): 
    actor (Actor): 

Returns:
    Array[PropertyValue]:

#### get_property_type_string

X.get_property_type_string(prop_val) -> str
This allows the scripting language to get the type of the C++ property its dealing with

Args:
    prop_val (PropertyValue): 

Returns:
    str:

#### get_value_bool

X.get_value_bool(property_) -> bool
Get Value Bool

Args:
    property_ (PropertyValue): 

Returns:
    bool:

#### get_value_color

X.get_value_color(property_) -> Color
Get Value Color

Args:
    property_ (PropertyValue): 

Returns:
    Color:

#### get_value_float

X.get_value_float(property_) -> float
Get Value Float

Args:
    property_ (PropertyValue): 

Returns:
    float:

#### get_value_int

X.get_value_int(property_) -> int32
Get Value Int

Args:
    property_ (PropertyValue): 

Returns:
    int32:

#### get_value_int_point

X.get_value_int_point(property_) -> IntPoint
Get Value Int Point

Args:
    property_ (PropertyValue): 

Returns:
    IntPoint:

#### get_value_linear_color

X.get_value_linear_color(property_) -> LinearColor
Get Value Linear Color

Args:
    property_ (PropertyValue): 

Returns:
    LinearColor:

#### get_value_object

X.get_value_object(property_) -> Object
Get Value Object

Args:
    property_ (PropertyValue): 

Returns:
    Object:

#### get_value_quat

X.get_value_quat(property_) -> Quat
Get Value Quat

Args:
    property_ (PropertyValue): 

Returns:
    Quat:

#### get_value_rotator

X.get_value_rotator(property_) -> Rotator
Get Value Rotator

Args:
    property_ (PropertyValue): 

Returns:
    Rotator:

#### get_value_string

X.get_value_string(property_) -> str
Get Value String

Args:
    property_ (PropertyValue): 

Returns:
    str:

#### get_value_vector

X.get_value_vector(property_) -> Vector
Get Value Vector

Args:
    property_ (PropertyValue): 

Returns:
    Vector:

#### get_value_vector2d

X.get_value_vector2d(property_) -> Vector2D
Get Value Vector 2D

Args:
    property_ (PropertyValue): 

Returns:
    Vector2D:

#### get_value_vector4

X.get_value_vector4(property_) -> Vector4
Get Value Vector 4

Args:
    property_ (PropertyValue): 

Returns:
    Vector4:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### record

X.record(prop_val) -> None
Records new data for PropVal from the actor from which it was captured

Args:
    prop_val (PropertyValue):

#### remove_actor_binding

X.remove_actor_binding(variant, actor) -> None
Removes an actor binding to Actor from Variant, if it exists

Args:
    variant (Variant): 
    actor (Actor):

#### remove_actor_binding_by_name

X.remove_actor_binding_by_name(variant, actor_name) -> None
Looks for an actor binding to an actor with ActorLabel within Variant and removes it, if it exists

Args:
    variant (Variant): 
    actor_name (str):

#### remove_captured_property

X.remove_captured_property(variant, actor, property_) -> None
Removes a property capture from an actor binding within Variant, if it exists

Args:
    variant (Variant): 
    actor (Actor): 
    property_ (PropertyValue):

#### remove_captured_property_by_name

X.remove_captured_property_by_name(variant, actor, property_path) -> None
Removes property capture with PropertyPath from Actor's binding within Variant, if it exists

Args:
    variant (Variant): 
    actor (Actor): 
    property_path (str):

#### remove_variant

X.remove_variant(variant_set, variant) -> None
Removes Variant from VariantSet, if that is its parent

Args:
    variant_set (VariantSet): 
    variant (Variant):

#### remove_variant_by_name

X.remove_variant_by_name(variant_set, variant_name) -> None
Looks for a variant with VariantName within VariantSet and removes it, if it exists

Args:
    variant_set (VariantSet): 
    variant_name (str):

#### remove_variant_set

X.remove_variant_set(level_variant_sets, variant_set) -> None
Removes VariantSet from LevelVariantSets, if that is its parent

Args:
    level_variant_sets (LevelVariantSets): 
    variant_set (VariantSet):

#### remove_variant_set_by_name

X.remove_variant_set_by_name(level_variant_sets, variant_set_name) -> None
Looks for a variant set with VariantSetName within LevelVariantSets and removes it, if it exists

Args:
    level_variant_sets (LevelVariantSets): 
    variant_set_name (str):

#### set_dependency

X.set_dependency(variant, index, dependency) -> VariantDependency
Set Dependency

Args:
    variant (Variant): 
    index (int32): 
    dependency (VariantDependency): 

Returns:
    VariantDependency: 

    dependency (VariantDependency):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_value_bool

X.set_value_bool(property_, value) -> None
Set Value Bool

Args:
    property_ (PropertyValue): 
    value (bool):

#### set_value_color

X.set_value_color(property_, value) -> None
Set Value Color

Args:
    property_ (PropertyValue): 
    value (Color):

#### set_value_float

X.set_value_float(property_, value) -> None
Set Value Float

Args:
    property_ (PropertyValue): 
    value (float):

#### set_value_int

X.set_value_int(property_, value) -> None
Set Value Int

Args:
    property_ (PropertyValue): 
    value (int32):

#### set_value_int_point

X.set_value_int_point(property_, value) -> None
Set Value Int Point

Args:
    property_ (PropertyValue): 
    value (IntPoint):

#### set_value_linear_color

X.set_value_linear_color(property_, value) -> None
Set Value Linear Color

Args:
    property_ (PropertyValue): 
    value (LinearColor):

#### set_value_object

X.set_value_object(property_, value) -> None
Set Value Object

Args:
    property_ (PropertyValue): 
    value (Object):

#### set_value_quat

X.set_value_quat(property_, value) -> None
Set Value Quat

Args:
    property_ (PropertyValue): 
    value (Quat):

#### set_value_rotator

X.set_value_rotator(property_, value) -> None
Set Value Rotator

Args:
    property_ (PropertyValue): 
    value (Rotator):

#### set_value_string

X.set_value_string(property_, value) -> None
Set Value String

Args:
    property_ (PropertyValue): 
    value (str):

#### set_value_vector

X.set_value_vector(property_, value) -> None
Set Value Vector

Args:
    property_ (PropertyValue): 
    value (Vector):

#### set_value_vector2d

X.set_value_vector2d(property_, value) -> None
Set Value Vector 2D

Args:
    property_ (PropertyValue): 
    value (Vector2D):

#### set_value_vector4

X.set_value_vector4(property_, value) -> None
Set Value Vector 4

Args:
    property_ (PropertyValue): 
    value (Vector4):


---
