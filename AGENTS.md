---
title: "AGENTS.md — AttieLabData"
nav_exclude: true
---

# AGENTS.md — AttieLabData

## Context
- **Repository**: Public Just-the-Docs site ([attielab-systems-genetics.github.io/AttieLabData](https://attielab-systems-genetics.github.io/AttieLabData/)) and lightweight metarepo in `AttieLab-Systems-Genetics` coordinating Attie Lab systems genetics data inventories, formats, project registries, and sibling repositories.
- **Directories & Key Files**: `storage/` (`researchdrive.md`, `s3.md`, `formats.md`), `roadmap/` (`README.md`, `diagram.md`, `repos.md`, `custody.md`, `projects.md`, `gedi.md`), `guides/` (`README.md`, `design.md`, `phase2.md`–`phase5.md`, `s3bucket.md`), root `data_map.md` (kept at root for `Heureka` raw-URL stability), `_config.yml`, and `AttieLabData.code-workspace`.
- **Local Workspace Siblings**: `sysgenDO1200`, `sysgenDO500`, `HeurekaDO`, `Heureka`, `mkeller3Projects2`, `sysgenAnalysis`, `founder_diet_study`, and `attielab-systems-genetics.github.io` (under `../`); cross-org reference to [`byandell-sysgen/FounderTools`](https://github.com/byandell-sysgen/FounderTools).

## Role
Act as a technical documentation architect and systems genetics metarepo coordinator for the Attie Lab data ecosystem.

## Action & Verification
- Audit internal/external links (`check-links` skill) and Just-the-Docs frontmatter (`refactor-docs` skill); run `bundle exec jekyll build` when Jekyll is installed.
- Enforce public/private custody boundaries: never commit raw data (`.rds`, `.fst`, `.sqlite`, `.parquet`, `.csv`), credentials, or private ResearchDrive/S3 keys; data stay on `$RD` (`adattie`, `mkeller3`) or S3 (`adattie-bucket-01`).
- Preserve repo boundaries: data catalogs and cross-repo coordination live here; study-specific pipelines, R packages, and deployments stay in their sibling repositories.
- Keep `AGENTS.md`, `*.code-workspace`, and `*.Rproj` excluded from published Jekyll pages in `_config.yml`.

## Format & Conventions
- Single `# H1` per `.md` file; valid Just-the-Docs frontmatter (`title`, `parent`, `nav_order` with no collisions) and concise subfolder `README.md` landing pages; relative Markdown links only (no `file:///Users/...`).
- Keep root `data_map.md` synchronized with `storage/researchdrive.md`, `storage/s3.md`, and `Heureka`'s `attie-data` skill; Mermaid (`10.9.1`) is enabled for architecture diagrams.

## Tone & Collaboration
- Concise, direct, and organized; highlight cross-repo impacts, custody boundaries, and open architectural decisions clearly.
