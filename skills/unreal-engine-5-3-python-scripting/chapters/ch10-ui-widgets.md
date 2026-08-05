# UI & Widgets

## SlateLibrary

Slate Blueprint Library

**C++ Source:**

- **Module**: UMG
- **File**: SlateBlueprintLibrary.h

### Members

#### absolute_to_local

X.absolute_to_local(geometry, absolute_coordinate) -> Vector2D
Absolute coordinates could be either desktop or window space depending on what space the root of the widget hierarchy is in.

Args:
    geometry (Geometry): 
    absolute_coordinate (Vector2D): 

Returns:
    Vector2D: Transforms AbsoluteCoordinate into the local space of this Geometry.

#### absolute_to_viewport

X.absolute_to_viewport(world_context_object, absolute_desktop_coordinate) -> (pixel_position=Vector2D, viewport_position=Vector2D)
Translates absolute coordinate in desktop space of the geometry provided into local viewport coordinates.

Args:
    world_context_object (Object): 
    absolute_desktop_coordinate (Vector2D): 

Returns:
    tuple: 

    pixel_position (Vector2D): The position in the game's viewport, usable for line traces and other uses where you need a coordinate in the space of viewport resolution units.

    viewport_position (Vector2D): The position in the space of other widgets in the viewport.  Like if you wanted to add another widget to the viewport at the same position in viewport space as this location, this is what you would use.

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### equal_equal_slate_brush

X.equal_equal_slate_brush(a, b) -> bool
Returns whether brushes A and B are identical.

Args:
    a (SlateBrush): 
    b (SlateBrush): 

Returns:
    bool:

#### get_absolute_size

X.get_absolute_size(geometry) -> Vector2D
Returns the size of the geometry in absolute space.

Args:
    geometry (Geometry): 

Returns:
    Vector2D:

#### get_local_size

X.get_local_size(geometry) -> Vector2D
Returns the size of the geometry in local space.

Args:
    geometry (Geometry): 

Returns:
    Vector2D:

#### get_local_top_left

X.get_local_top_left(geometry) -> Vector2D
Returns the local top/left of the geometry in local space.

Args:
    geometry (Geometry): 

Returns:
    Vector2D:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_under_location

X.is_under_location(geometry, absolute_coordinate) -> bool
Absolute coordinates could be either desktop or window space depending on what space the root of the widget hierarchy is in.

Args:
    geometry (Geometry): 
    absolute_coordinate (Vector2D): 

Returns:
    bool: true if the provided location in absolute coordinates is within the bounds of this geometry.

#### local_to_absolute

X.local_to_absolute(geometry, local_coordinate) -> Vector2D
Translates local coordinates into absolute coordinates

Absolute coordinates could be either desktop or window space depending on what space the root of the widget hierarchy is in.

Args:
    geometry (Geometry): 
    local_coordinate (Vector2D): 

Returns:
    Vector2D: Absolute coordinates

#### local_to_viewport

X.local_to_viewport(world_context_object, geometry, local_coordinate) -> (pixel_position=Vector2D, viewport_position=Vector2D)
Translates local coordinate of the geometry provided into local viewport coordinates.

Args:
    world_context_object (Object): 
    geometry (Geometry): 
    local_coordinate (Vector2D): 

Returns:
    tuple: 

    pixel_position (Vector2D): The position in the game's viewport, usable for line traces and other uses where you need a coordinate in the space of viewport resolution units.

    viewport_position (Vector2D): The position in the space of other widgets in the viewport.  Like if you wanted to add another widget to the viewport at the same position in viewport space as this location, this is what you would use.

#### screen_to_viewport

X.screen_to_viewport(world_context_object, screen_position) -> Vector2D
Translates a screen position in pixels into the local space of the viewport widget.

Args:
    world_context_object (Object): 
    screen_position (Vector2D): 

Returns:
    Vector2D: 

    viewport_position (Vector2D):

#### screen_to_widget_absolute

