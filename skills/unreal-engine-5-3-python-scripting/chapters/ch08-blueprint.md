# Blueprint

## AutomationUtilsBlueprintLibrary

Automation Utils Blueprint Library

**C++ Source:**

- **Plugin**: AutomationUtils
- **Module**: AutomationUtils
- **File**: AutomationUtilsBlueprintLibrary.h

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

#### take_gameplay_automation_screenshot

X.take_gameplay_automation_screenshot(screenshot_name, max_global_error=0.020000, max_local_error=0.120000, map_name_override="") -> None
Take Gameplay Automation Screenshot

Args:
    screenshot_name (str): 
    max_global_error (float): 
    max_local_error (float): 
    map_name_override (str):


---

## BlueprintFunctionLibrary

This class is a base class for any function libraries exposed to blueprints.
Methods in subclasses are expected to be static, and no methods should be added to this base class.

**C++ Source:**

- **Module**: Engine
- **File**: BlueprintFunctionLibrary.h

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

## ConstraintInstanceBlueprintLibrary

Constraint Instance Blueprint Library

**C++ Source:**

- **Module**: Engine
- **File**: ConstraintInstanceBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### copy_params

X.copy_params(accessor, source_accessor, keep_position=True, keep_rotation=True) -> (accessor=ConstraintInstanceAccessor, source_accessor=ConstraintInstanceAccessor)
Copies all properties from one constraint to another

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to write to
    source_accessor (ConstraintInstanceAccessor): Constraint accessor to read from
    keep_position (bool): Whether to keep original constraint positions
    keep_rotation (bool): Whether to keep original constraint rotations

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to write to

    source_accessor (ConstraintInstanceAccessor): Constraint accessor to read from

#### get_angular_breakable

X.get_angular_breakable(accessor) -> (accessor=ConstraintInstanceAccessor, angular_breakable=bool, angular_break_threshold=float)
Gets Constraint Angular Breakable properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    angular_breakable (bool): Whether it is possible to break the joint with angular force

    angular_break_threshold (float): Torque needed to break the joint

#### get_angular_drive_mode

X.get_angular_drive_mode(accessor) -> (accessor=ConstraintInstanceAccessor, out_drive_mode=AngularDriveMode)
Gets the angular drive mode ( SLERP or Twist And Swing)

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_drive_mode (AngularDriveMode): The angular drive mode to use. SLERP uses shortest spherical path, but will not work if any angular constraints are locked. Twist and Swing decomposes the path into the different angular degrees of freedom but may experience gimbal lock

#### get_angular_drive_params

X.get_angular_drive_params(accessor) -> (accessor=ConstraintInstanceAccessor, out_position_strength=float, out_velocity_strength=float, out_force_limit=float)
Gets the drive params for the angular drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_position_strength (float): Positional strength for the drive (stiffness)

    out_velocity_strength (float): Velocity strength of the drive (damping)

    out_force_limit (float): Max force applied by the drive

#### get_angular_limits

X.get_angular_limits(accessor) -> (accessor=ConstraintInstanceAccessor, swing1_motion_type=AngularConstraintMotion, swing1_limit_angle=float, swing2_motion_type=AngularConstraintMotion, swing2_limit_angle=float, twist_motion_type=AngularConstraintMotion, twist_limit_angle=float)
Gets Constraint Angular Motion Ranges

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    swing1_motion_type (AngularConstraintMotion): Type of swing motion ( first axis )

    swing1_limit_angle (float): Size of limit in degrees in [0, 180] range

    swing2_motion_type (AngularConstraintMotion): Type of swing motion ( second axis )

    swing2_limit_angle (float): Size of limit in degrees in [0, 180] range

    twist_motion_type (AngularConstraintMotion): Type of twist motion

    twist_limit_angle (float): Size of limit in degrees in [0, 180] range

#### get_angular_orientation_target

X.get_angular_orientation_target(accessor) -> (accessor=ConstraintInstanceAccessor, out_pos_target=Rotator)
Gets the target orientation for the angular drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_pos_target (Rotator): Target orientation

#### get_angular_plasticity

X.get_angular_plasticity(accessor) -> (accessor=ConstraintInstanceAccessor, angular_plasticity=bool, angular_plasticity_threshold=float)
Sets Constraint Angular Plasticity properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    angular_plasticity (bool): Whether it is possible to reset the target angle from the angular displacement

    angular_plasticity_threshold (float): Degrees needed to reset the rest state of the joint

#### get_angular_soft_swing_limit_params

X.get_angular_soft_swing_limit_params(accessor) -> (accessor=ConstraintInstanceAccessor, soft_swing_limit=bool, swing_limit_stiffness=float, swing_limit_damping=float, swing_limit_restitution=float, swing_limit_contact_distance=float)
Gets Constraint Angular Soft Swing Limit parameters

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query *

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query *

    soft_swing_limit (bool): True is the swing limit is soft

    swing_limit_stiffness (float): Stiffness of the soft swing limit. Only used when Soft limit is on ( positive value )

    swing_limit_damping (float): Damping of the soft swing limit. Only used when Soft limit is on ( positive value )

    swing_limit_restitution (float): Controls the amount of bounce when the constraint is violated. A restitution value of 1 will bounce back with the same velocity the limit was hit. A value of 0 will stop dead.

    swing_limit_contact_distance (float): Determines how close to the limit we have to get before turning the joint on. Larger value will be more expensive, but will do a better job not violating constraints. A smaller value will be more efficient, but easier to violate.

#### get_angular_soft_twist_limit_params

X.get_angular_soft_twist_limit_params(accessor) -> (accessor=ConstraintInstanceAccessor, soft_twist_limit=bool, twist_limit_stiffness=float, twist_limit_damping=float, twist_limit_restitution=float, twist_limit_contact_distance=float)
Gets Constraint Angular Soft Twist Limit parameters

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query *

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query *

    soft_twist_limit (bool): True is the Twist limit is soft

    twist_limit_stiffness (float): Stiffness of the soft Twist limit. Only used when Soft limit is on ( positive value )

    twist_limit_damping (float): Damping of the soft Twist limit. Only used when Soft limit is on ( positive value )

    twist_limit_restitution (float): Controls the amount of bounce when the constraint is violated. A restitution value of 1 will bounce back with the same velocity the limit was hit. A value of 0 will stop dead.

    twist_limit_contact_distance (float): Determines how close to the limit we have to get before turning the joint on. Larger value will be more expensive, but will do a better job not violating constraints. A smaller value will be more efficient, but easier to violate.

