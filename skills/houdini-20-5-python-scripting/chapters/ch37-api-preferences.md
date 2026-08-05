# Preferences

# hou.addPreference()

_Kind: unknown_



[hou](index.html)

# hou.addPreference HOM function

Add a user preference.

Add a new user preference stored in the houdini.pref file.

The preference won’t appear in the Preferences user interface as this is meant
for custom Python panels or scripts.

Returns True if the preference was added successfully.
Return False if the preference already existed or if it didn’t start with “custom.”.

`addPreference(name,value)` → `bool`

name

The preference name must start with 'custom.'.

|  |  |
| --- | --- |
| See also | - [hou.getPreference()](getPreference.html) - [hou.setPreference()](setPreference.html) - [hou.removePreference()](removePreference.html) - [hou.getPreferenceNames()](getPreferenceNames.html) - [hou.refreshPreferences()](refreshPreferences.html) |

---

# hou.getPreference()

_Kind: unknown_



[hou](index.html)

# hou.getPreference HOM function

Return a preference value.

`getPreference(name)` → `string`

|  |  |
| --- | --- |
| See also | - [hou.addPreference()](addPreference.html) - [hou.removePreference()](removePreference.html) - [hou.getPreferenceNames()](getPreferenceNames.html) - [hou.setPreference()](setPreference.html) - [hou.refreshPreferences()](refreshPreferences.html) |

---

# hou.getPreferenceNames()

_Kind: unknown_



[hou](index.html)

# hou.getPreferenceNames HOM function

Return all the preference names.

`getPreferenceNames()` → `tuple of strings`

|  |  |
| --- | --- |
| See also | - [hou.getPreference()](getPreference.html) - [hou.setPreference()](setPreference.html) - [hou.addPreference()](addPreference.html) - [hou.refreshPreferences()](refreshPreferences.html) - [hou.removePreference()](removePreference.html) |

---

# hou.refreshPreferences()

_Kind: unknown_



[hou](index.html)

# hou.refreshPreferences HOM function

Refresh all user preferences.

Refresh all user preferences to ensure calls to `hou.getPreference` returns the
current value.

`refreshPreferences()`

|  |  |
| --- | --- |
| See also | - [hou.getPreference()](getPreference.html) - [hou.setPreference()](setPreference.html) - [hou.addPreference()](addPreference.html) - [hou.getPreferenceNames()](getPreferenceNames.html) - [hou.removePreference()](removePreference.html) |

---

# hou.removePreference()

_Kind: unknown_



[hou](index.html)

# hou.removePreference HOM function

Remove a user preference.

Remove a user preference stored in the houdini.pref file.

Returns True if the preference was removed successfully.
Return False if the preference didn’t exist or if it didn’t start with “custom.”.

`removePreference(name)` → `bool`

name

The preference name to remove. It must start with 'custom.'.

|  |  |
| --- | --- |
| See also | - [hou.getPreference()](getPreference.html) - [hou.setPreference()](setPreference.html) - [hou.addPreference()](addPreference.html) - [hou.getPreferenceNames()](getPreferenceNames.html) - [hou.refreshPreferences()](refreshPreferences.html) |

---

# hou.setPreference()

_Kind: unknown_



[hou](index.html)

# hou.setPreference HOM function

Sets a preference given a name and returns true on success.

`setPreference(name, value)` → `bool`

|  |  |
| --- | --- |
| See also | - [hou.addPreference()](addPreference.html) - [hou.removePreference()](removePreference.html) - [hou.getPreference()](getPreference.html) - [hou.getPreferenceNames()](getPreferenceNames.html) - [hou.refreshPreferences()](refreshPreferences.html) |

---