X.screen_to_widget_absolute(world_context_object, screen_position, include_window_position=False) -> Vector2D
Translates a screen position in pixels into absolute application coordinates.
If bIncludeWindowPosition is true, then this method will also remove the game window's position (useful when in windowed mode).

Args:
    world_context_object (Object): 
    screen_position (Vector2D): 
    include_window_position (bool): 

Returns:
    Vector2D: 

    absolute_coordinate (Vector2D):

#### screen_to_widget_local

X.screen_to_widget_local(world_context_object, geometry, screen_position, include_window_position=False) -> Vector2D
Translates a screen position in pixels into the local space of a widget with the given geometry.
If bIncludeWindowPosition is true, then this method will also remove the game window's position (useful when in windowed mode).

Args:
    world_context_object (Object): 
    geometry (Geometry): 
    screen_position (Vector2D): 
    include_window_position (bool): 

Returns:
    Vector2D: 

    local_coordinate (Vector2D):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### transform_scalar_absolute_to_local

X.transform_scalar_absolute_to_local(geometry, absolute_scalar) -> float
Transform Scalar Absolute to Local

Args:
    geometry (Geometry): 
    absolute_scalar (float): 

Returns:
    float:

#### transform_scalar_local_to_absolute

X.transform_scalar_local_to_absolute(geometry, local_scalar) -> float
Transform Scalar Local to Absolute

Args:
    geometry (Geometry): 
    local_scalar (float): 

Returns:
    float:

#### transform_vector_absolute_to_local

X.transform_vector_absolute_to_local(geometry, absolute_vector) -> Vector2D
Transform Vector Absolute to Local

Args:
    geometry (Geometry): 
    absolute_vector (Vector2D): 

Returns:
    Vector2D:

#### transform_vector_local_to_absolute

X.transform_vector_local_to_absolute(geometry, local_vector) -> Vector2D
Transform Vector Local to Absolute

Args:
    geometry (Geometry): 
    local_vector (Vector2D): 

Returns:
    Vector2D:


---

## UserListEntryLibrary

Static library to supply "for free" functionality to widgets that implement IUserListEntry

**C++ Source:**

- **Module**: UMG
- **File**: IUserListEntry.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_owning_list_view

X.get_owning_list_view(user_list_entry) -> ListViewBase
Returns the list view that contains this entry.

Args:
    user_list_entry (UserListEntry): Note: Visually not transmitted, but this defaults to "self". No need to hook up if calling internally.

Returns:
    ListViewBase:

#### is_list_item_expanded

X.is_list_item_expanded(user_list_entry) -> bool
Returns true if the item represented by this entry is currently expanded and showing its children. Tree view entries only.

Args:
    user_list_entry (UserListEntry): Note: Visually not transmitted, but this defaults to "self". No need to hook up if calling internally.

Returns:
    bool:

#### is_list_item_selected

X.is_list_item_selected(user_list_entry) -> bool
Returns true if the item represented by this entry is currently selected in the owning list view.

Args:
    user_list_entry (UserListEntry): Note: Visually not transmitted, but this defaults to "self". No need to hook up if calling internally.

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## UserObjectListEntryLibrary

Static library to supply "for free" functionality to widgets that implement IUserListEntry

**C++ Source:**

- **Module**: UMG
- **File**: IUserObjectListEntry.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_list_item_object

X.get_list_item_object(user_object_list_entry) -> Object
Returns the item in the owning list view that this entry is currently assigned to represent.

Args:
    user_object_list_entry (UserObjectListEntry): Note: Visually not transmitted, but this defaults to "self". No need to hook up if calling internally.

Returns:
    Object:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## UserWidget

A widget that enables UI extensibility through WidgetBlueprint.

**C++ Source:**

- **Module**: UMG
- **File**: UserWidget.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``accessible_behavior`` (SlateAccessibleBehavior):  [Read-Write] Whether or not the widget is accessible, and how to describe it. If set to custom, additional customization options will appear.
- ``accessible_summary_behavior`` (SlateAccessibleBehavior):  [Read-Write] How to describe this widget when it's being presented through a summary of a parent widget. If set to custom, additional customization options will appear.
- ``accessible_summary_text`` (Text):  [Read-Write] When AccessibleSummaryBehavior is set to Custom, this is the text that will be used to describe the widget.
- ``accessible_text`` (Text):  [Read-Write] When AccessibleBehavior is set to Custom, this is the text that will be used to describe the widget.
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

