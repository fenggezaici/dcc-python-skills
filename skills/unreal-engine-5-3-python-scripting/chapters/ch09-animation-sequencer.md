# Animation & Sequencer

## AnimExecutionContextLibrary

Exposes operations to be performed on anim node contexts

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: AnimExecutionContextLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_component_space_pose_context

X.convert_to_component_space_pose_context(context) -> (AnimComponentSpacePoseContext, result=AnimExecutionContextConversionResult)
Convert to a component space pose context

Args:
    context (AnimExecutionContext): 

Returns:
    AnimExecutionContextConversionResult: 

    result (AnimExecutionContextConversionResult):

#### convert_to_initialization_context

X.convert_to_initialization_context(context) -> (AnimInitializationContext, result=AnimExecutionContextConversionResult)
Convert to an initialization context

Args:
    context (AnimExecutionContext): 

Returns:
    AnimExecutionContextConversionResult: 

    result (AnimExecutionContextConversionResult):

#### convert_to_pose_context

X.convert_to_pose_context(context) -> (AnimPoseContext, result=AnimExecutionContextConversionResult)
Convert to a pose context

Args:
    context (AnimExecutionContext): 

Returns:
    AnimExecutionContextConversionResult: 

    result (AnimExecutionContextConversionResult):

#### convert_to_update_context

X.convert_to_update_context(context) -> (AnimUpdateContext, result=AnimExecutionContextConversionResult)
Convert to an update context

Args:
    context (AnimExecutionContext): 

Returns:
    AnimExecutionContextConversionResult: 

    result (AnimExecutionContextConversionResult):

#### get_anim_instance

X.get_anim_instance(context) -> AnimInstance
Get the anim instance that hosts this context

Args:
    context (AnimExecutionContext): 

Returns:
    AnimInstance:

#### get_current_weight

X.get_current_weight(context) -> float
Get the current weight of this branch of the graph

Args:
    context (AnimUpdateContext): 

Returns:
    float:

#### get_delta_time

X.get_delta_time(context) -> float
Get the current delta time in seconds

Args:
    context (AnimUpdateContext): 

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AnimGraphLibrary

A library of the most common animation blueprint functions.

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: KismetAnimationLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### calculate_direction

X.calculate_direction(velocity, base_rotation) -> float
Returns degree of the angle between Velocity and Rotation forward vector
The range of return will be from [-180, 180]. Useful for feeding directional blendspaces.

Args:
    velocity (Vector): The velocity to use as direction relative to BaseRotation
    base_rotation (Rotator): The base rotation, e.g. of a pawn

Returns:
    float:

#### calculate_velocity_from_position_history

X.calculate_velocity_from_position_history(delta_seconds, position, history, number_of_samples=16, velocity_min=0.000000, velocity_max=128.000000) -> (float, history=PositionHistory)
This function calculates the velocity of a position changing over time.
You need to hook up a valid PositionHistory variable to this for storage.

Args:
    delta_seconds (float): The time passed in seconds
    position (Vector): The position to track over time.
    history (PositionHistory): The history to use for storage.
    number_of_samples (int32): The number of samples to use for the history. The higher the number of samples - the smoother the velocity changes.
    velocity_min (float): The minimum velocity to use for normalization (if both min and max are set to 0, normalization is turned off)
    velocity_max (float): The maximum velocity to use for normalization (if both min and max are set to 0, normalization is turned off)

Returns:
    PositionHistory: 

    history (PositionHistory): The history to use for storage.

#### calculate_velocity_from_sockets

X.calculate_velocity_from_sockets(delta_seconds, component, socket_or_bone_name, reference_socket_or_bone, socket_space, offset_in_bone_space, history, number_of_samples=16, velocity_min=0.000000, velocity_max=128.000000, easing_type, custom_curve) -> (float, history=PositionHistory)
This function calculates the velocity of an offset position on a bone / socket over time.
The bone's / socket's motion can be expressed within a reference frame (another bone / socket).
You need to hook up a valid PositionHistory variable to this for storage.

Args:
    delta_seconds (float): The time passed in seconds
    component (SkeletalMeshComponent): The skeletal component to look for the bones / sockets
    socket_or_bone_name (Name): The name of the bone / socket to track.
    reference_socket_or_bone (Name): The name of the bone / socket to use as a frame of reference (or None if no frame of reference == world space).
    socket_space (RelativeTransformSpace): The space to use for the two sockets / bones
    offset_in_bone_space (Vector): The relative position in the space of the bone / socket to track over time.
    history (PositionHistory): The history to use for storage.
    number_of_samples (int32): The number of samples to use for the history. The higher the number of samples - the smoother the velocity changes.
    velocity_min (float): The minimum velocity to use for normalization (if both min and max are set to 0, normalization is turned off)
    velocity_max (float): The maximum velocity to use for normalization (if both min and max are set to 0, normalization is turned off)
    easing_type (EasingFuncType): The easing function to use
    custom_curve (RuntimeFloatCurve): The curve to use if the easing type is "Custom"

Returns:
    PositionHistory: 

    history (PositionHistory): The history to use for storage.

#### direction_between_sockets

X.direction_between_sockets(component, socket_or_bone_name_from, socket_or_bone_name_to) -> Vector
Computes the direction between two bones / sockets.

Args:
    component (SkeletalMeshComponent): The skeletal component to look for the sockets / bones within
    socket_or_bone_name_from (Name): The name of the first socket / bone
    socket_or_bone_name_to (Name): The name of the second socket / bone

Returns:
    Vector:

#### distance_between_sockets

X.distance_between_sockets(component, socket_or_bone_name_a, socket_space_a, socket_or_bone_name_b, socket_space_b, remap_range=False, range_min, range_max, out_range_min, out_range_max) -> float
Computes the distance between two bones / sockets and can remap the range.

Args:
    component (SkeletalMeshComponent): The skeletal component to look for the sockets / bones within
    socket_or_bone_name_a (Name): The name of the first socket / bone
    socket_space_a (RelativeTransformSpace): The space for the first socket / bone
    socket_or_bone_name_b (Name): The name of the second socket / bone
    socket_space_b (RelativeTransformSpace): The space for the second socket / bone
    remap_range (bool): If set to true, the distance will be remapped using the range parameters
    range_min (float): The minimum for the input range (commonly == 0.0)
    range_max (float): The maximum for the input range (the max expected distance)
    out_range_min (float): The minimum for the output range (commonly == 0.0)
    out_range_max (float): The maximum for the output range (commonly == 1.0)

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### k2_end_profiling_timer

X.k2_end_profiling_timer(log=True, log_prefix="") -> float
This function ends measuring a profiling bracket and optionally logs the result
result: The time spent in milliseconds

Args:
    log (bool): If set to true the result is logged to the OutputLog
    log_prefix (str): A prefix to use for the log

Returns:
    float:

#### k2_start_profiling_timer

X.k2_start_profiling_timer() -> None
This function starts measuring the time for a profiling bracket

#### look_at

X.look_at(current_transform, target_position, look_at_vector, use_up_vector=False, up_vector, clamp_cone_in_degree) -> Transform
Computes the transform which is "looking" at target position with a local axis.

Args:
    current_transform (Transform): The input transform to modify
    target_position (Vector): The position this transform should look at
    look_at_vector (Vector): The local vector to align with the target
    use_up_vector (bool): If set to true the lookat will also perform a twist rotation
    up_vector (Vector): The position to use for the upvector target (only used is bUseUpVector is turned on)
    clamp_cone_in_degree (float): A limit for only allowing the lookat to rotate as much as defined by the float value

Returns:
    Transform:

#### make_float_from_perlin_noise

X.make_float_from_perlin_noise(value, range_out_min, range_out_max) -> float
This function creates perlin noise for a single float and then range map to RangeOut

Args:
    value (float): The input value for the noise function
    range_out_min (float): The minimum for the output range
    range_out_max (float): The maximum for the output range

Returns:
    float:

#### make_vector_from_perlin_noise

X.make_vector_from_perlin_noise(x, y, z, range_out_min_x=-1.000000, range_out_max_x=1.000000, range_out_min_y=-1.000000, range_out_max_y=1.000000, range_out_min_z=-1.000000, range_out_max_z=1.000000) -> Vector
This function creates perlin noise from input X, Y, Z, and then range map to RangeOut, and out put to OutX, OutY, OutZ

Args:
    x (float): The x component for the input position of the noise
    y (float): The y component for the input position of the noise
    z (float): The z component for the input position of the noise
    range_out_min_x (float): The minimum for the output range for the x component
    range_out_max_x (float): The maximum for the output range for the x component
    range_out_min_y (float): The minimum for the output range for the y component
    range_out_max_y (float): The maximum for the output range for the y component
    range_out_min_z (float): The minimum for the output range for the z component
    range_out_max_z (float): The maximum for the output range for the z component

Returns:
    Vector:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### two_bone_ik

X.two_bone_ik(root_pos, joint_pos, end_pos, joint_target, effector, allow_stretching=False, start_stretch_ratio=1.000000, max_stretch_scale=1.200000) -> (out_joint_pos=Vector, out_end_pos=Vector)
Computes the transform for two bones using inverse kinematics.

Args:
    root_pos (Vector): The input root position of the two bone chain
    joint_pos (Vector): The input center (elbow) position of the two bone chain
    end_pos (Vector): The input end (wrist) position of the two bone chain
    joint_target (Vector): The IK target for the write to reach
    effector (Vector): The position of the target effector for the IK Chain.
    allow_stretching (bool): If set to true the bones are allowed to stretch
    start_stretch_ratio (float): The ratio at which the bones should start to stretch. The higher the value, the later the stretching wil start.
    max_stretch_scale (float): The maximum multiplier for the stretch to reach.

Returns:
    tuple: 

    out_joint_pos (Vector): The resulting position for the center (elbow)

    out_end_pos (Vector): The resulting position for the end (wrist)


---

## AnimPoseExtensions

Script exposed functionality for populating, retrieving data from and setting data on FAnimPose

**C++ Source:**

- **Module**: AnimationBlueprintLibrary
- **File**: AnimPose.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### evaluate_animation_blueprint_with_input_pose

X.evaluate_animation_blueprint_with_input_pose(input_pose, target_skeletal_mesh, animation_blueprint) -> AnimPose
Evaluates an Animation Blueprint instance, using the provided Anim Pose and its Input Pose value, generating a valid Anim Pose using the result. Warning this function may cause performance issues.

Args:
    input_pose (AnimPose): Anim Pose used to populate the input pose node value inside of the Animation Blueprint
    target_skeletal_mesh (SkeletalMesh): USkeletalMesh object used as the target skeletal mesh, should have same USkeleton as InputPose and Animation Blueprint
    animation_blueprint (AnimBlueprint): Animation Blueprint to generate an AnimInstance with, used to evaluate the output Anim Pose

Returns:
    AnimPose: 

    out_pose (AnimPose): Anim pose to hold the data from evaluating the Animation Blueprint instance

#### get_anim_pose_at_frame

X.get_anim_pose_at_frame(animation_sequence_base, frame_index, evaluation_options) -> AnimPose
Evaluates an Animation Sequence Base to generate a valid Anim Pose instance

Args:
    animation_sequence_base (AnimSequenceBase): Animation sequence base to evaluate the pose from
    frame_index (int32): Exact frame at which the pose should be evaluated
    evaluation_options (AnimPoseEvaluationOptions): Options determining the way the pose should be evaluated

Returns:
    AnimPose: 

    pose (AnimPose): Anim Pose to hold the evaluated data

#### get_anim_pose_at_time

X.get_anim_pose_at_time(animation_sequence_base, time, evaluation_options) -> AnimPose
Evaluates an Animation Sequence Base to generate a valid Anim Pose instance

Args:
    animation_sequence_base (AnimSequenceBase): Animation sequence base to evaluate the pose from
    time (double): Time at which the pose should be evaluated
    evaluation_options (AnimPoseEvaluationOptions): Options determining the way the pose should be evaluated

Returns:
    AnimPose: 

    pose (AnimPose): Anim Pose to hold the evaluated data

#### get_bone_names

X.get_bone_names(pose) -> Array[Name]
Returns an array of bone names contained by the pose

Args:
    pose (AnimPose): Anim Pose to retrieve the names from

Returns:
    Array[Name]: 

    bones (Array[Name]): Array to be populated with the bone names

#### get_bone_pose

X.get_bone_pose(pose, bone_name, space=AnimPoseSpaces.LOCAL) -> Transform
Retrieves the transform for the provided bone name from a pose

Args:
    pose (AnimPose): Anim Pose to retrieve the transform from
    bone_name (Name): Name of the bone to retrieve
    space (AnimPoseSpaces): Space in which the transform should be retrieved

Returns:
    Transform: Transform in requested space for bone if found, otherwise return identity transform

#### get_curve_names

X.get_curve_names(pose) -> Array[Name]
Returns an array of curve names contained by the pose

Args:
    pose (AnimPose): Anim Pose to retrieve the names from

Returns:
    Array[Name]: 

    curves (Array[Name]): Array to be populated with the curve names

#### get_curve_weight

X.get_curve_weight(pose, curve_name) -> float
Returns the weight of an evaluated curve - if found

Args:
    pose (AnimPose): Anim Pose to retrieve the value from
    curve_name (Name): Curve to retrieve the weight value for

Returns:
    float: Curve weight value, if found - 0.f otherwise

#### get_ref_bone_pose

X.get_ref_bone_pose(pose, bone_name, space=AnimPoseSpaces.LOCAL) -> Transform
Retrieves the reference pose transform for the provided bone name

Args:
    pose (AnimPose): Anim Pose to retrieve the transform from
    bone_name (Name): Name of the bone to retrieve
    space (AnimPoseSpaces): Space in which the transform should be retrieved

Returns:
    Transform: Transform in requested space for bone if found, otherwise return identity transform

#### get_ref_pose_relative_transform

X.get_ref_pose_relative_transform(pose, from_bone_name, to_bone_name, space=AnimPoseSpaces.LOCAL) -> Transform
Retrieves the relative transform for the reference pose between the two provided bone names

Args:
    pose (AnimPose): Anim Pose to retrieve the transform from
    from_bone_name (Name): Name of the bone to retrieve the transform relative from
    to_bone_name (Name): Name of the bone to retrieve the transform relative to
    space (AnimPoseSpaces): Space in which the transform should be retrieved

Returns:
    Transform: Relative transform in requested space for bone if found, otherwise return identity transform

#### get_reference_pose

X.get_reference_pose(skeleton) -> AnimPose
Populates an Anim Pose with the reference poses stored for the provided USkeleton

Args:
    skeleton (Skeleton): USkeleton object to retrieve the reference pose from

Returns:
    AnimPose: 

    out_pose (AnimPose): Anim pose to hold the reference pose

#### get_relative_to_ref_pose_transform

X.get_relative_to_ref_pose_transform(pose, bone_name, space=AnimPoseSpaces.LOCAL) -> Transform
Retrieves the relative transform between reference and animated bone transform

Args:
    pose (AnimPose): Anim Pose to retrieve the transform from
    bone_name (Name): Name of the bone to retrieve the relative transform for
    space (AnimPoseSpaces): Space in which the transform should be retrieved

Returns:
    Transform: Relative transform in requested space for bone if found, otherwise return identity transform

#### get_relative_transform

X.get_relative_transform(pose, from_bone_name, to_bone_name, space=AnimPoseSpaces.LOCAL) -> Transform
Retrieves the relative transform between the two provided bone names

Args:
    pose (AnimPose): Anim Pose to retrieve the transform from
    from_bone_name (Name): Name of the bone to retrieve the transform relative from
    to_bone_name (Name): Name of the bone to retrieve the transform relative to
    space (AnimPoseSpaces): Space in which the transform should be retrieved

Returns:
    Transform: Relative transform in requested space for bone if found, otherwise return identity transform

#### get_socket_names

X.get_socket_names(pose) -> Array[Name]
Returns an array of socket names contained by the pose

Args:
    pose (AnimPose): Anim Pose to retrieve the names from

Returns:
    Array[Name]: 

    sockets (Array[Name]): Array to be populated with the socket names

#### get_socket_pose

X.get_socket_pose(pose, socket_name, space=AnimPoseSpaces.LOCAL) -> Transform
Retrieves the transform for the provided socket name from a pose

Args:
    pose (AnimPose): Anim Pose to retrieve the transform from
    socket_name (Name): Name of the socket to retrieve
    space (AnimPoseSpaces): Space in which the transform should be retrieved

Returns:
    Transform: Transform in requested space for bone if found, otherwise return identity transform

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_bone_pose

X.set_bone_pose(pose, transform, bone_name, space=AnimPoseSpaces.LOCAL) -> AnimPose
Sets the transform for the provided bone name for a pose

Args:
    pose (AnimPose): Anim Pose to set transform in
    transform (Transform): Transform to set the bone to
    bone_name (Name): Name of the bone to set
    space (AnimPoseSpaces): Space in which the transform should be set

Returns:
    AnimPose: 

    pose (AnimPose): Anim Pose to set transform in

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AnimationAttributeIdentifierExtensions

Script-exposed functionality for wrapping native functionality and constructing valid FAnimationAttributeIdentifier instances

**C++ Source:**

- **Module**: Engine
- **File**: AttributeIdentifier.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_attribute_identifier

X.create_attribute_identifier(animation_asset, attribute_name, bone_name, attribute_type, validate_exists_on_asset=False) -> AnimationAttributeIdentifier
Constructs a valid FAnimationAttributeIdentifier instance. Ensuring that the underlying BoneName exists on the Skeleton for the provided AnimationAsset.

Args:
    animation_asset (AnimationAsset): Animation asset to retrieve Skeleton from
    attribute_name (Name): Name of the attribute
    bone_name (Name): Name of the bone this attribute should be attributed to
    attribute_type (ScriptStruct): Type of the underlying data (to-be) stored by this attribute
    validate_exists_on_asset (bool): Whether or not the attribute should exist on the AnimationAsset. False by default.

Returns:
    AnimationAttributeIdentifier: Valid FAnimationCurveIdentifier if the operation was successful

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AnimationCurveIdentifierExtensions

Script-exposed functionality for wrapping native functionality and constructing valid FAnimationCurveIdentifier instances

**C++ Source:**

- **Module**: Engine
- **File**: CurveIdentifier.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### find_curve_identifier

X.find_curve_identifier(skeleton, name, curve_type) -> AnimationCurveIdentifier
Tries to construct a valid FAnimationCurveIdentifier instance. It tries to find the underlying SmartName on the provided Skeleton for the provided curve type.
deprecated: Curve identifiers are no longer retrievable globally from the skeleton, they are specified per-animation.

Args:
    skeleton (Skeleton): Skeleton on which to look for the curve name
    name (Name): Name of the curve to find
    curve_type (RawCurveTrackTypes): Type of the curve to find

Returns:
    AnimationCurveIdentifier: Valid FAnimationCurveIdentifier if the name exists on the skeleton and the operation was successful, invalid otherwise

#### get_curve_identifier

X.get_curve_identifier(skeleton, name, curve_type) -> AnimationCurveIdentifier
Get Curve Identifier
deprecated: Please use SetCurveIdentifier.

Args:
    skeleton (Skeleton): 
    name (Name): 
    curve_type (RawCurveTrackTypes): 

Returns:
    AnimationCurveIdentifier:

#### get_curve_identifiers

X.get_curve_identifiers(skeleton, curve_type) -> Array[AnimationCurveIdentifier]
Retrieves all curve identifiers for a specific curve types from the provided Skeleton
deprecated: Curve identifiers are no longer retrievable globally from the skeleton, they are specified per-animation.

Args:
    skeleton (Skeleton): Skeleton from which to retrieve the curve identifiers
    curve_type (RawCurveTrackTypes): Type of the curve identifers to retrieve

Returns:
    Array[AnimationCurveIdentifier]: Array of FAnimationCurveIdentifier instances each representing a unique curve if the operation was successful, empyty array otherwise

#### get_transform_child_curve_identifier

X.get_transform_child_curve_identifier(out_identifier, channel, axis) -> AnimationCurveIdentifier or None
Converts a valid FAnimationCurveIdentifier instance with RCT_Transform curve type to target a child curve.

Args:
    out_identifier (AnimationCurveIdentifier): [out] Identifier to be converted
    channel (TransformCurveChannel): Channel to target
    axis (VectorCurveChannel): Axis within channel to target

Returns:
    AnimationCurveIdentifier or None: Valid FAnimationCurveIdentifier if the operation was successful

    out_identifier (AnimationCurveIdentifier): [out] Identifier to be converted

