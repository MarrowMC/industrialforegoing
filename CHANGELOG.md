# Changelog

## 2026-12-28 v0.0.3

### Highlights

- Fluids are counted correctly when they move between this mod and other mods. Before, amounts could be off by a factor of 81. ([#7](https://github.com/MarrowMC/industrialforegoing/pull/7))

**Full Changelog**: https://github.com/MarrowMC/industrialforegoing/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- **Real Mob Death Animations and Sounds in Mob Crusher and Mob Slaughter Factory**: Lethal hits now run through `WorldWrite.apply_damage_ex` with `DMG_EX_SUPPRESS_DROPS`, keeping vanilla death sounds, animations, and other mods' death hooks while preventing duplicate ground item drops and XP orbs.
- **64 KiB Mob Imprisonment Tool and Mob Duplicator Captures**: Raised the captured entity SNBT limit from 16 KiB to 64 KiB (`ENTITY_SAVE_SNBT_MAX_BYTES = 65,536`) with lexical depth/node validation, so heavy mobs such as villagers with full trade lists and chested donkeys or mules capture and release cleanly.

### Machines & Tools

#### Improvements

- Switched Mob Crusher lethal hits from `entity_despawn` plus `poof` particles to `apply_damage_ex` with `DMG_EX_AS_PLAYER | DMG_EX_SUPPRESS_DROPS`.
- Switched Mob Slaughter Factory lethal hits to synchronous `apply_damage_ex` with `DMG_EX_SUPPRESS_DROPS`, granting meat and pink slime only when the hit succeeds.
- Raised `MAX_MOB_SNBT_BYTES` from `16,384` to `65,536` and checked `entity_snbt_lexical_bounds_ok` before despawning a captured mob.
- Adopted the exported `marrow.EV_FLAG_CREATIVE`, `marrow.EV_FLAG_COMMITTED`, and `marrow.EV_FLAG_ITEM_META` constants in `hooks.blood`.

## 2026-12-26 v0.0.1

### Highlights

- **Complete Standalone Industrial Foregoing Port**: Play all 71 blocks, 11 fluids (including standalone milk), 144 items, 3 entities, 7 creative tabs, 101 crafting/smelting recipes, and 111 custom machine recipes on unmodified Minecraft `26.4.1` (unofficial clean-room port of `InnovativeOnlineIndustries/Industrial-Foregoing` `26.1.2-3.7.5`, MIT). ([`af8e00f`](https://github.com/MarrowMC/industrialforegoing/commit/af8e00f37f6f67453b59eed6f63d16d3faf8a0de))
- **Full Machine, Mob, and Resource Automation**: Run the Fluid Extractor (with live block-crack overlays), Dissolution Chamber, Material StoneWork Factory, Marine Fisher, 6-stage Potion Brewer, Mechanical Dirt, Enchantment Factory/Applicator/Extractor/Sorter, Animal Rancher (direct shearing and milking), Animal Feeder, Mob Crusher, Mob Duplicator (exact NBT copies), Stasis Chamber (freezes AI/gravity and optionally hides Wither boss bars), and 3D-beam Ore/Fluid Laser Drills.
- **Infinity Gear, Dual Fill Bars, and Creative Variants**: Equip all 7 Infinity items across 7 tiers (`Poor` through `Artifact`) with dual stacked energy and biofuel bars, 59 pre-charged and fueled stacks in the Tools creative tab, throwable Infinity Trident (Loyalty, Channeling, Riptide spin attack), Infinity Launcher (`Release`, `Capture`, `Damage` plungers), Infinity Backpack (`Match`/`All` auto-pickup, pickup-delay-aware magnet, placeable block), and Infinity Nuke with stoppable looping audio.
- **Cross-Mod Logistics and Fault-Safe Storage**: Connect 16-color dyed Conveyors and 6-face Transporters (with dynamic per-position hitboxes) to vanilla containers and other Marrow `PortBus` mods, backed by lossless `IFW1` v2 `MCP1` component persistence and a persisted drop retry queue.

### Machines & World

#### Improvements

- Added live `RecipeType.SMELTING` matching for Resourceful Furnace and Material StoneWork Factory, and live `COOKING_FUEL` lookup (with crafting remainders) for Pitiful Generator and Mycelial Furnace.
- Added oriented Block Placer placement, live `roll_block_loot` harvesting for Block Breaker, Plant Gatherer, and Hydroponic Bed, plus waterlogging- and evaporation-aware Fluid Collector and Fluid Placer.
- Added Hydroponic Bed random-tick growth for non-bonemealable crops, huge crimson and warped fungus bonemeal support, and neighbor ether-gas equalization.
- Added exact potion-effect scaling for Mycelial Potion, exact firework-rocket scaling for Mycelial Rocket, and non-block-breaking explosion ticks for Mycelial Explosive.
- Added Pink Slime Block `0.8` friction, seamless adjacent-face culling, and vanilla-slime piston stickiness (does not stick to honey blocks).
- Added 16-color per-position belt tinting on Conveyors (leaving side rails untinted) and dynamic mounted-plate hitboxes on Conveyors and Transporters.

### Tools, Entities & Audio

#### Improvements

- Added full-NBT Mob Imprisonment Tool capture and release (stripping UUID, position, and passengers; cleanly refusing entities over 16,384 SNBT bytes so mobs are never lost).
- Registered `trident_entity` and `launcher_projectile_entity` alongside `infinity_nuke`, and excluded `loyalty`, `riptide`, and `channeling` from enchanting on Infinity Trident.
- Added clean-room MIT/CC0 synthesized `nuke_arming`, `nuke_charging`, and `nuke_explosion` sounds, with stoppable pitch-modulated looping voices for charging and detonation.
- Added optional `MarrowMC/accessories` support for Meat Feeder (`hat`) and Infinity Backpack (`back`).

### UI & Reliability

#### Improvements

- Built native Minecraft light-stone GUIs with a widened 6-face Sided I/O drawer, redstone modes, 3D working-area wireframe toggles, addon slots, and `/industrialforegoing config` (including `freeEnergy`).
- Added rollback-safe slot writes, cancellable-break drop protection, persisted `pending_drops` retries, `META_ID_INVALID` rejection, and canonical `MCP1` patch re-interning across world reloads.
- Enabled `include_c_tags: true` in `marrow.blood` and targeted Marrow SDK `^0.3.9`.

#### Bug fixes

- Removed the temporary `pink_slime` item right-click guard now that standalone plain items no longer pair with same-ID liquid blocks.
- Matched `BioReactor` simulated and executed `PortBus` insertion counts for stacks over 64.
- Increased upward lift at the top lip of ascending Conveyor ramps so items crest smoothly onto upper belts.

### Attribution

- Thanks to Buuz135, MHanHanBing (1.21+ retexture), Coded (conveyor models), CyanideX and the Unity team, and all upstream Industrial Foregoing contributors. `LGPL-3.0` Titanium is excluded; see `THIRD_PARTY_NOTICES.md`.
