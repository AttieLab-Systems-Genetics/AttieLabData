---
title: "Phase 2: Documentation Refactor"
parent: "Guides"
nav_order: 2
---

# Phase 2: Metarepo Scaffolding & Just-the-Docs Refactor

This log continues [guides/design.md](design.md) in a separate file (following `FounderTools/chats/phase2.md`) to keep planning notes concise and easy to scan.

---

## Prompt & Decisions

**Prompt:**

> Q1: keep at root. Q2: enable and link. Q3: stick to repos with local copies in `../attie`; do not include `FounderTools` or others in `../../byandell-sysgen`. Q4: make visible as folder. Scaffold and begin phase 2. Decide whether to document phase 2 in `chats/design.md` or create another `chats/` file to avoid overly long pages.

**Decisions Applied:**

- **Q1**: Kept [`data_map.md`](../data_map.md) at the repository root with `parent: "Data Storage"` (`nav_order: 4`) so raw GitHub URLs used by `Heureka`'s `attie-data` skill remain unbroken.
- **Q2**: Configured [`_config.yml`](../_config.yml) for `https://attielab-systems-genetics.github.io/AttieLabData/` with external nav links to GitHub and `AttieLab-Systems-Genetics`; next manual step is enabling GitHub Pages in repo settings and adding a link from `attielab-systems-genetics.github.io`.
- **Q3**: Scoped [`AttieLabData.code-workspace`](../AttieLabData.code-workspace) strictly to local sibling clones in `../` (`sysgenDO1200`, `sysgenDO500`, `HeurekaDO`, `Heureka`, `mkeller3Projects2`, `sysgenAnalysis`, `founder_diet_study`, `attielab-systems-genetics.github.io`); excluded `../../byandell-sysgen/*`.
- **Q4**: Made `projects/` a visible Just-the-Docs section (`projects/README.md` + `projects/gedi.md`).
- **Logging**: Created `chats/phase2.md` and linked it from [chats/design.md](design.md).

---

## Changes Made

### 1. Metarepo Scaffolding

- Added [`_config.yml`](../_config.yml) (`remote_theme: just-the-docs/just-the-docs`, `jekyll-relative-links`, `jekyll-redirect-from`, `mermaid: version: "10.9.1"`, `defaults: layout: default`, and `exclude:` for `AGENTS.md`, `chats/`, `*.code-workspace`, `*.Rproj`).
- Added [`AttieLabData.code-workspace`](../AttieLabData.code-workspace) with portable relative paths to local `../` siblings.

### 2. Documentation Refactor (`refactor-docs`)

- **`storage/`** (`nav_order: 1`, `has_children: true`):
  - [`storage/README.md`](../storage/README.md) — Storage overview table and section links.
  - [`storage/researchdrive.md`](../storage/researchdrive.md) — Migrated from `RD_Data.md` (`redirect_from: [/RD_Data.html, /RD_Data/]`); fixed typo `"original"` and backtick in ``[`mkeller3Projects2`]``.
  - [`storage/s3.md`](../storage/s3.md) — Migrated from `S3_Data.md` (`redirect_from: [/S3_Data.html, /S3_Data/]`); fixed backtick typo in `` `liver_isoforms` ``.
  - [`storage/formats.md`](../storage/formats.md) — Extracted Data Formats and FST vs. Parquet comparison from `README.md`.
  - [`data_map.md`](../data_map.md) — Kept at repo root with `parent: "Data Storage"`, `nav_order: 4`.
- **`repos/`** (`nav_order: 2`, `has_children: true`):
  - [`roadmap/repos.md`](../roadmap/repos.md) *(originally `repos/README.md`)* — Ecosystem repository matrix and workspace guide.
  - [`roadmap/custody.md`](../roadmap/custody.md) *(originally `repos/custody.md`)* — Public/private custody rules, `data_map.md` / `Heureka` sync protocol, and `AGENTS.md` conventions.
- **`projects/`** *(later consolidated into `roadmap/`)*:
  - [`roadmap/projects.md`](../roadmap/projects.md) *(originally `projects/README.md`)* — Migrated from `projects.md` into a structured app & manuscript tracker.
  - [`roadmap/gedi.md`](../roadmap/gedi.md) *(originally `projects/gedi.md`)* — Migrated from `gedi.md`.
- **`roadmap/`** (`nav_order: 4`):
  - [`roadmap/README.md`](../roadmap/README.md) — Public 5-phase metarepo roadmap.
- **Root updates**:
  - Updated [`README.md`](../README.md) (`permalink: /`, `nav_order: 0`) into a concise home page.
  - Updated [`AGENTS.md`](../AGENTS.md) to reflect the new directories, `_config.yml`, and local workspace siblings.
  - Removed migrated root files (`RD_Data.md`, `S3_Data.md`, `projects.md`, `gedi.md`) to prevent duplicate pages and Jekyll redirect collisions.

---

## Remaining Phase 2 Manual Steps

1. ~~Review, commit, and push these changes to `AttieLab-Systems-Genetics/AttieLabData`.~~ *(Done)*
2. ~~In GitHub **Settings → Pages**, set **Source** to **Deploy from a branch** (`main` / `/ (root)`) so `https://attielab-systems-genetics.github.io/AttieLabData/` publishes.~~ *(Done)*
3. ~~Add a link to `https://attielab-systems-genetics.github.io/AttieLabData/` in sibling repo `../attielab-systems-genetics.github.io` — moved into [guides/phase3.md](phase3.md) once the multi-root workspace is open.~~ *(Done in Phase 3)*