## WidgetLayoutLibrary

Widget Layout Library

**C++ Source:**

- **Module**: UMG
- **File**: WidgetLayoutLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_mouse_position_on_platform

X.get_mouse_position_on_platform() -> Vector2D
Gets the platform's mouse cursor position.  This is the 'absolute' desktop location of the mouse.

Returns:
    Vector2D:

#### get_mouse_position_on_viewport

X.get_mouse_position_on_viewport(world_context_object) -> Vector2D
Gets the platform's mouse cursor position in the local space of the viewport widget.

Args:
    world_context_object (Object): 

Returns:
    Vector2D:

#### get_mouse_position_scaled_by_dpi

X.get_mouse_position_scaled_by_dpi(player) -> (location_x=float, location_y=float) or None
Gets the mouse position of the player controller, scaled by the DPI.  If you're trying to go from raw mouse screenspace coordinates
to fullscreen widget space, you'll need to transform the mouse into DPI Scaled space.  This function performs that scaling.

MousePositionScaledByDPI = MousePosition * (1 / ViewportScale).
        //UE_DEPRECATED(4.17, "Use GetMousePositionOnViewport() instead.  Optionally and for more options, you can use GetViewportWidgetGeometry and GetPlayerScreenWidgetGeometry are newly introduced to give you the geometry of the viewport and the player screen for widgets to help convert between spaces.")

Args:
    player (PlayerController): 

Returns:
    tuple or None: 

    location_x (float): 

    location_y (float):

#### get_player_screen_widget_geometry

X.get_player_screen_widget_geometry(player_controller) -> Geometry
Gets the geometry of the widget holding all widgets added to the "Player Screen". You
can use this geometry to convert between absolute and local space of widgets held on this
widget.

Args:
    player_controller (PlayerController): 

Returns:
    Geometry:

#### get_viewport_scale

X.get_viewport_scale(world_context_object) -> float
Gets the current DPI Scale being applied to the viewport and all the Widgets.

Args:
    world_context_object (Object): 

Returns:
    float:

#### get_viewport_size

X.get_viewport_size(world_context_object) -> Vector2D
Gets the size of the game viewport.

Args:
    world_context_object (Object): 

Returns:
    Vector2D:

#### get_viewport_widget_geometry

X.get_viewport_widget_geometry(world_context_object) -> Geometry
Gets the geometry of the widget holding all widgets added to the "Viewport".  You
can use this geometry to convert between absolute and local space of widgets held on this
widget.

Args:
    world_context_object (Object): 

Returns:
    Geometry:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### project_world_location_to_widget_position

X.project_world_location_to_widget_position(player_controller, world_location, player_viewport_relative) -> Vector2D or None
Gets the projected world to screen position for a player, then converts it into a widget
position, which takes into account any quality scaling.

Args:
    player_controller (PlayerController): The player controller to project the position in the world to their screen.
    world_location (Vector): The world location to project from.
    player_viewport_relative (bool): Should this be relative to the player viewport subregion (useful when using player attached widgets in split screen or when aspect-ratio constrained)

Returns:
    Vector2D or None: true if the position projects onto the screen.

    screen_position (Vector2D): The position in the viewport with quality scale removed and DPI scale remove.

#### remove_all_widgets

X.remove_all_widgets(world_context_object) -> None
Removes all widgets from the viewport.

Args:
    world_context_object (Object):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### slot_as_border_slot

X.slot_as_border_slot(widget) -> BorderSlot
Gets the slot object on the child widget as a Border Slot, allowing you to manipulate layout information.

Args:
    widget (Widget): The child widget of a border panel.

Returns:
    BorderSlot:

#### slot_as_canvas_slot

