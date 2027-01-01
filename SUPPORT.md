<!-- markdownlint-disable MD013 -->

# Support

For help with **Still Watching**, reproduce the problem on a clean CurseForge profile and include the affected instance's logs.

---

## Support Baseline

| Item | Value |
| --- | --- |
| Project | Still Watching |
| Type | Minecraft Java Edition horror-survival modpack |
| Minecraft | `1.20.1` |
| Loader | Forge |
| Java | Java `17` where required |
| V3.0.4 package archive | GitHub Releases |
| Latest CurseForge file | V3.0.3 (as of January 1, 2027) |
| CurseForge Project ID | `1420406` |
| Current documented release | Still Watching V3.0.4 |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred |
| CurseForge releases | Separate published channel; latest file is V3.0.3 |
| Older releases | Best-effort support |
| GitHub source ZIP | Not playable; do not confuse with the V3.0.4 release asset |

Install V3.0.4 from the attached [GitHub release asset](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4). The [CurseForge project](https://www.curseforge.com/minecraft/modpacks/still-watching) and [Files page](https://www.curseforge.com/minecraft/modpacks/still-watching/files) currently list V3.0.3.

- [Installation guide](./installation-guide.md)

---

## V3.0.4 Support Boundaries

The documented V3.0.0 inventory contains 63 project entries, not audited V3.0.4 file versions. V3.0.4 includes Still Watching Core V1.1.1, Compilium V1.1.0, Zepholume Shaders V1.1.2 and updated configuration files. Exact configuration paths and value changes are not itemized. The V3.0.1 component baseline documents Still Watching Core V1.1.0, Compilium V1.0.2 and Zepholume Shaders V1.1.1 as historical context; do not mistake those older versions for the V3.0.4 component versions.

Report the actual installed CurseForge file, Forge build and whether the issue reproduces in a clean profile. For quest problems, include the quest ID, objective, progress, reward and whether the issue persists after reconnecting. For performance issues, include Compilium profile, FPS target, shader and render/simulation distance; include logs and reproducible measurements. No dedicated-server qualification or quantified performance gain is established by this documentation update.

### Migration Support

Back up the original profile and world. V3.0.3 players should install V3.0.4 separately and verify existing Archive progress in a disposable copy; V3.0.1 and V3.0.0 players should verify existing Archive progress in a disposable V3.0.4 copy; V2.x players should empty old backpacks and start a fresh V3.x world. Do not copy the entire old config folder, install standalone Embeddium alongside Compilium or assume FTB quest progress transfers. Test migrated saves only from disposable copies; retain legacy JourneyMap data separately. Terrain seams and missing content may require restoring a backup or starting a new world.

---

## Where to Get Help

Use GitHub Issues for reproducible project problems:

- [Open an issue](https://github.com/SoumyajitXD/Still-Watching/issues)

Use CurseForge for official playable files and downloads:

- [CurseForge project page](https://www.curseforge.com/minecraft/modpacks/still-watching)

Do not trust random support-server links, mirrors, or modified downloads pretending to be official.

---

## What to report

Open an issue for:

- reproducible crashes on the official CurseForge release;
- broken installation or migration instructions;
- world-generation failures on a clean profile on the selected release;
- dedicated-server or multiplayer failures with logs;
- server-pack documentation problems;
- broken links or incorrect project metadata;
- wrong mod-list information;
- compatibility reports backed by clear testing details;
- suspicious downloads or unsafe public references;
- attribution, credit, or license-scope problems.

A useful report includes enough information for someone else to reproduce the failure.

---

## Before reporting an unsupported setup

The following are outside normal support, unless a problem also reproduces on the official clean release:

- cracked launchers;
- unofficial reuploads, mirrors, or modified packs;
- installs assembled from the GitHub ZIP;
- random extra mods, shaders, resource packs, or config edits unless the issue also happens clean;
- expected terrain borders after migrating a V1.1.2 world;
- requests to convert JourneyMap data into Xaero's map data;
- low-FPS reports without hardware, settings, shader, and log details;
- crash screenshots without logs;
- vague reports such as `fix`, `broken`, `lag`, or `doesn't work`.

Include a clean-install reproduction and relevant logs before filing an issue.

---

## Before Asking for Help

1. Install the latest release from CurseForge.
2. Launch with no extra mods, shaders, resource packs, or copied configs.
3. Confirm Minecraft `1.20.1` and the correct Forge environment.
4. Use Java `17` if required.
5. Allocate `5 GB` as a starting point; `6–8 GB` preferred.
6. Create a clean test world.
7. Reproduce the issue.
8. Collect `logs/latest.log` and any crash report.
9. Record whether the issue affects a new world on the selected release or a migrated world.

If the game crashes before you can create a world, report that stage and attach the startup log instead. If `latest.log` was never created, export the launcher console or startup log. Use a separate instance or a disposable copy of a world for testing; do not remove mods from your only save.

---

## What to Include

Include:

- Still Watching version;
- installation source and launcher;
- operating system;
- Minecraft, Forge, and Java versions;
- RAM allocation;
- singleplayer, multiplayer, client, or dedicated server;
- new world or migrated world;
- exact reproduction steps;
- expected and actual behavior;
- `logs/latest.log` and crash report;
- shader name and graphics settings for performance reports;
- any extra mods, resource packs, or config edits;
- whether the issue reproduces on a clean CurseForge profile.

For server issues, also include server RAM, host or local-server type, setup method, server log, and whether all clients match the exact release.

---

## Logs and Privacy

Before posting logs, check for usernames, local paths, IP addresses, server hostnames, tokens, credentials, and private server information.

Save `logs/latest.log` before the next launch. If there is a crash report, look in the affected instance's `crash-reports/` directory. Attach the redacted files rather than just a screenshot of the last error.

---

## Latest Versus Older Versions

The latest CurseForge release gets primary support. Older releases receive best-effort help for documentation, migration, and known issues.

When a newer release fixes the problem, test that release before reporting the older behavior.

---

## Security and Redistribution

For fake downloads, suspicious links, exposed secrets, or private-data leaks, read [`SECURITY.md`](./SECURITY.md).

Original repository files are Apache-2.0 licensed. That does not relicense Minecraft, Forge, third-party mods, shaders, resource packs, sounds, textures, logos, or external assets.
