---
tags:
 - stub
---


# Binary Space Partition

A method of dividing space into a binary "tree".
Lowering *time-complexity* of common calculations perfomed by the game engine.

Sometimes known as BVH-2.


## Mathematical Foundation

> TODO: cite the wikipedia stuff here


## Compilation

Map compilation organises the *planes* of all *brushes* into a *BSP tree*.

Pre-calculating the *BSP tree* allows the engine to "know" certain things about the level, rather than having to do runtime calculations.


## Runtime Lookups

### Vistree

> TODO: bsp tree traversal

### Visleaves

A "leaf" of the *vistree*.
Generally just a list of *faces*, but can be more.

### Potetially Visible Set

Also known as "PVS", this tells the engine which *visleaves* to render.

### Potentially Audible Set

Also knows as "PAS", this lists where sounds might audible from.

Generally constructed from the *PVS* with some bitwise tricks.
Often the *PAS* is just *PVS* for a given leaf combined with the *PVS* of leaves in the *PVS*.


## See Also

 * Wikipedia: [Bounding Volume Heirarchy](https://en.wikipedia.org/wiki/Bounding_volume_hierarchy)
 * Wikipedia: [Binary Space Partitioning](https://en.wikipedia.org/wiki/Binary_space_partitioning)
