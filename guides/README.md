---
title: "Guides"
nav_order: 3
has_children: true
---

# Metarepo Guides & Architecture Notes

This section collects the design rationale, phased rollout logs, and architectural guidance for the `AttieLabData` lightweight metarepo.
It serves as a guide for onboarding new members to the metarepo and the AI tools used to develop and manage the Attie Lab's data infrastructure.

## Section Guides

- [Metarepo Design](design.md) — Core architecture, design decisions, and repository topology for `AttieLabData`.
- [Phase 2: Documentation Refactor](phase2.md) — Just-the-Docs scaffolding, folder refactor, and GitHub Pages activation.
- [Phase 3: Multi-Root Workspace & `AGENTS.md`](phase3.md) — Multi-root workspace setup (including ResearchDrive symlinks), sibling `AGENTS.md` scaffolding, and `Heureka` `attie-data` sync.
- [Phase 4: App Registry & Formats](phase4.md) — Living work-in-progress plan for tracking active lab apps, custody tiers, and S3/Parquet format alignment.
- [Phase 5: Governance & Tooling](phase5.md) — Planned CI guardrails, periodic drift checks, and synthetic monorepo tooling evaluation.
- [S3 Bucket Management](s3bucket.md) — Architectural rationale for keeping AWS S3 (`adattie-bucket-01`) documentation in `AttieLabData/storage/s3.md`.
