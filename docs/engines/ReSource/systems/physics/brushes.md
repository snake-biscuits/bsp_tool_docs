---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
---

# Brushes

```
     /-> BrushSidePlaneOffset -> Plane
Brush -> BrushSideProperties -> TextureData
     \-> BrushSideTextureVector
```

```
BrushSideProperties is parallel w/ BrushSideTextureVector (one per brushside)
len(BrushSideProperties/TextureVectors) = len(Brushes) * 6 + len(BrushSidePlaneOffsets)
Brush.num_brush_sides (derived) is 6 + Brush.num_plane_offsets
```

> TODO: explain brush plane indexing (no axial planes & portal planes)

> TODO: "see also" links for brushes & brush-based level design
