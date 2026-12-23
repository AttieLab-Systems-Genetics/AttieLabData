---
title: "Metarepo Design"
parent: "Guides"
nav_order: 1
---

# AttieLabData Metarepo Design

`AttieLab-Systems-Genetics/AttieLabData` is evolving into a **lightweight metarepo** with two complementary roles (following the pattern in [Design a Metarepo](https://byandell.github.io/DocumentTools/github/design/metarepo/) and [byandell-sysgen/FounderTools](https://github.com/byandell-sysgen/FounderTools)):

1. **Public data & ecosystem portal**: A Just-the-Docs GitHub Pages site (`https://attielab-systems-genetics.github.io/AttieLabData/`) documenting Attie Lab storage units (UW ResearchDrive and AWS S3), file format standards (`RDS`, `qtl2fst`, `sqlite`, `Parquet`), active lab projects/apps, and AI-ready data maps.
2. **Suite & data coordinator (lightweight metarepo)**: Connects independent `AttieLab-Systems-Genetics` repositories (and cross-org `byandell-sysgen/FounderTools`) via shared `AGENTS.md` conventions, a portable `.code-workspace` file, clear public/private custody boundaries, and a phased roadmap—without merging separate Git histories into a monorepo.

See
[Architecture Diagrams](../roadmap/diagram.md).

---

## 1. Initial Prompt & Step 0 (`AGENTS.md`)

**Prompt:**

> metarepo: make this a metarepo. Start with creating `AGENTS.md`. Then develop a plan to make this a metarepo drawing on `https://byandell.github.io/DocumentTools/github/design/metarepo/` and experience with `https://github.com/byandell-sysgen/FounderTools`. As in the latter document this prompt and plan in `chats/design.md`.

**Result:**

- Created [AGENTS.md](../AGENTS.md) (28 lines) using the `agents-craft` skill (CRAFT framework: `Context`, `Role`, `Action & Verification`, `Format & Conventions`, `Tone & Collaboration`).
- Added `nav_exclude: true` YAML frontmatter for Just-the-Docs compatibility and avoided duplicating universal rules from `~/.agents/AGENTS.md`.
- Established explicit public/private custody boundaries (no raw data or credentials committed; data stay on `$RD` and S3 `adattie-bucket-01`) and sibling repo boundaries (`HeurekaDO`, `Heureka`, `sysgenDO1200`, `sysgenDO500`, `mkeller3Projects2`, `sysgenAnalysis`, `founder_diet_study`, and cross-org `byandell-sysgen/FounderTools`).
- Documented this prompt and the phased metarepo design plan below in `chats/design.md`.

---

## 2. Current State Audit

Current files in `AttieLabData`:

| File | Current Role | Notes / Refactoring Opportunities |
| --- | --- | --- |
| [README.md](../README.md) | Overview, storage pointers, repo list, Data Formats + FST vs. Parquet comparison | Mixes executive hub with deep format comparison; split format guide into `storage/formats.md` and add `permalink: /` frontmatter for Just-the-Docs. |
| `RD_Data.md` → [storage/researchdrive.md](../storage/researchdrive.md) | UW ResearchDrive (`adattie`, `mkeller3`) inventory | Fixed minor Markdown typo (``[`mkeller3Projects2`]``) and moved under `storage/` in Phase 2. |
| `S3_Data.md` → [storage/s3.md](../storage/s3.md) | AWS S3 (`adattie-bucket-01/2026/`) layout (`prod/`, `dev/`, `physiological_qtl_app_s3/`) | Fixed minor backtick typo (`` `liver_isoforms` ``) and moved under `storage/` in Phase 2. |
| [data_map.md](../data_map.md) | Condensed AI-ready data map mirrored from `Heureka`'s `attie-data` skill | Kept at repo root with `parent: "Data Storage"` frontmatter for raw-URL stability. |
| `projects.md` → [roadmap/projects.md](../roadmap/projects.md) | Informal bullet list of ~10 lab apps & manuscripts | Converted into a structured tracker table in Phase 2 (consolidated into `roadmap/`). |
| `gedi.md` → [roadmap/gedi.md](../roadmap/gedi.md) | Notes on 2026 CTC GeDi Mouse Data workshop & `qtl2mr` | Moved with Just-the-Docs frontmatter in Phase 2 (consolidated into `roadmap/`). |
| [AGENTS.md](../AGENTS.md) | Project agent contract (CRAFT, 28 lines) | Created in Step 0; exclude from Jekyll pages in `_config.yml`. |
| `.gitignore` | Ignores `.Rproj.user`, `.Rhistory`, `*.Rproj`, etc. | Keep clean; ensure data artifacts (`.rds`, `.fst`, `.parquet`, `.sqlite`) are never committed. |

**Missing metarepo scaffolding (compared with `FounderTools`):**

- No `_config.yml` (Just-the-Docs Jekyll configuration, Mermaid 10.9.1, `jekyll-relative-links`, `exclude:` list).
- No `AttieLabData.code-workspace` for multi-root VS Code / Antigravity IDE coordination.
- No structured subfolder hierarchy (`storage/`, `repos/`, `projects/`, `roadmap/`) or 3-level Jekyll frontmatter (`title`, `parent`, `nav_order`).

---

## 3. Ecosystem Architecture & Custody Boundaries

`AttieLabData` sits at the center of a **mixed public/private custody** landscape (per [Private Repos with Public Report](https://byandell.github.io/DocumentTools/github/design/private/)): raw and processed datasets remain private on institutional storage (UW ResearchDrive and S3), while metadata, schemas, workflows, and documentation live in public GitHub repositories.

```mermaid
flowchart TB
  subgraph STORAGE["Institutional Data Storage (Private / Authenticated)"]
    direction LR
    RD_AD["ResearchDrive: adattie (legacy + Founder studies)"]
    RD_MK["ResearchDrive: mkeller3 (DO1200, DO500, HeurekaDO, Projects2)"]
    S3["AWS S3: adattie-bucket-01 (miniViewer_3.0, DO_mapping_files, physiological_qtl_app_s3)"]
  end

  subgraph META["Coordination Metarepo (Public)"]
    ALD["AttieLab-Systems-Genetics/AttieLabData\n(Storage catalogs, data_map.md, repo registry, projects, roadmap)"]
  end

  subgraph DATA_REPOS["Data-Documentation Repos (AttieLab-Systems-Genetics)"]
    direction LR
    DO1200["sysgenDO1200"]
    DO500["sysgenDO500"]
    HDO["HeurekaDO"]
    FDS["founder_diet_study"]
  end

  subgraph CODE_REPOS["Analysis, Discovery & App Repos"]
    direction LR
    MKP2["mkeller3Projects2"]
    SGA["sysgenAnalysis"]
    HEU["Heureka (attie-data skill)"]
    APPS["QTL Viewer / Mouse-SNP-Wizard / qtl2shiny"]
  end

  subgraph CROSS_ORG["Cross-Org Companion Metarepo (byandell-sysgen)"]
    FT["FounderTools\n(dataStore, foundr, foundrShiny, foundrHarmony\n+ FounderCalciumStudy / FounderDietStudy)"]
  end

  STORAGE -.->|"metadata & schemas only (no raw data)"| ALD
  ALD -->|"coordinates & links"| DATA_REPOS
  ALD -->|"coordinates & links"| CODE_REPOS
  ALD <-->|"cross-org alignment (S3/FST & Founder studies)"| CROSS_ORG
  HEU <-->|"syncs data_map.md"| ALD
```

### Coordinated Repository Matrix

| Repository | Org | Branch | Role & Boundary |
| --- | --- | --- | --- |
| [AttieLabData](https://github.com/AttieLab-Systems-Genetics/AttieLabData) | `AttieLab-Systems-Genetics` | `main` | **This metarepo**: storage catalog (`RD`, `S3`), format standards, AI `data_map.md`, project/app registry, cross-repo roadmap |
| [sysgenDO1200](https://github.com/AttieLab-Systems-Genetics/sysgenDO1200) | `AttieLab-Systems-Genetics` | `main` | Documents `$RD/mkeller3/General/main_directory` (DO1200 pipeline & folder READMEs) |
| [sysgenDO500](https://github.com/AttieLab-Systems-Genetics/sysgenDO500) | `AttieLab-Systems-Genetics` | `main` | Documents `$RD/mkeller3/General/DO500` (DO500 study) |
| [HeurekaDO](https://github.com/AttieLab-Systems-Genetics/HeurekaDO) | `AttieLab-Systems-Genetics` | `main` | Documents `$RD/mkeller3/General/DO-Discovery_HEUREKA_2026-09-29` & `file_registry.csv` |
| [Heureka](https://github.com/AttieLab-Systems-Genetics/Heureka) | `AttieLab-Systems-Genetics` | `main` | Heureka Labs AI harness & `attie-data` skill (mirrors `data_map.md`) |
| [mkeller3Projects2](https://github.com/AttieLab-Systems-Genetics/mkeller3Projects2) | `AttieLab-Systems-Genetics` | `master` | Mark Keller R workflows mirroring `$RD/mkeller3/General/Projects2` |
| [sysgenAnalysis](https://github.com/AttieLab-Systems-Genetics/sysgenAnalysis) | `AttieLab-Systems-Genetics` | `main` | Modular R analysis package upgrading `mkeller3Projects2` |
| [founder_diet_study](https://github.com/AttieLab-Systems-Genetics/founder_diet_study) | `AttieLab-Systems-Genetics` | `master` | Founder diet study support data docs & Parquet migration schema (`DEVELOPER.md`) |
| [AttieLab-QTL-Viewer](https://github.com/AttieLab-Systems-Genetics/AttieLab-QTL-Viewer) | `AttieLab-Systems-Genetics` | `main` | QTL Viewer web resource |
| [Mouse-SNP-Wizard](https://github.com/AttieLab-Systems-Genetics/Mouse-SNP-Wizard) | `AttieLab-Systems-Genetics` | `main` | Mouse SNP query/viewer tool |
| [qtl2shiny](https://github.com/AttieLab-Systems-Genetics/qtl2shiny) / [qtl2shinyApp](https://github.com/AttieLab-Systems-Genetics/qtl2shinyApp) | `AttieLab-Systems-Genetics` | `master` / `main` | R/qtl2 Shiny app and operational deployment |
| [FounderTools](https://github.com/byandell-sysgen/FounderTools) | `byandell-sysgen` | `main` | **Companion metarepo** for the Founder study suite (`byandell/dataStore`, `foundr`, `foundrShiny`, `foundrHarmony`, `FounderCalciumStudy`, `FounderDietStudy`) |

---

## 4. Target Folder Layout & Just-the-Docs Navigation

Modeled directly on `FounderTools` (`remote_theme: just-the-docs/just-the-docs`, `jekyll-relative-links`, `jekyll-redirect-from`, `mermaid: version: "10.9.1"`):

```text
AttieLabData/
├── AGENTS.md                       # Project agent contract (nav_exclude: true)
├── AttieLabData.code-workspace     # Multi-root IDE workspace (excluded from Jekyll)
├── _config.yml                     # Just-the-Docs site config
├── README.md                       # Home page (permalink: /, nav_order: 0)
├── data_map.md                     # Condensed AI data map (keep at root or redirect)
├── storage/                        # nav_order: 1 — Data Storage & Formats
│   ├── README.md                   #   Storage overview & custody boundaries
│   ├── researchdrive.md            #   From RD_Data.md (redirect_from: /RD_Data.html)
│   ├── s3.md                       #   From S3_Data.md (redirect_from: /S3_Data.html)
│   └── formats.md                  #   RDS, qtl2fst, sqlite, Parquet comparison
├── repos/                          # nav_order: 2 — Repository Ecosystem
│   ├── README.md                   #   Coordinated repo matrix & dependency graph
│   └── custody.md                  #   Public/private boundaries & AI skill sync
├── projects/                       # nav_order: 3 — Lab Projects & Apps
│   ├── README.md                   #   Active apps, endpoints & manuscript tracker (from projects.md)
│   └── gedi.md                     #   GeDi Mouse Data & CTC 2026 workshop (from gedi.md)
├── roadmap/                        # nav_order: 4 — Metarepo & Modernization Roadmap
│   └── README.md                   #   Phased plan (metarepo rollout, Parquet/S3, AI readiness)
└── chats/                          # Planning logs (excluded from Jekyll)
    └── design.md                   #   This design document
```

### Target `_config.yml` Exclusions

Following `FounderTools/_config.yml`, exclude internal agent/workspace/planning files from Jekyll builds:

```yaml
exclude:
  - "AGENTS.md"
  - "chats/"
  - "*.code-workspace"
  - "*.Rproj"
```

### Target `AttieLabData.code-workspace`

Following [Multi-Folder Workspaces for Metarepos](https://byandell.github.io/DocumentTools/github/design/workspace/) and `FounderTools.code-workspace`, use portable relative paths so any uncloned sibling degrades gracefully:

```json
{
  "folders": [
    { "name": "AttieLabData (Metarepo)", "path": "." },
    { "name": "sysgenDO1200", "path": "../sysgenDO1200" },
    { "name": "sysgenDO500", "path": "../sysgenDO500" },
    { "name": "HeurekaDO", "path": "../HeurekaDO" },
    { "name": "Heureka", "path": "../Heureka" },
    { "name": "mkeller3Projects2", "path": "../mkeller3Projects2" },
    { "name": "sysgenAnalysis", "path": "../sysgenAnalysis" },
    { "name": "founder_diet_study", "path": "../founder_diet_study" },
    { "name": "FounderTools (byandell-sysgen)", "path": "../../byandell-sysgen/FounderTools" }
  ],
  "settings": {}
}
```

---

## 5. Phased Implementation Plan

### Phase 1: Metarepo Foundation *(Complete)*

- [x] Create concise CRAFT [AGENTS.md](../AGENTS.md) (`agents-craft` skill).
- [x] Document prompt and metarepo architecture plan in `chats/design.md`.
- [x] Resolve open design decisions (Section 6 below).
- [x] Add `_config.yml` (Just-the-Docs + Mermaid + exclusions) and `AttieLabData.code-workspace` (scoped to local clones in `../`).

### Phase 2: Documentation Refactor & GitHub Pages *(Complete)*

- [x] Refactor root `.md` files into `storage/`, `repos/`, `projects/`, and `roadmap/` with valid Just-the-Docs frontmatter (`refactor-docs` skill).
- [x] Extract the Data Formats and FST vs. Parquet comparison from `README.md` into `storage/formats.md`, keeping `README.md` focused as the metarepo home page (`permalink: /`).
- [x] Fix existing Markdown typos in `RD_Data.md` (`mkeller3Projects2`) and `S3_Data.md` (`liver_isoforms`).
- [x] Keep `data_map.md` at the repo root (with `parent: "Data Storage"`) and add `redirect_from:` frontmatter for moved pages.
- [x] Enable GitHub Pages on `AttieLab-Systems-Genetics/AttieLabData` (`main` branch, root `/`) and verify structure and relative links locally.

See [guides/phase2.md](phase2.md) for the expanded Phase 2 log.

### Phase 3: Multi-Root Workspace, Org Site Link & Cross-Repo `AGENTS.md` Sync *(Next)*

- [ ] Open `AttieLabData.code-workspace` and start a fresh multi-root workspace chat across the 9 local repositories.
- [ ] Link `https://attielab-systems-genetics.github.io/AttieLabData/` from `../attielab-systems-genetics.github.io`.
- [ ] Audit/scaffold concise CRAFT `AGENTS.md` files in the 8 local sibling repos with reciprocal links back to `AttieLabData`.
- [ ] Verify and formalize the sync protocol between `AttieLabData/data_map.md` and `Heureka/Projects/Skill4AttieData` (`attie-data` skill).

See [guides/phase3.md](phase3.md) for the expanded Phase 3 plan.

### Phase 4: Lab App Registry, Custody & Format Standards

- [ ] Upgrade `projects.md` into `projects/README.md` with a structured status table (app name, manuscript/owner, hosting platform, Shiny vs. non-Shiny migration status, repo link, live URL).
- [ ] Align `storage/formats.md` and S3 conventions with `FounderTools/storage/` (S3/FST conventions) and `founder_diet_study/DEVELOPER.md` (Parquet migration schema).
- [ ] Document public/private custody rules in `repos/custody.md` (ResearchDrive, S3/Globus, Posit Connect, and `staticrypt` options from `DocumentTools/github/design/private.md`).

### Phase 5: Lightweight Governance & Future Synthetic Monorepo

- [ ] Add periodic link and frontmatter verification (`check-links` skill; optional GitHub Actions check for Jekyll build & broken links).
- [ ] Link `AttieLabData` cleanly from the org landing site (`attielab-systems-genetics.github.io`) and `.github` org profile.
- [ ] Evaluate manifest-based or Polygraph/meta-harness cross-repo tooling once multi-repo AI workflows mature across `AttieLab-Systems-Genetics` and `byandell-sysgen`.

---

## 6. Design Decisions *(Resolved)*

1. **`data_map.md` location**: **Keep at repository root** (`data_map.md`) with `parent: "Data Storage"` frontmatter so raw GitHub URLs used by `Heureka`'s `attie-data` skill stay intact.
2. **GitHub Pages URL & Org Site**: **Enable and link** GitHub Pages at `https://attielab-systems-genetics.github.io/AttieLabData/` and link from `attielab-systems-genetics.github.io`.
3. **Workspace default folders**: **Local `../` clones only** (`~/Documents/GitHub/attie/`); do not include `FounderTools` or other repos in `../../byandell-sysgen`.
4. **Scope of `projects/`**: **Make visible as a folder** (`projects/README.md` + `projects/gedi.md`).
