---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
 - respawn.apex_legends
 - respawn.apex_legends50
 - respawn.apex_legends51
 - respawn.apex_legends52
---


# ObjReferences

## Graphs

```
CellAABBNodes -> ObjReferences -> Meshes / StaticProp
             \-> CellAABBNodes
```

```
ObjReferences indices start w/ Model[0] (worldspawn) meshes, then GameLump.sprp.props
ObjReferences & ObjReferenceBounds are parallel
```
