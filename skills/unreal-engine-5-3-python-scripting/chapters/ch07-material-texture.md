# Material & Texture

## MaterialEditingLibrary

Blueprint library for creating/editing Materials

**C++ Source:**

- **Module**: MaterialEditor
- **File**: MaterialEditingLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### clear_all_material_instance_parameters

X.clear_all_material_instance_parameters(instance) -> None
Clears all material parameters set by this Material Instance

Args:
    instance (MaterialInstanceConstant):

#### connect_material_expressions

X.connect_material_expressions(from_expression, from_output_name, to_expression, to_input_name) -> bool
Create connection between two material expressions

Args:
    from_expression (MaterialExpression): Expression to make connection from
    from_output_name (str): Name of output of FromExpression to make connection from. Leave empty to use first output.
    to_expression (MaterialExpression): Expression to make connection to
    to_input_name (str): Name of input of ToExpression to make connection to. Leave empty to use first input.

Returns:
    bool:

#### connect_material_property

X.connect_material_property(from_expression, from_output_name, property_) -> bool
Connect a material expression output to one of the material property inputs (e.g. diffuse color, opacity etc)

Args:
    from_expression (MaterialExpression): Expression to make connection from
    from_output_name (str): Name of output of FromExpression to make connection from
    property_ (MaterialProperty): Property input on material to make connection to

Returns:
    bool:

#### create_material_expression

X.create_material_expression(material, expression_class, node_pos_x=0, node_pos_y=0) -> MaterialExpression
Create a new material expression node within the supplied material

Args:
    material (Material): Material asset to add an expression to
    expression_class (type(Class)): Class of expression to add
    node_pos_x (int32): X position of new expression node
    node_pos_y (int32): Y position of new expression node

Returns:
    MaterialExpression:

#### create_material_expression_in_function

X.create_material_expression_in_function(material_function, expression_class, node_pos_x=0, node_pos_y=0) -> MaterialExpression
Create a new material expression node within the supplied material function

Args:
    material_function (MaterialFunction): Material function asset to add an expression to
    expression_class (type(Class)): Class of expression to add
    node_pos_x (int32): X position of new expression node
    node_pos_y (int32): Y position of new expression node

Returns:
    MaterialExpression:

#### delete_all_material_expressions

X.delete_all_material_expressions(material) -> None
Delete all material expressions in the supplied material

Args:
    material (Material):

#### delete_all_material_expressions_in_function

X.delete_all_material_expressions_in_function(material_function) -> None
Delete all material expressions in the supplied material function

Args:
    material_function (MaterialFunction):

#### delete_material_expression

X.delete_material_expression(material, expression) -> None
Delete a specific expression from a material. Will disconnect from other expressions.

Args:
    material (Material): 
    expression (MaterialExpression):

#### delete_material_expression_in_function

X.delete_material_expression_in_function(material_function, expression) -> None
Delete a specific expression from a material function. Will disconnect from other expressions.

Args:
    material_function (MaterialFunction): 
    expression (MaterialExpression):

#### duplicate_material_expression

X.duplicate_material_expression(material, material_function, expression) -> MaterialExpression
Duplicates the provided material expression adding it to the same material / material function, and copying parameters.
Note: Does not duplicate transient properties (Ex: GraphNode).

Args:
    material (Material): Material asset to add an expression to
    material_function (MaterialFunction): Specified if adding an expression to a MaterialFunction, used as Outer for new expression object
    expression (MaterialExpression): 

Returns:
    MaterialExpression:

#### get_child_instances

X.get_child_instances(parent) -> Array[AssetData]
Gets all direct child mat instances

Args:
    parent (MaterialInterface): 

Returns:
    Array[AssetData]: 

    child_instances (Array[AssetData]):

#### get_input_node_output_name_for_material_expression

X.get_input_node_output_name_for_material_expression(material_expression, input_node) -> str or None
Get the output name of input node connected to MaterialExpression from an active material editor

Args:
    material_expression (MaterialExpression): 
    input_node (MaterialExpression): 