#### get_angular_velocity_drive_slerp

X.get_angular_velocity_drive_slerp(accessor) -> (accessor=ConstraintInstanceAccessor, out_enable_slerp=bool)
Gets whether the angular velocity slerp drive is enabled or not. Only relevant if the AngularDriveMode is set to SLERP

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_enable_slerp (bool): Indicates whether the SLERP drive is enabled. Only relevant if the AngularDriveMode is set to SLERP

#### get_angular_velocity_drive_twist_and_swing

X.get_angular_velocity_drive_twist_and_swing(accessor) -> (accessor=ConstraintInstanceAccessor, out_enable_twist_drive=bool, out_enable_swing_drive=bool)
Gets whether angular velocity twist and swing drive is enabled or not. Only relevant if the AngularDriveMode is set to Twist and Swing

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_enable_twist_drive (bool): Indicates whether the drive for the twist axis should be enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

    out_enable_swing_drive (bool): Indicates whether the drive for the swing axis should be enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

#### get_angular_velocity_target

X.get_angular_velocity_target(accessor) -> (accessor=ConstraintInstanceAccessor, out_vel_target=Vector)
Gets the target velocity for the angular drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_vel_target (Vector): Target velocity

#### get_attached_body_names

X.get_attached_body_names(accessor) -> (accessor=ConstraintInstanceAccessor, parent_body=Name, child_body=Name)
Gets Attached body names

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    parent_body (Name): Parent body name of the constraint

    child_body (Name): Child body name of the constraint

#### get_contact_transfer_scale

X.get_contact_transfer_scale(accessor) -> (accessor=ConstraintInstanceAccessor, contact_transfer_scale=float)
Gets Constraint Contact Transfer Scale properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    contact_transfer_scale (float): Scale for transfer of child energy to parent.

#### get_disable_collsion

X.get_disable_collsion(accessor) -> ConstraintInstanceAccessor or None
Gets whether bodies attched to the constraint can collide or not

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    ConstraintInstanceAccessor or None: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

#### get_linear_breakable

X.get_linear_breakable(accessor) -> (accessor=ConstraintInstanceAccessor, linear_breakable=bool, linear_break_threshold=float)
Gets Constraint Linear Breakable properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    linear_breakable (bool): Whether it is possible to break the joint with linear force

    linear_break_threshold (float): Force needed to break the joint

#### get_linear_drive_params

X.get_linear_drive_params(accessor) -> (accessor=ConstraintInstanceAccessor, out_position_strength=float, out_velocity_strength=float, out_force_limit=float)
Gets the drive params for the linear drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_position_strength (float): Positional strength for the drive (stiffness)

    out_velocity_strength (float): Velocity strength of the drive (damping)

    out_force_limit (float): Max force applied by the drive

#### get_linear_limits

X.get_linear_limits(accessor) -> (accessor=ConstraintInstanceAccessor, x_motion=LinearConstraintMotion, y_motion=LinearConstraintMotion, z_motion=LinearConstraintMotion, limit=float)
Gets Constraint Linear Motion Ranges

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    x_motion (LinearConstraintMotion): Type of motion along the X axis

    y_motion (LinearConstraintMotion): Type of motion along the Y axis

    z_motion (LinearConstraintMotion): Type of motion along the Z axis

    limit (float): linear limit applied to all axis

#### get_linear_plasticity

X.get_linear_plasticity(accessor) -> (accessor=ConstraintInstanceAccessor, linear_plasticity=bool, linear_plasticity_threshold=float, plasticity_type=ConstraintPlasticityType)
Gets Constraint Linear Plasticity properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    linear_plasticity (bool): 

    linear_plasticity_threshold (float): 

    plasticity_type (ConstraintPlasticityType):

#### get_linear_position_drive

X.get_linear_position_drive(accessor) -> (accessor=ConstraintInstanceAccessor, out_enable_drive_x=bool, out_enable_drive_y=bool, out_enable_drive_z=bool)
Gets whether linear position drive is enabled or not

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_enable_drive_x (bool): Indicates whether the drive for the X-Axis is enabled

    out_enable_drive_y (bool): Indicates whether the drive for the Y-Axis is enabled

    out_enable_drive_z (bool): Indicates whether the drive for the Z-Axis is enabled

#### get_linear_position_target

X.get_linear_position_target(accessor) -> (accessor=ConstraintInstanceAccessor, out_pos_target=Vector)
Gets the target position for the linear drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_pos_target (Vector): Target position

#### get_linear_soft_limit_params

X.get_linear_soft_limit_params(accessor) -> (accessor=ConstraintInstanceAccessor, soft_linear_limit=bool, linear_limit_stiffness=float, linear_limit_damping=float, linear_limit_restitution=float, linear_limit_contact_distance=float)
Gets Constraint Linear Soft Limit parameters

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query *

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query *

    soft_linear_limit (bool): True is the Linear limit is soft

    linear_limit_stiffness (float): Stiffness of the soft Linear limit. Only used when Soft limit is on ( positive value )

    linear_limit_damping (float): Damping of the soft Linear limit. Only used when Soft limit is on ( positive value )

    linear_limit_restitution (float): Controls the amount of bounce when the constraint is violated. A restitution value of 1 will bounce back with the same velocity the limit was hit. A value of 0 will stop dead.

    linear_limit_contact_distance (float): Determines how close to the limit we have to get before turning the joint on. Larger value will be more expensive, but will do a better job not violating constraints. A smaller value will be more efficient, but easier to violate.

#### get_linear_velocity_drive

X.get_linear_velocity_drive(accessor) -> (accessor=ConstraintInstanceAccessor, out_enable_drive_x=bool, out_enable_drive_y=bool, out_enable_drive_z=bool)
Gets whether linear velocity drive is enabled or not

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_enable_drive_x (bool): Indicates whether the drive for the X-Axis is enabled

    out_enable_drive_y (bool): Indicates whether the drive for the Y-Axis is enabled

    out_enable_drive_z (bool): Indicates whether the drive for the Z-Axis is enabled

#### get_linear_velocity_target

X.get_linear_velocity_target(accessor) -> (accessor=ConstraintInstanceAccessor, out_vel_target=Vector)
Gets the target velocity for the linear drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_vel_target (Vector): Target velocity

#### get_mass_conditioning_enabled

