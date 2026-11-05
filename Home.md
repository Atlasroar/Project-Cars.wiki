# Project Cars

Project Cars is a Kenshi x64 vehicle mod combining an FCS database, a native
runtime plugin, modular vehicle assets, and editable rendering shaders.

This wiki describes the 764-file package imported in
[`b51293d`](https://github.com/Atlasroar/Project-Cars/commit/b51293d6c15a28081907da2c48bf4f8c4355345b).
The current DLL identifies itself as **0.8.16**, built September 15, 2026.
Documentation was prepared November 5, 2026.

## Source-backed remake

An original GPLv3-only source remake is now available on the
[vehicle-domain-model development branch](https://github.com/Atlasroar/Project-Cars/tree/atlasroar-vehicle-domain-model/remake).
It includes a pinned VC100 native build, catalog parser, standalone vehicle
state/fitting/fuel model, and strict versioned remake serialization. It does
not recover the source for the old DLL or provide live vehicle gameplay yet.
See [Development and validation](Development-and-validation).

These feature pages still describe the archived **0.8.16 package evidence**,
not completed remake functionality. The installed mod and `main` have not been
replaced by the development runtime.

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
| GPLv3, missing source, and third-party rights | [Licensing](Licensing) |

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

The original DLL's C++ source/build project and asset-authoring scripts remain
absent. The new partial remake is separate original source, not corresponding
source for that DLL. The uploaded PDB is not source; the HLSL shader files are.

Original Project Cars contributions are declared GPLv3-only, but complete
corresponding source for the native binaries is not supplied. The V8 audio
manifest does not identify an author or license. See [Licensing](Licensing)
before redistributing the package.

The original `(2)` copies remain archived in Git history. The development
branches remove 382 byte-identical, unreferenced copies while retaining
canonical assets, backups, caches, and logs. Archive files are not additional
plugins to enable.
