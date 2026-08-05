# Asset & Content Browser

## AnimationAssetExtensions

Animation Asset Extensions

**C++ Source:**

- **Module**: Engine
- **File**: AnimationAssetExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_skeleton

X.get_skeleton(asset) -> Skeleton


Args:
    asset (AnimationAsset): Animation Asset to retrieve the Skeleton for

Returns:
    Skeleton: The target USkeleton for the provided UAnimationAsset

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AssetRegistryHelpers

Asset Registry Helpers

**C++ Source:**

- **Module**: AssetRegistry
- **File**: AssetRegistryHelpers.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_asset_data

X.create_asset_data(asset, allow_blueprint_class=False) -> AssetData
Creates asset data from a UObject.

Args:
    asset (Object): The asset to create asset data for
    allow_blueprint_class (bool): By default trying to create asset data for a blueprint class will create one for the UBlueprint instead

Returns:
    AssetData:

#### find_asset_native_class

X.find_asset_native_class(asset_data) -> type(Class)
Returns the first native class of the asset type that can be found.  Normally this is just the FAssetData::GetClass(),
however if the class is a blueprint generated class it may not be loaded.  In which case GetAncestorClassNames will
be used to find the first native super class.  This can be slow if temporary caching mode is not on.

Args:
    asset_data (AssetData): 

Returns:
    type(Class):

#### get_asset

X.get_asset(asset_data) -> Object
Returns the asset UObject if it is loaded or loads the asset if it is unloaded then returns the result

Args:
    asset_data (AssetData): 

Returns:
    Object:

#### get_asset_registry

X.get_asset_registry() -> AssetRegistry
Get Asset Registry

Returns:
    AssetRegistry:

#### get_blueprint_assets

X.get_blueprint_assets(filter) -> Array[AssetData]
Gets asset data for all blueprint assets that match the filter. ClassPaths in the filter specify the blueprint's parent class.

Args:
    filter (ARFilter): 

Returns:
    Array[AssetData]: 

    out_asset_data (Array[AssetData]):

#### get_export_text_name

X.get_export_text_name(asset_data) -> str
Returns the name for the asset in the form: Class'ObjectPath'

Args:
    asset_data (AssetData): 

Returns:
    str:

#### get_tag_value

X.get_tag_value(asset_data, tag_name) -> str or None
Gets the value associated with the given tag as a string

Args:
    asset_data (AssetData): 
    tag_name (Name): 

Returns:
    str or None: 

    out_tag_value (str):

#### is_asset_loaded

X.is_asset_loaded(asset_data) -> bool
Returns true if the asset is loaded

Args:
    asset_data (AssetData): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_redirector

X.is_redirector(asset_data) -> bool
Returns true if the this asset is a redirector.

Args:
    asset_data (AssetData): 

Returns:
    bool:

#### is_u_asset

X.is_u_asset(asset_data) -> bool
Returns true if this is the primary asset in a package, true for maps and assets but false for secondary objects like class redirectors

Args:
    asset_data (AssetData): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_filter_tags_and_values

X.set_filter_tags_and_values(filter, tags_and_values) -> ARFilter
Populates the FARFilters tags and values map with the passed in tags and values

Args:
    filter (ARFilter): 
    tags_and_values (Array[TagAndValue]): 

Returns:
    ARFilter:

#### to_soft_object_path

X.to_soft_object_path(asset_data) -> SoftObjectPath
Convert to a SoftObjectPath for loading

Args:
    asset_data (AssetData): 

Returns:
    SoftObjectPath:


---

## AssetTagsSubsystem

Asset Tags Subsystem

**C++ Source:**

- **Plugin**: AssetTags
- **Module**: AssetTags
- **File**: AssetTagsSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_asset_data_to_collection

x.add_asset_data_to_collection(name, asset_data) -> bool
Add the given asset to the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_data (AssetData): Asset to add.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### add_asset_datas_to_collection

x.add_asset_datas_to_collection(name, asset_datas) -> bool
Add the given assets to the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_datas (Array[AssetData]): Assets to add.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### add_asset_ptr_to_collection

x.add_asset_ptr_to_collection(name, asset_ptr) -> bool
Add the given asset to the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_ptr (Object): Asset to add.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### add_asset_ptrs_to_collection

