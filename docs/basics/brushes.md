# Brushes

Brushes are the building blocks of most[^apex] `.bsp` levels.  
Most geometry in Quake-based game engines is constructed with brushes.


## Specifics

A *brush* is a collection of *planes* which describe a convex space.

Intersections between these *planes* can be used to construct *faces*.

> Faces may also be refered to as "polygons", "ngons" or "windings"

Mathematically, *planes* define "half-spaces"[^hs].
This makes dividing space into a binary tree trivial.

With each brush being convex, a point "behind" all a brush's planes is guaranteed to be "inside" that brush.
The inverse is also true.

Due to these properties, *brushes* are well suited to the construction of [Binary Space Partitions](./bsp.md).


## See Also

 * VDC: [Brush](https://developer.valvesoftware.com/wiki/Brush)
 * VDC: [Level Design Overview](https://developer.valvesoftware.com/wiki/Level_Design_Overview)
 * Wikipedia: [Brush (Video Games)](https://en.wikipedia.org/wiki/Brush_(video_games))
 * Wikipedia: [Constructive Solid Geometry](https://en.wikipedia.org/wiki/Constructive_solid_geometry)
 * Wikipedia: [Convex Set](https://en.wikipedia.org/wiki/Convex_set)


[^apex]: Apex Legends is almost entirely mesh-based.
[^hs]: Wikipedia: [Half-Space (Geometry)](https://en.wikipedia.org/wiki/Half-space_(geometry))
