# Changelog

All notable changes to the BioMate-KB Bioconductor skill bundle. Versions follow
[semantic versioning](https://semver.org/) (MAJOR = coverage/structure change).

## 2.1.0 — 2026-12-16
- **DESeq2 `lfcShrink` sign-flip fix** — `deseq2` and `apeglm` skills + `examples/deseq2/workflow.R`
  now prefer `lfcShrink(type="ashr")` over `apeglm`/`normal`. DESeq2 issue #136 (fixed upstream
  2026-11-28): `apeglm`/`normal` can silently flip the log2FC **sign** for outlier-replaced genes at
  n≥7 replicates/group; `ashr` shrinks the already-cleaned Wald estimate, is immune, and works with a
  `contrast=`. `apeglm` is kept documented (use when no outlier replacement / n<7, or for s-values),
  just no longer the blanket default. Mirrors the BioMate platform fix (DESeq2 #136).
- **Bioconductor pin advanced 3.21 → 3.24** — current release (2026-11-25, R 4.6), recorded in
  `MANIFEST.json` (`bioconductor_version`); the earlier 3.21 pin was inconsistent with the bodies,
  which are vignette-grounded at **3.23** (now recorded as `grounding_version`).
- **Ranking source refreshed** — `bioc_pkg_scores.tab` replaced with the live 2026-12-16 Bioconductor
  download-score snapshot (3,213 packages, up from 3,058). Verified source, not re-derived by hand.
- **Rank changes (DB-filtered top-100-by-download selection)** — entered: `UCell`, `decoupleR`,
  `xcms`, `scrapper`, `marray`; dropped below rank 100: `ggbio`, `gdsfmt`, `topGO`, `msa`,
  `microbiome` (retained in the bundle). The 5 new entrants are tracked for addition at the next full
  regrounding (net-new bodies require the fetch + vignette-grounding pipeline, not done this refresh).
- **Resource changes** — no shipped package was removed/deprecated from Bioconductor (0 of 200 absent
  from the live scores tab). Bioconductor 3.24 added 149 new software packages (2,521 total).
- **Not refreshed this release (honest scope)** — the 200 per-package skill bodies and their `score`
  fields in `MANIFEST.json` remain from the 2026-06-15 generation (grounding 3.23); a full regen was
  not run because the hand-curated `bioconductor_tools.db` is unavailable and a bare `generate_bundle`
  run would drop the vignette-grounding/enrichment. `packages_generated_at` records this in the manifest.

## 2.0.0 — 2026-06-15
- **Coverage doubled: 100 → 200 packages** — added the **top 100 rising-star** Bioconductor
  analysis packages (newly released since ~2021, ranked by 2025 download growth).
- **Per-package `## Workflows` recipes** — packages that support several analyses now expose each
  as a `### ` recipe subsection (390 workflows across the 200 packages; 89 are multi-workflow).
- **Rising stars vignette-grounded** — all 100 rewritten grounded in their Bioconductor vignettes
  (mean function-name verify 0.91); each workflow recipe carries vignette-verified R code.
- **Pinned to Bioconductor 3.21** (previously the implicit moving `release` pointer) — recorded in
  `MANIFEST.json` (`bioconductor_version`).
- **New `PACKAGES.md`** — full 200-package table (Category · Package · Description · Workflows) with
  a domain jump-menu — plus per-domain histograms and a download-volume coverage / selection
  methodology section in the README.

## 1.0.0 — 2026-06-09
- Initial release: the **top 100** most-downloaded Bioconductor packages as Claude Code skills,
  vignette-grounded, each with when-to-use / parameters / assumptions / pitfalls / alternatives.
