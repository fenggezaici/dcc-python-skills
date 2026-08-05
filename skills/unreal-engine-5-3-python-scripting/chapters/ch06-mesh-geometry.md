# Mesh & Geometry

## MeshVertexPainterLibrary

Mesh Vertex Painter Kismet Library

**C++ Source:**

- **Module**: Engine
- **File**: MeshVertexPainterKismetLibrary.h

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

#### paint_vertices_lerp_along_axis

X.paint_vertices_lerp_along_axis(static_mesh_component, start_color, end_color, axis, convert_to_srgb=True) -> None
Paints vertex colors on a mesh component lerping from the start to the end color along the specified axis.

Args:
    static_mesh_component (StaticMeshComponent): 
    start_color (LinearColor): 
    end_color (LinearColor): 
    axis (VertexPaintAxis): 
    convert_to_srgb (bool):

#### paint_vertices_single_color

X.paint_vertices_single_color(static_mesh_component, fill_color, convert_to_srgb=True) -> None
Paints vertex colors on a mesh component in a specified color.

Args:
    static_mesh_component (StaticMeshComponent): 
    fill_color (LinearColor): 
    convert_to_srgb (bool):

#### remove_painted_vertices

X.remove_painted_vertices(static_mesh_component) -> None
Removes vertex colors on a mesh component

Args:
    static_mesh_component (StaticMeshComponent):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ProceduralMeshLibrary

Kismet Procedural Mesh Library

**C++ Source:**

- **Plugin**: ProceduralMeshComponent
- **Module**: ProceduralMeshComponent
- **File**: KismetProceduralMeshLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### calculate_tangents_for_mesh

X.calculate_tangents_for_mesh(vertices, triangles, u_vs) -> (normals=Array[Vector], tangents=Array[ProcMeshTangent])
Automatically generate normals and tangent vectors for a mesh
UVs are required for correct tangent generation.

Args:
    vertices (Array[Vector]): 
    triangles (Array[int32]): 
    u_vs (Array[Vector2D]): 

Returns:
    tuple: 

    normals (Array[Vector]): 

    tangents (Array[ProcMeshTangent]):

#### convert_quad_to_triangles

X.convert_quad_to_triangles(triangles, vert0, vert1, vert2, vert3) -> Array[int32]
Add a quad, specified by four indices, to a triangle index buffer as two triangles.

Args:
    triangles (Array[int32]): 
    vert0 (int32): 
    vert1 (int32): 
    vert2 (int32): 
    vert3 (int32): 

Returns:
    Array[int32]: 

    triangles (Array[int32]):

#### copy_procedural_mesh_from_static_mesh_component

X.copy_procedural_mesh_from_static_mesh_component(static_mesh_component, lod_index, proc_mesh_component, create_collision) -> None
Copy materials from StaticMeshComponent to ProceduralMeshComponent.

Args:
    static_mesh_component (StaticMeshComponent): 
    lod_index (int32): 
    proc_mesh_component (ProceduralMeshComponent): 
    create_collision (bool):

#### create_grid_mesh_split

X.create_grid_mesh_split(num_x, num_y, grid_spacing=16.000000) -> (triangles=Array[int32], vertices=Array[Vector], u_vs=Array[Vector2D], uv1s=Array[Vector2D])
Generate a vertex buffer, index buffer and UVs for a grid mesh where each quad is split, with standard 0-1 UVs on UV0 and point sampled texel center UVs for UV1.
out: Triangles               Output index buffer
out: Vertices                Output vertex buffer
out: UVs                             Out UVs
out: UV1s                    Out UV1s

Args:
    num_x (int32): Number of vertices in X direction (must be >= 2)
    num_y (int32): Number of vertices in y direction (must be >= 2)
    grid_spacing (float): Size of each quad in world units

Returns:
    tuple: 

    triangles (Array[int32]): 

    vertices (Array[Vector]): 

    u_vs (Array[Vector2D]): 

    uv1s (Array[Vector2D]):

#### create_grid_mesh_triangles

X.create_grid_mesh_triangles(num_x, num_y, winding) -> Array[int32]
Generate an index buffer for a grid of quads.
out: Triangles               Output index buffer

Args:
    num_x (int32): Number of vertices in X direction (must be >= 2)
    num_y (int32): Number of vertices in y direction (must be >= 2)
    winding (bool): Reverses winding of indices generated for each quad