X.slot_as_canvas_slot(widget) -> CanvasPanelSlot
Gets the slot object on the child widget as a Canvas Slot, allowing you to manipulate layout information.

Args:
    widget (Widget): The child widget of a canvas panel.

Returns:
    CanvasPanelSlot:

#### slot_as_grid_slot

X.slot_as_grid_slot(widget) -> GridSlot
Gets the slot object on the child widget as a Grid Slot, allowing you to manipulate layout information.

Args:
    widget (Widget): The child widget of a grid panel.

Returns:
    GridSlot:

#### slot_as_horizontal_box_slot

X.slot_as_horizontal_box_slot(widget) -> HorizontalBoxSlot
Gets the slot object on the child widget as a Horizontal Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Horizontal Box.

Returns:
    HorizontalBoxSlot:

#### slot_as_overlay_slot

X.slot_as_overlay_slot(widget) -> OverlaySlot
Gets the slot object on the child widget as a Overlay Slot, allowing you to manipulate layout information.

Args:
    widget (Widget): The child widget of a overlay panel.

Returns:
    OverlaySlot:

#### slot_as_safe_box_slot

X.slot_as_safe_box_slot(widget) -> SafeZoneSlot
Gets the slot object on the child widget as a Safe Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Safe Box.

Returns:
    SafeZoneSlot:

#### slot_as_scale_box_slot

X.slot_as_scale_box_slot(widget) -> ScaleBoxSlot
Gets the slot object on the child widget as a Scale Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Scale Box.

Returns:
    ScaleBoxSlot:

#### slot_as_scroll_box_slot

X.slot_as_scroll_box_slot(widget) -> ScrollBoxSlot
Gets the slot object on the child widget as a Scroll Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Scroll Box.

Returns:
    ScrollBoxSlot:

#### slot_as_size_box_slot

X.slot_as_size_box_slot(widget) -> SizeBoxSlot
Gets the slot object on the child widget as a Size Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Size Box.

Returns:
    SizeBoxSlot:

#### slot_as_uniform_grid_slot

X.slot_as_uniform_grid_slot(widget) -> UniformGridSlot
Gets the slot object on the child widget as a Uniform Grid Slot, allowing you to manipulate layout information.

Args:
    widget (Widget): The child widget of a uniform grid panel.

Returns:
    UniformGridSlot:

#### slot_as_vertical_box_slot

X.slot_as_vertical_box_slot(widget) -> VerticalBoxSlot
Gets the slot object on the child widget as a Vertical Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Vertical Box.

Returns:
    VerticalBoxSlot:

#### slot_as_widget_switcher_slot

X.slot_as_widget_switcher_slot(widget) -> WidgetSwitcherSlot
Gets the slot object on the child widget as a Widget Switcher Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Widget Switcher Slot.

Returns:
    WidgetSwitcherSlot:

#### slot_as_wrap_box_slot

X.slot_as_wrap_box_slot(widget) -> WrapBoxSlot
Gets the slot object on the child widget as a Wrap Box Slot, allowing you to manipulate its information.

Args:
    widget (Widget): The child widget of a Wrap Box.

Returns:
    WrapBoxSlot:


---

## WidgetLibrary

Widget Blueprint Library

**C++ Source:**

- **Module**: UMG
- **File**: WidgetBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### cancel_drag_drop

X.cancel_drag_drop() -> None
Cancels any current drag drop operation.

#### capture_joystick

X.capture_joystick(reply, capturing_widget, all_joysticks=False) -> (EventReply, reply=EventReply)
Capture Joystick
deprecated: Use SetUserFocus() instead

Args:
    reply (EventReply): 
    capturing_widget (Widget): 
    all_joysticks (bool): 

Returns:
    EventReply: 

    reply (EventReply):

#### capture_mouse

X.capture_mouse(reply, capturing_widget) -> (EventReply, reply=EventReply)
Capture Mouse

Args:
    reply (EventReply): 
    capturing_widget (Widget): 

Returns:
    EventReply: 

    reply (EventReply):

#### clear_user_focus

X.clear_user_focus(reply, all_users=False) -> (EventReply, reply=EventReply)
Clear User Focus

