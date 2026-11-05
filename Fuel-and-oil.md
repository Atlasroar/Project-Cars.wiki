# Fuel and oil

## Vehicle fuel

The current DLL contains `Refuel 5 L`, "Added 5 litres of gasoline,"
"Returned 5 litres of gasoline," and
"Carry a gasoline can. This engine does not accept diesel."

Those messages establish an evidenced gasoline-can interaction, not a tested
fuel transaction. The tank item description says it is empty and must be
installed before refueling.

The legacy text catalog also declares diesel engines and tank capacities.
Keep that broader catalog capability separate from the current small-frame
binary's gasoline-only interaction messages.

## Oil chain

The current FCS binary describes:

```text
Oil Pool -> Crude Oil -> Oil Processing Machine -> Gasoline -> Vehicle
                 ^
              Oil Jack
```

Oil Pool text describes an uncommon, non-depleting seep with slow hand collection.
Oil Jack text requires placement within 12 metres of a pool and 15 power, with
no operator. The processor description converts two crude-oil barrels into one
gasoline can.

The included oil manifest is labeled version `0.8.5` and explicitly records
**`runtime_verified: false`**. Its tuning is documentation data, not a newly
verified simulation result:

| Manifest setting | Value |
| --- | --- |
| Pump radius, native units | 120 |
| Crude output per day | 24 |
| Crude per gasoline output | 2 |
| Gasoline litres per can | 5 |
| Processor output per day | 12 |
| Research books | 6 |

The 120-native-unit radius aligns with the FCS description's 12-metre wording,
but the actual runtime unit conversion has not been inspected as source.

## FCS identifiers

| Record | StringID |
| --- | --- |
| Crude Oil | `157-Project Cars.mod` |
| Pool collection function | `158-Project Cars.mod` |
| Oil Pool | `159-Project Cars.mod` |
| Pool foliage/layer | `160-Project Cars.mod` / `161-Project Cars.mod` |
| Oil Jack function/building | `162-Project Cars.mod` / `163-Project Cars.mod` |
| Processor function/building | `164-Project Cars.mod` / `165-Project Cars.mod` |
| Oil research | `166-Project Cars.mod` |
| Jack/processor visual parts | `167-Project Cars.mod` / `168-Project Cars.mod` |

The manifest lists Desert, Canyonlands, Skinner's Roam, Swamp, Swamps, Tarsands,
Flintcanyon Tarpits, Dry Edge, and Hard Shoulder as configured biomes.
This is not a verified spawn map for a particular save.

## Assets and runtime

The oil pool has mod-owned mesh/collision/texture references. The jack and
processor reference **game-installed** mining meshes and textures, with
mod-supplied collision XML. Do not redistribute game assets merely because a
manifest references them.

The current DLL diagnoses oil-hook failure. The non-matching PDB includes
`OilProduction.obj`, `cars::OilDeposits::canPump`, `cars::installOilProduction`,
and registry/reset operations. These support an architectural description,
not proof of the current binary's exact production formulas.

Test placement boundaries, power loss, full output storage, missing input,
save/reload, and simultaneous pumps before relying on production rates.

## Evidence

- [Oil content and tuning](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/oil/content.json)
- [Oil assets](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/oil/asset-manifest.json)
- [Machine asset layout](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/oil/machines.json)
- [Native code map](Native-code-map)
