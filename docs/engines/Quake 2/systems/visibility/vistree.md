---
tags:
 - stub
branches:
 - id_software.qbism
 - id_software.quake2
 - ion_storm.daikatana
 - ritual.sin
---


# Vistree

## Graphs

```
Visibility -> Node -> Leaf -> LeafFace -> Face
                  \-> Plane
```


## Visclusters

Unlike in [Quake](../../../Quake/systems/visibility/vistree.md), VIS calculations are done with clusters.

Visclusters are groups of Visleaves which generally share a PVS.


## See Also
 * VDC: [`func_viscluster`](https://developer.valvesoftware.com/wiki/Func_viscluster)