x.add_asset_ptrs_to_collection(name, asset_ptrs) -> bool
Add the given assets to the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_ptrs (Array[Object]): Assets to add.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### add_asset_to_collection

x.add_asset_to_collection(name, asset_path_name) -> bool
Add Asset to Collection

Args:
    name (Name): 
    asset_path_name (Name): 

Returns:
    bool:

#### add_assets_to_collection

x.add_assets_to_collection(name, asset_path_names) -> bool
Add Assets to Collection

Args:
    name (Name): 
    asset_path_names (Array[Name]): 

Returns:
    bool:

#### collection_exists

x.collection_exists(name) -> bool
Check whether the given collection exists.

Args:
    name (Name): Name of the collection to test.

Returns:
    bool: True if the collection exists, false otherwise.

#### create_collection

x.create_collection(name, share_type) -> bool
Create a new collection with the given name and share type.

Args:
    name (Name): Name to give to the collection.
    share_type (CollectionShareType): Whether the collection should be local, private, or shared?

Returns:
    bool: True if the collection was created, false otherwise (see the output log for details on error).

#### destroy_collection

x.destroy_collection(name) -> bool
Destroy the given collection.

Args:
    name (Name): Name of the collection to destroy.

Returns:
    bool: True if the collection was destroyed, false otherwise (see the output log for details on error).

#### empty_collection

x.empty_collection(name) -> bool
Remove all assets from the given collection.

Args:
    name (Name): Name of the collection to modify.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### get_assets_in_collection

x.get_assets_in_collection(name) -> Array[AssetData]
Get the assets in the given collection.

Args:
    name (Name): Name of the collection to test.

Returns:
    Array[AssetData]: Assets in the given collection.

#### get_collections

x.get_collections() -> Array[Name]
Get the names of all available collections.

Returns:
    Array[Name]: Names of all available collections.

#### get_collections_containing_asset

x.get_collections_containing_asset(asset_path_name) -> Array[Name]
Get Collections Containing Asset

Args:
    asset_path_name (Name): 

Returns:
    Array[Name]:

#### get_collections_containing_asset_data

x.get_collections_containing_asset_data(asset_data) -> Array[Name]
Get the names of the collections that contain the given asset.

Args:
    asset_data (AssetData): Asset to test.

Returns:
    Array[Name]: Names of the collections that contain the asset.

#### get_collections_containing_asset_ptr

x.get_collections_containing_asset_ptr(asset_ptr) -> Array[Name]
Get the names of the collections that contain the given asset.

Args:
    asset_ptr (Object): Asset to test.

Returns:
    Array[Name]: Names of the collections that contain the asset.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### k2_add_asset_to_collection

x.k2_add_asset_to_collection(name, asset_path) -> bool
Add the given asset to the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_path (SoftObjectPath): 

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### k2_add_assets_to_collection

x.k2_add_assets_to_collection(name, asset_paths) -> bool
Add the given assets to the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_paths (Array[SoftObjectPath]): 

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### k2_get_collections_containing_asset

x.k2_get_collections_containing_asset(asset_path) -> Array[Name]
Get the names of the collections that contain the given asset.

Args:
    asset_path (SoftObjectPath): 

Returns:
    Array[Name]: Names of the collections that contain the asset.

#### k2_remove_asset_from_collection

x.k2_remove_asset_from_collection(name, asset_path) -> bool
Remove the given asset from the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_path (SoftObjectPath): Asset to remove (its path, eg) /Game/MyFolder/MyAsset.MyAsset).

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### k2_remove_assets_from_collection

x.k2_remove_assets_from_collection(name, asset_paths) -> bool
Remove the given assets from the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_paths (Array[SoftObjectPath]): 

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### remove_asset_data_from_collection

x.remove_asset_data_from_collection(name, asset_data) -> bool
Remove the given asset from the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_data (AssetData): Asset to remove.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### remove_asset_datas_from_collection

x.remove_asset_datas_from_collection(name, asset_datas) -> bool
Remove the given assets from the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_datas (Array[AssetData]): Assets to remove.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### remove_asset_from_collection

x.remove_asset_from_collection(name, asset_path_name) -> bool
Remove Asset from Collection

Args:
    name (Name): 
    asset_path_name (Name): 