#### get_type

X.get_type(identifier) -> (RawCurveTrackTypes, identifier=AnimationCurveIdentifier)


Args:
    identifier (AnimationCurveIdentifier): 

Returns:
    AnimationCurveIdentifier: The animation curve type for the curve represented by the Curve Identifier

    identifier (AnimationCurveIdentifier):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_curve_identifier

X.set_curve_identifier(out_identifier, name, curve_type) -> AnimationCurveIdentifier
Constructs a valid FAnimationCurveIdentifier instance.

Args:
    out_identifier (AnimationCurveIdentifier): The identifier to set up
    name (Name): Name of the curve to find or add
    curve_type (RawCurveTrackTypes): Type of the curve to find or add

Returns:
    AnimationCurveIdentifier: 

    out_identifier (AnimationCurveIdentifier): The identifier to set up

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AnimationDataModelNotifiesExtensions

Animation Data Model Notifies Extensions

**C++ Source:**

- **Module**: Engine
- **File**: AnimDataNotifications.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### copy_payload

X.copy_payload(payload, expected_struct, out_payload) -> EmptyPayload
Copy Payload

Args:
    payload (AnimDataModelNotifPayload): 
    expected_struct (ScriptStruct): 
    out_payload (EmptyPayload): 

Returns:
    EmptyPayload: 

    out_payload (EmptyPayload):

#### get_payload

X.get_payload(payload) -> EmptyPayload
Get Payload

Args:
    payload (AnimDataModelNotifPayload): 

Returns:
    EmptyPayload:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AnimationLibrary

Blueprint library for altering and analyzing animation / skeletal data

**C++ Source:**

- **Module**: AnimationBlueprintLibrary
- **File**: AnimationBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_animation_notify_event

X.add_animation_notify_event(animation_sequence_base, notify_track_name, start_time, notify_class) -> AnimNotify
Adds an Animation Notify Event to Notify track in the given Animation with the given Notify creation data

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name): 
    start_time (float): 
    notify_class (type(Class)): 

Returns:
    AnimNotify:

#### add_animation_notify_event_object

X.add_animation_notify_event_object(animation_sequence_base, start_time, notify, notify_track_name) -> None
Adds an the specific Animation Notify to the Animation Sequence (requires Notify's outer to be the Animation Sequence)

Args:
    animation_sequence_base (AnimSequenceBase): 
    start_time (float): 
    notify (AnimNotify): 
    notify_track_name (Name):

#### add_animation_notify_state_event

X.add_animation_notify_state_event(animation_sequence_base, notify_track_name, start_time, duration, notify_state_class) -> AnimNotifyState
Adds an Animation Notify State Event to Notify track in the given Animation with the given Notify State creation data

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name): 
    start_time (float): 
    duration (float): 
    notify_state_class (type(Class)): 

Returns:
    AnimNotifyState:

#### add_animation_notify_state_event_object

X.add_animation_notify_state_event_object(animation_sequence_base, start_time, duration, notify_state, notify_track_name) -> None
Adds an the specific Animation Notify State to the Animation Sequence (requires Notify State's outer to be the Animation Sequence)

Args:
    animation_sequence_base (AnimSequenceBase): 
    start_time (float): 
    duration (float): 
    notify_state (AnimNotifyState): 
    notify_track_name (Name):

#### add_animation_notify_track

X.add_animation_notify_track(animation_sequence_base, notify_track_name, track_color=[1.000000, 1.000000, 1.000000, 1.000000]) -> None
Adds an Animation Notify Track to the Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name): 
    track_color (LinearColor):

#### add_animation_sync_marker

X.add_animation_sync_marker(animation_sequence, marker_name, time, notify_track_name) -> None
Adds an Animation Sync Marker to Notify track in the given Animation with the corresponding Marker Name and Time

Args:
    animation_sequence (AnimSequence): 
    marker_name (Name): 
    time (float): 
    notify_track_name (Name):

#### add_curve

X.add_curve(animation_sequence, curve_name, curve_type=RawCurveTrackTypes.RCT_FLOAT, meta_data_curve=False) -> None
Adds an Animation Curve by Type and Name to the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    curve_type (RawCurveTrackTypes): 
    meta_data_curve (bool):

#### add_float_curve_key

X.add_float_curve_key(animation_sequence, curve_name, time, value) -> None
Adds a Float Key to the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    time (float): 
    value (float):

#### add_float_curve_keys

X.add_float_curve_keys(animation_sequence, curve_name, times, values) -> None
Adds a multiple of Float Keys to the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    times (Array[float]): 
    values (Array[float]):

#### add_meta_data

X.add_meta_data(animation_asset, meta_data_class) -> AnimMetaData
Creates and Adds an instance of the specified MetaData Class to the given Animation Asset

Args:
    animation_asset (AnimationAsset): 
    meta_data_class (type(Class)): 

Returns:
    AnimMetaData: 

    meta_data_instance (AnimMetaData):

#### add_meta_data_object

X.add_meta_data_object(animation_asset, meta_data_object) -> None
Adds an instance of the specified MetaData Class to the given Animation Asset (requires MetaDataObject's outer to be the Animation Asset)

Args:
    animation_asset (AnimationAsset): 
    meta_data_object (AnimMetaData):

#### add_node_asset_override

X.add_node_asset_override(anim_blueprint, target, override, print_applied_overrides=False) -> None
Adds an Animation Asset override for the provided AnimationBlueprint, replacing any instance of Target with Override

Args:
    anim_blueprint (AnimBlueprint): The Animation Blueprint to add/set the Override for
    target (AnimationAsset): The Animation Asset to add an override for (overrides all instances of the asset)
    override (AnimationAsset): The Animation Asset to used to override the Target with (types have to match)
    print_applied_overrides (bool): Flag whether or not to print the applied overrides

#### add_transformation_curve_key

X.add_transformation_curve_key(animation_sequence, curve_name, time, transform) -> None
Adds a Transformation Key to the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    time (float): 
    transform (Transform):

#### add_transformation_curve_keys

X.add_transformation_curve_keys(animation_sequence, curve_name, times, transforms) -> None
Adds a multiple of Transformation Keys to the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    times (Array[float]): 
    transforms (Array[Transform]):

#### add_vector_curve_key

X.add_vector_curve_key(animation_sequence, curve_name, time, vector) -> None
Adds a Vector Key to the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    time (float): 
    vector (Vector):

#### add_vector_curve_keys

X.add_vector_curve_keys(animation_sequence, curve_name, times, vectors) -> None
Adds a multiple of Vector Keys to the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    times (Array[float]): 
    vectors (Array[Vector]):

#### add_virtual_bone

X.add_virtual_bone(animation_sequence, source_bone_name, target_bone_name) -> Name
Adds a Virtual Bone between the Source and Target Bones to the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    source_bone_name (Name): 
    target_bone_name (Name): 

Returns:
    Name: 

    virtual_bone_name (Name):

#### contains_meta_data_of_class

X.contains_meta_data_of_class(animation_asset, meta_data_class) -> bool
Checks whether or not the given Animation Asset contains Meta Data Instance of the specified Meta Data Class

Args:
    animation_asset (AnimationAsset): 
    meta_data_class (type(Class)): 

Returns:
    bool:

#### copy_anim_notifies_from_sequence

X.copy_anim_notifies_from_sequence(source_animation_sequence_base, destination_animation_sequence_base, delete_existing_notifies=False) -> None
Copies animation notifies from Src Animation Sequence to Dest. Creates anim notify tracks as necessary. Returns true on success.

Args:
    source_animation_sequence_base (AnimSequenceBase): 
    destination_animation_sequence_base (AnimSequenceBase): 
    delete_existing_notifies (bool):

#### copy_animation_curve_names_to_skeleton

X.copy_animation_curve_names_to_skeleton(old_skeleton, new_skeleton, sequence_base, curve_type) -> None
Ensures that any curve names that do not exist on the NewSkeleton are added to it, in which case the SmartName on the actual curve itself will also be updated
deprecated: It is no longer necessary to copy curve names to the skeleton. If metadata is required to be updated, please use the metadata setting APIs.

Args:
    old_skeleton (Skeleton): 
    new_skeleton (Skeleton): 
    sequence_base (AnimSequenceBase): 
    curve_type (RawCurveTrackTypes):

#### does_bone_name_exist

X.does_bone_name_exist(animation_sequence, bone_name) -> bool
Checks whether or not the given Bone Name exist on the Skeleton referenced by the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    bone_name (Name): 

Returns:
    bool: 

    exists (bool):

#### does_curve_exist

X.does_curve_exist(animation_sequence, curve_name, curve_type) -> bool
Checks whether or not the given Curve Name exist on the Skeleton referenced by the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    curve_type (RawCurveTrackTypes): 

Returns:
    bool:

#### evaluate_root_bone_timecode_attributes_at_time

X.evaluate_root_bone_timecode_attributes_at_time(animation_sequence_base, eval_time) -> QualifiedTime or None
Evaluates timecode attributes (e.g. "TCFrame", "TCSecond", etc.) of the root bone and returns the resulting qualified frame time.
return:: true if the root bone had timecode attributes that could be evaluated and a qualified frame time was set, or false otherwise.

Args:
    animation_sequence_base (AnimSequenceBase): 
    eval_time (float): 

Returns:
    QualifiedTime or None: 

    out_qualified_frame_time (QualifiedTime):

#### evaluate_root_bone_timecode_subframe_attribute_at_time

X.evaluate_root_bone_timecode_subframe_attribute_at_time(animation_sequence_base, eval_time) -> float or None
Evaluates the subframe timecode attribute (e.g. "TCSubframe") of the root bone and returns the resulting value.

Since the subframe component of FFrameTime is clamped to the range [0.0, 1.0), it cannot accurately represent the use
case where the timecode metadata represents subframe values as whole numbered subframes instead of as a percentage of a
frame the way the engine does. The subframe component of the FQualifiedFrameTime returned by
EvaluateRootBoneTimecodeAttributesAtTime() may not reflect the authored subframe metadata in that case.

This function allows access to the subframe values that were actually authored in the timecode metadata.
return:: true if the root bone had a subframe timecode attribute that could be evaluated and a value was set, or false otherwise.

Args:
    animation_sequence_base (AnimSequenceBase): 
    eval_time (float): 

Returns:
    float or None: 

    out_subframe (float):

#### finalize_bone_animation

X.finalize_bone_animation(animation_sequence) -> None
Finalize Bone Animation
deprecated: FinalizeBoneAnimation has been deprecated, use UAnimDataController instead

Args:
    animation_sequence (AnimSequence):

#### find_bone_path_to_root

X.find_bone_path_to_root(animation_sequence_base, bone_name) -> Array[Name]
Finds the Bone Path from the given Bone to the Root Bone

Args:
    animation_sequence_base (AnimSequenceBase): 
    bone_name (Name): 

Returns:
    Array[Name]: 

    bone_path (Array[Name]):

#### get_additive_animation_type

X.get_additive_animation_type(animation_sequence) -> AdditiveAnimationType
Retrieves the Additive Animation type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    AdditiveAnimationType: 

    additive_animation_type (AdditiveAnimationType):

#### get_additive_base_pose_type

X.get_additive_base_pose_type(animation_sequence) -> AdditiveBasePoseType
Retrieves the Additive Base Pose type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    AdditiveBasePoseType: 

    additive_base_pose_type (AdditiveBasePoseType):

#### get_anim_notify_event_duration

X.get_anim_notify_event_duration(notify_event) -> float
Returns the duration for a NotifyEvent, only non-zero for Anim Notify States

Args:
    notify_event (AnimNotifyEvent): 

Returns:
    float:

#### get_anim_notify_event_trigger_time

X.get_anim_notify_event_trigger_time(notify_event) -> float
Returns the actual trigger time for a NotifyEvent

Args:
    notify_event (AnimNotifyEvent): 

Returns:
    float:

#### get_animation_curve_names

X.get_animation_curve_names(animation_sequence, curve_type) -> Array[Name]
Retrieves the Names of the individual float curves for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_type (RawCurveTrackTypes): 

Returns:
    Array[Name]: 

    curve_names (Array[Name]):

#### get_animation_graphs

X.get_animation_graphs(animation_blueprint) -> Array[AnimationGraph]
Returns all Animation Graphs contained by the provided Animation Blueprint

Args:
    animation_blueprint (AnimBlueprint): 

Returns:
    Array[AnimationGraph]: 

    animation_graphs (Array[AnimationGraph]):

#### get_animation_interpolation_type

X.get_animation_interpolation_type(animation_sequence) -> AnimInterpolationType
Retrieves the Animation Interpolation type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    AnimInterpolationType: 

    interpolation_type (AnimInterpolationType):

#### get_animation_notify_event_names

X.get_animation_notify_event_names(animation_sequence_base) -> Array[Name]
Retrieves all Unique Animation Notify Events found within the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    Array[Name]: 

    event_names (Array[Name]):

#### get_animation_notify_events

X.get_animation_notify_events(animation_sequence_base) -> Array[AnimNotifyEvent]
Retrieves all Animation Notify Events found within the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    Array[AnimNotifyEvent]: 

    notify_events (Array[AnimNotifyEvent]):

#### get_animation_notify_events_for_track

X.get_animation_notify_events_for_track(animation_sequence_base, notify_track_name) -> Array[AnimNotifyEvent]
Retrieves all Animation Notify Events for the given Notify Track Name from the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name): 

Returns:
    Array[AnimNotifyEvent]: 

    events (Array[AnimNotifyEvent]):

#### get_animation_notify_track_names

X.get_animation_notify_track_names(animation_sequence_base) -> Array[Name]
Retrieves all Unique Animation Notify Track Names found within the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    Array[Name]: 

    track_names (Array[Name]):

#### get_animation_sync_markers

X.get_animation_sync_markers(animation_sequence) -> Array[AnimSyncMarker]
Retrieves all the Animation Sync Markers for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    Array[AnimSyncMarker]: 

    markers (Array[AnimSyncMarker]):

#### get_animation_sync_markers_for_track

X.get_animation_sync_markers_for_track(animation_sequence, notify_track_name) -> Array[AnimSyncMarker]
Retrieves all Animation Sync Markers for the given Notify Track Name from the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    notify_track_name (Name): 

Returns:
    Array[AnimSyncMarker]: 

    markers (Array[AnimSyncMarker]):

#### get_animation_track_names

X.get_animation_track_names(animation_sequence_base) -> Array[Name]
Retrieves the Names of the individual ATracks for the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    Array[Name]: 

    track_names (Array[Name]):

#### get_bone_compression_settings

X.get_bone_compression_settings(animation_sequence) -> AnimBoneCompressionSettings
Retrieves the Bone Compression Settings for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    AnimBoneCompressionSettings: 

    compression_settings (AnimBoneCompressionSettings):

#### get_bone_pose_for_frame

X.get_bone_pose_for_frame(animation_sequence_base, bone_name, frame, extract_root_motion) -> Transform
Get Bone Pose for Frame

Args:
    animation_sequence_base (AnimSequenceBase): 
    bone_name (Name): 
    frame (int32): 
    extract_root_motion (bool): 

Returns:
    Transform: 

    pose (Transform):

#### get_bone_pose_for_time

X.get_bone_pose_for_time(animation_sequence_base, bone_name, time, extract_root_motion) -> Transform
Get Bone Pose for Time

Args:
    animation_sequence_base (AnimSequenceBase): 
    bone_name (Name): 
    time (float): 
    extract_root_motion (bool): 

Returns:
    Transform: 

    pose (Transform):

#### get_bone_poses_for_frame

X.get_bone_poses_for_frame(animation_sequence_base, bone_names, frame, extract_root_motion, preview_mesh=None) -> Array[Transform]
Get Bone Poses for Frame

Args:
    animation_sequence_base (AnimSequenceBase): 
    bone_names (Array[Name]): 
    frame (int32): 
    extract_root_motion (bool): 
    preview_mesh (SkeletalMesh): 

Returns:
    Array[Transform]: 

    poses (Array[Transform]):

#### get_bone_poses_for_time

X.get_bone_poses_for_time(animation_sequence_base, bone_names, time, extract_root_motion, preview_mesh=None) -> Array[Transform]
Get Bone Poses for Time

Args:
    animation_sequence_base (AnimSequenceBase): 
    bone_names (Array[Name]): 
    time (float): 
    extract_root_motion (bool): 
    preview_mesh (SkeletalMesh): 

Returns:
    Array[Transform]: 

    poses (Array[Transform]):

#### get_curve_compression_settings

X.get_curve_compression_settings(animation_sequence) -> AnimCurveCompressionSettings
Retrieves the Curve Compression Settings for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    AnimCurveCompressionSettings: 

    compression_settings (AnimCurveCompressionSettings):

#### get_float_keys

X.get_float_keys(animation_sequence, curve_name) -> (times=Array[float], values=Array[float])
Retrieves, a multiple of, Float Key(s) from the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 

Returns:
    tuple: 

    times (Array[float]): 

    values (Array[float]):

#### get_frame_at_time

X.get_frame_at_time(animation_sequence_base, time) -> int32
Retrieves the Frame Index at the specified Time Value for the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    time (float): 

Returns:
    int32: 

    frame (int32):

#### get_meta_data

X.get_meta_data(animation_asset) -> Array[AnimMetaData]
Retrieves all Meta Data Instances from the given Animation Asset

Args:
    animation_asset (AnimationAsset): 

Returns:
    Array[AnimMetaData]: 

    meta_data (Array[AnimMetaData]):

#### get_meta_data_of_class

X.get_meta_data_of_class(animation_asset, meta_data_class) -> Array[AnimMetaData]
Retrieves all Meta Data Instances from the given Animation Asset

Args:
    animation_asset (AnimationAsset): 
    meta_data_class (type(Class)): 

Returns:
    Array[AnimMetaData]: 

    meta_data_of_class (Array[AnimMetaData]):

#### get_montage_slot_names

X.get_montage_slot_names(animation_montage) -> Array[Name]
Retrieves the Names of the Animation Slots used in the given Montage

Args:
    animation_montage (AnimMontage): 

Returns:
    Array[Name]: 

    slot_names (Array[Name]):

#### get_nodes_of_class

X.get_nodes_of_class(animation_blueprint, node_class, include_child_classes=True) -> Array[AnimGraphNode_Base]
Returns all Animation Graph Nodes of the provided Node Class contained by the Animation Blueprint

Args:
    animation_blueprint (AnimBlueprint): 
    node_class (type(Class)): 
    include_child_classes (bool): 

Returns:
    Array[AnimGraphNode_Base]: 

    graph_nodes (Array[AnimGraphNode_Base]):

#### get_num_frames

X.get_num_frames(animation_sequence_base) -> int32
Retrieves the number of animation frames for the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    int32: 

    num_frames (int32):

#### get_num_keys

X.get_num_keys(animation_sequence_base) -> int32
Retrieves the number of animation keys for the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    int32: 

    num_keys (int32):

#### get_rate_scale

X.get_rate_scale(animation_sequence_base) -> float
Retrieves the (Play) Rate Scale of the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    float: 

    rate_scale (float):

#### get_raw_track_data

X.get_raw_track_data(animation_sequence_base, track_name) -> (position_keys=Array[Vector], rotation_keys=Array[Quat], scaling_keys=Array[Vector])
Get Raw Track Data

Args:
    animation_sequence_base (AnimSequenceBase): 
    track_name (Name): 

Returns:
    tuple: 

    position_keys (Array[Vector]): 

    rotation_keys (Array[Quat]): 

    scaling_keys (Array[Vector]):

#### get_raw_track_position_data

X.get_raw_track_position_data(animation_sequence_base, track_name) -> Array[Vector]
Get Raw Track Position Data

Args:
    animation_sequence_base (AnimSequenceBase): 
    track_name (Name): 

Returns:
    Array[Vector]: 

    position_data (Array[Vector]):

#### get_raw_track_rotation_data

X.get_raw_track_rotation_data(animation_sequence_base, track_name) -> Array[Quat]
Get Raw Track Rotation Data

Args:
    animation_sequence_base (AnimSequenceBase): 
    track_name (Name): 

Returns:
    Array[Quat]: 

    rotation_data (Array[Quat]):

#### get_raw_track_scale_data

X.get_raw_track_scale_data(animation_sequence_base, track_name) -> Array[Vector]
Get Raw Track Scale Data

Args:
    animation_sequence_base (AnimSequenceBase): 
    track_name (Name): 

Returns:
    Array[Vector]: 

    scale_data (Array[Vector]):

#### get_root_motion_lock_type

