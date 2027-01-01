<!-- markdownlint-disable MD013 -->

# Still Watching Installation Guide

This guide covers installing, updating, migrating, backing up, troubleshooting, and hosting **Still Watching**, a Minecraft Java Edition horror-survival modpack by **Soumyajit** for **Minecraft `1.20.1`** on **Forge**.

Current documented release: **Still Watching V3.0.4**.

---

## Project Baseline

| Item | Value |
| --- | --- |
| Project | Still Watching |
| Minecraft | `1.20.1` |
| Loader | Forge |
| Java | Java `17` if the launcher or server asks |
| CurseForge Project ID | `1420406` |
| Current documented release | Still Watching V3.0.4 |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred |
| Repository license | Apache-2.0 for original repository files only |

> [!IMPORTANT]
> V3.0.4 is available as the [GitHub Release asset](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4). CurseForge currently lists V3.0.3 (as of January 1, 2027). Use the attached `Still.Watching-3.0.4.zip` modpack archive for V3.0.4; the repository source ZIP is not the pack, and the release asset is not a dedicated-server pack.

<!-- Separate independent alerts for Markdown rendering and MD028 lint. -->

> [!WARNING]
> When upgrading from V2.x, the V3.0.0 overhaul changes world generation, quest progression, backpacks and rendering. A fresh profile and new world are strongly recommended. Back up old worlds before testing the update.

---

## Official Links

