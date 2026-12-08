---
tags:
 - stub
branches:
 - id_software.quake
 - id_software.quake64
 - raven.hexen2
---

# Entities
```
Entity -> Model -> Node -> Leaf -> LeafFace -> Face
               \-> ClipNode -> Plane
```


# Vistree

```
Visibility -> Node -> Leaf -> LeafFace -> Face
                  \-> Plane
```


# Faces

```
    /-> TextureInfo -> MipTextures -> MipTexture
Face -> SurfEdge -> Edge -> Vertex
   \--> Lightmap
    \-> Plane
```

## MipTextures
> embedded `.wad`

## SurfEdges
> will return in [Source Engine]()
