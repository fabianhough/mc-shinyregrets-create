# Mod Choices

Why each mod is in the pack. Minecraft 1.21.1, NeoForge 21.1.267. Last updated 2026-12-06.

## Principles
- **Pure NeoForge.** No Sinytra Connector or Fabric API layers (Continuity was rejected for this reason). Mods that bundle Forgified Fabric API modules internally (Sodium) are fine.
- **Why NeoForge 1.21.1.** Create's active development branch is `mc1.21.1/dev`; its 1.20.1 branch has been quiet since Nov 2025, and Create Aeronautics is NeoForge 1.21.1 only. Fabric 1.20.1 was evaluated and rejected: Create Fabric is a community port that trails (6.0.8.1 vs 6.0.10), and several add-ons have no Fabric build.
- **Vanilla++.** Vanilla plus performance, visual and UI mods and cohesive vanilla-style additions, with Create as the central content mod. "Cohesive" means balanced and in keeping with vanilla, not power-creep: Better Combat and Simply Swords fit; something like Apotheosis, which makes gear and progression overpowered, does not.
- **Community-proven and polished.** Prefer mods with a long track record that work cleanly together.
- **Onboarding first, then adventure in measured steps.** The pack's job is to get friends comfortable with modded Minecraft through Create, which provides the depth. Exploration content comes in once the group is comfortable, one step at a time: 0.7.0 adds new terrain, redesigned vanilla structures, small atmospheric structures and friendly critters, but no boss mods, dungeon overhauls or new progression systems (decided 2026-12-06; until then, structures were deliberately left out, decided 2026-11-21).
- **No magic system.** Ars Nouveau and Ars Creo were dropped (decided 2026-11-20).
- **Aeronautics is a separate integration effort**, not part of this pack's current build.
- **Modrinth only, stable releases only.** See the Rules in the [README](../README.md). Exceptions are listed under [Exceptions](#exceptions).
- **One pack for everyone.** The pack bundles everything (including shaders) so players who aren't familiar with mods get a complete setup from a single Modrinth install. The same `.mrpack` is used for the server.

Exact versions are pinned in each mod's metadata file under `mods/` and `shaderpacks/` (`*.pw.toml`), not in this doc.

**Side** is packwiz's marking from Modrinth's environment data: `client` means client-only (a server install skips it); `both` means client and server. It's recorded for reference; the pack is built as a single client-and-server monolith.

---

## Chosen mods (81)

### Performance and rendering
| Mod | Side | Why |
|---|---|---|
| [Sodium](https://modrinth.com/mod/sodium) | client | Core rendering engine. Chunk loading is noticeably smoother when flying fast. Create lists Sodium ≥ 0.6.9 as its optional floor. |
| [Sodium Extra](https://modrinth.com/mod/sodium-extra) | client | Rendering options, including a built-in FPS counter. |
| [Iris](https://modrinth.com/mod/iris) | client | Shader support. About 120 FPS average with a shader active. |
| [Lithium](https://modrinth.com/mod/lithium) | both | Game logic and tick performance. Create lists ≥ 0.14.7 as its optional floor. |
| [FerriteCore](https://modrinth.com/mod/ferrite-core) | both | Memory usage. |
| [ModernFix](https://modrinth.com/mod/modernfix) | both | Load time and memory. |
| [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) | client | GUI and text rendering. |
| [EntityCulling](https://modrinth.com/mod/entityculling) | client | Entity rendering. **Under retest:** earlier it dropped FPS from about 120 to about 100 (about 80 looking at a sheep) with shaders on. |
| [Colorwheel](https://modrinth.com/mod/colorwheel) | client | Bridges Create's Flywheel renderer and Iris shaders. Works with Complementary and Bliss. Do not combine with Iris Flywheel Compat (Colorwheel declares it incompatible on Modrinth). |
| [Colorwheel Patcher](https://modrinth.com/mod/colorwheel-patcher) | client | Shader-pack patches for Colorwheel. |
| [Clumps](https://modrinth.com/mod/clumps) | both | Merges nearby XP orbs into one entity, cutting lag around XP farms (Create: Enchantment Industry makes a lot of XP). |

### Shader packs (bundled)
| Shader pack | Side | Why |
|---|---|---|
| [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined) | both | Bundled so players don't have to find shaders themselves. |
| [Complementary Unbound](https://modrinth.com/shader/complementary-unbound) | both | Same. |
| [Bliss](https://modrinth.com/shader/bliss-shader) | both | Same. Works with Create via Colorwheel and Colorwheel Patcher. |

Shaders are bundled but chosen per player in Iris's shader menu. Modrinth publishes no environment data for shader packs, so packwiz marks them `both`; harmless on a server.

### Maps, recipes and information
| Mod | Side | Why |
|---|---|---|
| [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap) | both | Minimap. |
| [Xaero's World Map](https://modrinth.com/mod/xaeros-world-map) | both | World map. Create requires ≥ 1.40.2 for its built-in train-map overlay. |
| [JEI](https://modrinth.com/mod/jei) | both | The sole recipe viewer. Create ships a JEI plugin. EMI was tried and turned off: it added little over JEI, its UI scales a bit too large, and its recipe tree handles Create poorly. |
| [Jade](https://modrinth.com/mod/jade) | both | Block and entity info on look-at. |
| [Just Enough Resources](https://modrinth.com/mod/just-enough-resources-jer) | client | JEI pages for ore distribution by height, mob drops, dungeon loot and villager trades: answers the "where do I get X?" questions that drive progression. Chosen over Advanced Loot Info, which was tested and judged too much information (and is beta-only). Pinned to the only stable build, 1.6.0.57; newer builds are alphas. Added for 0.6.1. |
| [Just Enough Breeding](https://modrinth.com/mod/justenoughbreeding) | both | JEI pages showing what each animal breeds with. Added for 0.6.1. |
| [Just Enough Effect Descriptions](https://modrinth.com/mod/just-enough-effect-descriptions-jeed) | client | JEI pages describing every status effect. Added for 0.6.1. |
| [AppleSkin](https://modrinth.com/mod/appleskin) | both | Hunger and saturation display. |
| [Controlling](https://modrinth.com/mod/controlling) | client | Keybind search. |
| [Default Options](https://modrinth.com/mod/default-options) | client | Lets the pack ship default keybinds (from `config/defaultoptions/`) without overwriting players' own settings on updates. Added to resolve the B-key conflict between Sophisticated Backpacks and Xaero's Minimap (see [Caveats](caveats.md#b-key-opens-both-the-backpack-and-a-xaeros-waypoint-screen)). |
| [Mouse Tweaks](https://modrinth.com/mod/mouse-tweaks) | client | Inventory handling (drag, scroll and click transfers). |

### Stability and diagnostics
| Mod | Side | Why |
|---|---|---|
| [Neruina](https://modrinth.com/mod/neruina) | both | When an entity, block entity or item crashes while ticking, Neruina suspends it instead of letting it crash and brick the world. A safety net for a server full of Create contraptions. Suspended things are announced in chat with options to teleport to them, retry or kill them. |
| [spark](https://modrinth.com/mod/spark) | both | Performance profiler (`/spark profiler`, `/spark health`). Lightweight enough to leave installed; the tool for diagnosing lag on the server or a client. |

### Client polish and immersion
| Mod | Side | Why |
|---|---|---|
| [Freecam](https://modrinth.com/mod/freecam) | client | Detached camera for inspecting builds and contraptions. Added on purpose; it can see through walls, which is accepted for a friends server. |
| [Ok Zoomer](https://modrinth.com/mod/ok-zoomer) | client | Zoom key. |
| [AmbientSounds](https://modrinth.com/mod/ambientsounds) | client | Biome and environment ambience. |
| [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) | both | Reverb and sound occlusion. Beta-only on NeoForge 1.21.1; accepted as an exception given its track record (see [Exceptions](#exceptions)). |
| [BetterF3](https://modrinth.com/mod/betterf3) | client | Cleaner, configurable F3 debug screen. |
| [3D Skin Layers](https://modrinth.com/mod/3dskinlayers) | client | Renders the outer skin layer in 3D. |
| [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) | client | Held and dropped light sources (torches, lanterns and more) light up their surroundings. Without it, a friend holding a torch lit nothing unless shaders were on (Complementary and Bliss render handheld light themselves). Chosen over Sodium Dynamic Lights, which needs Sodium Options API and so is incompatible with Sodium 0.8.12 and newer. Integrates with Sodium's settings through Sodium's new Config API. Added for 0.6.1. |

### Combat
| Mod | Side | Why |
|---|---|---|
| [Better Combat](https://modrinth.com/mod/better-combat) | both | Weapon-specific attack animations and combos. Changes how melee feels without making gear overpowered, so it stays vanilla++. |
| [Simply Swords](https://modrinth.com/mod/simply-swords) | both | More weapon types and unique loot weapons. Integrates with Better Combat. |

### Gameplay and quality of life (vanilla++)
| Mod | Side | Why |
|---|---|---|
| [Carry On](https://modrinth.com/mod/carry-on) | both | Enabler for moving animals and relocating mob spawners. |
| [Nature's Compass](https://modrinth.com/mod/natures-compass) | both | Biome finder. Removes the frustration of hunting for a specific biome; fun over friction. |
| [Explorer's Compass](https://modrinth.com/mod/explorers-compass) | both | Structure finder, the companion to Nature's Compass (vanilla and modded structures). Same fun-over-friction reasoning; directly useful for finding a Nether Fortress for blazes. Kept at default settings (no XP cost, no durability, nothing blacklisted, coordinates shown; teleport only for creative/op/cheats). Added for 0.6.1. |
| [Sophisticated Backpacks](https://modrinth.com/mod/sophisticated-backpacks) | both | Backpacks that scale well, a clean answer to inventory pressure. |
| [Sophisticated Storage](https://modrinth.com/mod/sophisticated-storage) | both | Storage with upgrades. Briefly cut because backpacks already cover a lot, then kept for players who want the customization. |
| [Storage Drawers](https://modrinth.com/mod/storagedrawers) | both | Bulk drawer storage. Drawers register NeoForge's standard item handler, so Create funnels, chutes, mechanical arms and logistics blocks work with them without a compat mod. Whether drawers work as storage on a moving contraption is untested (the mod has no Create-specific code). The optional "Create: Storage Drawers compat" mod only changes drawer recipes to Create materials; not added. Added for 0.6.1. |
| [GraveStone Mod](https://modrinth.com/mod/gravestone-mod) | both | Death and graves. Chosen over Epitaphs: it integrates well with Xaero's and is less obnoxious than Epitaphs was on the ATM10 Aeronautics server. |
| [Gravestone x Curios API Compat](https://modrinth.com/mod/gravestone-x-curios-api-compat) | both | Grave handling for Curios slots, so worn backpacks come back. |
| [Curios API](https://modrinth.com/mod/curios) | both | Accessory slots. Crucial to the setup: GraveStone's Curios compat depends on it. Promoted from a dependency to a chosen mod. |
| [Lootr](https://modrinth.com/mod/lootr) | both | Per-player loot chests, so every player gets their own loot from each chest. |
| [Farmer's Delight](https://modrinth.com/mod/farmers-delight) | both | Food and cooking. The first content mod in the pack, in keeping with the vanilla feel. |
| [Easy Villagers](https://modrinth.com/mod/easy-villagers) | both | Villagers as items. |
| [Chimes](https://modrinth.com/mod/chimes) | both | Wind chimes. Added because it's cute. |
| [RightClickHarvest](https://modrinth.com/mod/rightclickharvest) | both | Right-click a grown crop to harvest and replant it, as in ATM. **Pack default: requires holding a hoe** (shipped in `config/rightclickharvest.json5`; the mod's own default is no hoe). Players see a one-time chat hint the first time they try without one. |
| [TrashSlot](https://modrinth.com/mod/trashslot) | both | A draggable trash slot in inventory screens (toggle with T while in an inventory). Familiar from ATM. |
| [Accelerated Decay](https://modrinth.com/mod/accelerated-decay) | both | Leaves decay quickly after a tree is cut, instead of lingering. Familiar from ATM. |
| [Waystones](https://modrinth.com/mod/waystones) | both | Teleporting between waystones, which turned out to be crucial for travel in this pack (moved from approved-when-needed, 2026-11-22). Xaero's Minimap has built-in Waystones support (on by default), and Xaero's World Map reads those waypoints, so discovered waystones appear on both maps without a compat mod. The separate "Xaero's Minimap & World Map - Waystones Compatibility" mod was considered and left out: it would add a second waypoint per waystone. Village waystones only generate in newly generated chunks. |
| [Supplementaries](https://modrinth.com/mod/supplementaries) | both | Vanilla-style blocks and items (jars, signposts, faucets, sconces, planters, ropes, sacks, a quiver, flax and more). Fits vanilla++. Requires Sodium 0.8.12 or newer (see [Caveats](caveats.md#supplementaries-requires-sodium-0812-or-newer)). Its worldgen (wild flax, road signs) only appears in newly generated chunks. |
| [Amendments](https://modrinth.com/mod/amendments) | both | Tweaks to vanilla blocks (wall lanterns, better cauldrons, hanging pots and more). Same team as Supplementaries. |
| [Comforts](https://modrinth.com/mod/comforts) | both | Sleeping bags (sleep anywhere without moving your spawn) and hammocks (skip the day). |
| [Crafting on a Stick](https://modrinth.com/mod/crafting-on-a-stick) | both | Portable workstations: crafting table, anvil, loom, grindstone, cartography table, stonecutter and smithing table on a stick. Use from the hand, or put one in a Curios slot and press **X** (pack default; the mod's default is V, which Easy Villagers already uses). Added for 0.6.1. |

### Create: core and integrations
| Mod | Side | Why |
|---|---|---|
| [Create](https://modrinth.com/mod/create) | both | The central content mod. |
| [Sophisticated Backpacks Create Integration](https://modrinth.com/mod/sophisticated-backpacks-create-integration) | both | Sophisticated and Create interoperate. |
| [Sophisticated Storage Create Integration](https://modrinth.com/mod/sophisticated-storage-create-integration) | both | Same, for Sophisticated Storage. |
| [Create: Enchantment Industry](https://modrinth.com/mod/create-enchantment-industry) | both | Create-path enchanting and XP. Pinned to the 2.4.x stable line; 2.5.x has been beta-only since Sept 2026. |
| [Create Slice & Dice](https://modrinth.com/mod/slice-and-dice) | both | Automates Farmer's Delight with Create. |
| [Create Cobblestone](https://modrinth.com/mod/create-cobblestone) | both | Cobblestone generation. |
| [Create Stuff 'N Additions](https://modrinth.com/mod/create-stuff-additions) | both | Create-style gear and items; the preferred choice over Create Jetpack for a jetpack. |
| [Steam 'n' Rails (NeoForge port)](https://modrinth.com/mod/create-steam-n-rails-1.21.1) | both | More train parts and track types. The official Steam 'n' Rails has no 1.21.1 build; this is the community NeoForge port, which Just Create SMP 2 runs without problems. Pinned to the stable 0.2.1; 0.3.0 is beta. |
| [Create: Liquid Fuel](https://modrinth.com/mod/create-liquid-fuel) | both | Liquid fuels for blaze burners. Used by Just Create SMP 2 without problems. |

### Create: decor and building
| Mod | Side | Why |
|---|---|---|
| [Create: Design n' Decor](https://modrinth.com/mod/create-design-n-decor) | both | Industrial decor blocks. The main decor mod: it covers what Create Deco and Vibrant Vaults add (including shipping-container vaults) and more. |
| [Copycats+](https://modrinth.com/mod/copycats) | both | Shaped copycat blocks (still testing). |
| [Create Deco](https://modrinth.com/mod/create-deco) | both | Added by choice. Earlier saw an x-ray glitch when breaking a middle block of a shipping container. Overlaps Design n' Decor. |
| [Create Encased](https://modrinth.com/mod/create-encased) | both | Added by choice (extra Create casings and components). |
| [Create: Vibrant Vaults](https://modrinth.com/mod/create-vibrant-vaults) | both | Added by choice. Overlaps Design n' Decor's shipping-container vaults. |

### World generation and structures (0.7.0)
New terrain and structures only appear in newly generated chunks; seams at the edge of land explored before 0.7.0 are accepted.

| Mod | Side | Why |
|---|---|---|
| [Terralith](https://modrinth.com/mod/terralith) | both | About 95 new biomes and reworked vanilla ones, using only vanilla blocks. Chosen over Tectonic and Lithosphere for its variety per distance travelled (tested 2026-12-06). Can't be removed from a world once added. |
| [Terralith: ReStoned](https://modrinth.com/mod/terralith-restoned) | both | Official add-on that restores the vanilla andesite, diorite and granite blobs Terralith moves into cave biomes (andesite matters for early Create). |
| [Towns and Towers](https://modrinth.com/mod/towns-and-towers) | both | More kinds of villages and pillager outposts. |
| [Structory](https://modrinth.com/mod/structory) | both | Small atmospheric structures (ruins, cottages, graveyards) with loot. Same team as Terralith. |
| [Structory: Towers](https://modrinth.com/mod/structory-towers) | both | Towers in the same style. Pinned to 1.0.16; see [Caveats](caveats.md#structory-towers-1017-wont-load). |
| [YUNG's Better Nether Fortresses](https://modrinth.com/mod/yungs-better-nether-fortresses) | both | Redesigns of existing vanilla structures into real adventure destinations, without adding more structures to the world. |
| [YUNG's Better Strongholds](https://modrinth.com/mod/yungs-better-strongholds) | both | As above. |
| [YUNG's Better Witch Huts](https://modrinth.com/mod/yungs-better-witch-huts) | both | As above. |
| [YUNG's Better End Island](https://modrinth.com/mod/yungs-better-end-island) | both | As above; reworks the dragon fight's island. |
| [YUNG's Better Desert Temples](https://modrinth.com/mod/yungs-better-desert-temples) | both | As above. Rare, so it doesn't crowd the world. |
| [YUNG's Better Jungle Temples](https://modrinth.com/mod/yungs-better-jungle-temples) | both | As above. Rare. |
| [YUNG's Better Ocean Monuments](https://modrinth.com/mod/yungs-better-ocean-monuments) | both | As above. Rare. |

YUNG's Better Mineshafts and Better Dungeons are left out as the ones most likely to feel overwhelming.

### Creatures (0.7.0)
| Mod | Side | Why |
|---|---|---|
| [Critters and Companions](https://modrinth.com/mod/critters-and-companions) | both | 16 small, mostly friendly creatures, most tameable with a useful perk. Removes nothing from vanilla. |

---

## Dependencies (installed automatically, not chosen)

Traced from Modrinth's dependency data (what packwiz uses) and cross-checked against each jar's `neoforge.mods.toml`.

| Library | Side | Required by |
|---|---|---|
| [Sophisticated Core](https://modrinth.com/mod/sophisticated-core) | both | Sophisticated Backpacks, Sophisticated Storage, and both Create integrations |
| [Create: Dragons Plus](https://modrinth.com/mod/create-dragons-plus) | both | Create: Enchantment Industry |
| [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge) | both | Create Slice & Dice, Fzzy Config |
| [Architectury API](https://modrinth.com/mod/architectury-api) | both | Simply Swords, Simply Tooltips, RightClickHarvest, JamLib, Accelerated Decay, Critters and Companions; also Create Cobblestone (listed on Modrinth; that jar doesn't declare it) |
| [BaguetteLib](https://modrinth.com/mod/baguettelib) | both | Gravestone x Curios API Compat |
| [Searchables](https://modrinth.com/mod/searchables) | client | Controlling |
| [MezzConfig](https://modrinth.com/mod/mezzconfig) | both | JEI (beta-only; see [Exceptions](#exceptions)) |
| [Cloth Config API](https://modrinth.com/mod/cloth-config) | both | BetterF3, Better Combat, Cristel Lib |
| [playerAnimator](https://modrinth.com/mod/playeranimator) | both | Better Combat (beta-only; see [Exceptions](#exceptions)) |
| [CreativeCore](https://modrinth.com/mod/creativecore) | both | AmbientSounds |
| [Fzzy Config](https://modrinth.com/mod/fzzy-config) | both | Simply Swords, Simply Tooltips |
| [Simply Tooltips](https://modrinth.com/mod/simply-tooltips) | client | Simply Swords |
| [Balm](https://modrinth.com/mod/balm) | both | Default Options, TrashSlot, Waystones |
| [JamLib](https://modrinth.com/mod/jamlib) | both | RightClickHarvest |
| [Moonlight Lib](https://modrinth.com/mod/moonlight) | both | Supplementaries, Amendments |
| [Configurable](https://modrinth.com/mod/configurable) | both | Neruina |
| [Lithostitched](https://modrinth.com/mod/lithostitched) | both | Terralith |
| [YUNG's API](https://modrinth.com/mod/yungs-api) | both | All seven YUNG's structure mods |
| [Cristel Lib](https://modrinth.com/mod/cristel-lib) | both | Towns and Towers |
| [GeckoLib](https://modrinth.com/mod/geckolib) | both | Critters and Companions |
| [YetAnotherConfigLib (YACL)](https://modrinth.com/mod/yacl) | both | Critters and Companions |

Bundled inside other jars (no separate file):
- **Flywheel, Ponder, Registrate:** inside Create.
- **Forgified Fabric API modules:** inside Sodium.
- **MezzConfig 0.6.6:** inside JEI, in addition to the standalone MezzConfig above. NeoForge loads the newest copy present.
- **XaeroLib:** inside both Xaero's Minimap and Xaero's World Map.
- **Wrench Wrapper:** inside Ok Zoomer.
- **Kuma API:** inside Balm.
- **Cloth Config 15.0.128:** inside Freecam. NeoForge loads the newest copy present, so the standalone Cloth Config (15.0.140) is used.
- **Jankson:** inside JamLib and Fzzy Config.
- **MixinSquared, Sable Companion:** inside Supplementaries.
- **SpectreLib:** inside Comforts.
- **CodecUI:** inside Moonlight Lib.
- **Apollib:** inside Lithostitched.

### Dependency tree

Required dependencies only. A mod's children require it.

```
Create  (bundles Flywheel, Ponder, Registrate)
├── Create: Dragons Plus
│   └── Create: Enchantment Industry      (also requires Create)
├── Create Slice & Dice                   (also requires Kotlin for Forge)
├── Create Cobblestone                    (also requires Architectury API)
├── Steam 'n' Rails (NeoForge port)
├── Create: Liquid Fuel
├── Create: Design n' Decor
├── Copycats+
├── Create Deco
├── Create Encased
├── Create: Vibrant Vaults
├── Sophisticated Backpacks Create Integration   (also requires Sophisticated Backpacks)
└── Sophisticated Storage Create Integration     (also requires Sophisticated Storage)

Sophisticated Core
├── Sophisticated Backpacks
└── Sophisticated Storage

Sodium
├── Sodium Extra
└── Iris
    └── Colorwheel

Curios API ─┐
GraveStone ─┼── Gravestone x Curios API Compat
BaguetteLib ┘

Kotlin for Forge
└── Fzzy Config
    ├── Simply Tooltips                   (also requires Architectury API)
    │   └── Simply Swords                 (also requires Fzzy Config, Architectury API)
    └── Simply Swords

Cloth Config ──────┬── BetterF3
playerAnimator ────┴── Better Combat      (requires both)

Balm ──────────┬── Default Options
               ├── TrashSlot
               └── Waystones
JamLib ──────── RightClickHarvest     (both also require Architectury API)
Architectury ── Accelerated Decay
Moonlight Lib ─┬── Supplementaries
               └── Amendments
Configurable ── Neruina
Lithostitched ─ Terralith
YUNG's API ──── YUNG's Better Nether Fortresses, Strongholds, Witch Huts, End Island,
                Desert Temples, Jungle Temples, Ocean Monuments
Cloth Config ── Cristel Lib ── Towns and Towers
GeckoLib ──────┐
YACL ──────────┼── Critters and Companions
Architectury ──┘
CreativeCore ── AmbientSounds
Searchables ─── Controlling
MezzConfig ──── JEI
JEI ─────────── Just Enough Resources
```

Everything else (Lithium, FerriteCore, ModernFix, ImmediatelyFast, EntityCulling, Colorwheel Patcher, Clumps, Xaero's, Jade, AppleSkin, Mouse Tweaks, Freecam, Ok Zoomer, Sound Physics Remastered, 3D Skin Layers, spark, Carry On, Nature's Compass, GraveStone, Lootr, Farmer's Delight, Easy Villagers, Chimes, Comforts, Crafting on a Stick, Storage Drawers, LambDynamicLights (bundles its own libraries), Just Enough Breeding, Just Enough Effect Descriptions, Explorer's Compass, Terralith: ReStoned, Structory, Structory: Towers) stands alone. Create Stuff 'N Additions declares no dependency on Create at all, on Modrinth or in its jar; it works because Create is in the pack.

---

## Exceptions

Departures from the pack rules, decided case by case.

| Mod | Rule | Why accepted |
|---|---|---|
| MezzConfig 0.7.1 (beta) | Stable only | Required by JEI and has never had a stable release on Modrinth. See [Caveats](caveats.md#jei-bundles-mezzconfig-and-modrinth-also-lists-it-as-a-separate-dependency). |
| playerAnimator 2.0.4 (beta) | Stable only | Required by Better Combat; no stable NeoForge 1.21.1 build exists (decided 2026-11-21). |
| Sound Physics Remastered 1.5.2 (beta) | Stable only | No stable NeoForge 1.21.1 build. Accepted given its track record (57M downloads); client-side sound only, easy to remove (decided 2026-11-21). |

Not exceptions, but worth knowing: Iris (`1.8.14-beta.1`) and Ok Zoomer (`10.0.0-beta.13`) have "beta" in their version numbers, yet their authors published them on Modrinth as releases.

---

## Planned updates
The roadmap as of 2026-12-06. Mods listed here are intended, not yet added; each update still goes through the usual research, local test and PR.

### 0.7.0: worldgen and critters (shipped)
New things to find in the world, without changing how the game is played. Shipped 2026-12-06; the mods are listed under [World generation and structures](#world-generation-and-structures-070) and [Creatures](#creatures-070).

If chunk generation lags while exploring the new terrain, use Chunky (approved, add when needed) to pre-generate after these mods are in. C2ME was considered and not chosen: every NeoForge 1.21.1 build is alpha, and it warns that modded world generators may conflict with it.

### 0.8.0: Create
Create Aeronautics plus a set of Create add-ons, chosen from [Create considerations](#create-considerations) when the time comes.

### Decor
Once the group is past the End and into creative building, decor comes in as patch releases, chosen from [Decor considerations](#decor-considerations).

## Under consideration
| Mod | Notes |
|---|---|
| [Crafting Tweaks](https://modrinth.com/mod/crafting-tweaks) | Rotate, balance, spread or clear crafting grids; right-click the output to craft a full stack. Stable, needs only Balm; Sophisticated Backpacks and Storage list it as an optional integration. Its hold-**W** transfer may overlap Create's hold-W Ponder in inventory screens (untested). Considered for later (2026-12-05). |
| [Shuffle](https://modrinth.com/mod/shuffle) | Places a random block from your hotbar each time you build, for textured walls and floors. A nice tool, not wanted yet (2026-12-06). |
| [Entity Model Features](https://modrinth.com/mod/entity-model-features) / [Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures) | Client-side support for resource packs with custom, random or emissive mob models and textures (OptiFine format). Only useful if we adopt such resource packs (2026-12-06). |
| [C2ME](https://modrinth.com/mod/c2me-neoforge) | Faster chunk generation and loading. Terralith is now in the pack (0.7.0); revisit if chunk generation lags and Chunky isn't enough. Every NeoForge 1.21.1 build is alpha, and it warns that modded world generators may conflict with it (2026-12-06). |
| [FancyMenu](https://modrinth.com/mod/fancymenu) | Customizes the title screen and other menus. Mostly pack branding (2026-12-06). |
| [Streams Reflowing](https://modrinth.com/mod/streams-reflowing) | Streams that follow the terrain downhill, lakes at different heights, rivers that flow toward the ocean. Also changes how all water flows (a config toggle), which might affect Create water setups (untested). Needed on client and server. Interesting, not a priority (2026-12-06). |
| [Tectonic](https://modrinth.com/mod/tectonic) | Terrain-shape overhaul: continents, huge mountain ranges, deeper oceans. Adds no biomes; works with Terralith (and adds island volcanoes with it). In testing it felt overwhelming, with less variety per distance travelled (2026-12-06). |
| [Lithosphere](https://modrinth.com/mod/lithosphere) | Terrain-shape overhaul in the same space as Tectonic, and makes biomes larger. Needs Lithostitched. Replaces the same overworld terrain file as Terralith with no compatibility layer, so it is an alternative to Terralith, not an add-on. Tested as a swap for Terralith: large single-biome stretches look great (good for a city-scale build world), but it lacks the variety per distance that Terralith gives, the same downside as Tectonic. It also seemed slower to generate new chunks than Terralith (casual observation, not measured) (2026-12-06). |
| [Dusty Decorations](https://modrinth.com/mod/dusty-decorations) | Rustic port and market decor. Its page calls it a work in progress (2026-12-06). |
| [Touhou Little Maid](https://modrinth.com/mod/touhou-little-maid) | Maid companions. Tested in a creative world before 0.6.1: interesting, but adds more bulk than expected (for example, it replaces slime mobs with its own versions). Set aside (2026-12-05). |
| [Naturalist](https://modrinth.com/mod/naturalist) | About 45 realistic animals, including predators (bears, alligators, lions, sharks and more). Removes vanilla farm animals from savannas and swamps and pigs from forests; adds ant hills. Each creature can be disabled in its config. No dependencies. Cool, but tough to fit right now (2026-12-06). |

### Create considerations
Create add-ons we probably intend to add, with more thought, when the time is right; still not certain they're worth it. Likely to come in together as a later Create-focused update alongside Create Aeronautics (2026-12-06).

| Mod | Notes |
|---|---|
| [Create Aeronautics](https://modrinth.com/mod/create-aeronautics) | Airships, planes and cars built from contraptions. Needs Sable (physics library). A major addition of its own (0.7.0-scale). Related compat to check then: Carry On + Create Aeronautics Compat (we have Carry On) and Sable: Physics Compat. |
| [Create: Pattern Schematics](https://modrinth.com/mod/create-pattern-schematics) | Repeating schematics for the schematicannon. Useful and low-impact; too early in the world's Create progress to matter yet. |
| [Create: The Factory Must Grow](https://modrinth.com/mod/create-tfmg) | Oil, heavy industry and a long new production chain. A big gameplay addition (0.7.0-scale). |
| [Create Railways Navigator](https://modrinth.com/mod/create-railways-navigator) | Route planning and timetables for trains. Hard to judge until the world has trains. |
| [Create: Shuffle Filter](https://modrinth.com/mod/create-shuffle-filter) | A filter that makes deployers place random blocks from a list. |
| [Create: Interiors](https://modrinth.com/mod/interiors) | Chairs, kelp seats and sofas that work as seats on contraptions and trains. |
| [Create: Bells & Whistles](https://modrinth.com/mod/bellsandwhistles) | 36 train-themed decor and utility blocks: station platforms, headlights, a "Metro" palette, grab bars, train pilots. |
| [Create: Blocks & Bogies](https://modrinth.com/mod/blocks-bogies) | Cosmetic bogie styles chosen from a menu. Doesn't need Steam 'n' Rails. |
| [Create: Ornithopter Glider](https://modrinth.com/mod/create-ornithopter-glider) | A simple Create-styled glider. |

### Decor considerations
Decor mods we probably intend to add, with more thought, when the time is right; still not certain they're worth it (2026-12-06). All add blocks, so they're needed on clients too.

| Mod | Notes |
|---|---|
| [Chipped](https://modrinth.com/mod/chipped) | Over 11,000 vanilla-style variants of vanilla blocks, made at seven workbenches. Too many options for now. Needs Athena and Resourceful Lib. |
| Macaw's | Vanilla-style building pieces, one mod per type: [Doors](https://modrinth.com/mod/macaws-doors), [Windows](https://modrinth.com/mod/macaws-windows), [Bridges](https://modrinth.com/mod/macaws-bridges), [Fences and Walls](https://modrinth.com/mod/macaws-fences-and-walls), [Lights and Lamps](https://modrinth.com/mod/macaws-lights-and-lamps), [Stairs and Balconies](https://modrinth.com/mod/macaws-stairs), [Trapdoors](https://modrinth.com/mod/macaws-trapdoors). Which ones is still to be decided. |
| [Immersive Paintings](https://modrinth.com/mod/immersive-paintings) | Custom paintings from dragged-in images, screenshots or URLs, pixelated to fit; the server stores the images (config limits bandwidth and storage). |

### Approved, add when needed
Already vetted as OK to add; not in the pack yet only because they aren't needed now (the servers will be small). If a need comes up, add them to the pack for everyone, without re-litigating whether they belong (decided 2026-11-21).

| Mod | Notes |
|---|---|
| Open Parties and Claims | Claims aren't needed on a small server. Just Create SMP 2 uses FTB Chunks instead. Xaero's maps list it as an optional integration. |
| Reese's Sodium Options | A nicer video settings screen for Sodium; Sodium Extra lists it as an optional pairing. |
| [Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat) | Proximity voice chat. Has a stable NeoForge 1.21.1 build (newest is beta; pin the stable one). Pairs with Sound Physics Remastered. Needs a UDP port opened on the server (itzg: expose it in the container). |
| [Chunky](https://modrinth.com/mod/chunky) | Pre-generates chunks so exploring doesn't make the server generate terrain live. Server-side tool; run before players join. Note: structure mods added later won't appear in pre-generated chunks. |

### Candidates for categories not yet filled
Each has a NeoForge 1.21.1 build, either checked on its own page or present in ATM10's modlist. None are decided.
- **Terrain and biomes:** Regions Unexplored, Oh The Biomes We've Gone. (Terralith shipped in 0.7.0; Tectonic and Lithosphere were tested and not chosen. Tectonic and Terralith were in the pack from 0.3.0 to 0.4.0 and were removed on 2026-11-21, when vanilla world generation was enough of a novelty.)
- **Structures and dungeons:** Dungeon Crawl, Integrated Dungeons and Structures, Deeper and Darker. (The structure set for 0.7.0 is chosen; see [Planned updates](#planned-updates).)
- **Weapons and gear (no magic):** Artifacts, Relics.
- **Mobs and bosses:** L_Ender's Cataclysm; Alex's Mobs (unofficial 1.21.1 port only).
- **Ideas from Just Create SMP 2:** FTB Chunks, Vanilla Backport and Copper Age Backport for vanilla catch-up, KubeJS and LootJS for scripting (needed for found-versus-made gear).

