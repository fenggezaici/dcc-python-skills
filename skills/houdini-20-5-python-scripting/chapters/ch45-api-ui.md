# UI

# hou.AssetGalleryDataSource

_Kind: unknown_



[hou](index.html)

# hou.AssetGalleryDataSource class

Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.

Houdini’s various asset gallery panels (the snapshot gallery attached to the LOP Scene Viewer, the Working Set gallery in the Layout LOP’s brush panel, and the Asset Gallery pane) are all populated by pulling data from this class. This object is created by providing a source identifier, and an optional additional string argument. The source identifier is used to find or create a shared underlying data source implementation object (which may be a C++ or python object). These implementation objects are responsible for responding to the methods called on this object.

Houdini ships with three data source implementations. One uses an SQL database with read and write capabilities. This data source implementation type is used when the source identifier is a file path with a `.db`, `.sqlite`, or `.sqlite3` extension. Another supports any file on disk with a USD file extension. This data source is read only, and accepts an additional argument specifying the primitive pattern indicating which primitives in the USD file should be presented as assets. Finally, if the source identifier beings with an `op:` prefix followed by a path to a LOP node, the stage for that LOP node is used as a read only data source, and again the additional argument specifies a primitive pattern to indicate which primitives on the source stage represent assets.

To create a new data source implementation in C++, you must create a subclass of `UT_GalleryDataSourceImpl` (see `UT_GalleryDataSource.h`), and register it by calling `UT_GalleryDataSource::registerDataSourceImplementation`. To create a new data source implementation in python, create a subclass of the `DataSource` object defined in the `husd.datasource` module, and place it in the `$HFS/houdini/husdplugins/datasources` directory. See the `usdfile.py` module for an example.

The methods on this class almost always simply forward the call to the underlying data source implementation object. So the decription of each method here also serves to document the action an that should be undertaken in each correspondingly named method on an implementation class.

## Methods 

`__init__(source_identifier, args=None)` → `AssetGalleryDataSource`

Constructs or finds a matching existing data source implementation object based on the `source_identifier` and optional implementation-specific `args` parameter.

Constructs or finds a matching existing data source implementation object based on the source\_identifier and optional implementation-specific args parameter.

`isValid()` → `bool`

Return `True` if this data source has a valid implementation, otherwise return `False`. Returning `False` usually indicates that the source identifier does not represent an existing file or LOP node, or that the file type is not supported by any data source implementation classes.

Return True if this data source has a valid implementation, otherwise return False.

`isReadOnly()` → `bool`

Return `True` if this data source only supports read operations, otherwise return `False`. A data source implementation that returns `False` for this method will never have any of its `set` methods called, and any attempts to call these methods on this object will immediately return `False`.

Return True if this data source only supports read operations, otherwise return False.

`sourceIdentifier()` → `str`

Return the source identifier string used to create this data source object.

Return the source identifier string used to create this data source object.

`sourceArgs()` → `str`

Return the args string used to create this data source object.

Return the args string used to create this data source object.

`startTransaction()`

For writable data sources, this method can be used to group multiple calls to edit the data source. Once this method is called, requests to edit the data source do not actually need to edit the underlying data source until the `endTransaction` method is called.

For writable data sources, this method can be used to group multiple calls to edit the data source.

`endTransaction(commit=True)`

This method is always called after a call to `startTransaction`, and indicates that the group of data source edits has been completed. When this method returns, all edits since the call to `startTransaction` should be committed to the data source. If the `commit` parameter is `False`, all edits since the call to `startTransaction` should be discarded, and none of them should be recorded to the data source.

This method is always called after a call to startTransaction, and indicates that the group of data source edits has been completed.

`itemIds()` → `tuple` of `str`

Return a unique identifier for each asset available in the data source. The ids returned by this method will be used to identify individual assets in every other method that gets or sets information associated with a specific asset.

Return a unique identifier for each asset available in the data source.

`updatedItemIds()` → `tuple` of `str`

Return a unique identifier for any asset that has changed since the last call to this method. This method is polled regularly by the asset gellery to handle cases where the underlying data source may change, or where data my not have been available when it was queried, but the item’s data has since become available.

Return a unique identifier for any asset that has changed since the last call to this method.

`childItemIds(item_id)` → `tuple` of `str`

Return a list of unique identifier for all assets that have this item set as its parent. Passing an empty string as the `item_id` will return a list of items that have the 'root' as their parent.

Return a list of unique identifier for all assets that have this item set as its parent.

`infoHtml()` → `str`

Return a string in HTML format that will be displayed at the top of the asset gallery window. Provides custom information about the data source. Can return an empty string to indicate that the HTML info window at the top of the gallery should be hidden.

Return a string in HTML format that will be displayed at the top of the asset gallery window.

`sourceTypeName(item_id=None)` → `str`

Return the data source type of the asset identified by the id. The source type controls how the asset is instantiated in a Houdini LOP Network. Generally all the assets from a data source will return the same `sourceTypeName`, which is why the `item_id` parameter here is optional. Only data sources that aggregate data from multiple other sources would return per-asset values from this method.

Return the data source type of the asset identified by the id.

`typeName(item_id)` → `str`

Return the type of asset identied by the id. This will either be `snapshot` (for a snapshot in a snapshot gallery) or `asset` (for an asset in an asset gallery).

Return the type of asset identied by the id.

`label(item_id)` → `str`

Return the user-facing string that identifies and describes the item. This value need not be unique, and is normally displayed under the item’s thumbnail image.

Return the user-facing string that identifies and describes the item.

`thumbnail(item_id)` → `bytes`

Return the raw data for a thumbnail image that represents the item.

Return the raw data for a thumbnail image that represents the item.

`creationDate(item_id)` → `int`

Return a long integer representing the unix timestamp at which the item was created.

Return a long integer representing the unix timestamp at which the item was created.

`modificationDate(item_id)` → `int`

Return a long integer representing the unix timestamp at which the item was last modified.

Return a long integer representing the unix timestamp at which the item was last modified.

`isStarred(item_id)` → `bool`

Return `True` if this item has been marked as a “favorite” by the user.

Return True if this item has been marked as a favorite by the user.

`colorTag(item_id)` → `str`

Return a string indicating a special color tag value that has been assigned by the user. These color strings are displayed as colored bars in the gallery browser UI. Supported values are `blue`, `green`, `purple`, `yellow`, `teal`, and `red`.

Return a string indicating a special color tag value that has been assigned by the user.

`tags(item_id)` → `tuple` of `str`

Return a tuple of user defined tag strings that have been assigned to this item.

Return a tuple of user defined tag strings that have been assigned to this item.

`metadata(item_id)` → `dict` of `str` to `str` or `float`

Return a dictionary of metadata that has been associated with this item. This metadata may be user created, or automatically (such as by a renderer used to create an image in the snapshot gallery).

Return a dictionary of metadata that has been associated with this item.

`filePath(item_id)` → `str`

Return a string that can be used to access the raw data assocaited with this item. In the case of a snapshot, this will be path to the snapshot image file on disk. In the case of an asset, this will be the path to a USD file on disk or a string representing a path to the LOP node which defines this asset.

Return a string that can be used to access the raw data assocaited with this item.

`ownsFile(item_id)` → `bool`

Return `True` if the `filePath` for this item is a file on disk that should be deleted if the item is deleted. This is generally `True` for a snapshot image, but `False` for a USD asset file (though in a custom data source implementation, it may also be `True` for a USD asset).

Return True if the filePath for this item is a file on disk that should be deleted if the item is deleted.

`blindData(item_id)` → `bytes`

Return a block of data source implementation specific binary data associated with the item. For a snapshot item, this will be the binary representation of the contents of the LOP Network when the snapshot was taken. For a USD asset, this may be a string representing information needed to pull a specific primitive out of a USD file (such as the root primitive path and variant selections). This blind data on an asset can be used by the data source specific code for instantiating an asset in a LOP network.

Return a block of data source implementation specific binary data associated with the item.

`status(item_id)` → `str`

Return a string describing the current status of this item. This field is used for render gallery background renders to track when the render is running (`render_active`), has completed (`render_complete`), or there was an error while rendering (`error`).

Return a string describing the current status of this item.

`parentId(item_id)` → `str`

Return the unique identifier for this item’s parent item. If this item has no parent then an empty string is returned. This also indicates that the item is at thr 'root' of the tree.

Return the unique identifier for this item’s parent item.

`prepareItemForUse(item_id)` → `str`

Make sure that the item is ready to be used. For data sources that point to remote databases, this method may involve downloading the item’s data. Return an empty string if the item is ready for use, otherwise return an error string describing why the item could not be prepared.

Make sure that the item is ready to be used.

`setLabel(item_id, label)` → `bool`

Set the value of the `label` for this item. Return `True` if this call resulted in a change to this value.

Set the value of the label for this item.

`setThumbnail(item_id, thumbnail)` → `bool`

Set the value of the `thumbnail` for this item. Return `True` if this call resulted in a change to this value.

Set the value of the thumbnail for this item.

`setModificationDate(item_id, timestamp)` → `bool`

Set the value of the `modificationDate` for this item. Return `True` if this call resulted in a change to this value.

Set the value of the modificationDate for this item.

`setIsStarred(item_id, isstarred)` → `bool`

Set the value of the `isStarred` flag for this item. Return `True` if this call resulted in a change to this value.

Set the value of the isStarred flag for this item.

`setColorTag(item_id, color_tag)` → `bool`

Set the value of the `colorTag` for this item. Return `True` if this call resulted in a change to this value.

Set the value of the colorTag for this item.

`setMetadata(item_id, metadata)` → `bool`

Set the value of the `metadata` dictionary for this item. Return `True` if this call resulted in a change to this value.

Set the value of the metadata dictionary for this item.

`setFilePath(item_id, file_path)` → `bool`

Set the value of the `filePath` for this item. Return `True` if this call resulted in a change to this value.

Set the value of the filePath for this item.

`setOwnsFile(item_id, owns_file)` → `bool`

Set the value of the `ownsFile` flag for this item. Return `True` if this call resulted in a change to this value.

Set the value of the ownsFile flag for this item.

`setBlindData(item_id, data)` → `bool`

Set the value of the `blindData` for this item. Return `True` if this call resulted in a change to this value.

Set the value of the blindData for this item.

`setParentId(item_id, parent_item_id)` → `bool`

Set the value of the parent of this item to be `parent_item_id`. Setting to an empty string indicates this item has no parent and is therefore at the root of the tree.

Set the value of the parent of this item to be parent\_item\_id.

`createTag(tag)` → `bool`

Create a tag in the data source, but do not assign it to any items. Return `True` if the tag did not already exist and was created.

Create a tag in the data source, but do not assign it to any items.

`deleteTag(tag, delete_if_assigned)` → `bool`

Delete a tag from the data source. Return `True` if the tag existed and was removed. If `delete_if_assigned` is `False`, and the tag is assigned to any item, this function will do nothing and return `False`. If `delete_if_assigned` is `True` and the tag is assigned to any items, the tag is first unassigned from those items, then the tag is deleted.

Delete a tag from the data source.

`addTag(item_id, tag)` → `bool`

Adds a tag to a specific item. Creates the tag if it does not already exist. Return `True` if the tag was added to the item. Return `False` if the tag was already assigned to the item.

Adds a tag to a specific item.

`removeTag(item_id, tag)` → `bool`

Removes a tag from a specific item. Return `True` if the tag was removed from the item. Return `False` if the tag was not assigned to the item.

Removes a tag from a specific item.

`generateItemFilePath(item_id, file_ext)` → `str`

Return a unique file path with an extension provided in `file_ext`. This helpful is useful for creating external files such as snapshot images on disk, as it automatically puts the image in the same location as the database file.

Return a unique file path with an extension provided in file\_ext.

`addItem(label, file_path=None, thumbnail=b'', type_name='asset', blind_data=b'', creation_date=0)` → `str`

Adds a new item to the data source. Sets the `label`, `filePath`, `thumbnail`, `typeName`, `blindData`, and `creationDate` values for the item. Return the `item_id` of the newly created item, or an empty string if the item could not be added.

Adds a new item to the data source.

`markItemsForDeletion(item_ids)` → `bool`

Marks one or more items to be deleted. Ideally this deletion does not happen until the data source is destroyed, indicating that the user has switched data sources or shut down Houdini. By only marking the item for future deletion instead of deleting the items, it is possible to undo the deletion using the `unmarkItemsForDeletion` method. But while an item is marked for deletion, it should not be returned by the `itemIds` method, or return any values when queried by other methods. Return `True` if the items were successfully marked for deletion. If a data source cannot support undoing the deletion of an item, this method should delete the item and return `True`.

Marks one or more items to be deleted.

`unmarkItemsForDeletion(item_ids)` → `bool`

Remove the indicator in the data source that the supplied items should be deleted. This is used to undo the requested deletion of an item. Return `True` if the specified items were successfully undeleted. If a data source doesn’t support undoing the deletion of an item, return `False`.

Remove the indicator in the data source that the supplied items should be deleted.

`saveAs(source_identifier)` → `bool`

Create a copy of the data source, if supported. This will also create copies of the item files, if the `ownsFile` flag is `True`.

Create a copy of the data source, if supported.

---

# hou.DataTree

_Kind: unknown_



[hou](index.html)

# hou.DataTree class

Represents a Data Tree panetab.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - **hou.DataTree** |

## Methods 

`treeTypes()` → `tuple` of `str`

Returns a tuple of strings that represent the different tree types that
can be shown in the Data Tree pane.

Returns a tuple of strings that represent the different tree types that
can be shown in the Data Tree pane.

`treeType()` → `str`

Returns the current tree type being shown in the Data Tree. This function
may return an empty string if no tree type has been chosen yet.

Returns the current tree type being shown in the Data Tree.

`setTreeType(tree_type)` → `bool`

Changes the tree type being displayed in the Data Tree. Valid values are
any strings returned by the `treeTypes` function. Returns True if the tree
type was successfully changed, otherwise False.

Changes the tree type being displayed in the Data Tree.

`currentPath()` → `str`

Returns the path to the current node in the tree.

Returns the path to the current node in the tree.

`clearCurrentPath()` → `str`

Clears the node(s) currently selected in the tree.

Clears the node(s) currently selected in the tree.

`setCurrentPath(path, multi=False, index=-1)`

Sets the currently selected node in the tree. If the provided path does
not match a node in the tree, the tree will still attempt to set the
current node to the best possible match of the provided path.

If multi is set to True, the previous selection will not be cleared
before selecting the new the node. This allows multiple nodes to be
selected in the tree.

Sets the currently selected node in the tree.

`setCurrentPaths(paths, expand)`

Selects mutliple nodes in the data tree based on the array of paths
passed in. If the `expand` flag is set to True the tree nodes will be
expanded after selection.

Selects mutliple nodes in the data tree based on the array of paths
passed in.

`setCurrentNodeExpanded(expanded)`

Sets the expanded state of the currently selected node in the tree. If there
is no selected node the method has no effect on the tree.

Sets the expanded state of the currently selected node in the tree.

`setTreeExpanded(expanded)`

Recursively sets the expanded state of the entire data tree.

Recursively sets the expanded state of the entire data tree.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

---

# hou.Desktop

_Kind: unknown_



[hou](index.html)

# hou.Desktop class

Class representing a Houdini desktop (a pane layout).

A desktop contains one or more panes. Each pane contains one or more pane
tabs of various types (scene viewer, parameters, network editor, etc.) The
main desktop window can be split horizontally or vertically into two panes,
and each pane can itself be split horizontally or vertically.

Note that a floating panel also contains one or more panes and a floating panel
may optionally be attached to a desktop.

The methods in this class that return pane tabs, panes, and floating panels
only return those objects that are attached to (i.e. saved with) the desktop.
To access all the visible pane tabs, panes, and floating panels, including
those not attached to any desktop, use the functions in [hou.ui](ui.html "Module containing user interface related functions.").