X.get_mass_conditioning_enabled(accessor) -> ConstraintInstanceAccessor or None

brief: Gets whether mass conditioning is enabled for the constraint.

Args:
    accessor (ConstraintInstanceAccessor): 

Returns:
    ConstraintInstanceAccessor or None: 

    accessor (ConstraintInstanceAccessor):

#### get_orientation_drive_slerp

X.get_orientation_drive_slerp(accessor) -> (accessor=ConstraintInstanceAccessor, out_enable_slerp=bool)
Gets whether the angular orientation slerp drive is enabled or not. Only relevant if the AngularDriveMode is set to SLERP

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_enable_slerp (bool): Indicates whether the SLERP drive should be enabled. Only relevant if the AngularDriveMode is set to SLERP

#### get_orientation_drive_twist_and_swing

X.get_orientation_drive_twist_and_swing(accessor) -> (accessor=ConstraintInstanceAccessor, out_enable_twist_drive=bool, out_enable_swing_drive=bool)
Gets whether angular orientation drive are enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    out_enable_twist_drive (bool): Indicates whether the drive for the twist axis is enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

    out_enable_swing_drive (bool): Indicates whether the drive for the swing axis is enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

#### get_parent_dominates

X.get_parent_dominates(accessor) -> ConstraintInstanceAccessor or None
Gets whether the parent body is not affected by it's child motion

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    ConstraintInstanceAccessor or None: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

#### get_projection_params

X.get_projection_params(accessor) -> (accessor=ConstraintInstanceAccessor, enable_projection=bool, projection_linear_alpha=float, projection_angular_alpha=float)
Gets projection parameters of the constraint

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to query

Returns:
    tuple: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to query

    enable_projection (bool): true to enable projection

    projection_linear_alpha (float): how much linear projection to apply in [0,1] range

    projection_angular_alpha (float): how much angular projection to apply in [0,1] range

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_angular_breakable

X.set_angular_breakable(accessor, angular_breakable, angular_break_threshold) -> ConstraintInstanceAccessor
Sets Constraint Angular Breakable properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    angular_breakable (bool): Whether it is possible to break the joint with angular force
    angular_break_threshold (float): Torque needed to break the joint

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_drive_mode

X.set_angular_drive_mode(accessor, drive_mode) -> ConstraintInstanceAccessor
Switches the angular drive mode between SLERP and Twist And Swing

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    drive_mode (AngularDriveMode): The angular drive mode to use. SLERP uses shortest spherical path, but will not work if any angular constraints are locked. Twist and Swing decomposes the path into the different angular degrees of freedom but may experience gimbal lock

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_drive_params

X.set_angular_drive_params(accessor, position_strength, velocity_strength, force_limit) -> ConstraintInstanceAccessor
Sets the drive params for the angular drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    position_strength (float): Positional strength for the drive (stiffness)
    velocity_strength (float): Velocity strength of the drive (damping)
    force_limit (float): Max force applied by the drive

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_limits

X.set_angular_limits(accessor, swing1_motion_type, swing1_limit_angle, swing2_motion_type, swing2_limit_angle, twist_motion_type, twist_limit_angle) -> ConstraintInstanceAccessor
Sets COnstraint Angular Motion Ranges

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    swing1_motion_type (AngularConstraintMotion): Type of swing motion ( first axis )
    swing1_limit_angle (float): Size of limit in degrees in [0, 180] range
    swing2_motion_type (AngularConstraintMotion): Type of swing motion ( second axis )
    swing2_limit_angle (float): Size of limit in degrees in [0, 180] range
    twist_motion_type (AngularConstraintMotion): Type of twist motion
    twist_limit_angle (float): Size of limit in degrees in [0, 180] range

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_orientation_target

X.set_angular_orientation_target(accessor, pos_target) -> ConstraintInstanceAccessor
Sets the target orientation for the angular drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    pos_target (Rotator): Target orientation

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_plasticity

X.set_angular_plasticity(accessor, angular_plasticity, angular_plasticity_threshold) -> ConstraintInstanceAccessor
Sets Constraint Angular Plasticity properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    angular_plasticity (bool): Whether it is possible to reset the target angle from the angular displacement
    angular_plasticity_threshold (float): Degrees needed to reset the rest state of the joint

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_soft_swing_limit_params

X.set_angular_soft_swing_limit_params(accessor, soft_swing_limit, swing_limit_stiffness, swing_limit_damping, swing_limit_restitution, swing_limit_contact_distance) -> ConstraintInstanceAccessor
Sets Constraint Angular Soft Swing Limit parameters

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change *
    soft_swing_limit (bool): True is the swing limit is soft
    swing_limit_stiffness (float): Stiffness of the soft swing limit. Only used when Soft limit is on ( positive value )
    swing_limit_damping (float): Damping of the soft swing limit. Only used when Soft limit is on ( positive value )
    swing_limit_restitution (float): Controls the amount of bounce when the constraint is violated. A restitution value of 1 will bounce back with the same velocity the limit was hit. A value of 0 will stop dead.
    swing_limit_contact_distance (float): Determines how close to the limit we have to get before turning the joint on. Larger value will be more expensive, but will do a better job not violating constraints. A smaller value will be more efficient, but easier to violate.

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change *

#### set_angular_soft_twist_limit_params

X.set_angular_soft_twist_limit_params(accessor, soft_twist_limit, twist_limit_stiffness, twist_limit_damping, twist_limit_restitution, twist_limit_contact_distance) -> ConstraintInstanceAccessor
Sets Constraint Angular Soft Twist Limit parameters

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change *
    soft_twist_limit (bool): True is the twist limit is soft
    twist_limit_stiffness (float): Stiffness of the soft Twist limit. Only used when Soft limit is on ( positive value )
    twist_limit_damping (float): Damping of the soft Twist limit. Only used when Soft limit is on ( positive value )
    twist_limit_restitution (float): Controls the amount of bounce when the constraint is violated. A restitution value of 1 will bounce back with the same velocity the limit was hit. A value of 0 will stop dead.
    twist_limit_contact_distance (float): Determines how close to the limit we have to get before turning the joint on. Larger value will be more expensive, but will do a better job not violating constraints. A smaller value will be more efficient, but easier to violate.

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change *

#### set_angular_velocity_drive_slerp

