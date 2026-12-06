# Caveats and Known Issues

Quirks, conflicts and things to watch for that we've found while building the pack. Each entry says what we saw, what we did about it (often nothing), and what to check if something breaks.

Working policy: we trust packwiz's dependency handling. If packwiz adds a file because Modrinth lists it as required, it stays unless it breaks something in testing.

---

## Tooling (packwiz)

### packwiz picks the newest version regardless of release channel
- **Seen:** 2026-11-21, while adding JEI and Create: Enchantment Industry.
- **Detail:** `packwiz modrinth add` (and `packwiz update`) choose the most recently published version, betas included. Confirmed in packwiz's source (`modrinth/modrinth.go`, `getLatestVersion`).
- **Action:** stable versions are pinned with `--version-id` when adding. **`packwiz update --all` would bump JEI and Enchantment Industry to betas, and Just Enough Resources to an alpha**, so check channels after any update.

### packwiz warns about Moonlight Lib's version numbers
- **Seen:** 2026-11-22, adding Supplementaries.
- **Detail:** packwiz printed "Modrinth versions for Moonlight Lib inconsistent between latest version number and newest release date (neoforge_1.21-2.18.11 vs 1.21.1-3.8.3)". Moonlight changed its version naming, so sorting by version number picks an old build. packwiz goes by release date, which picked the correct, newest stable 1.21.1-3.8.3.
- **Action:** none. If `packwiz update` ever proposes an older Moonlight, this naming change is why; pin with `--version-id`.

### Some Modrinth environment values are unknown to packwiz
- **Seen:** 2026-11-21.
- **Detail:** Xaero's Minimap and World Map, CreativeCore and Sound Physics Remastered publish `client_only_server_optional`, and the shader packs publish `unknown`. packwiz doesn't recognise these and marks them `both` (client and server). FerriteCore's, Balm's and spark's `client_or_server` also becomes `both`, with a warning. Added in 0.7.0: GeckoLib (`client_only_server_optional`), Cristel Lib and Towns and Towers (`server_only_client_optional`), also marked `both`.
- **Action:** none. Harmless for a single client-and-server pack.

---

## Gameplay and configuration

### B key opens both the backpack and a Xaero's waypoint screen
- **Seen:** 2026-11-21, testing v0.2.0.
- **Detail:** Sophisticated Backpacks' open-backpack key and Xaero's Minimap "New Waypoint" key (`gui.xaero_new_waypoint`) both default to B.
- **Decision:** B opens the backpack only; "New Waypoint" is **unbound**.
- **Status:** fixed in v0.3.1. The defaults ship in `config/defaultoptions/keybindings.txt`, generated in Prism with `/defaultoptions saveKeys` (not `saveAll`, so personal graphics settings aren't shipped). Default Options applies these as the defaults; players' own rebinds persist across updates.
- **Maintenance:** the file records a default for every key that existed when it was saved. Keys from mods added later use their own defaults until the file is regenerated, and a mod changing one of its default keys won't take effect while the file pins the old one. Regenerate the same way when keybinds need changing.

### Other keys bound more than once (untested)
- **Seen:** 2026-11-21, in the saved keybindings file.
- **Detail:** most duplicates are context-specific and fine (JEI keys only act in its overlay, Create's Alt keys in their own menus, Backpacks' toggle-upgrade keys use Alt). Possible real overlaps:
  - **C:** Ok Zoomer (zoom), Sophisticated Backpacks (inventory interaction), Easy Villagers (cycle trades) and vanilla's save-toolbar activator (creative only).
  - **G:** Curios (open accessories) and Simply Tooltips (cycle tooltip tab, only while a tooltip is shown).
  - **]:** Xaero's (open settings) and Sophisticated Core (transfer to inventory, inside storage screens).
- **Action:** none yet. If any of these get in the way, rebind and regenerate the file.

