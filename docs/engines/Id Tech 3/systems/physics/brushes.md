---
tags:
 - stub
branches:
 - id_software.quake3
---


# Brushes

## Graphs

```
Entity -> Model -> Node -> Leaf -> LeafFace -> Face
                               \-> LeafBrush -> Brush
```

```
              /-> Texture  /-> Texture
Model -> Brush -> BrushSide -> Plane
     \-> Face              \-> Face
```

> `Brush`'s indexed `Texture` is just used for the `Contents` flags


## Brushes

> TODO: explain Q3 brush physics
