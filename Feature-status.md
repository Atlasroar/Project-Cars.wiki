# Feature status

This table records the historical 0.8.16 package, not current upstream status.
Recovered 0.8.19 source is preserved separately, but matching-binary and
live-game feature acceptance remain unproven; see
[Development and validation](Development-and-validation).

The current DLL's embedded banner is:

```text
Project Cars 0.8.16 moving turret and driver selection fix; build Sep 15 2026 23:48:51
```

This is a binary self-identification, not a release certification. No live
Kenshi test was performed for this documentation.

| Feature | Evidence in this package | Status and limits |
| --- | --- | --- |
| Bare-frame assembly | FCS frame/kit records; DLL workshop and installation labels | Binary-evidenced; game crafting, construction, and persistence need checks |
| Component fitting queue | DLL `Queue install`, `Queue remove`, `Resume`, and queue-save diagnostics | Binary-evidenced; queue edge cases are not live-verified |
| Reusable wheels, seats, and armor | FCS/binding IDs and per-mount visual definitions | Manifest-described; costs, weights, and durability remain provisional |
| Driver and rear passenger interaction | DLL boarding, rear-seat placement, and unload labels | Binary-evidenced; earlier asset notes saying passengers are unimplemented are not a current runtime verdict |
| Prisoner poles and cage | FCS records, expansion assets, and carried-person placement labels | Binary-evidenced/manifest-described; test occupancy and safe unloading |
| Mounted crossbow | DLL `Man turret` and `ProjectCars turret v1`; FCS name includes `[WIP]` | Explicitly work in progress; do not present it as fully validated combat |
| Wheel/track interchange | Track assets and DLL description requiring removal of wheels first | Binary-evidenced; handling and conflict behavior need testing |
| Animated tracks | Skeleton/animated mesh files, HLSL, and DLL animation diagnostics | Source/assets present; native skeleton and shader support can fail |
| Manual driving and camera modes | DLL input help, camera labels, and configurable FOV | Binary-evidenced; input/camera hooks can be unavailable |
| Destination/road driving | DLL route planning and terrain-route fallback messages | Binary-evidenced; no route correctness claim |
| Engine, refueling, and fuel return | Current DLL gasoline-can and 5-litre messages | Binary-evidenced; legacy catalog also declares diesel, without proving current small-frame diesel support |
| Oil collection, pumping, and processing | FCS oil descriptions, DLL hooks, `assets\oil\content.json` | Manifest explicitly says `runtime_verified: false` |
| Headlight switching | DLL toggle binding; mesh and beam-anchor metadata | Binary-evidenced controls and assets; actual illumination still needs an in-game check |
| Ramming, dents, and recovery | DLL wound/dent/recovery diagnostics; PDB physics types | Binary/symbol evidence; historical first-chance exception log is not a current safety guarantee |
| Wheel/track marks and blood pickup | Editable trail shader and native feature/fallback messages | Binary/source-evidenced; unsupported blood contract retains ordinary marks |
| V8 engine/vehicle audio | 25 canonical WAV samples, manifest, DLL sample names | Packaged; author/license are unknown and playback is not live-verified |
| Save/load of fitted state | Queue, dynamics, inventory, dent, and turret diagnostics | Binary-evidenced; recovered 0.8.19 persistence source exists, but matching 0.8.16 serialization/compatibility is unproven |

## Why older notes disagree

The uploaded FCS setup notes report 13 component items, 14 crafts, and 67 visual
records. The current bindings contain **17 component entries and 74 visual
bindings**, including later tracks, prisoner fittings, and a mounted crossbow.
These are manifest counts, not a fresh count of enabled in-game craft entries.

The base light-frame verification describes 69 meshes and 129 cooked hulls;
later expansion and animated-track assets are also present. Its success flags
only describe the recorded export.

The current `Project Cars.mod` SHA-256 is
`1c28f74790a87c7bf5f16f0003899c08c3bb916ffa8a039e73021f8ac6c9006c`.
It differs from the hashes in the earlier FCS verification reports.
Do not apply those reports' record counts or success flags to the current mod
without rechecking it.

## Evidence

- [Current DLL](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/ProjectCars.dll)
- [FCS bindings](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/bindings.json)
- [Earlier FCS verification](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/package-verification.json)
- [Oil content](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/oil/content.json)