X.get_root_motion_lock_type(animation_sequence) -> RootMotionRootLock
Retrieves the Root Motion Lock Type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    RootMotionRootLock: 

    lock_type (RootMotionRootLock):

#### get_sequence_length

X.get_sequence_length(animation_sequence_base) -> float
Retrieves the Length of the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 

Returns:
    float: 

    length (float):

#### get_time_at_frame

X.get_time_at_frame(animation_sequence_base, frame) -> float
Retrieves the Time Value at the specified Frame Indexfor the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    frame (int32): 

Returns:
    float: 

    time (float):

#### get_transformation_keys

X.get_transformation_keys(animation_sequence, curve_name) -> (times=Array[float], values=Array[Transform])
Retrieves, a multiple of, Transformation Key(s) from the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 

Returns:
    tuple: 

    times (Array[float]): 

    values (Array[Transform]):

#### get_unique_marker_names

X.get_unique_marker_names(animation_sequence) -> Array[Name]
Retrieves all the Unique Names for the Animation Sync Markers contained by the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    Array[Name]: 

    marker_names (Array[Name]):

#### get_variable_frame_stripping_settings

X.get_variable_frame_stripping_settings(animation_sequence) -> VariableFrameStrippingSettings
Retrieves the Variable Frame Stripping Settings for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    VariableFrameStrippingSettings: 

    variable_frame_stripping_settings (VariableFrameStrippingSettings):

#### get_vector_keys

X.get_vector_keys(animation_sequence, curve_name) -> (times=Array[float], values=Array[Vector])
Retrieves, a multiple of, Vector Key(s) from the specified Animation Curve inside of the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 

Returns:
    tuple: 

    times (Array[float]): 

    values (Array[Vector]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_root_motion_enabled

X.is_root_motion_enabled(animation_sequence) -> bool
Checks whether or not Root Motion is Enabled for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    bool:

#### is_root_motion_lock_forced

X.is_root_motion_lock_forced(animation_sequence) -> bool
Checks whether or not Root Motion locking is Forced for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 

Returns:
    bool:

#### is_valid_anim_notify_track_name

X.is_valid_anim_notify_track_name(animation_sequence_base, notify_track_name) -> bool
Checks whether or not the given Track Name is a valid Animation Notify Track in the Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name): 

Returns:
    bool:

#### is_valid_animation_sync_marker_name

X.is_valid_animation_sync_marker_name(animation_sequence, marker_name) -> bool
Checks whether or not the given Marker Name is a valid Animation Sync Marker Name

Args:
    animation_sequence (AnimSequence): 
    marker_name (Name): 

Returns:
    bool:

#### is_valid_raw_animation_track_name

X.is_valid_raw_animation_track_name(animation_sequence_base, track_name) -> bool
Checks whether or not the given Animation Track Name is contained within the Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    track_name (Name): 

Returns:
    bool:

#### is_valid_time

X.is_valid_time(animation_sequence_base, time) -> bool
Checks whether or not the given Time Value lies within the given Animation Sequence's Length

Args:
    animation_sequence_base (AnimSequenceBase): 
    time (float): 

Returns:
    bool: 

    is_valid (bool):

#### remove_all_animation_notify_tracks

X.remove_all_animation_notify_tracks(animation_sequence_base) -> None
Removes All Animation Notify Tracks from Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase):

#### remove_all_animation_sync_markers

X.remove_all_animation_sync_markers(animation_sequence) -> None
Removes All Animation Sync Markers found within the Animation Sequence, and returns the number of removed instances

Args:
    animation_sequence (AnimSequence):

#### remove_all_bone_animation

X.remove_all_bone_animation(animation_sequence) -> None
Removes all Animation Bone Track Data from the given Animation Sequence

Args:
    animation_sequence (AnimSequence):

#### remove_all_curve_data

X.remove_all_curve_data(animation_sequence) -> None
Removes all Animation Curve Data from the given Animation Sequence (Raw Animation Curves [Names] may not be removed from the Skeleton)

Args:
    animation_sequence (AnimSequence):

#### remove_all_meta_data

X.remove_all_meta_data(animation_asset) -> None
Removes all Meta Data from the given Animation Asset

Args:
    animation_asset (AnimationAsset):

#### remove_all_virtual_bones

X.remove_all_virtual_bones(animation_sequence) -> None
Removes all Virtual Bones from the given Animation Sequence

Args:
    animation_sequence (AnimSequence):

#### remove_animation_notify_events_by_name

X.remove_animation_notify_events_by_name(animation_sequence_base, notify_name) -> int32
Removes Animation Notify Events found by Name within the Animation Sequence, and returns the number of removed name instances

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_name (Name): 

Returns:
    int32:

#### remove_animation_notify_events_by_track

X.remove_animation_notify_events_by_track(animation_sequence_base, notify_track_name) -> int32
Removes Animation Notify Events found by Track within the Animation Sequence, and returns the number of removed name instances

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name): 

Returns:
    int32:

#### remove_animation_notify_track

X.remove_animation_notify_track(animation_sequence_base, notify_track_name) -> None
Removes an Animation Notify Track from Animation Sequence by Name

Args:
    animation_sequence_base (AnimSequenceBase): 
    notify_track_name (Name):

#### remove_animation_sync_markers_by_name

X.remove_animation_sync_markers_by_name(animation_sequence, marker_name) -> int32
Removes All Animation Sync Marker found within the Animation Sequence whose name matches MarkerName, and returns the number of removed instances

Args:
    animation_sequence (AnimSequence): 
    marker_name (Name): 

Returns:
    int32:

#### remove_animation_sync_markers_by_track

X.remove_animation_sync_markers_by_track(animation_sequence, notify_track_name) -> int32
Removes All Animation Sync Marker found within the Animation Sequence that belong to the specific Notify Track, and returns the number of removed instances

Args:
    animation_sequence (AnimSequence): 
    notify_track_name (Name): 

Returns:
    int32:

#### remove_bone_animation

X.remove_bone_animation(animation_sequence, bone_name, include_children=True, finalize=True) -> None
Removes an Animation Curve by Name from the given Animation Sequence (Raw Animation Curves [Names] may not be removed from the Skeleton)

Args:
    animation_sequence (AnimSequence): : AnimSequence
    bone_name (Name): : Name of bone track user wants to remove
    include_children (bool): : true if user wants to include all children of BoneName
    finalize (bool): : If you set this to true, it will trigger compression. If you set bFinalize to be false, you'll have to manually trigger Finalize.

#### remove_curve

X.remove_curve(animation_sequence, curve_name, remove_name_from_skeleton=False) -> None
Removes an Animation Curve by Name from the given Animation Sequence (Raw Animation Curves [Names] may not be removed from the Skeleton)

Args:
    animation_sequence (AnimSequence): 
    curve_name (Name): 
    remove_name_from_skeleton (bool):

#### remove_meta_data

X.remove_meta_data(animation_asset, meta_data_object) -> None
Removes the specified Meta Data Instance from the given Animation Asset

Args:
    animation_asset (AnimationAsset): 
    meta_data_object (AnimMetaData):

#### remove_meta_data_of_class

X.remove_meta_data_of_class(animation_asset, meta_data_class) -> None
Removes all Meta Data Instance of the specified Class from the given Animation Asset

Args:
    animation_asset (AnimationAsset): 
    meta_data_class (type(Class)):

#### remove_virtual_bone

X.remove_virtual_bone(animation_sequence, virtual_bone_name) -> None
Removes a Virtual Bone with the specified Bone Name from the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    virtual_bone_name (Name):

#### remove_virtual_bones

X.remove_virtual_bones(animation_sequence, virtual_bone_names) -> None
Removes Virtual Bones with the specified Bone Names from the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    virtual_bone_names (Array[Name]):

#### replace_anim_notifies

X.replace_anim_notifies(animation_sequence_base, old_notify_class, new_notify_class, on_notify_replaced) -> None
Replaces animation notifies in the specified Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    old_notify_class (type(Class)): 
    new_notify_class (type(Class)): 
    on_notify_replaced (OnNotifyReplaced):

#### replace_anim_notify_states

X.replace_anim_notify_states(animation_sequence_base, old_notify_class, new_notify_class, on_notify_state_replaced) -> None
Replaces animation notifies in the specified Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    old_notify_class (type(Class)): 
    new_notify_class (type(Class)): 
    on_notify_state_replaced (OnNotifyStateReplaced):

#### set_additive_animation_type

X.set_additive_animation_type(animation_sequence, additive_animation_type) -> None
Sets the Additive Animation type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    additive_animation_type (AdditiveAnimationType):

#### set_additive_base_pose_type

X.set_additive_base_pose_type(animation_sequence, additive_base_pose_type) -> None
Sets the Additive Base Pose type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    additive_base_pose_type (AdditiveBasePoseType):

#### set_animation_interpolation_type

X.set_animation_interpolation_type(animation_sequence, interpolation_type) -> None
Sets the Animation Interpolation type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    interpolation_type (AnimInterpolationType):

#### set_bone_compression_settings

X.set_bone_compression_settings(animation_sequence, compression_settings) -> None
Sets the Bone Compression Settings for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    compression_settings (AnimBoneCompressionSettings):

#### set_curve_compression_settings

X.set_curve_compression_settings(animation_sequence, compression_settings) -> None
Sets the Curve Compression Settings for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    compression_settings (AnimCurveCompressionSettings):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_is_root_motion_lock_forced

X.set_is_root_motion_lock_forced(animation_sequence, forced) -> None
Sets whether or not Root Motion locking is Forced for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    forced (bool):

#### set_rate_scale

X.set_rate_scale(animation_sequence_base, rate_scale) -> None
Sets the (Play) Rate Scale for the given Animation Sequence

Args:
    animation_sequence_base (AnimSequenceBase): 
    rate_scale (float):

#### set_root_motion_enabled

X.set_root_motion_enabled(animation_sequence, enabled) -> None
Sets whether or not Root Motion is Enabled for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    enabled (bool):

#### set_root_motion_lock_type

X.set_root_motion_lock_type(animation_sequence, root_motion_lock_type) -> None
Sets the Root Motion Lock Type for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    root_motion_lock_type (RootMotionRootLock):

#### set_variable_frame_stripping_settings

X.set_variable_frame_stripping_settings(animation_sequence, variable_frame_stripping_settings) -> None
Sets the Variable Frame Stripping Settings for the given Animation Sequence

Args:
    animation_sequence (AnimSequence): 
    variable_frame_stripping_settings (VariableFrameStrippingSettings):


---

## AnimationStateMachineLibrary

Exposes operations to be performed on anim state machine node contexts

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: AnimationStateMachineLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_animation_state_machine

X.convert_to_animation_state_machine(node) -> (animation_state=AnimationStateMachineReference, result=AnimNodeReferenceConversionResult)
Get an anim state machine from an anim node reference

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    animation_state (AnimationStateMachineReference): 

    result (AnimNodeReferenceConversionResult):

#### convert_to_animation_state_machine_pure

X.convert_to_animation_state_machine_pure(node) -> (animation_state=AnimationStateMachineReference, result=bool)
Get an anim state machine from an anim node reference (pure)

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    animation_state (AnimationStateMachineReference): 

    result (bool):

#### convert_to_animation_state_result

X.convert_to_animation_state_result(node) -> (animation_state=AnimationStateResultReference, result=AnimNodeReferenceConversionResult)
Get an anim state reference from an anim node reference

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    animation_state (AnimationStateResultReference): 

    result (AnimNodeReferenceConversionResult):

#### convert_to_animation_state_result_pure

X.convert_to_animation_state_result_pure(node) -> (animation_state=AnimationStateResultReference, result=bool)
Get an anim state reference from an anim node reference (pure)

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    animation_state (AnimationStateResultReference): 

    result (bool):

#### get_relevant_anim_time_remaining

X.get_relevant_anim_time_remaining(update_context, node) -> float
Returns the remaining animation time of the state's most relevant asset player

Args:
    update_context (AnimUpdateContext): 
    node (AnimationStateResultReference): 

Returns:
    float:

#### get_relevant_anim_time_remaining_fraction

X.get_relevant_anim_time_remaining_fraction(update_context, node) -> float
Returns the remaining animation time as a fraction of the duration for the state's most relevant asset player

Args:
    update_context (AnimUpdateContext): 
    node (AnimationStateResultReference): 

Returns:
    float:

#### get_state

X.get_state(update_context, node) -> Name
Returns the name of the current state of this state machine

Args:
    update_context (AnimUpdateContext): 
    node (AnimationStateMachineReference): 

Returns:
    Name:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_state_blending_in

X.is_state_blending_in(update_context, node) -> bool
Returns whether the state the node belongs to is blending in

Args:
    update_context (AnimUpdateContext): 
    node (AnimationStateResultReference): 

Returns:
    bool:

#### is_state_blending_out

X.is_state_blending_out(update_context, node) -> bool
Returns whether the state the node belongs to is blending out

Args:
    update_context (AnimUpdateContext): 
    node (AnimationStateResultReference): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_state

X.set_state(update_context, node, target_state, duration, blend_type, blend_profile, alpha_blend_option, custom_blend_curve) -> None
Manually set the current state of the state machine
              NOTE: Custom blend type is not supported

Args:
    update_context (AnimUpdateContext): 
    node (AnimationStateMachineReference): 
    target_state (Name): 
    duration (float): 
    blend_type (TransitionLogicType): 
    blend_profile (BlendProfile): 
    alpha_blend_option (AlphaBlendOption): 
    custom_blend_curve (CurveFloat):


---

## BlendListBaseLibrary

Exposes operations to be performed on anim state machine node contexts

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: BlendListBaseLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_blend_list_base

X.convert_to_blend_list_base(node) -> (BlendListBaseReference, result=AnimNodeReferenceConversionResult)
Get a blend list base context from an anim node context.

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### reset_node

X.reset_node(blend_list_base) -> None
Reset target blend list node to that the next blend is executed from a blank state

Args:
    blend_list_base (BlendListBaseReference):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## BlendSpaceLibrary

Exposes operations to be performed on a blend space anim node.

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: BlendSpaceLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_blend_space

X.convert_to_blend_space(node) -> (BlendSpaceReference, result=AnimNodeReferenceConversionResult)
Get a blend space context from an anim node context.

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### convert_to_blend_space_pure

X.convert_to_blend_space_pure(node) -> (blend_space=BlendSpaceReference, result=bool)
Get a blend space context from an anim node context (pure).

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    blend_space (BlendSpaceReference): 

    result (bool):

#### get_filtered_position

X.get_filtered_position(blend_space) -> Vector
Get the current sample coordinates after going through the filtering.

Args:
    blend_space (BlendSpaceReference): 

Returns:
    Vector:

#### get_position

X.get_position(blend_space) -> Vector
Get the current position of the blend space.

Args:
    blend_space (BlendSpaceReference): 

Returns:
    Vector:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### snap_to_position

X.snap_to_position(blend_space, new_position) -> None
Forces the Position to the specified value

Args:
    blend_space (BlendSpaceReference): 
    new_position (Vector):


---

## BlendSpacePlayerLibrary

Exposes operations to be performed on a blend space player anim node.

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: BlendSpacePlayerLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_blend_space_player

X.convert_to_blend_space_player(node) -> (BlendSpacePlayerReference, result=AnimNodeReferenceConversionResult)
Get a blend space player context from an anim node context.

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### convert_to_blend_space_player_pure

X.convert_to_blend_space_player_pure(node) -> (blend_space_player=BlendSpacePlayerReference, result=bool)
Get a blend space player context from an anim node context (pure).

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    blend_space_player (BlendSpacePlayerReference): 

    result (bool):

#### get_blend_space

X.get_blend_space(blend_space_player) -> BlendSpace
Get the current BlendSpace of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 

Returns:
    BlendSpace:

#### get_loop

X.get_loop(blend_space_player) -> bool
Get the current loop of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 

Returns:
    bool:

#### get_play_rate

X.get_play_rate(blend_space_player) -> float
Get the current play rate of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 

Returns:
    float:

#### get_position

X.get_position(blend_space_player) -> Vector
Get the current position of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 

Returns:
    Vector:

#### get_start_position

X.get_start_position(blend_space_player) -> float
Get the current start position of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_blend_space

X.set_blend_space(blend_space_player, blend_space) -> BlendSpacePlayerReference
Set the current BlendSpace of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 
    blend_space (BlendSpace): 

Returns:
    BlendSpacePlayerReference:

#### set_blend_space_with_inertial_blending

X.set_blend_space_with_inertial_blending(update_context, blend_space_player, blend_space, blend_time=0.200000) -> BlendSpacePlayerReference
Set the current BlendSpace of the blend space player with an interial blend time.

Args:
    update_context (AnimUpdateContext): 
    blend_space_player (BlendSpacePlayerReference): 
    blend_space (BlendSpace): 
    blend_time (float): 

Returns:
    BlendSpacePlayerReference:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_loop

X.set_loop(blend_space_player, loop) -> BlendSpacePlayerReference
Set the loop of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 
    loop (bool): 

Returns:
    BlendSpacePlayerReference:

#### set_play_rate

X.set_play_rate(blend_space_player, play_rate) -> BlendSpacePlayerReference
Set the play rate of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 
    play_rate (float): 

Returns:
    BlendSpacePlayerReference:

#### set_reset_play_time_when_blend_space_changes

X.set_reset_play_time_when_blend_space_changes(blend_space_player, reset) -> BlendSpacePlayerReference
Set whether the current play time should reset when BlendSpace changes of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 
    reset (bool): 

Returns:
    BlendSpacePlayerReference:

#### should_reset_play_time_when_blend_space_changes

X.should_reset_play_time_when_blend_space_changes(blend_space_player) -> bool
Get the current value of whether the current play time should reset when BlendSpace changes of the blend space player.

Args:
    blend_space_player (BlendSpacePlayerReference): 

Returns:
    bool:

#### snap_to_position

X.snap_to_position(blend_space_player, new_position) -> None
Forces the Position to the specified value

Args:
    blend_space_player (BlendSpacePlayerReference): 
    new_position (Vector):


---

## CachedAnimDataLibrary

A library of commonly used functionality from the CachedAnimData family, exposed to blueprint.

**C++ Source:**

- **Module**: Engine
- **File**: CachedAnimDataLibrary.h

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

#### state_machine_get_global_weight

X.state_machine_get_global_weight(anim_instance, cached_anim_state_data) -> float
Returns the weight of a state, relative to the graph (specified in the provided FCachedAnimStateData)

Args:
    anim_instance (AnimInstance): 
    cached_anim_state_data (CachedAnimStateData): 

Returns:
    float:

#### state_machine_get_local_weight

X.state_machine_get_local_weight(anim_instance, cached_anim_state_data) -> float
Returns the weight of a state, relative to its state machine (specified in the provided FCachedAnimStateData)

Args:
    anim_instance (AnimInstance): 
    cached_anim_state_data (CachedAnimStateData): 

Returns:
    float:

#### state_machine_is_state_relevant

X.state_machine_is_state_relevant(anim_instance, cached_anim_state_data) -> bool
Returns whether a state is relevant (specified in the provided FCachedAnimStateData)

Args:
    anim_instance (AnimInstance): 
    cached_anim_state_data (CachedAnimStateData): 

Returns:
    bool:


---

## ControlRigGizmoLibrary

deprecated: 'ControlRigGizmoLibrary' was renamed to 'ControlRigShapeLibrary'.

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

## ControlRigSequencerLibrary

This is a set of helper functions to access various parts of the Sequencer and Control Rig API via Python and Blueprints.

**C++ Source:**

- **Plugin**: ControlRig
- **Module**: ControlRigEditor
- **File**: ControlRigSequencerEditorLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_constraint

X.add_constraint(world, type, child, parent, maintain_offset) -> TickableConstraint
Add a constraint possibly adding to sequencer also if one is open.

Args:
    world (World): The active world
    type (TransformConstraintType): Type of constraint to create
    child (TransformableHandle): The handle to the transormable to be constrainted
    parent (TransformableHandle): The handle to the parent of the constraint
    maintain_offset (bool): Whether to maintain offset between child and parent when setting the constraint

Returns:
    TickableConstraint: Returns the constraint if created all nullptr if not

#### bake_constraint

