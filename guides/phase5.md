---
title: "Phase 5: Governance & Tooling"
parent: "Guides"
nav_order: 5
---

# Phase 5: Automated Governance & Synthetic Monorepo Evolution *(Planned)*

This plan continues [guides/phase4.md](phase4.md) and [guides/design.md](design.md). Phase 5 focuses on lightweight automation, drift prevention, and evaluating cross-repo AI tooling once the core documentation (Phases 1–3) and active app migrations (Phase 4) stabilize.

---

## 1. Automated CI Checks for `AttieLabData`

Add lightweight GitHub Actions guardrails (`.github/workflows/docs-check.yml`) so documentation regressions are caught automatically without adding heavy maintenance overhead:

- [ ] **Jekyll Build Check**: Verify `AttieLabData` builds cleanly against Just-the-Docs on pull requests and pushes to `main` (catching invalid YAML frontmatter, `nav_order` collisions, or broken Liquid tags before GitHub Pages deploys).
- [ ] **Scheduled & PR Link Audit**: Run automated external/internal link verification (using `check-links` or `lychee` on a monthly schedule + PRs), with an explicit ignore/allowlist for auth-gated institutional endpoints (`connect.doit.wisc.edu`, Globus).
- [ ] **Custody & Hygiene Guardrail**: Add a lightweight check (CI and/or optional local pre-commit hook) flagging accidentally staged raw data files (`.rds`, `.fst`, `.sqlite`, `.parquet`, large `.csv`) or `file:///Users/...` local paths.

---

## 2. Organization Profile & Landing Site Polish

- [ ] **GitHub Organization `.github` Profile**: Consider creating `AttieLab-Systems-Genetics/.github` with `profile/README.md` pointing visitors directly to [AttieLabData](https://attielab-systems-genetics.github.io/AttieLabData/) and core repositories (mirroring `attielab-systems-genetics.github.io`).
- [ ] **Org Site Evolution (`attielab-systems-genetics.github.io`)**: Keep `README.md` simple while `AttieLabData` hosts the detailed Just-the-Docs site; only add `_config.yml` / multi-page Jekyll structure if the org adds non-data pages (e.g., people, publications, news).

---

## 3. Periodic Cross-Repo Drift & Sync Cadence

Establish a lightweight quarterly (or post-release) review across the 9 workspace repos:

- [ ] **`data_map.md` ↔ `Heureka` (`attie-data`) Sync**: Run the `diff` protocol in [roadmap/custody.md](../roadmap/custody.md) to keep `AttieLabData/data_map.md`, `Heureka/Projects/Skill4AttieData/attie-data/data_map.md`, and `~/Heureka Bench/.heureka/skills/attie-data/` aligned.
- [ ] **Sibling `AGENTS.md` Audit**: Confirm all 8 sibling `AGENTS.md` files stay concise (20–35 lines), live in their `.git` roots, and reflect any new directories, workflows, or renamed repos.
- [ ] **ResearchDrive Symlink & SMB Check**: Confirm local `../` symlinks and nested `.git` roots (`GitHub/` and `R scripts/`) remain intact, and verify no SMB CRLF/LF churn is left uncommitted.
- [ ] **S3 Custody Re-evaluation**: Review [storage/s3.md](../storage/s3.md) against `adattie-bucket-01`; spin out a dedicated S3 ops repo only if ETL/sync scripts, auto-generated object manifests, or private bucket configs outgrow a single catalog page.

---

## 4. Synthetic Monorepo & Cross-Org AI Tooling Evaluation

Preserve independent Git histories and per-study custody (do **not** merge into a physical monorepo), while evaluating lightweight meta-tooling as multi-repo AI workflows mature:

- [ ] **Declarative Repo Manifest (`repos.yaml` or workspace script)**: Evaluate a tiny read-only helper script (e.g., checking `git status -sb`, branch, and remote sync across all 9 repos in `AttieLabData.code-workspace`, including nested `GitHub/` and `R scripts/` `.git` roots).
- [ ] **Cross-Org Coordination (`AttieLab-Systems-Genetics` ↔ `byandell-sysgen/FounderTools`)**: Evaluate whether shared conventions (storage schemas, Shiny/DoIT deployment templates, `AGENTS.md` updates) benefit from a shared manifest or meta-harness pattern (see [Metarepos & Synthetic Monorepos](https://byandell.github.io/DocumentTools/github/design/metarepo/)).
- [ ] **AI-Ready Dataset Discovery (GeDi / `HeurekaDO`)**: Assess whether `HeurekaDO/00_manifest/file_registry.csv` and `data_map.md` should adopt emerging community metadata conventions from the 2026 CTC GeDi / `qtl2mr` initiative ([roadmap/gedi.md](../roadmap/gedi.md)).

---

## Exit Criteria / Readiness Signals

Phase 5 is intentionally modular—adopt items only when they save time:

- **Adopt CI checks (Section 1)** as soon as multiple contributors begin opening PRs against `AttieLabData`.
- **Adopt `.github` org profile (Section 2)** when ready to promote the public `AttieLab-Systems-Genetics` GitHub landing page alongside published manuscripts.
- **Adopt cross-repo manifest/tooling (Section 4)** only when manual per-repo status checks across `AttieLabData.code-workspace` become a bottleneck.
