# Industrial Foregoing Parity Manifest

- **Upstream:** `InnovativeOnlineIndustries/Industrial-Foregoing` (redirect of `Buuz135/Industrial-Foregoing`)
- **Pinned release / branch:** `26.1.2-3.7.5` (branch `26.1`, Minecraft `26.1.2`)
- **Pinned commit SHA:** `a7cdb0e1ac0cae063ed4232391e6518fda61a30e` (2026-12-18)
- **License:** MIT (`LICENSE` blob `848b6ea87b08a50f877b0e0e6f09d7dfbcfeedae`; see `THIRD_PARTY_NOTICES.md`)
- **Target:** Standalone Marrow (`snap-a9c13590`, `marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x32DE21984CBE9946`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Status:** `BLOCKED_ON_CORE` (untagged working slice; no `v0.0.1` tag until every `blocked:*` row is resolved)

## Upstream `26.1.2-3.7.5` Scope Notes (Removed Upstream Before `26.1`)

The following legacy 1.19/1.20 items are **not** registered in upstream `1.21` or `26.1.2-3.7.5` (verified across all 7 `Module*.java` files and `assets/industrialforegoing/items/`):
- `black_hole_unit_*`, `black_hole_tank_*`, `black_hole_controller` (removed upstream in 1.21+)
- `tinydryrubber`, `dark_glass`, `PinkSlimeEntity` (removed upstream; `pink_slime` ball is crafted via Dissolution Chamber `pink_slime_ball.json`)
- `mob_essence_tool` (commented out in `ModuleTool.java`)
- Standalone `crusher` block (`industrialforegoing:crusher` is a recipe type consumed by `material_stonework_factory`)
- `patchouli_books` / `manual.json` (external Patchouli mod, `n/a`)

## Summary Counts

| Surface | Upstream `26.1.2-3.7.5` | Registered / Ported | Done | Blocked | N/A |
| --- | --- | --- | --- | --- | --- |
| Creative tabs | 7 | 7 | 6 | 1 (`GAP-IJ-01` variant stacks) | 0 |
| Blocks (`TBL_BLOCK`) | 71 | 71 (+11 `MarrowLiquidBlock` = 82) | 41 | 30 (partial/core-gated) | 0 |
| Fluids (`TBL_FLUID` + `MFLX`) | 10 (+ `NeoForgeMod.MILK`) | 11 (10 + standalone `milk`) | 11 | 0 (`pink_slime` item pair below) | 0 |
| Items (`TBL_ITEM`) | 144 | 144 (70 block + 10 bucket + 64 item) | 138 | 6 (standalone; block behavior above) | 0 |
| Entities | 3 | 1 (`infinity_nuke`) | 0 | 3 | 0 |
| Damage types | 1 (`mob_slaughter`) | 1 | 1 | 0 | 0 |
| Sound events | 3 | 3 (clean-room MIT/CC0 `.ogg`) | 1 | 2 (`GAP-IJ-03` stoppable loop) | 0 |
| Keybinds | 1 (`open_backpack`) | 1 (unbound default) | 1 | 0 | 0 |
| Vanilla-type recipes | 101 (83 shaped, 17 shapeless, 1 smelt) | 101 | 101 | 0 | 1 (`manual.json` Patchouli) |
| Custom IF recipes | 111 (48 diss, 9 fe, 43 ldo, 2 ldf, 6 sw, 3 cr) | 111 (`recipes_data.blood` + `if_recipes/`) | 111 | 0 | 0 |
| Recipe advancements | 101 (vanilla-recipe) | 101 | 101 | 0 | 111 (custom serializer) |
| Block loot tables | 71 | 71 | 71 | 0 | 0 |
| Locales (valid JSON) | 12 (+1 malformed `uk_ua`) | 12 (`en_us` + 11) | 12 | 0 | 1 (`uk_ua` invalid JSON) |

## 1. Core & Fluids (`ModuleCore`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `machine_frame_{pity,simple,advanced,supreme}` | Block (4) | `done` | Custom rarity tooltip colors (Green/Aqua/Light Purple/Gold), tags, recipes |
| `pink_slime_block` | Block | `blocked:GAP-IF-08,GAP-RFTB-02` | Translucent, bounce `1.0`/`0.8`, `MBLX_BOUNCE_SUPPRESS_FALL`, zero fall dmg; awaits `friction(0.8)`, sticky piston, and `skipRendering` |
| `fluid_extractor` | Block/BE | `blocked:GAP-IF-08` | All 9 recipes, powered 2x / unpowered 1x, progressive 10-stage log stripping + external-break reset (#1665); awaits `destroyBlockProgress` crack overlay |
| `latex_processing_unit` | Block/BE | `done` | 750 mB latex + 500 mB water -> 1 `dryrubber`, 20 FE/t, 100t, processing addon batching |
| `dissolution_chamber` | Block/BE | `done` | All 48 recipes, exact 2-pass shapeless 8-slot matching, atomic commit, lockable slots, 8-slot ring GUI |
| `latex`, `meat`, `sewage`, `essence`, `sludge`, `biofuel`, `ether_gas`, `raw_ore_meat`, `fermented_ore_meat` | Fluid (9) + Buckets | `done` | `TBL_FLUID` + `MFLX`, `ether_gas` `is_gas: true` `density: 0`, ore-tag preserved on buckets & IF tanks |
| `pink_slime` (fluid + bucket) | Fluid + Bucket | `done` | `TBL_FLUID` + `MFLX` + `pink_slime_bucket` (see `pink_slime` item below for `GAP-IF-00`) |
| `milk` (standalone) | Fluid | `done` | Replaces `NeoForgeMod.MILK`, binds `minecraft:milk_bucket`, tagged `#c:milk`, uses IF MIT `milk_{still,flow}.png` |
| `pink_slime` (item) | Item | `blocked:GAP-IF-00` | `Mc264ItemProps.registerModItem` pairs `ITEM_PLAIN` with same-ID `MarrowLiquidBlock` on `snap-a9c13590` (fixed in `MarrowMC/marrow#770`, `dcffd6a3a`, after `snap-0784086b`); temporary `on_item_action` cancel prevents liquid-placement dupe until snapshot bump |
| `dryrubber`, `plastic`, `pink_slime_ingot`, `iron_gear`, `gold_gear`, `diamond_gear` | Item (6) | `done` | Uses IF's own MIT gear assets; tagged `#c:plastics`, `#c:gears/*`, `#c:ingots/pink_slime` |
| `fertilizer` | Item | `done` | `WorldWrite.apply_bonemeal` + `happy_villager` particles, tagged `#c:fertilizers` |
| `straw` | Item | `done` | All 9 handlers (water + 6s lava->obsidian, lava, milk, essence, biofuel, sludge, sewage, meat, latex) from source block or IF tank |
| `machine_settings_copier` | Item | `done` | Sneak-RMB copy / RMB paste sided I/O, redstone, modes, lock, area; `custom_model_data` flag model switch |
| `range_addon_tier_{0..11}` | Item (12) | `done` | Stack 16, `+1..+12` range, tooltips |
| `{speed,efficiency,processing}_addon_tier_{1,2}` | Item (6) | `done` | Stack 16, 2x/3x speed, -10%/-20% efficiency, 2x/3x processing, tooltips |
| `<color>_laser_lens` | Item (16) | `done` | Stack 1, all 16 `DyeColor`s, tints 3D Laser Drill beams |

## 2. Agriculture & Husbandry (`ModuleAgricultureHusbandry`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `sewer` | Block/BE | `done` | 50 mB sewage/animal, 20 mB essence/XP orb, standing player XP drain |
| `sewage_composter` | Block/BE | `done` | 1000 mB sewage -> 1 `fertilizer` |
| `plant_sower` | Block/BE | `blocked:GAP-BG2-04` | 9 zone slots, auto-tills dirt/grass for crops; arbitrary `block_can_survive` awaits `GAP-BG2-04` |
| `plant_fertilizer` | Block/BE | `blocked:GAP-MA-03` | `apply_bonemeal` works on vanilla bonemealables; force/cross-mod `apply_bonemeal_ex` awaits `GAP-MA-03` |
| `plant_gatherer` | Block/BE | `blocked:GAP-BG2-04` | Harvests vanilla crops, nether wart, berries, pumpkin/melon, sugar cane/cactus/bamboo, logs + 20 mB sludge; arbitrary `roll_block_loot` awaits `GAP-BG2-04` |
| `mob_slaughter_factory` | Block/BE | `done` | Exact `hp` / `hp*20` animal-vs-monster `meat`/`pink_slime`, `mob_slaughter` damage type, suppresses vanilla drops |
| `animal_rancher` | Block/BE | `blocked:GAP-IF-03,GAP-MR-01` | Milks cows/mooshrooms/goats -> `milk` 1000 mB; `Shearable` shearing awaits `GAP-IF-03` |
| `animal_feeder` | Block/BE | `blocked:GAP-AA-02` | GUI/18 slots/area/FE ready; `Animal.isFood` / `canFallInLove` / `setInLove` awaits `GAP-AA-02` |
| `animal_baby_separator` | Block/BE | `done` | Moves babies or adults (`mode_a`) to front via `entity_set_pose` |
| `mob_crusher` | Block/BE | `blocked:GAP-RFTB-03,GAP-IF-04` | 75 dmg, blacklist tag, XP orb capture; player-attributed `ENTITY` loot-table roll & `getExperienceReward` await `GAP-RFTB-03` + `GAP-IF-04` |
| `hydroponic_bed` | Block/BE | `blocked:GAP-MA-03,GAP-BG2-04,GAP-IF-08` | Native `26.4.1` `#minecraft:supports_*` tags (26 tags, avoids azalea-root replacement), neighbor sharing, water+ether boost, bonemeal, auto-harvest/replant, trains processor; awaits `random_tick_block`, `roll_block_loot`, and `NetherFungusBlock` bonemeal |
| `simulated_hydroponic_bed` | Block/BE | `done` | Exact `log_200(executions)` efficiency + configurable execution growth chance |
| `hydroponic_simulation_processor` | Item | `done` | Stores crop/output/executions in `MCP1`, tooltip with efficiency |
| `mob_duplicator` | Block/BE | `blocked:GAP-IF-01` | Spawns captured mob via `spawn_entity_nbt` (`essenceNeeded * maxHp`), blacklist tag; full-NBT `exactCopy` awaits `GAP-IF-01` |
| `wither_builder` | Block/BE | `done` | T-shaped 3 skull + 4 soul sand/soil slots, summons Wither (`{Invul:220}`) in clear space above |

## 3. Resource Production (`ModuleResourceProduction`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `resourceful_furnace` | Block/BE | `blocked:GAP-ART-06` | 3 parallel slots + `xp * 20` mB essence, all 111 vanilla `26.4.1` + `dryrubber` recipes; arbitrary modded `match_cooking` awaits `GAP-ART-06` |
| `sludge_refiner` | Block/BE | `done` | 500 mB sludge -> `#industrialforegoing:sludge` |
| `water_condensator` | Block/BE | `done` | Counts adjacent horizontal water sources (`>= 2`), 100 mB/src powered, 50 unpowered |
| `mechanical_dirt` | Block/BE | `blocked:GAP-IF-07` | Shares meat with adjacent blocks; `ChunkGenerator.getMobsAt` awaits `GAP-IF-07` |
| `block_placer` | Block/BE | `blocked:GAP-BG2-04,GAP-MR-01` | 6-way facing, places block items; `canSurvive` & oriented placement await `GAP-BG2-04`/`GAP-MR-01` |
| `block_breaker` | Block/BE | `blocked:GAP-BG2-04` | 6-way facing, refuses unbreakables/machines; arbitrary `roll_block_loot` awaits `GAP-BG2-04` |
| `fluid_collector` | Block/BE | `blocked:GAP-MR-05` | 6-way facing, collects source fluids; waterlogged/`BucketPickup` awaits `GAP-MR-05` |
| `fluid_placer` | Block/BE | `blocked:GAP-MR-05,GAP-BG2-04` | 6-way facing, places water/lava + all 11 IF fluids, Nether water evaporation; arbitrary modded `fluid_to_block` awaits `GAP-MR-05` |
| `dye_mixer` | Block/BE | `done` | R/G/B bars (+3/dye, cap 300), exact 16 upstream `ColorUsage`s, `<`/`>` selector |
| `spores_recreator` | Block/BE | `done` | 100 mB water + mushroom/fungus -> 2x |
| `material_stonework_factory` | Block/BE | `blocked:GAP-ART-06` | All 6 generators + 4 stages (`NONE`, `CRUSH`, `SMELT`, `2x2`, `3x3` via `match_crafting`); modded smelting awaits `GAP-ART-06` |
| `marine_fisher` | Block/BE | `blocked:GAP-IF-04` | GUI/18 slots/3x3 bottom area/FE ready; `BuiltInLootTables.FISHING` roll awaits `GAP-IF-04` |
| `potion_brewer` | Block/BE | `blocked:GAP-IF-05` | GUI/water/blaze fuel/bottles/6 lockable reagent slots ready; `26.4.1` `RecipeType.BREWING` lookup awaits `GAP-IF-05` |
| `ore_laser_base` | Block/BE | `done` | 6 lens slots, 15 outputs, depth `-64..319`, 81 rarity bands from 43 recipes + `catalystModifier` |
| `fluid_laser_base` | Block/BE | `done` | 1 lens, 32B tank, Wither `ether_gas` (10 mB + 5 dmg) and Nether `lava` (100 mB) |
| `laser_drill` | Block/BE | `done` | 6-way facing, 3x3x3 target scan, feeds base, glowing lens-tinted 3D beam |
| `washing_factory` | Block/BE | `done` | Raw ore/ore + 100 mB meat -> 100 mB `raw_ore_meat[ore]` |
| `fermentation_station` | Block/BE | `done` | 2x/3x/4x (+pink_slime)/5x (+ether_gas), `FULL`/`HALF`/`1B` seal modes |
| `fluid_sieving_machine` | Block/BE | `done` | 100 mB `fermented_ore_meat[ore]` + sand -> refined metal |

## 4. Generators (`ModuleGenerator`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `pitiful_generator` | Block/BE | `blocked:GAP-MA-04` | Vanilla fuels at 30 FE/t, 100k buffer, 1000 FE/t push; modded `COOKING_FUEL` awaits `GAP-MA-04` |
| `bioreactor` | Block/BE | `done` | 9 unique-item lockable slots, exact `((e-1)*40+93)*e+2` mB formula, efficiency bar |
| `biofuel_generator` | Block/BE | `done` | 160 FE/t, 1M buffer, 4B tank, 500 FE/t push |
| `mycelial_furnace` | Block/BE | `blocked:GAP-MA-04` | 80 FE/t vanilla fuels; modded `COOKING_FUEL` awaits `GAP-MA-04` |
| `mycelial_potion` | Block/BE | `blocked:GAP-IF-05` | Base `potion_hash` works; full `PotionContents` duration/amplifier awaits `GAP-IF-05` |
| `mycelial_explosive` | Block/BE | `blocked:GAP-SW-03` | TNT/gunpowder 160 FE/t; non-breaking `onTick` explosion awaits `GAP-SW-03` |
| `mycelial_rocket` | Block/BE | `blocked:GAP-IF-08` | Firework rocket 60 FE/t + levitation `onTick`; `DataComponents.FIREWORKS` flight/star scaling awaits `GAP-IF-08` |
| `mycelial_{slimey,culinary,disenchantment,ender,frosty,halitosis,magma,pink,netherstar,death,crimed,meatallurgic}` | Block/BE (12) | `done` | Exact upstream inputs, durations, FE/t, and `onTick` effects (death/frosty/netherstar) |
| `mycelial_reactor` | Block/BE | `done` | All 16 active -> 25,000,000 FE/t, 100M buffer, 4x4 status GUI, 3D spinning energy ring |

## 5. Transport & Storage (`ModuleTransportStorage`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `conveyor` | Block/BE | `blocked:GAP-RFTB-02,GAP-RFTB-01` | 24 variants (`flat/up/down` x normal/fast), auto-slope, glowstone fast upgrade, entity push + centering, 7 upgrades + GUI; per-pos dye block tint awaits `GAP-RFTB-02` (wireframe accent shown) and per-pos upgrade hitbox awaits `GAP-RFTB-01` |
| `conveyor_{extraction,insertion,detection,bouncing,dropping,blinking,splitting}_upgrade` | Item (7) | `done` | All 7 implemented with 8-slot WL/BL ghost filter, redstone output (detection), param controls |
| `transporter` | Block/BE | `blocked:GAP-RFTB-01` | 6-face item/fluid/world extract & insert, `PortBus` + vanilla containers, 3D plates + flying items, GUI; per-pos 6-face `VoxelShape` awaits `GAP-RFTB-01` |
| `{item,fluid,world}_transporter_type` | Item (3) | `done` | RMB block face creates/attaches `transporter` (sneak = Extract, normal = Insert) |

## 6. Misc & Enchanting (`ModuleMisc`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `stasis_chamber` | Block/BE | `blocked:GAP-IF-02` | Stops nav/velocity, slows, heals mobs & players; `Mob.setNoAi` & `WitherBoss` `bossEvent.setVisible` await `GAP-IF-02` |
| `mob_detector` | Block/BE | `done` | Emits redstone `0..15`, optional MIT entity-type filter |
| `enchantment_sorter` | Block/BE | `done` | Routes enchanted vs unenchanted via `item_enchantments_for` |
| `enchantment_applicator` | Block/BE | `blocked:GAP-MA-04` | Merges vanilla enchantments + `ignoreEnchantMaxLevels` using essence; modded compatibility/cost awaits `GAP-MA-04` |
| `enchantment_extractor` | Block/BE | `done` | Extracts 1 enchantment at a time to `enchanted_book` or `essence`, blacklist tag, strictly conserving |
| `enchantment_factory` | Block/BE | `blocked:GAP-IF-06` | GUI/level selector `1..100`/essence tank ready; `EnchantmentHelper.enchantItem` awaits `GAP-IF-06` |
| `infinity_charger` | Block/BE | `done` | 1B FE buffer, charges Infinity items up to `i64::MAX` |

## 7. Tools & Entities (`ModuleTool`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `meat_feeder` | Item | `done` | 512,000 mB, auto-feeds 400 mB from inventory or `accessories` `hat` slot, `MITD` bar, fills from meat tanks |
| `mob_imprisonment_tool` | Item | `blocked:GAP-IF-01` | Capture/release (despawn-first anti-dupe), blacklist, `onlyOwnerCanCapture`, `custom_model_data` tint; full NBT snapshot awaits `GAP-IF-01` |
| `infinity_drill` | Item | `done` | 7 tiers (`POOR..ARTIFACT`, 1x1..13x13), FE + biofuel, 3D wireframe preview, GUI, `custom_model_data` tint |
| `infinity_saw` | Item | `done` | 7 tiers, BFS connected-log tree felling, FE + biofuel, GUI |
| `infinity_hammer` | Item | `done` | 7 tiers, tier-scaled damage, configurable beheading skull drops, GUI |
| `infinity_backpack` + `infinity_backpack_block` | Item + Block | `blocked:GAP-SW-06,GAP-ART-08` | 32 bulk slots (2K..1B/slot), world-saved `BackpackData`, sneak-RMB placeable w/ `PortBus`, hotkey, `accessories` `back` slot, magnet, no-nest + locked-slot anti-dupe; `.ItemPickup` auto-pickup awaits `GAP-SW-06` and pickup-delay check awaits `GAP-ART-08` |
| `infinity_trident` + `trident_entity` | Item + Entity | `blocked:GAP-SW-01,GAP-SW-02,GAP-IF-08` | Melee + GUI (loyalty/riptide/channeling); thrown `AbstractArrow` awaits `GAP-SW-01`/`02`, Riptide `startAutoSpinAttack` awaits `GAP-IF-08` |
| `infinity_launcher` + `launcher_projectile_entity` | Item + Entity | `blocked:GAP-SW-01,GAP-SW-02,GAP-SW-03,GAP-IF-01` | GUI (`Release`/`Capture`/`Explosive`); plunger `AbstractArrow` awaits `GAP-SW-01`/`02`/`03` |
| `infinity_nuke` (item + entity) | Item + Entity | `blocked:GAP-SW-03,GAP-EXP-00,GAP-EXP-05,GAP-IJ-03` | Placeable `ENT_NON_LIVING`, 3D render + armed ring, RMB arm / sneak-RMB disarm, progressive sphere carve, clean-room sounds; awaits `explode`, `NoopRenderer` dedup, `hurtServer`, and stoppable looping sound |
| `nuke_arming` | Sound | `done` | Clean-room MIT/CC0 mono 48 kHz `.ogg` Vorbis, fixed-range 16 (one-shot; live-verified via OpenAL Soft wave capture) |
| `nuke_{charging,explosion}` | Sound (2) | `blocked:GAP-IJ-03` | Clean-room MIT/CC0 mono 48 kHz `.ogg` Vorbis, fixed-range 128/128; stoppable looping voice awaits adopting `GAP-IJ-03` (merged in `#753` / `snap-4eb2cc77`) |
| Creative tab 7-tier Infinity variants | Tab | `blocked:GAP-IJ-01` | Base items registered across all 7 tabs; pre-charged component-bearing variants await `GAP-IJ-01` |

## 8. Cross-Cutting Systems

| Surface | Status | Notes |
| --- | --- | --- |
| Clean-room Sided I/O (6 faces x `Ii/Io/Fi/Fo` x `-/E/< />`) | `done` | Left-side docked drawer, active auto-push/pull every 10t |
| Redstone modes (`Ignored`, `Low`, `High`, `Once`) | `done` | Right-side docked tray |
| 3D working-area wireframe toggle | `done` | Right-side docked tray, persisted in `IFW1` |
| `PortBus` (`ITEM`, `FLUID`, `ENERGY`, `.PortIo`) | `done` | Dynamic endpoints, hopper & cross-mod (`functionalstorage`) compatible |
| `OPEN_CONFIG` + `/industrialforegoing [config]` | `done` | 3 tabs (General/Machines/Client), includes `freeEnergy`, `.bcfg` persistence |
| `accessories` optional interop | `done` | `data/accessories/tags/item/{back,hat}.json` + `accessories.api.v1` IPC |
| `IFW1` world save/load + `MCP1` item codec | `done` | Fail-closed atomic decode, unwrapped canonical `MCP1`, `marrow:energy` + `industrialforegoing:bar` |
| Anti-dupe & `NetC2s` validation | `done` | Reach/dim/alive/session checks, locked backing slot, no nested backpack, carried refund on close/death/leave/shutdown |
