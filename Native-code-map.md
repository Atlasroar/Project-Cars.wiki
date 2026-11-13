# Native code map

## What is actually available

The repository contains `ProjectCars.dll` and `ProjectCars.pdb`, not the native
C++ source, headers, solution/project files, or build scripts.
The DLL is PE32+ for machine `0x8664` (Windows x64), with no managed CLI header.
It is not a .NET assembly.

The PDB is a Microsoft C/C++ MSF 7.00 database. Its GUID **does not match** the
DLL's RSDS debug identity:

| Debug identity, raw on-disk bytes | Value |
| --- | --- |
| DLL GUID bytes | `7b17f0059e095340addc8837fccabae4` |
| PDB GUID bytes | `954f56cf61b47649bcd64ae46c5af0ad` |
| DLL/PDB age | Both 1 |

Do not use this PDB to assert exact current function addresses or confidently
symbolicate crashes from the supplied DLL.

## Current DLL surface

The DLL exports:

```text
?startPlugin@@YAXXZ
```

This is the MSVC-decorated `void startPlugin()` entry point. `RE_Kenshi.json`
registers `ProjectCars.dll`.

Direct imports are:

```text
KenshiLib.dll
MyGUIEngine_x64.dll
OgreMain_x64.dll
KERNEL32.dll
USER32.dll
WINMM.dll
MSVCP100.dll
MSVCR100.dll
```

The library names identify native integration/UI/rendering dependencies and
the Visual C++ 2010 runtime family. They do not establish the exact supported
SDK version or a compatible rebuild toolchain.

## Symbol-derived module map

**Every row below comes from the non-matching PDB**, not a verified source tree
or current-DLL call graph. Object-module names and selected procedure names were
read from its DBI module/symbol records. Compiler and standard-library modules
are omitted from this project map.

| Object module | Selected names in its PDB records | Architectural evidence |
| --- | --- | --- |
| `ProjectCars.obj` | `startPlugin`, `loadCatalog` | Plugin startup and catalog loading |
| `NativeRuntime.obj` | `cars::installNativeRuntime`, `cars::observeConstruction`, `cars::parseVehicleAction`, `cars::VehicleCameraState` | Game hooks, interaction dispatch, input/camera state |
| `VehicleWorkshop.obj` | `cars::showWorkshop`, `cars::updateWorkshop`, `cars::takeWorkshopRequest` | Workshop UI and request handoff |
| `VehicleDebug.obj` | `cars::showVehicleDebug`, `cars::takeVehicleDebugRequest` | Debug UI and request handoff |
| `FittingRuntime.obj` | `cars::FittingQueue`, `cars::ChassisBody`, `cars::RoadJourney`, `cars::TreadTrail`, `cars::VehicleAudio` | Fitting, simulation, routing, rendering/audio integration |
| `OilProduction.obj` | `cars::OilDeposits::canPump`, `cars::installOilProduction`, `cars::resetOilDeposits` | Deposit tracking and production hooks |
| `WorkshopModel.obj` | `cars::workshopSlots`, `cars::workshopAccepts`, `cars::workshopConflict` | Mount layout and compatibility helpers |
| `Catalog.obj` | `cars::Catalog::load`, `validate`, `frameForBuilding`, `validToken`, `finiteNumber` | Catalog parsing, validation, building lookup |
| `Vehicle.obj` | `cars::Vehicle::readiness`, `install`, `remove`, `sit`, `refuel`, `drive` | Vehicle state and operations |
| `Persistence.obj` | `cars::Vehicle::save`, `cars::Vehicle::load` | Core serialization |

The symbol names suggest a separation between data/model operations, GUI
requests, and native world integration. That is a useful reading map, not
proof of exact current control flow.

Additional PDB types include `FittingWork`, `FrameDents`, `CollisionQueryMask`,
`RoadNetwork`, `VehicleSoundMixer`, `VehicleWave`, `TrackLoop`, and `WheelGroundContact`.
These names do not disclose formulas, ownership rules, or thread-safety.

## Editable code in this repository

The real source code included in the upload is the HLSL under `shaders`.
Material scripts and the text catalog are also editable configuration.
The binary mod must be edited through FCS.

Recovered original 0.8.19 C++ source and build commands are now preserved under
[`original`](https://github.com/Atlasroar/Project-Cars/tree/main/original);
see [Development and validation](Development-and-validation). This historical
PDB map remains a non-matching-build map, not a verified call graph for the
recovered revision or proof of packaged-binary Corresponding Source.

## Reproducing basic inspection

With the Visual Studio native tools available:

```powershell
dumpbin /headers ProjectCars.dll
dumpbin /dependents ProjectCars.dll
dumpbin /exports ProjectCars.dll
```

With LLVM's PDB utility installed separately:

```powershell
llvm-pdbutil dump -summary -modules ProjectCars.pdb
llvm-pdbutil dump -symbols ProjectCars.pdb
```

These are inspection examples, not build commands; those tools are not shipped
with this mod. Compare the DLL CodeView and PDB identity before using symbols.
Do not execute an unknown plugin merely to inspect its metadata.

## Snapshot fingerprints

| File | SHA-256 |
| --- | --- |
| `ProjectCars.dll` | `a63cb1eb03c0e8bb9b7a2bb2b53e947d03af4f292bb09bd53aafd015373923d2` |
| `ProjectCars.pdb` | `59f8b912bd44e4e554f50b03d2003ea59957b50327a62a86389751d510833c55` |
| `Project Cars.mod` | `1c28f74790a87c7bf5f16f0003899c08c3bb916ffa8a039e73021f8ac6c9006c` |
| `vehicles.catalog` | `a0fa2f038b3a73bc026b6701af0ca72eceb3d691970e2505a8e0b0970d1b2bd5` |

These fingerprints identify the inspected import. They are not endorsements
of binary safety or release completeness.

See [Development and validation](Development-and-validation) and
[Licensing](Licensing).