Returns:
    bool:

#### remove_asset_ptr_from_collection

x.remove_asset_ptr_from_collection(name, asset_ptr) -> bool
Remove the given asset from the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_ptr (Object): Asset to remove.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### remove_asset_ptrs_from_collection

x.remove_asset_ptrs_from_collection(name, asset_ptrs) -> bool
Remove the given assets from the given collection.

Args:
    name (Name): Name of the collection to modify.
    asset_ptrs (Array[Object]): Assets to remove.

Returns:
    bool: True if the collection was modified, false otherwise (see the output log for details on error).

#### remove_assets_from_collection

x.remove_assets_from_collection(name, asset_path_names) -> bool
Remove Assets from Collection

Args:
    name (Name): 
    asset_path_names (Array[Name]): 

Returns:
    bool:

#### rename_collection

x.rename_collection(name, new_name) -> bool
Rename the given collection.

Args:
    name (Name): Name of the collection to rename.
    new_name (Name): Name to give to the collection.

Returns:
    bool: True if the collection was renamed, false otherwise (see the output log for details on error).

#### reparent_collection

x.reparent_collection(name, new_parent_name) -> bool
Re-parent the given collection.

Args:
    name (Name): Name of the collection to re-parent.
    new_parent_name (Name): Name of the new parent collection, or None to have the collection become a root collection.

Returns:
    bool: True if the collection was renamed, false otherwise (see the output log for details on error).

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AssetTools

Asset Tools

**C++ Source:**

- **Module**: AssetTools
- **File**: IAssetTools.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### begin_advanced_copy_packages

x.begin_advanced_copy_packages(input_names_to_copy, target_path, on_copy_complete) -> None
Begin Advanced Copy Packages

Args:
    input_names_to_copy (Array[Name]): 
    target_path (str): 
    on_copy_complete (AdvancedCopyCompletedEvent):

#### create_asset

x.create_asset(asset_name, package_path, asset_class, factory, calling_context="None") -> Object
Creates an asset with the specified name, path, and factory

Args:
    asset_name (str): the name of the new asset
    package_path (str): the package that will contain the new asset
    asset_class (type(Class)): the class of the new asset
    factory (Factory): the factory that will build the new asset
    calling_context (Name): optional name of the module or method calling CreateAsset() - this is passed to the factory

Returns:
    Object: the new asset or NULL if it fails

#### create_asset_with_dialog

x.create_asset_with_dialog(asset_name, package_path, asset_class, factory, calling_context="None", call_configure_properties=True) -> Object
Opens an asset picker dialog and creates an asset with the specified name and path

Args:
    asset_name (str): 
    package_path (str): 
    asset_class (type(Class)): 
    factory (Factory): 
    calling_context (Name): 
    call_configure_properties (bool): 

Returns:
    Object:

#### create_unique_asset_name

x.create_unique_asset_name(base_package_name, suffix) -> (out_package_name=str, out_asset_name=str)
Creates a unique package and asset name taking the form InBasePackageName+InSuffix

Args:
    base_package_name (str): 
    suffix (str): 

Returns:
    tuple: 

    out_package_name (str): 

    out_asset_name (str):

#### diff_against_depot

x.diff_against_depot(object, package_path, package_name) -> None
Try to diff the local version of an asset against the latest one from the depot

Args:
    object (Object): The object we want to compare against the depot
    package_path (str): The fullpath to the package
    package_name (str): The name of the package

#### diff_assets

x.diff_assets(old_asset, new_asset, old_revision, new_revision) -> None
Try and diff two assets using class-specific tool. Will do nothing if either asset is NULL, or they are not the same class.

Args:
    old_asset (Object): 
    new_asset (Object): 
    old_revision (RevisionInfo): 
    new_revision (RevisionInfo):

#### duplicate_asset

x.duplicate_asset(asset_name, package_path, original_object) -> Object
Creates an asset with the specified name and path. Uses OriginalObject as the duplication source.

Args:
    asset_name (str): 
    package_path (str): 
    original_object (Object): 

Returns:
    Object:

#### duplicate_asset_with_dialog

x.duplicate_asset_with_dialog(asset_name, package_path, original_object) -> Object
Opens an asset picker dialog and creates an asset with the specified name and path. Uses OriginalObject as the duplication source.

