# Houdini Python Patterns

## Patterns

- **Node creation chain**: `parent.createNode(type, name)` -> set parms -> set inputs -> cook.
- **Parameter evaluation**: `node.parm('name').eval()` for float/int/string; `evalAsString()` for strings.
- **Geometry iteration**: For points/prims/vertices, loop over `geometry().points()` etc., but only write inside a Python SOP.
- **External Python session**: Source `houdini_setup` or set `HFS`/`HHP`, then `import hou`.
- **Viewer state**: Subclass `hou.ViewerStateTemplate`, implement event handlers, register via `hou.ui.registerViewerState`.

## Anti-patterns

- Do not modify geometry from outside a Python SOP; it raises `GeometryPermissionError`.
- Do not forget to release the Houdini license in long-running external scripts; use `hou.releaseLicense()` when done.
- Do not hard-code Houdini Python lib paths; use `HHP` environment variable.

## External Python Integration

```python
if sys.platform == 'win32' and hasattr(os, 'add_dll_directory'):
    os.add_dll_directory(os.path.join(os.environ['HFS'], 'bin'))
import hou
```
