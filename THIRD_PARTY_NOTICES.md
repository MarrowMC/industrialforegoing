# Third-Party Notices

`industrialforegoing` is an **unofficial Marrow port** of Industrial Foregoing
for standalone, unmodified vanilla Minecraft `26.4.1`. It is not made by,
endorsed by, or affiliated with Buuz135, InnovativeOnlineIndustries, or Mojang
Studios.

## Upstream Source and Assets

- **Project:** Industrial Foregoing (`industrialforegoing`)
- **Authors:** Buuz135 and Industrial Foregoing contributors (including
  MHanHanBing for the 1.21.1 retexture in PR #1591, Coded for conveyor models,
  and CyanideX and the Unity team credited in the upstream README)
- **Repository:** https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing
  (also reachable via https://github.com/Buuz135/Industrial-Foregoing)
- **Pinned release / branch:** `26.1.2-3.7.5` (branch `26.1`, Minecraft `26.1.2`)
- **Pinned commit SHA:** `a7cdb0e1ac0cae063ed4232391e6518fda61a30e`
- **Root license:** MIT (`Copyright (c) 2017 Buuz135`), verbatim copy in `LICENSE-UPSTREAM`
- **Root `LICENSE` git blob SHA:** `848b6ea87b08a50f877b0e0e6f09d7dfbcfeedae`

## Included Upstream Material

Static resources under `assets/industrialforegoing/` and `data/` (block, item,
and fluid textures and `.mcmeta` animations, block and item models, blockstates,
12 valid JSON localization files, 101 vanilla-format recipes, 101 matching
recipe advancements, 111 custom machine recipe definitions under
`data/industrialforegoing/marrow_recipe/`, 71 block loot tables, tags, and the
`mob_slaughter` damage type) are derived from upstream `src/main/resources/` and
`src/generated/resources/` at the pinned commit and adapted for standalone
Minecraft `26.4.1` and Marrow.

- `assets/industrialforegoing/textures/block/infinity_backpack.png` is an exact
  copy of upstream `textures/item/infinity_backpack.png` so the block atlas
  stitches the texture referenced by `models/block/infinity_backpack_block.json`.
- `assets/industrialforegoing/icon.png` is an exact copy of upstream
  `textures/item/plastic.png`.
- `assets/industrialforegoing/textures/item/{ether_gas,raw_ore_meat,fermented_ore_meat}_bucket_fluid.png`
  are original clean-room MIT 16x16 fluid-fill overlays layered over vanilla's
  runtime `minecraft:item/bucket` sprite (no Mojang texture is bundled).
- `assets/industrialforegoing/sounds/nuke_{arming,charging,explosion}.ogg` are
  original clean-room MIT/CC0 synthesized mono 48 kHz Ogg Vorbis audio effects
  created with `ffmpeg` `aevalsrc`/`anoisesrc`.
- All `.blood` source files are clean-room implementations written from scratch
  for Marrow.

## Excluded Upstream Material

- `InnovativeOnlineIndustries/Titanium` (upstream library dependency,
  `LGPL-3.0`): strictly excluded; never cloned, read, or copied. Upstream
  `src/main/resources/assets/titanium/**` is also excluded. All gears
  (`iron_gear`, `gold_gear`, `diamond_gear`) use Industrial Foregoing's own MIT
  assets under `assets/industrialforegoing/`, and all container, sided I/O, and
  config screens are written clean-room using Marrow's native `kit_vanilla`
  9-slice bevels.
- `src/main/resources/assets/industrialforegoing/sounds/nuke_explosion.ogg`,
  `nuke_charging.ogg`, and `nuke_arming.ogg` (added in commit `1e86b5a6` with
  no attribution file; `nuke_explosion.ogg` carries Vorbis metadata
  `title="shiva click blast"`, `copyright="processed by lado oniani"`):
  strictly excluded and replaced with clean-room synthesized MIT/CC0 `.ogg`
  files.
- `src/main/resources/assets/cat.jpg` (unused image, unverified provenance):
  excluded.
- `src/main/resources/assets/industrialforegoing/models/block/catears.{json,obj,mtl}`
  (unused contributor cosmetic OBJ): excluded.
- `src/main/resources/assets/industrialforegoing/textures/gui/*.png`: excluded;
  all UI uses Marrow's native `kit_vanilla` / `marrow.Ui` bevels.
- `src/main/resources/assets/industrialforegoing/lang/*.lang` (legacy 1.12
  format) and `lang/uk_ua` (malformed JSON, missing `.json` extension):
  excluded.
- `patchouli_books/**`, `data/industrialforegoing/recipe/manual.json`,
  `data/curios/**`, `data/industrialforegoing/curios/**`, and third-party
  compat code: excluded (optional `MarrowMC/accessories` interop is provided via
  `data/accessories/tags/item/{back,hat}.json` and `accessories.api.v1`).
- Leftover unreferenced legacy `black_hole*`, `dark_glass*`, `tinydryrubber*`,
  and `mob_essence*` models/textures (removed from upstream registration in
  1.21+): excluded.
- `gradle/`, `gradlew`, `gradlew.bat` (Apache-2.0 wrapper), `build.gradle`,
  `settings.gradle`, `META-INF/`, and all upstream Java sources: not copied.
  (Audit of all 451 upstream Java files confirmed 377 Buuz135 MIT headers, 74
  headerless files covered by the root MIT license, and zero GPL/LGPL/MPL/ARR
  files.)
