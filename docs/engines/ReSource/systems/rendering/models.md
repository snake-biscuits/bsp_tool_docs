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


# Models

## Graphs

```
             /-> MaterialSort -> TextureData -> TextureDataStringTable -> TextureDataStringData
Model -> Mesh -> MeshIndex -\-> VertexReservedX -> Vertex
            \--> .flags (VertexReservedX)     \--> VertexNormal
             \-> VertexReservedX               \-> .uv
```

```
MeshBounds & Mesh are parallel
```

> NOTE: `TextureData -> TDST -> TDSD` unchanged since `Source`


## VertexReservedX

> TODO


## Branch Changes
### Apex Legends & Onwards
> TODO: TDST deprecated


## See Also
 * Triangle Soup