Args:
    asset_name (str): 
    package_path (str): 
    original_object (Object): 

Returns:
    Object:

#### duplicate_asset_with_dialog_and_title

x.duplicate_asset_with_dialog_and_title(asset_name, package_path, original_object, dialog_title) -> Object
Opens an asset picker dialog and creates an asset with the specified name and path.
Uses OriginalObject as the duplication source.
Uses DialogTitle as the dialog's title.

Args:
    asset_name (str): 
    package_path (str): 
    original_object (Object): 
    dialog_title (Text): 

Returns:
    Object:

#### export_assets

x.export_assets(assets_to_export, export_path) -> None
Exports the specified objects to file.

Args:
    assets_to_export (Array[str]): List of full asset names (e.g /Game/Path/Asset) to export
    export_path (str): The directory path to export to.

#### export_assets_with_dialog

x.export_assets_with_dialog(assets_to_export, prompt_for_individual_filenames) -> None
Exports the specified objects to file. First prompting the user to pick an export directory and optionally prompting the user to pick a unique directory per file

Args:
    assets_to_export (Array[str]): List of assets to export
    prompt_for_individual_filenames (bool):

#### find_soft_references_to_object

x.find_soft_references_to_object(target_object) -> Array[Object]
Returns list of objects that soft reference the given soft object path. This will load assets into memory to verify

Args:
    target_object (SoftObjectPath): 

Returns:
    Array[Object]: 

    referencing_objects (Array[Object]):

#### import_asset_tasks

x.import_asset_tasks(import_tasks) -> None
Imports assets using tasks specified.

Args:
    import_tasks (Array[AssetImportTask]): Tasks that specify how to import each file

#### import_assets_automated

x.import_assets_automated(import_data) -> Array[Object]
Imports assets using data specified completely up front.  Does not ever ask any questions of the user or show any modal error messages

Args:
    import_data (AutomatedAssetImportData): 

Returns:
    Array[Object]: list of successfully imported assets

#### import_assets_with_dialog

x.import_assets_with_dialog(destination_path) -> Array[Object]
Opens a file open dialog to choose files to import to the destination path.

Args:
    destination_path (str): Path to import files to

Returns:
    Array[Object]: list of successfully imported assets

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### migrate_packages

x.migrate_packages(package_names_to_migrate, destination_path, options=[AssetMigrationConflict.SKIP, ""]) -> None
Migrate packages and dependencies to another folder

Args:
    package_names_to_migrate (Array[Name]): 
    destination_path (str): 
    options (MigrationOptions):

#### open_editor_for_assets

x.open_editor_for_assets(assets) -> None
Opens editor for assets
deprecated: Please use UAssetEditorSubsystem::OpenEditorForAssets instead.

Args:
    assets (Array[Object]):

#### rename_assets

x.rename_assets(assets_and_names) -> bool
Renames assets using the specified names.

Args:
    assets_and_names (Array[AssetRenameData]): 

Returns:
    bool:

#### rename_assets_with_dialog

x.rename_assets_with_dialog(assets_and_names, auto_checkout=False) -> AssetRenameResult
Renames assets using the specified names.

Args:
    assets_and_names (Array[AssetRenameData]): 
    auto_checkout (bool): 

Returns:
    AssetRenameResult:

#### rename_referencing_soft_object_paths

x.rename_referencing_soft_object_paths(packages_to_check, asset_redirector_map) -> None
Function that renames all FSoftObjectPath object with the old asset path to the new one.

Args:
    packages_to_check (Array[Package]): Packages to check for referencing FSoftObjectPath.
    asset_redirector_map (Map[SoftObjectPath, SoftObjectPath]): Map from old asset path to new asset path

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AssetToolsHelpers

Asset Tools Helpers

**C++ Source:**

- **Module**: AssetTools
- **File**: IAssetTools.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_asset_tools

X.get_asset_tools() -> AssetTools
Get Asset Tools

Returns:
    AssetTools:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ContentBrowserDataSubsystem

Subsystem that provides access to Content Browser data.
This type deals with the composition of multiple data sources, which provide information about the folders and files available in the Content Browser.

**C++ Source:**

- **Module**: ContentBrowserData
- **File**: ContentBrowserDataSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### activate_all_data_sources

