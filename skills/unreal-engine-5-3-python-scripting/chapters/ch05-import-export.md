# Import & Export

## DatasmithContentLibrary

Datasmith Content Blueprint Library

**C++ Source:**

- **Plugin**: DatasmithContent
- **Module**: DatasmithContent
- **File**: DatasmithContentBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_all_datasmith_user_data

X.get_all_datasmith_user_data(object_class) -> Array[DatasmithUserData]
Find all Datasmith User Data of loaded objects of the given type.
This is a slow operation, so editor only.

Args:
    object_class (type(Class)): Class of the object on which to filter, if specificed; otherwise there's no filtering

Returns:
    Array[DatasmithUserData]: 

    out_user_data (Array[DatasmithUserData]): Output array of Datasmith User Data.

#### get_all_objects_and_values_for_key

X.get_all_objects_and_values_for_key(key, object_class) -> (out_objects=Array[Object], out_values=Array[str])
Find all loaded objects of the given type that have a Datasmith User Data that contains the given key and their associated values.
This is a slow operation, so editor only.

Args:
    key (Name): The key to find in the Datasmith User Data.
    object_class (type(Class)): Class of the object on which to filter, if specificed; otherwise there's no filtering

Returns:
    tuple: 

    out_objects (Array[Object]): Output array of objects for which the Datasmith User Data match the given key.

    out_values (Array[str]): Output array of values associated with each object in OutObjects.

#### get_datasmith_user_data

X.get_datasmith_user_data(object) -> DatasmithUserData
Get the Datasmith User Data of a given object

Args:
    object (Object): The Object from which to retrieve the Datasmith User Data.

Returns:
    DatasmithUserData: The Datasmith User Data if it exists; nullptr, otherwise

#### get_datasmith_user_data_keys_and_values_for_value

X.get_datasmith_user_data_keys_and_values_for_value(object, string_to_match) -> (out_keys=Array[Name], out_values=Array[str])
Get the keys and values for which the associated value contains the string to match for the Datasmith User Data of the given object.

Args:
    object (Object): The Object from which to retrieve the Datasmith User Data.
    string_to_match (str): The string to match in the values.

Returns:
    tuple: 

    out_keys (Array[Name]): Output array of keys for which the associated values contain the string to match.

    out_values (Array[str]): Output array of values associated to the keys.

#### get_datasmith_user_data_value_for_key

X.get_datasmith_user_data_value_for_key(object, key, partial_match_key=False) -> str
Get the value of the given key for the Datasmith User Data of the given object.

Args:
    object (Object): The Object from which to retrieve the Datasmith User Data.
    key (Name): The key to find in the Datasmith User Data.
    partial_match_key (bool): 

Returns:
    str: The string value associated with the given key

#### get_datasmith_user_data_values_for_key

X.get_datasmith_user_data_values_for_key(object, key, partial_match_key=False) -> Array[str]
Get the values of the given key for the Datasmith User Data of the given object.

Args:
    object (Object): The Object from which to retrieve the Datasmith User Data.
    key (Name): The key to find in the Datasmith User Data.
    partial_match_key (bool): If true, check for contains, rather than exact match.

Returns:
    Array[str]: The string value associated with the given key

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## DatasmithScene

Datasmith Scene

**C++ Source:**

- **Plugin**: DatasmithContent
- **Module**: DatasmithContent
- **File**: DatasmithScene.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``asset_import_data`` (DatasmithSceneImportData):  [Read-Write] Importing data and options used for this Datasmith scene
- ``clothes`` (Map[Name, Object]):  [Read-Only] Map of all the cloth related to this Datasmith Scene
- ``level_sequences`` (Map[Name, LevelSequence]):  [Read-Only] Map of all the level sequences related to this Datasmith Scene
- ``level_variant_sets`` (Map[Name, LevelVariantSets]):  [Read-Only] Map of all the level variant sets related to this Datasmith Scene
- ``material_functions`` (Map[Name, MaterialFunction]):  [Read-Only] Map of all the material functions related to this Datasmith Scene
- ``materials`` (Map[Name, MaterialInterface]):  [Read-Only] Map of all the materials related to this Datasmith Scene
- ``static_meshes`` (Map[Name, StaticMesh]):  [Read-Only] Map of all the static meshes related to this Datasmith Scene
- ``textures`` (Map[Name, Texture]):  [Read-Only] Map of all the textures related to this Datasmith Scene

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