| Resource | Link |
| --- | --- |
| CurseForge project | [Still Watching on CurseForge](https://www.curseforge.com/minecraft/modpacks/still-watching) |
| GitHub release | [Still Watching V3.0.4](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4) |
| CurseForge files | [Still Watching Files](https://www.curseforge.com/minecraft/modpacks/still-watching/files) — latest listed V3.0.3 |
| GitHub issues | [Report an issue](https://github.com/SoumyajitXD/Still-Watching/issues) |
| Changelog | [CHANGELOG.md](./CHANGELOG.md) |
| Latest mod list | [latest-modlist.md](./latest-modlist.md) |
| Server guide | [docs/server-pack-guide.md](./docs/server-pack-guide.md) |
| Support policy | [SUPPORT.md](./SUPPORT.md) |

If GitHub and CurseForge disagree about a playable release, trust CurseForge first and report the mismatch with evidence.

---

## Requirements

| Requirement | Details |
| --- | --- |
| Minecraft edition | Minecraft: Java Edition |
| Minecraft version | `1.20.1` |
| Loader | Forge |
| Recommended installer | CurseForge App |
| Java | Java `17` if the launcher or server asks |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred |
| Disk space | `5–10 GB` recommended |
| Internet | Required for download and dependency installation |
| Audio | Headphones recommended for direction and atmosphere |
| CurseForge Project ID | `1420406` |

Leave enough memory for Windows or your operating system and any background applications. On an 8 GB system, close unnecessary apps before launching.

---

## Clean Installation

1. Install the [CurseForge App](https://www.curseforge.com/download/app).
2. Open the [Still Watching V3.0.4 GitHub release](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4). CurseForge currently lists V3.0.3, not V3.0.4.
3. Search for **Still Watching**.
4. Verify the project details:
   - Name: **Still Watching**.
   - Creator: **Soumyajit**.
   - Minecraft: **`1.20.1`**.
   - Loader: **Forge**.
5. Download `Still.Watching-3.0.4.zip` from the GitHub release and import the attached modpack archive into a separate launcher profile. Do not use the GitHub repository source ZIP. The CurseForge Files tab currently lists V3.0.3.
6. Allocate RAM if needed.
7. Launch once with **no extra mods, shaders, resource packs, or config edits**.
8. Create a new test world.
9. Confirm world generation, dimensions, audio, controls, menus, maps, and FPS are playable.

Confirm that the unmodified pack works before testing additional mods or settings.

---

## Historical update: V3.0.0 to V3.0.1

1. Exit Minecraft and back up your instance and worlds, including the world data containing Archive progression.
2. Install the exact V3.0.1 CurseForge release when available; keep the earlier profile as a rollback option.
3. Test a new world and a disposable copy of your existing world.
4. Open the Archive (J by default), verify prior progress and check the expanded campaign of 256 quests across eight chapters.
5. Review Compilium V1.0.2 settings and Zepholume V1.1.1 profile. Avoid duplicate versions and incompatible renderer extensions.
6. For multiplayer, verify matching pack versions and Still Watching Core V1.1.0 on both sides.

If the update fails, restore the untouched backup. Do not downgrade upgraded quest data in place. Exact pack-wide migration and dedicated-server compatibility remain unverified.

## Updating from V3.0.3 to V3.0.4

1. Exit Minecraft and back up the complete profile, custom configuration files and every world.
2. Download the GitHub V3.0.4 release asset and import it into a separate launcher profile; keep the V3.0.3 profile untouched for rollback.
3. V3.0.4 updates Still Watching Core V1.1.1, Compilium V1.1.0 and Zepholume Shaders V1.1.2, and includes updated configuration files. Exact configuration paths and value changes are not itemized here. Avoid copying the old configuration folder wholesale or overwriting custom settings blindly.
4. Launch the clean profile first and create a disposable test world.
5. Test a copy of an existing world if you need to preserve it. Check logs, quest progress, reward claims, dimensions and the features you use.
6. Keep server and client on the same exact CurseForge release. Dedicated-server compatibility is not established by this guide.

If anything fails, return to the untouched V3.0.3 profile and backup. Do not test the update for the first time on your only copy of a world.

## Updating from V2.x (V3.0.0 overhaul)

V3.0.0 replaces the FTB quest framework and standalone Embeddium, changes backpacks and revises world generation.

1. Back up the previous profile, worlds, configs and personal settings.
2. Empty Traveler's Backpack into safe vanilla storage in the old profile before attempting migration.
3. Install the intended V3.x CurseForge release in a separate profile.
4. Launch without extra mods or shaders and create a new test world.
5. Open the Survivor's Archive (J by default); test progress and rewards. FTB progress is not expected to transfer.
6. Review Compilium settings via Options → Video Settings → Open Dashboard; do not add standalone Embeddium, Rubidium or incompatible renderer extensions.
7. Test old saves only from disposable copies. Removed items and blocks, terrain borders and missing registry entries are possible.
8. Match required Forge and pack versions for multiplayer; verify server support separately.

If an update fails, restore the untouched backup in the original profile. Do not downgrade a save modified by V3.0.0.

See the [changelog](./CHANGELOG.md) and [V3.0.0 content inventory](./latest-modlist.md).

### Why a New World Is Recommended

Terralith, Incendium and Nullscape remain, while Tectonic, Lithostitched, TerraBlender and Dungeons and Taverns are removed and Valhelsia Structures returns. Changed generation and removed content can affect previously explored and new chunks.

### JourneyMap to Xaero's Maps

For older V1.1.2 profiles, keep the legacy `journeymap/` folder separately. JourneyMap data does not automatically migrate to Xaero's maps.

---

## RAM Allocation

| System RAM | Suggested Minecraft RAM |
| --- | --- |
| 8 GB | `5 GB`; close background apps |
| 12 GB | `5–6 GB` |
| 16 GB | `6–8 GB` |
| 32 GB or more | `8 GB` |

| RAM | MB value |
| --- | ---: |
| `5 GB` | `5120 MB` |
| `6 GB` | `6144 MB` |
| `8 GB` | `8192 MB` |

These are starting recommendations, not validated V3.0.4 requirements. Allocating more RAM than needed does not guarantee better performance. Leave memory for the operating system, background apps and integrated graphics. On an 8 GB PC, start at 5 GB rather than assigning 6–8 GB and forcing the system to page to disk. If the pack still runs out of memory, close background apps and test without optional shaders.

---

## First Launch Checklist

- [ ] Installed through CurseForge.
- [ ] V3.0.4 or the intended release selected.
- [ ] No extra mods.
- [ ] No extra shaders or resource packs.
- [ ] No copied old configuration folder.
- [ ] Minecraft `1.20.1` confirmed.
- [ ] Forge profile confirmed.
- [ ] Java `17` used if required.
- [ ] RAM allocation checked.
- [ ] New test world created.
- [ ] Overworld generation works.
- [ ] Nether and End portals work in testing.
- [ ] Xaero's Minimap and World Map open correctly.
- [ ] Survivor's Archive objectives, rewards and persistence work in a test world.
- [ ] Compilium dashboard and Performance HUD work.
- [ ] Audio works.
- [ ] FPS is playable.
- [ ] Game exits normally.

If the clean pack works and your modified profile breaks, the modification is the suspect.

---

## Backups

Back up before updates, server moves, config edits, world migrations, mod removals, or major experiments.

| Folder or file | Why it matters |
| --- | --- |
| `saves/` | Singleplayer worlds |
| `config/` | Main mod configuration |
| `defaultconfigs/` | Default templates for new worlds or servers |
| `saves/<world>/serverconfig/` | Per-world server configs, included in a complete world backup |
| `journeymap/` | Legacy V1.1.2 map data, if present |
| Xaero map folders | Xaero minimap and world-map data, if present |
| `screenshots/` | Screenshots you care about |
| Server world folder | Dedicated server world data |
| `ops.json` | Server operator list |
| `whitelist.json` | Server whitelist |
| Ban files | Server ban data |

Example backup name:

```text
Still-Watching-worldname-before-v3.0.0-migration.zip
```

Exit Minecraft or stop the dedicated server before copying world files. Keep a backup outside the live instance and test extraction into a separate folder before relying on it.

---

## Multiplayer and Server Setup

For multiplayer, ensure **every client and the server use matching pack version, Minecraft version, Forge version, required mods, datapacks, and configs**.

Recommended paths:

1. Use a hosting-provider CurseForge installer when available.
2. Use an official CurseForge server pack when the selected file provides one.
3. Use manual Forge server setup only if you can verify sides, dependencies, worldgen files, configs, and logs yourself.

For conservative server-focused rules, read [`docs/server-pack-guide.md`](./docs/server-pack-guide.md).

---

## Troubleshooting

Start with a clean CurseForge profile.

| Symptom | First move |
| --- | --- |
| Crash on launch | Reinstall through CurseForge, remove extras, allocate `5 GB+`, use Java `17` if asked, then inspect logs. |
| Crash while creating a world | Test a new clean profile and inspect the first worldgen-related error in `latest.log`. |
| Broken old-world terrain | Restore the backup or use a new V3.0.0 world; terrain seams are expected after major generator changes. |
| Missing JourneyMap data | Open the old V1.1.2 profile; JourneyMap data does not automatically transfer to Xaero's maps. |
| Low FPS | Lower render distance, reduce shader settings, test without shaders, and include hardware/settings in reports. |
| Server mismatch | Match pack version, Forge version, configs, worldgen files, and required mods on server and clients. |
| Bug after adding mods | Reproduce on a clean CurseForge install before reporting. Extra mods are suspects. |

---

## Bug Reports

Before opening an issue, reproduce the problem on a clean CurseForge install when possible.

Include:

- Pack version, for example `Still Watching V3.0.4`.
- Launcher used.
- Minecraft and Forge versions.
- Java version, if relevant.
- Operating system.
- Singleplayer or multiplayer.
- Whether the world was newly created or migrated from an older release.
- Server host and RAM, if relevant.
- Crash report or `latest.log`.
- Steps to reproduce.
- Any extra mods, shaders, resource packs, or config edits.

Copy the log before launching again, and remove sensitive information before sharing it.
