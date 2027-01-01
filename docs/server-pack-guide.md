<!-- markdownlint-disable MD013 -->

# Server Pack Guide

This guide covers **Still Watching V3.0.4** dedicated-server planning on Minecraft `1.20.1` with Forge and Java `17` where required.

Use the attached GitHub V3.0.4 release asset as the client modpack archive; the CurseForge page currently lists V3.0.3. The GitHub repository source ZIP is not the pack, and the release asset is not a dedicated-server pack.

---

## Baseline

| Item | Value |
| --- | --- |
| Project | Still Watching |
| Minecraft | `1.20.1` |
| Loader | Forge |
| Java | Java `17` where required |
| CurseForge Project ID | `1420406` |
| Current documented release | Still Watching V3.0.4 |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred for small groups |
| Repository license | Apache-2.0 for original repository files only |

> [!WARNING]
> The V3.0.0 overhaul changes world generation, progression and inventory systems for players migrating from V2.x. Back up existing server worlds and test migrations in a disposable copy. A new world is strongly recommended.

Start with the simplest supported installation method. Only assemble a server manually if you can verify the required mods and configs.

---

## V3.0.4 Compatibility Note

The V3.0.4 package manifest records the bundled CurseForge project/file IDs, and CI checks the ZIP structure and manifest metadata. Those checks do not establish a dedicated-server bundle. No matching dedicated-server pack or pack-wide V3.0.4 server runtime has been independently qualified.

- Use the exact selected release and matching Forge build on server and clients.
- V3.0.4 includes Still Watching Core V1.1.1. Verify the exact downloaded CurseForge file and required Core version on server and clients; test quest synchronization and persistence.
- Compilium is client-side. Exclude it and standalone Embeddium from dedicated servers; verify Oculus and each other client-only component's distribution side.
- Verify the actual Forge 1.20.1 artifacts and required dependencies. FTB Quests is no longer part of this inventory.
- Test startup, joining, world generation, dimension travel, quest progress, rewards, reconnecting and voice chat.

A client release does not automatically provide an official server pack.

---

## Best Setup Path

| Rank | Path | Use when |
| --- | --- | --- |
| 1 | Hosting-provider CurseForge installer | Your host supports CurseForge modpack installation. |
| 2 | Official server pack from CurseForge | The selected CurseForge file provides a server pack. |
| 3 | Manual Forge server | You can verify sides, dependencies, worldgen files, configs, and logs yourself. |

Use the manual path only if you can verify each required dependency and configuration file.

---

## Non-Negotiable Rules

1. Start from the official CurseForge release or official server-pack instructions.
2. Keep the server, every client, configs, datapacks, and modpack version matched.
3. Match Minecraft `1.20.1` and the required Forge build.
4. Back up worlds before updates, migrations, config edits, or mod removals.
5. Do not copy the entire older configuration set into the new installation.
6. Do not upload client-only visual, shader, UI, map, menu, audio-only, or rendering files unless the author explicitly supports them server-side.
7. Test startup, world generation, joining, voice chat, structures, Nether travel, End travel, respawn, and map-independent gameplay before inviting players.
8. Keep logs. A crash without logs is not actionable.

---

## V3.0.0 World-Generation Warning

The documented V3.0.0 selection retains Terralith, Incendium, Nullscape, Explorify and Towns and Towers, reintroduces Valhelsia Structures and removes Tectonic, Lithostitched, TerraBlender and Dungeons and Taverns.

Migrating an older world may cause terrain seams, removed content, missing registry entries and changed structure placement. FTB quest progress is not expected to transfer; empty old backpacks before migrating.

A new V3.0.0 world is recommended. Test only a disposable copy of an existing world and retain the original backup.

---

## Path A: Hosting-Provider Installer

1. Open the hosting control panel.
2. Find the **CurseForge**, **Modpacks**, or **Modpack Installer** area.
3. Search for **Still Watching**.
4. Select the exact Still Watching release used by every client.
5. Install the pack.
6. Start the server once.
7. Check the console for missing dependencies, wrong Java, memory errors, or worldgen failures.
8. Create a disposable test world.
9. Join with one clean matching client before inviting the group.

If the provider installer works, there is no need to assemble the server manually.

---

## Path B: Official Server Pack

Use this only if the selected CurseForge release provides a server pack.

