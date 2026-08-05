# Reference

# hou package

_Kind: unknown_



Module containing all the sub-modules, classes, and functions to access Houdini.

## API 

## Animation 

- [hou.AnimBar](AnimBar.html)

  The animation toolbar lives above the playbar or at the bottom of the
  animation editor, and consists of simple slider tools for easily manipulating animation curves.
- [hou.BaseKeyframe](BaseKeyframe.html)

  Abstract base class for all keyframe class.
- [hou.Bookmark](Bookmark.html)

  Represents a bookmark.
- [hou.Keyframe](Keyframe.html)

  Class representing the default keyframe type, a numerical keyframe.
- [hou.StringKeyframe](StringKeyframe.html)
- [hou.addAnimationLayer()](addAnimationLayer.html)

  Adds an Animation Layer to an existing Animation Layer Mixer.
- [hou.anim](anim.html)

  Module which contains functions for working with animation utilities.
- [hou.animBarToolSize](animBarToolSize.html)

  Enumeration of values for the size options for Animation Toolbar tools.
- [hou.bookmarkEvent](bookmarkEvent.html)

  Enumeration of the bookmark events that can be handled by callback functions.
- [hou.clipInfo()](clipInfo.html)
- [hou.convertClipData()](convertClipData.html)
- [hou.convertKeyframesToClipData()](convertKeyframesToClipData.html)
- [hou.createAnimationClip()](createAnimationClip.html)

  Creates an Animation Clip Mixer from the parameters in the Channel List.
- [hou.createAnimationLayers()](createAnimationLayers.html)

  Creates an Animation Layer Mixer from the parameters in the Channel List.
- [hou.createApexRootNode()](createApexRootNode.html)

  Creates a new APEX session graph and returns its root node.
- [hou.ik](ik/index.html)

  Module containing functions related to inverse kinematics.
- [hou.removeAnimationLayer()](removeAnimationLayer.html)

  Removes an Animation Layer from an existing Animation Layer Mixer.
- [hou.segmentType](segmentType.html)

  Enumeration of values for segment types used by channel primitives.
- [hou.slopeMode](slopeMode.html)

  Enumeration of values for default Slope Mode when inserting new keys into a channel.

## apex 

- [hou.ApexNode](ApexNode.html)

  Represents an APEX node.
- [hou.apexNodeBySessionId()](apexNodeBySessionId.html)

  Given an APEX node’s session ID, return an ApexNode object.
  Returns None if the ID does not correspond to a valid APEX node
  (e.g. if the node was deleted).
- [hou.apexNodeConnectionBySessionId()](apexNodeConnectionBySessionId.html)

  Given an APEX wire’s session ID, return an ApexNodeConnection object.
  Returns None if the ID does not correspond to a valid APEX wire connection
  (e.g. if the wire was deleted).
- [hou.apexStickyNoteBySessionId()](apexStickyNoteBySessionId.html)

  Given an APEX node’s session ID, return an ApexStickyNote object.
  Returns None if the ID does not correspond to a valid APEX sticky note
  (e.g. if the note was deleted).

## Digital assets 

- [hou.HDADefinition](HDADefinition.html)

  Represents the definition of a houdini digital asset (HDA).
- [hou.HDAModule](HDAModule.html)

  User-defined Python module containing functions, classes, and constants
  that are stored with and accessed from a digital asset.
- [hou.HDAOptions](HDAOptions.html)

  Stores miscellaneous options about a houdini digital asset (HDA).
- [hou.HDASection](HDASection.html)

  Represents a section of data stored along with a digital asset.
- [hou.HDAViewerHandleModule](HDAViewerHandleModule.html)

  User-defined Python module containing the implementation and registration code
  of a python viewer handle stored in a digital asset.
- [hou.HDAViewerStateModule](HDAViewerStateModule.html)

  User-defined Python module containing the implementation and registration code
  of a python viewer state stored in a digital asset.
- [hou.hda](hda.html)

  Module containing functions related to Houdini Digital Assets.
- [hou.hdaDefinition()](hdaDefinition_.html)

  Given a node type category, operator name and digital asset library path, return an HDADefinition object. Return None if no such installed digital asset definition matches the arguments.
- [hou.hdaEventType](hdaEventType.html)

  Enumeration of types of events that can happen for digital asset libraries.
- [hou.hdaLicenseType](hdaLicenseType.html)

  Enumeration of digital asset license permission levels.

## Channels 

- [hou.ChannelEditorPane](ChannelEditorPane.html)
- [hou.ChannelGraph](ChannelGraph.html)
- [hou.ChannelGraphSelection](ChannelGraphSelection.html)

  A copy of an Animation Editor Graph Selection.
- [hou.ChannelList](ChannelList.html)

  A copy of a list of channels from Channel List or Animation Editor.
- [hou.ChopNode](ChopNode.html)

  Class representing a CHOP node.
- [hou.Clip](Clip.html)

  Class representing an animation clip.
- [hou.Track](Track.html)
- [hou.bezier()](bezier.html)

  Evaluate a Bezier interpolation spline for an animated parameter
  using the left keyframe’s outgoing value, tangent, and acceleration and
  the right keyframe’s incoming value, tangent, and acceleration.
- [hou.commitPendingKeyframes()](commitPendingKeyframes.html)
- [hou.constant()](constant.html)

  Evaluate an animation function for an animated parameter. The return
  value is always the left keyframe’s outgoing value.
- [hou.cubic()](cubic.html)

  Smooth curve between the left keyframe’s outgoing slope and the
  right’s incoming slope.
- [hou.cycle()](cycle.html)

  Repeats the motion between two times.
- [hou.cycleoffset()](cycleoffset.html)

  Repeats the motion
  between two frames, lining up the first repeated value with the left
  keyframe’s value.
- [hou.cycleoffsett()](cycleoffsett.html)

  Repeats the motion
  between two times, lining up the repeated values with the left
  keyframe’s value.
- [hou.cyclet()](cyclet.html)

  Repeats the motion between two times.
- [hou.ease()](ease.html)

  Interpolates
  between the left keyframe’s outgoing value and the right keyframe’s
  incoming value.
- [hou.easein()](easein.html)

  Interpolates
  between the left keyframe’s outgoing value and the right keyframe’s
  incoming value.
- [hou.easeinp()](easeinp.html)

  Interpolates
  between the values of two keyframes.
- [hou.easeout()](easeout.html)

  Interpolates
  between the left keyframe’s outgoing value and the right keyframe’s
  incoming value.
- [hou.easeoutp()](easeoutp.html)

  Interpolates
  between the values of two keyframes.
- [hou.easep()](easep.html)

  Interpolates
  between the values of two keyframes.
- [hou.linear()](linear.html)

  Linearly
  interpolates between the left keyframe’s outgoing value and the right
  keyframe’s incoming value.
- [hou.match()](match.html)

  Creates a smooth
  curve between the left keyframe’s incoming slope and
  the right keyframe’s outgoing slope.
- [hou.matchin()](matchin.html)

  Creates a straight
  line from the left keyframe’s incoming value, matching the left
  keyframe’s incoming slope.
- [hou.matchout()](matchout.html)

  Creates a straight
  line from the right keyframe’s outgoing value, matching the right
  keyframe’s outgoing slope.
- [hou.qlinear()](qlinear.html)

  Linearly
  interpolates between keyframes using quaternions.
- [hou.quintic()](quintic.html)

  Evaluate an interpolation function for an animated parameter that
  gives a smooth curve between the left keyframe’s outgoing value and the
  right keyframe’s incoming value, using the left’s outgoing slope and
  acceleration and the right’s incoming slope and acceleration.
- [hou.repeat()](repeat.html)

  Repeats the motion between two times.
- [hou.repeatt()](repeatt.html)

  Repeats the motion between two times.
- [hou.spline()](spline.html)

  Fits a spline through consecutive keyframe values.
- [hou.vmatch()](vmatch.html)

  Matches the incoming and outgoing values and slopes.
- [hou.vmatchin()](vmatchin.html)

  Matches the left
  keyframe’s incoming slope.
- [hou.vmatchout()](vmatchout.html)

  Matches the right
  keyframe’s outgoing slope.

## Cooking 

- [hou.setUpdateMode()](setUpdateMode.html)

  Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
  displayed in the status bar.
- [hou.updateMode](updateMode.html)

  Enumeration of interface update modes.
- [hou.updateModeSetting()](updateModeSetting.html)

  Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
  displayed in the status bar.

## Crowds 

- [hou.Agent](Agent.html)

  An agent primitive.
- [hou.AgentClip](AgentClip.html)

  An agent’s animation clip.
- [hou.AgentDefinition](AgentDefinition.html)

  The shared data for an agent primitive.
- [hou.AgentLayer](AgentLayer.html)

  An agent’s layer.
- [hou.AgentMetadata](AgentMetadata.html)

  Stores metadata in an agent definition.
- [hou.AgentRig](AgentRig.html)

  The rig of an agent primitive.
- [hou.AgentShape](AgentShape.html)

  An agent’s shape.
- [hou.AgentShapeBinding](AgentShapeBinding.html)

  A shape binding in an agent’s layer.
- [hou.AgentShapeDeformer](AgentShapeDeformer.html)

  A deformer for agent shapes.
- [hou.AgentShapeLibrary](AgentShapeLibrary.html)

  The shape library of an agent primitive.
- [hou.AgentTransformGroup](AgentTransformGroup.html)

  A group of transforms and channels in an agent’s rig.
- [hou.agentShapeDeformerType](agentShapeDeformerType.html)

  Enumeration of agent shape deformer types.
- [hou.crowds](crowds.html)

  Crowd-related functions.

