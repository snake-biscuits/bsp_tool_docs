---
tags:
 - stub
branches:
 - id_software.qbism
 - id_software.quake2
 - ion_storm.daikatana
 - ritual.sin
---


# Models

```
Entity -> Model -> Node -> Leaf -> LeafFace -> Face
                               \-> LeafBrush -> Brush
```

## Physics
`ClipModel` has been replaces with `Brushes`


## Rendering

### Faces

```
    /-> Plane
Face -> SurfEdge -> Edge -> Vertex
   \--> TextureInfo
    \-> Lightmap
```
Same as [Quake Engine]()


## Visibility

### AreaPortals

```
Area -> AreaPortal -> Area
                  \-> Portal
```

### Vistree

```
Visibility -> Node -> Leaf -> LeafFace -> Face
                  \-> Plane
```

Viscluster based, also used in [Source Engine]()
