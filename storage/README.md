---
title: "Data Storage"
nav_order: 1
has_children: true
---

# Data Storage

Attie Lab systems genetics data reside in three major institutional storage areas—two partitions on [UW ResearchDrive (`RD`)](https://researchdrive.wisc.edu/) and one AWS [Research Object Storage (`S3`) bucket](https://it.wisc.edu/services/research-object-storage-s3/). Raw and processed datasets remain private on these storage systems; only documentation, schemas, and metadata live in GitHub.

| Storage Unit | Location / Mount | Role | Guide |
| --- | --- | --- | --- |
| ResearchDrive `adattie` | `$RD/adattie/` (`W:` or `/Volumes/adattie`) | Legacy storage (near full): microarrays, lab records, Founder studies | [ResearchDrive (RD)](researchdrive.md) |
| ResearchDrive `mkeller3` | `$RD/mkeller3/` (`/Volumes/mkeller3`) | Current active projects: DO1200, DO500, HeurekaDO, Mark Keller workflows | [ResearchDrive (RD)](researchdrive.md) |
| AWS S3 `adattie-bucket-01` | `/adattie-bucket-01/2026/` (`wisc-s3-campus-dev`) | Cloud web-app backends: `miniViewer_3.0`, `DO_mapping_files`, `physiological_qtl_app_s3` | [AWS S3 (adattie-bucket-01)](s3.md) |

## Storage Guides

- [ResearchDrive (RD)](researchdrive.md) — Folder inventories and repository links for `adattie` and `mkeller3`.
- [AWS S3 (`adattie-bucket-01`)](s3.md) — Bucket structure, naming schemas, and Globus access for `prod/`, `dev/`, and `physiological_qtl_app_s3/`.
- [Data Formats (FST vs. Parquet)](formats.md) — Overview of `XLSX`/`CSV`, `RDS`, `qtl2fst`, `sqlite`, and Apache Parquet trade-offs.
- [Attie Lab Data Map](../data_map.md) — Condensed AI-ready data reference (kept at the repository root and synced with `Heureka`'s `attie-data` skill).
