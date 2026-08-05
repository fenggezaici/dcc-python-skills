# Miscellaneous

## BuiltInDynamicBindingResolverLibrary

Default dynamic binding resolver library, with several basic resolver functions.

**C++ Source:**

- **Module**: MovieScene
- **File**: MovieSceneDynamicBinding.h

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

#### resolve_to_player_pawn

X.resolve_to_player_pawn(world_context_object, player_controller_index=0) -> MovieSceneDynamicBindingResolveResult
Resolve the bound object to the player's pawn

Args:
    world_context_object (Object): 
    player_controller_index (int32): 

Returns:
    MovieSceneDynamicBindingResolveResult:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## EngineElementsLibrary

Engine Elements Library

**C++ Source:**

- **Module**: Engine
- **File**: EngineElementsLibrary.h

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

#### k2_acquire_editor_actor_element_handle

X.k2_acquire_editor_actor_element_handle(actor, allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Actor Element Handle

Args:
    actor (Actor): 
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### k2_acquire_editor_component_element_handle

X.k2_acquire_editor_component_element_handle(component, allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Component Element Handle

Args:
    component (ActorComponent): 
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### k2_acquire_editor_object_element_handle

X.k2_acquire_editor_object_element_handle(object, allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    object (Object): 
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### k2_acquire_editor_sm_instance_element_handle

X.k2_acquire_editor_sm_instance_element_handle(ism_component, instance_index, allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor SMInstance Element Handle

Args:
    ism_component (InstancedStaticMeshComponent): 
    instance_index (int32): 
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## GooglePADFunctionLibrary

Google PADFunction Library

**C++ Source:**

- **Plugin**: GooglePAD
- **Module**: GooglePAD
- **File**: GooglePADFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### cancel_download

X.cancel_download(asset_packs) -> GooglePADErrorCode
Cancel download of a set of asset packs

Args:
    asset_packs (Array[str]): 

Returns:
    GooglePADErrorCode:

#### get_asset_pack_location

X.get_asset_pack_location(name) -> (GooglePADErrorCode, location=int32)
Get location handle of requested asset pack (release when done)

Args:
    name (str): 

Returns:
    int32: 

    location (int32):

#### get_assets_path

X.get_assets_path(location) -> str
Get asset path from from location

Args:
    location (int32): 

Returns:
    str:

#### get_bytes_downloaded

X.get_bytes_downloaded(state) -> int32
Get the number of bytes downloaded from a download state

Args:
    state (int32): 

Returns:
    int32:

#### get_download_state

X.get_download_state(name) -> (GooglePADErrorCode, state=int32)
Get download state handle of an asset pack (release when done)

Args:
    name (str): 

Returns:
    int32: 

    state (int32):

#### get_download_status

X.get_download_status(state) -> GooglePADDownloadStatus
Get download status from a download state

Args:
    state (int32): 

Returns:
    GooglePADDownloadStatus:

#### get_show_cellular_data_confirmation_status

X.get_show_cellular_data_confirmation_status() -> (GooglePADErrorCode, status=GooglePADCellularDataConfirmStatus)
Get status of cellular confirmation dialog

Returns:
    GooglePADCellularDataConfirmStatus: 

    status (GooglePADCellularDataConfirmStatus):

#### get_storage_method

X.get_storage_method(location) -> GooglePADStorageMethod
Get storage method from location

Args:
    location (int32): 

Returns:
    GooglePADStorageMethod:

#### get_total_bytes_to_download

X.get_total_bytes_to_download(state) -> int32
Get the total number of bytes to download from a download state

Args:
    state (int32): 

Returns:
    int32:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### release_asset_pack_location

X.release_asset_pack_location(location) -> None
Release location resources

Args:
    location (int32):

#### release_download_state

X.release_download_state(state) -> None
Release download state resources

Args:
    state (int32):

#### request_download

X.request_download(asset_packs) -> GooglePADErrorCode
Request download of a set of asset packs

Args:
    asset_packs (Array[str]): 

Returns:
    GooglePADErrorCode:

#### request_info

X.request_info(asset_packs) -> GooglePADErrorCode
Request information about a set of asset packs

Args:
    asset_packs (Array[str]): 

Returns:
    GooglePADErrorCode:

#### request_removal

X.request_removal(name) -> GooglePADErrorCode
Request removal of an asset pack

Args:
    name (str): 

Returns:
    GooglePADErrorCode:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### show_cellular_data_confirmation

X.show_cellular_data_confirmation() -> GooglePADErrorCode
Show confirmation dialog requesting data download over cellular network

Returns:
    GooglePADErrorCode:


---

## MobilePatchingLibrary

Mobile Patching Library

**C++ Source:**

- **Plugin**: MobilePatchingUtils
- **Module**: MobilePatchingUtils
- **File**: MobilePatchingLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_active_device_profile_name

X.get_active_device_profile_name() -> str
Get the name of currently selected device profile name

Returns:
    str:

#### get_installed_content

X.get_installed_content(install_directory) -> MobileInstalledContent
Get the installed content. Will return non-null object if there is an installed content at specified directory
User can choose to mount installed content into the game

Args:
    install_directory (str): 

Returns:
    MobileInstalledContent:

#### get_supported_platform_names

X.get_supported_platform_names() -> Array[str]
Get the list of supported platform names on this device. Example: Android_ETC2, Android_ASTC

Returns:
    Array[str]:

#### has_active_wi_fi_connection

X.has_active_wi_fi_connection() -> bool
Whether WiFi connection is currently available

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### request_content

X.request_content(remote_manifest_url, cloud_url, install_directory, on_succeeded, on_failed) -> None
Attempt to download manifest file using specified manifest URL.
On success it will return an object that represents remote content. This object can be queried for additional information, like total content size, download size, etc.
User can choose to download and install remote content.

Args:
    remote_manifest_url (str): : URL from where manifest file can be downloaded. (http://my-server.com/awesomecontent.manifest)
    cloud_url (str): :  URL from where content chunk data can be downloaded. (http://my-server.com/awesomecontent/clouddir)
    install_directory (str): 
    on_succeeded (OnRequestContentSucceeded): 
    on_failed (OnRequestContentFailed):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PyTestObjectLibrary

Function library containing methods that should be hoisted onto the test object in Python.

**C++ Source:**

- **Plugin**: PythonScriptPlugin
- **Module**: PythonScriptPlugin
- **File**: PyTest.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_bool_set

X.is_bool_set(obj) -> bool
Is Bool Set

Args:
    obj (PyTestObject): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PyTestStructLibrary

Function library containing methods that should be hoisted onto the test struct in Python.

**C++ Source:**

- **Plugin**: PythonScriptPlugin
- **Module**: PythonScriptPlugin
- **File**: PyTest.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_float

X.add_float(struct, value) -> PyTestStruct
Add Float

Args:
    struct (PyTestStruct): 
    value (float): 

Returns:
    PyTestStruct:

#### add_int

X.add_int(struct, value) -> PyTestStruct
Add Int

Args:
    struct (PyTestStruct): 
    value (int32): 

Returns:
    PyTestStruct:

#### add_str

X.add_str(struct, value) -> PyTestStruct
Add Str

Args:
    struct (PyTestStruct): 
    value (str): 

Returns:
    PyTestStruct:

#### clear_bool_mutable

X.clear_bool_mutable(struct) -> None
Clear Bool Mutable

Args:
    struct (PyTestStruct):

#### clear_bool_mutable_via_ref

X.clear_bool_mutable_via_ref(struct) -> PyTestStruct
Clear Bool Mutable Via Ref

Args:
    struct (PyTestStruct): 

Returns:
    PyTestStruct: 

    struct (PyTestStruct):

#### is_bool_set

X.is_bool_set(struct) -> bool
Is Bool Set

Args:
    struct (PyTestStruct): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### legacy_is_bool_set

X.legacy_is_bool_set(struct) -> bool
Legacy Is Bool Set
deprecated: LegacyIsBoolSet is deprecated. Please use IsBoolSet instead.

Args:
    struct (PyTestStruct): 

Returns:
    bool:

#### set_bool_mutable

X.set_bool_mutable(struct) -> None
Set Bool Mutable

Args:
    struct (PyTestStruct):

#### set_bool_mutable_via_ref

X.set_bool_mutable_via_ref(struct) -> PyTestStruct
Set Bool Mutable Via Ref

Args:
    struct (PyTestStruct): 

Returns:
    PyTestStruct: 

    struct (PyTestStruct):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PythonScriptLibrary

Python Script Library

**C++ Source:**

- **Plugin**: PythonScriptPlugin
- **Module**: PythonScriptPlugin
- **File**: PythonScriptLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### execute_python_command

X.execute_python_command(python_command) -> bool
Execute the given Python command.

Args:
    python_command (str): The command to run. This may be literal Python code, or a file (with optional arguments) that you want to run.

Returns:
    bool: true if the command ran successfully, false if there were errors (the output log will show the errors).

#### execute_python_command_ex

X.execute_python_command_ex(python_command, execution_mode=PythonCommandExecutionMode.EXECUTE_FILE, file_execution_scope=PythonFileExecutionScope.PRIVATE) -> (command_result=str, log_output=Array[PythonLogOutputEntry]) or None
Execute the given Python command.

Args:
    python_command (str): The command to run. This may be literal Python code, or a file (with optional arguments) that you want to run.
    execution_mode (PythonCommandExecutionMode): Controls the mode used to execute the command.
    file_execution_scope (PythonFileExecutionScope): Controls the scope used when executing Python files.

Returns:
    tuple or None: true if the command ran successfully, false if there were errors.

    command_result (str): The result of running the command. On success, for EvaluateStatement mode this will be the actual result of running the command, and will be None in all other cases. On failure, this will be the error information (typically a Python exception trace).

    log_output (Array[PythonLogOutputEntry]): The log output captured while running the command.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_python_available

X.is_python_available() -> bool
Check to see whether Python support is available in the current build.

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---
