---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
---

# TriColl

Triangle Collision for patches, displacements & models converted to `.bsp` geo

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

> TODO: bitcrushing