X.set_angular_velocity_drive_slerp(accessor, enable_slerp) -> ConstraintInstanceAccessor
Enables/Disables the angular velocity slerp drive. Only relevant if the AngularDriveMode is set to SLERP

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_slerp (bool): Indicates whether the SLERP drive should be enabled. Only relevant if the AngularDriveMode is set to SLERP

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_velocity_drive_twist_and_swing

X.set_angular_velocity_drive_twist_and_swing(accessor, enable_twist_drive, enable_swing_drive) -> ConstraintInstanceAccessor
Enables/Disables angular velocity twist and swing drive. Only relevant if the AngularDriveMode is set to Twist and Swing

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_twist_drive (bool): Indicates whether the drive for the twist axis should be enabled. Only relevant if the AngularDriveMode is set to Twist and Swing
    enable_swing_drive (bool): Indicates whether the drive for the swing axis should be enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_angular_velocity_target

X.set_angular_velocity_target(accessor, vel_target) -> ConstraintInstanceAccessor
Sets the target velocity for the angular drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    vel_target (Vector): Target velocity

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_contact_transfer_scale

X.set_contact_transfer_scale(accessor, contact_transfer_scale) -> ConstraintInstanceAccessor
Set Contact Transfer Scale

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    contact_transfer_scale (float): Set Contact Transfer Scale onto joints parent

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_disable_collision

X.set_disable_collision(accessor, disable_collision) -> ConstraintInstanceAccessor
Sets whether bodies attched to the constraint can collide or not

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    disable_collision (bool): true to disable collision between constrained bodies

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_linear_breakable

X.set_linear_breakable(accessor, linear_breakable, linear_break_threshold) -> ConstraintInstanceAccessor
Sets the Linear Breakable properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    linear_breakable (bool): Whether it is possible to break the joint with linear force
    linear_break_threshold (float): Force needed to break the joint

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_drive_params

X.set_linear_drive_params(accessor, position_strength, velocity_strength, force_limit) -> ConstraintInstanceAccessor
Sets the drive params for the linear drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    position_strength (float): Positional strength for the drive (stiffness)
    velocity_strength (float): Velocity strength of the drive (damping)
    force_limit (float): Max force applied by the drive

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_limits

X.set_linear_limits(accessor, x_motion, y_motion, z_motion, limit) -> ConstraintInstanceAccessor
Sets Constraint Linear Motion Ranges

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    x_motion (LinearConstraintMotion): Type of motion along the X axis
    y_motion (LinearConstraintMotion): Type of motion along the Y axis
    z_motion (LinearConstraintMotion): Type of motion along the Z axis
    limit (float): linear limit to apply to all axis

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_plasticity

X.set_linear_plasticity(accessor, linear_plasticity, linear_plasticity_threshold, plasticity_type) -> ConstraintInstanceAccessor
Sets Constraint Linear Plasticity properties

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    linear_plasticity (bool): Whether it is possible to reset the target position from the linear displacement
    linear_plasticity_threshold (float): Delta from target needed to reset the target joint
    plasticity_type (ConstraintPlasticityType): 

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_position_drive

X.set_linear_position_drive(accessor, enable_drive_x, enable_drive_y, enable_drive_z) -> ConstraintInstanceAccessor
Enables/Disables linear position drive

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_drive_x (bool): Indicates whether the drive for the X-Axis should be enabled
    enable_drive_y (bool): Indicates whether the drive for the Y-Axis should be enabled
    enable_drive_z (bool): Indicates whether the drive for the Z-Axis should be enabled

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_position_target

X.set_linear_position_target(accessor, pos_target) -> ConstraintInstanceAccessor
Sets the target position for the linear drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    pos_target (Vector): Target position

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_soft_limit_params

X.set_linear_soft_limit_params(accessor, soft_linear_limit, linear_limit_stiffness, linear_limit_damping, linear_limit_restitution, linear_limit_contact_distance) -> ConstraintInstanceAccessor
Sets Constraint Linear Soft Limit parameters

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change *
    soft_linear_limit (bool): True is the linear limit is soft
    linear_limit_stiffness (float): Stiffness of the soft linear limit. Only used when Soft limit is on ( positive value )
    linear_limit_damping (float): Damping of the soft linear limit. Only used when Soft limit is on ( positive value )
    linear_limit_restitution (float): Controls the amount of bounce when the constraint is violated. A restitution value of 1 will bounce back with the same velocity the limit was hit. A value of 0 will stop dead.
    linear_limit_contact_distance (float): Determines how close to the limit we have to get before turning the joint on. Larger value will be more expensive, but will do a better job not violating constraints. A smaller value will be more efficient, but easier to violate.

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change *

#### set_linear_velocity_drive

X.set_linear_velocity_drive(accessor, enable_drive_x, enable_drive_y, enable_drive_z) -> ConstraintInstanceAccessor
Enables/Disables linear velocity drive

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_drive_x (bool): Indicates whether the drive for the X-Axis should be enabled
    enable_drive_y (bool): Indicates whether the drive for the Y-Axis should be enabled
    enable_drive_z (bool): Indicates whether the drive for the Z-Axis should be enabled

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_linear_velocity_target

X.set_linear_velocity_target(accessor, vel_target) -> ConstraintInstanceAccessor
Sets the target velocity for the linear drive.

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    vel_target (Vector): Target velocity

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_mass_conditioning_enabled

X.set_mass_conditioning_enabled(accessor, enable_mass_conditioning) -> ConstraintInstanceAccessor

brief: Enable or disable mass conditioning for the constraint.

Args:
    accessor (ConstraintInstanceAccessor): 
    enable_mass_conditioning (bool): 

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor):

#### set_orientation_drive_slerp

X.set_orientation_drive_slerp(accessor, enable_slerp) -> ConstraintInstanceAccessor
Enables/Disables the angular orientation slerp drive. Only relevant if the AngularDriveMode is set to SLERP

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_slerp (bool): Indicates whether the SLERP drive should be enabled. Only relevant if the AngularDriveMode is set to SLERP

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_orientation_drive_twist_and_swing

X.set_orientation_drive_twist_and_swing(accessor, enable_twist_drive, enable_swing_drive) -> ConstraintInstanceAccessor
Enables/Disables angular orientation drive. Only relevant if the AngularDriveMode is set to Twist and Swing

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_twist_drive (bool): Indicates whether the drive for the twist axis should be enabled. Only relevant if the AngularDriveMode is set to Twist and Swing
    enable_swing_drive (bool): Indicates whether the drive for the swing axis should be enabled. Only relevant if the AngularDriveMode is set to Twist and Swing

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_parent_dominates

