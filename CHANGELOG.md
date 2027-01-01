<!-- markdownlint-disable MD013 -->

# Changelog

This changelog tracks public-facing releases and repository documentation for **Still Watching**.

V3.0.4 is published as a GitHub Release with an attached modpack archive. As of January 1, 2027, the CurseForge project still lists V3.0.3 as its latest file. Check the publication channel and exact version before downloading; the GitHub source-code ZIP is not the modpack archive.

---

## Current Documented Release

| Field | Value |
| --- | --- |
| Project | Still Watching |
| Current documented release | Still Watching V3.0.4 |
| Inventory baseline | Still Watching V3.0.0 |
| Minecraft | `1.20.1` |
| Loader | Forge |
| Java | Java `17` where required |
| CurseForge Project ID | `1420406` |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred |
| Documented content entries | 63 mods, libraries, shaders, and resource packs (V3.0.0 inventory) |
| V3.0.4 package archive | [GitHub Release V3.0.4](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4) |
| Latest CurseForge file | V3.0.3 (as listed January 1, 2027) |
| Repository license | Apache-2.0 for original repository files only |

---

## Still Watching V3.0.4 — Performance & Maintenance Update

V3.0.4 updates the three maintained Still Watching components and refreshes pack configuration files while retaining the established V3.0.x experience.

### Component updates

