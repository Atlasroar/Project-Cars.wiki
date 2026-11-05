# Vehicle workshop

This page combines current binary-visible interaction labels with asset/FCS
manifests. It describes the intended workflow, not live-tested gameplay.

## Assembly flow

The FCS notes describe Vehicle Mechanics I unlocking the Vehicle Workbench,
crafting a Light Vehicle Frame Kit, and constructing a bare frame through the
build menu. The established identifiers are:

| Record | FCS StringID |
| --- | --- |
| Light frame | `10-Project Cars.mod` |
| Vehicle Mechanics I | `15-Project Cars.mod` |
| Vehicle Workbench | `16-Project Cars.mod` |
| Workbench functionality | `17-Project Cars.mod` |
| Light Vehicle Frame Kit | `18-Project Cars.mod` |

The frame is intended to consume one kit and start empty. Install a driver seat,
engine, wheels or compatible tracks, and a tank using the vehicle modification
interface. Current FCS strings still describe assembly from a bare frame.

## Work queue

The DLL exposes queue install/remove, unqueue, start, pause, resume, and clear
actions. It also contains prerequisite/conflict diagnostics, including
"Unqueue the dependent installations first."

The expected safe order is to queue conflicting removals before replacement
installs. Removing a prerequisite while a dependent install remains queued must
be checked in game. Saved-queue help says work resumes **paused** and requires a
selected worker and Resume.

Inventory transfer, unavailable supplies, full storage, interrupted work,
clearing a queue, and save/reload are important failure-path checks. Do not infer
transactional safety merely from the presence of UI labels.

## Component layouts

| Area | Package-defined options | Constraints/evidence |
| --- | --- | --- |
| Driver cockpit | Control Assembly, driver Seat, Steering Wheel | Generic Seat item is assigned a role by its mount |
| Wheels | Standard Wheel and corner-specific visual meshes | One inventory wheel design serves four mounts |
| Tracks | Left/right Tank Track assemblies | Current DLL description requires removal of all wheels first |
| Engine and fuel | Gasoline Engine and Fuel Tank | Current small-frame refueling text rejects diesel |
| Front attachment | Front Rack, Spiked Front Bumper, front Prisoner Pole | Rack/spikes share an exclusive mount; expansion puts the front pole there too |
| Rear bay | Cargo Crate, passenger seats, rear Prisoner Pole, Prisoner Cage, crossbow | Cargo and rear seats exclude each other; binary crossbow description excludes cargo/cage/pole/both seats |
| Headlights | One pair of lamps in an independent slot | Model and toggle action are evidenced; illumination is not live-verified |
| Armor | Light, Medium, Heavy Armor Plate | Inventory designs map to many positional visual panels |

The rear-seat manifest allows both passenger seats together but excludes cargo.
Both use the generic Seat item `136-Project Cars.mod`.
Check cargo-empty requirements and occupant restrictions before removing modules.

## Occupants and turret

Current DLL labels include passenger boarding, unloading passengers/prisoners,
and placing a carried person in the driver seat, rear seats, front/rear pole,
or cage. Earlier asset notes stating passenger occupancy is not implemented
predate this binary evidence and should not be read as a current verdict.

The mounted crossbow has `Man turret` and removal/creation diagnostics.
Its FCS item name includes **[WIP]**. Verify gunner assignment, vehicle movement,
driver selection, removal, and save/load before treating it as functional combat.

## Damage and servicing

The DLL contains ramming, dents, repair, fuel-return, and overturned-vehicle
messages. Recovery help requires removing occupants; disassembly help requires
removing fitted parts. The non-matching PDB additionally contains chassis,
damage, and repair types.

There is no source-backed guarantee for damage formulas, repair costs, inventory
transactions, or occupant safety. See [Feature status](Feature-status).

## Evidence

- [FCS setup notes](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/FCS_SETUP.md)
- [Component bindings](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/fcs/bindings.json)
- [Rear-layout manifest](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/light_frame/manifest.json)
- [Expansion assets](https://github.com/Atlasroar/Project-Cars/blob/b51293d6c15a28081907da2c48bf4f8c4355345b/assets/light_frame/expansion.json)
