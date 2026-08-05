# Maya Python Command Patterns

## Decision Rules

1. **Need to create or edit scene data?** Use a command in the relevant category (Modeling, Animation, etc.) and check `create` vs `edit` flags.
2. **Need to read existing data?** Use `query=True` (or `q=True`) on the same command.
3. **Need a list of objects?** Use `ls`, `listRelatives`, `listConnections`, `listHistory`.
4. **Need UI?** Use Windows/UILayout commands and event callbacks.
5. **Need performance?** Batch operations, disable construction history, or use OpenMaya API for heavy geometry work.

## Anti-patterns

- Do not rely on `cmds.command()` without checking return type; many return `None` in failure cases.
- Do not hard-code Maya unit assumptions; use `cmds.currentUnit(query=True)` when needed.
- Avoid mixing `maya.cmds` and `pymel` in the same script unless the team standard allows it.

## Common Examples

```python
import maya.cmds as cmds

# Create a cube and edit its subdivisions
cube = cmds.polyCube(name='myCube', subdivisionsWidth=2)[0]
cmds.polyCube(cube, edit=True, subdivisionsHeight=4)

# List selected objects
sel = cmds.ls(selection=True)

# Set keyframe
cmds.setKeyframe(cube, attribute='translateX')
```
