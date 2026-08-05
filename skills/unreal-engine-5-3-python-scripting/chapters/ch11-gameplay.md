# Gameplay Helpers

## AIHelperLibrary

AIBlueprint Helper Library

**C++ Source:**

- **Module**: AIModule
- **File**: AIBlueprintHelperLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_ai_controller

X.get_ai_controller(controlled_actor) -> AIController
The way it works exactly is if the actor passed in is a pawn, then the function retrieves
    pawn's controller cast to AIController. Otherwise the function returns actor cast to AIController.

Args:
    controlled_actor (Actor): 

Returns:
    AIController:

#### get_blackboard

X.get_blackboard(target) -> BlackboardComponent
Get Blackboard

Args:
    target (Actor): 

Returns:
    BlackboardComponent:

#### get_current_path

X.get_current_path(controller) -> NavigationPath
Returns a NEW UOBJECT that is a COPY of navigation path given controller is currently using.
    The result being a copy means you won't be able to influence agent's pathfollowing
    by manipulating received path.
    Please use GetCurrentPathPoints if you only need the array of path points.

Args:
    controller (Controller): 

Returns:
    NavigationPath:

#### get_current_path_index

X.get_current_path_index(controller) -> int32
Return the path index the given controller is currently at. Returns INDEX_NONE if no path.

Args:
    controller (Controller): 

Returns:
    int32:

#### get_current_path_points

X.get_current_path_points(controller) -> Array[Vector]
Returns an array of navigation path points given controller is currently using.

Args:
    controller (Controller): 

Returns:
    Array[Vector]:

#### get_next_nav_link_index

X.get_next_nav_link_index(controller) -> int32
Return the path index of the next nav link for the current path of the given controller. Returns INDEX_NONE if no path or no incoming nav link.

Args:
    controller (Controller): 

Returns:
    int32:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_valid_ai_direction

X.is_valid_ai_direction(direction_vector) -> bool
Is Valid AIDirection

Args:
    direction_vector (Vector): 

Returns:
    bool:

#### is_valid_ai_location

X.is_valid_ai_location(location) -> bool
Is Valid AILocation

Args:
    location (Vector): 

Returns:
    bool:

#### is_valid_ai_rotation

X.is_valid_ai_rotation(rotation) -> bool
Is Valid AIRotation

Args:
    rotation (Rotator): 

Returns:
    bool:

#### lock_ai_resources_with_animation

X.lock_ai_resources_with_animation(anim_instance, lock_movement, lock_ai_logic) -> None
locks indicated AI resources of animated pawn

Args:
    anim_instance (AnimInstance): 
    lock_movement (bool): 
    lock_ai_logic (bool):

#### send_ai_message

X.send_ai_message(target, message, message_source, success=True) -> None
Send AIMessage

Args:
    target (Pawn): 
    message (Name): 
    message_source (Object): 
    success (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### simple_move_to_actor

X.simple_move_to_actor(controller, goal) -> None
Simple Move to Actor

Args:
    controller (Controller): 
    goal (Actor):

#### simple_move_to_location

X.simple_move_to_location(controller, goal) -> None
Simple Move to Location

Args:
    controller (Controller): 
    goal (Vector):

#### spawn_ai_from_class

X.spawn_ai_from_class(world_context_object, pawn_class, behavior_tree, location, rotation=[0.000000, 0.000000, 0.000000], no_collision_fail=False, owner=None) -> Pawn
Spawns AI agent of a given class. The PawnClass needs to have AIController
set for the function to spawn a controller as well.

Args:
    world_context_object (Object): 
    pawn_class (type(Class)): 
    behavior_tree (BehaviorTree): if set, and the function has successfully spawned and AI controller, this BehaviorTree asset will be assigned to the AI controller, and run.
    location (Vector): 
    rotation (Rotator): 
    no_collision_fail (bool): 
    owner (Actor): lets you spawn the AI in a sublevel rather than in the persistent level (which is the default behavior).

Returns:
    Pawn:

#### unlock_ai_resources_with_animation

X.unlock_ai_resources_with_animation(anim_instance, unlock_movement, unlock_ai_logic) -> None
unlocks indicated AI resources of animated pawn. Will unlock only animation-locked resources

Args:
    anim_instance (AnimInstance): 
    unlock_movement (bool): 
    unlock_ai_logic (bool):


---

## AISubsystem

A class representing a common interface and behavior for AI subsystems

**C++ Source:**

- **Module**: AIModule
- **File**: AISubsystem.h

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

## AchievementLibrary

Library of synchronous achievement calls

**C++ Source:**

- **Plugin**: OnlineSubsystemUtils
- **Module**: OnlineSubsystemUtils
- **File**: AchievementBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_cached_achievement_description

X.get_cached_achievement_description(world_context_object, player_controller, achievement_id) -> (found_id=bool, title=Text, locked_description=Text, unlocked_description=Text, hidden=bool)
out

Args:
    world_context_object (Object): 
    player_controller (PlayerController): 
    achievement_id (Name): 

Returns:
    tuple: 

    found_id (bool): 

    title (Text): 

    locked_description (Text): 

    unlocked_description (Text): 

    hidden (bool):

#### get_cached_achievement_progress

X.get_cached_achievement_progress(world_context_object, player_controller, achievement_id) -> (found_id=bool, progress=float)
out

Args:
    world_context_object (Object): 
    player_controller (PlayerController): 
    achievement_id (Name): 

Returns:
    tuple: 

    found_id (bool): 

    progress (float):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AndroidFileServerBPLibrary

Android File Server BPLibrary

**C++ Source:**

- **Plugin**: AndroidFileServer
- **Module**: AndroidFileServer
- **File**: AndroidFileServerBPLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_file_server_running

X.is_file_server_running() -> AFSActiveType
Check if Android FileServer is running

Returns:
    AFSActiveType:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### start_file_server

X.start_file_server(usb=True, network=False, port=57099) -> bool
Request startup of Android FileServer

Args:
    usb (bool): 
    network (bool): 
    port (int32): 

Returns:
    bool:

#### stop_file_server

X.stop_file_server(usb=True, network=True) -> bool
Request termination of Android FileServer

Args:
    usb (bool): 
    network (bool): 

Returns:
    bool:


---

## AndroidPermissionFunctionLibrary

Android Permission Function Library

**C++ Source:**

- **Plugin**: AndroidPermission
- **Module**: AndroidPermission
- **File**: AndroidPermissionFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### acquire_permissions

X.acquire_permissions(permissions) -> AndroidPermissionCallbackProxy
try to acquire permissions and return a singleton callback proxy object containing OnPermissionsGranted delegate

Args:
    permissions (Array[str]): 

Returns:
    AndroidPermissionCallbackProxy:

#### check_permission

X.check_permission(permission) -> bool
check if the permission is already granted

Args:
    permission (str): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AudioCaptureFunctionLibrary

Audio Capture Function Library

**C++ Source:**

- **Plugin**: AudioCapture
- **Module**: AudioCapture
- **File**: AudioCapture.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_audio_capture

X.create_audio_capture() -> AudioCapture
Create Audio Capture

Returns:
    AudioCapture:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AudioCaptureLibrary

Audio Capture Blueprint Library

**C++ Source:**

- **Plugin**: AudioCapture
- **Module**: AudioCapture
- **File**: AudioCaptureBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_audio_input_device_info_to_string

X.conv_audio_input_device_info_to_string(info) -> str
Returns the device info in a human readable format

Args:
    info (AudioInputDeviceInfo): The audio device data to print

Returns:
    str: The data in a string format

#### get_available_audio_input_devices

X.get_available_audio_input_devices(world_context_object, on_obtain_devices_event) -> None
Gets information about all audio output devices available in the system

Args:
    world_context_object (Object): 
    on_obtain_devices_event (OnAudioInputDevicesObtained): the event to fire when the audio endpoint devices have been retrieved

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AudioDeviceNotificationSubsystem

UAudioDeviceNotificationSubsystem

**C++ Source:**

- **Module**: AudioMixer
- **File**: AudioDeviceNotificationSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``default_capture_device_changed`` (OnAudioDefaultDeviceChanged):  [Read-Write] Multicast delegate triggered when default capture device changes
- ``default_render_device_changed`` (OnAudioDefaultDeviceChanged):  [Read-Write] Multicast delegate triggered when default render device changes
- ``device_added`` (OnAudioDeviceChange):  [Read-Write] Multicast delegate triggered when a device is added
- ``device_removed`` (OnAudioDeviceChange):  [Read-Write] Multicast delegate triggered when a device is removed
- ``device_state_changed`` (OnAudioDeviceStateChanged):  [Read-Write] Multicast delegate triggered on device state change
- ``device_switched`` (OnAudioDeviceChange):  [Read-Write] Multicast delegate triggered on device switch

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### default_capture_device_changed

(OnAudioDefaultDeviceChanged):  [Read-Write] Multicast delegate triggered when default capture device changes

#### default_render_device_changed

(OnAudioDefaultDeviceChanged):  [Read-Write] Multicast delegate triggered when default render device changes

#### device_added

(OnAudioDeviceChange):  [Read-Write] Multicast delegate triggered when a device is added

#### device_removed

(OnAudioDeviceChange):  [Read-Write] Multicast delegate triggered when a device is removed

#### device_state_changed

(OnAudioDeviceStateChanged):  [Read-Write] Multicast delegate triggered on device state change

#### device_switched

(OnAudioDeviceChange):  [Read-Write] Multicast delegate triggered on device switch

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## AudioMixerLibrary

Audio Mixer Blueprint Library

**C++ Source:**

- **Module**: AudioMixer
- **File**: AudioMixerBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_master_submix_effect

X.add_master_submix_effect(world_context_object, submix_effect_preset) -> None
Adds a submix effect preset to the master submix.

Args:
    world_context_object (Object): 
    submix_effect_preset (SoundEffectSubmixPreset):

#### add_source_effect_to_preset_chain

X.add_source_effect_to_preset_chain(world_context_object, preset_chain, entry) -> None
Adds source effect entry to preset chain. Only effects the instance of the preset chain

Args:
    world_context_object (Object): 
    preset_chain (SoundEffectSourcePresetChain): 
    entry (SourceEffectChainEntry):

#### add_submix_effect

X.add_submix_effect(world_context_object, sound_submix, submix_effect_preset) -> int32
Adds a submix effect preset to the given submix at the end of its submix effect chain. Returns the number of submix effects.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_effect_preset (SoundEffectSubmixPreset): 

Returns:
    int32:

#### clear_master_submix_effects

X.clear_master_submix_effects(world_context_object) -> None
Clears all master submix effects.

Args:
    world_context_object (Object):

#### clear_submix_effect_chain_override

X.clear_submix_effect_chain_override(world_context_object, sound_submix, fade_time_sec) -> None
Clears all submix effect overrides on the given submix and returns it to the default effect chain.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    fade_time_sec (float):

#### clear_submix_effects

X.clear_submix_effects(world_context_object, sound_submix) -> None
Clears all submix effects on the given submix.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix):

#### conv_audio_output_device_info_to_string

X.conv_audio_output_device_info_to_string(info) -> str
Returns the device info in a human readable format

Args:
    info (AudioOutputDeviceInfo): The audio device data to print

Returns:
    str: The data in a string format

#### get_available_audio_output_devices

X.get_available_audio_output_devices(world_context_object, on_obtain_devices_event) -> None
Gets information about all audio output devices available in the system

Args:
    world_context_object (Object): 
    on_obtain_devices_event (OnAudioOutputDevicesObtained): the event to fire when the audio endpoint devices have been retrieved

#### get_current_audio_output_device_name

X.get_current_audio_output_device_name(world_context_object, on_obtain_current_device_event) -> None
Gets information about the currently used audio output device

Args:
    world_context_object (Object): 
    on_obtain_current_device_event (OnMainAudioOutputDeviceObtained): the event to fire when the audio endpoint devices have been retrieved

#### get_magnitude_for_frequencies

X.get_magnitude_for_frequencies(world_context_object, frequencies, submix_to_analyze=None) -> Array[float]
Retrieve the magnitudes for the given frequencies.

Args:
    world_context_object (Object): 
    frequencies (Array[float]): 
    submix_to_analyze (SoundSubmix): 

Returns:
    Array[float]: 

    magnitudes (Array[float]):

#### get_number_of_entries_in_source_effect_chain

X.get_number_of_entries_in_source_effect_chain(world_context_object, preset_chain) -> int32
Returns the number of effect chain entries in the given source effect chain.

Args:
    world_context_object (Object): 
    preset_chain (SoundEffectSourcePresetChain): 

Returns:
    int32:

#### get_phase_for_frequencies

X.get_phase_for_frequencies(world_context_object, frequencies, submix_to_analyze=None) -> Array[float]
Retrieve the phases for the given frequencies.

Args:
    world_context_object (Object): 
    frequencies (Array[float]): 
    submix_to_analyze (SoundSubmix): 

Returns:
    Array[float]: 

    phases (Array[float]):

#### is_audio_bus_active

X.is_audio_bus_active(world_context_object, audio_bus) -> bool
Queries if the given audio bus is active (and audio can be mixed to it).

Args:
    world_context_object (Object): 
    audio_bus (AudioBus): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### make_full_spectrum_spectral_analysis_band_settings

X.make_full_spectrum_spectral_analysis_band_settings(num_bands=30, minimum_frequency=40.000000, maximum_frequency=16000.000000, attack_time_msec=10, release_time_msec=10) -> Array[SoundSubmixSpectralAnalysisBandSettings]
Make an array of logarithmically spaced bands.

Args:
    num_bands (int32): The number of bands to used to represent the spectrum.
    minimum_frequency (float): The center frequency of the first band.
    maximum_frequency (float): The center frequency of the last band.
    attack_time_msec (int32): The attack time (in milliseconds) to apply to each band's envelope tracker.
    release_time_msec (int32): The release time (in milliseconds) to apply to each band's envelope tracker.

Returns:
    Array[SoundSubmixSpectralAnalysisBandSettings]:

#### make_musical_spectral_analysis_band_settings

X.make_musical_spectral_analysis_band_settings(num_semitones=60, starting_musical_note=MusicalNoteName.C, starting_octave=2, attack_time_msec=10, release_time_msec=10) -> Array[SoundSubmixSpectralAnalysisBandSettings]
Make an array of musically spaced bands with ascending frequency.

Args:
    num_semitones (int32): The number of semitones to represent.
    starting_musical_note (MusicalNoteName): 
    starting_octave (int32): The octave of the first note in the array.
    attack_time_msec (int32): The attack time (in milliseconds) to apply to each band's envelope tracker.
    release_time_msec (int32): The release time (in milliseconds) to apply to each band's envelope tracker.

Returns:
    Array[SoundSubmixSpectralAnalysisBandSettings]:

#### make_preset_spectral_analysis_band_settings

X.make_preset_spectral_analysis_band_settings(band_preset_type, num_bands=10, attack_time_msec=10, release_time_msec=10) -> Array[SoundSubmixSpectralAnalysisBandSettings]
Make an array of bands which span the frequency range of a given EAudioSpectrumBandPresetType.

Args:
    band_preset_type (AudioSpectrumBandPresetType): The type audio content which the bands encompass.
    num_bands (int32): The number of bands used to represent the spectrum.
    attack_time_msec (int32): The attack time (in milliseconds) to apply to each band's envelope tracker.
    release_time_msec (int32): The release time (in milliseconds) to apply to each band's envelope tracker.

Returns:
    Array[SoundSubmixSpectralAnalysisBandSettings]:

#### pause_recording_output

X.pause_recording_output(world_context_object, submix_to_pause=None) -> None
Pause recording audio, without finalizing the recording to disk. By leaving the Submix To Record field blank, you can record the master output of the game.

Args:
    world_context_object (Object): 
    submix_to_pause (SoundSubmix):

#### prime_sound_cue_for_playback

X.prime_sound_cue_for_playback(sound_cue) -> None
Begin loading any sounds referenced by a sound cue into the cache so that it can be played immediately.

Args:
    sound_cue (SoundCue):

#### prime_sound_for_playback

X.prime_sound_for_playback(sound_wave, on_load_completion) -> None
Begin loading a sound into the cache so that it can be played immediately.

Args:
    sound_wave (SoundWave): 
    on_load_completion (OnSoundLoadComplete):

#### remove_master_submix_effect

X.remove_master_submix_effect(world_context_object, submix_effect_preset) -> None
Removes a submix effect preset from the master submix.

Args:
    world_context_object (Object): 
    submix_effect_preset (SoundEffectSubmixPreset):

#### remove_source_effect_from_preset_chain

X.remove_source_effect_from_preset_chain(world_context_object, preset_chain, entry_index) -> None
Removes source effect entry from preset chain. Only affects the instance of preset chain.

Args:
    world_context_object (Object): 
    preset_chain (SoundEffectSourcePresetChain): 
    entry_index (int32):

#### remove_submix_effect

X.remove_submix_effect(world_context_object, sound_submix, submix_effect_preset) -> None
Removes all instances of a submix effect preset from the given submix.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_effect_preset (SoundEffectSubmixPreset):

#### remove_submix_effect_at_index

X.remove_submix_effect_at_index(world_context_object, sound_submix, submix_chain_index) -> None
Removes the submix effect at the given submix chain index, if there is a submix effect at that index.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_chain_index (int32):

#### remove_submix_effect_preset

X.remove_submix_effect_preset(world_context_object, sound_submix, submix_effect_preset) -> None
Remove Submix Effect Preset
deprecated: Function 'RemoveSubmixEffectPreset' is deprecated.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_effect_preset (SoundEffectSubmixPreset):

#### remove_submix_effect_preset_at_index

X.remove_submix_effect_preset_at_index(world_context_object, sound_submix, submix_chain_index) -> None
Remove Submix Effect Preset at Index
deprecated: Function 'RemoveSubmixEffectPresetAtIndex' is deprecated.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_chain_index (int32):

#### replace_sound_effect_submix

X.replace_sound_effect_submix(world_context_object, sound_submix, submix_chain_index, submix_effect_preset) -> None
Replace Sound Effect Submix
deprecated: Function 'ReplaceSoundEffectSubmix' is deprecated.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_chain_index (int32): 
    submix_effect_preset (SoundEffectSubmixPreset):

#### replace_submix_effect

X.replace_submix_effect(world_context_object, sound_submix, submix_chain_index, submix_effect_preset) -> None
Replaces the submix effect at the given submix chain index, adds the effect if there is none at that index.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_chain_index (int32): 
    submix_effect_preset (SoundEffectSubmixPreset):

#### resume_recording_output

X.resume_recording_output(world_context_object, submix_to_pause=None) -> None
Resume recording audio after pausing. By leaving the Submix To Pause field blank, you can record the master output of the game.

Args:
    world_context_object (Object): 
    submix_to_pause (SoundSubmix):

#### set_bypass_source_effect_chain_entry

X.set_bypass_source_effect_chain_entry(world_context_object, preset_chain, entry_index, bypassed) -> None
Set whether or not to bypass the effect at the source effect chain index.

Args:
    world_context_object (Object): 
    preset_chain (SoundEffectSourcePresetChain): 
    entry_index (int32): 
    bypassed (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_submix_effect_chain_override

X.set_submix_effect_chain_override(world_context_object, sound_submix, submix_effect_preset_chain, fade_time_sec) -> None
Sets a submix effect chain override on the given submix. The effect chain will cross fade from the base effect chain or current override to the new override.

Args:
    world_context_object (Object): 
    sound_submix (SoundSubmix): 
    submix_effect_preset_chain (Array[SoundEffectSubmixPreset]): 
    fade_time_sec (float):

#### start_analyzing_output

X.start_analyzing_output(world_context_object, submix_to_analyze=None, fft_size=FFTSize.DEFAULT_SIZE, interpolation_method=FFTPeakInterpolationMethod.LINEAR, window_type=FFTWindowType.HANN, hop_size=0.000000, spectrum_type=AudioSpectrumType.MAGNITUDE_SPECTRUM) -> None
Start spectrum analysis of the audio output. By leaving the Submix To Analyze blank, you can analyze the master output of the game.

Args:
    world_context_object (Object): 
    submix_to_analyze (SoundSubmix): 
    fft_size (FFTSize): 
    interpolation_method (FFTPeakInterpolationMethod): 
    window_type (FFTWindowType): 
    hop_size (float): 
    spectrum_type (AudioSpectrumType):

#### start_audio_bus

X.start_audio_bus(world_context_object, audio_bus) -> None
Starts the given audio bus.

Args:
    world_context_object (Object): 
    audio_bus (AudioBus):

#### start_recording_output

X.start_recording_output(world_context_object, expected_duration, submix_to_record=None) -> None
Start recording audio. By leaving the Submix To Record field blank, you can record the master output of the game.

Args:
    world_context_object (Object): 
    expected_duration (float): 
    submix_to_record (SoundSubmix):

#### stop_analyzing_output

X.stop_analyzing_output(world_context_object, submix_to_stop_analyzing=None) -> None
Stop spectrum analysis.

Args:
    world_context_object (Object): 
    submix_to_stop_analyzing (SoundSubmix):

#### stop_audio_bus

X.stop_audio_bus(world_context_object, audio_bus) -> None
Stops the given audio bus.

Args:
    world_context_object (Object): 
    audio_bus (AudioBus):

#### stop_recording_output

X.stop_recording_output(world_context_object, export_type, name, path, submix_to_record=None, existing_sound_wave_to_overwrite=None) -> SoundWave
Stop recording audio. Path can be absolute, or relative (to the /Saved/BouncedWavFiles folder). By leaving the Submix To Record field blank, you can record the master output of the game.

Args:
    world_context_object (Object): 
    export_type (AudioRecordingExportType): 
    name (str): 
    path (str): 
    submix_to_record (SoundSubmix): 
    existing_sound_wave_to_overwrite (SoundWave): 

Returns:
    SoundWave:

#### swap_audio_output_device

X.swap_audio_output_device(world_context_object, new_device_id, on_completed_device_swap) -> None
Hotswaps to the requested audio output device

Args:
    world_context_object (Object): 
    new_device_id (str): the device Id to swap to
    on_completed_device_swap (OnCompletedDeviceSwap): the event to fire when the audio endpoint devices have been retrieved

#### trim_audio_cache

X.trim_audio_cache(megabytes_to_free) -> float
Trim memory used by the audio cache. Returns the number of megabytes freed.

Args:
    megabytes_to_free (float): 

Returns:
    float:


---

## AutomationLibrary

Automation Blueprint Function Library

**C++ Source:**

- **Module**: FunctionalTesting
- **File**: AutomationBlueprintFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_expected_log_error

X.add_expected_log_error(expected_pattern_string, occurrences=1, exact_match=False) -> None
Mute the report of log error and warning matching a pattern during an automated test

Args:
    expected_pattern_string (str): 
    occurrences (int32): 
    exact_match (bool):

#### add_test_telemetry_data

X.add_test_telemetry_data(data_point, measurement, context="") -> None
Add Telemetry data to currently running automated test.

Args:
    data_point (str): 
    measurement (float): 
    context (str):

#### are_automated_tests_running

X.are_automated_tests_running() -> bool
Lets you know if any automated tests are running, or are about to run and the automation system is spinning up tests.

Returns:
    bool:

#### automation_wait_for_loading

X.automation_wait_for_loading(world_context_object, latent_info, options) -> None
Automation Wait for Loading

Args:
    world_context_object (Object): 
    latent_info (LatentActionInfo): 
    options (AutomationWaitForLoadingOptions):

#### compare_image_against_reference

X.compare_image_against_reference(image_file_path, comparison_name="", comparison_tolerance=ComparisonTolerance.LOW, comparison_notes="", world_context_object=None) -> bool
request image comparison.

Args:
    image_file_path (str): Absolute path to the image location. All 8bit RGBA channels supported formats by the engine are accepted.
    comparison_name (str): Optional name for the comparison, by default the basename of ImageFilePath is used
    comparison_tolerance (ComparisonTolerance): 
    comparison_notes (str): 
    world_context_object (Object): 

Returns:
    bool: True if comparison was successfully enqueued

#### disable_stat_group

X.disable_stat_group(world_context_object, group_name) -> None
Disable Stat Group

Args:
    world_context_object (Object): 
    group_name (Name):

#### enable_stat_group

X.enable_stat_group(world_context_object, group_name) -> None
Enable Stat Group

Args:
    world_context_object (Object): 
    group_name (Name):

#### finish_loading_before_screenshot

X.finish_loading_before_screenshot() -> None
Finish Loading Before Screenshot

#### get_default_screenshot_options_for_gameplay

X.get_default_screenshot_options_for_gameplay(tolerance=ComparisonTolerance.LOW, delay=0.200000) -> AutomationScreenshotOptions
Get Default Screenshot Options for Gameplay

Args:
    tolerance (ComparisonTolerance): 
    delay (float): 

Returns:
    AutomationScreenshotOptions:

#### get_default_screenshot_options_for_rendering

X.get_default_screenshot_options_for_rendering(tolerance=ComparisonTolerance.LOW, delay=0.200000) -> AutomationScreenshotOptions
Get Default Screenshot Options for Rendering

Args:
    tolerance (ComparisonTolerance): 
    delay (float): 

Returns:
    AutomationScreenshotOptions:

#### get_stat_call_count

X.get_stat_call_count(stat_name) -> float
Get Stat Call Count

Args:
    stat_name (Name): 

Returns:
    float:

#### get_stat_exc_average

X.get_stat_exc_average(stat_name) -> float
Get Stat Exc Average

Args:
    stat_name (Name): 

Returns:
    float:

#### get_stat_exc_max

X.get_stat_exc_max(stat_name) -> float
Get Stat Exc Max

Args:
    stat_name (Name): 

Returns:
    float:

#### get_stat_inc_average

X.get_stat_inc_average(stat_name) -> float
Get Stat Inc Average

Args:
    stat_name (Name): 

Returns:
    float:

#### get_stat_inc_max

X.get_stat_inc_max(stat_name) -> float
Get Stat Inc Max

Args:
    stat_name (Name): 

Returns:
    float:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_editor_viewport_view_mode

X.set_editor_viewport_view_mode(index) -> None
Sets all viewports of the first found level editor to have the given ViewMode (Lit/Unlit/etc.) *

Args:
    index (ViewModeIndex):

#### set_editor_viewport_visualize_buffer

X.set_editor_viewport_visualize_buffer(buffer_name) -> None
Sets all viewports of the first found level editor to have the VisualizeBuffer ViewMode and also display a given buffer (BaseColor/Metallic/Roughness/etc.) *

Args:
    buffer_name (Name):

#### set_scalability_quality_level_relative_to_max

X.set_scalability_quality_level_relative_to_max(world_context_object, value=1) -> None
Sets all other settings based on an overall value

Args:
    world_context_object (Object): 
    value (int32): 0:Cinematic, 1:Epic...etc.

#### set_scalability_quality_to_epic

X.set_scalability_quality_to_epic(world_context_object) -> None
Set Scalability Quality to Epic

Args:
    world_context_object (Object):

#### set_scalability_quality_to_low

X.set_scalability_quality_to_low(world_context_object) -> None
Set Scalability Quality to Low

Args:
    world_context_object (Object):

#### set_test_telemetry_storage

X.set_test_telemetry_storage(storage_name) -> None
Set Telemetry data storage name of currently running automated test.

Args:
    storage_name (str):

#### take_automation_screenshot

X.take_automation_screenshot(world_context_object, latent_info, name="", notes, options) -> None
Takes a screenshot of the game's viewport.  Does not capture any UI.

Args:
    world_context_object (Object): 
    latent_info (LatentActionInfo): 
    name (str): 
    notes (str): 
    options (AutomationScreenshotOptions):

#### take_automation_screenshot_at_camera

X.take_automation_screenshot_at_camera(world_context_object, latent_info, camera, name_override="", notes, options) -> None
Takes a screenshot of the game's viewport, from a particular camera actors POV.  Does not capture any UI.

Args:
    world_context_object (Object): 
    latent_info (LatentActionInfo): 
    camera (CameraActor): 
    name_override (str): 
    notes (str): 
    options (AutomationScreenshotOptions):

#### take_automation_screenshot_of_ui

X.take_automation_screenshot_of_ui(world_context_object, latent_info, name, options) -> None
Take Automation Screenshot Of UI

Args:
    world_context_object (Object): 
    latent_info (LatentActionInfo): 
    name (str): 
    options (AutomationScreenshotOptions):

#### take_high_res_screenshot

X.take_high_res_screenshot(res_x, res_y, filename, camera=None, mask_enabled=False, capture_hdr=False, comparison_tolerance=ComparisonTolerance.LOW, comparison_notes="", delay=0.000000) -> AutomationEditorTask
take high res screenshot in editor.

Args:
    res_x (int32): 
    res_y (int32): 
    filename (str): 
    camera (CameraActor): 
    mask_enabled (bool): 
    capture_hdr (bool): 
    comparison_tolerance (ComparisonTolerance): 
    comparison_notes (str): 
    delay (float): 

Returns:
    AutomationEditorTask:


---

## BTFunctionLibrary

BTFunction Library

**C++ Source:**

- **Module**: AIModule
- **File**: BTFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### clear_blackboard_value

X.clear_blackboard_value(node_owner, key) -> None
Resets indicated value to "not set" value, based on values type

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector):

#### clear_blackboard_value_as_vector

X.clear_blackboard_value_as_vector(node_owner, key) -> None
(DEPRECATED) Use ClearBlackboardValue instead
deprecated: Use ClearBlackboardValue instead.

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector):

#### get_blackboard

deprecated: 'get_blackboard' was renamed to 'get_owners_blackboard'.

#### get_blackboard_value_as_actor

X.get_blackboard_value_as_actor(node_owner, key) -> Actor
Get Blackboard Value as Actor

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    Actor:

#### get_blackboard_value_as_bool

X.get_blackboard_value_as_bool(node_owner, key) -> bool
Get Blackboard Value as Bool

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    bool:

#### get_blackboard_value_as_class

X.get_blackboard_value_as_class(node_owner, key) -> type(Class)
Get Blackboard Value as Class

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    type(Class):

#### get_blackboard_value_as_enum

X.get_blackboard_value_as_enum(node_owner, key) -> uint8
Get Blackboard Value as Enum

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    uint8:

#### get_blackboard_value_as_float

X.get_blackboard_value_as_float(node_owner, key) -> float
Get Blackboard Value as Float

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    float:

#### get_blackboard_value_as_int

X.get_blackboard_value_as_int(node_owner, key) -> int32
Get Blackboard Value as Int

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    int32:

#### get_blackboard_value_as_name

X.get_blackboard_value_as_name(node_owner, key) -> Name
Get Blackboard Value as Name

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    Name:

#### get_blackboard_value_as_object

X.get_blackboard_value_as_object(node_owner, key) -> Object
Get Blackboard Value as Object

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    Object:

#### get_blackboard_value_as_rotator

X.get_blackboard_value_as_rotator(node_owner, key) -> Rotator
Get Blackboard Value as Rotator

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    Rotator:

#### get_blackboard_value_as_string

X.get_blackboard_value_as_string(node_owner, key) -> str
Get Blackboard Value as String

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    str:

#### get_blackboard_value_as_vector

X.get_blackboard_value_as_vector(node_owner, key) -> Vector
Get Blackboard Value as Vector

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 

Returns:
    Vector:

#### get_owner_component

X.get_owner_component(node_owner) -> BehaviorTreeComponent
Get Owner Component

Args:
    node_owner (BTNode): 

Returns:
    BehaviorTreeComponent:

#### get_owners_blackboard

X.get_owners_blackboard(node_owner) -> BlackboardComponent
Get Owners Blackboard

Args:
    node_owner (BTNode): 

Returns:
    BlackboardComponent:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_blackboard_value_as_bool

X.set_blackboard_value_as_bool(node_owner, key, value) -> None
Set Blackboard Value as Bool

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (bool):

#### set_blackboard_value_as_class

X.set_blackboard_value_as_class(node_owner, key, value) -> None
Set Blackboard Value as Class

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (type(Class)):

#### set_blackboard_value_as_enum

X.set_blackboard_value_as_enum(node_owner, key, value) -> None
Set Blackboard Value as Enum

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (uint8):

#### set_blackboard_value_as_float

X.set_blackboard_value_as_float(node_owner, key, value) -> None
Set Blackboard Value as Float

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (float):

#### set_blackboard_value_as_int

X.set_blackboard_value_as_int(node_owner, key, value) -> None
Set Blackboard Value as Int

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (int32):

#### set_blackboard_value_as_name

X.set_blackboard_value_as_name(node_owner, key, value) -> None
Set Blackboard Value as Name

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (Name):

#### set_blackboard_value_as_object

X.set_blackboard_value_as_object(node_owner, key, value) -> None
Set Blackboard Value as Object

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (Object):

#### set_blackboard_value_as_rotator

X.set_blackboard_value_as_rotator(node_owner, key, value) -> None
Set Blackboard Value as Rotator

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (Rotator):

#### set_blackboard_value_as_string

X.set_blackboard_value_as_string(node_owner, key, value) -> None
Set Blackboard Value as String

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (str):

#### set_blackboard_value_as_vector

X.set_blackboard_value_as_vector(node_owner, key, value) -> None
Set Blackboard Value as Vector

Args:
    node_owner (BTNode): 
    key (BlackboardKeySelector): 
    value (Vector):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### start_using_external_event

X.start_using_external_event(node_owner, owning_actor) -> None
Initialize variables marked as "instance memory" and set owning actor for blackboard operations
deprecated: No longer needed

Args:
    node_owner (BTNode): 
    owning_actor (Actor):

#### stop_using_external_event

X.stop_using_external_event(node_owner) -> None
Save variables marked as "instance memory" and clear owning actor
deprecated: No longer needed

Args:
    node_owner (BTNode):


---

## BuiltInAttributesExtensions

Built in Attributes Extensions

**C++ Source:**

- **Module**: Engine
- **File**: BuiltInAttributeTypes.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_transform_attribute

X.add_transform_attribute(anim_sequence_base, attribute_name, bone_name, keys, values) -> bool
Add Transform Attribute

Args:
    anim_sequence_base (AnimSequenceBase): 
    attribute_name (Name): 
    bone_name (Name): 
    keys (Array[float]): 
    values (Array[Transform]): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## CameraLensEffectInterfaceClassSupportLibrary

Camera Lens Effect Interface Class Support Library

**C++ Source:**

- **Module**: Engine
- **File**: CameraLensEffectInterface.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_interface_class

X.get_interface_class(camera_lens) -> type(Class)
Returns the class represented by this lens effect wrapper...

Args:
    camera_lens (CameraLensInterfaceClassSupport): 

Returns:
    type(Class):

#### is_interface_class_valid

X.is_interface_class_valid(camera_lens) -> InterfaceValidResult
Check whether or not the interface class is valid

Args:
    camera_lens (CameraLensInterfaceClassSupport): 

Returns:
    InterfaceValidResult: 

    result (InterfaceValidResult):

#### is_interface_valid

X.is_interface_valid(camera_lens) -> InterfaceValidResult
Evaluate the live interface to see if it is a valid reference.

Args:
    camera_lens (CameraLensEffectInterface): 

Returns:
    InterfaceValidResult: 

    result (InterfaceValidResult):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_interface_class

X.set_interface_class(class_, var) -> (var=CameraLensInterfaceClassSupport, result=InterfaceValidResult)
Set the represented class of the passed in variable. Note: Check the tooltips on the individual pins.
You cannot bypass the validation by connecting a wires to this node!!

Args:
    class_ (type(Class)): MUST implement CameraLensEffectInterface - when connecting variables to the input, take care that the input class does in fact implement the interface.
    var (CameraLensInterfaceClassSupport): The wrapper (for validation purposes) of the lens effect class.

Returns:
    tuple: 

    var (CameraLensInterfaceClassSupport): The wrapper (for validation purposes) of the lens effect class.

    result (InterfaceValidResult):


---

## ConstraintsScriptingLibrary

This is a set of helper functions to access various parts of the Sequencer and Control Rig API via Python and Blueprints.

**C++ Source:**

- **Module**: Constraints
- **File**: ConstraintsScripting.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_constraint

X.add_constraint(world, parent_handle, child_handle, constraint, maintain_offset) -> bool
Add Constraint to the system using the incoming parent and child handles with the specified type.

Args:
    world (World): World to create the constraint
    parent_handle (TransformableHandle): The parent handle
    child_handle (TransformableHandle): The child handle
    constraint (TickableTransformConstraint): 
    maintain_offset (bool): 

Returns:
    bool: return If constraint added correctly

#### create_from_type

X.create_from_type(world, type) -> TickableTransformConstraint
Create Constraint based on the specified type.

Args:
    world (World): World to create the constraint
    type (TransformConstraintType): The type of constraint

Returns:
    TickableTransformConstraint: return The constraint object

#### create_transformable_component_handle

X.create_transformable_component_handle(world, scene_component, socket_name) -> TransformableComponentHandle
Create the transformable handle that deals with getting and setting transforms on this scene component

Args:
    world (World): 
    scene_component (SceneComponent): World to create the constraint
    socket_name (Name): Optional name of the socket to get the transform

Returns:
    TransformableComponentHandle: returns the handle for this scene component

#### create_transformable_handle

X.create_transformable_handle(world, object, attachment_name="None") -> TransformableHandle
Create the transformable handle that deals with getting and setting transforms on this object

Args:
    world (World): 
    object (Object): World to create the constraint
    attachment_name (Name): Optional name of the attachment to get the transform. Not that this can represent a scene component's socket name or a control rig control for example.

Returns:
    TransformableHandle: returns the handle for this scene component

#### get_constraints_array

X.get_constraints_array(world) -> Array[TickableConstraint]
Get a copy of the constraints in the current world

Args:
    world (World): World we are in

Returns:
    Array[TickableConstraint]: Copy of the constraints in the level

#### get_manager

X.get_manager(world) -> ConstraintsManager
Get the manager of the constraints. This object contains delegates to listen to for when constraints are added,deleted,
and is also the outer used when creating custom transformable handles, for example this is used to create control rig transformable handles
Note this function will create the mananager and it's actor if one doesn't exist.

Args:
    world (World): 

Returns:
    ConstraintsManager: Returns the mananger

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### remove_constraint

X.remove_constraint(world, index) -> bool
Remove constraint at specified index

Args:
    world (World): World to remove the constraint
    index (int32): Index to remove from

Returns:
    bool: return If constraint removed correctly

#### remove_this_constraint

X.remove_this_constraint(world, tickable_constraint) -> bool
Remove specified constraint

Args:
    world (World): World to remove the constraint
    tickable_constraint (TickableConstraint): Constraint to remove

Returns:
    bool: return If constraint removed correctly

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## DataTableFunctionLibrary

Data Table Function Library

**C++ Source:**

- **Module**: Engine
- **File**: DataTableFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### does_data_table_row_exist

X.does_data_table_row_exist(table, row_name) -> bool
Returns whether or not Table contains a row named RowName

Args:
    table (DataTable): 
    row_name (Name): 

Returns:
    bool:

#### evaluate_curve_table_row

X.evaluate_curve_table_row(curve_table, row_name, xy, context_string) -> (out_result=EvaluateCurveTableResult, out_xy=float)
Evaluate Curve Table Row

Args:
    curve_table (CurveTable): 
    row_name (Name): 
    xy (float): 
    context_string (str): 

Returns:
    tuple: 

    out_result (EvaluateCurveTableResult): 

    out_xy (float):

#### fill_data_table_from_csv_file

X.fill_data_table_from_csv_file(data_table, csv_file_path) -> bool
Empty and fill a Data Table from CSV file.

Args:
    data_table (DataTable): 
    csv_file_path (str): The file path of the CSV file.

Returns:
    bool: True if the operation succeeds, check the log for errors if it didn't succeed.

#### fill_data_table_from_csv_string

X.fill_data_table_from_csv_string(data_table, csv_string) -> bool
Empty and fill a Data Table from CSV string.

Args:
    data_table (DataTable): 
    csv_string (str): The Data that representing the contents of a CSV file.

Returns:
    bool: True if the operation succeeds, check the log for errors if it didn't succeed.

#### fill_data_table_from_json_file

X.fill_data_table_from_json_file(data_table, json_file_path, import_row_struct=None) -> bool
Empty and fill a Data Table from JSON file.

Args:
    data_table (DataTable): 
    json_file_path (str): The file path of the JSON file.
    import_row_struct (ScriptStruct): 

Returns:
    bool: True if the operation succeeds, check the log for errors if it didn't succeed.

#### fill_data_table_from_json_string

X.fill_data_table_from_json_string(data_table, json_string) -> bool
Empty and fill a Data Table from JSON string.

Args:
    data_table (DataTable): 
    json_string (str): The Data that representing the contents of a JSON file.

Returns:
    bool: True if the operation succeeds, check the log for errors if it didn't succeed.

#### get_data_table_column_as_string

X.get_data_table_column_as_string(data_table, property_name) -> Array[str]
Export from the DataTable all the row for one column. Export it as string. The row name is not included.

Args:
    data_table (DataTable): 
    property_name (Name): 

Returns:
    Array[str]:

#### get_data_table_row_names

X.get_data_table_row_names(table) -> Array[Name]
Get Data Table Row Names

Args:
    table (DataTable): 

Returns:
    Array[Name]: 

    out_row_names (Array[Name]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## EnhancedInputLibrary

Enhanced Input Library

**C++ Source:**

- **Plugin**: EnhancedInput
- **Module**: EnhancedInput
- **File**: EnhancedInputLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_input_action_value_to_string

X.conv_input_action_value_to_string(action_value) -> str
Converts a FInputActionValue to a string

Args:
    action_value (InputActionValue): 

Returns:
    str:

#### get_first_player_mappable_key_slot

X.get_first_player_mappable_key_slot() -> PlayerMappableKeySlotData
Get First Player Mappable Key Slot
deprecated: FPlayerMappableKeyOptions has been deprecated. Please use UPlayerMappableKeySettings instead.

Returns:
    PlayerMappableKeySlotData:

#### get_fourth_player_mappable_key_slot

X.get_fourth_player_mappable_key_slot() -> PlayerMappableKeySlotData
Get Fourth Player Mappable Key Slot
deprecated: FPlayerMappableKeyOptions has been deprecated. Please use UPlayerMappableKeySettings instead.

Returns:
    PlayerMappableKeySlotData:

#### get_mapping_name

X.get_mapping_name(action_key_mapping) -> Name
Returns the name of the mapping based on setting behavior used. If no name is found in the Mappable Key Settings it will return the name set in Player Mappable Options if bIsPlayerMappable is true.

Args:
    action_key_mapping (EnhancedActionKeyMapping): 

Returns:
    Name:

#### get_player_mappable_key_settings

X.get_player_mappable_key_settings(action_key_mapping) -> PlayerMappableKeySettings
Returns the Player Mappable Key Settings owned by the Action Key Mapping or by the referenced Input Action, or nothing based of the Setting Behavior.

Args:
    action_key_mapping (EnhancedActionKeyMapping): 

Returns:
    PlayerMappableKeySettings:

#### get_second_player_mappable_key_slot

X.get_second_player_mappable_key_slot() -> PlayerMappableKeySlotData
Get Second Player Mappable Key Slot
deprecated: FPlayerMappableKeyOptions has been deprecated. Please use UPlayerMappableKeySettings instead.

Returns:
    PlayerMappableKeySlotData:

#### get_third_player_mappable_key_slot

X.get_third_player_mappable_key_slot() -> PlayerMappableKeySlotData
Get Third Player Mappable Key Slot
deprecated: FPlayerMappableKeyOptions has been deprecated. Please use UPlayerMappableKeySettings instead.

Returns:
    PlayerMappableKeySlotData:

#### is_action_key_mapping_player_mappable

X.is_action_key_mapping_player_mappable(action_key_mapping) -> bool
Returns true if this Action Key Mapping either holds a Player Mappable Key Settings or is set bIsPlayerMappable.

Args:
    action_key_mapping (EnhancedActionKeyMapping): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### request_rebuild_control_mappings_using_context

X.request_rebuild_control_mappings_using_context(context, force_immediately=False) -> None
Flag all enhanced input subsystems making use of the mapping context for reapplication of all control mappings at the end of this frame.

Args:
    context (InputMappingContext): Mappings will be rebuilt for all subsystems utilizing this context.
    force_immediately (bool): The mapping changes will be applied synchronously, rather than at the end of the frame, making them available to the input system on the same frame.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## EnhancedInputLocalPlayerSubsystem

Per local player input subsystem

**C++ Source:**

- **Plugin**: EnhancedInput
- **Module**: EnhancedInput
- **File**: EnhancedInputSubsystems.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``control_mappings_rebuilt_delegate`` (OnControlMappingsRebuilt):  [Read-Write] Blueprint Event that is called at the end of any frame that Control Mappings have been rebuilt.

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

#### control_mappings_rebuilt_delegate

(OnControlMappingsRebuilt):  [Read-Write] Blueprint Event that is called at the end of any frame that Control Mappings have been rebuilt.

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

## EnhancedInputWorldSubsystem

Per world input subsystem that allows you to bind input delegates to actors without an owning Player Controller.
This should be used when an actor needs to receive input delegates but will never have an owning Player Controller.
For example, you can add input delegates to unlock a door when the user has a certain set of keys pressed.
Be sure to enable input on the actor, or else the input delegates won't fire!

Note: if you do have an actor with an owning Player Controller use the local player input subsystem instead.

**C++ Source:**

- **Plugin**: EnhancedInput
- **Module**: EnhancedInput
- **File**: EnhancedInputSubsystems.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_actor_input_component

x.add_actor_input_component(actor) -> None
Adds this Actor's input component onto the stack to be processed by this subsystem's tick function

Args:
    actor (Actor):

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

#### remove_actor_input_component

x.remove_actor_input_component(actor) -> bool
Removes this Actor's input component from the stack to be processed by this subsystem's tick function

Args:
    actor (Actor): 

Returns:
    bool:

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

## FieldNotificationLibrary

The Field Notification system allows a user to know when a property value is modified at runtime (note that it can be a function return value).
The class needs to implement the INotifyFieldValueChanged interface.
The property' setter  usually follows this pattern "if (new value != old value) assign the new value; broadcast that the value changed;".
The Blueprint implementation handles that setter logic automatically with SetPropertyValueAndBroadcast.
When a property value is modified by replication, the RepNotify will call BroadcastFieldValueChanged.
A function can also be a Field Notify. The function needs to be const and return a single value.

**C++ Source:**

- **Module**: Engine
- **File**: FieldNotificationLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### broadcast_field_value_changed

X.broadcast_field_value_changed(object, field_id) -> None
Broadcast that the Field value changed.

Args:
    object (Object): 
    field_id (FieldNotificationId):

#### broadcast_fields_value_changed

X.broadcast_fields_value_changed(object, field_ids) -> None
Broadcast that a list of Field values changed.

Args:
    object (Object): 
    field_ids (Array[FieldNotificationId]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## GameplayCamerasFunctionLibrary

Blueprint function library for autocasting a player camera manager into the camera animation camera modifier.
This prevents breaking Blueprints now that APlayerCameraManager::StartCameraShake returns the base class.

**C++ Source:**

- **Plugin**: GameplayCameras
- **Module**: GameplayCameras
- **File**: CameraAnimationCameraModifier.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_camera_animation_camera_modifier

X.conv_camera_animation_camera_modifier(player_camera_manager) -> CameraAnimationCameraModifier
Conv Camera Animation Camera Modifier

Args:
    player_camera_manager (PlayerCameraManager): 

Returns:
    CameraAnimationCameraModifier:

#### conv_camera_animation_play_space

X.conv_camera_animation_play_space(camera_shake_play_space) -> CameraAnimationPlaySpace
Conv Camera Animation Play Space

Args:
    camera_shake_play_space (CameraShakePlaySpace): 

Returns:
    CameraAnimationPlaySpace:

#### conv_camera_shake_play_space

X.conv_camera_shake_play_space(camera_animation_play_space) -> CameraShakePlaySpace
Conv Camera Shake Play Space

Args:
    camera_animation_play_space (CameraAnimationPlaySpace): 

Returns:
    CameraShakePlaySpace:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## GameplayCamerasSubsystem

World subsystem that holds global objects for handling camera animation sequences.

**C++ Source:**

- **Plugin**: GameplayCameras
- **Module**: GameplayCameras
- **File**: GameplayCamerasSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### is_camera_animation_active

x.is_camera_animation_active(player_controller, handle) -> bool
Returns whether the given camera animation is playing.

Args:
    player_controller (PlayerController): The player controller on which to play the animation.
    handle (CameraAnimationHandle): A handle to a previously started camera animation.

Returns:
    bool: Whether the corresponding camera animation is playing or not.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### play_camera_animation

x.play_camera_animation(player_controller, sequence, params) -> CameraAnimationHandle
Play a new camera animation sequence.

Args:
    player_controller (PlayerController): The player controller on which to play the animation.
    sequence (CameraAnimationSequence): The sequence to use for the new camera animation.
    params (CameraAnimationParams): The parameters for the new camera animation instance.

Returns:
    CameraAnimationHandle:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### stop_all_camera_animations

x.stop_all_camera_animations(player_controller, immediate=False) -> None
Stop all camera animation instances.

Args:
    player_controller (PlayerController): The player controller on which to play the animation.
    immediate (bool): True to stop it right now and ignore blend out, false to let it blend out as indicated.

#### stop_all_camera_animations_of

x.stop_all_camera_animations_of(player_controller, sequence, immediate=False) -> None
Stop playing all instances of the given camera animation sequence.

Args:
    player_controller (PlayerController): The player controller on which to play the animation.
    sequence (CameraAnimationSequence): The sequence of which to stop all instances.
    immediate (bool): True to stop it right now and ignore blend out, false to let it blend out as indicated.

#### stop_camera_animation

x.stop_camera_animation(player_controller, handle, immediate=False) -> None
Stops the given camera animation instance.

Args:
    player_controller (PlayerController): The player controller on which to play the animation.
    handle (CameraAnimationHandle): 
    immediate (bool): True to stop it right now and ignore blend out, false to let it blend out as indicated.


---

## GameplayStatics

Static class with useful gameplay utility functions that can be called from both Blueprint and C++

**C++ Source:**

- **Module**: Engine
- **File**: GameplayStatics.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### activate_reverb_effect

X.activate_reverb_effect(world_context_object, reverb_effect, tag_name, priority=0.000000, volume=0.500000, fade_time=2.000000) -> None
Activates a Reverb Effect without the need for an Audio Volume

Args:
    world_context_object (Object): 
    reverb_effect (ReverbEffect): Reverb Effect to use
    tag_name (Name): Tag to associate with Reverb Effect
    priority (float): Priority of the Reverb Effect
    volume (float): Volume level of Reverb Effect
    fade_time (float): Time before Reverb Effect is fully active

#### announce_accessible_string

X.announce_accessible_string(announcement_string) -> None
If accessibility is enabled, have the platform announce a string to the player.
These announcements can be interrupted by system accessibiliity announcements or other accessibility announcement requests.
This should be used judiciously as flooding a player with announcements can be overrwhelming and confusing.
Try to make announcements concise and clear.
NOTE: Currently only supported on Win10, Mac, iOS

Args:
    announcement_string (str):

#### apply_damage

X.apply_damage(damaged_actor, base_damage, event_instigator, damage_causer, damage_type_class) -> float
Hurts the specified actor with generic damage.

Args:
    damaged_actor (Actor): Actor that will be damaged.
    base_damage (float): The base damage to apply.
    event_instigator (Controller): Controller that was responsible for causing this damage (e.g. player who shot the weapon)
    damage_causer (Actor): Actor that actually caused the damage (e.g. the grenade that exploded)
    damage_type_class (type(Class)): Class that describes the damage that was done.

Returns:
    float: Actual damage the ended up being applied to the actor.

#### apply_point_damage

X.apply_point_damage(damaged_actor, base_damage, hit_from_direction, hit_info, event_instigator, damage_causer, damage_type_class) -> float
Hurts the specified actor with the specified impact.

Args:
    damaged_actor (Actor): Actor that will be damaged.
    base_damage (float): The base damage to apply.
    hit_from_direction (Vector): Direction the hit came FROM
    hit_info (HitResult): Collision or trace result that describes the hit
    event_instigator (Controller): Controller that was responsible for causing this damage (e.g. player who shot the weapon)
    damage_causer (Actor): Actor that actually caused the damage (e.g. the grenade that exploded)
    damage_type_class (type(Class)): Class that describes the damage that was done.

Returns:
    float: Actual damage the ended up being applied to the actor.

#### apply_radial_damage

X.apply_radial_damage(world_context_object, base_damage, origin, damage_radius, damage_type_class, ignore_actors, damage_causer=None, instigated_by_controller=None, do_full_damage=False, damage_prevention_channel=CollisionChannel.ECC_VISIBILITY) -> bool
Hurt locally authoritative actors within the radius. Will only hit components that block the Visibility channel.

Args:
    world_context_object (Object): 
    base_damage (float): The base damage to apply, i.e. the damage at the origin.
    origin (Vector): Epicenter of the damage area.
    damage_radius (float): Radius of the damage area, from Origin
    damage_type_class (type(Class)): Class that describes the damage that was done.
    ignore_actors (Array[Actor]): List of Actors to ignore
    damage_causer (Actor): Actor that actually caused the damage (e.g. the grenade that exploded).  This actor will not be damaged and it will not block damage.
    instigated_by_controller (Controller): Controller that was responsible for causing this damage (e.g. player who threw the grenade)
    do_full_damage (bool): 
    damage_prevention_channel (CollisionChannel): Damage will not be applied to victim if there is something between the origin and the victim which blocks traces on this channel

Returns:
    bool: true if damage was applied to at least one actor.

#### apply_radial_damage_with_falloff

X.apply_radial_damage_with_falloff(world_context_object, base_damage, minimum_damage, origin, damage_inner_radius, damage_outer_radius, damage_falloff, damage_type_class, ignore_actors, damage_causer=None, instigated_by_controller=None, damage_prevention_channel=CollisionChannel.ECC_VISIBILITY) -> bool
Hurt locally authoritative actors within the radius. Will only hit components that block the Visibility channel.

Args:
    world_context_object (Object): 
    base_damage (float): The base damage to apply, i.e. the damage at the origin.
    minimum_damage (float): 
    origin (Vector): Epicenter of the damage area.
    damage_inner_radius (float): Radius of the full damage area, from Origin
    damage_outer_radius (float): Radius of the minimum damage area, from Origin
    damage_falloff (float): Falloff exponent of damage from DamageInnerRadius to DamageOuterRadius
    damage_type_class (type(Class)): Class that describes the damage that was done.
    ignore_actors (Array[Actor]): List of Actors to ignore
    damage_causer (Actor): Actor that actually caused the damage (e.g. the grenade that exploded)
    instigated_by_controller (Controller): Controller that was responsible for causing this damage (e.g. player who threw the grenade)
    damage_prevention_channel (CollisionChannel): Damage will not be applied to victim if there is something between the origin and the victim which blocks traces on this channel

Returns:
    bool: true if damage was applied to at least one actor.

#### are_any_listeners_within_range

X.are_any_listeners_within_range(world_context_object, location, maximum_range) -> bool
Determines if any audio listeners are within range of the specified location
note: This will always return false if there is no audio device, or the audio device is disabled.

Args:
    world_context_object (Object): 
    location (Vector): The location from which test if a listener is in range
    maximum_range (float): The distance away from Location to test if any listener is within

Returns:
    bool:

#### are_subtitles_enabled

X.are_subtitles_enabled() -> bool
Returns whether or not subtitles are currently enabled.

Returns:
    bool: true if subtitles are enabled.

#### blueprint_predict_projectile_path_advanced

X.blueprint_predict_projectile_path_advanced(world_context_object, predict_params) -> PredictProjectilePathResult or None
Predict the arc of a virtual projectile affected by gravity with collision checks along the arc.
Returns true if it hit something.

Args:
    world_context_object (Object): 
    predict_params (PredictProjectilePathParams): Input params to the trace (start location, velocity, time to simulate, etc).

Returns:
    PredictProjectilePathResult or None: True if hit something along the path (if tracing with collision).

    predict_result (PredictProjectilePathResult): Output result of the trace (Hit result, array of location/velocity/times for each trace step, etc).

#### blueprint_predict_projectile_path_by_object_type

X.blueprint_predict_projectile_path_by_object_type(world_context_object, start_pos, launch_velocity, trace_path=True, projectile_radius, object_types, trace_complex, actors_to_ignore, draw_debug_type, draw_debug_time, sim_frequency=15.000000, max_sim_time=2.000000, override_gravity_z=0.000000) -> (out_hit=HitResult, out_path_positions=Array[Vector], out_last_trace_destination=Vector) or None
Predict the arc of a virtual projectile affected by gravity with collision checks along the arc. Returns a list of positions of the simulated arc and the destination reached by the simulation.
Returns true if it hit something.

Args:
    world_context_object (Object): 
    start_pos (Vector): First start trace location
    launch_velocity (Vector): Velocity the "virtual projectile" is launched at
    trace_path (bool): Trace along the entire path to look for blocking hits
    projectile_radius (float): Radius of the virtual projectile to sweep against the environment
    object_types (Array[ObjectTypeQuery]): ObjectTypes to trace against, if bTracePath is true.
    trace_complex (bool): Use TraceComplex (trace against triangles not primitives)
    actors_to_ignore (Array[Actor]): Actors to exclude from the traces
    draw_debug_type (DrawDebugTrace): Debug type (one-frame, duration, persistent)
    draw_debug_time (float): Duration of debug lines (only relevant for DrawDebugType::Duration)
    sim_frequency (float): Determines size of each sub-step in the simulation (chopping up MaxSimTime)
    max_sim_time (float): Maximum simulation time for the virtual projectile.
    override_gravity_z (float): Optional override of Gravity (if 0, uses WorldGravityZ)

Returns:
    tuple or None: True if hit something along the path if tracing for collision.

    out_hit (HitResult): Predicted hit result, if the projectile will hit something

    out_path_positions (Array[Vector]): Predicted projectile path. Ordered series of positions from StartPos to the end. Includes location at point of impact if it hit something.

    out_last_trace_destination (Vector): Goal position of the final trace it did. Will not be in the path if there is a hit.

#### blueprint_predict_projectile_path_by_trace_channel

X.blueprint_predict_projectile_path_by_trace_channel(world_context_object, start_pos, launch_velocity, trace_path=True, projectile_radius, trace_channel=CollisionChannel.ECC_WORLD_DYNAMIC, trace_complex, actors_to_ignore, draw_debug_type, draw_debug_time, sim_frequency=15.000000, max_sim_time=2.000000, override_gravity_z=0.000000) -> (out_hit=HitResult, out_path_positions=Array[Vector], out_last_trace_destination=Vector) or None
Predict the arc of a virtual projectile affected by gravity with collision checks along the arc. Returns a list of positions of the simulated arc and the destination reached by the simulation.
Returns true if it hit something (if tracing with collision).

Args:
    world_context_object (Object): 
    start_pos (Vector): First start trace location
    launch_velocity (Vector): Velocity the "virtual projectile" is launched at
    trace_path (bool): Trace along the entire path to look for blocking hits
    projectile_radius (float): Radius of the virtual projectile to sweep against the environment
    trace_channel (CollisionChannel): TraceChannel to trace against, if bTracePath is true.
    trace_complex (bool): Use TraceComplex (trace against triangles not primitives)
    actors_to_ignore (Array[Actor]): Actors to exclude from the traces
    draw_debug_type (DrawDebugTrace): Debug type (one-frame, duration, persistent)
    draw_debug_time (float): Duration of debug lines (only relevant for DrawDebugType::Duration)
    sim_frequency (float): Determines size of each sub-step in the simulation (chopping up MaxSimTime)
    max_sim_time (float): Maximum simulation time for the virtual projectile.
    override_gravity_z (float): Optional override of Gravity (if 0, uses WorldGravityZ)

Returns:
    tuple or None: True if hit something along the path (if tracing with collision).

    out_hit (HitResult): Predicted hit result, if the projectile will hit something

    out_path_positions (Array[Vector]): Predicted projectile path. Ordered series of positions from StartPos to the end. Includes location at point of impact if it hit something.

    out_last_trace_destination (Vector): Goal position of the final trace it did. Will not be in the path if there is a hit.

#### blueprint_suggest_projectile_velocity

X.blueprint_suggest_projectile_velocity(world_context_object, start_location, end_location, launch_speed, override_gravity_z, trace_option, collision_radius, favor_high_arc, draw_debug) -> Vector or None
Calculates an launch velocity for a projectile to hit a specified point.

Args:
    world_context_object (Object): 
    start_location (Vector): Intended launch location
    end_location (Vector): Desired landing location
    launch_speed (float): Desired launch speed
    override_gravity_z (float): Optional gravity override.  0 means "do not override".
    trace_option (SuggestProjVelocityTraceOption): Controls whether or not to validate a clear path by tracing along the calculated arc
    collision_radius (float): Radius of the projectile (assumed spherical), used when tracing
    favor_high_arc (bool): If true and there are 2 valid solutions, will return the higher arc.  If false, will favor the lower arc.
    draw_debug (bool): When true, a debug arc is drawn (red for an invalid arc, green for a valid arc)

Returns:
    Vector or None: Returns false if there is no valid solution or the valid solutions are blocked.  Returns true otherwise.

    toss_velocity (Vector): (output) Result launch velocity.

#### cancel_async_loading

X.cancel_async_loading() -> None
Cancels all currently queued streaming packages

#### clear_sound_mix_class_override

X.clear_sound_mix_class_override(world_context_object, sound_mix_modifier, sound_class, fade_out_time=1.000000) -> None
Clears any existing override of the Sound Class Adjuster in the given Sound Mix

Args:
    world_context_object (Object): 
    sound_mix_modifier (SoundMix): The sound mix to modify.
    sound_class (SoundClass): The sound class in the sound mix to clear overrides from.
    fade_out_time (float): The interpolation time to use to go from the current sound class adjuster override values to the non-override values.

#### clear_sound_mix_modifiers

X.clear_sound_mix_modifiers(world_context_object) -> None
Clear all sound mix modifiers from the audio system

Args:
    world_context_object (Object):

#### clear_sound_mode

deprecated: 'clear_sound_mode' was renamed to 'clear_sound_mix_modifiers'.

#### create_player

X.create_player(world_context_object, controller_id=-1, spawn_player_controller=True) -> PlayerController
Create a new local player for this game, for cases like local multiplayer.

Args:
    world_context_object (Object): 
    controller_id (int32): The ID of the physical controller that the should control the newly created player. A value of -1 specifies to use the next available ID
    spawn_player_controller (bool): Whether a player controller should be spawned immediately for this player. If false a player controller will not be created automatically until transition to the next map.

Returns:
    PlayerController: The created player controller if one is created.

#### create_player_from_platform_user

X.create_player_from_platform_user(world_context_object, user_id, spawn_player_controller=True) -> PlayerController
Create a new local player for this game, for cases like local multiplayer.

Args:
    world_context_object (Object): 
    user_id (PlatformUserId): The platform user id that should control the newly created player. A valude of PLATFRMUSERID_NONE specifies to use the next available ID
    spawn_player_controller (bool): Whether a player controller should be spawned immediately for this player. If false a player controller will not be created automatically until transition to the next map.

Returns:
    PlayerController: The created player controller if one is created.

#### create_save_game_object

X.create_save_game_object(save_game_class) -> SaveGame
Create a new, empty SaveGame object to set data on and then pass to SaveGameToSlot.

Args:
    save_game_class (type(Class)): Class of SaveGame to create

Returns:
    SaveGame: New SaveGame object to write data to

#### create_sound2d

X.create_sound2d(world_context_object, sound, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, concurrency_settings=None, persist_across_level_transition=False, auto_destroy=True) -> AudioComponent
This function allows users to create Audio Components in advance of playback with settings specifically for non-spatialized,
non-distance-attenuated sounds. Audio Components created using this function by default will not have Spatialization applied.

Args:
    world_context_object (Object): 
    sound (SoundBase): Sound to create.
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far into the sound to begin playback at
    concurrency_settings (SoundConcurrency): Override concurrency settings package to play sound with
    persist_across_level_transition (bool): 
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping), or whether it can be reactivated

Returns:
    AudioComponent: An audio component to manipulate the created sound

#### deactivate_reverb_effect

X.deactivate_reverb_effect(world_context_object, tag_name) -> None
Deactivates a Reverb Effect that was applied outside of an Audio Volume

Args:
    world_context_object (Object): 
    tag_name (Name): Tag associated with Reverb Effect to remove

#### delete_game_in_slot

X.delete_game_in_slot(slot_name, user_index) -> bool
Delete a save game in a particular slot.

Args:
    slot_name (str): Name of save game slot to delete.
    user_index (int32): The platform user index that identifies the user doing the saving, ignored on some platforms.

Returns:
    bool: True if a file was actually able to be deleted. use DoesSaveGameExist to distinguish between delete failures and failure due to file not existing.

#### deproject_scene_capture_to_world

X.deproject_scene_capture_to_world(scene_capture2d, target_uv) -> (world_position=Vector, world_direction=Vector) or None
Transforms the given 2D UV coordinate into a 3D world-space point and direction.

Args:
    scene_capture2d (SceneCapture2D): Deproject using this scene capture's view.
    target_uv (Vector2D): 

Returns:
    tuple or None: 

    world_position (Vector): (out) Corresponding 3D position on camera near plane, in world space.

    world_direction (Vector): (out) World space direction vector away from the camera at the given 2d point.

#### deproject_screen_to_world

X.deproject_screen_to_world(player, screen_position) -> (world_position=Vector, world_direction=Vector) or None
Transforms the given 2D screen space coordinate into a 3D world-space point and direction.

Args:
    player (PlayerController): Deproject using this player's view.
    screen_position (Vector2D): 2D screen space to deproject.

Returns:
    tuple or None: 

    world_position (Vector): (out) Corresponding 3D position in world space.

    world_direction (Vector): (out) World space direction vector away from the camera at the given 2d point.

#### does_save_game_exist

X.does_save_game_exist(slot_name, user_index) -> bool
See if a save game exists with the specified name.

Args:
    slot_name (str): Name of save game slot.
    user_index (int32): The platform user index that identifies the user doing the saving, ignored on some platforms.

Returns:
    bool:

#### enable_live_streaming

X.enable_live_streaming(enable=True) -> None
Toggle live DVR streaming.

Args:
    enable (bool): If true enable streaming, otherwise disable.

#### find_collision_uv

X.find_collision_uv(hit, uv_channel) -> Vector2D or None
Try and find the UV for a collision impact. Note this ONLY works if 'Support UV From Hit Results' is enabled in Physics Settings.

Args:
    hit (HitResult): 
    uv_channel (int32): 

Returns:
    Vector2D or None: 

    uv (Vector2D):

#### find_nearest_actor

X.find_nearest_actor(origin, actors_to_check) -> (Actor, distance=float)
Returns an Actor nearest to Origin from ActorsToCheck array.

Args:
    origin (Vector): World Location from which the distance is measured.
    actors_to_check (Array[Actor]): Array of Actors to examine and return Actor nearest to Origin.

Returns:
    float: Nearest Actor.

    distance (float): Distance from Origin to the returned Actor.

#### flush_level_streaming

X.flush_level_streaming(world_context_object) -> None
Flushes level streaming in blocking fashion and returns when all sub-levels are loaded / visible / hidden

Args:
    world_context_object (Object):

#### get_accurate_real_time

X.get_accurate_real_time() -> (seconds=int32, partial_seconds=double)
Returns time in seconds since the application was started. Unlike the other time functions this is accurate to the exact time this function is called instead of set once per frame.

Returns:
    tuple: 

    seconds (int32): 

    partial_seconds (double):

#### get_active_spatial_plugin_name

X.get_active_spatial_plugin_name(world_context_object) -> Name
Get currently active Audio Spatialization Plugin name

Args:
    world_context_object (Object): 

Returns:
    Name:

#### get_actor_array_average_location

X.get_actor_array_average_location(actors) -> Vector
Find the average location (centroid) of an array of Actors

Args:
    actors (Array[Actor]): 

Returns:
    Vector:

#### get_actor_array_bounds

X.get_actor_array_bounds(actors, only_colliding_components) -> (center=Vector, box_extent=Vector)
Bind the bounds of an array of Actors

Args:
    actors (Array[Actor]): 
    only_colliding_components (bool): 

Returns:
    tuple: 

    center (Vector): 

    box_extent (Vector):

#### get_actor_of_class

X.get_actor_of_class(world_context_object, actor_class) -> Actor
Find the first Actor in the world of the specified class.
This is a slow operation, use with caution e.g. do not use every frame.

Args:
    world_context_object (Object): 
    actor_class (type(Class)): Class of Actor to find. Must be specified or result will be empty.

Returns:
    Actor: Actor of the specified class.

#### get_all_actors_of_class

X.get_all_actors_of_class(world_context_object, actor_class) -> Array[Actor]
Find all Actors in the world of the specified class.
This is a slow operation, use with caution e.g. do not use every frame.

Args:
    world_context_object (Object): 
    actor_class (type(Class)): Class of Actor to find. Must be specified or result array will be empty.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): Output array of Actors of the specified class.

#### get_all_actors_of_class_with_tag

X.get_all_actors_of_class_with_tag(world_context_object, actor_class, tag) -> Array[Actor]
Find all Actors in the world of the specified class with the specified tag.
This is a slow operation, use with caution e.g. do not use every frame.

Args:
    world_context_object (Object): 
    actor_class (type(Class)): Class of Actor to find. Must be specified or result array will be empty.
    tag (Name): Tag to find. Must be specified or result array will be empty.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): Output array of Actors of the specified tag.

#### get_all_actors_with_interface

X.get_all_actors_with_interface(world_context_object, interface) -> Array[Actor]
Find all Actors in the world with the specified interface.
This is a slow operation, use with caution e.g. do not use every frame.

Args:
    world_context_object (Object): 
    interface (type(Class)): Interface to find. Must be specified or result array will be empty.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): Output array of Actors of the specified interface.

#### get_all_actors_with_tag

X.get_all_actors_with_tag(world_context_object, tag) -> Array[Actor]
Find all Actors in the world with the specified tag.
This is a slow operation, use with caution e.g. do not use every frame.

Args:
    world_context_object (Object): 
    tag (Name): Tag to find. Must be specified or result array will be empty.

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]): Output array of Actors of the specified tag.

#### get_audio_time_seconds

X.get_audio_time_seconds(world_context_object) -> double
Returns time in seconds since world was brought up for play, IS stopped when game pauses, NOT dilated/clamped.

Args:
    world_context_object (Object): 

Returns:
    double:

#### get_available_spatial_plugin_names

X.get_available_spatial_plugin_names(world_context_object) -> Array[Name]
Get list of available Audio Spatialization Plugin names

Args:
    world_context_object (Object): 

Returns:
    Array[Name]:

#### get_closest_listener_location

X.get_closest_listener_location(world_context_object, location, maximum_range, allow_attenuation_override) -> Vector or None
Finds and returns the position of the closest listener to the specified location
note: This will always return false if there is no audio device, or the audio device is disabled.

Args:
    world_context_object (Object): 
    location (Vector): The location from which we'd like to find the closest listener, in world space.
    maximum_range (float): The maximum distance away from Location that a listener can be.
    allow_attenuation_override (bool): True for the adjusted listener position (if attenuation override is set), false for the raw listener position (for panning)

Returns:
    Vector or None: true if we've successfully found a listener within MaximumRange of Location, otherwise false.

    listener_position (Vector): [Out] The position of the closest listener in world space, if found.

#### get_current_level_name

X.get_current_level_name(world_context_object, remove_prefix_string=True) -> str
Get the name of the currently-open level.

Args:
    world_context_object (Object): 
    remove_prefix_string (bool): remove any streaming- or editor- added prefixes from the level name.

Returns:
    str:

#### get_current_reverb_effect

X.get_current_reverb_effect(world_context_object) -> ReverbEffect
Returns the highest priority reverb settings currently active from any source (Audio Volumes or manual settings).

Args:
    world_context_object (Object): 

Returns:
    ReverbEffect:

#### get_enable_world_rendering

X.get_enable_world_rendering(world_context_object) -> bool
Returns the world rendering state

Args:
    world_context_object (Object): 

Returns:
    bool: Whether the world should be rendered or not

#### get_game_info

deprecated: 'get_game_info' was renamed to 'get_game_mode'.

#### get_game_instance

X.get_game_instance(world_context_object) -> GameInstance
Returns the game instance object

Args:
    world_context_object (Object): 

Returns:
    GameInstance:

#### get_game_mode

X.get_game_mode(world_context_object) -> GameModeBase
Returns the current GameModeBase or Null if it can't be retrieved, such as on the client

Args:
    world_context_object (Object): 

Returns:
    GameModeBase:

#### get_game_replication_info

deprecated: 'get_game_replication_info' was renamed to 'get_game_state'.

#### get_game_state

X.get_game_state(world_context_object) -> GameStateBase
Returns the current GameStateBase or Null if it can't be retrieved

Args:
    world_context_object (Object): 

Returns:
    GameStateBase:

#### get_global_time_dilation

X.get_global_time_dilation(world_context_object) -> float
Gets the current global time dilation.

Args:
    world_context_object (Object): 

Returns:
    float: Current time dilation.

#### get_int_option

X.get_int_option(options, key, default_value) -> int32
Find an option in the options string and return it as an integer.

Args:
    options (str): The string containing the options.
    key (str): The key to find the value of in Options.
    default_value (int32): 

Returns:
    int32: The value associated with Key as an integer if Key found in Options string, otherwise DefaultValue.

#### get_key_value

X.get_key_value(pair) -> (key=str, value=str)
Break up a key=value pair into its key and value.

Args:
    pair (str): The string containing a pair to split apart.

Returns:
    tuple: 

    key (str): (out) Key portion of Pair. If no = in string will be the same as Pair.

    value (str): (out) Value portion of Pair. If no = in string will be empty.

#### get_max_audio_channel_count

X.get_max_audio_channel_count(world_context_object) -> int32
Retrieves the max voice count currently used by the audio engine.

Args:
    world_context_object (Object): 

Returns:
    int32:

#### get_num_local_player_controllers

X.get_num_local_player_controllers(world_context_object) -> int32
Returns the number of fully initialized local players, this will be 0 on dedicated servers.
Indexes up to this can be used as PlayerIndex parameters for the following functions, and you are guaranteed to get a local player controller.

Args:
    world_context_object (Object): 

Returns:
    int32:

#### get_num_player_controllers

X.get_num_player_controllers(world_context_object) -> int32
Returns the total number of available player controllers, including remote players when called on a server.
Indexes up to this can be used as PlayerIndex parameters for the following functions.

Args:
    world_context_object (Object): 

Returns:
    int32:

#### get_num_player_states

X.get_num_player_states(world_context_object) -> int32
Returns the number of active player states, there is one player state for every connected player even if they are a remote client.
Indexes up to this can be use as PlayerStateIndex parameters for other functions.

Args:
    world_context_object (Object): 

Returns:
    int32:

#### get_object_class

X.get_object_class(object) -> type(Class)
Returns the class of a passed in Object, will always be valid if Object is not NULL

Args:
    object (Object): 

Returns:
    type(Class):

#### get_platform_name

X.get_platform_name() -> str
Returns the string name of the current platform, to perform different behavior based on platform.
(Platform names include Windows, Mac, Linux, IOS, Android, consoles, etc.).

Returns:
    str:

#### get_player_camera

deprecated: 'get_player_camera' was renamed to 'get_player_camera_manager'.

#### get_player_camera_manager

X.get_player_camera_manager(world_context_object, player_index) -> PlayerCameraManager
Returns the camera manager for the Player Controller at the specified player index.
This will not include remote clients with no player controller.

Args:
    world_context_object (Object): 
    player_index (int32): Index in the player controller list, starting first with local players and then available remote ones

Returns:
    PlayerCameraManager:

#### get_player_character

X.get_player_character(world_context_object, player_index) -> Character
Returns the pawn for the player controller at the specified player index, will return null if the pawn is not a character.
This will not include characters of remote clients with no available player controller, you can iterate the PlayerStates list for that.

Args:
    world_context_object (Object): 
    player_index (int32): Index in the player controller list, starting first with local players and then available remote ones

Returns:
    Character:

#### get_player_controller

X.get_player_controller(world_context_object, player_index) -> PlayerController
Returns the player controller found while iterating through the local and available remote player controllers.
On a network client, this will only include local players as remote player controllers are not available.
The index will be consistent as long as no new players join or leave, but it will not be the same across different clients and servers.

Args:
    world_context_object (Object): 
    player_index (int32): Index in the player controller list, starting first with local players and then available remote ones

Returns:
    PlayerController:

#### get_player_controller_from_id

X.get_player_controller_from_id(world_context_object, controller_id) -> PlayerController
Returns the player controller with the specified physical controller ID. This only works for local players.

Args:
    world_context_object (Object): 
    controller_id (int32): Physical controller ID, the same value returned from Get Player Controller ID

Returns:
    PlayerController:

#### get_player_controller_from_platform_user

X.get_player_controller_from_platform_user(world_context_object, user_id) -> PlayerController
Returns the player controller with the specified physical controller ID. This only works for local players.

Args:
    world_context_object (Object): 
    user_id (PlatformUserId): 

Returns:
    PlayerController:

#### get_player_controller_id

X.get_player_controller_id(player) -> int32
Gets what physical controller ID a player is using. This only works for local player controllers.

Args:
    player (PlayerController): The player controller of the player to get the ID of

Returns:
    int32: The ID of the passed in player. -1 if there is no physical controller assigned to the passed in player

#### get_player_pawn

X.get_player_pawn(world_context_object, player_index) -> Pawn
Returns the pawn for the player controller at the specified player index.
This will not include pawns of remote clients with no available player controller, you can use the player states list for that.

Args:
    world_context_object (Object): 
    player_index (int32): Index in the player controller list, starting first with local players and then available remote ones

Returns:
    Pawn:

#### get_player_state

X.get_player_state(world_context_object, player_state_index) -> PlayerState
Returns the player state at the given index in the game state's PlayerArray.
This will work on both the client and server and the index will be consistent.
After initial replication, all clients and the server will have access to PlayerStates for all connected players.

Args:
    world_context_object (Object): 
    player_state_index (int32): Index into the game state's PlayerArray

Returns:
    PlayerState:

#### get_player_state_from_unique_net_id

X.get_player_state_from_unique_net_id(world_context_object, unique_id) -> PlayerState
Returns the player state that matches the passed in online id, or null for an invalid one.
This will work on both the client and server for local and remote players.

Args:
    world_context_object (Object): 
    unique_id (UniqueNetIdRepl): The player's unique net/online id

Returns:
    PlayerState:

#### get_real_time_seconds

X.get_real_time_seconds(world_context_object) -> double
Returns time in seconds since world was brought up for play, does NOT stop when game pauses, NOT dilated/clamped

Args:
    world_context_object (Object): 

Returns:
    double:

#### get_streaming_level

X.get_streaming_level(world_context_object, package_name) -> LevelStreaming
Returns level streaming object with specified level package name

Args:
    world_context_object (Object): 
    package_name (Name): 

Returns:
    LevelStreaming:

#### get_surface_type

X.get_surface_type(hit) -> PhysicalSurface
Returns the EPhysicalSurface type of the given Hit.
To edit surface type for your project, use ProjectSettings/Physics/PhysicalSurface section

Args:
    hit (HitResult): 

Returns:
    PhysicalSurface:

#### get_time_seconds

X.get_time_seconds(world_context_object) -> double
Returns time in seconds since world was brought up for play, adjusted by time dilation and IS stopped when game pauses

Args:
    world_context_object (Object): 

Returns:
    double:

#### get_unpaused_time_seconds

X.get_unpaused_time_seconds(world_context_object) -> double
Returns time in seconds since world was brought up for play, adjusted by time dilation and IS NOT stopped when game pauses

Args:
    world_context_object (Object): 

Returns:
    double:

#### get_view_projection_matrix

X.get_view_projection_matrix(desired_view) -> (view_matrix=Matrix, projection_matrix=Matrix, view_projection_matrix=Matrix)
Returns the View Matrix, Projection Matrix and the View x Projection Matrix for a given view

Args:
    desired_view (MinimalViewInfo): FMinimalViewInfo struct for a camera.

Returns:
    tuple: 

    view_matrix (Matrix): (out) Corresponding View Matrix

    projection_matrix (Matrix): (out) Corresponding Projection Matrix

    view_projection_matrix (Matrix): (out) Corresponding View x Projection Matrix

#### get_viewport_mouse_capture_mode

X.get_viewport_mouse_capture_mode(world_context_object) -> MouseCaptureMode
Returns the current viewport mouse capture mode

Args:
    world_context_object (Object): 

Returns:
    MouseCaptureMode:

#### get_world_delta_seconds

X.get_world_delta_seconds(world_context_object) -> double
Returns the frame delta time in seconds, adjusted by time dilation.

Args:
    world_context_object (Object): 

Returns:
    double:

#### get_world_origin_location

X.get_world_origin_location(world_context_object) -> IntVector
Returns world origin current location.

Args:
    world_context_object (Object): 

Returns:
    IntVector:

#### grass_overlapping_sphere_count

X.grass_overlapping_sphere_count(world_context_object, static_mesh, center_position, radius) -> int32
Counts how many grass foliage instances overlap a given sphere.

Args:
    world_context_object (Object): 
    static_mesh (StaticMesh): 
    center_position (Vector): The center position of the sphere.
    radius (float): The radius of the sphere.

Returns:
    int32: Number of foliage instances with their mesh set to Mesh that overlap the sphere.

#### has_launch_option

X.has_launch_option(option_to_check) -> bool
Checks the commandline to see if the desired option was specified on the commandline (e.g. -demobuild)

Args:
    option_to_check (str): 

Returns:
    bool: True if the launch option was specified on the commandline, false otherwise

#### has_option

X.has_option(options, key) -> bool
Returns whether a key exists in an options string.

Args:
    options (str): The string containing the options.
    key (str): 

Returns:
    bool: Whether Key was found in Options.

#### is_any_local_player_camera_within_range

X.is_any_local_player_camera_within_range(world_context_object, location, maximum_range) -> bool
Determines if any local player controller's camera is within range of the specified location.
note: This will always return false on dedicated servers.

Args:
    world_context_object (Object): 
    location (Vector): The location from which test range
    maximum_range (float): The distance away from Location to test range

Returns:
    bool:

#### is_game_paused

X.is_game_paused(world_context_object) -> bool
Returns the game's paused state

Args:
    world_context_object (Object): 

Returns:
    bool: Whether the game is currently paused or not

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_splitscreen_force_disabled

X.is_splitscreen_force_disabled(world_context_object) -> bool
Returns the split screen state

Args:
    world_context_object (Object): 

Returns:
    bool: Whether the game viewport is split screen or not

#### k2_set_sound_mode

deprecated: 'k2_set_sound_mode' was renamed to 'set_base_sound_mix'.

#### load_game_from_slot

X.load_game_from_slot(slot_name, user_index) -> SaveGame
Load the contents from a given slot.

Args:
    slot_name (str): Name of the save game slot to load from.
    user_index (int32): The platform user index that identifies the user doing the saving, ignored on some platforms.

Returns:
    SaveGame: Object containing loaded game state (nullptr if load fails)

#### load_stream_level

X.load_stream_level(world_context_object, level_name, make_visible_after_load, should_block_on_load, latent_info) -> None
Stream the level (by Name); Calling again before it finishes has no effect

Args:
    world_context_object (Object): 
    level_name (Name): 
    make_visible_after_load (bool): 
    should_block_on_load (bool): 
    latent_info (LatentActionInfo):

#### load_stream_level_by_soft_object_ptr

X.load_stream_level_by_soft_object_ptr(world_context_object, level, make_visible_after_load, should_block_on_load, latent_info) -> None
Stream the level (by Object Reference); Calling again before it finishes has no effect

Args:
    world_context_object (Object): 
    level (World): 
    make_visible_after_load (bool): 
    should_block_on_load (bool): 
    latent_info (LatentActionInfo):

#### object_is_a

X.object_is_a(object, object_class) -> bool
Returns whether or not the object passed in is of (or inherits from) the class type.

Args:
    object (Object): 
    object_class (type(Class)): 

Returns:
    bool: True if the object is of (or inherits from) the class type.

#### open_level

X.open_level(world_context_object, level_name, absolute=True, options="") -> None
Travel to another level

Args:
    world_context_object (Object): 
    level_name (Name): the level to open
    absolute (bool): if true options are reset, if false options are carried over from current level
    options (str): a string of options to use for the travel URL

#### open_level_by_soft_object_ptr

X.open_level_by_soft_object_ptr(world_context_object, level, absolute=True, options="") -> None
Travel to another level

Args:
    world_context_object (Object): 
    level (World): the level to open
    absolute (bool): if true options are reset, if false options are carried over from current level
    options (str): a string of options to use for the travel URL

#### parse_option

X.parse_option(options, key) -> str
Find an option in the options string and return it.

Args:
    options (str): The string containing the options.
    key (str): The key to find the value of in Options.

Returns:
    str: The value associated with Key if Key found in Options string.

#### play_dialogue2d

X.play_dialogue2d(world_context_object, dialogue, context, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000) -> None
Plays a dialogue directly with no attenuation, perfect for UI.

* Fire and Forget.
* Not Replicated.

Args:
    world_context_object (Object): 
    dialogue (DialogueWave): dialogue to play
    context (DialogueContext): context the dialogue is to play in
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the dialogue to begin playback at

#### play_dialogue_at_location

X.play_dialogue_at_location(world_context_object, dialogue, context, location, rotation, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, attenuation_settings=None) -> None
Plays a dialogue at the given location. This is a fire and forget sound and does not travel with any actor.
    Replication is also not handled at this point.

Args:
    world_context_object (Object): 
    dialogue (DialogueWave): dialogue to play
    context (DialogueContext): context the dialogue is to play in
    location (Vector): World position to play dialogue at
    rotation (Rotator): World rotation to play dialogue at
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the dialogue to begin playback at
    attenuation_settings (SoundAttenuation): Override attenuation settings package to play sound with

#### play_dialogue_attached

deprecated: 'play_dialogue_attached' was renamed to 'spawn_dialogue_attached'.

#### play_sound2d

X.play_sound2d(world_context_object, sound, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, concurrency_settings=None, owning_actor=None, is_ui_sound=True) -> None
Plays a sound directly with no attenuation, perfect for UI sounds.

* Fire and Forget.
* Not Replicated.

Args:
    world_context_object (Object): 
    sound (SoundBase): Sound to play.
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the sound to begin playback at
    concurrency_settings (SoundConcurrency): Override concurrency settings package to play sound with
    owning_actor (Actor): The actor to use as the "owner" for concurrency settings purposes. Allows PlaySound calls to do a concurrency limit per owner.
    is_ui_sound (bool): True if sound is UI related, else false

#### play_sound_at_location

X.play_sound_at_location(world_context_object, sound, location, rotation, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, concurrency_settings=None, owning_actor=None, initial_params=None) -> None
Plays a sound at the given location. This is a fire and forget sound and does not travel with any actor.
Replication is also not handled at this point.

Args:
    world_context_object (Object): 
    sound (SoundBase): sound to play
    location (Vector): World position to play sound at
    rotation (Rotator): World rotation to play sound at
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the sound to begin playback at
    attenuation_settings (SoundAttenuation): Override attenuation settings package to play sound with
    concurrency_settings (SoundConcurrency): Override concurrency settings package to play sound with
    owning_actor (Actor): The actor to use as the "owner" for concurrency settings purposes. Allows PlaySound calls to do a concurrency limit per owner.
    initial_params (InitialActiveSoundParams):

#### play_sound_attached

deprecated: 'play_sound_attached' was renamed to 'spawn_sound_attached'.

#### play_world_camera_shake

X.play_world_camera_shake(world_context_object, shake, epicenter, inner_radius, outer_radius, falloff=1.000000, orient_shake_towards_epicenter=False) -> None
Plays an in-world camera shake that affects all nearby local players, with distance-based attenuation. Does not replicate.

Args:
    world_context_object (Object): Object that we can obtain a world context from
    shake (type(Class)): Camera shake asset to use
    epicenter (Vector): location to place the effect in world space
    inner_radius (float): Cameras inside this radius are ignored
    outer_radius (float): Cameras outside of InnerRadius and inside this are effected
    falloff (float): Affects falloff of effect as it nears OuterRadius
    orient_shake_towards_epicenter (bool): Changes the rotation of shake to point towards epicenter instead of forward

#### pop_sound_mix_modifier

X.pop_sound_mix_modifier(world_context_object, sound_mix_modifier) -> None
Pop a sound mix modifier from the audio system

Args:
    world_context_object (Object): 
    sound_mix_modifier (SoundMix): The Sound Mix Modifier to remove from the system

#### pop_sound_mode

deprecated: 'pop_sound_mode' was renamed to 'pop_sound_mix_modifier'.

#### predict_projectile_path

deprecated: 'predict_projectile_path' was renamed to 'blueprint_predict_projectile_path_by_object_type'.

#### prime_all_sounds_in_sound_class

X.prime_all_sounds_in_sound_class(sound_class) -> None
Primes the sound waves in the given USoundClass, caching the first chunk of streamed audio.

Args:
    sound_class (SoundClass):

#### prime_sound

X.prime_sound(sound) -> None
Primes the sound, caching the first chunk of streamed audio.

Args:
    sound (SoundBase):

#### project_world_to_screen

X.project_world_to_screen(player, world_position, player_viewport_relative=False) -> Vector2D or None
Transforms the given 3D world-space point into a its 2D screen space coordinate.

Args:
    player (PlayerController): Project using this player's view.
    world_position (Vector): World position to project.
    player_viewport_relative (bool): Should this be relative to the player viewport subregion (useful when using player attached widgets in split screen)

Returns:
    Vector2D or None: 

    screen_position (Vector2D): (out) Corresponding 2D position in screen space

#### push_sound_mix_modifier

X.push_sound_mix_modifier(world_context_object, sound_mix_modifier) -> None
Push a sound mix modifier onto the audio system

Args:
    world_context_object (Object): 
    sound_mix_modifier (SoundMix): The Sound Mix Modifier to add to the system

#### push_sound_mode

deprecated: 'push_sound_mode' was renamed to 'push_sound_mix_modifier'.

#### rebase_local_origin_onto_zero

X.rebase_local_origin_onto_zero(world_context_object, world_location) -> Vector
Returns origin based position for local world location.

Args:
    world_context_object (Object): 
    world_location (Vector): 

Returns:
    Vector:

#### rebase_zero_origin_onto_local

X.rebase_zero_origin_onto_local(world_context_object, world_location) -> Vector
Returns local location for origin based position.

Args:
    world_context_object (Object): 
    world_location (Vector): 

Returns:
    Vector:

#### remove_player

X.remove_player(player, destroy_pawn) -> None
Removes a local player from this game.

Args:
    player (PlayerController): The player controller of the player to be removed
    destroy_pawn (bool): Whether the controlled pawn should be deleted as well

#### save_game_to_slot

X.save_game_to_slot(save_game_object, slot_name, user_index) -> bool
Save the contents of the SaveGameObject to a platform-specific save slot/file.
note: This will write out all non-transient properties, the SaveGame property flag is not checked

Args:
    save_game_object (SaveGame): Object that contains data about the save game that we want to write out
    slot_name (str): Name of save game slot to save to.
    user_index (int32): The platform user index that identifies the user doing the saving, ignored on some platforms.

Returns:
    bool: Whether we successfully saved this information

#### set_active_spatial_plugin_by_name

X.set_active_spatial_plugin_by_name(world_context_object, plugin_name) -> bool
Get list of available Audio Spatialization Plugins

Args:
    world_context_object (Object): 
    plugin_name (Name): 

Returns:
    bool:

#### set_base_sound_mix

X.set_base_sound_mix(world_context_object, sound_mix) -> None
Set the sound mix of the audio system for special EQing

Args:
    world_context_object (Object): 
    sound_mix (SoundMix):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_enable_world_rendering

X.set_enable_world_rendering(world_context_object, enable) -> None
Enabled rendering of the world

Args:
    world_context_object (Object): 
    enable (bool): Whether the world should be rendered or not

#### set_force_disable_splitscreen

X.set_force_disable_splitscreen(world_context_object, disable) -> None
Enables split screen

Args:
    world_context_object (Object): 
    disable (bool): Whether the viewport should split screen between local players or not

#### set_game_paused

X.set_game_paused(world_context_object, paused) -> bool
Sets the game's paused state

Args:
    world_context_object (Object): 
    paused (bool): Whether the game should be paused or not

Returns:
    bool: Whether the game was successfully paused/unpaused

#### set_global_listener_focus_parameters

X.set_global_listener_focus_parameters(world_context_object, focus_azimuth_scale=1.000000, non_focus_azimuth_scale=1.000000, focus_distance_scale=1.000000, non_focus_distance_scale=1.000000, focus_volume_scale=1.000000, non_focus_volume_scale=1.000000, focus_priority_scale=1.000000, non_focus_priority_scale=1.000000) -> None
Sets the global listener focus parameters, which will scale focus behavior of sounds based on their focus azimuth
settings in their attenuation settings.

* Fire and Forget.
* Not Replicated.

Args:
    world_context_object (Object): 
    focus_azimuth_scale (float): An angle scale value used to scale the azimuth angle that defines where sounds are in-focus.
    non_focus_azimuth_scale (float): 
    focus_distance_scale (float): A distance scale value to use for sounds which are in-focus. Values < 1.0 will reduce perceived distance to sounds, values > 1.0 will increase perceived distance to in-focus sounds.
    non_focus_distance_scale (float): A distance scale value to use for sounds which are out-of-focus. Values < 1.0 will reduce perceived distance to sounds, values > 1.0 will increase perceived distance to in-focus sounds.
    focus_volume_scale (float): 
    non_focus_volume_scale (float): 
    focus_priority_scale (float): A priority scale value (> 0.0) to use for sounds which are in-focus. Values < 1.0 will reduce the priority of in-focus sounds, values > 1.0 will increase the priority of in-focus sounds.
    non_focus_priority_scale (float): A priority scale value (> 0.0) to use for sounds which are out-of-focus. Values < 1.0 will reduce the priority of sounds out-of-focus sounds, values > 1.0 will increase the priority of out-of-focus sounds.

#### set_global_pitch_modulation

X.set_global_pitch_modulation(world_context_object, pitch_modulation, time_sec) -> None
Sets a global pitch modulation scalar that will apply to all non-UI sounds

* Fire and Forget.
* Not Replicated.

Args:
    world_context_object (Object): 
    pitch_modulation (float): A pitch modulation value to globally set.
    time_sec (float): A time value to linearly interpolate the global modulation pitch over from it's current value.

#### set_global_time_dilation

X.set_global_time_dilation(world_context_object, time_dilation) -> None
Sets the global time dilation.

Args:
    world_context_object (Object): 
    time_dilation (float): value to set the global time dilation to

#### set_max_audio_channels_scaled

X.set_max_audio_channels_scaled(world_context_object, max_channel_count_scale) -> None
Sets the max number of voices (also known as "channels") dynamically by percentage. E.g. if you want to temporarily
reduce voice count by 50%, use 0.50. Later, you can return to the original max voice count by using 1.0.

Args:
    world_context_object (Object): 
    max_channel_count_scale (float): The percentage of the original voice count to set the max number of voices to

#### set_player_controller_id

X.set_player_controller_id(player, controller_id) -> None
Sets what physical controller ID a player should be using. This only works for local player controllers.

Args:
    player (PlayerController): The player controller of the player to change the controller ID of
    controller_id (int32): The controller ID to assign to this player

#### set_player_platform_user_id

X.set_player_platform_user_id(player_controller, user_id) -> None
Sets what platform user id a player should be using. This only works for local player controllers.

Args:
    player_controller (PlayerController): 
    user_id (PlatformUserId):

#### set_sound_class_distance_scale

X.set_sound_class_distance_scale(world_context_object, sound_class, distance_attenuation_scale, time_sec=0.000000) -> None
Linearly interpolates the attenuation distance scale value from it's current attenuation distance override value
(1.0f it not overridden) to its new attenuation distance override, over the given amount of time

* Fire and Forget.
* Not Replicated.

Args:
    world_context_object (Object): 
    sound_class (SoundClass): Sound class to to use to set the attenuation distance scale on.
    distance_attenuation_scale (float): A scalar for the attenuation distance used for computing distance attenuation.
    time_sec (float): A time value to linearly interpolate from the current distance attenuation scale value to the new value.

#### set_sound_mix_class_override

X.set_sound_mix_class_override(world_context_object, sound_mix_modifier, sound_class, volume=1.000000, pitch=1.000000, fade_in_time=1.000000, apply_to_children=True) -> None
Overrides the sound class adjuster in the given sound mix. If the sound class does not exist in the input sound mix,
    the sound class adjuster will be added to the list of active sound mix modifiers.

Args:
    world_context_object (Object): 
    sound_mix_modifier (SoundMix): The sound mix to modify.
    sound_class (SoundClass): The sound class to override (or add) in the sound mix.
    volume (float): The volume scale to set the sound class adjuster to.
    pitch (float): The pitch scale to set the sound class adjuster to.
    fade_in_time (float): The interpolation time to use to go from the current sound class adjuster values to the new values.
    apply_to_children (bool): Whether or not to apply this override to the sound class' children or to just the specified sound class.

#### set_subtitles_enabled

X.set_subtitles_enabled(enabled) -> None
Will set subtitles to be enabled or disabled.

Args:
    enabled (bool): will enable subtitle drawing if true, disable if false.

#### set_time_dilation

deprecated: 'set_time_dilation' was renamed to 'set_global_time_dilation'.

#### set_viewport_mouse_capture_mode

X.set_viewport_mouse_capture_mode(world_context_object, mouse_capture_mode) -> None
Sets the current viewport mouse capture mode

Args:
    world_context_object (Object): 
    mouse_capture_mode (MouseCaptureMode):

#### set_world_origin_location

X.set_world_origin_location(world_context_object, new_location) -> None
Requests a new location for a world origin.

Args:
    world_context_object (Object): 
    new_location (IntVector):

#### spawn_decal_at_location

X.spawn_decal_at_location(world_context_object, decal_material, decal_size, location, rotation=[0.000000, -90.000000, 0.000000], life_span=0.000000) -> DecalComponent
Spawns a decal at the given location and rotation, fire and forget. Does not replicate.

Args:
    world_context_object (Object): 
    decal_material (MaterialInterface): decal's material
    decal_size (Vector): size of decal
    location (Vector): location to place the decal in world space
    rotation (Rotator): rotation to place the decal in world space
    life_span (float): destroy decal component after time runs out (0 = infinite)

Returns:
    DecalComponent:

#### spawn_decal_attached

X.spawn_decal_attached(decal_material, decal_size, attach_to_component, attach_point_name="None", location=[0.000000, 0.000000, 0.000000], rotation=[0.000000, 0.000000, 0.000000], location_type=AttachLocation.KEEP_RELATIVE_OFFSET, life_span=0.000000) -> DecalComponent
Spawns a decal attached to and following the specified component. Does not replicate.

Args:
    decal_material (MaterialInterface): decal's material
    decal_size (Vector): size of decal
    attach_to_component (SceneComponent): 
    attach_point_name (Name): Optional named point within the AttachComponent to spawn the emitter at
    location (Vector): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world position that will be translated to a relative offset
    rotation (Rotator): Depending on the value of LocationType this is either a relative offset from the attach component/point or an absolute world rotation that will be translated to a realative offset
    location_type (AttachLocation): Specifies whether Location is a relative offset or an absolute world position
    life_span (float): destroy decal component after time runs out (0 = infinite)

Returns:
    DecalComponent:

#### spawn_dialogue2d

X.spawn_dialogue2d(world_context_object, dialogue, context, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, auto_destroy=True) -> AudioComponent
Spawns a DialogueWave, a special type of Asset that requires Context data in order to resolve a specific SoundBase,
which is then passed on to the new Audio Component. Audio Components created using this function by default will not
have Spatialization applied. Sound instances will begin playing upon spawning this Audio Component.

* Not Replicated.

Args:
    world_context_object (Object): 
    dialogue (DialogueWave): dialogue to play
    context (DialogueContext): context the dialogue is to play in
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the dialogue to begin playback at
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping) or whether it can be reactivated

Returns:
    AudioComponent: An audio component to manipulate the spawned sound

#### spawn_dialogue_at_location

X.spawn_dialogue_at_location(world_context_object, dialogue, context, location, rotation=[0.000000, 0.000000, 0.000000], volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, auto_destroy=True) -> AudioComponent
Spawns a DialogueWave, a special type of Asset that requires Context data in order to resolve a specific SoundBase,
which is then passed on to the new Audio Component. This function allows users to create and play Audio Components at a
specific World Location and Rotation. Useful for spatialized and/or distance-attenuated dialogue.

Args:
    world_context_object (Object): 
    dialogue (DialogueWave): Dialogue to play
    context (DialogueContext): Context the dialogue is to play in
    location (Vector): World position to play dialogue at
    rotation (Rotator): World rotation to play dialogue at
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far into the dialogue to begin playback at
    attenuation_settings (SoundAttenuation): Override attenuation settings package to play sound with
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping) or whether it can be reactivated

Returns:
    AudioComponent: Audio Component to manipulate the playing dialogue with

#### spawn_dialogue_attached

X.spawn_dialogue_attached(dialogue, context, attach_to_component, attach_point_name="None", location=[0.000000, 0.000000, 0.000000], rotation=[0.000000, 0.000000, 0.000000], location_type=AttachLocation.KEEP_RELATIVE_OFFSET, stop_when_attached_to_destroyed=False, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, auto_destroy=True) -> AudioComponent
Spawns a DialogueWave, a special type of Asset that requires Context data in order to resolve a specific SoundBase,
    which is then passed on to the new Audio Component. This function allows users to create and play Audio Components
    attached to a specific Scene Component. Useful for spatialized and/or distance-attenuated dialogue that needs to
    follow another object in space.

Args:
    dialogue (DialogueWave): dialogue to play
    context (DialogueContext): context the dialogue is to play in
    attach_to_component (SceneComponent): 
    attach_point_name (Name): Optional named point within the AttachComponent to play the sound at
    location (Vector): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world position that will be translated to a relative offset
    rotation (Rotator): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world rotation that will be translated to a relative offset
    location_type (AttachLocation): Specifies whether Location is a relative offset or an absolute world position
    stop_when_attached_to_destroyed (bool): Specifies whether the sound should stop playing when the owner its attached to is destroyed.
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the dialogue to begin playback at
    attenuation_settings (SoundAttenuation): Override attenuation settings package to play sound with
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping) or whether it can be reactivated

Returns:
    AudioComponent: Audio Component to manipulate the playing dialogue with

#### spawn_emitter_at_location

X.spawn_emitter_at_location(world_context_object, emitter_template, location, rotation=[0.000000, 0.000000, 0.000000], scale=[1.000000, 1.000000, 1.000000], auto_destroy=True, pooling_method=PSCPoolMethod.NONE, auto_activate_system=True) -> ParticleSystemComponent
Plays the specified effect at the given location and rotation, fire and forget. The system will go away when the effect is complete. Does not replicate.

Args:
    world_context_object (Object): Object that we can obtain a world context from
    emitter_template (ParticleSystem): particle system to create
    location (Vector): location to place the effect in world space
    rotation (Rotator): rotation to place the effect in world space
    scale (Vector): scale to create the effect at
    auto_destroy (bool): Whether the component will automatically be destroyed when the particle system completes playing or whether it can be reactivated
    pooling_method (PSCPoolMethod): Method used for pooling this component. Defaults to none.
    auto_activate_system (bool): 

Returns:
    ParticleSystemComponent:

#### spawn_emitter_attached

X.spawn_emitter_attached(emitter_template, attach_to_component, attach_point_name="None", location=[0.000000, 0.000000, 0.000000], rotation=[0.000000, 0.000000, 0.000000], scale=[1.000000, 1.000000, 1.000000], location_type=AttachLocation.KEEP_RELATIVE_OFFSET, auto_destroy=True, pooling_method=PSCPoolMethod.NONE, auto_activate=True) -> ParticleSystemComponent
Plays the specified effect attached to and following the specified component. The system will go away when the effect is complete. Does not replicate.

Args:
    emitter_template (ParticleSystem): particle system to create
    attach_to_component (SceneComponent): 
    attach_point_name (Name): Optional named point within the AttachComponent to spawn the emitter at
    location (Vector): Depending on the value of LocationType this is either a relative offset from the attach component/point or an absolute world location that will be translated to a relative offset (if LocationType is KeepWorldPosition).
    rotation (Rotator): Depending on the value of LocationType this is either a relative offset from the attach component/point or an absolute world rotation that will be translated to a relative offset (if LocationType is KeepWorldPosition).
    scale (Vector): Depending on the value of LocationType this is either a relative scale from the attach component or an absolute world scale that will be translated to a relative scale (if LocationType is KeepWorldPosition).
    location_type (AttachLocation): Specifies whether Location is a relative offset or an absolute world position
    auto_destroy (bool): Whether the component will automatically be destroyed when the particle system completes playing or whether it can be reactivated
    pooling_method (PSCPoolMethod): Method used for pooling this component. Defaults to none.
    auto_activate (bool): Whether the component will be automatically activated on creation.

Returns:
    ParticleSystemComponent:

#### spawn_force_feedback_at_location

X.spawn_force_feedback_at_location(world_context_object, force_feedback_effect, location, rotation=[0.000000, 0.000000, 0.000000], looping=False, intensity_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, auto_destroy=True) -> ForceFeedbackComponent
Plays a force feedback effect at the given location. This is a fire and forget effect and does not travel with any actor. Replication is also not handled at this point.

Args:
    world_context_object (Object): 
    force_feedback_effect (ForceFeedbackEffect): effect to play
    location (Vector): World position to center the effect at
    rotation (Rotator): World rotation to center the effect at
    looping (bool): 
    intensity_multiplier (float): Intensity multiplier
    start_time (float): How far in to the feedback effect to begin playback at
    attenuation_settings (ForceFeedbackAttenuation): Override attenuation settings package to play effect with
    auto_destroy (bool): Whether the returned force feedback component will be automatically cleaned up when the feedback pattern finishes (by completing or stopping) or whether it can be reactivated

Returns:
    ForceFeedbackComponent: Force Feedback Component to manipulate the playing feedback effect with

#### spawn_force_feedback_attached

X.spawn_force_feedback_attached(force_feedback_effect, attach_to_component, attach_point_name="None", location=[0.000000, 0.000000, 0.000000], rotation=[0.000000, 0.000000, 0.000000], location_type=AttachLocation.KEEP_RELATIVE_OFFSET, stop_when_attached_to_destroyed=False, looping=False, intensity_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, auto_destroy=True) -> ForceFeedbackComponent
Plays a force feedback effect attached to and following the specified component. This is a fire and forget effect. Replication is also not handled at this point.

Args:
    force_feedback_effect (ForceFeedbackEffect): effect to play
    attach_to_component (SceneComponent): 
    attach_point_name (Name): Optional named point within the AttachComponent to attach to
    location (Vector): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world position that will be translated to a relative offset
    rotation (Rotator): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world rotation that will be translated to a relative offset
    location_type (AttachLocation): Specifies whether Location is a relative offset or an absolute world position
    stop_when_attached_to_destroyed (bool): Specifies whether the feedback effect should stop playing when the owner of the attach to component is destroyed.
    looping (bool): 
    intensity_multiplier (float): Intensity multiplier
    start_time (float): How far in to the feedback effect to begin playback at
    attenuation_settings (ForceFeedbackAttenuation): Override attenuation settings package to play effect with
    auto_destroy (bool): Whether the returned force feedback component will be automatically cleaned up when the feedback patern finishes (by completing or stopping) or whether it can be reactivated

Returns:
    ForceFeedbackComponent: Force Feedback Component to manipulate the playing feedback effect with

#### spawn_sound2d

X.spawn_sound2d(world_context_object, sound, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, concurrency_settings=None, persist_across_level_transition=False, auto_destroy=True) -> AudioComponent
This function allows users to create Audio Components with settings specifically for non-spatialized,
non-distance-attenuated sounds. Audio Components created using this function by default will not have
Spatialization applied. Sound instances will begin playing upon spawning this Audio Component.

* Not Replicated.

Args:
    world_context_object (Object): 
    sound (SoundBase): Sound to play.
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the sound to begin playback at
    concurrency_settings (SoundConcurrency): Override concurrency settings package to play sound with
    persist_across_level_transition (bool): 
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping) or whether it can be reactivated

Returns:
    AudioComponent: An audio component to manipulate the spawned sound

#### spawn_sound_at_location

X.spawn_sound_at_location(world_context_object, sound, location, rotation=[0.000000, 0.000000, 0.000000], volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, concurrency_settings=None, auto_destroy=True) -> AudioComponent
Spawns a sound at the given location. This does not travel with any actor. Replication is also not handled at this point.

Args:
    world_context_object (Object): 
    sound (SoundBase): sound to play
    location (Vector): World position to play sound at
    rotation (Rotator): World rotation to play sound at
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the sound to begin playback at
    attenuation_settings (SoundAttenuation): Override attenuation settings package to play sound with
    concurrency_settings (SoundConcurrency): Override concurrency settings package to play sound with
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping) or whether it can be reactivated

Returns:
    AudioComponent: An audio component to manipulate the spawned sound

#### spawn_sound_attached

X.spawn_sound_attached(sound, attach_to_component, attach_point_name="None", location=[0.000000, 0.000000, 0.000000], rotation=[0.000000, 0.000000, 0.000000], location_type=AttachLocation.KEEP_RELATIVE_OFFSET, stop_when_attached_to_destroyed=False, volume_multiplier=1.000000, pitch_multiplier=1.000000, start_time=0.000000, attenuation_settings=None, concurrency_settings=None, auto_destroy=True) -> AudioComponent
This function allows users to create and play Audio Components attached to a specific Scene Component.
Useful for spatialized and/or distance-attenuated sounds that need to follow another object in space.

Args:
    sound (SoundBase): sound to play
    attach_to_component (SceneComponent): 
    attach_point_name (Name): Optional named point within the AttachComponent to play the sound at
    location (Vector): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world position that will be translated to a relative offset
    rotation (Rotator): Depending on the value of Location Type this is either a relative offset from the attach component/point or an absolute world rotation that will be translated to a relative offset
    location_type (AttachLocation): Specifies whether Location is a relative offset or an absolute world position
    stop_when_attached_to_destroyed (bool): Specifies whether the sound should stop playing when the owner of the attach to component is destroyed.
    volume_multiplier (float): A linear scalar multiplied with the volume, in order to make the sound louder or softer.
    pitch_multiplier (float): A linear scalar multiplied with the pitch.
    start_time (float): How far in to the sound to begin playback at
    attenuation_settings (SoundAttenuation): Override attenuation settings package to play sound with
    concurrency_settings (SoundConcurrency): Override concurrency settings package to play sound with
    auto_destroy (bool): Whether the returned audio component will be automatically cleaned up when the sound finishes (by completing or stopping) or whether it can be reactivated

Returns:
    AudioComponent: An audio component to manipulate the spawned sound

#### suggest_projectile_velocity_custom_arc

X.suggest_projectile_velocity_custom_arc(world_context_object, start_pos, end_pos, override_gravity_z=0.000000, arc_param=0.500000) -> Vector or None
Returns the launch velocity needed for a projectile at rest at StartPos to land on EndPos.
Assumes a medium arc (e.g. 45 deg on level ground). Projectile velocity is variable and unconstrained.
Does no tracing.

Args:
    world_context_object (Object): 
    start_pos (Vector): Start position of the simulation
    end_pos (Vector): Desired end location for the simulation
    override_gravity_z (float): Optional override of WorldGravityZ
    arc_param (float): Change height of arc between 0.0-1.0 where 0.5 is the default medium arc, 0 is up, and 1 is directly toward EndPos.

Returns:
    Vector or None: 

    out_launch_velocity (Vector): Returns the launch velocity required to reach the EndPos

#### suggest_projectile_velocity_moving_target

X.suggest_projectile_velocity_moving_target(world_context_object, projectile_start_location, target_actor, target_location_offset=[0.000000, 0.000000, 0.000000], gravity_z_override=0.000000, time_to_target=1.000000, draw_debug_type=DrawDebugTrace.NONE, draw_debug_time=3.000000, draw_debug_color=[1.000000, 0.000000, 0.000000, 1.000000]) -> Vector or None
Returns a launch velocity need for a projectile to hit the TargetActor in TimeToTarget seconds based on the TargetActor's current velocity.
This assumes the projectile is only accelerated by gravity (i.e. no outside forces), and that the TargetActor is moving at a constant velocity.

Args:
    world_context_object (Object): 
    projectile_start_location (Vector): Location the projectile is launched from
    target_actor (Actor): Actor that the projectile should hit in TimeToTarget seconds
    target_location_offset (Vector): Offset to apply to the location the projectile is aiming for
    gravity_z_override (double): Optional override of WorldGravityZ
    time_to_target (double): Time (in seconds) between the projectile being launched and the projectile hitting the TargetActor - clamped to be at least 0.1
    draw_debug_type (DrawDebugTrace): 
    draw_debug_time (float): 
    draw_debug_color (LinearColor): 

Returns:
    Vector or None: 

    out_launch_velocity (Vector): The launch velocity returned from this calculation

#### un_retain_all_sounds_in_sound_class

X.un_retain_all_sounds_in_sound_class(sound_class) -> None
Iterate through all sound waves and releases handles to retained chunks. (If the chunk is not being played it will be up for eviction)

Args:
    sound_class (SoundClass):

#### unload_stream_level

X.unload_stream_level(world_context_object, level_name, latent_info, should_block_on_unload) -> None
Unload a streamed in level (by Name)

Args:
    world_context_object (Object): 
    level_name (Name): 
    latent_info (LatentActionInfo): 
    should_block_on_unload (bool):

#### unload_stream_level_by_soft_object_ptr

X.unload_stream_level_by_soft_object_ptr(world_context_object, level, latent_info, should_block_on_unload) -> None
Unload a streamed in level (by Object Reference)

Args:
    world_context_object (Object): 
    level (World): 
    latent_info (LatentActionInfo): 
    should_block_on_unload (bool):


---

## GameplayTagLibrary

Blueprint Gameplay Tag Library

**C++ Source:**

- **Module**: GameplayTags
- **File**: BlueprintGameplayTagLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_gameplay_tag

X.add_gameplay_tag(tag_container, tag) -> GameplayTagContainer
Adds a single tag to the passed in tag container

Args:
    tag_container (GameplayTagContainer): 
    tag (GameplayTag): The tag to add to the container

Returns:
    GameplayTagContainer: 

    tag_container (GameplayTagContainer):

#### add_gameplay_tag_to_container

deprecated: 'add_gameplay_tag_to_container' was renamed to 'add_gameplay_tag'.

#### append_gameplay_tag_containers

X.append_gameplay_tag_containers(out_tag_container, tag_container) -> GameplayTagContainer
Appends all tags in the InTagContainer to InOutTagContainer

Args:
    out_tag_container (GameplayTagContainer): The container that will be appended too.
    tag_container (GameplayTagContainer): The container to append.

Returns:
    GameplayTagContainer: 

    out_tag_container (GameplayTagContainer): The container that will be appended too.

#### break_gameplay_tag_container

X.break_gameplay_tag_container(gameplay_tag_container) -> Array[GameplayTag]
Breaks tag container into explicit array of tags

Args:
    gameplay_tag_container (GameplayTagContainer): 

Returns:
    Array[GameplayTag]: 

    gameplay_tags (Array[GameplayTag]):

#### do_gameplay_tags_match

deprecated: 'do_gameplay_tags_match' was renamed to 'matches_tag'.

#### does_container_have_tag

deprecated: 'does_container_have_tag' was renamed to 'has_tag'.

#### does_container_match_all_tags_in_container

deprecated: 'does_container_match_all_tags_in_container' was renamed to 'has_all_tags'.

#### does_container_match_any_tags_in_container

deprecated: 'does_container_match_any_tags_in_container' was renamed to 'has_any_tags'.

#### does_container_match_tag_query

X.does_container_match_tag_query(tag_container, tag_query) -> bool
Check if the specified tag container matches the given Tag Query

Args:
    tag_container (GameplayTagContainer): Container to check if it matches all of the tags in the other container
    tag_query (GameplayTagQuery): Query to match against

Returns:
    bool: True if the container matches the query, false otherwise.

#### equal_equal_gameplay_tag

X.equal_equal_gameplay_tag(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (GameplayTag): 
    b (GameplayTag): 

Returns:
    bool:

#### equal_equal_gameplay_tag_container

X.equal_equal_gameplay_tag_container(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (GameplayTagContainer): 
    b (GameplayTagContainer): 

Returns:
    bool:

#### get_all_actors_of_class_matching_tag_query

X.get_all_actors_of_class_matching_tag_query(world_context_object, actor_class, gameplay_tag_query) -> Array[Actor]
Get an array of all actors of a specific class (or subclass of that class) which match the specified gameplay tag query.

Args:
    world_context_object (Object): 
    actor_class (type(Class)): Class of actors to fetch
    gameplay_tag_query (GameplayTagQuery): Query to match against

Returns:
    Array[Actor]: 

    out_actors (Array[Actor]):

#### get_debug_string_from_gameplay_tag

X.get_debug_string_from_gameplay_tag(gameplay_tag) -> str
Returns an FString representation of a gameplay tag for debugging purposes.

Args:
    gameplay_tag (GameplayTag): The tag to get the debug string from.

Returns:
    str:

#### get_debug_string_from_gameplay_tag_container

X.get_debug_string_from_gameplay_tag_container(tag_container) -> str
Returns an FString listing all of the gameplay tags in the tag container for debugging purposes.

Args:
    tag_container (GameplayTagContainer): The tag container to get the debug string from.

Returns:
    str:

#### get_num_gameplay_tags_in_container

X.get_num_gameplay_tags_in_container(tag_container) -> int32
Get the number of gameplay tags in the specified container

Args:
    tag_container (GameplayTagContainer): Tag container to get the number of tags from

Returns:
    int32: The number of tags in the specified container

#### get_tag_name

X.get_tag_name(gameplay_tag) -> Name
Returns FName of this tag

Args:
    gameplay_tag (GameplayTag): 

Returns:
    Name:

#### has_all_tags

X.has_all_tags(tag_container, other_container, exact_match) -> bool
Check if the specified tag container has ALL of the tags in the other container

Args:
    tag_container (GameplayTagContainer): Container to check if it matches all of the tags in the other container
    other_container (GameplayTagContainer): Container to check against. If this is empty, the check will succeed
    exact_match (bool): If true, the tag has to be exactly present, if false then TagContainer will include it's parent tags while matching

Returns:
    bool: True if the container has ALL of the tags in the other container

#### has_any_tags

X.has_any_tags(tag_container, other_container, exact_match) -> bool
Check if the specified tag container has ANY of the tags in the other container

Args:
    tag_container (GameplayTagContainer): Container to check if it matches any of the tags in the other container
    other_container (GameplayTagContainer): Container to check against.
    exact_match (bool): If true, the tag has to be exactly present, if false then TagContainer will include it's parent tags while matching

Returns:
    bool: True if the container has ANY of the tags in the other container

#### has_tag

X.has_tag(tag_container, tag, exact_match) -> bool
Check if the tag container has the specified tag

Args:
    tag_container (GameplayTagContainer): Container to check for the tag
    tag (GameplayTag): Tag to check for in the container
    exact_match (bool): If true, the tag has to be exactly present, if false then TagContainer will include it's parent tags while matching

Returns:
    bool: True if the container has the specified tag, false if it does not

#### is_gameplay_tag_valid

X.is_gameplay_tag_valid(gameplay_tag) -> bool
Returns true if the passed in gameplay tag is non-null

Args:
    gameplay_tag (GameplayTag): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_tag_query_empty

X.is_tag_query_empty(tag_query) -> bool
Check if the specified tag query is empty

Args:
    tag_query (GameplayTagQuery): Query to check

Returns:
    bool: True if the query is empty, false otherwise.

#### make_gameplay_tag_container_from_array

X.make_gameplay_tag_container_from_array(gameplay_tags) -> GameplayTagContainer
Creates a FGameplayTagContainer from the array of passed in tags

Args:
    gameplay_tags (Array[GameplayTag]): 

Returns:
    GameplayTagContainer:

#### make_gameplay_tag_container_from_tag

X.make_gameplay_tag_container_from_tag(single_tag) -> GameplayTagContainer
Creates a FGameplayTagContainer containing a single tag

Args:
    single_tag (GameplayTag): 

Returns:
    GameplayTagContainer:

#### make_gameplay_tag_query

X.make_gameplay_tag_query(tag_query) -> GameplayTagQuery
Creates a literal FGameplayTagQuery

Args:
    tag_query (GameplayTagQuery): value to set the FGameplayTagQuery to

Returns:
    GameplayTagQuery: The literal FGameplayTagQuery

#### make_gameplay_tag_query_match_all_tags

X.make_gameplay_tag_query_match_all_tags(tags) -> GameplayTagQuery
Creates a literal FGameplayTagQuery with a prepopulated AllTagsMatch expression

Args:
    tags (GameplayTagContainer): value to set the FGameplayTagQuery expression

Returns:
    GameplayTagQuery: The literal FGameplayTagQuery

#### make_gameplay_tag_query_match_any_tags

X.make_gameplay_tag_query_match_any_tags(tags) -> GameplayTagQuery
Creates a literal FGameplayTagQuery with a prepopulated AnyTagsMatch expression

Args:
    tags (GameplayTagContainer): value to set the FGameplayTagQuery expression

Returns:
    GameplayTagQuery: The literal FGameplayTagQuery

#### make_gameplay_tag_query_match_no_tags

X.make_gameplay_tag_query_match_no_tags(tags) -> GameplayTagQuery
Creates a literal FGameplayTagQuery with a prepopulated NoTagsMatch expression

Args:
    tags (GameplayTagContainer): value to set the FGameplayTagQuery expression

Returns:
    GameplayTagQuery: The literal FGameplayTagQuery

#### make_literal_gameplay_tag

X.make_literal_gameplay_tag(value) -> GameplayTag
Creates a literal FGameplayTag

Args:
    value (GameplayTag): 

Returns:
    GameplayTag:

#### make_literal_gameplay_tag_container

X.make_literal_gameplay_tag_container(value) -> GameplayTagContainer
Creates a literal FGameplayTagContainer

Args:
    value (GameplayTagContainer): 

Returns:
    GameplayTagContainer:

#### matches_any_tags

X.matches_any_tags(tag_one, other_container, exact_match) -> bool
Determine if TagOne matches against any tag in OtherContainer

Args:
    tag_one (GameplayTag): Tag to check for match
    other_container (GameplayTagContainer): Container to check against.
    exact_match (bool): If true, the tag has to be exactly present, if false then TagOne will include it's parent tags while matching

Returns:
    bool: True if TagOne matches any tags explicitly present in OtherContainer

#### matches_tag

X.matches_tag(tag_one, tag_two, exact_match) -> bool
Determine if TagOne matches against TagTwo

Args:
    tag_one (GameplayTag): Tag to check for match
    tag_two (GameplayTag): Tag to check match against
    exact_match (bool): If true, the tag has to be exactly present, if false then TagOne will include it's parent tags while matching

Returns:
    bool: True if TagOne matches TagTwo

#### not_equal_gameplay_tag

X.not_equal_gameplay_tag(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (GameplayTag): 
    b (GameplayTag): 

Returns:
    bool:

#### not_equal_gameplay_tag_container

X.not_equal_gameplay_tag_container(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (GameplayTagContainer): 
    b (GameplayTagContainer): 

Returns:
    bool:

#### remove_gameplay_tag

X.remove_gameplay_tag(tag_container, tag) -> GameplayTagContainer or None
Remove a single tag from the passed in tag container, returns true if found

Args:
    tag_container (GameplayTagContainer): 
    tag (GameplayTag): The tag to add to the container

Returns:
    GameplayTagContainer or None: 

    tag_container (GameplayTagContainer):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## GuidLibrary

Kismet Guid Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetGuidLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_guid_to_string

X.conv_guid_to_string(guid) -> str
Converts a GUID value to a string, in the form 'A-B-C-D'

Args:
    guid (Guid): 

Returns:
    str:

#### equal_equal_guid_guid

X.equal_equal_guid_guid(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (Guid): 
    b (Guid): 

Returns:
    bool:

#### invalidate_guid

X.invalidate_guid(guid) -> Guid
Invalidates the given GUID

Args:
    guid (Guid): 

Returns:
    Guid: 

    guid (Guid):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_valid_guid

X.is_valid_guid(guid) -> bool
Checks whether the given GUID is valid

Args:
    guid (Guid): 

Returns:
    bool:

#### new_guid

X.new_guid() -> Guid
Returns a new unique GUID

Returns:
    Guid:

#### not_equal_guid_guid

X.not_equal_guid_guid(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (Guid): 
    b (Guid): 

Returns:
    bool:

#### parse_string_to_guid

X.parse_string_to_guid(guid_string) -> (out_guid=Guid, success=bool)
Converts a String of format EGuidFormats to a Guid. Returns Guid OutGuid, Returns bool Success

Args:
    guid_string (str): 

Returns:
    tuple: 

    out_guid (Guid): 

    success (bool):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ImportanceSamplingLibrary

Importance Sampling Library

**C++ Source:**

- **Module**: Engine
- **File**: ImportanceSamplingLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### importance_sample

X.importance_sample(texture, rand, samples, intensity) -> (sample_position=Vector2D, sample_color=LinearColor, sample_intensity=float, sample_size=float)
Distribute sample points proportional to Texture2D luminance.
outparam: SamplePosition - Importance sampled 2D output texture coordinate (0-1)
outparam: SampleColor - Representative color near Position from MIP level for SampleSize
outparam: SampleIntensity - Intensity of individual points, scaled by probability and number of samples
outparam: SampleSize - Local density of points near Position (scaled for 1x1 texture space)

Args:
    texture (ImportanceTexture): 
    rand (Vector2D): Random 2D point with components evenly distributed between 0 and 1
    samples (int32): Total number of samples that will be used
    intensity (float): Total intensity for light

Returns:
    tuple: 

    sample_position (Vector2D): 

    sample_color (LinearColor): 

    sample_intensity (float): 

    sample_size (float):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### next_sobol_cell2d

X.next_sobol_cell2d(index, num_cells=1, previous_value=[0.000000, 0.000000]) -> Vector2D


Args:
    index (int32): Which sequential point
    num_cells (int32): Size of cell grid, 1 to 32768. Rounded up to the next power of two
    previous_value (Vector2D): The Sobol value for Index-1

Returns:
    Vector2D: Sobol-distributed random 2D position in the same grid cell

#### next_sobol_cell3d

X.next_sobol_cell3d(index, num_cells=1, previous_value=[0.000000, 0.000000, 0.000000]) -> Vector


Args:
    index (int32): Which sequential point
    num_cells (int32): Size of cell grid, 1 to 1024. Rounded up to the next power of two
    previous_value (Vector): The Sobol value for Index-1

Returns:
    Vector: Sobol-distributed random 3D position in the same grid cell

#### next_sobol_float

X.next_sobol_float(index, dimension, previous_value) -> float


Args:
    index (int32): Which sequential point
    dimension (int32): Which Sobol dimension (0 to 15)
    previous_value (float): The Sobol value for Index-1

Returns:
    float: Sobol-distributed random number between 0 and 1

#### random_sobol_cell2d

X.random_sobol_cell2d(index, num_cells=1, cell=[0.000000, 0.000000], seed=[0.000000, 0.000000]) -> Vector2D


Args:
    index (int32): Which sequential point in the cell (starting at 0)
    num_cells (int32): Size of cell grid, 1 to 32768. Rounded up to the next power of two
    cell (Vector2D): Give a point from this integer grid cell
    seed (Vector2D): Random 2D seed (components in the range 0-1) to randomize across multiple sequences

Returns:
    Vector2D: Sobol-distributed random 2D position in the given grid cell

#### random_sobol_cell3d

X.random_sobol_cell3d(index, num_cells=1, cell=[0.000000, 0.000000, 0.000000], seed=[0.000000, 0.000000, 0.000000]) -> Vector


Args:
    index (int32): Which sequential point in the cell (starting at 0)
    num_cells (int32): Size of cell grid, 1 to 1024. Rounded up to the next power of two
    cell (Vector): Give a point from this integer grid cell
    seed (Vector): Random 3D seed (components in the range 0-1) to randomize across multiple sequences

Returns:
    Vector: Sobol-distributed random 3D vector in the given grid cell

#### random_sobol_float

X.random_sobol_float(index, dimension, seed) -> float


Args:
    index (int32): Which sequential point
    dimension (int32): Which Sobol dimension (0 to 15)
    seed (float): Random seed (in the range 0-1) to randomize across multiple sequences

Returns:
    float: Sobol-distributed random number between 0 and 1

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## InputDeviceLibrary

A static BP library that exposes Input Device data to blueprints
see: IPlatformInputDeviceMapper
note: Keep any function comments up to date with those in GenericPlatformInputDeviceMapper.h!

**C++ Source:**

- **Module**: Engine
- **File**: InputDeviceLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### equal_equal_input_device_id

X.equal_equal_input_device_id(a, b) -> bool
Returns true if InputDeviceId A is equal to InputDeviceId B (A == B)

Args:
    a (InputDeviceId): 
    b (InputDeviceId): 

Returns:
    bool:

#### equal_equal_platform_user_id

X.equal_equal_platform_user_id(a, b) -> bool
Returns true if PlatformUserId A is equal to PlatformUserId B (A == B)

Args:
    a (PlatformUserId): 
    b (PlatformUserId): 

Returns:
    bool:

#### get_all_active_users

X.get_all_active_users() -> (int32, out_users=Array[PlatformUserId])
Get all currently active platform ids, anyone who has a mapped input device

Returns:
    Array[PlatformUserId]: The number of active platform users

    out_users (Array[PlatformUserId]): Array that will be populated with the platform users.

#### get_all_connected_input_devices

X.get_all_connected_input_devices() -> (int32, out_input_devices=Array[InputDeviceId])
Gather all currently connected input devices

Returns:
    Array[InputDeviceId]: The number of connected input devices

    out_input_devices (Array[InputDeviceId]): Array of input devices to populate

#### get_all_input_devices

X.get_all_input_devices() -> (int32, out_input_devices=Array[InputDeviceId])
Get all mapped input devices on this platform regardless of their connection state.

Returns:
    Array[InputDeviceId]: The number of connected input devices

    out_input_devices (Array[InputDeviceId]): Array of input devices to populate

#### get_all_input_devices_for_user

X.get_all_input_devices_for_user(user_id) -> (int32, out_input_devices=Array[InputDeviceId])
Populates the OutInputDevices array with any InputDeviceID's that are mapped to the given platform user

Args:
    user_id (PlatformUserId): The Platform User to gather the input devices of.

Returns:
    Array[InputDeviceId]: The number of mapped devices, INDEX_NONE if the user was not found.

    out_input_devices (Array[InputDeviceId]): Array of input device ID's that will be populated with the mapped devices.

#### get_default_input_device

X.get_default_input_device() -> InputDeviceId
Returns the default device id used for things like keyboard/mouse input

Returns:
    InputDeviceId:

#### get_input_device_connection_state

X.get_input_device_connection_state(device_id) -> InputDeviceConnectionState
Gets the connection state of the given input device.

Args:
    device_id (InputDeviceId): The device to get the connection state of

Returns:
    InputDeviceConnectionState: The connection state of the given device. EInputDeviceConnectionState::Unknown if the device is not mapped

#### get_player_controller_from_input_device

X.get_player_controller_from_input_device(device_id) -> PlayerController
Get the player controller who owns the given input device id

Args:
    device_id (InputDeviceId): 

Returns:
    PlayerController:

#### get_player_controller_from_platform_user

X.get_player_controller_from_platform_user(user_id) -> PlayerController
Get the player controller who has the given Platform User ID.

Args:
    user_id (PlatformUserId): 

Returns:
    PlayerController:

#### get_primary_input_device_for_user

X.get_primary_input_device_for_user(user_id) -> InputDeviceId
Returns the primary input device used by a specific player, or INPUTDEVICEID_NONE if invalid

Args:
    user_id (PlatformUserId): 

Returns:
    InputDeviceId:

#### get_primary_platform_user

X.get_primary_platform_user() -> PlatformUserId
Returns the 'Primary' Platform user for this platform.
This typically has an internal ID of '0' and is used as the default platform user to
map devices such as the keyboard and mouse that don't get assigned unique ID's from their
owning platform code.

Returns:
    PlatformUserId:

#### get_user_for_input_device

X.get_user_for_input_device(device_id) -> PlatformUserId
Returns the platform user attached to this input device, or PLATFORMUSERID_NONE if invalid

Args:
    device_id (InputDeviceId): 

Returns:
    PlatformUserId:

#### get_user_for_unpaired_input_devices

X.get_user_for_unpaired_input_devices() -> PlatformUserId
Returns the platform user id that is being used for unmapped input devices.
Will be PLATFORMUSERID_NONE if platform does not support this (this is the default behavior)

Returns:
    PlatformUserId:

#### is_device_property_handle_valid

X.is_device_property_handle_valid(handle) -> bool
Returns true if the given handle is valid

Args:
    handle (InputDevicePropertyHandle): 

Returns:
    bool:

#### is_input_device_mapped_to_unpaired_user

X.is_input_device_mapped_to_unpaired_user(input_device) -> bool
Returns true if the given input device is mapped to the unpaired platform user id.

Args:
    input_device (InputDeviceId): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_unpaired_user_id

X.is_unpaired_user_id(platform_id) -> bool
Returns true if the given Platform User Id is the user for unpaired input devices on this platform.

Args:
    platform_id (PlatformUserId): 

Returns:
    bool:

#### is_valid_input_device

X.is_valid_input_device(device_id) -> bool
Check if the given input device is valid

Args:
    device_id (InputDeviceId): 

Returns:
    bool: True if the given input device is valid (it has been assigned an ID by the PlatformInputDeviceMapper)

#### is_valid_platform_id

X.is_valid_platform_id(user_id) -> bool
Check if the given platform ID is valid

Args:
    user_id (PlatformUserId): 

Returns:
    bool: True if the platform ID is valid (it has been assigned by the PlatformInputDeviceMapper)

#### not_equal_input_device_id

X.not_equal_input_device_id(a, b) -> bool
Returns true if InputDeviceId A is not equal to InputDeviceId B (A != B)

Args:
    a (InputDeviceId): 
    b (InputDeviceId): 

Returns:
    bool:

#### not_equal_platform_user_id

X.not_equal_platform_user_id(a, b) -> bool
Returns true if PlatformUserId A is not equal to PlatformUserId B (A != B)

Args:
    a (PlatformUserId): 
    b (PlatformUserId): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## InputDeviceSubsystem

The input device subsystem provides an interface to allow users to set Input Device Properties
on any Platform User.

**C++ Source:**

- **Module**: Engine
- **File**: InputDeviceSubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``on_input_hardware_device_changed`` (HardwareInputDeviceChanged):  [Read-Write] A delegate that is fired when a platform user changes what Hardware Input device they are using

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### activate_device_property_of_class

x.activate_device_property_of_class(property_class, params) -> InputDevicePropertyHandle
Spawn a new instance of the given device property class and activate it.

Args:
    property_class (type(Class)): 
    params (ActivateDevicePropertyParams): 

Returns:
    InputDevicePropertyHandle:

#### get_active_device_property

x.get_active_device_property(handle) -> InputDeviceProperty
Returns a pointer to the active input device property with the given handle. Returns null if the property doesn't exist

Args:
    handle (InputDevicePropertyHandle): 

Returns:
    InputDeviceProperty:

#### get_input_device_hardware_identifier

x.get_input_device_hardware_identifier(input_device) -> HardwareDeviceIdentifier
Get Input Device Hardware Identifier

Args:
    input_device (InputDeviceId): 

Returns:
    HardwareDeviceIdentifier:

#### get_most_recently_used_hardware_device

x.get_most_recently_used_hardware_device(user_id) -> HardwareDeviceIdentifier
Gets the most recently used hardware input device for the given platform user

Args:
    user_id (PlatformUserId): 

Returns:
    HardwareDeviceIdentifier:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_property_active

x.is_property_active(handle) -> bool
Returns true if the property associated with the given handle is currently active, and it is not pending removal

Args:
    handle (InputDevicePropertyHandle): 

Returns:
    bool:

#### on_input_hardware_device_changed

(HardwareInputDeviceChanged):  [Read-Write] A delegate that is fired when a platform user changes what Hardware Input device they are using

#### remove_all_device_properties

x.remove_all_device_properties() -> None
Removes all the current Input Device Properties that are active, regardless of the Platform User

#### remove_device_property_by_handle

x.remove_device_property_by_handle(handle_to_remove) -> None
Remove a single device property based on it's handle

Args:
    handle_to_remove (InputDevicePropertyHandle):

#### remove_device_property_handles

x.remove_device_property_handles(handles_to_remove) -> None
Remove a set of device properties based on their handles.

Args:
    handles_to_remove (Set[InputDevicePropertyHandle]): The set of device property handles to remove

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## InputLibrary

Kismet Input Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetInputLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### calibrate_tilt

X.calibrate_tilt() -> None
Calibrate the tilt for the input device

#### equal_equal_input_chord_input_chord

X.equal_equal_input_chord_input_chord(a, b) -> bool
Test if the input chords are equal (A == B)

Args:
    a (InputChord): The chord to compare against
    b (InputChord): The chord to compare Returns true if the chords are equal, false otherwise

Returns:
    bool:

#### equal_equal_key_key

X.equal_equal_key_key(a, b) -> bool
Test if the input key are equal (A == B)

Args:
    a (Key): The key to compare against
    b (Key): The key to compare Returns true if the key are equal, false otherwise

Returns:
    bool:

#### get_analog_value

X.get_analog_value(input) -> float
Get Analog Value

Args:
    input (AnalogInputEvent): 

Returns:
    float:

#### get_key

X.get_key(input) -> Key
Returns the key for this event.

Args:
    input (KeyEvent): 

Returns:
    Key: Key name

#### get_modifier_keys_state

X.get_modifier_keys_state() -> SlateModifierKeysState
Returns a snapshot of the cached modifier-keys state for the application.

Returns:
    SlateModifierKeysState:

#### get_user_index

X.get_user_index(input) -> int32
Get User Index

Args:
    input (KeyEvent): 

Returns:
    int32:

#### input_chord_get_display_name

X.input_chord_get_display_name(key) -> Text


Args:
    key (InputChord): 

Returns:
    Text: The display name of the input chord

#### input_event_is_alt_down

X.input_event_is_alt_down(input) -> bool
Returns true if either alt key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_command_down

X.input_event_is_command_down(input) -> bool
Returns true if either command key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_control_down

X.input_event_is_control_down(input) -> bool
Returns true if either control key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_left_alt_down

X.input_event_is_left_alt_down(input) -> bool
Returns true if left alt key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_left_command_down

X.input_event_is_left_command_down(input) -> bool
Returns true if left command key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_left_control_down

X.input_event_is_left_control_down(input) -> bool
Returns true if left control key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_left_shift_down

X.input_event_is_left_shift_down(input) -> bool
Returns true if left shift key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_repeat

X.input_event_is_repeat(input) -> bool
Returns whether or not this character is an auto-repeated keystroke

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_right_alt_down

X.input_event_is_right_alt_down(input) -> bool
Returns true if right alt key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_right_command_down

X.input_event_is_right_command_down(input) -> bool
Returns true if right command key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_right_control_down

X.input_event_is_right_control_down(input) -> bool
Returns true if left control key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_right_shift_down

X.input_event_is_right_shift_down(input) -> bool
Returns true if right shift key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### input_event_is_shift_down

X.input_event_is_shift_down(input) -> bool
Returns true if either shift key was down when this event occurred

Args:
    input (InputEvent): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### key_get_display_name

X.key_get_display_name(key, long_display_name=True) -> Text
Returns the display name of the key.

Args:
    key (Key): 
    long_display_name (bool): 

Returns:
    Text:

#### key_get_navigation_action

X.key_get_navigation_action(key) -> UINavigationAction
Key Get Navigation Action
deprecated: Use Get Key Event Navigation Action instead

Args:
    key (Key): 

Returns:
    UINavigationAction:

#### key_get_navigation_action_from_key

X.key_get_navigation_action_from_key(key_event) -> UINavigationAction
Returns the navigation action corresponding to this key, or Invalid if not found

Args:
    key_event (KeyEvent): 

Returns:
    UINavigationAction:

#### key_get_navigation_direction_from_analog

X.key_get_navigation_direction_from_analog(analog_event) -> UINavigation
Returns the navigation action corresponding to this key, or Invalid if not found

Args:
    analog_event (AnalogInputEvent): 

Returns:
    UINavigation:

#### key_get_navigation_direction_from_key

X.key_get_navigation_direction_from_key(key_event) -> UINavigation
Returns the navigation action corresponding to this key, or Invalid if not found

Args:
    key_event (KeyEvent): 

Returns:
    UINavigation:

#### key_is_analog

X.key_is_analog(key) -> bool
Returns true if the key is an analog axis

Args:
    key (Key): 

Returns:
    bool:

#### key_is_axis1d

X.key_is_axis1d(key) -> bool
Returns true if the key is a 1D (float) axis

Args:
    key (Key): 

Returns:
    bool:

#### key_is_axis2d

X.key_is_axis2d(key) -> bool
Returns true if the key is a 2D (vector) axis

Args:
    key (Key): 

Returns:
    bool:

#### key_is_axis3d

X.key_is_axis3d(key) -> bool
Returns true if the key is a 3D (vector) axis

Args:
    key (Key): 

Returns:
    bool:

#### key_is_button_axis

X.key_is_button_axis(key) -> bool
Returns true if the key is a 1D axis emulating a digital button press.

Args:
    key (Key): 

Returns:
    bool:

#### key_is_digital

X.key_is_digital(key) -> bool
Returns true if the key is a digital button press

Args:
    key (Key): 

Returns:
    bool:

#### key_is_float_axis

deprecated: 'key_is_float_axis' was renamed to 'key_is_axis1d'.

#### key_is_gamepad_key

X.key_is_gamepad_key(key) -> bool
Returns true if the key is a gamepad button

Args:
    key (Key): 

Returns:
    bool:

#### key_is_keyboard_key

X.key_is_keyboard_key(key) -> bool
Returns true if the key is a keyboard button

Args:
    key (Key): 

Returns:
    bool:

#### key_is_modifier_key

X.key_is_modifier_key(key) -> bool
Returns true if the key is a modifier key: Ctrl, Command, Alt, Shift

Args:
    key (Key): 

Returns:
    bool:

#### key_is_mouse_button

X.key_is_mouse_button(key) -> bool
Returns true if the key is a mouse button

Args:
    key (Key): 

Returns:
    bool:

#### key_is_valid

X.key_is_valid(key) -> bool
Returns true if this is a valid key.

Args:
    key (Key): 

Returns:
    bool:

#### key_is_vector_axis

X.key_is_vector_axis(key) -> bool
Returns true if the key is a vector axis
deprecated: Use Is Axis 2D/3D instead.
note: Deprecated. Use Is Axis 2D/3D instead.

Args:
    key (Key): 

Returns:
    bool:

#### modifier_keys_state_is_alt_down

X.modifier_keys_state_is_alt_down(keys_state) -> bool
Returns true if either alt key was down when the key state was captured

Args:
    keys_state (SlateModifierKeysState): 

Returns:
    bool:

#### modifier_keys_state_is_command_down

X.modifier_keys_state_is_command_down(keys_state) -> bool
Returns true if either command key was down when the key state was captured

Args:
    keys_state (SlateModifierKeysState): 

Returns:
    bool:

#### modifier_keys_state_is_control_down

X.modifier_keys_state_is_control_down(keys_state) -> bool
Returns true if either control key was down when the key state was captured

Args:
    keys_state (SlateModifierKeysState): 

Returns:
    bool:

#### modifier_keys_state_is_shift_down

X.modifier_keys_state_is_shift_down(keys_state) -> bool
Returns true if either shift key was down when the key state was captured

Args:
    keys_state (SlateModifierKeysState): 

Returns:
    bool:

#### pointer_event_get_cursor_delta

X.pointer_event_get_cursor_delta(input) -> Vector2D
Returns the distance the mouse traveled since the last event was handled.

Args:
    input (PointerEvent): 

Returns:
    Vector2D:

#### pointer_event_get_effecting_button

X.pointer_event_get_effecting_button(input) -> Key
Mouse button that caused this event to be raised (possibly FKey::Invalid)

Args:
    input (PointerEvent): 

Returns:
    Key:

#### pointer_event_get_gesture_delta

X.pointer_event_get_gesture_delta(input) -> Vector2D
Returns the change in gesture value since the last gesture event of the same type.

Args:
    input (PointerEvent): 

Returns:
    Vector2D:

#### pointer_event_get_gesture_type

X.pointer_event_get_gesture_type(input) -> SlateGesture
Returns the type of touch gesture

Args:
    input (PointerEvent): 

Returns:
    SlateGesture:

#### pointer_event_get_last_screen_space_position

X.pointer_event_get_last_screen_space_position(input) -> Vector2D
Returns the position of the cursor in screen space last time we handled an input event

Args:
    input (PointerEvent): 

Returns:
    Vector2D:

#### pointer_event_get_pointer_index

X.pointer_event_get_pointer_index(input) -> int32
Returns the unique identifier of the pointer (e.g., finger index)

Args:
    input (PointerEvent): 

Returns:
    int32:

#### pointer_event_get_screen_space_position

X.pointer_event_get_screen_space_position(input) -> Vector2D
Returns The position of the cursor in screen space

Args:
    input (PointerEvent): 

Returns:
    Vector2D:

#### pointer_event_get_touchpad_index

X.pointer_event_get_touchpad_index(input) -> int32
Returns the index of the touch pad that generated this event (for platforms with multiple touch pads per user)

Args:
    input (PointerEvent): 

Returns:
    int32:

#### pointer_event_get_user_index

X.pointer_event_get_user_index(input) -> int32
Returns the index of the user that caused the event

Args:
    input (PointerEvent): 

Returns:
    int32:

#### pointer_event_get_wheel_delta

X.pointer_event_get_wheel_delta(input) -> float
How much did the mouse wheel turn since the last mouse event

Args:
    input (PointerEvent): 

Returns:
    float:

#### pointer_event_is_mouse_button_down

X.pointer_event_is_mouse_button_down(input, mouse_button) -> bool
Mouse buttons that are currently pressed

Args:
    input (PointerEvent): 
    mouse_button (Key): 

Returns:
    bool:

#### pointer_event_is_touch_event

X.pointer_event_is_touch_event(input) -> bool
Returns true if this event a result from a touch (as opposed to a mouse)

Args:
    input (PointerEvent): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## InternationalizationLibrary

Kismet Internationalization Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetInternationalizationLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### clear_current_asset_group_culture

X.clear_current_asset_group_culture(asset_group, save_to_config=False) -> None
Clear the given asset group category culture.

Args:
    asset_group (Name): The asset group to clear the culture for.
    save_to_config (bool): If true, save the new setting to the users' "GameUserSettings" config so that it persists after a reload.

#### get_culture_display_name

X.get_culture_display_name(culture, localized=True) -> str
Get the display name of the given culture.

Args:
    culture (str): The culture to get the display name of, as an IETF language tag (eg, "zh-Hans-CN")
    localized (bool): True to get the localized display name (the name of the culture in its own language), or False to get the display name in the current language.

Returns:
    str: The display name of the culture, or the given culture code on failure.

#### get_current_asset_group_culture

X.get_current_asset_group_culture(asset_group) -> str
Get the given asset group category culture.
note: Returns the current language if the group category doesn't have a culture override.

Args:
    asset_group (Name): The asset group to get the culture for.

Returns:
    str: The culture as an IETF language tag (eg, "zh-Hans-CN").

#### get_current_culture

X.get_current_culture() -> str
Get the current culture as an IETF language tag:
 - A two-letter ISO 639-1 language code (eg, "zh").
 - An optional four-letter ISO 15924 script code (eg, "Hans").
 - An optional two-letter ISO 3166-1 country code (eg, "CN").
note: This function exists for legacy API parity with SetCurrentCulture and is equivalent to GetCurrentLanguage.

Returns:
    str: The culture as an IETF language tag (eg, "zh-Hans-CN").

#### get_current_language

X.get_current_language() -> str
Get the current language (for localization) as an IETF language tag:
 - A two-letter ISO 639-1 language code (eg, "zh").
 - An optional four-letter ISO 15924 script code (eg, "Hans").
 - An optional two-letter ISO 3166-1 country code (eg, "CN").

Returns:
    str: The language as an IETF language tag (eg, "zh-Hans-CN").

#### get_current_locale

X.get_current_locale() -> str
Get the current locale (for internationalization) as an IETF language tag:
 - A two-letter ISO 639-1 language code (eg, "zh").
 - An optional four-letter ISO 15924 script code (eg, "Hans").
 - An optional two-letter ISO 3166-1 country code (eg, "CN").

Returns:
    str: The locale as an IETF language tag (eg, "zh-Hans-CN").

#### get_localized_cultures

X.get_localized_cultures(include_game=True, include_engine=False, include_editor=False, include_additional=False) -> Array[str]
Get the list of cultures that have localization data available for them.

Args:
    include_game (bool): Check for localized game resources.
    include_engine (bool): Check for localized engine resources.
    include_editor (bool): Check for localized editor resources.
    include_additional (bool): Check for localized additional (eg, plugin) resources.

Returns:
    Array[str]: The list of cultures as IETF language tags (eg, "zh-Hans-CN").

#### get_native_culture

X.get_native_culture(text_category) -> str
Get the native culture for the given localization category.

Args:
    text_category (LocalizedTextSourceCategory): 

Returns:
    str: The culture as an IETF language tag (eg, "zh-Hans-CN").

#### get_suitable_culture

X.get_suitable_culture(available_cultures, culture_to_match, fallback_culture="en") -> str
Given a list of available cultures, try and find the most suitable culture from the list based on culture prioritization.
  eg) If your list was [en, fr, de] and the given culture was "en-US", this function would return "en".
  eg) If your list was [zh, ar, pl] and the given culture was "en-US", this function would return the fallback culture.

Args:
    available_cultures (Array[str]): List of available cultures to filter against (see GetLocalizedCultures).
    culture_to_match (str): Culture to try and match (see GetCurrentLanguage).
    fallback_culture (str): The culture to return if there is no suitable match in the list (typically your native culture, see GetNativeCulture).

Returns:
    str: The culture as an IETF language tag (eg, "zh-Hans-CN").

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_current_asset_group_culture

X.set_current_asset_group_culture(asset_group, culture, save_to_config=False) -> bool
Set the given asset group category culture from an IETF language tag (eg, "zh-Hans-CN").

Args:
    asset_group (Name): The asset group to set the culture for.
    culture (str): The culture to set, as an IETF language tag (eg, "zh-Hans-CN").
    save_to_config (bool): If true, save the new setting to the users' "GameUserSettings" config so that it persists after a reload.

Returns:
    bool: True if the culture was set, false otherwise.

#### set_current_culture

X.set_current_culture(culture, save_to_config=False) -> bool
Set the current culture.
note: This function is a sledgehammer, and will set both the language and locale, as well as clear out any asset group cultures that may be set.

Args:
    culture (str): The culture to set, as an IETF language tag (eg, "zh-Hans-CN").
    save_to_config (bool): If true, save the new setting to the users' "GameUserSettings" config so that it persists after a reload.

Returns:
    bool: True if the culture was set, false otherwise.

#### set_current_language

X.set_current_language(culture, save_to_config=False) -> bool
Set *only* the current language (for localization).
note: Unless you're doing something advanced, you likely want SetCurrentLanguageAndLocale or SetCurrentCulture instead.

Args:
    culture (str): The language to set, as an IETF language tag (eg, "zh-Hans-CN").
    save_to_config (bool): If true, save the new setting to the users' "GameUserSettings" config so that it persists after a reload.

Returns:
    bool: True if the language was set, false otherwise.

#### set_current_language_and_locale

X.set_current_language_and_locale(culture, save_to_config=False) -> bool
Set the current language (for localization) and locale (for internationalization).

Args:
    culture (str): The language and locale to set, as an IETF language tag (eg, "zh-Hans-CN").
    save_to_config (bool): If true, save the new setting to the users' "GameUserSettings" config so that it persists after a reload.

Returns:
    bool: True if the language and locale were set, false otherwise.

#### set_current_locale

X.set_current_locale(culture, save_to_config=False) -> bool
Set *only* the current locale (for internationalization).
note: Unless you're doing something advanced, you likely want SetCurrentLanguageAndLocale or SetCurrentCulture instead.

Args:
    culture (str): The locale to set, as an IETF language tag (eg, "zh-Hans-CN").
    save_to_config (bool): If true, save the new setting to the users' "GameUserSettings" config so that it persists after a reload.

Returns:
    bool: True if the locale was set, false otherwise.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## KismetArrayLibrary

Kismet Array Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetArrayLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### filter_array

X.filter_array(target_array, filter_class) -> Array[Actor]
*Filter an array based on a Class derived from Actor.
*
*

Args:
    target_array (Array[Actor]): The array to filter from *
    filter_class (type(Class)): The Actor sub-class type that acts as the filter, only objects derived from it will be returned. *

Returns:
    Array[Actor]: 

    filtered_array (Array[Actor]):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LeaderboardLibrary

A beacon host used for taking reservations for an existing game session

**C++ Source:**

- **Plugin**: OnlineSubsystemUtils
- **Module**: OnlineSubsystemUtils
- **File**: LeaderboardBlueprintLibrary.h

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

#### write_leaderboard_integer

X.write_leaderboard_integer(player_controller, stat_name, stat_value) -> bool
Writes an integer value to the specified leaderboard

Args:
    player_controller (PlayerController): 
    stat_name (Name): 
    stat_value (int32): 

Returns:
    bool:


---

## LegacyCameraShakeFunctionLibrary

Blueprint function library for autocasting from a base camera shake to a legacy camera shake.
This prevents breaking Blueprints now that APlayerCameraManager::StartCameraShake returns the base class.

**C++ Source:**

- **Plugin**: GameplayCameras
- **Module**: GameplayCameras
- **File**: LegacyCameraShake.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_legacy_camera_shake

X.conv_legacy_camera_shake(camera_shake) -> LegacyCameraShake
Conv Legacy Camera Shake

Args:
    camera_shake (CameraShakeBase): 

Returns:
    LegacyCameraShake:

#### conv_matinee_camera_shake

deprecated: 'conv_matinee_camera_shake' was renamed to 'conv_legacy_camera_shake'.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## LocalizableMessageLibrary

BlueprintFunctionLibrary for LocalizableMessage

**C++ Source:**

- **Plugin**: LocalizableMessage
- **Module**: LocalizableMessageBlueprint
- **File**: LocalizableMessageLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_localizable_message_to_text

X.conv_localizable_message_to_text(world_context_object, message) -> Text
Conversion function from LocalizableMessage to FText.

Args:
    world_context_object (Object): 
    message (LocalizableMessage): 

Returns:
    Text:

#### is_empty_localizable_message

X.is_empty_localizable_message(message) -> bool
Returns true if the message is empty

Args:
    message (LocalizableMessage): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### reset_localizable_message

X.reset_localizable_message(message) -> LocalizableMessage
Resets the Localizable Message

Args:
    message (LocalizableMessage): 

Returns:
    LocalizableMessage: 

    message (LocalizableMessage):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## MathLibrary

Kismet Math Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetMathLibrary.h

### Members

#### abs

X.abs(a) -> double
Returns the absolute (positive) value of A

Args:
    a (double): 

Returns:
    double:

#### abs_int

X.abs_int(a) -> int32
Returns the absolute (positive) value of A

Args:
    a (int32): 

Returns:
    int32:

#### abs_int64

X.abs_int64(a) -> int64
Returns the absolute (positive) value of A

Args:
    a (int64): 

Returns:
    int64:

#### acos

X.acos(a) -> double
Returns the inverse cosine (arccos) of A (result is in Radians)

Args:
    a (double): 

Returns:
    double:

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_byte_byte

X.add_byte_byte(a, b=1) -> uint8
Addition (A + B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### add_date_time_date_time

X.add_date_time_date_time(a, b) -> DateTime
Addition (A + B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    DateTime:

#### add_date_time_timespan

X.add_date_time_timespan(a, b) -> DateTime
Addition (A + B)

Args:
    a (DateTime): 
    b (Timespan): 

Returns:
    DateTime:

#### add_double_double

X.add_double_double(a, b=1.000000) -> double
Addition (A + B)

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### add_float_float

deprecated: 'add_float_float' was renamed to 'add_double_double'.

#### add_int64_int64

X.add_int64_int64(a, b=1) -> int64
Addition (A + B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### add_int_int

X.add_int_int(a, b=1) -> int32
Addition (A + B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### add_int_point_int

X.add_int_point_int(a, b) -> IntPoint
Addition (A - B)

Args:
    a (IntPoint): 
    b (int32): 

Returns:
    IntPoint:

#### add_int_point_int_point

X.add_int_point_int_point(a, b) -> IntPoint
Returns IntPoint A added by B

Args:
    a (IntPoint): 
    b (IntPoint): 

Returns:
    IntPoint:

#### add_linear_color_linear_color

X.add_linear_color_linear_color(a, b) -> LinearColor
Element-wise addition of two linear colors (R+R, G+G, B+B, A+A)

Args:
    a (LinearColor): 
    b (LinearColor): 

Returns:
    LinearColor:

#### add_matrix_matrix

X.add_matrix_matrix(a, b) -> Matrix
Gets the result of adding a matrix to this.

Args:
    a (Matrix): 
    b (Matrix): 

Returns:
    Matrix: The result of addition.

#### add_quat_quat

X.add_quat_quat(a, b) -> Quat
Returns addition of Vector A and Vector B (A + B)

Args:
    a (Quat): 
    b (Quat): 

Returns:
    Quat:

#### add_timespan_timespan

X.add_timespan_timespan(a, b) -> Timespan
Addition (A + B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    Timespan:

#### add_vector2d_float

X.add_vector2d_float(a, b) -> Vector2D
Returns Vector A added by B

Args:
    a (Vector2D): 
    b (double): 

Returns:
    Vector2D:

#### add_vector2d_vector2d

X.add_vector2d_vector2d(a, b) -> Vector2D
Returns addition of Vector A and Vector B (A + B)

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    Vector2D:

#### add_vector4_vector4

X.add_vector4_vector4(a, b) -> Vector4
Returns addition of Vector A and Vector B (A + B)

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    Vector4:

#### add_vector_float

X.add_vector_float(a, b) -> Vector
Adds a float to each component of a vector

Args:
    a (Vector): 
    b (double): 

Returns:
    Vector:

#### add_vector_int

X.add_vector_int(a, b) -> Vector
Adds an integer to each component of a vector

Args:
    a (Vector): 
    b (int32): 

Returns:
    Vector:

#### add_vector_vector

X.add_vector_vector(a, b) -> Vector
Vector addition

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### and_int64_int64

X.and_int64_int64(a, b) -> int64
Bitwise AND (A & B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### and_int_int

X.and_int_int(a, b) -> int32
Bitwise AND (A & B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### asin

X.asin(a) -> double
Returns the inverse sine (arcsin) of A (result is in Radians)

Args:
    a (double): 

Returns:
    double:

#### atan

X.atan(a) -> double
Returns the inverse tan (atan) (result is in Radians)

Args:
    a (double): 

Returns:
    double:

#### atan2

X.atan2(y, x) -> double
Returns the inverse tan (atan2) of A/B (result is in Radians)

Args:
    y (double): 
    x (double): 

Returns:
    double:

#### average_of_int_array

X.average_of_int_array(int_array) -> float
Returns average of all array entries. Returns value of 0 if the supplied array is empty.

Args:
    int_array (Array[int32]): 

Returns:
    float: 

    average_value (float):

#### b_max

X.b_max(a, b) -> uint8
Returns the maximum value of A and B

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### b_min

X.b_min(a, b) -> uint8
Returns the minimum value of A and B

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### boolean_and

X.boolean_and(a, b) -> bool
Returns the logical AND of two values (A AND B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### boolean_nand

X.boolean_nand(a, b) -> bool
Returns the logical NAND of two values (A AND B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### boolean_nor

X.boolean_nor(a, b) -> bool
Returns the logical Not OR of two values (A NOR B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### boolean_or

X.boolean_or(a, b) -> bool
Returns the logical OR of two values (A OR B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### boolean_xor

X.boolean_xor(a, b) -> bool
Returns the logical eXclusive OR of two values (A XOR B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### break_color

X.break_color(color) -> (r=float, g=float, b=float, a=float)
Breaks apart a color into individual RGB components (as well as alpha)

Args:
    color (LinearColor): 

Returns:
    tuple: 

    r (float): 

    g (float): 

    b (float): 

    a (float):

#### break_rot_into_axes

X.break_rot_into_axes(rot) -> (x=Vector, y=Vector, z=Vector)
Breaks apart a rotator into its component axes

Args:
    rot (Rotator): 

Returns:
    tuple: 

    x (Vector): 

    y (Vector): 

    z (Vector):

#### c_interp_to

X.c_interp_to(current, target, delta_time, interp_speed) -> LinearColor
Interpolate Linear Color from Current to Target. Scaled by distance to Target, so it has a strong start speed and ease out.

Args:
    current (LinearColor): Current Color
    target (LinearColor): Target Color
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed, if the speed given is 0, then jump to the target.

Returns:
    LinearColor: New interpolated Color

#### clamp

X.clamp(value, min, max) -> int32
Returns Value clamped to be between A and B (inclusive)

Args:
    value (int32): 
    min (int32): 
    max (int32): 

Returns:
    int32:

#### clamp_angle

X.clamp_angle(angle_degrees, min_angle_degrees, max_angle_degrees) -> double
Clamps an arbitrary angle to be between the given angles.  Will clamp to nearest boundary.

Args:
    angle_degrees (double): 
    min_angle_degrees (double): "from" angle that defines the beginning of the range of valid angles (sweeping clockwise)
    max_angle_degrees (double): "to" angle that defines the end of the range of valid angles

Returns:
    double: Returns clamped angle in the range -180..180.

#### clamp_axes2d

X.clamp_axes2d(a, min_axis_val, max_axis_val) -> Vector2D
Creates a copy of this vector with both axes clamped to the given range.

Args:
    a (Vector2D): 
    min_axis_val (double): 
    max_axis_val (double): 

Returns:
    Vector2D: New vector with clamped axes.

#### clamp_axis

X.clamp_axis(angle) -> float
Clamps an angle to the range of [0, 360].

Args:
    angle (float): The angle to clamp.

Returns:
    float: The clamped angle.

#### clamp_int64

X.clamp_int64(value, min, max) -> int64
Returns Value clamped to be between A and B (inclusive)

Args:
    value (int64): 
    min (int64): 
    max (int64): 

Returns:
    int64:

#### clamp_vector_size

X.clamp_vector_size(a, min, max) -> Vector
Create a copy of this vector, with its magnitude/size/length clamped between Min and Max.

Args:
    a (Vector): 
    min (double): 
    max (double): 

Returns:
    Vector:

#### class_is_child_of

X.class_is_child_of(test_class, parent_class) -> bool
Determine if a class is a child of another class.

Args:
    test_class (type(Class)): 
    parent_class (type(Class)): 

Returns:
    bool: true if TestClass == ParentClass, or if TestClass is a child of ParentClass; false otherwise, or if either the value for either parameter is 'None'.

#### compose_rotators

X.compose_rotators(a, b) -> Rotator
Combine 2 rotations to give you the resulting rotation of first applying A, then B.

Args:
    a (Rotator): 
    b (Rotator): 

Returns:
    Rotator:

#### compose_transforms

X.compose_transforms(a, b) -> Transform
Compose two transforms in order: A * B.

Order matters when composing transforms:
A * B will yield a transform that logically first applies A then B to any subsequent transformation.

Example: LocalToWorld = ComposeTransforms(DeltaRotation, LocalToWorld) will change rotation in local space by DeltaRotation.
Example: LocalToWorld = ComposeTransforms(LocalToWorld, DeltaRotation) will change rotation in world space by DeltaRotation.

Args:
    a (Transform): 
    b (Transform): 

Returns:
    Transform: New transform: A * B

#### conv_bool_to_byte

X.conv_bool_to_byte(bool) -> uint8
Converts a bool to a byte

Args:
    bool (bool): 

Returns:
    uint8:

#### conv_bool_to_double

X.conv_bool_to_double(bool) -> double
Converts a bool to a float (0.0 or 1.0)

Args:
    bool (bool): 

Returns:
    double:

#### conv_bool_to_float

deprecated: 'conv_bool_to_float' was renamed to 'conv_bool_to_double'.

#### conv_bool_to_int

X.conv_bool_to_int(bool) -> int32
Converts a bool to an int

Args:
    bool (bool): 

Returns:
    int32:

#### conv_byte_to_double

X.conv_byte_to_double(byte) -> double
Converts a byte to a float

Args:
    byte (uint8): 

Returns:
    double:

#### conv_byte_to_float

deprecated: 'conv_byte_to_float' was renamed to 'conv_byte_to_double'.

#### conv_byte_to_int

X.conv_byte_to_int(byte) -> int32
Converts a byte to an integer

Args:
    byte (uint8): 

Returns:
    int32:

#### conv_byte_to_int64

X.conv_byte_to_int64(byte) -> int64
Converts a byte to an integer

Args:
    byte (uint8): 

Returns:
    int64:

#### conv_color_to_linear_color

X.conv_color_to_linear_color(color) -> LinearColor
Converts a color to LinearColor

Args:
    color (Color): 

Returns:
    LinearColor:

#### conv_double_to_int64

X.conv_double_to_int64(double) -> int64
Converts a float to a 64 bit integer

Args:
    double (double): 

Returns:
    int64:

#### conv_double_to_linear_color

X.conv_double_to_linear_color(double) -> LinearColor
Converts a float into a LinearColor, where each RGB element is that float

Args:
    double (double): 

Returns:
    LinearColor:

#### conv_double_to_vector

X.conv_double_to_vector(double) -> Vector
Converts a double into a vector, where each element is that float

Args:
    double (double): 

Returns:
    Vector:

#### conv_double_to_vector2d

X.conv_double_to_vector2d(double) -> Vector2D
Convert a float into a vector, where each element is that float

Args:
    double (double): 

Returns:
    Vector2D:

#### conv_float_to_linear_color

deprecated: 'conv_float_to_linear_color' was renamed to 'conv_double_to_linear_color'.

#### conv_float_to_vector

deprecated: 'conv_float_to_vector' was renamed to 'conv_double_to_vector'.

#### conv_int64_to_byte

X.conv_int64_to_byte(int) -> uint8
Converts a 64 bit integer to a byte (if the integer is too large, returns the low 8 bits)

Args:
    int (int64): 

Returns:
    uint8:

#### conv_int64_to_double

X.conv_int64_to_double(int) -> double
Converts a 64 bit integer to a float

Args:
    int (int64): 

Returns:
    double:

#### conv_int64_to_int

X.conv_int64_to_int(int) -> int32
Converts a 64 bit integer to a 32 bit integer (if the integer is too large, returns the low 32 bits)

Args:
    int (int64): 

Returns:
    int32:

#### conv_int_point_to_vector2d

X.conv_int_point_to_vector2d(int_point) -> Vector2D
Converts an IntPoint to a Vector2D

Args:
    int_point (IntPoint): 

Returns:
    Vector2D:

#### conv_int_to_bool

X.conv_int_to_bool(int) -> bool
Converts a int to a bool

Args:
    int (int32): 

Returns:
    bool:

#### conv_int_to_byte

X.conv_int_to_byte(int) -> uint8
Converts an integer to a byte (if the integer is too large, returns the low 8 bits)

Args:
    int (int32): 

Returns:
    uint8:

#### conv_int_to_double

X.conv_int_to_double(int) -> double
Converts an integer to a float

Args:
    int (int32): 

Returns:
    double:

#### conv_int_to_float

deprecated: 'conv_int_to_float' was renamed to 'conv_int_to_double'.

#### conv_int_to_int64

X.conv_int_to_int64(int) -> int64
Converts an integer to a 64 bit integer

Args:
    int (int32): 

Returns:
    int64:

#### conv_int_to_int_vector

X.conv_int_to_int_vector(int) -> IntVector
Converts an integer to an IntVector

Args:
    int (int32): 

Returns:
    IntVector:

#### conv_int_to_vector

X.conv_int_to_vector(int) -> Vector
Converts an integer to a FVector

Args:
    int (int32): 

Returns:
    Vector:

#### conv_int_vector_to_vector

X.conv_int_vector_to_vector(int_vector) -> Vector
Converts an IntVector to a vector

Args:
    int_vector (IntVector): 

Returns:
    Vector:

#### conv_linear_color_to_color

X.conv_linear_color_to_color(linear_color, use_srgb=True) -> Color
Quantizes the linear color and returns the result as a FColor with optional sRGB conversion and quality as goal.

Args:
    linear_color (LinearColor): 
    use_srgb (bool): 

Returns:
    Color:

#### conv_linear_color_to_vector

X.conv_linear_color_to_vector(linear_color) -> Vector
Converts a LinearColor to a vector

Args:
    linear_color (LinearColor): 

Returns:
    Vector:

#### conv_matrix_to_rotator

X.conv_matrix_to_rotator(matrix) -> Rotator
Converts a Matrix to a Rotator
(Assumes Matrix represents a transform)

Args:
    matrix (Matrix): 

Returns:
    Rotator:

#### conv_matrix_to_transform

X.conv_matrix_to_transform(matrix) -> Transform
Converts a Matrix to a Transform
(Assumes Matrix represents a transform)

Args:
    matrix (Matrix): 

Returns:
    Transform:

#### conv_rotator_to_quaternion

X.conv_rotator_to_quaternion(rot) -> Quat
Converts to Quaternion representation of this Rotator.

Args:
    rot (Rotator): 

Returns:
    Quat:

#### conv_rotator_to_transform

X.conv_rotator_to_transform(rotator) -> Transform
Converts Rotator to Transform

Args:
    rotator (Rotator): 

Returns:
    Transform:

#### conv_rotator_to_vector

X.conv_rotator_to_vector(rot) -> Vector
Get the X direction vector after this rotation

Args:
    rot (Rotator): 

Returns:
    Vector:

#### conv_transform_to_matrix

X.conv_transform_to_matrix(transform) -> Matrix
Converts a Transform to a Matrix with scale

Args:
    transform (Transform): 

Returns:
    Matrix:

#### conv_vector2d_to_int_point

X.conv_vector2d_to_int_point(vector2d) -> IntPoint
Converts a Vector2D to an IntPoint

Args:
    vector2d (Vector2D): 

Returns:
    IntPoint:

#### conv_vector2d_to_vector

X.conv_vector2d_to_vector(vector2d, z=0.000000) -> Vector
Converts a Vector2D to a Vector

Args:
    vector2d (Vector2D): 
    z (float): 

Returns:
    Vector:

#### conv_vector4_to_quaterion

deprecated: 'conv_vector4_to_quaterion' was renamed to 'conv_vector4_to_quaternion'.

#### conv_vector4_to_quaternion

X.conv_vector4_to_quaternion(vec) -> Quat
Return the Quaternion orientation corresponding to the direction in which the vector points.
Similar to the FRotator version, returns a result without roll such that it preserves the up vector.
note: If you don't care about preserving the up vector and just want the most direct rotation, you can use the faster 'FindBetweenVectors(ForwardVector, YourVector)' or 'FindBetweenNormals(...)' if you know the vector is of unit length.

Args:
    vec (Vector4): 

Returns:
    Quat: Quaternion from the Vector's direction, without any roll.

#### conv_vector4_to_rotator

X.conv_vector4_to_rotator(vec) -> Rotator
Return the FRotator orientation corresponding to the direction in which the vector points.
Sets Yaw and Pitch to the proper numbers, and sets Roll to zero because the roll can't be determined from a vector.

Args:
    vec (Vector4): 

Returns:
    Rotator: FRotator from the Vector's direction, without any roll.

#### conv_vector4_to_vector

X.conv_vector4_to_vector(vector4) -> Vector
Converts a Vector4 to a Vector (dropping the W element)

Args:
    vector4 (Vector4): 

Returns:
    Vector:

#### conv_vector_to_linear_color

X.conv_vector_to_linear_color(vec) -> LinearColor
Converts a vector to LinearColor

Args:
    vec (Vector): 

Returns:
    LinearColor:

#### conv_vector_to_quaterion

deprecated: 'conv_vector_to_quaterion' was renamed to 'conv_vector_to_quaternion'.

#### conv_vector_to_quaternion

X.conv_vector_to_quaternion(vec) -> Quat
Return the Quaternion orientation corresponding to the direction in which the vector points.
Similar to the FRotator version, returns a result without roll such that it preserves the up vector.
note: If you don't care about preserving the up vector and just want the most direct rotation, you can use the faster 'FindBetweenVectors(ForwardVector, YourVector)' or 'FindBetweenNormals(...)' if you know the vector is of unit length.

Args:
    vec (Vector): 

Returns:
    Quat: Quaternion from the Vector's direction, without any roll.

#### conv_vector_to_rotator

X.conv_vector_to_rotator(vec) -> Rotator
Return the FRotator orientation corresponding to the direction in which the vector points.
Sets Yaw and Pitch to the proper numbers, and sets Roll to zero because the roll can't be determined from a vector.

Args:
    vec (Vector): 

Returns:
    Rotator: FRotator from the Vector's direction, without any roll.

#### conv_vector_to_transform

X.conv_vector_to_transform(location) -> Transform
Converts a vector to a transform. Uses vector as location

Args:
    location (Vector): 

Returns:
    Transform:

#### conv_vector_to_vector2d

X.conv_vector_to_vector2d(vector) -> Vector2D
Converts a Vector to a Vector2D using the Vector's (X, Y) coordinates

Args:
    vector (Vector): 

Returns:
    Vector2D:

#### convert_transform_to_relative

deprecated: 'convert_transform_to_relative' was renamed to 'make_relative_transform'.

#### cos

X.cos(a) -> double
Returns the cosine of A (expects Radians)

Args:
    a (double): 

Returns:
    double:

#### create_vector_from_yaw_pitch

X.create_vector_from_yaw_pitch(yaw, pitch, length=1.000000) -> Vector
Creates a directional vector from rotation values {Pitch, Yaw} supplied in degrees with specified Length

Args:
    yaw (float): 
    pitch (float): 
    length (float): 

Returns:
    Vector:

#### cross_product2d

X.cross_product2d(a, b) -> double
Returns the cross product of two 2d vectors - see  http://mathworld.wolfram.com/CrossProduct.html

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    double:

#### cross_vector_vector

X.cross_vector_vector(a, b) -> Vector
Returns the cross product of two 3d vectors - see http://mathworld.wolfram.com/CrossProduct.html

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### date_time_from_iso_string

X.date_time_from_iso_string(iso_string) -> DateTime or None
Converts a date string in ISO-8601 format to a DateTime object

Args:
    iso_string (str): 

Returns:
    DateTime or None: 

    result (DateTime):

#### date_time_from_string

X.date_time_from_string(date_time_string) -> DateTime or None
Converts a date string to a DateTime object

Args:
    date_time_string (str): 

Returns:
    DateTime or None: 

    result (DateTime):

#### date_time_max_value

X.date_time_max_value() -> DateTime
Returns the maximum date and time value

Returns:
    DateTime:

#### date_time_min_value

X.date_time_min_value() -> DateTime
Returns the minimum date and time value

Returns:
    DateTime:

#### days_in_month

X.days_in_month(year, month) -> int32
Returns the number of days in the given year and month

Args:
    year (int32): 
    month (int32): 

Returns:
    int32:

#### days_in_year

X.days_in_year(year) -> int32
Returns the number of days in the given year

Args:
    year (int32): 

Returns:
    int32:

#### deg_acos

X.deg_acos(a) -> double
Returns the inverse cos (arccos) of A (result is in Degrees)

Args:
    a (double): 

Returns:
    double:

#### deg_asin

X.deg_asin(a) -> double
Returns the inverse sin (arcsin) of A (result is in Degrees)

Args:
    a (double): 

Returns:
    double:

#### deg_atan

X.deg_atan(a) -> double
Returns the inverse tan (atan) (result is in Degrees)

Args:
    a (double): 

Returns:
    double:

#### deg_atan2

X.deg_atan2(y, x) -> double
Returns the inverse tan (atan2) of A/B (result is in Degrees)

Args:
    y (double): 
    x (double): 

Returns:
    double:

#### deg_cos

X.deg_cos(a) -> double
Returns the cos of A (expects Degrees)

Args:
    a (double): 

Returns:
    double:

#### deg_sin

X.deg_sin(a) -> double
Returns the sin of A (expects Degrees)

Args:
    a (double): 

Returns:
    double:

#### deg_tan

X.deg_tan(a) -> double
Returns the tan of A (expects Degrees)

Args:
    a (double): 

Returns:
    double:

#### degrees_to_radians

X.degrees_to_radians(a) -> double
Returns radians value based on the input degrees

Args:
    a (double): 

Returns:
    double:

#### distance2d

X.distance2d(v1, v2) -> double
Distance between two 2D points.

Args:
    v1 (Vector2D): The first point.
    v2 (Vector2D): The second point.

Returns:
    double: The distance between two 2D points.

#### distance_squared2d

X.distance_squared2d(v1, v2) -> double
Squared distance between two 2D points.

Args:
    v1 (Vector2D): The first point.
    v2 (Vector2D): The second point.

Returns:
    double: The squared distance between two 2D points.

#### divide_byte_byte

X.divide_byte_byte(a, b=1) -> uint8
Division (A / B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### divide_double_double

X.divide_double_double(a, b=1.000000) -> double
Division (A / B)

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### divide_float_float

deprecated: 'divide_float_float' was renamed to 'divide_double_double'.

#### divide_int64_int64

X.divide_int64_int64(a, b=1) -> int64
Division (A / B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### divide_int_int

X.divide_int_int(a, b=1) -> int32
Division (A / B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### divide_int_point_int

X.divide_int_point_int(a, b) -> IntPoint
Division (A * B)

Args:
    a (IntPoint): 
    b (int32): 

Returns:
    IntPoint:

#### divide_int_point_int_point

X.divide_int_point_int_point(a, b) -> IntPoint
Returns IntPoint A divided by B

Args:
    a (IntPoint): 
    b (IntPoint): 

Returns:
    IntPoint:

#### divide_linear_color_linear_color

X.divide_linear_color_linear_color(a, b) -> LinearColor
Element-wise multiplication of two linear colors (R/R, G/G, B/B, A/A)

Args:
    a (LinearColor): 
    b (LinearColor): 

Returns:
    LinearColor:

#### divide_timespan_float

X.divide_timespan_float(a, scalar) -> Timespan
Scalar division (A / s)

Args:
    a (Timespan): 
    scalar (float): 

Returns:
    Timespan:

#### divide_vector2d_float

X.divide_vector2d_float(a, b=1.000000) -> Vector2D
Returns Vector A divided by B

Args:
    a (Vector2D): 
    b (double): 

Returns:
    Vector2D:

#### divide_vector2d_vector2d

X.divide_vector2d_vector2d(a, b) -> Vector2D
Element-wise Vector divide (Result = {A.x/B.x, A.y/B.y})

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    Vector2D:

#### divide_vector4_vector4

X.divide_vector4_vector4(a, b) -> Vector4
Element-wise Vector divide (Result = {A.x/B.x, A.y/B.y, A.z/B.z, A.w/B.w})

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    Vector4:

#### divide_vector_float

X.divide_vector_float(a, b=1.000000) -> Vector
Vector divide by a float

Args:
    a (Vector): 
    b (double): 

Returns:
    Vector:

#### divide_vector_int

X.divide_vector_int(a, b=1) -> Vector
Vector divide by an integer

Args:
    a (Vector): 
    b (int32): 

Returns:
    Vector:

#### divide_vector_vector

X.divide_vector_vector(a, b=[1.000000, 1.000000, 1.000000]) -> Vector
Element-wise Vector division (Result = {A.x/B.x, A.y/B.y, A.z/B.z})

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### dot_product2d

X.dot_product2d(a, b) -> double
Returns the dot product of two 2d vectors - see http://mathworld.wolfram.com/DotProduct.html

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    double:

#### dot_vector_vector

X.dot_vector_vector(a, b) -> double
Returns the dot product of two 3d vectors - see http://mathworld.wolfram.com/DotProduct.html

Args:
    a (Vector): 
    b (Vector): 

Returns:
    double:

#### dynamic_weighted_moving_average_f_rotator

X.dynamic_weighted_moving_average_f_rotator(current_sample, previous_sample, max_distance, min_weight, max_weight) -> Rotator
Calculates the new value in a weighted moving average series using the previous value and a weight range.
The weight range is used to dynamically adjust based upon distance between the samples
This allows you to smooth a value more aggressively for small noise and let large movements be smoothed less (or vice versa)

Args:
    current_sample (Rotator): The value to blend with the previous sample to get a new weighted value
    previous_sample (Rotator): The last value from the series
    max_distance (float): Distance to use as the blend between min weight or max weight
    min_weight (float): The weight use when the distance is small
    max_weight (float): The weight use when the distance is large

Returns:
    Rotator: the next value in the series

#### dynamic_weighted_moving_average_f_vector

X.dynamic_weighted_moving_average_f_vector(current_sample, previous_sample, max_distance, min_weight, max_weight) -> Vector
Calculates the new value in a weighted moving average series using the previous value and a weight range.
The weight range is used to dynamically adjust based upon distance between the samples
This allows you to smooth a value more aggressively for small noise and let large movements be smoothed less (or vice versa)

Args:
    current_sample (Vector): The value to blend with the previous sample to get a new weighted value
    previous_sample (Vector): The last value from the series
    max_distance (float): Distance to use as the blend between min weight or max weight
    min_weight (float): The weight use when the distance is small
    max_weight (float): The weight use when the distance is large

Returns:
    Vector: the next value in the series

#### dynamic_weighted_moving_average_float

X.dynamic_weighted_moving_average_float(current_sample, previous_sample, max_distance, min_weight, max_weight) -> float
Calculates the new value in a weighted moving average series using the previous value and a weight range.
The weight range is used to dynamically adjust based upon distance between the samples
This allows you to smooth a value more aggressively for small noise and let large movements be smoothed less (or vice versa)

Args:
    current_sample (float): The value to blend with the previous sample to get a new weighted value
    previous_sample (float): The last value from the series
    max_distance (float): Distance to use as the blend between min weight or max weight
    min_weight (float): The weight use when the distance is small
    max_weight (float): The weight use when the distance is large

Returns:
    float: the next value in the series

#### equal_equal_bool_bool

X.equal_equal_bool_bool(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### equal_equal_byte_byte

X.equal_equal_byte_byte(a, b) -> bool
Returns true if A is equal to B (A == B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    bool:

#### equal_equal_class_class

X.equal_equal_class_class(a, b) -> bool
Returns true if A and B are equal (A == B)

Args:
    a (type(Class)): 
    b (type(Class)): 

Returns:
    bool:

#### equal_equal_date_time_date_time

X.equal_equal_date_time_date_time(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    bool:

#### equal_equal_double_double

X.equal_equal_double_double(a, b) -> bool
Returns true if A is exactly equal to B (A == B)

Args:
    a (double): 
    b (double): 

Returns:
    bool:

#### equal_equal_float_float

deprecated: 'equal_equal_float_float' was renamed to 'equal_equal_double_double'.

#### equal_equal_int64_int64

X.equal_equal_int64_int64(a, b) -> bool
Returns true if A is equal to B (A == B)

Args:
    a (int64): 
    b (int64): 

Returns:
    bool:

#### equal_equal_int_int

X.equal_equal_int_int(a, b) -> bool
Returns true if A is equal to B (A == B)

Args:
    a (int32): 
    b (int32): 

Returns:
    bool:

#### equal_equal_linear_color_linear_color

X.equal_equal_linear_color_linear_color(a, b) -> bool
Returns true if linear color A is equal to linear color B (A == B) within a specified error tolerance

Args:
    a (LinearColor): 
    b (LinearColor): 

Returns:
    bool:

#### equal_equal_matrix_matrix

X.equal_equal_matrix_matrix(a, b, tolerance=0.000100) -> bool
Checks whether another Matrix is equal to this, within specified tolerance.

Args:
    a (Matrix): 
    b (Matrix): 
    tolerance (float): Error Tolerance.

Returns:
    bool: true if two Matrix are equal, within specified tolerance, otherwise false.

#### equal_equal_name_name

X.equal_equal_name_name(a, b) -> bool
Returns true if A and B are equal (A == B)

Args:
    a (Name): 
    b (Name): 

Returns:
    bool:

#### equal_equal_object_object

X.equal_equal_object_object(a, b) -> bool
Returns true if A and B are equal (A == B)

Args:
    a (Object): 
    b (Object): 

Returns:
    bool:

#### equal_equal_quat_quat

X.equal_equal_quat_quat(a, b, tolerance=0.000100) -> bool
Returns true if Quaternion A is equal to Quaternion B (A == B) within a specified error tolerance

Args:
    a (Quat): 
    b (Quat): 
    tolerance (float): 

Returns:
    bool:

#### equal_equal_rotator_rotator

X.equal_equal_rotator_rotator(a, b, error_tolerance=0.000100) -> bool
Returns true if rotator A is equal to rotator B (A == B) within a specified error tolerance

Args:
    a (Rotator): 
    b (Rotator): 
    error_tolerance (float): 

Returns:
    bool:

#### equal_equal_timespan_timespan

X.equal_equal_timespan_timespan(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    bool:

#### equal_equal_transform_transform

X.equal_equal_transform_transform(a, b) -> bool
Returns true if transform A is equal to transform B

Args:
    a (Transform): 
    b (Transform): 

Returns:
    bool:

#### equal_equal_vector2d_vector2d

X.equal_equal_vector2d_vector2d(a, b, error_tolerance=0.000100) -> bool
Returns true if vector2D A is equal to vector2D B (A == B) within a specified error tolerance

Args:
    a (Vector2D): 
    b (Vector2D): 
    error_tolerance (float): 

Returns:
    bool:

#### equal_equal_vector4_vector4

X.equal_equal_vector4_vector4(a, b, error_tolerance=0.000100) -> bool
Returns true if vector A is equal to vector B (A == B) within a specified error tolerance

Args:
    a (Vector4): 
    b (Vector4): 
    error_tolerance (float): 

Returns:
    bool:

#### equal_equal_vector_vector

X.equal_equal_vector_vector(a, b, error_tolerance=0.000100) -> bool
Returns true if vector A is equal to vector B (A == B) within a specified error tolerance

Args:
    a (Vector): 
    b (Vector): 
    error_tolerance (float): 

Returns:
    bool:

#### equal_exactly_vector2d_vector2d

X.equal_exactly_vector2d_vector2d(a, b) -> bool
Returns true if vector A is equal to vector B (A == B)

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    bool:

#### equal_exactly_vector4_vector4

X.equal_exactly_vector4_vector4(a, b) -> bool
Returns true if vector A is equal to vector B (A == B)

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    bool:

#### equal_exactly_vector_vector

X.equal_exactly_vector_vector(a, b) -> bool
Returns true if vector A is equal to vector B (A == B)

Args:
    a (Vector): 
    b (Vector): 

Returns:
    bool:

#### equal_int_point_int_point

X.equal_int_point_int_point(a, b) -> bool
Returns true if IntPoint A is equal to IntPoint B (A == B)

Args:
    a (IntPoint): 
    b (IntPoint): 

Returns:
    bool:

#### exp

X.exp(a) -> double
Returns exponential(e) to the power A (e^A)

Args:
    a (double): 

Returns:
    double:

#### f_ceil

X.f_ceil(a) -> int32
Rounds A up towards positive infinity / up to the next integer (e.g., -1.6 becomes -1 and 1.6 becomes 2)

Args:
    a (double): 

Returns:
    int32:

#### f_ceil64

X.f_ceil64(a) -> int64
Rounds A up towards positive infinity / up to the next integer (e.g., -1.6 becomes -1 and 1.6 becomes 2)

Args:
    a (double): 

Returns:
    int64:

#### f_clamp

X.f_clamp(value, min=0.000000, max=1.000000) -> double
Returns Value clamped between A and B (inclusive)

Args:
    value (double): 
    min (double): 
    max (double): 

Returns:
    double:

#### f_floor

X.f_floor(a) -> int32
Rounds A down towards negative infinity / down to the previous integer (e.g., -1.6 becomes -2 and 1.6 becomes 1)

Args:
    a (double): 

Returns:
    int32:

#### f_floor64

X.f_floor64(a) -> int64
Rounds A down towards negative infinity / down to the previous integer (e.g., -1.6 becomes -2 and 1.6 becomes 1)

Args:
    a (double): 

Returns:
    int64:

#### f_interp_ease_in_out

X.f_interp_ease_in_out(a, b, alpha, exponent) -> double
Interpolate between A and B, applying an ease in/out function.  Exp controls the degree of the curve.

Args:
    a (double): 
    b (double): 
    alpha (double): 
    exponent (double): 

Returns:
    double:

#### f_interp_to

X.f_interp_to(current, target, delta_time, interp_speed) -> double
Tries to reach Target based on distance from Current position, giving a nice smooth feeling when tracking a position.

Args:
    current (double): Actual position
    target (double): Target position
    delta_time (double): Time since last tick
    interp_speed (double): Interpolation speed, if the speed given is 0, then jump to the target.

Returns:
    double: New interpolated position

#### f_interp_to_constant

X.f_interp_to_constant(current, target, delta_time, interp_speed) -> double
Tries to reach Target at a constant rate.

Args:
    current (double): Actual position
    target (double): Target position
    delta_time (double): Time since last tick
    interp_speed (double): Interpolation speed

Returns:
    double: New interpolated position

#### f_max

X.f_max(a, b) -> double
Returns the maximum value of A and B

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### f_min

X.f_min(a, b) -> double
Returns the minimum value of A and B

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### f_mod

X.f_mod(dividend, divisor) -> (int32, remainder=double)
Returns the number of times Divisor will go into Dividend (i.e., Dividend divided by Divisor), as well as the remainder

Args:
    dividend (double): 
    divisor (double): 

Returns:
    double: 

    remainder (double):

#### f_mod64

X.f_mod64(dividend, divisor) -> (int64, remainder=double)
Returns the number of times Divisor will go into Dividend (i.e., Dividend divided by Divisor), as well as the remainder

Args:
    dividend (double): 
    divisor (double): 

Returns:
    double: 

    remainder (double):

#### f_rand

deprecated: 'f_rand' was renamed to 'random_float'.

#### f_rand_from_stream

deprecated: 'f_rand_from_stream' was renamed to 'random_float_from_stream'.

#### f_rand_range

deprecated: 'f_rand_range' was renamed to 'random_float_in_range'.

#### f_rand_range_from_stream

deprecated: 'f_rand_range_from_stream' was renamed to 'random_float_in_range_from_stream'.

#### f_trunc

X.f_trunc(a) -> int32
Rounds A towards zero, truncating the fractional part (e.g., -1.6 becomes -1 and 1.6 becomes 1)

Args:
    a (double): 

Returns:
    int32:

#### f_trunc64

X.f_trunc64(a) -> int64
Rounds A towards zero, truncating the fractional part (e.g., -1.6 becomes -1 and 1.6 becomes 1)

Args:
    a (double): 

Returns:
    int64:

#### f_trunc_vector

X.f_trunc_vector(vector) -> IntVector
Rounds A to an integer with truncation towards zero for each element in a vector.  (e.g. -1.7 truncated to -1, 2.8 truncated to 2)

Args:
    vector (Vector): 

Returns:
    IntVector:

#### f_wrap

X.f_wrap(value, min=0.000000, max=1.000000) -> double
Returns Value wrapped from A and B (inclusive)

Args:
    value (double): 
    min (double): 
    max (double): 

Returns:
    double:

#### find_closest_point_on_line

X.find_closest_point_on_line(point, line_origin, line_direction) -> Vector
Find the closest point on an infinite line to a given point.

Args:
    point (Vector): Point for which we find the closest point on the line.
    line_origin (Vector): Point of reference on the line.
    line_direction (Vector): Direction of the line. Not required to be normalized.

Returns:
    Vector: The closest point on the line to the given point.

#### find_closest_point_on_segment

X.find_closest_point_on_segment(point, segment_start, segment_end) -> Vector
Find the closest point on a segment to a given point.

Args:
    point (Vector): Point for which we find the closest point on the segment.
    segment_start (Vector): Start of the segment.
    segment_end (Vector): End of the segment.

Returns:
    Vector: The closest point on the segment to the given point.

#### find_look_at_rotation

X.find_look_at_rotation(start, target) -> Rotator
Find a rotation for an object at Start location to point at Target location.

Args:
    start (Vector): 
    target (Vector): 

Returns:
    Rotator:

#### find_nearest_points_on_line_segments

X.find_nearest_points_on_line_segments(segment1_start, segment1_end, segment2_start, segment2_end) -> (segment1_point=Vector, segment2_point=Vector)
Find closest points between 2 segments.

Args:
    segment1_start (Vector): Start of the 1st segment.
    segment1_end (Vector): End of the 1st segment.
    segment2_start (Vector): Start of the 2nd segment.
    segment2_end (Vector): End of the 2nd segment.

Returns:
    tuple: 

    segment1_point (Vector): Closest point on segment 1 to segment 2.

    segment2_point (Vector): Closest point on segment 2 to segment 1.

#### find_relative_look_at_rotation

X.find_relative_look_at_rotation(start_transform, target_location) -> Rotator
Find a local rotation (range of [-180, 180]) for an object with StartTransform to point at TargetLocation.
Useful for getting LookAt Azimuth or Pawn Aim Offset.

Args:
    start_transform (Transform): 
    target_location (Vector): 

Returns:
    Rotator:

#### fixed_turn

X.fixed_turn(current, desired, delta_rate) -> float
Returns a new rotation component value

Args:
    current (float): is the current rotation value
    desired (float): is the desired rotation value
    delta_rate (float): is the rotation amount to apply

Returns:
    float: a new rotation component value clamped in the range (-360,360)

#### float_spring_interp

X.float_spring_interp(current, target, spring_state, stiffness, critical_damping_factor, delta_time, mass=1.000000, target_velocity_amount=1.000000, clamp=False, min_value=-1.000000, max_value=1.000000, initialize_from_target=False) -> (float, spring_state=FloatSpringState)
Uses a simple spring model to interpolate a float from Current to Target.

Args:
    current (float): Current value
    target (float): Target value
    spring_state (FloatSpringState): Data related to spring model (velocity, error, etc..) - Create a unique variable per spring
    stiffness (float): How stiff the spring model is (more stiffness means more oscillation around the target value)
    critical_damping_factor (float): How much damping to apply to the spring (0 means no damping, 1 means critically damped which means no oscillation)
    delta_time (float): Time difference since the last update
    mass (float): Multiplier that acts like mass on a spring
    target_velocity_amount (float): If 1 then the target velocity will be calculated and used, which results following the target more closely/without lag. Values down to zero (recommended when using this to smooth data) will progressively disable this effect.
    clamp (bool): Whether to use the Min/Max values to clamp the motion
    min_value (float): Clamps the minimum output value and cancels the velocity if it reaches this limit
    max_value (float): Clamps the maximum output value and cancels the velocity if it reaches this limit
    initialize_from_target (bool): If set then the current value will be set from the target on the first update

Returns:
    FloatSpringState: 

    spring_state (FloatSpringState): Data related to spring model (velocity, error, etc..) - Create a unique variable per spring

#### fraction

X.fraction(a) -> double
Returns the fractional part of a float.

Args:
    a (double): 

Returns:
    double:

#### from_days

X.from_days(days) -> Timespan
Returns a time span that represents the specified number of days

Args:
    days (float): 

Returns:
    Timespan:

#### from_hours

X.from_hours(hours) -> Timespan
Returns a time span that represents the specified number of hours

Args:
    hours (float): 

Returns:
    Timespan:

#### from_milliseconds

X.from_milliseconds(milliseconds) -> Timespan
Returns a time span that represents the specified number of milliseconds

Args:
    milliseconds (float): 

Returns:
    Timespan:

#### from_minutes

X.from_minutes(minutes) -> Timespan
Returns a time span that represents the specified number of minutes

Args:
    minutes (float): 

Returns:
    Timespan:

#### from_seconds

X.from_seconds(seconds) -> Timespan
Returns a time span that represents the specified number of seconds

Args:
    seconds (float): 

Returns:
    Timespan:

#### from_unix_timestamp

X.from_unix_timestamp(unix_time) -> DateTime
Returns the date from Unix time (seconds from midnight 1970-01-01)
see: ToUnixTimestamp

Args:
    unix_time (int64): Unix time (seconds from midnight 1970-01-01)

Returns:
    DateTime: Gregorian date and time.

#### get_abs2d

X.get_abs2d(a) -> Vector2D
Get a copy of this vector with absolute value of each component.

Args:
    a (Vector2D): 

Returns:
    Vector2D: A copy of this vector with absolute value of each component.

#### get_abs_max2d

X.get_abs_max2d(a) -> double
Get the maximum absolute value of the vector's components.

Args:
    a (Vector2D): 

Returns:
    double: The maximum absolute value of the vector's components.

#### get_axes

X.get_axes(a) -> (x=Vector, y=Vector, z=Vector)
Get the reference frame direction vectors (axes) described by this rotation

Args:
    a (Rotator): 

Returns:
    tuple: 

    x (Vector): 

    y (Vector): 

    z (Vector):

#### get_date

X.get_date(a) -> DateTime
Returns the date component of A

Args:
    a (DateTime): 

Returns:
    DateTime:

#### get_day

X.get_day(a) -> int32
Returns the day component of A (1 to 31)

Args:
    a (DateTime): 

Returns:
    int32:

#### get_day_of_year

X.get_day_of_year(a) -> int32
Returns the day of year of A

Args:
    a (DateTime): 

Returns:
    int32:

#### get_days

X.get_days(a) -> int32
Returns the days component of A

Args:
    a (Timespan): 

Returns:
    int32:

#### get_direction_unit_vector

X.get_direction_unit_vector(from_, to) -> Vector
Find the unit direction vector from one position to another or (0,0,0) if positions are the same.

Args:
    from_ (Vector): 
    to (Vector): 

Returns:
    Vector:

#### get_direction_vector

deprecated: 'get_direction_vector' was renamed to 'get_direction_unit_vector'.

#### get_duration

X.get_duration(a) -> Timespan
Returns the absolute value of A

Args:
    a (Timespan): 

Returns:
    Timespan:

#### get_forward_vector

X.get_forward_vector(rot) -> Vector
Rotate the world forward vector by the given rotation

Args:
    rot (Rotator): 

Returns:
    Vector:

#### get_hour

X.get_hour(a) -> int32
Returns the hour component of A (24h format)

Args:
    a (DateTime): 

Returns:
    int32:

#### get_hour12

X.get_hour12(a) -> int32
Returns the hour component of A (12h format)

Args:
    a (DateTime): 

Returns:
    int32:

#### get_hours

X.get_hours(a) -> int32
Returns the hours component of A

Args:
    a (Timespan): 

Returns:
    int32:

#### get_max2d

X.get_max2d(a) -> double
Get the maximum value of the vector's components.

Args:
    a (Vector2D): 

Returns:
    double: The maximum value of the vector's components.

#### get_max_element

X.get_max_element(a) -> double
Find the maximum element (X, Y or Z) of a vector

Args:
    a (Vector): 

Returns:
    double:

#### get_millisecond

X.get_millisecond(a) -> int32
Returns the millisecond component of A

Args:
    a (DateTime): 

Returns:
    int32:

#### get_milliseconds

X.get_milliseconds(a) -> int32
Returns the milliseconds component of A

Args:
    a (Timespan): 

Returns:
    int32:

#### get_min2d

X.get_min2d(a) -> double
Get the minimum value of the vector's components.

Args:
    a (Vector2D): 

Returns:
    double: The minimum value of the vector's components.

#### get_min_element

X.get_min_element(a) -> double
Find the minimum element (X, Y or Z) of a vector

Args:
    a (Vector): 

Returns:
    double:

#### get_minute

X.get_minute(a) -> int32
Returns the minute component of A

Args:
    a (DateTime): 

Returns:
    int32:

#### get_minutes

X.get_minutes(a) -> int32
Returns the minutes component of A

Args:
    a (Timespan): 

Returns:
    int32:

#### get_month

X.get_month(a) -> int32
Returns the month component of A

Args:
    a (DateTime): 

Returns:
    int32:

#### get_pi

X.get_pi() -> double
Returns the value of PI

Returns:
    double:

#### get_point_distance_to_line

X.get_point_distance_to_line(point, line_origin, line_direction) -> float
Find the distance from a point to the closest point on an infinite line.

Args:
    point (Vector): Point for which we find the distance to the closest point on the line.
    line_origin (Vector): Point of reference on the line.
    line_direction (Vector): Direction of the line. Not required to be normalized.

Returns:
    float: The distance from the given point to the closest point on the line.

#### get_point_distance_to_segment

X.get_point_distance_to_segment(point, segment_start, segment_end) -> float
Find the distance from a point to the closest point on a segment.

Args:
    point (Vector): Point for which we find the distance to the closest point on the segment.
    segment_start (Vector): Start of the segment.
    segment_end (Vector): End of the segment.

Returns:
    float: The distance from the given point to the closest point on the segment.

#### get_reflection_vector

X.get_reflection_vector(direction, surface_normal) -> Vector
Given a direction vector and a surface normal, returns the vector reflected across the surface normal.
Produces a result like shining a laser at a mirror!

Args:
    direction (Vector): Direction vector the ray is coming from.
    surface_normal (Vector): A normal of the surface the ray should be reflected on.

Returns:
    Vector: Reflected vector.

#### get_right_vector

X.get_right_vector(rot) -> Vector
Rotate the world right vector by the given rotation

Args:
    rot (Rotator): 

Returns:
    Vector:

#### get_rotated2d

X.get_rotated2d(a, angle_deg) -> Vector2D
Rotates around axis (0,0,1)

Args:
    a (Vector2D): 
    angle_deg (float): Angle to rotate (in degrees)

Returns:
    Vector2D: Rotated Vector

#### get_second

X.get_second(a) -> int32
Returns the second component of A

Args:
    a (DateTime): 

Returns:
    int32:

#### get_seconds

X.get_seconds(a) -> int32
Returns the seconds component of A

Args:
    a (Timespan): 

Returns:
    int32:

#### get_slope_degree_angles

X.get_slope_degree_angles(my_right_y_axis, floor_normal, up_vector) -> (out_slope_pitch_degree_angle=float, out_slope_roll_degree_angle=float)
Returns Slope Pitch and Roll angles in degrees based on the following information:
outparam: OutSlopePitchDegreeAngle    Slope Pitch angle (degrees)
outparam: OutSlopeRollDegreeAngle             Slope Roll angle (degrees)

Args:
    my_right_y_axis (Vector): Right (Y) direction unit vector of Actor standing on Slope.
    floor_normal (Vector): Floor Normal (unit) vector.
    up_vector (Vector): UpVector of reference frame.

Returns:
    tuple: 

    out_slope_pitch_degree_angle (float): 

    out_slope_roll_degree_angle (float):

#### get_tau

X.get_tau() -> double
Returns the value of TAU (= 2 * PI)

Returns:
    double:

#### get_time_of_day

X.get_time_of_day(a) -> Timespan
Returns the time elapsed since midnight of A

Args:
    a (DateTime): 

Returns:
    Timespan:

#### get_total_days

X.get_total_days(a) -> float
Returns the total number of days in A

Args:
    a (Timespan): 

Returns:
    float:

#### get_total_hours

X.get_total_hours(a) -> float
Returns the total number of hours in A

Args:
    a (Timespan): 

Returns:
    float:

#### get_total_milliseconds

X.get_total_milliseconds(a) -> float
Returns the total number of milliseconds in A

Args:
    a (Timespan): 

Returns:
    float:

#### get_total_minutes

X.get_total_minutes(a) -> float
Returns the total number of minutes in A

Args:
    a (Timespan): 

Returns:
    float:

#### get_total_seconds

X.get_total_seconds(a) -> float
Returns the total number of seconds in A

Args:
    a (Timespan): 

Returns:
    float:

#### get_up_vector

X.get_up_vector(rot) -> Vector
Rotate the world up vector by the given rotation

Args:
    rot (Rotator): 

Returns:
    Vector:

#### get_vector_array_average

X.get_vector_array_average(vectors) -> Vector
Find the average of an array of vectors

Args:
    vectors (Array[Vector]): 

Returns:
    Vector:

#### get_year

X.get_year(a) -> int32
Returns the year component of A

Args:
    a (DateTime): 

Returns:
    int32:

#### greater_byte_byte

X.greater_byte_byte(a, b) -> bool
Returns true if A is greater than B (A > B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    bool:

#### greater_date_time_date_time

X.greater_date_time_date_time(a, b) -> bool
Returns true if A is greater than B (A > B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    bool:

#### greater_double_double

X.greater_double_double(a, b) -> bool
Returns true if A is greater than B (A > B)

Args:
    a (double): 
    b (double): 

Returns:
    bool:

#### greater_equal_byte_byte

X.greater_equal_byte_byte(a, b) -> bool
Returns true if A is greater than or equal to B (A >= B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    bool:

#### greater_equal_date_time_date_time

X.greater_equal_date_time_date_time(a, b) -> bool
Returns true if A is greater than or equal to B (A >= B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    bool:

#### greater_equal_double_double

X.greater_equal_double_double(a, b) -> bool
Returns true if A is greater than or equal to B (A >= B)

Args:
    a (double): 
    b (double): 

Returns:
    bool:

#### greater_equal_float_float

deprecated: 'greater_equal_float_float' was renamed to 'greater_equal_double_double'.

#### greater_equal_int64_int64

X.greater_equal_int64_int64(a, b) -> bool
Returns true if A is greater than or equal to B (A >= B)

Args:
    a (int64): 
    b (int64): 

Returns:
    bool:

#### greater_equal_int_int

X.greater_equal_int_int(a, b) -> bool
Returns true if A is greater than or equal to B (A >= B)

Args:
    a (int32): 
    b (int32): 

Returns:
    bool:

#### greater_equal_timespan_timespan

X.greater_equal_timespan_timespan(a, b) -> bool
Returns true if A is greater than or equal to B (A >= B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    bool:

#### greater_float_float

deprecated: 'greater_float_float' was renamed to 'greater_double_double'.

#### greater_greater_vector_rotator

X.greater_greater_vector_rotator(a, b) -> Vector
Returns result of vector A rotated by Rotator B

Args:
    a (Vector): 
    b (Rotator): 

Returns:
    Vector:

#### greater_int64_int64

X.greater_int64_int64(a, b) -> bool
Returns true if A is greater than B (A > B)

Args:
    a (int64): 
    b (int64): 

Returns:
    bool:

#### greater_int_int

X.greater_int_int(a, b) -> bool
Returns true if A is greater than B (A > B)

Args:
    a (int32): 
    b (int32): 

Returns:
    bool:

#### greater_timespan_timespan

X.greater_timespan_timespan(a, b) -> bool
Returns true if A is greater than B (A > B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    bool:

#### grid_snap_float

X.grid_snap_float(location, grid_size) -> double
Snaps a value to the nearest grid multiple. E.g.,
            Location = 5.1, GridSize = 10.0 : return value = 10.0
If GridSize is 0 Location is returned
if GridSize is very small precision issues may occur.

Args:
    location (double): 
    grid_size (double): 

Returns:
    double:

#### hsv_to_rgb

X.hsv_to_rgb(h, s, v, a=1.000000) -> LinearColor
Make a color from individual color components (HSV space; Hue is [0..360) while Saturation and Value are 0..1)

Args:
    h (float): 
    s (float): 
    v (float): 
    a (float): 

Returns:
    LinearColor:

#### hsv_to_rgb_linear

X.hsv_to_rgb_linear(hsv) -> LinearColor
Converts a HSV linear color (where H is in R, S is in G, and V is in B) to linear RGB

Args:
    hsv (LinearColor): 

Returns:
    LinearColor:

#### hsv_to_rgb_vector

X.hsv_to_rgb_vector(hsv) -> LinearColor
Converts a HSV linear color (where H is in R (0..360), S is in G (0..1), and V is in B (0..1)) to RGB

Args:
    hsv (LinearColor): 

Returns:
    LinearColor: 

    rgb (LinearColor):

#### hypotenuse

X.hypotenuse(width, height) -> double
Returns the hypotenuse of a right-angled triangle given the width and height.

Args:
    width (double): 
    height (double): 

Returns:
    double:

#### in_range_float_float

X.in_range_float_float(value, min=0.000000, max=1.000000, inclusive_min=True, inclusive_max=True) -> bool
Returns true if value is between Min and Max (V >= Min && V <= Max)
If InclusiveMin is true, value needs to be equal or larger than Min, else it needs to be larger
If InclusiveMax is true, value needs to be smaller or equal than Max, else it needs to be smaller

Args:
    value (double): 
    min (double): 
    max (double): 
    inclusive_min (bool): 
    inclusive_max (bool): 

Returns:
    bool:

#### in_range_int64_int64

X.in_range_int64_int64(value, min=0, max=10, inclusive_min=True, inclusive_max=True) -> bool
Returns true if value is between Min and Max (V >= Min && V <= Max)
If InclusiveMin is true, value needs to be equal or larger than Min, else it needs to be larger
If InclusiveMax is true, value needs to be smaller or equal than Max, else it needs to be smaller

Args:
    value (int64): 
    min (int64): 
    max (int64): 
    inclusive_min (bool): 
    inclusive_max (bool): 

Returns:
    bool:

#### in_range_int_int

X.in_range_int_int(value, min=0, max=10, inclusive_min=True, inclusive_max=True) -> bool
Returns true if value is between Min and Max (V >= Min && V <= Max)
If InclusiveMin is true, value needs to be equal or larger than Min, else it needs to be larger
If InclusiveMax is true, value needs to be smaller or equal than Max, else it needs to be smaller

Args:
    value (int32): 
    min (int32): 
    max (int32): 
    inclusive_min (bool): 
    inclusive_max (bool): 

Returns:
    bool:

#### inverse_lerp

deprecated: 'inverse_lerp' was renamed to 'normalize_to_range'.

#### inverse_transform_direction

X.inverse_transform_direction(t, direction) -> Vector
Transform a direction vector by the inverse of the supplied transform - will not change its length.
For example, if T was an object's transform, this would transform a direction from world space to local space.

Args:
    t (Transform): 
    direction (Vector): 

Returns:
    Vector:

#### inverse_transform_location

X.inverse_transform_location(t, location) -> Vector
Transform a position by the inverse of the supplied transform.
For example, if T was an object's transform, this would transform a position from world space to local space.

Args:
    t (Transform): 
    location (Vector): 

Returns:
    Vector:

#### inverse_transform_position

deprecated: 'inverse_transform_position' was renamed to 'inverse_transform_location'.

#### inverse_transform_rotation

X.inverse_transform_rotation(t, rotation) -> Rotator
Transform a rotator by the inverse of the supplied transform.
For example, if T was an object's transform, this would transform a rotation from world space to local space.

Args:
    t (Transform): 
    rotation (Rotator): 

Returns:
    Rotator:

#### invert_transform

X.invert_transform(t) -> Transform
Returns the inverse of the given transform T.

Example: Given a LocalToWorld transform, WorldToLocal will be returned.

Args:
    t (Transform): The transform you wish to invert

Returns:
    Transform: The inverse of T.

#### is_afternoon

X.is_afternoon(a) -> bool
Returns whether A's time is in the afternoon

Args:
    a (DateTime): 

Returns:
    bool:

#### is_leap_year

X.is_leap_year(year) -> bool
Returns whether given year is a leap year

Args:
    year (int32): 

Returns:
    bool:

#### is_morning

X.is_morning(a) -> bool
Returns whether A's time is in the morning

Args:
    a (DateTime): 

Returns:
    bool:

#### is_nearly_zero2d

X.is_nearly_zero2d(a, tolerance=0.000100) -> bool
Checks whether vector is near to zero within a specified tolerance.

Args:
    a (Vector2D): 
    tolerance (float): Error tolerance.

Returns:
    bool: true if vector is in tolerance to zero, otherwise false.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_point_in_box

X.is_point_in_box(point, box_origin, box_extent) -> bool
Determines whether the given point is in a box. Includes points on the box.

Args:
    point (Vector): Point to test
    box_origin (Vector): Origin of the box
    box_extent (Vector): Extents of the box (distance in each axis from origin)

Returns:
    bool: Whether the point is in the box.

#### is_point_in_box_box

X.is_point_in_box_box(point, box) -> bool
Determines whether the given point is in a box. Includes points on the box.

Args:
    point (Vector): Point to test
    box (Box): Box to test against

Returns:
    bool: Whether the point is in the box.

#### is_point_in_box_with_transform

X.is_point_in_box_with_transform(point, box_world_transform, box_extent) -> bool
Determines whether a given point is in a box with a given transform. Includes points on the box.

Args:
    point (Vector): Point to test
    box_world_transform (Transform): Component-to-World transform of the box.
    box_extent (Vector): Extents of the box (distance in each axis from origin), in component space.

Returns:
    bool: Whether the point is in the box.

#### is_point_in_box_with_transform_box

X.is_point_in_box_with_transform_box(point, box_world_transform, box_extent) -> bool
Determines whether a given point is in a box with a given transform. Includes points on the box.

Args:
    point (Vector): Point to test
    box_world_transform (Transform): Component-to-World transform of the box.
    box_extent (Box): 

Returns:
    bool: Whether the point is in the box.

#### is_zero2d

X.is_zero2d(a) -> bool
Checks whether all components of the vector are exactly zero.

Args:
    a (Vector2D): 

Returns:
    bool: true if vector is exactly zero, otherwise false.

#### lerp

X.lerp(a, b, alpha) -> double
Linearly interpolates between A and B based on Alpha (100% of A when Alpha=0 and 100% of B when Alpha=1)

Args:
    a (double): 
    b (double): 
    alpha (double): 

Returns:
    double:

#### less_byte_byte

X.less_byte_byte(a, b) -> bool
Returns true if A is less than B (A < B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    bool:

#### less_date_time_date_time

X.less_date_time_date_time(a, b) -> bool
Returns true if A is less than B (A < B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    bool:

#### less_double_double

X.less_double_double(a, b) -> bool
Returns true if A is Less than B (A < B)

Args:
    a (double): 
    b (double): 

Returns:
    bool:

#### less_equal_byte_byte

X.less_equal_byte_byte(a, b) -> bool
Returns true if A is less than or equal to B (A <= B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    bool:

#### less_equal_date_time_date_time

X.less_equal_date_time_date_time(a, b) -> bool
Returns true if A is less than or equal to B (A <= B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    bool:

#### less_equal_double_double

X.less_equal_double_double(a, b) -> bool
Returns true if A is Less than or equal to B (A <= B)

Args:
    a (double): 
    b (double): 

Returns:
    bool:

#### less_equal_float_float

deprecated: 'less_equal_float_float' was renamed to 'less_equal_double_double'.

#### less_equal_int64_int64

X.less_equal_int64_int64(a, b) -> bool
Returns true if A is less than or equal to B (A <= B)

Args:
    a (int64): 
    b (int64): 

Returns:
    bool:

#### less_equal_int_int

X.less_equal_int_int(a, b) -> bool
Returns true if A is less than or equal to B (A <= B)

Args:
    a (int32): 
    b (int32): 

Returns:
    bool:

#### less_equal_timespan_timespan

X.less_equal_timespan_timespan(a, b) -> bool
Returns true if A is less than or equal to B (A <= B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    bool:

#### less_float_float

deprecated: 'less_float_float' was renamed to 'less_double_double'.

#### less_int64_int64

X.less_int64_int64(a, b) -> bool
Returns true if A is less than B (A < B)

Args:
    a (int64): 
    b (int64): 

Returns:
    bool:

#### less_int_int

X.less_int_int(a, b) -> bool
Returns true if A is less than B (A < B)

Args:
    a (int32): 
    b (int32): 

Returns:
    bool:

#### less_less_vector_rotator

X.less_less_vector_rotator(a, b) -> Vector
Returns result of vector A rotated by the inverse of Rotator B

Args:
    a (Vector): 
    b (Rotator): 

Returns:
    Vector:

#### less_timespan_timespan

X.less_timespan_timespan(a, b) -> bool
Returns true if A is less than B (A < B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    bool:

#### line_plane_intersection

X.line_plane_intersection(line_start, line_end, a_plane) -> (t=float, intersection=Vector) or None
Computes the intersection point between a line and a plane.

Args:
    line_start (Vector): 
    line_end (Vector): 
    a_plane (Plane): 

Returns:
    tuple or None: True if the intersection test was successful.

    t (float): The t of the intersection between the line and the plane

    intersection (Vector): The point of intersection between the line and the plane

#### line_plane_intersection_origin_normal

X.line_plane_intersection_origin_normal(line_start, line_end, plane_origin, plane_normal) -> (t=float, intersection=Vector) or None
Computes the intersection point between a line and a plane.

Args:
    line_start (Vector): 
    line_end (Vector): 
    plane_origin (Vector): 
    plane_normal (Vector): 

Returns:
    tuple or None: True if the intersection test was successful.

    t (float): The t of the intersection between the line and the plane

    intersection (Vector): The point of intersection between the line and the plane

#### linear_color_desaturated

X.linear_color_desaturated(color, desaturation) -> LinearColor
Returns a desaturated color, with 0 meaning no desaturation and 1 == full desaturation

Args:
    color (LinearColor): 
    desaturation (float): 

Returns:
    LinearColor: Desaturated color

#### linear_color_distance

X.linear_color_distance(c1, c2) -> float
Euclidean distance between two color points.

Args:
    c1 (LinearColor): 
    c2 (LinearColor): 

Returns:
    float:

#### linear_color_get_luminance

X.linear_color_get_luminance(color) -> float
Returns the perceived brightness of a color on a display taking into account the impact on the human eye per color channel: green > red > blue.

Args:
    color (LinearColor): 

Returns:
    float:

#### linear_color_get_max

X.linear_color_get_max(color) -> float
Returns the maximum color channel value in this color structure

Args:
    color (LinearColor): 

Returns:
    float: The maximum color channel value

#### linear_color_get_min

X.linear_color_get_min(color) -> float
Returns the minimum color channel value in this color structure

Args:
    color (LinearColor): 

Returns:
    float: The minimum color channel value

#### linear_color_is_near_equal

X.linear_color_is_near_equal(a, b, tolerance=0.000100) -> bool
Returns true if linear color A is equal to linear color B (A == B) within a specified error tolerance

Args:
    a (LinearColor): 
    b (LinearColor): 
    tolerance (float): 

Returns:
    bool:

#### linear_color_lerp

X.linear_color_lerp(a, b, alpha) -> LinearColor
Linearly interpolates between A and B based on Alpha (100% of A when Alpha=0 and 100% of B when Alpha=1)

Args:
    a (LinearColor): 
    b (LinearColor): 
    alpha (float): 

Returns:
    LinearColor:

#### linear_color_lerp_using_hsv

X.linear_color_lerp_using_hsv(a, b, alpha) -> LinearColor
Linearly interpolates between two colors by the specified Alpha amount (100% of A when Alpha=0 and 100% of B when Alpha=1).  The interpolation is performed in HSV color space taking the shortest path to the new color's hue.  This can give better results than a normal lerp, but is much more expensive.  The incoming colors are in RGB space, and the output color will be RGB.  The alpha value will also be interpolated.

Args:
    a (LinearColor): The color and alpha to interpolate from as linear RGBA
    b (LinearColor): The color and alpha to interpolate to as linear RGBA
    alpha (float): Scalar interpolation amount (usually between 0.0 and 1.0 inclusive)

Returns:
    LinearColor: The interpolated color in linear RGB space along with the interpolated alpha value

#### linear_color_quantize

X.linear_color_quantize(color) -> Color
Quantizes the linear color and returns the result as an 8-bit color.  This bypasses the SRGB conversion.
deprecated: Use LinearColor_QuantizeRound instead for correct color conversion.

Args:
    color (LinearColor): 

Returns:
    Color:

#### linear_color_quantize_round

X.linear_color_quantize_round(color) -> Color
Quantizes the linear color with rounding and returns the result as an 8-bit color.  This bypasses the SRGB conversion.

Args:
    color (LinearColor): 

Returns:
    Color:

#### linear_color_set

X.linear_color_set(out_color, color) -> LinearColor
Assign contents of InColor

Args:
    out_color (LinearColor): 
    color (LinearColor): 

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_set_from_hsv

X.linear_color_set_from_hsv(out_color, h, s, v, a=1.000000) -> LinearColor
Assigns an HSV color to a linear space RGB color

Args:
    out_color (LinearColor): 
    h (float): 
    s (float): 
    v (float): 
    a (float): 

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_set_from_pow22

X.linear_color_set_from_pow22(out_color, color) -> LinearColor
Assigns an FColor coming from an observed Pow(1/2.2) output, into a linear color.

Args:
    out_color (LinearColor): 
    color (Color): The Pow(1/2.2) color that needs to be converted into linear space.

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_set_from_srgb

X.linear_color_set_from_srgb(out_color, srgb) -> LinearColor
Assigns an FColor coming from an observed sRGB output, into a linear color.

Args:
    out_color (LinearColor): 
    srgb (Color): The sRGB color that needs to be converted into linear space.

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_set_random_hue

X.linear_color_set_random_hue(out_color) -> LinearColor
Sets to a random color. Choses a quite nice color based on a random hue.

Args:
    out_color (LinearColor): 

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_set_rgba

X.linear_color_set_rgba(out_color, r, g, b, a=1.000000) -> LinearColor
Assign individual linear RGBA components.

Args:
    out_color (LinearColor): 
    r (float): 
    g (float): 
    b (float): 
    a (float): 

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_set_temperature

X.linear_color_set_temperature(out_color, temperature) -> LinearColor
Converts temperature in Kelvins of a black body radiator to RGB chromaticity.

Args:
    out_color (LinearColor): 
    temperature (float): 

Returns:
    LinearColor: 

    out_color (LinearColor):

#### linear_color_to_new_opacity

X.linear_color_to_new_opacity(color, opacity) -> LinearColor
Returns a copy of this color using the specified opacity/alpha.

Args:
    color (LinearColor): 
    opacity (float): 

Returns:
    LinearColor:

#### linear_color_to_rgbe

X.linear_color_to_rgbe(linear_color) -> Color
Converts from linear to 8-bit RGBE as outlined in Gregory Ward's Real Pixels article, Graphics Gems II, page 80.

Args:
    linear_color (LinearColor): 

Returns:
    Color:

#### log

X.log(a, base=1.000000) -> double
Returns log of A base B (if B^R == A, returns R)

Args:
    a (double): 
    base (double): 

Returns:
    double:

#### loge

X.loge(a) -> double
Returns natural log of A (if e^R == A, returns R)

Args:
    a (double): 

Returns:
    double:

#### make_plane_from_point_and_normal

X.make_plane_from_point_and_normal(point, normal) -> Plane
Creates a plane with a facing direction of Normal at the given Point

Args:
    point (Vector): A point on the plane
    normal (Vector): The Normal of the plane at Point

Returns:
    Plane: Plane instance

#### make_pulsating_value

X.make_pulsating_value(current_time, pulses_per_second=1.000000, phase=0.000000) -> float
Simple function to create a pulsating scalar value

Args:
    current_time (float): Current absolute time
    pulses_per_second (float): How many full pulses per second?
    phase (float): Optional phase amount, between 0.0 and 1.0 (to synchronize pulses)

Returns:
    float: Pulsating value (0.0-1.0)

#### make_relative_transform

X.make_relative_transform(a, relative_to) -> Transform
Computes a relative transform of one transform compared to another.

Example: ChildOffset = MakeRelativeTransform(Child.GetActorTransform(), Parent.GetActorTransform())
This computes the relative transform of the Child from the Parent.

Args:
    a (Transform): The object's transform
    relative_to (Transform): The transform the result is relative to (in the same space as A)

Returns:
    Transform: The new relative transform

#### make_rot_from_x

X.make_rot_from_x(x) -> Rotator
Builds a rotator given only a XAxis. Y and Z are unspecified but will be orthonormal. XAxis need not be normalized.

Args:
    x (Vector): 

Returns:
    Rotator:

#### make_rot_from_xy

X.make_rot_from_xy(x, y) -> Rotator
Builds a matrix with given X and Y axes. X will remain fixed, Y may be changed minimally to enforce orthogonality. Z will be computed. Inputs need not be normalized.

Args:
    x (Vector): 
    y (Vector): 

Returns:
    Rotator:

#### make_rot_from_xz

X.make_rot_from_xz(x, z) -> Rotator
Builds a matrix with given X and Z axes. X will remain fixed, Z may be changed minimally to enforce orthogonality. Y will be computed. Inputs need not be normalized.

Args:
    x (Vector): 
    z (Vector): 

Returns:
    Rotator:

#### make_rot_from_y

X.make_rot_from_y(y) -> Rotator
Builds a rotation matrix given only a YAxis. X and Z are unspecified but will be orthonormal. YAxis need not be normalized.

Args:
    y (Vector): 

Returns:
    Rotator:

#### make_rot_from_yx

X.make_rot_from_yx(y, x) -> Rotator
Builds a matrix with given Y and X axes. Y will remain fixed, X may be changed minimally to enforce orthogonality. Z will be computed. Inputs need not be normalized.

Args:
    y (Vector): 
    x (Vector): 

Returns:
    Rotator:

#### make_rot_from_yz

X.make_rot_from_yz(y, z) -> Rotator
Builds a matrix with given Y and Z axes. Y will remain fixed, Z may be changed minimally to enforce orthogonality. X will be computed. Inputs need not be normalized.

Args:
    y (Vector): 
    z (Vector): 

Returns:
    Rotator:

#### make_rot_from_z

X.make_rot_from_z(z) -> Rotator
Builds a rotation matrix given only a ZAxis. X and Y are unspecified but will be orthonormal. ZAxis need not be normalized.

Args:
    z (Vector): 

Returns:
    Rotator:

#### make_rot_from_zx

X.make_rot_from_zx(z, x) -> Rotator
Builds a matrix with given Z and X axes. Z will remain fixed, X may be changed minimally to enforce orthogonality. Y will be computed. Inputs need not be normalized.

Args:
    z (Vector): 
    x (Vector): 

Returns:
    Rotator:

#### make_rot_from_zy

X.make_rot_from_zy(z, y) -> Rotator
Builds a matrix with given Z and Y axes. Z will remain fixed, Y may be changed minimally to enforce orthogonality. X will be computed. Inputs need not be normalized.

Args:
    z (Vector): 
    y (Vector): 

Returns:
    Rotator:

#### make_rotation_from_axes

X.make_rotation_from_axes(forward, right, up) -> Rotator
Build a reference frame from three axes

Args:
    forward (Vector): 
    right (Vector): 
    up (Vector): 

Returns:
    Rotator:

#### map_range

deprecated: 'map_range' was renamed to 'map_range_unclamped'.

#### map_range_clamped

X.map_range_clamped(value, range_a, range_b, out_range_a, out_range_b) -> double
Returns Value mapped from one range into another where the Value is clamped to the Input Range.  (e.g. 0.5 normalized from the range 0->1 to 0->50 would result in 25)

Args:
    value (double): 
    range_a (double): 
    range_b (double): 
    out_range_a (double): 
    out_range_b (double): 

Returns:
    double:

#### map_range_unclamped

X.map_range_unclamped(value, range_a, range_b, out_range_a, out_range_b) -> double
Returns Value mapped from one range into another.  (e.g. 20 normalized from the range 10->50 to 20->40 would result in 25)

Args:
    value (double): 
    range_a (double): 
    range_b (double): 
    out_range_a (double): 
    out_range_b (double): 

Returns:
    double:

#### matrix_apply_scale

X.matrix_apply_scale(m, scale) -> Matrix
Apply Scale to this matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    scale (float): 

Returns:
    Matrix:

#### matrix_concatenate_translation

X.matrix_concatenate_translation(m, translation) -> Matrix
Returns a matrix with an additional translation concatenated.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    translation (Vector): 

Returns:
    Matrix:

#### matrix_contains_na_n

X.matrix_contains_na_n(m) -> bool
Returns true if any element of this matrix is NaN

Args:
    m (Matrix): 

Returns:
    bool:

#### matrix_get_column

X.matrix_get_column(m, column) -> Vector
get a column of this matrix

Args:
    m (Matrix): 
    column (MatrixColumns): 

Returns:
    Vector: vector of the column

#### matrix_get_determinant

X.matrix_get_determinant(m) -> float


Args:
    m (Matrix): 

Returns:
    float: determinant of this matrix.

#### matrix_get_frustum_bottom_plane

X.matrix_get_frustum_bottom_plane(m) -> Plane or None
Get the bottom plane of the Frustum of this matrix
(Assumes Matrix represents a View Projection Matrix)

Args:
    m (Matrix): 

Returns:
    Plane or None: 

    out_plane (Plane): the bottom plane of the Frustum of this matrix

#### matrix_get_frustum_far_plane

X.matrix_get_frustum_far_plane(m) -> Plane or None
Get the far plane of the Frustum of this matrix
(Assumes Matrix represents a View Projection Matrix)

Args:
    m (Matrix): 

Returns:
    Plane or None: 

    out_plane (Plane): the far plane of the Frustum of this matrix

#### matrix_get_frustum_left_plane

X.matrix_get_frustum_left_plane(m) -> Plane or None
Get the left plane of the Frustum of this matrix
(Assumes Matrix represents a View Projection Matrix)

Args:
    m (Matrix): 

Returns:
    Plane or None: 

    out_plane (Plane): the left plane of the Frustum of this matrix

#### matrix_get_frustum_near_plane

X.matrix_get_frustum_near_plane(m) -> Plane or None
Get the near plane of the Frustum of this matrix
(Assumes Matrix represents a View Projection Matrix)

Args:
    m (Matrix): 

Returns:
    Plane or None: 

    out_plane (Plane): the near plane of the Frustum of this matrix

#### matrix_get_frustum_right_plane

X.matrix_get_frustum_right_plane(m) -> Plane or None
Get the right plane of the Frustum of this matrix
(Assumes Matrix represents a View Projection Matrix)

Args:
    m (Matrix): 

Returns:
    Plane or None: 

    out_plane (Plane): the right plane of the Frustum of this matrix

#### matrix_get_frustum_top_plane

X.matrix_get_frustum_top_plane(m) -> Plane or None
Get the top plane of the Frustum of this matrix
(Assumes Matrix represents a View Projection Matrix)

Args:
    m (Matrix): 

Returns:
    Plane or None: 

    out_plane (Plane): the top plane of the Frustum of this matrix

#### matrix_get_inverse

X.matrix_get_inverse(m) -> Matrix
Get the inverse of the Matrix. Handles nil matrices.

Args:
    m (Matrix): 

Returns:
    Matrix:

#### matrix_get_matrix_without_scale

X.matrix_get_matrix_without_scale(m, tolerance=0.000000) -> Matrix
Returns matrix after RemoveScaling with error Tolerance
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    tolerance (float): 

Returns:
    Matrix:

#### matrix_get_maximum_axis_scale

X.matrix_get_maximum_axis_scale(m) -> float


Args:
    m (Matrix): 

Returns:
    float: the maximum magnitude of any row of the matrix. (Assumes Matrix represents a transform)

#### matrix_get_origin

X.matrix_get_origin(matrix) -> Vector
Get the origin of the co-ordinate system
(Assumes Matrix represents a transform)

Args:
    matrix (Matrix): 

Returns:
    Vector: co-ordinate system origin

#### matrix_get_rot_determinant

X.matrix_get_rot_determinant(m) -> float


Args:
    m (Matrix): 

Returns:
    float: the determinant of rotation 3x3 matrix (Assumes Top Left 3x3 Submatrix represents a Rotation)

#### matrix_get_rotator

X.matrix_get_rotator(m) -> Rotator
Get the rotator representation of this matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 

Returns:
    Rotator: rotator representation of this matrix

#### matrix_get_scale_vector

X.matrix_get_scale_vector(m, tolerance=0.000000) -> Vector
return a 3D scale vector calculated from this matrix (where each component is the magnitude of a row vector) with error Tolerance.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    tolerance (float): 

Returns:
    Vector:

#### matrix_get_scaled_axes

X.matrix_get_scaled_axes(m) -> (x=Vector, y=Vector, z=Vector)
get axes of this matrix scaled by the scale of the matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 

Returns:
    tuple: 

    x (Vector): axes returned to this param

    y (Vector): axes returned to this param

    z (Vector): axes returned to this param

#### matrix_get_scaled_axis

X.matrix_get_scaled_axis(m, axis) -> Vector
get axis of this matrix scaled by the scale of the matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    axis (AxisType): 

Returns:
    Vector: vector of the axis

#### matrix_get_transpose_adjoint

X.matrix_get_transpose_adjoint(m) -> Matrix
Get the Transose Adjoint of the Matrix.

Args:
    m (Matrix): 

Returns:
    Matrix:

#### matrix_get_transposed

X.matrix_get_transposed(m) -> Matrix
Transpose.

Args:
    m (Matrix): 

Returns:
    Matrix:

#### matrix_get_unit_axes

X.matrix_get_unit_axes(m) -> (x=Vector, y=Vector, z=Vector)
get unit length axes of this matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 

Returns:
    tuple: 

    x (Vector): axes returned to this param

    y (Vector): axes returned to this param

    z (Vector): axes returned to this param

#### matrix_get_unit_axis

X.matrix_get_unit_axis(m, axis) -> Vector
get unit length axis of this matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    axis (AxisType): 

Returns:
    Vector: vector of the axis

#### matrix_inverse_transform_position

X.matrix_inverse_transform_position(m, v) -> Vector
Inverts the matrix and then transforms V - correctly handles scaling in this matrix.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    v (Vector): 

Returns:
    Vector:

#### matrix_inverse_transform_vector

X.matrix_inverse_transform_vector(m, v) -> Vector
Transform a direction vector by the inverse of this matrix - will not take into account translation part.
If you want to transform a surface normal (or plane) and correctly account for non-uniform scaling you should use TransformByUsingAdjointT with adjoint of matrix inverse.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    v (Vector): 

Returns:
    Vector:

#### matrix_mirror

X.matrix_mirror(m, mirror_axis, flip_axis) -> Matrix
Utility for mirroring this transform across a certain plane, and flipping one of the axis as well.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    mirror_axis (AxisType): 
    flip_axis (AxisType): 

Returns:
    Matrix:

#### matrix_remove_scaling

X.matrix_remove_scaling(m, tolerance=0.000000) -> Matrix
Remove any scaling from this matrix (ie magnitude of each row is 1) with error Tolerance
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    tolerance (float): 

Returns:
    Matrix: 

    m (Matrix):

#### matrix_remove_translation

X.matrix_remove_translation(m) -> Matrix
Remove any translation from this matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 

Returns:
    Matrix:

#### matrix_scale_translation

X.matrix_scale_translation(m, scale3d) -> Matrix
Scale the translation part of the matrix by the supplied vector.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    scale3d (Vector): 

Returns:
    Matrix:

#### matrix_set_axis

X.matrix_set_axis(m, axis, axis_vector) -> Matrix
set an axis of this matrix
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    axis (AxisType): vector of the axis
    axis_vector (Vector): 

Returns:
    Matrix: 

    m (Matrix):

#### matrix_set_column

X.matrix_set_column(m, column, value) -> Matrix
Matrix Set Column

Args:
    m (Matrix): 
    column (MatrixColumns): 
    value (Vector): 

Returns:
    Matrix: 

    m (Matrix):

#### matrix_set_origin

X.matrix_set_origin(m, new_origin) -> Matrix
Set the origin of the coordinate system to the given vector
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    new_origin (Vector): 

Returns:
    Matrix: 

    m (Matrix):

#### matrix_to_quat

X.matrix_to_quat(m) -> Quat
Transform a rotation matrix into a quaternion.
(Assumes Matrix represents a transform)
warning: rotation part will need to be unit length for this to be right!

Args:
    m (Matrix): 

Returns:
    Quat:

#### matrix_transform_position

X.matrix_transform_position(m, v) -> Vector4
Transform a location - will take into account translation part of the FMatrix.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    v (Vector): 

Returns:
    Vector4:

#### matrix_transform_vector

X.matrix_transform_vector(m, v) -> Vector4
Transform a direction vector - will not take into account translation part of the FMatrix.
If you want to transform a surface normal (or plane) and correctly account for non-uniform scaling you should use TransformByUsingAdjointT.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    v (Vector): 

Returns:
    Vector4:

#### matrix_transform_vector4

X.matrix_transform_vector4(m, v) -> Vector4
Transform a vector by the matrix.
(Assumes Matrix represents a transform)

Args:
    m (Matrix): 
    v (Vector4): 

Returns:
    Vector4:

#### max

X.max(a, b) -> int32
Returns the maximum value of A and B

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### max_int64

X.max_int64(a, b) -> int64
Returns the maximum value of A and B

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### max_of_byte_array

X.max_of_byte_array(byte_array) -> (index_of_max_value=int32, max_value=uint8)
Returns max of all array entries and the index at which it was found. Returns value of 0 and index of -1 if the supplied array is empty.

Args:
    byte_array (Array[uint8]): 

Returns:
    tuple: 

    index_of_max_value (int32): 

    max_value (uint8):

#### max_of_float_array

X.max_of_float_array(float_array) -> (index_of_max_value=int32, max_value=float)
Returns max of all array entries and the index at which it was found. Returns value of 0 and index of -1 if the supplied array is empty.

Args:
    float_array (Array[float]): 

Returns:
    tuple: 

    index_of_max_value (int32): 

    max_value (float):

#### max_of_int_array

X.max_of_int_array(int_array) -> (index_of_max_value=int32, max_value=int32)
Returns max of all array entries and the index at which it was found. Returns value of 0 and index of -1 if the supplied array is empty.

Args:
    int_array (Array[int32]): 

Returns:
    tuple: 

    index_of_max_value (int32): 

    max_value (int32):

#### median_of_int_array

X.median_of_int_array(int_array) -> float
Returns median of all array entries. Returns value of 0 if the supplied array is empty.

Args:
    int_array (Array[int32]): 

Returns:
    float: 

    median_value (float):

#### min

X.min(a, b) -> int32
Returns the minimum value of A and B

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### min_area_rectangle

X.min_area_rectangle(world_context_object, points, sample_surface_normal, debug_draw=False) -> (out_rect_center=Vector, out_rect_rotation=Rotator, out_rect_length_x=float, out_rect_length_y=float)
Finds the minimum area rectangle that encloses a set of coplanar points.
Uses the exhaustive search algorithm in http://www.geometrictools.com/Documentation/MinimumAreaRectangle.pdf

Args:
    world_context_object (Object): Pointer to world context; only used when debug draw is enabled
    points (Array[Vector]): Points to enclose in the rectangle; need to be within the same plane for correct results
    sample_surface_normal (Vector): Normal indicating the surface direction for the points
    debug_draw (bool): Draws the output rectangle for debugging purposes provided the world context is set as well

Returns:
    tuple: 

    out_rect_center (Vector): Translation for the output rectangle from the origin

    out_rect_rotation (Rotator): Rotation for the output rectangle from the XY plane

    out_rect_length_x (float): Length of the output rectangle along the X axis before rotation

    out_rect_length_y (float): Length of the output rectangle along the Y axis before rotation

#### min_int64

X.min_int64(a, b) -> int64
Returns the minimum value of A and B

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### min_of_byte_array

X.min_of_byte_array(byte_array) -> (index_of_min_value=int32, min_value=uint8)
Returns min of all array entries and the index at which it was found. Returns value of 0 and index of -1 if the supplied array is empty.

Args:
    byte_array (Array[uint8]): 

Returns:
    tuple: 

    index_of_min_value (int32): 

    min_value (uint8):

#### min_of_float_array

X.min_of_float_array(float_array) -> (index_of_min_value=int32, min_value=float)
Returns min of all array entries and the index at which it was found. Returns value of 0 and index of -1 if the supplied array is empty.

Args:
    float_array (Array[float]): 

Returns:
    tuple: 

    index_of_min_value (int32): 

    min_value (float):

#### min_of_int_array

X.min_of_int_array(int_array) -> (index_of_min_value=int32, min_value=int32)
Returns min of all array entries and the index at which it was found. Returns value of 0 and index of -1 if the supplied array is empty.

Args:
    int_array (Array[int32]): 

Returns:
    tuple: 

    index_of_min_value (int32): 

    min_value (int32):

#### minimum_area_rectangle

X.minimum_area_rectangle(world_context_object, verts, sample_surface_normal, debug_draw=False) -> (out_rect_center=Vector, out_rect_rotation=Rotator, out_side_length_x=float, out_side_length_y=float)
Minimum Area Rectangle
deprecated: Use 'Min Area Rectangle' instead; this deprecated version incorrectly returns the average of all input points as the rectangle center.

Args:
    world_context_object (Object): 
    verts (Array[Vector]): 
    sample_surface_normal (Vector): 
    debug_draw (bool): 

Returns:
    tuple: 

    out_rect_center (Vector): 

    out_rect_rotation (Rotator): 

    out_side_length_x (float): 

    out_side_length_y (float):

#### mirror_vector_by_normal

X.mirror_vector_by_normal(vect, normal) -> Vector
Given a direction vector and a surface normal, returns the vector reflected across the surface normal.
Produces a result like shining a laser at a mirror!

Args:
    vect (Vector): Direction vector the ray is coming from.
    normal (Vector): A normal of the surface the ray should be reflected on.

Returns:
    Vector: Reflected vector.

#### multiply_by_pi

X.multiply_by_pi(value) -> double
Multiplies the input value by pi.

Args:
    value (double): 

Returns:
    double:

#### multiply_byte_byte

X.multiply_byte_byte(a, b) -> uint8
Multiplication (A * B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### multiply_double_double

X.multiply_double_double(a, b) -> double
Multiplication (A * B)

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### multiply_float_float

deprecated: 'multiply_float_float' was renamed to 'multiply_double_double'.

#### multiply_int64_int64

X.multiply_int64_int64(a, b) -> int64
Multiplication (A * B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### multiply_int_float

X.multiply_int_float(a, b) -> double
Multiplication (A * B)

Args:
    a (int32): 
    b (double): 

Returns:
    double:

#### multiply_int_int

X.multiply_int_int(a, b) -> int32
Multiplication (A * B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### multiply_int_point_int

X.multiply_int_point_int(a, b) -> IntPoint
Multiplication (A * B)

Args:
    a (IntPoint): 
    b (int32): 

Returns:
    IntPoint:

#### multiply_int_point_int_point

X.multiply_int_point_int_point(a, b) -> IntPoint
Returns IntPoint A multiplied by B

Args:
    a (IntPoint): 
    b (IntPoint): 

Returns:
    IntPoint:

#### multiply_linear_color_float

X.multiply_linear_color_float(a, b) -> LinearColor
Element-wise multiplication of a linear color by a float (F*R, F*G, F*B, F*A)

Args:
    a (LinearColor): 
    b (float): 

Returns:
    LinearColor:

#### multiply_linear_color_linear_color

X.multiply_linear_color_linear_color(a, b) -> LinearColor
Element-wise multiplication of two linear colors (R*R, G*G, B*B, A*A)

Args:
    a (LinearColor): 
    b (LinearColor): 

Returns:
    LinearColor:

#### multiply_matrix_float

X.multiply_matrix_float(a, b) -> Matrix
Multiplies all values of the matrix by a float.
If your Matrix represents a Transform that you wish to scale you should use Apply Scale instead

Args:
    a (Matrix): 
    b (double): 

Returns:
    Matrix:

#### multiply_matrix_matrix

X.multiply_matrix_matrix(a, b) -> Matrix
Gets the result of multiplying a Matrix to this.

Args:
    a (Matrix): 
    b (Matrix): 

Returns:
    Matrix: The result of multiplication.

#### multiply_multiply_float_float

X.multiply_multiply_float_float(base, exp) -> double
Power (Base to the Exp-th power)

Args:
    base (double): 
    exp (double): 

Returns:
    double:

#### multiply_quat_quat

X.multiply_quat_quat(a, b) -> Quat
Gets the result of multiplying two quaternions (A * B).

Order matters when composing quaternions: C = A * B will yield a quaternion C that logically
first applies B then A to any subsequent transformation (right first, then left).

Args:
    a (Quat): 
    b (Quat): The Quaternion to multiply by.

Returns:
    Quat: The result of multiplication (A * B).

#### multiply_rotator_float

X.multiply_rotator_float(a, b) -> Rotator
Returns rotator representing rotator A scaled by B

Args:
    a (Rotator): 
    b (float): 

Returns:
    Rotator:

#### multiply_rotator_int

X.multiply_rotator_int(a, b) -> Rotator
Returns rotator representing rotator A scaled by B

Args:
    a (Rotator): 
    b (int32): 

Returns:
    Rotator:

#### multiply_timespan_float

X.multiply_timespan_float(a, scalar) -> Timespan
Scalar multiplication (A * s)

Args:
    a (Timespan): 
    scalar (float): 

Returns:
    Timespan:

#### multiply_vector2d_float

X.multiply_vector2d_float(a, b) -> Vector2D
Returns Vector A scaled by B

Args:
    a (Vector2D): 
    b (double): 

Returns:
    Vector2D:

#### multiply_vector2d_vector2d

X.multiply_vector2d_vector2d(a, b) -> Vector2D
Element-wise Vector multiplication (Result = {A.x*B.x, A.y*B.y})

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    Vector2D:

#### multiply_vector4_vector4

X.multiply_vector4_vector4(a, b) -> Vector4
Element-wise Vector multiplication (Result = {A.x*B.x, A.y*B.y, A.z*B.z, A.w*B.w})

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    Vector4:

#### multiply_vector_float

X.multiply_vector_float(a, b) -> Vector
Scales Vector A by B

Args:
    a (Vector): 
    b (double): 

Returns:
    Vector:

#### multiply_vector_int

X.multiply_vector_int(a, b) -> Vector
Scales Vector A by B

Args:
    a (Vector): 
    b (int32): 

Returns:
    Vector:

#### multiply_vector_vector

X.multiply_vector_vector(a, b) -> Vector
Element-wise Vector multiplication (Result = {A.x*B.x, A.y*B.y, A.z*B.z})

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### nearly_equal_float_float

X.nearly_equal_float_float(a, b, error_tolerance=0.000001) -> bool
Returns true if A is nearly equal to B (|A - B| < ErrorTolerance)

Args:
    a (double): 
    b (double): 
    error_tolerance (double): 

Returns:
    bool:

#### nearly_equal_rotator_rotator

deprecated: 'nearly_equal_rotator_rotator' was renamed to 'equal_equal_rotator_rotator'.

#### nearly_equal_transform_transform

X.nearly_equal_transform_transform(a, b, location_tolerance=0.000100, rotation_tolerance=0.000100, scale3d_tolerance=0.000100) -> bool
Returns true if transform A is nearly equal to B

Args:
    a (Transform): 
    b (Transform): 
    location_tolerance (float): How close position of transforms need to be to be considered equal
    rotation_tolerance (float): How close rotations of transforms need to be to be considered equal
    scale3d_tolerance (float): How close scale of transforms need to be to be considered equal

Returns:
    bool:

#### nearly_equal_vector_vector

deprecated: 'nearly_equal_vector_vector' was renamed to 'equal_equal_vector_vector'.

#### negate_rotator

X.negate_rotator(a) -> Rotator
Negate a rotator

Args:
    a (Rotator): 

Returns:
    Rotator:

#### negate_vector

X.negate_vector(a) -> Vector
Negate a vector.

Args:
    a (Vector): 

Returns:
    Vector:

#### negated2d

X.negated2d(a) -> Vector2D
Gets a negated copy of the vector.

Args:
    a (Vector2D): 

Returns:
    Vector2D:

#### normal

X.normal(a, tolerance=0.000100) -> Vector
Gets a normalized unit copy of the vector, ensuring it is safe to do so based on the length.
Returns zero vector if vector length is too small to safely normalize.

Args:
    a (Vector): 
    tolerance (float): Minimum squared vector length.

Returns:
    Vector: A normalized copy if safe, (0,0,0) otherwise.

#### normal2d

X.normal2d(a) -> Vector2D
Returns a unit normal version of the 2D vector

Args:
    a (Vector2D): 

Returns:
    Vector2D:

#### normal_safe2d

X.normal_safe2d(a, tolerance=0.000000) -> Vector2D
Gets a normalized copy of the vector, checking it is safe to do so based on the length.
Returns zero vector if vector length is too small to safely normalize.

Args:
    a (Vector2D): 
    tolerance (float): Minimum squared length of vector for normalization.

Returns:
    Vector2D: A normalized copy of the vector if safe, (0,0) otherwise.

#### normalize2d

X.normalize2d(a, tolerance=0.000000) -> Vector2D
Normalize this vector in-place if it is large enough, set it to (0,0) otherwise.
see: NormalSafe2D()

Args:
    a (Vector2D): 
    tolerance (float): Minimum squared length of vector for normalization.

Returns:
    Vector2D: 

    a (Vector2D):

#### normalize_axis

X.normalize_axis(angle) -> float
Clamps an angle to the range of [-180, 180].

Args:
    angle (float): The Angle to clamp.

Returns:
    float: The clamped angle.

#### normalize_to_range

X.normalize_to_range(value, range_min, range_max) -> double
Returns Value normalized to the given range.  (e.g. 20 normalized to the range 10->50 would result in 0.25)

Args:
    value (double): 
    range_min (double): 
    range_max (double): 

Returns:
    double:

#### normalized_delta_rotator

X.normalized_delta_rotator(a, b) -> Rotator
Normalized A-B

Args:
    a (Rotator): 
    b (Rotator): 

Returns:
    Rotator:

#### not_equal_bool_bool

X.not_equal_bool_bool(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (bool): 
    b (bool): 

Returns:
    bool:

#### not_equal_byte_byte

X.not_equal_byte_byte(a, b) -> bool
Returns true if A is not equal to B (A != B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    bool:

#### not_equal_class_class

X.not_equal_class_class(a, b) -> bool
Returns true if A and B are not equal (A != B)

Args:
    a (type(Class)): 
    b (type(Class)): 

Returns:
    bool:

#### not_equal_date_time_date_time

X.not_equal_date_time_date_time(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    bool:

#### not_equal_double_double

X.not_equal_double_double(a, b) -> bool
Returns true if A does not equal B (A != B)

Args:
    a (double): 
    b (double): 

Returns:
    bool:

#### not_equal_exactly_vector2d_vector2d

X.not_equal_exactly_vector2d_vector2d(a, b) -> bool
Returns true if vector2D A is not equal to vector2D B (A != B) within a specified error tolerance

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    bool:

#### not_equal_exactly_vector4_vector4

X.not_equal_exactly_vector4_vector4(a, b) -> bool
Returns true if vector A is not equal to vector B (A != B) within a specified error tolerance

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    bool:

#### not_equal_exactly_vector_vector

X.not_equal_exactly_vector_vector(a, b) -> bool
Returns true if vector A is not equal to vector B (A != B)

Args:
    a (Vector): 
    b (Vector): 

Returns:
    bool:

#### not_equal_float_float

deprecated: 'not_equal_float_float' was renamed to 'not_equal_double_double'.

#### not_equal_int64_int64

X.not_equal_int64_int64(a, b) -> bool
Returns true if A is not equal to B (A != B)

Args:
    a (int64): 
    b (int64): 

Returns:
    bool:

#### not_equal_int_int

X.not_equal_int_int(a, b) -> bool
Returns true if A is not equal to B (A != B)

Args:
    a (int32): 
    b (int32): 

Returns:
    bool:

#### not_equal_int_point_int_point

X.not_equal_int_point_int_point(a, b) -> bool
Returns true if IntPoint A is NOT equal to IntPoint B (A != B)

Args:
    a (IntPoint): 
    b (IntPoint): 

Returns:
    bool:

#### not_equal_linear_color_linear_color

X.not_equal_linear_color_linear_color(a, b) -> bool
Returns true if linear color A is not equal to linear color B (A != B) within a specified error tolerance

Args:
    a (LinearColor): 
    b (LinearColor): 

Returns:
    bool:

#### not_equal_matrix_matrix

X.not_equal_matrix_matrix(a, b, tolerance=0.000100) -> bool
Checks whether another Matrix is not equal to this, within specified tolerance.

Args:
    a (Matrix): 
    b (Matrix): 
    tolerance (float): 

Returns:
    bool: true if two Matrix are not equal, within specified tolerance, otherwise false.

#### not_equal_name_name

X.not_equal_name_name(a, b) -> bool
Returns true if A and B are not equal (A != B)

Args:
    a (Name): 
    b (Name): 

Returns:
    bool:

#### not_equal_object_object

X.not_equal_object_object(a, b) -> bool
Returns true if A and B are not equal (A != B)

Args:
    a (Object): 
    b (Object): 

Returns:
    bool:

#### not_equal_quat_quat

X.not_equal_quat_quat(a, b, error_tolerance=0.000100) -> bool
Returns true if Quat A is not equal to Quat B (A != B) within a specified error tolerance

Args:
    a (Quat): 
    b (Quat): 
    error_tolerance (float): 

Returns:
    bool:

#### not_equal_rotator_rotator

X.not_equal_rotator_rotator(a, b, error_tolerance=0.000100) -> bool
Returns true if rotator A is not equal to rotator B (A != B) within a specified error tolerance

Args:
    a (Rotator): 
    b (Rotator): 
    error_tolerance (float): 

Returns:
    bool:

#### not_equal_timespan_timespan

X.not_equal_timespan_timespan(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    bool:

#### not_equal_vector2d_vector2d

X.not_equal_vector2d_vector2d(a, b, error_tolerance=0.000100) -> bool
Returns true if vector2D A is not equal to vector2D B (A != B) within a specified error tolerance

Args:
    a (Vector2D): 
    b (Vector2D): 
    error_tolerance (float): 

Returns:
    bool:

#### not_equal_vector4_vector4

X.not_equal_vector4_vector4(a, b, error_tolerance=0.000100) -> bool
Returns true if vector A is not equal to vector B (A != B) within a specified error tolerance

Args:
    a (Vector4): 
    b (Vector4): 
    error_tolerance (float): 

Returns:
    bool:

#### not_equal_vector_vector

X.not_equal_vector_vector(a, b, error_tolerance=0.000100) -> bool
Returns true if vector A is not equal to vector B (A != B) within a specified error tolerance

Args:
    a (Vector): 
    b (Vector): 
    error_tolerance (float): 

Returns:
    bool:

#### not_int

X.not_int(a) -> int32
Bitwise NOT (~A)

Args:
    a (int32): 

Returns:
    int32:

#### not_int64

X.not_int64(a) -> int64
Bitwise NOT (~A)

Args:
    a (int64): 

Returns:
    int64:

#### not_pre_bool

X.not_pre_bool(a) -> bool
Returns the logical complement of the Boolean value (NOT A)

Args:
    a (bool): 

Returns:
    bool:

#### now

X.now() -> DateTime
Returns the local date and time on this computer

Returns:
    DateTime:

#### or_int64_int64

X.or_int64_int64(a, b) -> int64
Bitwise OR (A | B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### or_int_int

X.or_int_int(a, b) -> int32
Bitwise OR (A | B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### percent_byte_byte

X.percent_byte_byte(a, b=1) -> uint8
Modulo (A % B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### percent_int64_int64

X.percent_int64_int64(a, b=1) -> int64
Modulo (A % B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### percent_int_int

X.percent_int_int(a, b=1) -> int32
Modulo (A % B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### perlin_noise1d

X.perlin_noise1d(value) -> float
Generates a 1D Perlin noise from the given value.  Returns a continuous random value between -1.0 and 1.0.

Args:
    value (float): The input value that Perlin noise will be generated from.  This is usually a steadily incrementing time value.

Returns:
    float: Perlin noise in the range of -1.0 to 1.0

#### points_are_coplanar

X.points_are_coplanar(points, tolerance=0.100000) -> bool
Determines whether a given set of points are coplanar, with a tolerance. Any three points or less are always coplanar.

Args:
    points (Array[Vector]): The set of points to determine coplanarity for.
    tolerance (float): Larger numbers means more variance is allowed.

Returns:
    bool: Whether the points are relatively coplanar, based on the tolerance

#### project_on_to

deprecated: 'project_on_to' was renamed to 'project_vector_on_to_vector'.

#### project_point_on_to_plane

X.project_point_on_to_plane(point, plane_base, plane_normal) -> Vector
Projects/snaps a point onto a plane defined by a point on the plane and a plane normal.

Args:
    point (Vector): Point to project onto the plane.
    plane_base (Vector): A point on the plane.
    plane_normal (Vector): Normal of the plane.

Returns:
    Vector: Point projected onto the plane.

#### project_vector_on_to_plane

X.project_vector_on_to_plane(v, plane_normal) -> Vector
Projects a vector onto a plane defined by a normalized vector (PlaneNormal).

Args:
    v (Vector): Vector to project onto the plane.
    plane_normal (Vector): Normal of the plane.

Returns:
    Vector: Vector projected onto the plane.

#### project_vector_on_to_vector

X.project_vector_on_to_vector(v, target) -> Vector
Projects one vector (V) onto another (Target) and returns the projected vector.
If Target is nearly zero in length, returns the zero vector.

Args:
    v (Vector): Vector to project.
    target (Vector): Vector on which we are projecting.

Returns:
    Vector: V projected on to Target.

#### quat_angular_distance

X.quat_angular_distance(a, b) -> float
Find the angular distance/difference between two rotation quaternions.

Args:
    a (Quat): 
    b (Quat): Quaternion to find angle distance to

Returns:
    float: angular distance in radians

#### quat_enforce_shortest_arc_with

X.quat_enforce_shortest_arc_with(a, b) -> Quat
Modify the quaternion to ensure that the delta between it and B represents the shortest possible rotation angle.

Args:
    a (Quat): 
    b (Quat): 

Returns:
    Quat: 

    a (Quat):

#### quat_euler

X.quat_euler(q) -> Vector
Convert a Quaternion into floating-point Euler angles (in degrees).

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_exp

X.quat_exp(q) -> Quat
Used in combination with Log().
Assumes a quaternion with W=0 and V=theta*v (where |v| = 1).
Exp(q) = (sin(theta)*v, cos(theta))

Args:
    q (Quat): 

Returns:
    Quat:

#### quat_find_between_normals

X.quat_find_between_normals(start_normal, end_normal) -> Quat
Generates the 'smallest' (geodesic) rotation around a sphere between two normals (assumed to be unit length).

Args:
    start_normal (Vector): 
    end_normal (Vector): 

Returns:
    Quat: Quat that will rotate from Start to End

#### quat_find_between_vectors

X.quat_find_between_vectors(start, end) -> Quat
Generates the 'smallest' (geodesic) rotation around a sphere between two vectors of arbitrary length.

Args:
    start (Vector): Vector the rotation starts from
    end (Vector): Vector the rotation ends at

Returns:
    Quat: Quat that will rotate from Start to End

#### quat_get_angle

X.quat_get_angle(q) -> float
Get the angle of this quaternion

Args:
    q (Quat): 

Returns:
    float:

#### quat_get_axis_x

X.quat_get_axis_x(q) -> Vector
Get the forward direction (X axis) after it has been rotated by this Quaternion.

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_get_axis_y

X.quat_get_axis_y(q) -> Vector
Get the right direction (Y axis) after it has been rotated by this Quaternion.

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_get_axis_z

X.quat_get_axis_z(q) -> Vector
Get the up direction (Z axis) after it has been rotated by this Quaternion.

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_get_rotation_axis

X.quat_get_rotation_axis(q) -> Vector
Get the axis of rotation of the Quaternion.
This is the axis around which rotation occurs to transform the canonical coordinate system to the target orientation.
For the identity Quaternion which has no such rotation, FVector(1,0,0) is returned.

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_inversed

X.quat_inversed(q) -> Quat
Return an inversed copy of this quaternion.

Args:
    q (Quat): 

Returns:
    Quat:

#### quat_is_finite

X.quat_is_finite(q) -> bool
Determine if all the values  are finite (not NaN nor Inf) in this Quat.

Args:
    q (Quat): 

Returns:
    bool:

#### quat_is_identity

X.quat_is_identity(q, tolerance=0.000100) -> bool
Checks whether this Quaternion is an Identity Quaternion.
Assumes Quaternion tested is normalized.

Args:
    q (Quat): 
    tolerance (float): Error tolerance for comparison with Identity Quaternion.

Returns:
    bool: true if Quaternion is a normalized Identity Quaternion.

#### quat_is_non_finite

X.quat_is_non_finite(q) -> bool
Determine if there are any non-finite values (NaN or Inf) in this Quat.

Args:
    q (Quat): 

Returns:
    bool:

#### quat_is_normalized

X.quat_is_normalized(q) -> bool
Return true if this quaternion is normalized

Args:
    q (Quat): 

Returns:
    bool:

#### quat_log

X.quat_log(q) -> Quat
Quaternion with W=0 and V=theta*v. Used in combination with Exp().

Args:
    q (Quat): 

Returns:
    Quat:

#### quat_make_from_euler

X.quat_make_from_euler(euler) -> Quat
Convert a vector of floating-point Euler angles (in degrees) into a Quaternion.

Args:
    euler (Vector): the Euler angles

Returns:
    Quat: constructed Quat

#### quat_normalize

X.quat_normalize(q, tolerance=0.000100) -> Quat
Normalize this quaternion if it is large enough as compared to the supplied tolerance.
If it is too small then set it to the identity quaternion.

Args:
    q (Quat): 
    tolerance (float): Minimum squared length of quaternion for normalization.

Returns:
    Quat: 

    q (Quat):

#### quat_normalized

X.quat_normalized(q, tolerance=0.000100) -> Quat
Get a normalized copy of this quaternion.
If it is too small, returns an identity quaternion.

Args:
    q (Quat): 
    tolerance (float): Minimum squared length of quaternion for normalization.

Returns:
    Quat:

#### quat_rotate_vector

X.quat_rotate_vector(q, v) -> Vector
Rotate a vector by this quaternion.

Args:
    q (Quat): 
    v (Vector): the vector to be rotated

Returns:
    Vector: vector after rotation

#### quat_rotator

X.quat_rotator(q) -> Rotator
Converts to Rotator representation of this Quaternion.

Args:
    q (Quat): 

Returns:
    Rotator:

#### quat_set_components

X.quat_set_components(q, x, y, z, w) -> Quat
Set X, Y, Z, W components of Quaternion.

Args:
    q (Quat): 
    x (float): 
    y (float): 
    z (float): 
    w (float): 

Returns:
    Quat: 

    q (Quat):

#### quat_set_from_euler

X.quat_set_from_euler(q, euler) -> Quat
Convert a vector of floating-point Euler angles (in degrees) into a Quaternion.

Args:
    q (Quat): Quaternion to update
    euler (Vector): the Euler angles

Returns:
    Quat: 

    q (Quat): Quaternion to update

#### quat_size

X.quat_size(q) -> float
Get the length of the quaternion.

Args:
    q (Quat): 

Returns:
    float: The length of the quaternion.

#### quat_size_squared

X.quat_size_squared(q) -> float
Get the squared length of the quaternion.

Args:
    q (Quat): 

Returns:
    float: The squared length of the quaternion.

#### quat_slerp

X.quat_slerp(a, b, alpha) -> Quat
Spherical interpolation between Quaternions. Result is normalized.

Args:
    a (Quat): The starting quat we interp from
    b (Quat): The target quat we interp to
    alpha (double): The interpolation amount, usually 0 to 1.

Returns:
    Quat: Quat after spherical interpolation

#### quat_unrotate_vector

X.quat_unrotate_vector(q, v) -> Vector
Rotate a vector by the inverse of this quaternion.

Args:
    q (Quat): 
    v (Vector): the vector to be rotated

Returns:
    Vector: vector after rotation by the inverse of this quaternion.

#### quat_vector_forward

X.quat_vector_forward(q) -> Vector
Get the forward direction (X axis) after it has been rotated by this Quaternion.

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_vector_right

X.quat_vector_right(q) -> Vector
Get the right direction (Y axis) after it has been rotated by this Quaternion.

Args:
    q (Quat): 

Returns:
    Vector:

#### quat_vector_up

X.quat_vector_up(q) -> Vector
Get the up direction (Z axis) after it has been rotated by this Quaternion.

Args:
    q (Quat): 

Returns:
    Vector:

#### quaternion_spring_interp

X.quaternion_spring_interp(current, target, spring_state, stiffness, critical_damping_factor, delta_time, mass=1.000000, target_velocity_amount=1.000000, initialize_from_target=False) -> (Quat, spring_state=QuaternionSpringState)
Uses a simple spring model to interpolate a quaternion from Current to Target.

Args:
    current (Quat): Current value
    target (Quat): Target value
    spring_state (QuaternionSpringState): Data related to spring model (velocity, error, etc..) - Create a unique variable per spring
    stiffness (float): How stiff the spring model is (more stiffness means more oscillation around the target value)
    critical_damping_factor (float): How much damping to apply to the spring (0 means no damping, 1 means critically damped which means no oscillation)
    delta_time (float): Time difference since the last update
    mass (float): Multiplier that acts like mass on a spring
    target_velocity_amount (float): If 1 then the target velocity will be calculated and used, which results following the target more closely/without lag. Values down to zero (recommended when using this to smooth data) will progressively disable this effect.
    initialize_from_target (bool): If set then the current value will be set from the target on the first update

Returns:
    QuaternionSpringState: 

    spring_state (QuaternionSpringState): Data related to spring model (velocity, error, etc..) - Create a unique variable per spring

#### r_interp_to

X.r_interp_to(current, target, delta_time, interp_speed) -> Rotator
Tries to reach Target rotation based on Current rotation, giving a nice smooth feeling when rotating to Target rotation.

Args:
    current (Rotator): Actual rotation
    target (Rotator): Target rotation
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed, if the speed given is 0, then jump to the target.

Returns:
    Rotator: New interpolated position

#### r_interp_to_constant

X.r_interp_to_constant(current, target, delta_time, interp_speed) -> Rotator
Tries to reach Target rotation at a constant rate.

Args:
    current (Rotator): Actual rotation
    target (Rotator): Target rotation
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed

Returns:
    Rotator: New interpolated position

#### r_lerp

X.r_lerp(a, b, alpha, shortest_path) -> Rotator
Linearly interpolates between A and B based on Alpha (100% of A when Alpha=0 and 100% of B when Alpha=1)

Args:
    a (Rotator): 
    b (Rotator): 
    alpha (float): 
    shortest_path (bool): 

Returns:
    Rotator:

#### radians_to_degrees

X.radians_to_degrees(a) -> double
Returns degrees value based on the input radians

Args:
    a (double): 

Returns:
    double:

#### rand

deprecated: 'rand' was renamed to 'random_integer'.

#### rand_bool

deprecated: 'rand_bool' was renamed to 'random_bool'.

#### rand_bool_from_stream

deprecated: 'rand_bool_from_stream' was renamed to 'random_bool_from_stream'.

#### rand_from_stream

deprecated: 'rand_from_stream' was renamed to 'random_integer_from_stream'.

#### rand_range

deprecated: 'rand_range' was renamed to 'random_integer_in_range'.

#### rand_range_from_stream

deprecated: 'rand_range_from_stream' was renamed to 'random_integer_in_range_from_stream'.

#### random_bool

X.random_bool() -> bool
Returns a uniformly distributed random bool

Returns:
    bool:

#### random_bool_from_stream

X.random_bool_from_stream(stream) -> bool
Returns a random bool

Args:
    stream (RandomStream): 

Returns:
    bool:

#### random_bool_with_weight

X.random_bool_with_weight(weight=0.500000) -> bool
Get a random chance with the specified weight. Range of weight is 0.0 - 1.0 E.g.,
             Weight = .6 return value = True 60% of the time

Args:
    weight (float): 

Returns:
    bool:

#### random_bool_with_weight_from_stream

X.random_bool_with_weight_from_stream(random_stream, weight=0.500000) -> bool
Get a random chance with the specified weight. Range of weight is 0.0 - 1.0 E.g.,
              Weight = .6 return value = True 60% of the time

Args:
    random_stream (RandomStream): 
    weight (float): 

Returns:
    bool:

#### random_float

X.random_float() -> double
Returns a random float between 0 and 1

Returns:
    double:

#### random_float_from_stream

X.random_float_from_stream(stream) -> float
Returns a random float between 0 and 1

Args:
    stream (RandomStream): 

Returns:
    float:

#### random_float_in_range

X.random_float_in_range(min, max) -> double
Generate a random number between Min and Max

Args:
    min (double): 
    max (double): 

Returns:
    double:

#### random_float_in_range_from_stream

X.random_float_in_range_from_stream(stream, min, max) -> float
Generate a random number between Min and Max

Args:
    stream (RandomStream): 
    min (float): 
    max (float): 

Returns:
    float:

#### random_integer

X.random_integer(max) -> int32
Returns a uniformly distributed random number between 0 and Max - 1

Args:
    max (int32): 

Returns:
    int32:

#### random_integer64

X.random_integer64(max) -> int64
Returns a uniformly distributed random number between 0 and Max - 1

Args:
    max (int64): 

Returns:
    int64:

#### random_integer64_in_range

X.random_integer64_in_range(min, max) -> int64
Return a random integer64 between Min and Max (>= Min and <= Max)

Args:
    min (int64): 
    max (int64): 

Returns:
    int64:

#### random_integer_from_stream

X.random_integer_from_stream(stream, max) -> int32
Returns a uniformly distributed random number between 0 and Max - 1

Args:
    stream (RandomStream): 
    max (int32): 

Returns:
    int32:

#### random_integer_in_range

X.random_integer_in_range(min, max) -> int32
Return a random integer between Min and Max (>= Min and <= Max)

Args:
    min (int32): 
    max (int32): 

Returns:
    int32:

#### random_integer_in_range_from_stream

X.random_integer_in_range_from_stream(stream, min, max) -> int32
Return a random integer between Min and Max (>= Min and <= Max)

Args:
    stream (RandomStream): 
    min (int32): 
    max (int32): 

Returns:
    int32:

#### random_point_in_bounding_box

X.random_point_in_bounding_box(center, half_size) -> Vector
Returns a random point within the specified bounding box using the first vector as an origin and the second as the box extents.

Args:
    center (Vector): 
    half_size (Vector): 

Returns:
    Vector:

#### random_point_in_bounding_box_box

X.random_point_in_bounding_box_box(box) -> Vector
Returns a random point within the specified bounding box.

Args:
    box (Box): 

Returns:
    Vector:

#### random_point_in_bounding_box_from_stream

X.random_point_in_bounding_box_from_stream(stream, center, half_size) -> Vector
Returns a random point within the specified bounding box using the first vector as an origin and the second as the half size of the AABB.

Args:
    stream (RandomStream): 
    center (Vector): 
    half_size (Vector): 

Returns:
    Vector:

#### random_point_in_bounding_box_from_stream_box

X.random_point_in_bounding_box_from_stream_box(stream, box) -> Vector
Returns a random point within the specified bounding box.

Args:
    stream (RandomStream): 
    box (Box): 

Returns:
    Vector:

#### random_rotator

X.random_rotator(roll=False) -> Rotator
Generates a random rotation, with optional random roll.

Args:
    roll (bool): 

Returns:
    Rotator:

#### random_rotator_from_stream

X.random_rotator_from_stream(stream, roll) -> Rotator
Create a random rotation

Args:
    stream (RandomStream): 
    roll (bool): 

Returns:
    Rotator:

#### random_unit_vector

X.random_unit_vector() -> Vector
Returns a random vector with length of 1

Returns:
    Vector:

#### random_unit_vector_from_stream

X.random_unit_vector_from_stream(stream) -> Vector
Returns a random vector with length of 1.0

Args:
    stream (RandomStream): 

Returns:
    Vector:

#### random_unit_vector_in_cone

deprecated: 'random_unit_vector_in_cone' was renamed to 'random_unit_vector_in_cone_in_radians'.

#### random_unit_vector_in_cone_in_degrees

X.random_unit_vector_in_cone_in_degrees(cone_dir, cone_half_angle_in_degrees) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.

Args:
    cone_dir (Vector): The base "center" direction of the cone.
    cone_half_angle_in_degrees (float): The half-angle of the cone (from ConeDir to edge), in degrees.

Returns:
    Vector:

#### random_unit_vector_in_cone_in_degrees_from_stream

X.random_unit_vector_in_cone_in_degrees_from_stream(stream, cone_dir, cone_half_angle_in_degrees) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.

Args:
    stream (RandomStream): The random stream from which to obtain the vector.
    cone_dir (Vector): The base "center" direction of the cone.
    cone_half_angle_in_degrees (float): The half-angle of the cone (from ConeDir to edge), in degrees.

Returns:
    Vector:

#### random_unit_vector_in_cone_in_radians

X.random_unit_vector_in_cone_in_radians(cone_dir, cone_half_angle_in_radians) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.

Args:
    cone_dir (Vector): The base "center" direction of the cone.
    cone_half_angle_in_radians (float): The half-angle of the cone (from ConeDir to edge), in radians.

Returns:
    Vector:

#### random_unit_vector_in_cone_in_radians_from_stream

X.random_unit_vector_in_cone_in_radians_from_stream(stream, cone_dir, cone_half_angle_in_radians) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.

Args:
    stream (RandomStream): The random stream from which to obtain the vector.
    cone_dir (Vector): The base "center" direction of the cone.
    cone_half_angle_in_radians (float): The half-angle of the cone (from ConeDir to edge), in radians.

Returns:
    Vector:

#### random_unit_vector_in_cone_with_yaw_and_pitch

deprecated: 'random_unit_vector_in_cone_with_yaw_and_pitch' was renamed to 'random_unit_vector_in_elliptical_cone_in_degrees'.

#### random_unit_vector_in_elliptical_cone_in_degrees

X.random_unit_vector_in_elliptical_cone_in_degrees(cone_dir, max_yaw_in_degrees, max_pitch_in_degrees) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.
The shape of the cone can be modified according to the yaw and pitch angles.

Args:
    cone_dir (Vector): 
    max_yaw_in_degrees (float): The yaw angle of the cone (from ConeDir to horizontal edge), in degrees.
    max_pitch_in_degrees (float): The pitch angle of the cone (from ConeDir to vertical edge), in degrees.

Returns:
    Vector:

#### random_unit_vector_in_elliptical_cone_in_degrees_from_stream

X.random_unit_vector_in_elliptical_cone_in_degrees_from_stream(stream, cone_dir, max_yaw_in_degrees, max_pitch_in_degrees) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.
The shape of the cone can be modified according to the yaw and pitch angles.

Args:
    stream (RandomStream): The random stream from which to obtain the vector.
    cone_dir (Vector): 
    max_yaw_in_degrees (float): The yaw angle of the cone (from ConeDir to horizontal edge), in degrees.
    max_pitch_in_degrees (float): The pitch angle of the cone (from ConeDir to vertical edge), in degrees.

Returns:
    Vector:

#### random_unit_vector_in_elliptical_cone_in_radians

X.random_unit_vector_in_elliptical_cone_in_radians(cone_dir, max_yaw_in_radians, max_pitch_in_radians) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.
The shape of the cone can be modified according to the yaw and pitch angles.

Args:
    cone_dir (Vector): 
    max_yaw_in_radians (float): The yaw angle of the cone (from ConeDir to horizontal edge), in radians.
    max_pitch_in_radians (float): The pitch angle of the cone (from ConeDir to vertical edge), in radians.

Returns:
    Vector:

#### random_unit_vector_in_elliptical_cone_in_radians_from_stream

X.random_unit_vector_in_elliptical_cone_in_radians_from_stream(stream, cone_dir, max_yaw_in_radians, max_pitch_in_radians) -> Vector
Returns a random vector with length of 1, within the specified cone, with uniform random distribution.
The shape of the cone can be modified according to the yaw and pitch angles.

Args:
    stream (RandomStream): The random stream from which to obtain the vector.
    cone_dir (Vector): 
    max_yaw_in_radians (float): The yaw angle of the cone (from ConeDir to horizontal edge), in radians.
    max_pitch_in_radians (float): The pitch angle of the cone (from ConeDir to vertical edge), in radians.

Returns:
    Vector:

#### reset_float_spring_state

X.reset_float_spring_state(spring_state) -> FloatSpringState
Resets the state of a float spring

Args:
    spring_state (FloatSpringState): 

Returns:
    FloatSpringState: 

    spring_state (FloatSpringState):

#### reset_quaternion_spring_state

X.reset_quaternion_spring_state(spring_state) -> QuaternionSpringState
Resets the state of a quaternion spring

Args:
    spring_state (QuaternionSpringState): 

Returns:
    QuaternionSpringState: 

    spring_state (QuaternionSpringState):

#### reset_random_stream

X.reset_random_stream(stream) -> None
Reset a random stream

Args:
    stream (RandomStream):

#### reset_vector_spring_state

X.reset_vector_spring_state(spring_state) -> VectorSpringState
Resets the state of a vector spring

Args:
    spring_state (VectorSpringState): 

Returns:
    VectorSpringState: 

    spring_state (VectorSpringState):

#### rgb_linear_to_hsv

X.rgb_linear_to_hsv(rgb) -> LinearColor
Converts a RGB linear color to HSV (where H is in R, S is in G, and V is in B)

Args:
    rgb (LinearColor): 

Returns:
    LinearColor:

#### rgb_to_hsv

X.rgb_to_hsv(color) -> (h=float, s=float, v=float, a=float)
Breaks apart a color into individual HSV components (as well as alpha) (Hue is [0..360) while Saturation and Value are 0..1)

Args:
    color (LinearColor): 

Returns:
    tuple: 

    h (float): 

    s (float): 

    v (float): 

    a (float):

#### rgb_to_hsv_vector

X.rgb_to_hsv_vector(rgb) -> LinearColor
Converts a RGB linear color to HSV (where H is in R (0..360), S is in G (0..1), and V is in B (0..1))

Args:
    rgb (LinearColor): 

Returns:
    LinearColor: 

    hsv (LinearColor):

#### rot_rand

deprecated: 'rot_rand' was renamed to 'random_rotator'.

#### rot_rand_from_stream

deprecated: 'rot_rand_from_stream' was renamed to 'random_rotator_from_stream'.

#### rotate_angle_axis

X.rotate_angle_axis(vect, angle_deg, axis) -> Vector
Returns result of vector A rotated by AngleDeg around Axis

Args:
    vect (Vector): 
    angle_deg (float): 
    axis (Vector): 

Returns:
    Vector:

#### rotator_from_axis_and_angle

X.rotator_from_axis_and_angle(axis, angle) -> Rotator
Create a rotation from an axis and supplied angle (in degrees)

Args:
    axis (Vector): 
    angle (float): 

Returns:
    Rotator:

#### round

X.round(a) -> int32
Rounds A to the nearest integer (e.g., -1.6 becomes -2 and 1.6 becomes 2)

Args:
    a (double): 

Returns:
    int32:

#### round64

X.round64(a) -> int64
Rounds A to the nearest integer (e.g., -1.6 becomes -2 and 1.6 becomes 2)

Args:
    a (double): 

Returns:
    int64:

#### safe_divide

X.safe_divide(a, b) -> double
This functions returns 0 if B (the denominator) is zero

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### seed_random_stream

X.seed_random_stream(stream) -> RandomStream
Create a new random seed for a random stream

Args:
    stream (RandomStream): 

Returns:
    RandomStream: 

    stream (RandomStream):

#### select_class

X.select_class(a, b, select_a) -> type(Class)
If bPickA is true, A is returned, otherwise B is

Args:
    a (type(Class)): 
    b (type(Class)): 
    select_a (bool): 

Returns:
    type(Class):

#### select_color

X.select_color(a, b, pick_a) -> LinearColor
If bPickA is true, A is returned, otherwise B is

Args:
    a (LinearColor): 
    b (LinearColor): 
    pick_a (bool): 

Returns:
    LinearColor:

#### select_float

X.select_float(a, b, pick_a) -> double
If bPickA is true, A is returned, otherwise B is

Args:
    a (double): 
    b (double): 
    pick_a (bool): 

Returns:
    double:

#### select_int

X.select_int(a, b, pick_a) -> int32
If bPickA is true, A is returned, otherwise B is

Args:
    a (int32): 
    b (int32): 
    pick_a (bool): 

Returns:
    int32:

#### select_object

X.select_object(a, b, select_a) -> Object
If bPickA is true, A is returned, otherwise B is

Args:
    a (Object): 
    b (Object): 
    select_a (bool): 

Returns:
    Object:

#### select_rotator

X.select_rotator(a, b, pick_a) -> Rotator
If bPickA is true, A is returned, otherwise B is

Args:
    a (Rotator): 
    b (Rotator): 
    pick_a (bool): 

Returns:
    Rotator:

#### select_string

X.select_string(a, b, pick_a) -> str
If bPickA is true, A is returned, otherwise B is

Args:
    a (str): 
    b (str): 
    pick_a (bool): 

Returns:
    str:

#### select_transform

X.select_transform(a, b, pick_a) -> Transform
If bPickA is true, A is returned, otherwise B is

Args:
    a (Transform): 
    b (Transform): 
    pick_a (bool): 

Returns:
    Transform:

#### select_vector

X.select_vector(a, b, pick_a) -> Vector
If bPickA is true, A is returned, otherwise B is

Args:
    a (Vector): 
    b (Vector): 
    pick_a (bool): 

Returns:
    Vector:

#### set2d

X.set2d(a, x, y) -> Vector2D
Set the values of the vector directly.

Args:
    a (Vector2D): 
    x (double): 
    y (double): 

Returns:
    Vector2D: 

    a (Vector2D):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_float_spring_state_velocity

X.set_float_spring_state_velocity(spring_state, velocity) -> FloatSpringState
Sets the state velocity of a float spring

Args:
    spring_state (FloatSpringState): 
    velocity (float): 

Returns:
    FloatSpringState: 

    spring_state (FloatSpringState):

#### set_quaternion_spring_state_angular_velocity

X.set_quaternion_spring_state_angular_velocity(spring_state, angular_velocity) -> QuaternionSpringState
Sets the state angular velocity of a quaternion spring

Args:
    spring_state (QuaternionSpringState): 
    angular_velocity (Vector): 

Returns:
    QuaternionSpringState: 

    spring_state (QuaternionSpringState):

#### set_random_stream_seed

X.set_random_stream_seed(stream, new_seed) -> RandomStream
Set the seed of a random stream to a specific number

Args:
    stream (RandomStream): 
    new_seed (int32): 

Returns:
    RandomStream: 

    stream (RandomStream):

#### set_vector_spring_state_velocity

X.set_vector_spring_state_velocity(spring_state, velocity) -> VectorSpringState
Sets the state velocity of a vector spring

Args:
    spring_state (VectorSpringState): 
    velocity (Vector): 

Returns:
    VectorSpringState: 

    spring_state (VectorSpringState):

#### sign_of_float

X.sign_of_float(a) -> double
Sign (float, returns -1 if A < 0, 0 if A is zero, and +1 if A > 0)

Args:
    a (double): 

Returns:
    double:

#### sign_of_integer

X.sign_of_integer(a) -> int32
Sign (integer, returns -1 if A < 0, 0 if A is zero, and +1 if A > 0)

Args:
    a (int32): 

Returns:
    int32:

#### sign_of_integer64

X.sign_of_integer64(a) -> int64
Sign (integer64, returns -1 if A < 0, 0 if A is zero, and +1 if A > 0)

Args:
    a (int64): 

Returns:
    int64:

#### sin

X.sin(a) -> double
Returns the sine of A (expects Radians)

Args:
    a (double): 

Returns:
    double:

#### spherical2d_to_unit_cartesian

X.spherical2d_to_unit_cartesian(a) -> Vector
Converts spherical coordinates on the unit sphere into a Cartesian unit length vector.

Args:
    a (Vector2D): 

Returns:
    Vector:

#### sqrt

X.sqrt(a) -> double
Returns square root of A

Args:
    a (double): 

Returns:
    double:

#### square

X.square(a) -> double
Returns square of A (A*A)

Args:
    a (double): 

Returns:
    double:

#### subtract_byte_byte

X.subtract_byte_byte(a, b=1) -> uint8
Subtraction (A - B)

Args:
    a (uint8): 
    b (uint8): 

Returns:
    uint8:

#### subtract_date_time_date_time

X.subtract_date_time_date_time(a, b) -> Timespan
Subtraction (A - B)

Args:
    a (DateTime): 
    b (DateTime): 

Returns:
    Timespan:

#### subtract_date_time_timespan

X.subtract_date_time_timespan(a, b) -> DateTime
Subtraction (A - B)

Args:
    a (DateTime): 
    b (Timespan): 

Returns:
    DateTime:

#### subtract_double_double

X.subtract_double_double(a, b=1.000000) -> double
Subtraction (A - B)

Args:
    a (double): 
    b (double): 

Returns:
    double:

#### subtract_float_float

deprecated: 'subtract_float_float' was renamed to 'subtract_double_double'.

#### subtract_int64_int64

X.subtract_int64_int64(a, b=1) -> int64
Subtraction (A - B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### subtract_int_int

X.subtract_int_int(a, b=1) -> int32
Subtraction (A - B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:

#### subtract_int_point_int

X.subtract_int_point_int(a, b) -> IntPoint
Subtraction (A - B)

Args:
    a (IntPoint): 
    b (int32): 

Returns:
    IntPoint:

#### subtract_int_point_int_point

X.subtract_int_point_int_point(a, b) -> IntPoint
Returns IntPoint A subtracted by B

Args:
    a (IntPoint): 
    b (IntPoint): 

Returns:
    IntPoint:

#### subtract_linear_color_linear_color

X.subtract_linear_color_linear_color(a, b) -> LinearColor
Element-wise subtraction of two linear colors (R-R, G-G, B-B, A-A)

Args:
    a (LinearColor): 
    b (LinearColor): 

Returns:
    LinearColor:

#### subtract_quat_quat

X.subtract_quat_quat(a, b) -> Quat
Returns subtraction of Vector B from Vector A (A - B)

Args:
    a (Quat): 
    b (Quat): 

Returns:
    Quat:

#### subtract_timespan_timespan

X.subtract_timespan_timespan(a, b) -> Timespan
Subtraction (A - B)

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    Timespan:

#### subtract_vector2d_float

X.subtract_vector2d_float(a, b) -> Vector2D
Returns Vector A subtracted by B

Args:
    a (Vector2D): 
    b (double): 

Returns:
    Vector2D:

#### subtract_vector2d_vector2d

X.subtract_vector2d_vector2d(a, b) -> Vector2D
Returns subtraction of Vector B from Vector A (A - B)

Args:
    a (Vector2D): 
    b (Vector2D): 

Returns:
    Vector2D:

#### subtract_vector4_vector4

X.subtract_vector4_vector4(a, b) -> Vector4
Returns subtraction of Vector B from Vector A (A - B)

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    Vector4:

#### subtract_vector_float

X.subtract_vector_float(a, b) -> Vector
Subtracts a float from each component of a vector

Args:
    a (Vector): 
    b (double): 

Returns:
    Vector:

#### subtract_vector_int

X.subtract_vector_int(a, b) -> Vector
Subtracts an integer from each component of a vector

Args:
    a (Vector): 
    b (int32): 

Returns:
    Vector:

#### subtract_vector_vector

X.subtract_vector_vector(a, b) -> Vector
Vector subtraction

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### t_interp_to

X.t_interp_to(current, target, delta_time, interp_speed) -> Transform
Tries to reach Target transform based on distance from Current position, giving a nice smooth feeling when tracking a position.

Args:
    current (Transform): Actual transform
    target (Transform): Target transform
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed, if the speed given is 0, then jump to the target.

Returns:
    Transform: New interpolated transform

#### t_lerp

X.t_lerp(a, b, alpha, interp_mode=LerpInterpolationMode.QUAT_INTERP) -> Transform
Linearly interpolates between A and B based on Alpha (100% of A when Alpha=0 and 100% of B when Alpha=1).

Args:
    a (Transform): 
    b (Transform): 
    alpha (float): 
    interp_mode (LerpInterpolationMode): 

Returns:
    Transform:

#### tan

X.tan(a) -> double
Returns the tan of A (expects Radians)

Args:
    a (double): 

Returns:
    double:

#### timespan_from_string

X.timespan_from_string(timespan_string) -> Timespan or None
Converts a time span string to a Timespan object

Args:
    timespan_string (str): 

Returns:
    Timespan or None: 

    result (Timespan):

#### timespan_ratio

X.timespan_ratio(a, b) -> float
Returns the ratio between two time spans (A / B), handles zero values

Args:
    a (Timespan): 
    b (Timespan): 

Returns:
    float:

#### to_direction_and_length2d

X.to_direction_and_length2d(a) -> (out_dir=Vector2D, out_length=double)
Util to convert this vector into a unit direction vector and its original length.

Args:
    a (Vector2D): 

Returns:
    tuple: 

    out_dir (Vector2D): Reference passed in to store unit direction vector.

    out_length (double): Reference passed in to store length of the vector.

#### to_hex_linear_color

X.to_hex_linear_color(color) -> str
Converts this color value to a hexadecimal string. The format of the string is RRGGBBAA.

Args:
    color (LinearColor): 

Returns:
    str:

#### to_rounded2d

X.to_rounded2d(a) -> Vector2D
Get this vector as a vector where each component has been rounded to the nearest int.

Args:
    a (Vector2D): 

Returns:
    Vector2D: New FVector2D from this vector that is rounded.

#### to_sign2d

X.to_sign2d(a) -> Vector2D
Get a copy of the vector as sign only.
Each component is set to +1 or -1, with the sign of zero treated as +1.

Args:
    a (Vector2D): 

Returns:
    Vector2D: A copy of the vector with each component set to +1 or -1

#### to_unix_timestamp

X.to_unix_timestamp(time) -> int64
Returns this date as the number of seconds since the Unix Epoch (January 1st of 1970).
see: FromUnixTimestamp

Args:
    time (DateTime): 

Returns:
    int64: Time of day.

#### to_unix_timestamp_double

X.to_unix_timestamp_double(time) -> double
Returns this date as the number of seconds since the Unix Epoch (January 1st of 1970).
see: FromUnixTimestamp

Args:
    time (DateTime): 

Returns:
    double: Time of day.

#### today

X.today() -> DateTime
Returns the local date on this computer

Returns:
    DateTime:

#### transform_determinant

X.transform_determinant(transform) -> float
Calculates the determinant of the transform (converts to FMatrix internally)

Args:
    transform (Transform): 

Returns:
    float:

#### transform_direction

X.transform_direction(t, direction) -> Vector
Transform a direction vector by the supplied transform - will not change its length.
For example, if T was an object's transform, this would transform a direction from local space to world space.

Args:
    t (Transform): 
    direction (Vector): 

Returns:
    Vector:

#### transform_location

X.transform_location(t, location) -> Vector
Transform a position by the supplied transform.
For example, if T was an object's transform, this would transform a position from local space to world space.

Args:
    t (Transform): 
    location (Vector): 

Returns:
    Vector:

#### transform_position

deprecated: 'transform_position' was renamed to 'transform_location'.

#### transform_rotation

X.transform_rotation(t, rotation) -> Rotator
Transform a rotator by the supplied transform.
For example, if T was an object's transform, this would transform a rotation from local space to world space.

Args:
    t (Transform): 
    rotation (Rotator): 

Returns:
    Rotator:

#### transform_vector4

X.transform_vector4(matrix, vec4) -> Vector4
Transform the input vector4 by a provided matrix4x4 and returns the resulting vector4.

Args:
    matrix (Matrix): 
    vec4 (Vector4): 

Returns:
    Vector4: Transformed vector4.

#### utc_now

X.utc_now() -> DateTime
Returns the UTC date and time on this computer

Returns:
    DateTime:

#### v_interp_to

X.v_interp_to(current, target, delta_time, interp_speed) -> Vector
Tries to reach Target based on distance from Current position, giving a nice smooth feeling when tracking a position.

Args:
    current (Vector): Actual position
    target (Vector): Target position
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed, if the speed given is 0, then jump to the target.

Returns:
    Vector: New interpolated position

#### v_interp_to_constant

X.v_interp_to_constant(current, target, delta_time, interp_speed) -> Vector
Tries to reach Target at a constant rate.

Args:
    current (Vector): Actual position
    target (Vector): Target position
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed

Returns:
    Vector: New interpolated position

#### v_lerp

X.v_lerp(a, b, alpha) -> Vector
Linearly interpolates between A and B based on Alpha (100% of A when Alpha=0 and 100% of B when Alpha=1)

Args:
    a (Vector): 
    b (Vector): 
    alpha (float): 

Returns:
    Vector:

#### v_rand

deprecated: 'v_rand' was renamed to 'random_unit_vector'.

#### v_rand_from_stream

deprecated: 'v_rand_from_stream' was renamed to 'random_unit_vector_from_stream'.

#### v_size

X.v_size(a) -> double
Returns the length of the vector

Args:
    a (Vector): 

Returns:
    double:

#### v_size2d

X.v_size2d(a) -> double
Returns the length of a 2D Vector.

Args:
    a (Vector2D): 

Returns:
    double:

#### v_size2d_squared

X.v_size2d_squared(a) -> double
Returns the squared length of a 2D Vector.

Args:
    a (Vector2D): 

Returns:
    double:

#### v_size_squared

X.v_size_squared(a) -> double
Returns the squared length of the vector

Args:
    a (Vector): 

Returns:
    double:

#### v_size_xy

X.v_size_xy(a) -> double
Returns the length of the vector's XY components.

Args:
    a (Vector): 

Returns:
    double:

#### v_size_xy_squared

X.v_size_xy_squared(a) -> double
Returns the squared length of the vector's XY components.

Args:
    a (Vector): 

Returns:
    double:

#### vector2d_interp_to

X.vector2d_interp_to(current, target, delta_time, interp_speed) -> Vector2D
Tries to reach Target based on distance from Current position, giving a nice smooth feeling when tracking a position.

Args:
    current (Vector2D): Actual position
    target (Vector2D): Target position
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed, if the speed given is 0, then jump to the target.

Returns:
    Vector2D: New interpolated position

#### vector2d_interp_to_constant

X.vector2d_interp_to_constant(current, target, delta_time, interp_speed) -> Vector2D
Tries to reach Target at a constant rate.

Args:
    current (Vector2D): Actual position
    target (Vector2D): Target position
    delta_time (float): Time since last tick
    interp_speed (float): Interpolation speed

Returns:
    Vector2D: New interpolated position

#### vector4_assign

X.vector4_assign(a, vector) -> Vector4
Assign the values of the supplied vector.

Args:
    a (Vector4): 
    vector (Vector4): Vector to copy values from.

Returns:
    Vector4: 

    a (Vector4):

#### vector4_cross_product3

X.vector4_cross_product3(a, b) -> Vector4
Returns the cross product of two vectors - see  http://mathworld.wolfram.com/CrossProduct.html

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    Vector4:

#### vector4_dot_product

X.vector4_dot_product(a, b) -> double
Returns the dot product of two vectors - see http://mathworld.wolfram.com/DotProduct.html

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    double:

#### vector4_dot_product3

X.vector4_dot_product3(a, b) -> double
Returns the dot product of two vectors - see http://mathworld.wolfram.com/DotProduct.html The W element is ignored.

Args:
    a (Vector4): 
    b (Vector4): 

Returns:
    double:

#### vector4_is_nan

X.vector4_is_nan(a) -> bool
Determines if any component is not a number (NAN)

Args:
    a (Vector4): 

Returns:
    bool: true if one or more components is NAN, otherwise false.

#### vector4_is_nearly_zero3

X.vector4_is_nearly_zero3(a, tolerance=0.000100) -> bool
Checks whether vector is near to zero within a specified tolerance. The W element is ignored.

Args:
    a (Vector4): 
    tolerance (float): Error tolerance.

Returns:
    bool: true if vector is in tolerance to zero, otherwise false.

#### vector4_is_normal3

X.vector4_is_normal3(a) -> bool
Determines if vector is normalized / unit (length 1). The W element is ignored.

Args:
    a (Vector4): 

Returns:
    bool: true if normalized, false otherwise.

#### vector4_is_unit3

X.vector4_is_unit3(a, squared_lenth_tolerance=0.000100) -> bool
Determines if vector is normalized / unit (length 1) within specified squared tolerance. The W element is ignored.

Args:
    a (Vector4): 
    squared_lenth_tolerance (float): 

Returns:
    bool: true if unit, false otherwise.

#### vector4_is_zero

X.vector4_is_zero(a) -> bool
Checks whether all components of the vector are exactly zero.

Args:
    a (Vector4): 

Returns:
    bool: true if vector is exactly zero, otherwise false.

#### vector4_mirror_by_vector3

X.vector4_mirror_by_vector3(direction, surface_normal) -> Vector4
Given a direction vector and a surface normal, returns the vector reflected across the surface normal.
Produces a result like shining a laser at a mirror!
The W element is ignored.

Args:
    direction (Vector4): Direction vector the ray is coming from.
    surface_normal (Vector4): A normal of the surface the ray should be reflected on.

Returns:
    Vector4: Reflected vector.

#### vector4_negated

X.vector4_negated(a) -> Vector4
Gets a negated copy of the vector. Equivalent to -Vector for scripts.

Args:
    a (Vector4): 

Returns:
    Vector4:

#### vector4_normal3

X.vector4_normal3(a, tolerance=0.000100) -> Vector4
Gets a normalized unit copy of the vector, ensuring it is safe to do so based on the length. The W element is ignored and the returned vector has W=0.
Returns zero vector if vector length is too small to safely normalize.

Args:
    a (Vector4): 
    tolerance (float): Minimum squared vector length.

Returns:
    Vector4: A normalized copy if safe, (0,0,0) otherwise.

#### vector4_normal_unsafe3

X.vector4_normal_unsafe3(a) -> Vector4
Calculates normalized unit version of vector without checking for zero length. The W element is ignored and the returned vector has W=0.

Args:
    a (Vector4): 

Returns:
    Vector4: Normalized version of vector.

#### vector4_normalize3

X.vector4_normalize3(a, tolerance=0.000000) -> Vector4
Normalize this vector in-place if it is large enough or set it to (0,0,0,0) otherwise. The W element is ignored and the returned vector has W=0.

Args:
    a (Vector4): 
    tolerance (float): Minimum squared length of vector for normalization.

Returns:
    Vector4: 

    a (Vector4):

#### vector4_set

X.vector4_set(a, x, y, z, w) -> Vector4
Set the values of the vector directly.

Args:
    a (Vector4): 
    x (double): 
    y (double): 
    z (double): 
    w (double): 

Returns:
    Vector4: 

    a (Vector4):

#### vector4_size

X.vector4_size(a) -> double
Returns the length of the vector.

Args:
    a (Vector4): 

Returns:
    double:

#### vector4_size3

X.vector4_size3(a) -> double
Returns the length of the vector. The W element is ignored.

Args:
    a (Vector4): 

Returns:
    double:

#### vector4_size_squared

X.vector4_size_squared(a) -> double
Returns the squared length of the vector.

Args:
    a (Vector4): 

Returns:
    double:

#### vector4_size_squared3

X.vector4_size_squared3(a) -> double
Returns the squared length of the vector. The W element is ignored.

Args:
    a (Vector4): 

Returns:
    double:

#### vector_add_bounded

X.vector_add_bounded(a, add_vect, radius) -> Vector
Add a vector to this and clamp the result to an axis aligned cube centered at the origin.

Args:
    a (Vector): 
    add_vect (Vector): Vector to add.
    radius (float): Half size of the cube.

Returns:
    Vector: 

    a (Vector):

#### vector_assign

X.vector_assign(a, vector) -> Vector
Assign the values of the supplied vector.

Args:
    a (Vector): 
    vector (Vector): Vector to copy values from.

Returns:
    Vector: 

    a (Vector):

#### vector_bounded_to_box

X.vector_bounded_to_box(vect, box_min, box_max) -> Vector
Get a copy of this vector, clamped inside of the specified axis aligned cube.

Args:
    vect (Vector): 
    box_min (Vector): 
    box_max (Vector): 

Returns:
    Vector:

#### vector_bounded_to_cube

X.vector_bounded_to_cube(vect, radius) -> Vector
Get a copy of this vector, clamped inside of an axis aligned cube centered at the origin.

Args:
    vect (Vector): 
    radius (float): Half size of the cube (or radius of sphere circumscribed in the cube).

Returns:
    Vector: A copy of this vector, bound by cube.

#### vector_clamp_size2d

X.vector_clamp_size2d(a, min, max) -> Vector
Create a copy of this vector, with the 2D magnitude/size/length clamped between Min and Max. Z is unchanged.

Args:
    a (Vector): 
    min (double): 
    max (double): 

Returns:
    Vector:

#### vector_clamp_size_max

X.vector_clamp_size_max(a, max) -> Vector
Create a copy of this vector, with its maximum magnitude/size/length clamped to MaxSize.

Args:
    a (Vector): 
    max (double): 

Returns:
    Vector:

#### vector_clamp_size_max2d

X.vector_clamp_size_max2d(a, max) -> Vector
Create a copy of this vector, with the maximum 2D magnitude/size/length clamped to MaxSize. Z is unchanged.

Args:
    a (Vector): 
    max (double): 

Returns:
    Vector:

#### vector_component_max

X.vector_component_max(a, b) -> Vector
Find the maximum elements (X, Y and Z) between the two vector's components

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### vector_component_min

X.vector_component_min(a, b) -> Vector
Find the minimum elements (X, Y and Z) between the two vector's components

Args:
    a (Vector): 
    b (Vector): 

Returns:
    Vector:

#### vector_cosine_angle2d

X.vector_cosine_angle2d(a, b) -> double
Returns the cosine of the angle between this vector and another projected onto the XY plane (no Z).

Args:
    a (Vector): 
    b (Vector): the other vector to find the 2D cosine of the angle with.

Returns:
    double: The cosine.

#### vector_distance

X.vector_distance(v1, v2) -> double
Distance between two points.

Args:
    v1 (Vector): The first point.
    v2 (Vector): The second point.

Returns:
    double: The distance between two points.

#### vector_distance2d

X.vector_distance2d(v1, v2) -> double
Euclidean distance between two points in the XY plane (ignoring Z).

Args:
    v1 (Vector): The first point.
    v2 (Vector): The second point.

Returns:
    double: The distance between two points in the XY plane.

#### vector_distance2d_squared

X.vector_distance2d_squared(v1, v2) -> double
Squared euclidean distance between two points in the XY plane (ignoring Z).

Args:
    v1 (Vector): The first point.
    v2 (Vector): The second point.

Returns:
    double: The distance between two points in the XY plane.

#### vector_distance_squared

X.vector_distance_squared(v1, v2) -> double
Squared distance between two points.

Args:
    v1 (Vector): The first point.
    v2 (Vector): The second point.

Returns:
    double: The squared distance between two points.

#### vector_get_abs

X.vector_get_abs(a) -> Vector
Get a copy of this vector with absolute value of each component.

Args:
    a (Vector): 

Returns:
    Vector: A copy of this vector with absolute value of each component.

#### vector_get_abs_max

X.vector_get_abs_max(a) -> double
Find the maximum absolute element (abs(X), abs(Y) or abs(Z)) of a vector

Args:
    a (Vector): 

Returns:
    double:

#### vector_get_abs_min

X.vector_get_abs_min(a) -> double
Find the minimum absolute element (abs(X), abs(Y) or abs(Z)) of a vector

Args:
    a (Vector): 

Returns:
    double:

#### vector_get_projection

X.vector_get_projection(a) -> Vector
Projects 2D components of vector based on Z.

Args:
    a (Vector): 

Returns:
    Vector: Projected version of vector based on Z.

#### vector_get_sign_vector

X.vector_get_sign_vector(a) -> Vector
Get a copy of the vector as sign only.
Each component is set to +1 or -1, with the sign of zero treated as +1.

Args:
    a (Vector): copy of the vector with each component set to +1 or -1

Returns:
    Vector:

#### vector_heading_angle

X.vector_heading_angle(a) -> double
Convert a direction vector into a 'heading' angle.

Args:
    a (Vector): 

Returns:
    double: 'Heading' angle between +/-PI radians. 0 is pointing down +X.

#### vector_is_nan

X.vector_is_nan(a) -> bool
Determines if any component is not a number (NAN)

Args:
    a (Vector): 

Returns:
    bool: true if one or more components is NAN, otherwise false.

#### vector_is_nearly_zero

X.vector_is_nearly_zero(a, tolerance=0.000100) -> bool
Checks whether vector is near to zero within a specified tolerance.

Args:
    a (Vector): 
    tolerance (float): Error tolerance.

Returns:
    bool: true if vector is in tolerance to zero, otherwise false.

#### vector_is_normal

X.vector_is_normal(a) -> bool
Determines if vector is normalized / unit (length 1).

Args:
    a (Vector): 

Returns:
    bool: true if normalized, false otherwise.

#### vector_is_uniform

X.vector_is_uniform(a, tolerance=0.000100) -> bool
Checks whether all components of this vector are the same, within a tolerance.

Args:
    a (Vector): 
    tolerance (float): Error tolerance.

Returns:
    bool: true if the vectors are equal within tolerance limits, false otherwise.

#### vector_is_unit

X.vector_is_unit(a, squared_lenth_tolerance=0.000100) -> bool
Determines if vector is normalized / unit (length 1) within specified squared tolerance.

Args:
    a (Vector): 
    squared_lenth_tolerance (float): 

Returns:
    bool: true if unit, false otherwise.

#### vector_is_zero

X.vector_is_zero(a) -> bool
Checks whether all components of the vector are exactly zero.

Args:
    a (Vector): 

Returns:
    bool: true if vector is exactly zero, otherwise false.

#### vector_mirror_by_plane

X.vector_mirror_by_plane(a, plane) -> Vector
Mirrors a vector about a plane.

Args:
    a (Vector): 
    plane (Plane): 

Returns:
    Vector: Mirrored vector.

#### vector_normal2d

X.vector_normal2d(a, tolerance=0.000100) -> Vector
Gets a normalized unit copy of the 2D components of the vector, ensuring it is safe to do so. Z is set to zero.
Returns zero vector if vector length is too small to normalize.

Args:
    a (Vector): 
    tolerance (float): Minimum squared vector length.

Returns:
    Vector: Normalized copy if safe, (0,0,0) otherwise.

#### vector_normal_unsafe

X.vector_normal_unsafe(a) -> Vector
Calculates normalized unit version of vector without checking for zero length.

Args:
    a (Vector): 

Returns:
    Vector: Normalized version of vector.

#### vector_normalize

X.vector_normalize(a, tolerance=0.000000) -> Vector
Normalize this vector in-place if it is large enough or set it to (0,0,0) otherwise.

Args:
    a (Vector): 
    tolerance (float): Minimum squared length of vector for normalization.

Returns:
    Vector: 

    a (Vector):

#### vector_project_on_to_normal

X.vector_project_on_to_normal(v, normal) -> Vector
Gets a copy of this vector projected onto the input vector, which is assumed to be unit length.

Args:
    v (Vector): 
    normal (Vector): Vector to project onto (assumed to be unit length).

Returns:
    Vector: Projected vector.

#### vector_reciprocal

X.vector_reciprocal(a) -> Vector
Gets the reciprocal of this vector, avoiding division by zero.
Zero components are set to BIG_NUMBER.

Args:
    a (Vector): 

Returns:
    Vector: Reciprocal of this vector.

#### vector_set

X.vector_set(a, x, y, z) -> Vector
Set the values of the vector directly.

Args:
    a (Vector): 
    x (double): 
    y (double): 
    z (double): 

Returns:
    Vector: 

    a (Vector):

#### vector_slerp_normals

X.vector_slerp_normals(normal_a, normal_b, alpha) -> Vector
Interpolate from normalized vector A to normalized vector B along a spherical path.

Args:
    normal_a (Vector): Start direction of interpolation, must be normalized.
    normal_b (Vector): End target direction of interpolation, must be normalized.
    alpha (double): interpolation amount, usually between 0-1

Returns:
    Vector: Vector after interpolating between A and B along a spherical path.

#### vector_slerp_vector_to_direction

X.vector_slerp_vector_to_direction(vector, direction, alpha) -> Vector
Interpolate from a vector to the direction of another vector along a spherical path.

Args:
    vector (Vector): Vector we interpolate from
    direction (Vector): Target direction we interpolate to
    alpha (double): interpolation amount, usually between 0-1

Returns:
    Vector: Vector after interpolating between Vector and Direction along a spherical path. The magnitude will remain the length of the starting vector.

#### vector_snapped_to_grid

X.vector_snapped_to_grid(vect, grid_size) -> Vector
Gets a copy of this vector snapped to a grid.

Args:
    vect (Vector): 
    grid_size (float): Grid dimension / step.

Returns:
    Vector: A copy of this vector snapped to a grid.

#### vector_spring_interp

X.vector_spring_interp(current, target, spring_state, stiffness, critical_damping_factor, delta_time, mass=1.000000, target_velocity_amount=1.000000, clamp=False, min_value=[-1.000000, -1.000000, -1.000000], max_value=[1.000000, 1.000000, 1.000000], initialize_from_target=False) -> (Vector, spring_state=VectorSpringState)
Uses a simple spring model to interpolate a vector from Current to Target.

Args:
    current (Vector): Current value
    target (Vector): Target value
    spring_state (VectorSpringState): Data related to spring model (velocity, error, etc..) - Create a unique variable per spring
    stiffness (float): How stiff the spring model is (more stiffness means more oscillation around the target value)
    critical_damping_factor (float): How much damping to apply to the spring (0 means no damping, 1 means critically damped which means no oscillation)
    delta_time (float): Time difference since the last update
    mass (float): Multiplier that acts like mass on a spring
    target_velocity_amount (float): If 1 then the target velocity will be calculated and used, which results following the target more closely/without lag. Values down to zero (recommended when using this to smooth data) will progressively disable this effect.
    clamp (bool): Whether to use the Min/Max values to clamp the motion
    min_value (Vector): Clamps the minimum output value and cancels the velocity if it reaches this limit
    max_value (Vector): Clamps the maximum output value and cancels the velocity if it reaches this limit
    initialize_from_target (bool): If set then the current value will be set from the target on the first update

Returns:
    VectorSpringState: 

    spring_state (VectorSpringState): Data related to spring model (velocity, error, etc..) - Create a unique variable per spring

#### vector_to_degrees

X.vector_to_degrees(a) -> Vector
Converts a vector containing radian values to a vector containing degree values.

Args:
    a (Vector): 

Returns:
    Vector: Vector  containing degree values

#### vector_to_radians

X.vector_to_radians(a) -> Vector
Converts a vector containing degree values to a vector containing radian values.

Args:
    a (Vector): 

Returns:
    Vector: Vector containing radian values

#### vector_unit_cartesian_to_spherical

X.vector_unit_cartesian_to_spherical(a) -> Vector2D
Converts a Cartesian unit vector into spherical coordinates on the unit sphere.

Args:
    a (Vector): 

Returns:
    Vector2D: Output Theta will be in the range [0, PI], and output Phi will be in the range [-PI, PI].

#### vector_unwind_euler

X.vector_unwind_euler(a) -> Vector
When this vector contains Euler angles (degrees), ensure that angles are between +/-180

Args:
    a (Vector): 

Returns:
    Vector: 

    a (Vector):

#### weighted_moving_average_f_rotator

X.weighted_moving_average_f_rotator(current_sample, previous_sample, weight) -> Rotator
Calculates the new value in a weighted moving average series using the previous value and the weight

Args:
    current_sample (Rotator): The value to blend with the previous sample to get a new weighted value
    previous_sample (Rotator): The last value from the series
    weight (float): The weight to blend with

Returns:
    Rotator: the next value in the series

#### weighted_moving_average_f_vector

X.weighted_moving_average_f_vector(current_sample, previous_sample, weight) -> Vector
Calculates the new value in a weighted moving average series using the previous value and the weight

Args:
    current_sample (Vector): The value to blend with the previous sample to get a new weighted value
    previous_sample (Vector): The last value from the series
    weight (float): The weight to blend with

Returns:
    Vector: the next value in the series

#### weighted_moving_average_float

X.weighted_moving_average_float(current_sample, previous_sample, weight) -> float
Calculates the new value in a weighted moving average series using the previous value and the weight

Args:
    current_sample (float): The value to blend with the previous sample to get a new weighted value
    previous_sample (float): The last value from the series
    weight (float): The weight to blend with

Returns:
    float: the next value in the series

#### wrap

X.wrap(value, min=0, max=100) -> int32
Returns Value between A and B (inclusive) that wraps around

Args:
    value (int32): 
    min (int32): 
    max (int32): 

Returns:
    int32:

#### xor_int64_int64

X.xor_int64_int64(a, b) -> int64
Bitwise XOR (A ^ B)

Args:
    a (int64): 
    b (int64): 

Returns:
    int64:

#### xor_int_int

X.xor_int_int(a, b) -> int32
Bitwise XOR (A ^ B)

Args:
    a (int32): 
    b (int32): 

Returns:
    int32:


---

## MatineeCameraShakeFunctionLibrary

deprecated: 'MatineeCameraShakeFunctionLibrary' was renamed to 'LegacyCameraShakeFunctionLibrary'.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### conv_legacy_camera_shake

X.conv_legacy_camera_shake(camera_shake) -> LegacyCameraShake
Conv Legacy Camera Shake

Args:
    camera_shake (CameraShakeBase): 

Returns:
    LegacyCameraShake:

#### conv_matinee_camera_shake

deprecated: 'conv_matinee_camera_shake' was renamed to 'conv_legacy_camera_shake'.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## MediaLibrary

Blueprint library for Media related functions.

**C++ Source:**

- **Module**: MediaAssets
- **File**: MediaBlueprintFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### enumerate_audio_capture_devices

X.enumerate_audio_capture_devices(filter=-1) -> Array[MediaCaptureDevice]
Enumerate available audio capture devices.

To filter for a specific subset of devices, use the MakeBitmask node
with EMediaAudioCaptureDeviceFilter as the Bitmask Enum.

Args:
    filter (int32): The types of capture devices to return (-1 = all).

Returns:
    Array[MediaCaptureDevice]: 

    out_devices (Array[MediaCaptureDevice]): Will contain the available capture devices.

#### enumerate_video_capture_devices

X.enumerate_video_capture_devices(filter=-1) -> Array[MediaCaptureDevice]
Enumerate available audio capture devices.

To filter for a specific subset of devices, use the MakeBitmask node
with EMediaVideoCaptureDeviceFilter as the Bitmask Enum.

Args:
    filter (int32): The types of capture devices to return (-1 = all).

Returns:
    Array[MediaCaptureDevice]: 

    out_devices (Array[MediaCaptureDevice]): Will contain the available capture devices.

#### enumerate_webcam_capture_devices

X.enumerate_webcam_capture_devices(filter=-1) -> Array[MediaCaptureDevice]
Enumerate available audio capture devices.

To filter for a specific subset of devices, use the MakeBitmask node
with EMediaWebcamCaptureDeviceFilter as the Bitmask Enum.

Args:
    filter (int32): The types of capture devices to return (-1 = all).

Returns:
    Array[MediaCaptureDevice]: 

    out_devices (Array[MediaCaptureDevice]): Will contain the available capture devices.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## MetaSoundBuilderSubsystem

The subsystem in charge of tracking MetaSound builders

**C++ Source:**

- **Plugin**: Metasound
- **Module**: MetasoundEngine
- **File**: MetasoundBuilderSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_bool_array_meta_sound_literal

x.create_bool_array_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create Bool Array Meta Sound Literal

Args:
    value (Array[bool]): 

Returns:
    Name: 

    data_type (Name):

#### create_bool_meta_sound_literal

x.create_bool_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create Bool Meta Sound Literal

Args:
    value (bool): 

Returns:
    Name: 

    data_type (Name):

#### create_float_array_meta_sound_literal

x.create_float_array_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create Float Array Meta Sound Literal

Args:
    value (Array[float]): 

Returns:
    Name: 

    data_type (Name):

#### create_float_meta_sound_literal

x.create_float_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create Float Meta Sound Literal

Args:
    value (float): 

Returns:
    Name: 

    data_type (Name):

#### create_int_array_meta_sound_literal

x.create_int_array_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create Int Array Meta Sound Literal

Args:
    value (Array[int32]): 

Returns:
    Name: 

    data_type (Name):

#### create_int_meta_sound_literal

x.create_int_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create Int Meta Sound Literal

Args:
    value (int32): 

Returns:
    Name: 

    data_type (Name):

#### create_meta_sound_literal_from_param

x.create_meta_sound_literal_from_param(param) -> MetasoundFrontendLiteral
Create Meta Sound Literal from Param

Args:
    param (AudioParameter): 

Returns:
    MetasoundFrontendLiteral:

#### create_object_array_meta_sound_literal

x.create_object_array_meta_sound_literal(value) -> MetasoundFrontendLiteral
Create Object Array Meta Sound Literal

Args:
    value (Array[Object]): 

Returns:
    MetasoundFrontendLiteral:

#### create_object_meta_sound_literal

x.create_object_meta_sound_literal(value) -> MetasoundFrontendLiteral
Create Object Meta Sound Literal

Args:
    value (Object): 

Returns:
    MetasoundFrontendLiteral:

#### create_patch_builder

x.create_patch_builder(builder_name) -> (MetaSoundPatchBuilder, out_result=MetaSoundBuilderResult)
Create Patch Builder

Args:
    builder_name (Name): 

Returns:
    MetaSoundBuilderResult: 

    out_result (MetaSoundBuilderResult):

#### create_patch_preset_builder

x.create_patch_preset_builder(builder_name, referenced_patch_class) -> (MetaSoundPatchBuilder, out_result=MetaSoundBuilderResult)
Create Patch Preset Builder

Args:
    builder_name (Name): 
    referenced_patch_class (MetaSoundDocumentInterface): 

Returns:
    MetaSoundBuilderResult: 

    out_result (MetaSoundBuilderResult):

#### create_source_builder

x.create_source_builder(builder_name, output_format=MetaSoundOutputAudioFormat.MONO, is_one_shot=True) -> (MetaSoundSourceBuilder, on_play_node_output=MetaSoundBuilderNodeOutputHandle, on_finished_node_input=MetaSoundBuilderNodeInputHandle, audio_out_node_inputs=Array[MetaSoundBuilderNodeInputHandle], out_result=MetaSoundBuilderResult)
Create Source Builder

Args:
    builder_name (Name): 
    output_format (MetaSoundOutputAudioFormat): 
    is_one_shot (bool): 

Returns:
    tuple: 

    on_play_node_output (MetaSoundBuilderNodeOutputHandle): 

    on_finished_node_input (MetaSoundBuilderNodeInputHandle): 

    audio_out_node_inputs (Array[MetaSoundBuilderNodeInputHandle]): 

    out_result (MetaSoundBuilderResult):

#### create_source_preset_builder

x.create_source_preset_builder(builder_name, referenced_source_class) -> (MetaSoundSourceBuilder, out_result=MetaSoundBuilderResult)
Create Source Preset Builder

Args:
    builder_name (Name): 
    referenced_source_class (MetaSoundDocumentInterface): 

Returns:
    MetaSoundBuilderResult: 

    out_result (MetaSoundBuilderResult):

#### create_string_array_meta_sound_literal

x.create_string_array_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create String Array Meta Sound Literal

Args:
    value (Array[str]): 

Returns:
    Name: 

    data_type (Name):

#### create_string_meta_sound_literal

x.create_string_meta_sound_literal(value) -> (MetasoundFrontendLiteral, data_type=Name)
Create String Meta Sound Literal

Args:
    value (str): 

Returns:
    Name: 

    data_type (Name):

#### find_builder

x.find_builder(builder_name) -> MetaSoundBuilderBase
Find Builder

Args:
    builder_name (Name): 

Returns:
    MetaSoundBuilderBase:

#### find_patch_builder

x.find_patch_builder(builder_name) -> MetaSoundPatchBuilder
Find Patch Builder

Args:
    builder_name (Name): 

Returns:
    MetaSoundPatchBuilder:

#### find_source_builder

x.find_source_builder(builder_name) -> MetaSoundSourceBuilder
Find Source Builder

Args:
    builder_name (Name): 

Returns:
    MetaSoundSourceBuilder:

#### is_interface_registered

x.is_interface_registered(interface_name) -> bool
Is Interface Registered

Args:
    interface_name (Name): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### register_builder

x.register_builder(builder_name, builder) -> None
Adds builder to subsystem's registry to make it persistent and easily accessible by multiple systems or Blueprints

Args:
    builder_name (Name): 
    builder (MetaSoundBuilderBase):

#### register_patch_builder

x.register_patch_builder(builder_name, builder) -> None
Adds builder to subsystem's registry to make it persistent and easily accessible by multiple systems or Blueprints

Args:
    builder_name (Name): 
    builder (MetaSoundPatchBuilder):

#### register_source_builder

x.register_source_builder(builder_name, builder) -> None
Adds builder to subsystem's registry to make it persistent and easily accessible by multiple systems or Blueprints

Args:
    builder_name (Name): 
    builder (MetaSoundSourceBuilder):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### unregister_builder

x.unregister_builder(builder_name) -> bool
Unregister Builder

Args:
    builder_name (Name): 

Returns:
    bool:

#### unregister_patch_builder

x.unregister_patch_builder(builder_name) -> bool
Unregister Patch Builder

Args:
    builder_name (Name): 

Returns:
    bool:

#### unregister_source_builder

x.unregister_source_builder(builder_name) -> bool
Unregister Source Builder

Args:
    builder_name (Name): 

Returns:
    bool:


---

## MetaSoundOutputSubsystem

Provides access to a playing Metasound generator's outputs

**C++ Source:**

- **Plugin**: Metasound
- **Module**: MetasoundEngine
- **File**: MetasoundOutputSubsystem.h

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

#### watch_output

x.watch_output(audio_component, output_name, on_output_value_changed, analyzer_name="None", analyzer_output_name="None") -> bool
Watch an output on a Metasound playing on a given audio component.

Args:
    audio_component (AudioComponent): The audio component
    output_name (Name): The user-specified name of the output in the Metasound
    on_output_value_changed (OnMetasoundOutputValueChanged): The event to fire when the output's value changes
    analyzer_name (Name): (optional) The name of the analyzer to use on the output, defaults to a passthrough
    analyzer_output_name (Name): (optional) The name of the output on the analyzer to watch, defaults to the passthrough output

Returns:
    bool: true if the watch setup succeeded, false otherwise


---

## ModularSynthLibrary

Modular Synth Library

**C++ Source:**

- **Plugin**: Synthesis
- **Module**: Synthesis
- **File**: EpicSynth1Component.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_modular_synth_preset_to_bank_asset

X.add_modular_synth_preset_to_bank_asset(bank, preset, preset_name) -> None
Adds the modular synth preset to the bank asset in the content browser. Only call during editor.

Args:
    bank (ModularSynthPresetBank): 
    preset (ModularSynthPreset): 
    preset_name (str):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## NetPushModelHelpers

Net Push Model Helpers

**C++ Source:**

- **Module**: Engine
- **File**: NetPushModelHelpers.h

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

#### mark_property_dirty

X.mark_property_dirty(object, property_name) -> None
Mark replicated property as dirty with the Push Model networking system

Args:
    object (Object): 
    property_name (Name):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PaperSpriteLibrary

Paper Sprite Blueprint Library

**C++ Source:**

- **Plugin**: Paper2D
- **Module**: Paper2D
- **File**: PaperSpriteBlueprintLibrary.h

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

#### make_brush_from_sprite

X.make_brush_from_sprite(sprite, width, height) -> SlateBrush
Make Brush from Sprite

Args:
    sprite (PaperSprite): 
    width (int32): 
    height (int32): 

Returns:
    SlateBrush:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PhysicsThreadLibrary

Physics Thread Library

**C++ Source:**

- **Module**: Engine
- **File**: PhysicsThreadLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_force

X.add_force(handle, force, accel_change=False) -> None
Add a force to a single rigid body.
This is like a 'thruster'. Good for adding a burst over some (non zero) time. Should be called every frame for the duration of the force.

Args:
    handle (BodyInstanceAsyncPhysicsTickHandle): 
    force (Vector): Force vector to apply. Magnitude indicates strength of force.
    accel_change (bool): If true, Force is taken as a change in acceleration instead of a physical force (i.e. mass will have no effect).

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PlatformInputDeviceMapperLibrary

deprecated: 'PlatformInputDeviceMapperLibrary' was renamed to 'InputDeviceLibrary'.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### equal_equal_input_device_id

X.equal_equal_input_device_id(a, b) -> bool
Returns true if InputDeviceId A is equal to InputDeviceId B (A == B)

Args:
    a (InputDeviceId): 
    b (InputDeviceId): 

Returns:
    bool:

#### equal_equal_platform_user_id

X.equal_equal_platform_user_id(a, b) -> bool
Returns true if PlatformUserId A is equal to PlatformUserId B (A == B)

Args:
    a (PlatformUserId): 
    b (PlatformUserId): 

Returns:
    bool:

#### get_all_active_users

X.get_all_active_users() -> (int32, out_users=Array[PlatformUserId])
Get all currently active platform ids, anyone who has a mapped input device

Returns:
    Array[PlatformUserId]: The number of active platform users

    out_users (Array[PlatformUserId]): Array that will be populated with the platform users.

#### get_all_connected_input_devices

X.get_all_connected_input_devices() -> (int32, out_input_devices=Array[InputDeviceId])
Gather all currently connected input devices

Returns:
    Array[InputDeviceId]: The number of connected input devices

    out_input_devices (Array[InputDeviceId]): Array of input devices to populate

#### get_all_input_devices

X.get_all_input_devices() -> (int32, out_input_devices=Array[InputDeviceId])
Get all mapped input devices on this platform regardless of their connection state.

Returns:
    Array[InputDeviceId]: The number of connected input devices

    out_input_devices (Array[InputDeviceId]): Array of input devices to populate

#### get_all_input_devices_for_user

X.get_all_input_devices_for_user(user_id) -> (int32, out_input_devices=Array[InputDeviceId])
Populates the OutInputDevices array with any InputDeviceID's that are mapped to the given platform user

Args:
    user_id (PlatformUserId): The Platform User to gather the input devices of.

Returns:
    Array[InputDeviceId]: The number of mapped devices, INDEX_NONE if the user was not found.

    out_input_devices (Array[InputDeviceId]): Array of input device ID's that will be populated with the mapped devices.

#### get_default_input_device

X.get_default_input_device() -> InputDeviceId
Returns the default device id used for things like keyboard/mouse input

Returns:
    InputDeviceId:

#### get_input_device_connection_state

X.get_input_device_connection_state(device_id) -> InputDeviceConnectionState
Gets the connection state of the given input device.

Args:
    device_id (InputDeviceId): The device to get the connection state of

Returns:
    InputDeviceConnectionState: The connection state of the given device. EInputDeviceConnectionState::Unknown if the device is not mapped

#### get_player_controller_from_input_device

X.get_player_controller_from_input_device(device_id) -> PlayerController
Get the player controller who owns the given input device id

Args:
    device_id (InputDeviceId): 

Returns:
    PlayerController:

#### get_player_controller_from_platform_user

X.get_player_controller_from_platform_user(user_id) -> PlayerController
Get the player controller who has the given Platform User ID.

Args:
    user_id (PlatformUserId): 

Returns:
    PlayerController:

#### get_primary_input_device_for_user

X.get_primary_input_device_for_user(user_id) -> InputDeviceId
Returns the primary input device used by a specific player, or INPUTDEVICEID_NONE if invalid

Args:
    user_id (PlatformUserId): 

Returns:
    InputDeviceId:

#### get_primary_platform_user

X.get_primary_platform_user() -> PlatformUserId
Returns the 'Primary' Platform user for this platform.
This typically has an internal ID of '0' and is used as the default platform user to
map devices such as the keyboard and mouse that don't get assigned unique ID's from their
owning platform code.

Returns:
    PlatformUserId:

#### get_user_for_input_device

X.get_user_for_input_device(device_id) -> PlatformUserId
Returns the platform user attached to this input device, or PLATFORMUSERID_NONE if invalid

Args:
    device_id (InputDeviceId): 

Returns:
    PlatformUserId:

#### get_user_for_unpaired_input_devices

X.get_user_for_unpaired_input_devices() -> PlatformUserId
Returns the platform user id that is being used for unmapped input devices.
Will be PLATFORMUSERID_NONE if platform does not support this (this is the default behavior)

Returns:
    PlatformUserId:

#### is_device_property_handle_valid

X.is_device_property_handle_valid(handle) -> bool
Returns true if the given handle is valid

Args:
    handle (InputDevicePropertyHandle): 

Returns:
    bool:

#### is_input_device_mapped_to_unpaired_user

X.is_input_device_mapped_to_unpaired_user(input_device) -> bool
Returns true if the given input device is mapped to the unpaired platform user id.

Args:
    input_device (InputDeviceId): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_unpaired_user_id

X.is_unpaired_user_id(platform_id) -> bool
Returns true if the given Platform User Id is the user for unpaired input devices on this platform.

Args:
    platform_id (PlatformUserId): 

Returns:
    bool:

#### is_valid_input_device

X.is_valid_input_device(device_id) -> bool
Check if the given input device is valid

Args:
    device_id (InputDeviceId): 

Returns:
    bool: True if the given input device is valid (it has been assigned an ID by the PlatformInputDeviceMapper)

#### is_valid_platform_id

X.is_valid_platform_id(user_id) -> bool
Check if the given platform ID is valid

Args:
    user_id (PlatformUserId): 

Returns:
    bool: True if the platform ID is valid (it has been assigned by the PlatformInputDeviceMapper)

#### not_equal_input_device_id

X.not_equal_input_device_id(a, b) -> bool
Returns true if InputDeviceId A is not equal to InputDeviceId B (A != B)

Args:
    a (InputDeviceId): 
    b (InputDeviceId): 

Returns:
    bool:

#### not_equal_platform_user_id

X.not_equal_platform_user_id(a, b) -> bool
Returns true if PlatformUserId A is not equal to PlatformUserId B (A != B)

Args:
    a (PlatformUserId): 
    b (PlatformUserId): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## PlatformLibrary

Blueprint Platform Library

**C++ Source:**

- **Module**: Engine
- **File**: BlueprintPlatformLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### cancel_local_notification

X.cancel_local_notification(activation_event) -> None
Cancel a local notification given the ActivationEvent

Args:
    activation_event (str): The string passed into the Schedule call for the notification to be cancelled

#### cancel_local_notification_by_id

X.cancel_local_notification_by_id(notification_id) -> None
Cancel a local notification given the ActivationEvent

Args:
    notification_id (int32): The Id returned from one of the ScheduleLocalNotification* functions

#### clear_all_local_notifications

X.clear_all_local_notifications() -> None
Clear all pending local notifications. Typically this will be done before scheduling new notifications when going into the background

#### get_allowed_device_orientation

X.get_allowed_device_orientation() -> ScreenOrientation
Returns the allowed orientation of the device. This is NOT the same as GetDeviceOrientation, which only returns Portrait, LandscapeLeft,
PortraitUpsideDown or LandscapeRight. The allowed orientation limits what orientation your device can have. So if you set the allowed orientation
to LandscapeLeft, GetDeviceOrientation will only ever return LandscapeLeft. But if you set the allowed orientation to LandscapeSensor, you are actually
restricting the allowed orientations to LandscapeLeft OR LandscapeRight (depending on the sensor), so GetDeviceOrientation might return LandscapeLeft OR LandscapeRight.

Returns:
    ScreenOrientation: An EDeviceScreenOrientation value.

#### get_device_orientation

X.get_device_orientation() -> ScreenOrientation
Returns the current orientation of the device: will be either Portrait, LandscapeLeft, PortraitUpsideDown or LandscapeRight.

Returns:
    ScreenOrientation: An EDeviceScreenOrientation value.

#### get_launch_notification

X.get_launch_notification() -> (notification_launched_app=bool, activation_event=str, fire_date=int32)
Get the local notification that was used to launch the app

Returns:
    tuple: 

    notification_launched_app (bool): Return true if a notification was used to launch the app

    activation_event (str): Returns the name of the ActivationEvent if a notification was used to launch the app

    fire_date (int32): Returns the time the notification was activated

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### schedule_local_notification_at_time

X.schedule_local_notification_at_time(fire_date_time, local_time, title, body, action, activation_event) -> int32
Schedule a local notification at a specific time, inLocalTime specifies the current local time or if UTC time should be used

Args:
    fire_date_time (DateTime): The time at which to fire the local notification
    local_time (bool): If true the provided time is in the local timezone, if false it is in UTC
    title (Text): The title of the notification
    body (Text): The more detailed description of the notification
    action (Text): The text to be displayed on the slider controller
    activation_event (str): A string that is passed in the delegate callback when the app is brought into the foreground from the user activating the notification

Returns:
    int32:

#### schedule_local_notification_badge_at_time

X.schedule_local_notification_badge_at_time(fire_date_time, local_time, activation_event) -> int32
Schedule a local notification badge at a specific time, inLocalTime specifies the current local time or if UTC time should be used

Args:
    fire_date_time (DateTime): The time at which to fire the local notification
    local_time (bool): If true the provided time is in the local timezone, if false it is in UTC
    activation_event (str): A string that is passed in the delegate callback when the app is brought into the foreground from the user activating the notification

Returns:
    int32:

#### schedule_local_notification_badge_from_now

X.schedule_local_notification_badge_from_now(in_seconds_from_now, activation_event) -> None
Schedule a local notification badge to fire inSecondsFromNow from now

Args:
    in_seconds_from_now (int32): The seconds until the notification should fire
    activation_event (str): A string that is passed in the delegate callback when the app is brought into the foreground from the user activating the notification

#### schedule_local_notification_from_now

X.schedule_local_notification_from_now(in_seconds_from_now, title, body, action, activation_event) -> int32
Schedule a local notification to fire inSecondsFromNow from now

Args:
    in_seconds_from_now (int32): The seconds until the notification should fire
    title (Text): The title of the notification
    body (Text): The more detailed description of the notification
    action (Text): The text to be displayed on the slider controller
    activation_event (str): A string that is passed in the delegate callback when the app is brought into the foreground from the user activating the notification

Returns:
    int32:

#### set_allowed_device_orientation

X.set_allowed_device_orientation(new_allowed_device_orientation) -> None
Set the allowed orientation of the device.

Args:
    new_allowed_device_orientation (ScreenOrientation):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## QuartzSubsystem

Quartz Subsystem

**C++ Source:**

- **Module**: AudioMixer
- **File**: QuartzSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### create_new_clock

x.create_new_clock(world_context_object, clock_name, settings, override_settings_if_clock_exists=False, use_audio_engine_clock_manager=True) -> QuartzClockHandle
Clock Creation
create a new clock (or return handle if clock already exists)

Args:
    world_context_object (Object): 
    clock_name (Name): 
    settings (QuartzClockSettings): 
    override_settings_if_clock_exists (bool): 
    use_audio_engine_clock_manager (bool): 

Returns:
    QuartzClockHandle:

#### delete_clock_by_handle

x.delete_clock_by_handle(world_context_object, clock_handle) -> QuartzClockHandle
delete an existing clock given its clock handle

Args:
    world_context_object (Object): 
    clock_handle (QuartzClockHandle): 

Returns:
    QuartzClockHandle: 

    clock_handle (QuartzClockHandle):

#### delete_clock_by_name

x.delete_clock_by_name(world_context_object, clock_name) -> None
delete an existing clock given its name

Args:
    world_context_object (Object): 
    clock_name (Name):

#### does_clock_exist

x.does_clock_exist(world_context_object, clock_name) -> bool
returns true if the clock exists

Args:
    world_context_object (Object): 
    clock_name (Name): 

Returns:
    bool:

#### get_audio_render_thread_to_game_thread_average_latency

x.get_audio_render_thread_to_game_thread_average_latency() -> float
latency data (Audio Render Thread -> Game thread)

Returns:
    float:

#### get_audio_render_thread_to_game_thread_max_latency

x.get_audio_render_thread_to_game_thread_max_latency() -> float
Get Audio Render Thread to Game Thread Max Latency

Returns:
    float:

#### get_audio_render_thread_to_game_thread_min_latency

x.get_audio_render_thread_to_game_thread_min_latency() -> float
Get Audio Render Thread to Game Thread Min Latency

Returns:
    float:

#### get_current_clock_timestamp

x.get_current_clock_timestamp(world_context_object, clock_name) -> QuartzTransportTimeStamp
Retrieves a timestamp for the clock

Args:
    world_context_object (Object): 
    clock_name (Name): 

Returns:
    QuartzTransportTimeStamp:

#### get_duration_of_quantization_type_in_seconds

x.get_duration_of_quantization_type_in_seconds(world_context_object, clock_name, quantization_type, multiplier=1.000000) -> float
Returns the duration in seconds of the given Quantization Type

Args:
    world_context_object (Object): 
    clock_name (Name): 
    quantization_type (QuartzCommandQuantization): 
    multiplier (float): 

Returns:
    float:

#### get_estimated_clock_run_time

x.get_estimated_clock_run_time(world_context_object, clock_name) -> float
Returns the amount of time, in seconds, the clock has been running. Caution: due to latency, this will not be perfectly accurate

Args:
    world_context_object (Object): 
    clock_name (Name): 

Returns:
    float:

#### get_game_thread_to_audio_render_thread_average_latency

x.get_game_thread_to_audio_render_thread_average_latency(world_context_object) -> float
latency data (Game thread -> Audio Render Thread)

Args:
    world_context_object (Object): 

Returns:
    float:

#### get_game_thread_to_audio_render_thread_max_latency

x.get_game_thread_to_audio_render_thread_max_latency(world_context_object) -> float
Get Game Thread to Audio Render Thread Max Latency

Args:
    world_context_object (Object): 

Returns:
    float:

#### get_game_thread_to_audio_render_thread_min_latency

x.get_game_thread_to_audio_render_thread_min_latency(world_context_object) -> float
Get Game Thread to Audio Render Thread Min Latency

Args:
    world_context_object (Object): 

Returns:
    float:

#### get_handle_for_clock

x.get_handle_for_clock(world_context_object, clock_name) -> QuartzClockHandle
get handle for existing clock

Args:
    world_context_object (Object): 
    clock_name (Name): 

Returns:
    QuartzClockHandle:

#### get_round_trip_average_latency

x.get_round_trip_average_latency(world_context_object) -> float
latency data (Round trip)

Args:
    world_context_object (Object): 

Returns:
    float:

#### get_round_trip_max_latency

x.get_round_trip_max_latency(world_context_object) -> float
Get Round Trip Max Latency

Args:
    world_context_object (Object): 

Returns:
    float:

#### get_round_trip_min_latency

x.get_round_trip_min_latency(world_context_object) -> float
Get Round Trip Min Latency

Args:
    world_context_object (Object): 

Returns:
    float:

#### is_clock_running

x.is_clock_running(world_context_object, clock_name) -> bool
returns true if the clock is running

Args:
    world_context_object (Object): 
    clock_name (Name): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_quartz_enabled

x.is_quartz_enabled() -> bool
Is Quartz Enabled

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ReplaySubsystem

Replay Subsystem

**C++ Source:**

- **Module**: Engine
- **File**: ReplaySubsystem.h

**Editor Properties:** (see get_editor_property/set_editor_property)

- ``load_default_map_on_stop`` (bool):  [Read-Write] Whether to reload the default map when StopReplay is called.

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_active_replay_name

x.get_active_replay_name() -> str
Get current recording/playing replay name

Returns:
    str: FString Name of relpay (session id, file name, etc)

#### get_replay_current_time

x.get_replay_current_time() -> float
Get current recording/playing replay time

Returns:
    float: float Current recording/playback time in seconds

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_playing

x.is_playing() -> bool
Is Playing

Returns:
    bool:

#### is_recording

x.is_recording() -> bool
Is Recording

Returns:
    bool:

#### request_checkpoint

x.request_checkpoint() -> None
Request a checkpoint write, if currently recording.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## StereoLayerFunctionLibrary

StereoLayer Extensions Function Library

**C++ Source:**

- **Module**: Engine
- **File**: StereoLayerFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### enable_auto_loading_splash_screen

X.enable_auto_loading_splash_screen(auto_show_enabled) -> None
Enable Auto Loading Splash Screen
deprecated: We don't recommend using Auto Show Loading Screen any longer, and it will be removed in a future update.

Args:
    auto_show_enabled (bool):

#### hide_splash_screen

X.hide_splash_screen() -> None
Hide the splash screen and return to normal display.
deprecated: Please use Hide Loading Screen instead.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_splash_screen

X.set_splash_screen(texture, scale=[1.000000, 1.000000], offset=[0.000000, 0.000000, 0.000000], show_loading_movie=False, show_on_set=False) -> None
Set splash screen attributes
deprecated: Please use Add Loading Screen Splash instead.

Args:
    texture (Texture): (in) A texture to be used for the splash. B8R8G8A8 format.
    scale (Vector2D): (in) Scale multiplier of the splash screen.
    offset (Vector): (in) Position in UE Units to offset the Splash Screen by
    show_loading_movie (bool): 
    show_on_set (bool):

#### show_splash_screen

X.show_splash_screen() -> None
Show the splash screen and override the VR display
deprecated: Please use Show Loading Screen instead.


---

## StringLibrary

Kismet String Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetStringLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### build_string_bool

X.build_string_bool(append_to, prefix, bool, suffix) -> str
Converts a boolean->string, creating a new string in the form AppendTo+Prefix+InBool+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    bool (bool): The bool value to convert. Will add "true" or "false" to the conversion string
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_color

X.build_string_color(append_to, prefix, color, suffix) -> str
Converts a color->string, creating a new string in the form AppendTo+Prefix+InColor+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    color (LinearColor): The linear color value to convert. Uses the standard ToString conversion
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_double

X.build_string_double(append_to, prefix, double, suffix) -> str
Converts a double->string, create a new string in the form AppendTo+Prefix+InDouble+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    double (double): The double value to convert
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_float

deprecated: 'build_string_float' was renamed to 'build_string_double'.

#### build_string_int

X.build_string_int(append_to, prefix, int, suffix) -> str
Converts a int->string, creating a new string in the form AppendTo+Prefix+InInt+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    int (int32): The int value to convert
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_int_vector

X.build_string_int_vector(append_to, prefix, int_vector, suffix) -> str
Converts an IntVector->string, creating a new string in the form AppendTo+Prefix+InIntVector+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    int_vector (IntVector): The intVector value to convert. Uses the standard FVector::ToString conversion
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_name

X.build_string_name(append_to, prefix, name, suffix) -> str
Converts a color->string, creating a new string in the form AppendTo+Prefix+InName+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    name (Name): The name value to convert
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_object

X.build_string_object(append_to, prefix, obj, suffix) -> str
Converts a object->string, creating a new string in the form AppendTo+Prefix+object name+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    obj (Object): The object to convert. Will insert the name of the object into the conversion string
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_rotator

X.build_string_rotator(append_to, prefix, rot, suffix) -> str
Converts a rotator->string, creating a new string in the form AppendTo+Prefix+InRot+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    rot (Rotator): The rotator value to convert. Uses the standard ToString conversion
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_vector

X.build_string_vector(append_to, prefix, vector, suffix) -> str
Converts a vector->string, creating a new string in the form AppendTo+Prefix+InVector+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    vector (Vector): The vector value to convert. Uses the standard FVector::ToString conversion
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### build_string_vector2d

X.build_string_vector2d(append_to, prefix, vector2d, suffix) -> str
Converts a vector2d->string, creating a new string in the form AppendTo+Prefix+InVector2d+Suffix

Args:
    append_to (str): An existing string to use as the start of the conversion string
    prefix (str): A string to use as a prefix, after the AppendTo string
    vector2d (Vector2D): The vector2d value to convert. Uses the standard FVector2D::ToString conversion
    suffix (str): A suffix to append to the end of the conversion string

Returns:
    str: A new string built from the passed parameters

#### concat_str_str

X.concat_str_str(a, b) -> str
Concatenates two strings together to make a new string

Args:
    a (str): The original string
    b (str): The string to append to A

Returns:
    str: A new string which is the concatenation of A+B

#### contains

X.contains(search_in, substring, use_case=False, search_from_end=False) -> bool
Returns whether this string contains the specified substring.

Args:
    search_in (str): 
    substring (str): 
    use_case (bool): 
    search_from_end (bool): 

Returns:
    bool: Returns whether the string contains the substring

#### conv_bool_to_string

X.conv_bool_to_string(bool) -> str
Converts a boolean value to a string, either 'true' or 'false'

Args:
    bool (bool): 

Returns:
    str:

#### conv_byte_to_string

X.conv_byte_to_string(byte) -> str
Converts a byte value to a string

Args:
    byte (uint8): 

Returns:
    str:

#### conv_color_to_string

X.conv_color_to_string(color) -> str
Converts a linear color value to a string, in the form '(R=,G=,B=,A=)'

Args:
    color (LinearColor): 

Returns:
    str:

#### conv_double_to_string

X.conv_double_to_string(double) -> str
Converts a double value to a string

Args:
    double (double): 

Returns:
    str:

#### conv_float_to_string

deprecated: 'conv_float_to_string' was renamed to 'conv_double_to_string'.

#### conv_input_device_id_to_string

X.conv_input_device_id_to_string(device_id) -> str
Converts a InputDeviceId value to a string

Args:
    device_id (InputDeviceId): 

Returns:
    str:

#### conv_int64_to_string

X.conv_int64_to_string(int) -> str
Converts an 64-bit integer value to a string

Args:
    int (int64): 

Returns:
    str:

#### conv_int_point_to_string

X.conv_int_point_to_string(int_point) -> str
Converts an IntPoint value to a string, in the form 'X= Y='

Args:
    int_point (IntPoint): 

Returns:
    str:

#### conv_int_to_string

X.conv_int_to_string(int) -> str
Converts an integer value to a string

Args:
    int (int32): 

Returns:
    str:

#### conv_int_vector_to_string

X.conv_int_vector_to_string(int_vec) -> str
Converts an IntVector value to a string, in the form 'X= Y= Z='

Args:
    int_vec (IntVector): 

Returns:
    str:

#### conv_matrix_to_string

X.conv_matrix_to_string(matrix) -> str
Converts a name value to a string

Args:
    matrix (Matrix): 

Returns:
    str:

#### conv_name_to_string

X.conv_name_to_string(name) -> str
Converts a name value to a string

Args:
    name (Name): 

Returns:
    str:

#### conv_object_to_string

X.conv_object_to_string(obj) -> str
Converts a UObject value to a string by calling the object's GetName method

Args:
    obj (Object): 

Returns:
    str:

#### conv_platform_user_id_to_string

X.conv_platform_user_id_to_string(platform_user_id) -> str
Converts a PlatformUserId value to a string

Args:
    platform_user_id (PlatformUserId): 

Returns:
    str:

#### conv_rotator_to_string

X.conv_rotator_to_string(rot) -> str
Converts a rotator value to a string, in the form 'P= Y= R='

Args:
    rot (Rotator): 

Returns:
    str:

#### conv_string_to_color

X.conv_string_to_color(string) -> (out_converted_color=LinearColor, out_is_valid=bool)
Convert String Back To Color. IsValid indicates whether or not the string could be successfully converted.

Args:
    string (str): 

Returns:
    tuple: 

    out_converted_color (LinearColor): 

    out_is_valid (bool):

#### conv_string_to_double

X.conv_string_to_double(string) -> double
Converts a string to a double value

Args:
    string (str): 

Returns:
    double:

#### conv_string_to_float

deprecated: 'conv_string_to_float' was renamed to 'conv_string_to_double'.

#### conv_string_to_int

X.conv_string_to_int(string) -> int32
Converts a string to a int value

Args:
    string (str): 

Returns:
    int32:

#### conv_string_to_int64

X.conv_string_to_int64(string) -> int64
Converts a string to a int value

Args:
    string (str): 

Returns:
    int64:

#### conv_string_to_name

X.conv_string_to_name(string) -> Name
Converts a string to a name value

Args:
    string (str): 

Returns:
    Name:

#### conv_string_to_rotator

X.conv_string_to_rotator(string) -> (out_converted_rotator=Rotator, out_is_valid=bool)
Convert String Back To Rotator. IsValid indicates whether or not the string could be successfully converted.

Args:
    string (str): 

Returns:
    tuple: 

    out_converted_rotator (Rotator): 

    out_is_valid (bool):

#### conv_string_to_vector

X.conv_string_to_vector(string) -> (out_converted_vector=Vector, out_is_valid=bool)
Convert String Back To Vector. IsValid indicates whether or not the string could be successfully converted.

Args:
    string (str): 

Returns:
    tuple: 

    out_converted_vector (Vector): 

    out_is_valid (bool):

#### conv_string_to_vector2d

X.conv_string_to_vector2d(string) -> (out_converted_vector2d=Vector2D, out_is_valid=bool)
Convert String Back To Vector2D. IsValid indicates whether or not the string could be successfully converted.

Args:
    string (str): 

Returns:
    tuple: 

    out_converted_vector2d (Vector2D): 

    out_is_valid (bool):

#### conv_string_to_vector3f

X.conv_string_to_vector3f(string) -> (out_converted_vector=Vector3f, out_is_valid=bool)
Convert String Back To Float Vector. IsValid indicates whether or not the string could be successfully converted.

Args:
    string (str): 

Returns:
    tuple: 

    out_converted_vector (Vector3f): 

    out_is_valid (bool):

#### conv_transform_to_string

X.conv_transform_to_string(trans) -> str
Converts a transform value to a string, in the form 'Translation: X= Y= Z= Rotation: P= Y= R= Scale: X= Y= Z='

Args:
    trans (Transform): 

Returns:
    str:

#### conv_vector2d_to_string

X.conv_vector2d_to_string(vec) -> str
Converts a vector2d value to a string, in the form 'X= Y='

Args:
    vec (Vector2D): 

Returns:
    str:

#### conv_vector3f_to_string

X.conv_vector3f_to_string(vec) -> str
Converts a float vector value to a string, in the form 'X= Y= Z='

Args:
    vec (Vector3f): 

Returns:
    str:

#### conv_vector_to_string

X.conv_vector_to_string(vec) -> str
Converts a vector value to a string, in the form 'X= Y= Z='

Args:
    vec (Vector): 

Returns:
    str:

#### cull_array

X.cull_array(source_string) -> (int32, array=Array[str])
Takes an array of strings and removes any zero length entries.

Args:
    source_string (str): 

Returns:
    Array[str]: The number of elements left in InArray

    array (Array[str]): The array to cull

#### ends_with

X.ends_with(source_string, suffix, search_case=SearchCase.IGNORE_CASE) -> bool
Test whether this string ends with given string.

Args:
    source_string (str): 
    suffix (str): 
    search_case (SearchCase): Indicates whether the search is case sensitive or not ( defaults to ESearchCase::IgnoreCase )

Returns:
    bool: true if this string ends with specified text, false otherwise

#### equal_equal_str_str

X.equal_equal_str_str(a, b) -> bool
Test if the input strings are equal (A == B)

Args:
    a (str): The string to compare against
    b (str): The string to compare

Returns:
    bool: True if the strings are equal, false otherwise

#### equal_equal_stri_stri

X.equal_equal_stri_stri(a, b) -> bool
Test if the input strings are equal (A == B), ignoring case

Args:
    a (str): The string to compare against
    b (str): The string to compare

Returns:
    bool: True if the strings are equal, false otherwise

#### find_substring

X.find_substring(search_in, substring, use_case=False, search_from_end=False, start_position=-1) -> int32
Finds the starting index of a substring in the a specified string

Args:
    search_in (str): The string to search within
    substring (str): The string to look for in the SearchIn string
    use_case (bool): Whether or not to be case-sensitive
    search_from_end (bool): Whether or not to start the search from the end of the string instead of the beginning
    start_position (int32): The position to start the search from

Returns:
    int32: The index (starting from 0 if bSearchFromEnd is false) of the first occurence of the substring

#### get_character_array_from_string

X.get_character_array_from_string(source_string) -> Array[str]
Returns an array that contains one entry for each character in SourceString

Args:
    source_string (str): The string to break apart into characters

Returns:
    Array[str]: An array containing one entry for each character in SourceString

#### get_character_as_number

X.get_character_as_number(source_string, index=0) -> int32
Gets a single character from the string (as an integer)

Args:
    source_string (str): The string to convert
    index (int32): Location of the character whose value is required

Returns:
    int32: The integer value of the character or 0 if index is out of range

#### get_substring

X.get_substring(source_string, start_index=0, length=1) -> str
Returns a substring from the string starting at the specified position

Args:
    source_string (str): The string to get the substring from
    start_index (int32): The location in SourceString to use as the start of the substring
    length (int32): The length of the requested substring

Returns:
    str: The requested substring

#### is_empty

X.is_empty(string) -> bool
Returns true if the string is empty

Args:
    string (str): The string to check

Returns:
    bool: Whether or not the string is empty

#### is_numeric

X.is_numeric(source_string) -> bool
* Checks if a string contains only numeric characters
*

Args:
    source_string (str): The string to check *

Returns:
    bool: true if the string only contains numeric characters

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### join_string_array

X.join_string_array(source_array, separator=" ") -> str
Concatenates an array of strings into a single string.

Args:
    source_array (Array[str]): The array of strings to concatenate.
    separator (str): The string used to separate each element.

Returns:
    str: The final, joined, separated string.

#### left

X.left(source_string, count) -> str
Returns the left most given number of characters

Args:
    source_string (str): 
    count (int32): 

Returns:
    str:

#### left_chop

X.left_chop(source_string, count) -> str
Returns the left most characters from the string chopping the given number of characters from the end

Args:
    source_string (str): 
    count (int32): 

Returns:
    str:

#### left_pad

X.left_pad(source_string, ch_count) -> str
* Pad the left of this string for a specified number of characters
*

Args:
    source_string (str): The string to pad *
    ch_count (int32): Amount of padding required *

Returns:
    str: The padded string

#### len

X.len(s) -> int32
Returns the number of characters in the string

Args:
    s (str): 

Returns:
    int32: The number of chars in the string

#### matches_wildcard

X.matches_wildcard(source_string, wildcard, search_case=SearchCase.IGNORE_CASE) -> bool
Searches this string for a given wild card
warning: This is a simple, SLOW routine. Use with caution

Args:
    source_string (str): 
    wildcard (str): *?-type wildcard
    search_case (SearchCase): Indicates whether the search is case sensitive or not ( defaults to ESearchCase::IgnoreCase )

Returns:
    bool: true if this string matches the *?-type wildcard given.

#### mid

X.mid(source_string, start, count) -> str
Returns the substring from Start position for Count characters.

Args:
    source_string (str): 
    start (int32): 
    count (int32): 

Returns:
    str:

#### not_equal_str_str

X.not_equal_str_str(a, b) -> bool
Test if the input string are not equal (A != B)

Args:
    a (str): The string to compare against
    b (str): The string to compare

Returns:
    bool: Returns true if the input strings are not equal, false if they are equal

#### not_equal_stri_stri

X.not_equal_stri_stri(a, b) -> bool
Test if the input string are not equal (A != B), ignoring case differences

Args:
    a (str): The string to compare against
    b (str): The string to compare

Returns:
    bool: Returns true if the input strings are not equal, false if they are equal

#### parse_into_array

X.parse_into_array(source_string, delimiter=" ", cull_empty_strings=True) -> Array[str]
Gets an array of strings from a source string divided up by a separator and empty strings can optionally be culled.

Args:
    source_string (str): The string to chop up
    delimiter (str): The string to delimit on
    cull_empty_strings (bool): = true - Cull (true) empty strings or add them to the array (false)

Returns:
    Array[str]: The array of string that have been separated

#### replace

X.replace(source_string, from_, to, search_case=SearchCase.IGNORE_CASE) -> str
Replace all occurrences of a substring in this string

Args:
    source_string (str): 
    from_ (str): substring to replace
    to (str): substring to replace From with
    search_case (SearchCase): Indicates whether the search is case sensitive or not ( defaults to ESearchCase::IgnoreCase )

Returns:
    str: a copy of this string with the replacement made

#### replace_inline

X.replace_inline(source_string, search_text, replacement_text, search_case=SearchCase.IGNORE_CASE) -> (int32, source_string=str)
Replace all occurrences of SearchText with ReplacementText in this string.

Args:
    source_string (str): 
    search_text (str): the text that should be removed from this string
    replacement_text (str): the text to insert in its place
    search_case (SearchCase): Indicates whether the search is case sensitive or not ( defaults to ESearchCase::IgnoreCase )

Returns:
    str: the number of occurrences of SearchText that were replaced.

    source_string (str):

#### reverse

X.reverse(source_string) -> str
Returns a copy of this string, with the characters in reverse order

Args:
    source_string (str): 

Returns:
    str:

#### right

X.right(source_string, count) -> str
Returns the string to the right of the specified location, counting back from the right (end of the word).

Args:
    source_string (str): 
    count (int32): 

Returns:
    str:

#### right_chop

X.right_chop(source_string, count) -> str
Returns the string to the right of the specified location, counting forward from the left (from the beginning of the word).

Args:
    source_string (str): 
    count (int32): 

Returns:
    str:

#### right_pad

X.right_pad(source_string, ch_count) -> str
* Pad the right of this string for a specified number of characters
*

Args:
    source_string (str): The string to pad *
    ch_count (int32): Amount of padding required *

Returns:
    str: The padded string

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### split

X.split(source_string, str, search_case=SearchCase.IGNORE_CASE, search_dir=SearchDir.FROM_START) -> (left_s=str, right_s=str) or None
Splits this string at given string position case sensitive.

Args:
    source_string (str): 
    str (str): The string to search and split at
    search_case (SearchCase): Indicates whether the search is case sensitive or not ( defaults to ESearchCase::IgnoreCase )
    search_dir (SearchDir): Indicates whether the search starts at the begining or at the end ( defaults to ESearchDir::FromStart )

Returns:
    tuple or None: true if string is split, otherwise false

    left_s (str): out the string to the left of InStr, not updated if return is false

    right_s (str): out the string to the right of InStr, not updated if return is false

#### starts_with

X.starts_with(source_string, prefix, search_case=SearchCase.IGNORE_CASE) -> bool
Test whether this string starts with given string.

Args:
    source_string (str): 
    prefix (str): 
    search_case (SearchCase): Indicates whether the search is case sensitive or not ( defaults to ESearchCase::IgnoreCase )

Returns:
    bool: true if this string begins with specified text, false otherwise

#### time_seconds_to_string

X.time_seconds_to_string(seconds) -> str
Convert a number of seconds into minutes:seconds.milliseconds format string (including leading zeroes)

Args:
    seconds (float): 

Returns:
    str: A new string built from the seconds parameter

#### to_lower

X.to_lower(source_string) -> str
Returns a string converted to Lower case

Args:
    source_string (str): The string to convert

Returns:
    str: The string in lower case

#### to_upper

X.to_upper(source_string) -> str
Returns a string converted to Upper case

Args:
    source_string (str): The string to convert

Returns:
    str: The string in upper case

#### trim

X.trim(source_string) -> str
Removes whitespace characters from the front of this string.

Args:
    source_string (str): 

Returns:
    str:

#### trim_trailing

X.trim_trailing(source_string) -> str
Removes trailing whitespace characters

Args:
    source_string (str): 

Returns:
    str:


---

## StringTableLibrary

Kismet String Table Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetStringTableLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_keys_from_string_table

X.get_keys_from_string_table(table_id) -> Array[str]
Returns an array of all keys within the given string table

Args:
    table_id (Name): 

Returns:
    Array[str]:

#### get_meta_data_ids_from_string_table_entry

X.get_meta_data_ids_from_string_table_entry(table_id, key) -> Array[Name]
Returns an array of all meta-data IDs within the given string table entry

Args:
    table_id (Name): 
    key (str): 

Returns:
    Array[Name]:

#### get_registered_string_tables

X.get_registered_string_tables() -> Array[Name]
Returns an array of all registered string table IDs

Returns:
    Array[Name]:

#### get_table_entry_meta_data

X.get_table_entry_meta_data(table_id, key, meta_data_id) -> str
Returns the specified meta-data of the given string table entry (or an empty string).

Args:
    table_id (Name): 
    key (str): 
    meta_data_id (Name): 

Returns:
    str:

#### get_table_entry_source_string

X.get_table_entry_source_string(table_id, key) -> str
Returns the source string of the given string table entry (or an empty string).

Args:
    table_id (Name): 
    key (str): 

Returns:
    str:

#### get_table_namespace

X.get_table_namespace(table_id) -> str
Returns the namespace of the given string table.

Args:
    table_id (Name): 

Returns:
    str:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_registered_table_entry

X.is_registered_table_entry(table_id, key) -> bool
Returns true if the given table ID corresponds to a registered string table, and that table has.

Args:
    table_id (Name): 
    key (str): 

Returns:
    bool:

#### is_registered_table_id

X.is_registered_table_id(table_id) -> bool
Returns true if the given table ID corresponds to a registered string table.

Args:
    table_id (Name): 

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## StructUtilsFunctionLibrary

Struct Utils Function Library

**C++ Source:**

- **Plugin**: StructUtils
- **Module**: StructUtilsEngine
- **File**: StructUtilsFunctionLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### equal_equal_instanced_struct

X.equal_equal_instanced_struct(a, b) -> bool
Checks whether two InstancedStructs (and the values contained within) are equal.

Args:
    a (InstancedStruct): 
    b (InstancedStruct): 

Returns:
    bool:

#### is_instanced_struct_valid

X.is_instanced_struct_valid(instanced_struct) -> StructUtilsResult
Checks whether an InstancedStruct contains value.

Args:
    instanced_struct (InstancedStruct): 

Returns:
    StructUtilsResult:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_valid_instanced_struct

X.is_valid_instanced_struct(instanced_struct) -> bool
Checks whether the InstancedStruct contains value.

Args:
    instanced_struct (InstancedStruct): 

Returns:
    bool:

#### not_equal_instanced_struct

X.not_equal_instanced_struct(a, b) -> bool
Checks whether two InstancedStructs are not equal.

Args:
    a (InstancedStruct): 
    b (InstancedStruct): 

Returns:
    bool:

#### reset

X.reset(instanced_struct, struct_type=None) -> InstancedStruct
Resets an InstancedStruct.

Args:
    instanced_struct (InstancedStruct): 
    struct_type (ScriptStruct): 

Returns:
    InstancedStruct: 

    instanced_struct (InstancedStruct):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## SystemLibrary

Kismet System Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetSystemLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_float_history_sample

X.add_float_history_sample(value, float_history) -> DebugFloatHistory
Add Float History Sample

Args:
    value (float): 
    float_history (DebugFloatHistory): 

Returns:
    DebugFloatHistory:

#### begin_transaction

X.begin_transaction(context, description, primary_object) -> int32
Begin a new undo transaction. An undo transaction is defined as all actions which take place when the user selects "undo" a single time.
note: If there is already an active transaction in progress, then this increments that transaction's action counter instead of beginning a new transaction.
note: You must call TransactObject before modifying each object that should be included in this undo transaction.
note: Only available in the editor.

Args:
    context (str): The context for the undo session. Typically the tool/editor that caused the undo operation.
    description (Text): The description for the undo session. This is the text that will appear in the "Edit" menu next to the Undo item.
    primary_object (Object): The primary object that the undo session operators on (can be null, and mostly is).

Returns:
    int32: The number of active actions when BeginTransaction was called (values greater than 0 indicate that there was already an existing undo transaction in progress), or -1 on failure.

#### box_overlap_actors

X.box_overlap_actors(world_context_object, box_pos, box_extent, object_types, actor_class_filter, actors_to_ignore) -> Array[Actor] or None
Returns an array of actors that overlap the given axis-aligned box.

Args:
    world_context_object (Object): 
    box_pos (Vector): Center of box.
    box_extent (Vector): Extents of box.
    object_types (Array[ObjectTypeQuery]): 
    actor_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[Actor] or None: true if there was an overlap that passed the filters, false otherwise.

    out_actors (Array[Actor]): Returned array of actors. Unsorted.

#### box_overlap_actors_new

deprecated: 'box_overlap_actors_new' was renamed to 'box_overlap_actors'.

#### box_overlap_components

X.box_overlap_components(world_context_object, box_pos, extent, object_types, component_class_filter, actors_to_ignore) -> Array[PrimitiveComponent] or None
Returns an array of components that overlap the given axis-aligned box.

Args:
    world_context_object (Object): 
    box_pos (Vector): Center of box.
    extent (Vector): 
    object_types (Array[ObjectTypeQuery]): 
    component_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[PrimitiveComponent] or None: true if there was an overlap that passed the filters, false otherwise.

    out_components (Array[PrimitiveComponent]):

#### box_overlap_components_new

deprecated: 'box_overlap_components_new' was renamed to 'box_overlap_components'.

#### box_trace_multi

X.box_trace_multi(world_context_object, start, end, half_size, orientation, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweeps a box along the given line and returns all hits encountered.
This trace finds the objects that RESPONDS to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    half_size (Vector): Distance from the center of box along each axis
    orientation (Rotator): Orientation of the box
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish. The blocking hit will be the last hit, if there was one.

#### box_trace_multi_by_profile

X.box_trace_multi_by_profile(world_context_object, start, end, half_size, orientation, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweep a box against the world and return all initial overlaps using a specific profile, then overlapping hits and then first blocking hit
Results are sorted, so a blocking hit (if found) will be the last element of the array
Only the single closest blocking result will be generated, no tests will be done after that

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    half_size (Vector): Distance from the center of box along each axis
    orientation (Rotator): Orientation of the box
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish. The blocking hit will be the last hit, if there was one.

#### box_trace_multi_for_objects

X.box_trace_multi_for_objects(world_context_object, start, end, half_size, orientation, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweeps a box along the given line and returns all hits encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    half_size (Vector): Radius of the sphere to sweep
    orientation (Rotator): 
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### box_trace_single

X.box_trace_single(world_context_object, start, end, half_size, orientation, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweeps a box along the given line and returns the first blocking hit encountered.
This trace finds the objects that RESPONDS to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    half_size (Vector): Distance from the center of box along each axis
    orientation (Rotator): Orientation of the box
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### box_trace_single_by_profile

X.box_trace_single_by_profile(world_context_object, start, end, half_size, orientation, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweep a box against the world and return the first blocking hit using a specific profile

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    half_size (Vector): Distance from the center of box along each axis
    orientation (Rotator): Orientation of the box
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### box_trace_single_for_objects

X.box_trace_single_for_objects(world_context_object, start, end, half_size, orientation, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweeps a box along the given line and returns the first hit encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    half_size (Vector): Radius of the sphere to sweep
    orientation (Rotator): 
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### can_launch_url

X.can_launch_url(url) -> bool
Can Launch URL

Args:
    url (str): 

Returns:
    bool:

#### cancel_transaction

X.cancel_transaction(index) -> None
Cancel the current transaction, and no longer capture actions to be placed in the undo buffer.
note: Only available in the editor.

Args:
    index (int32): The action counter to cancel transactions from (as returned by a call to BeginTransaction).

#### capsule_overlap_actors

X.capsule_overlap_actors(world_context_object, capsule_pos, radius, half_height, object_types, actor_class_filter, actors_to_ignore) -> Array[Actor] or None
Returns an array of actors that overlap the given capsule.

Args:
    world_context_object (Object): 
    capsule_pos (Vector): Center of the capsule.
    radius (float): Radius of capsule hemispheres and radius of center cylinder portion.
    half_height (float): Half-height of the capsule (from center of capsule to tip of hemisphere.
    object_types (Array[ObjectTypeQuery]): 
    actor_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[Actor] or None: true if there was an overlap that passed the filters, false otherwise.

    out_actors (Array[Actor]): Returned array of actors. Unsorted.

#### capsule_overlap_actors_new

deprecated: 'capsule_overlap_actors_new' was renamed to 'capsule_overlap_actors'.

#### capsule_overlap_components

X.capsule_overlap_components(world_context_object, capsule_pos, radius, half_height, object_types, component_class_filter, actors_to_ignore) -> Array[PrimitiveComponent] or None
Returns an array of components that overlap the given capsule.

Args:
    world_context_object (Object): 
    capsule_pos (Vector): Center of the capsule.
    radius (float): Radius of capsule hemispheres and radius of center cylinder portion.
    half_height (float): Half-height of the capsule (from center of capsule to tip of hemisphere.
    object_types (Array[ObjectTypeQuery]): 
    component_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[PrimitiveComponent] or None: true if there was an overlap that passed the filters, false otherwise.

    out_components (Array[PrimitiveComponent]):

#### capsule_overlap_components_new

deprecated: 'capsule_overlap_components_new' was renamed to 'capsule_overlap_components'.

#### capsule_trace_multi

X.capsule_trace_multi(world_context_object, start, end, radius, half_height, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweeps a capsule along the given line and returns all hits encountered up to and including the first blocking hit.
This trace finds the objects that RESPOND to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the capsule to sweep
    half_height (float): Distance from center of capsule to tip of hemisphere endcap.
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### capsule_trace_multi_by_profile

X.capsule_trace_multi_by_profile(world_context_object, start, end, radius, half_height, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweep a capsule against the world and return all initial overlaps using a specific profile, then overlapping hits and then first blocking hit
Results are sorted, so a blocking hit (if found) will be the last element of the array
Only the single closest blocking result will be generated, no tests will be done after that

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the capsule to sweep
    half_height (float): Distance from center of capsule to tip of hemisphere endcap.
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### capsule_trace_multi_for_objects

X.capsule_trace_multi_for_objects(world_context_object, start, end, radius, half_height, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweeps a capsule along the given line and returns all hits encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the capsule to sweep
    half_height (float): Distance from center of capsule to tip of hemisphere endcap.
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### capsule_trace_multi_new

deprecated: 'capsule_trace_multi_new' was renamed to 'capsule_trace_multi'.

#### capsule_trace_single

X.capsule_trace_single(world_context_object, start, end, radius, half_height, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweeps a capsule along the given line and returns the first blocking hit encountered.
This trace finds the objects that RESPOND to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the capsule to sweep
    half_height (float): Distance from center of capsule to tip of hemisphere endcap.
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### capsule_trace_single_by_profile

X.capsule_trace_single_by_profile(world_context_object, start, end, radius, half_height, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweep a capsule against the world and return the first blocking hit using a specific profile

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the capsule to sweep
    half_height (float): Distance from center of capsule to tip of hemisphere endcap.
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### capsule_trace_single_for_objects

X.capsule_trace_single_for_objects(world_context_object, start, end, radius, half_height, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweeps a capsule along the given line and returns the first hit encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the capsule to sweep
    half_height (float): Distance from center of capsule to tip of hemisphere endcap.
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### capsule_trace_single_new

deprecated: 'capsule_trace_single_new' was renamed to 'capsule_trace_single'.

#### clear_and_invalidate_timer_handle

X.clear_and_invalidate_timer_handle(world_context_object, handle) -> TimerHandle
Clears a set timer.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to clear.

Returns:
    TimerHandle: 

    handle (TimerHandle): The handle of the timer to clear.

#### clear_timer

X.clear_timer(object, function_name) -> None
Clears a set timer.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

#### clear_timer_delegate

X.clear_timer_delegate(delegate) -> None
Clears a set timer.
deprecated: Use Clear Timer by Handle

Args:
    delegate (TimerDynamicDelegate):

#### clear_timer_handle

X.clear_timer_handle(world_context_object, handle) -> None
Clears a set timer.
deprecated: Use Clear and Invalidate Timer by Handle. Note: you no longer need to reset your handle yourself after switching to the new function.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to clear.

#### collect_garbage

X.collect_garbage() -> None
Deletes all unreferenced objects, keeping only referenced objects (this command will be queued and happen at the end of the frame)
Note: This can be a slow operation, and should only be performed where a hitch would be acceptable

#### component_overlap_actors

X.component_overlap_actors(component, component_transform, object_types, actor_class_filter, actors_to_ignore) -> Array[Actor] or None
Returns an array of actors that overlap the given component.

Args:
    component (PrimitiveComponent): Component to test with.
    component_transform (Transform): Defines where to place the component for overlap testing.
    object_types (Array[ObjectTypeQuery]): 
    actor_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[Actor] or None: true if there was an overlap that passed the filters, false otherwise.

    out_actors (Array[Actor]): Returned array of actors. Unsorted.

#### component_overlap_actors_new

deprecated: 'component_overlap_actors_new' was renamed to 'component_overlap_actors'.

#### component_overlap_components

X.component_overlap_components(component, component_transform, object_types, component_class_filter, actors_to_ignore) -> Array[PrimitiveComponent] or None
Returns an array of components that overlap the given component.

Args:
    component (PrimitiveComponent): Component to test with.
    component_transform (Transform): Defines where to place the component for overlap testing.
    object_types (Array[ObjectTypeQuery]): 
    component_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[PrimitiveComponent] or None: true if there was an overlap that passed the filters, false otherwise.

    out_components (Array[PrimitiveComponent]):

#### component_overlap_components_new

deprecated: 'component_overlap_components_new' was renamed to 'component_overlap_components'.

#### control_screensaver

X.control_screensaver(allow_screen_saver) -> None
Allows or inhibits screensaver

Args:
    allow_screen_saver (bool): If false, don't allow screensaver if possible, otherwise allow default behavior

#### conv_component_reference_to_soft_component_reference

X.conv_component_reference_to_soft_component_reference(component_reference) -> SoftComponentReference
Conv Component Reference to Soft Component Reference

Args:
    component_reference (ComponentReference): 

Returns:
    SoftComponentReference:

#### conv_interface_to_object

X.conv_interface_to_object(interface) -> Object
Converts an interfance into an object

Args:
    interface (Interface): 

Returns:
    Object:

#### conv_object_to_class

X.conv_object_to_class(object, class_) -> type(Class)
Casts from an object to a class, this will only work if the object is already a class

Args:
    object (Object): 
    class_ (type(Class)): 

Returns:
    type(Class):

#### conv_primary_asset_id_to_string

X.conv_primary_asset_id_to_string(primary_asset_id) -> str
Converts a Primary Asset Id to a string. The other direction is not provided because it cannot be validated

Args:
    primary_asset_id (PrimaryAssetId): 

Returns:
    str:

#### conv_primary_asset_type_to_string

X.conv_primary_asset_type_to_string(primary_asset_type) -> str
Converts a Primary Asset Type to a string. The other direction is not provided because it cannot be validated

Args:
    primary_asset_type (PrimaryAssetType): 

Returns:
    str:

#### conv_soft_class_path_to_soft_class_ref

X.conv_soft_class_path_to_soft_class_ref(soft_class_path) -> Class
Converts a Soft Class Path into a base Soft Class Reference, this is not guaranteed to be resolvable

Args:
    soft_class_path (SoftClassPath): 

Returns:
    Class:

#### conv_soft_class_reference_to_string

X.conv_soft_class_reference_to_string(soft_class_reference) -> str
Converts a Soft Class Reference to a path string

Args:
    soft_class_reference (Class): 

Returns:
    str:

#### conv_soft_obj_path_to_soft_obj_ref

X.conv_soft_obj_path_to_soft_obj_ref(soft_object_path) -> Object
Converts a Soft Object Path into a base Soft Object Reference, this is not guaranteed to be resolvable

Args:
    soft_object_path (SoftObjectPath): 

Returns:
    Object:

#### conv_soft_obj_ref_to_soft_class_path

X.conv_soft_obj_ref_to_soft_class_path(soft_class_reference) -> SoftClassPath
Converts a Soft Class Reference into a Soft Class Path (which can be used like a Soft Object Path)

Args:
    soft_class_reference (Class): 

Returns:
    SoftClassPath:

#### conv_soft_obj_ref_to_soft_obj_path

X.conv_soft_obj_ref_to_soft_obj_path(soft_object_reference) -> SoftObjectPath
Converts a Soft Object Reference into a Soft Object Path

Args:
    soft_object_reference (Object): 

Returns:
    SoftObjectPath:

#### conv_soft_object_reference_to_string

X.conv_soft_object_reference_to_string(soft_object_reference) -> str
Converts a Soft Object Reference to a path string

Args:
    soft_object_reference (Object): 

Returns:
    str:

#### convert_to_absolute_path

X.convert_to_absolute_path(filename) -> str
Converts passed in filename to use a absolute path

Args:
    filename (str): 

Returns:
    str:

#### convert_to_relative_path

X.convert_to_relative_path(filename) -> str
Converts passed in filename to use a relative path

Args:
    filename (str): 

Returns:
    str:

#### create_copy_for_undo_buffer

X.create_copy_for_undo_buffer(object_to_modify) -> None
Mark as modified.

Args:
    object_to_modify (Object):

#### delay

X.delay(world_context_object, duration=0.200000, latent_info) -> None
Perform a latent action with a delay (specified in seconds).  Calling again while it is counting down will be ignored.

Args:
    world_context_object (Object): 
    duration (float): length of delay (in seconds).
    latent_info (LatentActionInfo): The latent action.

#### delay_until_next_tick

X.delay_until_next_tick(world_context_object, latent_info) -> None
Perform a latent action with a delay of one tick.  Calling again while it is counting down will be ignored.

Args:
    world_context_object (Object): 
    latent_info (LatentActionInfo): The latent action.

#### does_implement_interface

X.does_implement_interface(test_object, interface) -> bool
Checks if this object implements a specific interface, works for both native and blueprint interfacse

Args:
    test_object (Object): 
    interface (type(Class)): 

Returns:
    bool:

#### draw_debug_arrow

X.draw_debug_arrow(world_context_object, line_start, line_end, arrow_size, line_color, duration=0.000000, thickness=0.000000) -> None
Draw directional arrow, pointing from LineStart to LineEnd.

Args:
    world_context_object (Object): 
    line_start (Vector): 
    line_end (Vector): 
    arrow_size (float): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_box

X.draw_debug_box(world_context_object, center, extent, line_color, rotation=[0.000000, 0.000000, 0.000000], duration=0.000000, thickness=0.000000) -> None
Draw a debug box

Args:
    world_context_object (Object): 
    center (Vector): 
    extent (Vector): 
    line_color (LinearColor): 
    rotation (Rotator): 
    duration (float): 
    thickness (float):

#### draw_debug_camera

X.draw_debug_camera(camera_actor, camera_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000) -> None
Draw a debug camera shape.

Args:
    camera_actor (CameraActor): 
    camera_color (LinearColor): 
    duration (float):

#### draw_debug_capsule

X.draw_debug_capsule(world_context_object, center, half_height, radius, rotation, line_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, thickness=0.000000) -> None
Draw a debug capsule

Args:
    world_context_object (Object): 
    center (Vector): 
    half_height (float): 
    radius (float): 
    rotation (Rotator): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_circle

X.draw_debug_circle(world_context_object, center, radius, num_segments=12, line_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, thickness=0.000000, y_axis=[0.000000, 1.000000, 0.000000], z_axis=[0.000000, 0.000000, 1.000000], draw_axis=False) -> None
Draw a debug circle!

Args:
    world_context_object (Object): 
    center (Vector): 
    radius (float): 
    num_segments (int32): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float): 
    y_axis (Vector): 
    z_axis (Vector): 
    draw_axis (bool):

#### draw_debug_cone

X.draw_debug_cone(world_context_object, origin, direction, length, angle_width, angle_height, num_sides, line_color, duration=0.000000, thickness=0.000000) -> None
Draw a debug cone
deprecated: DrawDebugCone has been changed to use degrees for angles instead of radians. Place a new DrawDebugCone node and pass your angles as degrees.

Args:
    world_context_object (Object): 
    origin (Vector): 
    direction (Vector): 
    length (float): 
    angle_width (float): 
    angle_height (float): 
    num_sides (int32): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_cone_in_degrees

X.draw_debug_cone_in_degrees(world_context_object, origin, direction, length=100.000000, angle_width=45.000000, angle_height=45.000000, num_sides=12, line_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, thickness=0.000000) -> None
Draw a debug cone
Angles are specified in degrees

Args:
    world_context_object (Object): 
    origin (Vector): 
    direction (Vector): 
    length (float): 
    angle_width (float): 
    angle_height (float): 
    num_sides (int32): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_coordinate_system

X.draw_debug_coordinate_system(world_context_object, axis_loc, axis_rot, scale=1.000000, duration=0.000000, thickness=0.000000) -> None
Draw a debug coordinate system.

Args:
    world_context_object (Object): 
    axis_loc (Vector): 
    axis_rot (Rotator): 
    scale (float): 
    duration (float): 
    thickness (float):

#### draw_debug_cylinder

X.draw_debug_cylinder(world_context_object, start, end, radius=100.000000, segments=12, line_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, thickness=0.000000) -> None
Draw a debug cylinder

Args:
    world_context_object (Object): 
    start (Vector): 
    end (Vector): 
    radius (float): 
    segments (int32): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_float_history_location

X.draw_debug_float_history_location(world_context_object, float_history, draw_location, draw_size, draw_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000) -> None
Draws a 2D Histogram of size 'DrawSize' based FDebugFloatHistory struct, using DrawLocation for the location in the world, rotation will face camera of first player.

Args:
    world_context_object (Object): 
    float_history (DebugFloatHistory): 
    draw_location (Vector): 
    draw_size (Vector2D): 
    draw_color (LinearColor): 
    duration (float):

#### draw_debug_float_history_transform

X.draw_debug_float_history_transform(world_context_object, float_history, draw_transform, draw_size, draw_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000) -> None
Draws a 2D Histogram of size 'DrawSize' based FDebugFloatHistory struct, using DrawTransform for the position in the world.

Args:
    world_context_object (Object): 
    float_history (DebugFloatHistory): 
    draw_transform (Transform): 
    draw_size (Vector2D): 
    draw_color (LinearColor): 
    duration (float):

#### draw_debug_frustum

X.draw_debug_frustum(world_context_object, frustum_transform, frustum_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, thickness=0.000000) -> None
Draws a debug frustum.

Args:
    world_context_object (Object): 
    frustum_transform (Transform): 
    frustum_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_line

X.draw_debug_line(world_context_object, line_start, line_end, line_color, duration=0.000000, thickness=0.000000) -> None
Draw a debug line

Args:
    world_context_object (Object): 
    line_start (Vector): 
    line_end (Vector): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_plane

X.draw_debug_plane(world_context_object, plane_coordinates, location, size, plane_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000) -> None
Draws a debug plane.

Args:
    world_context_object (Object): 
    plane_coordinates (Plane): 
    location (Vector): 
    size (float): 
    plane_color (LinearColor): 
    duration (float):

#### draw_debug_point

X.draw_debug_point(world_context_object, position, size, point_color, duration=0.000000) -> None
Draw a debug point

Args:
    world_context_object (Object): 
    position (Vector): 
    size (float): 
    point_color (LinearColor): 
    duration (float):

#### draw_debug_sphere

X.draw_debug_sphere(world_context_object, center, radius=100.000000, segments=12, line_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, thickness=0.000000) -> None
Draw a debug sphere

Args:
    world_context_object (Object): 
    center (Vector): 
    radius (float): 
    segments (int32): 
    line_color (LinearColor): 
    duration (float): 
    thickness (float):

#### draw_debug_string

X.draw_debug_string(world_context_object, text_location, text, test_base_actor=None, text_color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000) -> None
Draw a debug string at a 3d world location.

Args:
    world_context_object (Object): 
    text_location (Vector): 
    text (str): 
    test_base_actor (Actor): 
    text_color (LinearColor): 
    duration (float):

#### end_transaction

X.end_transaction() -> int32
Attempt to end the current undo transaction. Only successful if the transaction's action counter is 1.
note: Only available in the editor.

Returns:
    int32: The number of active actions when EndTransaction was called (a value of 1 indicates that the transaction was successfully closed), or -1 on failure.

#### equal_equal_primary_asset_id

X.equal_equal_primary_asset_id(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (PrimaryAssetId): 
    b (PrimaryAssetId): 

Returns:
    bool:

#### equal_equal_primary_asset_type

X.equal_equal_primary_asset_type(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (PrimaryAssetType): 
    b (PrimaryAssetType): 

Returns:
    bool:

#### equal_equal_soft_class_reference

X.equal_equal_soft_class_reference(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (Class): 
    b (Class): 

Returns:
    bool:

#### equal_equal_soft_object_reference

X.equal_equal_soft_object_reference(a, b) -> bool
Returns true if the values are equal (A == B)

Args:
    a (Object): 
    b (Object): 

Returns:
    bool:

#### execute_console_command

X.execute_console_command(world_context_object, command, specific_player=None) -> None
Executes a console command, optionally on a specific controller

Args:
    world_context_object (Object): 
    command (str): Command to send to the console
    specific_player (PlayerController): If specified, the console command will be routed through the specified player

#### experimental_close_ad_banner

deprecated: 'experimental_close_ad_banner' was renamed to 'force_close_ad_banner'.

#### experimental_hide_ad_banner

deprecated: 'experimental_hide_ad_banner' was renamed to 'hide_ad_banner'.

#### experimental_show_ad_banner

deprecated: 'experimental_show_ad_banner' was renamed to 'show_ad_banner'.

#### experimental_show_game_center_leaderboard

deprecated: 'experimental_show_game_center_leaderboard' was renamed to 'show_platform_specific_leaderboard_screen'.

#### flush_debug_strings

X.flush_debug_strings(world_context_object) -> None
Removes all debug strings.

Args:
    world_context_object (Object):

#### flush_persistent_debug_lines

X.flush_persistent_debug_lines(world_context_object) -> None
Flush all persistent debug lines and shapes.

Args:
    world_context_object (Object):

#### force_close_ad_banner

X.force_close_ad_banner() -> None
Forces closed any displayed ad. Can lead to loss of revenue
(iOS and Android only)

#### get_actor_bounds

X.get_actor_bounds(actor) -> (origin=Vector, box_extent=Vector)
Get Actor Bounds
deprecated: Function 'GetActorBounds' is deprecated.

Args:
    actor (Actor): 

Returns:
    tuple: 

    origin (Vector): 

    box_extent (Vector):

#### get_actor_list_from_component_list

X.get_actor_list_from_component_list(component_list, actor_class_filter) -> Array[Actor]
Returns an array of unique actors represented by the given list of components.

Args:
    component_list (Array[PrimitiveComponent]): List of components.
    actor_class_filter (type(Class)): 

Returns:
    Array[Actor]: 

    out_actor_list (Array[Actor]): Start of line segment.

#### get_ad_id_count

X.get_ad_id_count() -> int32
Retrieves the total number of Ad IDs that can be selected between

Returns:
    int32:

#### get_build_configuration

X.get_build_configuration() -> str
Build configuration, for displaying to end users in diagnostics.

Returns:
    str:

#### get_build_version

X.get_build_version() -> str
Build version, for displaying to end users in diagnostics.

Returns:
    str:

#### get_class_display_name

X.get_class_display_name(class_) -> str
Returns the display name of a class

Args:
    class_ (type(Class)): 

Returns:
    str:

#### get_class_from_primary_asset_id

X.get_class_from_primary_asset_id(primary_asset_id) -> type(Class)
Returns the Blueprint Class associated with a Primary Asset Id, this will only return a valid object if it is in memory, it will not load it

Args:
    primary_asset_id (PrimaryAssetId): 

Returns:
    type(Class):

#### get_class_top_level_asset_path

X.get_class_top_level_asset_path(class_) -> TopLevelAssetPath
Returns the full path to the specified class as a Top Level Asset Path used by asset utilities

Args:
    class_ (type(Class)): 

Returns:
    TopLevelAssetPath:

#### get_command_line

X.get_command_line() -> str
Returns the command line that the process was launched with.

Returns:
    str:

#### get_component_bounds

X.get_component_bounds(component) -> (origin=Vector, box_extent=Vector, sphere_radius=float)
Get bounds

Args:
    component (SceneComponent): 

Returns:
    tuple: 

    origin (Vector): 

    box_extent (Vector): 

    sphere_radius (float):

#### get_console_variable_bool_value

X.get_console_variable_bool_value(variable_name) -> bool
Evaluates, if it exists, whether the specified integer console variable has a non-zero value (true) or not (false).

Args:
    variable_name (str): Name of the console variable to find.

Returns:
    bool: True if found and has a non-zero value, false otherwise.

#### get_console_variable_float_value

X.get_console_variable_float_value(variable_name) -> float
Attempts to retrieve the value of the specified float console variable, if it exists.

Args:
    variable_name (str): Name of the console variable to find.

Returns:
    float: The value if found, 0 otherwise.

#### get_console_variable_int_value

X.get_console_variable_int_value(variable_name) -> int32
Attempts to retrieve the value of the specified integer console variable, if it exists.

Args:
    variable_name (str): Name of the console variable to find.

Returns:
    int32: The value if found, 0 otherwise.

#### get_console_variable_string_value

X.get_console_variable_string_value(variable_name) -> str
Attempts to retrieve the value of the specified string console variable, if it exists.

Args:
    variable_name (str): Name of the console variable to find.

Returns:
    str: The value if found, empty string otherwise.

#### get_convenient_windowed_resolutions

X.get_convenient_windowed_resolutions() -> Array[IntPoint] or None
Gets the list of windowed resolutions which are convenient for the current primary display size.

Returns:
    Array[IntPoint] or None: true if successfully queried the device for available resolutions.

    resolutions (Array[IntPoint]):

#### get_current_bundle_state

X.get_current_bundle_state(primary_asset_id, force_current_state) -> Array[Name] or None
Returns the list of loaded bundles for a given Primary Asset. This will return false if the asset is not loaded at all.
If ForceCurrentState is true it will return the current state even if a load is in process

Args:
    primary_asset_id (PrimaryAssetId): 
    force_current_state (bool): 

Returns:
    Array[Name] or None: 

    out_bundles (Array[Name]):

#### get_default_language

X.get_default_language() -> str
Get the default language (for localization) used by this platform
note: This is typically the same as GetDefaultLocale unless the platform distinguishes between the two
note: This should be returned in IETF language tag form: - A two-letter ISO 639-1 language code (eg, "zh") - An optional four-letter ISO 15924 script code (eg, "Hans") - An optional two-letter ISO 3166-1 country code (eg, "CN")

Returns:
    str: The language as an IETF language tag (eg, "zh-Hans-CN")

#### get_default_locale

X.get_default_locale() -> str
Get the default locale (for internationalization) used by this platform
note: This should be returned in IETF language tag form: - A two-letter ISO 639-1 language code (eg, "zh") - An optional four-letter ISO 15924 script code (eg, "Hans") - An optional two-letter ISO 3166-1 country code (eg, "CN")

Returns:
    str: The locale as an IETF language tag (eg, "zh-Hans-CN")

#### get_device_id

X.get_device_id() -> str
Returns the platform specific unique device id

Returns:
    str:

#### get_display_name

X.get_display_name(object) -> str
Returns the display name (or actor label), for displaying as a debugging aid.
Note: In editor builds, this is the actor label.  In non-editor builds, this is the actual object name.  This function should not be used to uniquely identify actors!
It is not localized and should not be used for display to an end user of a game.

Args:
    object (Object): 

Returns:
    str:

#### get_engine_version

X.get_engine_version() -> str
Engine build number, for displaying to end users.

Returns:
    str:

#### get_enum_top_level_asset_path

X.get_enum_top_level_asset_path(enum) -> TopLevelAssetPath
Returns the full path to the specified enum as a Top Level Asset Path used by asset utilities

Args:
    enum (Enum): 

Returns:
    TopLevelAssetPath:

#### get_frame_count

X.get_frame_count() -> int64
Returns the value of GFrameCounter, a running count of the number of frames that have occurred.

Returns:
    int64:

#### get_game_bundle_id

X.get_game_bundle_id() -> str
Retrieves the game's platform-specific bundle identifier or package name of the game

Returns:
    str: The game's bundle identifier or package name.

#### get_game_name

X.get_game_name() -> str
Get the name of the current game

Returns:
    str:

#### get_game_time_in_seconds

X.get_game_time_in_seconds(world_context_object) -> double
Get the current game time, in seconds. This stops when the game is paused and is affected by slomo.

Args:
    world_context_object (Object): World context

Returns:
    double:

#### get_gamepad_button_glyph

X.get_gamepad_button_glyph(button_key, controller_index) -> Texture2D
Returns glyph assigned to a gamepad button (or a null ptr if not assigned) (iOS and tvOS only)

Args:
    button_key (str): 
    controller_index (int32): 

Returns:
    Texture2D:

#### get_gamepad_controller_name

X.get_gamepad_controller_name(controller_id) -> str
Returns name of controller if assigned to a gamepad (or None if not assigned) (Android and iOS only)

Args:
    controller_id (int32): 

Returns:
    str:

#### get_local_currency_code

X.get_local_currency_code() -> str
Returns the currency code associated with the device's locale

Returns:
    str: the currency code associated with the device's locale

#### get_local_currency_symbol

X.get_local_currency_symbol() -> str
Returns the currency symbol associated with the device's locale

Returns:
    str: the currency symbol associated with the device's locale

#### get_min_y_resolution_for3d_view

X.get_min_y_resolution_for3d_view() -> int32
Gets the smallest Y resolution we want to support in the 3D view, clamped within reasons

Returns:
    int32: value in pixels

#### get_min_y_resolution_for_ui

X.get_min_y_resolution_for_ui() -> int32
Gets the smallest Y resolution we want to support in the UI, clamped within reasons

Returns:
    int32: value in pixels

#### get_object_from_primary_asset_id

X.get_object_from_primary_asset_id(primary_asset_id) -> Object
Returns the Object associated with a Primary Asset Id, this will only return a valid object if it is in memory, it will not load it

Args:
    primary_asset_id (PrimaryAssetId): 

Returns:
    Object:

#### get_object_name

X.get_object_name(object) -> str
Returns the actual object name.

Args:
    object (Object): 

Returns:
    str:

#### get_outer_object

X.get_outer_object(object) -> Object
Returns the outer object of an object.

Args:
    object (Object): 

Returns:
    Object:

#### get_platform_time_seconds

X.get_platform_time_seconds() -> double
Returns the current platform time in seconds. Not coupled to any gameplay or other containerization logic - this
function is useful for timing execution time or timestamping data. Marked as callable rather than pure because
implicit evaluation may be confusing, both for blueprint authors and blueprint readers. For implicit execution
simply wrap it in a blueprint pure function.

Returns:
    double:

#### get_platform_user_dir

X.get_platform_user_dir() -> str
Get the current user dir from the OS

Returns:
    str:

#### get_platform_user_name

X.get_platform_user_name() -> str
Get the current user name from the OS

Returns:
    str:

#### get_preferred_languages

X.get_preferred_languages() -> Array[str]
Returns an array of the user's preferred languages in order of preference

Returns:
    Array[str]: An array of language IDs ordered from most preferred to least

#### get_primary_asset_id_from_class

X.get_primary_asset_id_from_class(class_) -> PrimaryAssetId
Returns the Primary Asset Id for a Class, this can return an invalid one if not registered

Args:
    class_ (type(Class)): 

Returns:
    PrimaryAssetId:

#### get_primary_asset_id_from_object

X.get_primary_asset_id_from_object(object) -> PrimaryAssetId
Returns the Primary Asset Id for an Object, this can return an invalid one if not registered

Args:
    object (Object): 

Returns:
    PrimaryAssetId:

#### get_primary_asset_id_from_soft_class_reference

X.get_primary_asset_id_from_soft_class_reference(soft_class_reference) -> PrimaryAssetId
Returns the Primary Asset Id for a Soft Class Reference, this can return an invalid one if not registered

Args:
    soft_class_reference (Class): 

Returns:
    PrimaryAssetId:

#### get_primary_asset_id_from_soft_object_reference

X.get_primary_asset_id_from_soft_object_reference(soft_object_reference) -> PrimaryAssetId
Returns the Primary Asset Id for a Soft Object Reference, this can return an invalid one if not registered

Args:
    soft_object_reference (Object): 

Returns:
    PrimaryAssetId:

#### get_primary_asset_id_list

X.get_primary_asset_id_list(primary_asset_type) -> Array[PrimaryAssetId]
Returns list of PrimaryAssetIds for a PrimaryAssetType

Args:
    primary_asset_type (PrimaryAssetType): 

Returns:
    Array[PrimaryAssetId]: 

    out_primary_asset_id_list (Array[PrimaryAssetId]):

#### get_primary_assets_with_bundle_state

X.get_primary_assets_with_bundle_state(required_bundles, excluded_bundles, valid_types, force_current_state) -> Array[PrimaryAssetId]
Returns the list of assets that are in a given bundle state. Required Bundles must be specified
If ExcludedBundles is not empty, it will not return any assets in those bundle states
If ValidTypes is not empty, it will only return assets of those types
If ForceCurrentState is true it will use the current state even if a load is in process

Args:
    required_bundles (Array[Name]): 
    excluded_bundles (Array[Name]): 
    valid_types (Array[PrimaryAssetType]): 
    force_current_state (bool): 

Returns:
    Array[PrimaryAssetId]: 

    out_primary_asset_id_list (Array[PrimaryAssetId]):

#### get_project_content_directory

X.get_project_content_directory() -> str
Get the content directory of the current project

Returns:
    str:

#### get_project_directory

X.get_project_directory() -> str
Get the directory of the current project

Returns:
    str:

#### get_project_saved_directory

X.get_project_saved_directory() -> str
Get the saved directory of the current project

Returns:
    str:

#### get_rendering_detail_mode

X.get_rendering_detail_mode() -> int32
Get the clamped state of r.DetailMode, see console variable help (allows for scalability, cannot be used in construction scripts)
0: low, show only object with DetailMode low or higher
1: medium, show all object with DetailMode medium or higher
2: high, show all objects

Returns:
    int32:

#### get_rendering_material_quality_level

X.get_rendering_material_quality_level() -> int32
Get the clamped state of r.MaterialQualityLevel, see console variable help (allows for scalability, cannot be used in construction scripts)
0: low
1: high
2: medium

Returns:
    int32:

#### get_soft_class_path

X.get_soft_class_path(class_) -> SoftClassPath
Returns the full path to the specified class as a Soft Class Path (that can be used as a Soft Object Path)

Args:
    class_ (type(Class)): 

Returns:
    SoftClassPath:

#### get_soft_class_reference_from_primary_asset_id

X.get_soft_class_reference_from_primary_asset_id(primary_asset_id) -> Class
Returns the Blueprint Class Id associated with a Primary Asset Id, this works even if the asset is not loaded

Args:
    primary_asset_id (PrimaryAssetId): 

Returns:
    Class:

#### get_soft_class_top_level_asset_path

X.get_soft_class_top_level_asset_path(soft_class_reference) -> TopLevelAssetPath
Converts a Soft Class Reference to a Top Level Asset Path used by asset utilities

Args:
    soft_class_reference (Class): 

Returns:
    TopLevelAssetPath:

#### get_soft_object_path

X.get_soft_object_path(object) -> SoftObjectPath
Returns the full path to the specified object as a Soft Object Path

Args:
    object (Object): 

Returns:
    SoftObjectPath:

#### get_soft_object_reference_from_primary_asset_id

X.get_soft_object_reference_from_primary_asset_id(primary_asset_id) -> Object
Returns the Object Id associated with a Primary Asset Id, this works even if the asset is not loaded

Args:
    primary_asset_id (PrimaryAssetId): 

Returns:
    Object:

#### get_struct_top_level_asset_path

X.get_struct_top_level_asset_path(struct) -> TopLevelAssetPath
Returns the full path to the specified struct as a Top Level Asset Path used by asset utilities

Args:
    struct (ScriptStruct): 

Returns:
    TopLevelAssetPath:

#### get_supported_fullscreen_resolutions

X.get_supported_fullscreen_resolutions() -> Array[IntPoint] or None
Gets the list of support fullscreen resolutions.

Returns:
    Array[IntPoint] or None: true if successfully queried the device for available resolutions.

    resolutions (Array[IntPoint]):

#### get_system_path

X.get_system_path(object) -> str
Returns the full file system path to a UObject
If given a non-asset UObject, it will return an empty string

Args:
    object (Object): 

Returns:
    str:

#### get_timer_elapsed_time

X.get_timer_elapsed_time(object, function_name) -> float
Returns elapsed time for the given delegate (time since current countdown iteration began).

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

Returns:
    float: How long has elapsed since the current iteration of the timer began.

#### get_timer_elapsed_time_delegate

X.get_timer_elapsed_time_delegate(delegate) -> float
Returns elapsed time for the given delegate (time since current countdown iteration began).
deprecated: Use Get Timer Elapsed Time by Handle

Args:
    delegate (TimerDynamicDelegate): 

Returns:
    float: How long has elapsed since the current iteration of the timer began.

#### get_timer_elapsed_time_handle

X.get_timer_elapsed_time_handle(world_context_object, handle) -> float
Returns elapsed time for the given handle (time since current countdown iteration began).

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to get the elapsed time of.

Returns:
    float: How long has elapsed since the current iteration of the timer began.

#### get_timer_remaining_time

X.get_timer_remaining_time(object, function_name) -> float
Returns time until the timer will next execute its delegate.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

Returns:
    float: How long is remaining in the current iteration of the timer.

#### get_timer_remaining_time_delegate

X.get_timer_remaining_time_delegate(delegate) -> float
Returns time until the timer will next execute its delegate.
deprecated: Use Get Timer Remaining Time by Handle

Args:
    delegate (TimerDynamicDelegate): 

Returns:
    float: How long is remaining in the current iteration of the timer.

#### get_timer_remaining_time_handle

X.get_timer_remaining_time_handle(world_context_object, handle) -> float
Returns time until the timer will next execute its handle.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to time remaining of.

Returns:
    float: How long is remaining in the current iteration of the timer.

#### get_unique_device_id

X.get_unique_device_id() -> str
Returns the platform specific unique device id
deprecated: Use GetDeviceId instead

Returns:
    str:

#### get_volume_buttons_handled_by_system

X.get_volume_buttons_handled_by_system() -> bool
Returns true if system default handling of volume up and volume down buttons enabled (Android only)

Returns:
    bool:

#### has_multiple_local_players

X.has_multiple_local_players(world_context_object) -> bool
Returns whether there are currently multiple local players in the given world

Args:
    world_context_object (Object): 

Returns:
    bool:

#### hide_ad_banner

X.hide_ad_banner() -> None
Hides the ad banner (iAd on iOS, or AdMob on Android). Will force close the ad if it's open
(iOS and Android only)

#### invalidate_timer_handle

X.invalidate_timer_handle(handle) -> (TimerHandle, handle=TimerHandle)
Invalidate the supplied TimerHandle and return it.

Args:
    handle (TimerHandle): The handle of the timer to invalidate.

Returns:
    TimerHandle: Return the invalidated timer handle for convenience.

    handle (TimerHandle): The handle of the timer to invalidate.

#### is_controller_assigned_to_gamepad

X.is_controller_assigned_to_gamepad(controller_id) -> bool
Returns true if controller id assigned to a gamepad (Android and iOS only)

Args:
    controller_id (int32): 

Returns:
    bool:

#### is_dedicated_server

X.is_dedicated_server(world_context_object) -> bool
Returns whether this is running on a dedicated server

Args:
    world_context_object (Object): 

Returns:
    bool:

#### is_interstitial_ad_available

X.is_interstitial_ad_available() -> bool
Returns true if the requested interstitial ad is loaded and ready
(Android only)

Returns:
    bool:

#### is_interstitial_ad_requested

X.is_interstitial_ad_requested() -> bool
Returns true if the requested interstitial ad has been successfully requested (false if load request fails)
(Android only)

Returns:
    bool:

#### is_logged_in

X.is_logged_in(specific_player) -> bool
Returns whether the player is logged in to the currently active online subsystem.

Args:
    specific_player (PlayerController): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_packaged_for_distribution

X.is_packaged_for_distribution() -> bool
Returns whether this is a build that is packaged for distribution

Returns:
    bool:

#### is_screensaver_enabled

X.is_screensaver_enabled() -> bool
Returns true if screen saver is enabled.

Returns:
    bool:

#### is_server

X.is_server(world_context_object) -> bool
Returns whether the world this object is in is the host or not

Args:
    world_context_object (Object): 

Returns:
    bool:

#### is_split_screen

X.is_split_screen(world_context_object) -> bool
Is Split Screen
deprecated: Use HasMultipleLocalPlayers instead

Args:
    world_context_object (Object): 

Returns:
    bool:

#### is_standalone

X.is_standalone(world_context_object) -> bool
Returns whether this game instance is stand alone (no networking).

Args:
    world_context_object (Object): 

Returns:
    bool:

#### is_timer_active

X.is_timer_active(object, function_name) -> bool
Returns true if a timer exists and is active for the given delegate, false otherwise.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

Returns:
    bool: True if the timer exists and is active.

#### is_timer_active_delegate

X.is_timer_active_delegate(delegate) -> bool
Returns true if a timer exists and is active for the given delegate, false otherwise.
deprecated: Use Is Timer Active by Handle

Args:
    delegate (TimerDynamicDelegate): 

Returns:
    bool: True if the timer exists and is active.

#### is_timer_active_handle

X.is_timer_active_handle(world_context_object, handle) -> bool
Returns true if a timer exists and is active for the given handle, false otherwise.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to check whether it is active.

Returns:
    bool: True if the timer exists and is active.

#### is_timer_paused

X.is_timer_paused(object, function_name) -> bool
Returns true if a timer exists and is paused for the given delegate, false otherwise.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

Returns:
    bool: True if the timer exists and is paused.

#### is_timer_paused_delegate

X.is_timer_paused_delegate(delegate) -> bool
Returns true if a timer exists and is paused for the given delegate, false otherwise.
deprecated: Use Is Timer Paused by Handle

Args:
    delegate (TimerDynamicDelegate): 

Returns:
    bool: True if the timer exists and is paused.

#### is_timer_paused_handle

X.is_timer_paused_handle(world_context_object, handle) -> bool
Returns true if a timer exists and is paused for the given handle, false otherwise.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to check whether it is paused.

Returns:
    bool: True if the timer exists and is paused.

#### is_unattended

X.is_unattended() -> bool
Returns true if running unattended (-unattended is on the command line)

Returns:
    bool: Unattended state

#### is_valid_class

X.is_valid_class(class_) -> bool
Return true if the class is usable : non-null and not pending kill

Args:
    class_ (type(Class)): 

Returns:
    bool:

#### is_valid_primary_asset_id

X.is_valid_primary_asset_id(primary_asset_id) -> bool
Returns true if the Primary Asset Id is valid

Args:
    primary_asset_id (PrimaryAssetId): 

Returns:
    bool:

#### is_valid_primary_asset_type

X.is_valid_primary_asset_type(primary_asset_type) -> bool
Returns list of Primary Asset Ids for a PrimaryAssetType

Args:
    primary_asset_type (PrimaryAssetType): 

Returns:
    bool:

#### is_valid_soft_class_reference

X.is_valid_soft_class_reference(soft_class_reference) -> bool
Returns true if the Soft Class Reference is not null

Args:
    soft_class_reference (Class): 

Returns:
    bool:

#### is_valid_soft_object_reference

X.is_valid_soft_object_reference(soft_object_reference) -> bool
Returns true if the Soft Object Reference is not null

Args:
    soft_object_reference (Object): 

Returns:
    bool:

#### is_valid_timer_handle

X.is_valid_timer_handle(handle) -> bool
Returns whether the timer handle is valid. This does not indicate that there is an active timer that this handle references, but rather that it once referenced a valid timer.

Args:
    handle (TimerHandle): The handle of the timer to check validity of.

Returns:
    bool: Whether the timer handle is valid.

#### launch_url

X.launch_url(url) -> None
Opens the specified URL in the platform's web browser of choice

Args:
    url (str):

#### line_trace_multi

X.line_trace_multi(world_context_object, start, end, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Does a collision trace along the given line and returns all hits encountered up to and including the first blocking hit.
This trace finds the objects that RESPOND to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    trace_channel (TraceTypeQuery): The channel to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]):

#### line_trace_multi_by_profile

X.line_trace_multi_by_profile(world_context_object, start, end, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Trace a ray against the world using a specific profile and return overlapping hits and then first blocking hit
Results are sorted, so a blocking hit (if found) will be the last element of the array
Only the single closest blocking result will be generated, no tests will be done after that

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]):

#### line_trace_multi_for_objects

X.line_trace_multi_for_objects(world_context_object, start, end, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Does a collision trace along the given line and returns all hits encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a hit, false otherwise.

    out_hits (Array[HitResult]):

#### line_trace_multi_new

deprecated: 'line_trace_multi_new' was renamed to 'line_trace_multi'.

#### line_trace_single

X.line_trace_single(world_context_object, start, end, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Does a collision trace along the given line and returns the first blocking hit encountered.
This trace finds the objects that RESPONDS to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### line_trace_single_by_profile

X.line_trace_single_by_profile(world_context_object, start, end, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Trace a ray against the world using a specific profile and return the first blocking hit

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### line_trace_single_for_objects

X.line_trace_single_for_objects(world_context_object, start, end, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Does a collision trace along the given line and returns the first hit encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### line_trace_single_new

deprecated: 'line_trace_single_new' was renamed to 'line_trace_single'.

#### load_asset_blocking

X.load_asset_blocking(asset) -> Object
Resolves or loads a Soft Object Reference immediately, this will cause hitches and Async Load Asset should be used if possible

Args:
    asset (Object): 

Returns:
    Object:

#### load_class_asset_blocking

X.load_class_asset_blocking(asset_class) -> type(Class)
Resolves or loads a Soft Class Reference immediately, this will cause hitches and Async Load Class Asset should be used if possible

Args:
    asset_class (Class): 

Returns:
    type(Class):

#### load_interstitial_ad

X.load_interstitial_ad(ad_id_index) -> None
Will load a fullscreen interstitial AdMob ad. Call this before using ShowInterstitialAd
(Android only)

Args:
    ad_id_index (int32): The index of the ID to select for the ad to show

#### log_string

X.log_string(string="Hello", print_to_log=True) -> None
Prints a string to the log
If Print To Log is true, it will be visible in the Output Log window.  Otherwise it will be logged only as 'Verbose', so it generally won't show up.

Args:
    string (str): The string to log out
    print_to_log (bool): Whether or not to print the output to the log

#### make_literal_bool

X.make_literal_bool(value) -> bool
Creates a literal bool

Args:
    value (bool): value to set the bool to

Returns:
    bool: The literal bool

#### make_literal_byte

X.make_literal_byte(value) -> uint8
Creates a literal byte

Args:
    value (uint8): value to set the byte to

Returns:
    uint8: The literal byte

#### make_literal_double

X.make_literal_double(value) -> double
Creates a literal float (double-precision)

Args:
    value (double): value to set the float (double-precision) to

Returns:
    double: The literal float (double-precision)

#### make_literal_float

deprecated: 'make_literal_float' was renamed to 'make_literal_double'.

#### make_literal_int

X.make_literal_int(value) -> int32
Creates a literal integer

Args:
    value (int32): value to set the integer to

Returns:
    int32: The literal integer

#### make_literal_int64

X.make_literal_int64(value) -> int64
Creates a literal 64-bit integer

Args:
    value (int64): value to set the 64-bit integer to

Returns:
    int64: The literal 64-bit integer

#### make_literal_name

X.make_literal_name(value) -> Name
Creates a literal name

Args:
    value (Name): value to set the name to

Returns:
    Name: The literal name

#### make_literal_string

X.make_literal_string(value) -> str
Creates a literal string

Args:
    value (str): value to set the string to

Returns:
    str: The literal string

#### make_literal_text

X.make_literal_text(value) -> Text
Creates a literal FText

Args:
    value (Text): value to set the FText to

Returns:
    Text: The literal FText

#### move_component_to

X.move_component_to(component, target_relative_location, target_relative_rotation, ease_out, ease_in, over_time=0.200000, force_shortest_rotation_path, move_action, latent_info) -> None
* Interpolate a component to the specified relative location and rotation over the course of OverTime seconds.
*
see: EMoveComponentAction *

Args:
    component (SceneComponent): Component to interpolate *
    target_relative_location (Vector): Relative target location *
    target_relative_rotation (Rotator): Relative target rotation *
    ease_out (bool): if true we will ease out (ie end slowly) during interpolation *
    ease_in (bool): if true we will ease in (ie start slowly) during interpolation *
    over_time (float): duration of interpolation *
    force_shortest_rotation_path (bool): if true we will always use the shortest path for rotation *
    move_action (MoveComponentAction): required movement behavior
    latent_info (LatentActionInfo): The latent action

#### normalize_filename

X.normalize_filename(filename) -> str
Convert all / and \ to TEXT("/")

Args:
    filename (str): 

Returns:
    str:

#### not_equal_primary_asset_id

X.not_equal_primary_asset_id(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (PrimaryAssetId): 
    b (PrimaryAssetId): 

Returns:
    bool:

#### not_equal_primary_asset_type

X.not_equal_primary_asset_type(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (PrimaryAssetType): 
    b (PrimaryAssetType): 

Returns:
    bool:

#### not_equal_soft_class_reference

X.not_equal_soft_class_reference(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (Class): 
    b (Class): 

Returns:
    bool:

#### not_equal_soft_object_reference

X.not_equal_soft_object_reference(a, b) -> bool
Returns true if the values are not equal (A != B)

Args:
    a (Object): 
    b (Object): 

Returns:
    bool:

#### parse_command_line

X.parse_command_line(cmd_line) -> (out_tokens=Array[str], out_switches=Array[str], out_params=Map[str, str])
* Parses the given string into loose tokens, switches (arguments that begin with - or /) and parameters (-mySwitch=myVar)
*
*

Args:
    cmd_line (str): The the string to parse (ie '-foo -bar=/game/baz testtoken' ) *

Returns:
    tuple: 

    out_tokens (Array[str]): 

    out_switches (Array[str]): 

    out_params (Map[str, str]):

#### parse_param

X.parse_param(string, param) -> bool
Returns true if the string has -param in it (do not specify the leading -)

Args:
    string (str): 
    param (str): 

Returns:
    bool:

#### parse_param_value

X.parse_param_value(string, param) -> str or None
Returns 'value' if -option=value is in the string

Args:
    string (str): 
    param (str): 

Returns:
    str or None: 

    out_value (str):

#### pause_timer

X.pause_timer(object, function_name) -> None
Pauses a set timer at its current elapsed time.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

#### pause_timer_delegate

X.pause_timer_delegate(delegate) -> None
Pauses a set timer at its current elapsed time.
deprecated: Use Pause Timer by Handle

Args:
    delegate (TimerDynamicDelegate):

#### pause_timer_handle

X.pause_timer_handle(world_context_object, handle) -> None
Pauses a set timer at its current elapsed time.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to pause.

#### print_string

X.print_string(world_context_object, string="Hello", print_to_screen=True, print_to_log=True, text_color=[0.000000, 0.660000, 1.000000, 1.000000], duration=2.000000, key="None") -> None
Prints a string to the log, and optionally, to the screen
If Print To Log is true, it will be visible in the Output Log window.  Otherwise it will be logged only as 'Verbose', so it generally won't show up.

Args:
    world_context_object (Object): 
    string (str): The string to log out
    print_to_screen (bool): Whether or not to print the output to the screen
    print_to_log (bool): Whether or not to print the output to the log
    text_color (LinearColor): The color of the text to display
    duration (float): The display duration (if Print to Screen is True). Using negative number will result in loading the duration time from the config.
    key (Name): If a non-empty key is provided, the message will replace any existing on-screen messages with the same key.

#### print_text

X.print_text(world_context_object, text="Hello", print_to_screen=True, print_to_log=True, text_color=[0.000000, 0.660000, 1.000000, 1.000000], duration=2.000000, key="None") -> None
Prints text to the log, and optionally, to the screen
If Print To Log is true, it will be visible in the Output Log window.  Otherwise it will be logged only as 'Verbose', so it generally won't show up.

Args:
    world_context_object (Object): 
    text (Text): The text to log out
    print_to_screen (bool): Whether or not to print the output to the screen
    print_to_log (bool): Whether or not to print the output to the log
    text_color (LinearColor): The color of the text to display
    duration (float): The display duration (if Print to Screen is True). Using negative number will result in loading the duration time from the config.
    key (Name): If a non-empty key is provided, the message will replace any existing on-screen messages with the same key.

#### quit_editor

X.quit_editor() -> None
Exit the editor

#### quit_game

X.quit_game(world_context_object, specific_player, quit_preference, ignore_platform_restrictions) -> None
Exit the current game

Args:
    world_context_object (Object): 
    specific_player (PlayerController): The specific player to quit the game. If not specified, player 0 will quit.
    quit_preference (QuitPreference): Form of quitting.
    ignore_platform_restrictions (bool): Ignores and best-practices based on platform (e.g on some consoles, games should never quit). Non-shipping only

#### register_for_remote_notifications

X.register_for_remote_notifications() -> None
Requests permission to send remote notifications to the user's device.
(Android and iOS only)

#### reset_gamepad_assignment_to_controller

X.reset_gamepad_assignment_to_controller(controller_id) -> None
* Resets the gamepad assignment to player controller id (Android and iOS only)

Args:
    controller_id (int32):

#### reset_gamepad_assignments

X.reset_gamepad_assignments() -> None
Resets the gamepad to player controller id assignments (Android and iOS only)

#### retriggerable_delay

X.retriggerable_delay(world_context_object, duration=0.200000, latent_info) -> None
Perform a latent action with a retriggerable delay (specified in seconds).  Calling again while it is counting down will reset the countdown to Duration.

Args:
    world_context_object (Object): 
    duration (float): length of delay (in seconds).
    latent_info (LatentActionInfo): The latent action.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### set_gamepads_block_device_feedback

X.set_gamepads_block_device_feedback(block) -> None
Sets whether attached gamepads will block feedback from the device itself (Mobile only).

Args:
    block (bool):

#### set_suppress_viewport_transition_message

X.set_suppress_viewport_transition_message(world_context_object, state) -> None
Sets the state of the transition message rendered by the viewport. (The blue text displayed when the game is paused and so forth.)

Args:
    world_context_object (Object): World context
    state (bool):

#### set_supress_viewport_transition_message

deprecated: 'set_supress_viewport_transition_message' was renamed to 'set_suppress_viewport_transition_message'.

#### set_timer

X.set_timer(object, function_name, time, looping, initial_start_delay=0.000000, initial_start_delay_variance=0.000000) -> TimerHandle
Set a timer to execute delegate. Setting an existing timer will reset that timer with updated parameters.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.
    time (float): How long to wait before executing the delegate, in seconds. Setting a timer to <= 0 seconds will clear it if it is set.
    looping (bool): true to keep executing the delegate every Time seconds, false to execute delegate only once.
    initial_start_delay (float): Initial delay passed to the timer manager to allow some variance in when the timer starts, in seconds.
    initial_start_delay_variance (float): Use this to add some variance to when the timer starts in lieu of doing a random range on the InitialStartDelay input, in seconds.

Returns:
    TimerHandle: The timer handle to pass to other timer functions to manipulate this timer.

#### set_timer_delegate

X.set_timer_delegate(delegate, time, looping, initial_start_delay=0.000000, initial_start_delay_variance=0.000000) -> TimerHandle
Set a timer to execute delegate. Setting an existing timer will reset that timer with updated parameters.

Args:
    delegate (TimerDynamicDelegate): 
    time (float): How long to wait before executing the delegate, in seconds. Setting a timer to <= 0 seconds will clear it if it is set.
    looping (bool): True to keep executing the delegate every Time seconds, false to execute delegate only once.
    initial_start_delay (float): Initial delay passed to the timer manager, in seconds.
    initial_start_delay_variance (float): Use this to add some variance to when the timer starts in lieu of doing a random range on the InitialStartDelay input, in seconds.

Returns:
    TimerHandle: The timer handle to pass to other timer functions to manipulate this timer.

#### set_timer_for_next_tick

X.set_timer_for_next_tick(object, function_name) -> TimerHandle
Set a timer to execute a delegate on the next tick.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

Returns:
    TimerHandle: The timer handle to pass to other timer functions to manipulate this timer.

#### set_timer_for_next_tick_delegate

X.set_timer_for_next_tick_delegate(delegate) -> TimerHandle
Set a timer to execute a delegate next tick.

Args:
    delegate (TimerDynamicDelegate): 

Returns:
    TimerHandle: The timer handle to pass to other timer functions to manipulate this timer.

#### set_user_activity

X.set_user_activity(user_activity) -> None
Tells the engine what the user is doing for debug, analytics, etc.

Args:
    user_activity (UserActivity):

#### set_volume_buttons_handled_by_system

X.set_volume_buttons_handled_by_system(enabled) -> None
Allows or inhibits system default handling of volume up and volume down buttons (Android only)

Args:
    enabled (bool): If true, allow Android to handle volume up and down events

#### set_window_title

X.set_window_title(title) -> None
Sets the game window title

Args:
    title (Text):

#### show_ad_banner

X.show_ad_banner(ad_id_index, show_on_bottom_of_screen) -> None
Will show an ad banner (iAd on iOS, or AdMob on Android) on the top or bottom of screen, on top of the GL view (doesn't resize the view)
(iOS and Android only)

Args:
    ad_id_index (int32): The index of the ID to select for the ad to show
    show_on_bottom_of_screen (bool): If true, the iAd will be shown at the bottom of the screen, top otherwise

#### show_interstitial_ad

X.show_interstitial_ad() -> None
Shows the loaded interstitial ad (loaded with LoadInterstitialAd)
(Android only)

#### show_platform_specific_achievements_screen

X.show_platform_specific_achievements_screen(specific_player) -> None
Displays the built-in achievements GUI (iOS and Android only; this function may be renamed or moved in a future release)

Args:
    specific_player (PlayerController): Specific player's achievements to show. May not be supported on all platforms. If null, defaults to the player with ControllerId 0

#### show_platform_specific_leaderboard_screen

X.show_platform_specific_leaderboard_screen(category_name) -> None
Displays the built-in leaderboard GUI (iOS and Android only; this function may be renamed or moved in a future release)

Args:
    category_name (str):

#### snapshot_object

X.snapshot_object(object) -> None
Notify the current transaction (if any) that this object is about to be modified and should be snapshot for intermediate update.
note: Internally this calls SnapshotTransactionBuffer on the given object.
note: Only available in the editor.

Args:
    object (Object): The object that is about to be modified.

#### sphere_overlap_actors

X.sphere_overlap_actors(world_context_object, sphere_pos, sphere_radius, object_types, actor_class_filter, actors_to_ignore) -> Array[Actor] or None
Returns an array of actors that overlap the given sphere.

Args:
    world_context_object (Object): 
    sphere_pos (Vector): Center of sphere.
    sphere_radius (float): Size of sphere.
    object_types (Array[ObjectTypeQuery]): 
    actor_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[Actor] or None: true if there was an overlap that passed the filters, false otherwise.

    out_actors (Array[Actor]): Returned array of actors. Unsorted.

#### sphere_overlap_actors_new

deprecated: 'sphere_overlap_actors_new' was renamed to 'sphere_overlap_actors'.

#### sphere_overlap_components

X.sphere_overlap_components(world_context_object, sphere_pos, sphere_radius, object_types, component_class_filter, actors_to_ignore) -> Array[PrimitiveComponent] or None
Returns an array of components that overlap the given sphere.

Args:
    world_context_object (Object): 
    sphere_pos (Vector): Center of sphere.
    sphere_radius (float): Size of sphere.
    object_types (Array[ObjectTypeQuery]): 
    component_class_filter (type(Class)): 
    actors_to_ignore (Array[Actor]): Ignore these actors in the list

Returns:
    Array[PrimitiveComponent] or None: true if there was an overlap that passed the filters, false otherwise.

    out_components (Array[PrimitiveComponent]):

#### sphere_overlap_components_new

deprecated: 'sphere_overlap_components_new' was renamed to 'sphere_overlap_components'.

#### sphere_trace_multi

X.sphere_trace_multi(world_context_object, start, end, radius, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweeps a sphere along the given line and returns all hits encountered up to and including the first blocking hit.
This trace finds the objects that RESPOND to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the sphere to sweep
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### sphere_trace_multi_by_profile

X.sphere_trace_multi_by_profile(world_context_object, start, end, radius, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweep a sphere against the world and return all initial overlaps using a specific profile, then overlapping hits and then first blocking hit
Results are sorted, so a blocking hit (if found) will be the last element of the array
Only the single closest blocking result will be generated, no tests will be done after that

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the sphere to sweep
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a blocking hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### sphere_trace_multi_for_objects

X.sphere_trace_multi_for_objects(world_context_object, start, end, radius, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> Array[HitResult] or None
Sweeps a sphere along the given line and returns all hits encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the sphere to sweep
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    Array[HitResult] or None: True if there was a hit, false otherwise.

    out_hits (Array[HitResult]): A list of hits, sorted along the trace from start to finish.  The blocking hit will be the last hit, if there was one.

#### sphere_trace_multi_new

deprecated: 'sphere_trace_multi_new' was renamed to 'sphere_trace_multi'.

#### sphere_trace_single

X.sphere_trace_single(world_context_object, start, end, radius, trace_channel, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweeps a sphere along the given line and returns the first blocking hit encountered.
This trace finds the objects that RESPONDS to the given TraceChannel

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the sphere to sweep
    trace_channel (TraceTypeQuery): 
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### sphere_trace_single_by_profile

X.sphere_trace_single_by_profile(world_context_object, start, end, radius, profile_name, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweep a sphere against the world and return the first blocking hit using a specific profile

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the sphere to sweep
    profile_name (Name): The 'profile' used to determine which components to hit
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### sphere_trace_single_for_objects

X.sphere_trace_single_for_objects(world_context_object, start, end, radius, object_types, trace_complex, actors_to_ignore, draw_debug_type, ignore_self=True, trace_color=[1.000000, 0.000000, 0.000000, 1.000000], trace_hit_color=[0.000000, 1.000000, 0.000000, 1.000000], draw_time=5.000000) -> HitResult or None
Sweeps a sphere along the given line and returns the first hit encountered.
This only finds objects that are of a type specified by ObjectTypes.

Args:
    world_context_object (Object): 
    start (Vector): Start of line segment.
    end (Vector): End of line segment.
    radius (float): Radius of the sphere to sweep
    object_types (Array[ObjectTypeQuery]): Array of Object Types to trace
    trace_complex (bool): True to test against complex collision, false to test against simplified collision.
    actors_to_ignore (Array[Actor]): 
    draw_debug_type (DrawDebugTrace): 
    ignore_self (bool): 
    trace_color (LinearColor): 
    trace_hit_color (LinearColor): 
    draw_time (float): 

Returns:
    HitResult or None: True if there was a hit, false otherwise.

    out_hit (HitResult): Properties of the trace hit.

#### sphere_trace_single_new

deprecated: 'sphere_trace_single_new' was renamed to 'sphere_trace_single'.

#### timer_exists

X.timer_exists(object, function_name) -> bool
Returns true is a timer for the given delegate exists, false otherwise.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

Returns:
    bool: True if the timer exists.

#### timer_exists_delegate

X.timer_exists_delegate(delegate) -> bool
Returns true is a timer for the given delegate exists, false otherwise.
deprecated: Use Does Timer Exist by Handle

Args:
    delegate (TimerDynamicDelegate): 

Returns:
    bool: True if the timer exists.

#### timer_exists_handle

X.timer_exists_handle(world_context_object, handle) -> bool
Returns true is a timer for the given handle exists, false otherwise.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle to check whether it exists.

Returns:
    bool: True if the timer exists.

#### transact_object

X.transact_object(object) -> None
Notify the current transaction (if any) that this object is about to be modified and should be placed into the undo buffer.
note: Internally this calls Modify on the given object, so will also mark the owner package dirty.
note: Only available in the editor.

Args:
    object (Object): The object that is about to be modified.

#### un_pause_timer

X.un_pause_timer(object, function_name) -> None
Resumes a paused timer from its current elapsed time.

Args:
    object (Object): Object that implements the delegate function. Defaults to self (this blueprint)
    function_name (str): Delegate function name. Can be a K2 function or a Custom Event.

#### un_pause_timer_delegate

X.un_pause_timer_delegate(delegate) -> None
Resumes a paused timer from its current elapsed time.
deprecated: Use Unpause Timer by Handle

Args:
    delegate (TimerDynamicDelegate):

#### un_pause_timer_handle

X.un_pause_timer_handle(world_context_object, handle) -> None
Resumes a paused timer from its current elapsed time.

Args:
    world_context_object (Object): 
    handle (TimerHandle): The handle of the timer to unpause.

#### unload_primary_asset

X.unload_primary_asset(primary_asset_id) -> None
Unloads a primary asset, which allows it to be garbage collected if nothing else is referencing it

Args:
    primary_asset_id (PrimaryAssetId):

#### unload_primary_asset_list

X.unload_primary_asset_list(primary_asset_id_list) -> None
Unloads a primary asset, which allows it to be garbage collected if nothing else is referencing it

Args:
    primary_asset_id_list (Array[PrimaryAssetId]):

#### unregister_for_remote_notifications

X.unregister_for_remote_notifications() -> None
Requests Requests unregistering from receiving remote notifications to the user's device.
(Android only)


---

## TextLibrary

Kismet Text Library

**C++ Source:**

- **Module**: Engine
- **File**: KismetTextLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### as_currency_base

X.as_currency_base(base_value, currency_code) -> Text
Generate an FText that represents the passed number as currency in the current culture.
BaseVal is specified in the smallest fractional value of the currency and will be converted for formatting according to the selected culture.
Keep in mind the CurrencyCode is completely independent of the culture it's displayed in (and they do not imply one another).
For example: FText::AsCurrencyBase(650, TEXT("EUR")); would return an FText of "<EUR>6.50" in most English cultures (en_US/en_UK) and "6,50<EUR>" in Spanish (es_ES) (where <EUR> is U+20AC)

Args:
    base_value (int32): 
    currency_code (str): 

Returns:
    Text:

#### as_currency_float

X.as_currency_float(value, rounding_mode, always_sign=False, use_grouping=True, minimum_integral_digits=1, maximum_integral_digits=324, minimum_fractional_digits=0, maximum_fractional_digits=3, currency_code="") -> Text
Converts a passed in float to a text formatted as a currency

Args:
    value (float): 
    rounding_mode (RoundingMode): 
    always_sign (bool): 
    use_grouping (bool): 
    minimum_integral_digits (int32): 
    maximum_integral_digits (int32): 
    minimum_fractional_digits (int32): 
    maximum_fractional_digits (int32): 
    currency_code (str): 

Returns:
    Text:

#### as_currency_integer

X.as_currency_integer(value, rounding_mode, always_sign=False, use_grouping=True, minimum_integral_digits=1, maximum_integral_digits=324, minimum_fractional_digits=0, maximum_fractional_digits=3, currency_code="") -> Text
Converts a passed in integer to a text formatted as a currency

Args:
    value (int32): 
    rounding_mode (RoundingMode): 
    always_sign (bool): 
    use_grouping (bool): 
    minimum_integral_digits (int32): 
    maximum_integral_digits (int32): 
    minimum_fractional_digits (int32): 
    maximum_fractional_digits (int32): 
    currency_code (str): 

Returns:
    Text:

#### as_date_date_time

X.as_date_date_time(date_time) -> Text
Converts a passed in date & time to a text, formatted as a date using an invariant timezone. This will use the given date & time as-is, so it's assumed to already be in the correct timezone.

Args:
    date_time (DateTime): 

Returns:
    Text:

#### as_date_time_date_time

X.as_date_time_date_time(in_) -> Text
Converts a passed in date & time to a text, formatted as a date & time using an invariant timezone. This will use the given date & time as-is, so it's assumed to already be in the correct timezone.

Args:
    in_ (DateTime): 

Returns:
    Text:

#### as_percent_float

X.as_percent_float(value, rounding_mode, always_sign=False, use_grouping=True, minimum_integral_digits=1, maximum_integral_digits=324, minimum_fractional_digits=0, maximum_fractional_digits=3) -> Text
Converts a passed in float to a text, formatted as a percent

Args:
    value (float): 
    rounding_mode (RoundingMode): 
    always_sign (bool): 
    use_grouping (bool): 
    minimum_integral_digits (int32): 
    maximum_integral_digits (int32): 
    minimum_fractional_digits (int32): 
    maximum_fractional_digits (int32): 

Returns:
    Text:

#### as_time_date_time

X.as_time_date_time(in_) -> Text
Converts a passed in date & time to a text, formatted as a time using an invariant timezone. This will use the given date & time as-is, so it's assumed to already be in the correct timezone.

Args:
    in_ (DateTime): 

Returns:
    Text:

#### as_time_zone_date_date_time

X.as_time_zone_date_date_time(date_time, time_zone="") -> Text
Converts a passed in date & time to a text, formatted as a date using the given timezone (default is the local timezone). This will convert the given date & time from UTC to the given timezone (taking into account DST).

Args:
    date_time (DateTime): 
    time_zone (str): 

Returns:
    Text:

#### as_time_zone_date_time_date_time

X.as_time_zone_date_time_date_time(date_time, time_zone="") -> Text
Converts a passed in date & time to a text, formatted as a date & time using the given timezone (default is the local timezone). This will convert the given date & time from UTC to the given timezone (taking into account DST).

Args:
    date_time (DateTime): 
    time_zone (str): 

Returns:
    Text:

#### as_time_zone_time_date_time

X.as_time_zone_time_date_time(date_time, time_zone="") -> Text
Converts a passed in date & time to a text, formatted as a time using the given timezone (default is the local timezone). This will convert the given date & time from UTC to the given timezone (taking into account DST).

Args:
    date_time (DateTime): 
    time_zone (str): 

Returns:
    Text:

#### as_timespan_timespan

X.as_timespan_timespan(timespan) -> Text
Converts a passed in time span to a text, formatted as a time span

Args:
    timespan (Timespan): 

Returns:
    Text:

#### conv_bool_to_text

X.conv_bool_to_text(bool) -> Text
Converts a boolean value to formatted text, either 'true' or 'false'

Args:
    bool (bool): 

Returns:
    Text:

#### conv_byte_to_text

X.conv_byte_to_text(value) -> Text
Converts a byte value to formatted text

Args:
    value (uint8): 

Returns:
    Text:

#### conv_color_to_text

X.conv_color_to_text(color) -> Text
Converts a linear color value to localized formatted text, in the form '(R=,G=,B=,A=)'

Args:
    color (LinearColor): 

Returns:
    Text:

#### conv_double_to_text

X.conv_double_to_text(value, rounding_mode, always_sign=False, use_grouping=True, minimum_integral_digits=1, maximum_integral_digits=324, minimum_fractional_digits=0, maximum_fractional_digits=3) -> Text
Converts a passed in double to text based on formatting options

Args:
    value (double): 
    rounding_mode (RoundingMode): 
    always_sign (bool): 
    use_grouping (bool): 
    minimum_integral_digits (int32): 
    maximum_integral_digits (int32): 
    minimum_fractional_digits (int32): 
    maximum_fractional_digits (int32): 

Returns:
    Text:

#### conv_float_to_text

deprecated: 'conv_float_to_text' was renamed to 'conv_double_to_text'.

#### conv_int64_to_text

X.conv_int64_to_text(value, always_sign=False, use_grouping=True, minimum_integral_digits=1, maximum_integral_digits=324) -> Text
Converts a passed in integer to text based on formatting options

Args:
    value (int64): 
    always_sign (bool): 
    use_grouping (bool): 
    minimum_integral_digits (int32): 
    maximum_integral_digits (int32): 

Returns:
    Text:

#### conv_int_to_text

X.conv_int_to_text(value, always_sign=False, use_grouping=True, minimum_integral_digits=1, maximum_integral_digits=324) -> Text
Converts a passed in integer to text based on formatting options

Args:
    value (int32): 
    always_sign (bool): 
    use_grouping (bool): 
    minimum_integral_digits (int32): 
    maximum_integral_digits (int32): 

Returns:
    Text:

#### conv_name_to_text

X.conv_name_to_text(name) -> Text
Converts Name to culture invariant text

Args:
    name (Name): 

Returns:
    Text:

#### conv_object_to_text

X.conv_object_to_text(obj) -> Text
Converts a UObject value to culture invariant text by calling the object's GetName method

Args:
    obj (Object): 

Returns:
    Text:

#### conv_rotator_to_text

X.conv_rotator_to_text(rot) -> Text
Converts a rotator value to localized formatted text, in the form 'P= Y= R='

Args:
    rot (Rotator): 

Returns:
    Text:

#### conv_string_to_text

X.conv_string_to_text(string) -> Text
Converts string to culture invariant text. Use Format or Make Literal Text to create localizable text

Args:
    string (str): 

Returns:
    Text:

#### conv_text_to_string

X.conv_text_to_string(text) -> str
Converts localizable text to the string

Args:
    text (Text): 

Returns:
    str:

#### conv_transform_to_text

X.conv_transform_to_text(trans) -> Text
Converts a transform value to localized formatted text, in the form 'Translation: X= Y= Z= Rotation: P= Y= R= Scale: X= Y= Z='

Args:
    trans (Transform): 

Returns:
    Text:

#### conv_vector2d_to_text

X.conv_vector2d_to_text(vec) -> Text
Converts a vector2d value to localized formatted text, in the form 'X= Y='

Args:
    vec (Vector2D): 

Returns:
    Text:

#### conv_vector_to_text

X.conv_vector_to_text(vec) -> Text
Converts a vector value to localized formatted text, in the form 'X= Y= Z='

Args:
    vec (Vector): 

Returns:
    Text:

#### equal_equal_ignore_case_text_text

X.equal_equal_ignore_case_text_text(a, b) -> bool
Returns true if A and B are linguistically equal (A == B), ignoring case.

Args:
    a (Text): 
    b (Text): 

Returns:
    bool:

#### equal_equal_text_text

X.equal_equal_text_text(a, b) -> bool
Returns true if A and B are linguistically equal (A == B).

Args:
    a (Text): 
    b (Text): 

Returns:
    bool:

#### find_text_in_localization_table

X.find_text_in_localization_table(namespace, key, source_string="") -> Text or None
Attempts to find existing Text using the representation found in the loc tables for the specified namespace and key.

Args:
    namespace (str): The namespace of the text to find (if any).
    key (str): The key of the text to find.
    source_string (str): If set (not empty) then the found text must also have been created from this source string.

Returns:
    Text or None: 

    out_text (Text):

#### get_empty_text

X.get_empty_text() -> Text
Returns an empty piece of text.

Returns:
    Text:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_polyglot_data_valid

X.is_polyglot_data_valid(polyglot_data) -> (is_valid=bool, error_message=Text)
Check whether the given polyglot data is valid.

Args:
    polyglot_data (PolyglotTextData): 

Returns:
    tuple: 

    is_valid (bool): 

    error_message (Text):

#### not_equal_ignore_case_text_text

X.not_equal_ignore_case_text_text(a, b) -> bool
Returns true if A and B are linguistically not equal (A != B), ignoring case.

Args:
    a (Text): 
    b (Text): 

Returns:
    bool:

#### not_equal_text_text

X.not_equal_text_text(a, b) -> bool
Returns true if A and B are linguistically not equal (A != B).

Args:
    a (Text): 
    b (Text): 

Returns:
    bool:

#### polyglot_data_to_text

X.polyglot_data_to_text(polyglot_data) -> Text
Get the text instance created from this polyglot data.

Args:
    polyglot_data (PolyglotTextData): 

Returns:
    Text: The text instance, or an empty text if the data is invalid.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### string_table_id_and_key_from_text

X.string_table_id_and_key_from_text(text) -> (out_table_id=Name, out_key=str) or None
Attempts to find the String Table ID and key used by the given text.

Args:
    text (Text): 

Returns:
    tuple or None: True if the String Table ID and key were found, false otherwise.

    out_table_id (Name): 

    out_key (str):

#### text_from_string_table

X.text_from_string_table(table_id, key) -> Text
Attempts to create a text instance from a string table ID and key.
note: This exists to allow programmatic look-up of a string table entry from dynamic content - you should favor setting your string table reference on a text property or pin wherever possible as it is significantly more robust (see "Make Literal Text").

Args:
    table_id (Name): 
    key (str): 

Returns:
    Text: The found text, or a dummy text if the entry could not be found.

#### text_is_culture_invariant

X.text_is_culture_invariant(text) -> bool
Returns true if text is culture invariant.

Args:
    text (Text): 

Returns:
    bool:

#### text_is_empty

X.text_is_empty(text) -> bool
Returns true if text is empty.

Args:
    text (Text): 

Returns:
    bool:

#### text_is_from_string_table

X.text_is_from_string_table(text) -> bool
Returns true if the given text is referencing a string table.

Args:
    text (Text): 

Returns:
    bool:

#### text_is_transient

X.text_is_transient(text) -> bool
Returns true if text is transient.

Args:
    text (Text): 

Returns:
    bool:

#### text_to_lower

X.text_to_lower(text) -> Text
Transforms the text to lowercase in a culture correct way.
note: The returned instance is linked to the original and will be rebuilt if the active culture is changed.

Args:
    text (Text): 

Returns:
    Text:

#### text_to_upper

X.text_to_upper(text) -> Text
Transforms the text to uppercase in a culture correct way.
note: The returned instance is linked to the original and will be rebuilt if the active culture is changed.

Args:
    text (Text): 

Returns:
    Text:

#### text_trim_preceding

X.text_trim_preceding(text) -> Text
Removes whitespace characters from the front of the text.

Args:
    text (Text): 

Returns:
    Text:

#### text_trim_preceding_and_trailing

X.text_trim_preceding_and_trailing(text) -> Text
Removes whitespace characters from the front and end of the text.

Args:
    text (Text): 

Returns:
    Text:

#### text_trim_trailing

X.text_trim_trailing(text) -> Text
Removes trailing whitespace characters.

Args:
    text (Text): 

Returns:
    Text:


---

## TileMapLibrary

A collection of utility methods for working with tile map components
see: UPaperTileMap, UPaperTileMapComponent

**C++ Source:**

- **Plugin**: Paper2D
- **Module**: Paper2D
- **File**: TileMapBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### break_tile

X.break_tile(tile) -> (tile_index=int32, tile_set=PaperTileSet, flip_h=bool, flip_v=bool, flip_d=bool)
Breaks out the information for a tile

Args:
    tile (PaperTileInfo): 

Returns:
    tuple: 

    tile_index (int32): 

    tile_set (PaperTileSet): 

    flip_h (bool): 

    flip_v (bool): 

    flip_d (bool):

#### get_tile_transform

X.get_tile_transform(tile) -> Transform
Returns the transform for a tile

Args:
    tile (PaperTileInfo): 

Returns:
    Transform:

#### get_tile_user_data

X.get_tile_user_data(tile) -> Name
Returns the user data name for the specified tile, or NAME_None if there is no user-specified data

Args:
    tile (PaperTileInfo): 

Returns:
    Name:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### make_tile

X.make_tile(tile_index, tile_set, flip_h, flip_v, flip_d) -> PaperTileInfo
Creates a tile from the specified information

Args:
    tile_index (int32): 
    tile_set (PaperTileSet): 
    flip_h (bool): 
    flip_v (bool): 
    flip_d (bool): 

Returns:
    PaperTileInfo:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## TimeManagementLibrary

Time Management Blueprint Library

**C++ Source:**

- **Module**: TimeManagement
- **File**: TimeManagementBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_frame_number_frame_number

X.add_frame_number_frame_number(a, b) -> FrameNumber
Addition (FrameNumber A + FrameNumber B)

Args:
    a (FrameNumber): 
    b (FrameNumber): 

Returns:
    FrameNumber:

#### add_frame_number_integer

X.add_frame_number_integer(a, b) -> FrameNumber
Addition (FrameNumber A + int B)

Args:
    a (FrameNumber): 
    b (int32): 

Returns:
    FrameNumber:

#### conv_frame_rate_to_interval

X.conv_frame_rate_to_interval(frame_rate) -> float
Converts a FrameRate to an interval float representing the frame time in seconds ie: 1/30 returns 0.0333333

Args:
    frame_rate (FrameRate): 

Returns:
    float:

#### conv_frame_rate_to_seconds

X.conv_frame_rate_to_seconds(frame_rate) -> float
Conv Frame Rate to Seconds
deprecated: FrameRateToInterval replaces this function, which returns the expected result of seconds per frame, rather than (incorrectly) frames per second.

Args:
    frame_rate (FrameRate): 

Returns:
    float:

#### conv_qualified_frame_time_to_seconds

X.conv_qualified_frame_time_to_seconds(frame_time) -> float
Converts an QualifiedFrameTime to seconds.

Args:
    frame_time (QualifiedTime): 

Returns:
    float:

#### conv_timecode_to_string

X.conv_timecode_to_string(timecode, force_sign_display=False) -> str
Converts an Timecode to a string (hh:mm:ss:ff). If bForceSignDisplay then the number sign will always be prepended instead of just when expressing a negative time.

Args:
    timecode (Timecode): 
    force_sign_display (bool): 

Returns:
    str:

#### divide_frame_number_integer

X.divide_frame_number_integer(a, b) -> FrameNumber
Divide (FrameNumber A / B)

Args:
    a (FrameNumber): 
    b (int32): 

Returns:
    FrameNumber:

#### frame_number_to_integer

X.frame_number_to_integer(frame_number) -> int32
Converts a FrameNumber to an int32 for use in functions that take int32 frame counts for convenience.

Args:
    frame_number (FrameNumber): 

Returns:
    int32:

#### get_timecode

X.get_timecode() -> Timecode
Get the current timecode of the engine.

Returns:
    Timecode:

#### get_timecode_frame_rate

X.get_timecode_frame_rate() -> FrameRate
Gets the current timecode frame rate.

Returns:
    FrameRate:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_valid_framerate

X.is_valid_framerate(frame_rate) -> bool
Verifies that this is a valid framerate with a non-zero denominator.

Args:
    frame_rate (FrameRate): 

Returns:
    bool:

#### is_valid_multiple_of

X.is_valid_multiple_of(frame_rate, other_framerate) -> bool
Checks if this framerate is an even multiple of another framerate, ie: 60 is a multiple of 30, but 59.94 is not.

Args:
    frame_rate (FrameRate): 
    other_framerate (FrameRate): 

Returns:
    bool:

#### multiply_frame_number_integer

X.multiply_frame_number_integer(a, b) -> FrameNumber
Multiply (FrameNumber A * B)

Args:
    a (FrameNumber): 
    b (int32): 

Returns:
    FrameNumber:

#### multiply_seconds_frame_rate

X.multiply_seconds_frame_rate(time_in_seconds, frame_rate) -> FrameTime
Multiplies a value in seconds against a FrameRate to get a new FrameTime.

Args:
    time_in_seconds (float): 
    frame_rate (FrameRate): 

Returns:
    FrameTime:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### snap_frame_time_to_rate

X.snap_frame_time_to_rate(source_time, source_rate, snap_to_rate) -> FrameTime
Snaps the given SourceTime to the nearest frame in the specified Destination Framerate. Useful for determining the nearest frame for another resolution. Returns the frame time in the destination frame rate.

Args:
    source_time (FrameTime): 
    source_rate (FrameRate): 
    snap_to_rate (FrameRate): 

Returns:
    FrameTime:

#### subtract_frame_number_frame_number

X.subtract_frame_number_frame_number(a, b) -> FrameNumber
Subtraction (FrameNumber A - FrameNumber B)

Args:
    a (FrameNumber): 
    b (FrameNumber): 

Returns:
    FrameNumber:

#### subtract_frame_number_integer

X.subtract_frame_number_integer(a, b) -> FrameNumber
Subtraction (FrameNumber A - int B)

Args:
    a (FrameNumber): 
    b (int32): 

Returns:
    FrameNumber:

#### transform_time

X.transform_time(source_time, source_rate, destination_rate) -> FrameTime
Converts the specified time from one framerate to another framerate. This is useful for converting between tick resolution and display rate.

Args:
    source_time (FrameTime): 
    source_rate (FrameRate): 
    destination_rate (FrameRate): 

Returns:
    FrameTime:


---

## TraceUtilLibrary

Trace Util Library

**C++ Source:**

- **Plugin**: TraceUtilities
- **Module**: TraceUtilities
- **File**: TraceUtilLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_all_channels

X.get_all_channels() -> Array[str]
Get All Channels

Returns:
    Array[str]:

#### get_enabled_channels

X.get_enabled_channels() -> Array[str]
Get Enabled Channels

Returns:
    Array[str]:

#### is_channel_enabled

X.is_channel_enabled(channel_name) -> bool
Is Channel Enabled

Args:
    channel_name (str): 

Returns:
    bool:

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### is_tracing

X.is_tracing() -> bool
Is Tracing

Returns:
    bool:

#### pause_tracing

X.pause_tracing() -> bool
Pause Tracing

Returns:
    bool:

#### resume_tracing

X.resume_tracing() -> bool
Resume Tracing

Returns:
    bool:

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called

#### start_trace_send_to

X.start_trace_send_to(target, channels) -> bool
Start Trace Send To

Args:
    target (str): 
    channels (Array[str]): 

Returns:
    bool:

#### start_trace_to_file

X.start_trace_to_file(file_name, channels) -> bool
Start Trace to File

Args:
    file_name (str): 
    channels (Array[str]): 

Returns:
    bool:

#### stop_tracing

X.stop_tracing() -> bool
Stop Tracing

Returns:
    bool:

#### toggle_channel

X.toggle_channel(channel_name, enabled) -> bool
Toggle Channel

Args:
    channel_name (str): 
    enabled (bool): 

Returns:
    bool:

#### trace_bookmark

X.trace_bookmark(name) -> None
Traces a bookmark with specified name.

Args:
    name (str):

#### trace_mark_region_end

X.trace_mark_region_end(name) -> None
Traces an end event for a region with specified name.

Args:
    name (str):

#### trace_mark_region_start

X.trace_mark_region_start(name) -> None
Traces a begin event for a region with specified name.

Args:
    name (str):


---

## TurnBasedLibrary

Library of synchronous achievement calls

**C++ Source:**

- **Plugin**: OnlineSubsystemUtils
- **Module**: OnlineSubsystemUtils
- **File**: TurnBasedBlueprintLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### get_is_my_turn

X.get_is_my_turn(world_context_object, player_controller, match_id) -> bool
out

Args:
    world_context_object (Object): 
    player_controller (PlayerController): 
    match_id (str): 

Returns:
    bool: 

    is_my_turn (bool):

#### get_my_player_index

X.get_my_player_index(world_context_object, player_controller, match_id) -> int32
out

Args:
    world_context_object (Object): 
    player_controller (PlayerController): 
    match_id (str): 

Returns:
    int32: 

    player_index (int32):

#### get_player_display_name

X.get_player_display_name(world_context_object, player_controller, match_id, player_index) -> str
out

Args:
    world_context_object (Object): 
    player_controller (PlayerController): 
    match_id (str): 
    player_index (int32): 

Returns:
    str: 

    player_display_name (str):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### register_turn_based_match_interface_object

X.register_turn_based_match_interface_object(world_context_object, player_controller, object) -> None
Register Turn Based Match Interface Object

Args:
    world_context_object (Object): 
    player_controller (PlayerController): 
    object (Object):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## ViewportStatsSubsystem

The Viewport Stats Subsystem offers the ability to add messages to the current
viewport such as "LIGHTING NEEDS TO BE REBUILT" and "BLUEPRINT COMPILE ERROR".

Example usage:

     if (UViewportStatsSubsystem* ViewportSubsystem = GetWorld()->GetSubsystem<UViewportStatsSubsystem>())
     {
             // Bind a member function delegate to the subsystem...
             FViewportDisplayCallback Callback;
             Callback.BindDynamic(this, &UCustomClass::DisplayViewportMessage);
             ViewportSubsystem->AddDisplayDelegate(Callback);

             // ... or use inline lambda functions
             ViewportSubsystem->AddDisplayDelegate([](FText& OutText, FLinearColor& OutColor)
             {
                     // Some kind of state management
                     OutText = NSLOCTEXT("FooNamespace", "Blarg", "Display message here");
                     OutColor = FLinearColor::Red;
                     return bShouldDisplay;
             });
     }

**C++ Source:**

- **Module**: Engine
- **File**: ViewportStatsSubsystem.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### add_display_delegate

x.add_display_delegate(delegate) -> int32
Add a dynamic delegate to the display subsystem.

Args:
    delegate (ViewportDisplayCallback): 

Returns:
    int32:

#### add_timed_display

x.add_timed_display(text, color=[1.000000, 1.000000, 1.000000, 1.000000], duration=0.000000, display_offset=[0.000000, 0.000000]) -> None
Add a message to be displayed on the viewport of this world

Args:
    text (Text): The text to be displayed
    color (LinearColor): Color of the text to be displayed
    duration (float): How long the text will be on screen, if 0 then it will stay indefinitely
    display_offset (Vector2D): A position offset that the message should use when displayed.

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### remove_display_delegate

x.remove_display_delegate(index_to_remove) -> None
Remove a callback function from the display subsystem

Args:
    index_to_remove (int32): The index in the DisplayDelegates array to remove. This is the value returned from AddDisplayDelegate.

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## VisualLoggerLibrary

Visual Logger Kismet Library

**C++ Source:**

- **Module**: Engine
- **File**: VisualLoggerKismetLibrary.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### enable_recording

X.enable_recording(enabled) -> None
Enable Recording

Args:
    enabled (bool):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### log_box

X.log_box(world_context_object, box_shape, text, object_color=[0.000000, 0.000000, 1.000000, 1.000000], log_category="VisLogBP", add_to_message_log=False) -> None
Logs box shape - recording for Visual Logs has to be enabled to record this data

Args:
    world_context_object (Object): 
    box_shape (Box): 
    text (str): 
    object_color (LinearColor): 
    log_category (Name): 
    add_to_message_log (bool):

#### log_location

X.log_location(world_context_object, location, text, object_color=[0.000000, 0.000000, 1.000000, 1.000000], radius=10.000000, log_category="VisLogBP", add_to_message_log=False) -> None
Logs location as sphere with given radius - recording for Visual Logs has to be enabled to record this data

Args:
    world_context_object (Object): 
    location (Vector): 
    text (str): 
    object_color (LinearColor): 
    radius (float): 
    log_category (Name): 
    add_to_message_log (bool):

#### log_segment

X.log_segment(world_context_object, segment_start, segment_end, text, object_color=[0.000000, 0.000000, 1.000000, 1.000000], thickness=0.000000, category_name="VisLogBP", add_to_message_log=False) -> None
Log Segment

Args:
    world_context_object (Object): 
    segment_start (Vector): 
    segment_end (Vector): 
    text (str): 
    object_color (LinearColor): 
    thickness (float): 
    category_name (Name): 
    add_to_message_log (bool):

#### log_text

X.log_text(world_context_object, text, log_category="VisLogBP", add_to_message_log=False) -> None
Logs simple text string with Visual Logger - recording for Visual Logs has to be enabled to record this data

Args:
    world_context_object (Object): 
    text (str): 
    log_category (Name): 
    add_to_message_log (bool):

#### redirect_vislog

X.redirect_vislog(source_owner, destination_owner) -> None
Makes SourceOwner log to DestinationOwner's vislog

Args:
    source_owner (Object): 
    destination_owner (Object):

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---

## WorldPartitionDestructibleInHLODSupportLibrary

World Partition Destructible in HLODSupport Library

**C++ Source:**

- **Module**: Engine
- **File**: HLODDestruction.h

### Members

#### acquire_editor_element_handle

x.acquire_editor_element_handle(allow_create=True) -> ScriptTypedElementHandle
K2 Acquire Editor Object Element Handle

Args:
    allow_create (bool): 

Returns:
    ScriptTypedElementHandle:

#### damage_in_hlod

X.damage_in_hlod(destructible_in_hlod, damage_percent) -> None
Damage in HLOD

Args:
    destructible_in_hlod (WorldPartitionDestructibleInHLODInterface): 
    damage_percent (float):

#### destroy_in_hlod

X.destroy_in_hlod(destructible_in_hlod) -> None
Destroy in HLOD

Args:
    destructible_in_hlod (WorldPartitionDestructibleInHLODInterface):

#### is_package_external

is_package_external(self) -> bool -- returns true if this instance has a different package than its outer's package

#### set_editor_properties

set_editor_properties(self, properties: Mapping[str, object]) -> None -- set the value of any properties visible to the editor (from a name->value dict), ensuring that the pre/post change notifications are called


---
