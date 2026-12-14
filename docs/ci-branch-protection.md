<!-- markdownlint-disable MD013 -->

# CI and Branch Protection Guide

This repository uses CI to protect the maintenance surface of **Still Watching**: documentation, metadata, release-facing HTML, links, workflow hygiene, and repository safety checks.

It does **not** build Minecraft, Forge, Java, Gradle, Maven, npm packages, or prove that a playable modpack works. Playable Still Watching releases belong on CurseForge.

---

## Project Baseline

| Item | Value |
| --- | --- |
| Project | Still Watching |
| Minecraft | `1.20.1` |
| Loader | Forge |
| Java | Java `17` where required |
| CurseForge Project ID | `1420406` |
| Current documented release | Still Watching V3.0.0 |
| RAM | `5 GB` starting allocation; `6–8 GB` preferred |
| Repository license | Apache-2.0 for original repository files only |

The CI should enforce consistency around this baseline, not pretend to validate every third-party mod or runtime behavior.

---

## Release-Facing Files

A version, modlist, or release-direction change should be checked across at least:

- `.github/ci/project-metadata.json`;
- `README.md`;
- `CHANGELOG.md`;
- `latest-modlist.md`;
- `installation-guide.md`;
- `docs/server-pack-guide.md`;
- `curseforge-description.html`;
- `SUPPORT.md`;
- `SECURITY.md`;
- `CONTRIBUTING.md`.

Updating one file while leaving nine stale is not release maintenance. It is documentation whack-a-mole.

---

## What CI Checks

The maintained validation script is:

```bash
python3 .github/ci/validate_repository.py all
```

It checks:

- required files and directories;
- project metadata drift;
- CurseForge-description HTML sanity;
- mod-list structure, including the declared entry count and duplicates;
- internal links;
- workflow security policy;
- commit-range whitespace errors (not just uncommitted worktree changes);
- suspicious committed secrets;
- merge-conflict markers;
- forbidden junk files;
- oversized files outside expected asset and release paths;
- dead references to deleted helper scripts.

The Python validator regression suite runs on every push and pull request:

```bash
python3 -m unittest discover -s .github/ci -p 'test_*.py' -v
```

Release ZIP structure, unsafe member paths, duplicates, symlinks and current archive CRC are independently checked without extraction:

```bash
python3 .github/ci/validate_archives.py
```

A CurseForge manifest is inspected for Minecraft/Forge compatibility **when present**. Missing manifests do not make repository source ZIPs playable or constitute runtime verification.

Markdown linting uses the checked-in `.markdownlint-cli2.yaml` rules for **all maintained Markdown**, rather than only changed files:

```bash
npx --yes markdownlint-cli2@0.18.1 "**/*.md" "!Releases/**"
```

For link-heavy edits:

```bash
python3 .github/ci/validate_repository.py links --external-links
```

CurseForge, shields, and CDN hosts can rate-limit or block CI user agents. Validation should distinguish a hostile robot gate from an actually broken project link.

---

## Release Consistency Checks

The documented release, inventory and checked-in CurseForge HTML now describe V3.0.0. No V3.0.0 repository ZIP is supplied. The existing `archive_release` pin remains V2.0.1 for CRC and manifest checks; V2.0.2 is also present in the archive directory. CI checks all ZIPs structurally. Do not advance the archive pin until an appropriate archive is supplied and reviewed.

Human review should confirm:

- the V3.0.0 inventory has 63 distinct entries, with 6 additions, 23 removals and 57 retained against documented V2.0.1;
- the changelog preserves historical releases;
- README and CurseForge source describe the native Archive, Compilium, five shader choices and revised generation stack;
- migration docs warn about worlds, backpacks and FTB progression;
- dedicated-server docs distinguish client-only Compilium from Still Watching Core and do not claim untested support;
- documentation and archive metadata remain distinct from actual CurseForge publication.

---

## What CI Should Not Require

CI should **not** require:

- building or launching Minecraft;
- downloading every third-party dependency;
- proving that a GitHub ZIP is playable;
- bundling third-party mod JARs;
- generating release files from untrusted pull requests;
- runtime compatibility claims without an actual test environment.

Repository CI validates repository claims. It is not a séance that can infer whether eighty third-party components behave perfectly in-game.

---

## Required Checks

The stable aggregate required status is `Required checks`. It includes repository validation, validator regression tests, Markdown lint, workflow security lint, and release archive integrity. Scheduled third-party link probing remains advisory.

The maintenance workflow does **not** prove that the modpack launches, that third-party mods are compatible, or that Forge servers can start successfully. Only actual Minecraft runtime tests can establish those results.

## Recommended Branch Protection for Main

Recommended settings:

- Require a pull request before merging to `main`.
- Require CI checks before merging.
- Require branches to be up to date when practical.
- Block force pushes and deletion of `main`.
- Require conversation resolution.
- Require linear history when the maintainer prefers it.
- Optionally require signed commits when stricter provenance is worth the friction.

The goal is simple: make accidental breakage harder than doing the right thing.

---

## Workflow Security Rules

Keep the workflow boring and locked down:

- Use `pull_request`, not `pull_request_target`, for untrusted pull requests.
- Keep top-level permissions at `contents: read`.
- Pin marketplace actions to approved immutable SHAs.
- Use concurrency cancellation and job timeouts.
- Use `set -euo pipefail` in Bash steps.
- Do not grant write permissions without a clear reviewed reason.

CI should guard the door. It should not become the monster in the house.

---

## License Notes for Automation

Original repository files are Apache-2.0 licensed through [`../LICENSE`](../LICENSE). CI may validate those repository files.

That does not relicense Minecraft, Forge, CurseForge, third-party mods, screenshots, shaders, resource packs, sounds, textures, or external assets. CI should not encourage bundling or redistribution outside allowed channels.
