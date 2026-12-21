---
title: "Custody & AI Sync"
parent: "Repository Ecosystem"
nav_order: 1
---

# Custody Boundaries & AI Sync

The Attie Lab data ecosystem spans private institutional storage and public GitHub documentation. Preserving clear custody boundaries keeps documentation discoverable for collaborators and AI agents without exposing raw data or credentials.

## Public vs. Private Custody

| Layer | Visibility | Hosted On | What Belongs Here |
| --- | --- | --- | --- |
| Raw & processed datasets | Private / authenticated | UW ResearchDrive (`$RD/adattie`, `$RD/mkeller3`) & AWS S3 (`adattie-bucket-01`) | `.xlsx`, `.csv`, `.rds`, `.fst`, `.sqlite`, `.parquet` data files and scan outputs |
| Data catalogs & metarepo docs | Public | `AttieLab-Systems-Genetics/AttieLabData` | Storage inventories, file-naming schemas, format guides, repo maps, project trackers |
| Study-specific pipelines & packages | Public (or private while pre-publication) | Sibling repos (`sysgenDO1200`, `sysgenAnalysis`, `HeurekaDO`, etc.) | R/Python scripts, package code, folder READMEs, manifests (`file_registry.csv`) |
| Hosted web apps | Public or Posit Connect authenticated | UW DoIT Posit Connect, GitHub Pages, or S3-backed viewers | Interactive Shiny/web applications reading from authenticated backends |

**Rules enforced across `AttieLabData`:**

- Never commit raw data (`.rds`, `.fst`, `.sqlite`, `.parquet`, `.csv`), access keys, or ResearchDrive/S3 credentials.
- For pre-publication reports that need password-gated sharing on GitHub Pages, follow [Private Repos with Public Report](https://byandell.github.io/DocumentTools/github/design/private/) (local render + `staticrypt` or server-authenticated Posit Connect).

## `data_map.md` & `Heureka` Sync Protocol

[`data_map.md`](../data_map.md) is kept at the **repository root** so raw GitHub URLs referenced by external tools and the `Heureka` [`attie-data` skill](https://github.com/AttieLab-Systems-Genetics/Heureka/tree/main/Projects/Skill4AttieData) remain stable (`https://raw.githubusercontent.com/AttieLab-Systems-Genetics/AttieLabData/main/data_map.md`).

When updating [ResearchDrive (RD)](../storage/researchdrive.md), [AWS S3](../storage/s3.md), or [Data Formats](../storage/formats.md):

1. Update the detailed storage page under `storage/`.
2. Reflect summary changes (new folders, naming schemas, endpoints, or repos) in [`data_map.md`](../data_map.md) and update its `Compiled` date.
3. Sync the body of [`data_map.md`](../data_map.md) (without the Just-the-Docs YAML frontmatter or mirror banner) into `../Heureka/Projects/Skill4AttieData/attie-data/data_map.md` and update the `compiled` date in `../Heureka/Projects/Skill4AttieData/attie-data/SKILL.md`:

```bash
# Compare the body of AttieLabData/data_map.md against Heureka's skill copy
diff -u <(tail -n +14 data_map.md) ../Heureka/Projects/Skill4AttieData/attie-data/data_map.md
```

4. If Heureka Bench is running locally, verify the live skill copy at `~/Heureka Bench/.heureka/skills/attie-data/` (linked from `../Heureka/Projects/Skill4AttieData/attie-data_link`) reflects the updated `SKILL.md` and `data_map.md`.

## Shared Agent Conventions

- Global developer standards live in `~/.agents/AGENTS.md`.
- Repository-specific instructions live in each sibling repository's concise CRAFT `AGENTS.md` (see [Metarepos & Synthetic Monorepos](https://byandell.github.io/DocumentTools/github/design/metarepo/)).
- `AttieLabData/AGENTS.md` is excluded from published Jekyll pages via `_config.yml`.
