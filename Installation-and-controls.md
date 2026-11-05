# Installation and controls

These instructions describe the package's expected layout and embedded help.
They are not a claim that installation was tested in a running game.

## Requirements

The plugin is a **native Windows x64 DLL**, not a managed .NET assembly.
It is registered through `RE_Kenshi.json`:

```json
{
  "Plugins": ["ProjectCars.dll"]
}
```

Use a compatible Kenshi x64 and RE_Kenshi/KenshiLib environment. The DLL imports
`KenshiLib.dll`, `MyGUIEngine_x64.dll`, `OgreMain_x64.dll`, Windows system libraries,
and `MSVCP100.dll`/`MSVCR100.dll`. The latter identify the Visual C++ 2010 runtime
family; installing .NET is not a substitute. Exact supported game and loader
versions are not specified by the uploaded source material.

Do not download substitute DLLs from untrusted DLL-download sites.

## Mod layout

Put the repository's package contents directly in the mod directory, for example:

```text
C:\Path\To\Kenshi\mods\Project Cars\
    Project Cars.mod
    ProjectCars.dll
    RE_Kenshi.json
    ProjectCarsControls.ini
    vehicles.catalog
    assets\
    audio\
    icons\
    materials\
    meshes\
    shaders\
    Textures\
```

Enable the canonical `Project Cars.mod` in the mod list and follow the installed
RE_Kenshi plugin-loading procedure. Keep `vehicles.catalog` beside
`ProjectCars.dll`; the DLL has an explicit missing-catalog diagnostic.

The repository preserves duplicate `(2)` files and older DLL backups.
**Do not enable both mod databases or register the duplicate DLL.** The supplied
plugin JSON registers only the canonical DLL.

Do not flatten directories. Embedded asset references depend on the existing
mod folder structure. See [Assets and rendering](Assets-and-rendering) for
path-case portability concerns.

## Controls evidenced by the DLL

| Action | Embedded help or input label |
| --- | --- |
| Cycle manual-driving camera | `V`: Standard / Follow / First Person |
| Leave manual driving | `Escape` |
| Release first-person mouse look | Middle mouse |
| Clear a key binding | `Delete` in the binding UI |
| Cancel key capture | `Escape` |
| Open/close the debug menu | `Ctrl+F12`; debug help also identifies `Escape` to close |
| Accelerate, brake/reverse, steer | Configurable manual-driving actions |
| Engine, get out, headlights | Configurable vehicle actions; help says they affect selected occupants |

The default movement-key assignments are not established by the included INI;
do not assume a particular WASD mapping. Inspect the controls UI in the installed
build. The DLL identifies it as "Project Cars controls."

## First-person FOV

The supplied configuration is:

```ini
[Graphics]
FirstPersonVehicleFOV=75
```

The binary contains a first-person FOV setting and errors for failed FOV/key
binding saves. If changes do not persist, inspect directory write permissions
and the current game log instead of assuming success.

## First smoke check

Use a disposable save. Check plugin loading, research/workbench availability,
bare-frame construction, and the vehicle context menu before attempting combat.
If the UI or camera hooks are unavailable, the DLL has an explicit diagnostic.
See [Development and validation](Development-and-validation) for the full matrix.

## Evidence

- [Plugin registration](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/RE_Kenshi.json)
- [Control configuration](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/ProjectCarsControls.ini)
- [Native dependency and symbol notes](Native-code-map)
