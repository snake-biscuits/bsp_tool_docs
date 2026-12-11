---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
---


# TriColl

Short for Triangle Collision.
Used for patches & displacements.

Also models converted to `.bsp` geo (Like Quake 3 Triangle Soups)


## Graphs

```
             /-> TextureData
            /--> Vertices
TricollHeader -> TricollTriangle -> Vertices
            \--> TricollNode -?> TricollNode / ???
             \-> TricollBevelIndices? -?> ?
```

```
TricollBevelStarts is parallel w/ TricollTriangles
```

## Node Tree

> TODO: royalblue `mp_glitch` screenshots from discord

## Bevels

> TODO: bitcrushing


## See Also
 * Displacements
 * Static Prop Physics
 * Id Tech 3: Triangle Soup
