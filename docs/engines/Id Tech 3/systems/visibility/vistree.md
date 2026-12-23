---
tags:
 - stub
branches:
 - id_software.qfusion
 - id_software.quake3
---


# Vistree

## Graphs

```
Visibility -> Node -> Leaf -> LeafFace -> Face
                  \-> Plane
```


## Visclusters

> TODO: confirm for Quake 3

Unlike in [Quake](../../../Quake/systems/visibility/vistree.md), VIS calculations are done with clusters.

Visclusters are groups of Visleaves which generally share a PVS.


## See Also
 * VDC: [`func_viscluster`](https://developer.valvesoftware.com/wiki/Func_viscluster)
