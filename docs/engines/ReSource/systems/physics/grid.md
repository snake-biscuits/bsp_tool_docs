---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
---

# Grid

Main Physics Lookup Tree

> `CM_*` is probably short for Clip Model
> This terminology is used in Quake3's source code

> `CM_GRID` holds world bounds & other metadata

```
Grid -> GridCell -> GeoSet -> Primitive
```

> a `GeoSet` with a single child indexes it directly

```
         /-> UniqueContents
Primitive -> .primitive.type
         \-> Brush OR Tricoll OR StaticProp
```

```
GeoSets can contain duplicates (use same .straddle_group)
GeoSets is parallel w/ GeoSet Bounds
Primitives is parallel w/ PrimitiveBounds
PrimitiveBounds & GeoSetBounds use the same "Bounds" type
```