## Dynamics 

- [hou.DopData](DopData.html)

  A piece of data stored inside a DOP network’s simulation.
- [hou.DopNode](DopNode.html)

  Represents a dynamics node.
- [hou.DopObject](DopObject.html)

  A type of DOP data that contains an object in the simulation.
- [hou.DopRecord](DopRecord.html)

  A table of values stored inside a DopData.
- [hou.DopRelationship](DopRelationship.html)

  A type of DOP data that stores which DOP objects affect one another.
- [hou.DopSimulation](DopSimulation.html)

  A dynamics simulation contained inside a DOP network node.
- [hou.currentDopNet()](currentDopNet.html)

  Returns the DOP Network node set as the current simulation in the UI.
- [hou.dop](dop.html)

  DOP related functions.
- [hou.fieldType](fieldType.html)

  Enumeration of field types.
- [hou.setCurrentDopNet()](setCurrentDopNet.html)
- [hou.setSimulationEnabled()](setSimulationEnabled.html)
- [hou.simulationEnabled()](simulationEnabled.html)

## Exceptions 

- [hou.Error](Error.html)

  Base class for all exceptions in the hou module.
- [hou.GeometryPermissionError](GeometryPermissionError.html)

  Raised if you try to modify SOP geometry from outside of a Python SOP.
- [hou.HandleNotRegistered](HandleNotRegistered.html)

  Raised if you try to use a custom handle that is not registered with the system.
- [hou.InitScriptFailed](InitScriptFailed.html)
- [hou.InvalidGeometry](InvalidGeometry.html)

  Exception raised when you try to access a reference to SOP Geometry that has since failed to cook.
- [hou.InvalidInput](InvalidInput.html)

  Raised if you try to set a node’s input to something invalid.
- [hou.InvalidNodeType](InvalidNodeType.html)

  Raised if you try to call a method on a Node that doesn’t support it.
- [hou.InvalidOutput](InvalidOutput.html)

  Raised if you try to set a node’s output to something invalid.
- [hou.InvalidSize](InvalidSize.html)

  Raised when you pass a sequence of the wrong length to a function.
- [hou.KeyframeValueNotSet](KeyframeValueNotSet.html)
- [hou.LicenseError](LicenseError.html)

  Raised when a licensing error occurs. For instance when trying to access a feature or component without the appropriate license.
- [hou.LoadWarning](LoadWarning.html)

  Exception class for when loading a hip file in Houdini generates warnings.
- [hou.MatchDefinitionError](MatchDefinitionError.html)
- [hou.NameConflict](NameConflict.html)

  Exception raised when a name conflict is detected during an operation.
- [hou.NodeError](NodeError.html)

  Raise this exception in a Python node to signal that the node is in error.
- [hou.NodeWarning](NodeWarning.html)

  Raise this exception in a Python node to signal that the node has a warning.
- [hou.NotAvailable](NotAvailable.html)

  Raised when you try to call an API function/method that is not available.
- [hou.ObjectWasDeleted](ObjectWasDeleted.html)

  Raised when you try to access a reference to an object that has since been deleted.
- [hou.OperationFailed](OperationFailed.html)

  Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.
- [hou.OperationInterrupted](OperationInterrupted.html)
- [hou.PermissionError](PermissionError.html)
- [hou.StateNotRegistered](StateNotRegistered.html)

  Raised if you try to unregister a Python state that was never registered.
- [hou.SystemExit](SystemExit.html)
- [hou.TypeConflict](TypeConflict.html)

  Raised if a type conflict occurs during an operation. For instance, type conflicts may occur during the registration of a python state or python handle.
- [hou.assertTrue()](assertTrue.html)

  Given a truthy condition, if the condition is False then raise an
  AssertionError. If the condition is True, then do nothing.

## File I/O 

- [hou.fileReferences()](fileReferences.html)
- [hou.findDirectories()](findDirectories.html)

  Search the Houdini path for the specified directory, returning a tuple of
  all the matches. The directory name specified should be relative to the
  Houdini directory.
- [hou.findDirectory()](findDirectory.html)

  Search the Houdini path for a specified directory, returning the first
  match found. The directory name specified should be relative to the Houdini
  directory.
- [hou.findFile()](findFile.html)

  Search the Houdini path for a specified file, returning the first match
  found. The filename specified should be relative to the Houdini directory.
- [hou.findFiles()](findFiles.html)

  Search the Houdini path for the specified file, returning a tuple of all
  the matches. The filename specified should be relative to the Houdini
  directory.
- [hou.findFilesWithExtension()](findFilesWithExtension.html)

  Search the Houdini path for files with a particular extension,
  returning a tuple of all the matches. A subdirectory can also be optionally
  provided which is appended to each entry in the Houdini path before looking
  for files.
- [hou.homeHoudiniDirectory()](homeHoudiniDirectory.html)

  Return the path to the Houdini directory in your $HOME directory.
- [hou.houdiniPath()](houdiniPath.html)

  Return the contents of the Houdini path as a tuple of strings.
- [hou.loadCPIODataFromString()](loadCPIODataFromString.html)

  Given a binary string containing data in CPIO data
  format, decode the data and return a sequence of (name, value) pairs
  representing the data.
- [hou.loadIndexDataFromFile()](loadIndexDataFromFile.html)

  Given a file containing data in index data format, decode the data
  and return a dictionary representing the data.
- [hou.loadIndexDataFromString()](loadIndexDataFromString.html)

  Given a binary string containing data in index data
  format, decode the data and return a dictionary representing the data.
- [hou.readBinaryFile()](readBinaryFile.html)

  Read a binary file, returning the contents in a bytes object. Supports regular files,
  opdef: and oplib: paths, and http URLs.
- [hou.readFile()](readFile.html)

  Read a file, returning the contents in a string. Supports regular files,
  opdef: and oplib: paths, and http URLs.
- [hou.saveCPIODataToString()](saveCPIODataToString.html)

  Given a sequence of (name, value) string tuples, encode that data into a
  string in CPIO format.
- [hou.saveIndexDataToFile()](saveIndexDataToFile.html)

  Given a dictionary mapping strings to strings, encode that data in index
  data format and save it into a file.
- [hou.saveIndexDataToString()](saveIndexDataToString.html)

  Given a dictionary mapping strings to strings, encode that data into a
  string in index data format.

## General 

- [hou.EnumValue](EnumValue.html)

  This class is the base class for an enumeration value. It cannot be
  instanced and is not meant to be used directly by the user.
- [hou.InterruptableOperation](InterruptableOperation.html)

  Use this class to turn any Python code block into an interruptable operation.
- [hou.RedrawBlock](RedrawBlock.html)

  Use this class to collect multiple redraws for any Python code block and only redraw once.
- [hou.UndosDisabler](UndosDisabler.html)

  Use this class to disable undos within a Python code block.
- [hou.UndosGroup](UndosGroup.html)

  Used to group all undos within a Python code block into a single action.
- [hou.allowEnvironmentToOverwriteVariable()](allowEnvironmentToOverwriteVariable.html)

  Allow (or disallow) an environment variable to overwrite the value of a
  global variable saved in a hip file.
- [hou.almostEqual()](almostEqual.html)

  Compares two numbers and returns True if they are almost equal in terms
  of how far apart they are when represented as floating point numbers.
- [hou.appendSessionModuleSource()](appendSessionModuleSource.html)

  Appends the given source code to the hou.session module. The appended
  code is made available immediately. You do not have to re-import hou.session.
- [hou.applicationCompilationDate()](applicationCompilationDate.html)

  Returns the application’s compilation date.
- [hou.applicationName()](applicationName.html)

  Returns the application name.
- [hou.applicationPlatformInfo()](applicationPlatformInfo.html)

  Returns a string containing information about the system that compiled
  this version of Houdini.
- [hou.applicationVersion()](applicationVersion.html)

  Returns the application’s version number as a tuple of integers –
  (major\_version, minor\_version, build\_version).
- [hou.applicationVersionString()](applicationVersionString.html)

  Returns the application’s version number as a string.
- [hou.audio](audio.html)

  Functions related to playing audio using Houdini’s playbar.
- [hou.chopExportConflictResolutionPattern()](chopExportConflictResolutionPattern.html)

  Returns a CHOP node path pattern to take precedence when exporting to
  the same channel.
- [hou.clone.Connection](clone/Connection.html)

  Represents a connection to a clone process.
- [hou.clone.addConnectionChangeCallback()](clone/addConnectionChangeCallback.html)

  Registers a callback method to be run any time a is modified.
- [hou.clone.addImageChangeCallback()](clone/addImageChangeCallback.html)

  Registers a callback method to be run any time a receives a new image.
- [hou.clone.clone()](clone/clone.html)

  Return a specific object.
- [hou.clone.clones()](clone/clones.html)

  Return a tuple of all objects.
- [hou.clone.connectionChangeCallbacks()](clone/connectionChangeCallbacks.html)

  Return a tuple of all registered connection change callbacks.
- [hou.clone.createClone()](clone/createClone.html)

  Creates a new object.
- [hou.clone.deleteClone()](clone/deleteClone.html)

  Deletes a .
- [hou.clone.deleteDisconnectedClones()](clone/deleteDisconnectedClones.html)

  Deletes all disconnected .
- [hou.clone.imageChangeCallbacks()](clone/imageChangeCallbacks.html)

  Return a tuple of all registered image change callbacks.
- [hou.clone.isRunningAsClone()](clone/isRunningAsClone.html)

  Return whether the current process is operating as a clone process.
- [hou.clone.removeAllConnectionChangeCallbacks()](clone/removeAllConnectionChangeCallbacks.html)

  Deregister all connection change callback methods.
