# Industrial Foregoing Parity Manifest

- **Upstream:** `InnovativeOnlineIndustries/Industrial-Foregoing` (redirect of `Buuz135/Industrial-Foregoing`)
- **Pinned release / branch:** `26.1.2-3.7.5` (branch `26.1`, Minecraft `26.1.2`)
- **Pinned commit SHA:** `a7cdb0e1ac0cae063ed4232391e6518fda61a30e` (2026-12-18)
- **License:** MIT (`LICENSE` blob `848b6ea87b08a50f877b0e0e6f09d7dfbcfeedae`; see `THIRD_PARTY_NOTICES.md`)
- **Target:** Standalone Marrow (`sdk: "^0.3.10"`), Blood `0.0.25`, unmodified vanilla Minecraft `26.4.1`
- **Verified snapshot:** `snap-ea87bda8` (`marrow 0.3.10`, `SDK_SCHEMA_HASH = 0xAB1CF759741AB108`)
- **Status:** `SHIPPED` (`v0.0.3`, 90/90 rows `done`, 0 `blocked`)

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
| Creative tabs | 7 | 7 | 7 | 0 | 0 |
| Blocks (`TBL_BLOCK`) | 71 | 71 (+11 `MarrowLiquidBlock` = 82) | 71 | 0 | 0 |
| Fluids (`TBL_FLUID` + `MFLX`) | 10 (+ `NeoForgeMod.MILK`) | 11 (10 + standalone `milk`) | 11 | 0 | 0 |
| Items (`TBL_ITEM`) | 144 | 144 (70 block + 10 bucket + 64 item) | 144 | 0 | 0 |
| Entities | 3 | 3 (`infinity_nuke`, `trident_entity`, `launcher_projectile_entity`) | 3 | 0 | 0 |
| Damage types | 1 (`mob_slaughter`) | 1 | 1 | 0 | 0 |
| Sound events | 3 | 3 (clean-room MIT/CC0 `.ogg`) | 3 | 0 | 0 |
| Keybinds | 1 (`open_backpack`) | 1 (unbound default) | 1 | 0 | 0 |
| Vanilla-type recipes | 101 (83 shaped, 17 shapeless, 1 smelt) | 101 | 101 | 0 | 1 (`manual.json` Patchouli) |
| Custom IF recipes | 111 (48 diss, 9 fe, 43 ldo, 2 ldf, 6 sw, 3 cr) | 111 (`recipes_data.blood` + `marrow_recipe/` + 6 `marrow_recipe_category/`) | 111 | 0 | 0 |
| Recipe advancements | 101 (vanilla-recipe) | 101 | 101 | 0 | 111 (custom serializer) |
| Block loot tables | 71 | 71 | 71 | 0 | 0 |
| Locales (valid JSON) | 12 (+1 malformed `uk_ua`) | 12 (`en_us` + 11) | 12 | 0 | 1 (`uk_ua` invalid JSON) |

