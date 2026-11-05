# Licensing

Project Cars original contributions are declared under **GNU General Public
License version 3 only** (`GPL-3.0-only`).

- [Full GPLv3 license](https://github.com/Atlasroar/Project-Cars/blob/main/LICENSE)
- [Repository licensing scope and unresolved requirements](https://github.com/Atlasroar/Project-Cars/blob/main/LICENSING.md)

## Native source is missing

The upload contains compiled native DLLs and a PDB, but not the C++ source,
headers, build project, or scripts/instructions needed to rebuild the runtime.
The PDB also does not match the current DLL.

A debug-symbol database, a wiki code map, and disassembly are not complete
Corresponding Source. Merely adding GPL text does not fulfill GPLv3's
object-code distribution requirements.

The current repository does not provide a complete native source package or a
compliant source offer. The rights holders must resolve the applicable source
distribution requirements before presenting the binary release as
GPLv3-compliant. See sections 1 and 6 of the license.

## Third-party rights

This declaration does not relicense Kenshi, RE_Kenshi, KenshiLib, Ogre, MyGUI,
Microsoft libraries, or other independent dependencies. Game-installed meshes
and texture references do not grant redistribution rights.

The V8 audio manifest records `author: null` and `license: null`.
The samples' provenance, permission to redistribute, and compatibility with the
intended distribution remain unverified. They are not asserted to be relicensed
or cleared by the Project Cars GPL declaration.

Check other asset provenance as part of release preparation.
Checksums and preserved backup files establish neither copyright ownership nor
license permission.

Retain applicable original notices and licenses. GPLv3 also contains a warranty
disclaimer; this documentation makes no additional warranty.

## Evidence

- [V8 audio provenance manifest](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/audio/v8/manifest.json)
- [Native build/source limits](Native-code-map)
