# Licensing

Project Cars original contributions are declared under **GNU General Public
License version 3 only** (`GPL-3.0-only`).

- [Full GPLv3 license](https://github.com/Atlasroar/Project-Cars/blob/main/LICENSE)
- [Repository licensing scope and unresolved requirements](https://github.com/Atlasroar/Project-Cars/blob/main/LICENSING.md)

## Recovered source and unproven binary correspondence

The archive now contains recovered upstream 0.8.19 native C++ source, its
GPL-3.0-only license/attribution and an isolated pinned build under
[`original`](https://github.com/Atlasroar/Project-Cars/tree/main/original).
All 80 upstream blobs are preserved at commit
`740a9961c2ae47c75013fab5402189abca459354`. This revision is not proven to
have produced the packaged 0.8.16 DLL; the legacy PDB still does not match it.

A debug-symbol database, a wiki code map, and disassembly are not complete
Corresponding Source. Merely adding GPL text does not fulfill GPLv3's
object-code distribution requirements.

The recovered source does not establish complete Corresponding Source for
the packaged binary or a compliant source offer for that build.
The rights holders must resolve the applicable source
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
