<!-- markdownlint-disable MD013 -->

# Contributing

Bug reports, documentation fixes, metadata corrections and improvements to the repository checks are welcome.

---

## Project Baseline

| Item | Value |
| --- | --- |
| Project | Still Watching |
| Type | Minecraft Java Edition horror-survival modpack |
| Minecraft | `1.20.1` |
| Loader | Forge |
| Java | Java `17` where required |
| V3.0.4 package archive | GitHub Releases |
| CurseForge latest listed file | V3.0.3 (as of January 1, 2027) |
| CurseForge Project ID | `1420406` |
| Current documented release | Still Watching V3.0.4 |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred |
| Repository license | Apache-2.0 for original repository files only |

For V3.0.4 testing, use the attached package archive from the [GitHub release](https://github.com/SoumyajitXD/Still-Watching/releases/tag/v3.0.4). CurseForge currently lists V3.0.3. Do not confuse the GitHub release asset with the repository source-code ZIP, which is not a playable pack.

---

## Release Documentation

V3.0.4 is the current documented release. It includes Still Watching Core V1.1.1, Compilium V1.1.0, Zepholume Shaders V1.1.2 and updated configuration files. The 63-entry V3.0.0 inventory remains the only full project-name list; it is not an exact V3.0.4 file inventory. The checked-in V3.0.4 manifest records CurseForge project/file IDs, but exact configuration paths and value changes are not itemized. Do not claim additional third-party file versions, publication details or runtime qualification without evidence.

Keep the documented release, inventory, checked-in description snapshot and pinned archive version distinct in [project metadata](./.github/ci/project-metadata.json). Update each only when its corresponding source changes. Do not equate publication with runtime qualification.

---

## V3.x Context

- Still Watching Core V1.1.0 expands the Survivor's Archive to 256 quests across eight chapters; FTB Quests is no longer included.
- Compilium V1.0.2 and Zepholume Shaders V1.1.1 are documented components of the historical V3.0.1 baseline; they are not presented as confirmed V3.0.4 mod versions.
- Compilium integrates the renderer and adaptive performance controls; do not reintroduce standalone Embeddium or incompatible renderer extensions.
- Terralith, Incendium, Nullscape, Valhelsia Structures, Explorify and Towns and Towers form the revised generation selection.
- Backpacked replaces Traveler's Backpack.
- Preserve creator credits and verify exact file IDs, dependency requirements and distribution sides before changing the inventory.

Do not assume that Compilium covers every removed optimization mod's behavior. Verify performance claims and compatibility through reproducible testing.

---

## License Scope

This repository is licensed under [Apache License 2.0](./LICENSE) for original project files. That includes project-maintained documentation, metadata, validation helpers, configuration source, and other original repository files unless a file says otherwise.

That does **not** relicense Minecraft, Forge, CurseForge, third-party mods, screenshots containing third-party content, trademarks, logos, mod names, shader packs, resource packs, sounds, textures, or external project content.

Do not submit files you do not have the right to contribute. Do not upload mod JARs, copied assets, private files, or unlicensed material.

---

## Useful Contributions

Good contributions usually include:

- documentation fixes for players, server admins, contributors, or maintainers;
- reproducible bug reports with logs and clean-install testing;
- V3.x migration guidance backed by actual testing;
- world-generation compatibility notes backed by evidence;
- server-pack corrections backed by dedicated-server testing;
- mod metadata corrections backed by source or release evidence;
- broken-link, typo, table, and navigation fixes;
- validation or automation improvements;
- performance observations with hardware, settings, shader, and logs;
- missing credit, attribution, or license-scope corrections;
- presentation improvements that fit the pack's horror identity.

Prefer changes that solve a specific problem and explain how to verify them.

---

## Changes Usually Rejected

Do not open issues or pull requests for:

- installing from the GitHub ZIP and reporting that it is not a launcher-ready pack;
- unsupported launcher support;
- reuploaded modpack files or unofficial mirrors;
- random mod dumps with no design reason, dependency audit, or testing;
- reintroducing removed mods without a migration and compatibility case;
- server/client-side claims without evidence;
- crash screenshots without logs;
- vague reports such as `broken`, `fix`, or `doesn't work`;
- copyrighted assets, copied branding, bundled mod JARs, or content you cannot license;
- changes that disregard the pack's horror-survival focus;
- changes that remove credits, source-of-truth warnings, license notes, or sponsor content.

Proposals should fit the horror-survival direction or reduce real maintenance work.

---

## Before Opening an Issue

1. Install the latest release from CurseForge.
2. Launch with no extra mods, shaders, resource packs, or copied configs.
3. Confirm Minecraft `1.20.1`, Forge, and Java `17` where required.
4. Allocate `5 GB` as a starting point; `6–8 GB` preferred.
5. Create a clean test world on the release being tested.
6. Reproduce the issue.
7. Collect `logs/latest.log` and any crash report.
8. State whether the world is new or migrated from V1.1.2.

Attach the full log or crash report when the issue produces one.

---

## Pull Request Guidelines

Pull requests should be focused: one clear job per PR.

Good pull requests:

- explain what changed and why;
- link related issues when relevant;
- avoid unrelated rewrites;
- preserve the project tone and CurseForge source-of-truth warning;
- preserve Apache-2.0 wording and third-party license scope;
- preserve credits, attribution, mod names, links, and sponsor references;
- update all release-facing surfaces when changing version or mod metadata;
- include validation results.

Keep unrelated cleanup out of a focused change.

---

## Documentation Style

Keep writing direct, specific, useful, honest about uncertainty, and clear about what is supported.

Avoid corporate filler, fake certainty, giant paragraphs, jokes that hide instructions, and vague claims such as `optimized`, `fixed`, or `compatible` without evidence.

Keep the tone natural, but make instructions and claims testable.

---

## Mod Metadata and Server Changes

Changes involving mods, sides, dependencies, loaders, world generation, or server behavior need evidence.

1. Edit source metadata only with release evidence.
2. Keep cautious wording when proof is missing.
3. Do not call a mod server-safe because it looks client-only.
4. Preserve third-party names, links, credits, and permission notes.
5. Regenerate derived docs when source data changes.
6. Validate before committing.
7. Test V3.0.0 worldgen changes in new worlds and disposable migrated copies.
8. Test dedicated-server changes on a dedicated server or clearly mark them unverified.

---

## Validation

Run the maintained repository checks:

```bash
python3 .github/ci/validate_repository.py all
```

Run validator regression tests when changing CI scripts:

```bash
python3 -m unittest discover -s .github/ci -p 'test_*.py' -v
```

Run Markdown linting:

```bash
npx --yes markdownlint-cli2@0.18.1 "**/*.md" "!Releases/**"
```

Check whitespace:

```bash
git diff --check
```

If you cannot run a check, say which check and why.

---

## Support

Read [`SUPPORT.md`](./SUPPORT.md) for installation help, troubleshooting boundaries, and evidence requirements.
