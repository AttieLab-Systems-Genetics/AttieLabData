---
title: "Home"
nav_order: 0
permalink: /
---

# Attie Lab Data

`AttieLabData` documents systems genetics data and analysis tools for the
[Alan Attie Lab](https://attielab.biochem.wisc.edu/)
at the
[University of Wisconsin–Madison](https://www.wisc.edu/).
It is a lightweight
[metarepo](https://byandell.github.io/DocumentTools/github/design/metarepo/)
that oversees other repositories (repos) that are each embedded in
[ResearchDrive (`RD`)](https://researchdrive.wisc.edu/)
data storage areas developed by the Attie Lab.
In addition, it documents use of an
[AWS Research Object Storage (`S3`) bucket](https://it.wisc.edu/services/research-object-storage-s3/)
for rapid deployment of tools that reveal these data.
These repos are hosted on the
[AttieLab-Systems-Genetics](https://attielab-systems-genetics.github.io/) GitHub organization
with additional tools developed and maintained in the
[byandell-sysgen](https://byandell-sysgen.github.io/) GitHub organization.

## Data Storage Units

Attie Lab data reside in three major institutional storage areas—two partitions on [ResearchDrive (`RD`)](https://researchdrive.wisc.edu/) and one AWS [Research Object Storage (`S3`) bucket](https://it.wisc.edu/services/research-object-storage-s3/):

- [`adattie` & `mkeller3` on `RD`](storage/researchdrive.md) — `adattie` (legacy, near full, Founder studies) and `mkeller3` (DO1200, DO500, HeurekaDO, Mark Keller workflows).
- [`adattie-bucket-01` on `S3`](storage/s3.md) — Cloud web-app backends (`miniViewer_3.0`, `DO_mapping_files`, `physiological_qtl_app_s3`).
- [`data_map.md`](data_map.md) — Condensed AI-ready data map kept at the repository root and synced with `Heureka`'s [`attie-data` skill](https://github.com/AttieLab-Systems-Genetics/Heureka/tree/main/Projects/Skill4AttieData).

## Documentation Sections

- [Data Storage](storage/README.md) — [ResearchDrive (`RD`)](storage/researchdrive.md), [AWS S3 (`adattie-bucket-01`)](storage/s3.md), [Data Formats (`RDS`, `qtl2fst`, `sqlite`, `Parquet`)](storage/formats.md), and [`data_map.md`](data_map.md).
- [Roadmap](roadmap/README.md) — Metarepo rollout, [Architecture Diagrams](roadmap/diagram.md), [Repository Ecosystem](roadmap/repos.md), [Custody & AI Sync](roadmap/custody.md), [Projects & Apps](roadmap/projects.md), and [GeDi Mouse Data](roadmap/gedi.md).
- [Guides](guides/README.md) — [Metarepo Design](guides/design.md), [Phases 2–5](guides/phase2.md) rollout logs and plans, and [S3 Bucket Management](guides/s3bucket.md).

## Related References

- [Metarepos & Synthetic Monorepos](https://byandell.github.io/DocumentTools/github/design/metarepo/) — Lightweight metarepo pattern followed by `AttieLabData`.
- [FounderTools](https://byandell-sysgen.github.io/FounderTools/) — Companion metarepo for the Founder multi-parent study suite (`byandell-sysgen`).
- [AttieLab-Systems-Genetics](https://github.com/AttieLab-Systems-Genetics) — Organization repositories and [organization website](https://attielab-systems-genetics.github.io/).