Args:
    reply (EventReply): 
    all_users (bool): 

Returns:
    EventReply: 

    reply (EventReply):

#### detect_drag

X.detect_drag(reply, widget_detecting_drag, drag_key) -> (EventReply, reply=EventReply)
Ask Slate to detect if a user starts dragging in this widget later.  Slate internally tracks the movement
and if it surpasses the drag threshold, Slate will send an OnDragDetected event to the widget.

Args:
    reply (EventReply): 
    widget_detecting_drag (Widget): Detect dragging in this widget
    drag_key (Key): This button should be pressed to detect the drag

Returns:
    EventReply: 

    reply (EventReply):

#### detect_drag_if_pressed

X.detect_drag_if_pressed(pointer_event, widget_detecting_drag, drag_key) -> EventReply
Given the pointer event, emit the DetectDrag reply if the provided key was pressed.
If the DragKey is a touch key, that will also automatically work.

Args:
    pointer_event (PointerEvent): The pointer device event coming in.
    widget_detecting_drag (Widget): Detect dragging in this widget.
    drag_key (Key): This button should be pressed to detect the drag, won't emit the DetectDrag FEventReply unless this is pressed.

Returns:
    EventReply:

#### dismiss_all_menus

X.dismiss_all_menus() -> None
Closes any popup menu

#### draw_box

X.draw_box(context, position, size, brush, tint=[1.000000, 1.000000, 1.000000, 1.000000]) -> PaintContext
Draws a box

Args:
    context (PaintContext): 
    position (Vector2D): 
    size (Vector2D): 
    brush (SlateBrushAsset): 
    tint (LinearColor): 

Returns:
    PaintContext: 

    context (PaintContext):

#### draw_line

X.draw_line(context, position_a, position_b, tint=[1.000000, 1.000000, 1.000000, 1.000000], anti_alias=True, thickness=1.000000) -> PaintContext
Draws a line.

Args:
    context (PaintContext): 
    position_a (Vector2D): Starting position of the line in local space.
    position_b (Vector2D): Ending position of the line in local space.
    tint (LinearColor): Color to render the line.
    anti_alias (bool): Whether the line should be antialiased.
    thickness (float): How many pixels thick this line should be.

Returns:
    PaintContext: 

    context (PaintContext):

#### draw_lines

X.draw_lines(context, points, tint=[1.000000, 1.000000, 1.000000, 1.000000], anti_alias=True, thickness=1.000000) -> PaintContext
Draws several line segments.

Args:
    context (PaintContext): 
    points (Array[Vector2D]): Line pairs, each line needs to be 2 separate points in the array.
    tint (LinearColor): Color to render the line.
    anti_alias (bool): Whether the line should be antialiased.
    thickness (float): How many pixels thick this line should be.

Returns:
    PaintContext: 

    context (PaintContext):

#### draw_spline

X.draw_spline(context, start, start_dir, end, end_dir, tint=[1.000000, 1.000000, 1.000000, 1.000000], thickness=1.000000) -> PaintContext
Draws a hermite spline.

Args:
    context (PaintContext): 
    start (Vector2D): Starting position of the spline in local space.
    start_dir (Vector2D): The direction of the spline from the start point.
    end (Vector2D): Ending position of the spline in local space.
    end_dir (Vector2D): The direction of the spline to the end point.
    tint (LinearColor): Color to render the spline.
    thickness (float): How many pixels thick this spline should be.

Returns:
    PaintContext: 

    context (PaintContext):

#### draw_text

X.draw_text(context, string, position, tint=[1.000000, 1.000000, 1.000000, 1.000000]) -> PaintContext
Draws text.
deprecated: Use Draw Text instead

Args:
    context (PaintContext): 
    string (str): The string to draw.
    position (Vector2D): The starting position where the text is drawn in local space.
    tint (LinearColor): Color to render the line.

Returns:
    PaintContext: 

    context (PaintContext):

#### draw_text_formatted

