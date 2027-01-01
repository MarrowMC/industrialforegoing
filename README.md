# Industrial Foregoing (Unofficial Marrow Port)

> **Unofficial port.** Not made by, endorsed by, or affiliated with Buuz135,
> InnovativeOnlineIndustries, or Mojang Studios.

![Industrial Foregoing on Marrow](docs/cover.webp)

Clean-room [Blood](https://github.com/anomalyco/blood) (`0.0.29`) port of
[Industrial Foregoing](https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing)
(`26.1.2-3.7.5`, commit `a7cdb0e1ac0cae063ed4232391e6518fda61a30e`, MIT) for
standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft
`26.4.1`.

## Status

**`v0.0.3` (100% parity with upstream `26.1.2-3.7.5`, 90/90 rows in [`PARITY.md`](PARITY.md)).**

- **Content:** 71 blocks (+ 11 fluid blocks), 11 fluids (10 upstream + standalone `milk`), 144 items, 3 entities (`infinity_nuke`, `trident_entity`, `launcher_projectile_entity`), 7 creative tabs (including 59 pre-charged/variant stacks in the Tools tab), 101 vanilla-format recipes, 111 custom machine recipes, 71 loot tables, 101 recipe advancements, 3 clean-room `.ogg` sounds, 1 damage type, 1 keybind, and 12 JSON locales.
- **Core & Processing:** Fluid Extractor (9 recipes, 100t unpowered / 40t powered, 3x latex when powered, partial tank fill, 8-hit log stripping with latex break burst and live crack overlay), Latex Processing Unit, Dissolution Chamber (all 48 recipes, 8-slot ring GUI, lockable slots), Water Condensator, Sludge Refiner, Spores Recreator, Dye Mixer (16 dyes), Resourceful Furnace (3 parallel live smelting slots + essence), Material StoneWork Factory (6 generators + 4 pipeline stages), Marine Fisher, Potion Brewer (6-stage live `26.4.1` brewing), Mechanical Dirt (dark-room biome/structure monster spawning), Block Placer/Breaker (oriented placement + live block loot), Fluid Collector/Placer (waterlogging + evaporation), Washing Factory, Fermentation Station, Fluid Sieving Machine, and Ore/Fluid Laser Bases + Laser Drill (glowing lens-tinted 3D beams, Wither `ether_gas`, Nether `lava`).
- **Generators:** Pitiful Generator, BioReactor, Biofuel Generator, all 16 Mycelial generators (including live fuel/remainder lookup, exact potion effect scaling, exact firework rocket scaling, and non-breaking explosive ticks), and the Mycelial Reactor (25,000,000 FE/t when all 16 are active, 4x4 status GUI, 3D spinning energy ring).
- **Agriculture, Husbandry & Misc:** Sewer, Sewage Composter, Plant Sower/Fertilizer/Gatherer, Hydroponic Bed (26 native `26.4.1` `#minecraft:supports_*` tags, huge crimson/warped fungus bonemeal, random-tick growth, neighbor sharing, processor training), Simulated Hydroponic Bed, Animal Baby Separator, Animal Feeder (breeding pairs + axolotl bucket remainder), Animal Rancher (direct shearing + vanilla/modded milking), Mob Slaughter Factory, Mob Crusher (player-attributed damage, direct entity loot-table rolls, exact XP-to-essence), Mob Duplicator (full-NBT exact copy), Wither Builder, Stasis Chamber (`NoAI`, `NoGravity`, configurable hidden Wither boss bar, healing), Mob Detector, Enchantment Sorter/Extractor/Applicator/Factory, and Infinity Charger.
- **Transport & Tools:** Conveyors (24 variants, auto-slope, 16-color dyed belts, 7 upgrades with dynamic hitboxes), Transporters (item/fluid/world, dynamic 2px 6-face hitboxes, 3D plates + flying items, cross-mod `PortBus`), Pink Slime Block (bouncy, sticky like slime, 0.8 friction, seamless neighbor culling), Fertilizer, Straw (all 9 handlers), Meat Feeder, Mob Imprisonment Tool (full-NBT capture/release, supports snapshots up to 64 KiB and refuses oversized entities to prevent loss), Machine Settings Copier, and all 7 Infinity items (7 tiers `Poor..Artifact`, dual stacked energy + biofuel bars, `Infinity Backpack` 32 bulk slots + `Match`/`All` auto-pickup + magnet + placeable block + hotkey, throwable `Infinity Trident` with Loyalty/Channeling/Riptide spin attack, `Infinity Launcher` with `Release`/`Capture`/`Damage` plungers, and `Infinity Nuke` with stoppable looping audio).
- **UI, Config & Safety:** Native Minecraft `#C6C6C6` light-stone GUIs (`kit_vanilla`), 6-face sided I/O drawer (`-/E/< />`), redstone modes, 3D working-area wireframe toggle, 3 addon slots, optional `MarrowMC/accessories` interop (`hat`/`back`), `/industrialforegoing config` (`OPEN_CONFIG`, including `freeEnergy`), and fault-safe `IFW1` v2 world persistence with canonical `MCP1` component re-interning and a persisted drop retry queue.

## License & Attribution

- Port code and clean-room replacements: MIT ([`LICENSE`](LICENSE)).
- Upstream Industrial Foregoing assets and data: MIT, `Copyright (c) 2017 Buuz135` ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance and exclusions (including `LGPL-3.0` `Titanium` and the 3 replaced `nuke_*.ogg` files): [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
