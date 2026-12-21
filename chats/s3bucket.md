# S3 Bucket Management

**Prompt:**
Currently, the S3 bucket documentation is in `AttieLabData/storage/s3.md` rather than in a separate repo. Advise on best practice for this S3--should we have a separate repo for this analogous for the repos for the ResearchDrive portions of data?

**Recommendation: Keep S3 documentation in [storage/s3.md](file:///Users/brianyandell/Documents/GitHub/attie/AttieLabData/storage/s3.md) for now**—do not create a separate repo just to mirror the ResearchDrive pattern.

### Why S3 differs from the ResearchDrive repos

1. **Filesystem vs. Object Storage**: The ResearchDrive repos (`sysgenDO1200`, `sysgenDO500`, `HeurekaDO`, `founder_diet_study`, `mkeller3Projects2`) live directly on POSIX-mounted volumes (`/Volumes/mkeller3/...`, `/Volumes/adattie/...`), so `.git` sits alongside the data, tracking local scripts, nested subfolder READMEs, and `file_registry.csv` manifests. AWS S3 (`adattie-bucket-01`) is object storage—you cannot `git init` inside the bucket or symlink it into the workspace the same way.
2. **Role in the Ecosystem**: ResearchDrive folders are active, multi-collaborator study workspaces with independent lifecycles. S3 holds **derived, app-serving artifacts** (`miniViewer_3.0`, `DO_mapping_files`, `physiological_qtl_app_s3`). Documenting bucket layout and file-naming schemas fits directly inside `AttieLabData`'s stated scope as the lab-wide storage catalog (alongside [storage/researchdrive.md](file:///Users/brianyandell/Documents/GitHub/attie/AttieLabData/storage/researchdrive.md) and [data_map.md](file:///Users/brianyandell/Documents/GitHub/attie/AttieLabData/data_map.md)).
3. **Avoids Micro-Repo Sprawl**: A separate repo containing only one ~115-line Markdown file adds maintenance overhead and extra `data_map.md` sync hops without adding clear custody or tooling value.

### Where related S3 assets should live

- **Bucket layout, prefixes, & naming schemas** → stay in [storage/s3.md](file:///Users/brianyandell/Documents/GitHub/attie/AttieLabData/storage/s3.md) (and if it grows, expand into `storage/s3/` with per-prefix pages).
- **App-specific S3 loaders / schemas** → live in the consuming app or analysis repo (e.g., `sysgenAnalysis`, `FounderTools`, or the respective Shiny/viewer repo), linked from [storage/s3.md](file:///Users/brianyandell/Documents/GitHub/attie/AttieLabData/storage/s3.md).

### When to split out a dedicated S3 repo (e.g., `sysgenS3` / `attie-s3-ops`)

Create a separate repository only if S3 develops its own operational lifecycle that would clutter `AttieLabData`:

- **Infrastructure / ETL automation**: `aws s3 sync` or Globus transfer scripts, `.fst`/Parquet build pipelines, or bucket policy/lifecycle configs.
- **Automated, high-churn manifests**: Scheduled object inventories or checksum tables across the 274 `.fst` files / 53k SNP CSVs that would generate frequent automated commits.
- **Private operational custody**: Internal runbooks, staging configs, or restricted endpoint details that need a private repo while `AttieLabData` remains public.