### The pack ships a RightClickHarvest config
- **Seen:** 2026-11-22.
- **Detail:** `config/rightclickharvest.json5` sets `requireHoe: true` (the mod's default is `false`); the other values match the mod's 4.7.2 defaults. It's included in the `.mrpack` as an override file, so it reaches clients and the server.
- **Action:** to change a pack default, change this file in the repo, not in an instance or on the server. A pack update may reset the file to the pack's version. After deploying, check that `/data/config/rightclickharvest.json5` on the server shows `requireHoe: true`, since that's the copy that controls multiplayer.

### Team-visible waystones don't get Xaero's waypoints
- **Seen:** 2026-12-05, on the server.
- **Detail:** Xaero's Minimap's built-in Waystones support (`SupportWaystones`) creates waypoints only for waystones with **Activation** visibility (once the player has activated them) or **Global** visibility, plus sharestones. Waystones 21.1.47 also offers **Team** and **Shard only** visibility, which Xaero's code doesn't handle, so those waystones never get a waypoint. Confirmed from both jars.
- **Action:** on this friends-only server, use **Global** visibility instead of Team (same practical effect), or leave waystones on Activation. The separate Xaero's/Waystones compat mod is unlikely to help (it reacts to activation) and would duplicate the other waypoints.

### Worldgen mods need deciding before the server world
- **Seen:** 2026-11-21, while Tectonic and Terralith were in the pack (0.3.0 to 0.4.0; removed before any server world existed).
- **Detail:** terrain and biome mods shape chunks as they generate. Per Terralith's Modrinth page, it can't be removed from an existing world and shouldn't be added to one. Adding a worldgen mod later leaves a visible seam between old and new terrain; removing one can break the world.
- **Action:** decide worldgen mods before the server's world is created. Structure mods are gentler: they generally only affect newly generated chunks.
- **Decision (2026-12-06):** Terralith shipped in 0.7.0 on the existing server world; seams at the edge of explored land are accepted, and the group will head out to fresh territory (via the Nether, with Waystones for travel). Terralith can't be removed from this world now.
- **Stone:** Terralith moves granite, diorite and andesite into dedicated cave biomes, which would make andesite (core to early Create) harder to find. Terralith: ReStoned is in the pack to restore the vanilla blobs.

### Terralith leaves odd generation at chunk borders
- **Seen:** 2026-12-06, testing 0.7.0 locally.
- **Detail:** some chunk borders show leftovers such as floating blocks, where features from one chunk don't line up with terrain in the next. Cosmetic; it doesn't affect play.
- **Action:** none. On the server, expect visible seams where 0.7.0 terrain meets land generated before it (see [Worldgen mods need deciding before the server world](#worldgen-mods-need-deciding-before-the-server-world)).

### Critters and Companions: baby snail sit animation fails to load
- **Seen:** 2026-12-06, testing 0.7.0.
- **Detail:** Critters and Companions 2.7.0 logs an error parsing `baby_snail.animation.json`: the "sit" animation puts an easing name (`"easeInOutSine"`) inside a `vector` array where numbers belong. Only that one animation is skipped; everything else loads.
- **Action:** none. Cosmetic; check whether a later version fixes it.

---

## Duplicate and bundled files

### JEI bundles MezzConfig, and Modrinth also lists it as a separate dependency
- **Seen:** 2026-11-21.
- **Detail:** JEI 19.64.0.455 ships MezzConfig 0.6.6 inside its jar. Its Modrinth listing also marks MezzConfig as required, so packwiz adds the standalone MezzConfig 0.7.1 (beta). NeoForge loads the newest copy present, so 0.7.1 is used, not the copy JEI was built with. MezzConfig has never had a stable release, so it's one of the pack's beta exceptions (logged under [Exceptions](mod-choices.md#exceptions)).
- **Earlier testing:** the pre-packwiz Prism setup ran JEI 19.70.0.467 (a beta) with MezzConfig 0.6.9. The pack now uses stable JEI 19.64.0.455, so JEI behaviour may differ slightly from that testing.
- **Action:** kept, per the working policy. If JEI's config screen misbehaves, try removing the standalone MezzConfig (`packwiz remove mezzconfig`) so JEI's bundled copy is used.

### Freecam bundles its own Cloth Config
- **Seen:** 2026-11-21; corrected 2026-11-22.
- **Detail:** Freecam's jar carries Cloth Config 15.0.128 in `META-INF/jars/`, declared through `META-INF/jarjar/metadata.json`, so NeoForge does load it (the folder name doesn't matter; the metadata does). With the standalone Cloth Config 15.0.140 also present, NeoForge uses the newer copy. JamLib and Fzzy Config bundle Jankson the same way.
- **Action:** none. (The first version of this entry said NeoForge ignores that folder; it doesn't, as long as the metadata points there.)

---

## Unofficial ports

### Steam 'n' Rails is a community NeoForge port
- **Seen:** 2026-11-21.
- **Detail:** the official Steam 'n' Rails (by IThundxr) has no 1.21.1 build. The pack uses "Steam 'n' Rails Neoforge" (`create-steam-n-rails-1.21.1`, by PoppyBlossom), a separate Modrinth project. Just Create SMP 2 runs it without problems. Pinned to stable 0.2.1; the 0.3.0 line is beta.
- **Action:** none. Worth watching for an official 1.21.1 release, which would be the one to switch to. Bug reports go to the port, not the official project.

---

## Broken releases (pinned around)

### Structory: Towers 1.0.17 won't load
- **Seen:** 2026-12-06, testing 0.7.0.
- **Detail:** the 1.0.17 jar's `META-INF/neoforge.mods.toml` has no `modLoader=` line, so NeoForge rejects it with an InvalidModFileException and the game won't start. Every earlier version has the line.
- **Action:** pinned to 1.0.16 with `--version-id ioKwCTuD`. `packwiz update` would pick 1.0.17 again; only move past 1.0.16 once a fixed version exists.

---

## Version coupling between mods

### Supplementaries requires Sodium 0.8.12 or newer
- **Seen:** 2026-11-22.
- **Detail:** Supplementaries 4.1.4 declares Sodium below `0.8.12-beta.1` incompatible: Sodium 0.8.12 changed its integration API and Supplementaries' fluid-rendering compat (`CompatSodiumFluidRendererMixin`, client-only, optional) targets the new one. The pack runs Sodium 0.8.13; all ten Sodium classes the mixin uses exist in it.
- **Action:** never downgrade Sodium below 0.8.12 while Supplementaries is in the pack; the game would refuse to start and name the conflict.

## Metadata mismatches (Modrinth vs. the jar)

Modrinth's dependency list (what packwiz uses) doesn't always match what the jar itself declares in `META-INF/neoforge.mods.toml` (what NeoForge enforces at startup). None of these block anything; they explain why a file is or isn't present.

| Mod | Modrinth says | Jar says |
|---|---|---|
| Create Cobblestone | Requires Architectury API | No Architectury requirement |
| Iris | Requires Sodium | No Sodium requirement |
| Create Deco | No dependencies | Requires Create |
| Create: Dragons Plus | (pulled in as a dependency) | Requires Create |
| Create: Vibrant Vaults | Requires Create, pinned to 6.0.2 | Accepts the pack's Create 6.0.10 |
| Create: Liquid Fuel | No dependencies | Requires Create |
| Create Stuff 'N Additions | No dependencies | No dependencies (still needs Create to do anything) |
| LambDynamicLights | Requires Fabric API | The NeoForge jar needs no Fabric API; its own libraries (API, SpruceUI, Yumi, PrideLib) are bundled. packwiz tried to add Fabric API, found no NeoForge build and skipped it. |

---

## Unexplained but working

### Minecraft version range appears to exclude 1.21.1
- **Seen:** 2026-11-21, during the jar requirement check.
- **Detail:** Iris, JEI, Nature's Compass and Explorer's Compass declare `versionRange = "[1.21,1.21.1)"` for Minecraft, which read literally excludes 1.21.1 (Maven's own range code confirms that reading). Why it works is unknown.
- **Observed:** all three load fine on 1.21.1; tested in Prism across v0.1.0 to v0.3.1.
- **Action:** none. If a future update of one of these refuses to start with a version error, look here first.
