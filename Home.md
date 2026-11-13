# Project Cars (Archived)

**This repository and wiki are a historical archive.** The original mod
author, Teirdalin, has returned to the project. Follow the author's
[GitHub repository](https://github.com/Teirdalin/Project-Cars) and
[Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3801477897)
for ongoing development and current releases. This archive is not maintained
as an alternative release.

Project Cars is a Kenshi x64 vehicle mod combining an FCS database, a native
runtime plugin, modular vehicle assets, and editable rendering shaders.

This wiki describes the 764-file package imported in
[`b51293d`](https://github.com/Atlasroar/Project-Cars/commit/b51293d6c15a28081907da2c48bf4f8c4355345b).
The current DLL identifies itself as **0.8.16**, built September 15, 2026.
The original feature documentation was prepared November 5, 2026; the archive
and recovered-source status were updated November 13, 2026.

## Recovered original source

The archive now preserves all 80 upstream files from Teirdalin/Project-Cars
commit `740a9961c2ae47c75013fab5402189abca459354` (0.8.19), with attribution,
source hashes and an isolated pinned VC100 x64 build under
[`original`](https://github.com/Atlasroar/Project-Cars/tree/main/original).
The build succeeded and its DLL/PDB pairing was inspected without loading or
installing the plugin. This does not establish correspondence to the packaged
0.8.16 DLL or live-game acceptance. Sixteen bike/quad meshes, newer FCS
bindings and supporting ABI evidence remain unresolved in this archive.

## Historical independent remake

An original GPLv3-only source remake is now merged into
[`main`](https://github.com/Atlasroar/Project-Cars/tree/main/remake).
It includes a pinned VC100 native build, catalog parser, standalone vehicle
state/fitting/fuel model, strict versioned remake serialization, and a
default-off native lifecycle observation probe. It does not recover the
source for the old DLL or provide live vehicle gameplay yet.
See [Development and validation](Development-and-validation).

These feature pages still describe the archived **0.8.16 package evidence**,
not completed remake functionality. Development source is in `main`, but the
default old-DLL registration and installed mod remain unchanged.

## Start here

| Topic | Page |
| --- | --- |
| What is evidenced, provisional, or unfinished? | [Feature status](Feature-status) |
| Installing the package and using its input settings | [Installation and controls](Installation-and-controls) |
| Assembly, fitting queues, seats, armor, tracks, and turret | [Vehicle workshop](Vehicle-workshop) |
| Frame definitions, component identifiers, and recipes | [Catalog and FCS](Catalog-and-FCS) |
| Refueling and the oil production chain | [Fuel and oil](Fuel-and-oil) |
| Mesh placement, collisions, materials, and audio | [Assets and rendering](Assets-and-rendering) |
| Native plugin dependencies and symbol-derived architecture | [Native code map](Native-code-map) |
| Actual editable HLSL source | [Shaders](Shaders) |
| Save evidence, diagnostics, and debugging | [Persistence and debugging](Persistence-and-debugging) |
| Contribution limits and a verification checklist | [Development and validation](Development-and-validation) |
| GPLv3, binary correspondence, and third-party rights | [Licensing](Licensing) |

## Read the evidence labels

**Binary-evidenced** means the current DLL or FCS binary contains the cited
strings, exports, dependencies, or identifiers. It does not mean a feature was
tested successfully in game.

**Manifest-described** means an included data file or note describes the feature
or configuration. Some of these files predate the current DLL.

**Symbol-derived** means a name was read from the uploaded PDB. That PDB
**does not match the current DLL**, so its module map is supporting evidence
from another build, not a verified call graph for 0.8.16.

**Recorded offline verification** means a shipped report records an earlier
export check. It is not a new test result for this repository.

No feature is labeled live-tested by this wiki.

## Source and license limits

Recovered 0.8.19 C++ source/build tooling is available under `original`;
its correspondence to the packaged 0.8.16 DLL remains unproven.
Asset-authoring scripts and referenced ABI evidence remain absent. The partial
remake is separate original source, not corresponding source for that DLL.
The uploaded legacy PDB is not source and does not match the packaged DLL.

Original Project Cars contributions are declared GPLv3-only, but complete
corresponding source for the native binaries is not supplied. The V8 audio
manifest does not identify an author or license. See [Licensing](Licensing)
before redistributing the package.

The original `(2)` copies remain archived in Git history. `main` now removes
382 byte-identical, unreferenced copies while retaining
canonical assets, backups, caches, and logs. Archive files are not additional
plugins to enable.