X.set_parent_dominates(accessor, parent_dominates) -> ConstraintInstanceAccessor
Sets whether the parent body is not affected by it's child motion

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    parent_dominates (bool): true to avoid the parent being affected by its child motion

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change

#### set_projection_params

X.set_projection_params(accessor, enable_projection, projection_linear_alpha, projection_angular_alpha) -> ConstraintInstanceAccessor
Sets projection parameters of the constraint

Args:
    accessor (ConstraintInstanceAccessor): Constraint accessor to change
    enable_projection (bool): true to enable projection
    projection_linear_alpha (float): how much linear projection to apply in [0,1] range
    projection_angular_alpha (float): how much angular projection to apply in [0,1] range

Returns:
    ConstraintInstanceAccessor: 

    accessor (ConstraintInstanceAccessor): Constraint accessor to change


---

## ControlRigBlueprintLibrary

Control Rig Blueprint Editor Library

**C++ Source:**

- **Plugin**: ControlRig
- **Module**: ControlRigEditor
- **File**: ControlRigBlueprintEditorLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### cast_to_control_rig_blueprint

X.cast_to_control_rig_blueprint(object) -> (branches=CastToControlRigBlueprintCases, as_control_rig_blueprint=ControlRigBlueprint)
Cast to Control Rig Blueprint

Args:
    object (Object): 

Returns:
    tuple: 

    branches (CastToControlRigBlueprintCases): 

    as_control_rig_blueprint (ControlRigBlueprint):

#### get_available_rig_units

X.get_available_rig_units() -> Array[Struct]
Get Available Rig Units

Returns:
    Array[Struct]:

#### get_controller

X.get_controller(rig_blueprint) -> RigVMController
Get Controller

Args:
    rig_blueprint (ControlRigBlueprint): 

Returns:
    RigVMController:

#### get_currently_open_rig_blueprints

X.get_currently_open_rig_blueprints() -> Array[ControlRigBlueprint]
Get Currently Open Rig Blueprints

Returns:
    Array[ControlRigBlueprint]:

#### get_hierarchy

X.get_hierarchy(rig_blueprint) -> RigHierarchy
Get Hierarchy

Args:
    rig_blueprint (ControlRigBlueprint): 

Returns:
    RigHierarchy:

#### get_hierarchy_controller

X.get_hierarchy_controller(rig_blueprint) -> RigHierarchyController
Get Hierarchy Controller

Args:
    rig_blueprint (ControlRigBlueprint): 

Returns:
    RigHierarchyController:

#### get_model

X.get_model(rig_blueprint) -> RigVMGraph
Get Model

Args:
    rig_blueprint (ControlRigBlueprint): 

Returns:
    RigVMGraph:

#### get_preview_mesh

X.get_preview_mesh(rig_blueprint) -> SkeletalMesh
Get Preview Mesh

Args:
    rig_blueprint (ControlRigBlueprint): 

Returns:
    SkeletalMesh:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### recompile_vm

X.recompile_vm(rig_blueprint) -> None
Recompile VM

Args:
    rig_blueprint (ControlRigBlueprint):

#### recompile_vm_if_required

X.recompile_vm_if_required(rig_blueprint) -> None
Recompile VMIf Required

Args:
    rig_blueprint (ControlRigBlueprint):

#### request_auto_vm_recompilation

X.request_auto_vm_recompilation(rig_blueprint) -> None
Request Auto VMRecompilation

Args:
    rig_blueprint (ControlRigBlueprint):

#### request_control_rig_init

X.request_control_rig_init(rig_blueprint) -> None
Request Control Rig Init

Args:
    rig_blueprint (ControlRigBlueprint):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_preview_mesh

X.set_preview_mesh(rig_blueprint, preview_mesh, mark_as_dirty=True) -> None
Set Preview Mesh

Args:
    rig_blueprint (ControlRigBlueprint): 
    preview_mesh (SkeletalMesh): 
    mark_as_dirty (bool):

#### setup_all_editor_menus

X.setup_all_editor_menus() -> None
Setup All Editor Menus


---

## DataflowBlueprintLibrary

Dataflow Blueprint Library

**C++ Source:**

- **Module**: DataflowEngine
- **File**: DataflowBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### evaluate_terminal_node_by_name

X.evaluate_terminal_node_by_name(dataflow, terminal_node_name, result_asset) -> None
Find a specific terminal node by name evaluate it using a specific UObject

Args:
    dataflow (Dataflow): 
    terminal_node_name (Name): 
    result_asset (Object):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## HealthSnapshotBlueprintLibrary

Health Snapshot Blueprint Library

**C++ Source:**

- **Module**: Engine
- **File**: HealthSnapshot.h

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

#### log_performance_snapshot

X.log_performance_snapshot(snapshot_title, reset_stats=True) -> None
Writes a snapshot to the log. Captures memory stats by default. Also captures performance stats if called after StartHealthSnapshotChart and before SopHealthSnapshotChart.