1. Open the [Still Watching Files page](https://www.curseforge.com/minecraft/modpacks/still-watching/files).
2. Choose the exact client version.
3. Download the matching server pack when available.
4. Extract it into a clean folder.
5. Read included server notes.
6. Run the included start script or Forge server jar.
7. Accept the Minecraft EULA when prompted.
8. Restart the server.
9. Inspect logs and console output.
10. Test a new world and one matching client.

Use the same Still Watching release on the server and every client.

---

## Path C: Manual Forge Server

Manual setup is advanced and unsupported unless verified for the exact release.

1. Install a clean Forge `1.20.1` server.
2. Use the Forge build required by the selected CurseForge release.
3. Copy only server-compatible mods and required libraries.
4. Copy required configs, default configs, datapacks, and worldgen data.
5. Remove client-only files.
6. Allocate server RAM.
7. Start the server and read the first failure in the log.
8. Fix errors before inviting players.
9. Generate a disposable test world.
10. Test Overworld, Nether, End, structures, respawn, voice chat, and joining with one clean client.

Check which side each mod supports before placing it on a dedicated server.

---

## Client-Only Categories to Treat Carefully

These categories commonly cause dedicated-server problems unless the author says otherwise:

- shader loaders and shader packs;
- visual-only or rendering mods;
- HUD, menu, title-screen, minimap, and world-map mods;
- audio-only client mods;
- resource packs;
- screenshot, camera, or client-presentation tools;
- background FPS reducers and other client lifecycle tools.

Some mods have both client and server behavior. Some libraries are required on both sides. Check each mod's documented side support and dependencies rather than relying on its filename.

---

## Files and Folders to Preserve

| Path | Why it matters |
| --- | --- |
| World folder | Terrain, player data, dimensions, structures, and world state |
| `config/` | Global mod configuration |
| `defaultconfigs/` | Templates applied to new worlds |
| `serverconfig/` | Per-world server configuration |
| Datapack and worldgen files | Required generation behavior for the selected release |
| `ops.json` | Operator list |
| `whitelist.json` | Whitelist |
| Ban files | Ban data |
| `server.properties` | Core server settings |
| `logs/` | Evidence when things break |

Stop the server cleanly before copying these files. Keep at least one backup outside the server directory and verify that it restores into a separate test instance.

---

## Minimum Smoke Test

- [ ] Server starts with no fatal errors.
- [ ] One clean matching client can join.
- [ ] A new world generates on the selected release.
- [ ] Existing-world backup restores correctly, if migration is being tested.
- [ ] Common structures generate without immediate crashes.
- [ ] Nether portal travel works.
- [ ] End portal travel works.
- [ ] Voice chat is configured and tested when used.
- [ ] Respawn works.
- [ ] Native quest synchronization, reward claims and progress persistence work after reconnect and restart.
- [ ] Client-only Compilium is absent from the dedicated server.
- [ ] Logs are accessible.
- [ ] Backups exist outside the live server folder.

These checks cover basic startup and gameplay, not long-session stability or load testing.

---

## Common Failures

| Problem | Likely cause | First fix |
| --- | --- | --- |
| Server crashes before world load | Wrong Forge, wrong Java, missing dependency, or client-only file | Read the first fatal error and rebuild from a supported path. |
| New world fails to generate | Missing or mismatched worldgen dependency, config, or datapack | Reinstall the exact selected server set and compare logs. |
| Client cannot join | Pack version, Forge build, configs, or files differ | Match the exact CurseForge release on server and clients. |
| Severe lag during exploration | Multiple players generating terrain, high view distance, weak CPU, or heavy entities | Reduce load and test world generation with fewer players. |
| Broken old-world terrain | Major generator migration | Restore backup or accept seams; prefer a new world. |
| Voice chat fails | Port, firewall, host panel, or mod config issue | Check networking and Simple Voice Chat configuration. |
| Players see different behavior | Config or mod mismatch | Recopy required files from the exact release. |

---

## RAM and Hosting Notes

The suggested starting client allocation is `5 GB`, with `6–8 GB` preferred where system RAM permits. Server allocations below are starting points, not qualified minimums. Server needs depend on player count, view distance, world generation, structures, exploration speed, and host CPU quality.

Start conservative:

- small private group: `6–8 GB` server RAM when the host allows it;
- lower view and simulation distance if TPS suffers;
- avoid sending several players in different directions during initial terrain generation;
- test all dimensions before a real session;
- avoid extra mods unless you can debug the consequences.

More RAM cannot fix an incompatible mod, incorrect config or CPU bottleneck.

---

## Updating a Server

For V3.0.3 to V3.0.4, preserve the entire world backup and all custom configs. This update includes Still Watching Core V1.1.1, Compilium V1.1.0, Zepholume Shaders V1.1.2 and updated configuration files. The exact configuration paths and value changes are not itemized here. Test the selected server/client set and Archive persistence on a disposable copy before using a live world. A server-compatible V3.0.4 package is not established here.

1. Announce downtime.
2. Stop the server cleanly.
3. Back up the world, configs, whitelist, operators, and server settings.
4. Preserve the original backup outside the live server folder.
5. Install the new CurseForge server release path.
6. Match every client to the same pack version.
7. Test a new disposable world first.
8. Test a copy of the old world only if migration is required.
9. Inspect logs, terrain generation, structures, Nether, End, and joining.
10. Open the real world only after the update passes basic checks.

Do not test an update for the first time on the only live world.

---

## License and Redistribution

Original repository files are licensed under [Apache License 2.0](../LICENSE). That license does **not** grant permission to redistribute Minecraft, Forge, CurseForge assets, third-party mod JARs, shaders, resource packs, sounds, textures, logos, or external project content outside their own licenses and terms.

Do not publish unofficial Still Watching server packs unless every included file permits it. When in doubt, link users to CurseForge instead of rehosting files.