- [hou.clone.removeAllImageChangeCallbacks()](clone/removeAllImageChangeCallbacks.html)

  Deregister all image change callback methods.
- [hou.clone.removeConnectionChangeCallback()](clone/removeConnectionChangeCallback.html)

  Deregisters a specific connection change callback method.
- [hou.clone.removeImageChangeCallback()](clone/removeImageChangeCallback.html)

  Deregisters a specific image change callback method.
- [hou.clone.runAsClone()](clone/runAsClone.html)

  Causes the current process to operate as a clone process.
- [hou.exit()](exit.html)

  Exits Houdini, returning the exit code to the operating system. If
  suppress\_save\_prompt is false, this function asks the user if he/she
  wants to save. If the user presses Cancel, the exit will be canceled
  and the next statement will execute.
- [hou.fs](fs/index.html)

  Module containing file system utilities, modeled off Python’s pathlib .
- [hou.hdkAPIVersion()](hdkAPIVersion.html)

  Returns the HDK API version number.
- [hou.hipFile](hipFile.html)

  Functions for working with the current scene (.hip) file.
- [hou.hipFileEventType](hipFileEventType.html)

  Enumeration of the hip file event types that can be handled by callback functions.
- [hou.hmath](hmath.html)

  Houdini and 3D related math functions.
- [hou.hotkeys](hotkeys.html)

  Module containing hotkey related functions.
- [hou.isApprentice()](isApprentice.html)

  Return whether the application is an apprentice (non-commercial) version.
- [hou.licenseCategory()](licenseCategory.html)

  Return the category of license (Commercial, Apprentice, ApprenticeHD, etc.)
  in use.
- [hou.licenseCategoryType](licenseCategoryType.html)

  Enumeration of license category values.
- [hou.logging](logging/index.html)

  Module containing functions and classes for logging warnings and errors.
- [hou.machineName()](machineName.html)

  Returns the name of the computer used with this Houdini session.
- [hou.maxThreads()](maxThreads.html)

  Returns the number of threads used for processing.
- [hou.numericData](numericData.html)

  Enumeration of numeric value types.
- [hou.patternMatch()](patternMatch.html)
- [hou.releaseLicense()](releaseLicense.html)

  Release the currently held Houdini license.
- [hou.saveMode](saveMode.html)

  Enumeration of hip file save modes.
- [hou.scaleFromMKS()](scaleFromMKS.html)

  Returns the scale factor from Meters-Kilograms-Seconds units into
  the Houdini session’s current units.
- [hou.scaleToMKS()](scaleToMKS.html)

  Returns the scale factor from Meters-Kilograms-Seconds units into
  the Houdini session’s current units.
- [hou.session](session.html)

  This module is used to define custom classes, functions and
  variables that can be called from within the current Houdini session. The
  contents of this module are saved into the .hip file.
- [hou.sessionModuleSource()](sessionModuleSource.html)

  Returns the contents of the hou.session module.
- [hou.setChopExportConflictResolutionPattern()](setChopExportConflictResolutionPattern.html)

  Sets a CHOP node path pattern to take precedence when exporting to
  the same channel.
- [hou.setMaxThreads()](setMaxThreads.html)

  Sets the maximum number of threads to use for multi-processing.
- [hou.setSessionModuleSource()](setSessionModuleSource.html)

  Sets the contents of the hou.session module. The new contents is
  made available immediately. You do not have to re-import hou.session.
- [hou.startHoudiniEngineDebugger()](startHoudiniEngineDebugger.html)

  Starts a Houdini Engine debugging session in Houdini if no session is
  currently active
- [hou.thirdPartyLibraryVersions()](thirdPartyLibraryVersions.html)

  Returns a dictionary describing the version of each third-party library used by Houdini.
- [hou.updateProgressAndCheckForInterrupt()](updateProgressAndCheckForInterrupt.html)

  Deprecated: Use InterruptableOperation.
- [hou.userName()](userName.html)

  Returns the user name for the current Houdini session.
- [hou.vdbVersionInfo()](vdbVersionInfo.html)

  Returns a dictionary about the version of VDB built into
  Houdini.
- [hou.videoEncoders()](videoEncoders.html)

  Returns the video encoders that are registered with a given driver and
  optionally, which encoders are available on the current platform and license
  type.

## Geometry 

- [hou.Attrib](Attrib.html)

  This class stores information about a Geometry attribute.
- [hou.AttribDataId](AttribDataId.html)

  Used for detecting when contents of geometry have changed
- [hou.ChannelPrim](ChannelPrim.html)

  A ChannelPrim is a geometry primitive (Prim object) which stores channel data.
- [hou.CopNode](CopNode.html)

  Represents a compositing node.
- [hou.Edge](Edge.html)

  Each Edge object resides inside a Geometry object and stores an
  edge. Edges are reprsented as pairs of points.
- [hou.EdgeGroup](EdgeGroup.html)

  A named group of edges inside a Geometry object.
- [hou.Face](Face.html)

  A Face is a kind of geometry primitive (Prim object) that contains a
  sequence of vertices (Vertex objects). How these vertices are used depends on
  the type of face; polygons, for example, use the vertices to define the
  edges of the polygon, while NURBS curves use them as control points.
- [hou.Geometry](Geometry.html)

  A Geometry object contains the points and primitives that define a 3D geometric shape. For example, each SOP node in Houdini generates a single Geometry object.
- [hou.GeometryDelta](GeometryDelta.html)

  Geometry delta provides access to the geometry differences (deltas) stored by some Geometry nodes such as the edit SOP.
- [hou.GeometryRayCache](GeometryRayCache.html)

  Geometry Ray Cache allows caching of ray-intersection structures.
- [hou.IndexPairPropertyTable](IndexPairPropertyTable.html)

  Describes properties of an index pair attribute.
- [hou.PackedFragment](PackedFragment.html)

  A packed fragment primitive.
- [hou.PackedGeometry](PackedGeometry.html)

  A packed geometry primitive.
- [hou.PackedPrim](PackedPrim.html)

  A packed primitive.
- [hou.Point](Point.html)

  Represents a point on a geometry primitive, such as a polygon or NURBS surface.
- [hou.PointGroup](PointGroup.html)

  A named group of points inside a Geometry object.
- [hou.Polygon](Polygon.html)

  A Polygon is a kind of Face whose vertices are connected via straight
  lines.
- [hou.Prim](Prim.html)

  Each Prim resides inside a Geometry object and stores some sort of 3D
  geometric primitive, like a polygon, a NURBS curve, or a volume. Each
  primitive usually contains a set of Vertex objects, each of which references a
  Point object.
- [hou.PrimGroup](PrimGroup.html)

  A named group of primitives inside a Geometry object.
- [hou.Quadric](Quadric.html)

  A Quadric is a kind of geometry primitive (Prim object) that represents a
  3-dimensional surface defined by a quadratic polynomial equation (e.g. a
  sphere or tube).
- [hou.Selection](Selection.html)

  A class that represents a geometry component selection.
- [hou.SopNode](SopNode.html)

  Represents a surface node.
- [hou.SopVerb](SopVerb.html)

  Represents the code of a surface node.
- [hou.Surface](Surface.html)

  A Surface is a kind of geometry primitive (Prim object) that contains a
  two dimensional grid of vertices (Vertex objects). How these vertices are
  used depends on the type of surface: meshes, for example, use the vertices to
  define a quadrilateral mesh, while NURBS surfaces use them as control
  points.
- [hou.VDB](VDB.html)

  A VDB is a kind geometry primitive (Prim object) that stores data in a three
  dimensional grid of voxels.
- [hou.Vertex](Vertex.html)

  Existing inside a Geometry object, a Vertex object is contained in
  exactly one Prim, and references exactly one Point.
- [hou.VertexGroup](VertexGroup.html)

  A named group of vertices inside a Geometry object.
- [hou.Volume](Volume.html)

  A Volume is a kind geometry primitive (Prim object) storing a three
  dimensional array of voxels.
- [hou.attribData](attribData.html)

  Enumeration of attribute data types.
- [hou.attribScope](attribScope.html)

  Enumeration of geometry attribute scope.
- [hou.attribType](attribType.html)

  Enumeration of geometry attribute types.
- [hou.componentLoopType](componentLoopType.html)

  Enumeration of component loop types.
- [hou.geometryType](geometryType.html)

  Enumeration of geometry component types.
- [hou.groupScope](groupScope.html)

  Enumeration of geometry group scope.
- [hou.keyHalf](keyHalf.html)

  Enumeration of the halves of a key, used when setting keyframe data in a Channel Primitive.
- [hou.primType](primType.html)

  Enumeration of primitive types.
- [hou.scaleInheritanceMode](scaleInheritanceMode.html)

  Enumeration of scale inheritance modes for transforms.
- [hou.vdbData](vdbData.html)

  Enumeration of voxel data types.

## Images 

- [hou.CompositorViewer](CompositorViewer.html)

  Minimal class representing a compositing view pane.
- [hou.Cop2Node](Cop2Node.html)

  Represents a compositing node.
- [hou.imageDepth](imageDepth.html)

  Enumeration of image depths (data formats) for representing the pixels in an
  image plane.
- [hou.imageResolution()](imageResolution.html)

  Return the resolution of an image in a file.
- [hou.saveImageDataToFile()](saveImageDataToFile.html)

  Create an image file from color and alpha pixel data.

## Nodes 

- [hou.ApexNodeConnection](ApexNodeConnection.html)

  Represents a connection (wire) between two APEX Nodes.
- [hou.ApexNodeType](ApexNodeType.html)

  Information common to all instances of a type of APEX node.