X.draw_text_formatted(context, text, position, font, font_size=16.000000, font_type_face="Regular", tint=[1.000000, 1.000000, 1.000000, 1.000000]) -> PaintContext
Draws text.

Args:
    context (PaintContext): 
    text (Text): The string to draw.
    position (Vector2D): The starting position where the text is drawn in local space.
    font (Font): 
    font_size (float): 
    font_type_face (Name): 
    tint (LinearColor): Color to render the line.

Returns:
    PaintContext: 

    context (PaintContext):

#### end_drag_drop

X.end_drag_drop(reply) -> (EventReply, reply=EventReply)
An event should return FReply::Handled().EndDragDrop() to request that the current drag/drop operation be terminated.

Args:
    reply (EventReply): 

Returns:
    EventReply: 

    reply (EventReply):

#### get_all_widgets_of_class

X.get_all_widgets_of_class(world_context_object, widget_class, top_level_only=True) -> Array[UserWidget]
Find all widgets of a certain class.

Args:
    world_context_object (Object): 
    widget_class (type(Class)): The widget class to filter by.
    top_level_only (bool): Only the widgets that are direct children of the viewport will be returned.

Returns:
    Array[UserWidget]: 

    found_widgets (Array[UserWidget]): The widgets that were found matching the filter.

#### get_all_widgets_with_interface

X.get_all_widgets_with_interface(world_context_object, interface, top_level_only) -> Array[UserWidget]
Find all widgets in the world with the specified interface.
This is a slow operation, use with caution e.g. do not use every frame.

Args:
    world_context_object (Object): 
    interface (type(Class)): The interface to find. Must be specified or result array will be empty.
    top_level_only (bool): Only the widgets that are direct children of the viewport will be returned.

Returns:
    Array[UserWidget]: 

    found_widgets (Array[UserWidget]): Output array of widgets that implement the specified interface.

#### get_brush_resource

X.get_brush_resource(brush) -> Object
Gets the resource object on a brush.  This could be a UTexture2D or a UMaterialInterface.

Args:
    brush (SlateBrush): 

Returns:
    Object:

#### get_brush_resource_as_material

X.get_brush_resource_as_material(brush) -> MaterialInterface
Gets the brush resource as a material.

Args:
    brush (SlateBrush): 

Returns:
    MaterialInterface:

#### get_brush_resource_as_texture2d

X.get_brush_resource_as_texture2d(brush) -> Texture2D
Gets the brush resource as a texture 2D.

Args:
    brush (SlateBrush): 

Returns:
    Texture2D:

#### get_drag_dropping_content

X.get_drag_dropping_content() -> DragDropOperation
Returns the drag and drop operation that is currently occurring if any, otherwise nothing.

Returns:
    DragDropOperation:

#### get_dynamic_material

X.get_dynamic_material(brush) -> (MaterialInstanceDynamic, brush=SlateBrush)
Gets the material that allows changes to parameters at runtime.  The brush must already have a material assigned to it,
if it does it will automatically be converted to a MID.

Args:
    brush (SlateBrush): 

Returns:
    SlateBrush: A material that supports dynamic input from the game.

    brush (SlateBrush):

#### get_input_event_from_character_event

X.get_input_event_from_character_event(event) -> InputEvent
Get Input Event from Character Event

Args:
    event (CharacterEvent): 

Returns:
    InputEvent:

#### get_input_event_from_key_event

X.get_input_event_from_key_event(event) -> InputEvent
Get Input Event from Key Event

Args:
    event (KeyEvent): 

Returns:
    InputEvent:

#### get_input_event_from_navigation_event

X.get_input_event_from_navigation_event(event) -> InputEvent
Get Input Event from Navigation Event

Args:
    event (NavigationEvent): 

Returns:
    InputEvent:

#### get_input_event_from_pointer_event

X.get_input_event_from_pointer_event(event) -> InputEvent
Get Input Event from Pointer Event

Args:
    event (PointerEvent): 

Returns:
    InputEvent:

#### get_key_event_from_analog_input_event

X.get_key_event_from_analog_input_event(event) -> KeyEvent
Get Key Event from Analog Input Event

