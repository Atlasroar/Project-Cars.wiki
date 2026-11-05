# Shader code

Unlike the native runtime, the track and tread-mark shaders are actual source
files in this repository. The canonical files are `shaders\vehicle_tracks.hlsl`
and `shaders\vehicle_trails.hlsl`; matching `(2)` copies are preserved.

## Animated-track vertex shader

`track_vs` uses a row-major matrix convention and the first blend index to select
a rigid bone transform from `worldMatrix3x4Array[60]`.
The central source operations are:

```hlsl
float3x4 bone=worldMatrix3x4Array[(int)blendIdx.x];
oWorldPos=mul(bone,position);
oPosition=mul(viewProjectionMatrix,float4(oWorldPos,1));oTexCoord=uv*tiling;
oNormal=normalize(mul((float3x3)bone,normal));
oTangent=normalize(mul((float3x3)bone,tangent.xyz));
oBinormal=normalize(cross(oTangent,oNormal))*tangent.w;
```

Each rigid shoe/roller selects one bone, rather than blending several weighted
transforms. The output retains the native deferred-object fragment shader's
world position, normal, tangent/binormal, camera direction, UV, and color
semantics.

The rig metadata describes 73 bones and split per-draw palettes. The shader's
60-entry array is a **palette limit**, not the full skeleton's bone count.
Palette remapping and compatible input vertex declarations must be supplied
by the runtime.

The current DLL references this filename, entry point, and track animation
materials. It also diagnoses unsupported skinning, missing skeleton access,
and mesh/skeleton mismatch. Source presence alone does not prove shader support
on a particular game/rendering configuration.

## Tread-mark fragment shader

`tread_fp` uses a four-component UV payload:

| Component | Meaning |
| --- | --- |
| `uv.x` | Width coordinate |
| `uv.y` | Repeating tread coordinate |
| `uv.z` | Segment birth time |
| `uv.w` | Wheel/belt selector: 0 wheel, 1 belt |

The input color alpha scales intensity; red encodes the blood-coating blend.
Age is calculated from a runtime `trailTime` uniform:

```hlsl
float age=max(0,trailTime-i.uv.z);
float life=1-smoothstep(30,90,age);
```

The lifetime stays at full factor through age 30, fades smoothly from 30 to 90,
and reaches zero at 90. **The time unit depends on the runtime uniform**; the
source alone does not establish seconds.

The shader builds anti-aliased wheel grooves or belt bars/rails from the UVs.
It tapers the side edges and adds a faint disturbed-ground strip:

```hlsl
float pattern=lerp(wheel,belt,step(.5,i.uv.w));
float opacity=edge*(.045+.28*pattern)*i.colour.a*life;
float3 absorption=lerp(float3(1,1,1),float3(.65,2.8,2.65),saturate(i.colour.r));
return float4(saturate(opacity*absorption),opacity);
```

Its comment specifies a `ZERO / ONE_MINUS_SOURCE_COLOUR` absorption blend.
The runtime material must provide that state; the fragment source does not
configure blending by itself.

Blood coating absorbs green/blue more than red. The per-segment payload means
old segments need not be recolored when new marks pick up blood.
The DLL has a fallback message retaining ordinary marks when the native blood
decal contract is unavailable.

## Safe changes and verification

Preserve the entry points, vertex/fragment semantics, palette contract, and
runtime uniform names unless the native runtime is changed too.

Check palette-index bounds, transform conventions, normals/tangents, wheel/belt
selection, age endpoints, unsupported-renderer behavior, and the intended blend
state. There is no shader build/test harness in the uploaded repository; the
native material/game pipeline must be supplied for compilation and live checks.

## Source

- [Track vertex shader](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/shaders/vehicle_tracks.hlsl)
- [Trail fragment shader](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/shaders/vehicle_trails.hlsl)
- [Rig/palette metadata](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/light_frame/track_rig.json)
