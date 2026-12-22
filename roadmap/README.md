---
title: "Roadmap"
nav_order: 2
has_children: true
---

# Metarepo Roadmap

This is a roadmap to
[AttieLabData](https://attielab-systems-genetics.github.io/AttieLabData/),
a
[lightweight metarepo](https://byandell.github.io/DocumentTools/github/design/metarepo/)
that organizes the varied repositories and resources of the
[Alan Attie Lab](https://attielab.biochem.wisc.edu/).

## Section Guides

- [Architecture Diagrams](diagram.md) — Overview of external tool connections (`Heureka`, `FounderTools`, `qtl2tools`), data storage, and analysis/app workflows.
- [Repository Ecosystem](repos.md) — Coordinated repository matrix and multi-root IDE workspace.
- [Custody & AI Sync](custody.md) — Public/private storage boundaries, `data_map.md` synchronization with `Heureka`, and `AGENTS.md` conventions.
- [Projects & Apps](projects.md) — Active Attie Lab web applications, migration plans, and manuscript tracker.
- [GeDi Mouse Data](gedi.md) — 2026 CTC workshop notes on sharing GeDi mouse data and `qtl2mr`.

## Phase 1: Metarepo Foundation *(Complete)*

- [x] Scaffold concise CRAFT `AGENTS.md` (`agents-craft` skill).
- [x] Document architecture and design decisions in [guides/design.md](../guides/design.md).
- [x] Add `_config.yml` (Just-the-Docs, Mermaid `10.9.1`, `jekyll-relative-links`, `jekyll-redirect-from`) and `AttieLabData.code-workspace` for local sibling clones in `../`.

## Phase 2: Documentation Refactor & GitHub Pages *(Complete)*

- [x] Reorganize storage, repo, project, and roadmap guides into `storage/`, `repos/`, `projects/`, and `roadmap/` with valid Just-the-Docs frontmatter.
- [x] Keep [`data_map.md`](../data_map.md) at the repository root for raw-URL stability with `Heureka`'s `attie-data` skill while surfacing it under [Data Storage](../storage/README.md).
- [x] Extract the data format comparison (`RDS`, `qtl2fst`, `sqlite`, `Parquet`) into [storage/formats.md](../storage/formats.md).
- [x] Enable GitHub Pages for `AttieLab-Systems-Genetics/AttieLabData` (`main` branch, root `/`) and link it from [attielab-systems-genetics.github.io](https://github.com/AttieLab-Systems-Genetics/attielab-systems-genetics.github.io).

## Phase 3: Cross-Repo `AGENTS.md` & `attie-data` Sync *(Complete)*

- [x] Audit/scaffold concise CRAFT `AGENTS.md` files in core local sibling repos (`sysgenDO1200`, `sysgenDO500`, `HeurekaDO`, `Heureka`, `mkeller3Projects2`, `sysgenAnalysis`, `founder_diet_study`, `attielab-systems-genetics.github.io`) with reciprocal links to `AttieLabData`.
- [x] Formalize the refresh workflow between [`data_map.md`](../data_map.md) and `Heureka`'s `attie-data` skill.

## Phase 4: App Registry, Custody & Format Alignment *(In Progress)*

- [ ] Flesh out [Projects & Apps](projects.md) with repository links, live deployment URLs, and manuscript citations as apps go live.
- [ ] Align S3/FST and Parquet conventions across [Data Formats](../storage/formats.md), `founder_diet_study/DEVELOPER.md`, and [FounderTools](https://byandell-sysgen.github.io/FounderTools/).

## Phase 5: Automated Governance & Synthetic Monorepo Evolution

- [ ] Add automated link and Jekyll build verification (via `check-links` and optional GitHub Actions).
- [ ] Evaluate manifest-based or meta-harness cross-repo tooling as multi-repo AI workflows mature.
