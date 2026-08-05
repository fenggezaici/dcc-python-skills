# Houdini Python Patterns

## Scene Automation

```python
import hou

obj = hou.node('/obj')
geo = obj.createNode('geo', 'my_geo')
box = geo.createNode('box')
box.parm('size').set(2)
box.setDisplayFlag(True)
box.setRenderFlag(True)
```

## Geometry Processing in Python SOP

```python
import hou

geo = hou.pwd().geometry()
for pt in geo.points():
    pos = pt.position()
    pt.setPosition(hou.Vector3(pos.x(), pos.y() + 1.0, pos.z()))
```

## Parameter Expressions in Python

```python
# In a parameter expression, use:
hou.pwd().parm('tx').eval() * 2
```

## Batch / External Script

```python
import os, sys
sys.path.append(os.path.join(os.environ['HFS'], 'python', 'python3.10libs'))
import hou
```
