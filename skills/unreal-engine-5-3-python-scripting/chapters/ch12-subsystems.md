# Subsystems

## DataDrivenCVarEngineSubsystem

Data Driven CVar Engine Subsystem

**C++ Source:**

- **Module**: Engine
- **File**: DataDrivenCVars.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_data_driven_c_var_delegate`` (OnDataDrivenCVarChanged):  [Read-Write]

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

#### on_data_driven_c_var_delegate

(OnDataDrivenCVarChanged):  [Read-Write]

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## DynamicSubsystem

Dynamic Subsystems auto populate/depopulate existing collections when modules are loaded and unloaded

Only UEngineSubsystems and UEditorSubsystems allow for dynamic loading.

If instances of your subsystem aren't being created it maybe that the module they are in isn't being explicitly loaded,
make sure there is a LoadModule("ModuleName") to load the module.

**C++ Source:**

- **Module**: Engine
- **File**: Subsystem.h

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

## EngineSubsystem

UEngineSubsystem
Base class for auto instanced and initialized systems that share the lifetime of the Engine

UEngineSubsystems are dynamic and will be initialized when the module is loaded if necessary.
This means that after StartupModule() is called on the module containing a subsystem,
the subsystem collection with instantiate and initialize the subsystem automatically.
If the subsystem collection is created post module load then the instances will be created at
collection initialization time.

**C++ Source:**

- **Module**: Engine
- **File**: EngineSubsystem.h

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

## GameInstanceSubsystem

UGameInstanceSubsystem
Base class for auto instanced and initialized systems that share the lifetime of the game instance

**C++ Source:**

- **Module**: Engine
- **File**: GameInstanceSubsystem.h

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

## GameViewportSubsystem

Game Viewport Subsystem

**C++ Source:**

- **Module**: UMG
- **File**: GameViewportSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_widget

x.add_widget(widget, slot) -> bool
Adds it to the game's viewport.

Args:
    widget (Widget): 
    slot (GameViewportWidgetSlot): 

Returns:
    bool:

#### add_widget_for_player

x.add_widget_for_player(widget, player, slot) -> bool
Adds the widget to the game's viewport in the section dedicated to the player. This is valuable in a split screen
game where you need to only show a widget over a player's portion of the viewport.

Args:
    widget (Widget): 
    player (LocalPlayer): 
    slot (GameViewportWidgetSlot): 

Returns:
    bool:

#### get_widget_slot

x.get_widget_slot(widget) -> GameViewportWidgetSlot
The slot info from previously added widget or info that is store for later.

Args:
    widget (Widget): 

Returns:
    GameViewportWidgetSlot:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_widget_added

x.is_widget_added(widget) -> bool


Args:
    widget (Widget): 

Returns:
    bool: true if the widget was added to the viewport using AddWidget or AddWidgetForPlayer.

#### remove_widget

x.remove_widget(widget) -> None
Removes the widget from the viewport.

Args:
    widget (Widget):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_widget_slot

x.set_widget_slot(widget, slot) -> None
Update the slot info of a previously added widget or Store the slot info for later use.

Args:
    widget (Widget): 
    slot (GameViewportWidgetSlot):

#### set_widget_slot_desired_size

X.set_widget_slot_desired_size(slot, size) -> GameViewportWidgetSlot
Helper function to set the desired size in the viewport for the Slot.

Args:
    slot (GameViewportWidgetSlot): 
    size (Vector2D): 

Returns:
    GameViewportWidgetSlot:

#### set_widget_slot_position

X.set_widget_slot_position(slot, widget, position, remove_dpi_scale) -> GameViewportWidgetSlot
Helper function to set the position in the viewport for the Slot.

Args:
    slot (GameViewportWidgetSlot): 
    widget (Widget): 
    position (Vector2D): The 2D position to set the widget to in the viewport.
    remove_dpi_scale (bool): If you've already calculated inverse DPI, set this to false. Otherwise inverse DPI is applied to the position so that when the location is scaled by DPI, it ends up in the expected position.

Returns:
    GameViewportWidgetSlot:


---

## LocalPlayerSubsystem

ULocalPlayerSubsystem
Base class for auto instanced and initialized subsystem that share the lifetime of local players

**C++ Source:**

- **Module**: Engine
- **File**: LocalPlayerSubsystem.h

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

## TickableWorldSubsystem

UTickableWorldSubsystem
Base class for auto instanced and initialized systems that share the lifetime of a UWorld and are ticking along with it

**C++ Source:**

- **Module**: Engine
- **File**: WorldSubsystem.h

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

## WorldPartitionSubsystem

UWorldPartitionSubsystem

**C++ Source:**

- **Module**: Engine
- **File**: WorldPartitionSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_all_streaming_completed

x.is_all_streaming_completed() -> bool
Returns true if world partition is done streaming levels, adding them to the world or removing them from the world.

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_streaming_completed

x.is_streaming_completed(query_state, query_sources, exact_state) -> bool
Is Streaming Completed

Args:
    query_state (WorldPartitionRuntimeCellState): 
    query_sources (Array[WorldPartitionStreamingQuerySource]): 
    exact_state (bool): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## WorldSubsystem

UWorldSubsystem
Base class for auto instanced and initialized systems that share the lifetime of a UWorld

**C++ Source:**

- **Module**: Engine
- **File**: WorldSubsystem.h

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
