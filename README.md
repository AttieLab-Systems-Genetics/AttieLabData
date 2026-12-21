---
title: "Home"
nav_order: 0
permalink: /
---

# Attie Lab Data

`AttieLabData` is the public documentation site and lightweight coordination metarepo for systems genetics data and analysis tools from the [Attie Lab](https://attielab.biochem.wisc.edu/) at the [University of Wisconsin–Madison](https://www.wisc.edu/). It coordinates repositories in the [AttieLab-Systems-Genetics](https://github.com/AttieLab-Systems-Genetics) GitHub organization and aligns cross-organizationally with [byandell-sysgen/FounderTools](https://github.com/byandell-sysgen/FounderTools).

## Data Storage Units

Attie Lab data reside in three major institutional storage areas—two partitions on [ResearchDrive (`RD`)](https://researchdrive.wisc.edu/) and one AWS [Research Object Storage (`S3`) bucket](https://it.wisc.edu/services/research-object-storage-s3/):

- [`adattie` & `mkeller3` on `RD`](storage/researchdrive.md) — `adattie` (legacy, near full, Founder studies) and `mkeller3` (DO1200, DO500, HeurekaDO, Mark Keller workflows).
- [`adattie-bucket-01` on `S3`](storage/s3.md) — Cloud web-app backends (`miniViewer_3.0`, `DO_mapping_files`, `physiological_qtl_app_s3`).
- [`data_map.md`](data_map.md) — Condensed AI-ready data map kept at the repository root and synced with `Heureka`'s [`attie-data` skill](https://github.com/AttieLab-Systems-Genetics/Heureka/tree/main/Projects/Skill4AttieData).

## Documentation Sections

- [Data Storage](storage/README.md) — [ResearchDrive (`RD`)](storage/researchdrive.md), [AWS S3 (`adattie-bucket-01`)](storage/s3.md), [Data Formats (`RDS`, `qtl2fst`, `sqlite`, `Parquet`)](storage/formats.md), and [`data_map.md`](data_map.md).
- [Repository Ecosystem](repos/README.md) — Architecture diagram, coordinated repository matrix, multi-root workspace (`AttieLabData.code-workspace`), and [Custody & AI Sync](repos/custody.md).
- [Projects & Apps](projects/README.md) — Active Attie Lab web applications, migration plans, manuscript tracker, and [GeDi Mouse Data](projects/gedi.md) workshop notes.
- [Metarepo Roadmap](roadmap/README.md) — Phased rollout from metarepo scaffolding through cross-repo `AGENTS.md` alignment and automated governance.

## Related References

- [Metarepos & Synthetic Monorepos](https://byandell.github.io/DocumentTools/github/design/metarepo/) — Lightweight metarepo pattern followed by `AttieLabData`.
- [FounderTools](https://byandell-sysgen.github.io/FounderTools/) — Companion metarepo for the Founder multi-parent study suite (`byandell-sysgen`).
- [AttieLab-Systems-Genetics](https://github.com/AttieLab-Systems-Genetics) — Organization repositories and [organization website](https://attielab-systems-genetics.github.io/).