See also [hou.ui.curDesktop](ui.html#curDesktop), [hou.ui.desktops](../hou.html.html#ui/desktops), [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs."),
[hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane."), and [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.").

## Methods 

`name()` → `str`

Return the desktop’s name.

Each desktop has a unique name. The desktop’s name cannot
be changed through either the scripting interface or through Houdini.

Return the desktop’s name.

`setAsCurrent()`

Make this desktop the currently selected one. See also
[hou.ui.desktops](ui.html#desktops).

This example changes to the animate desktop:

```
desktops_dict = dict((d.name(), d) for d in hou.ui.desktops())
desktops_dict['Animate'].setAsCurrent()
```

Make this desktop the currently selected one.

`panes()` → tuple of [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Return the panes inside this desktop. Note that the result includes panes
in floating panels as long as they are attached to the desktop.

The following function will return all visible panes, regardless of
whether or not they are attached to a desktop:

```
def allPanes():
    '''Return a tuple of all visible panes, regardless of whether or not
       they are attached to a desktop.'''
    # Loop through all the pane tabs and add each tab's pane to the result
    # if it's not already there.  Note that the only way to uniquely
    # identify a pane is using its id.
    ids_to_panes = {}
    for pane_tab in hou.ui.paneTabs():
        pane = pane_tab.pane()
        if pane.id() not in ids_to_panes:
            ids_to_panes[pane.id()] = pane
    return ids_to_panes.values()
```

Return the panes inside this desktop.

`floatingPanels()` → tuple of [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.")

Return all the floating panels attached to this desktop.

Use [hou.ui.floatingPanels](ui.html#floatingPanels) to get all the visible floating panels,
including those not attached to this desktop.

See also [hou.Desktop.floatingPaneTabs](Desktop.html#floatingPaneTabs).

Return all the floating panels attached to this desktop.

`paneTabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the pane tabs that are contained in this desktop or are in floating
panels attached to this desktop.

This method does not return floating pane tabs that are not attached to
this desktop. Use [hou.ui.paneTabs](ui.html#paneTabs) to get all the visible pane tabs,
regardless of whether they are attached to this desktop.

Return the pane tabs that are contained in this desktop or are in floating
panels attached to this desktop.

`currentPaneTabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the pane tabs that are contained in this desktop or are in floating
panels attached to this desktop and are currently selected in their
containing panes.

This method does not return floating pane tabs that are not attached to
this desktop. Use [hou.ui.currentPaneTabs](ui.html#currentPaneTabs) to get all the selected pane tabs,
regardless of whether they are attached to this desktop.

Return the pane tabs that are contained in this desktop or are in floating
panels attached to this desktop and are currently selected in their
containing panes.

`floatingPaneTabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return all the pane tabs in floating panels that are attached to this
desktop.

Return all the pane tabs in floating panels that are attached to this
desktop.

`paneTabOfType(type, index=0)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Find and return the pane tab with the desired type. If no such tab
exists, return None. Like [hou.Desktop.paneTabs](Desktop.html#paneTabs), this method
searches pane tabs in the desktop or in floating panels attached to the
desktop.

Use [hou.ui.paneTabOfType](ui.html#paneTabOfType) to search all the visible pane tabs,
regardless of whether they are attached to this desktop.

type

A [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enumerated variable.

index

If there are multiple tabs with the desired type, this parameter
determines which one is returned. Use `index=0` to return the first
found tab, `index=1` to return the second found tab, etc. By default,
index is 0.

This method can be approximately implemented as follows:

```
def paneTabOfType(self, tab_type, index=0):
    pane_tabs = [t for t in self.paneTabs() if t.type() == tab_type]

    if max(index, 0) > len(pane_tabs):
        return None
    return pane_tabs[max(index, 0)]
```

Find and return the pane tab with the desired type.

`findPane(pane_id)` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or None

Return the pane with the given unique id, or `None` if no such pane exists.
Like [hou.Desktop.panes](Desktop.html#panes), this method searches panes in the
desktop or in floating panels attached to the desktop.

Use [hou.ui.findPane](ui.html#findPane) to search all the visible panes,
regardless of whether they are attached to this desktop.

Return the pane with the given unique id, or None if no such pane exists.

`findPaneTab(name)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or None

Return the pane tab with the given name, or `None` if no such tab exists.
Like [hou.Desktop.paneTabs](Desktop.html#paneTabs), this method searches pane tabs in the
desktop or in floating panels attached to the desktop.

The name may optionally be prefixed by the desktop name and a period.

Use [hou.ui.findPaneTab](ui.html#findPaneTab) to search all the visible pane tabs,
regardless of whether they are attached to this desktop.

Return the pane tab with the given name, or None if no such tab exists.

`createFloatingPaneTab(pane_tab_type, position=(), size=(), python_panel_interface=None, immediate=False)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create and return a new floating window containing a single pane tab. Note
that this method creates a floating panel with a single pane tab, and the
graphical interface to add more tabs or split the pane inside the panel
is not exposed.

pane\_tab\_type

A [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enumerated variable.

position

A tuple of two floats specifying the X and Y positions of the new
window, respectively. The window will open near this position,
not necessarily exactly at this position. If this value is an empty
tuple, Houdini will choose a default location.

size

A tuple of two floats specifying the width and height of the new
window, respectively. If this value is an empty tuple, Houdini will
choose a default size.

python\_panel\_interface

The name of the Python Panel interface to be displayed in the floating
pane tab. Specifying the interface name additionally hides the Python
Panel toolbar. If `python_panel_interface` is None or points to an
interface that does not exist then the default Python Panel pane tab is
displayed along with the toolbar.

This argument is ignored if `pane_tab_type` is not set to
[hou.paneTabType.PythonPanel](paneTabType.html#PythonPanel).

immediate

Open the window immediately to help setting the window position
correctly.

Also note that the floating panel containing the new pane tab does not
contain any panes: calling [hou.PaneTab.pane](PaneTab.html#pane) on the pane tab returns
None, and calling [hou.FloatingPanel.panes](FloatingPanel.html#panes) on its floating panel
returns an empty tuple. See [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") for more information
on these stripped down floating panels.

See also [hou.Desktop.createFloatingPanel](Desktop.html#createFloatingPanel).

The following example function takes a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") and opens a floating
parameter pane pinned to that node.

```
def openParmPane(node):
    '''Open a floating parameter pane for a particular node.'''
    pane_tab = hou.ui.curDesktop().createFloatingPaneTab(hou.paneTabType.Parm)
    pane_tab.setCurrentNode(node)
    pane_tab.setPin(True)
    return pane_tab
```

Create and return a new floating window containing a single pane tab.

`createFloatingPanel(pane_tab_type, position=(), size=(), python_panel_interface=None, immediate=False)` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.")

Create a floating panel and return it. The returned floating panel
contains one pane which contains one pane tab of the desired type.

See [hou.Desktop.createFloatingPaneTab](Desktop.html#createFloatingPaneTab) for a description of the
parameters. This method differs from createFloatingPaneTab in two ways:
First, it returns the floating panel instead of the pane tab. Second,
the floating panel that is created from this method is not locked down,
and the user can add more pane tabs and split the panes.

The following example creates a floating panel with a parameters pane tab
and a channel viewer (motion viewer) pane tab:

```
panel = hou.ui.curDesktop().createFloatingPanel(hou.paneTabType.Parm)
pane1 = panel.panes()[0]
pane2 = pane1.splitVertically()
pane2.tabs()[0].setType(hou.paneTabType.ChannelViewer)
```

Create a floating panel and return it.

`shelfDock()` → [hou.ShelfDock](ShelfDock.html "Represents the shelf area at the top of the screen, within which
shelf sets and shelf tabs exist.")

Return the shelf dock for the current desktop.

Return the shelf dock for the current desktop.

`displayHelp(node_type)`

Loads the help for the specified node type in the last opened help browser
pane tab. Creates a help browser pane tab if no such pane tab already
exists.

Loads the help for the specified node type in the last opened help browser
pane tab.

`displayHelpPath(help_path)`

Loads the help for the specified help path in the last opened help browser
pane tab. Creates a help browser pane tab if no such pane tab already
exists. The path can either be a Houdini help URL (i.e. op:Sop/copy,
tool:curve) or a raw help path (i.e. /nodes/sop/copy, shelf/curve).

Loads the help for the specified help path in the last opened help browser
pane tab.

`displayHelpPyPanel(interface_name)`

Loads the help for the python panel with the specified name in the last
opened help browser pane tab. Creates a help browser pane tab if no such
pane tab already exists.

Raises HOM\_Error if the interface name is invalid.

Loads the help for the python panel with the specified name in the last
opened help browser pane tab.

`displaySideHelp(show=True)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Show or hide the side help pane.

If show is set to True (default) this method displays the help pane and
returns a help browser pane tab. If set to False then this method hides
the help browser pane at the side of the desktop and returns None.

Show or hide the side help pane.

`paneUnderCursor()`

Return the [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") object located under the mouse cursor. Return
`None` if no pane is located under the mouse cursor.

This method does not search floating panes that are not attached to
this desktop. Use [hou.ui.paneUnderCursor](ui.html#paneUnderCursor) to search all the
visible panes, regardless of whether they are attached to this desktop.

Return the hou.Pane object located under the mouse cursor.

`paneTabUnderCursor()`

Similar to [hou.Desktop.paneUnderCursor](Desktop.html#paneUnderCursor) but return the
[hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") object instead located under the mouse cursor. Return
`None` if no pane tab is located under the mouse cursor.

This method does not search floating pane tabs that are not attached to
this desktop. Use [hou.ui.paneTabUnderCursor](ui.html#paneTabUnderCursor) to search all the
visible pane tabs, regardless of whether they are attached to this desktop.

Similar to hou.Desktop.paneUnderCursor but return the
hou.PaneTab object instead located under the mouse cursor.

---

# hou.Dialog

_Kind: unknown_



[hou](index.html)

# hou.Dialog class

Class representing a Houdini dialog.

This class represents only dialogs created by [hou.ui.createDialog](ui.html#createDialog).

Custom dialogs can be created with Houdini’s User Interface Script Language. An overview of the language can be found in the Houdini Development Kit (HDK) documentation, specifically in the “Houdini User Interface → The .ui Script Language” section.

## Methods 

`addCallback(name, callback)`

Register a callback function for the specified UI variable.

The function is invoked when the value of the UI variable changes and
receives no arguments.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.

Register a callback function for the specified UI variable.

`callbacks(name)` → `tuple` of `callbacks`

Return all callback functions registered with the given UI variable.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.

Return all callback functions registered with the given UI variable.

`destroy()`

Delete this dialog.

If you call methods on a Dialog instance after it has been destroyed,
Houdini will raise [hou.ObjectWasDeleted](ObjectWasDeleted.html "Raised when you try to access a reference to an object that has since been deleted.").

Delete this dialog.

`enableValue(name, onoff)`

Enable or disable the specified UI variable.

Set `onoff` to `True` to enable the variable.
Set `onoff` to `False` to disable the variable.

Raises TypeError if either `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.

Enable or disable the specified UI variable.

`menuItems(name)` → `tuple` of `str`

Return the menu entries for the specified UI variable.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the UI variable does not point to a
menu.

Return the menu entries for the specified UI variable.

`removeCallback(name, callback)`

Remove the specified callback function from the UI variable.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the specified callback is not
registered with the UI variable.

Remove the specified callback function from the UI variable.

`setMenuItems(name, items)`

Set the menu entries in the specified UI variable.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the UI variable does not point to a
menu.

Set the menu entries in the specified UI variable.

`setValue(name, value)`

Set the value of the specified UI variable.

Raises TypeError if either `name` or `value` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.

Set the value of the specified UI variable.

`value(name)`

Return the value of the given UI variable.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.

Return the value of the given UI variable.

`waitForValueToChangeTo(name, new_value)`

Wait for the specified UI variable to change its value to `new_value`.

This is a blocking call. The method will return execution when the
variable has changed to the desired value. Note that Houdini will remain
responsive even when this method is blocked waiting.

If the variable’s current value is already set to `new_value` then this
method will return immediately.

Raises TypeError if `name` is `None`.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no UI variable with the specified name
exists.

Wait for the specified UI variable to change its value to new\_value.

---

# hou.FloatingPanel

_Kind: unknown_



[hou](index.html)

# hou.FloatingPanel class

A floating window that contains one or more panes.

Much like a desktop, a floating panel contains panes. A floating panel
may be attached to a desktop, in which case it is saved with the desktop,
hidden when the desktop is closed, and shown when the desktop is opened.
You can use floating panels to create desktops that span multiple monitors.

When you create a new floating panel, for example, it contains a single pane,
which in turn contains a single pane tab showing the network editor.

Note that a floating panel may be locked to one particular pane tab. These
stripped down panels do not display the interface for adding new pane tabs or
splitting panes. In fact, these stripped down floating panels do not contain
any panes at all, and [hou.FloatingPanel.panes](FloatingPanel.html#panes) will return an empty tuple.
You can create such a stripped down floating panel with
[hou.Desktop.createFloatingPaneTab](Desktop.html#createFloatingPaneTab).

See [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") for more information about panes and pane tabs.

## Methods 

`name()` → `str`

Return the name of the floating panel. The panel’s name is displayed in
its window’s title.

Return the name of the floating panel.

`setName(name)`

Set this panel’s name. Any characters in the name that are not letters,
numbers, or underscores are replaced with underscores.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the name is an empty string.

Set this panel’s name.

`panes()` → tuple of [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Return all the panes inside the panel. As mentioned in the documentation
for this class, a floating panel may be stripped down and locked to one
particular pane tab, and these stripped down floating panels do not contain
any panes.

Return all the panes inside the panel.

`paneTabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return all the pane tabs that are in this floating panel, regardless of
which pane they are in.

Return all the pane tabs that are in this floating panel, regardless of
which pane they are in.

`paneTabOfType(type, index=0)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Find and return the pane tab with the desired type or `None` if no such
pane tab exists.

type

A [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enumerated variable.

index

If there are multiple tabs with the desired type, this parameter
determines which one is returned. Use `index=0` to return the first
found tab, `index=1` to return the second found tab, etc. By default,
index is 0.

Find and return the pane tab with the desired type or None if no such
pane tab exists.

`findPaneTab(name)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Return the pane tab with the given name, or `None` if no such tab exists.

Return the pane tab with the given name, or None if no such tab exists.

`close()`

Close the floating panel’s window, closing all the pane tabs inside it.

Close the floating panel’s window, closing all the pane tabs inside it.

`isAttachedToDesktop()` → `bool`

Return whether or not this panel is attached to the desktop. Panels
attached to the desktop are saved with the desktop and are opened when
the desktop is opened and closed when the desktop is closed.

See also [hou.FloatingPanel.attachToDesktop](FloatingPanel.html#attachToDesktop).

Return whether or not this panel is attached to the desktop.

`attachToDesktop(on)`

Attach this panel to the desktop. See
[hou.FloatingPanel.isAttachedToDesktop](FloatingPanel.html#isAttachedToDesktop) for more information.

Attach this panel to the desktop.

`containsPlaybar()` → `bool`

Return whether or not this panel contains Houdini’s playbar.

See also [hou.FloatingPanel.setContainsPlaybar](FloatingPanel.html#setContainsPlaybar).

Return whether or not this panel contains Houdini’s playbar.

`setContainsPlaybar(on)`

If `on` is True, move Houdini’s playbar to this panel. Otherwise, move
it back to the main desktop window.

See also [hou.FloatingPanel.containsPlaybar](FloatingPanel.html#containsPlaybar).

If on is True, move Houdini’s playbar to this panel.

`containsShelf()` → `bool`

Return whether or not this panel contains Houdini’s shelf.

See also [hou.FloatingPanel.setContainsShelf](FloatingPanel.html#setContainsShelf).

Return whether or not this panel contains Houdini’s shelf.

`setContainsShelf(on)`

If `on` is True, move Houdini’s shelf to this panel. Otherwise, move
it back to the main desktop window.

See also [hou.FloatingPanel.containsShelf](FloatingPanel.html#containsShelf).

If on is True, move Houdini’s shelf to this panel.

`containsStatusBar()` → `bool`

Return whether or not this panel contains Houdini’s status bar (the bar
at the bottom of the desktop for status messages).

See also [hou.FloatingPanel.setContainsStatusBar](FloatingPanel.html#setContainsStatusBar).

Return whether or not this panel contains Houdini’s status bar (the bar
at the bottom of the desktop for status messages).

`setContainsStatusBar(on)`

If `on` is True, move Houdini’s status bar to this panel. Otherwise, move
it back to the main desktop window.

See also [hou.FloatingPanel.containsStatusBar](FloatingPanel.html#containsStatusBar).

If on is True, move Houdini’s status bar to this panel.

`containsMenuBar()` → `bool`

Return whether or not this panel contains Houdini’s main menu bar.

See also [hou.FloatingPanel.setContainsMenuBar](FloatingPanel.html#setContainsMenuBar).

Return whether or not this panel contains Houdini’s main menu bar.

`setContainsMenuBar(on)`

If `on` is True, move Houdini’s main menu bar to this panel. Otherwise,
move it back to the main desktop window.

See also [hou.FloatingPanel.containsMenuBar](FloatingPanel.html#containsMenuBar).

If on is True, move Houdini’s main menu bar to this panel.

`isFullscreen()` → `bool`

Return whether or not this panel is in full screen mode.

See also [hou.FloatingPanel.setIsFullscreen](FloatingPanel.html#setIsFullscreen).

Return whether or not this panel is in full screen mode.

`setIsFullscreen(on)`

Set whether or not this panel is in full screen mode.

See also [hou.FloatingPanel.isFullscreen](FloatingPanel.html#isFullscreen).

Set whether or not this panel is in full screen mode.

`position()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the desktop position (in pixels) of the floating panel window.

Return the desktop position (in pixels) of the floating panel window.

`setPosition(position)`

Move the floating panel window to the specified desktop position (in
pixels).

Raise TypeError if `position` does not contain exactly two values.

Move the floating panel window to the specified desktop position (in
pixels).

`size()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the floating panel window’s size (in pixels).

Return the floating panel window’s size (in pixels).

`setSize(size)`

Resize the floating panel window (in pixels).

Raise TypeError if `size` does not contain exactly two values.
Raise TypeError if `size` contains a value that is less than or
equal to zero.

Resize the floating panel window (in pixels).

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the floating panel.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the floating panel.

---

# hou.HelpBrowser

_Kind: unknown_



[hou](index.html)

# hou.HelpBrowser class

Class representing a help browser pane tab. Provides methods for controlling
the help browser.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - **hou.HelpBrowser** |

## Methods 

`displayHelp(node_type)`

Loads the help for the specified node type.

Raises HOM\_ObjectWasDeleted if the help browser pane tab was deleted.

Loads the help for the specified node type.

`displayHelpPath(help_path)`

Loads the help for the specified help path. The path can either be a
Houdini help URL (i.e. op:Sop/copy, tool:curve) or a raw help path (i.e.
/nodes/sop/copy, shelf/curve).

Loads the help for the specified help path.

`displayHelpPyPanel(interface_name)`

Loads the help for the python panel with the specified name.

Raises HOM\_Error if the interface name is invalid.

Loads the help for the python panel with the specified name.

`homePage()` → `str`

Returns the home page URL of this help browser.

Raises HOM\_ObjectWasDeleted if the help browser pane tab was deleted.

Returns the home page URL of this help browser.

`setHomePage(home_page)`

Sets the home page for this help browser to the specified URL.

Raises HOM\_ObjectWasDeleted if the help browser pane tab was deleted, and
raises HOM\_Error if home\_page is not given.

Sets the home page for this help browser to the specified URL.

`setUrl(url)`

Loads the specified URL.

Raises HOM\_ObjectWasDeleted if the help browser pane tab was deleted, and
raises HOM\_Error if url is not given.

Loads the specified URL.

`showUI(show)`

Shows or hides the help browser’s navigation controls.

Raises HOM\_ObjectWasDeleted if the help browser pane tab was deleted.

Shows or hides the help browser’s navigation controls.

`url()` → `str`

Return the current URL of this help browser.

Raises HOM\_ObjectWasDeleted if the help browser pane tab was deleted.

Return the current URL of this help browser.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

---

# hou.IPRViewer

_Kind: unknown_



[hou](index.html)

# hou.IPRViewer class

An interactive preview render (IPR) window.

|  |  |
| --- | --- |
| Inheritance | - [hou.Pane](Pane.html)  - **hou.IPRViewer** |

The IPR viewer progressively refines a render, first providing a rough view
of the rendered image and eventually providing the fully rendered image.
When you change a shader value, move an object, etc., the viewer will re-render
the image.

When you Ctrl+click on a pixel in the rendered image, Houdini searches
`$HOUDINI_PATH` for `scripts/ipr/pickpixel.py` and runs it. The version of
this file that ships with Houdini pops up the shader contributing the pixel, or
an information window if there is is no shader. If Houdini cannot find that
Python file it then looks for the Hscript file `scripts/ipr/pickpixel.cmd`.

When you drag a SHOP node onto the rendered image, Houdini searches for
and runs `scripts/ipr/dragdrop.py`. By default, this script assigns the
SHOP to the object contributing the pixel. If it cannot find a Python
version, Houdini then looks for `scripts/ipr/dragdrop.cmd`.

Note that shelf scripts can access the last location the user clicked on with
[hou.IPRViewer.lastClickLocation](IPRViewer.html#lastClickLocation).

## Methods 

`isPaused()` → `bool`

Indicates whether the IPR session is paused. If there is
no active session, this returns false.

Indicates whether the IPR session is paused.

`isRendering()` → `bool`

Indicates whether the IPR session has an render in progress. Returns
True even if the render is paused.

Indicates whether the IPR session has an render in progress.

`isActive()` → `bool`

Indicates whether an active IPR sessions exists.

Indicates whether an active IPR sessions exists.

`killRender()`

Kills the active IPR session (if there is one).

Kills the active IPR session (if there is one).

`pauseRender()`

Pauses the active IPR session (if there is one).

Pauses the active IPR session (if there is one).

`resumeRender()`

Resumes the active IPR session (if there is one).

Resumes the active IPR session (if there is one).

`startRender()`

Start a new render if there is no active IPR session or issue a
re-render if there is one.

Start a new render if there is no active IPR session or issue a
re-render if there is one.

`isPreviewOn()` → `bool`

Return whether or not the Preview checkbox is checked. When it is
unchecked, the viewer will not progressively refine the image using IPR,
and will instead use the rendering engine from the ROP node to render it.

See also [hou.IPRViewer.setPreview](IPRViewer.html#setPreview).

Return whether or not the Preview checkbox is checked.

`setPreview(on)`

Check or uncheck the Preview checkbox.

See [hou.IPRViewer.isPreviewOn](IPRViewer.html#isPreviewOn) for more information.

Check or uncheck the Preview checkbox.

`isAutoSaveOn()` → `bool`

Returns whether or not the Auto Save toggle is selected. When turned on,
IPR will periodically save the render progress to the auto save file path.
The time between saves can be configured by setting the auto save time.

See also [hou.IPRViewer.setAutoSave](IPRViewer.html#setAutoSave).

Returns whether or not the Auto Save toggle is selected.

`setAutoSave(on)`

Set or unset the Auto Save toggle.

See [hou.IPRViewer.isAutoSaveOn](IPRViewer.html#isAutoSaveOn) for more information.

Set or unset the Auto Save toggle.

`autoSavePath()` → `str`

Returns the render save path. This is the path that is used when the IPR
viewer is set to automatically save render progress to disk.

See also [hou.IPRViewer.setSavePath](IPRViewer.html#setSavePath).

Returns the render save path.

`setAutoSavePath(path)`

Sets the render progress save path.

See also [hou.IPRViewer.autoSavePath](IPRViewer.html#autoSavePath) for more information.

Sets the render progress save path.

`autoSaveTime()` → `float`

Returns the time between IPR auto saves in seconds. When auto saving is
on, a render progress image is written out at this rate.

See also [hou.IPRViewer.setAutoSaveTime](IPRViewer.html#setAutoSaveTime).

Returns the time between IPR auto saves in seconds.

`setAutoSaveTime(float)`

Sets the auto save time in seconds.

See also [hou.IPRViewer.autoSaveTime](IPRViewer.html#autoSaveTime) for more information.

Sets the auto save time in seconds.

`isAutoUpdateOn()` → `bool`

Return whether or not the Auto-Update checkbox is checked. When it is
unchecked, the viewer will not refresh when objects, shaders, lights, etc.
change. In this case, you can force a re-render by clicking on the Render
button.

See also [hou.IPRViewer.setAutoUpdate](IPRViewer.html#setAutoUpdate).

Return whether or not the Auto-Update checkbox is checked.

`setAutoUpdate(on)`

Check or uncheck the Auto-Update checkbox.

See [hou.IPRViewer.isAutoUpdateOn](IPRViewer.html#isAutoUpdateOn) for more information.

Check or uncheck the Auto-Update checkbox.

`delay()` → float

Return the contents of the viewer’s Delay field. This value determines how
long Houdini waits between when you change a parameter value and when it
starts re-rendering.

See also [hou.IPRViewer.setDelay](IPRViewer.html#setDelay) and [hou.IPRViewer.updateTime](IPRViewer.html#updateTime).

Return the contents of the viewer’s Delay field.

`setDelay(time)`

Set the contents of the viewer’s Delay field.

See [hou.IPRViewer.delay](IPRViewer.html#delay) for more information.

Set the contents of the viewer’s Delay field.

`updateTime()` → float

Return the contents of the viewer’s Update Time field. This value
determines approximately how long each progressive refinement should take.
Smaller values will produce more progressive renders where detail is
added more gradually.

See also [hou.IPRViewer.setUpdateTime](IPRViewer.html#setUpdateTime) and [hou.IPRViewer.delay](IPRViewer.html#delay).

Return the contents of the viewer’s Update Time field.

`setUpdateTime(time)`

Set the contents of the viewer’s Update Time field.

See [hou.IPRViewer.updateTime](IPRViewer.html#updateTime) for more information.

Set the contents of the viewer’s Update Time field.

`lastClickLocation()` → (`int`, `int`)

Return the x and y coordinates for the pixel location where the user last
clicked in the IPR viewer. Note that this location might be outside the
image: the x and y coordinates can be negative and can be greater than
or equal to the image resolution. Note that if the user never clicked in
the viewer, the x and y coordinates will be negative.

You would typically call this method from a shelf script. For example,
a user can click on a pixel in the IPR viewer and then click on the shelf
to perform an action on that pixel (e.g. display the shader parameters,
assign a shader, etc.).

Use [hou.IPRViewer.imageResolution](IPRViewer.html#imageResolution) to get the valid range for pixel
coordinates.

Note that when you Ctrl-click on a pixel, Houdini searches `$HOUDINI_PATH`
for `scripts/ipr/pickpixel.py` and runs it. This script can access the
viewer with `kwargs["viewer"]` and the location where the user clicked with
`kwargs["position"]`.

The following script opens a floating parameter window for the shader
corresponding to the pixel the user last clicked on.

```
viewer = hou.ui.paneTabOfType(hou.paneTabType.IPRViewer)
px, py = viewer.lastClickLocation()

if (px < 0 or px > viewer.imageResolution()[0] or
        py < 0 or py >= viewer.imageResolution()[1]):
    hou.ui.displayMessage("Click on the image and then run this script again")
else:
    material = viewer.materialNode(px, py)

    if material is not None:
        parm_window = hou.ui.curDesktop().createFloatingPaneTab(
            hou.paneTabType.Parm)
        parm_window.setCurrentNode(material)
        parm_window.setPin(True)
    else:
        hou.ui.displayMessage("Click on an object to bring up the shader.")
```

Return the x and y coordinates for the pixel location where the user last
clicked in the IPR viewer.

`ropNode()` → [hou.RopNode](RopNode.html "Represents a render output node.") or `None`

Return the ROP node that is selected in the viewer, or `None` if nothing
is selected.

Return the ROP node that is selected in the viewer, or None if nothing
is selected.

`setRopNode(rop_node)`

Set the ROP node to use for rendering.

Set the ROP node to use for rendering.

`imageResolution()` → (`int`, `int`)

Return the resolution of the image.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the viewer does not contain an image.

Return the resolution of the image.

`cropRegion()` → (`float`, `float`, `float`, `float`)

Return the `x0`, `x1`, `y0`, and `y1` normalized coordinates of the
subregion that is selected, where `(x0, y0)` is the bottom-left corner
and `(x1, y1)` is the top-right corner of the subregion.

You can optionally tell the IPR viewer to only re-render only a portion of
the image. To select a subportion of the image, hold down shift and
select the box.

Note that the bottom-left corner is `(0.0, 0.0)` and the top-right corner
is `(1.0, 1.0)`. For example, if the entire image is being rendered, this
method returns `(0.0, 1.0, 0.0, 1.0)`.

Return the x0, x1, y0, and y1 normalized coordinates of the
subregion that is selected, where (x0, y0) is the bottom-left corner
and (x1, y1) is the top-right corner of the subregion.

`planes()` → `tuple` of `str`

Return the names of the image planes in the rendered output.

Note that the special `Op_Id` image plane contains the
[hou.Node.sessionId](Node.html#sessionId) ids of the object nodes in the image. -1
indicates that there is no object node associated with the pixel.
Use [hou.IPRViewer.objectNode](IPRViewer.html#objectNode) to access the object corresponding to
that id.

Similarly, the `Prim_Id` plane contains the [hou.Prim.number](Prim.html#number) ids
of the primitives in the image. Use [hou.IPRViewer.prim](IPRViewer.html#prim) to access
the primitive corresponding to that id.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the viewer does not contain an image.

Return the names of the image planes in the rendered output.

`displayedPlane()` → `str`

Return the name of the currently-displayed image plane in the rendered output.

Note that the special `Op_Id` image plane contains the
[hou.Node.sessionId](Node.html#sessionId) ids of the object nodes in the image. -1
indicates that there is no object node associated with the pixel.
Use [hou.IPRViewer.objectNode](IPRViewer.html#objectNode) to access the object corresponding to
that id.

Similarly, the `Prim_Id` plane contains the [hou.Prim.number](Prim.html#number) ids
of the primitives in the image. Use [hou.IPRViewer.prim](IPRViewer.html#prim) to access
the primitive corresponding to that id.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the viewer does not contain an image.

Return the name of the currently-displayed image plane in the rendered output.

`pixel(plane_name, x, y)` → `tuple` of `float`

Return the value of a pixel in one plane of the image. This method returns
a tuple of 1 to 4 floats, depending on the type of image plane.

Note that the color plane is named `C`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the plane name is invalid, the pixel
location is outside the image, or the viewer does not contain an image.

You can determine the number of components in the image plane using the
following: `len(viewer.pixel(plane_name, 0, 0))`.

```
>>> viewer.pixel("C", 300, 200)
(0.69970703125, 0.46728515625, 0.289794921875, 1.0)
```

Return the value of a pixel in one plane of the image.

`pixels(plane_name)` → `tuple` of `tuple` of `float`

Returns the value of all pixels in one plane of the image. This method
returns a tuple of tuples of 1 to 4 floats, depending on the type of image
plane. The results are in row-major order, starting at the bottom left
corner of the IPR image.

Note that the color plane is named `C`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the plane name is invalid or the viewer
does not contain an image.

```
>>> all_pixels = viewer.pixels("C")
>>> width = viewer.imageResolution()[0]
>>> all_pixels[width*200 + 300]
(0.69970703125, 0.46728515625, 0.289794921875, 1.0)
```

Returns the value of all pixels in one plane of the image.

`evaluatedStyleSheetJSON(x, y)` → `str`

Returns a JSON string describing the material style sheet at a given
pixel. If no style sheet is active, an empty string is returned.

Returns a JSON string describing the material style sheet at a given
pixel.

`evaluatedStyleSheetPaths(x, y)` → `tuple` of `str`

Returns a list of paths to the styles that contribute to the style sheet
at the current pixel.

Returns a list of paths to the styles that contribute to the style sheet
at the current pixel.

`saveFrame(file_path, snapshot=0, xres=-1, yres=-1, color='C', alpha='C', scope='*', lut='', gamma=1.0, convert=True)` → `bool`

Saves the current IPR render to the specified file path. It is possible to
save an in progress/incomplete render.

The output image type is inferred from the file extension on the provided
file path. The `snapshot` parameter controls which IPR snapshot to save. A
value of 0 indicates the active render.

The native IPR resolution is used by default, however a custom resolution
can be specified with the `xres` and `yres` parameters. The `color` and
`alpha` parameters control which render planes are used when writing RGBA
images like .jpg or .png. If a deep image format such as .pic or .exr
is used, the scope parameter can be used to specify which image planes
to include in the output.

Saves the current IPR render to the specified file path.

`objectNode(x, y)` → [hou.ObjNode](ObjNode.html "An instance of an object node in the Houdini scene.") or `None`

Return the object node contributing the pixel at the specified location,
or `None` if there is no object at the pixel or if the pixel location
is outside the image bounds

The following function returns the SOP node containing the geometry that
contributes the pixel to the final image:

```
def sopNode(viewer, x, y):
    obj_node = viewer.objectNode(x, y)
    return (obj_node.renderNode() if obj_node is not None else None)
```

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the viewer does not contain an image.

Return the object node contributing the pixel at the specified location,
or None if there is no object at the pixel or if the pixel location
is outside the image bounds

`prim(x, y)` → [hou.Prim](Prim.html "Each Prim resides inside a Geometry object and stores some sort of 3D
geometric primitive, like a polygon, a NURBS curve, or a volume.  Each
primitive usually contains a set of Vertex objects, each of which references a
Point object.") or `None`

Return the geometry primitive contributing the pixel at the specified
location, or `None` if there is nothing at the pixel or if the pixel
location is outside the image bounds

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the viewer does not contain an image.

Return the geometry primitive contributing the pixel at the specified
location, or None if there is nothing at the pixel or if the pixel
location is outside the image bounds

`materialNode(x, y)` → [hou.ShopNode](ShopNode.html "The base class for all SHOP nodes in Houdini.  An instance of this class
corresponds to exactly one instance of a node in Houdini.") or `None`

Return the SHOP node contributing the pixel at the specified location, or
`None` if there is nothing at the pixel, the pixel location is outside the
image bounds, or there is no shader on the geometry.

This method first checks the primitive corresponding to the pixel and
returns the SHOP corresponding to its `shop_materialpath` attribute.
If the primitive does not have this attribute then it returns the SHOP
assigned to the object. If no SHOP is assigned to the object, it returns
`None`.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the viewer does not contain an image.

Return the SHOP node contributing the pixel at the specified location, or
None if there is nothing at the pixel, the pixel location is outside the
image bounds, or there is no shader on the geometry.

## Color Correction 

These functions set or query the OpenColorIO settings for the viewer (see [OpenColorIO Support](../../io/ocio.html)).

`usingOCIO()` → `bool`

Query if OpenColorIO is being used for color correction in the viewer.

Query if OpenColorIO is being used for color correction in the viewer.

`setUsingOCIO(enable)`

Enable or disable OpenColorIO for color correction in the viewer.

Enable or disable OpenColorIO for color correction in the viewer.

`setOCIODisplayView(display="", view="")`

Set the OpenColorIO display name, view name, or both. The display and view
together define the output colorspace for the viewer, and any number of
color transforms (Looks) to be performed on the linear viewport image.

Set the OpenColorIO display name, view name, or both.

`getOCIODisplay()` → `str`

Return the current OpenColorIO display used for color correction.

Return the current OpenColorIO display used for color correction.

`getOCIOView()` → `str`

Return the current OpenColorIO view used for color correction.

Return the current OpenColorIO view used for color correction.

## Methods from [hou.Pane](Pane.html) 

`tabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the pane tabs in this pane.

Return the pane tabs in this pane.

`tabOfType(type, index=0)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Find and return a pane tab with the desired type, or `None` if no such tab
exists in the pane.

If there are multiple tabs in the pane with the desired type, then the
first found tab is returned. Use `index` to return the other tabs. For
example, use `index=0` to return the first found tab, use `index=1` to
return the second found tab, etc.

See also [hou.ui.paneTabOfType](ui.html#paneTabOfType).

Find and return a pane tab with the desired type, or None if no such tab
exists in the pane.

`currentTab()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the currently focused pane tab.

See also [hou.PaneTab.setIsCurrentTab](PaneTab.html#setIsCurrentTab).

Return the currently focused pane tab.

`createTab(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab with the desired type and return it. The new pane
tab will be current (i.e. it will be the pane tab that’s open).

Create a new pane tab with the desired type and return it.

`splitHorizontally()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Split the pane, adding a new pane to the right, and return the new pane.
The new pane will have a single tab whose type is the same as the type of
this pane’s current tab.

See also [hou.Pane.splitVertically](Pane.html#splitVertically).

Split the pane, adding a new pane to the right, and return the new pane.

`splitVertically()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Split the pane, adding a new pane to the bottom, and return the new pane.
The new pane will have a single tab whose type is the same as the type of
this pane’s current tab.

See also [hou.Pane.splitHorizontally](Pane.html#splitHorizontally).

Split the pane, adding a new pane to the bottom, and return the new pane.

`desktop()` → [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") or `None`

Return the desktop in which this pane exists, or `None` if it is in
a floating panel that’s not attached to the desktop.

Return the desktop in which this pane exists, or None if it is in
a floating panel that’s not attached to the desktop.

`isMaximized()` → `bool`

Return `True` if this pane is maximized.

Return True if this pane is maximized.

`setIsMaximized(on)`

Set the maximized state of this pane.

Set the maximized state of this pane.

`getSplitParent()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the parent split pane if the Pane is nested under a split.

Return the parent split pane if the Pane is nested under a split.

`getSplitChild(self,index)` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the split child Pane at index if the Pane is a split.

Return the split child Pane at index if the Pane is a split.

`splitSwap()`

Swap the left and right panes of an horizontal split Pane.
Swap the top and bottom panes of a vertical split Pane.

Swap the left and right panes of an horizontal split Pane.

`splitRotate()`

Turn an horizontal split Pane into a vertical split Pane.

Turn an horizontal split Pane into a vertical split Pane.

`isSplitMinimized()` → `bool`

Return True if the Pane is minimized on the split.
A split can’t be minimized and maximized at the same time.
In its default state, a split is not minimized and not maximized.

Return True if the Pane is minimized on the split.

`isSplitMaximized()` → `bool`

Return True if the Pane is maximized on the split.
A split can’t be minimized and maximized at the same time.
In its default state, a split is not minimized and not maximized.

Return True if the Pane is maximized on the split.

`setIsSplitMaximized(on)` → `bool`

Set the maximized state of a split.

Set the maximized state of a split.

`isSplit()` → `bool`

Return True if the pane is a split.

Return True if the pane is a split.

`setSplitFraction(self,fraction)`

Set the split fraction of the parent split.

Set the split fraction of the parent split.

`getSplitFraction(self,fraction)` → `double`

Return the split fraction of the parent split.

Return the split fraction of the parent split.

`setSplitDirection(self,dir)`

Set the split direction of the parent split.

Set the split direction of the parent split.

`getSplitDirection(self,dir)` → `double`

Return the split direction of the parent split.

Return the split direction of the parent split.

`isShowingPaneTabs()` → `bool`

Return True if the Pane is showing pane tabs.

Return True if the Pane is showing pane tabs.

`setShowPaneTabs(self,on)`

Show or Hide the pane tabs bar.

This method is deprecated in favor of `showPaneTabs`.

Show or Hide the pane tabs bar.

`showPaneTabs(self,on)`

Show or Hide the pane tabs bar.

Show or Hide the pane tabs bar.

`isShowingPaneTabsStow()` → `bool`

Return True if the Pane is showing the pane tabs stow bar when pane tabs
are hidden.

Return True if the Pane is showing the pane tabs stow bar when pane tabs
are hidden.

`showPaneTabsStow(self,on)`

Show or Hide the pane tabs stow bar button when pane tabs are hidden.

Show or Hide the pane tabs stow bar button when pane tabs are hidden.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

---

# hou.NetworkAnimValue

_Kind: unknown_



[hou](index.html)

# hou.NetworkAnimValue class

A value to adjust the appearance of a network editor without changing the underlying node data.

The [hou.NetworkEditor](NetworkEditor.html "Represents a Network Editor panetab.") pane allows network items to be moved or resized
by user interactions without actually changing the node positions or sizes.
This is accomplished by associating each `NetworkAnimValue` with a network item
through the [hou.NetworkEditor.setAdjustments](NetworkEditor.html#setAdjustments) method. `NetworkAnimValue`s
can either represent a single value, or they can represent an animation from
one value to another. The actual animation is displayed automatically by the
network editor.

For example, to following code would animate the position of a couple of
nodes:

```
>>> editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
>>> n1 = hou.node('/obj/geo1')
>>> pos1 = n1.position()
>>> newpos1 = pos1 + hou.Vector2(5, 5)
>>> anim1 = hou.NetworkAnimValue(1.0, pos1, newpos1)
>>> n2 = hou.node('/obj/geo2')
>>> pos2 = n2.position()
>>> newpos2 = pos2 + hou.Vector2(5, 5)
>>> anim2 = hou.NetworkAnimValue(1.0, pos2, newpos2)
>>> editor.setAdjustments([n1, n2], [anim1, anim2], auto_remove=True)
>>> n1.setPosition(newpos1)
>>> n2.setPosition(newpos2)
```

Note that the new positions are set on the nodes immediately. But the
animation starts them at their original positions, and makes it look like they
move slowly to their new positions. Also note that the `auto_remove` parameter
in the call to `setAdjustments()` has been set to `True`. This is because we
are using the adjustments only to animate the nodes to their new positions,
which have already been set. Once the animation is complete, the adjustments
can be thrown away. Without this parameter, the adjustments would remain on
the network editor until the next call the `setAdjustments`.

## Methods 

`__init__(value)`

Construct a new adjustment value that does not change over time. The value
can be a float, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), or
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."). To adjust a node or other item’s position, use a
[hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") value. To adjust a size and position (such as for a
[hou.NetworkBox](NetworkBox.html "Represents a network box.")) use a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), where the values within the
vector are `hou.Vector4(x_position, y_position, width, height)`.

The values provided are absolute values, not offsets.

Construct a new adjustment value that does not change over time.

`__init__(duration, value_start, value_end)`

Construct a new adjustment value that does change over time. The value
can be a float, [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), [hou.Vector3](Vector3.html "A sequence of 3 floating point values, with associated mathematical
operations."), or
[hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."). To animate a node or other item’s position, use a
[hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") value. To animate a size and position (such as for a
[hou.NetworkBox](NetworkBox.html "Represents a network box.")) use a [hou.Vector4](Vector4.html "A sequence of 4 floating point values, with associated mathematical
operations."), where the values within the
vector are `hou.Vector4(x_position, y_position, width, height)`.

The `duration` value is expressed in the number of seconds to get from the
`value_start` to `value_end`. The values are interpolated linearly over
time. The values provided are absolute values, not offsets.

Construct a new adjustment value that does change over time.

---

# hou.NetworkEditor

_Kind: unknown_



[hou](index.html)

# hou.NetworkEditor class

Represents a Network Editor panetab.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - [hou.PathBasedPaneTab](PathBasedPaneTab.html)  - **hou.NetworkEditor** |

## Methods 

## Bounds and Transformations 

`cursorPosition(confine_to_view=True)` → `hou.Vector2`

Return the current mouse cursor position expressed in network view
coordinates. If `confine_to_view` is `True`, the returned value
will be clipped to the area of the network currently visible in the
network editor.

Here is an example of moving a node underneath the mouse cursor:

```
# Get the network editor.
net_editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)

# Get the node.
node = hou.node("/obj/myNode")

# Set the node's new position.
node.setPosition(net_editor.cursorPosition())
```

Return the current mouse cursor position expressed in network view
coordinates.

`isShowingConnectors()` → `bool`

Return True if the network editor zoom level is high enough that input
and output connectors are visible. This can be useful in network editor
event handlers that expect the user to click on a connector. If the
connectors are not visible, some alternative interaction is required.

Return True if the network editor zoom level is high enough that input
and output connectors are visible.

`isUnderCursor()` → `bool`

Return True if the network view is directly under the mouse cursor.
Return False if the mouse cursor position is outside of the network view
or if another window is directly under the mouse cursor.

Return True if the network view is directly under the mouse cursor.

`isPosInside(pos, ignore_floating_windows=True)` → `bool`

Return True if the [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") passed as the `pos` parameter is
inside the network view. The values in `pos` are mouse coordinates
expressed relative to the network editor pane.

`ignore_floating_windows`

When set to True, `isPosInside` will ignore any windows floating over
the network view at the given position and will return True as long as
the position is inside the network view area. When set to False,
`isPosInside` will additionally check for floating windows and will
return True if the position is inside the network view and if no other
window is on top of the network view at the given position.

Return True if the hou.Vector2 passed as the pos parameter is
inside the network view.

`setCursorPosition(pos)`

Moves the mouse cursor to the position specified by the [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")
`pos` parameter.

Moves the mouse cursor to the position specified by the hou.Vector2
pos parameter.

`screenBounds()` → [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.")

Return the screen space bounds of the network editor viewing area. This
does not include the menu bar, toolbar, or other UI elements. Only the area
where the network contents are displayed is returned. The bounds are
relative to the network area itself, so the lower left corner of the
returned bounding box will always be `(0, 0)`.

Return the screen space bounds of the network editor viewing area.

`visibleBounds()` → [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.")

Return the network space bounds of the network editor viewing area.

Return the network space bounds of the network editor viewing area.

`setVisibleBounds(bounds, transition_time=0.0, max_scale=0.0, set_center_when_scale_rejected=False)`

Sets the visible bounds of the network editor viewing area, expressed in
network space coordinates. This method will never alter the screen space
size or location of the network editor. If the area specified by the
`bounds` parameter has a different aspect ratio from the actual network
editor, this method will automatically adjust the bounds to ensure that
the area specified is fully visible.

`bounds`

A [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") specifying the area that should be visible
in the network editor.

`transition_time`

The amount of time, in seconds, over which the network editor will
animate the transition from the current visible bounds to the new
visible bounds.

`max_scale`

If set to a non-zero value, this parameter controls the maximum zoom
level that will be allowed. The default maximum scale used by the
network editor code is 100.

`set_centered_when_scale_rejected`

If set to `True`, but the new zoom level is determined to be the same
as the previous zoom, no change is made to the bounds at all. This
prevents a bounds change, that was intended as a pure zoom, from
inadvertently panning the view if the zoom doesn’t actually change.

Sets the visible bounds of the network editor viewing area, expressed in
network space coordinates.

`requestZoomReset()`

Request zoom reset so that all the items in the network will be visible.
Actual calculation happens in the next drawing.

Request zoom reset so that all the items in the network will be visible.

`isZoomResetRequested()`

Return True if there has been a request to reset zoom. This means the
visible bounds are not vaild until the next drawing. After the reset
this function will return False.

Return True if there has been a request to reset zoom.

`setLocatingEnabled(enabled)`

Enables or disables highlighting of UI elements under the mouse in the
network editor. When disabled, mouse events sent to the network editor
event processing code will never specify a located or selected UI element.
In some modes (such as when in a viewing state where mouse events only
modify the view) it is desirable to disable this behavior.

Enables or disables highlighting of UI elements under the mouse in the
network editor.

`locatingEnabled()` → `bool`

Return True if the network editor will highlight UI elements under the
mouse, and allow clicking on those UI elements.

Return True if the network editor will highlight UI elements under the
mouse, and allow clicking on those UI elements.

`lengthToScreen(len)` → `float`

Given a length value `len`, expressed in network units, return the
equivalent length in screen units (pixels). The result will depend on the
current zoom level of the network editor.

Given a length value len, expressed in network units, return the
equivalent length in screen units (pixels).

`lengthFromScreen(len)` → `float`

Given a length value `len`, expressed in screen units (pixels), return the
equivalent length in network units. The result will depend on the
current zoom level of the network editor.

Given a length value len, expressed in screen units (pixels), return the
equivalent length in network units.

`sizeToScreen(size)` → `hou.Vector2`

Given a box size value `size` as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), expressed in network
units, return the equivalent size in screen units (pixels). This is
equivalent to making two separate calls to `lengthToScreen()` for the
width and height. The result will depend on the current zoom level of the
network editor.

Given a box size value size as a hou.Vector2, expressed in network
units, return the equivalent size in screen units (pixels).

`sizeFromScreen(size)` → `hou.Vector2`

Given a box size value `size` as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), expressed in screen
units (pixels), return the equivalent size in network units. This is
equivalent to making two separate calls to `lengthFromScreen()` for the
width and height. The result will depend on the current zoom level of the
network editor.

Given a box size value size as a hou.Vector2, expressed in screen
units (pixels), return the equivalent size in network units.

`posToScreen(pos)` → `hou.Vector2`

Given a position value `pos` as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), expressed in network
units, return the equivalent position in screen units (pixels). The result
will depend on both the current zoom level and view position of the
network editor.

This method is intended to be used for drawing and positioning within the
network editor, so the returned screen coordinates are in pixels relative
to the lower left corner of the network editor window, rather than being
relative to a specific position on the user’s monitor. If the specified
position is not currently visible in the network editor pane, the resulting
screen position may be negative, or larger than the size of the network
editor pane (see [hou.NetworkEditor.visibleBounds](NetworkEditor.html#visibleBounds)).

Given a position value pos as a hou.Vector2, expressed in network
units, return the equivalent position in screen units (pixels).

`posFromScreen(pos)` → `hou.Vector2`

Given a position value `pos` as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), expressed in screen
units (pixels), return the equivalent position in network units. The result
will depend on both the current zoom level and view position of the
network editor.

See [hou.NetworkEditor.posToScreen](NetworkEditor.html#posToScreen) for more detail about the way the
screen position is interpreted by this method.

Given a position value pos as a hou.Vector2, expressed in screen
units (pixels), return the equivalent position in network units.

`overviewPosToScreen(pos)` → `hou.Vector2`

Given a position value `pos` as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), expressed in network
units, return the equivalent position in screen units (pixels) within the
overview gadget in the network editor. This method returns a value that
assumes the overview area is visible, even if it is not.

Given a position value pos as a hou.Vector2, expressed in network
units, return the equivalent position in screen units (pixels) within the
overview gadget in the network editor.

`overviewPosFromScreen(pos)` → `hou.Vector2`

Given a position value `pos` as a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations."), expressed in screen
units (pixels) within the overview gadget, return the equivalent position
in network units. This method returns a value that assumes the overview
area is visible, even if it is not. If the provided position is outside
the overview area, this method returns a value that assumes the overview
gadget extends as far as required to reach the specified coordinates.

Given a position value pos as a hou.Vector2, expressed in screen
units (pixels) within the overview gadget, return the equivalent position
in network units.

`overviewVisible()` → `bool`

Return a boolean indicating whether or not the overview gadget is
currently visible. This result reflects the true state of the overview
gadget even if the overview is configured to display automatically.

Return a boolean indicating whether or not the overview gadget is
currently visible.

`overviewVisibleIfAutomatic()` → `bool`

Return a boolean indicating whether or not the overview gadget would
currently be visible if it was configured to display automatically. In
other words, this method returns `True` if any part of the network is
currently outside the visible bounds of the editor.

Return a boolean indicating whether or not the overview gadget would
currently be visible if it was configured to display automatically.

## Selection and Highlighting 

`networkItemsInBox(pos1, pos2, for_drop=False, for_select=False)` → `tuple` of ([hou.NetworkItem](NetworkItem.html "The base class for all visible elements within a network."), `str`, `int`)

Return any network items inside the bounding box defined by the
[hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") points `pos1` and `pos2`. These points are specified in
screen space, which makes it easy to call this function given a mouse
position.

The returned tuple of triples are sorted in increasing distance from the
center of the specified bounding box. Each triple consists of a network
item (which may be a node, sticky note, wire, etc.), a string which
describes the part of the UI for that item that was found in the box, and
an optional index value which differentiates between different instances
of the same item/name combination. For example, if the connector for input
2 of the node `geo1` was the only thing inside the provided box, the
return value would be:

```
>>> editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
>>> editor.networkItemsInBox(pos1, pos2)
((<hou.ObjNode of type subnet at /obj/subnet1>, 'input', 2),)
```

One of `for_drop` or `for_select` may be set to `True` to use a different
criteria for deciding what a valid target is. By default, any UI widget
that highlights with the mouse over it will be returned by this method.
Setting `for_drop` to `True` will return only UI widgets that can be drop
targets. Setting `for_select` to `True` will only return UI widgets that
result in the item being selected when box picking.

Return any network items inside the bounding box defined by the
hou.Vector2 points pos1 and pos2.

`setDragSourceData(items)`

Controls the network items that are put into the drag and drop buffer.
The values in this buffer are only used when dragging items out of the
network editor (such as when the user drags a node from the network
editor onto a textport, or a parameter dialog.

Controls the network items that are put into the drag and drop buffer.

`setDragSourceWorkItem(work_item_id)`

Controls the Id of the [pdg.WorkItem](../../tops/pdg/WorkItem.html "A work item in the PDG graph.") that is stored into the drag and
drop buffer. The work item ID in the buffer is used when when dragging an
item from a TOP node into a textport, Python shell, etc.

Controls the Id of the pdg.WorkItem that is stored into the drag and
drop buffer.

`setDropTargetItem(item, name, index)`

When the user is performing a drag and drop operation within the network
editor, it is important that they receive some feedback about where the
thing they are dragging will be dropped if they let go of the mouse
button. This indication is provided by highlighting the drop target in the
UI. This method allows the current drop target to be specified in python
code. Usually the `item`, `name`, and `index` will be values returned in
one of the tuples from the `networkItemsInBox` method.

When the user is performing a drag and drop operation within the network
editor, it is important that they receive some feedback about where the
thing they are dragging will be dropped if they let go of the mouse
button.

`dropTargetItem()` → ([hou.NetworkItem](NetworkItem.html "The base class for all visible elements within a network."), `str`, `int`)

Return the currently set drop target item information. These are just the
values passed into the last call to `setDropTargetItem`.

Return the currently set drop target item information.

`setDecoratedItem(item, interactive)`

This method is similar to `setDropTargetItem` in that it tells the
network editor to highlight a particular item when drawing it. In the case
of the decorated item, however, only the network item needs to be provided.
The result of setting a node as the decorated item is to bring up the node
ring. Network dots may also be the decorated item, in which case the input
and output connectors for the dot are shown. The `interactive` boolean flag
indicates whether the user is allowed to interact with the decorations. If
not, the node ring is drawn faded, and its buttons cannot be clicked. This
non-interactive mode corresponds to having the Control key pressed while
moving the mouse around the network editor.

This method is similar to setDropTargetItem in that it tells the
network editor to highlight a particular item when drawing it.

`decoratedItem()` → `hou.NetworkItem`

Return the currently set decorated item. This is just the `item`
value passed into the last call to `setDecoratedItem`.

Return the currently set decorated item.

`decorationInteractive()` → `bool`

Return whether the currently decorated item is interactive. This is just
the `interactive` value passed into the last call to `setDecoratedItem`.

Return whether the currently decorated item is interactive.

`setPreSelectedItems(items)`

When box selecting items in the network, it is useful to be able to see
what will be selected if the mouse button is released. These items are
drawn to the overlay layer of the network editor canvas in a light blue
color with transparency. The network items passed as a tuple to this
method are the ones that get drawn with this pre-selection highlight.

When box selecting items in the network, it is useful to be able to see
what will be selected if the mouse button is released.

`preSelectedItems()` → tuple of `hou.NetworkItem`

Return the currently pre-selected items. These are just the
values passed into the last call to `setPreSelectedItems`.

Return the currently pre-selected items.

`selectedConnections()` → tuple of `hou.NodeConnection`

Return the currently selected wires.

Return the currently selected wires.

`clearAllSelected()`

For an OP network editor, the behavior is equivalent to
[hou.clearAllSelected()](clearAllSelected.html "Clears the selected state for all nodes, network boxes, and other subclasses
of hou.NetworkMovableItem in the Houdini session."), deselecting all network items and wires. For
an APEX network editor, this clears the selection for the current APEX
graph.

For an OP network editor, the behavior is equivalent to
hou.clearAllSelected(), deselecting all network items and wires.

`setNetworkBoxPendingRemovals(items)`

When moving items around the network, network boxes automatically resize
to contain their child items as they move. To indicate that items will
be removed from their network box, pass them as a tuple to this method.
Doing so will cause their network box containers to not resize to fit the
items as they move.

When moving items around the network, network boxes automatically resize
to contain their child items as they move.

`networkBoxPendingRemovals()` → tuple of `hou.NetworkMovableItem`

Return the items currently pending remove from their network box. These
are just the values passed into the last call to
`setNetworkBoxPendingRemovals`.

Return the items currently pending remove from their network box.

## Decoration 

`nodeShapes()` → tuple of `str`

Return a list of all valid node shape names. These are the values that can
be set into the user data of a node to control the shape of a specific
node. They are also the shape names that can be used as defaults for
node types.

This code sets a node to a random shape:

```
>>> import random
>>> editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
>>> shapes = editor.nodeShapes()
>>> hou.node('/obj/geo1').setUserData('nodeshape', random.choice(shapes))
```

Return a list of all valid node shape names.

`reloadNodeShapes()` → tuple of `str`

Forces all node shape files to be reloaded. This may cause new shapes to
become available, or existing shapes to be removed. Returns a tuple of
strings that indicate the name of each loaded node shape, and any error
messages generated while parsing each shape. Use `nodeShapes()` to get a
simple list of all successfully loaded shapes after calling this method.

Forces all node shape files to be reloaded.

`setFootprints(footprints)`

Configure the footprint rings that the network editor should display.
The `footprints` parameter must be a tuple of [hou.NetworkFootprint](NetworkFootprint.html "Describes the conditions under which a footprint ring should be displayed for a node in a network editor pane.")
objects. See that class for more information.

Configure the footprint rings that the network editor should display.

`footprints()` → `tuple` of [hou.NetworkFootprint](NetworkFootprint.html "Describes the conditions under which a footprint ring should be displayed for a node in a network editor pane.")

Return the current footprint configuration as a tuple of
[hou.NetworkFootprint](NetworkFootprint.html "Describes the conditions under which a footprint ring should be displayed for a node in a network editor pane.") objects. These are just the values passed into
the last call to `setFootprints`.

Return the current footprint configuration as a tuple of
hou.NetworkFootprint objects.

`setCursorMap(cursors)`

Tells the network editor which mouse cursor to use based on what UI widget
is under the mouse. This configuration is specified as a dictionary
mapping a tuple to a string. The string is the name of the cursor, which
can be any of the cursor file names from the `$HFS/houdini/config/Cursors`
directory. Each tuple consists of a string and an integer. The string is
the name of the UI widget, and the integer represents the specific index
value within that UI widget.

The following code sets the network editor to show a “connect” cursor for
all node inputs and outputs:

```
>>> editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
>>> editor.setCursorMap({
... ('input', -1): 'wire',
... ('output', -1): 'wire'
... })
```

The following code sets the network editor to show an appropriate resize
icon based on the specific section of the sticky note border under the
mouse:

```
>>> editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
>>> editor.setCursorMap({
... ('stickynoteborder', 0): 'arrowSWNE',
... ('stickynoteborder', 1): 'arrowLeftRight',
... ('stickynoteborder', 2): 'arrowNWSE',
... ('stickynoteborder', 3): 'arrowUpDown',
... ('stickynoteborder', 4): 'arrowSWNE',
... ('stickynoteborder', 5): 'arrowLeftRight',
... ('stickynoteborder', 6): 'arrowNWSE',
... ('stickynoteborder', 7): 'arrowUpDown'
... })
```

Tells the network editor which mouse cursor to use based on what UI widget
is under the mouse.

`cursorMap()` → `dict` of (`str`, `int`) to `str`

Return the current mouse cursor configuration. This will just be the
dictionary passed into the last call to `setCursorMap`.

Return the current mouse cursor configuration.

`setDefaultCursor(cursor_name)`

Tells the network editor which mouse cursor to use when none of the UI
mentioned in the dictionary sent to `setCursorMap()` is under the mouse.

Tells the network editor which mouse cursor to use when none of the UI
mentioned in the dictionary sent to setCursorMap() is under the mouse.

`defaultCursor()` → `str`

Return the default mouse cursor set by the last call to
`setDefaultCursor()`.

Return the default mouse cursor set by the last call to
setDefaultCursor().

`setBackgroundImages(images)`

Configures the background images to be displayed in the network editor.
The network editor saves and loads the image descriptions into the user
data for each network, which allows a different set of background images
for each network. The images are specified as a tuple of
[hou.NetworkImage](NetworkImage.html "Describes a background image that can be displayed in a network editor pane.") objects. See the documentation of that class for
more information.

Configures the background images to be displayed in the network editor.

`backgroundImages()` → `tuple` of [hou.NetworkImage](NetworkImage.html "Describes a background image that can be displayed in a network editor pane.")

Return the descriptors for the current set of background images being
displayed in the network editor. This will be the tuple passed into the
last call to `setBackgroundImages`.

Return the descriptors for the current set of background images being
displayed in the network editor.

`setAdjustments(items, adjustments, auto_remove=False)`

Configures temporary adjustments to the sizes and locations of network
items in the editor. The `items` parameter is a tuple of
[hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects. The `adjustments` parameter is a
tuple of [hou.NetworkAnimValue](NetworkAnimValue.html "A value to adjust the appearance of a network editor without changing the underlying node data.") objects to associate with each
network item in the `items` tuple. See the documentation of that class
for more information about specifying adjustments.

The `auto_remove` parameter may be set to `True` to indicate that the
network editor should automatically delete the adjustments once the
animation on them has completed. This is useful for animations performed
at the end of a user action, where the following events do not relate to
the changes being made, and so it is easier not to have to manage the
reset of the adjustment values explicitly in the future.

Configures temporary adjustments to the sizes and locations of network
items in the editor.

`setShapes(shapes)`

The `shapes` parameter specifies a tuple of [hou.NetworkShape](NetworkShape.html "The base class for extra shapes that can be drawn into a network editor.") objects
which will be drawn into the network editor. See documentation of the
network shape class and its subclasses for more information.

The shapes parameter specifies a tuple of hou.NetworkShape objects
which will be drawn into the network editor.

`setOverlayShapes(shapes)`

The `shapes` parameter specifies a tuple of [hou.NetworkShape](NetworkShape.html "The base class for extra shapes that can be drawn into a network editor.") objects
which will be drawn into the overlay layer of the network editor canvas.
See documentation of the network shape class and its subclasses for more
information.

The shapes parameter specifies a tuple of hou.NetworkShape objects
which will be drawn into the overlay layer of the network editor canvas.

`redraw()`

Forces the network editor to redraw. This may be necessary in cases where
your code updates aspects of your Houdini session which indirectly affect
the drawing of the network editor (such as changing default node shapes
and colors). Direct changes to the network (such as changing the shape or
color of a specific node) should automatically cause the network editor
to redraw. Only use this function when you see that a redraw is not
being triggered automatically by the your code.

Forces the network editor to redraw.

## Network Item Information 

`itemRect(item, adjusted=True)` → [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.")

Return the bounding rectangle of the [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")
specified by the `item` parameter. If the `adjusted` parameter is set to
`True`, any adjustments to this item’s size and position set in the most
recent call to `setAdjustments()` will be taken into account. If `False`,
these adjustments will be ignored. Note that for nodes, only the node
body is taken into account, not the node name, badges, or other
decorations.

Return the bounding rectangle of the hou.NetworkMovableItem
specified by the item parameter.

`itemInputPos(item, input_index, adjusted=True)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the center point of the input connector of the
[hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them.") specified by `item`. The
`input_index` parameter specifies the specific input of interest. For
network dots, this value must be zero. If the `adjusted` parameter is set
to `True`, any adjustments to this item’s size and position set in the
most recent call to `setAdjustments()` will be taken into account.
If `False`, these adjustments will be ignored.

Return the center point of the input connector of the
hou.Node or hou.NetworkDot specified by item.

`itemInputDir(item, input_index)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a normalized vector indicating the direction at which the wire
connected to the specified input should emerge from its connector. The
`item` parameter may be a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") or [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them."). The
`input_index` specifies which input is of interest. This value must be
zero if the item is a network dot.

Return a normalized vector indicating the direction at which the wire
connected to the specified input should emerge from its connector.

`itemOutputPos(item, output_index, adjusted=True)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the center point of the output connector of the
[hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)"), [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them."), or [hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet.")
specified by `item`. The `output_index` parameter specifies the specific
output of interest. For network dots and subnet indirect inputs, this value
must be zero. If the `adjusted` parameter is set to `True`, any
adjustments to this item’s size and position set in the most recent call to
`setAdjustments()` will be taken into account. If `False`, these
adjustments will be ignored.

Return the center point of the output connector of the
hou.Node, hou.NetworkDot, or hou.SubnetIndirectInput
specified by item.

`itemOutputDir(item, output_index)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return a normalized vector indicating the direction at which the wire
connected to the specified output should emerge from its connector. The
`item` parameter may be a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)"), [hou.NetworkDot](NetworkDot.html "A small dot in a network that allows wires to be routed along specific
paths without affecting the data passing through them."), or
[hou.SubnetIndirectInput](SubnetIndirectInput.html "A node-like item that appears inside subnets and corresponds to the
node wired into the subnet."). The `output_index` specifies which output
is of interest. This value must be zero if the item is a network dot or
subnet indirect input.

Return a normalized vector indicating the direction at which the wire
connected to the specified output should emerge from its connector.

`allVisibleRects(ignore_items)` → `tuple` of ([hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes."), [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region."))

This method is equivalent to calling `itemRect()` for every network item
that is currently visible in the network editor. Getting these results in
a single method call is significantly faster, and eliminates the need to
test each item for visibility. This method is used for finding items to
snap against when moving nodes. The `ignore_items` parameter is a tuple
of [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects that should not be returned in
the result tuple.

This method is equivalent to calling itemRect() for every network item
that is currently visible in the network editor.

## Prompts 

`setTooltip(tooltip)`

Sets the tooltip string that should be shown under the mouse if it remains
stationary for a short time. This string should generally be set to
correspond to the network item currently under the mouse cursor. Because
it appears after a delay, it is okay to make this text more verbose than
the prompt text passed to `setPromptText()`.

Sets the tooltip string that should be shown under the mouse if it remains
stationary for a short time.

`tooltip()` → `str`

Return the current tooltip string. This is the value that was last passed
to the `setTooltip()` method.

Return the current tooltip string.

`setPrompt(prompt)`

Sets the prompt text that appears at the bottom of the network editor.
This string should generally be set to correspond to the network item
currently under the mouse cursor. This text should be fairly brief.
More detailed information can be put into the tooltip through the
`setTooltip()` method.

Sets the prompt text that appears at the bottom of the network editor.

`prompt()` → `str`

Return the current prompt string. This is the value that was last passed
to the `setPromptText()` method.

Return the current prompt string.

`flashMessage(image, message, duration)`

Causes a message to appear briefly in the upper left corner of the network
editor, then fade away. The `image` parameter specifies an icon or image
file that should be displayed along with the text specified in the
`message` parameter. Either of these parameters may be `None` if only
an image or only text is desired. The `duration` parameter specifies the
time in seconds before the message should fade away.

Causes a message to appear briefly in the upper left corner of the network
editor, then fade away.

## Standard Menus and Editors 

`openTabMenu(key=None, auto_place=False, branch=False, src_item=None, src_connector_index=-1, dest_item=None, dest_connector_index=-1, node_position=None, src_items=[], src_indexes=[], dest_items=[], dest_indexes=[])`

Opens the tab menu in the network editor. When the user chooses a tool
from the tab menu, the parameters passed to this function determine the
context information that will be sent to the tool script. Generally, most
tools treat these parameters in a consistent way as described below.

`key`

The key used (if any) to open the menu. This same key pressed with
the menu up will cause the menu to close.

`auto_place`

Set to `True` to make the tab menu turn on auto placement when a
tool is chosen from the menu. The new node will be placed at a
position determined automatically by the tab menu based on the
source and destination nodes.

`branch`

Set to `True` to cause the new node to create a new branch instead
of inserting the new node between the source and destination nodes.

`src_item`

The node, dot, or subnet indirect input that will be connected to the
input of the new node created by the tab menu.

`src_item_connector_index`

The output index of the node that will be connected to the input of
the new node created by the tab menu.

`dest_item`

The node or dot that will be connected to the output of the new node
created by the tab menu.

`dest_connector_index`

The input index of the node or dot that will be connected to the
output of the new node created by the tab menu.

`node_position`

The location to use for the new node created by the tab menu.

`src_items`

A list of nodes, dot, or subnet indirect inputs that will be connected
to the input of the new node created by the tab menu. This parameter
(and all other list-based source and destination paramaters) take
precedence over the single item parameters if both are specified.

`src_item_connector_indexes`

A list of output indexes of the nodes that will be connected to the
input of the new node created by the tab menu.

`dest_items`

A list of nodes or dots that will be connected to the output of the
new node created by the tab menu.

`dest_connector_indexes`

A list of input indexes of the nodes or dots that will be connected to
the output of the new node created by the tab menu.

Opens the tab menu in the network editor.

`openNodeMenu(node = None, items = [])`

Brings up a node context menu under the current mouse position. The
two parameters contol which node(s) will be affected by the menu option
chosen by the user. If a [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") object is specified in the
`node` parameter, the menu operation will affect that node, and, if that
node is currently selected, all other selected network items will also be
affected. If the `items` parameter is passed a non-empty list of
[hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.") objects, those items and only those items
will be affected by the menu, regardless of the current selection.

If the chosen menu item only operates on a single node, the original
`node` parameter value or the last [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") object in the
`items` list will be affected. If the selected menu item can
affect multiple nodes, all nodes will be affected. And in the few cases
where network items other than nodes may be altered by a menu item, all
items (nodes or otherwise) will be affected.

Brings up a node context menu under the current mouse position.

`openVopEffectsMenu(node, input_index)`

Brings up the VOP node effects menu for the [hou.VopNode](VopNode.html "Represents a VOP (VEX Operator) node.") specified in
the `node` parameter, at the input specified by the `input_index`
parameter.

Brings up the VOP node effects menu for the hou.VopNode specified in
the node parameter, at the input specified by the input\_index
parameter.

`openVopOutputInfoMenu(node, output_index)`

Brings up the VOP node output info menu for the [hou.VopNode](VopNode.html "Represents a VOP (VEX Operator) node.") specified
in the `node` parameter, at the output specified by the `output_index`
parameter. This menu is used to control the behavior of the VOP node when
the Debug or Bypass flags are enabled.

Brings up the VOP node output info menu for the hou.VopNode specified
in the node parameter, at the output specified by the output\_index
parameter.

`openCommentEditor(item, select_all = False)` → `int`

Opens an input field for editing the comment of the network box specified
in the `item` parameter. Returns an integer id which is passed to the
network editor as part of an event indicating when the user finishes
editing the text.

If `select_all` is set to `True`, the editor is opened with all text
selected.

Opens an input field for editing the comment of the network box specified
in the item parameter.

`openFloatingParameterEditor(node)`

Opens a floating parameter dialog for the given node.

Opens a floating parameter dialog for the given node.

`openNameEditor(item, select_all = False)` → `int`

Opens an input field for editing the name of the node specified in the
`item` parameter. Returns an integer id which is passed to the
network editor as part of an event indicating when the user finishes
editing the text.

If `select_all` is set to `True`, the editor is opened with all text
selected.

Opens an input field for editing the name of the node specified in the
item parameter.

`openNoteEditor(stickynote, select_all = False)` → `int`

Opens an input field for editing the text of the sticky note specified in
the `stickynote` parameter. Returns an integer id which is passed to the
network editor as part of an event indicating when the user finishes
editing the text.

If `select_all` is set to `True`, the editor is opened with all text
selected.

Opens an input field for editing the text of the sticky note specified in
the stickynote parameter.

`closeTextEditor(id, apply_changes = True)`

Immediately closes and commits any changes made to input fields opened
with the `openNameEditor()`, `openCommentEditor()`, or `openNoteEditor()`
methods. The `id` parameter is the value returned by the method that
opened the editor. Set the `apply_changes` parameter to `False` if the
changes made to the input field should not be applied.

Immediately closes and commits any changes made to input fields opened
with the openNameEditor(), openCommentEditor(), or openNoteEditor()
methods.

`runShelfTool(tool_name)`

Run the named shelf tool in the network editor.

Run the named shelf tool in the network editor.

## Event Handling 

`scheduleTimerEvent(seconds)` → `int`

Requests that a timer event be sent to the network editor after `seconds`
has elapsed. The returned integer id is included in the triggered event
to differentiate between timers if more than one is scheduled at a time.

Requests that a timer event be sent to the network editor after seconds
has elapsed.

`handleCurrentKeyboardEvent(resend=False)`

Requests that the network editor handle the current keyboard event. This
method only makes sense when handling a keyboard event.

If the `resend` parameter is set to `True`, the keyboard event is sent to
the network editor’s python handling code a second time rather than the
network editor handling the keyboard event itself. This is useful if the
network editor is in a state or mode that does not know how to handle a
key, but which the state recognizes as one that should exit the current
state, and possibly trigger some other python event handling code. This
parameter is used in the state for selecting the position of a new node if
the Tab key is pressed (which exits the positions selection state, and
triggers a new Tab menu instead).

If this method is not called when handling a keyboard event, the network
editor assumes that the python event handling code has handled the keyboard
event.

Requests that the network editor handle the current keyboard event.

`setVolatileHotkeys(hotkey_symbols)`

The `hotkey_symbols` parameter specifies a tuple of hotkey symbols whose
bound keys should be processed as volatile keys. This means they generate a
`"keydown"` event when the key is pressed, and a `"keyup"` event when the
key is released. All other keys simply send a `"keyhit"` event after the
key is released, with no notification when the key is first pressed.

The hotkey\_symbols parameter specifies a tuple of hotkey symbols whose
bound keys should be processed as volatile keys.

`isVolatileHotkeyDown(hotkey_symbol)` → `bool`

Return `True` if a key bound to the specified hotkey symbol is currently
pressed. This allows the current state of a volatile key to be tested
without seeing the `"keydown"` event triggered when the user pressed the
key. Calling this method with a hotkey symbol that has not been registered
through the `setVolatileHotkeys` method will always return `False` even if
a key bound to the hotkey symbol is currently pressed.

Return True if a key bound to the specified hotkey symbol is currently
pressed.

`hotkeyAssignments(hotkey_symbols)` → tuple`of`tuple`of`str`

Return a tuple of strings that represent the hotkeys currently assigned to
each action associated with a tuple hotkey symbols. The key strings are of
the form returned by the [hou.ui.hotkeys](ui.html#hotkeys) method, which is a
combination of the symbol on the key, and any modifier keys involved, such
as `"Ctrl+Shift+G"`.

Return a tuple of strings that represent the hotkeys currently assigned to
each action associated with a tuple hotkey symbols.

`pushEventContext(module, data)` → `bool`

Causes all future events generated in the network editor to be passed to
the python module specified by `module` (which is `import`ed by the event
handling code). The `data` parameter should be a python `dict` which can
contain any additional information required by the module. It can also
be populated to return values from the module to the code that calls
this method.

This method does not return until the pushed module calls
[hou.NetworkEditor.popEventContext](NetworkEditor.html#popEventContext), so it is very important that
the provided module always provide some means of exiting the module
with a call to that method. The return value will be `True` unless the
event context could not be pushed as requested, in which case `False`
is returned immediately without a call to `popEventContext`. This will
happen only in exceptional circumstances involving the order of event
processing, and should usually be handled as if the user explicitly
cancelled out of the new context by pressing Escape.

This method name starts with the word “push” to indicate that there can
be a stack of event contexts, not just a single alternate context.

Causes all future events generated in the network editor to be passed to
the python module specified by module (which is imported by the event
handling code).

`popEventContext()`

Pops an event context off the stack, returning control to the python code
which most recently called [hou.NetworkEditor.pushEventContext](NetworkEditor.html#pushEventContext).

Pops an event context off the stack, returning control to the python code
which most recently called hou.NetworkEditor.pushEventContext.

`eventContextData()` → `dict`

Accesses the context data passed into the most recent call to the
[hou.NetworkEditor.pushEventContext](NetworkEditor.html#pushEventContext) method. If no calls have been
made to this method, there is still a python `dict` available to store
any global information that may be used by the network editor event
handling code. As an example, the current view bounds for each network
visited by the editor are stored as part of this context data dictionary.

Accesses the context data passed into the most recent call to the
hou.NetworkEditor.pushEventContext method.

## Preferences 

`setPref(pref, value)`

Sets the preference named `pref` to `value`. The value is always a string,
and must be converted to or from a number, enum, or other format as
appropriate. If the preference specified by `pref` is a global preference,
all network editors will automatically update with the new value.
Otherwise the change will only affect this network editor.

Sets the preference named pref to value.

`getPref(pref)` → `str`

Return the value of the preference named `pref`. This preference may be
a global or local preference. The returned value is always a string which
can be interpreted as a number or other data structure as appropriate for
the specific preference.

Return the value of the preference named pref.

`setPrefs(prefs)`

Sets a number of preference values with a single method call. The `prefs`
parameter must be a python dictionary mapping preference name strings to
value strings. The preferences may be local or global, but this method is
most often used for saving and loading the local preferences for a single
network editor.

Sets a number of preference values with a single method call.

`getPrefs()` → `dict` of `str` to `str`

Return all global and local preferences for this network editor as a
python dictionary mapping preference name strings to value strings.

Return all global and local preferences for this network editor as a
python dictionary mapping preference name strings to value strings.

`registerPref(pref, value, global)`

Registers a preference with the name `pref`, and default value `value`.
If `global` is `True`, this preference is treated as a global preference
that is applied to all network editors and saved in
`$HOUDINI_USER_PREF_DIR/networkeditor.pref`. Otherwise the preference is
considered local to each network editor, and will be saved to the desk
file with each network editor instance.

Registering a preference is required to ensure the preference is saved
when it is not a preference used internally by the network editor. The
preference that enables snapping, or the one to enable dropping a node
onto an existing wire are examples of preferences that are only used by
the python event handling code, and so must be explicitly registered.
This registration should be done in response to the network editor
initialization event which is sent once to each network editor when it
is first created.

Registers a preference with the name pref, and default value value.

`badges()` → `tuple` of `tuple` of `str`

Return descriptions of the optional node badges that can be shown in the
network editor. Each tuple contained in the returned value contains three
strings describing the badge. The first is the preference value that
controls whether the badge is hidden, or appears as a small or large icon.
The second string is a description of the badge. The third string is the
name of the badge icon. These values can be used to present an interface
for configuring the badges.

Return descriptions of the optional node badges that can be shown in the
network editor.

`textBadges()` → `tuple` of `tuple` of `str`

Return descriptions of the optional node text that can be shown in the
network editor. Each tuple contained in the returned value contains three
strings describing the text. The first is the preference value that
controls whether the text is hidden, or appears as truncated or full text.
The second string is a description of the text. The third string is the
name of an icon that can be used to represent the meaning of the text.
These values can be used to present an interface for configuring the text.

Return descriptions of the optional node text that can be shown in the
network editor.

## Parameter Editor 

`parmFilterEnabled()` → bool

Return True if Parameter Editor filtering is enabled.

Return True if Parameter Editor filtering is enabled.

`setParmFilterEnabled(self,on)`

Enable Parameter Editor filtering.
[hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.").

Enable Parameter Editor filtering.

`parmFilterMode()` → [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.")

Return the Parameter Editor [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.").

Return the Parameter Editor hou.parmFilterMode.

`setParmFilterMode(self,mode)`

Set the Parameter Editor filter mode.
The [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.") defines on which parameters to apply the filter pattern.

Set the Parameter Editor filter mode.

`parmFilterCriteria()` → [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.")

Return the Parameter Editor [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.").

Return the Parameter Editor hou.parmFilterCriteria.

`setParmFilterCriteria(self,criteria)`

Set the Parameter Editor filter criteria.
The [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.") defines how the filter pattern is applied to parameters.

Set the Parameter Editor filter criteria.

`parmFilterPattern()` → str

Return the Parameter Editor filter pattern.

Return the Parameter Editor filter pattern.

`setParmFilterPattern(self,pattern)`

Set the Parameter Editor filter pattern.
The filter pattern is applied on a [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.") string from parameters that match the [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.").
The pattern matching can use exact name matching or find the pattern within the string.
The filter pattern can be a list of pattern separated by commas and can also contain wildcard `*` character.

Set the Parameter Editor filter pattern.

`parmFilterExactMatch()` → bool

Return True if Parameter Editor filtering uses exact pattern matching.

Return True if Parameter Editor filtering uses exact pattern matching.

`setParmFilterExactMatch(self,on)`

Set Parameter Editor filtering to use exact pattern matching.

Set Parameter Editor filtering to use exact pattern matching.

`parmScrollPosition()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the Parameter Editor scroll bars position as percentages.

Return the Parameter Editor scroll bars position as percentages.

`setParmScrollPosition(self,pos)`

Set Parameter Editor scroll bars position as [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") percentages.

Set Parameter Editor scroll bars position as hou.Vector2 percentages.

`parmScrollTo(parms, scroll_pos)`

Adjust the Parameter Editor vertical scroll bar to align one or more parameters using [hou.scrollPosition](scrollPosition.html "Enumeration of scrolling position modes.") mode.

The `parms` argument can be a `list` or a single `str`, [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node."). The types can also be mixed in the list. If an entry is a `str`, you can pass a comma seperated list of parameter names but wildcards are not supported.

The `scroll_pos` argument defines how to align the vertical bounding box of the affected parameters. See [hou.scrollPosition](scrollPosition.html "Enumeration of scrolling position modes.").

Adjust the Parameter Editor vertical scroll bar to align one or more parameters using hou.scrollPosition mode.

`parmMoveFocusTo(parm)`

Try to move keyboard focus to the specified parameter in the Parameter Editor.

Try to move keyboard focus to the specified parameter in the Parameter Editor.

`setMultiParmTab(self,parm, tab_index)`

Switch a Multi Parameter Tab to a given tab using a parameter name.

Switch a Multi Parameter Tab to a given tab using a parameter name.

`multiParmTab(self,parm)` → int

Returns the currently visible tab index using a parameter name.

Returns the currently visible tab index using a parameter name.

## Deprecated 

`frameSelection()`

Centers the nodes within the network editor to show the current
selection and zooms to its extents. This method wraps a call to
[hou.NetworkEditor.setVisibleBounds](NetworkEditor.html#setVisibleBounds).

Centers the nodes within the network editor to show the current
selection and zooms to its extents.

`homeToSelection()`

Centers the nodes within the network editor to show the current
selection. This method wraps a call to
[hou.NetworkEditor.setVisibleBounds](NetworkEditor.html#setVisibleBounds).

Centers the nodes within the network editor to show the current
selection.

`listMode()` → bool

Return True if the network editor is in list mode and False otherwise.

Return True if the network editor is in list mode and False otherwise.

`setListMode(on)`

Set the network editor to enter list mode if `on` is True and to exit list
mode if `on` is False.

Set the network editor to enter list mode if on is True and to exit list
mode if on is False.

`selectPosition(input_node=None, output_index=0, output_node=None,
input_index=0)` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

This method wraps a call to [hou.NetworkEditor.pushEventContext](NetworkEditor.html#pushEventContext),
with the event context set to `'nodegraphselectpos'`, and appropriate
context data to give behavior similar to the old network editor.

Prompt the user to select a position in the network editor for a new node
to be placed. The network editor visualizes the position with a dotted
outline of a node placeholder. The user can then move the mouse to change
the position and ![](../../icons/KEYS/LMB.svg "LMB") to confirm. The user can also press 
`⎋ Esc`
instead to cancel the selection.

You can optionally pass in [hou.Node](Node.html "The base class for all abstract nodes in Houdini (OP, APEX, etc.)") objects to the `input_node` and
`output_node` arguments to visualize the node placeholder with connections
to the specified input and output nodes.

Return a [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") containing the x,y coordinates of the selected
position.

Raise [hou.OperationInterrupted](OperationInterrupted.html) if the user canceled the selection.
Raise [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the network editor is in list mode.

This method can be useful for scripts that create new nodes and prompts for
node positions. Here is an example:

```
# Get the input and output nodes that the new node will connect to.
input_node = hou.node("/obj/myInput")
output_node = hou.node("/obj/myOutput")

# Set the new node to connect to the first output of the input node
# and the second input of the output node.
output_index = 0
input_index = 1

# Get the network editor.
network_editor = hou.ui.curDesktop().paneTabOfType(
    hou.paneTabType.NetworkEditor)

# Prompt the user to select a position for the new node.
position = network_editor.selectPosition(
    input_node, output_index, output_node, input_index)

# Create the new node.
new_node = hou.node("/obj").createNode("geo")

# Position the new node and wire it to the input and output nodes.
new_node.move(position)
new_node.setInput(0, input_node, output_index)
output_node.setInput(input_index, new_node, 0)
```

This method wraps a call to hou.NetworkEditor.pushEventContext,
with the event context set to 'nodegraphselectpos', and appropriate
context data to give behavior similar to the old network editor.

`autoAddToNetbox(node)`

This method is deprecated in the new network editor and does nothing.

This method is deprecated in the new network editor and does nothing.

`insertIntoUnderlyingConnections(node, x, y)`

This method is deprecated in the new network editor and does nothing.

This method is deprecated in the new network editor and does nothing.

`modifyPositionForNode(vector2, node)` → Vector2

This method is deprecated in the new network editor, and simply returns
the position passed into the function.

This method is deprecated in the new network editor, and simply returns
the position passed into the function.

`autoPlaceNodes()` → bool

This method is deprecated in the new network editor and always
returns `False`.

This method is deprecated in the new network editor and always
returns False.

`autoScrollNodes()` → bool

This method is deprecated in the new network editor and always
returns `False`.

This method is deprecated in the new network editor and always
returns False.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

## Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html) 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

---

# hou.NetworkFootprint

_Kind: unknown_



[hou](index.html)

# hou.NetworkFootprint class

Describes the conditions under which a footprint ring should be displayed for a node in a network editor pane.

A footprint in the network editor is a ring drawn behind the node in the
network editor, such as the blue “display flag” ring around the `wave1` node
and the orange “output flag” ring around the `wave2` node:

![](../../images/nodes/footprints.jpg)

This class describes to the network editor which nodes should be drawn with a
footprint, and the color and position of that footprint. A tuple of these
objects is passed to the [hou.NetworkEditor.setFootprints](NetworkEditor.html#setFootprints) method. This
tuple should be updated every time the current network changes to a new node
type category.

The default footprint setup for SOP nodes is the following:

```
>>> editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
>>> editor.setFootprints([
        hou.NetworkFootprint(
            hou.nodeFlag.Display,
            hou.ui.colorFromName('GraphDisplayHighlight'), 1, True
        ),
        hou.NetworkFootprint(
            hou.nodeFlag.Render,
            hou.ui.colorFromName('GraphRenderHighlight'), 0, True
        ),
        hou.NetworkFootprint(
            hou.nodeFlag.Template,
            hou.ui.colorFromName('GraphTemplateHighlight'), 2, True
        ),
        hou.NetworkFootprint(
            hou.nodeFlag.Footprint,
            hou.ui.colorFromName('GraphTemplateHighlight'), 2, True
        ),
        hou.NetworkFootprint(
            'output',
            hou.ui.colorFromName('GraphOutputHighlight'), 1, True
        )
    ])
```

## Methods 

`__init__(condition, color, ring, use_minimum_size)`

Construct a new footprint descriptor.

`condition`

Can be a [hou.nodeFlag](nodeFlag.html "Enumeration of the different node flags.") enum value, in which case any node with
this flag set will be drawn with a footprint.
Alternatively, a [hou.nodeFootprint](nodeFootprint.html "Enumeration of the specialized node footprints supported by the network editor.") enum value, indicating an
embedded network editor behavior that can be enabled to support the
footprinting of node(s) according to a hard-coded rule set.
Finally, a `string` value indicates a node type name, in which
case any node of this type will be drawn with a footprint.

`color`

The color used to draw the ring expressed as a [hou.Color](Color.html "Represents a color value.").

`ring`

An integer value from 0 to 4 indicating which ring is being described.
Ring 0 is a circle that extends from the center of the node. Each
subsequent ring is thinner and further from the center of the node.

`use_minimum_size`

A boolean value. Set to `True` to indicate that the footprint should
maintain a minimum visual size regardless of the network zoom level.
Set to `False` if the footprint should scale with the network zoom
level, even if that means the footprint becomes very small.

Construct a new footprint descriptor.

---

# hou.NetworkImage

_Kind: unknown_



[hou](index.html)

# hou.NetworkImage class

Describes a background image that can be displayed in a network editor pane.

The network editor pane can display any number of images in the background
behind the nodes of the network. These background images are described using
this class, and set in the network editor using the
[hou.NetworkEditor.setBackgroundImages](NetworkEditor.html#setBackgroundImages) method.

This code sets a single background image in the network editor:

```
editor = hou.ui.paneTabOfType(hou.paneTabType.NetworkEditor)
image = hou.NetworkImage()
image.setPath('$HFS/houdini/pic/Mandril.pic')
image.setRect(hou.BoundingRect(0, 0, 5, 5))
editor.setBackgroundImages([image])
```

The network editor pane provides a mode for creating and editing background
images directly in the pane. The resulting image layout is saved into the user
data for the current network so that the image arrangement is automatically
saved and restored with the hip file.

## Methods 

`__init__(path, rect)`

Construct a new image descriptor. The `path` parameter is a string
containing the path to the image file. The `rect` parameter is a
[hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") that specifies the location and size for drawing
the image in the network.

Construct a new image descriptor.

`path()` → `str`

Return the path to the image file.

Return the path to the image file.

`setPath(path)`

Sets the path to the image file.

Sets the path to the image file.

`relativeToPath()` → `str`

Images can be tied to network items such as nodes, network boxes, or
sticky notes. This method returns the path to the network item to which
this image is tied (or an empty string if its location is not relative to
any network item).

Images can be tied to network items such as nodes, network boxes, or
sticky notes.

`setRelativeToPath(path)`

Images can be tied to network items such as nodes, network boxes, or
sticky notes. This method sets the path to the network item to which
this image is tied. Passing in an empty string indicates the location is
not relative to any network item.

Images can be tied to network items such as nodes, network boxes, or
sticky notes.

`rect()` → [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.")

Returns the bounding rectangle that defines the size and position of the
image within the network. If the `relativeToPath()` value is set, then the
rectangle is translated by the position of the network item to which this
image is tied.

Returns the bounding rectangle that defines the size and position of the
image within the network.

`setRect(rect)`

Sets the bounding rectangle that defines the size and position of the
image within the network. If the `relativeToPath()` value is set, then the
rectangle will be translated by the position of the network item to which
this image is tied.

Sets the bounding rectangle that defines the size and position of the
image within the network.

`brightness()` → `float`

Return the brightness adjustment for displaying this image in the network
editor. This value should range from 0 to 1. Values less than 1 cause the
image to be blended with the background of the network editor. An image
with a brightness of 0 will appear as the background color, not black as
is normally indicated by a brightness value of 0.

Return the brightness adjustment for displaying this image in the network
editor.

`setBrightness(brightness)`

Sets the brightness adjustment for displaying this image in the network
editor. This value should range from 0 to 1. Values less than 1 cause the
image to be blended with the background of the network editor. An image
with a brightness of 0 will appear as the background color, not black as
is normally indicated by a brightness value of 0.

Sets the brightness adjustment for displaying this image in the network
editor.

---

# hou.NetworkShape

_Kind: unknown_



[hou](index.html)

# hou.NetworkShape class

The base class for extra shapes that can be drawn into a network editor.

|  |  |
| --- | --- |
| Inheritance | - **hou.NetworkShape**   - [hou.NetworkShapeBox](NetworkShapeBox.html)   - [hou.NetworkShapeConnection](NetworkShapeConnection.html)   - [hou.NetworkShapeLine](NetworkShapeLine.html)   - [hou.NetworkShapeNodeShape](NetworkShapeNodeShape.html) |

The network editor pane can be instructed to draw additional shapes to either
the main canvas, or to the overlay area of the pane (drawn on top of the
actual network). Each element that is drawn is described as a subclass of this
`NetworkShape` base class, then passed to the network editor through either
the [hou.NetworkEditor.setShapes](NetworkEditor.html#setShapes) or
[hou.NetworkEditor.setOverlayShapes](NetworkEditor.html#setOverlayShapes) methods.

##

---

# hou.NetworkShapeBox

_Kind: unknown_



[hou](index.html)

# hou.NetworkShapeBox class

Describes a rectangular area that can be drawn into a network editor.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkShape](NetworkShape.html)  - **hou.NetworkShapeBox** |

This subclass of [hou.NetworkShape](NetworkShape.html "The base class for extra shapes that can be drawn into a network editor.") describes a rectangle that can be
drawn into a network editor pane.

## Methods 

`__init__(rect, color = hou.Color((1.0, 1.0, 1.0)), alpha = 1.0, fill = True, screen_space = True, smooth = True)`

Constructs a new box shape descriptor.

`rect`

A [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") object which describes the size and position
of the box. It may describe the box in screen space or in the network
layout space, depending on the value of the `screen_space` parameter.
This is the only required parameter.

`color`

The color of the box, expressed as a [hou.Color](Color.html "Represents a color value.").

`alpha`

The alpha used when drawing the box, expressed as a float value
between 0 and 1.

`fill`

A boolean value indicating whether the box should be filled, or just
drawn as an outline.

`screen_space`

A boolean value indicating whether the `rect` parameter describes the
box size and position in screen space or network layout space. If set
to `True`, the rectangle is expressed as pixels relative to the lower
left corner of the pane. If `False`, the rectangle is expressed in
network units.

`smooth`

A boolean value indicating whether lines should be drawn with
smoothing turned on. Smoothing lines is a form of anti-aliasing which
can make curved lines look better, but doing so may affect the color
of the line. This parameter has no effect if `fill` is `True`.

Constructs a new box shape descriptor.

---

# hou.NetworkShapeConnection

_Kind: unknown_



[hou](index.html)

# hou.NetworkShapeConnection class

Describes a wire that can be drawn into a network editor.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkShape](NetworkShape.html)  - **hou.NetworkShapeConnection** |

This subclass of [hou.NetworkShape](NetworkShape.html "The base class for extra shapes that can be drawn into a network editor.") describes a wire that can be
drawn into a network editor pane. This wire is drawn using the same wire style
set on the current network.

## Methods 

`__init__(input_pos, input_dir, output_pos, output_dir, color = hou.Color((1.0, 1.0, 1.0)), alpha = 1.0, fade_factor = 0.0, smooth = True, dashed = False)`

Constructs a new connection descriptor. This is different from a
[hou.NetworkShapeLine](NetworkShapeLine.html "Describes a line that can be drawn into a network editor.") because it is drawn using the same algorithm as
a wire connecting two nodes, rather than always using a straight line.

`input_pos`

A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") indicating the starting point of the connection,
expressed in network coordinates.

`input_dir`

A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") expressing the starting direction of the wire.

`output_pos`

A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") indicating the end point of the connection,
expressed in network coordinates.

`output_dir`

A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") expressing the ending direction of the wire.

`color`

The color of the connection, expressed as a [hou.Color](Color.html "Represents a color value.").

`alpha`

The alpha used when drawing the connection, expressed as a float value
between 0 and 1.

`fade_factor`

A float value indicating the amount of fading that should be applied
to this connection if it exceeds the fade length. By setting this
value to `0.0`, all fading logic is disabled.

`smooth`

A boolean value indicating whether lines should be drawn with
smoothing turned on. Smoothing lines is a form of anti-aliasing which
can make curved lines look better, but doing so may affect the color
of the line.

`dashed`

A boolean value indicating whether lines should be drawn as a series
of dashes rather than as solid lines.

Constructs a new connection descriptor.

---

# hou.NetworkShapeLine

_Kind: unknown_



[hou](index.html)

# hou.NetworkShapeLine class

Describes a line that can be drawn into a network editor.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkShape](NetworkShape.html)  - **hou.NetworkShapeLine** |

This subclass of [hou.NetworkShape](NetworkShape.html "The base class for extra shapes that can be drawn into a network editor.") describes a line that can be
drawn into a network editor pane.

## Methods 

`__init__(start, end, color = hou.Color((1.0, 1.0, 1.0)), alpha = 1.0, width = 1.0, screen_space = True, smooth = True, dashed = False)`

Constructs a new line descriptor.

`start`

A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") indicating the starting point of the line. May be
in screen space or network units depending on the value of the
`screen_space` parameter.

`end`

A [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") indicating the ending point of the line. May be
in screen space or network units depending on the value of the
`screen_space` parameter.

`color`

The color of the line, expressed as a [hou.Color](Color.html "Represents a color value.").

`alpha`

The alpha used when drawing the line, expressed as a float value
between 0 and 1.

`width`

A float value indicating the width of the line. This value is always
expressed in pixels, regardless of the value of the `screen_space`
parameter.

`screen_space`

A boolean value indicating whether the `start` and `end` parameters
are expressed in screen space or network layout space. If set
to `True`, the positions are expressed as pixels relative to the lower
left corner of the pane. If `False`, the positions are expressed in
network units.

`smooth`

A boolean value indicating whether lines should be drawn with
smoothing turned on. Smoothing lines is a form of anti-aliasing which
can make curved lines look better, but doing so may affect the color
of the line.

`dashed`

A boolean value indicating whether lines should be drawn as a series
of dashes rather than as solid lines.

Constructs a new line descriptor.

---

# hou.NetworkShapeNodeShape

_Kind: unknown_



[hou](index.html)

# hou.NetworkShapeNodeShape class

Describes a node shape that can be drawn into a network editor.

|  |  |
| --- | --- |
| Inheritance | - [hou.NetworkShape](NetworkShape.html)  - **hou.NetworkShapeNodeShape** |

This subclass of [hou.NetworkShape](NetworkShape.html "The base class for extra shapes that can be drawn into a network editor.") describes a node shape that can be
drawn into a network editor pane. This can draw any of the node shapes
available to the nodes in the network through the Shape Palette.

## Methods 

`__init__(rect, shape, color = hou.Color((1.0, 1.0, 1.0)), alpha =
1.0, fill = True, screen_space = True, smooth = True)`

Constructs a new node shape descriptor.

`rect`

A [hou.BoundingRect](BoundingRect.html "An axis-aligned 2D rectangular region.") object which describes the size and position
of the box. It may describe the box in screen space or in the network
layout space, depending on the value of the `screen_space` parameter.
This is the only required parameter.

`shape`

A string holding the name of the node shape to draw. The list of
available node shapes can be retrieved with the
[hou.NetworkEditor.nodeShapes](NetworkEditor.html#nodeShapes) method.

`color`

The color of the node shape, expressed as a [hou.Color](Color.html "Represents a color value.").

`alpha`

The alpha used when drawing the node shape, expressed as a float value
between 0 and 1.

`fill`

A boolean value indicating whether the node shape should be filled, or
just drawn as an outline.

`screen_space`

A boolean value indicating whether the `rect` parameter describes the
node shape size and position in screen space or network layout space.
If set to `True`, the bounds are expressed as pixels relative to the
lower left corner of the pane. If `False`, the bounds are expressed in
network units.

`smooth`

A boolean value indicating whether lines should be drawn with
smoothing turned on. Smoothing lines is a form of anti-aliasing which
can make curved lines look better, but doing so may affect the color
of the line. This parameter has no effect if `fill` is `True`.

Constructs a new node shape descriptor.

---

# hou.Pane

_Kind: unknown_



[hou](index.html)

# hou.Pane class

A rectangular area of the desktop that contains one or more pane tabs.

|  |  |
| --- | --- |
| Inheritance | - **hou.Pane**   - [hou.ChannelEditorPane](ChannelEditorPane.html)   - [hou.IPRViewer](IPRViewer.html)   - [hou.SceneGraphTree](SceneGraphTree.html) |

Desktops (and floating panels) are composed of one or more panes. Initially
a desktop contains one pane, and more panes are added to it by splitting
existing panes in two, either horizontally or vertically.

See [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") for more information about panes and pane tabs. See
[hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") for more information about floating panels.

## Methods 

`tabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the pane tabs in this pane.

Return the pane tabs in this pane.

`tabOfType(type, index=0)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Find and return a pane tab with the desired type, or `None` if no such tab
exists in the pane.

If there are multiple tabs in the pane with the desired type, then the
first found tab is returned. Use `index` to return the other tabs. For
example, use `index=0` to return the first found tab, use `index=1` to
return the second found tab, etc.

See also [hou.ui.paneTabOfType](ui.html#paneTabOfType).

Find and return a pane tab with the desired type, or None if no such tab
exists in the pane.

`currentTab()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the currently focused pane tab.

See also [hou.PaneTab.setIsCurrentTab](PaneTab.html#setIsCurrentTab).

Return the currently focused pane tab.

`createTab(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab with the desired type and return it. The new pane
tab will be current (i.e. it will be the pane tab that’s open).

Create a new pane tab with the desired type and return it.

`splitHorizontally()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Split the pane, adding a new pane to the right, and return the new pane.
The new pane will have a single tab whose type is the same as the type of
this pane’s current tab.

See also [hou.Pane.splitVertically](Pane.html#splitVertically).

Split the pane, adding a new pane to the right, and return the new pane.

`splitVertically()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Split the pane, adding a new pane to the bottom, and return the new pane.
The new pane will have a single tab whose type is the same as the type of
this pane’s current tab.

See also [hou.Pane.splitHorizontally](Pane.html#splitHorizontally).

Split the pane, adding a new pane to the bottom, and return the new pane.

`desktop()` → [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") or `None`

Return the desktop in which this pane exists, or `None` if it is in
a floating panel that’s not attached to the desktop.

Return the desktop in which this pane exists, or None if it is in
a floating panel that’s not attached to the desktop.

`isMaximized()` → `bool`

Return `True` if this pane is maximized.

Return True if this pane is maximized.

`setIsMaximized(on)`

Set the maximized state of this pane.

Set the maximized state of this pane.

`getSplitParent()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the parent split pane if the Pane is nested under a split.

Return the parent split pane if the Pane is nested under a split.

`getSplitChild(self,index)` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the split child Pane at index if the Pane is a split.

Return the split child Pane at index if the Pane is a split.

`splitSwap()`

Swap the left and right panes of an horizontal split Pane.
Swap the top and bottom panes of a vertical split Pane.

Swap the left and right panes of an horizontal split Pane.

`splitRotate()`

Turn an horizontal split Pane into a vertical split Pane.

Turn an horizontal split Pane into a vertical split Pane.

`isSplitMinimized()` → `bool`

Return True if the Pane is minimized on the split.
A split can’t be minimized and maximized at the same time.
In its default state, a split is not minimized and not maximized.

Return True if the Pane is minimized on the split.

`isSplitMaximized()` → `bool`

Return True if the Pane is maximized on the split.
A split can’t be minimized and maximized at the same time.
In its default state, a split is not minimized and not maximized.

Return True if the Pane is maximized on the split.

`setIsSplitMaximized(on)` → `bool`

Set the maximized state of a split.

Set the maximized state of a split.

`isSplit()` → `bool`

Return True if the pane is a split.

Return True if the pane is a split.

`setSplitFraction(self,fraction)`

Set the split fraction of the parent split.

Set the split fraction of the parent split.

`getSplitFraction(self,fraction)` → `double`

Return the split fraction of the parent split.

Return the split fraction of the parent split.

`setSplitDirection(self,dir)`

Set the split direction of the parent split.

Set the split direction of the parent split.

`getSplitDirection(self,dir)` → `double`

Return the split direction of the parent split.

Return the split direction of the parent split.

`isShowingPaneTabs()` → `bool`

Return True if the Pane is showing pane tabs.

Return True if the Pane is showing pane tabs.

`setShowPaneTabs(self,on)`

Show or Hide the pane tabs bar.

This method is deprecated in favor of `showPaneTabs`.

Show or Hide the pane tabs bar.

`showPaneTabs(self,on)`

Show or Hide the pane tabs bar.

Show or Hide the pane tabs bar.

`isShowingPaneTabsStow()` → `bool`

Return True if the Pane is showing the pane tabs stow bar when pane tabs
are hidden.

Return True if the Pane is showing the pane tabs stow bar when pane tabs
are hidden.

`showPaneTabsStow(self,on)`

Show or Hide the pane tabs stow bar button when pane tabs are hidden.

Show or Hide the pane tabs stow bar button when pane tabs are hidden.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

---

# hou.PaneTab

_Kind: unknown_



[hou](index.html)

# hou.PaneTab class

One of the tabs inside a desktop pane.

|  |  |
| --- | --- |
| Inheritance | - **hou.PaneTab**   - [hou.DataTree](DataTree.html)   - [hou.HelpBrowser](HelpBrowser.html)   - [hou.PathBasedPaneTab](PathBasedPaneTab.html)   - [hou.PerformanceMonitor](PerformanceMonitor.html) |

Each pane type is of a particular type (e.g. scene viewer, network view,
parameters, etc.). A pane may contain multiple tabs and displays the contents
of one tab at a time.

See [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") for more information about panes and pane tabs.

## Methods 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

---

# hou.ParameterEditor

_Kind: unknown_



[hou](index.html)

# hou.ParameterEditor class

Represents a Parameter Editor panetab.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - [hou.PathBasedPaneTab](PathBasedPaneTab.html)  - **hou.ParameterEditor** |

## Methods 

`filterEnabled()` → bool

Return True if Parameter Editor filtering is enabled.

Return True if Parameter Editor filtering is enabled.

`setFilterEnabled(self,on)`

Enable Parameter Editor filtering.
[hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.").

Enable Parameter Editor filtering.

`filterMode()` → [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.")

Return the Parameter Editor [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.").

Return the Parameter Editor hou.parmFilterMode.

`setFilterMode(self,mode)`

Set the Parameter Editor filter mode.
The [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.") defines on which parameters to apply the filter pattern.

Set the Parameter Editor filter mode.

`filterCriteria()` → [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.")

Return the Parameter Editor [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.").

Return the Parameter Editor hou.parmFilterCriteria.

`setFilterCriteria(self,criteria)`

Set the Parameter Editor filter criteria.
The [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.") defines how the filter pattern is applied to parameters.

Set the Parameter Editor filter criteria.

`filterPattern()` → str

Return the Parameter Editor filter pattern.

Return the Parameter Editor filter pattern.

`setFilterPattern(self,pattern)`

Set the Parameter Editor filter pattern.
The filter pattern is applied on a [hou.parmFilterCriteria](parmFilterCriteria.html "Enumeration of Parameter filter criteria.") string from parameters that match the [hou.parmFilterMode](parmFilterMode.html "Enumeration of Parameter filter modes.").
The pattern matching can use exact name matching or find the pattern within the string.
The filter pattern can be a list of pattern separated by commas and can also contain wildcard '\*' character.

Set the Parameter Editor filter pattern.

`filterExactMatch()` → bool

Return True if Parameter Editor filtering uses exact pattern matching.

Return True if Parameter Editor filtering uses exact pattern matching.

`setFilterExactMatch(self,on)`

Set Parameter Editor filtering to use exact pattern matching.

Set Parameter Editor filtering to use exact pattern matching.

`scrollPosition()` → [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.")

Return the Parameter Editor scroll bars position as percentages.

Return the Parameter Editor scroll bars position as percentages.

`setScrollPosition(self,pos)`

Set Parameter Editor scroll bars position as [hou.Vector2](Vector2.html "A sequence of 2 floating point values, with associated mathematical
operations.") percentages.

Set Parameter Editor scroll bars position as hou.Vector2 percentages.

`scrollTo(parms, scroll_pos)`

Adjust the Parameter Editor vertical scroll bar to align one or more parameters using [hou.scrollPosition](scrollPosition.html "Enumeration of scrolling position modes.") mode.

The `parms` argument can be a `list` or a single `str`, [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node."). The types can also be mixed in the list. If an entry is a `str`, you can pass a comma separated list of parameter names but wildcards are not supported.

The `scroll_pos` argument defines how to align the vertical bounding box of the affected parameters. See [hou.scrollPosition](scrollPosition.html "Enumeration of scrolling position modes.").

Adjust the Parameter Editor vertical scroll bar to align one or more parameters using hou.scrollPosition mode.

`moveFocusTo(parm)`

Try to move keyboard focus to the specified parameter in the Parameter Editor.

Try to move keyboard focus to the specified parameter in the Parameter Editor.

`isShowingParmDialog()` → bool

Return True if the Parameter Editor is currently displaying a parameter dialog (as opposed to, for example, a Python Panel).

Return True if the Parameter Editor is currently displaying a parameter dialog (as opposed to, for example, a Python Panel).

`setShowParmDialog(self,show)`

Set the Parameter Editor to display a parameter dialog if `show` is True, and switch to a Python Panel if `show` is False.

Raise [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the Parameter Editor’s current node has no corresponding Python Panel interface and `show` is set to False.

Set the Parameter Editor to display a parameter dialog if show is True, and switch to a Python Panel if show is False.

`setMultiParmTab(self,parm, tab_index)`

Switch a Multi Parameter Tab to a given tab using a parameter name.

Switch a Multi Parameter Tab to a given tab using a parameter name.

`multiParmTab(self,parm)` → int

Returns the currently visible tab index using a parameter name.

Returns the currently visible tab index using a parameter name.

`visibleParms()` → `tuple` of [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")

Returns the currently visible parameters.

Returns the currently visible parameters.

`pressJumpButton(parm)`

Press the jump button on a parameter. `parm` can be a string, a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.").
Return True if it succeeded.

Press the jump button on a parameter.

`pressPlusButton(parm)`

Press the plus button on a parameter. `parm` can be a string, a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.").
Return True if it succeeded.

Press the plus button on a parameter.

`pressScriptActionButton(parm)`

Press the script action button on a parameter. `parm` can be a string, a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.").
Return True if it succeeded.

Press the script action button on a parameter.

`pressColorButton(parm)`

Press the color button on a parameter. `parm` can be a string, a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or a [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.").
Return True if it succeeded.

Press the color button on a parameter.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

## Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html) 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

---

# hou.PathBasedPaneTab

_Kind: unknown_



[hou](index.html)

# hou.PathBasedPaneTab class

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - **hou.PathBasedPaneTab**   - [hou.CompositorViewer](CompositorViewer.html)   - [hou.ContextViewer](ContextViewer.html)   - [hou.GeometrySpreadsheet](GeometrySpreadsheet.html)   - [hou.NetworkEditor](NetworkEditor.html)   - [hou.ParameterEditor](ParameterEditor.html)   - [hou.PythonPanel](PythonPanel.html)   - [hou.SceneViewer](SceneViewer.html) |

## Methods 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

---

# hou.PerformanceMonitor

_Kind: unknown_



[hou](index.html)

# hou.PerformanceMonitor class

Represents a Performance Monitor panetab.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - **hou.PerformanceMonitor** |

## Methods 

`enableLiveUpdates(on)`

Enable or disable live updates for recordings. If live updates is enabled, then statistics are displayed in the statistics viewer and are periodically updated while the performance monitor is recording.

Enable or disable live updates for recordings.

`isLiveUpdatesEnabled()` → `bool`

Return whether live updates is enabled.

Return whether live updates is enabled.

`isRecording()` → `bool`

Return whether the performance monitor is recording.

Return whether the performance monitor is recording.

`isSamplingCookStats()` → `bool`

Return whether the sampling of cook statistics is turned on.

Return whether the sampling of cook statistics is turned on.

`isSamplingPDGCookStats()` → `bool`

Return whether the sampling of PDG node cook statistics is turned on.

Return whether the sampling of PDG node cook statistics is turned on.

`isSamplingErrors()` → `bool`

Return whether the sampling of warnings and errors is turned on.

Return whether the sampling of warnings and errors is turned on.

`isSamplingFrameStats()` → `bool`

Return whether the sampling of frame statistics is turned on.

Return whether the sampling of frame statistics is turned on.

`isSamplingObjectDrawStats()` → `bool`

Return whether the sampling of object drawing statistics is turned on.

Return whether the sampling of object drawing statistics is turned on.

`isSamplingObjectGPUDrawStats()` → `bool`

Return whether the sampling of object GPU drawing statistics is turned on.

Return whether the sampling of object GPU drawing statistics is turned on.

`isSamplingRenderStats()` → `bool`

Return whether the sampling of render statistics is turned on.

Return whether the sampling of render statistics is turned on.

`isSamplingScriptStats()` → `bool`

Return whether the sampling of script statistics is turned on.

Return whether the sampling of script statistics is turned on.

`isSamplingSolveStats()` → `bool`

Return whether the sampling of DOP solve statistics is turned on.

Return whether the sampling of DOP solve statistics is turned on.

`isSamplingThreadStats()` → `bool`

Return whether the sampling of thread statistics is turned on.

Return whether the sampling of thread statistics is turned on.

`isSamplingViewportStats()` → `bool`

Return whether the sampling of viewport statistics is turned on.

Return whether the sampling of viewport statistics is turned on.

`objectView()` → [hou.perfMonObjectView](perfMonObjectView.html "Enumeration of the different structures that are used to view objects in the Performance Monitor panetab.") enum value

Return the structure type that is used to view objects in the statistics viewer.

Return the structure type that is used to view objects in the statistics viewer.

`sampleCookStats(on)`

Turn sampling of cook statistics on or off.

Turn sampling of cook statistics on or off.

`samplePDGCookStats(on)`

Turn sampling of PDG node cook statistics on or off.

Turn sampling of PDG node cook statistics on or off.

`sampleErrors(on)`

Turn sampling of warnings and errors on or off.

Turn sampling of warnings and errors on or off.

`sampleFrameStats(on)`

Turn sampling of frame statistics on or off.

Turn sampling of frame statistics on or off.

`sampleObjectDrawStats(on)`

Turn sampling of object drawing statistics on or off.

Turn sampling of object drawing statistics on or off.

`sampleObjectGPUDrawStats(on)`

Turn sampling of object GPU drawing statistics on or off.

Turn sampling of object GPU drawing statistics on or off.

`sampleRenderStats(on)`

Turn sampling of render statistics on or off.

Turn sampling of render statistics on or off.

`sampleScriptStats(on)`

Turn sampling of script statistics on or off.

Turn sampling of script statistics on or off.

`sampleSolveStats(on)`

Turn sampling of DOP solve statistics on or off.

Turn sampling of DOP solve statistics on or off.

`sampleThreadStats(on)`

Turn sampling of thread statistics on or off. Note that turning on thread sampling can add overhead to the processing times (i.e. cook times, solve times, etc.) in the scene.

Turn sampling of thread statistics on or off.

`sampleViewportStats(on)`

Turn sampling of object-drawing statistics on or off.

Turn sampling of object-drawing statistics on or off.

`showProfile(profile)`

View the given profile in the performance monitor.

View the given profile in the performance monitor.

`setObjectView(view)`

Set the structure type to use when viewing objects in the statistics viewer.

Set the structure type to use when viewing objects in the statistics viewer.

`setTimeFormat(format)`

Set the format to use when viewing times in the statistics viewer.

Set the format to use when viewing times in the statistics viewer.

`setTimeUnit(unit)`

Set the unit to use when viewing times in the statistics viewer.

Set the unit to use when viewing times in the statistics viewer.

`startRecording()`

Start recording in the performance monitor.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the performance monitor is already recording.

Start recording in the performance monitor.

`stopRecording()`

Stop recording in the performance monitor.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the performance monitor is already stopped.

Stop recording in the performance monitor.

`timeFormat()` → [hou.perfMonTimeFormat](perfMonTimeFormat.html "Enumeration of the different formats used when viewing times in the Performance Monitor panetab.") enum value

Return the format that is used to view times in the statistics viewer.

Return the format that is used to view times in the statistics viewer.

`timeUnit()` → [hou.perfMonTimeUnit](perfMonTimeUnit.html "Enumeration of the different units used when viewing times in the Performance Monitor panetab.") enum value

Return the unit that is used to view times in the statistics viewer.

Return the unit that is used to view times in the statistics viewer.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

---

# hou.PythonPanel

_Kind: unknown_



[hou](index.html)

# hou.PythonPanel class

Class representing a pane tab that can display an embedded PySide or PyQt
interface.

|  |  |
| --- | --- |
| Inheritance | - [hou.PaneTab](PaneTab.html)  - [hou.PathBasedPaneTab](PathBasedPaneTab.html)  - **hou.PythonPanel** |

See also [hou.pypanel](pypanel.html "Module containing functions related to Python panels.") and [hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.").

Note

PySide and PyQt interfaces can only be created from the main Houdini
application thread. You cannot call any method in this class from a
separate thread (i.e. do not call from a Python Shell).

## Methods 

`isToolbarExpanded()` → `bool`

Return True if the toolbar is expanded and False otherwise.

Return True if the toolbar is expanded and False otherwise.

`isToolbarShown()` → `bool`

Return True if the toolbar is shown and False otherwise.

Return True if the toolbar is shown and False otherwise.

`activeInterface()` → `hou.PythonPanelInterface`

Returns the interface currently assigned to the Python Panel, or None if
no interface has been assigned.

Returns the interface currently assigned to the Python Panel, or None if
no interface has been assigned.

`activeInterfaceRootWidget()` → `Qt.QtWidgets.QWidget` subclass

Returns a reference to the user-defined root widget created by the active
interface in the Python Panel. Returns None if there is no active
interface or widget.

Returns a reference to the user-defined root widget created by the active
interface in the Python Panel.

`activeInterfaceScriptErrors()` → `str`

Returns any errors that were raised when executing the active interface’s
script. Returns an empty string if there were no errors.

Returns any errors that were raised when executing the active interface’s
script.

`setActiveInterface(interface)`

Show the specified interface in the Python Panel. `interface` is a
[hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.") object.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `interface` is not an installed
Python Panel interface.

Show the specified interface in the Python Panel.

`reloadActiveInterface()`

Reload the current interface in the Python Panel.

Reloading destroys the old generated interface, reloads the Python Panel’s
script, and then runs the script to generate a new interface.

Reload the current interface in the Python Panel.

`showToolbar(show)`

Show or hide the toolbar. `show` must be either True or False.

Show or hide the toolbar.

`expandToolbar(expand)`

Expand or collapse the toolbar. `expand` must be either True or False.

Expand or collapse the toolbar.

`label()` → `str`

Return the label that appears in the Python Panel’s pane tab button.
If the Python Panel is not contained in a pane tab but is in a floating
window then the label appearing in the window title bar is returned.

Return the label that appears in the Python Panel’s pane tab button.

`setLabel(label)`

Set the Python Panel’s label. The label appears in the tab button of the
pane tab containing the Python Panel or in the window title bar if the
Python Panel is not contained in a pane tab but in a floating window.

You can set a custom label through one of the Python Panel interface’s hook
functions. For example, to set the label when the interface is first
created:

```
def onCreateInterface():
    # Set a custom label on the containing pane tab.
    pane_tab = kwargs["paneTab"]
    pane_tab.setLabel("My Custom Label")

    widget = QWidget()
    return widget
```

Set the Python Panel’s label.

## Methods from [hou.PaneTab](PaneTab.html) 

`name()` → `str`

Return the name of this tab.

Return the name of this tab.

`setName(name)`

Set the name of this pane tab. A pane tab name may contain spaces.

Note that this name is the internal name of the tab, and is different from
the label displayed in the interface.

Set the name of this pane tab.

`type()` → [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enum value

Return the type of this tab (i.e. whether it is a scene viewer, parameter
editor, network editor, etc.).

Return the type of this tab (i.e.

`setType(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab. Use the returned pane tab afterward; references
to this tab become invalid.

Create a new pane tab of the given type, replace this tab with it, and
return the new pane tab.

`close()`

Close the pane tab.

Close the pane tab.

`pane()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the pane in the desktop that contains this pane tab. Note that pane
tabs in regular floating panels are always in a pane, since regular
floating panels contain one or more panes.

However, some floating panels have their content stripped down to only
contain one particular pane tab type, and do not display the user interface
to add more pane tabs, split the pane, etc. This method returns None for
these stripped down floating panels.

Return the pane in the desktop that contains this pane tab.

`floatingPanel()` → [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.") or `None`

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

Return the floating panel that contains this pane tab or None if the pane
tab is not in a floating panel.

`isCurrentTab()` → `bool`

Return whether this tab is the selected tab in the containing pane.

Return whether this tab is the selected tab in the containing pane.

`setIsCurrentTab()`

Set this tab as the selected tab in the containing pane.

Set this tab as the selected tab in the containing pane.

`isFloating()` → `bool`

Return whether this pane tab is in a floating panel.

This method can be approximately implemented as follows:

```
def isFloating(self):
    return self.pane() is None or self.pane().floatingPanel() is not None
```

Return whether this pane tab is in a floating panel.

`clone()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a floating copy of the pane tab and return the cloned pane tab.
The new pane tab is in a new floating panel.

Create a floating copy of the pane tab and return the cloned pane tab.

`linkGroup()` → [hou.paneLinkType](paneLinkType.html "Enumeration of possible pane link values.") enum value

Return the link group that this pane tab belongs to.

See also [hou.PaneTab.isPin](PaneTab.html#isPin).

Return the link group that this pane tab belongs to.

`setLinkGroup(group)`

Set the link group membership of this pane tab.

Set the link group membership of this pane tab.

`isPin()` → `bool`

Return whether this pane tab is pinned. This method is equivalent to
`(self.linkGroup() == hou.paneLinkType.Pinned)`

See also [hou.PaneTab.linkGroup](PaneTab.html#linkGroup).

Return whether this pane tab is pinned.

`setPin(pin)`

If pin is `True`, set the link group membership to hou.paneLinkType.Pinned.
Otherwise, set it to hou.paneLinkType.FollowSelection. This method can be
implemented using [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup) as follows:

```
def setPin(self, pin):
    if pin:
        self.setLinkGroup(hou.paneLinkType.Pinned)
    else:
        self.setLinkGroup(hou.paneLinkType.FollowSelection)
```

See also [hou.PaneTab.setLinkGroup](PaneTab.html#setLinkGroup).

If pin is True, set the link group membership to hou.paneLinkType.Pinned.

`size()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s width and height.

The width and height include the content area, network navigation control
area (if any) and borders.

The width and height do not include the pane tab’s tab area.

Return a 2-tuple containing the pane tab’s width and height.

`contentSize()` → `tuple` of `int`

Return a 2-tuple containing the pane tab’s content area width and height.

The width and height do not include the network navigation control
area (if any), pane tab borders or tab area.

Return a 2-tuple containing the pane tab’s content area width and height.

`hasNetworkControls()` → `bool`

Return True if this pane tab type supports network controls.

Return True if this pane tab type supports network controls.

`isShowingNetworkControls()` → `bool`

Return whether this pane tab is showing its network control bar.
Return False if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Return whether this pane tab is showing its network control bar.

`setShowNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

This method is deprecated in favor of `showNetworkControls`.

Show or Hide the network control bar.

`showNetworkControls(pin)`

Show or Hide the network control bar.
Has no effect if the pane tab doesn’t have network controls.
See also [hou.PaneTab.hasNetworkControls](PaneTab.html#hasNetworkControls).

Show or Hide the network control bar.

`displayRadialMenu(menu)`

Launch the specified radial menu in the pane tab.

menu

The name of the registered radial menu. Alternatively, a temporary
radial submenu (or script menu) can be passed.
See also [hou.ui.createRadialItem](ui/createRadialItem.html).

Launch the specified radial menu in the pane tab.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane tab.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane tab.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

`tools()` → `tuple` of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.")

Return a tuple of [hou.Tool](Tool.html "Represents a tool on the shelf, encapsulating a script as well as a label,
help, and other information.") objects that are valid in the current
pane tab.

Return a tuple of hou.Tool objects that are valid in the current
pane tab.

## Methods from [hou.PathBasedPaneTab](PathBasedPaneTab.html) 

`cd(path)`

This method is not yet documented.

`currentNode()` → `Node`

This method is not yet documented.

`pwd()` → Node

This method is not yet documented.

`setCurrentNode(node, pick_node = True)`

This method is not yet documented.

`setPwd(node)`

This method is not yet documented.

---

# hou.PythonPanelInterface

_Kind: unknown_



[hou](index.html)

# hou.PythonPanelInterface class

Represents the definition of a Python panel interface.

## Methods 

`id()` → int

Returns the id for this interface.

Returns the id for this interface.

`name()` → `str`

Returns the name for this interface.

Returns the name for this interface.

`setName(self,name)`

Sets the name for this interface.

Sets the name for this interface.

`label()` → `str`

Returns the label for this interface.

Returns the label for this interface.

`setLabel(self,label)`

Sets the label for this interface.

Sets the label for this interface.

`icon()` → `str`

Returns the icon for this interface.

Returns the icon for this interface.

`setIcon(self,icon)`

Sets the icon for this interface.

Sets the icon for this interface.

`script()` → `str`

Returns the script for this interface.

Returns the script for this interface.

`setScript(self,script)`

Sets the script for this interface.

Sets the script for this interface.

`filePath()` → `str`

Returns the file path for this interface.

Returns the file path for this interface.

`setFilePath(self,script)`

Sets the file path for this interface.

Sets the file path for this interface.

|  |  |
| --- | --- |
| See also | - [hou.pypanel](pypanel.html) - [hou.PythonPanel](PythonPanel.html) |

---

# hou.SceneGraphTree

_Kind: unknown_



[hou](index.html)

# hou.SceneGraphTree class

|  |  |
| --- | --- |
| Inheritance | - [hou.Pane](Pane.html)  - **hou.SceneGraphTree** |

## Methods 

## Scene Graph Primitives 

`showClassPrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether class specifier USD primitives appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether class specifier USD primitives appear in the tree.

`setShowClassPrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether class specifier USD primitives appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether class specifier USD primitives appear in the tree.

`showInactivePrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether inactive USD primitives appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether inactive USD primitives appear in the tree.

`setShowInactivePrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether inactive USD primitives appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether inactive USD primitives appear in the tree.

`showInvisiblePrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether invisible USD primitives appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether invisible USD primitives appear in the tree.

`setShowInvisiblePrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether invisible USD primitives appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether invisible USD primitives appear in the tree.

`showOverPrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether pure override USD primitives appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether pure override USD primitives appear in the tree.

`setShowOverPrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether pure override USD primitives appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether pure override USD primitives appear in the tree.

`showPrototypePrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether implicit prototype primitives appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether implicit prototype primitives appear in the tree.

`setShowPrototypePrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether implicit prototype primitives appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether implicit prototype primitives appear in the tree.

`showLayerInfoPrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether Houdini Layer Info primitives appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether Houdini Layer Info primitives appear in the tree.

`setShowLayerInfoPrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether Houdini Layer Info primitives appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether Houdini Layer Info primitives appear in the tree.

`showHiddenInUiPrimitives()` → `bool`

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether primitives configured to be hidden in the UI should appear in the tree.

Return the state of the toggle on the Scene Graph Tree toolbar that controls whether primitives configured to be hidden in the UI should appear in the tree.

`setShowHiddenInUiPrimitives(show)`

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether primitives configured to be hidden in the UI appear in the tree.

Set the state of the toggle on the Scene Graph Tree toolbar that controls whether primitives configured to be hidden in the UI appear in the tree.

## Scene Graph Tree Columns 

`allColumns()` → `tuple` of `str`

Return a tuple of strings with the symbolic names of all the columns that can be enabled in the scene graph tree. This corresponds to the set of all columns listed under the scene graph tree settings menu.

Return a tuple of strings with the symbolic names of all the columns that can be enabled in the scene graph tree.

`visibleColumns()` → `tuple` of `str`

Return a tuple of strings with the symbolic names of all the columns that are currently enabled in the scene graph tree. This corresponds to the set of columns listed under the scene graph tree settings menu that are checked.

Return a tuple of strings with the symbolic names of all the columns that are currently enabled in the scene graph tree.

`setVisibleColumns(columns)`

Return a tuple of strings with the symbolic names of all the columns that are currently enabled in the scene graph tree. This corresponds to the set of columns listed under the scene graph tree settings menu that are checked.

Return a tuple of strings with the symbolic names of all the columns that are currently enabled in the scene graph tree.

## Scene Graph Tree Filtering 

`filterPattern()` → `str`

Return the current value set in the scene graph tree filter field. Only primitives that match this pattern (and their ancestor primitives) appear in the scene graph tree. This pattern supports all the standard primitive pattern matching capabilities described in [Primitive matching patterns](../../solaris/pattern.html "How to use the USD primitive matching syntax.").

Return the current value set in the scene graph tree filter field.

`setFilterPattern(pattern)`

Set the pattern string in the scene graph tree filter field.

Set the pattern string in the scene graph tree filter field.

## Scene Graph Tree Expansion 

`expandedPrimitives(include_leaf_primitives=False)` → `list` of `pxr.Sdf.Path`

Return a list of scene graph locations that are expanded in the scene graph tree. If `include_leaf_primitives` is `True`, all children of expanded primitives will also be returned in the list, effectively returning a list of all visible primitives in the tree. Otherwise only primitives that are actually expanded are returned, meaning that no leaf primitives (which have no children) will ever be returned in this mode.

Return a list of scene graph locations that are expanded in the scene graph tree.

`collapsePrimitives(paths)`

Collapse the scene graph tree locations indicated by the strings or `pxr.Sdf.Path` objects in the iterable `paths` parameter. Descendants of these primitives will no longer be visible in the tree. If a primitive in `paths` is not currently visible or is already collapsed, the tree will not change.

Collapse the scene graph tree locations indicated by the strings or pxr.Sdf.Path objects in the iterable paths parameter.

`expandPrimitives(paths, collapse_others=False, expand_leaf_primitives=False)`

Expand the scene graph tree such that the locations indicated by the strings or `pxr.Sdf.Path` objects in the iterable `paths` parameter are visible. If `collapse_others` is `True`, all scene graph tree locations will be collapsed before expanding any primitives, leaving the tree in a state where exactly the provided list of scene graph locations will be visible. If `expand_leaf_primitives` is `True`, then the tree will be expanded such that all the primitives in the `paths` object will not just be made visible, but will be expanded, making all of their children visible as well.

Expand the scene graph tree such that the locations indicated by the strings or pxr.Sdf.Path objects in the iterable paths parameter are visible.

## Collections Tree 

`splitPosition()` → `float`

Return a number indicating the position of the splitter bar that separates the scene graph tree from the collection tree. The value will between -1.0 and 2.0. Any value between 0.0 and 1.0 indicates that both panes are visible, and the value indicates the proportion of the space taken up by the collection tree (i.e. the value reflects the distance of the splitter bar from the bottom of the pane).

A value greater than 1.0 indicates that the splitter bar is at the top of the pane, hiding the scene graph tree. Subtracting 1.0 from the value indicates the position of the splitter bar before the scene graph tree was collapsed.

A value less than 0.0 indicates that the splitter bar is at the bottom of the pane, hiding the collection tree. Adding 1.0 to the value indicates the position of the splitter bar before the collection tree was collapsed.

Return a number indicating the position of the splitter bar that separates the scene graph tree from the collection tree.

`setSplitPosition(position)`

Set the position of the splitter bar that separates the scene graph tree from the collection tree. This value must be between -1.0 and 2.0. See **splitPosition** for a description of the meaning of the position value.

Set the position of the splitter bar that separates the scene graph tree from the collection tree.

`collectionPrimitives()` → `str`

Return the string pattern that controls which USD primitives are searched
to populate the collection panel at the bottom of the scene graph tree.

Return the string pattern that controls which USD primitives are searched
to populate the collection panel at the bottom of the scene graph tree.

`setCollectionPrimitives(pattern)`

Set the string pattern that controls which USD primitive are searched to
populate the collection panel at the bottom of the scene graph tree.

Set the string pattern that controls which USD primitive are searched to
populate the collection panel at the bottom of the scene graph tree.

## Collection Tree Filtering 

`collectionFilterPattern()` → `str`

Return the current value set in the collection tree filter field. Only collections and selection rules that match this pattern (and their ancestors) appear in the collection tree. This pattern uses standard Houdini string matching techniques to test each entry in the tree.

Return the current value set in the collection tree filter field.

`setCollectionFilterPattern(pattern)`

Set the pattern string in the collection tree filter field.

Set the pattern string in the collection tree filter field.

## Methods from [hou.Pane](Pane.html) 

`tabs()` → tuple of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the pane tabs in this pane.

Return the pane tabs in this pane.

`tabOfType(type, index=0)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Find and return a pane tab with the desired type, or `None` if no such tab
exists in the pane.

If there are multiple tabs in the pane with the desired type, then the
first found tab is returned. Use `index` to return the other tabs. For
example, use `index=0` to return the first found tab, use `index=1` to
return the second found tab, etc.

See also [hou.ui.paneTabOfType](ui.html#paneTabOfType).

Find and return a pane tab with the desired type, or None if no such tab
exists in the pane.

`currentTab()` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return the currently focused pane tab.

See also [hou.PaneTab.setIsCurrentTab](PaneTab.html#setIsCurrentTab).

Return the currently focused pane tab.

`createTab(type)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Create a new pane tab with the desired type and return it. The new pane
tab will be current (i.e. it will be the pane tab that’s open).

Create a new pane tab with the desired type and return it.

`splitHorizontally()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Split the pane, adding a new pane to the right, and return the new pane.
The new pane will have a single tab whose type is the same as the type of
this pane’s current tab.

See also [hou.Pane.splitVertically](Pane.html#splitVertically).

Split the pane, adding a new pane to the right, and return the new pane.

`splitVertically()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Split the pane, adding a new pane to the bottom, and return the new pane.
The new pane will have a single tab whose type is the same as the type of
this pane’s current tab.

See also [hou.Pane.splitHorizontally](Pane.html#splitHorizontally).

Split the pane, adding a new pane to the bottom, and return the new pane.

`desktop()` → [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).") or `None`

Return the desktop in which this pane exists, or `None` if it is in
a floating panel that’s not attached to the desktop.

Return the desktop in which this pane exists, or None if it is in
a floating panel that’s not attached to the desktop.

`isMaximized()` → `bool`

Return `True` if this pane is maximized.

Return True if this pane is maximized.

`setIsMaximized(on)`

Set the maximized state of this pane.

Set the maximized state of this pane.

`getSplitParent()` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the parent split pane if the Pane is nested under a split.

Return the parent split pane if the Pane is nested under a split.

`getSplitChild(self,index)` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or `None`

Return the split child Pane at index if the Pane is a split.

Return the split child Pane at index if the Pane is a split.

`splitSwap()`

Swap the left and right panes of an horizontal split Pane.
Swap the top and bottom panes of a vertical split Pane.

Swap the left and right panes of an horizontal split Pane.

`splitRotate()`

Turn an horizontal split Pane into a vertical split Pane.

Turn an horizontal split Pane into a vertical split Pane.

`isSplitMinimized()` → `bool`

Return True if the Pane is minimized on the split.
A split can’t be minimized and maximized at the same time.
In its default state, a split is not minimized and not maximized.

Return True if the Pane is minimized on the split.

`isSplitMaximized()` → `bool`

Return True if the Pane is maximized on the split.
A split can’t be minimized and maximized at the same time.
In its default state, a split is not minimized and not maximized.

Return True if the Pane is maximized on the split.

`setIsSplitMaximized(on)` → `bool`

Set the maximized state of a split.

Set the maximized state of a split.

`isSplit()` → `bool`

Return True if the pane is a split.

Return True if the pane is a split.

`setSplitFraction(self,fraction)`

Set the split fraction of the parent split.

Set the split fraction of the parent split.

`getSplitFraction(self,fraction)` → `double`

Return the split fraction of the parent split.

Return the split fraction of the parent split.

`setSplitDirection(self,dir)`

Set the split direction of the parent split.

Set the split direction of the parent split.

`getSplitDirection(self,dir)` → `double`

Return the split direction of the parent split.

Return the split direction of the parent split.

`isShowingPaneTabs()` → `bool`

Return True if the Pane is showing pane tabs.

Return True if the Pane is showing pane tabs.

`setShowPaneTabs(self,on)`

Show or Hide the pane tabs bar.

This method is deprecated in favor of `showPaneTabs`.

Show or Hide the pane tabs bar.

`showPaneTabs(self,on)`

Show or Hide the pane tabs bar.

Show or Hide the pane tabs bar.

`isShowingPaneTabsStow()` → `bool`

Return True if the Pane is showing the pane tabs stow bar when pane tabs
are hidden.

Return True if the Pane is showing the pane tabs stow bar when pane tabs
are hidden.

`showPaneTabsStow(self,on)`

Show or Hide the pane tabs stow bar button when pane tabs are hidden.

Show or Hide the pane tabs stow bar button when pane tabs are hidden.

`qtParentWindow()` → `QWidget`

Return a `PySide2.QtWidgets.QWidget` instance that represents the window
containing the pane.

Return a PySide2.QtWidgets.QWidget instance that represents the window
containing the pane.

`qtScreenGeometry()` → `QRect`

Return the geometry of the pane as a `PySide2.QtCore.QRect`
object. The `x` and `y` properties of the returned `QRect` object
point to the top-left corner of the pane in screen coordinates.

Return the geometry of the pane as a PySide2.QtCore.QRect
object.

---

# hou.confirmType

_Kind: unknown_



[hou](index.html)

# hou.confirmType module

Enumeration of confirmation dialog suppression options.

## Values 

`hou.confirmType.NoConfirmType`

`hou.confirmType.OverwriteFile`

`hou.confirmType.UnlockNode`

`hou.confirmType.DeleteSpareParameters`

`hou.confirmType.DeleteWithoutReferences`

`hou.confirmType.NestedChannelGroups`

`hou.confirmType.SiblingChannelGroups`

`hou.confirmType.DeleteShelfElement`

`hou.confirmType.DeleteGalleryEntry`

`hou.confirmType.InactiveSnapMode`

`hou.confirmType.BackgroundSave`

`hou.confirmType.LockMultiNode`

`hou.confirmType.SaveEmbeddedDefinitions`

`hou.confirmType.OCIOChangeReminder`

`hou.confirmType.OCIOPackageExists`

`hou.confirmType.OverwriteRecipe`

`hou.confirmType.TopCookSave`

`hou.confirmType.TopDeleteResults`

`hou.confirmType.TopDeleteTempDir`

`hou.confirmType.TopHotKeyCancelCook`

`hou.confirmType.TopViewResults`

`hou.confirmType.TopTerminateRemoteSession`

---

# hou.drawableDisplayMode

_Kind: unknown_



[hou](index.html)

# hou.drawableDisplayMode module

Enumerator for the drawable display mode.

## Values 

`hou.drawableDisplayMode.CurrentViewportMode`

Specifies the display mode currently active in the viewport.

`hou.drawableDisplayMode.WireframeMode`

Specifies the display mode as wireframe.

---

# hou.drawableGeometryPointStyle

_Kind: unknown_



[hou](index.html)

# hou.drawableGeometryPointStyle module

Enumeration used with [hou.GeometryDrawable](GeometryDrawable.html "Advanced drawable for drawing guide geometries.") to specify the style of points to draw.

## Values 

`hou.drawableGeometryPointStyle.LinearCircle`

Linear circle

`hou.drawableGeometryPointStyle.LinearSquare`

Linear square

`hou.drawableGeometryPointStyle.RingsCircle`

Circular rings

`hou.drawableGeometryPointStyle.RingsSquare`

Square rings

`hou.drawableGeometryPointStyle.SmoothCircle`

Smooth circle

`hou.drawableGeometryPointStyle.SmoothSquare`

Smooth square

`hou.drawableGeometryPointStyle.ArrowUp`

Arrow pointing up.

`hou.drawableGeometryPointStyle.Cross`

Cross

`hou.drawableGeometryPointStyle.Cube`

3D cube

`hou.drawableGeometryPointStyle.Diamond`

Diamond shape

`hou.drawableGeometryPointStyle.Diamond2`

Diamond shape with dash lines.

`hou.drawableGeometryPointStyle.Diamond3`

Diamond-cross shape with dash lines.

`hou.drawableGeometryPointStyle.Flare`

Flare shape.

`hou.drawableGeometryPointStyle.Frame`

Simple frame.

`hou.drawableGeometryPointStyle.Frame2`

Frame with dash lines.

`hou.drawableGeometryPointStyle.Frame3`

Frame with dotted line.

`hou.drawableGeometryPointStyle.Locate`

Locate-arrow shape.

`hou.drawableGeometryPointStyle.Locate2`

Simple locate shape.

`hou.drawableGeometryPointStyle.Plus`

Plus sign.

`hou.drawableGeometryPointStyle.Ring`

Simple ring.

`hou.drawableGeometryPointStyle.Ring2`

Simple ring with dashed line.

`hou.drawableGeometryPointStyle.Ring3`

Two color ring.

`hou.drawableGeometryPointStyle.Ring4`

Ring with triple lines.

`hou.drawableGeometryPointStyle.Ring5`

Dotted ring.

`hou.drawableGeometryPointStyle.Target1`

Target shape 1.

`hou.drawableGeometryPointStyle.Target2`

Target shape 2.

`hou.drawableGeometryPointStyle.Target3`

Target shape 3.

`hou.drawableGeometryPointStyle.Target4`

Target shape 4.

`hou.drawableGeometryPointStyle.TriangleDown`

Triangle pointing down.

`hou.drawableGeometryPointStyle.TriangleUp`

Triangle pointing up.

---

# hou.drawablePrimitive

_Kind: unknown_



[hou](index.html)

# hou.drawablePrimitive module

Enumerator for the drawable primitive types.

## Values 

`hou.drawablePrimitive.Circle`

`hou.drawablePrimitive.Sphere`

`hou.drawablePrimitive.Tube`

---

# hou.drawableTextOrigin

_Kind: unknown_



[hou](index.html)

# hou.drawableTextOrigin module

Enumeration used with [hou.TextDrawable](TextDrawable.html "A drawable object to render text in the viewport.") to specify the reference point of the text within its bounding box.

## Values 

`hou.drawableTextOrigin.BottomLeft`

Set the text reference point at the bottom left position of the bounding box.

`hou.drawableTextOrigin.BottomCenter`

Set the text reference point at the bottom center position of the bounding box.

`hou.drawableTextOrigin.BottomRight`

Set the text reference point at the bottom right position of the bounding box.

`hou.drawableTextOrigin.LeftCenter`

Set the text reference point at the left center position of the bounding box.

`hou.drawableTextOrigin.RightCenter`

Set the text reference point at the right center position of the bounding box.

`hou.drawableTextOrigin.UpperLeft`

Set the text reference point at the upper left position of the bounding box.

`hou.drawableTextOrigin.UpperCenter`

Set the text reference point at the upper center position of the bounding box.

`hou.drawableTextOrigin.UpperRight`

Set the text reference point at the upper right position of the bounding box.

---

# hou.fileChooserMode

_Kind: unknown_



[hou](index.html)

# hou.fileChooserMode module

Enumeration of possible read/write modes for the file chooser.

See [hou.ui.selectFile](ui.html#selectFile).

## Values 

`hou.fileChooserMode.Read`

`hou.fileChooserMode.Write`

`hou.fileChooserMode.ReadAndWrite`

---

# hou.isUIAvailable()

_Kind: unknown_



[hou](index.html)

# hou.isUIAvailable HOM function

Return whether or not the hou.ui module is available.

`isUIAvailable()` → bool

The hou.ui module is not available in the command-line interpreter or in
MPlay, and this function helps you to write scripts that will run in
Houdini and command-line and/or MPlay.

|  |  |
| --- | --- |
| See also | - [hou.ui](ui.html) |

---

# hou.nodeFootprint

_Kind: unknown_



[hou](index.html)

# hou.nodeFootprint module

Enumeration of the specialized node footprints supported by the network editor.

These values can be used to initialize a [hou.NetworkFootprint](NetworkFootprint.html "Describes the conditions under which a footprint ring should be displayed for a node in a network editor pane.") object to
be passed to a [hou.NetworkEditor](NetworkEditor.html "Represents a Network Editor panetab.") object specifying which nodes should be
drawn with “footprint” circles around them.

## Values 

`hou.nodeFootprint.InsertionPoint`

Draw a footprint around the LOP node that is currently set as the insertion point on the containing LOP Network.

---

# hou.paneLinkType

_Kind: unknown_



[hou](index.html)

# hou.paneLinkType module

Enumeration of possible pane link values.

## Values 

`hou.paneLinkType.Pinned`

`hou.paneLinkType.Group1`

`hou.paneLinkType.Group2`

`hou.paneLinkType.Group3`

`hou.paneLinkType.Group4`

`hou.paneLinkType.Group5`

`hou.paneLinkType.Group6`

`hou.paneLinkType.Group7`

`hou.paneLinkType.Group8`

`hou.paneLinkType.FollowSelection`

---

# hou.paneTabType

_Kind: unknown_



[hou](index.html)

# hou.paneTabType module

Enumeration of pane tab types.

## Values 

`hou.paneTabType.AssetBrowser`

`hou.paneTabType.ApexEditor`

`hou.paneTabType.BundleList`

`hou.paneTabType.ChannelEditor`

`hou.paneTabType.ChannelList`

`hou.paneTabType.ChannelViewer`

`hou.paneTabType.CompositorViewer`

`hou.paneTabType.ContextViewer`

`hou.paneTabType.DataTree`

`hou.paneTabType.DetailsView`

`hou.paneTabType.EngineSessionSync`

`hou.paneTabType.HandleList`

`hou.paneTabType.HelpBrowser`

`hou.paneTabType.IPRViewer`

`hou.paneTabType.LightLinker`

`hou.paneTabType.MaterialPalette`

`hou.paneTabType.NetworkEditor`

`hou.paneTabType.OutputViewer`

`hou.paneTabType.Parm`

`hou.paneTabType.ParmSpreadsheet`

`hou.paneTabType.PerformanceMonitor`

`hou.paneTabType.PythonPanel`

`hou.paneTabType.PythonShell`

`hou.paneTabType.RenderGallery`

`hou.paneTabType.SceneViewer`

`hou.paneTabType.ShaderViewer`

`hou.paneTabType.TakeList`

`hou.paneTabType.Textport`

`hou.paneTabType.TreeView`

---

# hou.parmFilterCriteria

_Kind: unknown_



[hou](index.html)

# hou.parmFilterCriteria module

Enumeration of Parameter filter criteria.

See [Searching and filtering parameters](../../documents/network/parms.html#search)
See [hou.NetworkEditor.parmFilterCriteria](NetworkEditor.html#parmFilterCriteria).
See [hou.NetworkEditor.setParmFilterCriteria](NetworkEditor.html#setParmFilterCriteria).
See [hou.ParameterEditor.filterCriteria](ParameterEditor.html#filterCriteria).
See [hou.ParameterEditor.setFilterCriteria](ParameterEditor.html#setFilterCriteria).

## Values 

`hou.parmFilterCriteria.NameOrLabel`

`hou.parmFilterCriteria.Name`

`hou.parmFilterCriteria.Label`

`hou.parmFilterCriteria.RawValue`

`hou.parmFilterCriteria.EvaluatedValue`

---

# hou.parmFilterMode

_Kind: unknown_



[hou](index.html)

# hou.parmFilterMode module

Enumeration of Parameter filter modes.

See [Searching and filtering parameters](../../documents/network/parms.html#search)
See [hou.NetworkEditor.parmFilterMode](NetworkEditor.html#parmFilterMode).
See [hou.NetworkEditor.setParmFilterMode](NetworkEditor.html#setParmFilterMode).
See [hou.ParameterEditor.filterMode](ParameterEditor.html#filterMode).
See [hou.ParameterEditor.setFilterMode](ParameterEditor.html#setFilterMode).

## Values 

`hou.parmFilterMode.AllParms`

`hou.parmFilterMode.AllParmsAndHeadings`

`hou.parmFilterMode.TimeDependentParms`

`hou.parmFilterMode.ScopedParms`

`hou.parmFilterMode.AutoScopedParms`

`hou.parmFilterMode.GraphSelectedParms`

`hou.parmFilterMode.NonDefaultParms`

`hou.parmFilterMode.ParmsWithExpressions`

`hou.parmFilterMode.ParmsWithOverrides`

`hou.parmFilterMode.InvisibleParms`

`hou.parmFilterMode.VisibleAndInvisibleParms`

`hou.parmFilterMode.SearchNoControlMenus`

---

# hou.perfMonObjectView

_Kind: unknown_



[hou](index.html)

# hou.perfMonObjectView module

Enumeration of the different structures that are used to view objects in the Performance Monitor panetab.

## Values 

`hou.perfMonObjectView.List`

`hou.perfMonObjectView.Tree`

`hou.perfMonObjectView.EventLog`

---

# hou.perfMonTimeFormat

_Kind: unknown_



[hou](index.html)

# hou.perfMonTimeFormat module

Enumeration of the different formats used when viewing times in the Performance Monitor panetab.

## Values 

`hou.perfMonTimeFormat.Absolute`

`hou.perfMonTimeFormat.Percent`

---

# hou.perfMonTimeUnit

_Kind: unknown_



[hou](index.html)

# hou.perfMonTimeUnit module

Enumeration of the different units used when viewing times in the Performance Monitor panetab.

## Values 

`hou.perfMonTimeUnit.Seconds`

Display times in seconds.

`hou.perfMonTimeUnit.Milliseconds`

Display times in milliseconds.

---

# hou.pypanel

_Kind: unknown_



[hou](index.html)

# hou.pypanel module

Module containing functions related to Python panels.

## Functions 

`installFile(file_path)`

Install all the Python Panel interfaces defined in the given .pypanel file
into the current Houdini session.

file\_path

The .pypanel file to load.

Install all the Python Panel interfaces defined in the given .pypanel file
into the current Houdini session.

`interfaceByName(name)` → [hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.")

Return the Python Panel interface definition that corresponds to the given
interface name.

Return None if no such interface definition exists.

Return the Python Panel interface definition that corresponds to the given
interface name.

`interfacesInFile(file_path)` → `tuple` of [hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.")

Return all the Python Panel interface definitions inside the given .pypanel
file. See [hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.") for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `file_path` does not refer to a valid
.pypanel file.

Return all the Python Panel interface definitions inside the given .pypanel
file.

`interfaces()` → `dict` of `str` to [hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.")

Return all the Python Panel interface definitions currently installed.
Returns a dictionary mapping interface names to corresponding
[hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.") instances.

See [hou.PythonPanelInterface](PythonPanelInterface.html "Represents the definition of a Python panel interface.") for more information.

Return all the Python Panel interface definitions currently installed.

`menuInterfaces()` → `tuple` of `str`

Return a tuple of the names of the interfaces currently shown
in the Python Panel drop-down menu.

Return a tuple of the names of the interfaces currently shown
in the Python Panel drop-down menu.

`setMenuInterfaces(names)`

Set the Python Panel drop-down menu to the list of interface names. Note
that `__separator__` is a valid name to indicate a separator in the list.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `names` contains interfaces that are not installed

Set the Python Panel drop-down menu to the list of interface names.

---

# hou.qt package

_Kind: unknown_



Module containing Qt related functions.

## Classes 

- [hou.qt.ColorField](ColorField.html)

  A widget for color input.
- [hou.qt.ColorPalette](ColorPalette.html)

  A convenient widget for quick olor selection from a small palette of colors.
- [hou.qt.ColorSwatchButton](ColorSwatchButton.html)

  A button used for selecting colors with the Houdini look and feel.
- [hou.qt.ComboBox](ComboBox.html)

  A non-scrollable combo box (menu button and menu) with the Houdini look and feel.
- [hou.qt.Dialog](Dialog.html)

  A simple dialog with the Houdini look and feel.
- [hou.qt.FieldLabel](FieldLabel.html)

  A simple label for input fields.
- [hou.qt.FileChooserButton](FileChooserButton.html)

  A button with the Houdini look and feel that opens the Houdini file chooser dialog when clicked.
- [hou.qt.FileLineEdit](FileLineEdit.html)

  QLineEdit widget customized for use as a file chooser field.
- [hou.qt.GridLayout](GridLayout.html)

  A grid layout specific for Houdini UI with layout properties that render consistently across all supported platforms.
- [hou.qt.HelpButton](HelpButton.html)

  A button with the Houdini look and feel that opens a help page when clicked.
- [hou.qt.Icon](Icon.html)

  An icon generated from a Houdini icon name.
- [hou.qt.InputField](InputField.html)

  A vector of text fields (one to four) that store either integers, floats or
  strings.
- [hou.qt.ListEditor](ListEditor.html)

  A convenient user interface (as a dialog or a reusable widget) for displaying/editing a list of strings.
- [hou.qt.Menu](Menu.html)

  A menu with the Houdini look and feel.
- [hou.qt.MenuBar](MenuBar.html)

  A menubar with the Houdini look and feel.
- [hou.qt.MenuButton](MenuButton.html)

  A button with the Houdini look and feel that opens a drop-down menu when clicked.
- [hou.qt.NodeChooserButton](NodeChooserButton.html)

  A button with the Houdini look and feel that opens the Houdini node chooser dialog when clicked.
- [hou.qt.ParmChooserButton](ParmChooserButton.html)

  A button with the Houdini look and feel that opens the Houdini node chooser dialog when clicked.
- [hou.qt.ParmDialog](ParmDialog.html)

  A Houdini parameters dialog.
- [hou.qt.ParmTupleChooserButton](ParmTupleChooserButton.html)

  A button with the Houdini look and feel that opens the Houdini node chooser dialog when clicked.
- [hou.qt.SearchLineEdit](SearchLineEdit.html)

  QLineEdit widget customized for use as a search or filter field.
- [hou.qt.Separator](Separator.html)

  A simple separator widget with the Houdini look and feel.
- [hou.qt.ToolTip](ToolTip.html)

  A tooltip window with the Houdini look and feel that can be used for hover tooltips.
- [hou.qt.TrackChooserButton](TrackChooserButton.html)

  A button with the Houdini look and feel that opens the Houdini track chooser dialog when clicked.
- [hou.qt.ViewerOverlay](ViewerOverlay.html)

  A base window class to implement a viewer Qt window overlay.
- [hou.qt.Window](Window.html)

  A generic window with the Houdini look and feel.
- [hou.qt.WindowOverlay](WindowOverlay.html)

  A base window class to implement a Qt overlay window.
- [hou.qt.XMLMenuParser](XMLMenuParser.html)

  Object for dealing with XML menus.
- [hou.qt.canCreateIcon()](canCreateIcon.html)

  Return true if a valid (non-empty) icon can be created from the supplied icon name.
- [hou.qt.createCheckBox()](createCheckBox.html)

  This method is deprecated.
- [hou.qt.createComboBox()](createComboBox.html)

  This method is deprecated.
- [hou.qt.createDialog()](createDialog.html)

  This method is deprecated.
- [hou.qt.createFileChooserButton()](createFileChooserButton.html)

  This method is deprecated.
- [hou.qt.createHelpButton()](createHelpButton.html)

  This method is deprecated.
- [hou.qt.createIcon()](createIcon.html)

  This method is deprecated.
- [hou.qt.createMenu()](createMenu.html)

  This method is deprecated.
- [hou.qt.createMenuBar()](createMenuBar.html)

  This method is deprecated.
- [hou.qt.createMenuButton()](createMenuButton.html)

  This method is deprecated.
- [hou.qt.createNodeChooserButton()](createNodeChooserButton.html)

  This method is deprecated.
- [hou.qt.createSeparator()](createSeparator.html)

  This method is deprecated.
- [hou.qt.createToolTip()](createToolTip.html)

  This method is deprecated.
- [hou.qt.createWindow()](createWindow.html)

  This method is deprecated.
- [hou.qt.editList()](editList.html)

  Returns an edited string list.
- [hou.qt.extendedKeyEventInfo()](extendedKeyEventInfo.html)

  Returns a dictionary containing some extended info that Houdini maintains
  for Qt key events value.
- [hou.qt.floatingPanelWindow()](floatingPanelWindow.html)

  Return a QWidget instance representing the window for the specified floating panel.
- [hou.qt.fromQColor()](fromQColor.html)

  Convert the given QColor to a HOM color and alpha value.
- [hou.qt.getBrush()](getBrush.html)

  Return a QBrush object for a specified Houdini resource color.
- [hou.qt.getColor()](getColor.html)

  Return a QColor object for a specified Houdini resource color.
- [hou.qt.getCursor()](getCursor.html)

  Return a QCursor object for a Houdini cursor.
- [hou.qt.hotkeyAssignments()](hotkeyAssignments.html)

  Return a tuple of strings that represent the hotkeys currently assigned to
  each action associated with a tuple of hotkey symbols. The key strings are
  of the form returned by the method, which is a
  combination of the symbol on the key, and any modifier keys involved, such
  as "Ctrl+Shift+G".
- [hou.qt.inchesToPixels()](inchesToPixels.html)

  Converts inches to pixels, accounting for both Qt and Houdini’s dpi settings.
- [hou.qt.mainWindow()](mainWindow.html)

  Return a QWidget instance representing the main Houdini Window.
- [hou.qt.mimeType](mimeType.html)

  Enumeration of Houdini MIME types used to identify data in drag-and-drop operations.
- [hou.qt.nativeModifierIndependentKeyCode()](nativeModifierIndependentKeyCode.html)

  Interprets the native scan code and virtual key code from a Qt key event to
  return an integer value that is unaffected by held modifiers for the purposes
  of identifying a key. This can be used to maintain a dictionary of held
  keys.
- [hou.qt.pixelsToInches()](pixelsToInches.html)

  Converts pixels to inches, accounting for both Qt and Houdini’s dpi
  settings.
- [hou.qt.qtKeyEventToString()](qtKeyEventToString.html)

  Converts a Qt key event into a string that is suitable for UI display or to
  pass to the hot key manager.
- [hou.qt.qtKeyForUI()](qtKeyForUI.html)

  Uses the available extended key event info maintained by Houdini to return
  the Qt key value for a Qt key event if modifiers were ignored. If no extended
  info is available, simply returns event.key().
- [hou.qt.qtKeyToString()](qtKeyToString.html)

  Converts a Qt key with Qt modifiers and the key event’s text into a string
  that is suitable for UI display or to pass to the hot key manager.
- [hou.qt.qtKeyToUIKey()](qtKeyToUIKey.html)

  Converts a Qt key with Qt modifiers into a UI key and UI modifiers if
  possible.
- [hou.qt.registerKeyResolveInfoCallback()](registerKeyResolveInfoCallback.html)

  Registers a Python callback that Houdini will call for the given widget when building the key resolve info against which key events are resolved.
- [hou.qt.resolveKeyEvent()](resolveKeyEvent.html)

  Resolves a Qt key event to a hotkey symbol representing a command/action.
- [hou.qt.selectColorFromPalette()](selectColorFromPalette.html)

  Returns a selected QColor value from a color palette.
- [hou.qt.skipClosingMenusForCurrentButtonPress()](skipClosingMenusForCurrentButtonPress.html)

  Disable automatic closing of menus for the current mouse button event.
- [hou.qt.styleSheet()](styleSheet.html)

  Return the Houdini style sheet.
- [hou.qt.toQColor()](toQColor.html)

  Convert the given HOM color and alpha value to a QColor.
- [hou.qt.unregisterKeyResolveInfoCallback()](unregisterKeyResolveInfoCallback.html)

  Unregisters a previously registered Python callback that Houdini will call for the given widget when building the key resolve info against which key events are resolved.

---

# hou.resourceEventMessage

_Kind: unknown_



[hou](index.html)

# hou.resourceEventMessage module

Enumeration of the resource events that can be handled by callback functions.

See [hou.ui.addResourceEventCallback](ui.html#addResourceEventCallback).

## Values 

`hou.resourceEventMessage.OnActivate`

Event triggered after a viewer handle has been activated.

`hou.resourceEventMessage.OnCustomEvent`

Event triggered when [hou.ui.fireResourceCustomEvent](ui.html#fireResourceCustomEvent) is called.

`hou.resourceEventMessage.OnDeactivate`

Event triggered after a viewer handle has been deactivated.

`hou.resourceEventMessage.OnExit`

Event triggered after a viewer state ends.

`hou.resourceEventMessage.OnEnter`

Event triggered after a viewer state begins.

`hou.resourceEventMessage.OnExit`

Event triggered after a viewer state ends.

`hou.resourceEventMessage.OnGenerate`

Event triggered after a nodeless viewer state begins.

`hou.resourceEventMessage.OnInterrupt`

Event triggered after a viewer state has been interrupted.

`hou.resourceEventMessage.OnLoad`

Event triggered after a package has been successsfully loaded.

`hou.resourceEventMessage.OnPreEnter`

Event triggered before a viewer state begins.

`hou.resourceEventMessage.OnPrintMessage`

Event triggered when [hou.ui.printViewerStateMessage](ui.html#printViewerStateMessage) is called.

`hou.resourceEventMessage.OnReload`

Event triggered after a viewer state or package has been successsfully reloaded.

`hou.resourceEventMessage.OnResume`

Event triggered after a viewer state has resumed after an interruption.

`hou.resourceEventMessage.OnRegister`

Event triggered after a viewer state has been successfully registered.

`hou.resourceEventMessage.OnUnload`

Event triggered after a package has been successsfully unloaded.

`hou.resourceEventMessage.OnUnregister`

Event triggered after a viewer state has been successfully un-registered.

`hou.resourceEventMessage.OnRuntimeError`

Event triggered when a runtime error occurs during a viewer state operation.

`hou.resourceEventMessage.NoEventType`

An invalid viewer state event type.

---

# hou.scrollPosition

_Kind: unknown_



[hou](index.html)

# hou.scrollPosition module

Enumeration of scrolling position modes.

See [hou.NetworkEditor.parmScrollTo](NetworkEditor.html#parmScrollTo).
See [hou.ParameterEditor.scrollTo](ParameterEditor.html#scrollTo).

## Values 

`hou.scrollPosition.Auto`

Adjust the scroll only when the parameter bounding box is outside the current scroll window.
Uses top alignment if the bounding box was above the scroll window or bottom alignment otherwise.

`hou.scrollPosition.Top`

Adjust the scroll aligning the top of the parameter bounding box to the top of the scroll window.

`hou.scrollPosition.Center`

Adjust the scroll aligning the center of the parameter bounding box to the center of the scroll window.

`hou.scrollPosition.Bottom`

Adjust the scroll aligning the bottom of the parameter bounding box to the bottom of the scroll window.

---

# hou.secureSelectionOption

_Kind: unknown_



[hou](index.html)

# hou.secureSelectionOption module

Enumeration of the secure selection options used by viewer state selectors.

Used by:

- [hou.ViewerStateTemplate.bindGeometrySelector](ViewerStateTemplate.html#bindGeometrySelector)
- [hou.ViewerStateTemplate.bindObjectSelector](ViewerStateTemplate.html#bindObjectSelector)
- [hou.ViewerStateTemplate.bindSceneGraphSelector](ViewerStateTemplate.html#bindSceneGraphSelector)
- [hou.ViewerStateTemplate.bindDynamicsSelector](ViewerStateTemplate.html#bindDynamicsSelector)
- [hou.ViewerStateTemplate.bindDynamicsPointSelector](ViewerStateTemplate.html#bindDynamicsPointSelector)
- [hou.ViewerStateTemplate.bindDynamicsPolygonSelector](ViewerStateTemplate.html#bindDynamicsPolygonSelector)

## Values 

`hou.secureSelectionOption.Ignore`

Selector ignores the viewer’s secure selection setting.

`hou.secureSelectionOption.Obey`

Selector obeys the viewer’s secure selection setting.

`hou.secureSelectionOption.On`

Selector sets the viewer’s secure selection to On when it starts.

`hou.secureSelectionOption.Off`

Selector sets the viewer’s secure selection to Off when it starts.

---

# hou.severityType

_Kind: unknown_



[hou](index.html)

# hou.severityType module

Enumeration of dialog message severities.

## Values 

`hou.severityType.Message`

`hou.severityType.ImportantMessage`

`hou.severityType.Warning`

`hou.severityType.Error`

`hou.severityType.Fatal`

---

# hou.stateGenerateMode

_Kind: unknown_



[hou](index.html)

# hou.stateGenerateMode module

Enumeration of possible node generation modes by states.

See [hou.SceneViewer.setCurrentState](SceneViewer.html#setCurrentState) for more information.

## Values 

`hou.stateGenerateMode.Insert`

`hou.stateGenerateMode.Branch`

`hou.stateGenerateMode.Enter`

---

# hou.stateViewerType

_Kind: unknown_



[hou](index.html)

# hou.stateViewerType module

Enumeration of state viewer types.

## Values 

`hou.stateViewerType.Scene`

`hou.stateViewerType.Compositor`

---

# hou.triggerSelectorAction

_Kind: unknown_



[hou](index.html)

# hou.triggerSelectorAction module

Enumerator representing the type of action a state selector can perform if triggered with [hou.SceneViewer.triggerStateSelector](SceneViewer.html#triggerStateSelector).

## Values 

`hou.triggerSelectorAction.Start`

Activate a selector.

`hou.triggerSelectorAction.Stop`

Deactivate a selector.

`hou.triggerSelectorAction.Toggle`

Start or stop a selector depending of the current selector state. If currently stopped, the selector is started otherwise it is stopped.

---

# hou.ui

_Kind: unknown_



[hou](index.html)

# hou.ui module

Module containing user interface related functions.

## Functions 

## Pane layout 

`curDesktop()` → [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).")

Return the current desktop.

Return the current desktop.

`desktop(name)` → [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).")

Return the desktop with the specified name.
Return None if no such desktop exists.

Return the desktop with the specified name.

`desktops()` → `tuple` of [hou.Desktop](Desktop.html "Class representing a Houdini desktop (a pane layout).")

Return all the desktops.

See [hou.Desktop.setAsCurrent](Desktop.html#setAsCurrent) for an example.

Return all the desktops.

`radialMenu(name)` → [hou.RadialMenu](RadialMenu.html)

Returns a [hou.RadialMenu](RadialMenu.html) object representing the named menu,
or `None` if the menu does not exist.

Returns a hou.RadialMenu object representing the named menu,
or None if the menu does not exist.

`radialMenus()` → `tuple` of [hou.RadialMenu](RadialMenu.html)

Returns a tuple of [hou.RadialMenu](RadialMenu.html) objects representing existing menus.

Returns a tuple of hou.RadialMenu objects representing existing menus.

`createRadialMenu(name, label)` → [hou.RadialMenu](RadialMenu.html)

Creates a new radial menu object with the given name and label.

Creates a new radial menu object with the given name and label.

`createRadialItem(submenu=False, callback=false)` → [hou.RadialScriptItem](RadialScriptItem.html)

Creates a temporary radial menu item.

submenu

Whether this item is a submenu or action.

callback

Whether this item is uses python callback or script (text).

Creates a temporary radial menu item.

`injectRadialItem(location, item)`

Injects a temporary radial menu item into the current menu.

location

The location on the radial menu (0 - 7, counterclockwise from top).

item

The radial menu item created by `createRadialItem`.

Injects a temporary radial menu item into the current menu.

`injectRadialMenu(name)`

Injects a registered menu and override the current menu.

name

The name of the menu.

Injects a registered menu and override the current menu.

`updateMainMenuBar()`

Forces label expressions to be re-evaluated for the main Houdini menu bar.
These top level menu items are never automatically refreshed, so it is up
to the creator of these menus to also install handlers that detect when a
condition has changed that might affect the menu, and call this method to
force a refresh.

Forces label expressions to be re-evaluated for the main Houdini menu bar.

`panes()` → `tuple` of [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.")

Return a tuple of all visible panes, including those in all floating
windows.

See also [hou.Desktop.panes](Desktop.html#panes).

Return a tuple of all visible panes, including those in all floating
windows.

`paneTabs()` → `tuple` of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return a tuple of all visible pane tabs, including those in all floating
windows.

See also [hou.Desktop.paneTabs](Desktop.html#paneTabs).

Return a tuple of all visible pane tabs, including those in all floating
windows.

`currentPaneTabs()` → `tuple` of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return a tuple of all visible pane tabs that are selected in their
containing panes, including those in all floating windows.

See also [hou.Desktop.currentPaneTabs](Desktop.html#currentPaneTabs).

Return a tuple of all visible pane tabs that are selected in their
containing panes, including those in all floating windows.

`floatingPaneTabs()` → `tuple` of [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.")

Return all the pane tabs in floating panels.

See also [hou.Desktop.floatingPaneTabs](Desktop.html#floatingPaneTabs).

Return all the pane tabs in floating panels.

`paneTabOfType(type, index=0)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or `None`

Find and return the pane tab with the desired type. If no such tab
exists, return None.

type

A [hou.paneTabType](paneTabType.html "Enumeration of pane tab types.") enumerated variable.

index

If there are multiple tabs with the desired type, this parameter
determines which one is returned. Use `index=0` to return the first
found tab, `index=1` to return the second found tab, etc. By default,
index is 0.

See also [hou.Desktop.paneTabOfType](Desktop.html#paneTabOfType).

Find and return the pane tab with the desired type.

`findPane(pane_id)` → [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") or None

Return the pane with the given unique id, or `None` if no such pane exists.

See also [hou.Desktop.findPane](Desktop.html#findPane).

Return the pane with the given unique id, or None if no such pane exists.

`findPaneTab(name)` → [hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") or None

Return the pane tab with the given name, or `None` if no such tab exists.

The name may optionally be prefixed by the desktop name and a period.

See also [hou.Desktop.findPaneTab](Desktop.html#findPaneTab).

Return the pane tab with the given name, or None if no such tab exists.

`floatingPanels()` → `tuple` of [hou.FloatingPanel](FloatingPanel.html "A floating window that contains one or more panes.")

Return all the visible floating panels.

See also [hou.Desktop.floatingPanels](Desktop.html#floatingPanels).

Return all the visible floating panels.

`paneUnderCursor()`

Return the [hou.Pane](Pane.html "A rectangular area of the desktop that contains one or more pane tabs.") object located under the mouse cursor. Return
`None` if no pane is located under the mouse cursor.

This method searches all visible panes including panes not attached to the
current desktop.

Return the hou.Pane object located under the mouse cursor.

`paneTabUnderCursor()`

Similar to [hou.ui.paneUnderCursor](ui.html#paneUnderCursor) but return the
[hou.PaneTab](PaneTab.html "One of the tabs inside a desktop pane.") object instead located under the mouse cursor. Return
`None` if no pane tab is located under the mouse cursor.

This method searches all visible pane tabs including pane tabs not attached
to the current desktop.

Similar to hou.ui.paneUnderCursor but return the
hou.PaneTab object instead located under the mouse cursor.

`hideAllMinimizedStowbars()` → `bool`

Return the value of a global flag that hides all the minimized stowbars and
split panes.

Return the value of a global flag that hides all the minimized stowbars and
split panes.

`setHideAllMinimizedStowbars(self,on)` → `bool`

Set the value of a global flag that hides all the minimized stowbars and
split panes. When the flag is on, the minimized stowbars of all pane tabs
,menus , the shelf dock or toolbars will be hidden. It also affect the split
bars of split panes, in which case, the split is rendered using a single
pixel line.

Set the value of a global flag that hides all the minimized stowbars and
split panes.

## Scripted UI 

`displayConfirmation(text, severity=hou.severityType.Message, help=None, title=None, details=None, details_label=None, suppress=hou.confirmType.OverwriteFile)` → bool

Pop up a window with a message, OK and Cancel buttons, and wait for the user to press a button.

text

The message to display.

severity

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") value that determines which icon to display
on the dialog. Note that using `hou.severityType.Fatal` will exit
Houdini after the user closes the dialog.

help

Additional help information to display below the main message.

title

The window’s title. If `None`, the title is “Houdini”.

details

A string containing extra messages that is not visible unless the
user clicks “Show Details”.

details\_label

A string containing the label for the expand/collapse button that
controls whether or not the detail text is visible.

suppress

Used to skip the display of this dialog if the user requested not
to be shown this confirmation dialog again.

```
'''Prompt the user if they want to overwrite a file, and save it if they choose OK.'''
if hou.ui.displayConfirmation("Overwrite the current hip file?", suppress=hou.confirmType.OverwriteFile):
    hou.hipFile.save()
```

Pop up a window with a message, OK and Cancel buttons, and wait for the user to press a button.

`displayCustomConfirmation(text, buttons=(), severity=hou.severityType.Message, default_choice=0, close_choice=-1, help=None, title=None, details=None, details_label=None, suppress=hou.confirmType.OverwriteFile)` → int

This method is the same as `displayConfirmation`, except it also accepts a
list of custom button labels and returns the selected button index instead
of a boolean value. The button index corresponds to the entry in the label
array that was selected in the pop up dialog. If fewer than two button labels
are specified, the default labels “OK” and “Cancel” will be added as
necessary to achieve the required length of at least two labels.

text

The message to display.

buttons

The labels for the buttons that appear in the dialog. If fewer than two
labels are passed in, “OK” and “Cancel” will be added as needed. For
example, if the method is called with `buttons=("Continue",)` the dialog
will display a “Continue” and “Cancel” button.

severity

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") value that determines which icon to display
on the dialog. Note that using `hou.severityType.Fatal` will exit
Houdini after the user closes the dialog.

default\_choice

The index of the button that is selected if the user presses enter.

close\_choice

The index of the button that is selected if the user presses escape
or closes the dialog.

help

Additional help information to display below the main message.

title

The window’s title. If `None`, the title is “Houdini”.

details

A string containing extra messages that is not visible unless the
user clicks “Show Details”.

details\_label

A string containing the label for the expand/collapse button that
controls whether or not the detail text is visible.

suppress

Used to skip the display of this dialog if the user requested not
to be shown this confirmation dialog again.

```
'''Before cooking the TOP network, prompts the user to either save the .hip
file, cook without saving the file, or cancel the cook operation completely.'''

def save_and_cook(top_network):
    buttons = ("Save and Continue", "Continue Without Saving", "Cancel")
    selected_button = hou.ui.displayCustomConfirmation("Save before cooking?", suppress=hou.confirmType.TopCookSave, buttons=buttons)

    if selected_button == 0:
        hou.hipFile.save()

    if selected_button != 2:
        top_network.cookWorkItems(block=True)
```

This method is the same as displayConfirmation, except it also accepts a
list of custom button labels and returns the selected button index instead
of a boolean value.

`displayMessage(text, buttons=('OK',), severity=hou.severityType.Message, default_choice=0, close_choice=-1, help=None, title=None, details=None, details_label=None, details_expanded=False, suppress=hou.confirmType.NoConfirmType)` → int

Pop up a small window with a message and one or more buttons and wait for
the user to press a button. Return the index of the button the user
pressed.

text

The message to display.

buttons

A sequence of strings containing the names of the buttons. By default
the message window contains a single OK button.

severity

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") value that determines which icon to display
on the dialog. Note that using `hou.severityType.Fatal` will exit
Houdini after the user closes the dialog.

default\_choice

The index of the button that is selected if the user presses enter.

close\_choice

The index of the button that is selected if the user presses Escape
or closes the dialog.

help

Additional help information to display below the main message.

title

The window’s title. If `None`, the title is “Houdini”.

details

A string containing extra messages that is not visible unless the
user clicks “Show Details”.

details\_label

A string containing the label for the expand/collapse button that controls
whether or not the detail text is visible. If `details_expanded` is set
to true this parameter has no effect.

details\_expanded

A boolean, if true then the text area where the detail messages appear
is always shown and cannot be collapsed. If false, the detail message
area is initially folded when the message box is popped up and the
user can expand to read the details.

suppress

Include a checkbox in the dialog to enable users to request the non-display of this dialog in future occurrences. The dialog cannot be suppressed by default.

```
def saveIfNeeded():
        '''Prompt the user if they want to save, and save the hip file if they choose Yes.'''
        if hou.ui.displayMessage("Save the current hip file?", buttons=("Yes", "No")) == 0:
            hou.hipFile.save()
```

Pop up a small window with a message and one or more buttons and wait for
the user to press a button.

`readInput(message, buttons=('OK',), severity=hou.severityType.Message, default_choice=0, close_choice=-1, help=None, title=None, initial_contents=None)` → (`int`, `str`)

Pop up a small window with a textbox and wait for the user to enter a line
of text. Return a tuple containing an integer and the text they entered.
The integer is the index of the pressed button. If `close_choice` is not
None and the user closed the dialog by clicking on its close button or by
pressing Escape, then the returned integer is set to `close_choice`.

message

The message to display above the text field.

buttons

A sequence of strings containing the names of the buttons. By default
the message window contains a single OK button.

severity

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") value that determines which icon to display
on the dialog. Note that using `hou.severityType.Fatal` will exit
Houdini after the user closes the dialog.

default\_choice

The index of the button that is selected if the user presses enter.

close\_choice

The index of the button that is selected if the user presses Escape
or clicks on the dialog’s close button. If there is more than one
button and `close_choice` is -1, then the user cannot close the
dialog with Escape or the dialog’s close button. If there is
only one button and `close_choice` is -1, then the user can close the
dialog with Escape or the dialog’s close button, and the button’s index
is returned.

help

Additional help information to display below the main message.

title

The window’s title. If `None`, the title is “Houdini”.

initial\_contents

The initial contents of the text field. If `None`, the text field is
initially empty.

See also [hou.ui.readMultiInput](ui.html#readMultiInput)

Pop up a small window with a textbox and wait for the user to enter a line
of text.

`readMultiInput(message, input_labels, password_input_indices=(), buttons=('OK',), severity=hou.severityType.Message, default_choice=0, close_choice=-1, help=None, title=None, initial_contents=("",))` → (`int`, `tuple` of `str`)

Pop up a small window with a textbox and wait for the user to enter a text
into several input fields.
Return a tuple containing an integer and the tuple of strings they entered,
one for each input field.
The integer is the index of the pressed button. If `close_choice` is not
-1 and the user closed the dialog by clicking on its close button or by
pressing Escape, then the returned integer is set to `close_choice`.

message

The message to display above the text field.

input\_labels

A sequence of labels to appear in front of each input field. The
length of the sequence determines the number of input fields that will
appear in the window.

password\_input\_indices

A sequence of indices of which input fields are password fields.
Fields whose index is not in this sequence will not be password fields.

buttons

A sequence of strings containing the names of the buttons. By default
the message window contains a single OK button.

severity

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") value that determines which icon to display
on the dialog. Note that using `hou.severityType.Fatal` will exit
Houdini after the user closes the dialog.

default\_choice

The index of the button that is selected if the user presses enter.

close\_choice

The index of the button that is selected if the user presses Escape
or clicks the dialog’s close button. If there is more than one
button and `close_choice` is -1, then the user cannot close the
dialog with Escape or the dialog’s close button. If there is
only one button and `close_choice` is -1, then the user can close the
dialog with Escape or the dialog’s close button, and the button’s index
is returned.

help

Additional help information to display below the main message.

title

The window’s title. If this is `None`, the title is `"Houdini"`.

initial\_contents

A sequence of strings specifying the initial value of each text box
specified by the `input_labels` argument. If this sequence is shorter
than `input_labels`, the rest of the fields are left blank.
The default is to start with all fields blank.

The `initial_contents` values must be strings. If you use another type (for example, integers), the function will raise a `TypeError`.
If you want to prompt the user for integers, convert the initial values into strings,
and convert the results back into integers.
For example:

```
start_int, end_int = hou.playbar.frameRange()
button_idx, values = hou.ui.readMultiInput(
    "Set the new frame range", ("Start Frame", "End Frame"),
    initial_contents=(str(start_int), str(end_int)),
    title="Frame Range",
    buttons=("OK", "Cancel"),
    default_choice=0, close_choice=1,
)
new_start_int = int(values[0])
new_end_int = int(values[1])
```

See also [hou.ui.readInput](ui.html#readInput)

Pop up a small window with a textbox and wait for the user to enter a text
into several input fields.

`selectFile(start_directory=None, title=None, collapse_sequences=False, file_type=hou.fileType.Any, file_types: Collection[hou.fileType] = (), pattern=None, default_value=None, multiple_select=False, image_chooser=None, chooser_mode=hou.fileChooserMode.ReadAndWrite, width=0, height=0)` → `str`

Pop up a window with a file chooser dialog and wait for the user to
choose a file name. Returns the path to the file that was selected.

To restrict the type of file the user can choose, pass a [hou.fileType](fileType.html "Enumeration of file types.") value to the `file_type` keyword argument. To allow multiple different types, you can pass a set of [hou.fileType](fileType.html "Enumeration of file types.") values to the `file_types` keyword argument instead.

If you want the user to select a directory instead of a file, use [hou.fileType.Directory](fileType.html#Directory) as the `file_type`. If you want to allow the user to choose *either* a file or a directory, pass a file type *and* `hom.fileType.Directory` to the `file_types` argument:

```
# Allow the user to choose a file or a directory
path = hou.ui.selectFile(
    title="Choose the file or directory to save the scene to",
    file_type=[hou.fileType.Usd, hou.fileType.Directory],
    chooser_mode=hou.fileChooserMode.Write,
)
```

`start_directory``

The directory the dialog should initially start in.
On Windows you must use **forward slashes** (`/`) in this path instead of backslashes (`\`). For example, `start_directory="D:/temp"`.

`title`

The window title for the dialog.

`collapse_sequences``

Whether sequences of files with common numeric patterns should be
collapsed into patterns containing $F.

`file_type`

A [hou.fileType](fileType.html "Enumeration of file types.") value to control what type of file the user can
select. The set of visible files is determined by this file type
**and** the pattern. To allow multiple types, use the `file_types` argument instead.

`file_types`

A collection of [hou.fileType](fileType.html "Enumeration of file types.") values to control what types of file
the user can select. This is especially useful if you want to allow the user to select a file or a directory. In that case, pass a file type and the `hou.fileType.Directory` value.

Note

If you pass *both* `file_type` *and* `file_types`, the function uses `file_type` and ignores the value of `file_types`.

`pattern`

Only files matching this pattern (and anything restricted by the file
type) will be listed. By default, everything matches the pattern.

Warning

When a default value of `None` is used, the pattern will be the
same as what the file dialog of the given ‹file\_type› last
used. Always use an explicit value for ‹pattern› if you want
it to be predictable.

`default_value`

The default contents of the file name field in the dialog.

`multiple_select`

Whether the user may select multiple files.

`image_chooser`

Whether the dialog shows image thumbnails (True/False). If `None`
`Show Images for Image Files in File Browsers` setting
(**Edit ▸ Preferences ▸ General User Interface**) will be used.

`chooser_mode`

A [hou.fileChooserMode](fileChooserMode.html "Enumeration of possible read/write modes for the file chooser.") enumeration value to say if the user is
being prompted for a file to read from, write to, or either.

`width`

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

`height`

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

Pop up a window with a file chooser dialog and wait for the user to
choose a file name.

`selectFromList(choices, default_choices=(), exclusive=False, message=None, title=None, column_header="Choices", num_visible_rows=10, clear_on_cancel=False, width=0, height=0, sort=False, condense_paths=False)` → `tuple` of `int`

Pop up a window with a set of choices in a list box and prompt the user to
choose zero or more of them. If selection is accepted then the list of
selected row indices are returned. If selection is canceled then the
initial selection (default choices) is returned.

choices

A sequence of strings containing the possible choices.

default\_choices

A sequence of integers containing the indices of the choices that
are initially selected.

exclusive

Whether or not the user must choose exactly one of the possible choices.

message

The message to display above the list box.

title

The window’s title. If `None`, the title is “Houdini”.

column\_header

The column header for the list of choices. Users can click this header
label to sort the list. If `None`, then the header is removed. Note that
the tuple of integers represents the original order of items,
regardless of the displayed sort order.

num\_visible\_rows

The number of rows of entries that are visible at a time. If there
are more possible choices than visible rows, Houdini will use a
scrollbar.

clear\_on\_cancel

If set to True then an empty tuple is returned when selection is canceled.
Otherwise the initial selection (default\_choices) is returned when
selection is canceled.

width

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

height

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

sort

Whether or not the chooser should sort the list immediately. If this
flag is set to True the contents of the chooser will be sorted
in ascending order, otherwise the order of the strings in `choices`
will be used as-is.

condense\_paths

Whether or not the chooser should convert absolute paths into paths
containing variables like $HIP. when this flag is enabled, the chooser
will also show a toggle to enable/disable it.

Pop up a window with a set of choices in a list box and prompt the user to
choose zero or more of them.

`selectFromTree(choices, picked=(), exclusive=False, message=None, title=None, clear_on_cancel=False, width=0, height=0)` → `tuple` of `str`

Pop up a window with a set of choices in a tree chooser and prompt the user
to choose zero or more of them. The choices are arranged into a tree using
a forward slash as a path separator. If selection is accepted then the
list of selected paths are returned. If selection is canceled then
the initial selection (picked) is returned.

choices

A sequence of strings containing the possible choices.

picked

A sequence of strings containing the items that should be
initially selected.

exclusive

Whether or not the user must choose exactly one of the possible choices.

message

The message to display above the list box.

title

The window’s title. If `None`, the title is “Make Selection”.

clear\_on\_cancel

If set to True then an empty tuple is returned when selection is canceled.
Otherwise the initial selection (picked) is returned when
selection is canceled.

width

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

height

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

Pop up a window with a set of choices in a tree chooser and prompt the user
to choose zero or more of them.

`selectNode(relative_to_node=None, initial_node=None, node_type_filter=None, title=None, width=0, height=0, multiple_select=False, custom_node_filter_callback=None)` → `str`, `list of str`, or `None`

Pop up a window with a node tree view and prompt the user to choose a node.

If the user selects a node, returns a string containing the path to the
node. If the user presses clear, returns `None`. If the user
presses cancel, returns `None`. If the user sets multiple\_select to `True`,
returns a list of strings containing the selected paths, or `None` if clear or
cancel were pressed.

relative\_to\_node

A [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") for relative paths, or `None` if relative paths are
not supported. Passing in a node enables the Use Relative Paths
checkbox.

If this parameter is supplied and the user checks the Use Relative
Paths checkbox, this function returns a relative path to the node.

initial\_node

The [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") that is initially selected.

node\_type\_filter

An optional [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enumerated value that determines
which types of nodes appear in the tree view.

title

The chooser dialog’s window title. If set to `None` then the window
title defaults to “Choose Operator”.

width

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

height

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

multiple\_select

Whether or not multiple nodes can be selected in the chooser. If set to
`True` then the return type will be a list of paths. If set to `False`
the return type will be a string containing the name of the path.

custom\_node\_filter\_callback

A Python callback function that is invoked for each node in the chooser
dialog. The callback accepts a single [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") argument and
returns a boolean of whether or not the node should be shown in the
chooser dialog.

The following function takes a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple."), prompts the user to choose
a node, and sets the value of the parameter as long as the user does not
click cancel.

```
def setParmOnNode(parm, node_type_filter=None):
    path = hou.ui.selectNode(relative_to_node=parm.node(), node_type_filter=node_type_filter)
    if path is not None:
        parm.set(path)
```

You might call this function as follows:

```
>>> setParmOnNode(hou.parm("/obj/geo1/channel1/choppath"), hou.nodeTypeFilter.Chop)
```

Here is an example of specifying a custom node filter:

```
# Define the callback for filtering nodes.
def nameStartsWithFoo(node):
    return node.name().startswith("foo_")
# Prompt the user to select node data.
node_path = hou.ui.selectNode(custom_node_filter_callback=hasNumberInName)
# Output the selected data.
print(node_path)
```

Pop up a window with a node tree view and prompt the user to choose a node.

`selectMultipleNodes(relative_to_node=None, initial_node=None, node_type_filter=None, title=None, width=0, height=0, custom_node_filter_callback=None)` → `tuple` of `str` or `None`

This method is deprecated in favor of [hou.ui.selectNode](ui.html#selectNode).
Same behavior as selectNode however if the user holds 'Ctrl' they
can select multiple nodes which are returned as a list of paths.

This method is deprecated in favor of hou.ui.selectNode.

`selectAttrib(initial_selection=(), multiple_select=False, expand_components=True, width=0, height=0)` → `tuple` of `([Hom:hou.Attrib], int)`

Pop up a chooser dialog that prompts the user to select a geometry
attribute in the scene. Return a tuple of the selected attributes
represented as pairs of [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") and integer values. Return
an empty tuple if the selection operation was canceled.

`initial_selection`

Optionally set this argument to a tuple of attributes to be
pre-selected when the chooser dialog opens. The tuple must contain
pairs of [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") and integer pairs. This matches the
structure of the tuple that is returned by the function. If
`expand_components` is set to True then the integer values in the tuple
must be set to -1.

`multiple_select`

If set to True then the user can select multiple attributes from the
chooser dialog.

`expand_components`

If set to True then the chooser dialog displays the components of the
attributes (i.e. `P[0]`, `P[1]`, `P[2]`) and the user is prompted to
select an attribute component. In this case the integer values in the
returned tuple are set to selected component indices.

If set to False then the user is prompted to select attributes and the
integer values in the returned tuple are set to -1.

`width`

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

`height`

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

Example:

```
# Pre-select the 2nd component of the 'myAttr' point attribute on the
# /obj/geo1/OUT Sop node.
attrib = hou.node("/obj/geo1/OUT").geometry().findPointAttrib("myAttr")
attrib_component_index = 1
preselected_attribs=((attrib, attrib_component_index), )

# Prompt the user to select an attribute.
selected_attribs = hou.ui.selectAttrib(
    initial_selection=preselected_attribs)

# Output the selected attribute.
print selected_attribs
```

Example with `expand_components` set to False:

```
# Pre-select the 'myAttr' point attribute on the
# /obj/geo1/OUT Sop node.
attrib = hou.node("/obj/geo1/OUT").geometry().findPointAttrib("myAttr")
attrib_component_index = -1
preselected_attribs=((attrib, attrib_component_index), )

# Prompt the user to select an attribute.
selected_attribs = hou.ui.selectAttrib(
    initial_selection=preselected_attribs,
    expand_components=False)

# Output the selected attribute.
print selected_attribs
```

Pop up a chooser dialog that prompts the user to select a geometry
attribute in the scene.

`selectNodeData(title=None, message=None, width=0, height=0, initial_selection=0, node_type_filter=None, multiple_select=False, include_data_type_headers=True, include_parms=True, include_object_transforms=True, include_geometry_bounding_boxes=True, include_geometry_attributes=True, expand_components=True, custom_data_callback=None, custom_node_filter_callback=None, help_url=None)` → `dict`

Pop up a chooser dialog that prompts the user to select data from a node.
The data can be a parameter, a component from an object node’s transform,
a geometry node’s bounding box property, a geometry attribute, or even
custom data defined by the `custom_data_callback` argument. Return a
dictionary of selected data organized by the following keys :

- Parameters

  Contains a tuple of selected parameters. The elements in the tuple
  are [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
  and exists inside a parameter tuple.") objects. If `expand_components` is False then
  the elements are [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
  name within its node.") objects.
- Transforms

  Contains a tuple of selected object node transforms or
  transform components. The elements in the tuple are 3-tuples of the
  form `(node, transform_type, transform_component)` where `node` is the
  [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object that the selected transform is pulled from,
  `transform_type` is the type of transform (either Local or World), and
  `transform_component` is the specific component selected from the
  transform (i.e. `Rotate[X]`). If the whole transform is selected
  instead of a component then `transform_component` is `None`.
- Bounding Boxes

  Contains a tuple of selected geometry node bounding box properties.
  The elements in the tuple are 2-tuples of the form
  `(node, bbox_property)` where `node` is the [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object
  that the selected bounding box property is pulled from, and
  `bbox_property` is the specific bounding box property (i.e. `Size[X]`).
- Attributes

  Contains a tuple of selected geometry attributes or attribute
  components. The elements in the tuple are 2-tuples of the form
  `(attrib, attrib_index)` where `attrib` is the selected
  [hou.Attrib](Attrib.html "This class stores information about a Geometry attribute.") object and `attrib_index` is the index of the selected
  attribute component. If `expand_components` is False then
  `attrib_index` is always -1.
- Custom

  Contains a tuple of selected custom data as specified by the
  `custom_data_callback` argument. The elements in the tuple are
  2-tuples of the form `(node, custom_data)` where `node` is the selected
  [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") object that the custom data is attached to and
  `custom_data` is the actual data.

Note

If no data is selected for a specific key then the key does not exist
in the dictionary. For example, if no parameters are selected then
the Parameters key does not exist.

`title`

The chooser dialog’s window title. If set to `None` then the window
title defaults to “Choose Node Data”.

`message`

Optional messaging to appear in the chooser dialog below the node data
tree.

`width`

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

`height`

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

`initial_selection`

Optionally set this argument to a dictionary of node data to be
pre-selected when the chooser dialog opens. The dictionary must
contain at least one of the Parameters, Transforms, Attributes,
Custom keys. The values of the keys must be tuples of elements that
match the elements of the returned dictionary. For example, the
Parameters tuple must contain [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.")
objects. The Transforms tuple must contain `(node, transform_type,
transform_component)` tuples. The Attributes tuple must contain
`(attrib, attrib_index)` tuples. The Custom tuple must contain
`(node, custom_data)` tuples.

`node_type_filter`

An optional [hou.nodeTypeFilter](nodeTypeFilter.html "Enumeration of available node type filters.") enumerated value that determines
which types of nodes appear in the tree view.

`multiple_select`

If set to True then the user can select multiple node data from the
chooser dialog.

`include_data_type_headers`

If set to True then headers appear in the node data tree for each of the
data types (i.e. Parameters, Transforms, Attributes) except for the
Custom data type.

`include_parms`

Include parameters in the node data tree.

`include_object_transforms`

Include object transforms in the node data tree.

`include_geometry_bounding_boxes`

Include geometry bounding boxes in the node data tree.

`include_geometry_attributes`

Include geometry attributes in the node data tree.

`expand_components`

If set to True then the chooser dialog displays the sub-components of
parameters (i.e. `tx` instead of `t`), transforms (i.e. `Rotate[X]`
instead of `Rotate`) and attributes (i.e. `P[0]` instead of `P`). The
user is prompted to select sub-components instead of the complete data.

`custom_data_callback`

A Python callback function that is invoked for each node in the chooser
dialog. The callback accepts a single [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") argument and
returns a string tuple of custom data to appear in the node.

You can specify subpaths for the custom data to organize them into
a tree hierarchy. For example, if the callback returns
`("Fruits/Apples", "Fruits/Bananas", "Fruits/Oranges")` then a Fruits
row will appear in the node with Apples, Bananas and Oranges inside of
Fruits.

Note that the non-leaf parts of a custom data path are not selectable.
If you want those parts to be selectable then return them as separate
entries in the tuple. For example, if you want Fruits to also be
selectable then the callback should return `("Fruits", "Fruits/Apples",
"Fruits/Bananas", "Fruits/Oranges")`.

`custom_node_filter_callback`

A Python callback function that is invoked for each node in the chooser
dialog. The callback accepts a single [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") argument and
returns a boolean of whether or not the node should be shown in the
chooser dialog.

`help_url`

Optional argument for associating a help page with the node data
chooser. If this argument is specified then a '?' help button appears
in the chooser dialog.

Basic Example:

```
# Prompt to select node data.  Show all types of data.
selected_data = hou.ui.selectNodeData()

# Print out selected parameters (if any).
if "Parameters" in selected_data:
    for parm in selected_data["Parameters"]:
        print "Selected Parm: ", parm

# Print out selected object transforms (if any).
if "Transforms" in selected_data:
    for xform_info in selected_data["Transforms"]:
        print "Selected Node: ", xform_info[0]
        print "Selected Transform Type: ", xform_info[1]
        print "Selected Transform Component: ", xform_info[2]

# Print out selected geometry bounding boxes (if any).
if "Bounding Boxes" in selected_data:
    for bbox_info in selected_data["Bounding Boxes"]:
        print "Selected Node: ", bbox_info[0]
        print "Selected Bounding Box Property: ", bbox_info[1]

# Print out selected geometry attributes (if any).
if "Attributes" in selected_data:
    for attr_info in selected_data["Attributes"]:
        print "Selected Attribute: ", attr_info[0]
        print "Selected Attribute Index: ", attr_info[1]
```

Here is an example of setting an initial selection:

```
# Pre-select the 'tx', 'ty' and 'tz' parameters on /obj/geo1.
preselected_parms = (
    hou.parm("/obj/geo1/tx"), hou.parm("/obj/geo1/ty"), 
    hou.parm("/obj/geo1/tz"))

# Pre-select the scale z world transform component on /obj/geo1.
preselected_xforms = (
    (hou.node("/obj/geo1"), "World", "Scale[Z]"),
)

# Pre-select the centroid y bounding box property on /obj/geo1/OUT.
preselected_bboxes = (
    (hou.node("/obj/geo1/OUT"), "Centroid[Y]"),
)

# Pre-select the 2nd component of the 'myAttr' point attribute on the
# /obj/geo1/OUT Sop node.
attrib = hou.node("/obj/geo1/OUT").geometry().findPointAttrib("myAttr")
attrib_component_index = 1
preselected_attribs=((attrib, attrib_component_index), )

# Build up the initial selection dictionary.
initial_selection = {
    "Parameters" : preselected_parms,
    "Transforms" : preselected_xforms,
    "Bounding Boxes" : preselected_bboxes,
    "Attributes" : preselected_attribs,
}

# Prompt the user to select node data.
selected_data = hou.ui.selectNodeData(
    initial_selection=initial_selection,
    multiple_select=True)

# Output the selected data.
print selected_data
```

Here is an example of specifying custom data:

```
# Define the callback for returning custom data.
def getCustomData(node):
    # Add custom data only on Object nodes.
    if node.type().category().name() == "Object":
        return ["Fruits/Apples", "Fruits/Bananas", "Fruits/Oranges"]

    # Don't add custom data on all other nodes.
    return []

# Prompt the user to select node data.
selected_data = hou.ui.selectNodeData(custom_data_callback=getCustomData)

# Output the selected data.
print selected_data
```

Here is an example of specifying a custom node filter:

```
# Define the callback for filtering nodes.
def hasNumberInName(node):
    # Only show nodes with numbers in the name.
    for letter in node.name():
        if letter in "1234567890":
            return True

    # Don't show nodes without a number in the name.
    return False

# Prompt the user to select node data.
selected_data = hou.ui.selectNodeData(custom_node_filter_callback=hasNumberInName)

# Output the selected data.
print selected_data
```

Pop up a chooser dialog that prompts the user to select data from a node.

`selectParmTag(width=0, height=0)` → `tuple` of `str`

Pop up a window with a tree view of recognized parameter tags and prompt
the user to choose a tag. Parameter tags are metadata that can be attached
to a parameter template with [hou.ParmTemplate.setTags](ParmTemplate.html#setTags) and queried
with [hou.ParmTemplate.tags](ParmTemplate.html#tags).

Tags listed in the window are recognized by Houdini. For example, choosing
the GL Diffuse tag and assigning it to a parameter template causes the
viewport to recognize the parameter as the diffuse color.

This method returns a 2-tuple where the first element is the selected tag
name and the second element is the selected tag value. If no tag is
selected or if the selection operation is canceled, then a 2-tuple of
empty strings is returned.

width

The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

height

The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

Pop up a window with a tree view of recognized parameter tags and prompt
the user to choose a tag.

`selectParm(category=None, bound_parms_only=False, relative_to_node=None, message=None, title=None, initial_parms=(), multiple_select=True, width=0, height=0)` → `tuple` of `str`

Pop up a window with a parameter tree view and prompts the user to select
parameters, populated initially with `initial_parms`.
If selection is accepted then a list of selected parameter paths are
returned. If selection is canceled then the initial selection (initial
parameters) is returned.

category:
A [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") if filtering by node type, otherwise `None`
if all parameters should be shown

bound\_parms\_only:
True if the dialog should only display parameters that are bound to a default
handle. False is all parameters should be shown.

relative\_to\_node:
A [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") that you want the selected parameters paths to be relative to.

message:
The message to display in the dialog.

title:
The title of the dialog.

multiple\_select:
Whether the user may select multiple parameters.

width:
The chooser dialog’s width. If 0, then the chooser dialog uses a
default width.

height:
The chooser dialog’s height. If 0, then the chooser dialog uses a
default height.

Pop up a window with a parameter tree view and prompts the user to select
parameters, populated initially with initial\_parms.

`selectParmTuple(category=None, bound_parms_only=False, relative_to_node=None, message=None, title=None, initial_parm_tuples=(), multiple_select=True, width=0, height=0)` → `tuple` of `str`

Pop up a window with a parameter tree view and prompts the user to select
parameter tuples, populated initially with `initial_parm_tuples`.

See [hou.ui.selectParm](ui.html#selectParm) for documentation on the arguments.

Pop up a window with a parameter tree view and prompts the user to select
parameter tuples, populated initially with initial\_parm\_tuples.

`selectColor(initial_color=None)` → [hou.Color](Color.html "Represents a color value.") or `None`

Pop up a window with a color chooser, and waits for the user to choose a
color and hit the OK or Cancel button. If the user hits the OK button,
this method returns the color chosen in the dialog. If the user hits
Cancel, this method returns `None`.

The `initial_color` parameter specifies a [hou.Color](Color.html "Represents a color value.") that will appear
in the dialog when it first opens. If not set, the initial color will be
white.

Pop up a window with a color chooser, and waits for the user to choose a
color and hit the OK or Cancel button.

`openBookmarkEditor(bookmark)`

Open the Houdini Bookmark Edit Dialog and return immediately.

The `bookmark` parameter should be a hou.Bookmark object, returned by
`hou.anim.bookmarks()` or `hou.anim.bookmark()`.

Open the Houdini Bookmark Edit Dialog and return immediately.

`openColorEditor( color_change_callback, include_alpha=False, initial_color=None, initial_alpha=1.0)`

Open the Houdini color editor and return immediately.

When a change is made in the editor then the `color_change_callback`
function is invoked and passed the editor’s current color and alpha value.

If `include_alpha` is True then the color editor shows controls for editing
the color’s alpha value.

The `initial_color` parameter specifies a [hou.Color](Color.html "Represents a color value.") that will appear
in the editor when it first opens. If not set, the initial color will be
white.

The `initial_alpha` parameter specifies an alpha value to use when
the editor first opens. If not set, the initial alpha will be 1.0.
Note that the `initial_alpha` parameter only applies if `include_alpha`
is set to True.

The `color_change_callback` argument must be a function that accepts
two parameters – a [hou.Color](Color.html "Represents a color value.") object and an alpha value.

Here is an example:

```
def handleColorChange(color, alpha):
    print "Current color in editor:", color, ", alpha=", alpha

hou.ui.openColorEditor(handleColorChange)
```

Open the Houdini color editor and return immediately.

`openValueLadder(initial_value, value_changed_callback, type=hou.valueLadderType.Generic, data_type=hou.valueLadderDataType.Float)`

Displays a “value ladder” control, the UI that typically appears when you
press ![](../../icons/KEYS/MMB.svg "MMB") on a field in Houdini. This lets you display ladder controls
on your own custom UI, such as Qt edit fields.

The typical workflow is:

1. You should listen for ![](../../icons/KEYS/MMB.svg "MMB") press and release events on your field.
2. When the user presses ![](../../icons/KEYS/MMB.svg "MMB") on the field, call this function to show
   the ladder. The function returns immediately but the ladder stays visible.
3. As the user moves the mouse with ![](../../icons/KEYS/MMB.svg "MMB") pressed down, you must call
   [hou.ui.updateValueLadder](ui.html#updateValueLadder) with the mouse pointer coordinates.
4. The ladder calls the `value_changed_callback` function you supplied as
   the user changes the value.
5. When the user releases ![](../../icons/KEYS/MMB.svg "MMB"), call [hou.ui.closeValueLadder](ui.html#closeValueLadder).

Only one value ladder window can be open at a time. This function raises
[hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if another ladder window is currently open.

`initial_value`

The initial numeric value the ladder is set to when it opens.

`value_changed_callback`

A function that takes a single argument. As the user edits the number
with the ladder, the ladder calls this function with each new
value.

`type`

One of the values in [hou.valueLadderType](valueLadderType.html "Enumeration of the different value ladder types."). The available types
are “Generic” and “Angle”. This affects the increments on the ladder.

`data_type`

One of the values in [hou.valueLadderDataType](valueLadderDataType.html "Enumeration of the different data types that may be manipulated by a value ladder."). Integer and Float
ladders have different increments.

This examples demonstrates how to add value ladder window support to an input
field class that derives from Qt’s QLineEdit class:

```
from PySide2 import QtWidgets
from PySide2.QtCore import Qt
import hou

class LineEditWithValueLadder(QtWidgets.QLineEdit):
    def __init__(self, parent=None):
        super(LineEditWithValueLadder, self).__init__(parent)
        self._pressed = False

    def mousePressEvent(self, event):
        # Show the value ladder window if MMB was pressed.
        if event.button() == Qt.MiddleButton:
            try:
                hou.ui.openValueLadder(
                    float(self.text()),
                    self._ladderchange,
                    data_type=hou.valueLadderDataType.Float
                )
            except hou.OperationFailed:
                # A ladder is already open somewhere
                return
            else:
                self._pressed = True

    def mouseMoveEvent(self, event):
        if self._pressed:
            hou.ui.updateValueLadder(
                event.globalX(),
                event.globalY(),
                bool(event.modifiers() & Qt.AltModifier),
                bool(event.modifiers() & Qt.ShiftModifier)
            )

    def mouseReleaseEvent(self, event):
        if event.button() == Qt.MiddleButton and self._pressed:
            hou.ui.closeValueLadder()
            self._pressed = False

    def _ladderchange(self, new_value):
        self.setText(str(new_value))
```

Displays a value ladder control, the UI that typically appears when you
press on a field in Houdini.

`updateValueLadder(cursor_x, cursor_y, alt_key, shift_key)`

Updates the value in the currently opened ladder value window based on the
given cursor position and boolean arguments.

This function only works if [hou.ui.openValueLadder](ui.html#openValueLadder) was previously
called. Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no value ladder window is
currently open.

`cursor_x`

The horizontal coordinate of the current mouse cursor position.

`cursor_y`

The vertical coordinate of the current mouse cursor position.

`alt_key`

Whether the `Alt` modifier key is currently held.
This scales the ladder value.

`shift_key`

Whether the `⇧ Shift` modifier key is currently held.
This changes the ladder’s active level.

See [hou.ui.openValueLadder](ui.html#openValueLadder) for more information.

Updates the value in the currently opened ladder value window based on the
given cursor position and boolean arguments.

`closeValueLadder()`

Closes the current value ladder window that was open by a previous call
to [hou.ui.openValueLadder](ui.html#openValueLadder).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no value ladder window is open.

See [hou.ui.openValueLadder](ui.html#openValueLadder) for more information.

Closes the current value ladder window that was open by a previous call
to hou.ui.openValueLadder.

`openParameterExpressionEditor(parm)`

Open the expression editor to edit the expression of the given parameter.

`parm`

[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") The parm whose expression to edit.

Open the expression editor to edit the expression of the given parameter.

`openPreferences(page)`

Open the preferences dialog and show the given page.

`page`

A string that specifies the preference page to open. When
there are tabs under the page, `page:tab` notation is used.

The following values are supported:

| `page` | Page/Tab |
| --- | --- |
| `ui` | General User Interface |
| `network` | Network Editor |
| `viewport` | 3D Viewports |
| `shelves` | Shelf Tools and Tab Menu |
| `takes` | Takes |
| `anim` | Animation |
| `lighting` | Lighting |
| `rendering` | Rendering |
| `handles` | Handles |
| `hud` | HUD Info |
| `hud_handles` | HUD Handles |
| `states` | Interactive Tools |
| `objsops` | Objects and Geometry |
| `objsops:preferences` | Objects and Geometry > Preferences |
| `objsops:sop_cache` | Objects and Geometry > SOP Cache |
| `objsops:obj_cache` | Objects and Geometry > OBJ Cache |
| `chops` | Motion and Audio |
| `composites` | Compositing |
| `composites:cache` | Compositing > Cache |
| `composites:cooking` | Compositing > Cooking |
| `composites:interactive` | Compositing > Interactive |
| `composites:selectors` | Compositing > Selectors |
| `composites:names` | Compositing > Names |
| `composites:colors` | Compositing > Colors |
| `composites:cineon` | Compositing > Cineon |
| `scripting` | Scripting |
| `resmgr` | Desktops and Toolbars |
| `persistence` | Save and Load Options |
| `hipoptions` | Hip File Options |
| `warnings` | Warning Dialogs |
| `notifications` | Notifications |
| `perfmon` | Performance Options |
| `exttools` | External Tools |
| `misc` | Miscellaneous |

Open the preferences dialog and show the given page.

## Help 

`displayNodeHelp(node_type)`

Display the help for the specified node type. If no help browser is open,
this function will create a new one.

If you want to display the help for a node instance, it is easy to access
the [hou.NodeType](NodeType.html "Information common to all instances of a type of node, such as the parameters.") from the node, as illustrated in this example:

```
def displayHelpForNode(node):
'''Given a hou.OpNode, display its help.'''
hou.ui.displayNodeHelp(node.type())
```

Display the help for the specified node type.

## Windows 

`openTypePropertiesDialog(node_or_node_type, promote_spare_parms=False, immediately_save=False)`

Given a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") or [hou.OpNodeType](OpNodeType.html "Information common to all instances of a type of OP node.") instance, open the type
properties dialog.

`promote_spare_parms`

If this parameter is True and you passed in a node instance,
automatically promote any spare parameters on the node into
parameters on the node type.

`immediately_save`

When true, immediately save the current state of the node type,
as if you clicked “Apply” in the type properties dialog.

Given a hou.OpNode or hou.OpNodeType instance, open the type
properties dialog.

`openParameterInterfaceDialog(node, open_tab = None, open_tab_tree_path = '')`

Given a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini."), open the parameter interface editor dialog. This
dialog is can be used to add or remove spare parameters, or rearrange the
parameter layout for a node.

`open_tab`

A [hou.parameterInterfaceTabType](parameterInterfaceTabType.html "Enum values for selecting a specific parameter source tab in the parameter
interface dialog.") enum value that causes the
dialog to appear with a particular parameter source tab displayed.

`open_tab_tree_path`

If an `open_tab` is specified, this parameter can further control
the state of the dialog when it opens. This string can specify a
full path to a branch in the tree of the open tab which will be
expanded and set as current.

Given a hou.OpNode, open the parameter interface editor dialog.

`openRenderDialog(rop_node)`

Given a [hou.RopNode](RopNode.html "Represents a render output node.") instance, open the render control dialog for
the node. This dialog can be used to override certain render parameters,
and launch a render.

Given a hou.RopNode instance, open the render control dialog for
the node.

`openRenameSelectedDialog(node)`

Given a [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.") which contains other nodes, open a dialog for
renaming all selected children of the node. The dialog uses pattern
matching to rename all the selected nodes in one operation.

Given a hou.OpNode which contains other nodes, open a dialog for
renaming all selected children of the node.

`displayFileDependencyDialog(rop_node=None, uploaded_files=(), forced_unselected_patterns=(), project_dir_variable='HIP', is_standalone=true)` → (`bool`, tuple of Parm and string tuples)

Open a dialog displaying the file dependencies in the current .hip file.

Return a 2-tuple where the first element in the tuple is True if the dialog
was closed with the OK button and False otherwise, and the second element
is a tuple of the selected file patterns. Each selected file pattern is
represented as a <[hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple."), string> pair which stores the source
parameter that contains the file pattern and the file pattern itself.

Note

If the source parameter is not None then it is recommended that file
pattern expansion be performed by evaluating the parameter’s value
instead of calling [hou.expandString()](expandString.html "Expands global variables and expressions in a string at the current frame."). Evaluating the source
parameter is far more accurate since it accounts for channel references
and context-specific variables like $OS.

Open a dialog displaying the file dependencies in the current .hip file.

`parameterPaneTabs(node,include_node_editors=True)` → `tuple` of [hou.ParameterEditor](ParameterEditor.html "Represents a Parameter Editor panetab.") or [hou.NetworkEditor](NetworkEditor.html "Represents a Network Editor panetab.")

Return parameter editors displaying a given node. You can also choose to include node editors
with a displayed embedded parameter editor.

Return parameter editors displaying a given node.

`scrollToParmsInEditors(parms,pos=hou.scrollPosition.Center)` → `bool`

Given a list or a single instance of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") or [hou.ParmTuple](ParmTuple.html "A tuple of one or more node parameters.  Each parameter tuple has a unique
name within its node.") adjust the
matching parameter editor scroll bars to make the parameters visible in the parameter editor scroll region. Returns True if valid parameter editors were found.

Given a list or a single instance of hou.Parm or hou.ParmTuple adjust the
matching parameter editor scroll bars to make the parameters visible in the parameter editor scroll region.

`setMultiParmTabInEditors(parm,tab_index)` → `bool`

Given a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") representing a multi parameter parent, set the
multi parameter tab index in the parameter editor dialogs. The tab index
doesn’t map to a node parameter.
Returns True if the parameter was found in opened parameter editors.

Given a hou.Parm representing a multi parameter parent, set the
multi parameter tab index in the parameter editor dialogs.

`switchTabsToParmInEditors(parm)` → `bool`

Given a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") switch all the parent tabs folder to show the
parameter in the opened parameter editors.
Returns True if the parameter was found in opened parameter editors.

Given a hou.Parm switch all the parent tabs folder to show the
parameter in the opened parameter editors.

`setParmFilterInEditors(node, parm_names)` → `bool`

Given a node and a list of comma separated parameter names apply a search filter on the corresponding parameter editors. The string can also include wildcards. Returns True if valid parameter editors were found.

Given a node and a list of comma separated parameter names apply a search filter on the corresponding parameter editors.

`showFloatingParameterEditor(node,reuse)` → [hou.ParameterEditor](ParameterEditor.html "Represents a Parameter Editor panetab.")

Show a floating [hou.ParameterEditor](ParameterEditor.html "Represents a Parameter Editor panetab.") for a given [hou.OpNode](OpNode.html "The base class for all nodes in Houdini (objects, SOPs, COPs, etc.)  An instance of this class corresponds to exactly one instance of a node in Houdini.").

Show a floating hou.ParameterEditor for a given hou.OpNode.

`openCaptureWeightSpreadsheet(node, pattern=None)`

Given an instance of a [hou.SopNode](SopNode.html "Represents a surface node.") that is a `captureoverride` type,
open the edit capture weight spreadsheet for the node. If a string is passed
for pattern, then only the points specified by the pattern will be shown,
otherwise all the points for the node will be displayed in the spreadsheet.

Given an instance of a hou.SopNode that is a captureoverride type,
open the edit capture weight spreadsheet for the node.

`openFileEditor(title, file_path, action_callback=None, params=None)`

Open a window for editing and saving a text file.

The editor buttons:

- `Apply`: Save the file only if the source has changed.
- `Accept`: Save the file if the source has changed and close the window.
- `Cancel`: Close the window without saving the file and prompting the user.

Note

When applying unsaved changes, the editor prompts the user if
the file being edited is not in sync with the file on disk. At
this point the user is asked to load the new file (overriding
its current changes) or save its current changes (overriding the
file on disk) or cancel the operation.

An optional callback and a dictionary of user-defined parameters can
be specified to customize the `Apply` and `Accept` operations.

`title`

Name of the window title.

`file_path`

A string set with a full path to the file to edit. Exception is raised if the string is empty.

The file extension determines the language settings used by the editor. The following file types are supported:

| Extension | Language |
| --- | --- |
| .py | Python |
| .cmd | hscript |
| .txt/no extension | Text document |

`action_callback`

An optional callback triggered by the editor when either the `Apply` or `Accept` button is clicked. The callback can be used
to perform a custom operation. The editor saves the file being edited, if required, before calling the callback.

The callback name is user-defined and takes a dictionary argument as input:

```
def myApplyAction( **kwargs )
```

`params`

A dictionary mapping user-defined entries to values of type `int`, `double`, `bool` and `string`. The dictionary is passed as argument to the callback specified with `action_callback`.

Example:

```
def myAction(**kwargs):
    hou.ui.printResourceMessage(kwargs['msg'] + ' saved.', kwargs['msg_type'])

file_path = '/var/tmp/main.py'
hou.ui.openFileEditor( 'My Editor Title', file_path, action_callback=myAction, 
    params={ 'msg' : file_path, 'msg_type' : hou.severityType.Message })
```

Open a window for editing and saving a text file.

`showInFileBrowser(file_path)`

Launch the system’s file browser, navigating to the parent directory of the specified file and selecting it.

`file_path`

A string representing the full path to the file (or directory) to select.

Tip

If you do not want any file selected, simply ensure the filepath ends with a `/`.

Examples:

```
# Launch the browser in /home/me/myDocs and select doc1.txt
hou.ui.showInFileBrowser('/home/me/myDocs/doc1.txt')

# Launch the browser in /home/me/myDocs and select nothing
hou.ui.showInFileBrowser('/home/me/myDocs/')

# Launch the browser in /home/me and select myDocs
hou.ui.showInFileBrowser('/home/me/myDocs')
```

Launch the system’s file browser, navigating to the parent directory of the specified file and selecting it.

`openViewerStateCodeGenDialog(category, action_callback, operator_name=None)`

Open a modal dialog window for generating a template implementation and registration code for a
python viewer state. The input name of the viewer state is mandatory for generating the code.
Other fields such as the state label and icon name are optional.

The dialog `Sample` options can be selected to generate the viewer state code with predefined
handlers and bindings. The `Handler` options can also be selected to generate the viewer state
code with empty handlers.

The dialog buttons:

- `Accept`: Generate the code template with the input fields and selected options.
- `Cancel`: Close the dialog and abort the code template generation.

This dialog is used by the `Viewer State Browser` panel and the `Digital Asset Viewer State editor`.

`category`

A [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") object to specify the type of viewer state to register.

`action_callback`

A mandatory callback required for handling the result when the `Accept` button is clicked.

The callback name is user-defined and takes a dictionary argument as input:

```
def myAcceptAction( **kwargs )
```

The `kwargs` dictionary contains the results of the code generation:

- `valid`: Returns `True` if the operation succeeded, `False` otherwise.
- `state_type`: The name of the new state.
- `state_type_expr`: Expression representing the name of the new state: either a python

  function call to get the HDA node’s default state or a string literal.
- `state_label`: The state label.
- `state_description`: The state description which is only displayed in the code header.
- `state_category`: The name of the state category type.
- `state_code`: The generated python code.
- `state_icon_name`: The name of the icon selected. The name can be either a single icon name, a

  file path or an `opdef` path to refer to an icon embedded in a `Digital Asset`.
- `state_icon_filename`: The icon file path if any.
- `state_icon_section_name`: The section name of the icon used by the `Digital Asset viewer state editor`.

`operator_name`

The name of the operator if the viewer state to generate is embedded in a `Digital Asset`.
This argument is optional and mostly used by the `Digital Asset` viewer state editor.

Open a modal dialog window for generating a template implementation and registration code for a
python viewer state.

## Status line 

`setStatusMessage(message, severity=hou.severityType.Message)`

Display a message in Houdini’s status bar.

`severity`

A [hou.severityType](severityType.html "Enumeration of dialog message severities.") enum value that determines the background
color of the message.

To clear the status bar, call `hou.ui.setStatusMessage("")`.

Display a message in Houdini’s status bar.

`statusMessage()` → (`string`, [hou.severityType](severityType.html "Enumeration of dialog message severities."))

Return the current message and severity from the status bar. This may not
match the value most recently passed to `setStatusMessage` because Houdini
itself often changes the message in the status bar.

Return the current message and severity from the status bar.

## Callbacks 

`addEventLoopCallback(callback)`

Register a Python callback to be called whenever Houdini’s event loop is
idle. This callback is called approximately every 50ms, unless Houdini
is busy processing events.

callback

Any callable Python object that expects no parameters. It could be
a Python function, a bound method, or any object implementing
`__call__`.

```
def checkForAndProcessEvents():
    # Here is where you would check for and process any events.
    pass

hou.ui.addEventLoopCallback(checkForAndProcessEvents)
```

You might use this function to integrate another user interface toolkit
into Houdini’s event loop. See the [PyQt](../cookbook/pyqt/part1.html) and
[wxPython](../cookbook/wxPython.html) cookbook examples for example usages.

Register a Python callback to be called whenever Houdini’s event loop is
idle.

`postEventCallback(callback)`

Register a Python callback to be called next in Houdini’s event
loop. This will be called only once.

callback

Any callable Python object that expects no parameters. It could be
a Python function, a bound method, or any object implementing
`__call__`.

Register a Python callback to be called next in Houdini’s event
loop.

`removePostedEventCallback(callback)`

Remove a posted event callback from the queue if it is still there.

If the callback is not present, nothing is done.

Remove a posted event callback from the queue if it is still there.

`addTriggerUpdateCallback(callback)`

Add a callback to be run when the `Update Once` button is clicked in
Houdini, or the [hou.ui.triggerUpdate](ui.html#triggerUpdate) method is called. This callback
will only be called when in the `Manual` update mode.

Add a callback to be run when the Update Once button is clicked in
Houdini, or the hou.ui.triggerUpdate method is called.

`removeTriggerUpdateCallback(callback)`

Remove a callback previously added with the
[hou.ui.addTriggerUpdateCallback](ui.html#addTriggerUpdateCallback) method.

Remove a callback previously added with the
hou.ui.addTriggerUpdateCallback method.

`addSelectionCallback(callback)`

Register a Python callback to be called whenever Houdini’s global network
item selection changes.

callback

Any callable Python object that expects a single parameter. This
parameter will be a list of all selection [hou.NetworkMovableItem](NetworkMovableItem.html "The base class for all visible elements within a network, such as Nodes, Network Boxes, and Sticky Notes.")
objects that are now selected. It could be a Python function, a bound
method, or any object implementing `__call__`.

```
def selectionCallback(selection):
    # Here is where you would respond to the selection change.
    pass
hou.ui.addSelectionCallback(selectionCallback)
```

Register a Python callback to be called whenever Houdini’s global network
item selection changes.

`waitUntil(condition_callback)`

Keep calling the supplied callback until it returns True. In the meantime,
Houdini will continue to be responsive, allowing you to continue to
interact with it.

For example, start a blank Houdini session and put the following in a shelf
tool. It will wait until you create an object node before finishing
running the tool.

```
print "waiting until you create an object..."
hou.ui.waitUntil(lambda: len(hou.node("/obj").children()) > 0)
print "you created", hou.node("/obj").children()
```

If you find that your callback function is too slow to be run frequently, you can try only making it do work every so often:

```
import time

def throttle(callback, delay=2.0):
    # Returns a wrapper function around `callback`, which only calls
    # `callback` every `delay` seconds (default 2.0), no matter
    # how often the wrapper function is called.

    # This can be useful if the condition function is expensive to run,
    # so you want to limit how often it is called.

    # Store in a list, since Python 2.x doesn't have full nonlocal keyword
    last_check = [0.0]

    def wrapper():
        now = time.time()
        if now < last_check[0] + delay:
            # Since we return False when we're inside the delay, Houdini
            # will continue to call the condition function
            return False
        else:
            last_check[0] = now
            return callback()

    return wrapper

# Then you could use this with hou.ui.waitUntil like this:

def my_callback():
    return len(hou.node("/obj").children()) > 0

hou.ui.waitUntil(throttle(my_callback, delay=0.5))
```

Keep calling the supplied callback until it returns True.

`eventLoopCallbacks()` → `tuple` of callback

Return a tuple of all the Python callbacks that have been registered with
[hou.ui.addEventLoopCallback](ui.html#addEventLoopCallback).

Return a tuple of all the Python callbacks that have been registered with
hou.ui.addEventLoopCallback.

`removeEventLoopCallback(callback)`

Remove a Python callback that was previously registered with
[hou.ui.addEventLoopCallback](ui.html#addEventLoopCallback). See [hou.ui.addEventLoopCallback](ui.html#addEventLoopCallback)
for more information.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the callback was not previously
registered.

Remove a Python callback that was previously registered with
hou.ui.addEventLoopCallback.

`removeAllSelectionCallbacks()`

Remove all Python callbacks previously registered with
[hou.ui.addSelectionCallback](ui.html#addSelectionCallback). See [hou.ui.addSelectionCallback](ui.html#addSelectionCallback)
for more information.

Remove all Python callbacks previously registered with
hou.ui.addSelectionCallback.

`removeSelectionCallback(callback)`

Remove a Python callback that was previously registered with
[hou.ui.addSelectionCallback](ui.html#addSelectionCallback). See [hou.ui.addSelectionCallback](ui.html#addSelectionCallback)
for more information.

Remove a Python callback that was previously registered with
hou.ui.addSelectionCallback.

`selectionCallbacks()` → `tuple` of callback

Return a tuple of all the Python callbacks that have been registered with
[hou.ui.addSelectionCallback](ui.html#addSelectionCallback).

Return a tuple of all the Python callbacks that have been registered with
hou.ui.addSelectionCallback.

## Updating the viewport 

`triggerUpdate()`

Force the viewports to update and perform any cooks necessary. You might
call this function when Houdini’s Auto Update mode is on Manual.

Force the viewports to update and perform any cooks necessary.

`reloadViewportColorSchemes()`

Reloads all `3DSceneColors` configuration files (in `$HFS/houdini/config`).
You must cause the viewport to redraw (for example, by tumbling)
to see the new colors.

This function may be useful if you are implementing a new color scheme:
you can map to a hotkey or call it in the Python console so you can check
your changes.

Reloads all 3DSceneColors configuration files (in $HFS/houdini/config).

`updateMode()` → [hou.updateMode](updateMode.html "Enumeration of interface update modes.") enum value

This method is deprecated in favor of [hou.updateModeSetting()](updateModeSetting.html "Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
displayed in the status bar.").

This method is deprecated in favor of hou.updateModeSetting().

`setUpdateMode(mode)`

This method is deprecated in favor of [hou.setUpdateMode()](setUpdateMode.html "Return Houdini’s cook update mode (Auto Update/On Mouse Up/Manual) that is
displayed in the status bar.").

This method is deprecated in favor of hou.setUpdateMode().

`isAutoKey() ->`bool`

Returns if auto-key is currently enabled (changing an animated parameter will create a key at the current frame if it doesn’t exist).

Returns if auto-key is currently enabled (changing an animated parameter will create a key at the current frame if it doesn’t exist).

## Settings 

`currentColorScheme()` → `str`

Return the currently applied Houdini color scheme name.

Return the currently applied Houdini color scheme name.

`reloadColorScheme()`

Reloads all Houdini UI color settings from the configuration files
(by default, in `$HFS/houdini/config` and `$HOUDINI_USER_PREF_DIR/houdini/config`).

This function may be useful if you are implementing a new color scheme:
you can map to a hotkey or call it in the Python console so you can check
your changes.

Reloads all Houdini UI color settings from the configuration files
(by default, in $HFS/houdini/config and $HOUDINI\_USER\_PREF\_DIR/houdini/config).

`resourceValueFromName(name)` → `str`

Return a string value from a symbolic resource name. The resource name
should correspond to one of the entries in the `$HH/config/*.hcs` file
for the currently selected color scheme.

Raises: [hou.ValueError](ValueError.html) if the provided symbolic name doesn’t exist.

Return a string value from a symbolic resource name.

`colorFromName(name)` → [hou.Color](Color.html "Represents a color value.")

Return a color value from a symbolic color name. The color name should
correspond to one of the entries in the `$HH/config/*.hcs` file for the
currently selected color scheme.

Raises: [hou.ValueError](ValueError.html) if the provided symbolic name doesn’t exist.

For example:

```
>>> hou.ui.colorFromName("DisplayOnColor")
<hou.Color r=0.3, g=0.5, b=1>
```

Tip

You can use [hou.qt.getColor()](qt/getColor.html "Return a QColor object for a specified Houdini resource color.") to get a Qt color object instead
of a HOM color object.

Return a color value from a symbolic color name.

`orientationUpAxis()` → [hou.orientUpAxis](orientUpAxis.html "Enumeration of global orientation mode.") enum value

Return a hou.orientUpAxis indicating the current orientation mode’s up axis.

Return a hou.orientUpAxis indicating the current orientation mode’s up axis.

`handleOrientToNormalAxis()` → [hou.handleOrientToNormalAxis](handleOrientToNormalAxis.html "Enumeration of handle axes that can be aligned to a geometry normal.") enum value

Return a hou.handleOrientToNormalAxis indicating the handle axis that is to be aligned to component normals when orienting.

Return a hou.handleOrientToNormalAxis indicating the handle axis that is to be aligned to component normals when orienting.

`inchesToPixels(inches)` → `float`

Return the supplied `inches` argument, expressing a distance on the
screen, converted to a number of pixels. This calculation combines the
number of dots per inch reported by the operating system, the
`Global UI Size` setting accessible from
**Edit ▸ Preferences ▸ General User Interface**,
and the `HOUDINI_UISCALE` environment variable, if it has been set. As
such, this value may not be accurate, but is consistent with the way
the rest of Houdini converts distances from inches to pixels.

Return the supplied inches argument, expressing a distance on the
screen, converted to a number of pixels.

`pixelsToInches(pixels)` → `float`

Return the supplied `pixels` argument, expressing a number of pixels on the
screen, converted to a distance in inches. This calculation combines the
number of dots per inch reported by the operating system, the
`Global UI Size` setting accessible from
**Edit ▸ Preferences ▸ General User Interface**,
and the `HOUDINI_UISCALE` environment variable, if it has been set. As
such, this value may not be accurate, but is consistent with the way
the rest of Houdini converts distances from pixels to inches.

Return the supplied pixels argument, expressing a number of pixels on the
screen, converted to a distance in inches.

`globalScaleFactor()` → `float`

Return the scale factor that is set by Houdini’s Global UI Size preference.
For example, this function returns 1.0 when Houdini is set to the Normal UI
size.

The scale factor can be used to scale components in a PySide or PyQt built
UI where [hou.ui.scaledSize](ui.html#scaledSize) cannot be called. For example, the scale
factor can be used to set the zoom factor of a QWebEngineView object so
that the web contents match the Global UI Size:

```
web_view = QWebEngineWidgets.QWebEngineView()
web_view.setZoomFactor(hou.ui.globalScaleFactor())
```

Return the scale factor that is set by Houdini’s Global UI Size preference.

`scaledSize(size)` → `int`

Scale the specified size by the global UI scale factor and return the
scaled size. The scale factor is determined by Houdini’s Global UI Size
preference. For example, the factor is 1.0 when Houdini is set to the
Normal UI size.

This function is useful for scaling hard-coded sizes in PySide or PyQt
code. Here is an example of using scaled sizes when setting a widget
to a fixed size that is 640×480 with the Normal UI size:

```
widget = QtWidgets.QWidget()
widget.resize(hou.ui.scaledSize(640), hou.ui.scaledSize(480))
```

Here is another example of creating a scaled icon using the
[hou.qt.createIcon](qt.html#createIcon) function:

```
icon = hou.qt.createIcon(hou.ui.scaledSize(32), hou.ui.scaledSize(32))
```

Scale the specified size by the global UI scale factor and return the
scaled size.

`loadPaletteFile(file)` → `tuple` of [hou.Color](Color.html "Represents a color value.")

Load a palette file and return the colors listed in the palette. The
`file` parameter can be a full path, or just a file name. In the latter
case, the Houdini path is searched for the first instance of the named
file under the `config` subdirectory.

Load a palette file and return the colors listed in the palette.

`savePaletteFile(file, colors)`

Save a palette file with the contents of the `colors` parameter, a tuple
of [hou.Color](Color.html "Represents a color value.") objects. The `file` parameter must be a full path to
the file where the palette should be saved.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the file could not be written.

Save a palette file with the contents of the colors parameter, a tuple
of hou.Color objects.

## Clipboard 

`copyTextToClipboard(text)`

Sets the supplied text into the system clipboard.

Sets the supplied text into the system clipboard.

`getTextFromClipboard()` → `str`

Returns any text currently copied into the system clipboard. If the
clipboard is empty or contains non-text data, an empty string is returned.

Returns any text currently copied into the system clipboard.

## Python shell 

`writePythonShellHistoryFile(filename=None)`

Save the command history from the current Python Shell to disk.
If `filename` is None, then the history is written to
`$HOME/houdiniX.Y/pyshell.history`. If this function is invoked
outside of a Python Shell, then the history is taken from the
last active shell (i.e. the last shell that was opened or accepted input).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no Python Shell has been opened.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `filename` cannot be created.

Save the command history from the current Python Shell to disk.

`readPythonShellHistoryFile(filename=None)`

Load the contents from the specified file into the command history
of the Python Shell. If `filename` is None, then the history is read
from `$HOME/houdiniX.Y/pyshell.history`. If this function is invoked
outside of a Python Shell, then the history is loaded into the
the last active shell (i.e. the last shell that was opened
or accepted input).

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if no Python Shell has been opened.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if `filename` does not exist or cannot
be read.

Load the contents from the specified file into the command history
of the Python Shell.

`shellIO()` → [hou.ShellIO](ShellIO.html "A proxy object that replaces Python’s stdin, stdout, and stderr streams within Houdini.")

Return the [hou.ShellIO](ShellIO.html "A proxy object that replaces Python’s stdin, stdout, and stderr streams within Houdini.") object used to implement Houdini’s graphical
Python shell. This function is used internally by Houdini, and you
shouldn’t need to access the ShellIO directly.

Return the hou.ShellIO object used to implement Houdini’s graphical
Python shell.

## Drag and drop 

`hasDragSourceData(label)` → `bool`

Query the current drag source to determine if the specified data type is
available.

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if no drag operation is currently active.

`label`

Specifies the content type (MIME type) of the source event.

Note

Use `text/plain` for file drop event or [hou.qt.mimeType](qt/mimeType.html "Enumeration of Houdini MIME types used to identify data in drag-and-drop operations.")
for the Houdini supported types.

Query the current drag source to determine if the specified data type is
available.

`getDragSourceData(label, index)` → `data`

Query the current drag source to obtain the dragged data. Returns
None when the specified data in unavailable (or unsupported by HOM).

Raises [hou.NotAvailable](NotAvailable.html "Raised when you try to call an API function/method that is not available.") if no drag operation is currently active.

`label`

Specifies the type of the source event to query. See [hou.ui.hasDragSourceData](ui.html#hasDragSourceData)
for the label types to use.

`index`

Index of the data in the source. Defaults to 0.

Query the current drag source to obtain the dragged data.

## Qt integration 

`mainQtWindow()`

This method is deprecated. Call [hou.qt.mainWindow](qt.html#mainWindow) instead.

This method is deprecated.

`createQtIcon(name, width=32, height=32)`

This method is deprecated. Call [hou.qt.Icon](qt.html#Icon) instead.

This method is deprecated.

`qtStyleSheet()`

This method is deprecated. Call [hou.qt.styleSheet](qt.html#styleSheet) instead.

This method is deprecated.

## Dialog scripts 

`createDialog(ui_file_name)` → [hou.Dialog](Dialog.html "Class representing a Houdini dialog.")

Parse the given .ui file and return the dialog defined in the file.

The dialog must be written with Houdini’s User Interface Script Language.
An overview of the language can be found in the Houdini Development Kit
(HDK) documentation, specifically in the “Houdini User Interface → The .ui
Script Language” section.

`ui_file_name` is the basename of the .ui file. The file must be located
in a directory registered with the HOUDINI\_UI\_APP\_PATH search path. For a
list of HOUDINI\_UI\_APP\_PATH search directories, run `hconfig -ap`
from a terminal.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the .ui file contains errors and the
dialog could not be created.
Raises `TypeError` if `ui_file_name` is `None`.

Parse the given .ui file and return the dialog defined in the file.

`findDialog(ui_file_name)` → [hou.Dialog](Dialog.html "Class representing a Houdini dialog.")

Return the dialog defined by the given .ui file name and created by
[hou.ui.createDialog](ui.html#createDialog).

Return `None` if no dialog has been created with [hou.ui.createDialog](ui.html#createDialog)
for the specified .ui file.

Raises `TypeError` if `ui_file_name` is `None`.

Return the dialog defined by the given .ui file name and created by
hou.ui.createDialog.

`dialogs()` → `tuple` of [hou.Dialog](Dialog.html "Class representing a Houdini dialog.")

Return all dialogs created by [hou.ui.createDialog](ui.html#createDialog).

Return all dialogs created by hou.ui.createDialog.

## Misc 

`isUserInteracting()`

Return `True` if the user is currently interacting with the UI in a way
that is likely to cause a stream of node or parameter changes. This
includes scrubbing the playbar, and dragging a handle in the viewport.
Testing this value can be useful to avoid performing expensive updates
to UI components that can wait until the user interaction is complete
before performing their update.

Return True if the user is currently interacting with the UI in a way
that is likely to cause a stream of node or parameter changes.

`setUserInteracting()`

Sets a flag checked by `isUserInteracting()`. That function will return
True after `setUserInteracting(True)` is called, until you call
`setUserInteracting(False)` to reset that flag.

This can be used in python viewer states, or python panels to stop
certain UI updates during viewport interaction or when using UI widgets.

Set this to True when the interaction starts and False when it finishes.

Sets a flag checked by isUserInteracting().

## Viewer states 

`registerViewerState(template)`

Registers a [hou.ViewerStateTemplate](ViewerStateTemplate.html "Contains attributes describing a custom viewer state (tool).") object representing a custom viewer state.
See [installing viewer states](../python_states.html#install) for how to use this function.

`template`

The [hou.ViewerStateTemplate](ViewerStateTemplate.html "Contains attributes describing a custom viewer state (tool).") object.

Raises [hou.NameConflict](NameConflict.html "Exception raised when a name conflict is detected during an operation.") if the registration fails because a state with the same name is already registered.
Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the registration fails (for example, the state to register has no factory).

Registers a hou.ViewerStateTemplate object representing a custom viewer state.

`registerViewerStateFile(file_path)`

Registers a viewer state type implemented in a given python file. Any viewer state previously
registered by this file will be unregistered first.

See [installing viewer states](../python_states.html#install) for more details about python state files.

`file_path`

A full path to the python file containing the viewer state.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the registration fails (for example, the state to register has no factory).

Registers a viewer state type implemented in a given python file.

`registerViewerStates()`

Scans the viewer state folders (`$HH/viewer_states` and `$HOUDINI_USER_PREF_DIR/viewer_states`) to register all viewer states they both contain. Viewer states already registered in Houdini are simply updated with the version on disk.

Scans the viewer state folders ($HH/viewer\_states and $HOUDINI\_USER\_PREF\_DIR/viewer\_states) to register all viewer states they both contain.

`unregisterViewerState(state_name)`

Unregisters an existing viewer state type.

See [installing viewer states](../python_states.html#install) for how to use this function.

`state_name`

The name of the state to unregister.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the unregistration fails (for example, if no state with the given name is registered).

Unregisters an existing viewer state type.

`unregisterViewerStateFile(file_path)`

Unregisters a viewer state previously registered with a given python file.
See [installing viewer states](../python_states.html#install) for more details about python state files.

`file_path`

A full path to the python file referring to a viewer state.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the unregistration fails (for example, if no state was registered with this file).

Unregisters a viewer state previously registered with a given python file.

`isRegisteredViewerState(state_name)` → `bool`

Returns `True` if `state_name` has previously been registered with [hou.ui.registerViewerState](ui.html#registerViewerState). Returns `False` if not.

`state_name`

The name of the state to validate.

Returns True if state\_name has previously been registered with hou.ui.registerViewerState.

`reloadViewerState(state_name)`

Update a registered viewer state by reloading its python module file from a `viewer_states` folder.
This method works with `self-installed` states only. `Embedded` states can be updated simply by editing the code and re-saving the HDA. See [installing states in Houdini](../python_states.html#install) for more details.

Warning

If you get an error message about a registration problem during a reload like the following,

`Error registering 'my_state': factory not specified or invalid.`

The state will be removed from Houdini and you will be forced to quit Houdini to fix the problem.

`state_name`

The name of the state to reload.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the reload fails (for example, if no state with the given name is registered).

Update a registered viewer state by reloading its python module file from a viewer\_states folder.

`reloadViewerStates(state_names=None)`

Reload multiple viewer states as specified in the `state_names` array. If the array is empty, all registered [self-installed](../python_states.html#install) states in Houdini are reloaded. See [hou.ui.reloadViewerState](ui.html#reloadViewerState) for more details on reloading a state.

`state_names`

Array of state names to reload. Empty by default.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the reload fails (for example, if no state with a given name is registered).

Reload multiple viewer states as specified in the state\_names array.

`viewerStateInfo(state_names)` → `str`

Return a JSON dictionary string describing all registered viewer states keyed by state type.

`state_names`

Array of state names to process. If the array is empty (default), all viewer states currently registered are processed.

```
import json

info_str = hou.ui.viewerStateInfo(["sidefx_stroke"])
info_dict = json.loads(info_str)
info = json.dumps(info_dict["sidefx_stroke"], indent=3)
print(info)

{
   "Type": "sidefx_stroke",
   "Label": "Stroke",
   "Icon": "$HFS/houdini/pic/minimizedicon.pic",
   "Category": "Sop",
   "Source": "$HFS/houdini/viewer_states/sidefx_stroke.py",
   "Contexts": [
      "SOP"
   ],
   "Handles": {},
   "Gadgets": {},
   "Selectors": {
      "sidefx_default_selector": {
         "Name": "sidefx_default_selector",
         "Auto start": false,
         "Hotkey": {
            "Path": "",
            "Label": "",
            "Description": "",
            "Keys": []
         },
         "Secure selection": "obey",
         "Prompt": "default geometry selector",
         "Allow drag": false,
         "Quick select": true,
         "Use existing selection": true,
         "Initial selection": "",
         "Initial selection type": "",
         "Ordered": false,
         "Geometry types": [],
         "Allow other sops": true
      }
   },
   "Menus": {
      "Stroke": {
         "Type": "Menu",
         "Handle": "stroke_menu",
         "Draw realtime": {
            "Type": "Toggle",
            "Handle": "realtime_mode",
            "Hotkey": {
               "Path": "h.pane.gview.state.sop.sidefx_stroke.realtime_mode",
               "Label": "realtime",
               "Description": "Enable realtime mode",
               "Keys": [
                  48
               ]
            }
         },
         "Brush settings...": {
            "Type": "Menu",
            "Handle": "brush_menu",
            "Cycle brushes": {
               "Type": "Action",
               "Handle": "cycle_brushes",
               "Hotkey": {
                  "Path": "h.pane.gview.state.sop.sidefx_stroke.cycle_brushes",
                  "Label": "Cycle brushes",
                  "Description": "Cycle stroke tools",
                  "Keys": [
                     49
                  ]
               }
            },
            "Brush display mode": {
               "Type": "Radio strip",
               "Handle": "brush_display_mode",
               "Default": "brush_viewport_display",
               "Wireframe": {
                  "Type": "Radio strip item",
                  "Handle": "brush_wireframe_display",
                  "Hotkey": {
                     "Path": "h.pane.gview.state.sop.sidefx_stroke.set_wireframe_brush",
                     "Label": "Set wireframe brush",
                     "Description": "Set wireframe brush",
                     "Keys": [
                        50
                     ]
                  }
               },
               "Viewport": {
                  "Type": "Radio strip item",
                  "Handle": "brush_viewport_display",
                  "Hotkey": {
                     "Path": "h.pane.gview.state.sop.sidefx_stroke.set_viewport_brush",
                     "Label": "Set viewport brush",
                     "Description": "Set viewport brush",
                     "Keys": [
                        51
                     ]
                  }
               }
            }
         }
      }
   }
}
```

Return a JSON dictionary string describing all registered viewer states keyed by state type.

`viewerStateInfoFromFile(state_filepath)` → (`str`, `str`)

Returns the viewer state information for a given python state file. The information is returned as a tuple containing the python state type name and a JSON dictionary string describing the registered viewer state information.

`state_filepath`

A python state file path. The method returns an empty tuple if the file path is not a python state file or the python state contained in the file is not registered.

Note

This method doesn’t work with HDA python state files.

```
import json

(state_type, info_str) = hou.ui.viewerStateInfoFromFile(
    "$HFS/packages/viewer_state_demo/viewer_states/drawable_selector_sop.py"
)
info_dict = json.loads(info_str)
info = json.dumps(info_dict[state_type], indent=3)
print(info)

{
   "Type": "drawable_selector_sop",
   "Label": "State Drawable Selector Demo",
   "Icon": "DESKTOP_application_mac",
   "Category": "Sop",
   "Source": "$HFS/packages/viewer_state_demo/viewer_states/drawable_selector_sop.py",
   "Contexts": [
      "SOP"
   ],
   "Handles": {},
   "Gadgets": {},
   "Selectors": {
      "drawable_selector": {
         "Name": "drawable_selector",
         "Auto start": true,
         "Hotkey": {
            "Path": "h.pane.gview.state.sop.drawable_selector_sop.drawable selector",
            "Label": "drawable selector",
            "Description": "drawable selector",
            "Keys": [
               49
            ]
         },
         "Secure selection": "ignore",
         "Prompt": "Select a drawable component",
         "Allow drag": false,
         "Quick select": true,
         "Use existing selection": true,
         "Initial selection": "",
         "Initial selection type": "",
         "Ordered": false,
         "Geometry types": [
            "point",
            "edge",
            "prim"
         ],
         "Allow other sops": false
      },
      "primitive_selector": {
         "Name": "primitive_selector",
         "Auto start": false,
         "Hotkey": {
            "Path": "h.pane.gview.state.sop.drawable_selector_sop.primitive selector",
            "Label": "primitive selector",
            "Description": "primitive selector",
            "Keys": [
               50
            ]
         },
         "Secure selection": "ignore",
         "Prompt": "Select a primitive component",
         "Allow drag": true,
         "Quick select": true,
         "Use existing selection": true,
         "Initial selection": "",
         "Initial selection type": "",
         "Ordered": false,
         "Geometry types": [
            "prim"
         ],
         "Allow other sops": false
      },
      "sidefx_default_selector": {
         "Name": "sidefx_default_selector",
         "Auto start": false,
         "Hotkey": {
            "Path": "",
            "Label": "",
            "Description": "",
            "Keys": []
         },
         "Secure selection": "obey",
         "Prompt": "default geometry selector",
         "Allow drag": false,
         "Quick select": true,
         "Use existing selection": true,
         "Initial selection": "",
         "Initial selection type": "",
         "Ordered": false,
         "Geometry types": [],
         "Allow other sops": true
      }
   },
   "Menus": {
      "Drawable Selector Demo": {
         "Type": "Menu",
         "Handle": "drawable_selector_menu",
         "Log Info": {
            "Type": "Toggle",
            "Handle": "log_info",
            "Hotkey": {
               "Path": "",
               "Label": "",
               "Description": "",
               "Keys": []
            }
         },
         "Clear Console": {
            "Type": "Action",
            "Handle": "clear_console",
            "Hotkey": {
               "Path": "",
               "Label": "",
               "Description": "",
               "Keys": []
            }
         }
      }
   }
}
```

Returns the viewer state information for a given python state file.

## Viewer handles 

`registerViewerHandle(template)`

Registers a [hou.ViewerHandleTemplate](ViewerHandleTemplate.html "Class for registering a python viewer handle in Houdini.") object representing a custom viewer handle.
See [installing viewer handle](../python_handles.html#install) for how to use this function.

`template`

The [hou.ViewerHandleTemplate](ViewerHandleTemplate.html "Class for registering a python viewer handle in Houdini.") object.

Raises these exceptions if the registration fails:

- [hou.NameConflict](NameConflict.html "Exception raised when a name conflict is detected during an operation.") if a handle with the same name is already registered.
- [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the registration fails (for example, the handle to register has no factory).

Registers a hou.ViewerHandleTemplate object representing a custom viewer handle.

`registerViewerHandles()`

Scans the viewer handle folders (e.g. `$HH/viewer_handles` and `$HOUDINI_USER_PREF_DIR/viewer_handles`) to register
all viewer handles they both contain. Viewer handles already registered in Houdini are simply updated with the
version on disk.

Scans the viewer handle folders (e.g.

`registerViewerHandleFile(handle_file)`

Registers a viewer handle type implemented in a given python file. Any viewer handle previously
registered by this file will be unregistered first.

See [installing viewer handles](../python_handles.html#install) for more details about python handle files.

`file_path`

A full path to the python file containing the viewer handle implementation.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the registration fails (for example, the handle to register has no factory).

Registers a viewer handle type implemented in a given python file.

`unregisterViewerHandleFile(handle_file)`

Unregisters a viewer handle previously registered with a given python file.
See [installing viewer handles](../python_handles.html#install) for more details about python handle files.

`file_path`

A full path to the python file referring to a viewer handle.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the unregistration fails (for example, if no handle was registered with this file).

Unregisters a viewer handle previously registered with a given python file.

`unregisterViewerHandle(handle_name)`

Unregisters an existing viewer handle type.

See [installing viewer handles](../python_handles.html#install) for how to use this function.

`handle_name`

The name of the handle to unregister.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the unregistration fails (for example, if no handle with the given name is registered).

Unregisters an existing viewer handle type.

`reloadViewerHandle(handle_name)`

Update a registered viewer handle by reloading its python module file from a `viewer_handle` folder.
See [installing handles in Houdini](../python_handles.html#install) for more details.

Warning

If you get an error message about a registration problem during a reload like the following,

`Error registering 'my_handle': factory not specified or invalid.`

Houdini will make its best to keep the broken viewer handle in the Viewer Handle Browser for editing the file. If not, the
handle will be removed from Houdini and you will be forced to quit Houdini to fix the problem.

`handle_name`

The type name of the handle to reload.

Raises [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") if the reload fails (for example, if no state with the given name is registered).

Update a registered viewer handle by reloading its python module file from a viewer\_handle folder.

`isRegisteredViewerHandle(handle_name)` → `bool`

Returns `True` if `handle_name` has previously been registered with [hou.ui.registerViewerHandle](ui.html#registerViewerHandle). Returns `False` if not.

`handle_name`

The type name of the viewer handle to validate.

Returns True if handle\_name has previously been registered with hou.ui.registerViewerHandle.

`viewerHandleInfo(handle_names)` → `string`

Return a JSON dictionary string describing all registered viewer handles in Houdini. The viewer handles can be queried by type name.

`handle_names`

Array of handle type names. The function returns a dictionary containing all registered handles specified in the array. If the array
is empty (default), all registered viewer handles are returned.

```
    >>> import ast
    >>> viewer_handles = ast.literal_eval(hou.ui.viewerHandleInfo())
    >>> viewer_handles["move_tool_handle"]
{
   "Gadgets":{
      "zdisc":{
         "Drawable":"Line",
         "Name":"zdisc",
         "Label":"Z"
      },
      "yscale":{
         "Drawable":"Face",
         "Name":"yscale",
         "Label":"Y"
      },
      "yaxis":{
         "Drawable":"Line",
         "Name":"yaxis",
         "Label":"Y"
      },
      "zscale":{
         "Drawable":"Face",
         "Name":"zscale",
         "Label":"Z"
      },
      "zaxis":{
         "Drawable":"Line",
         "Name":"zaxis",
         "Label":"Z"
      },
      "xaxis":{
         "Drawable":"Line",
         "Name":"xaxis",
         "Label":"X"
      },
      "xscale":{
         "Drawable":"Face",
         "Name":"xscale",
         "Label":"X"
      },
      "pivot":{
         "Drawable":"Face",
         "Name":"pivot",
         "Label":"XYZ"
      },
      "xdisc":{
         "Drawable":"Line",
         "Name":"xdisc",
         "Label":"X"
      },
      "ydisc":{
         "Drawable":"Line",
         "Name":"ydisc",
         "Label":"Y"
      }
   },
   "Parameters":{
      "Sz":{
         "Default":1,
         "Range":"(0.1, 10)",
         "Type":"Float",
         "Name":"sz",
         "Label":"Sz"
      },
      "Sy":{
         "Default":1,
         "Range":"(0.1, 10)",
         "Type":"Float",
         "Name":"sy",
         "Label":"Sy"
      },
      "Sx":{
         "Default":1,
         "Range":"(0.1, 10)",
         "Type":"Float",
         "Name":"sx",
         "Label":"Sx"
      },
      "Tz":{
         "Default":0,
         "Range":"(-10, 10)",
         "Type":"Float",
         "Name":"tz",
         "Label":"Tz"
      },
      "Tx":{
         "Default":0,
         "Range":"(-10, 10)",
         "Type":"Float",
         "Name":"tx",
         "Label":"Tx"
      },
      "Ty":{
         "Default":0,
         "Range":"(-10, 10)",
         "Type":"Float",
         "Name":"ty",
         "Label":"Ty"
      },
      "Rx":{
         "Default":0,
         "Range":"(0, 360)",
         "Type":"Float",
         "Name":"rx",
         "Label":"Rx"
      },
      "Ry":{
         "Default":0,
         "Range":"(0, 360)",
         "Type":"Float",
         "Name":"ry",
         "Label":"Ry"
      },
      "Rz":{
         "Default":0,
         "Range":"(0, 360)",
         "Type":"Float",
         "Name":"rz",
         "Label":"Rz"
      }
   },
   "Settings":{
      "":{
         "Type":"Separator",
         "Name":"separator0",
         "Label":""
      },
      "Drag Along Plane":{
         "Default":"XZ",
         "Menu Items":[
            "(XZ, XZ)",
            "(XY, XY)",
            "(ZY, ZY)",
            "(XYZ, XYZ)"
         ],
         "Type":"Menu",
         "Name":"planes",
         "Label":"Drag Along Plane"
      },
      "Draw dimension lines":{
         "Default":1,
         "Type":"Toggle",
         "Name":"dimensions",
         "Label":"Draw dimension lines"
      }
   },
   "Menus":{
      "Move Tool Handle":{
         "Cycle Gadgets":{
            "Hotkey":{
               "Keys":[
                  89
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.cycle",
               "Description":"cycle",
               "Label":"cycle"
            },
            "Handle":"cycle",
            "Type":"Action"
         },
         "Handle":"move_tool_handle_menu",
         "Trace":{
            "Hotkey":{
               "Keys":[
                  51
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.trace_handle",
               "Description":"Enable handle trace",
               "Label":"Trace"
            },
            "Handle":"trace_handle",
            "Type":"Toggle"
         },
         "Edit":{
            "Hotkey":{
               "Keys":[
                  53
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.edit_handle",
               "Description":"Edit Handle",
               "Label":"Edit"
            },
            "Handle":"edit_handle",
            "Type":"Action"
         },
         "XYZ":{
            "Hotkey":{
               "Keys":[
                  65
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.XYZ",
               "Description":"XYZ",
               "Label":"XYZ"
            },
            "Handle":"XYZ",
            "Type":"Action"
         },
         "Inspect":{
            "Hotkey":{
               "Keys":[
                  50
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.inspect_handle",
               "Description":"Inspect Handle",
               "Label":"Inspect"
            },
            "Handle":"inspect_handle",
            "Type":"Action"
         },
         "XZ":{
            "Hotkey":{
               "Keys":[
                  70
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.XZ",
               "Description":"XZ",
               "Label":"XZ"
            },
            "Handle":"XZ",
            "Type":"Action"
         },
         "Reload":{
            "Hotkey":{
               "Keys":[
                  54
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.reload_handle",
               "Description":"Reload Handle",
               "Label":"Reload"
            },
            "Handle":"reload_handle",
            "Type":"Action"
         },
         "XY":{
            "Hotkey":{
               "Keys":[
                  71
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.XY",
               "Description":"XY",
               "Label":"XY"
            },
            "Handle":"XY",
            "Type":"Action"
         },
         "ZY":{
            "Hotkey":{
               "Keys":[
                  66
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.ZY",
               "Description":"ZY",
               "Label":"ZY"
            },
            "Handle":"ZY",
            "Type":"Action"
         },
         "Clear console":{
            "Hotkey":{
               "Keys":[
                  49
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.clear_console",
               "Description":"Clear console",
               "Label":"Clear"
            },
            "Handle":"clear_console",
            "Type":"Action"
         },
         "Marker":{
            "Hotkey":{
               "Keys":[
                  52
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.add_marker",
               "Description":"Add Marker",
               "Label":"Marker"
            },
            "Handle":"add_marker",
            "Type":"Action"
         },
         "Logging":{
            "Hotkey":{
               "Keys":[
                  48
               ],
               "Path":"h.pane.gview.handle.move_tool_handle.console_logging",
               "Description":"Enable or disable console logging",
               "Label":"Logging"
            },
            "Handle":"console_logging",
            "Type":"Toggle"
         },
         "Type":"Menu"
      }
   },
   "Label":"Move Tool Handle",
   "Exported Parameters":[
      "tx",
      "ty",
      "tz",
      "rx",
      "ry",
      "rz",
      "sx",
      "sy",
      "sz"
   ],
   "Source":"C:/Users/marcb/DEV/HOUDINI/dev/hfs/packages/viewer_handle_demo/viewer_handles/move_tool_handle.py",
   "Type":"move_tool_handle",
   "Categories":[
      "Sop"
   ],
   "Icon":"$HFS/houdini/pic/Mandril.pic"
}
```

Return a JSON dictionary string describing all registered viewer handles in Houdini.

`openViewerHandleCodeGenDialog(categories, action_callback)`

Open a modal dialog window for generating a template implementation and registration code for a
python viewer handle. The input name of the viewer handle is mandatory for generating the code.
Other fields such as the handle label and icon name are optional.

The dialog `Sample` options can be selected to generate the viewer handle code with predefined
handlers and bindings. The `Handler` options can also be selected to generate the viewer handle
code with empty handlers.

The dialog buttons:

- `Accept`: Generate the code template with the input fields and selected options.
- `Cancel`: Close the dialog and abort the code template generation.

This dialog is available from `Viewer Handle Browser` panel under the `File|New...` menu.

`category`

A [hou.NodeTypeCategory](NodeTypeCategory.html "Represents a category of node types, such as surface
nodes (SOPs) or dynamics nodes (DOPs).") object to specify the type of viewer handle to register.

`action_callback`

A mandatory callback required for handling the result when the `Accept` button is clicked.

The callback name is user-defined and takes a dictionary argument as input:

```
def myAcceptAction( **kwargs )
```

The `kwargs` dictionary contains the results of the code generation:

- `handle_valid`: Returns `True` if the operation succeeded, `False` otherwise.
- `handle_type`: The type name of the new handle.
- `handle_type_expr`: Expression representing the name of the new handle.
- `handle_label`: The handle label.
- `handle_description`: The handle description which is only displayed in the code header.
- `handle_category`: The name of the handle category type.
- `handle_code`: The generated python code.
- `handle_icon_name`: The name of the icon selected. The name can be either a single icon name or a file path.
- `handle_icon_filename`: The icon file path if any.

Open a modal dialog window for generating a template implementation and registration code for a
python viewer handle.

## Resources 

`addResourceEventCallback(callback)`

Register a Python callback to be called whenever a [hou.resourceEventMessage](resourceEventMessage.html "Enumeration of the resource events that can be handled by callback functions.") event occurs.

'callback'

Any callable Python object that expects a keyworded argument.

The keyworded argument contains the following:

- `event_type`: [hou.resourceEventMessage](resourceEventMessage.html "Enumeration of the resource events that can be handled by callback functions.") event.
- `resource_type`: A [resource type](resourceType.html "Enumeration of resources such as viewer states and viewer handles.") such as `ViewerState` and `ViewerHandle`.
- `type_name`: The type name of the resource that triggered the event. If the resource is a `ViewerState`, the type name can be used for indexing the dictionary returned from [hou.ui.viewerStateInfo](ui.html#viewerStateInfo).

Register a Python callback to be called whenever a hou.resourceEventMessage event occurs.

`removeResourceEventCallback(self,callback)`

Remove a specific Python callback previously registered with [hou.ui.addResourceEventCallback](ui.html#addResourceEventCallback).

Remove a specific Python callback previously registered with hou.ui.addResourceEventCallback.

`fireResourceCustomEvent(resource_type, user_data, queue=True)`

This function triggers a [custom resource event](resourceEventMessage.html#OnCustomEvent) which can be used for implementing specific workflows. Client callbacks registered
with [hou.ui.addResourceEventCallback](ui.html#addResourceEventCallback) will get notified with the input `user_data` argument. The event can be processed immediately or later when Houdini is idle, see the `queue` argument
for details.

`resource_type`

The [event resource type](resourceType.html "Enumeration of resources such as viewer states and viewer handles.").

`user_data`

A dictionary mapping user-defined entries to values of type `int`, `double`, `bool` and `string`. An exception
is raised if `user_data` is empty or contains unsupported value types.

`fireResourceCustomEvent` will add the following entries to the dictionary

`resource_type`: The `resource_type` argument value.
`event_type`: [OnCustomEvent](resourceEventMessage.html#OnCustomEvent) event type.

`queue`

If True (default), the event is put on a queue and processed when Houdini is idle. If False, the event is processed immediately.

Here’s how a custom event can be used.

```
# Register a callback for viewer state events
hou.ui.addResourceEventCallback(myEventHandler)

def myEventHandler(**kwargs):
    import json
    if kwargs['event_type'] == hou.resourceEventMessage.OnCustomEvent:
        if 'load_file' in kwargs:
            # load a json file and store results 
            with open(kwargs['load_file']) as file:
                json_values = json.load(file)                
        elif 'save_file' in kwargs:
            # save json_values to a json file
            with open(kwargs['save_file'], 'w') as file:
                json.dump(json_values, file, indent=3)

    # process other non-custom viewer state events
    elif kwargs['event_type'] == hou.resourceEventMessage.OnEnter:        
        pass

...
# load a json file via a custom event
hou.ui.fireResourceCustomEvent( hou.resourceType.ViewerState, { 'load_file': '/var/tmp/somefile.json'} )
```

This function triggers a custom resource event which can be used for implementing specific workflows.

`printResourceMessage(resource_type, message, message_type=hou.severityType.Message)`

Print a user message in the message window of a Viewer State Browser or Viewer Handle Browser. The [hou.resourceEventMessage.OnPrintMessage](resourceEventMessage.html#OnPrintMessage) event is sent when calling this function.

`resource_type`

A resource type to choose the browser console. Use [hou.resourceType.ViewerState](resourceType.html#ViewerState) to print messages in the `Viewer State Browser` or
[hou.resourceType.ViewerHandle](resourceType.html#ViewerHandle) for the `Viewer Handle Browser`.

`message`

String message to print.

`message_type`

[Type](severityType.html "Enumeration of dialog message severities.") of message to print. [Fatal](severityType.html#Fatal) and [Important](severityType.html#ImportantMessage) types are ignored and default to [Message](severityType.html#Message).

Print a user message in the message window of a Viewer State Browser or Viewer Handle Browser.

## Packages 

A set of functions for managing package files at runtime.

`loadPackage(file_path)`

[Packages](../../ref/plugins.html "How to write and combine multiple environment variable definition files for different plug-ins, tools, and add-ons.") are normally loaded on startup by Houdini, this API loads packages at runtime.
`loadPackage` loads regular package files to setup the Houdini environment variables but can also be used for loading resource files
installed in a plugin folder. This can be achieved with a simple package file to set `HOUDINI_PATH` with the plugin folder path
containing the plugin resource files. `loadPackage` will load and install the resources found in `HOUDINI_PATH`.

See the Package Browser to learn about the [structure of a package plugin folder](../../ref/windows/package_browser.html#archive_structure) and how to [create a plugin folder](../../ref/windows/package_browser.html#plugin_example).

Note

If already loaded, the package is first [unloaded](ui.html#unloadPackage) and [loaded](ui.html#loadPackage) back.

`file_path`

A file path pointing to the package file to load.

Packages are normally loaded on startup by Houdini, this API loads packages at runtime.

`loadPackageArchive(file_path, extract_path=None)` → `list` of `string`

Extracts the content of a package archive file on disk and load the embedded plugin resources and installation package. Package archives
are typically used for packaging and installing plugins in Houdini. An exception is raised if the archive installation directory is read-only.
The loaded package files installed from the archive are returned in a list.

See the [Package Browser](../../ref/windows/package_browser.html#package_archive) to learn more about package archives.

`file_path`

A file path pointing to a package archive file.

`extract_path`

Optional folder path to extract the files. Defaults to the user folder if not provided.

Extracts the content of a package archive file on disk and load the embedded plugin resources and installation package.

`unloadPackage(file_path)`

Unloads the plugin resources previously loaded with [hou.ui.loadPackage](ui.html#loadPackage).

`file_path`

A full file path pointing to the package file to unload.

Unloads the plugin resources previously loaded with hou.ui.loadPackage.

`reloadPackage(file_path)`

Update a package previously [loaded](ui.html#loadPackage). The package is first [unloaded](ui.html#unloadPackage) to uninstall
the current resources and [loaded](ui.html#loadPackage) back.

`file_path`

A full file path pointing to the package file to reload.

Update a package previously loaded.

`activatePackage(file_path)`

The API is typically used by the [Package Browser](../../ref/windows/package_browser.html "The Package Browser window lets you list, create and manage Houdini packages.") to activate a loaded package previously deactivated
with [hou.ui.deactivatePackage](ui.html#deactivatePackage). Activating a package will reload the package environment variables and resources.

`file_path`

A file path pointing to the package file to activate.

The API is typically used by the Package Browser to activate a loaded package previously deactivated
with hou.ui.deactivatePackage.

`deactivatePackage(file_path)`

Deactivates a loaded package. Used by the [Package Browser](../../ref/windows/package_browser.html "The Package Browser window lets you list, create and manage Houdini packages.") to unload a package
while keeping the package listed in the browser tree. [hou.ui.activatePackage](ui.html#activatePackage) can be used to activate the package again.

`file_path`

A file path pointing to the package file to deactivate.

Deactivates a loaded package.

`packageInfo(file_paths)` → `string`

Return a JSON dictionary string describing one or multiple package plugins previously [loaded](ui.html#loadPackage) in Houdini.

`file_paths`

Array of package file paths. If the array is empty (default), all packages currently loaded are added to the dictionary.

This shows the content of the `viewer handle demo` package.

```
>>> import json
>>> print( json.loads(hou.ui.packageInfo()) )
{
    'viewer_handle_demo': {
        'File path': '$HFS/houdini/viewer_handles/viewer_handle_demo.json',
        'Load only once': False,
        'Name': 'viewer_handle_demo',
        'Resources': {
            'Shelf': [
                '$HFS/packages/viewer_handle_demo/toolbar/viewer_handle_demo.shelf'],
            'Viewer Handle': [
                '$HFS/packages/viewer_handle_demo/viewer_handles/move_tool_handle.py',
                '$HFS/packages/viewer_handle_demo/viewer_handles/viewer_handle_intro1.py',
                '$HFS/packages/viewer_handle_demo/viewer_handles/viewer_handle_intro2.py',
                '$HFS/packages/viewer_handle_demo/viewer_handles/viewer_handle_intro3.py']
        },
        'Variables': {
            'HOUDINI_PATH': [
                '$HFS/packages/viewer_handle_demo']
         }
    }
}
```

Return a JSON dictionary string describing one or multiple package plugins previously loaded in Houdini.

## Hotkeys 

`hotkeys(hotkey_symbol)` → `tuple` of `str`

Return a tuple of strings that represent the hotkeys currently assigned to
the action associated with the hotkey symbol. The hotkey symbols can be
found in the `$HH/config/Hotkeys` directory.

Raises: [hou.ValueError](ValueError.html) if the provided hotkey symbol doesn’t exist.

For example:

```
>>> hou.ui.hotkeys("h.copy")
('Alt+C', 'Ctrl+C')
>>> hou.ui.hotkeys("h.pane.copytab")
('Ctrl+T',)
```

Return a tuple of strings that represent the hotkeys currently assigned to
the action associated with the hotkey symbol.

`hotkeyDescription(hotkey_symbol)` → `str`

Return a string that contains a description of the action associated with
the hotkey symbol. The hotkey symbols can be found in the
`$HH/config/Hotkeys` directory.

Raises: [hou.ValueError](ValueError.html) if the provided hotkey symbol doesn’t exist.

For example:

```
>>> hou.ui.hotkeyDescription("h.pane.copytab")
'Copy Tab'
```

Return a string that contains a description of the action associated with
the hotkey symbol.

`isKeyMatch(key, hotkey_symbol)` → `bool`

Return True if the key described by the string `key` matches one of the
hotkeys assigned to the provided hotkey symbol. The hotkey symbols can be
found in the `$HH/config/Hotkeys` directory.

Raises: [hou.ValueError](ValueError.html) if the provided hotkey symbol doesn’t exist,
or the key string doesn’t represent a valid hotkey.

For example:

```
>>> hou.ui.isKeyMatch("Ctrl+C", "h.copy")
True
>>> hou.ui.isKeyMatch("Ctrl+C", "h.pane.copytab")
False
```

Return True if the key described by the string key matches one of the
hotkeys assigned to the provided hotkey symbol.

## Layout LOP Asset Galleries 

`sharedLayoutDataSource()` → [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.")

Return the [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.") object that is currently being
used to populate the asset gallery browsers in all
[Layout LOP](Node:lop/layout.html)  nodes.

This method is deprecated in favor of [hou.ui.sharedAssetGalleryDataSource](ui/sharedAssetGalleryDataSource.html).

Return the hou.AssetGalleryDataSource object that is currently being
used to populate the asset gallery browsers in all
Layout LOP nodes.

`setSharedLayoutDataSource(datasource)`

Set the [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.") object that should be used to
populate the asset gallery browsers in all [Layout LOP](Node:lop/layout.html) 
nodes.

This method is deprecated in favor of [hou.ui.setSharedAssetGalleryDataSource](ui/setSharedAssetGalleryDataSource.html).

Set the hou.AssetGalleryDataSource object that should be used to
populate the asset gallery browsers in all Layout LOP
nodes.

`reloadSharedLayoutDataSource()`

Forces all [Layout LOP](Node:lop/layout.html)  asset gallery browsers to reload
from the underlying shared [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI."). Call this
method after manipulating the data source returned by
`hou.ui.sharedLayoutDataSource()` to refresh the layout asset browsers.

This method is deprecated in favor of [hou.ui.reloadSharedAssetGalleryDataSource](ui/reloadSharedAssetGalleryDataSource.html).

Forces all Layout LOP asset gallery browsers to reload
from the underlying shared hou.AssetGalleryDataSource.

== Asset Galleries ==`

`sharedAssetGalleryDataSource(gallery_name)` → [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.")

Return the [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.") object that is currently being
used to populate the asset gallery browsers spcified by `gallery_name`.
The built in shared galleries are 'layout' for [Layout LOP](Node:lop/layout.html) 
and 'material' for [Material LOP](Node:lop/Material.html) .

Return the hou.AssetGalleryDataSource object that is currently being
used to populate the asset gallery browsers spcified by gallery\_name.

`setSharedAssetGalleryDataSource(datasource)`

Set the [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI.") object that should be used to
populate the asset gallery browsers spcified by `gallery_name`. The built
in shared galleries are 'layout' for [Layout LOP](Node:lop/layout.html)  and
'material' for [Material LOP](Node:lop/Material.html) .

Set the hou.AssetGalleryDataSource object that should be used to
populate the asset gallery browsers spcified by gallery\_name.

`reloadSharedAssetGalleryDataSource()`

Forces all asset gallery browsers spcified by `gallery_name` to reload from
the underlying shared [hou.AssetGalleryDataSource](AssetGalleryDataSource.html "Provides an interface to any data source that can be used in association with an asset or snapshot gallery UI."). Call this method
after manipulating the data source returned by
[hou.ui.sharedAssetGalleryDataSource](ui/sharedAssetGalleryDataSource.html) to refresh the asset browsers.

Forces all asset gallery browsers spcified by gallery\_name to reload from
the underlying shared hou.AssetGalleryDataSource.

---

# hou.uiEventReason

_Kind: unknown_



[hou](index.html)

# hou.uiEventReason module

Values representing reasons Houdini generated a particular UI event.

Calling [hou.UIEvent.reason](UIEvent.html#reason) returns one of the following values.

## Values 

`hou.uiEventReason.Picked`

Quick mouse click without dragging.

`hou.uiEventReason.Start`

Left mouse button pressed (mouse down)

`hou.uiEventReason.Active`

Mouse dragged with the left mouse button down.

`hou.uiEventReason.Changed`

Left mouse button released (mouse up).

`hou.uiEventReason.Located`

Mouse pointer hovered over something in the interface. In a viewer state, this is the reason associated with mouse moves.

`hou.uiEventReason.ItemsChanged`

Event generated as a change of values in [hou.UIEvent](UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.")

`hou.uiEventReason.New`

Event generated when a UI element was assigned a different value.

`hou.uiEventReason.RangeChanged`

Event generated when a slider or scrollbar has changed.

`hou.uiEventReason.NoReason`

Event was likely explicitly generated.

|  |  |
| --- | --- |
| See also | - [hou.UIEvent.reason](UIEvent.html#reason) |

---

# hou.uiEventValueType

_Kind: unknown_



[hou](index.html)

# hou.uiEventValueType module

Enumerator for UI event value types.

Represents the type of value stored in a [hou.UIEvent](UIEvent.html "Represents a user interface event, such as a mouse press. You can access this object in an event handler to respond to user input.") object.

## Values 

`hou.uiEventValueType.Float`

`float` value type.

`hou.uiEventValueType.FloatArray`

Array of `float` values.

`hou.uiEventValueType.IntArray`

Array of `int` values.

`hou.uiEventValueType.Integer`

`int` value type.

`hou.uiEventValueType.NoType`

`invalid` value type.

`hou.uiEventValueType.String`

`string` value type.

`hou.uiEventValueType.StringArray`

Array of `string` values.

|  |  |
| --- | --- |
| See also | - [hou.UIEvent.valueType](UIEvent.html#valueType) |

---

# hou.undos

_Kind: unknown_



[hou](index.html)

# hou.undos module

## Functions 

`areEnabled()` → `bool`

Returns True is undos are currently enabled.

Returns True is undos are currently enabled.

`disabler()` → [hou.UndosDisabler](UndosDisabler.html "Use this class to disable undos within a Python code block.")

Returns a context manager, within which changes to Houdini will not be added to the undo stack.

For example:

```
with hou.undos.disabler():
    # Move all object nodes 1 unit to the left.
    # This cannot be undone!
    for n in hou.node("/obj").children():
        n.move(hou.Vector2(-1, 0))
```

Returns a context manager, within which changes to Houdini will not be added to the undo stack.

`group(label, editor=None)` → [hou.UndosGroup](UndosGroup.html "Used to group all undos within a Python code block into a single action.")

Returns a context manager, within which all changes to Houdini are recorded as a single action on the undo stack.

For example:

```
with hou.undos.group("Move all nodes to the left"):
    # Move all object nodes 1 unit to the left.
    # This is 
    for n in hou.node("/obj").children():
        n.move(hou.Vector2(-1, 0))
```

This has no effect when run inside parameter callback scripts because
they are already executed within an undo group.

The optional `editor` argument is a [hou.NetworkEditor](NetworkEditor.html "Represents a Network Editor panetab.") object should be used when the undo group is being created as part of executing an action inside a Network View pane that might contain [APEX Nodes](ApexNode.html "Represents an APEX node."). This ensures that edits to the APEX graph are only saved to the current SOP when all operations inside the undo group have been completed.

Returns a context manager, within which all changes to Houdini are recorded as a single action on the undo stack.

`clear()`

Clear all undo and redo information.

Clear all undo and redo information.

`add(undo, label, tag=None)`

Add an undo operation to the undo history. `undo` must be an object
with undo() and redo() methods. The undo() method is executed when the
operation is undone and the redo() method is executed when the operation
is redone.

`label` is a description of the undo operation as it appears in the undo
history.

A [hou.OperationFailed](OperationFailed.html "Generic catch-all exception for various errors in Houdini that don’t have their own dedicated exception classes.") is raised if the `undo` object passed
in does not have an undo() method or a redo() method.

For example, a valid python object passed to this function would look like:

```
class MyUndoClass():

    def __init__(self):
        # ... Initialization ...
        pass

    def undo(self):
        # Add in what needs to be done on undo
        pass

    def redo(self):
        # Add in what needs to be done on redo
        pass
```

Using the above class, a call to this function would look like:

```
foo = MyUndoClass()
hou.undos.add(foo, "My Undo")
```

An optional string tag can also be set for this undo object, which will
allow it to be removed from the undo stack using
[hou.undos.removeUndos](undos.html#removeUndos).

```
foo = MyUndoClass()
hou.undos.add(foo, "My Undo", "myTag")
```

Add an undo operation to the undo history.

`removeUndos(tag)`

Invalidates and removes all undo and redo events that are tagged with `tag`.

```
# Removes all undos with the tag "myTag"
hou.undos.removeUndos("myTag")
```

Invalidates and removes all undo and redo events that are tagged with tag.

`memoryUsage()` → `int`

The current memory used (in bytes) for undos.

The current memory used (in bytes) for undos.

`memoryUsageLimit()` → `int`

The maximum allowed memory usage size (in bytes) for undos.

The maximum allowed memory usage size (in bytes) for undos.

`performUndo()`

Undo the last action.

Undo the last action.

`performRedo()`

Redo the last undoed action.

Redo the last undoed action.

`undoLabels()` → tuple of `str`

Provides a tuple of the undo operations currently on the stack. Note that
the first item (ie. undoLabels()[/hom/hou/0.html](0.html)) is the next operation that will be
undone.

Provides a tuple of the undo operations currently on the stack.

`redoLabels()` → tuple of `str`

Provides a tuple of the redo operations currently on the stack. Note that
the first item (ie. redoLabels()[/hom/hou/0.html](0.html)) is the next operation that will be
redone.

Provides a tuple of the redo operations currently on the stack.

---

# hou.valueLadderDataType

_Kind: unknown_



[hou](index.html)

# hou.valueLadderDataType module

Enumeration of the different data types that may be manipulated by a value ladder.

See [hou.ui.openValueLadder](ui.html#openValueLadder).

## Values 

`hou.valueLadderDataType.Float`

The ladder is being used to manipulate a single floating point value.

`hou.valueLadderDataType.Int`

The ladder is being used to manipulate a single integer value.

`hou.valueLadderDataType.FloatArray`

The ladder is being used to manipulate an array of floating point values.

`hou.valueLadderDataType.IntArray`

The ladder is being used to manipulate an array of integer values.

---

# hou.valueLadderType

_Kind: unknown_



[hou](index.html)

# hou.valueLadderType module

Enumeration of the different value ladder types.

See [hou.ui.openValueLadder](ui.html#openValueLadder).

## Values 

`hou.valueLadderType.Generic`

The ladder is being used to manipulate a generic numeric value. The step sizes for this ladder type range from 0.0001 to 100.0.

`hou.valueLadderType.Angle`

The ladder is being used to manipulate a value representing an angle. The step sizes for this ladder type range from 1.0 to 45.0.

---