Args:
    event (AnalogInputEvent): 

Returns:
    KeyEvent:

#### get_safe_zone_padding

X.get_safe_zone_padding(world_context_object) -> (safe_padding=Vector4, safe_padding_scale=Vector2D, spill_over_padding=Vector4)
Gets the amount of padding that needs to be added when accounting for the safe zone on TVs.

Args:
    world_context_object (Object): 

Returns:
    tuple: 

    safe_padding (Vector4): 

    safe_padding_scale (Vector2D): 

    spill_over_padding (Vector4):

#### handled

X.handled() -> EventReply
The event reply to use when you choose to handle an event.  This will prevent the event
from continuing to bubble up / down the widget hierarchy.

Returns:
    EventReply:

#### is_drag_dropping

X.is_drag_dropping() -> bool
Returns true if a drag/drop event is occurring that a widget can handle.

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### lock_mouse

X.lock_mouse(reply, capturing_widget) -> (EventReply, reply=EventReply)
Lock Mouse

Args:
    reply (EventReply): 
    capturing_widget (Widget): 

Returns:
    EventReply: 

    reply (EventReply):

#### make_brush_from_asset

X.make_brush_from_asset(brush_asset) -> SlateBrush
Creates a Slate Brush from a Slate Brush Asset

Args:
    brush_asset (SlateBrushAsset): 

Returns:
    SlateBrush: A new slate brush using the asset's brush.

#### make_brush_from_material

X.make_brush_from_material(material, width=32, height=32) -> SlateBrush
Creates a Slate Brush from a Material.  Materials don't have an implicit size, so providing a widget and height
is required to hint slate with how large the image wants to be by default.

Args:
    material (MaterialInterface): 
    width (int32): 
    height (int32): 

Returns:
    SlateBrush: A new slate brush using the material.

#### make_brush_from_texture

X.make_brush_from_texture(texture, width=0, height=0) -> SlateBrush
Creates a Slate Brush from a Texture2D

Args:
    texture (Texture2D): 
    width (int32): When less than or equal to zero, the Width of the brush will default to the Width of the Texture
    height (int32): When less than or equal to zero, the Height of the brush will default to the Height of the Texture

Returns:
    SlateBrush: A new slate brush using the texture.

#### no_resource_brush

X.no_resource_brush() -> SlateBrush
Creates a Slate Brush that wont draw anything, the "Null Brush".

Returns:
    SlateBrush: A new slate brush that wont draw anything.

#### release_joystick_capture

X.release_joystick_capture(reply, all_joysticks=False) -> (EventReply, reply=EventReply)
Release Joystick Capture
deprecated: Use ClearUserFocus() instead

Args:
    reply (EventReply): 
    all_joysticks (bool): 

Returns:
    EventReply: 

    reply (EventReply):

#### release_mouse_capture

X.release_mouse_capture(reply) -> (EventReply, reply=EventReply)
Release Mouse Capture

Args:
    reply (EventReply): 

Returns:
    EventReply: 

    reply (EventReply):

#### restore_previous_window_title_bar_state

X.restore_previous_window_title_bar_state() -> None
Restore Previous Window Title Bar State

#### set_brush_resource_to_material

X.set_brush_resource_to_material(brush, material) -> SlateBrush
Sets the resource on a brush to be a Material.

Args:
    brush (SlateBrush): 
    material (MaterialInterface): 

Returns:
    SlateBrush: 

    brush (SlateBrush):

#### set_brush_resource_to_texture

X.set_brush_resource_to_texture(brush, texture) -> SlateBrush
Sets the resource on a brush to be a UTexture2D.

Args:
    brush (SlateBrush): 
    texture (Texture2D): 

Returns:
    SlateBrush: 

    brush (SlateBrush):

#### set_color_vision_deficiency_type

X.set_color_vision_deficiency_type(type, severity, correct_deficiency, show_correction_with_deficiency) -> None
Apply color deficiency correction settings to the game window

