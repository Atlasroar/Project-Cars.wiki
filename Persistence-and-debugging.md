# Persistence and debugging

## Save evidence

The current DLL contains these serialization markers:

```text
ProjectCars work queue v1
ProjectCars turret v1
ProjectCars dents v1
```

It also contains diagnostics for fitted inventory save/reference failures,
invalid or malformed saved queues, and invalid saved dynamics.
The non-matching PDB includes `cars::Vehicle::save/load`,
`FittingQueue::serialize/load`, `ChassisBody::save/load`, and
`FrameDents::save/load`.

This establishes serialization-related code evidence. It does **not** establish
the exact current save-file layout, field schema, storage location, or
cross-version compatibility. No source or save fixtures are supplied.

The queue help says "Saved queue paused. Select a worker and Resume."
Confirm that behavior after an actual reload, including inventory accounting.

Do not manually invent save fields from symbol names or serialization tags.
Use disposable saves for compatibility experiments.

## Debug UI and error handling

Current binary strings identify `Ctrl+F12` debugging, vehicle/component chest
tools, and explicit disabling of native updates after certain faults.
They also identify failure paths for catalog loading, oil hooks, controls/camera
hooks, native chest creation, track animation, road routing, and ramming queries.

Examples include:

| Diagnostic | What it indicates, without assuming the cause |
| --- | --- |
| `vehicles.catalog missing beside ProjectCars.dll` | Required catalog not found at its expected location |
| `vehicle controls UI/camera hook unavailable` | Input/camera integration not available |
| `Project Cars: oil extraction hooks failed` | Oil integration hook installation failed |
| `Saved queue paused. Select a worker and Resume.` | Restored work is intentionally paused according to help |
| `Animated track skeleton does not match its mesh` | Asset/runtime skeleton contract mismatch |
| `Project Cars: road network unavailable; using terrain routes.` | Road-network path falls back to terrain routing |
| `Vehicle simulation state is invalid. Reload the save before driving.` | Invalid dynamics are rejected rather than safe to continue |

Debug tools can modify a save or inventory. Do not use them casually on a
valuable save, and do not interpret the existence of a recovery tool as a
guarantee that the save is repaired.

## Exception log

The current DLL contains the wide filename `ProjectCars-native-exceptions.log`.
The repository includes a historical log whose entries identify **0.8.2**,
not the current 0.8.16 banner.

Its heading explicitly says **first chance, not proof of a fatal crash**.
The shown entries include a ramming wound-delivery access violation.
Do not infer a current reproducible crash or blame another mod from the stack
alone.

When reporting a problem, include the current DLL hash/banner, game/loader
versions, reproduction steps, fresh relevant log entries, and the surrounding
mod configuration. Redact absolute personal paths and other unnecessary data
before publishing logs.

The uploaded PDB does not match the DLL, so reliable current symbolication
requires a matching PDB for the exact crashing build.

## Reload checks

Verify that installed parts, fuel, occupants, vehicle pose, queued operations,
turret/gunner state, and damage survive a save/reload without duplication or
loss. Check quitting during fitting and world transitions as separate cases.
Historical verification JSON does not cover these live-runtime checks.

## Evidence

- [Current DLL](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/ProjectCars.dll)
- [Historical exception log](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/ProjectCars-native-exceptions.log)
- [Native identity and symbol limits](Native-code-map)
