# Houdini Python Cheatsheet

## Common Snippets

```python
import hou

# Get a node by path
node = hou.node('/obj/geo1/box1')

# Create a node
geo = hou.node('/obj').createNode('geo', 'my_geo')
box = geo.createNode('box', 'my_box')

# Set a parameter
box.parm('size').set(2.0)

# Evaluate a parameter
value = box.parm('size').eval()

# Geometry (inside a Python SOP)
geo = hou.pwd().geometry()
for pt in geo.points():
    pos = pt.position()

# Run from hython / external Python
import sys, os
# os.environ['HHP'] = '.../houdini/pythonX.Ylibs'
# sys.path.append(os.environ['HHP'])
# import hou
```

## Decision Rules

1. **Need to automate a scene?** Use `hou` in hython or a shelf tool.
2. **Need custom geometry processing?** Write a Python SOP.
3. **Need viewport interaction?** Use Python viewer states and handles.
4. **Need to run from a regular Python shell?** Set `HHP`/`HFS` and add the Houdini Python libs path.
5. **Need batch license only?** Set `HOUDINI_SCRIPT_LICENSE=hescape` before importing `hou`.
