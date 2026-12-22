---
title: "Phase 3: Multi-Root Workspace & AGENTS.md"
parent: "Guides"
nav_order: 3
---

# Phase 3: Multi-Root Workspace, Org Site Link & Cross-Repo `AGENTS.md` Alignment

This plan continues [guides/design.md](design.md) and [guides/phase2.md](phase2.md). With `AttieLabData` refactored and published to GitHub Pages (`https://attielab-systems-genetics.github.io/AttieLabData/`), Phase 3 activates the multi-root workspace and aligns the local sibling repositories in `../`.

---

## 1. Open the Multi-Root Workspace

Follow [Multi-Folder Workspaces for Metarepos](https://byandell.github.io/DocumentTools/github/design/workspace/) to bring all 9 local repositories into one IDE window:

1. **Verify required symbolic links in `../`** (mount ResearchDrive volumes `/Volumes/mkeller3` and `/Volumes/adattie` first so symlinked repos resolve in Explorer and Source Control):
   - `../sysgenDO1200` → `/Volumes/mkeller3/General/main_directory`
   - `../sysgenDO500` → `/Volumes/mkeller3/General/DO500`
   - `../HeurekaDO` → `/Volumes/mkeller3/General/DO-Discovery_HEUREKA_2026-09-29`
   - `../Heureka` → `/Users/brianyandell/Heureka Bench/Heureka GitHub`
   - `../mkeller3Projects2` → `/Volumes/mkeller3/General/Projects2`
   - `../founder_diet_study` → `/Volumes/adattie/General/founder_diet_study`

*These point to the ResearchDrive folders, which each contain a GitHub folder and repo.*

1. **Open [AttieLabData.code-workspace](../AttieLabData.code-workspace)**:
   - Click **File → Open Workspace from File...**, select `AttieLabData.code-workspace`, and click **Open** (or click the **"Open Workspace"** button in the bottom-right corner when viewing the file in the editor).
2. **Verify Explorer & Source Control**:
   - Confirm all 9 folders appear in **Explorer**: `AttieLabData (Metarepo)`, `sysgenDO1200`, `sysgenDO500`, `HeurekaDO`, `Heureka`, `mkeller3Projects2`, `sysgenAnalysis`, `founder_diet_study`, and `attielab-systems-genetics.github.io`.
   - Confirm each repository tracks its own changes independently in **Source Control** (`⌃⇧G`).
3. **Start a fresh AI conversation** from the opened workspace:
   - Starting a new chat binds all 9 folders as active workspaces automatically, avoiding per-file access prompts across sibling repos.

### Starter Prompt for the New Workspace Chat

> Read `AttieLabData/chats/phase3.md` and execute Phase 3 across the open workspace:
>
> 1. Link `https://attielab-systems-genetics.github.io/AttieLabData/` from `attielab-systems-genetics.github.io`.
> 2. Update `AttieLabData/roadmap/README.md` and `AttieLabData/chats/phase2.md` to mark Phase 2 complete.
> 3. Audit each sibling repo in the workspace for an existing `AGENTS.md` and scaffold or refine concise CRAFT `AGENTS.md` files (using `agents-craft`) pointing back to `AttieLabData`.
> 4. Inspect `Heureka`'s `attie-data` skill (`Projects/Skill4AttieData`) and verify/align its sync protocol with `AttieLabData/data_map.md`.

---

## 2. Link `AttieLabData` from the Organization Site

- Inspect `../attielab-systems-genetics.github.io` to see how organization repos and resources are listed.
- Add a prominent link to the published `AttieLabData` metarepo site (`https://attielab-systems-genetics.github.io/AttieLabData/`) and GitHub repository (`https://github.com/AttieLab-Systems-Genetics/AttieLabData`).
- Check off the final Phase 2 item in [roadmap/README.md](../roadmap/README.md) and [guides/phase2.md](phase2.md).

---

## 3. Audit & Scaffold Sibling `AGENTS.md` Files

For each local sibling repository in `AttieLabData.code-workspace`, check whether `AGENTS.md` already exists, identify its archetype (per the `agents-craft` skill), and create or refine a concise 20–35 line CRAFT `AGENTS.md` with:

- Explicit link back to `AttieLabData` as the lab-wide storage (`RD`/`S3`), format, and metarepo hub.
- Clear custody and scope boundaries (no raw data committed; keep study-specific docs/code in the sibling repo).
- `nav_exclude: true` YAML frontmatter for any sibling that publishes a Just-the-Docs Jekyll site.

| Sibling Repo | Expected Archetype | Key Coordination Link |
| --- | --- | --- |
| `sysgenDO1200` | Documentation / data inventory | Documents `$RD/mkeller3/General/main_directory`; links to `AttieLabData/storage/researchdrive.md` |
| `sysgenDO500` | Documentation / data inventory | Documents `$RD/mkeller3/General/DO500`; links to `AttieLabData/storage/researchdrive.md` |
| `HeurekaDO` | Documentation / manifest | Documents `$RD/mkeller3/General/DO-Discovery_HEUREKA_2026-09-29` & `file_registry.csv` |
| `Heureka` | AI harness / skills | Hosts `attie-data` skill (`Projects/Skill4AttieData`); syncs with `AttieLabData/data_map.md` |
| `mkeller3Projects2` | Research workflows / scripts | Mirrors `$RD/mkeller3/General/Projects2`; legacy workflows upgraded by `sysgenAnalysis` |
| `sysgenAnalysis` | R package / analysis | Modular R package upgrading `mkeller3Projects2` |
| `founder_diet_study` | Data docs / Parquet schema | Documents `$RD/adattie/General/founder_diet_study` & Parquet schema (`DEVELOPER.md`) |
| `attielab-systems-genetics.github.io` | Documentation / Jekyll site | Organization landing page linking `AttieLabData` and sibling resources |

---

## 4. Align `data_map.md` ↔ `Heureka` (`attie-data` Skill)

- Inspect `../Heureka/Projects/Skill4AttieData` (and any `SKILL.md` / `data_map.md` copy inside `Heureka`).
- Confirm that any raw GitHub URLs pointing to `AttieLabData` resolve cleanly after the Phase 2 refactor:
  - `data_map.md` remains at the repo root (`raw.githubusercontent.com/AttieLab-Systems-Genetics/AttieLabData/main/data_map.md`).
  - Update any references in `Heureka` that still point to old root paths (`RD_Data.md`, `S3_Data.md`) so they point to `storage/researchdrive.md` and `storage/s3.md`.
- Document the exact refresh command/steps in [roadmap/custody.md](../roadmap/custody.md) so `data_map.md` never drifts out of sync.

---

## 5. Verification & Per-Repo Commit Checklist

- Validate every new/updated `AGENTS.md` (20–35 lines, single `# H1`, no duplication of `~/.agents/AGENTS.md`, valid relative links).
- Run `check-links` across modified docs in `AttieLabData` and `attielab-systems-genetics.github.io`.
- Stage, review, commit, and push changes **independently per repository** in Source Control (`⌃⇧G`)—or via `git -C ../<repo> status -sb`—preserving separate Git histories.
- Record completed Phase 3 outcomes in this file (`guides/phase3.md`) and update [roadmap/README.md](../roadmap/README.md).

---

## Outcomes (Completed 2026-12-21)

- **Multi-root workspace symlinks**: Replaced the 0-byte `../founder_diet_study` file with a symlink to `/Volumes/adattie/General/founder_diet_study` and documented all 6 required `../` symlinks in Step 1.
- **Organization site (`../attielab-systems-genetics.github.io`)**:
  - Updated `README.md` with prominent links to `https://attielab-systems-genetics.github.io/AttieLabData/`, `https://github.com/AttieLab-Systems-Genetics/AttieLabData`, core sibling repositories, and `byandell-sysgen/FounderTools` (16/16 external URLs verified via `check-links`).
  - Marked Phase 2 complete in [roadmap/README.md](../roadmap/README.md) and [guides/phase2.md](phase2.md).
- **Sibling `AGENTS.md` scaffolding (8 repos, each placed in its `.git` root; 19–23 lines, single `# H1`)**:
  - `../sysgenDO1200/GitHub/AGENTS.md`
  - `../sysgenDO500/GitHub/AGENTS.md`
  - `../HeurekaDO/GitHub/AGENTS.md`
  - `../Heureka/AGENTS.md`
  - `../mkeller3Projects2/R scripts/AGENTS.md`
  - `../sysgenAnalysis/AGENTS.md`
  - `../founder_diet_study/GitHub/AGENTS.md`
  - `../attielab-systems-genetics.github.io/AGENTS.md` *(with `nav_exclude: true`)*
- **`data_map.md` ↔ `Heureka` (`attie-data` skill) alignment**:
  - Updated `../Heureka/Projects/Skill4AttieData/attie-data/SKILL.md` to replace legacy `RD_Data.md`/`S3_Data.md` references with `storage/researchdrive.md`, `storage/s3.md`, `storage/formats.md`, and root `data_map.md`, and added `sysgenDO500` and `HeurekaDO`.
  - Synchronized `AttieLabData/data_map.md` and `../Heureka/Projects/Skill4AttieData/attie-data/data_map.md` (`Compiled 2026-12-21`, adding `DO500` and `HeurekaDO` entries).
  - Documented the exact `diff` and refresh workflow in [roadmap/custody.md](../roadmap/custody.md) (4/4 external URLs verified via `check-links`).
- **Pending manual step**: Review, stage, commit, and push changes independently per repository in Source Control (`⌃⇧G`).
