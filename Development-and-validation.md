# Development and validation

## Editable surfaces

| Surface | Suitable work | Limits |
| --- | --- | --- |
| `vehicles.catalog` | Frame, part, slot, and fuel configuration | Preserve grammar/IDs; verify actual runtime bindings |
| `ProjectCarsControls.ini` | Existing exposed settings | Do not invent undocumented setting names |
| `shaders` | Actual HLSL code | Preserve runtime input/uniform/material contracts |
| `materials` | Material definitions and texture references | Test in the compatible rendering pipeline |
| `assets` JSON | Manifest/documentation updates | Editing a manifest does not automatically change DLL behavior |
| `Project Cars.mod` | FCS database changes | Requires compatible FCS, exact IDs, and live checks |
| Legacy DLL/PDB | Metadata inspection | Original native source/build project is absent; uploaded PDB is non-matching |
| `remake` on `main` | Original catalog/vehicle core and opt-in lifecycle C++ source | Development only; no frame adoption, fitting UI or driving yet |
| Mesh/collision/texture assets | Runtime asset inspection | Original Blender/export/build tools are absent |

The original upload contained no native build, unit-test, or shader-test
harness. New native source/build tooling now exists for the separate remake;
it does not rebuild the old DLL.

## Source-remake development

The [development source on main](https://github.com/Atlasroar/Project-Cars/tree/main/remake)
implements the catalog grammar, validated vehicle/part-stock state, atomic
fitting exchanges, typed fuel accounting, and strictly versioned
`projectcars-remake-vehicle 1` stream serialization. It also contains the
default-disabled observational native lifecycle probe.

On `main`, with the external dependencies prepared as documented in
`remake\README.md`, run from the root:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\remake\build.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\remake\verify-artifacts.ps1
```

The build uses the pinned VC100 x64 Release ABI and matched KenshiLib
headers/import-library/runtime/RVA unit, runs standalone native core checks,
and verifies actual PE imports/exports and DLL/PDB identity. Generated files
stay in ignored `out\remake`; registration examples remain inactive.

**This is not playable and is not live-game verification.** The core's stock
model is not Kenshi inventory, mechanical readiness is not a boarded driver,
and its save stream is not a native game save or legacy-save migration.
The lifecycle probe requires a strict, explicit DLL-local opt-in; rebuilding
does not enable its hooks. Its code gate is complete, but controlled real-host
startup/reset/load/coexistence acceptance remains pending before frame
adoption. No real SDK/plugin was loaded outside Kenshi to simulate a passing
host test. The installed mod and root old-DLL registration remain unchanged.

## Package inspection

Run from the repository root:

```powershell
git status --short
Get-FileHash -LiteralPath 'ProjectCars.dll' -Algorithm SHA256
Get-FileHash -LiteralPath 'ProjectCars.pdb' -Algorithm SHA256
Get-FileHash -LiteralPath 'Project Cars.mod' -Algorithm SHA256
Get-Content -LiteralPath 'RE_Kenshi.json' -Raw | ConvertFrom-Json
Get-Content -LiteralPath 'assets\fcs\bindings.json' -Raw | ConvertFrom-Json
```

PowerShell JSON reading accommodates the included UTF-8 BOM files.
For Python, read those JSON files with `encoding="utf-8-sig"`.

Do not add generated collision caches or new duplicate DLLs as a substitute
for a controlled build/export. The existing archive files were intentionally
preserved by the initial import, not established as a future authoring workflow.

## Verification reports

The shipped JSON includes native readback, collision bounds, DDS checks,
checksums, and FCS preservation reports. Compare the referenced hashes and
asset scope with the files being changed before relying on a report.

Examples of explicit limits:

- Base light-frame verification covers a 69-mesh export, not all later assets.
- Track rig metadata records `runtime_verified: false`.
- Oil content records `runtime_verified: false`.
- Workbench verification records `in_game_tested: false`.
- Earlier FCS report hashes differ from the current mod.

The authoring/verification scripts mentioned in asset READMEs are not included,
so those historical commands cannot be rerun from this repository as-is.

## Live test matrix

All entries below are **required checks, not passed results**. Use a disposable
save with a recorded DLL hash and game/loader/mod configuration.

| Area | Check |
| --- | --- |
| Load | Canonical plugin loads once; missing dependency/catalog errors are visible |
| Craft/build | Research, bench recipes, one-kit consumption, and bare-frame placement |
| Fitting | Compatible installs, conflict removals, inventory-full/missing-supply paths |
| Queue | Pause/resume/clear, prerequisite unqueue rejection, interruption/reload accounting |
| Occupants | Driver/passenger boarding, carried-person placement, safe unload/removal |
| Wheels/tracks | Mutual exclusion, track palette support, animation, steering and terrain |
| Driving/camera | Manual input, selected occupants, Escape, three modes, FOV persistence |
| Routing | Destination commands, roads, blocked approach, terrain fallback |
| Fuel/oil | 5-litre can transaction, capacity/type rejection, pump radius/power/input/storage |
| Headlights | Switching and actual visible illumination in relevant lighting conditions |
| Damage/recovery | Ramming, dents, repair, rollover, occupants removed before recovery |
| Turret | WIP gunner assignment, moving vehicle, combat, removal and reload |
| Save/load | Parts, fuel, pose, queue, occupants, turret and damage without loss/duplication |
| Failure paths | Unsupported hooks/shaders, world changes, disabled updates, fresh logs |

Avoid publishing numerical balance or safety guarantees until the exact
requirement has been checked on the supported live build.

## Missing materials for a rebuildable release

A complete native development release needs the exact C++ source/headers,
build project, dependency/SDK instructions, required generation/build scripts,
matching debug symbols, and release verification for the distributed DLL.
Asset editing additionally needs the relevant licensed authoring sources and
export/cook tools.

The new development DLL has its own source/build tooling and paired symbols.
That does not supply the old DLL's source or complete the pending native
gameplay, live-host and release gates for a source-backed replacement.

GPLv3's corresponding-source requirements and the unidentified V8 audio rights
remain unresolved; see [Licensing](Licensing).

## Wiki maintenance

This wiki is a separate Git repository:

```powershell
git clone https://github.com/Atlasroar/Project-Cars.wiki.git
```

Update evidence links, fingerprints, and status labels when importing a new
binary. Keep claims tied to inspected files or recorded live results rather
than copying stale asset notes as current behavior.