| Component | Included version |
| --- | --- |
| [Still Watching Core](https://github.com/SoumyajitXD/Still-Watching-Core) | **V1.1.1** |
| [Compilium](https://github.com/SoumyajitXD/Compilium/tree/Forge1.20.1) | **V1.1.0** |
| [Zepholume Shaders](https://github.com/SoumyajitXD/Zepholume-Shaders) | **V1.1.2** |

### Configuration

- Updated configuration files are included in V3.0.4.
- The exact configuration paths, keys, previous values, new values and migration effects are not itemized in this changelog. Review the release files before carrying custom configurations forward.

### Repository and inventory notes

- The repository includes `Releases/Still Watching-3.0.4.zip` and the CurseForge export manifest at `Still-Watching/manifest.json`, which declares version `3.0.4`.
- The 63-entry inventory in [latest-modlist.md](./latest-modlist.md) remains a V3.0.0 project-name baseline; it is not an audited list of exact V3.0.4 file versions.
- Use the [GitHub V3.0.4 release](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4) for the V3.0.4 package archive. CurseForge currently lists V3.0.3; check the Files page for its separately published releases.

### Upgrade Notes

Back up the complete profile, custom configurations and worlds before updating. Install V3.0.4 in a separate profile first, review configuration changes before restoring custom files, and test a disposable world/save copy. Avoid copying the entire old configuration directory over the updated files.

---

## Still Watching V3.0.3 — Maintenance Update

V3.0.3 is a minor maintenance release with updated mods and fixed configuration files.

### What is established

- Updated mods are included in the release.
- Configuration files were fixed.
- This is a minor maintenance update to the V3.0.x pack, not a documented major progression or content overhaul.

### What is not itemized in this repository

- Exact updated mod names, bundled versions, CurseForge file IDs, or a complete add/remove list.
- Specific configuration filenames, keys, old/new values, or migration effects.
- Pack-wide startup, gameplay, performance, multiplayer, or dedicated-server qualification.

The 63-entry inventory in [latest-modlist.md](./latest-modlist.md) remains the V3.0.0 project-name baseline, not an audited V3.0.3 distribution manifest. Use the [CurseForge Files page](https://www.curseforge.com/minecraft/modpacks/still-watching/files) to verify the actual downloadable files.

### Upgrade Notes

Back up the complete profile, custom configuration files and worlds before updating. Install V3.0.3 separately first, review configuration changes before restoring custom files, and test a disposable world/save copy. Do not treat a repository ZIP or documentation snapshot as a playable installer or dedicated-server pack.

---

## Still Watching V3.0.2 — Maintenance Update

The checked-in CurseForge description characterizes V3.0.2 as a minor maintenance update over V3.0.1. It says the release includes updated mods and configuration refinements while retaining the V3.0.1 progression and visual baseline.

The repository contains `Releases/Still Watching-3.0.2.zip`. Its presence is not evidence of the exact CurseForge distribution manifest or successful Minecraft runtime testing. The exact changed mod files, file IDs, configuration keys and values have not been supplied in the repository documentation.

### What is established

- V3.0.2 was the previous documented release before V3.0.3.
- The checked-in CurseForge description reports updated mods and configuration refinements.
- The description identifies the V3.0.1 progression and visual baseline as retained.
- The V3.0.1 component baseline remains documented below; it is not a list of V3.0.2 component upgrades.

### What is not established here

- Exact mod additions, removals, replacements or bundled file versions.
- Exact configuration changes or their migration effects.
- Exact CurseForge file IDs or a fully audited V3.0.2 manifest.
- Pack-wide startup, gameplay, performance, multiplayer or dedicated-server qualification.

### Upgrade Notes

Back up the full profile, custom configurations and worlds before updating. Install V3.0.2 separately first, avoid copying old configuration folders wholesale, and test a disposable world/save copy. Use the official [CurseForge Files page](https://www.curseforge.com/minecraft/modpacks/still-watching/files) for playable files. Do not treat the repository ZIP as a launcher installer or server pack.

---

## Still Watching V3.0.1 — The Refinement Update

V3.0.1 builds on V3.0.0 with three component updates. The maintainer supplied the intended update scope; the component repositories document the changes below. Check CurseForge for actual availability and exact bundled file IDs.

| Component | Previous | Updated |
| --- | --- | --- |
| [Still Watching Core](https://github.com/SoumyajitXD/Still-Watching-Core) | V1.0.1 | V1.1.0 |
| [Compilium](https://github.com/SoumyajitXD/Compilium/tree/Forge1.20.1) | V1.0.0 | V1.0.2 |
| [Zepholume Shaders](https://github.com/SoumyajitXD/Zepholume-Shaders) | V1.1.0 | V1.1.1 |

### Still Watching Core — The Expanded Archive

- Doubled the native campaign from 128 to 256 quests and four to eight chapters.
- Retained all 128 original quest IDs and added 128 quests.
- Refined quest rewards, progression, objective indexing and bounded migration caches.
- Improved accessibility acknowledgement, onboarding and targeted compatibility. The Midnight Lurker compatibility mitigation is specific to version 3.3.7 with Forge 47.4.29.
- FTB Quests remains unnecessary.

### Compilium — Adaptive Performance

- Improved observation collection at very low FPS, including 5–10 FPS, with bounded collection windows.
- Improved classification against the configured FPS target and elapsed observation time.
- Reduced adaptive processing and allocation overhead.
- Refined suspension, recovery, warm-up and prolonged-stall handling.
- Refreshed the visual identity in V1.0.2 while retaining the V1.0.1 engineering foundation.

### Zepholume Shaders — Atmospheric Refinements

- Refined the End sky and haze, and corrected the purple rectangular sky-flash artifact while preserving the native flash.
- Rebalanced cloud-face lighting and softened celestial halos.
- Adjusted precipitation opacity and water response.
- Reduced Nether mid-distance haze, warmed bright lava details and refined exposed nighttime ice tint.
- Retained the five quality profiles and GLSL 330 architecture.

### Upgrade Notes

Back up the V3.0.0 profile and every world. Test a disposable copy, check Archive progress and review Compilium and shader settings. Older V2.x migrations retain the warnings below. Keep matching multiplayer versions; do not add standalone Embeddium or Rubidium.

The V3.0.0 project inventory is the last supplied full list. No additional mod additions/removals, quantified FPS gains, exact distribution contents or pack-wide runtime qualification are established here.

---

## Still Watching V3.0.0 — The Survival Reborn Update

V3.0.0 restructures the modpack around native progression, adaptive rendering and a focused horror-survival selection. This entry documents the maintainer-supplied inventory; consult CurseForge for publication status and exact file versions.

### Highlights

- Still Watching Core replaces the FTB quest framework with the Survivor's Archive: 128 quests in four chapters, connected objectives, persistent progress and rewards.
- Compilium replaces standalone Embeddium and introduces core rendering optimizations, local adaptive Smart AI, configurable FPS targets and an advanced Performance HUD.
- Valhelsia Structures returns; Terralith, Incendium, Nullscape, Explorify and Towns and Towers remain.
- Backpacked replaces Traveler's Backpack. Framework and MezzConfig join the selection.
- Five optional shaders remain: Zepholume, Spooklementary, Insanity, Hysteria and Complementary Reimagined.
- The horror roster is refined, with The Mimicer removed.

### Added — 6

- [Still Watching Core (by Soumyajit)](https://www.curseforge.com/minecraft/mc-mods/still-watching-core)
- [Compilium - AI Powered Optimizations (by Soumyajit)](https://www.curseforge.com/minecraft/mc-mods/compilium)
- [Backpacked (by MrCrayfish)](https://www.curseforge.com/minecraft/mc-mods/backpacked)
- [Valhelsia Structures (by ValhelsiaTeam)](https://www.curseforge.com/minecraft/mc-mods/valhelsia-structures)
- [Framework (by MrCrayfish)](https://www.curseforge.com/minecraft/mc-mods/framework)
- [MezzConfig (by mezz)](https://www.curseforge.com/minecraft/mc-mods/mezzconfig)

### Removed — 23

- [Architectury API (by shedaniel)](https://www.curseforge.com/minecraft/mc-mods/architectury-api)
- [Complementary Shaders - Unbound (by EminGT)](https://www.curseforge.com/minecraft/shaders/complementary-unbound)
- [Dungeons and Taverns (by Nova_Wostra)](https://www.curseforge.com/minecraft/mc-mods/dungeons-and-taverns)
- [Dynamic Lights (by atomicstrykergrumpy)](https://www.curseforge.com/minecraft/mc-mods/dynamic-lights)
- [Embeddium (by FiniteReality)](https://www.curseforge.com/minecraft/mc-mods/embeddium)
- [Euphoria Patches (by SpacEagle17)](https://www.curseforge.com/minecraft/mc-mods/euphoria-patches)
- [Exposure (by mortuusars)](https://www.curseforge.com/minecraft/mc-mods/exposure)
- [Exposure Catalog (by mortuusars)](https://www.curseforge.com/minecraft/mc-mods/exposure-catalog)
- [FerriteCore ((Neo)Forge) (by malte0811)](https://www.curseforge.com/minecraft/mc-mods/ferritecore)
- [FPS Reducer (by bre2el)](https://www.curseforge.com/minecraft/mc-mods/fps-reducer)
- [FTB Library (NeoForge) (by FTB)](https://www.curseforge.com/minecraft/mc-mods/ftb-library-forge)
- [FTB Quests (NeoForge) (by FTB)](https://www.curseforge.com/minecraft/mc-mods/ftb-quests-forge)
- [FTB Teams (NeoForge) (by FTB)](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-forge)
- [FTB XMod Compat (by FTB)](https://www.curseforge.com/minecraft/mc-mods/ftb-xmod-compat)
- [HT's TreeChop (by hammertater)](https://www.curseforge.com/minecraft/mc-mods/treechop)
- [ImmediatelyFast (by RaphiMC)](https://www.curseforge.com/minecraft/mc-mods/immediatelyfast)
- [Just Zoom (by Keksuccino)](https://www.curseforge.com/minecraft/mc-mods/just-zoom)
- [Lithostitched (by Apollo)](https://www.curseforge.com/minecraft/mc-mods/lithostitched)
- [ModernFix (by embeddedt)](https://www.curseforge.com/minecraft/mc-mods/modernfix)
- [Tectonic (by Apollo)](https://www.curseforge.com/minecraft/mc-mods/tectonic)
- [TerraBlender (Forge) (by TheAdubbz)](https://www.curseforge.com/minecraft/mc-mods/terrablender)
- [The Mimicer (Horror) (by SWKE_)](https://www.curseforge.com/minecraft/mc-mods/the-mimicer)
- [Traveler's Backpack (by Tiviacz1337)](https://www.curseforge.com/minecraft/mc-mods/travelers-backpack)

**Net change:** 80 → 63 entries (57 retained, 6 added, 23 removed; 21.25% fewer entries). Compared with documented V2.0.1 project identities, not audited V2.0.2 or V3.0.0 file manifests.

### Migration and Validation

- Back up existing worlds and profiles; start a new world in a clean V3.0.0 profile.
- Empty Traveler's Backpack before testing a disposable migrated save.
- Do not expect FTB progression to transfer; removed content and terrain changes may affect saves.
- Do not install standalone Embeddium or Rubidium alongside Compilium.
- Verify exact file IDs, loader compatibility, client startup, new-world generation, quests, shaders and dedicated-server setup separately.
- No quantified FPS, memory or stability gain is established by this project-list comparison.

---

## Still Watching V2.0.2 — Maintenance Update

Released November 27, 2026, as announced by the maintainer.

- Updated selected bundled mods to newer versions.
- Minor maintenance release following V2.0.1; no major content overhaul announced.

The exact changed mod names and file versions have not been supplied for this changelog. See the [CurseForge Files page](https://www.curseforge.com/minecraft/modpacks/still-watching/files) for the playable release. Back up profiles and worlds before updating, and keep server and client versions matched. No specific bug fixes, measured performance gains, or runtime compatibility results are claimed.

---

## Still Watching V2.0.1 — Content Update

### Summary

V2.0.1 adds one shader pack and one configuration utility while removing two add-ons. The documented inventory remains **80 entries**: **2 added**, **2 removed** versus V2.0.0.

### Added

- **[Zepholume Shaders](https://www.curseforge.com/minecraft/shaders/zepholume-shaders)** (by Soumyajit): an additional optional shader-pack choice alongside the five existing options.
- **[Configured](https://www.curseforge.com/minecraft/mc-mods/configured)** (by MrCrayfish): in-game configuration interface for supported mods.

### Removed

- **[Chloride](https://www.curseforge.com/minecraft/mc-mods/chloride)** (previously Embeddium++/Sodium++): optional rendering-related add-on removed; the main **Embeddium** mod remains.
- **[TACZ: Durability](https://www.curseforge.com/minecraft/mc-mods/tacz-durability)**: separate gun durability add-on removed; the core **Timeless and Classics Zero Guns** mod remains.

### Retained

- The horror roster, sound mods, survival tools, maps, firearms, quests, voice chat, and existing structures remain in the documented list.
- **Terralith, Tectonic, Incendium, Nullscape, Lithostitched**, and the other world-generation entries remain listed.
- The existing five shader options remain listed, bringing the documented selection to six with Zepholume.

### Update and Validation Notes

- Back up important worlds, configs, and the old profile before installing V2.0.1.
- No world-generation mods were added or removed, but this does **not** establish that configurations or behavior are unchanged.
- Verify actual Forge 1.20.1 JAR compatibility, particularly FTB project labels that say "NeoForge."
- Validate the final CurseForge manifest, client boot, new-world creation, shader selection, server-side dependencies, and joining before claiming release readiness.
- There are no measured FPS, memory, load-time, crash-rate, or compatibility gains to report from the list comparison.

---

## Still Watching V2.0.0

Still Watching V2.0.0 revises world generation, exploration, maps, mod selection and the performance stack. Several V1.1.2 systems were replaced rather than carried into the new version.

### Highlights

- Rebuilt the Overworld around **Terralith** and **Tectonic**.
- Added **Incendium** for expanded Nether generation.
- Added **Nullscape** for overhauled End generation.
- Added **Lithostitched** for world-generation integration and compatibility.
- Added **Dungeons and Taverns** to expand structure variety.
- Added **The One Who Watches** to the horror roster.
- Replaced JourneyMap with **Xaero's Minimap** and **Xaero's World Map**.
- Added **ImmediatelyFast**, **FerriteCore**, **ModernFix**, and **FPS Reducer**.
- Added **TACZ: Durability** for expanded Timeless and Classics Zero weapon progression.
- Removed outdated, replaced, or no-longer-required content and dependencies.
- Regenerated and retuned configuration files for the new V2.0.0 mod set.

### World-Generation Overhaul

V2.0.0 replaces the previous Biomes O' Plenty-centered setup with a more focused terrain and dimension stack:

- **Terralith** expands Overworld biomes and terrain using vanilla-style blocks.
- **Tectonic** creates larger-scale mountains, valleys, and terrain formations.
- **Incendium** expands Nether terrain and exploration.
- **Nullscape** rebuilds the End around larger and more varied void landscapes.
- **Lithostitched** supports the updated world-generation stack.
- **Dungeons and Taverns**, **Explorify**, and **Towns and Towers** provide the main structure layer.

A new world is strongly recommended. Existing worlds can develop hard terrain borders, inconsistent biome transitions, changed dimension generation, removed-mod remnants, and new structures appearing only in unexplored chunks.

### Expanded Horror

**The One Who Watches** joins the existing horror lineup, which continues to include:

- The Anomaly
- The Man From The Fog
- From The Fog
- Cave Dweller Reimagined
- The Knocker
- The Midnight Lurker
- The Mimicer
- Siren Head: The Arrival
- GoatMan
- Apollyon
- Eyes in the Darkness

The goal is not merely a larger monster count. V2.0.0 combines stalking entities, environmental tension, sound design, visual pressure, world scale, and unpredictable encounters into a more cohesive horror loop.

### Performance and Memory

Added a dedicated optimization layer:

- **ImmediatelyFast** reduces overhead in several rendering and interface paths.
- **FerriteCore** reduces memory usage.
- **ModernFix** provides broad loading, memory, stability, and performance improvements.
- **FPS Reducer** lowers unnecessary resource usage while Minecraft is inactive or running in the background.

These additions complement **Embeddium**, **Chloride**, and **Oculus**. Actual performance still depends heavily on hardware, render distance, simulation distance, shaders, entities, and active world generation. A heavy shader at heroic settings can still turn expensive hardware into a haunted PowerPoint.

### Mapping Changes

- Removed **JourneyMap**.
- Added **Xaero's Minimap**.
- Added **Xaero's World Map**.

JourneyMap waypoints and map data do not automatically transfer to Xaero's mapping system. Back up the old `journeymap/` folder before removing a V1.1.2 instance if that data matters.

### TaCZ Changes

Added **TACZ: Durability** for **Timeless and Classics Zero Guns**, introducing an additional durability and maintenance layer for weapons.

### Added

The following entries are new in V2.0.0:

- Dungeons and Taverns
- FPS Reducer
- FerriteCore
- ImmediatelyFast
- Incendium
- Lithostitched
- ModernFix
- Nullscape
- TACZ: Durability
- Tectonic
- Terralith
- The One Who Watches
- Xaero's Minimap
- Xaero's World Map

### Removed

The following entries from V1.1.2 were removed:

- Biomes O' Plenty
- Carry On
- Dungeons Enhanced
- GlitchCore
- JourneyMap
- Structure Gel API
- The End of Herobrine
- Valhelsia Structures

Some removals were direct replacements. Others were dependencies or content that no longer matched the direction of the rebuilt pack.

### Updating from V1.1.2

For the cleanest upgrade:

1. Back up the old instance and all important worlds.
2. Install V2.0.0 as a fresh CurseForge profile when possible.
3. Do not copy the complete V1.1.2 configuration folder over V2.0.0.
4. Create a new world for the intended world-generation experience.
5. Reconfigure personal keybinds, shaders, voice chat, and graphics settings.
6. Keep JourneyMap data separately if old waypoints or map tiles matter.
7. Test disposable copies before loading irreplaceable worlds or servers.

### Repository Updates

- Updated the GitHub landing page for V2.0.0.
- Replaced the V1.1.2 modlist with the complete V2.0.0 list.
- Updated installation, server, support, security, contribution, and CI documentation.
- Updated CurseForge-description source content.
- Updated machine-readable release metadata.
- Added explicit migration warnings for the world-generation and map-system changes.

---

## V1.1.2

V1.1.2 was the previous documented release and the last release before the V2.0.0 world-generation, mapping, performance, and content overhaul.

Players keeping V1.1.2 worlds should preserve backups before testing V2.0.0. Older releases receive best-effort support; V2.0.2 was the documented release at that point.

---

## Release History Source of Truth

Use these pages for playable releases and downloads:

- [Still Watching on CurseForge](https://www.curseforge.com/minecraft/modpacks/still-watching)
- [Still Watching files on CurseForge](https://www.curseforge.com/minecraft/modpacks/still-watching/files)

Use this repository for docs, screenshots, validation, issue tracking, support policy, server-pack guidance, release metadata, and licensing clarity.
