# Catalog and FCS

The package has two different data surfaces:

**`Project Cars.mod`** is the canonical binary Forgotten Construction Set
database. Edit it with the compatible FCS, not a text editor.

**`vehicles.catalog`** is an editable text catalog consumed by the runtime.
The DLL explicitly diagnoses a missing catalog beside `ProjectCars.dll`.
The separate JSON bindings describe integration records; their own
`integration` field says they are not automatically consumed by the DLL.
Do not assume editing that JSON changes gameplay.

## Catalog format

The supplied catalog uses:

```text
catalog 1
part small_gas_engine engine gasoline 0 0.002
frame small_frame 30 20 1 20 4 0.8
slot small_frame seat_driver basic_seat
building small_frame "10-Project Cars.mod"
```

| Directive | Fields in the supplied file |
| --- | --- |
| `catalog` | Format version |
| `part` | ID, kind, fuel, capacity in litres, burn litres per simulation second |
| `frame` | ID, construction work, disassembly work, seat count, maximum m/s, acceleration m/s2, turn rad/s |
| `slot` | Frame ID, mount ID, comma-separated compatible part IDs |
| `building` | Frame ID, exact quoted FCS building StringID |
| `#` | Comment |

The frame tuning values are explicitly provisional work/driving numbers, not
FCS construction times.

## Declared frames

| ID | Build/disassemble work | Seats | Max m/s | Acceleration m/s2 | Turn rad/s | FCS binding |
| --- | --- | --- | --- | --- | --- | --- |
| `small_frame` | 30 / 20 | 1 | 20 | 4 | 0.8 | `10-Project Cars.mod` |
| `scout` | 30 / 20 | 2 | 20 | 4 | 0.8 | Not supplied |
| `hauler` | 60 / 40 | 4 | 14 | 2 | 0.5 | Not supplied |

`scout` and `hauler` are catalog definitions, not proof that those vehicles have
craftable FCS buildings or complete visual packages.

The catalog lists gasoline and diesel engines at `0.002` and `0.0015` litres per
simulation second, and tanks of 40/80 litres. These are catalog declarations.
Current DLL small-frame messages reject diesel; do not promise diesel support
solely from these entries.

## Current component bindings

The JSON contains 17 component entries:

| Item | StringID |
| --- | --- |
| Gasoline Engine | `21-Project Cars.mod` |
| Cargo Crate | `131-Project Cars.mod` |
| Control Assembly | `132-Project Cars.mod` |
| Front Rack | `133-Project Cars.mod` |
| Spiked Front Bumper | `134-Project Cars.mod` |
| Fuel Tank | `135-Project Cars.mod` |
| Seat | `136-Project Cars.mod` |
| Steering Wheel | `137-Project Cars.mod` |
| Standard Wheel | `138-Project Cars.mod` |
| Headlights | `139-Project Cars.mod` |
| Medium Armor Plate | `141-Project Cars.mod` |
| Heavy Armor Plate | `142-Project Cars.mod` |
| Light Armor Plate | `143-Project Cars.mod` |
| Tank Track | `154-Project Cars.mod` |
| Prisoner Pole | `155-Project Cars.mod` |
| Prisoner Cage | `156-Project Cars.mod` |
| Mounted Crossbow Module | `172-Project Cars.mod` |

Gasoline and Diesel fuel IDs are `144-Project Cars.mod` and
`145-Project Cars.mod`. Inventory atlas material is `140-Project Cars.mod`;
building material is `11-Project Cars.mod`.

These exact StringIDs matter; display names alone do not establish runtime
bindings. Preserve existing IDs when editing the FCS database.

## Provisional installed stats

| Design | HP | Installed mass, kg |
| --- | --- | --- |
| Light Armor Plate | 100 | 2 |
| Medium Armor Plate | 175 | 4 |
| Heavy Armor Plate | 275 | 7 |
| Tank Track | 650 | 95 |
| Prisoner Pole | 250 | 18 |
| Prisoner Cage | 400 | 35 |
| Mounted Crossbow Module | 400 | 45 |

Every listed stat set is marked **provisional** in the bindings. The JSON
integration caveat means these numbers are not verified current runtime tuning.

## Recipes and stale reports

The FCS notes preserve original kit/engine/workbench/research recipes and list
initial component recipes. Their 13-item/14-craft totals predate expanded
bindings. Inspect the current FCS database before publishing exact current
recipe costs or craft counts.

Earlier verification reports contain different mod hashes, so they do not
certify the current binary database.

## Evidence

- [Catalog source](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/vehicles.catalog)
- [FCS bindings](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/bindings.json)
- [FCS setup and recipe notes](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/FCS_SETUP.md)
- [Fuel/seat context report](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/context-content.json)
