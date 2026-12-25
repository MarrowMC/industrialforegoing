# Industrial Foregoing (Unofficial Marrow Port)

> **Unofficial port.** Not made by, endorsed by, or affiliated with Buuz135,
> InnovativeOnlineIndustries, or Mojang Studios.

Clean-room [Blood](https://github.com/anomalyco/blood) (`0.0.22`) port of
[Industrial Foregoing](https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing)
(`26.1.2-3.7.5`, commit `a7cdb0e1ac0cae063ed4232391e6518fda61a30e`, MIT) for
standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft
`26.4.1`.

## Status

**Working slice (untagged, awaiting Marrow core primitives for 100% parity).**
See [`PARITY.md`](PARITY.md) for the exact per-feature matrix. No `v0.0.1`
release tag is cut until every `blocked:*` row is resolved.

### What Works Today

- **All 71 blocks, 11 fluids (`TBL_FLUID` + `MFLX`, including standalone `milk`), 144 items, 7 creative tabs, 101 vanilla-format recipes, 111 custom machine recipes, 71 loot tables, 101 recipe advancements, and 12 JSON locales.**
- **Core & Processing:** Fluid Extractor (9 recipes, powered 2x, log stripping), Latex Processing Unit, Dissolution Chamber (all 48 recipes, 8-slot ring GUI, lockable slots), Water Condensator, Sludge Refiner, Spores Recreator, Dye Mixer (16 dyes), Resourceful Furnace (3 parallel slots + essence), Material StoneWork Factory (6 generators + 4 pipeline stages), Washing Factory, Fermentation Station (2x..5x + seal modes), Fluid Sieving Machine, Ore & Fluid Laser Bases + Laser Drill (glowing lens-tinted 3D beams, Wither `ether_gas`, Nether `lava`).
- **Generators:** Pitiful Generator, BioReactor (exact upstream efficiency formula), Biofuel Generator, all 16 Mycelial generators, and the Mycelial Reactor (25,000,000 FE/t when all 16 are active, 4x4 status GUI, 3D spinning energy ring).
- **Agriculture, Husbandry & Misc:** Sewer, Sewage Composter, Plant Sower/Fertilizer/Gatherer, Hydroponic Bed (native `26.4.1` `#minecraft:supports_*` tags + neighbor sharing + processor training), Simulated Hydroponic Bed, Animal Baby Separator, Animal Rancher (milking), Mob Slaughter Factory, Mob Crusher (damage + XP orbs), Mob Duplicator, Wither Builder, Stasis Chamber (slow/heal/stop-nav), Mob Detector (redstone `0..15`), Enchantment Sorter/Extractor/Applicator, Infinity Charger.
- **Transport & Tools:** Conveyors (flat/up/down/fast, auto-slope, all 7 upgrades), Transporters (item/fluid/world, 3D plates + flying items, cross-mod `PortBus`), Fertilizer, Straw (all 9 handlers), Meat Feeder, Mob Imprisonment Tool, Machine Settings Copier, and all 7 Infinity items (7 tiers `Poor..Artifact`, `Infinity Backpack` 32 bulk slots + placeable block + hotkey, `Infinity Nuke` 3D entity + clean-room synthesized audio).
- **UI & Config:** Native Minecraft `#C6C6C6` light-stone GUIs (`kit_vanilla`), 6-face sided I/O drawer (`-/E/< />`), redstone modes, 3D working-area wireframe toggle, 3 addon slots, optional `MarrowMC/accessories` interop (`hat`/`back`), and `/industrialforegoing config` (`OPEN_CONFIG`, including `freeEnergy`).

## License & Attribution

- Port code and clean-room replacements: MIT ([`LICENSE`](LICENSE)).
- Upstream Industrial Foregoing assets and data: MIT, `Copyright (c) 2017 Buuz135` ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance and exclusions (including `LGPL-3.0` `Titanium` and the 3 replaced `nuke_*.ogg` files): [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
