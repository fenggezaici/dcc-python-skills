# File I/O

# hou.fileReferences()

_Kind: unknown_



[hou](index.html)

# hou.fileReferences HOM function

`fileReferences(project_dir_variable='HIP', include_all_refs=true)` → `tuple` of [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") and `str` tuples

Returns a sequence of tuples representing *all* references to external files (such as textures, geometry files, and asset libraries) in the current scene.

The first item in each tuple is a [hou.Parm](Parm.html "A parameter in a node.  Each parameter has a unique name within its node
and exists inside a parameter tuple.") object representing the parameter containing the file reference, and the second item is the path string. (The second item is a convenience; you can get the same string by calling `Parm.unexpandedString()`.)

This can be useful when “preflighting”, to check that there are no references to files outside `$HIP`.

```
import os

hipdir = os.environ["HIP"]

for parm, path in hou.fileReferences():
    # Assume you have a function to check if one path is the descendant
    # of another path
    if not is_inside(hipdir, path):
        print("Problem: path %s is not inside the project dir %s" % (path, hipdir)
```

(The sequence does not include default images and geometry files from inside Houdini’s install location, for example `default.bgeo` in a [![](../../icons/COMMON/file.svg)File SOP](../../nodes/sop/file.html "Reads, writes, or caches geometry on disk.").)

`project_dir_variable`

You can specify the name of an environment variable. If an asset path starts with the variable, it will be replaced with a variable reference in the path string returned by this function.

For example, if `$JOB` is `/mnt/projects/` and an asset is in `/mnt/projects/tool.hda`, if you call `hou.fileReferences("JOB")`, it will return the path as `$JOB/tool.hda`.

`include_all_refs`

If this is True, then the function will return all the file references.
If this is False, then the function will return only the selected file references.

---

# hou.findDirectories()

_Kind: unknown_



[hou](index.html)

# hou.findDirectories HOM function

Search the Houdini path for the specified directory, returning a tuple of
all the matches. The directory name specified should be relative to the
Houdini directory.

`findDirectories(directory_name)` → tuple of strings

If the directory cannot be found in the Houdini path, OperationFailed is
raised.

|  |  |
| --- | --- |
| See also | - [hou.findDirectory()](findDirectory.html) - [hou.findFile()](findFile.html) - [hou.findFiles()](findFiles.html) - [hou.houdiniPath()](houdiniPath.html) |

---

# hou.findDirectory()

_Kind: unknown_



[hou](index.html)

# hou.findDirectory HOM function

Search the Houdini path for a specified directory, returning the first
match found. The directory name specified should be relative to the Houdini
directory.

`findDirectory(directory_name)` → string

If the directory cannot be found in the Houdini path, OperationFailed is
raised.

|  |  |
| --- | --- |
| See also | - [hou.findDirectories()](findDirectories.html) - [hou.findFile()](findFile.html) - [hou.findFiles()](findFiles.html) - [hou.houdiniPath()](houdiniPath.html) |

---

# hou.findFile()

_Kind: unknown_



[hou](index.html)

# hou.findFile HOM function

Search the Houdini path for a specified file, returning the first match
found. The filename specified should be relative to the Houdini directory.

`findFile(file_name)` → string

If the file cannot be found in the Houdini path, OperationFailed is raised.
Directories are not found, for directories use [hou.findDirectory()](findDirectory.html "Search the Houdini path for a specified directory, returning the first
match found. The directory name specified should be relative to the Houdini
directory.")
instead.

---

# hou.findFiles()

_Kind: unknown_



[hou](index.html)

# hou.findFiles HOM function

Search the Houdini path for the specified file, returning a tuple of all
the matches. The filename specified should be relative to the Houdini
directory.

`findFiles(file_name)` → tuple of strings

If the file cannot be found on the Houdini path, OperationFailed is raised.
Directories are not found, for directories use [hou.findDirectories()](findDirectories.html "Search the Houdini path for the specified directory, returning a tuple of
all the matches.  The directory name specified should be relative to the
Houdini directory.")
instead.

|  |  |
| --- | --- |
| See also | - [hou.findFile()](findFile.html) - [hou.findDirectory()](findDirectory.html) - [hou.findDirectories()](findDirectories.html) - [hou.houdiniPath()](houdiniPath.html) |

---

# hou.findFilesWithExtension()

_Kind: unknown_



[hou](index.html)

# hou.findFilesWithExtension HOM function

Search the Houdini path for files with a particular extension,
returning a tuple of all the matches. A subdirectory can also be optionally
provided which is appended to each entry in the Houdini path before looking
for files.

`findFilesWithExtension(file_extension, subdirectory = None)` → tuple of strings

Directories are not returned by this method.

|  |  |
| --- | --- |
| See also | - [hou.findFile()](findFile.html) - [hou.findDirectory()](findDirectory.html) - [hou.findDirectories()](findDirectories.html) - [hou.houdiniPath()](houdiniPath.html) |

---

# hou.homeHoudiniDirectory()

_Kind: unknown_



[hou](index.html)

# hou.homeHoudiniDirectory HOM function

Return the path to the Houdini directory in your $HOME directory.

`homeHoudiniDirectory()` → str

Return the directory in your `$HOME` directory where Houdini stores user-specific
settings. On many platforms, this directory is `$HOME/houdiniX.Y`, where `X`
is the Houdini major version and `Y` is the minor version. Note that on the
Mac, though, this directory might be in a different location.

See [hou.houdiniPath()](houdiniPath.html "Return the contents of the Houdini path as a tuple of strings.") for more information about how Houdini searches for
files.

|  |  |
| --- | --- |
| See also | - [hou.houdiniPath()](houdiniPath.html) - [hou.applicationVersion()](applicationVersion.html) - [hou.findFile()](findFile.html) - [hou.findFiles()](findFiles.html) - [hou.findDirectory()](findDirectory.html) - [hou.findDirectories()](findDirectories.html) |

---

# hou.houdiniPath()

_Kind: unknown_



[hou](index.html)

# hou.houdiniPath HOM function

Return the contents of the Houdini path as a tuple of strings.

`houdiniPath(path_variable = None)` → tuple of strings

This method returns an ordered list of path components of the Houdini Path.
The Houdini Path is used when searching for various files like otls, shelf
tools, preferences, desktops, icons, etc. By adjusting the `HOUDINI_PATH`
environment variable, you can add entries to the path that are specific to the
current user, job, or studio.

By default the components of the HOUDINI\_PATH variable are returned. If the
path\_variable passed in refers to another well-known Houdini path, the
components of that search path are returned instead. For example
`houdiniPath("HOUDINI_OTLSCAN_PATH")`

See the output of `hconfig -ap` for more information on the current paths and
their values.

|  |  |
| --- | --- |
| See also | - [hou.findFile()](findFile.html) - [hou.findFiles()](findFiles.html) - [hou.findDirectory()](findDirectory.html) - [hou.findDirectories()](findDirectories.html) |

---

# hou.loadCPIODataFromString()

_Kind: unknown_



[hou](index.html)

# hou.loadCPIODataFromString HOM function

Given a binary string containing data in CPIO data
format, decode the data and return a sequence of (name, value) pairs
representing the data.

`loadCPIODataFromString(data)` → `tuple` of `(str, str)`

CPIO data format stores an ordered sequence of (name, value) pairs. The same
name may occur multiple times. Is most commonly used to store hip files and
contents sections inside assets. The other common file format used in Houdini
is index file format.

The `data` must be a `bytes` object in Python 3 and a `str` object in Python 2.
See [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more information.

If the data is not in CPIO data format, this function returns an empty
tuple.

The inverse of this function is [hou.saveCPIODataToString()](saveCPIODataToString.html "Given a sequence of (name, value) string tuples, encode that data into a
string in CPIO format.").

|  |  |
| --- | --- |
| See also | - [hou.saveCPIODataToString()](saveCPIODataToString.html) - [hou.loadIndexDataFromString()](loadIndexDataFromString.html) - [hou.saveIndexDataToString()](saveIndexDataToString.html) |

---

# hou.loadIndexDataFromFile()

_Kind: unknown_



[hou](index.html)

# hou.loadIndexDataFromFile HOM function

Given a file containing data in index data format, decode the data
and return a dictionary representing the data.

`loadIndexDataFromFile(file_path) -> dict`

This function could be implemented as follows:

```
def loadIndexDataFromFile(file_path):
    hou.loadIndexDataFromString(hou.readFile(file_path))
```

See [hou.loadIndexDataFromString()](loadIndexDataFromString.html "Given a binary string containing data in index data
format, decode the data and return a dictionary representing the data.") for more details.

|  |  |
| --- | --- |
| See also | - [hou.saveIndexDataToFile()](saveIndexDataToFile.html) - [hou.loadIndexDataFromString()](loadIndexDataFromString.html) - [hou.saveIndexDataToString()](saveIndexDataToString.html) |

---

# hou.loadIndexDataFromString()

_Kind: unknown_



[hou](index.html)

# hou.loadIndexDataFromString HOM function

Given a binary string containing data in index data
format, decode the data and return a dictionary representing the data.

`loadIndexDataFromString(data) -> dict`

Index data format stores an unordered mapping of (key, value) pairs where keys
are `str` objects and the values are `str` objects or binary
strings. Binary strings are `str` objects in Python 2 and `bytes` objects in Python 3 (see [HOM binary data](../binary_data.html "How to get binary data from the HOM API in Python 3.") for more information). Is used to store otl files and asset definition
sections, preset files, icon archives, and other files in Houdini. The other
common file format used in Houdini is CPIO.

If the data is not in index data format, this function returns an empty
dictionary.

The inverse of this function is [hou.saveIndexDataToString()](saveIndexDataToString.html "Given a dictionary mapping strings to strings, encode that data into a
string in index data format.").

|  |  |
| --- | --- |
| See also | - [hou.saveIndexDataToString()](saveIndexDataToString.html) - [hou.loadIndexDataFromFile()](loadIndexDataFromFile.html) - [hou.saveIndexDataToFile()](saveIndexDataToFile.html) - [hou.loadCPIODataFromString()](loadCPIODataFromString.html) - [hou.saveCPIODataToString()](saveCPIODataToString.html) |

---

# hou.readBinaryFile()

_Kind: unknown_



[hou](index.html)

# hou.readBinaryFile HOM function

Read a binary file, returning the contents in a `bytes` object. Supports regular files,
opdef: and oplib: paths, and http URLs.

`readBinaryFile(file_path)` → `bytes`

Only available in Python 3.

Opdef paths can be specified with the string `opdef:/node?section`
(e.g. `opdef:/Object/subnet1?my_section`). Oplib paths can be specified with
`oplib:/operator?operator` (e.g. `oplib:/Cop2/grain?Cop2/grain`).

If the file does not exist or an error occurs while reading, this function
raises hou.OperationFailed.

---

# hou.readFile()

_Kind: unknown_



[hou](index.html)

# hou.readFile HOM function

Read a file, returning the contents in a string. Supports regular files,
opdef: and oplib: paths, and http URLs.

`readFile(file_path)` → `str`

Opdef paths can be specified with the string `opdef:/node?section`
(e.g. `opdef:/Object/subnet1?my_section`). Oplib paths can be specified with
`oplib:/operator?operator` (e.g. `oplib:/Cop2/grain?Cop2/grain`).

If the file does not exist or an error occurs while reading, this function
raises hou.OperationFailed.

---

# hou.saveCPIODataToString()

_Kind: unknown_



[hou](index.html)

# hou.saveCPIODataToString HOM function

Given a sequence of (name, value) string tuples, encode that data into a
string in CPIO format.

`saveCPIODataToString(data_tuples) -> str`

The inverse of this function is [hou.loadCPIODataFromString()](loadCPIODataFromString.html "Given a binary string containing data in CPIO data
format, decode the data and return a sequence of (name, value) pairs
representing the data."). See it for
more information about CPIO data format.

|  |  |
| --- | --- |
| See also | - [hou.loadCPIODataFromString()](loadCPIODataFromString.html) |

---

# hou.saveIndexDataToFile()

_Kind: unknown_



[hou](index.html)

# hou.saveIndexDataToFile HOM function

Given a dictionary mapping strings to strings, encode that data in index
data format and save it into a file.

`saveIndexDataToFile(file_path, index_data)`

This function could be implemented as follows:

```
def saveIndexDataToFile(file_path, index_data):
    with open(file_path, "wb") as open_file:
        open_file.write(hou.saveIndexDataToString(index_data))
```

See [hou.loadIndexDataFromString()](loadIndexDataFromString.html "Given a binary string containing data in index data
format, decode the data and return a dictionary representing the data.") for more details.

|  |  |
| --- | --- |
| See also | - [hou.loadIndexDataFromFile()](loadIndexDataFromFile.html) - [hou.loadIndexDataFromString()](loadIndexDataFromString.html) - [hou.saveIndexDataToString()](saveIndexDataToString.html) |

---

# hou.saveIndexDataToString()

_Kind: unknown_



[hou](index.html)

# hou.saveIndexDataToString HOM function

Given a dictionary mapping strings to strings, encode that data into a
string in index data format.

`saveIndexDataToString(data_dict) -> str`

The inverse of this function is [hou.loadIndexDataFromString()](loadIndexDataFromString.html "Given a binary string containing data in index data
format, decode the data and return a dictionary representing the data."). See it for
more information about index data format.

|  |  |
| --- | --- |
| See also | - [hou.loadIndexDataFromString()](loadIndexDataFromString.html) - [hou.loadIndexDataFromFile()](loadIndexDataFromFile.html) - [hou.saveIndexDataToFile()](saveIndexDataToFile.html) |

---