## 1. Core & Fluids (`ModuleCore`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `machine_frame_{pity,simple,advanced,supreme}` | Block (4) | `done` | Custom rarity tooltip colors (Green/Aqua/Light Purple/Gold), tags, recipes |
| `pink_slime_block` | Block | `done` | Translucent, bounce `1.0`/`0.8`, `MBLX_BOUNCE_SUPPRESS_FALL`, zero fall dmg, `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_HI_STICKY_SLIME` (does not stick to honey), `MBX2` `friction(0.8)` |
| `fluid_extractor` | Block/BE | `done` | All 9 recipes, 100t unpowered / 40t powered (2.5x speed), 3x latex (1x non-latex) when powered, partial tank fill, 500 FE per `work()` op (incl. processing addons), 8-hit log stripping with `base * (powered ? 200 : 1)` latex break burst + external-break reset (#1665) + live `set_block_destroy_progress` crack overlay |
| `latex_processing_unit` | Block/BE | `done` | 750 mB latex + 500 mB water -> 1 `dryrubber`, 20 FE/t, 100t, processing addon batching |
| `dissolution_chamber` | Block/BE | `done` | All 48 recipes, exact 2-pass shapeless 8-slot matching, atomic commit, lockable slots, 8-slot ring GUI |
| `latex`, `meat`, `sewage`, `essence`, `sludge`, `biofuel`, `ether_gas`, `raw_ore_meat`, `fermented_ore_meat` | Fluid (9) + Buckets | `done` | `TBL_FLUID` + `MFLX`, `ether_gas` `is_gas: true` `density: 0`, ore-tag preserved on buckets & IF tanks |
| `pink_slime` (fluid + bucket) | Fluid + Bucket | `done` | `TBL_FLUID` + `MFLX` + `pink_slime_bucket` (see `pink_slime` item below for `GAP-IF-00`) |
| `milk` (standalone) | Fluid | `done` | Replaces `NeoForgeMod.MILK`, binds `minecraft:milk_bucket`, tagged `#c:milk`, uses IF MIT `milk_{still,flow}.png` |
| `pink_slime` (item) | Item | `done` | Standalone `ITEM_PLAIN` sharing ID with `pink_slime` fluid (fixed in Marrow `#770`; temporary guard removed) |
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
| `plant_sower` | Block/BE | `done` | 9 zone slots, auto-tills dirt/grass for crops, validates placement via `WorldRead.block_can_survive` |
| `plant_fertilizer` | Block/BE | `done` | Uses `WorldWrite.apply_bonemeal_ex` (`BONEMEAL_GROW_TREE \| BONEMEAL_ALLOW_MARROW`) with particles |
| `plant_gatherer` | Block/BE | `done` | Harvests mature crops, pumpkin/melon, tall plants, and `#minecraft:logs` via live `WorldWrite.roll_block_loot` + 20 mB sludge |
| `mob_slaughter_factory` | Block/BE | `done` | Exact `hp` / `hp*20` animal-vs-monster `meat`/`pink_slime`, `mob_slaughter` damage type via synchronous `apply_damage_ex` (`DMG_EX_SUPPRESS_DROPS`, Marrow `#933`), suppresses vanilla item/XP drops |
| `animal_rancher` | Block/BE | `done` | Shears `ED_FLAG_SHEARABLE` mobs directly into output slots via `WorldWrite.entity_shear` and milks vanilla/modded mobs (`synthetic_player_act`) |
| `animal_feeder` | Block/BE | `done` | Breeds ready same-type pairs via `animal_can_breed_with` / `animal_set_in_love` (respects `max_animals_in_area`, returns `water_bucket` for axolotl `tropical_fish_bucket`) |
| `animal_baby_separator` | Block/BE | `done` | Moves babies or adults (`mode_a`) to front via `entity_set_pose` |
| `mob_crusher` | Block/BE | `done` | Player-attributed `apply_damage_ex` (`DMG_EX_AS_PLAYER \| DMG_EX_SUPPRESS_DROPS`, Marrow `#933`) preserving real death sound/animation/hooks, direct `roll_loot_table` (`LOOT_SET_ENTITY`), exact `entity_xp_reward * 20` mB essence, zero duplicate ground drops/XP orbs, blacklist tag |
| `hydroponic_bed` | Block/BE | `done` | 26 native `26.4.1` `#minecraft:supports_*` tags, `MBLX_HI_SUSTAIN_FUNGUS_BONEMEAL`, neighbor water/ether/FE sharing, `apply_bonemeal_ex` + `random_tick_block`, `roll_block_loot` auto-harvest/replant, trains processor |
| `simulated_hydroponic_bed` | Block/BE | `done` | Exact `log_200(executions)` efficiency + configurable execution growth chance |
| `hydroponic_simulation_processor` | Item | `done` | Stores crop/output/executions in `MCP1`, tooltip with efficiency |
| `mob_duplicator` | Block/BE | `done` | Spawns captured mob via `spawn_entity_nbt` (`essenceNeeded * maxHp`), blacklist tag, full-NBT `exactCopy` from `entity_save_nbt` snapshot |
| `wither_builder` | Block/BE | `done` | T-shaped 3 skull + 4 soul sand/soil slots, summons Wither (`{Invul:220}`) in clear space above |

## 3. Resource Production (`ModuleResourceProduction`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `resourceful_furnace` | Block/BE | `done` | 3 parallel slots via live `WorldRead.match_cooking` (`COOKING_SMELTING`) + `xp * 20` mB essence |
| `sludge_refiner` | Block/BE | `done` | 500 mB sludge -> `#industrialforegoing:sludge` |
| `water_condensator` | Block/BE | `done` | Counts adjacent horizontal water sources (`>= 2`), 100 mB/src powered, 50 unpowered |
| `mechanical_dirt` | Block/BE | `done` | Shares meat/FE with adjacent blocks; spawns weighted biome/structure `MOB_CAT_MONSTER` mobs via `WorldRead.biome_mobs_at` in the dark (20 mB meat, non-peaceful) |
| `block_placer` | Block/BE | `done` | 6-way facing, `block_can_survive` + oriented placement via `WorldWrite.synthetic_player_act` (`SYNTH_FLAG_BLOCK_ITEM_ONLY`) |
| `block_breaker` | Block/BE | `done` | 6-way facing, refuses unbreakables (`block_facts` hardness < 0) and IF machines, rolls live `WorldWrite.roll_block_loot` (`ROLL_LOOT_INCLUDE_BE`) with full-fit check |
| `fluid_collector` | Block/BE | `done` | 6-way facing, collects vanilla, modded, and waterlogged `BucketPickup` fluids via `WorldWrite.fluid_pickup_block` |
| `fluid_placer` | Block/BE | `done` | 6-way facing, places vanilla/modded fluids via `WorldWrite.fluid_place_block` (waterlogging + `WATER_EVAPORATES`) |
| `dye_mixer` | Block/BE | `done` | R/G/B bars (+3/dye, cap 300), exact 16 upstream `ColorUsage`s, `<`/`>` selector |
| `spores_recreator` | Block/BE | `done` | 100 mB water + mushroom/fungus -> 2x |
| `material_stonework_factory` | Block/BE | `done` | All 6 generators + 4 stages (`NONE`, `CRUSH`, `SMELT` via live `match_cooking`, `2x2`, `3x3` via `match_crafting`) |
| `marine_fisher` | Block/BE | `done` | Checks >= 9 water sources in 3x3 below; rolls `minecraft:gameplay/fishing` (2% `fishing/treasure`) via `WorldWrite.roll_loot_table` (`LOOT_SET_FISHING`) |
| `potion_brewer` | Block/BE | `done` | Fills up to 3 water bottles (1000 mB water) and chains 6 lockable reagent slots via live `26.4.1` `WorldRead.match_brewing` + blaze fuel bar |
| `ore_laser_base` | Block/BE | `done` | 6 lens slots, 15 outputs, depth `-64..319`, 81 rarity bands from 43 recipes + `catalystModifier` |
| `fluid_laser_base` | Block/BE | `done` | 1 lens, 32B tank, Wither `ether_gas` (10 mB + 5 dmg) and Nether `lava` (100 mB) |
| `laser_drill` | Block/BE | `done` | 6-way facing, 3x3x3 target scan, feeds base, glowing lens-tinted 3D beam |
| `washing_factory` | Block/BE | `done` | Raw ore/ore + 100 mB meat -> 100 mB `raw_ore_meat[ore]` |
| `fermentation_station` | Block/BE | `done` | 2x/3x/4x (+pink_slime)/5x (+ether_gas), `FULL`/`HALF`/`1B` seal modes |
| `fluid_sieving_machine` | Block/BE | `done` | 100 mB `fermented_ore_meat[ore]` + sand -> refined metal |

## 4. Generators (`ModuleGenerator`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `pitiful_generator` | Block/BE | `done` | Any live `COOKING_FUEL` via `WorldRead.item_fuel_info` (with crafting remainders) at 30 FE/t, 100k buffer, 1000 FE/t push |
| `bioreactor` | Block/BE | `done` | 9 unique-item lockable slots, exact `((e-1)*40+93)*e+2` mB formula, efficiency bar |
| `biofuel_generator` | Block/BE | `done` | 160 FE/t, 1M buffer, 4B tank, 500 FE/t push |
| `mycelial_furnace` | Block/BE | `done` | 80 FE/t for any live `COOKING_FUEL` via `WorldRead.item_fuel_info` (with crafting remainders) |
| `mycelial_potion` | Block/BE | `done` | Exact upstream `PotionGeneratorType.calculate` via `WorldRead.item_potion_effects` (`80 + sum(dur)`, `amp^{2, 2.5, 3} * 10` FE/t) |
| `mycelial_explosive` | Block/BE | `done` | TNT/gunpowder 160 FE/t + non-block-breaking `WorldWrite.explode` (`power = 3.0`, `flags = 0`) hazard `onTick` |
| `mycelial_rocket` | Block/BE | `done` | Exact upstream `FireworkGeneratorType.calculate` (`flight_duration`, shape, colors, fade colors, trail, twinkle via `item_components_snbt` / `item_fireworks_info`) + levitation `onTick` |
| `mycelial_{slimey,culinary,disenchantment,ender,frosty,halitosis,magma,pink,netherstar,death,crimed,meatallurgic}` | Block/BE (12) | `done` | Exact upstream inputs, durations, FE/t, and `onTick` effects (death/frosty/netherstar) |
| `mycelial_reactor` | Block/BE | `done` | All 16 active -> 25,000,000 FE/t, 100M buffer, 4x4 status GUI, 3D spinning energy ring |

## 5. Transport & Storage (`ModuleTransportStorage`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `conveyor` | Block/BE | `done` | 24 variants (`flat/up/down` x normal/fast), auto-slope, glowstone fast upgrade, entity push + centering, 7 upgrades + GUI, 16-color per-position `tintindex: 0` dye (`Gpu.set_block_tint_layer_batch`), per-position upgrade hitboxes (`MBLX_DYNAMIC_SHAPE`) |
| `conveyor_{extraction,insertion,detection,bouncing,dropping,blinking,splitting}_upgrade` | Item (7) | `done` | All 7 implemented with 8-slot WL/BL ghost filter, redstone output (detection), param controls |
| `transporter` | Block/BE | `done` | 6-face item/fluid/world extract & insert, `PortBus` + vanilla containers, 3D plates + flying items, GUI, per-position 2px mounted-plate `VoxelShape` + pick-block (`MBLX_DYNAMIC_SHAPE` / `set_block_shape`) |
| `{item,fluid,world}_transporter_type` | Item (3) | `done` | RMB block face creates/attaches `transporter` (sneak = Extract, normal = Insert) |

## 6. Misc & Enchanting (`ModuleMisc`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `stasis_chamber` | Block/BE | `done` | Freezes mobs via `WorldWrite.entity_set_flags` (`ENT_CTRL_NO_AI`, `ENT_CTRL_NO_GRAVITY`, configurable `ENT_CTRL_HIDE_BOSS_BAR` for Wither) with auto-expiry lease, slows players, heals entities |
| `mob_detector` | Block/BE | `done` | Emits redstone `0..15`, optional MIT entity-type filter |
| `enchantment_sorter` | Block/BE | `done` | Routes enchanted vs unenchanted via `item_enchantments_for` |
| `enchantment_applicator` | Block/BE | `done` | Merges enchantments using live `WorldRead.enchantment_check` (applicability, compatibility, max level) + `item_meta_ex` repair cost + `ignoreEnchantMaxLevels` |
| `enchantment_extractor` | Block/BE | `done` | Extracts 1 enchantment at a time to `enchanted_book` or `essence`, blacklist tag, strictly conserving |
| `enchantment_factory` | Block/BE | `done` | Level selector `1..100`, exact upstream `essence_for_level` (internal 64k tank + optional tank above), enchants items/books via `WorldWrite.enchant_item_random` |
| `infinity_charger` | Block/BE | `done` | 1B FE buffer, charges Infinity items up to `i64::MAX` |

## 7. Tools & Entities (`ModuleTool`)

| ID | Kind | Status | Notes / Gap |
| --- | --- | --- | --- |
| `meat_feeder` | Item | `done` | 512,000 mB, auto-feeds 400 mB from inventory or `accessories` `hat` slot, `MITD` bar, fills from meat tanks |
| `mob_imprisonment_tool` | Item | `done` | Full-NBT capture/release via `WorldRead.entity_save_nbt` (strips UUID/Pos/Passengers; despawn-first + slot-write rollback; supports up to `65,536` B via `ENTITY_SAVE_SNBT_MAX_BYTES` + `entity_snbt_lexical_bounds_ok`, Marrow `#918`, cleanly refusing oversized mobs), blacklist, `onlyOwnerCanCapture`, `custom_model_data` tint |
| `infinity_drill` | Item | `done` | 7 tiers (`POOR..ARTIFACT`, 1x1..13x13), FE + biofuel, 3D wireframe preview, GUI, `custom_model_data` tint |
| `infinity_saw` | Item | `done` | 7 tiers, BFS connected-log tree felling, FE + biofuel, GUI |
| `infinity_hammer` | Item | `done` | 7 tiers, tier-scaled damage, configurable beheading skull drops, GUI |
| `infinity_backpack` + `infinity_backpack_block` | Item + Block | `done` | 32 bulk slots (2K..1B/slot), world-saved `BackpackData`, sneak-RMB placeable w/ `PortBus` + tier tint, hotkey, `accessories` `back` slot, magnet honoring `ED_FLAG_PICKUP_DELAY`, `.ItemPickup` `Match`/`All` auto-pickup, no-nest + locked-slot anti-dupe |
| `infinity_trident` + `trident_entity` | Item + Entity | `done` | Melee + GUI (loyalty/riptide/channeling), `item_set_enchant_filter`, `MITX_FLAG_EXPLICIT_START_USE` hold-and-release, thrown `ENT_BASE_THROWN_WEAPON` w/ Loyalty return + AoE + Channeling lightning + item/XP pull, Riptide dash + `WorldWrite.player_spin_attack` |
| `infinity_launcher` + `launcher_projectile_entity` | Item + Entity | `done` | GUI (`Release`/`Capture`/`Damage` matching upstream `PlungerAction`), hold-and-release `ENT_BASE_THROWN_WEAPON` plunger with 20t cooldown, remote MIT capture/release and tier-scaled damage |
| `infinity_nuke` (item + entity) | Item + Entity | `done` | Placeable invulnerable `ENT_NON_LIVING`, 3D render + armed ring, RMB arm/disarm, sneak-RMB pickup, `WorldWrite.explode` shockwave + progressive sphere carve, stoppable looping voices |
| `nuke_arming` | Sound | `done` | Clean-room MIT/CC0 mono 48 kHz `.ogg` Vorbis, fixed-range 16 (one-shot; live-verified via OpenAL Soft wave capture) |
| `nuke_{charging,explosion}` | Sound (2) | `done` | Clean-room MIT/CC0 mono 48 kHz `.ogg` Vorbis, fixed-range 128/128, stoppable looping/pitch-modulated client voices via `Ui.play_client_sound_voice` |
| Creative tab 7-tier Infinity variants | Tab | `done` | `Ui.creative_tab_set_stacks` populates `industrialforegoing:tool` with empty + filled `meat_feeder`, `mob_imprisonment_tool`, and 7 `InfinityTier` + fueled `ARTIFACT` special variants per Infinity item (59 stacks, dual `MITD` v2 bars) |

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