Returns:
    Array[int32]: 

    triangles (Array[int32]):

#### create_grid_mesh_welded

X.create_grid_mesh_welded(num_x, num_y, grid_spacing=16.000000) -> (triangles=Array[int32], vertices=Array[Vector], u_vs=Array[Vector2D])
Generate a vertex buffer, index buffer and UVs for a tessellated grid mesh.
out: Triangles               Output index buffer
out: Vertices                Output vertex buffer
out: UVs                             Out UVs

Args:
    num_x (int32): Number of vertices in X direction (must be >= 2)
    num_y (int32): Number of vertices in y direction (must be >= 2)
    grid_spacing (float): Size of each quad in world units

Returns:
    tuple: 

    triangles (Array[int32]): 

    vertices (Array[Vector]): 

    u_vs (Array[Vector2D]):

#### generate_box_mesh

X.generate_box_mesh(box_radius) -> (vertices=Array[Vector], triangles=Array[int32], normals=Array[Vector], u_vs=Array[Vector2D], tangents=Array[ProcMeshTangent])
Generate vertex and index buffer for a simple box, given the supplied dimensions. Normals, UVs and tangents are also generated for each vertex.

Args:
    box_radius (Vector): 

Returns:
    tuple: 

    vertices (Array[Vector]): 

    triangles (Array[int32]): 

    normals (Array[Vector]): 

    u_vs (Array[Vector2D]): 

    tangents (Array[ProcMeshTangent]):

#### get_section_from_procedural_mesh

X.get_section_from_procedural_mesh(proc_mesh, section_index) -> (vertices=Array[Vector], triangles=Array[int32], normals=Array[Vector], u_vs=Array[Vector2D], tangents=Array[ProcMeshTangent])
Grab geometry data from a ProceduralMeshComponent.

Args:
    proc_mesh (ProceduralMeshComponent): 
    section_index (int32): 

Returns:
    tuple: 

    vertices (Array[Vector]): 

    triangles (Array[int32]): 

    normals (Array[Vector]): 

    u_vs (Array[Vector2D]): 

    tangents (Array[ProcMeshTangent]):

#### get_section_from_static_mesh

X.get_section_from_static_mesh(mesh, lod_index, section_index) -> (vertices=Array[Vector], triangles=Array[int32], normals=Array[Vector], u_vs=Array[Vector2D], tangents=Array[ProcMeshTangent])
Grab geometry data from a StaticMesh asset.

Args:
    mesh (StaticMesh): 
    lod_index (int32): 
    section_index (int32): 

Returns:
    tuple: 

    vertices (Array[Vector]): 

    triangles (Array[int32]): 

    normals (Array[Vector]): 

    u_vs (Array[Vector2D]): 

    tangents (Array[ProcMeshTangent]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### slice_procedural_mesh

X.slice_procedural_mesh(proc_mesh, plane_position, plane_normal, create_other_half, cap_option, cap_material) -> ProceduralMeshComponent
Slice the ProceduralMeshComponent (including simple convex collision) using a plane. Optionally create 'cap' geometry.

Args:
    proc_mesh (ProceduralMeshComponent): ProceduralMeshComponent to slice
    plane_position (Vector): Point on the plane to use for slicing, in world space
    plane_normal (Vector): Normal of plane used for slicing. Geometry on the positive side of the plane will be kept.
    create_other_half (bool): If true, an additional ProceduralMeshComponent (OutOtherHalfProcMesh) will be created using the other half of the sliced geometry
    cap_option (ProcMeshSliceCapOption): If and how to create 'cap' geometry on the slicing plane
    cap_material (MaterialInterface): If creating a new section for the cap, assign this material to that section

Returns:
    ProceduralMeshComponent: 

    out_other_half_proc_mesh (ProceduralMeshComponent): If bCreateOtherHalf is set, this is the new component created. Its owner will be the same as the supplied InProcMesh.


---

## SkeletalMeshUtilitiesLibrary

deprecated: 'SkeletalMeshUtilitiesLibrary' was renamed to 'EditorSkeletalMeshLibrary'.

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

## StaticMeshUtilitiesLibrary

deprecated: 'StaticMeshUtilitiesLibrary' was renamed to 'EditorStaticMeshLibrary'.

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