x.activate_all_data_sources() -> None
Activate all available data sources.

#### activate_data_source

x.activate_data_source(name) -> bool
Attempt to activate the named data source.

Args:
    name (Name): 

Returns:
    bool: True if the data source was available and not already active, false otherwise.

#### deactivate_all_data_sources

x.deactivate_all_data_sources() -> None
Deactivate all active data sources.

#### deactivate_data_source

x.deactivate_data_source(name) -> bool
Attempt to deactivate the named data source.

Args:
    name (Name): 

Returns:
    bool: True if the data source was available and active, false otherwise.

#### get_active_data_sources

x.get_active_data_sources() -> Array[Name]
Get the list of current active data sources.

Returns:
    Array[Name]:

#### get_available_data_sources

x.get_available_data_sources() -> Array[Name]
Get the list of current available data sources.

Returns:
    Array[Name]:

#### get_item_at_path

x.get_item_at_path(path, item_type_filter) -> ContentBrowserItem
Get the first item (folder and/or file) that exists at the given virtual path.

Args:
    path (Name): 
    item_type_filter (ContentBrowserItemTypeFilter): 

Returns:
    ContentBrowserItem:

#### get_items_at_path

x.get_items_at_path(path, item_type_filter) -> Array[ContentBrowserItem]
Get the items (folders and/or files) that exist at the given virtual path.
note: Multiple items may have the same virtual path if they are different types, or come from different data sources.

Args:
    path (Name): 
    item_type_filter (ContentBrowserItemTypeFilter): 

Returns:
    Array[ContentBrowserItem]:

#### get_items_under_path

x.get_items_under_path(path, filter) -> Array[ContentBrowserItem]
Get the items (folders and/or files) that exist under the given virtual path.

Args:
    path (Name): 
    filter (ContentBrowserDataFilter): 

Returns:
    Array[ContentBrowserItem]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ContentBrowserItemLibrary

TODO: Script API exposure

**C++ Source:**

- **Module**: ContentBrowserData
- **File**: ContentBrowserItem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_display_name

X.get_display_name(item) -> Text
Get Display Name

Args:
    item (ContentBrowserItem): 

Returns:
    Text:

#### get_virtual_path

X.get_virtual_path(item) -> Name
Get Virtual Path

Args:
    item (ContentBrowserItem): 

Returns:
    Name:

#### is_file

X.is_file(item) -> bool
Is File

Args:
    item (ContentBrowserItem): 

Returns:
    bool:

#### is_folder

X.is_folder(item) -> bool
Is Folder

Args:
    item (ContentBrowserItem): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ContentBrowserItemPathExtensions

Content Browser Item Path Extensions

**C++ Source:**

- **Module**: ContentBrowserData
- **File**: ContentBrowserItemPath.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_internal_path

X.get_internal_path(item_path) -> Name
Returns internal path if there is one (eg,. "/PluginA/MyFile").

Args:
    item_path (ContentBrowserItemPath): 

Returns:
    Name:

#### get_virtual_path

X.get_virtual_path(item_path) -> Name
Returns virtual path as FName (eg, "/All/Plugins/PluginA/MyFile").

Args:
    item_path (ContentBrowserItemPath): 

Returns:
    Name:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_path

X.set_path(item_path, path, path_type) -> ContentBrowserItemPath
Set the path being stored

Args:
    item_path (ContentBrowserItemPath): 
    path (Name): 
    path_type (ContentBrowserPathType): 

Returns:
    ContentBrowserItemPath: 

    item_path (ContentBrowserItemPath):


---

## MetaSoundAssetSubsystem

The subsystem in charge of the MetaSound asset registry

**C++ Source:**

- **Plugin**: Metasound
- **Module**: MetasoundEngine
- **File**: MetasoundAssetSubsystem.h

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

#### register_asset_classes_in_directories

x.register_asset_classes_in_directories(directories) -> None
Register Asset Classes in Directories

Args:
    directories (Array[MetaSoundAssetDirectory]):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### unregister_asset_classes_in_directories

x.unregister_asset_classes_in_directories(directories) -> None
Unregister Asset Classes in Directories

Args:
    directories (Array[MetaSoundAssetDirectory]):


---
