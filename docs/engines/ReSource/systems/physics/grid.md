---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
---


# Grid

Physics Lookup Tree for pre-Apex ReSource

> `CM_*` is probably short for Clip Model
> This terminology is used in Quake3's source code

> `CM_GRID` holds world bounds & other metadata


## Graphs

```
Grid -> GridCell -> GeoSet -> Primitive
```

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


## Gridcells

> TODO


## GeoSets

> TODO
> a `GeoSet` with a single child indexes it directly

### Straddle Groups

> TODO


## Primitives

> TODO


## Branch Differences

Primitives indexing StaticProps is unique to Titanfall 2


## See Also
 * [Brushes](brushes.md)
 * [TriColl](tricoll.md)