Args:
    snapshot_title (str): The name to be given to the new HealthSnapshot.
    reset_stats (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### start_performance_snapshots

X.start_performance_snapshots() -> None
Begins capturing FPS charts that can be used to include performance data in a HealthSnapshot. If snapshots are already running clears all accumulated performance data

#### stop_performance_snapshots

X.stop_performance_snapshots() -> None
Stops capturing FPS charts only if StartHealthSnapshotChart has first been called. Does nothing if FPS charts are not running. HealthSnapshots captured after this is called will not include performance stats.


---

## ImageWriteBlueprintLibrary

Function library containing utility methods for writing images on a global async queue

**C++ Source:**

- **Module**: ImageWriteQueue
- **File**: ImageWriteBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### export_to_disk

X.export_to_disk(texture, filename, options) -> None
Export the specified texture to disk

Args:
    texture (Texture): The texture or render target to export
    filename (str): The filename on disk to save as
    options (ImageWriteOptions): Parameters defining the various export options

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LayersBlueprintLibrary

Function library containing methods for interacting with editor layers

**C++ Source:**

- **Plugin**: ActorLayerUtilities
- **Module**: ActorLayerUtilities
- **File**: ActorLayerUtilities.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_actor_to_layer

X.add_actor_to_layer(actor, layer) -> None
Adds the actor to the specified layer

Args:
    actor (Actor): 
    layer (ActorLayer):

#### get_actors

X.get_actors(world_context_object, actor_layer) -> Array[Actor]
Get all the actors in this layer

Args:
    world_context_object (Object): 
    actor_layer (ActorLayer): 

Returns:
    Array[Actor]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### remove_actor_from_layer

X.remove_actor_from_layer(actor, layer) -> None
Removes the actor from the specified layer

Args:
    actor (Actor): 
    layer (ActorLayer):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LightWeightInstanceBlueprintFunctionLibrary

Light Weight Instance Blueprint Function Library

**C++ Source:**

- **Module**: Engine
- **File**: LightWeightInstanceBlueprintFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_actor_to_light_weight_instance

X.convert_actor_to_light_weight_instance(actor) -> ActorInstanceHandle
Returns a handle to the light weight representation and destroys Actor if successful; Returns a handle to Actor otherwise

Args:
    actor (Actor): 

Returns:
    ActorInstanceHandle:

#### create_new_light_weight_instance

X.create_new_light_weight_instance(actor_class, transform, layer, world) -> ActorInstanceHandle
Returns a handle to a new light weight instance that represents an object of type ActorClass

Args:
    actor_class (type(Class)): 
    transform (Transform): 
    layer (DataLayerInstance): 
    world (World): 

Returns:
    ActorInstanceHandle:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PhysicsObjectBlueprintLibrary

Physics Object Blueprint Library

**C++ Source:**

- **Module**: Engine
- **File**: PhysicsObjectBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### apply_radial_impulse

X.apply_radial_impulse(component, origin, radius, strength, falloff, apply_strain) -> None
Apply Radial Impulse

Args:
    component (PrimitiveComponent): 
    origin (Vector): 
    radius (float): 
    strength (float): 
    falloff (RadialImpulseFalloff): 
    apply_strain (bool):

#### extract_closest_physics_object_results

X.extract_closest_physics_object_results(result) -> Name or None
Extract Closest Physics Object Results

Args:
    result (ClosestPhysicsObjectResult): 

Returns:
    Name or None: 

    out_name (Name):

#### get_closest_physics_object_from_world_location

X.get_closest_physics_object_from_world_location(component, world_location) -> ClosestPhysicsObjectResult
Get Closest Physics Object from World Location

Args:
    component (PrimitiveComponent): 
    world_location (Vector): 

Returns:
    ClosestPhysicsObjectResult:

#### get_physics_object_world_transform

X.get_physics_object_world_transform(component, bone_name) -> Transform
Get Physics Object World Transform

Args:
    component (PrimitiveComponent): 
    bone_name (Name): 

Returns:
    Transform:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PluginBlueprintLibrary

A function library of utilities for querying information about plugins.

**C++ Source:**

- **Module**: Engine
- **File**: PluginBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_additional_plugin_search_paths

X.get_additional_plugin_search_paths() -> Array[str]
Get the list of extra directories that are recursively searched for
plugins (aside from the engine and project plugin directories).

Returns:
    Array[str]: The additional filesystem plugin search paths.

#### get_additional_project_plugin_search_paths

X.get_additional_project_plugin_search_paths() -> Array[str]
Get the list of extra directories added by the project that are
recursively searched for plugins.

Returns:
    Array[str]: The additional project filesystem plugin search paths.

#### get_enabled_plugin_names

X.get_enabled_plugin_names() -> Array[str]
Get the names of all enabled plugins.

Returns:
    Array[str]: The names of all enabled plugins.

#### get_plugin_base_dir

X.get_plugin_base_dir(plugin_name) -> str or None
Get the filesystem path to a plugin's base directory.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin base directory filesystem path was stored in OutBaseDir, or false otherwise

    out_base_dir (str): Filesystem path to the plugin's base directory, if found

#### get_plugin_content_dir

X.get_plugin_content_dir(plugin_name) -> str or None
Get the filesystem path to a plugin's content directory.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin content directory filesystem path was stored in OutContentDir, or false otherwise

    out_content_dir (str): Filesystem path to the plugin's content directory, if found

#### get_plugin_description

X.get_plugin_description(plugin_name) -> str or None
Get the description of a plugin.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin's description was stored in OutDescription, or false otherwise

    out_description (str): Description of the plugin, if found

#### get_plugin_descriptor_file_path

X.get_plugin_descriptor_file_path(plugin_name) -> str or None
Get the filesystem path to a plugin's descriptor.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin descriptor filesystem path was stored in OutFilePath, or false otherwise

    out_file_path (str): Filesystem path to the plugin's descriptor, if found

#### get_plugin_editor_custom_virtual_path

X.get_plugin_editor_custom_virtual_path(plugin_name) -> str or None
Get the editor custom virtual path of a plugin.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin's editor custom virtual path was stored in OutVirtualPath, or false otherwise

    out_virtual_path (str): Editor custom virtual path of the plugin, if found

#### get_plugin_mounted_asset_path

X.get_plugin_mounted_asset_path(plugin_name) -> str or None
Get the virtual root path for assets in a plugin.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin's virtual root path was stored in OutAssetPath, or false otherwise

    out_asset_path (str): Virtual root path for the plugin's assets, if found

#### get_plugin_name_for_object_path

X.get_plugin_name_for_object_path(object_path) -> str or None
Get the name of the plugin containing an object.

Args:
    object_path (SoftObjectPath): Path to the object

Returns:
    str or None: true if the object is contained within a plugin and the plugin name was stored in OutPluginName, or false otherwise

    out_plugin_name (str): Name of the plugin containing the object, if found

#### get_plugin_version

X.get_plugin_version(plugin_name) -> int32 or None
Get the version number of a plugin.

Args:
    plugin_name (str): Name of the plugin

Returns:
    int32 or None: true if the named plugin was found and the plugin's version number was stored in OutVersion, or false otherwise

    out_version (int32): Version number of the plugin, if found

#### get_plugin_version_name

X.get_plugin_version_name(plugin_name) -> str or None
Get the version name of a plugin.

Args:
    plugin_name (str): Name of the plugin

Returns:
    str or None: true if the named plugin was found and the plugin's version name was stored in OutVersionName, or false otherwise

    out_version_name (str): Version name of the plugin, if found

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_plugin_mounted

X.is_plugin_mounted(plugin_name) -> bool
Determine whether a plugin is mounted.

Args:
    plugin_name (str): Name of the plugin

Returns:
    bool: true if the named plugin is mounted, or false otherwise

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ResonanceAudioBlueprintFunctionLibrary

Resonance Audio Blueprint Function Library

**C++ Source:**

- **Plugin**: ResonanceAudio
- **Module**: ResonanceAudio
- **File**: ResonanceAudioBlueprintFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_global_reverb_preset

X.get_global_reverb_preset() -> ResonanceAudioReverbPluginPreset
This function retrieves the Global Reverb Preset for Resonance Audio

Returns:
    ResonanceAudioReverbPluginPreset:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_global_reverb_preset

X.set_global_reverb_preset(preset) -> None
This function overrides the Global Reverb Preset for Resonance Audio

Args:
    preset (ResonanceAudioReverbPluginPreset):


---

## SubobjectDataBlueprintFunctionLibrary

A function library with wrappers around the getter/setter functions for FSubobjectData
that will make it easier to use within blueprint contexts.

**C++ Source:**

- **Module**: SubobjectDataInterface
- **File**: SubobjectDataBlueprintFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### can_copy

X.can_copy(data) -> bool


Args:
    data (SubobjectData): 

Returns:
    bool: Whether or not this object represents a subobject that can be copied

#### can_delete

X.can_delete(data) -> bool


Args:
    data (SubobjectData): 

Returns:
    bool: Whether or not this object represents a subobject that can be deleted

#### can_duplicate

X.can_duplicate(data) -> bool


Args:
    data (SubobjectData): 

Returns:
    bool: Whether or not this object represents a subobject that can be duplicated

#### can_edit

X.can_edit(data) -> bool


Args:
    data (SubobjectData): 

Returns:
    bool: Whether or not we can edit properties for this subobject

#### can_rename

X.can_rename(data) -> bool
Can Rename

Args:
    data (SubobjectData): 

Returns:
    bool:

#### can_reparent

X.can_reparent(data) -> bool


Args:
    data (SubobjectData): 

Returns:
    bool: Whether or not this object represents a subobject that can be reparented to other subobjects based on its context.

#### get_blueprint

x.get_blueprint(data) -> Blueprint
Get Blueprint

Args:
    data (SubobjectData): 

Returns:
    Blueprint:

#### get_data

X.get_data(data_handle) -> SubobjectData
Get Data

Args:
    data_handle (SubobjectDataHandle): 

Returns:
    SubobjectData: 

    out_data (SubobjectData):

#### get_display_name

x.get_display_name(data) -> Text
Get Display Name

Args:
    data (SubobjectData): 

Returns:
    Text:

#### get_handle

X.get_handle(data) -> SubobjectDataHandle


Args:
    data (SubobjectData): 

Returns:
    SubobjectDataHandle: 

    out_handle (SubobjectDataHandle):

#### get_object

X.get_object(data, even_if_pending_kill=False) -> Object
Get Object

Args:
    data (SubobjectData): 
    even_if_pending_kill (bool): 

Returns:
    Object:

#### get_object_for_blueprint

X.get_object_for_blueprint(data, blueprint) -> Object
Get Object for Blueprint

Args:
    data (SubobjectData): 
    blueprint (Blueprint): 

Returns:
    Object:

#### get_variable_name

X.get_variable_name(data) -> Name
Get Variable Name

Args:
    data (SubobjectData): 

Returns:
    Name:

#### is_actor

X.is_actor(data) -> bool
Is Actor

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_attached_to

X.is_attached_to(data, handle) -> bool
Is Attached To

Args:
    data (SubobjectData): 
    handle (SubobjectDataHandle): 

Returns:
    bool:

#### is_child_actor

X.is_child_actor(data) -> bool
Is Child Actor

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_component

X.is_component(data) -> bool
Returns true if this subobject is a component.

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_default_scene_root

X.is_default_scene_root(data) -> bool
Is Default Scene Root

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_handle_valid

X.is_handle_valid(data_handle) -> bool
Is Handle Valid

Args:
    data_handle (SubobjectDataHandle): 

Returns:
    bool:

#### is_inherited_component

X.is_inherited_component(data) -> bool
Is Inherited Component

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_instanced_actor

X.is_instanced_actor(data) -> bool
Is Instanced Actor

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_instanced_component

X.is_instanced_component(data) -> bool
Is Instanced Component

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_native_component

X.is_native_component(data) -> bool
Is Native Component

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_root_actor

X.is_root_actor(data) -> bool
Is Root Actor

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_root_component

X.is_root_component(data) -> bool
Is Root Component

Args:
    data (SubobjectData): 

Returns:
    bool:

#### is_scene_component

X.is_scene_component(data) -> bool
Is Scene Component

Args:
    data (SubobjectData): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## SynthesisUtilitiesBlueprintFunctionLibrary

Synthesis Utilities Blueprint Function Library
A library of synthesis related functions for use in Blueprints

**C++ Source:**

- **Plugin**: Synthesis
- **Module**: Synthesis
- **File**: SynthesisBlueprintUtilities.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_linear_frequency

X.get_linear_frequency(log_frequency_value, domain_min, domain_max, range_min, range_max) -> float
Returns the log frequency of the input value. Maps linear domain and range values to log output (good for linear slider controlling frequency)

Args:
    log_frequency_value (float): 
    domain_min (float): 
    domain_max (float): 
    range_min (float): 
    range_max (float): 

Returns:
    float:

#### get_log_frequency

X.get_log_frequency(linear_value, domain_min, domain_max, range_min, range_max) -> float
Returns the log frequency of the input value. Maps linear domain and range values to log output (good for linear slider controlling frequency)

Args:
    linear_value (float): 
    domain_min (float): 
    domain_max (float): 
    range_min (float): 
    range_max (float): 

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TakeRecorderBlueprintLibrary

Take Recorder Blueprint Library

**C++ Source:**

- **Plugin**: Takes
- **Module**: TakeRecorder
- **File**: TakeRecorderBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### cancel_recording

X.cancel_recording() -> None
Cancel recording if there is a recorder currently active

#### get_active_recorder

X.get_active_recorder() -> TakeRecorder
Retrieve the currently active recorder, or None if there none are active

Returns:
    TakeRecorder:

#### get_default_parameters

X.get_default_parameters() -> TakeRecorderParameters
Get the default recorder parameters according to the project and user settings

Returns:
    TakeRecorderParameters:

#### get_take_recorder_panel

X.get_take_recorder_panel() -> TakeRecorderPanel
Get the currently open take recorder panel, if one is open

Returns:
    TakeRecorderPanel:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_recording

X.is_recording() -> bool
Check whether a recording is currently active

Returns:
    bool:

#### is_take_recorder_enabled

X.is_take_recorder_enabled() -> bool
Is the Take Recorder enabled in the build

Returns:
    bool:

#### open_take_recorder_panel

X.open_take_recorder_panel() -> TakeRecorderPanel
Get the currently open take recorder panel, if one is open, opening a new one if not

Returns:
    TakeRecorderPanel:

#### set_default_parameters

X.set_default_parameters(default_parameters) -> None
Set the default recorder parameters

Args:
    default_parameters (TakeRecorderParameters):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_on_take_recorder_cancelled

X.set_on_take_recorder_cancelled(on_take_recorder_cancelled) -> None
Called when take recording is cancelled.

Args:
    on_take_recorder_cancelled (OnTakeRecorderCancelled):

#### set_on_take_recorder_finished

X.set_on_take_recorder_finished(on_take_recorder_finished) -> None
Called when take recording finishes.

Args:
    on_take_recorder_finished (OnTakeRecorderFinished):

#### set_on_take_recorder_marked_frame_added

X.set_on_take_recorder_marked_frame_added(on_take_recorder_marked_frame_added) -> None
Called when a marked frame is added.

Args:
    on_take_recorder_marked_frame_added (OnTakeRecorderMarkedFrameAdded):

#### set_on_take_recorder_panel_changed

X.set_on_take_recorder_panel_changed(on_take_recorder_panel_changed) -> None
Called when a Take Panel is constructed or destroyed.

Args:
    on_take_recorder_panel_changed (OnTakeRecorderPanelChanged):

#### set_on_take_recorder_pre_initialize

X.set_on_take_recorder_pre_initialize(on_take_recorder_pre_initialize) -> None
Called before initialization occurs (ie. when the recording button is pressed and before the countdown starts)

Args:
    on_take_recorder_pre_initialize (OnTakeRecorderPreInitialize):

#### set_on_take_recorder_started

X.set_on_take_recorder_started(on_take_recorder_started) -> None
Called when take recording starts.

Args:
    on_take_recorder_started (OnTakeRecorderStarted):

#### set_on_take_recorder_stopped

X.set_on_take_recorder_stopped(on_take_recorder_stopped) -> None
Called when take recording is stopped.

Args:
    on_take_recorder_stopped (OnTakeRecorderStopped):

#### start_recording

X.start_recording(level_sequence, sources, meta_data, parameters) -> TakeRecorder
Start a new recording using the specified parameters. Will fail if a recording is currently in progress

Args:
    level_sequence (LevelSequence): The base level sequence to use for the recording. Will be played back during the recording and duplicated to create the starting point for the resulting asset.
    sources (TakeRecorderSources): The sources to use for the recording
    meta_data (TakeMetaData): Meta-data pertaining to this recording, duplicated into the resulting recorded sequence
    parameters (TakeRecorderParameters): Configurable parameters for this recorder instance

Returns:
    TakeRecorder: The recorder responsible for the recording, or None if a a recording could not be started

#### stop_recording

X.stop_recording() -> None
Stop recording if there is a recorder currently active


---

## TakesCoreBlueprintLibrary

Takes Core Blueprint Library

**C++ Source:**

- **Plugin**: Takes
- **Module**: TakesCore
- **File**: TakesCoreBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### compute_next_take_number

X.compute_next_take_number(slate) -> int32
Compute the next unused sequential take number for the specified slate

Args:
    slate (str): 

Returns:
    int32:

#### find_takes

X.find_takes(slate, take_number=0) -> Array[AssetData]
Find all the existing takes that were recorded with the specified slate

Args:
    slate (str): The slate to filter by
    take_number (int32): The take number to filter by. <=0 denotes all takes

Returns:
    Array[AssetData]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_on_take_recorder_slate_changed

X.set_on_take_recorder_slate_changed(on_take_recorder_slate_changed) -> None
Called when the slate is changed.

Args:
    on_take_recorder_slate_changed (OnTakeRecorderSlateChanged):

#### set_on_take_recorder_take_number_changed

X.set_on_take_recorder_take_number_changed(on_take_recorder_take_number_changed) -> None
Called when the take number is changed.

Args:
    on_take_recorder_take_number_changed (OnTakeRecorderTakeNumberChanged):


---

## WidgetBlueprint

The widget blueprint enables extending UUserWidget the user extensible UWidget.

**C++ Source:**

- **Module**: UMGEditor
- **File**: WidgetBlueprint.h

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

## WorldPartitionBlueprintLibrary

World Partition Blueprint Library

**C++ Source:**

- **Module**: Engine
- **File**: WorldPartitionBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_actor_descs

X.get_actor_descs() -> Array[ActorDesc] or None
Gets all the actor descriptors into the provided array, recursing into actor containers.

Returns:
    Array[ActorDesc] or None: True if the operation was successful.

    out_actor_descs (Array[ActorDesc]):

#### get_data_layer_manager

X.get_data_layer_manager(world_context_object) -> DataLayerManager
Returns the Data Layer Manager for this object.

Args:
    world_context_object (Object): 

Returns:
    DataLayerManager:

#### get_editor_world_bounds

X.get_editor_world_bounds() -> Box
Gets the editor world bounds, which includes all actor descriptors.

Returns:
    Box: The editor world bounds.

#### get_intersecting_actor_descs

X.get_intersecting_actor_descs(box) -> Array[ActorDesc] or None
Gets all the actor descriptors intersecting the provided box into the provided array, recursing into actor containers.

Args:
    box (Box): 

Returns:
    Array[ActorDesc] or None: True if the operation was successful.

    out_actor_descs (Array[ActorDesc]):

#### get_runtime_world_bounds

X.get_runtime_world_bounds() -> Box
Gets the runtime world bounds, which only includes actor descriptors that aren't editor only.

Returns:
    Box: The runtime world bounds.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### load_actors

X.load_actors(actors_to_load) -> None
Load actors

Args:
    actors_to_load (Array[Guid]):

#### pin_actors

X.pin_actors(actors_to_pin) -> None
Pin actors

Args:
    actors_to_pin (Array[Guid]):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### unload_actors

X.unload_actors(actors_to_unload) -> None
Unload actors

Args:
    actors_to_unload (Array[Guid]):

#### unpin_actors

X.unpin_actors(actors_to_unpin) -> None
Unpin actors

Args:
    actors_to_unpin (Array[Guid]):


---