- [hou.IndirectInput](IndirectInput.html)

  An abstract base class for a network item that can be used as an input to
  nodes in the same network, but which is not a node itself.
- [hou.LopNetwork](LopNetwork.html)

  Represents a lighting node.
- [hou.LopNode](LopNode.html)

  Represents a lighting node.
- [hou.NetworkDot](NetworkDot.html)

  A small dot in a network that allows wires to be routed along specific
  paths without affecting the data passing through them.
- [hou.NetworkItem](NetworkItem.html)

  The base class for all visible elements within a network.
- [hou.NetworkMovableItem](NetworkMovableItem.html)

  The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.
- [hou.Node](Node.html)

  The base class for all abstract nodes in Houdini (OP, APEX, etc.)
- [hou.NodeConnection](NodeConnection.html)

  Represents a connection (wire) between two Nodes.
- [hou.NodeInfoTree](NodeInfoTree.html)

  A tree structure designed to contain information about nodes and the data they generate.
- [hou.NodeType](NodeType.html)

  Information common to all instances of a type of node, such as the parameters.
- [hou.OpIndirectInput](OpIndirectInput.html)

  An abstract base class for an indirect input in an OP network.
- [hou.OpNetworkDot](OpNetworkDot.html)

  A small dot in an OP network that allows wires to be routed along specific
  paths without affecting the data passing through them.
- [hou.OpNode](OpNode.html)

  The base class for all nodes in Houdini (objects, SOPs, COPs, etc.) An instance of this class corresponds to exactly one instance of a node in Houdini.
- [hou.OpNodeConnection](OpNodeConnection.html)

  Represents a connection (wire) between two OP Nodes.
- [hou.OpNodeType](OpNodeType.html)

  Information common to all instances of a type of OP node.
- [hou.OpSubnetIndirectInput](OpSubnetIndirectInput.html)

  A node-like item that appears inside OP subnets and corresponds to the
  node wired into the subnet.
- [hou.SopNodeType](SopNodeType.html)

  This kind of NodeType contains extra attributes specific to SOP nodes.
- [hou.SubnetIndirectInput](SubnetIndirectInput.html)

  A node-like item that appears inside subnets and corresponds to the
  node wired into the subnet.
- [hou.TopNode](TopNode.html)

  Represents a task node.
- [hou.VopNetNode](VopNetNode.html)
- [hou.appearanceChangeType](appearanceChangeType.html)

  Enumeration of types of appearance change events that can happen to nodes.
- [hou.cd()](cd.html)

  Change the current node. Houdini has one current node, analogous to a
  current directory in a file system. If a relative path is given, it is
  relative to the node returned by hou.pwd().
- [hou.clearAllSelected()](clearAllSelected.html)

  Clears the selected state for all nodes, network boxes, and other subclasses
  of hou.NetworkMovableItem in the Houdini session.
- [hou.colorItemType](colorItemType.html)
- [hou.copyNodesTo()](copyNodesTo.html)

  Copy all given nodes to a new place in node hierarchy.
- [hou.copyNodesToClipboard()](copyNodesToClipboard.html)

  Copies a list of nodes to the clipboard.
- [hou.currentSimulation()](currentSimulation.html)
- [hou.defaultColor()](defaultColor.html)

  Return the default color for a particular network element.
- [hou.item()](item.html)

  Given a path string, return a NetworkMovableItem object. Return None if
  the path does not refer to an item.
- [hou.itemBySessionId()](itemBySessionId.html)

  Given an item’s session id and an item type, return a NetworkMovableItem object. Return None if the id does not correspond to a valid item.
- [hou.items()](items.html)

  Takes a sequence of node path strings and returns a tuple of NetworkMovableItem objects.
- [hou.moveNodesTo()](moveNodesTo.html)

  Move all given nodes to a new place in node hierarchy.
- [hou.networkBoxBySessionId()](networkBoxBySessionId.html)

  Given a network box’s session id, return a NetworkBox object. Return None if
  the id does not correspond to a valid network box.
- [hou.networkDotBySessionId()](networkDotBySessionId.html)

  Given a dot’s session id, return a NetworkDot object. Return None if the id
  does not correspond to a valid dot (e.g. if the dot was deleted).
- [hou.networkItemType](networkItemType.html)
- [hou.node()](node_.html)

  Given a path string, return a Node object. Return None if the path does not
  refer to a node.
- [hou.nodeBySessionId()](nodeBySessionId.html)

  Given a node’s session id, return a Node object. Return None if the id
  does not correspond to a valid node (e.g. if the node was deleted).
- [hou.nodeConnectionBySessionId()](nodeConnectionBySessionId.html)

  Given a node’s session id and an input index, return a
  NodeConnection object. Return None if the id does not correspond to a valid
  node (e.g. if the node was deleted), or the specified input index is not
  connected.
- [hou.nodeEventType](nodeEventType.html)

  Enumeration of types of events that can happen to nodes.
- [hou.nodeFlag](nodeFlag.html)

  Enumeration of the different node flags.
- [hou.nodeType()](nodeType_.html)

  Takes a category object and a name, or just a full name string, and returns the corresponding NodeType object.
- [hou.nodeTypeSource](nodeTypeSource.html)

  Enumeration of node type sources.
- [hou.nodes()](nodes.html)

  Takes a sequence of node path strings and returns a tuple of Node objects.
- [hou.optionalBool](optionalBool.html)

  Enumeration of a generic tri-state value.
- [hou.parent()](parent.html)

  Return the parent of the current node.
- [hou.pasteNodesFromClipboard()](pasteNodesFromClipboard.html)

  Paste previously copied nodes to a given network.
- [hou.phm()](phm.html)

  A shortcut for hou.pwd().hdaModule().
- [hou.preferredNodeType()](preferredNodeType.html)

  Given a node type name that includes the category and optionally a parent node,
  return the corresponding NodeType object after evaluating aliases.
  Return None if there is no such type with that name.
- [hou.pwd()](pwd.html)

  If called from an evaluating parm, return the node containing the parm.
  Otherwise, return Houdini’s global current node. You can change this current
  node with hou.cd
- [hou.root()](root.html)

  Return the root node (i.e. /).
- [hou.ropRenderEventType](ropRenderEventType.html)

  Enumeration of types of events that can happen when a ROP node is rendering.
- [hou.selectedConnections()](selectedConnections.html)

  Return a list of all selected node connections.
- [hou.selectedItems()](selectedItems.html)

  Return a list of all selected nodes, network boxes, sticky notes, subnet
  indirect inputs, and network dots.
- [hou.selectedNodes()](selectedNodes.html)

  Return a list of all selected nodes.
- [hou.setDefaultColor()](setDefaultColor.html)

  Return the setDefault color for a particular network element.
- [hou.setPwd()](setPwd.html)

  Make the given node Houdini’s current node. This function is
  equivalent to hou.cd(node.path()).
- [hou.sortedNodePaths()](sortedNodePaths.html)

  Given a tuple of path strings, return a tuple of path strings sorted in input/outputs order. Invalid node paths won’t be part of the sorted list.
- [hou.sortedNodes()](sortedNodes.html)

  Given a tuple of , return a tuple of sorted in input/outputs order.
- [hou.stickyNoteBySessionId()](stickyNoteBySessionId.html)

  Given a sticky note’s session id, return a StickyNote object. Return None if
  the id does not correspond to a valid sticky note.
- [hou.subnetIndirectInputBySessionId()](subnetIndirectInputBySessionId.html)

  Given a subnet input’s session id, return a SubnetIndirectInput object. Return None if the id does not correspond to a valid subnet input (e.g. if the subnet containing the input was deleted).
- [hou.topCookState](topCookState.html)

  Enumeration of TOP Node cook states.
- [hou.videoDriver](videoDriver.html)

  Enumeration of drivers that provide video functionality.

## Node types 

- [hou.ApexNodeTypeCategory](ApexNodeTypeCategory.html)

  Represents the node type category for APEX node types.
- [hou.NodeTypeCategory](NodeTypeCategory.html)

  Represents a category of node types, such as surface
  nodes (SOPs) or dynamics nodes (DOPs).
- [hou.OpNodeTypeCategory](OpNodeTypeCategory.html)

  Represents a category of OP node types, such as surface
  nodes (SOPs) or dynamics nodes (DOPs).
- [hou.apexNodeTypeCategory()](apexNodeTypeCategory_.html)

  Return the NodeTypeCategory instance for APEX nodes.