Args:
    type (ColorVisionDeficiency): The type of color deficiency correction to apply.
    severity (float): Intensity of the color deficiency correction effect, from 0 to 1.
    correct_deficiency (bool): Shifts the color spectrum to the visible range based on the current deficiency type.
    show_correction_with_deficiency (bool): If you're correcting the color deficiency, you can use this to visualize what the correction looks like with the deficiency.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_focus_to_game_viewport

X.set_focus_to_game_viewport() -> None
Set Focus to Game Viewport

#### set_hardware_cursor

X.set_hardware_cursor(world_context_object, cursor_shape, cursor_name, hot_spot) -> bool
Loads or sets a hardware cursor from the content directory in the game.

Args:
    world_context_object (Object): 
    cursor_shape (MouseCursor): 
    cursor_name (Name): 
    hot_spot (Vector2D): 

Returns:
    bool:

#### set_input_mode_game_and_ui_ex

X.set_input_mode_game_and_ui_ex(player_controller, widget_to_focus=None, mouse_lock_mode=MouseLockMode.DO_NOT_LOCK, hide_cursor_during_capture=True, flush_input=False) -> None
Setup an input mode that allows only the UI to respond to user input, and if the UI doesn't handle it player input / player controller gets a chance.

Note: This means that any bound Input events in the widget will be called.

Args:
    player_controller (PlayerController): 
    widget_to_focus (Widget): 
    mouse_lock_mode (MouseLockMode): 
    hide_cursor_during_capture (bool): 
    flush_input (bool):

#### set_input_mode_game_only

X.set_input_mode_game_only(player_controller, flush_input=False) -> None
Setup an input mode that allows only player input / player controller to respond to user input.

Note: Any bound Input Events in this widget will be called.

Args:
    player_controller (PlayerController): 
    flush_input (bool):

#### set_input_mode_ui_only_ex

X.set_input_mode_ui_only_ex(player_controller, widget_to_focus=None, mouse_lock_mode=MouseLockMode.DO_NOT_LOCK, flush_input=False) -> None
Setup an input mode that allows only the UI to respond to user input.

Note: This means that any bound Input Events in the widget will not be called!

Args:
    player_controller (PlayerController): 
    widget_to_focus (Widget): 
    mouse_lock_mode (MouseLockMode): 
    flush_input (bool):

#### set_mouse_position

X.set_mouse_position(reply, new_mouse_position) -> (EventReply, reply=EventReply)
Set Mouse Position

Args:
    reply (EventReply): 
    new_mouse_position (Vector2D): 

Returns:
    EventReply: 

    reply (EventReply):

#### set_user_focus

X.set_user_focus(reply, focus_widget, all_users=False) -> (EventReply, reply=EventReply)
Set User Focus

Args:
    reply (EventReply): 
    focus_widget (Widget): 
    all_users (bool): 

Returns:
    EventReply: 

    reply (EventReply):

#### set_window_title_bar_close_button_active

X.set_window_title_bar_close_button_active(active) -> None
Set Window Title Bar Close Button Active

Args:
    active (bool):

#### set_window_title_bar_on_close_clicked_delegate

X.set_window_title_bar_on_close_clicked_delegate(delegate) -> None
Set Window Title Bar on Close Clicked Delegate

Args:
    delegate (OnGameWindowCloseButtonClickedDelegate):

#### set_window_title_bar_state

X.set_window_title_bar_state(title_bar_content, mode, title_bar_drag_enabled, window_buttons_visible, title_bar_visible) -> None
Set Window Title Bar State

Args:
    title_bar_content (Widget): 
    mode (WindowTitleBarMode): 
    title_bar_drag_enabled (bool): 
    window_buttons_visible (bool): 
    title_bar_visible (bool):

#### unhandled

X.unhandled() -> EventReply
The event reply to use when you choose not to handle an event.

Returns:
    EventReply:

#### unlock_mouse

X.unlock_mouse(reply) -> (EventReply, reply=EventReply)
Unlock Mouse

Args:
    reply (EventReply): 

Returns:
    EventReply: 

    reply (EventReply):


---