X.bake_constraint(world, constraint, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Bake the constraint to keys based on the passed in frames. This will use the open sequencer to bake. See ConstraintsScriptingLibrary to get the list of available constraints

Args:
    world (World): The active world
    constraint (TickableConstraint): The Constraint to bake. After baking it will be keyed to be inactive of the range of frames that are baked
    frames (Array[FrameNumber]): The frames to bake, if the array is empty it will use the active time ranges of the constraint to determine where it should bake
    time_unit (SequenceTimeUnit): Unit for all frame and time values, either in display rate or tick resolution

Returns:
    bool: Returns True if successful, False otherwise

#### bake_constraints

X.bake_constraints(world, settings) -> Array[TickableConstraint] or None
Bake the constraint to keys based on the passed in settings. This will use the open sequencer to bake. See ConstraintsScriptingLibrary to get the list of available constraints

Args:
    world (World): The active world
    settings (BakingAnimationKeySettings): Settings to use for baking

Returns:
    Array[TickableConstraint] or None: Returns True if successful, False otherwise

    constraints (Array[TickableConstraint]): The Constraints tobake.  After baking they will be keyed to be inactive of the range of frames that are baked

#### bake_control_rig_space

X.bake_control_rig_space(sequence, control_rig, control_names, settings, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Bake specified Control Rig Controls to a specified Space based upon the current settings

Args:
    sequence (LevelSequence): Sequence to bake
    control_rig (ControlRig): ControlRig to bake
    control_names (Array[Name]): The name of the Controls to bake
    settings (RigSpacePickerBakeSettings): The settings for the bake, e.g, how long to bake, to key reduce etc.
    time_unit (SequenceTimeUnit): Unit for the start and end times in the InSettings parameter.

Returns:
    bool:

#### bake_to_control_rig

X.bake_to_control_rig(world, level_sequence, control_rig_class, export_options, reduce_keys, tolerance, binding) -> bool
Bake the current animation in the binding to a Control Rig track

Args:
    world (World): The active world
    level_sequence (LevelSequence): The LevelSequence we are baking
    control_rig_class (type(Class)): The class of the Control Rig
    export_options (AnimSeqExportOption): Export options for creating an animation sequence
    reduce_keys (bool): 
    tolerance (float): If reducing keys, tolerance about which keys will be removed, smaller tolerance, more keys usually.
    binding (MovieSceneBindingProxy): The binding upon which to bake

Returns:
    bool: returns True if successful, False otherwise

#### blend_values_on_selected

X.blend_values_on_selected(level_sequence, blend_operation, blend_value) -> bool
Peform specified blend operation based upon selected keys in the curve editor or selected control rig controls

Args:
    level_sequence (LevelSequence): The LevelSequence that's loaded in the editor
    blend_operation (AnimToolBlendOperation): 
    blend_value (float): The blend value to use, range from -1(blend to previous) to 1(blend to next)

Returns:
    bool:

#### collapse_control_rig_anim_layers

X.collapse_control_rig_anim_layers(sequence, track, key_reduce=False, tolerance=0.001000) -> bool
* Collapse and bake all sections and layers on a control rig track to just one section.
*
*

Args:
    sequence (LevelSequence): Sequence that has track to collapse *
    track (MovieSceneControlRigParameterTrack): Track for layers to collapse *
    key_reduce (bool): If true do key reduction based upon Tolerance, if false don't *
    tolerance (float): If reducing keys, tolerance about which keys will be removed, smaller tolerance, more keys usually.

Returns:
    bool:

#### collapse_control_rig_anim_layers_with_settings

X.collapse_control_rig_anim_layers_with_settings(sequence, track, settings) -> bool
* Collapse and bake all sections and layers on a control rig track to just one section using passed in settings.
*
*

Args:
    sequence (LevelSequence): Sequence that has track to collapse *
    track (MovieSceneControlRigParameterTrack): Track for layers to collapse *
    settings (BakingAnimationKeySettings): Settings that determine how to collapse

Returns:
    bool:

#### compensate

X.compensate(constraint, time, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Compensate constraint at the specfied time

Args:
    constraint (TickableConstraint): The constraint to compensate
    time (FrameNumber): Time to compensate
    time_unit (SequenceTimeUnit): Unit for the InTime, either in display rate or tick resolution

Returns:
    bool: Returns true if it can compensate

#### compensate_all

X.compensate_all(constraint) -> bool
Compensate constraint at all keys

Args:
    constraint (TickableConstraint): The constraint to compensate

Returns:
    bool: Returns true if it can compensate

#### delete_constraint_key

X.delete_constraint_key(constraint, constraint_section, time, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Delete the Key for the Constraint at the specified time.

Args:
    constraint (TickableConstraint): 
    constraint_section (MovieSceneSection): Section containing Cosntraint Key
    time (FrameNumber): Time to delete the constraint.
    time_unit (SequenceTimeUnit): Unit for the InTime, either in display rate or tick resolution

Returns:
    bool: Will return false if function fails,  for example if there is no key at this time it will fail.

#### delete_control_rig_space

X.delete_control_rig_space(sequence, control_rig, control_name, time, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Delete the Control Rig Space Key for the Control at the specified time. This will delete any attached Control Rig keys at this time and will perform any needed compensation to the new space.

Args:
    sequence (LevelSequence): Sequence to set the space
    control_rig (ControlRig): ControlRig with the Control
    control_name (Name): The name of the Control
    time (FrameNumber): Time to delete the space.
    time_unit (SequenceTimeUnit): Unit for the InTime, either in display rate or tick resolution

Returns:
    bool: Will return false if function fails,  for example if there is no key at this time it will fail.

#### export_fbx_from_control_rig_section

X.export_fbx_from_control_rig_section(sequence, section, export_fbx_control_rig_settings) -> bool
Exports an FBX from the given control rig section.

Args:
    sequence (LevelSequence): 
    section (MovieSceneControlRigParameterSection): 
    export_fbx_control_rig_settings (MovieSceneUserExportFBXControlRigSettings): 

Returns:
    bool:

#### find_or_create_control_rig_component_track

X.find_or_create_control_rig_component_track(world, level_sequence, binding) -> Array[MovieSceneTrack]
Find or create a Control Rig Component

Args:
    world (World): The world used to spawn into temporarily if binding is a spawnable
    level_sequence (LevelSequence): The LevelSequence to find or create
    binding (MovieSceneBindingProxy): The binding (actor or component binding) to find or create the Control Rig tracks

Returns:
    Array[MovieSceneTrack]: returns Find array of component Control Rigs that were found or created

#### find_or_create_control_rig_track

X.find_or_create_control_rig_track(world, level_sequence, control_rig_class, binding) -> MovieSceneTrack
Find or create a Control Rig track of a specific class based upon the binding

Args:
    world (World): The world used to spawn into temporarily if binding is a spawnable
    level_sequence (LevelSequence): The LevelSequence to find or create
    control_rig_class (type(Class)): The class of the Control Rig
    binding (MovieSceneBindingProxy): The binding (actor or component binding) to find or create the Control Rig track

Returns:
    MovieSceneTrack: returns Return the found or created track

#### get_actor_world_transform

X.get_actor_world_transform(level_sequence, actor, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Transform
Get Actors World Transform at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get transform for
    actor (Actor): The actor
    frame (FrameNumber): Time to get the transform
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Transform: Returns World Transform

#### get_actor_world_transforms

X.get_actor_world_transforms(level_sequence, actor, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Transform]
Get Actors World Transforms at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get transform for
    actor (Actor): The actor
    frames (Array[FrameNumber]): Times to get the transform
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Transform]: Returns World Transforms

#### get_constraint_keys

X.get_constraint_keys(constraint, constraint_section, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> (out_bools=Array[bool], out_frames=Array[FrameNumber]) or None
Get the constraint keys for the specified constraint

Args:
    constraint (TickableConstraint): The constraint to get
    constraint_section (MovieSceneSection): Section containing Cosntraint Key
    time_unit (SequenceTimeUnit): Unit for the time params, either in display rate or tick resolution

Returns:
    tuple or None: Returns true if we got the keys from this constraint

    out_bools (Array[bool]): Array of whether or not it's active at the specified times

    out_frames (Array[FrameNumber]): The Times for the keys

#### get_constraints_for_handle

X.get_constraints_for_handle(world, child) -> Array[TickableConstraint]
Get all constraints for this object, which is described by a transformable handle

Args:
    world (World): 
    child (TransformableHandle): The handle to look for constraints controlling it

Returns:
    Array[TickableConstraint]: Returns array of Constraints this handle is constrained to.

#### get_control_rig_world_transform

X.get_control_rig_world_transform(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Transform
Get ControlRig Control's World Transform at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get transform for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control
    frame (FrameNumber): Time to get the transform
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Transform: Returns World Transform

#### get_control_rig_world_transforms

X.get_control_rig_world_transforms(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Transform]
Get ControlRig Control's World Transforms at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get transform for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control
    frames (Array[FrameNumber]): Times to get the transform
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Transform]: Returns World Transforms

#### get_control_rigs

X.get_control_rigs(level_sequence) -> Array[ControlRigSequencerBindingProxy]
Get all of the control rigs and their bindings in the level sequence

Args:
    level_sequence (LevelSequence): The movie scene sequence to look for Control Rigs

Returns:
    Array[ControlRigSequencerBindingProxy]: returns list of Control Rigs in the level sequence.

#### get_controls_mask

X.get_controls_mask(section, control_name) -> bool
Get the controls mask for the given ControlName

Args:
    section (MovieSceneSection): 
    control_name (Name): 

Returns:
    bool:

#### get_default_parent_key

X.get_default_parent_key() -> RigElementKey
* Get the default parent key, can be used a parent space.

Returns:
    RigElementKey:

#### get_fk_control_rig_apply_mode

X.get_fk_control_rig_apply_mode(control_rig) -> ControlRigFKRigExecuteMode
Get FKControlRig Apply Mode.

Args:
    control_rig (ControlRig): Rig to test

Returns:
    ControlRigFKRigExecuteMode: The EControlRigFKRigExecuteMode mode it is in, either Replace,Additive or Direct

#### get_local_control_rig_bool

X.get_local_control_rig_bool(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Get ControlRig Control's bool value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a bool control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    bool: Returns Value at that time

#### get_local_control_rig_bools

X.get_local_control_rig_bools(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[bool]
Get ControlRig Control's bool values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a bool control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[bool]: Returns Values at those times

#### get_local_control_rig_euler_transform

X.get_local_control_rig_euler_transform(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> EulerTransform
Get ControlRig Control's EulerTransform value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a EulerTransfom control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    EulerTransform: Returns Value at that time

#### get_local_control_rig_euler_transforms

X.get_local_control_rig_euler_transforms(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[EulerTransform]
Get ControlRig Control's EulerTransform values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a EulerTransform control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[EulerTransform]: Returns Values at those times

#### get_local_control_rig_float

X.get_local_control_rig_float(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> float
Get ControlRig Control's float value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a float control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    float: Returns Value at that time

#### get_local_control_rig_floats

X.get_local_control_rig_floats(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[float]
Get ControlRig Control's float values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a float control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[float]: Returns Values at those times

#### get_local_control_rig_int

X.get_local_control_rig_int(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> int32
Get ControlRig Control's integer value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a integer control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    int32: Returns Value at that time

#### get_local_control_rig_ints

X.get_local_control_rig_ints(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[int32]
Get ControlRig Control's integer values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a intteger control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[int32]: Returns Values at those times

#### get_local_control_rig_position

X.get_local_control_rig_position(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Vector
Get ControlRig Control's Position value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Position control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Vector: Returns Value at that time

#### get_local_control_rig_positions

X.get_local_control_rig_positions(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Vector]
Get ControlRig Control's Position values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Position control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Vector]: Returns Values at those times

#### get_local_control_rig_rotator

X.get_local_control_rig_rotator(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Rotator
Get ControlRig Control's Rotator value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Rotator control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Rotator: Returns Value at that time

#### get_local_control_rig_rotators

X.get_local_control_rig_rotators(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Rotator]
Get ControlRig Control's Rotator values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Rotator control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Rotator]: Returns Values at those times

#### get_local_control_rig_scale

X.get_local_control_rig_scale(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Vector
Get ControlRig Control's Scale value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Scale control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Vector: Returns Value at that time

#### get_local_control_rig_scales

X.get_local_control_rig_scales(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Vector]
Get ControlRig Control's Scale values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Scale control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Vector]: Returns Values at those times

#### get_local_control_rig_transform

X.get_local_control_rig_transform(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Transform
Get ControlRig Control's Transform value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Transform control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Transform: Returns Value at that time

#### get_local_control_rig_transform_no_scale

X.get_local_control_rig_transform_no_scale(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> TransformNoScale
Get ControlRig Control's TransformNoScale value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a TransformNoScale control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    TransformNoScale: Returns Value at that time

#### get_local_control_rig_transform_no_scales

X.get_local_control_rig_transform_no_scales(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[TransformNoScale]
Get ControlRig Control's TransformNoScale values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a TransformNoScale control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[TransformNoScale]: Returns Values at those times

#### get_local_control_rig_transforms

X.get_local_control_rig_transforms(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Transform]
Get ControlRig Control's Transform values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Transform control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Transform]: Returns Values at those times

#### get_local_control_rig_vector2_ds

X.get_local_control_rig_vector2_ds(level_sequence, control_rig, control_name, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Array[Vector2D]
Get ControlRig Control's Vector2D values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Vector2D control
    frames (Array[FrameNumber]): Times to get the values
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Array[Vector2D]: Returns Values at those times

#### get_local_control_rig_vector2d

X.get_local_control_rig_vector2d(level_sequence, control_rig, control_name, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> Vector2D
Get ControlRig Control's Vector2D value at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get value for
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Vector2D control
    frame (FrameNumber): Time to get the value
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    Vector2D: Returns Value at that time

#### get_skeletal_mesh_component_world_transform

X.get_skeletal_mesh_component_world_transform(level_sequence, skeletal_mesh_component, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE, reference_name="None") -> Transform
Get SkeletalMeshComponent World Transform at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to get transform for
    skeletal_mesh_component (SkeletalMeshComponent): The SkeletalMeshComponent
    frame (FrameNumber): Time to get the transform
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    reference_name (Name): Optional name of the referencer

Returns:
    Transform: Returns World Transform

#### get_skeletal_mesh_component_world_transforms

X.get_skeletal_mesh_component_world_transforms(level_sequence, skeletal_mesh_component, frames, time_unit=SequenceTimeUnit.DISPLAY_RATE, reference_name="None") -> Array[Transform]
Get SkeletalMeshComponents World Transforms at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to get transform for
    skeletal_mesh_component (SkeletalMeshComponent): The SkeletalMeshComponent
    frames (Array[FrameNumber]): Times to get the transform
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    reference_name (Name): Optional name of the referencer

Returns:
    Array[Transform]: Returns World Transforms

#### get_visible_control_rigs

X.get_visible_control_rigs() -> Array[ControlRig]
Get all of the visible control rigs in the level

Returns:
    Array[ControlRig]: returns list of visible Control Rigs

#### get_world_space_reference_key

X.get_world_space_reference_key() -> RigElementKey
* Get the default world space key, can be used a world space.

Returns:
    RigElementKey:

#### hide_all_controls

X.hide_all_controls(section) -> None
Hides all of the controls for the given section

Args:
    section (MovieSceneSection):

#### import_fbx_to_control_rig_track

X.import_fbx_to_control_rig_track(world, sequence, track, section, selected_control_rig_names, import_fbx_control_rig_settings, import_filename) -> bool
* Import FBX onto a control rig with the specified track and section
*
*

Args:
    world (World): 
    sequence (LevelSequence): Sequence to import *
    track (MovieSceneControlRigParameterTrack): Track to import onto *
    section (MovieSceneControlRigParameterSection): Section to import onto, may be null in which case we use the track's section to key *
    selected_control_rig_names (Array[str]): List of selected control rig names. Will use them if  ImportFBXControlRigSettings->bImportOntoSelectedControls is true *
    import_fbx_control_rig_settings (MovieSceneUserImportFBXControlRigSettings): Settings to control import. *
    import_filename (str): 

Returns:
    bool:

#### is_fk_control_rig

X.is_fk_control_rig(control_rig) -> bool
Whether or not the control rig is an FK Control Rig.

Args:
    control_rig (ControlRig): Rig to test to see if FK Control Rig

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### load_anim_sequence_into_control_rig_section

X.load_anim_sequence_into_control_rig_section(movie_scene_section, anim_sequence, skel_mesh_comp, start_frame, time_unit=SequenceTimeUnit.DISPLAY_RATE, key_reduce=False, tolerance=0.001000) -> bool
Load anim sequence into this control rig section

Args:
    movie_scene_section (MovieSceneSection): The MovieSceneSectionto load into
    anim_sequence (AnimSequence): The Sequence to load
    skel_mesh_comp (SkeletalMeshComponent): 
    start_frame (FrameNumber): Frame to insert the animation
    time_unit (SequenceTimeUnit): Unit for all frame and time values, either in display rate or tick resolution
    key_reduce (bool): If true do key reduction based upon Tolerance, if false don't
    tolerance (float): If reducing keys, tolerance about which keys will be removed, smaller tolerance, more keys usually.

Returns:
    bool: returns True if successful, False otherwise

#### move_constraint_key

X.move_constraint_key(constraint, constraint_section, time, new_time, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Move the constraint active key in the current open Sequencer

Args:
    constraint (TickableConstraint): 
    constraint_section (MovieSceneSection): Section containing Cosntraint Key
    time (FrameNumber): Original time of the constraint key
    new_time (FrameNumber): New time for the constraint key
    time_unit (SequenceTimeUnit): Unit for the time params, either in display rate or tick resolution

Returns:
    bool: Will return false if function fails, for example if there is no key at this time it will fail, or if the new time is invalid it could fail also

#### move_control_rig_space

X.move_control_rig_space(sequence, control_rig, control_name, time, new_time, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Move the Control Rig Space Key for the Control at the specified time to the new time. This will also move any Control Rig keys at this space switch boundary.

Args:
    sequence (LevelSequence): Sequence to set the space
    control_rig (ControlRig): ControlRig with the Control
    control_name (Name): The name of the Control
    time (FrameNumber): Original time of the space key
    new_time (FrameNumber): New time for the space key
    time_unit (SequenceTimeUnit): Unit for the time params, either in display rate or tick resolution

Returns:
    bool: Will return false if function fails, for example if there is no key at this time it will fail, or if the new time is invalid it could fail also

#### rename_control_rig_control_channels

X.rename_control_rig_control_channels(sequence, control_rig, old_control_names, new_control_names) -> bool
Rename the Control Rig Channels in Sequencer to the specified new control names, which should be present on the Control Rig

Args:
    sequence (LevelSequence): Sequence to rename controls
    control_rig (ControlRig): ControlRig to rename controls
    old_control_names (Array[Name]): The name of the old Control Rig Control Channels to change. Will be replaced by the corresponding name in the InNewControlNames array
    new_control_names (Array[Name]): The name of the new Control Rig Channels

Returns:
    bool: Return true if the function succeeds, false if it doesn't which can happen if the name arrays don't match in size or any of the new Control Names aren't valid

#### set_constraint_active_key

X.set_constraint_active_key(constraint, active, frame, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Set the constraint active key in the current open Sequencer

Args:
    constraint (TickableConstraint): The constraint to set the key
    active (bool): Whether or not it's active
    frame (FrameNumber): 
    time_unit (SequenceTimeUnit): Unit for the time params, either in display rate or tick resolution

Returns:
    bool: Returns true if we set the constraint to be the passed in value, false if not. We may not do so if the value is the same.

#### set_control_rig_apply_mode

X.set_control_rig_apply_mode(control_rig, apply_mode) -> bool
Set the FK Control Rig to apply mode

Args:
    control_rig (ControlRig): Rig to set
    apply_mode (ControlRigFKRigExecuteMode): Set the EControlRigFKRigExecuteMode mode (Replace,Addtiive or Direct)

Returns:
    bool: returns True if the mode was set, may not be set if the Control Rig doesn't support these modes currently only FKControlRig's do.

#### set_control_rig_space

X.set_control_rig_space(sequence, control_rig, control_name, space_key, time, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
* Set the a key for the Control Rig Space for the Control at the specified time. If space is the same as the current no key witll be set.
*
*

Args:
    sequence (LevelSequence): Sequence to set the space *
    control_rig (ControlRig): ControlRig with the Control *
    control_name (Name): The name of the Control *
    space_key (RigElementKey): The new space for the Control *
    time (FrameNumber): Time to change the space. *
    time_unit (SequenceTimeUnit): Unit for the InTime, either in display rate or tick resolution

Returns:
    bool:

#### set_control_rig_world_transform

X.set_control_rig_world_transform(level_sequence, control_rig, control_name, frame, world_transform, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's World Transform at a specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set transforms for. Must be loaded in Level Editor.
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control
    frame (FrameNumber): Time to set the transform
    world_transform (Transform): World Transform to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): Whether or not to set a key.

#### set_control_rig_world_transforms

X.set_control_rig_world_transforms(level_sequence, control_rig, control_name, frames, world_transforms, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's World Transforms at a specific times.

Args:
    level_sequence (LevelSequence): Active Sequence to set transforms for. Must be loaded in Level Editor.
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control
    frames (Array[FrameNumber]): Times to set the transform
    world_transforms (Array[Transform]): 
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_controls_mask

X.set_controls_mask(section, control_names, visible) -> None
Set the controls mask for the given ControlNames

Args:
    section (MovieSceneSection): 
    control_names (Array[Name]): 
    visible (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_local_control_rig_bool

X.set_local_control_rig_bool(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's bool value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a bool control
    frame (FrameNumber): Time to set the value
    value (bool): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_bools

X.set_local_control_rig_bools(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's bool values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a bool control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[bool]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_euler_transform

X.set_local_control_rig_euler_transform(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's EulerTransform value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a EulerTransform control
    frame (FrameNumber): Time to set the value
    value (EulerTransform): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_euler_transforms

X.set_local_control_rig_euler_transforms(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's EulerTransform values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a EulerTransform control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[EulerTransform]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_float

X.set_local_control_rig_float(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's float value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a float control
    frame (FrameNumber): Time to set the value
    value (float): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_floats

X.set_local_control_rig_floats(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's float values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a float control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[float]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_int

X.set_local_control_rig_int(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's int value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a int control
    frame (FrameNumber): Time to set the value
    value (int32): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_ints

X.set_local_control_rig_ints(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's int values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a int control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[int32]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_position

X.set_local_control_rig_position(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's Position value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Position control
    frame (FrameNumber): Time to set the value
    value (Vector): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_positions

X.set_local_control_rig_positions(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's Position values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Position control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[Vector]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_rotator

X.set_local_control_rig_rotator(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's Rotator value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Rotator control
    frame (FrameNumber): Time to set the value
    value (Rotator): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_rotators

X.set_local_control_rig_rotators(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's Rotator values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Rotator control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[Rotator]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_scale

X.set_local_control_rig_scale(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's Scale value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Scale control
    frame (FrameNumber): Time to set the value
    value (Vector): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_scales

X.set_local_control_rig_scales(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's Scale values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Scale control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[Vector]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_transform

X.set_local_control_rig_transform(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's Transform value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Transform control
    frame (FrameNumber): Time to set the value
    value (Transform): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_transform_no_scale

X.set_local_control_rig_transform_no_scale(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's TransformNoScale value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a TransformNoScale control
    frame (FrameNumber): Time to set the value
    value (TransformNoScale): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### set_local_control_rig_transform_no_scales

X.set_local_control_rig_transform_no_scales(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's TransformNoScale values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a TransformNoScale control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[TransformNoScale]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_transforms

X.set_local_control_rig_transforms(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's Transform values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Transform control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[Transform]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_vector2_ds

X.set_local_control_rig_vector2_ds(level_sequence, control_rig, control_name, frames, values, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> None
Set ControlRig Control's Vector2D values at specific times

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Vector2D control
    frames (Array[FrameNumber]): Times to set the values
    values (Array[Vector2D]): The values to set at those times
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

#### set_local_control_rig_vector2d

X.set_local_control_rig_vector2d(level_sequence, control_rig, control_name, frame, value, time_unit=SequenceTimeUnit.DISPLAY_RATE, set_key=True) -> None
Set ControlRig Control's Vector2D value at specific time

Args:
    level_sequence (LevelSequence): Active Sequence to set value on
    control_rig (ControlRig): The ControlRig
    control_name (Name): Name of the Control, should be a Vector2D control
    frame (FrameNumber): Time to set the value
    value (Vector2D): The value to set
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution
    set_key (bool): If True set a key, if not just set the value

#### show_all_controls

X.show_all_controls(section) -> None
Shows all of the controls for the given section

Args:
    section (MovieSceneSection):

#### snap_control_rig

X.snap_control_rig(level_sequence, start_frame, end_frame, children_to_snap, parent_to_snap, snap_settings, time_unit=SequenceTimeUnit.DISPLAY_RATE) -> bool
Peform a Snap operation to snap the children to the parent.

Args:
    level_sequence (LevelSequence): Active Sequence to snap
    start_frame (FrameNumber): Beginning of the snap
    end_frame (FrameNumber): End of the snap
    children_to_snap (ControlRigSnapperSelection): The children objects that snap and get keys set onto. They need to live in an active Sequencer in the level editor
    parent_to_snap (ControlRigSnapperSelection): The parent object to snap relative to. If animated, it needs to live in an active Sequencer in the level editor
    snap_settings (ControlRigSnapSettings): Settings to use
    time_unit (SequenceTimeUnit): Unit for frame values, either in display rate or tick resolution

Returns:
    bool:

#### tween_control_rig

X.tween_control_rig(level_sequence, control_rig, tween_value) -> bool
Peform a Tween operation on the current active sequencer time(must be visible).

Args:
    level_sequence (LevelSequence): The LevelSequence that's loaded in the editor
    control_rig (ControlRig): The Control Rig to tween.
    tween_value (float): The tween value to use, range from -1(blend to previous) to 1(blend to next)

Returns:
    bool:


---

## ControlRigShapeLibrary

Control Rig Shape Library

**C++ Source:**

- **Plugin**: ControlRig
- **Module**: ControlRig
- **File**: ControlRigGizmoLibrary.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``default_material`` (Material):  [Read-Write]
- ``default_shape`` (ControlRigShapeDefinition):  [Read-Write]
- ``material_color_parameter`` (Name):  [Read-Write]
- ``shapes`` (Array[ControlRigShapeDefinition]):  [Read-Write]
- ``x_ray_material`` (Material):  [Read-Write]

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

## LayeredBoneBlendLibrary

Exposes operations to be performed on a layered bone blend anim node.

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: LayeredBoneBlendLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_layered_blend_per_bone_pure

X.convert_to_layered_blend_per_bone_pure(node) -> (layered_bone_blend=LayeredBoneBlendReference, result=bool)
Get a layered bone blend context from an anim node context (pure).

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    layered_bone_blend (LayeredBoneBlendReference): 

    result (bool):

#### convert_to_layered_bone_blend

X.convert_to_layered_bone_blend(node) -> (LayeredBoneBlendReference, result=AnimNodeReferenceConversionResult)
Get a layered bone blend context from an anim node context.

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### get_num_poses

X.get_num_poses(layered_bone_blend) -> int32
Get the number of poses that a layered bone blend node has (this does not include the base pose)

Args:
    layered_bone_blend (LayeredBoneBlendReference): 

Returns:
    int32:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_blend_mask

X.set_blend_mask(update_context, layered_bone_blend, pose_index, blend_mask_name) -> LayeredBoneBlendReference
Sets the currently-used blend mask for a blended input pose by name.

Args:
    update_context (AnimUpdateContext): The update context to use. This is used to extract the current skeleton to derive the blend mask from
    layered_bone_blend (LayeredBoneBlendReference): A reference to the node
    pose_index (int32): The pose index to set the blend mask for
    blend_mask_name (Name): The name of the blend mask to use

Returns:
    LayeredBoneBlendReference:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LinkedAnimGraphLibrary

Exposes operations to be performed on anim node contexts

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: LinkedAnimGraphLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_linked_anim_graph

X.convert_to_linked_anim_graph(node) -> (LinkedAnimGraphReference, result=AnimNodeReferenceConversionResult)
Get a linked anim graph reference from an anim node reference

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### convert_to_linked_anim_graph_pure

X.convert_to_linked_anim_graph_pure(node) -> (linked_anim_graph=LinkedAnimGraphReference, result=bool)
Get a linked anim graph reference from an anim node reference (pure)

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    linked_anim_graph (LinkedAnimGraphReference): 

    result (bool):

#### get_linked_anim_instance

X.get_linked_anim_instance(node) -> AnimInstance
Get the linked instance is hosted by this node. If the node does not host an instance then HasLinkedAnimInstance will return false

Args:
    node (LinkedAnimGraphReference): 

Returns:
    AnimInstance:

#### has_linked_anim_instance

X.has_linked_anim_instance(node) -> bool
Returns whether the node hosts an instance (e.g. linked anim graph or layer)

Args:
    node (LinkedAnimGraphReference): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## MovieSceneBindingExtensions

Function library containing methods that should be hoisted onto FMovieSceneBindingProxies for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneBindingExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_track

X.add_track(binding, track_type) -> MovieSceneTrack
Add a new track to the specified binding

Args:
    binding (MovieSceneBindingProxy): The binding to add tracks to
    track_type (type(Class)): A UMovieSceneTrack class type specifying the type of track to create

Returns:
    MovieSceneTrack: The newly created track, if successful

#### find_tracks_by_exact_type

X.find_tracks_by_exact_type(binding, track_type) -> Array[MovieSceneTrack]
Find all tracks within a given binding of the specified type, not allowing sub-classed types

Args:
    binding (MovieSceneBindingProxy): The binding to find tracks in
    track_type (type(Class)): A UMovieSceneTrack class type specifying the exact types of track to return

Returns:
    Array[MovieSceneTrack]: An array containing any tracks that are exactly the same as the type specified

#### find_tracks_by_type

X.find_tracks_by_type(binding, track_type) -> Array[MovieSceneTrack]
Find all tracks within a given binding of the specified type

Args:
    binding (MovieSceneBindingProxy): The binding to find tracks in
    track_type (type(Class)): A UMovieSceneTrack class type specifying which types of track to return

Returns:
    Array[MovieSceneTrack]: An array containing any tracks that match the type specified

#### get_child_possessables

X.get_child_possessables(binding) -> Array[MovieSceneBindingProxy]
Get all the children of this binding

Args:
    binding (MovieSceneBindingProxy): The binding to to get children of

Returns:
    Array[MovieSceneBindingProxy]: An array containing all the binding's children

#### get_display_name

X.get_display_name(binding) -> Text
Get this binding's name

Args:
    binding (MovieSceneBindingProxy): The binding to get the name of

Returns:
    Text: The display name of the binding

#### get_id

X.get_id(binding) -> Guid
Get this binding's ID

Args:
    binding (MovieSceneBindingProxy): The binding to get the ID of

Returns:
    Guid: The guid that uniquely represents this binding

#### get_object_template

X.get_object_template(binding) -> Object
Get this binding's object template

Args:
    binding (MovieSceneBindingProxy): The binding to get the object template of

Returns:
    Object: The object template of the binding

#### get_parent

X.get_parent(binding) -> MovieSceneBindingProxy
Get the parent of this binding

Args:
    binding (MovieSceneBindingProxy): The binding to get the parent of

Returns:
    MovieSceneBindingProxy: The binding's parent

#### get_possessed_object_class

X.get_possessed_object_class(binding) -> type(Class)
Get this binding's possessed object class

Args:
    binding (MovieSceneBindingProxy): The binding to get the possessed object class of

Returns:
    type(Class): The possessed object class of the binding

#### get_sorting_order

X.get_sorting_order(binding) -> int32
Get the sorting order for this binding

Args:
    binding (MovieSceneBindingProxy): The binding to get the sorting order from

Returns:
    int32: The sorting order of the requested binding

#### get_tracks

X.get_tracks(binding) -> Array[MovieSceneTrack]
Get all the tracks stored within this binding

Args:
    binding (MovieSceneBindingProxy): The binding to find tracks in

Returns:
    Array[MovieSceneTrack]: An array containing all the binding's tracks

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### move_binding_contents

X.move_binding_contents(source_binding_id, destination_binding_id) -> None
Move all the contents (tracks, child bindings) of the specified binding ID onto another

Args:
    source_binding_id (MovieSceneBindingProxy): The identifier of the binding ID to move all tracks and children from
    destination_binding_id (MovieSceneBindingProxy): The identifier of the binding ID to move the contents to

#### remove

X.remove(binding) -> None
Remove the specified binding

Args:
    binding (MovieSceneBindingProxy): The binding to remove the track from

#### remove_track

X.remove_track(binding, track_to_remove) -> None
Remove the specified track from this binding

Args:
    binding (MovieSceneBindingProxy): The binding to remove the track from
    track_to_remove (MovieSceneTrack): The track to remove

#### set_display_name

X.set_display_name(binding, display_name) -> None
Set this binding's name

Args:
    binding (MovieSceneBindingProxy): The binding to get the name of
    display_name (Text):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_name

X.set_name(binding, name) -> None
Set this binding's object non-display name

Args:
    binding (MovieSceneBindingProxy): The binding to get the name of
    name (str): The name of the binding

#### set_parent

X.set_parent(binding, parent_binding) -> None
Set the parent to this binding

Args:
    binding (MovieSceneBindingProxy): The binding to set
    parent_binding (MovieSceneBindingProxy): The parent to set the InBinding to

#### set_sorting_order

X.set_sorting_order(binding, sorting_order) -> None
Set the sorting order for this binding

Args:
    binding (MovieSceneBindingProxy): The binding to get the sorting order from
    sorting_order (int32): The sorting order to set

#### set_spawnable_binding_id

X.set_spawnable_binding_id(binding, spawnable_binding_id) -> None
Set the spawnable id that the possessable binding should possess

Args:
    binding (MovieSceneBindingProxy): The binding to set
    spawnable_binding_id (MovieSceneObjectBindingID): The spawnable's binding id


---

## MovieSceneDoubleVectorTrackExtensions

Function library containing methods that should be hoisted onto UMovieSceneDoubleVectorTrack for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneVectorTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_num_channels_used

X.get_num_channels_used(track) -> int32
Get the number of channels used for this track

Args:
    track (MovieSceneDoubleVectorTrack): The track to query for the number of channels used

Returns:
    int32: The number of channels used for this track

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_num_channels_used

X.set_num_channels_used(track, num_channels_used) -> None
Set the number of channels used for this track

Args:
    track (MovieSceneDoubleVectorTrack): The track to set
    num_channels_used (int32): The number of channels to use for this track


---

## MovieSceneEventTrackExtensions

Function library containing methods that should be hoisted onto UMovieSceneEventTrack for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneEventTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_event_repeater_section

X.add_event_repeater_section(track) -> MovieSceneEventRepeaterSection
Create a new event repeater section for the given track

Args:
    track (MovieSceneEventTrack): 

Returns:
    MovieSceneEventRepeaterSection: The newly created event repeater section

#### add_event_trigger_section

X.add_event_trigger_section(track) -> MovieSceneEventTriggerSection
Create a new event trigger section for the given track

Args:
    track (MovieSceneEventTrack): 

Returns:
    MovieSceneEventTriggerSection: The newly created event trigger section

#### get_bound_object_property_class

X.get_bound_object_property_class(event_key) -> type(Class)
* Return the class of the bound object property
*
*

Args:
    event_key (MovieSceneEvent): The event key to get the bound object property from *

Returns:
    type(Class): The class of the bound object property

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## MovieSceneFloatVectorTrackExtensions

Function library containing methods that should be hoisted onto UMovieSceneFloatVectorTrack for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneVectorTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_num_channels_used

X.get_num_channels_used(track) -> int32
Get the number of channels used for this track

Args:
    track (MovieSceneFloatVectorTrack): The track to query for the number of channels used

Returns:
    int32: The number of channels used for this track

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_num_channels_used

X.set_num_channels_used(track, num_channels_used) -> None
Set the number of channels used for this track

Args:
    track (MovieSceneFloatVectorTrack): The track to set
    num_channels_used (int32): The number of channels to use for this track


---

## MovieSceneFolderExtensions

Function library containing methods that should be hoisted onto UMovieSceneFolders for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneFolderExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_child_folder

X.add_child_folder(target_folder, folder_to_add) -> bool
Add a child folder to the target folder

Args:
    target_folder (MovieSceneFolder): The folder to add a child folder to
    folder_to_add (MovieSceneFolder): The child folder to be added

Returns:
    bool: True if the addition is successful

#### add_child_master_track

X.add_child_master_track(folder, track) -> bool
Add Child Master Track
deprecated: AddChildMasterTrack is deprecated. Please use AddChildTrack instead

Args:
    folder (MovieSceneFolder): 
    track (MovieSceneTrack): 

Returns:
    bool:

#### add_child_object_binding

X.add_child_object_binding(folder, object_binding) -> bool
Add a guid for an object binding to this folder

Args:
    folder (MovieSceneFolder): The folder to add a child object to
    object_binding (MovieSceneBindingProxy): The binding to add to the folder

Returns:
    bool: True if the addition is successful

#### add_child_track

X.add_child_track(folder, track) -> bool
Add a track to this folder

Args:
    folder (MovieSceneFolder): The folder to add a child track to
    track (MovieSceneTrack): The track to add to the folder

Returns:
    bool: True if the addition is successful

#### get_child_folders

X.get_child_folders(folder) -> Array[MovieSceneFolder]
Get the child folders of a given folder

Args:
    folder (MovieSceneFolder): The folder to get the child folders of

Returns:
    Array[MovieSceneFolder]: The child folders associated with the given folder

#### get_child_master_tracks

X.get_child_master_tracks(folder) -> Array[MovieSceneTrack]
Get Child Master Tracks
deprecated: GetChildMasterTracks is deprecated. Please use GetChildTracks instead

Args:
    folder (MovieSceneFolder): 

Returns:
    Array[MovieSceneTrack]:

#### get_child_object_bindings

X.get_child_object_bindings(folder) -> Array[MovieSceneBindingProxy]
Get the object bindings contained by this folder

Args:
    folder (MovieSceneFolder): The folder to get the bindings of

Returns:
    Array[MovieSceneBindingProxy]: The object bindings under the given folder

#### get_child_tracks

X.get_child_tracks(folder) -> Array[MovieSceneTrack]
Get the tracks contained by this folder

Args:
    folder (MovieSceneFolder): The folder to get the tracks of

Returns:
    Array[MovieSceneTrack]: The tracks under the given folder

#### get_folder_color

X.get_folder_color(folder) -> Color
Get the display color of the given folder

Args:
    folder (MovieSceneFolder): The folder to get the display color of

Returns:
    Color: The display color of the given folder

#### get_folder_name

X.get_folder_name(folder) -> Name
Get the given folder's display name

Args:
    folder (MovieSceneFolder): The folder to use

Returns:
    Name: The target folder's name

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### remove_child_folder

X.remove_child_folder(target_folder, folder_to_remove) -> bool
Remove a child folder from the given folder

Args:
    target_folder (MovieSceneFolder): The folder from which to remove a child folder
    folder_to_remove (MovieSceneFolder): The child folder to be removed

Returns:
    bool: True if the removal succeeds

#### remove_child_master_track

X.remove_child_master_track(folder, track) -> bool
Remove Child Master Track
deprecated: RemoveChildMasterTrack is deprecated. Please use RemoveChildTrack instead

Args:
    folder (MovieSceneFolder): 
    track (MovieSceneTrack): 

Returns:
    bool:

#### remove_child_object_binding

X.remove_child_object_binding(folder, object_binding) -> bool
Remove an object binding from the given folder

Args:
    folder (MovieSceneFolder): The folder from which to remove an object binding
    object_binding (MovieSceneBindingProxy): The object binding to remove

Returns:
    bool: True if the operation succeeds

#### remove_child_track

X.remove_child_track(folder, track) -> bool
Remove a track from the given folder

Args:
    folder (MovieSceneFolder): The folder from which to remove a track
    track (MovieSceneTrack): The track to remove

Returns:
    bool: True if the removal succeeds

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_folder_color

X.set_folder_color(folder, folder_color) -> bool
Set the display color of the given folder

Args:
    folder (MovieSceneFolder): The folder to set the display color of
    folder_color (Color): The new display color for the folder

Returns:
    bool: True if the folder's display color is set successfully

#### set_folder_name

X.set_folder_name(folder, folder_name) -> bool
Set the name of the given folder

Args:
    folder (MovieSceneFolder): The folder to set the name of
    folder_name (Name): The new name for the folder

Returns:
    bool: True if the setting of the folder name succeeds


---

## MovieScenePropertyTrackExtensions

Function library containing methods that should be hoisted onto UMovieScenePropertyTrack for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieScenePropertyTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_byte_track_enum

X.get_byte_track_enum(track) -> Enum
Get this byte track's enum

Args:
    track (MovieSceneByteTrack): The track to use

Returns:
    Enum: The enum for this byte track

#### get_object_property_class

X.get_object_property_class(track) -> type(Class)
Get this object property track's property class

Args:
    track (MovieSceneObjectPropertyTrack): The track to use

Returns:
    type(Class): The property class for this object property track

#### get_property_name

X.get_property_name(track) -> Name
Get this track's property name

Args:
    track (MovieScenePropertyTrack): The track to use

Returns:
    Name: This track's property name

#### get_property_path

X.get_property_path(track) -> str
Get this track's property path

Args:
    track (MovieScenePropertyTrack): The track to use

Returns:
    str: This track's property path

#### get_unique_track_name

X.get_unique_track_name(track) -> Name
Get this track's unique name

Args:
    track (MovieScenePropertyTrack): The track to use

Returns:
    Name: This track's unique name

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_byte_track_enum

X.set_byte_track_enum(track, enum) -> None
Set this byte track's enum

Args:
    track (MovieSceneByteTrack): The track to use
    enum (Enum): The enum to set

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_object_property_class

X.set_object_property_class(track, property_class) -> None
Set this object property track's property class

Args:
    track (MovieSceneObjectPropertyTrack): The track to use
    property_class (type(Class)): The property class to set

#### set_property_name_and_path

X.set_property_name_and_path(track, property_name, property_path) -> None
Set this track's property name and path

Args:
    track (MovieScenePropertyTrack): The track to use
    property_name (Name): The property name
    property_path (str): The property path


---

## MovieSceneSectionExtensions

Function library containing methods that should be hoisted onto UMovieSceneSections for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneSectionExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_all_channels

X.get_all_channels(section) -> Array[MovieSceneScriptingChannel]
Find all channels that belong to the specified UMovieSceneSection. Some sections have many channels (such as
Transforms containing 9 double channels to represent Translation/Rotation/Scale), and a section may have mixed
channel types.

Args:
    section (MovieSceneSection): The section to use.

Returns:
    Array[MovieSceneScriptingChannel]: An array containing any key channels that match the type specified

#### get_auto_size_end_frame

X.get_auto_size_end_frame(section) -> int32
Get end frame of the AutoSize. Will throw an exception if section has no end frame, use GetAutoSizeHasEndFrame to check first.

Args:
    section (MovieSceneSection): The section being queried

Returns:
    int32: The end frame of the AutoSize data.

#### get_auto_size_end_frame_seconds

X.get_auto_size_end_frame_seconds(section) -> float
Get end time of the AutoSize seconds. Will throw an exception if section has no end frame, use GetAutoSizeHasEndFrame to check first.

Args:
    section (MovieSceneSection): The section being queried

Returns:
    float: The end frame of the AutoSize data in seconds.

#### get_auto_size_has_end_frame

X.get_auto_size_has_end_frame(section) -> bool
Checks to see if this section has an AutoSize implementation, and if so, if that implementation has a end frame.

Args:
    section (MovieSceneSection): The section being queried

Returns:
    bool: Whether this section has a valid autosize range, and a valid end frame

#### get_auto_size_has_start_frame

X.get_auto_size_has_start_frame(section) -> bool
Checks to see if this section has an AutoSize implementation, and if so, if that implementation has a start frame.

Args:
    section (MovieSceneSection): The section being queried

Returns:
    bool: Whether this section has a valid autosize range, and a valid start frame

#### get_auto_size_start_frame

X.get_auto_size_start_frame(section) -> int32
Get start frame of the AutoSize. Will throw an exception if section has no start frame, use GetAutoSizeHasStartFrame to check first.

Args:
    section (MovieSceneSection): The section being queried

Returns:
    int32: The start frame of the AutoSize data.

#### get_auto_size_start_frame_seconds

X.get_auto_size_start_frame_seconds(section) -> float
Get start time of the AutoSize in seconds. Will throw an exception if section has no start frame, use GetAutoSizeHasStartFrame to check first.

Args:
    section (MovieSceneSection): The section being queried

Returns:
    float: The start frame of the AutoSize data in seconds.

#### get_channels_by_type

X.get_channels_by_type(section, channel_type) -> Array[MovieSceneScriptingChannel]
Find all channels that belong to the specified UMovieSceneSection that match the specific type. This will filter out any children who do not inherit
from the specified type for you.

Args:
    section (MovieSceneSection): The section to use.
    channel_type (type(Class)): The class type to look for.

Returns:
    Array[MovieSceneScriptingChannel]: An array containing any key channels that match the type specified

#### get_end_frame

X.get_end_frame(section) -> int32
Get end frame. Will throw an exception if section has no end frame, use HasEndFrame to check first.

Args:
    section (MovieSceneSection): The section within which to get the end frame

Returns:
    int32: End frame of this section

#### get_end_frame_seconds

X.get_end_frame_seconds(section) -> float
Get end time in seconds. Will throw an exception if section has no end frame, use HasEndFrame to check first.

Args:
    section (MovieSceneSection): The section within which to get the end time

Returns:
    float: End time of this section

#### get_parent_sequence_frame

X.get_parent_sequence_frame(section, frame, parent_sequence) -> int32
Get the frame in the space of its parent sequence

Args:
    section (MovieSceneSubSection): The section that the InFrame is local to
    frame (int32): The desired local frame
    parent_sequence (MovieSceneSequence): The parent sequence to traverse from

Returns:
    int32: The frame at the parent sequence

#### get_start_frame

X.get_start_frame(section) -> int32
Get start frame. Will throw an exception if section has no start frame, use HasStartFrame to check first.

Args:
    section (MovieSceneSection): The section within which to get the start frame

Returns:
    int32: Start frame of this section

#### get_start_frame_seconds

X.get_start_frame_seconds(section) -> float
Get start time in seconds. Will throw an exception if section has no start frame, use HasStartFrame to check first.

Args:
    section (MovieSceneSection): The section within which to get the start time

Returns:
    float: Start time of this section

#### has_end_frame

X.has_end_frame(section) -> bool
Has end frame

Args:
    section (MovieSceneSection): The section being queried

Returns:
    bool: Whether this section has a valid end frame (else infinite)

#### has_start_frame

X.has_start_frame(section) -> bool
Has start frame

Args:
    section (MovieSceneSection): The section being queried

Returns:
    bool: Whether this section has a valid start frame (else infinite)

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_end_frame

X.set_end_frame(section, end_frame) -> None
Set end frame

Args:
    section (MovieSceneSection): The section within which to set the end frame
    end_frame (int32): The desired start frame for this section

#### set_end_frame_bounded

X.set_end_frame_bounded(section, is_bounded) -> None
Set end frame bounded

Args:
    section (MovieSceneSection): The section to set whether the end frame is bounded or not
    is_bounded (bool):

#### set_end_frame_seconds

X.set_end_frame_seconds(section, end_time) -> None
Set end time in seconds

Args:
    section (MovieSceneSection): The section within which to set the end time
    end_time (float): The desired end time for this section

#### set_range

X.set_range(section, start_frame, end_frame) -> None
Set range

Args:
    section (MovieSceneSection): The section within which to set the range
    start_frame (int32): The desired start frame for this section
    end_frame (int32): The desired end frame for this section

#### set_range_seconds

X.set_range_seconds(section, start_time, end_time) -> None
Set range in seconds

Args:
    section (MovieSceneSection): The section within which to set the range
    start_time (float): The desired start frame for this section
    end_time (float): The desired end frame for this section

#### set_start_frame

X.set_start_frame(section, start_frame) -> None
Set start frame

Args:
    section (MovieSceneSection): The section within which to set the start frame
    start_frame (int32): The desired start frame for this section

#### set_start_frame_bounded

X.set_start_frame_bounded(section, is_bounded) -> None
Set start frame bounded

Args:
    section (MovieSceneSection): The section to set whether the start frame is bounded or not
    is_bounded (bool):

#### set_start_frame_seconds

X.set_start_frame_seconds(section, start_time) -> None
Set start time in seconds

Args:
    section (MovieSceneSection): The section within which to set the start time
    start_time (float): The desired start time for this section


---

## MovieSceneSequenceExtensions

Function library containing methods that should be hoisted onto UMovieSceneSequences for scripting purposes

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneSequenceExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_marked_frame

X.add_marked_frame(sequence, marked_frame) -> int32
* Add a given user marked frame.
* A unique label will be generated if the marked frame label is empty
*
*
InMarkedFrame: The given user marked frame to add *

Args:
    sequence (MovieSceneSequence): 
    marked_frame (MovieSceneMarkedFrame): 

Returns:
    int32: The index to the newly added marked frame

#### add_master_track

X.add_master_track(sequence, track_type) -> MovieSceneTrack
Add Master Track
deprecated: AddMasterTrack is deprecated. Please use AddTrack instead

Args:
    sequence (MovieSceneSequence): 
    track_type (type(Class)): 

Returns:
    MovieSceneTrack:

#### add_possessable

X.add_possessable(sequence, object_to_possess) -> MovieSceneBindingProxy
Add a new binding to this sequence that will possess the specified object

Args:
    sequence (MovieSceneSequence): The sequence to add a possessable to
    object_to_possess (Object): The object that this sequence should possess when evaluating

Returns:
    MovieSceneBindingProxy: A unique identifier for the new binding

#### add_root_folder_to_sequence

X.add_root_folder_to_sequence(sequence, new_folder_name) -> MovieSceneFolder
Add a root folder to the given sequence

Args:
    sequence (MovieSceneSequence): The sequence to add a folder to
    new_folder_name (str): The name to give the added folder

Returns:
    MovieSceneFolder: The newly created folder

#### add_spawnable_from_class

X.add_spawnable_from_class(sequence, class_to_spawn) -> MovieSceneBindingProxy
Add a new binding to this sequence that will spawn the specified object

Args:
    sequence (MovieSceneSequence): The sequence to add to
    class_to_spawn (type(Class)): A class or blueprint type to spawn for this binding

Returns:
    MovieSceneBindingProxy: A unique identifier for the new binding

#### add_spawnable_from_instance

X.add_spawnable_from_instance(sequence, object_to_spawn) -> MovieSceneBindingProxy
Add a new binding to this sequence that will spawn the specified object

Args:
    sequence (MovieSceneSequence): The sequence to add to
    object_to_spawn (Object): An object instance to use as a template for spawning

Returns:
    MovieSceneBindingProxy: A unique identifier for the new binding

#### add_track

X.add_track(sequence, track_type) -> MovieSceneTrack
Add a new track of the specified type

Args:
    sequence (MovieSceneSequence): The sequence to use
    track_type (type(Class)): A UMovieSceneTrack class type to create

Returns:
    MovieSceneTrack: The newly created track, if successful

#### are_marked_frames_locked

X.are_marked_frames_locked(sequence) -> bool
* Are marked frames locked
*
*

Args:
    sequence (MovieSceneSequence): 

Returns:
    bool: Whether the movie scene marked frames are locked

#### delete_marked_frame

X.delete_marked_frame(sequence, delete_index) -> None
* Delete the user marked frame by index.
*
*
DeleteIndex: The index to the user marked frame to delete

Args:
    sequence (MovieSceneSequence): 
    delete_index (int32):

#### delete_marked_frames

X.delete_marked_frames(sequence) -> None
* Delete all user marked frames

Args:
    sequence (MovieSceneSequence):

#### find_binding_by_id

X.find_binding_by_id(sequence, binding_id) -> MovieSceneBindingProxy
Attempt to locate a binding in this sequence by its Id

Args:
    sequence (MovieSceneSequence): The sequence within which to find the binding
    binding_id (Guid): The binding Id to look up

Returns:
    MovieSceneBindingProxy: A unique identifier for the binding, or invalid

#### find_binding_by_name

X.find_binding_by_name(sequence, name) -> MovieSceneBindingProxy
Attempt to locate a binding in this sequence by its name

Args:
    sequence (MovieSceneSequence): The sequence within which to find the binding
    name (str): The display name of the binding to look up

Returns:
    MovieSceneBindingProxy: A unique identifier for the binding, or invalid

#### find_marked_frame_by_frame_number

X.find_marked_frame_by_frame_number(sequence, frame_number) -> int32
* Find the user marked frame by frame number
*
*
InFrameNumber: The frame number of the user marked frame to find

Args:
    sequence (MovieSceneSequence): 
    frame_number (FrameNumber): 

Returns:
    int32:

#### find_marked_frame_by_label

X.find_marked_frame_by_label(sequence, label) -> int32
* Find the user marked frame by label
*
*
InLabel: The label to the user marked frame to find

Args:
    sequence (MovieSceneSequence): 
    label (str): 

Returns:
    int32:

#### find_master_tracks_by_exact_type

X.find_master_tracks_by_exact_type(sequence, track_type) -> Array[MovieSceneTrack]
Find Master Tracks by Exact Type
deprecated: FindMasterTracksByExactType is deprecated. Please use FindTracksByExactType instead

Args:
    sequence (MovieSceneSequence): 
    track_type (type(Class)): 

Returns:
    Array[MovieSceneTrack]:

#### find_master_tracks_by_type

X.find_master_tracks_by_type(sequence, track_type) -> Array[MovieSceneTrack]
Find Master Tracks by Type
deprecated: FindMasterTracksByType is deprecated. Please use FindTracksByType instead

Args:
    sequence (MovieSceneSequence): 
    track_type (type(Class)): 

Returns:
    Array[MovieSceneTrack]:

#### find_next_marked_frame

X.find_next_marked_frame(sequence, frame_number, forward) -> int32
* Find the next/previous user marked frame from the given frame number
*
*
InFrameNumber: The frame number to find the next/previous user marked frame from *
bForward: Find forward from the given frame number.

Args:
    sequence (MovieSceneSequence): 
    frame_number (FrameNumber): 
    forward (bool): 

Returns:
    int32:

#### find_tracks_by_exact_type

X.find_tracks_by_exact_type(sequence, track_type) -> Array[MovieSceneTrack]
Find all tracks of the specified type, not allowing sub-classed types

Args:
    sequence (MovieSceneSequence): The sequence to use
    track_type (type(Class)): A UMovieSceneTrack class type specifying the exact types of track to return

Returns:
    Array[MovieSceneTrack]: An array containing any tracks that are exactly the same as the type specified

#### find_tracks_by_type

X.find_tracks_by_type(sequence, track_type) -> Array[MovieSceneTrack]
Find all tracks of the specified type

Args:
    sequence (MovieSceneSequence): The sequence to use
    track_type (type(Class)): A UMovieSceneTrack class type specifying which types of track to return

Returns:
    Array[MovieSceneTrack]: An array containing any tracks that match the type specified

#### get_binding_id

X.get_binding_id(sequence, binding) -> MovieSceneObjectBindingID
Get the binding ID for a binding within a sequence.
note:: The resulting binding is only valid when applied to properties within the same sequence as this binding. Use GetPortableBindingID for bindings which live in different sub-sequences.

Args:
    sequence (MovieSceneSequence): 
    binding (MovieSceneBindingProxy): 

Returns:
    MovieSceneObjectBindingID: The binding's id

#### get_bindings

X.get_bindings(sequence) -> Array[MovieSceneBindingProxy]
Get all the bindings in this sequence

Args:
    sequence (MovieSceneSequence): The sequence to get bindings for

Returns:
    Array[MovieSceneBindingProxy]: An array of unique identifiers for all the bindings in this sequence

#### get_clock_source

X.get_clock_source(sequence) -> UpdateClockSource
Get the clock source for this sequence

Args:
    sequence (MovieSceneSequence): 

Returns:
    UpdateClockSource: The clock source for this sequence

#### get_display_rate

X.get_display_rate(sequence) -> FrameRate
Gets this sequence's display rate

Args:
    sequence (MovieSceneSequence): The sequence to use

Returns:
    FrameRate: The display rate that this sequence is displayed as

#### get_evaluation_type

X.get_evaluation_type(sequence) -> MovieSceneEvaluationType
Get the evaluation type for this sequence

Args:
    sequence (MovieSceneSequence): 

Returns:
    MovieSceneEvaluationType: The evaluation type for this sequence

#### get_marked_frames

X.get_marked_frames(sequence) -> Array[MovieSceneMarkedFrame]
*

Args:
    sequence (MovieSceneSequence): 

Returns:
    Array[MovieSceneMarkedFrame]: Return the user marked frames

#### get_master_tracks

X.get_master_tracks(sequence) -> Array[MovieSceneTrack]
Get Master Tracks
deprecated: GetMasterTracks is deprecated. Please use GetTracks instead

Args:
    sequence (MovieSceneSequence): 

Returns:
    Array[MovieSceneTrack]:

#### get_movie_scene

X.get_movie_scene(sequence) -> MovieScene
Get this sequence's movie scene data

Args:
    sequence (MovieSceneSequence): The sequence to use

Returns:
    MovieScene: This sequence's movie scene data object

#### get_playback_end

X.get_playback_end(sequence) -> int32
Get playback end of this sequence in display rate resolution

Args:
    sequence (MovieSceneSequence): The sequence within which to get the playback end

Returns:
    int32: Playback end of this sequence

#### get_playback_end_seconds

X.get_playback_end_seconds(sequence) -> float
Get playback end of this sequence in seconds

Args:
    sequence (MovieSceneSequence): The sequence within which to get the playback end

Returns:
    float: Playback end of this sequence

#### get_playback_range

X.get_playback_range(sequence) -> SequencerScriptingRange
Get playback range of this sequence in display rate resolution

Args:
    sequence (MovieSceneSequence): The sequence within which to get the playback range

Returns:
    SequencerScriptingRange: Playback range of this sequence

#### get_playback_start

X.get_playback_start(sequence) -> int32
Get playback start of this sequence in display rate resolution

Args:
    sequence (MovieSceneSequence): The sequence within which to get the playback start

Returns:
    int32: Playback start of this sequence

#### get_playback_start_seconds

X.get_playback_start_seconds(sequence) -> float
Get playback start of this sequence in seconds

Args:
    sequence (MovieSceneSequence): The sequence within which to get the playback start

Returns:
    float: Playback start of this sequence

#### get_portable_binding_id

X.get_portable_binding_id(root_sequence, destination_sequence, binding) -> MovieSceneObjectBindingID
Get a portable binding ID for a binding that resides in a different sequence to the one where this binding will be resolved.
note:: This function must be used over GetBindingID when the target binding resides in different shots or sub-sequences.
note:: Only unique instances of sequences within a root sequences are supported

Args:
    root_sequence (MovieSceneSequence): The root sequence that contains both the destination sequence (that will resolve the binding ID) and the target sequence that contains the actual binding
    destination_sequence (MovieSceneSequence): The sequence that will own or resolve the resulting binding ID. For example, if the binding ID will be applied to a camera cut section pass the sequence that contains the camera cut track to this parameter.
    binding (MovieSceneBindingProxy): 

Returns:
    MovieSceneObjectBindingID: The binding's id

#### get_possessables

X.get_possessables(sequence) -> Array[MovieSceneBindingProxy]
Get all the possessables in this sequence

Args:
    sequence (MovieSceneSequence): The sequence to get possessables for

Returns:
    Array[MovieSceneBindingProxy]: Possessables in this sequence

#### get_root_folders_in_sequence

X.get_root_folders_in_sequence(sequence) -> Array[MovieSceneFolder]
Get the root folders in the provided sequence

Args:
    sequence (MovieSceneSequence): The sequence to retrieve folders from

Returns:
    Array[MovieSceneFolder]: The folders contained within the given sequence

#### get_spawnables

X.get_spawnables(sequence) -> Array[MovieSceneBindingProxy]
Get all the spawnables in this sequence

Args:
    sequence (MovieSceneSequence): The sequence to get spawnables for

Returns:
    Array[MovieSceneBindingProxy]: Spawnables in this sequence

#### get_tick_resolution

X.get_tick_resolution(sequence) -> FrameRate
Gets this sequence's tick resolution

Args:
    sequence (MovieSceneSequence): The sequence to use

Returns:
    FrameRate: The tick resolution of the sequence, defining the smallest unit of time representable on this sequence

#### get_tracks

X.get_tracks(sequence) -> Array[MovieSceneTrack]
Get all tracks

Args:
    sequence (MovieSceneSequence): The sequence to use

Returns:
    Array[MovieSceneTrack]: An array containing all tracks in this sequence

#### get_view_range_end

X.get_view_range_end(sequence) -> float
Get the sequence view range end in seconds

Args:
    sequence (MovieSceneSequence): 

Returns:
    float: The view range end time in seconds for this sequence

#### get_view_range_start

X.get_view_range_start(sequence) -> float
Get the sequence view range start in seconds

Args:
    sequence (MovieSceneSequence): 

Returns:
    float: The view range start time in seconds for this sequence

#### get_work_range_end

X.get_work_range_end(sequence) -> float
Get the sequence work range end in seconds

Args:
    sequence (MovieSceneSequence): 

Returns:
    float: The work range end time in seconds for this sequence

#### get_work_range_start

X.get_work_range_start(sequence) -> float
Get the sequence work range start in seconds

Args:
    sequence (MovieSceneSequence): 

Returns:
    float: The work range start time in seconds for this sequence

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_playback_range_locked

X.is_playback_range_locked(sequence) -> bool
* Is playback ranged locked
*
*

Args:
    sequence (MovieSceneSequence): 

Returns:
    bool: Whether the movie scene playback range is locked

#### is_read_only

X.is_read_only(sequence) -> bool
* Is read only
*
*

Args:
    sequence (MovieSceneSequence): 

Returns:
    bool: Whether the movie scene is read only or not

#### locate_bound_objects

X.locate_bound_objects(sequence, binding, context) -> Array[Object]
Locate all the objects that correspond to the specified object ID, using the specified context

Args:
    sequence (MovieSceneSequence): The sequence to locate bound objects for
    binding (MovieSceneBindingProxy): The object binding
    context (Object): Optional context to use to find the required object

Returns:
    Array[Object]: An array of all bound objects

#### make_range

X.make_range(sequence, start_frame, duration) -> SequencerScriptingRange
Make a new range for this sequence in its display rate

Args:
    sequence (MovieSceneSequence): The sequence within which to find the binding
    start_frame (int32): The frame at which to start the range
    duration (int32): The length of the range

Returns:
    SequencerScriptingRange: Specified sequencer range

#### make_range_seconds

X.make_range_seconds(sequence, start_time, duration) -> SequencerScriptingRange
Make a new range for this sequence in seconds

Args:
    sequence (MovieSceneSequence): The sequence within which to find the binding
    start_time (float): The time in seconds at which to start the range
    duration (float): The length of the range in seconds

Returns:
    SequencerScriptingRange: Specified sequencer range

#### remove_master_track

X.remove_master_track(sequence, track) -> bool
Remove Master Track
deprecated: RemoveMasterTrack is deprecated. Please use RemoveTrack instead

Args:
    sequence (MovieSceneSequence): 
    track (MovieSceneTrack): 

Returns:
    bool:

#### remove_root_folder_from_sequence

X.remove_root_folder_from_sequence(sequence, folder) -> None
Remove a root folder from the given sequence. Will throw an exception if the specified folder is not valid or not a root folder.

Args:
    sequence (MovieSceneSequence): The sequence That the folder belongs to
    folder (MovieSceneFolder): The folder to remove

#### remove_track

X.remove_track(sequence, track) -> bool
Removes a track

Args:
    sequence (MovieSceneSequence): The sequence to use
    track (MovieSceneTrack): The track to remove

Returns:
    bool: Whether the track was successfully removed

#### resolve_binding_id

X.resolve_binding_id(root_sequence, object_binding_id) -> MovieSceneBindingProxy
Make a binding for the given binding ID

Args:
    root_sequence (MovieSceneSequence): The root sequence that contains the sequence
    object_binding_id (MovieSceneObjectBindingID): 

Returns:
    MovieSceneBindingProxy: The new binding proxy

#### set_clock_source

X.set_clock_source(sequence, clock_source) -> None
Set the clock source for this sequence

Args:
    sequence (MovieSceneSequence): 
    clock_source (UpdateClockSource): The clock source to set for this sequence

#### set_display_rate

X.set_display_rate(sequence, display_rate) -> None
Sets this sequence's display rate

Args:
    sequence (MovieSceneSequence): The sequence to use
    display_rate (FrameRate): The display rate that this sequence is displayed as

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_evaluation_type

X.set_evaluation_type(sequence, evaluation_type) -> None
Set the evaluation type for this sequence

Args:
    sequence (MovieSceneSequence): 
    evaluation_type (MovieSceneEvaluationType): The evaluation type to set for this sequence

#### set_marked_frame

X.set_marked_frame(sequence, mark_index, frame_number) -> None
* Sets the frame number for the given marked frame index. Does not maintain sort. Call SortMarkedFrames
*
*
InMarkIndex: The given user marked frame index to edit *
InFrameNumber: The frame number to set

Args:
    sequence (MovieSceneSequence): 
    mark_index (int32): 
    frame_number (FrameNumber):

#### set_marked_frames_locked

X.set_marked_frames_locked(sequence, locked) -> None
* Set marked frames locked
*
*
bInLocked: Whether the movie scene marked frames should be locked

Args:
    sequence (MovieSceneSequence): 
    locked (bool):

#### set_playback_end

X.set_playback_end(sequence, end_frame) -> None
Set playback end of this sequence

Args:
    sequence (MovieSceneSequence): The sequence within which to set the playback end
    end_frame (int32): The desired end frame for this sequence

#### set_playback_end_seconds

X.set_playback_end_seconds(sequence, end_time) -> None
Set playback end of this sequence in seconds

Args:
    sequence (MovieSceneSequence): The sequence within which to set the playback end
    end_time (float): The desired end time in seconds for this sequence

#### set_playback_range_locked

X.set_playback_range_locked(sequence, locked) -> None
* Set playback range locked
*
*
bInLocked: Whether the movie scene playback range should be locked

Args:
    sequence (MovieSceneSequence): 
    locked (bool):

#### set_playback_start

X.set_playback_start(sequence, start_frame) -> None
Set playback start of this sequence

Args:
    sequence (MovieSceneSequence): The sequence within which to set the playback start
    start_frame (int32): The desired start frame for this sequence

#### set_playback_start_seconds

X.set_playback_start_seconds(sequence, start_time) -> None
Set playback start of this sequence in seconds

Args:
    sequence (MovieSceneSequence): The sequence within which to set the playback start
    start_time (float): The desired start time in seconds for this sequence

#### set_read_only

X.set_read_only(sequence, read_only) -> None
* Set read only
*
*
bInReadOnly: Whether the movie scene should be read only or not

Args:
    sequence (MovieSceneSequence): 
    read_only (bool):

#### set_tick_resolution

X.set_tick_resolution(sequence, tick_resolution) -> None
Sets this sequence's tick resolution and migrates frame times

Args:
    sequence (MovieSceneSequence): The sequence to use
    tick_resolution (FrameRate): The tick resolution of the sequence, defining the smallest unit of time representable on this sequence

#### set_tick_resolution_directly

X.set_tick_resolution_directly(sequence, tick_resolution) -> None
Sets this sequence's tick resolution directly without migrating frame times

Args:
    sequence (MovieSceneSequence): The sequence to use
    tick_resolution (FrameRate): The tick resolution of the sequence, defining the smallest unit of time representable on this sequence

#### set_view_range_end

X.set_view_range_end(sequence, end_time_in_seconds) -> None
Set the sequence view range end in seconds

Args:
    sequence (MovieSceneSequence): 
    end_time_in_seconds (float):

#### set_view_range_start

X.set_view_range_start(sequence, start_time_in_seconds) -> None
Set the sequence view range start in seconds

Args:
    sequence (MovieSceneSequence): 
    start_time_in_seconds (float): The desired view range start time in seconds for this sequence

#### set_work_range_end

X.set_work_range_end(sequence, end_time_in_seconds) -> None
Set the sequence work range end in seconds

Args:
    sequence (MovieSceneSequence): 
    end_time_in_seconds (float):

#### set_work_range_start

X.set_work_range_start(sequence, start_time_in_seconds) -> None
Set the sequence work range start in seconds

Args:
    sequence (MovieSceneSequence): 
    start_time_in_seconds (float): The desired work range start time in seconds for this sequence

#### sort_marked_frames

X.sort_marked_frames(sequence) -> None
* Sort the marked frames in chronological order

Args:
    sequence (MovieSceneSequence):


---

## MovieSceneTrackExtensions

Function library containing methods that should be hoisted onto UMovieSceneTracks for scripting

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: MovieSceneTrackExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_section

X.add_section(track) -> MovieSceneSection
Add a new section to this track

Args:
    track (MovieSceneTrack): The track to use

Returns:
    MovieSceneSection: The newly create section if successful

#### get_color_tint

X.get_color_tint(track) -> Color
Get the color tint for this track

Args:
    track (MovieSceneTrack): The track to get the color tint from

Returns:
    Color: The color tint of the requested track

#### get_display_name

X.get_display_name(track) -> Text
Get this track's display name

Args:
    track (MovieSceneTrack): The track to use

Returns:
    Text: This track's display name

#### get_section_to_key

X.get_section_to_key(track) -> MovieSceneSection
Get the section to key for this track

Args:
    track (MovieSceneTrack): The track to get the section to key for

Returns:
    MovieSceneSection: The section to key for the requested track

#### get_sections

X.get_sections(track) -> Array[MovieSceneSection]
Access all this track's sections

Args:
    track (MovieSceneTrack): The track to use

Returns:
    Array[MovieSceneSection]: An array of this track's sections

#### get_sorting_order

X.get_sorting_order(track) -> int32
Get the sorting order for this track

Args:
    track (MovieSceneTrack): The track to get the sorting order from

Returns:
    int32: The sorting order of the requested track

#### get_track_row_display_name

X.get_track_row_display_name(track, row_index) -> Text
Get this track row's display name

Args:
    track (MovieSceneTrack): The track to use
    row_index (int32): The row index for the track

Returns:
    Text: This track's display name

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### remove_section

X.remove_section(track, section) -> None
Remove the specified section

Args:
    track (MovieSceneTrack): The track to remove the section from, if present
    section (MovieSceneSection): The section to remove

#### set_color_tint

X.set_color_tint(track, color_tint) -> None
Set the color tint for this track

Args:
    track (MovieSceneTrack): The track to set the color tint for
    color_tint (Color): The color tint to set

#### set_display_name

X.set_display_name(track, name) -> None
Set this track's display name

Args:
    track (MovieSceneTrack): The track to use
    name (Text): The name for this track

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_section_to_key

X.set_section_to_key(track, section) -> None
Set the section to key for this track. When properties for this section are modified externally,
this section will receive those modifications and act accordingly (add/update keys). This is
especially useful when there are multiple overlapping sections.

Args:
    track (MovieSceneTrack): The track to set the section to key for
    section (MovieSceneSection): The section to key for this track

#### set_sorting_order

X.set_sorting_order(track, sorting_order) -> None
Set the sorting order for this track

Args:
    track (MovieSceneTrack): The track to get the sorting order from
    sorting_order (int32): The sorting order to set

#### set_track_row_display_name

X.set_track_row_display_name(track, name, row_index) -> None
Set this track row's display name

Args:
    track (MovieSceneTrack): The track to use
    name (Text): The name for this track
    row_index (int32): The row index for the track


---

## MovieSceneVectorTrackExtensions

deprecated: 'MovieSceneVectorTrackExtensions' was renamed to 'MovieSceneFloatVectorTrackExtensions'.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_num_channels_used

X.get_num_channels_used(track) -> int32
Get the number of channels used for this track

Args:
    track (MovieSceneFloatVectorTrack): The track to query for the number of channels used

Returns:
    int32: The number of channels used for this track

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_num_channels_used

X.set_num_channels_used(track, num_channels_used) -> None
Set the number of channels used for this track

Args:
    track (MovieSceneFloatVectorTrack): The track to set
    num_channels_used (int32): The number of channels to use for this track


---

## RawAnimSequenceTrackExtensions

Raw Anim Sequence Track Extensions

**C++ Source:**

- **Module**: Engine
- **File**: AnimTypes.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_positional_keys

X.get_positional_keys(track) -> Array[Vector]
Returns the positional keys contained by the FRawAnimSequenceTrack

Args:
    track (RawAnimSequenceTrack): 

Returns:
    Array[Vector]:

#### get_rotational_keys

X.get_rotational_keys(track) -> Array[Quat]
Returns the rotational keys contained by the FRawAnimSequenceTrack

Args:
    track (RawAnimSequenceTrack): 

Returns:
    Array[Quat]:

#### get_scale_keys

X.get_scale_keys(track) -> Array[Vector]
Returns the scale keys contained by the FRawAnimSequenceTrack

Args:
    track (RawAnimSequenceTrack): 

Returns:
    Array[Vector]:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## RigVMFunctionLibrary

The Function Library is a graph used only to store
the sub graphs used for functions.

**C++ Source:**

- **Plugin**: RigVM
- **Module**: RigVMDeveloper
- **File**: RigVMFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### contains_link

x.contains_link(pin_path_representation) -> bool
Returns true if the graph contains a link given its string representation

Args:
    pin_path_representation (str): 

Returns:
    bool:

#### find_function

x.find_function(function_name) -> RigVMLibraryNode
Finds a function by name

Args:
    function_name (Name): 

Returns:
    RigVMLibraryNode:

#### find_function_for_node

x.find_function_for_node(node) -> RigVMLibraryNode
Finds a function by a node within a function (or a sub graph of that)

Args:
    node (RigVMNode): 

Returns:
    RigVMLibraryNode:

#### find_link

x.find_link(link_pin_path_representation) -> RigVMLink
Returns a link given its string representation,
for example "NodeA.Color.R -> NodeB.Translation.X"

Args:
    link_pin_path_representation (str): 

Returns:
    RigVMLink:

#### find_node

x.find_node(node_path) -> RigVMNode
Returns a Node given its path (or nullptr).
(for now this is the same as finding a node by its name.)

Args:
    node_path (str): 

Returns:
    RigVMNode:

#### find_node_by_name

x.find_node_by_name(node_name) -> RigVMNode
Returns a Node given its name (or nullptr).

Args:
    node_name (Name): 

Returns:
    RigVMNode:

#### find_pin

x.find_pin(pin_path) -> RigVMPin
Returns a Pin given its path, for example "Node.Color.R".

Args:
    pin_path (str): 

Returns:
    RigVMPin:

#### get_contained_graphs

x.get_contained_graphs(recursive=False) -> Array[RigVMGraph]
Returns all of the contained graphs

Args:
    recursive (bool): 

Returns:
    Array[RigVMGraph]:

#### get_default_function_library

x.get_default_function_library() -> RigVMFunctionLibrary
Returns the locally available function library

Returns:
    RigVMFunctionLibrary:

#### get_entry_node

x.get_entry_node() -> RigVMFunctionEntryNode
Returns the entry node of this graph

Returns:
    RigVMFunctionEntryNode:

#### get_event_names

x.get_event_names() -> Array[Name]
Returns array of event names

Returns:
    Array[Name]:

#### get_functions

x.get_functions() -> Array[RigVMLibraryNode]
Returns all of the stored functions

Returns:
    Array[RigVMLibraryNode]:

#### get_graph_depth

x.get_graph_depth() -> int32
Returns the root / top level parent graph of this graph (or this if it is the root graph)

Returns:
    int32:

#### get_graph_name

x.get_graph_name() -> str
Returns the name of this graph (as defined by the node path)

Returns:
    str:

#### get_input_arguments

x.get_input_arguments() -> Array[RigVMGraphVariableDescription]
Returns the input arguments of this graph

Returns:
    Array[RigVMGraphVariableDescription]:

#### get_links

x.get_links() -> Array[RigVMLink]
Returns all of the Links within this Graph.

Returns:
    Array[RigVMLink]:

#### get_local_variables

x.get_local_variables(include_input_arguments=False) -> Array[RigVMGraphVariableDescription]
Returns the local variables of this function

Args:
    include_input_arguments (bool): 

Returns:
    Array[RigVMGraphVariableDescription]:

#### get_node_path

x.get_node_path() -> str
Returns the path of this graph as defined by its invoking nodes

Returns:
    str:

#### get_nodes

x.get_nodes() -> Array[RigVMNode]
Returns all of the Nodes within this Graph.

Returns:
    Array[RigVMNode]:

#### get_output_arguments

x.get_output_arguments() -> Array[RigVMGraphVariableDescription]
Returns the output arguments of this graph

Returns:
    Array[RigVMGraphVariableDescription]:

#### get_parent_graph

x.get_parent_graph() -> RigVMGraph
Returns the parent graph of this graph

Returns:
    RigVMGraph:

#### get_reference_paths_for_function

x.get_reference_paths_for_function(function_name) -> Array[str]
Returns all references for a given function name

Args:
    function_name (Name): 

Returns:
    Array[str]:

#### get_references_for_function

x.get_references_for_function(function_name) -> Array[RigVMFunctionReferenceNode]
Returns all references for a given function name

Args:
    function_name (Name): 

Returns:
    Array[RigVMFunctionReferenceNode]:

#### get_return_node

x.get_return_node() -> RigVMFunctionReturnNode
Returns the return node of this graph

Returns:
    RigVMFunctionReturnNode:

#### get_root_graph

x.get_root_graph() -> RigVMGraph
Returns the root / top level parent graph of this graph (or this if it is the root graph)

Returns:
    RigVMGraph:

#### get_select_nodes

x.get_select_nodes() -> Array[Name]
Returns the names of all currently selected Nodes.

Returns:
    Array[Name]:

#### get_variable_descriptions

x.get_variable_descriptions() -> Array[RigVMGraphVariableDescription]
Returns a list of unique Variable descriptions within this Graph.
Multiple Variable Nodes can share the same description.

Returns:
    Array[RigVMGraphVariableDescription]:

#### is_node_selected

x.is_node_selected(node_name) -> bool
Returns true if a Node with a given name is selected.

Args:
    node_name (Name): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_root_graph

x.is_root_graph() -> bool
Returns true if this graph is a root / top level graph

Returns:
    bool:

#### is_top_level_graph

x.is_top_level_graph() -> bool
Returns true if this graph is the top level graph

Returns:
    bool:

#### set_default_function_library

x.set_default_function_library(function_library) -> None
Set Default Function Library

Args:
    function_library (RigVMFunctionLibrary):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## SequenceEvaluatorLibrary

Exposes operations to be performed on a sequence evaluator anim node
Note: Experimental and subject to change!

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: SequenceEvaluatorLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### advance_time

X.advance_time(update_context, sequence_evaluator, play_rate=1.000000) -> SequenceEvaluatorReference
Advance the current accumulated time of the sequence evaluator

Args:
    update_context (AnimUpdateContext): 
    sequence_evaluator (SequenceEvaluatorReference): 
    play_rate (float): 

Returns:
    SequenceEvaluatorReference:

#### convert_to_sequence_evaluator

X.convert_to_sequence_evaluator(node) -> (SequenceEvaluatorReference, result=AnimNodeReferenceConversionResult)
Get a sequence evaluator context from an anim node context

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### convert_to_sequence_evaluator_pure

X.convert_to_sequence_evaluator_pure(node) -> (sequence_evaluator=SequenceEvaluatorReference, result=bool)
Get a sequence evaluator context from an anim node context (pure)

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    sequence_evaluator (SequenceEvaluatorReference): 

    result (bool):

#### get_accumulated_time

X.get_accumulated_time(sequence_evaluator) -> float
Gets the current accumulated time of the sequence evaluator

Args:
    sequence_evaluator (SequenceEvaluatorReference): 

Returns:
    float:

#### get_sequence

X.get_sequence(sequence_evaluator) -> AnimSequenceBase
Gets the current sequence of the sequence evaluator

Args:
    sequence_evaluator (SequenceEvaluatorReference): 

Returns:
    AnimSequenceBase:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_explicit_time

X.set_explicit_time(sequence_evaluator, time) -> SequenceEvaluatorReference
Set the current accumulated time of the sequence evaluator

Args:
    sequence_evaluator (SequenceEvaluatorReference): 
    time (float): 

Returns:
    SequenceEvaluatorReference:

#### set_sequence

X.set_sequence(sequence_evaluator, sequence) -> SequenceEvaluatorReference
Set the current sequence of the sequence evaluator

Args:
    sequence_evaluator (SequenceEvaluatorReference): 
    sequence (AnimSequenceBase): 

Returns:
    SequenceEvaluatorReference:

#### set_sequence_with_inertial_blending

X.set_sequence_with_inertial_blending(update_context, sequence_evaluator, sequence, blend_time=0.200000) -> SequenceEvaluatorReference
Set the current sequence of the sequence evaluator with an inertial blend time

Args:
    update_context (AnimUpdateContext): 
    sequence_evaluator (SequenceEvaluatorReference): 
    sequence (AnimSequenceBase): 
    blend_time (float): 

Returns:
    SequenceEvaluatorReference:


---

## SequencePlayerLibrary

Exposes operations to be performed on a sequence player anim node
Note: Experimental and subject to change!

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: SequencePlayerLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### compute_play_rate_from_duration

X.compute_play_rate_from_duration(sequence_player, duration=1.000000) -> float
Returns the Play Rate to provide when playing this animation if a specific animation duration is desired

Args:
    sequence_player (SequencePlayerReference): 
    duration (float): 

Returns:
    float:

#### convert_to_sequence_player

X.convert_to_sequence_player(node) -> (SequencePlayerReference, result=AnimNodeReferenceConversionResult)
Get a sequence player context from an anim node context

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### convert_to_sequence_player_pure

X.convert_to_sequence_player_pure(node) -> (sequence_player=SequencePlayerReference, result=bool)
Get a sequence player context from an anim node context (pure)

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    sequence_player (SequencePlayerReference): 

    result (bool):

#### get_accumulated_time

X.get_accumulated_time(sequence_player) -> float
Gets the current accumulated time of the sequence player

Args:
    sequence_player (SequencePlayerReference): 

Returns:
    float:

#### get_loop_animation

X.get_loop_animation(sequence_player) -> bool
Get the looping state of the sequence player

Args:
    sequence_player (SequencePlayerReference): 

Returns:
    bool:

#### get_play_rate

X.get_play_rate(sequence_player) -> float
Get the play rate of the sequence player

Args:
    sequence_player (SequencePlayerReference): 

Returns:
    float:

#### get_sequence

X.get_sequence(sequence_player, sequence_base) -> (SequencePlayerReference, sequence_base=AnimSequenceBase)
Get the current sequence of the sequence player - DEPRECATED, please use pure version
deprecated: Function 'GetSequence' is deprecated.

Args:
    sequence_player (SequencePlayerReference): 
    sequence_base (AnimSequenceBase): 

Returns:
    AnimSequenceBase: 

    sequence_base (AnimSequenceBase):

#### get_sequence_pure

X.get_sequence_pure(sequence_player) -> AnimSequenceBase
Get the current sequence of the sequence player

Args:
    sequence_player (SequencePlayerReference): 

Returns:
    AnimSequenceBase:

#### get_start_position

X.get_start_position(sequence_player) -> float
Get the start position of the sequence player

Args:
    sequence_player (SequencePlayerReference): 

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_accumulated_time

X.set_accumulated_time(sequence_player, time) -> SequencePlayerReference
Set the current accumulated time of the sequence player

Args:
    sequence_player (SequencePlayerReference): 
    time (float): 

Returns:
    SequencePlayerReference:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_play_rate

X.set_play_rate(sequence_player, play_rate) -> SequencePlayerReference
Set the play rate of the sequence player

Args:
    sequence_player (SequencePlayerReference): 
    play_rate (float): 

Returns:
    SequencePlayerReference:

#### set_sequence

X.set_sequence(sequence_player, sequence) -> SequencePlayerReference
Set the current sequence of the sequence player

Args:
    sequence_player (SequencePlayerReference): 
    sequence (AnimSequenceBase): 

Returns:
    SequencePlayerReference:

#### set_sequence_with_inertial_blending

X.set_sequence_with_inertial_blending(update_context, sequence_player, sequence, blend_time=0.200000) -> SequencePlayerReference
Set the current sequence of the sequence player with an inertial blend time

Args:
    update_context (AnimUpdateContext): 
    sequence_player (SequencePlayerReference): 
    sequence (AnimSequenceBase): 
    blend_time (float): 

Returns:
    SequencePlayerReference:

#### set_start_position

X.set_start_position(sequence_player, start_position) -> SequencePlayerReference
Set the start position of the sequence player.
If this is called from On Become Relevant or On Initial Update then it should be accompanied by a call to
SetAccumulatedTime to achieve the desired effect of resetting the play time of a sequence player.

Args:
    sequence_player (SequencePlayerReference): 
    start_position (float): 

Returns:
    SequencePlayerReference:


---

## SequenceRecorderLibrary

Sequence Recorder Blueprint Library

**C++ Source:**

- **Module**: SequenceRecorder
- **File**: SequenceRecorderBlueprintLibrary.h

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

#### is_recording_sequence

X.is_recording_sequence() -> bool
Are we currently recording a sequence

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### start_recording_sequence

X.start_recording_sequence(actors_to_record) -> None
Start recording the passed-in actors to a level sequence.

Args:
    actors_to_record (Array[Actor]): The actors to record

#### stop_recording_sequence

X.stop_recording_sequence() -> None
Stop recording the current sequence, if any


---

## SequencerScriptingRangeExtensions

Function library containing methods that should be hoisted onto FSequencerScriptingRanges

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScripting
- **File**: SequencerScriptingRangeExtensions.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_end_frame

X.get_end_frame(range) -> int32
Get the ending frame for the specified range, if it has one. Defined as the first subsequent frame that is outside of the range.

Args:
    range (SequencerScriptingRange): The range to get the end from

Returns:
    int32:

#### get_end_seconds

X.get_end_seconds(range) -> float
Get the ending time for the specified range in seconds, if it has one. Defined as the first time that is outside of the range.

Args:
    range (SequencerScriptingRange): The range to get the end from

Returns:
    float:

#### get_start_frame

X.get_start_frame(range) -> int32
Get the starting frame for the specified range, if it has one. Defined as the first valid frame that is inside the range.

Args:
    range (SequencerScriptingRange): The range to get the start from

Returns:
    int32:

#### get_start_seconds

X.get_start_seconds(range) -> float
Get the starting time for the specified range in seconds, if it has one. Defined as the first valid time that is inside the range.

Args:
    range (SequencerScriptingRange): The range to get the start from

Returns:
    float:

#### has_end

X.has_end(range) -> bool
Check whether this range has an end

Args:
    range (SequencerScriptingRange): The range to check

Returns:
    bool:

#### has_start

X.has_start(range) -> bool
Check whether this range has a start

Args:
    range (SequencerScriptingRange): The range to check

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### remove_end

X.remove_end(range) -> SequencerScriptingRange
Remove the end from this range, making it infinite

Args:
    range (SequencerScriptingRange): The range to remove the end from

Returns:
    SequencerScriptingRange: 

    range (SequencerScriptingRange): The range to remove the end from

#### remove_start

X.remove_start(range) -> SequencerScriptingRange
Remove the start from this range, making it infinite

Args:
    range (SequencerScriptingRange): The range to remove the start from

Returns:
    SequencerScriptingRange: 

    range (SequencerScriptingRange): The range to remove the start from

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_end_frame

X.set_end_frame(range, end) -> SequencerScriptingRange
Set the ending frame for the specified range. Interpreted as the first subsequent frame that is outside of the range.

Args:
    range (SequencerScriptingRange): The range to set the end on
    end (int32): 

Returns:
    SequencerScriptingRange: 

    range (SequencerScriptingRange): The range to set the end on

#### set_end_seconds

X.set_end_seconds(range, end) -> SequencerScriptingRange
Set the ending time for the specified range in seconds. Interpreted as the first time that is outside of the range.

Args:
    range (SequencerScriptingRange): The range to set the end on
    end (float): 

Returns:
    SequencerScriptingRange: 

    range (SequencerScriptingRange): The range to set the end on

#### set_start_frame

X.set_start_frame(range, start) -> SequencerScriptingRange
Set the starting frame for the specified range. Interpreted as the first valid frame that is inside the range.

Args:
    range (SequencerScriptingRange): The range to set the start on
    start (int32): 

Returns:
    SequencerScriptingRange: 

    range (SequencerScriptingRange): The range to set the start on

#### set_start_seconds

X.set_start_seconds(range, start) -> SequencerScriptingRange
Set the starting time for the specified range in seconds. Interpreted as the first valid time that is inside the range.

Args:
    range (SequencerScriptingRange): The range to set the start on
    start (float): 

Returns:
    SequencerScriptingRange: 

    range (SequencerScriptingRange): The range to set the start on


---

## SequencerTools

This is a set of helper functions to access various parts of the Sequencer API via Python. Because Sequencer itself is not suitable for exposing, most functionality
gets wrapped by UObjects that have an easier API to work with. This UObject provides access to these wrapper UObjects where needed.

**C++ Source:**

- **Plugin**: SequencerScripting
- **Module**: SequencerScriptingEditor
- **File**: SequencerTools.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### cancel_movie_render

X.cancel_movie_render() -> None
Cancel Movie Render
deprecated: Function 'CancelMovieRender' is deprecated.

#### clear_linked_anim_sequences

X.clear_linked_anim_sequences(level_sequence) -> None
* Clear all linked anim sequences between this level sequence and any linked anim sequences
*
*
InLevelSequence: LevelSequence to clean links for

Args:
    level_sequence (LevelSequence):

#### create_event

X.create_event(sequence, section, endpoint, payload) -> MovieSceneEvent
Create an event from a previously created blueprint endpoint and a payload. The resulting event should be added only
to a channel of the section that was given as a parameter.
InEndpoint.: 
see: CreateQuickBinding

Args:
    sequence (MovieSceneSequence): Main level sequence that holds the event track and to which the resulting event should be added.
    section (MovieSceneEventSectionBase): Section of the event track of the main sequence.
    endpoint (SequencerQuickBindingResult): Previously created endpoint.
    payload (Array[str]): Values passed as payload to event, count must match the numbers of payload variable names in

Returns:
    MovieSceneEvent: The created movie event.

#### create_quick_binding

X.create_quick_binding(sequence, object, function_name, call_in_editor) -> SequencerQuickBindingResult
Create a quick binding to an actor's member method to be used in an event sequence.

Args:
    sequence (MovieSceneSequence): 
    object (Object): 
    function_name (str): Name of the method, as it is displayed in the Blueprint Editor. eg. "Set Actor Scale 3D"
    call_in_editor (bool): Should the event be callable in editor.

Returns:
    SequencerQuickBindingResult: The created binding.

#### export_anim_sequence

X.export_anim_sequence(world, sequence, anim_sequence, export_option, binding, create_link) -> bool
* Export Passed in Binding as an Anim Seqquence.
*
*
InWorld: World to export *
InSequence: Sequence to export *
AnimSequence: The AnimSequence to save into. *
ExportOption: The export options for the sequence. *
InBinding: Binding to export that has a skelmesh component on it *
InAnimSequenceFilename: File to create *
bCreateLink: If true will create a link between the animation sequence and the level sequence

Args:
    world (World): 
    sequence (LevelSequence): 
    anim_sequence (AnimSequence): 
    export_option (AnimSeqExportOption): 
    binding (MovieSceneBindingProxy): 
    create_link (bool): 

Returns:
    bool:

#### export_fbx_from_control_rig

X.export_fbx_from_control_rig(sequence, actor_with_control_rig_track, export_fbx_control_rig_settings) -> bool
Exports an FBX from the section to key of the control rig track of the actor with the given name.

Args:
    sequence (LevelSequence): 
    actor_with_control_rig_track (str): 
    export_fbx_control_rig_settings (MovieSceneUserExportFBXControlRigSettings): 

Returns:
    bool:

#### export_level_sequence_fbx

X.export_level_sequence_fbx(params) -> bool
* Export Passed in Bindings and Tracks to FBX

Args:
    params (SequencerExportFBXParams): 

Returns:
    bool:

#### get_anim_sequence_link_from_level_sequence

X.get_anim_sequence_link_from_level_sequence(level_sequence) -> LevelSequenceAnimSequenceLink
* Get the links to the anim sequences if they exist on this level sequence
*
*
InLevelSequence: LevelSequence to get links from *

Args:
    level_sequence (LevelSequence): 

Returns:
    LevelSequenceAnimSequenceLink: Returns the link object if it exists, nullptr if it doesn't

#### get_bound_objects

X.get_bound_objects(world, sequence, bindings, range) -> Array[SequencerBoundObjects]
Get Bound Objects
deprecated: Function 'GetBoundObjects' is deprecated.

Args:
    world (World): 
    sequence (LevelSequence): 
    bindings (Array[MovieSceneBindingProxy]): 
    range (SequencerScriptingRange): 

Returns:
    Array[SequencerBoundObjects]:

#### get_level_sequence_link_from_anim_sequence

X.get_level_sequence_link_from_anim_sequence(anim_sequence) -> AnimSequenceLevelSequenceLink
* Get the link to the level sequence if it exists on this anim sequence
*
*
InAnimSequence: AnimSequence to get links from *

Args:
    anim_sequence (AnimSequence): 

Returns:
    AnimSequenceLevelSequenceLink: Returns the link object if it exists, nullptr if it doesn't

#### get_object_bindings

X.get_object_bindings(world, sequence, object, range) -> Array[SequencerBoundObjects]
Get Object Bindings
deprecated: Function 'GetObjectBindings' is deprecated.

Args:
    world (World): 
    sequence (LevelSequence): 
    object (Array[Object]): 
    range (SequencerScriptingRange): 

Returns:
    Array[SequencerBoundObjects]:

#### import_fbx_to_control_rig

X.import_fbx_to_control_rig(world, sequence, actor_with_control_rig_track, selected_control_rig_names, import_fbx_control_rig_settings, import_filename) -> bool
* Import FBX onto a control rig with the specified track name
*
*
InWorld: World to import to *
InSequence: InSequence to import *
ActorWithControlRigTrack: ActorWithControlRigTrack The name of the actor with the control rig track we are importing onto *
SelectedControlRigNames: List of selected control rig names. Will use them if  ImportFBXControlRigSettings->bImportOntoSelectedControls is true *
ImportFBXControlRigSettings: Settings to control import. *
InImportFileName: Path to fbx file to create

Args:
    world (World): 
    sequence (LevelSequence): 
    actor_with_control_rig_track (str): 
    selected_control_rig_names (Array[str]): 
    import_fbx_control_rig_settings (MovieSceneUserImportFBXControlRigSettings): 
    import_filename (str): 

Returns:
    bool:

#### import_level_sequence_fbx

X.import_level_sequence_fbx(world, sequence, bindings, import_fbx_settings, import_filename) -> bool
* Import FBX onto Passed in Bindings
*
*
InWorld: World to import to *
InSequence: InSequence to import *
InBindings: InBindings to import *
InImportFBXSettings: Settings to control import. *
InImportFileName: Path to fbx file to import from *
InPlayer: Player to bind to

Args:
    world (World): 
    sequence (LevelSequence): 
    bindings (Array[MovieSceneBindingProxy]): 
    import_fbx_settings (MovieSceneUserImportFBXSettings): 
    import_filename (str): 

Returns:
    bool:

#### is_event_endpoint_valid

X.is_event_endpoint_valid(endpoint) -> bool
Check if an endpoint is valid and can be used to create movie scene event.

Args:
    endpoint (SequencerQuickBindingResult): Endpoint to check.

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_rendering_movie

X.is_rendering_movie() -> bool
Is Rendering Movie
deprecated: Function 'IsRenderingMovie' is deprecated.

Returns:
    bool:

#### link_anim_sequence

X.link_anim_sequence(sequence, anim_sequence, export_options, binding) -> bool
* Links a LevelSequence's SkeletalMesh binding to an existing anim sequence.
*
*
InSequence: Sequence to link from *
AnimSequence: The AnimSequence to link to. *
ExportOption: The export options that should be used when baking the LevelSequence. *
InBinding: Binding that has a skelmesh component on it

Args:
    sequence (LevelSequence): 
    anim_sequence (AnimSequence): 
    export_options (AnimSeqExportOption): 
    binding (MovieSceneBindingProxy): 

Returns:
    bool:

#### render_movie

X.render_movie(capture_settings, on_finished_callback) -> bool
Render Movie
deprecated: Function 'RenderMovie' is deprecated.

Args:
    capture_settings (MovieSceneCapture): 
    on_finished_callback (OnRenderMovieStopped): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## SequencerViewModelStructExtensions

Function library containing methods that should be hoisted onto FSequencerScriptingRanges

**C++ Source:**

- **Module**: SequencerCore
- **File**: ViewModelScriptingStruct.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_label

X.get_label(view_model) -> str
Get Label

Args:
    view_model (SequencerViewModelScriptingStruct): 

Returns:
    str:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## SkeletalControlLibrary

Exposes operations to be performed on a skeletal control anim node
Note: Experimental and subject to change!

**C++ Source:**

- **Module**: AnimGraphRuntime
- **File**: SkeletalControlLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### convert_to_skeletal_control

X.convert_to_skeletal_control(node) -> (SkeletalControlReference, result=AnimNodeReferenceConversionResult)
Get a skeletal control from an anim node

Args:
    node (AnimNodeReference): 

Returns:
    AnimNodeReferenceConversionResult: 

    result (AnimNodeReferenceConversionResult):

#### convert_to_skeletal_control_pure

X.convert_to_skeletal_control_pure(node) -> (skeletal_control=SkeletalControlReference, result=bool)
Get a skeletal control from an anim node (pure)

Args:
    node (AnimNodeReference): 

Returns:
    tuple: 

    skeletal_control (SkeletalControlReference): 

    result (bool):

#### get_alpha

X.get_alpha(skeletal_control) -> float
Get the alpha value of this skeletal control

Args:
    skeletal_control (SkeletalControlReference): 

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_alpha

X.set_alpha(skeletal_control, alpha) -> SkeletalControlReference
Set the alpha value of this skeletal control

Args:
    skeletal_control (SkeletalControlReference): 
    alpha (float): 

Returns:
    SkeletalControlReference:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## UAnimNotifyLibrary

A library of commonly used functionality for Notifies, exposed to blueprint.

**C++ Source:**

- **Module**: Engine
- **File**: AnimNotifyLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_current_animation_notify_state_time

X.get_current_animation_notify_state_time(event_reference) -> float
Gets the current time in seconds relative to the start of the notify state, clamped to the range of the notify
state

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    float: the current time in seconds relative to the start of the notify state, clamped to the range of the notify state

#### get_current_animation_notify_state_time_ratio

X.get_current_animation_notify_state_time_ratio(event_reference) -> float
Gets the current time as a ratio (0 -> 1) relative to the start of the notify state

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    float: the current time as a ratio (0 -> 1) relative to the start of the notify state

#### get_current_animation_time

X.get_current_animation_time(event_reference) -> float
Get the current anim notify time in seconds for when this notify was fired

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    float: the time in seconds through the current animation for when this notify was fired

#### get_current_animation_time_ratio

X.get_current_animation_time_ratio(event_reference) -> float
Get the current anim notify time as a ratio (0 -> 1) through the animation for when this notify was fired

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    float: the time as a ratio (0 -> 1) through the animation for when this notify was fired

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### notify_state_reached_end

X.notify_state_reached_end(event_reference) -> bool
Get whether the notify state reached the end (was not cancelled)

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## UAnimNotifyMirrorInspectionLibrary

A library of commonly used functionality for Notifies related to mirroring, exposed to blueprint.

**C++ Source:**

- **Module**: Engine
- **File**: AnimNotifyMirrorInspectionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_mirror_data_table

X.get_mirror_data_table(event_reference) -> MirrorDataTable
If the notify is mirrored, return the mirror data table that was active.

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    MirrorDataTable:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_triggered_by_mirrored_animation

X.is_triggered_by_mirrored_animation(event_reference) -> bool
Get whether the animation which triggered this notify was mirrored.

Args:
    event_reference (AnimNotifyEventReference): The event to inspect

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## UAnimNotifyStateMachineInspectionLibrary

A library of commonly used functionality for Notifies related to state machines, exposed to blueprint.

**C++ Source:**

- **Module**: Engine
- **File**: AnimNotifyStateMachineInspectionLibrary.h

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

#### is_triggered_by_state

X.is_triggered_by_state(event_reference, anim_instance, state_name) -> bool
Get whether a state with the given name in any state machine triggered the notify

Args:
    event_reference (AnimNotifyEventReference): The event to inspect
    anim_instance (AnimInstance): 
    state_name (Name): The name of a state to test

Returns:
    bool:

#### is_triggered_by_state_in_state_machine

X.is_triggered_by_state_in_state_machine(event_reference, anim_instance, state_machine_name, state_name) -> bool
Get whether a particular state in a specific state machine triggered the notify

Args:
    event_reference (AnimNotifyEventReference): The event to inspect
    anim_instance (AnimInstance): 
    state_machine_name (Name): The name of a state machine to test
    state_name (Name): The name of a state to test

Returns:
    bool:

#### is_triggered_by_state_machine

X.is_triggered_by_state_machine(event_reference, anim_instance, state_machine_name) -> bool
Get whether the notify was triggered from the specified state machine

Args:
    event_reference (AnimNotifyEventReference): The event to inspect
    anim_instance (AnimInstance): 
    state_machine_name (Name): The Name of a state machine to test

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---