## GLTFAnimSequenceExporter

GLTFAnim Sequence Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFAnimSequenceExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFExporter

GLTFExporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFLevelExporter

GLTFLevel Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFLevelExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFLevelSequenceExporter

GLTFLevel Sequence Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFLevelSequenceExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFLevelVariantSetsExporter

GLTFLevel Variant Sets Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFLevelVariantSetsExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFMaterialExporter

GLTFMaterial Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFMaterialExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFSkeletalMeshExporter

GLTFSkeletal Mesh Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFSkeletalMeshExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## GLTFStaticMeshExporter

GLTFStatic Mesh Exporter

**C++ Source:**

- **Plugin**: GLTFExporter
- **Module**: GLTFExporter
- **File**: GLTFStaticMeshExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### export_to_gltf

X.export_to_gltf(object, file_path, options, selected_actors) -> GLTFExportMessages or None
Export the specified object to a glTF file (.gltf or .glb)

Args:
    object (Object): The object to export (supported types are UMaterialInterface, UStaticMesh, USkeletalMesh, UWorld, UAnimSequence, ULevelSequence, ULevelVariantSets). Will default to the currently active world if null.
    file_path (str): The filename on disk to save as. Associated textures and binary files will be saved in the same folder, unless file extension is .glb - which results in a self-contained binary file.
    options (GLTFExportOptions): The various options to use during export. Will default to the project's user-specific editor settings if null.
    selected_actors (Set[Actor]): The set of actors to export, only applicable if the object to export is a UWorld. An empty set results in the export of all actors.

Returns:
    GLTFExportMessages or None: true if the object was successfully exported

    out_messages (GLTFExportMessages): The resulting log messages from the export.

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---

## ImportSubsystem

UImportSubsystem
Subsystem for importing assets in the editor,
Contains utility functions and callbacks for hooking into importing.

**C++ Source:**

- **Module**: UnrealEd
- **File**: ImportSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_asset_post_import`` (OnAssetPostImport_Dyn):  [Read-Write]
- ``on_asset_post_lod_import`` (OnAssetPostLODImport_Dyn):  [Read-Write]
- ``on_asset_pre_import`` (OnAssetPreImport_Dyn):  [Read-Write]
- ``on_asset_reimport`` (OnAssetReimport_Dyn):  [Read-Write]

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

#### on_asset_post_import

(OnAssetPostImport_Dyn):  [Read-Write]

#### on_asset_post_lod_import

(OnAssetPostLODImport_Dyn):  [Read-Write]

#### on_asset_pre_import

(OnAssetPreImport_Dyn):  [Read-Write]

#### on_asset_reimport

(OnAssetReimport_Dyn):  [Read-Write]

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## VectorFieldExporter

Vector Field Exporter

**C++ Source:**

- **Module**: UnrealEd
- **File**: VectorFieldExporter.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``export_task`` (AssetExportTask):  [Read-Write]
- ``format_description`` (Array[str]):  [Read-Write] Descriptiong of the export format
- ``format_extension`` (Array[str]):  [Read-Write] File extension to use for this exporter
- ``supported_class`` (type(Class)):  [Read-Write] Supported class of this exporter
- ``text`` (bool):  [Read-Write] If true, this will export the data as text

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_task

(AssetExportTask):  [Read-Write]

#### format_description

(Array[str]):  [Read-Write] Descriptiong of the export format

#### format_extension

(Array[str]):  [Read-Write] File extension to use for this exporter

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### run_asset_export_task

X.run_asset_export_task(task) -> bool
Export the given object to file.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if the the object was successfully exported

#### run_asset_export_tasks

X.run_asset_export_tasks(export_tasks) -> bool
Export the given objects to files.  Child classes do not override this, but they do provide an Export() function
to do the resource-specific export work.

Args:
    export_tasks (Array[AssetExportTask]): The array of tasks to export.

Returns:
    bool: true if all tasks ran without error

#### script_run_asset_export_task

x.script_run_asset_export_task(task) -> bool
Export the given object to file.  Overridden by script based exporters.

Args:
    task (AssetExportTask): The task to export.

Returns:
    bool: true if overridden by script exporter.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### supported_class

(type(Class)):  [Read-Write] Supported class of this exporter

#### text

(bool):  [Read-Write] If true, this will export the data as text


---
