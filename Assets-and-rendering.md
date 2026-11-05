# Assets and rendering

## Modular light frame

The current light-frame manifest contains **74 asset entries**, including armor
group alternatives and later expansion parts. On disk, canonical module files
include 23 meshes: 21 module meshes with collision XML and two animated-track
mesh variants. There are also 43 individual armor meshes and ten armor-group
meshes.

The base verification's 69 meshes/129 cooked hulls describes an earlier package.
Do not count its report as verification of all later assets.

Each mesh uses pivot-relative geometry. Place it at its `pivot_kenshi` under the
vehicle root rather than putting every component at zero.

The manifest states:

```text
Authoring: Blender +X forward, +Y left, +Z up
Native:    x = Blender x, y = Blender z, z = -Blender y
Scale:     current authoring scale preserved; scale_applied = 1.0
```

The native mesh adapter performs its axis conversion. Cooked collision data is
Blender Z-up, and Kenshi's loader converts it to Y-up once. Do not apply a second
conversion or guess a new scale from an older handoff.

## Materials and textures

`materials\PC_Light.material` defines `PC_Light_Atlas : StaticObject` with:

| Texture | Meaning in the notes |
| --- | --- |
| `PC_Light_Atlas_D.dds` | Diffuse RGB; gloss in alpha |
| `PC_Light_Atlas_N.dds` | Normal map |
| `PC_Light_Atlas_M.dds` | Metalness map |

The base atlas notes describe 4096 x 2048 BC3 DDS images with mipmaps.
Inventory material uses a separate item mask with metalness in blue and
recoloring channels disabled.

Use remapped atlas meshes with their atlas. Simply assigning the atlas to the
legacy `meshes\small frame\Frame_Light.mesh` does not remap its UVs.
One shared material does not guarantee one draw call.

The repository directory is **`Textures`**, but some metadata refers to
`textures`. This is generally tolerated on Windows and can fail on
case-sensitive systems. This documentation preserves the import rather than
silently renaming paths or changing binary FCS references.

## Collision and armor visibility

Cooked XML is the authored collision evidence. The import also contains existing
`.bin` caches; they are preserved runtime/archive material, not proof of a
reproducible collision-authoring pipeline.

Use armor groups **or** their individual members, not both. Group submesh names
allow plate-level visibility control. Wheel armor must follow its owning wheel.
The notes describe compound convex shapes rather than detailed tube
triangle-mesh collision, and advise attaching installed shapes to the vehicle
rather than independently simulating every plate.

Actual collision filtering, fit, handling, and debris behavior require runtime
checks. A stored checksum does not validate an in-game collision.

## Expansion and tracks

The expansion manifest adds left/right tracks, front/rear prisoner poles,
and a rear cage. Track rigs describe **73 bones** and **60 links per side**.
Their native bone palettes are split; the HLSL uses a 60-matrix palette per draw,
not an assumption that the entire rig has only 60 bones.

Track metadata explicitly records `runtime_verified: false`.
The DLL contains diagnostics for unsupported shaders, inaccessible skeleton
accessors, and mesh/skeleton mismatch. See [Shaders](Shaders).

The mounted crossbow references game content and remains WIP. Do not assume a
complete mod-owned turret asset/authoring package is supplied.

## Workbench and oil assets

The workbench verification records 18,756 triangles, one submesh/material,
six convex collision hulls, and three 2048 x 2048 maps.
It explicitly says `in_game_tested: false`.

The notes' suggested worker point is an authoring reference, not an automatically
configured FCS use animation. Oil jack/processor visuals depend on game-installed
mining assets; see [Fuel and oil](Fuel-and-oil).

## Audio

`audio\v8` contains 25 canonical WAV files: engine transitions/loops, skids,
impacts, and rollovers. The manifest describes mono 44.1 kHz, 16-bit samples,
gain processing, and loop/edge fades.

The current DLL includes sample names. Audio mixer/types appear in the
non-matching PDB, but their precise current implementation is not recoverable
from the uploaded source.

**Author and license are `null` in the manifest.** This is a release-rights gap,
not a GPL grant. See [Licensing](Licensing).

## Missing authoring tools

Existing notes refer to Blender files, exporters, verification scripts, and
publish scripts outside the mod package. Those files are not in this repository.
Treat their names as historical workflow references, not runnable commands.

## Evidence

- [Light-frame manifest](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/light_frame/manifest.json)
- [Asset workflow notes](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/light_frame/README.md)
- [Track rig](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/light_frame/track_rig.json)
- [Workbench verification](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/vehicle_workbench/verification.json)
- [Audio manifest](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/audio/v8/manifest.json)