Returns:
    str or None: 

    output_name (str):

#### get_inputs_for_material_expression

X.get_inputs_for_material_expression(material, material_expression) -> Array[MaterialExpression]
Get the set of nodes acting as inputs to a node from an active material editor

Args:
    material (Material): 
    material_expression (MaterialExpression): 

Returns:
    Array[MaterialExpression]:

#### get_material_default_scalar_parameter_value

X.get_material_default_scalar_parameter_value(material, parameter_name) -> float
Get the default scalar (float) parameter value from a Material

Args:
    material (Material): 
    parameter_name (Name): 

Returns:
    float:

#### get_material_default_static_switch_parameter_value

X.get_material_default_static_switch_parameter_value(material, parameter_name) -> bool
Get the default static switch parameter value from a Material

Args:
    material (Material): 
    parameter_name (Name): 

Returns:
    bool:

#### get_material_default_texture_parameter_value

X.get_material_default_texture_parameter_value(material, parameter_name) -> Texture
Get the default texture parameter value from a Material

Args:
    material (Material): 
    parameter_name (Name): 

Returns:
    Texture:

#### get_material_default_vector_parameter_value

X.get_material_default_vector_parameter_value(material, parameter_name) -> LinearColor
Get the default vector parameter value from a Material

Args:
    material (Material): 
    parameter_name (Name): 

Returns:
    LinearColor:

#### get_material_expression_input_names

X.get_material_expression_input_names(material_expression) -> Array[str]
Get the array of input pin names for a material expression

Args:
    material_expression (MaterialExpression): 

Returns:
    Array[str]:

#### get_material_expression_input_types

X.get_material_expression_input_types(material_expression) -> Array[int32]
Get the array of input pin types for a material expression

Args:
    material_expression (MaterialExpression): 

Returns:
    Array[int32]:

#### get_material_expression_node_position

X.get_material_expression_node_position(material_expression) -> (node_pos_x=int32, node_pos_y=int32)
Get the position of the MaterialExpression node.

Args:
    material_expression (MaterialExpression): 

Returns:
    tuple: 

    node_pos_x (int32): 

    node_pos_y (int32):

#### get_material_instance_runtime_virtual_texture_parameter_value

