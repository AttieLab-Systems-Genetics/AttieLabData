---
title: "Repository Ecosystem"
nav_order: 2
has_children: true
---

# Repository Ecosystem

`AttieLabData` acts as a lightweight metarepo coordinating independent repositories in the [AttieLab-Systems-Genetics](https://github.com/AttieLab-Systems-Genetics) GitHub organization—and aligning cross-organizationally with [byandell-sysgen/FounderTools](https://github.com/byandell-sysgen/FounderTools)—without merging their Git histories or altering their custody boundaries.

## Architecture Overview

```mermaid
flowchart TB
  subgraph STORAGE["Institutional Data Storage (Private / Authenticated)"]
    direction LR
    RD_AD["ResearchDrive: adattie"]
    RD_MK["ResearchDrive: mkeller3"]
    S3["AWS S3: adattie-bucket-01"]
  end

  subgraph META["Coordination Metarepo (Public)"]
    ALD["AttieLab-Systems-Genetics/AttieLabData"]
  end

  subgraph DATA_REPOS["Data-Documentation Repos"]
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

  subgraph CROSS_ORG["Companion Metarepo (byandell-sysgen)"]
    FT["FounderTools (foundr*, Founder*Study)"]
  end

  STORAGE -.->|"metadata & schemas only"| ALD
  ALD -->|"coordinates & links"| DATA_REPOS
  ALD -->|"coordinates & links"| CODE_REPOS
  ALD <-->|"S3/FST & Founder alignment"| CROSS_ORG
  HEU <-->|"syncs data_map.md"| ALD
```

## Coordinated Repositories

| Repository | Organization | Branch | Role & Scope |
| --- | --- | --- | --- |
| [AttieLabData](https://github.com/AttieLab-Systems-Genetics/AttieLabData) | `AttieLab-Systems-Genetics` | `main` | **This metarepo**: storage catalog, format guides, `data_map.md`, project/app registry, roadmap |
| [sysgenDO1200](https://github.com/AttieLab-Systems-Genetics/sysgenDO1200) | `AttieLab-Systems-Genetics` | `main` | Documents `$RD/mkeller3/General/main_directory` (DO1200 pipeline & subfolder READMEs) |
| [sysgenDO500](https://github.com/AttieLab-Systems-Genetics/sysgenDO500) | `AttieLab-Systems-Genetics` | `main` | Documents `$RD/mkeller3/General/DO500` (DO500 study) |
| [HeurekaDO](https://github.com/AttieLab-Systems-Genetics/HeurekaDO) | `AttieLab-Systems-Genetics` | `main` | HeurekaDO Discovery Platform & `$RD/mkeller3/General/DO-Discovery_HEUREKA_2026-09-29` manifest |
| [Heureka](https://github.com/AttieLab-Systems-Genetics/Heureka) | `AttieLab-Systems-Genetics` | `main` | [Heureka Labs](https://heurekalabs.co) AI harness & [`attie-data` skill](https://github.com/AttieLab-Systems-Genetics/Heureka/tree/main/Projects/Skill4AttieData) |
| [mkeller3Projects2](https://github.com/AttieLab-Systems-Genetics/mkeller3Projects2) | `AttieLab-Systems-Genetics` | `master` | Mark Keller R workflows mirroring `$RD/mkeller3/General/Projects2` |
| [sysgenAnalysis](https://github.com/AttieLab-Systems-Genetics/sysgenAnalysis) | `AttieLab-Systems-Genetics` | `main` | Systems genetics R analysis package upgrading `mkeller3Projects2` |
| [founder_diet_study](https://github.com/AttieLab-Systems-Genetics/founder_diet_study) | `AttieLab-Systems-Genetics` | `master` | Founder diet study data documentation & Parquet migration schema |
| [AttieLab-QTL-Viewer](https://github.com/AttieLab-Systems-Genetics/AttieLab-QTL-Viewer) | `AttieLab-Systems-Genetics` | `main` | QTL Viewer web resource |
| [Mouse-SNP-Wizard](https://github.com/AttieLab-Systems-Genetics/Mouse-SNP-Wizard) | `AttieLab-Systems-Genetics` | `main` | Mouse SNP query and visualization tool |
| [qtl2shiny](https://github.com/AttieLab-Systems-Genetics/qtl2shiny) / [qtl2shinyApp](https://github.com/AttieLab-Systems-Genetics/qtl2shinyApp) | `AttieLab-Systems-Genetics` | `master` / `main` | R/qtl2 Shiny app and operational deployment |
| [attielab-systems-genetics.github.io](https://github.com/AttieLab-Systems-Genetics/attielab-systems-genetics.github.io) | `AttieLab-Systems-Genetics` | `main` | Organization website for `AttieLab-Systems-Genetics` |
| [FounderTools](https://github.com/byandell-sysgen/FounderTools) | `byandell-sysgen` | `main` | Companion metarepo for the Founder suite (`foundr`, `FounderData`, `foundrShiny`, `foundrHarmony`, `FounderCalciumStudy`, `FounderDietStudy`) |

## Multi-Root IDE Workspace

For local cross-repo work in VS Code or Antigravity IDE, open `AttieLabData.code-workspace` (at the repository root) rather than opening a single folder. It attaches local sibling clones from `../` (`sysgenDO1200`, `sysgenDO500`, `HeurekaDO`, `Heureka`, `mkeller3Projects2`, `sysgenAnalysis`, `founder_diet_study`, and `attielab-systems-genetics.github.io`) while keeping each repository's Git history independent.

## Section Guides

- [Custody & AI Sync](custody.md) — Public/private storage boundaries, `data_map.md` synchronization with `Heureka`, and `AGENTS.md` conventions.
