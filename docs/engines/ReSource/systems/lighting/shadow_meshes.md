---
tags:
 - stub
branches:
 - respawn.titanfall
 - respawn.titanfall2
 - respawn.apex_legends
 - respawn.apex_legends50
 - respawn.apex_legends51
 - respawn.apex_legends52
---


# Shadow Meshes

> TODO: get video from northstar discord

## Graphs

```
ShadowMesh -> ShadowMeshIndex -> ShadowMeshOpaqueVertex
          \-> MaterialSort?  \-> ShadowMeshAlphaVertex
```

```
ShadowEnvironment -> ShadowMesh
                 \-> CSMAABBNodes -> CSMObjReferences

ShadowEnvironments are indexed by entities (light_environment(_volume) w/ lightEnvironmentIndex key)
```


## MaterialSort

Likely indexed to get opacity masks.


## ShadowEnvironment

Collection of ShadowMeshes matched to a `light_environment`.
Allows for multiple "suns" in a single map.


## Branch Changes
### Titanfall 2
 + Added Shadow Environments