X.get_material_instance_runtime_virtual_texture_parameter_value(instance, parameter_name, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> RuntimeVirtualTexture
Get the current texture parameter value from a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    association (MaterialParameterAssociation): 

Returns:
    RuntimeVirtualTexture:

#### get_material_instance_scalar_parameter_value

X.get_material_instance_scalar_parameter_value(instance, parameter_name, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> float
Get the current scalar (float) parameter value from a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    association (MaterialParameterAssociation): 

Returns:
    float:

#### get_material_instance_sparse_volume_texture_parameter_value

X.get_material_instance_sparse_volume_texture_parameter_value(instance, parameter_name, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> SparseVolumeTexture
Get the current texture parameter value from a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    association (MaterialParameterAssociation): 

Returns:
    SparseVolumeTexture:

#### get_material_instance_static_switch_parameter_value

X.get_material_instance_static_switch_parameter_value(instance, parameter_name, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Get the current static switch parameter value from a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### get_material_instance_texture_parameter_value

X.get_material_instance_texture_parameter_value(instance, parameter_name, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> Texture
Get the current texture parameter value from a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    association (MaterialParameterAssociation): 

Returns:
    Texture:

#### get_material_instance_vector_parameter_value

X.get_material_instance_vector_parameter_value(instance, parameter_name, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> LinearColor
Get the current vector parameter value from a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    association (MaterialParameterAssociation): 

Returns:
    LinearColor:

#### get_material_property_input_node

X.get_material_property_input_node(material, property_) -> MaterialExpression
Get the node providing the output for a given material property from an active material editor

Args:
    material (Material): 
    property_ (MaterialProperty): 

Returns:
    MaterialExpression:

#### get_material_property_input_node_output_name

X.get_material_property_input_node_output_name(material, property_) -> str
Get the node output name providing the output for a given material property from an active material editor

Args:
    material (Material): 
    property_ (MaterialProperty): 

Returns:
    str:

#### get_material_selected_nodes

X.get_material_selected_nodes(material) -> Set[Object]
Get the set of selected nodes from an active material editor

Args:
    material (Material): 

Returns:
    Set[Object]:

#### get_nanite_override_material

X.get_nanite_override_material(material) -> MaterialInterface
Returns any nanite override material for the given material

Args:
    material (MaterialInterface): 

Returns:
    MaterialInterface:

#### get_num_material_expressions

X.get_num_material_expressions(material) -> int32
Returns number of material expressions in the supplied material

Args:
    material (Material): 

Returns:
    int32:

#### get_num_material_expressions_in_function

X.get_num_material_expressions_in_function(material_function) -> int32
Returns number of material expressions in the supplied material

Args:
    material_function (MaterialFunction): 

Returns:
    int32:

#### get_scalar_parameter_names

X.get_scalar_parameter_names(material) -> Array[Name]
Gets all scalar parameter names

Args:
    material (MaterialInterface): 

Returns:
    Array[Name]: 

    parameter_names (Array[Name]):

#### get_scalar_parameter_source

X.get_scalar_parameter_source(material, parameter_name) -> SoftObjectPath or None
Returns the path of the asset where the parameter originated, as well as true/false if it was found

Args:
    material (MaterialInterface): The material or material instance you want to look up a parameter from
    parameter_name (Name): The parameter name

Returns:
    SoftObjectPath or None: Whether or not the parameter was found in this material

    parameter_source (SoftObjectPath): The soft object path of the asset the parameter originates in

#### get_static_switch_parameter_names

X.get_static_switch_parameter_names(material) -> Array[Name]
Gets all static switch parameter names

Args:
    material (MaterialInterface): 

Returns:
    Array[Name]: 

    parameter_names (Array[Name]):

#### get_static_switch_parameter_source

X.get_static_switch_parameter_source(material, parameter_name) -> SoftObjectPath or None
Returns the path of the asset where the parameter originated, as well as true/false if it was found

Args:
    material (MaterialInterface): The material or material instance you want to look up a parameter from
    parameter_name (Name): The parameter name

Returns:
    SoftObjectPath or None: Whether or not the parameter was found in this material

    parameter_source (SoftObjectPath): The soft object path of the asset the parameter originates in

#### get_statistics

X.get_statistics(material) -> MaterialStatistics
Returns statistics about the given material

Args:
    material (MaterialInterface): 

Returns:
    MaterialStatistics:

#### get_texture_parameter_names

X.get_texture_parameter_names(material) -> Array[Name]
Gets all texture parameter names

Args:
    material (MaterialInterface): 

Returns:
    Array[Name]: 

    parameter_names (Array[Name]):

#### get_texture_parameter_source

X.get_texture_parameter_source(material, parameter_name) -> SoftObjectPath or None
Returns the path of the asset where the parameter originated, as well as true/false if it was found

Args:
    material (MaterialInterface): The material or material instance you want to look up a parameter from
    parameter_name (Name): The parameter name

Returns:
    SoftObjectPath or None: Whether or not the parameter was found in this material

    parameter_source (SoftObjectPath): The soft object path of the asset the parameter originates in

#### get_used_textures

X.get_used_textures(material) -> Array[Texture]
Get the list of textures used by a material

Args:
    material (Material): 

Returns:
    Array[Texture]:

#### get_vector_parameter_names

X.get_vector_parameter_names(material) -> Array[Name]
Gets all vector parameter names

Args:
    material (MaterialInterface): 

Returns:
    Array[Name]: 

    parameter_names (Array[Name]):

#### get_vector_parameter_source

X.get_vector_parameter_source(material, parameter_name) -> SoftObjectPath or None
Returns the path of the asset where the parameter originated, as well as true/false if it was found

Args:
    material (MaterialInterface): The material or material instance you want to look up a parameter from
    parameter_name (Name): The parameter name

Returns:
    SoftObjectPath or None: Whether or not the parameter was found in this material

    parameter_source (SoftObjectPath): The soft object path of the asset the parameter originates in

#### has_material_usage

X.has_material_usage(material, usage) -> bool
Check if a particular usage is enabled for the supplied material (e.g. SkeletalMesh, ParticleSprite etc)

Args:
    material (Material): Material to check usage for
    usage (MaterialUsage): Usage type to check for this material

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### layout_material_expressions

X.layout_material_expressions(material) -> None
Layouts the expressions in a grid pattern

Args:
    material (Material):

#### layout_material_function_expressions

X.layout_material_function_expressions(material_function) -> None
Layouts the expressions in a grid pattern

Args:
    material_function (MaterialFunction):

#### recompile_material

X.recompile_material(material) -> None
Trigger a recompile of a material. Must be performed after making changes to the graph to have changes reflected.

Args:
    material (Material):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_material_instance_parent

X.set_material_instance_parent(instance, new_parent) -> None
Set the parent Material or Material Instance to use for this Material Instance

Args:
    instance (MaterialInstanceConstant): 
    new_parent (MaterialInterface):

#### set_material_instance_runtime_virtual_texture_parameter_value

X.set_material_instance_runtime_virtual_texture_parameter_value(instance, parameter_name, value, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Set the texture parameter value for a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    value (RuntimeVirtualTexture): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### set_material_instance_scalar_parameter_value

X.set_material_instance_scalar_parameter_value(instance, parameter_name, value, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Set the scalar (float) parameter value for a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    value (float): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### set_material_instance_sparse_volume_texture_parameter_value

X.set_material_instance_sparse_volume_texture_parameter_value(instance, parameter_name, value, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Set the texture parameter value for a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    value (SparseVolumeTexture): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### set_material_instance_static_switch_parameter_value

X.set_material_instance_static_switch_parameter_value(instance, parameter_name, value, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Set the static switch parameter value for a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    value (bool): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### set_material_instance_texture_parameter_value

X.set_material_instance_texture_parameter_value(instance, parameter_name, value, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Set the texture parameter value for a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    value (Texture): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### set_material_instance_vector_parameter_value

X.set_material_instance_vector_parameter_value(instance, parameter_name, value, association=MaterialParameterAssociation.GLOBAL_PARAMETER) -> bool
Set the vector parameter value for a Material Instance

Args:
    instance (MaterialInstanceConstant): 
    parameter_name (Name): 
    value (LinearColor): 
    association (MaterialParameterAssociation): 

Returns:
    bool:

#### set_material_usage

X.set_material_usage(material, usage) -> bool or None
Enable a particular usage for the supplied material (e.g. SkeletalMesh, ParticleSprite etc)

Args:
    material (Material): Material to change usage for
    usage (MaterialUsage): New usage type to enable for this material

Returns:
    bool or None: 

    needs_recompile (bool): Returned to indicate if material needs recompiling after this change

#### update_material_function

X.update_material_function(material_function, preview_material=None) -> None
Update a Material Function after edits have been made.
Will recompile any Materials that use the supplied Material Function.

Args:
    material_function (MaterialFunctionInterface): 
    preview_material (Material):

#### update_material_instance

X.update_material_instance(instance) -> None
Called after making modifications to a Material Instance to recompile shaders etc.

Args:
    instance (MaterialInstanceConstant):


---

## MaterialImportHelpers

Material Import Helpers

**C++ Source:**

- **Module**: UnrealEd
- **File**: MaterialImportHelpers.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### find_existing_material

X.find_existing_material(base_path, material_full_name, recursive_paths) -> (MaterialInterface, out_error=Text)
Find Existing Material

Args:
    base_path (str): 
    material_full_name (str): 
    recursive_paths (bool): 

Returns:
    Text: 

    out_error (Text):

#### find_existing_material_from_search_location

X.find_existing_material_from_search_location(material_full_name, base_package_path, search_location) -> (MaterialInterface, out_error=Text)
Find Existing Material from Search Location

Args:
    material_full_name (str): 
    base_package_path (str): 
    search_location (MaterialSearchLocation): 

Returns:
    Text: 

    out_error (Text):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## MaterialLibrary

Kismet Material Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetMaterialLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_dynamic_material_instance

X.create_dynamic_material_instance(world_context_object, parent, optional_name="None", creation_flags=MIDCreationFlags.NONE) -> MaterialInstanceDynamic
Creates a Dynamic Material Instance which you can modify during gameplay.

Args:
    world_context_object (Object): 
    parent (MaterialInterface): 
    optional_name (Name): 
    creation_flags (MIDCreationFlags): 

Returns:
    MaterialInstanceDynamic:

#### create_material_instance_dynamic

deprecated: 'create_material_instance_dynamic' was renamed to 'create_dynamic_material_instance'.

#### get_scalar_parameter_value

X.get_scalar_parameter_value(world_context_object, collection, parameter_name) -> float
Gets a scalar parameter value from the material collection instance. Logs if ParameterName is invalid.

Args:
    world_context_object (Object): 
    collection (MaterialParameterCollection): 
    parameter_name (Name): 

Returns:
    float:

#### get_vector_parameter_value

X.get_vector_parameter_value(world_context_object, collection, parameter_name) -> LinearColor
Gets a vector parameter value from the material collection instance. Logs if ParameterName is invalid.

Args:
    world_context_object (Object): 
    collection (MaterialParameterCollection): 
    parameter_name (Name): 

Returns:
    LinearColor:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_scalar_parameter_value

X.set_scalar_parameter_value(world_context_object, collection, parameter_name, parameter_value) -> None
Sets a scalar parameter value on the material collection instance. Logs if ParameterName is invalid.

Args:
    world_context_object (Object): 
    collection (MaterialParameterCollection): 
    parameter_name (Name): 
    parameter_value (float):

#### set_vector_parameter_value

X.set_vector_parameter_value(world_context_object, collection, parameter_name, parameter_value) -> None
Sets a vector parameter value on the material collection instance. Logs if ParameterName is invalid.

Args:
    world_context_object (Object): 
    collection (MaterialParameterCollection): 
    parameter_name (Name): 
    parameter_value (LinearColor):


---

## MovieSceneMaterialTrackExtensions

Function library containing methods that should be hoisted onto UMovieSceneMaterialTrack for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneMaterialTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_material_index

X.get_material_index(track) -> int32
Get material index of the component that is animated by the material track.

Args:
    track (MovieSceneComponentMaterialTrack): The track to use

Returns:
    int32: The material index.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_material_index

X.set_material_index(track, material_index) -> None
Set material index of the component that is animated by the material track.

Args:
    track (MovieSceneComponentMaterialTrack): The track to use
    material_index (int32): The desired material index to animate. Values of < 0 or >= NumMaterials will be silently ignored and evaluation will fail.


---

## MovieScenePrimitiveMaterialTrackExtensions

Function library containing methods that should be hoisted onto UMovieScenePrimitiveMaterialTrack for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieScenePrimitiveMaterialTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_material_index

X.get_material_index(track) -> int32
Get material index of the element that is animated by the primitive material track.

Args:
    track (MovieScenePrimitiveMaterialTrack): The track to use

Returns:
    int32: The material index.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_material_index

X.set_material_index(track, material_index) -> None
Set material index of the element that is animated by the primitive material track.

Args:
    track (MovieScenePrimitiveMaterialTrack): The track to use
    material_index (int32): The desired material index to animate. Values of < 0 or >= NumMaterials will be silently ignored and evaluation will fail.


---

## RenderingLibrary

Kismet Rendering Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetRenderingLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### begin_draw_canvas_to_render_target

X.begin_draw_canvas_to_render_target(world_context_object, texture_render_target) -> (canvas=Canvas, size=Vector2D, context=DrawToRenderTargetContext)
Returns a Canvas object that can be used to draw to the specified render target.
Canvas has functions like DrawMaterial with size parameters that can be used to draw to a specific area of a render target.
Be sure to call EndDrawCanvasToRenderTarget to complete the rendering!

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 

Returns:
    tuple: 

    canvas (Canvas): 

    size (Vector2D): 

    context (DrawToRenderTargetContext):

#### calculate_projection_matrix

X.calculate_projection_matrix(minimal_view_info) -> Matrix
Calculates the projection matrix using this view info's aspect ratio (regardless of bConstrainAspectRatio)

Args:
    minimal_view_info (MinimalViewInfo): 

Returns:
    Matrix:

#### clear_render_target2d

X.clear_render_target2d(world_context_object, texture_render_target, clear_color=[0.000000, 0.000000, 0.000000, 1.000000]) -> None
Clears the specified render target with the given ClearColor.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    clear_color (LinearColor):

#### convert_render_target_to_texture2d_editor_only

X.convert_render_target_to_texture2d_editor_only(world_context_object, render_target, texture) -> None
Copies the contents of a render target to a UTexture2D
Only works in the editor

Args:
    world_context_object (Object): 
    render_target (TextureRenderTarget2D): 
    texture (Texture2D):

#### create_render_target2d

X.create_render_target2d(world_context_object, width=256, height=256, format=TextureRenderTargetFormat.RTF_RGBA16F, clear_color=[0.000000, 0.000000, 0.000000, 1.000000], auto_generate_mip_maps=False, support_ua_vs=False) -> TextureRenderTarget2D
Creates a new render target and initializes it to the specified dimensions

Args:
    world_context_object (Object): 
    width (int32): 
    height (int32): 
    format (TextureRenderTargetFormat): 
    clear_color (LinearColor): 
    auto_generate_mip_maps (bool): 
    support_ua_vs (bool): 

Returns:
    TextureRenderTarget2D:

#### create_render_target2d_array

X.create_render_target2d_array(world_context_object, width=256, height=256, slices=1, format=TextureRenderTargetFormat.RTF_RGBA16F, clear_color=[0.000000, 0.000000, 0.000000, 1.000000], auto_generate_mip_maps=False, support_ua_vs=False) -> TextureRenderTarget2DArray
Creates a new render target array and initializes it to the specified dimensions

Args:
    world_context_object (Object): 
    width (int32): 
    height (int32): 
    slices (int32): 
    format (TextureRenderTargetFormat): 
    clear_color (LinearColor): 
    auto_generate_mip_maps (bool): 
    support_ua_vs (bool): 

Returns:
    TextureRenderTarget2DArray:

#### create_render_target_volume

X.create_render_target_volume(world_context_object, width=16, height=16, depth=16, format=TextureRenderTargetFormat.RTF_RGBA16F, clear_color=[0.000000, 0.000000, 0.000000, 1.000000], auto_generate_mip_maps=False, support_ua_vs=False) -> TextureRenderTargetVolume
Creates a new volume render target and initializes it to the specified dimensions

Args:
    world_context_object (Object): 
    width (int32): 
    height (int32): 
    depth (int32): 
    format (TextureRenderTargetFormat): 
    clear_color (LinearColor): 
    auto_generate_mip_maps (bool): 
    support_ua_vs (bool): 

Returns:
    TextureRenderTargetVolume:

#### draw_material_to_render_target

X.draw_material_to_render_target(world_context_object, texture_render_target, material) -> None
Renders a quad with the material applied to the specified render target.
This sets the render target even if it is already set, which is an expensive operation.
Use BeginDrawCanvasToRenderTarget / EndDrawCanvasToRenderTarget instead if rendering multiple primitives to the same render target.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    material (MaterialInterface):

#### enable_path_tracing

X.enable_path_tracing(enable_path_tracer) -> None
Enables or disables the path tracer for the current Game Viewport.
This command is equivalent to setting ShowFlag.PathTracing, but is accessible even from shipping builds.

Args:
    enable_path_tracer (bool):

#### end_draw_canvas_to_render_target

X.end_draw_canvas_to_render_target(world_context_object, context) -> None
Must be paired with a BeginDrawCanvasToRenderTarget to complete rendering to a render target.

Args:
    world_context_object (Object): 
    context (DrawToRenderTargetContext):

#### export_render_target

X.export_render_target(world_context_object, texture_render_target, file_path, file_name) -> None
Exports a render target as a HDR or PNG image onto the disk (depending on the format of the render target)

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    file_path (str): 
    file_name (str):

#### export_texture2d

X.export_texture2d(world_context_object, texture, file_path, file_name) -> None
Exports a Texture2D as a HDR image onto the disk.

Args:
    world_context_object (Object): 
    texture (Texture2D): 
    file_path (str): 
    file_name (str):

#### import_buffer_as_texture2d

X.import_buffer_as_texture2d(world_context_object, buffer) -> Texture2D
Imports a texture from a buffer and creates Texture2D from it.

Args:
    world_context_object (Object): 
    buffer (Array[uint8]): 

Returns:
    Texture2D:

#### import_file_as_texture2d

X.import_file_as_texture2d(world_context_object, filename) -> Texture2D
Imports a texture file from disk and creates Texture2D from it.

Args:
    world_context_object (Object): 
    filename (str): 

Returns:
    Texture2D:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### read_render_target

X.read_render_target(world_context_object, texture_render_target, normalize=True) -> Array[Color] or None
Incredibly inefficient and slow operation! Reads entire render target as sRGB color and returns a linear array of sRGB colors.
LDR render targets are assumed to be in sRGB space. HDR ones are assumed to be in linear space.
Result whether the operation succeeded.  If successful, OutSamples will an entry per pixel, where each is 8-bit per channel [0,255] BGRA in sRGB space.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    normalize (bool): 

Returns:
    Array[Color] or None: 

    out_samples (Array[Color]):

#### read_render_target_pixel

X.read_render_target_pixel(world_context_object, texture_render_target, x, y) -> Color
Incredibly inefficient and slow operation! Read a value as sRGB color from a render target using integer pixel coordinates.
LDR render targets are assumed to be in sRGB space. HDR ones are assumed to be in linear space.
Result is 8-bit per channel [0,255] BGRA in sRGB space.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    x (int32): 
    y (int32): 

Returns:
    Color:

#### read_render_target_raw

X.read_render_target_raw(world_context_object, texture_render_target, normalize=True) -> Array[LinearColor] or None
Incredibly inefficient and slow operation! Read entire texture as-is from a render target.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    normalize (bool): 

Returns:
    Array[LinearColor] or None: 

    out_linear_samples (Array[LinearColor]):

#### read_render_target_raw_pixel

X.read_render_target_raw_pixel(world_context_object, texture_render_target, x, y, normalize=True) -> LinearColor
Incredibly inefficient and slow operation! Read a value as-is from a render target using integer pixel coordinates.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    x (int32): 
    y (int32): 
    normalize (bool): 

Returns:
    LinearColor:

#### read_render_target_raw_pixel_area

X.read_render_target_raw_pixel_area(world_context_object, texture_render_target, min_x, min_y, max_x, max_y, normalize=True) -> Array[LinearColor]
Incredibly inefficient and slow operation! Read an area of values as-is from a render target using a rectangle defined by integer pixel coordinates.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    min_x (int32): 
    min_y (int32): 
    max_x (int32): 
    max_y (int32): 
    normalize (bool): 

Returns:
    Array[LinearColor]:

#### read_render_target_raw_uv

X.read_render_target_raw_uv(world_context_object, texture_render_target, u, v, normalize=True) -> LinearColor
Incredibly inefficient and slow operation! Read a value as-is from a render target using UV [0,1]x[0,1] coordinates.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    u (float): 
    v (float): 
    normalize (bool): 

Returns:
    LinearColor:

#### read_render_target_raw_uv_area

X.read_render_target_raw_uv_area(world_context_object, texture_render_target, area, normalize=True) -> Array[LinearColor]
Incredibly inefficient and slow operation! Read an area of values as-is from a render target using a rectangle defined by UV [0,1]x[0,1] coordinates.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    area (Box2D): 
    normalize (bool): 

Returns:
    Array[LinearColor]:

#### read_render_target_uv

X.read_render_target_uv(world_context_object, texture_render_target, u, v) -> Color
Incredibly inefficient and slow operation! Read a value as sRGB color from a render target using UV [0,1]x[0,1] coordinates.
LDR render targets are assumed to be in sRGB space. HDR ones are assumed to be in linear space.
Result is 8-bit per channel [0,255] BGRA in sRGB space.

Args:
    world_context_object (Object): 
    texture_render_target (TextureRenderTarget2D): 
    u (float): 
    v (float): 

Returns:
    Color:

#### refresh_path_tracing_output

X.refresh_path_tracing_output() -> None
Forces the path tracer to restart sample accumulation.
This can be used to force the path tracer to compute a new frame in situations where it can not detect a change in the scene automatically.

#### release_render_target2d

X.release_render_target2d(texture_render_target) -> None
Manually releases GPU resources of a render target. This is useful for blueprint creating a lot of render target that would
normally be released too late by the garbage collector that can be problematic on platforms that have tight GPU memory constrains.

Args:
    texture_render_target (TextureRenderTarget2D):

#### render_target_create_static_texture2d_editor_only

X.render_target_create_static_texture2d_editor_only(render_target, name="Texture", compression_settings=TextureCompressionSettings.TC_DEFAULT, mip_settings=TextureMipGenSettings.TMGS_FROM_TEXTURE_GROUP) -> Texture2D
Creates a new Static Texture from a Render Target 2D.
Only works in the editor

Args:
    render_target (TextureRenderTarget2D): 
    name (str): 
    compression_settings (TextureCompressionSettings): 
    mip_settings (TextureMipGenSettings): 

Returns:
    Texture2D:

#### resize_render_target2d

X.resize_render_target2d(texture_render_target, width=256, height=256) -> None
Changes the resolution of a render target. This is useful for when you need to resize the game viewport or change the in-game resolution during runtime
and thus need to update the sizes of all the render targets in the game accordingly.

Args:
    texture_render_target (TextureRenderTarget2D): 
    width (int32): 
    height (int32):

#### set_cast_inset_shadow_for_all_attachments

X.set_cast_inset_shadow_for_all_attachments(primitive_component, cast_inset_shadow, light_attachments_as_group) -> None
Set the inset shadow casting state of the given component and all its child attachments.
    Also choose if all attachments should be grouped for the inset shadow rendering. If enabled, one depth target will be shared for all attachments.

Args:
    primitive_component (PrimitiveComponent): 
    cast_inset_shadow (bool): 
    light_attachments_as_group (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## UDIMTextureFunctionLibrary

UDIMTexture Function Library

**C++ Source:**

- **Module**: UnrealEd
- **File**: TextureFactory.h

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

#### make_udim_virtual_texture_from_texture2_ds

X.make_udim_virtual_texture_from_texture2_ds(output_path_name, source_textures, block_coords, keep_existing_settings=False, check_out_and_save=False) -> Texture2D
Make a UDIM virtual texture from a list of regular 2D textures

Args:
    output_path_name (str): Path name of the UDIM texture (e.g. /Game/MyTexture)
    source_textures (Array[Texture2D]): List of regular 2D textures to be packed into the atlas
    block_coords (Array[IntPoint]): Coordinates of the corresponding texture in the atlas
    keep_existing_settings (bool): Whether to keep existing settings if a texture with the same path name exists. Otherwise, settings will be copied from the first source texture
    check_out_and_save (bool): Whether to check out and save the UDIM texture

Returns:
    Texture2D: UTexture2D*                   Pointer to the UDIM texture or null if failed

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---
