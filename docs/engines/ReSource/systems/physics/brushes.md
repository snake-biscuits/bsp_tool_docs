---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
---


# Brushes


## Graphs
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

## Brushes

> TODO: origin-extents + non-axial representation


## Brush Sides

> TODO: properties, texture vectors & planes

> BONUS: decompiling

### Plane Indexing

> TODO: brush plane indexing

> no axial planes

> re-using portal planes


## See Also
 * Basics: [Brushes](red-link) <!-- level design tools -->
 * Quake 2 Engine: [Brushes](../../../Quake 2/systems/physics/brushes.md)
 * Source Engine: [Brushes](../../../Source/systems/physics/brushes.md)
 * VDC: [Brush](https://developer.valvesoftware.com/wiki/Brush)
