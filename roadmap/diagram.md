---
title: "Architecture Diagrams"
parent: "Roadmap"
nav_order: 1
---

# Architecture Diagrams

These diagrams separate the `AttieLabData` ecosystem into three views: an overview of connections to external tool suites, the institutional data layer, and the analysis and application layer. See [Repository Ecosystem](repos.md) for the full repository matrix.

## 1. Ecosystem Overview & External Tool Connections

```mermaid
flowchart TB
  subgraph LAB["AttieLab-Systems-Genetics"]
    direction LR
    DATA["Data-Documentation Repos (DO1200, DO500, HeurekaDO, founder_diet_study)"]
    TOOLS["Lab Analysis & Web Apps (mkeller3Projects2, sysgenAnalysis, QTL Viewer)"]
  end

  ALD["AttieLabData (Metarepo & data_map.md)"]

  subgraph EXT["External & Companion Tools"]
    direction LR
    HEU["Heureka (Heureka Bench / attie-data)"]
    FT["FounderTools (byandell-sysgen)"]
    QTL2["qtl2tools (R/qtl2, qtl2fst, qtl2shiny, qtl2mr)"]
  end

  DATA -->|"documented by"| ALD
  TOOLS -->|"coordinated by"| ALD
  ALD <-->|"syncs data_map.md"| HEU
  ALD <-->|"S3/FST & Founder alignment"| FT
  ALD -->|"formats & app links"| QTL2
```

## 2. Data Storage & Data-Documentation Repos

Raw and processed datasets stay on private UW institutional storage; public GitHub repositories mirror documentation, schemas, and curated manifests only.

```mermaid
flowchart TB
  subgraph STORAGE["Private Data Store"]
    direction LR
    RD_AD["RD: adattie"]
    S3["S3: adattie-bucket-01"]
    RD_MK["RD: mkeller3"]
  end

  subgraph DATA_REPOS["Public Document Repos"]
    direction LR
    FDS["founder_diet_study"]
    DO1200["sysgenDO1200"]
    DO500["sysgenDO500"]
    HDO["HeurekaDO"]
  end

  ALD["AttieLabData (overview and Data Map)"]

  RD_AD -.->|"docs & Parquet schema"| FDS
  RD_MK -.->|"subfolder READMEs"| DO1200
  RD_MK -.->|"subfolder READMEs"| DO500
  RD_MK -.->|"manifest & Parquet docs"| HDO
  RD_AD -.->|"partition summary"| ALD
  S3 -.->|"bucket catalog"| ALD
  RD_MK -.->|"partition summary"| ALD
  ALD -->|"indexes & links"| DATA_REPOS
```

## 3. Analysis Tools, AI Skills & Web Applications

```mermaid
flowchart TB
  ORG["AttieLab-Systems-Genetics"]
  ALD["AttieLabData (Metarepo)"]

  subgraph WORKFLOWS["Analysis Workflows"]
    direction TB
    MKP2["mkeller3Projects2"]
    SGA["sysgenAnalysis"]
    MKP2 -->|"upgraded by"| SGA
  end

  subgraph AI["AI Harness"]
    direction LR
    HEU["Heureka (attie-data skill)"]
    AGY["Antigravity (AGENTS.md & skills)"]
  end

  subgraph APPS["Web Applications"]
    direction LR
    QVIEW["AttieLab-QTL-Viewer & Mouse-SNP-Wizard"]
    QSHINY["qtl2shiny / qtl2shinyApp"]
    S3APPS["S3 Viewers (miniViewer 3.0, physiological QTL)"]
    FAPPS["Founder Apps (Posit Connect / FounderTools)"]
  end

  ORG -->|"links to"| ALD
  ALD -->|"coordinates"| WORKFLOWS
  ALD <-->|"syncs data_map.md"| HEU
  ALD <-->|"uses AGENTS.md & workspace"| AGY
  ALD -->|"tracks in roadmap/projects.md"| APPS
```