- [hou.chopNetNodeTypeCategory()](chopNetNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini channel container
  (chopnet) nodes.
- [hou.chopNodeTypeCategory()](chopNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini channel (chop)
  nodes.
- [hou.cop2NetNodeTypeCategory()](cop2NetNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini composite container
  (cop2net) nodes.
- [hou.cop2NodeTypeCategory()](cop2NodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini composite (cop2)
  nodes.
- [hou.copNodeTypeCategory()](copNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini composite (cop)
  nodes.
- [hou.dataNodeTypeCategory()](dataNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini data nodes. These
  nodes can never be instantiated, but exist to store namespaced data
  inside of HDAs that doesn’t belong to a specific operator.
- [hou.dopNodeTypeCategory()](dopNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini dynamic (DOP)
  nodes.
- [hou.lopNodeTypeCategory()](lopNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini lighting (lop) nodes.
- [hou.managerNodeTypeCategory()](managerNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini manager nodes. The
  manager nodes are /obj, /out, /part, /ch, /shop, /img, and /vex.
- [hou.nodeTypeCategories()](nodeTypeCategories.html)

  Return a dictionary where the keys are the category names (e.g. Object,
  Sop) and the values are hou.NodeTypeCategory objects.
- [hou.objNodeTypeCategory()](objNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini object nodes. For
  example, if /obj/model is an object then
  hou.node(/obj/model).type().category() is
  hou.objectNodeTypeCategory().
- [hou.rootNodeTypeCategory()](rootNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini root (/) node. There
  is only one instance of the root node, and it has its own node type
  category.
- [hou.ropNodeTypeCategory()](ropNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini output (rop)
  nodes.
- [hou.shopNodeTypeCategory()](shopNodeTypeCategory.html)

  Return the NodeTypeCategory object corresponding to shader (SHOP) nodes.
- [hou.sopNodeTypeCategory()](sopNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini geometry (sop)
  nodes.
- [hou.topNodeTypeCategory()](topNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini task (top) nodes.
- [hou.vopNetNodeTypeCategory()](vopNetNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini vex builder
  container (vopnet) nodes.
- [hou.vopNodeTypeCategory()](vopNodeTypeCategory.html)

  Return the NodeTypeCategory instance for Houdini vex builder (VOP)
  nodes.

## Objects 

- [hou.ObjNode](ObjNode.html)

  An instance of an object node in the Houdini scene.

## Organization 

- [hou.ApexStickyNote](ApexStickyNote.html)

  Represents a sticky note in an APEX network.
- [hou.NetworkBox](NetworkBox.html)

  Represents a network box.
- [hou.NodeBundle](NodeBundle.html)

  A named set of nodes whose contents can be from different networks. A
  bundle’s contents may be fixed or may be determined from a pattern, and
  the contents may be filtered by node type.
- [hou.NodeGroup](NodeGroup.html)

  Represents a node group.
- [hou.OpNetworkBox](OpNetworkBox.html)

  Represents a network box in an OP network.
- [hou.OpStickyNote](OpStickyNote.html)

  Represents a sticky note in an OP network.
- [hou.StickyNote](StickyNote.html)

  Represents a sticky note.
- [hou.addNodeBundle()](addNodeBundle.html)

  Create a new node bundle with the specified name.
- [hou.nodeBundle()](nodeBundle_.html)

  Given a node bundle name, return the corresponding NodeBundle object,
  or None if there is not one with that name.
- [hou.nodeBundles()](nodeBundles.html)

  Return a tuple containing all the node bundles in the current session.
- [hou.nodeTypeFilter](nodeTypeFilter.html)

  Enumeration of available node type filters.
- [hou.selectedNodeBundles()](selectedNodeBundles.html)

  Return a tuple containing all the node bundles that are selected in the
  bundle list pane.

## Parameters 

- [hou.Parm](Parm.html)

  A parameter in a node. Each parameter has a unique name within its node
  and exists inside a parameter tuple.
- [hou.ParmTuple](ParmTuple.html)

  A tuple of one or more node parameters. Each parameter tuple has a unique
  name within its node.
- [hou.addContextOptionChangeCallback()](addContextOptionChangeCallback.html)

  Adds a callback to be executed when a default context option is changed.
- [hou.ch()](ch.html)

  The same as evalParm(). Provided for backward compatibility.
- [hou.chsop()](chsop.html)

  Evaluate a parameter that references a node, and return the absolute
  path to the node.
- [hou.chsoplist()](chsoplist.html)

  Evaluate a parameter that references a node path list, and return a space separated list of absolute node paths.
- [hou.contextOption()](contextOption.html)

  Returns the value of a cook context option.
- [hou.contextOptionChangeCallbacks()](contextOptionChangeCallbacks.html)

  Returns all callbacks registered to be called when a default context option is changed.
- [hou.contextOptionConfig()](contextOptionConfig.html)

  Returns the string that holds the UI configuration for the default value of a context option.
- [hou.contextOptionNames()](contextOptionNames.html)

  Returns the names of all available cook context options.
- [hou.evalParm()](evalParm.html)

  Evaluate a parameter, given either an absolute or a relative path to
  it. Relative path searches are done from the node returned by . This
  function is a shortcut for hou.parm(path).eval().
- [hou.evalParmTuple()](evalParmTuple.html)

  Evaluate a parameter, given either an absolute or a relative path to
  it. Relative path searches are done from the node returned by . This
  function is a shortcut for hou.parmTuple(path).eval().
- [hou.evaluatingParm()](evaluatingParm.html)

  Return the parameter that is currently evaluating.
- [hou.exprLanguage](exprLanguage.html)

  Enumeration of available expression languages.
- [hou.fileType](fileType.html)

  Enumeration of file types.
- [hou.hasContextOption()](hasContextOption.html)

  Returns True if the specified option exists in the current cook context.
- [hou.isAutoContextOption()](isAutoContextOption.html)

  Indicate whether the given context option is an automatic option.
- [hou.isAutoContextOptionOverridden()](isAutoContextOptionOverridden.html)

  Indicate whether the given context option is an automatic option that is currently overridden from its automatic value.
- [hou.lvar()](lvar.html)

  Return the value of a node’s local variable. Call this function from
  expressions inside node parameters.
- [hou.parm()](parm_.html)

  Given a path string, return a Parm object. Return None if the path
  does not refer to a parameter.
- [hou.parmBakeChop](parmBakeChop.html)

  Enumeration of Bake Chop modes.
- [hou.parmClipboardContents()](parmClipboardContents.html)

  Returns the contents of the parameter clipboard as a tuple of copied parameter dictionaries.
- [hou.parmCondType](parmCondType.html)

  Enumeration of available parameter conditional types.
- [hou.parmExtrapolate](parmExtrapolate.html)

  Enumeration of Extrapolation methods when evaluating value outside the keyframe range.
- [hou.parmTuple()](parmTuple_.html)

  Given a path string, return a ParmTuple object. Return None if the path
  does not refer to a parameter tuple.
- [hou.removeAllContextOptionChangeCallbacks()](removeAllContextOptionChangeCallbacks.html)

  Stops all callbacks from being executed when a default context option is changed.
- [hou.removeContextOption()](removeContextOption.html)

  Removes the default value for a cook context option.
- [hou.removeContextOptionChangeCallback()](removeContextOptionChangeCallback.html)

  Stops a callback from being executed when a default context option is changed.
- [hou.scriptLanguage](scriptLanguage.html)

  Enumeration of available script languages.
- [hou.setContextOption()](setContextOption.html)

  Sets the default value for a cook context option.
- [hou.setContextOptionConfig()](setContextOptionConfig.html)

  Sets a string to hold the UI configuration for the default value of a context option.

## Parameter templates 

- [hou.ButtonParmTemplate](ButtonParmTemplate.html)

  Describes a parameter tuple containing a button.
- [hou.DataParmTemplate](DataParmTemplate.html)

  Describes a parameter tuple containing data values.
- [hou.FloatParmTemplate](FloatParmTemplate.html)

  Describes a parameter tuple containing floating point values.
- [hou.FolderParmTemplate](FolderParmTemplate.html)

  Describes a folder in a parameter dialog.
- [hou.FolderSetParmTemplate](FolderSetParmTemplate.html)

  Describes a set of folders.
- [hou.IntParmTemplate](IntParmTemplate.html)

  Describes a parameter tuple containing integer values.
- [hou.LabelParmTemplate](LabelParmTemplate.html)

  Describes a label parameter. Unlike most other parameters, labels do not
  store parameter values.
- [hou.MenuParmTemplate](MenuParmTemplate.html)

  Describes a menu parameter containing evaluating to integer values.
  Note that StringParmTemplates may also have menus.
- [hou.ParmTemplate](ParmTemplate.html)

  Describes a parameter tuple (its name, type, etc.). This is base class for
  all parameter templates.
- [hou.ParmTemplateGroup](ParmTemplateGroup.html)

  A group of parameter templates used to represent the parameter layout of
  a node or the parameters in a digital asset definition.
- [hou.RampParmTemplate](RampParmTemplate.html)

  Parameter template for a ramp parameter.
- [hou.SeparatorParmTemplate](SeparatorParmTemplate.html)

  Template for a separator parameter. Separators are just lines
  between parameters and do not store any parameter values.
- [hou.StringParmTemplate](StringParmTemplate.html)

  Describes a parameter tuple containing string values. These values can
  be arbitrary strings or references to files or nodes
- [hou.ToggleParmTemplate](ToggleParmTemplate.html)

  Describes a parameter tuple containing a checkbox.
- [hou.dataParmType](dataParmType.html)

  Enumeration of data parameter types.
- [hou.folderType](folderType.html)

  Enumeration of folder types for FolderParmTemplates.
- [hou.labelParmType](labelParmType.html)

  Enumeration of label parameter types.
- [hou.menuType](menuType.html)

  Enumeration of parameter menu types.
- [hou.parmData](parmData.html)

  Enumeration of parameter data types.
- [hou.parmLook](parmLook.html)

  Enumeration of available looks for a parameter
- [hou.parmNamingScheme](parmNamingScheme.html)

  Enumeration of available naming schemes for a parameter.
- [hou.parmTemplateType](parmTemplateType.html)

  Enumeration of parameter template types.
- [hou.stringParmType](stringParmType.html)

  Enumeration of string parameter types.

## Performance 

- [hou.PerfMonEvent](PerfMonEvent.html)

  Represents an event that is recorded by the performance monitor and used to generate time and memory growth statistics for profiles.
- [hou.PerfMonProfile](PerfMonProfile.html)

  Represents a performance monitor profile.
- [hou.PerfMonRecordOptions](PerfMonRecordOptions.html)

  Represents the set of options used by the Performance Monitor and specifies the type of statistics to be recorded in a profile.
- [hou.perfMon](perfMon.html)

  Module containing performance monitor related functions.

## Playbar 

- [hou.channelListChangedReason](channelListChangedReason.html)

  Enumeration of the reasons the hou.playbarEvent.ChannelListChanged event can be triggered.
- [hou.fps()](fps.html)

  Return the number of frames per second.
- [hou.frame()](frame.html)

  Return the playbar’s current frame. Note that Houdini can be on a
  fractional frame if fractional frames are enabled.
- [hou.frameToTime()](frameToTime.html)

  Convert from a given frame value to a time value.
- [hou.intFrame()](intFrame.html)

  Return the playbar’s current frame, rounded to the nearest integer.
- [hou.playMode](playMode.html)

  Enumeration of play modes for the main playbar in Houdini.
- [hou.playbar](playbar.html)

  The animation playbar module.
- [hou.playbarEvent](playbarEvent.html)

  Enumeration of the playbar events that can be handled by callback functions.
- [hou.setFps()](setFps.html)

  Set the number of frames per second.
- [hou.setFrame()](setFrame.html)

  Set the playbar’s current frame. Note that the frame may be a
  fractional value.
- [hou.setTime()](setTime.html)

  Set the playbar’s time.
- [hou.time()](time.html)

  Return the playbar’s current time, in seconds of playback.
- [hou.timeToFrame()](timeToFrame.html)

  Convert from a given time value to a frame value, rounding the result
  to a integer if it is close to an integer.

## Preferences 

- [hou.addPreference()](addPreference.html)

  Add a user preference.
- [hou.getPreference()](getPreference.html)

  Return a preference value.
- [hou.getPreferenceNames()](getPreferenceNames.html)

  Return all the preference names.
- [hou.refreshPreferences()](refreshPreferences.html)

  Refresh all user preferences.
- [hou.removePreference()](removePreference.html)

  Remove a user preference.
- [hou.setPreference()](setPreference.html)

  Sets a preference given a name and returns true on success.

## Radial menus 

- [hou.RadialItem](RadialItem.html)
- [hou.RadialMenu](RadialMenu.html)
- [hou.RadialScriptItem](RadialScriptItem.html)
- [hou.RadialSubmenu](RadialSubmenu.html)
- [hou.radialItemLocation](radialItemLocation.html)

  Enumeration of locations for radial menu items in Houdini.
- [hou.radialItemType](radialItemType.html)

  Enumeration of types for radial menu items in Houdini.

## Rendering 

- [hou.RopNode](RopNode.html)

  Represents a render output node.
- [hou.renderMethod](renderMethod.html)

  Enumeration of dependency rendering methods.

## Scripting 

- [hou.ScriptEvalContext](ScriptEvalContext.html)

  Use this to temporarily change the scripting evaluation context within a Python code block.
- [hou.ShellIO](ShellIO.html)

  A proxy object that replaces Python’s stdin, stdout, and stderr streams within Houdini.
- [hou.data](data.html)

  Functions for working with recipes.
- [hou.decode()](decode.html)

  Decodes a variable or geometry attribute name that was previously encoded.
- [hou.encode()](encode.html)

  Encodes any string into a valid variable or geometry attribute name.
- [hou.expandString()](expandString.html)

  Expands global variables and expressions in a string at the current frame.
- [hou.expandStringAtFrame()](expandStringAtFrame.html)

  Expands global variables and expressions in a string at a given frame.
- [hou.expressionGlobals()](expressionGlobals.html)

  Return the globals dictionary used by the parameter expression evaluation
  namespace.
- [hou.getEnvConfigValue()](getEnvConfigValue.html)

  Return the value of the specified Houdini environment variable as Houdini will treat it.
- [hou.getenv()](getenv.html)

  Return the value of the specified Houdini environment variable.
- [hou.helpServerUrl()](helpServerUrl.html)

  Return the base URL for all Houdini help pages.
- [hou.hscript()](hscript.html)

  Executes an HScript command
- [hou.hscriptCommandHelp()](hscriptCommandHelp.html)

  Return the text help of an hscript command. This function is used to
  help re-implement hscript commands in Python.
- [hou.hscriptExpandString()](hscriptExpandString.html)

  Deprecated: Use expandString.
- [hou.hscriptExpression()](hscriptExpression.html)

  Evaluate an Hscript expression.
- [hou.hscriptFloatExpression()](hscriptFloatExpression.html)

  Evaluate an Hscript expression as a float.
- [hou.hscriptMatrixExpression()](hscriptMatrixExpression.html)

  Evaluate an Hscript expression as a matrix.
- [hou.hscriptStringExpression()](hscriptStringExpression.html)

  Evaluate an Hscript expression as a string.
- [hou.hscriptVectorExpression()](hscriptVectorExpression.html)

  Evaluate an Hscript expression as a vector.
- [hou.incrementNumberedString()](incrementNumberedString.html)

  Increments the number in a string, or appends a number to the string.
- [hou.putenv()](putenv.html)

  Set the value of the specified Houdini environment variable.
- [hou.registerOpdefPath()](registerOpdefPath.html)

  Tells Houdini’s web server to use the specified prefix as a handler to serve opdef requests.
- [hou.unsetenv()](unsetenv.html)

  Unset the specified Houdini environment variable.

## Shading 

- [hou.Gallery](Gallery.html)

  A collection of gallery entries that can be applied to operator nodes
  to set their parameters to predefined values.
- [hou.GalleryEntry](GalleryEntry.html)

  A gallery entry that can be applied to operator nodes to set their parameters
  to predefined values.
- [hou.ShopNode](ShopNode.html)

  The base class for all SHOP nodes in Houdini. An instance of this class
  corresponds to exactly one instance of a node in Houdini.
- [hou.StyleSheet](StyleSheet.html)

  A class that represents a Houdini style sheet. It can be used to evaluate,
  test, and debug style sheet output.
- [hou.galleries](galleries.html)

  A module for managing galleries and their entries.
- [hou.properties](properties.html)

  A module for accessing standard render properties.
- [hou.shaderType](shaderType.html)

  Enumeration of SHOP shader types.
- [hou.styles](styles.html)

  A module for managing style sheets that are stored with the hip file.

## Shelf 

- [hou.Shelf](Shelf.html)

  Represents a tab of shelf tools.
- [hou.ShelfDock](ShelfDock.html)

  Represents the shelf area at the top of the screen, within which
  shelf sets and shelf tabs exist.
- [hou.ShelfElement](ShelfElement.html)

  Superclass of shelf tools, shelf tabs, and shelf sets.
- [hou.ShelfSet](ShelfSet.html)

  Represents a collection of shelf tabs.
- [hou.Tool](Tool.html)

  Represents a tool on the shelf, encapsulating a script as well as a label,
  help, and other information.
- [hou.shelves](shelves.html)

  Contains functions for working with shelf tabs and shelf tools.

## Solaris 

- [hou.LopInstanceIdRule](LopInstanceIdRule.html)

  Stores a string that expresses a pattern to select instances from a point
  instancer primitive by id.
- [hou.LopLockedStage](LopLockedStage.html)

  Guarantees the lifetime of a USD stage created by a LOP node.
- [hou.LopPostLayer](LopPostLayer.html)

  Provides the ability to author post-layer data on a LOP Network.
- [hou.LopSelectionRule](LopSelectionRule.html)

  Stores a set of rules that define how to make a selection of scene graph
  primitives.
- [hou.LopViewportLoadMasks](LopViewportLoadMasks.html)

  Stores a description of which payloads on the USD stage should be loaded
  into the viewport.
- [hou.LopViewportOverrides](LopViewportOverrides.html)

  Used to edit the current session overlay layer that is applied to the current LOP node’s scene graph.
- [hou.lop](lop.html)

  Module containing functions related to Houdini LOP nodes.
- [hou.lopTraversalDemands](lopTraversalDemands.html)

  Specifies which primitives should be included and excluded during the
  traversal of a USD scene graph.
- [hou.lopViewportOverridesLayer](lopViewportOverridesLayer.html)

  Specifies a choice between the various pxr.Sdf.Layer objects available in
  a object.

## Takes 

- [hou.Take](Take.html)
- [hou.takes](takes.html)

## UI 

- [hou.AssetGalleryDataSource](AssetGalleryDataSource.html)

  Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.
- [hou.DataTree](DataTree.html)

  Represents a Data Tree panetab.
- [hou.Desktop](Desktop.html)

  Class representing a Houdini desktop (a pane layout).
- [hou.Dialog](Dialog.html)

  Class representing a Houdini dialog.
- [hou.FloatingPanel](FloatingPanel.html)

  A floating window that contains one or more panes.
- [hou.HelpBrowser](HelpBrowser.html)

  Class representing a help browser pane tab. Provides methods for controlling
  the help browser.
- [hou.IPRViewer](IPRViewer.html)

  An interactive preview render (IPR) window.
- [hou.NetworkAnimValue](NetworkAnimValue.html)

  A value to adjust the appearance of a network editor without changing the underlying node data.
- [hou.NetworkEditor](NetworkEditor.html)

  Represents a Network Editor panetab.
- [hou.NetworkFootprint](NetworkFootprint.html)

  Describes the conditions under which a footprint ring should be displayed for a node in a network editor pane.
- [hou.NetworkImage](NetworkImage.html)

  Describes a background image that can be displayed in a network editor pane.
- [hou.NetworkShape](NetworkShape.html)

  The base class for extra shapes that can be drawn into a network editor.
- [hou.NetworkShapeBox](NetworkShapeBox.html)

  Describes a rectangular area that can be drawn into a network editor.
- [hou.NetworkShapeConnection](NetworkShapeConnection.html)

  Describes a wire that can be drawn into a network editor.
- [hou.NetworkShapeLine](NetworkShapeLine.html)

  Describes a line that can be drawn into a network editor.
- [hou.NetworkShapeNodeShape](NetworkShapeNodeShape.html)

  Describes a node shape that can be drawn into a network editor.
- [hou.Pane](Pane.html)

  A rectangular area of the desktop that contains one or more pane tabs.
- [hou.PaneTab](PaneTab.html)

  One of the tabs inside a desktop pane.
- [hou.ParameterEditor](ParameterEditor.html)

  Represents a Parameter Editor panetab.
- [hou.PathBasedPaneTab](PathBasedPaneTab.html)
- [hou.PerformanceMonitor](PerformanceMonitor.html)

  Represents a Performance Monitor panetab.
- [hou.PythonPanel](PythonPanel.html)

  Class representing a pane tab that can display an embedded PySide or PyQt
  interface.
- [hou.PythonPanelInterface](PythonPanelInterface.html)

  Represents the definition of a Python panel interface.
- [hou.SceneGraphTree](SceneGraphTree.html)
- [hou.confirmType](confirmType.html)

  Enumeration of confirmation dialog suppression options.
- [hou.drawableDisplayMode](drawableDisplayMode.html)

  Enumerator for the drawable display mode.
- [hou.drawableGeometryPointStyle](drawableGeometryPointStyle.html)

  Enumeration used with to specify the style of points to draw.
- [hou.drawablePrimitive](drawablePrimitive.html)

  Enumerator for the drawable primitive types.
- [hou.drawableTextOrigin](drawableTextOrigin.html)

  Enumeration used with to specify the reference point of the text within its bounding box.
- [hou.fileChooserMode](fileChooserMode.html)

  Enumeration of possible read/write modes for the file chooser.
- [hou.isUIAvailable()](isUIAvailable.html)

  Return whether or not the hou.ui module is available.
- [hou.nodeFootprint](nodeFootprint.html)

  Enumeration of the specialized node footprints supported by the network editor.
- [hou.paneLinkType](paneLinkType.html)

  Enumeration of possible pane link values.
- [hou.paneTabType](paneTabType.html)

  Enumeration of pane tab types.
- [hou.parmFilterCriteria](parmFilterCriteria.html)

  Enumeration of Parameter filter criteria.
- [hou.parmFilterMode](parmFilterMode.html)

  Enumeration of Parameter filter modes.
- [hou.perfMonObjectView](perfMonObjectView.html)

  Enumeration of the different structures that are used to view objects in the Performance Monitor panetab.
- [hou.perfMonTimeFormat](perfMonTimeFormat.html)

  Enumeration of the different formats used when viewing times in the Performance Monitor panetab.
- [hou.perfMonTimeUnit](perfMonTimeUnit.html)

  Enumeration of the different units used when viewing times in the Performance Monitor panetab.
- [hou.pypanel](pypanel.html)

  Module containing functions related to Python panels.
- [hou.qt](qt/index.html)

  Module containing Qt related functions.
- [hou.resourceEventMessage](resourceEventMessage.html)

  Enumeration of the resource events that can be handled by callback functions.
- [hou.scrollPosition](scrollPosition.html)

  Enumeration of scrolling position modes.
- [hou.secureSelectionOption](secureSelectionOption.html)

  Enumeration of the secure selection options used by viewer state selectors.
- [hou.severityType](severityType.html)

  Enumeration of dialog message severities.
- [hou.stateGenerateMode](stateGenerateMode.html)

  Enumeration of possible node generation modes by states.
- [hou.stateViewerType](stateViewerType.html)

  Enumeration of state viewer types.
- [hou.triggerSelectorAction](triggerSelectorAction.html)

  Enumerator representing the type of action a state selector can perform if triggered with .
- [hou.ui](ui.html)

  Module containing user interface related functions.
- [hou.uiEventReason](uiEventReason.html)

  Values representing reasons Houdini generated a particular UI event.
- [hou.uiEventValueType](uiEventValueType.html)

  Enumerator for UI event value types.
- [hou.undos](undos.html)
- [hou.valueLadderDataType](valueLadderDataType.html)

  Enumeration of the different data types that may be manipulated by a value ladder.
- [hou.valueLadderType](valueLadderType.html)

  Enumeration of the different value ladder types.

## Utility 

- [hou.BoundingBox](BoundingBox.html)

  An axis-aligned 3D rectangular region.
- [hou.BoundingRect](BoundingRect.html)

  An axis-aligned 2D rectangular region.
- [hou.Color](Color.html)

  Represents a color value.
- [hou.Matrix2](Matrix2.html)

  A 2×2 matrix of floating point values.
- [hou.Matrix3](Matrix3.html)

  A 3×3 matrix of floating point values.
- [hou.Matrix4](Matrix4.html)

  A 4×4 matrix of floating point values.
- [hou.OrientedBoundingBox](OrientedBoundingBox.html)

  An oriented 3D rectangular region.
- [hou.OrientedBoundingRect](OrientedBoundingRect.html)

  An oriented 2D rectangular region.
- [hou.Quaternion](Quaternion.html)

  A representation of a 3D rotation (or orientation). You can smoothly
  interpolate between two rotation values by interpolating between two
  quaternions.
- [hou.Ramp](Ramp.html)

  A Ramp represents a function that yields either floating point values or
  colors. You can evaluate this function between 0.0 and 1.0, and the function’s
  shape is determined by a sequence of values at key positions between 0.0 and
  1.0.
- [hou.ShopNodeType](ShopNodeType.html)

  This kind of NodeType contains extra attributes specific to SHOP nodes.
- [hou.Vector2](Vector2.html)

  A sequence of 2 floating point values, with associated mathematical
  operations.
- [hou.Vector3](Vector3.html)

  A sequence of 3 floating point values, with associated mathematical
  operations.
- [hou.Vector4](Vector4.html)

  A sequence of 4 floating point values, with associated mathematical
  operations.
- [hou.VopNodeType](VopNodeType.html)

  This kind of NodeType contains extra attributes specific to VOP nodes.
- [hou.colorType](colorType.html)

  Enumeration of color spaces.
- [hou.compressionType](compressionType.html)

  Enumeration of compression types.
- [hou.hipExtension()](hipExtension.html)

  Returns the hip extension based on the license category.
- [hou.rampBasis](rampBasis.html)

  Enumeration of ramp interpolation types.
- [hou.rampParmType](rampParmType.html)

  Enumeration of ramp types.
- [hou.text](text.html)

  Module containing Houdini-specific string manipulation methods.

## VEX 

- [hou.VexContext](VexContext.html)

  Represents a VEX/VOP context. Different contexts allow the use of different functions/VOPs.
- [hou.VopNode](VopNode.html)

  Represents a VOP (VEX Operator) node.
- [hou.runVex()](runVex.html)

  Invokes the main function in a compiled VEX file, returning the exported values.
- [hou.vexContextForNodeTypeCategory()](vexContextForNodeTypeCategory.html)

  Takes a NodeTypeCategory object and returns a VexContext object representing the context of VOP networks the node would contain.
- [hou.vexContextForShaderType()](vexContextForShaderType.html)
- [hou.vexContexts()](vexContexts.html)
- [hou.vopParmGenType](vopParmGenType.html)

  Enumeration of the different node configurations that can be created for the inputs of a VOP node.

## Views 

- [hou.AdvancedDrawable](AdvancedDrawable.html)

  The base class for advanced drawables.
- [hou.ConstructionPlane](ConstructionPlane.html)

  The grid (a.k.a. construction plane) in the scene viewer pane tab.
- [hou.ContextViewer](ContextViewer.html)

  A class representing a context viewer pane tab.
- [hou.Drawable](Drawable.html)

  The base class for drawables.
- [hou.FlipbookSettings](FlipbookSettings.html)

  A collection of options for the viewport flipbook dialog.
- [hou.GadgetContext](GadgetContext.html)

  The base class for a viewer resource gadget context.
- [hou.GadgetDrawable](GadgetDrawable.html)

  Represents a geometry drawable with picking and locating capabilities.
- [hou.GeometryDrawable](GeometryDrawable.html)

  Advanced drawable for drawing guide geometries.
- [hou.GeometryDrawableGroup](GeometryDrawableGroup.html)

  A container of hou.GeometryDrawable objects.
- [hou.GeometrySelection](GeometrySelection.html)

  Represents a component selection performed by the user in a viewport.
- [hou.GeometrySpreadsheet](GeometrySpreadsheet.html)

  Represents a geometry spreadsheet pane tab.
- [hou.GeometryViewport](GeometryViewport.html)

  A viewport within a Scene Viewer pane, for viewing the scene at the Object or SOP level.
- [hou.GeometryViewportBackground](GeometryViewportBackground.html)
- [hou.GeometryViewportCamera](GeometryViewportCamera.html)
- [hou.GeometryViewportDisplaySet](GeometryViewportDisplaySet.html)

  A Display Set represents a group of 3D viewport display options that apply to a particular context of geometry.
- [hou.GeometryViewportSettings](GeometryViewportSettings.html)

  A collection of settings controlling a viewport’s view of the scene (such as the view angle and whether different guides are displayed). Many of this object’s methods correspond to settings in the Display Options dialog.
- [hou.Handle](Handle.html)

  Gives access to an handle bound to a viewer state.
- [hou.PluginHotkeyDefinitions](PluginHotkeyDefinitions.html)

  Defines the hotkey commands, contexts, and default bindings used by plugins like python states and handles.
- [hou.ReferencePlane](ReferencePlane.html)

  The reference grid (a.k.a. reference plane) in the scene viewer pane tab.
- [hou.SceneViewer](SceneViewer.html)

  Pane tab type dedicated to displaying the current scene. This is usually the biggest pane in the center of the pane layout.
- [hou.Selector](Selector.html)

  Describes how Houdini should prompt the user to choose geometry in the
  viewport when creating a new SOP node instance.
- [hou.SimpleDrawable](SimpleDrawable.html)

  Represents extra geometry to draw in the viewer alongside user content (for example, as guide geometry).
- [hou.TextDrawable](TextDrawable.html)

  A drawable object to render text in the viewport.
- [hou.UIEvent](UIEvent.html)

  Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.
- [hou.UIEventDevice](UIEventDevice.html)

  Object containing methods for testing input-device-specific information on a UI event, such as which mouse button was pressed.
- [hou.ViewerDragger](ViewerDragger.html)

  A mechanism to support interactive dragging operations.
- [hou.ViewerEvent](ViewerEvent.html)

  Represents a user interface event specific to viewers.
- [hou.ViewerHandleContext](ViewerHandleContext.html)

  Represents the execution context of a Python viewer handle.
- [hou.ViewerHandleDragger](ViewerHandleDragger.html)

  Represents a dragger usable with Python viewer handles.
- [hou.ViewerHandleTemplate](ViewerHandleTemplate.html)

  Class for registering a python viewer handle in Houdini.
- [hou.ViewerState](ViewerState.html)

  Describes an interactive state for a viewer pane.
- [hou.ViewerStateContext](ViewerStateContext.html)

  Represents the execution context of a Python viewer state.
- [hou.ViewerStateDragger](ViewerStateDragger.html)

  Represents a dragger usable with Python viewer states.
- [hou.ViewerStateMenu](ViewerStateMenu.html)

  Builds a context menu for a viewer state.
- [hou.ViewerStateTemplate](ViewerStateTemplate.html)

  Contains attributes describing a custom viewer state (tool).
- [hou.ViewportVisualizer](ViewportVisualizer.html)

  Represents a viewport visualizer.
- [hou.ViewportVisualizerType](ViewportVisualizerType.html)

  Represents a viewport visualizer type.
- [hou.boundaryDisplay](boundaryDisplay.html)

  Enum for viewport boundary overlay.
- [hou.connectivityType](connectivityType.html)

  Enumeration of connectivity types.
- [hou.displaySetType](displaySetType.html)

  Enum of viewport geometry contexts.
- [hou.drawableGeometryFaceStyle](drawableGeometryFaceStyle.html)

  Enumeration used with to specify the style of faces to draw.
- [hou.drawableGeometryLineStyle](drawableGeometryLineStyle.html)

  Enumeration used with to specify the style of lines to draw.
- [hou.drawableGeometryType](drawableGeometryType.html)

  Enumeration of Geometry Drawable types.
- [hou.drawableHighlightMode](drawableHighlightMode.html)

  Enumeration used with to specify the highlight mode of a drawable matte.
- [hou.drawableRampClamp](drawableRampClamp.html)

  Enumeration used with to specify how to wrap the texture generated when using a ramp color (similar to OpenGL texture settings).
- [hou.flipbookAntialias](flipbookAntialias.html)

  Enum values for flipbook antialiasing settings.
- [hou.flipbookMotionBlurBias](flipbookMotionBlurBias.html)

  Enum values used to specify the motion blur subframe range.
- [hou.flipbookObjectType](flipbookObjectType.html)

  Enum values for setting the flipbook’s visible object types.
- [hou.geometryViewportBackgroundImageFitMode](geometryViewportBackgroundImageFitMode.html)

  Enumeration of image fit modes.
- [hou.geometryViewportEvent](geometryViewportEvent.html)

  Enumeration of the geometry viewport events that can be handled by callback functions.
- [hou.geometryViewportLayout](geometryViewportLayout.html)

  Enumeration of viewport layouts.
- [hou.geometryViewportType](geometryViewportType.html)

  Enumeration of scene viewer viewport types.
- [hou.glShadingType](glShadingType.html)

  Enum for viewport shading modes
- [hou.groupListType](groupListType.html)

  Enumeration of group list types.
- [hou.handleOrientToNormalAxis](handleOrientToNormalAxis.html)

  Enumeration of handle axes that can be aligned to a geometry normal.
- [hou.hudInfoState](hudInfoState.html)

  Enumeration of states for controling the panel.
- [hou.hudPanel](hudPanel.html)

  Enumeration to identify the HUD panel types.
- [hou.markerVisibility](markerVisibility.html)

  Enum of visibility options for marker visualizers.
- [hou.orientUpAxis](orientUpAxis.html)

  Enumeration of global orientation mode.
- [hou.parameterInterfaceTabType](parameterInterfaceTabType.html)

  Enum values for selecting a specific parameter source tab in the parameter
  interface dialog.
- [hou.pickFacing](pickFacing.html)

  Enumeration for describing the facing direction of pickable components.
- [hou.pickModifier](pickModifier.html)

  Enumeration of methods for modifying selections with new components.
- [hou.pickStyle](pickStyle.html)

  Enumeration of pick styles.
- [hou.positionType](positionType.html)

  Enumeration of spaces.
- [hou.resourceType](resourceType.html)

  Enumeration of resources such as viewer states and viewer handles.
- [hou.sceneViewerEvent](sceneViewerEvent.html)

  Enumeration of the UI events a scene viewer can listen to via a callback.
- [hou.selectionMode](selectionMode.html)

  Enumeration of selection modes.
- [hou.snappingMode](snappingMode.html)

  Enumeration of snapping modes.
- [hou.snappingPriority](snappingPriority.html)

  Enumeration of snapping priority.
- [hou.viewportAgentBoneDeform](viewportAgentBoneDeform.html)

  Enum for deforming agent quality
- [hou.viewportAgentWireframe](viewportAgentWireframe.html)

  Enum for agent wireframe mode display
- [hou.viewportBGImageView](viewportBGImageView.html)

  Background image view target for the viewport display options
- [hou.viewportClosureSelection](viewportClosureSelection.html)

  Viewport highlight of primitives with selected components
- [hou.viewportColorScheme](viewportColorScheme.html)

  Viewport Color Schemes
- [hou.viewportDOFBokeh](viewportDOFBokeh.html)

  Viewport Depth of Field Bokeh Shape
- [hou.viewportDefaultMaterial](viewportDefaultMaterial.html)

  The default material shader for the 3D viewer
- [hou.viewportFogHeightMode](viewportFogHeightMode.html)

  Viewport fog layer modes
- [hou.viewportFogQuality](viewportFogQuality.html)

  Viewport volume fog quality
- [hou.viewportGeometryInfo](viewportGeometryInfo.html)

  Geometry information display state
- [hou.viewportGridRuler](viewportGridRuler.html)

  Enum for grid numbering on viewport grids.
- [hou.viewportGuide](viewportGuide.html)

  Viewport guides
- [hou.viewportGuideFont](viewportGuideFont.html)

  Viewport font sizes for visualizer text
- [hou.viewportHandleHighlight](viewportHandleHighlight.html)

  Handle highlight size
- [hou.viewportHomeClipMode](viewportHomeClipMode.html)

  Automatic viewport clip plane adjustment during homing
- [hou.viewportLighting](viewportLighting.html)

  Lighting modes for the viewport
- [hou.viewportMaterialUpdate](viewportMaterialUpdate.html)

  Enum for the update frequency of viewport material assignments
- [hou.viewportPackedBoxMode](viewportPackedBoxMode.html)

  Enum for the culled packed geometry display mode.
- [hou.viewportParticleDisplay](viewportParticleDisplay.html)

  Viewport display option for particle display visualization.
- [hou.viewportShadowQuality](viewportShadowQuality.html)

  The quality of shadows produced in the viewport
- [hou.viewportStandInGeometry](viewportStandInGeometry.html)

  Replacement geometry for instances culled in the viewport.
- [hou.viewportStereoMode](viewportStereoMode.html)

  Stereoscopic viewport display modes
- [hou.viewportTextureDepth](viewportTextureDepth.html)

  Enum for the viewport texture bit depth limit
- [hou.viewportTransparency](viewportTransparency.html)

  Transparency rendering quality for the viewport
- [hou.viewportVisualizerCategory](viewportVisualizerCategory.html)

  Enumeration of the different categories of viewport visualizers.
- [hou.viewportVisualizerEventType](viewportVisualizerEventType.html)

  Enumeration of types of events that can happen to viewport visualizers.
- [hou.viewportVisualizerScope](viewportVisualizerScope.html)

  Enumeration of the different scopes of viewport visualizers.
- [hou.viewportVisualizers](viewportVisualizers.html)

  Module containing viewport visualizer functionality.
- [hou.viewportVolumeBSplines](viewportVolumeBSplines.html)

  Display options for viewport volume sampling quality
- [hou.viewportVolumeQuality](viewportVolumeQuality.html)

  Display options for viewport volume rendering quality

## viewer 

- [hou.promptMessageType](promptMessageType.html)

  Viewport Prompt Message Type
- [hou.scenePrimMask](scenePrimMask.html)

  Scene Graph Selection Mask
- [hou.snapSelectionMode](snapSelectionMode.html)

  Filter for primitive snapping in the LOPs viewer

## webServer 

- [hou.webServer](webServer/index.html)

  Functions and classes for running a web server inside a graphical or non-graphical Houdini session.
- [hou.webServerVerbosity](webServerVerbosity.html)

  Enumeration of Web Server verbosity level.

---
