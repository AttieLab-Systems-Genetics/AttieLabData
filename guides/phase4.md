---
title: "Phase 4: App Registry & Formats"
parent: "Guides"
nav_order: 4
---

# Phase 4: App Registry, Custody & Format Alignment *(Work in Progress)*

This plan continues [guides/phase3.md](phase3.md). Because several Attie Lab web applications are actively under development, migrating off Shiny, or awaiting manuscript publication, Phase 4 is structured as a **living work-in-progress** plan to be executed incrementally as each app reaches a milestone.

---

## 1. Expand & Standardize the App Registry ([roadmap/projects.md](../roadmap/projects.md))

Evolve the table in [roadmap/projects.md](../roadmap/projects.md) from a status list into a durable registry by adding columns for **Repository**, **Live URL**, **Data Backend** (`RD` / `S3` / Posit Connect), and **Manuscript / DOI** as they become available.

### Incremental App Checklist

**Ready to link / active endpoints**
- [ ] **Founder Calcium Study (`Ca²⁺`)**: Confirm link from the Attie Lab website and add repository (`byandell-sysgen/FounderCalciumStudy` / `AttieLab-Systems-Genetics/FounderCalciumStudy`) + manuscript citation.
- [ ] **V2.0 Founder Diet Study app** *(Charles & Brian)*: Track Shiny V2.0 milestones, Posit Connect endpoint, and alignment with `FounderTools` / `founder_diet_study`.
- [ ] **Charles' PLOS Genetics app**: Add repository link, live URL, lab website link, and published PLOS Genetics DOI.

**Active development / platform migrations**
- [ ] **Missense mutations in 53 mouse strains** *(Peter)*: Track migration from Shiny (see `variant_explorer_app.R` / `variant_explorer_app-2.R` in `mkeller3Projects2`) to UW DoIT hosting and its S3/Parquet data backend.
- [ ] **B6 / BTBR** *(Peter & Mark)*: Record target architecture after migrating away from Shiny and link manuscript take-home messages when ready.
- [ ] **New DO500 QTL app** *(Peter & Mark)*: Record repo, live URL, and backend (`sysgenDO500` / S3) covering *ex vivo* secretion islet RNA, islet proteomics, multi-tissue eQTL, and clinical traits.
- [ ] **Caleb's proteomics & RNA diet founders app** *(Caleb)*: Add repo, live URL, and manuscript citation once public.
- [ ] **Mouse islet `human-mouse.com` proteomics** *(Peter & Mark)*: Add live URL, backend notes, and manuscript citation when published.

**Operational (pre-publication — maintain custody boundaries)**
- [ ] **Charles' DO manuscript #2 app** *(Charles)*: Keep marked pre-publication; add public URL/DOI only after publication.
- [ ] **Mark's gene report app** *(Mark)*: Document `mkeller3` server / `HeurekaDO/99_derived/` dependency without exposing private endpoints.

**Community & Workshops**
- [ ] **[roadmap/gedi.md](../roadmap/gedi.md)**: Add 2026 CTC workshop slides/links (`qtl2mr`, GeDi Data Ecosystem) when posted.

---

## 2. Align Data Format & S3/Parquet Conventions ([storage/formats.md](../storage/formats.md))

Reconcile format guidance across the three active data-lake patterns in the ecosystem:

- **AWS S3 `.fst` app backends** ([storage/s3.md](../storage/s3.md)): `miniViewer_3.0` paired `.fst` + `*_rows.fst` matrices and `physiological_qtl_app_s3/` directories.
- **Parquet lakehouse schemas** (`../founder_diet_study/GitHub/DEVELOPER.md`): Normalized dimensional tables (`sample_metadata`, `trait_data`, `feature_info`, `trait_signals`, `trait_stats`, `wgcna_modules`; ~23.3M rows) for DuckDB/Arrow/Polars.
- **HeurekaDO Parquet mirror** (`../HeurekaDO/GitHub/HeurekaDO/99_parquet/README.md`) & **Founder S3/FST conventions** (`byandell-sysgen/FounderTools`).

### Tasks
- [ ] Add a concise **App Backend Format Decision Table** in [storage/formats.md](../storage/formats.md) mapping common lab app needs (R-only Shiny vs. cross-language web app vs. AI/DuckDB query) to `.fst`, Parquet, `qtl2fst`, and SQLite.
- [ ] Cross-link `HeurekaDO/99_parquet` alongside `founder_diet_study/DEVELOPER.md` and `FounderTools` in [storage/formats.md](../storage/formats.md).
- [ ] Keep S3 documentation in [storage/s3.md](../storage/s3.md) (per architecture review); only spin out a separate S3 repo if ETL/sync scripts, auto-generated object manifests, or private bucket operational configs accumulate.

---

## 3. Custody & Deployment Patterns for Migrating Apps ([roadmap/custody.md](../roadmap/custody.md))

- [ ] Document deployment custody tiers in [roadmap/custody.md](../roadmap/custody.md):
  - **Pre-publication / internal**: Posit Connect (authenticated) or private repo + `staticrypt` report; never commit raw data or credentials.
  - **Public / post-publication**: Public GitHub Pages / DoIT web app backed by read-only S3 (`prod/`) or public static bundles.
- [ ] Whenever a new app endpoint or S3 prefix goes live, update [storage/s3.md](../storage/s3.md) (if applicable), [roadmap/projects.md](../roadmap/projects.md), and [data_map.md](../data_map.md), then sync with `../Heureka/Projects/Skill4AttieData/attie-data/data_map.md`.

---

## 4. Per-Update Verification Checklist

Because Phase 4 updates will happen incrementally over time, run this lightweight check after each batch of edits:

1. Verify all new external URLs and internal links with `check-links` (`python3 scripts/check_links.py --file <edited-file>`).
2. Confirm no private credentials, internal-only URLs, or raw data files are committed.
3. If [data_map.md](../data_map.md) changed, sync its body to `../Heureka/Projects/Skill4AttieData/attie-data/data_map.md` using the `diff` check in [roadmap/custody.md](../roadmap/custody.md).
4. Record dated progress entries in the **Progress Log** below.

---

## Progress Log

- **2026-12-21**: Created Phase 4 work-in-progress plan (`guides/phase4.md`) and marked Phase 4 *In Progress* in [roadmap/README.md](../roadmap/README.md).
