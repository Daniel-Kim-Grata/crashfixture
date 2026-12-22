# Changelog

## Unreleased

- Run a trusted synthetic adapter with `crashfixture run --command PROGRAM [ARG ...]`
  using the same verdicts, JSON and JUnit reports as bundled workers.
- Report an inconclusive launch when worker pipe setup fails and close any
  descriptors opened before the failure.
- Reject shared JSON and JUnit destinations instead of silently replacing JSON
  with XML. Check before launching the worker and again before writing JUnit.
- Clean-wheel quickstart without a checkout and a queued report-job crash/retry
  example with stable-job-key recovery, expected duplicate failure, and a no-fault
  control. Existing release assets and runtime remain unchanged.
- Post-release portability evidence for the existing `0.1.0a1` source and wheel:
  Linux/aarch64/Python 3.11.15 core checks and onboarding; macOS/Python 3.14.7 core
  checks and onboarding; macOS/Python 3.13.14 onboarding. Both new core builds
  match the published wheel and sdist hashes with the fixed release epoch.
- Python 3.14 added to the CI matrix. On 2026-10-12,
  [hosted run 38319407667](https://github.com/Daniel-Kim-Grata/crashfixture/actions/runs/38319407667)
  passed all six Ubuntu/macOS jobs at `3454cd5` for Python 3.10, 3.13, and 3.14,
  including core verification and built-wheel onboarding. Optional LangGraph
  examples were not included; no new package release is claimed.

## 0.1.0a1 — 2026-10-11

- Clean consumer walkthrough for the real synchronous LangGraph graph, installed
  alpha wheel, physical provider rows, fresh checkpoint resume, and negative controls.
- Original synthetic charge/retry example with seven calibrated trials and five
  physical-charge evidence regressions; no live payment or upstream reproduction.
- Explicit alpha package version, alpha tag validation, and repository links.

At initial publication, this GitHub prerelease was validated locally on
macOS/Python 3.10.7; hosted CI, Linux and other Python versions had not run.
Later portability and hosted evidence is recorded above and in
[the portability receipt](docs/portability.md). No PyPI publication is claimed.

## Initial source alpha

- Optional actual StateGraph execution with sync checkpoints, ten crash controls,
  three two-process resume cases, parent-owned barriers, physical lock witness,
  and strict checkpoint/writer/visible-hold evidence regressions.
- Deterministic synthetic support-triage example with a real SQLite saver, separate
  mock provider ledger, stable-key and reconciliation-hold modes, sequential
  duplicate resumes, visible stalled-run evidence, and bounded negative controls.
- Offline four-case saver adoption demo with combined calibration receipts,
  injection/preflight controls.
- Optional pinned synchronous LangGraph SQLite saver example with fresh-process
  checkpoint recovery and wrong-thread/missing-evidence controls; the saver-only
  example makes no graph-runtime or upstream bug reproduction claim.
- Rename the unpublished draft from `restartcheck` to `crashfixture`, including
  its package, console command, pytest plugin, and worker protocol namespace.
- Three semantic subprocess crash boundaries with a parent-owned SIGKILL witness.
- SQLite synthetic destination effects and separate durable task checkpoints.
- Fresh-process, duplicate-effect, retry-budget, and terminal-state assertions.
- Correct and broken workers, no-op controls, pytest fixture, and JSON/JUnit.
- Original callback adapter example, CI definition, and release build workflow.
- Reproducible release sdist metadata with the standard setuptools backend and a
  small post-build normalization step using `SOURCE_DATE_EPOCH`.
- Installed-wheel console/pytest onboarding check in an isolated directory,
  included in the CI definition; launch walkthrough and public name audit.

The initial source export preceded the first package prerelease. No external
integration or adoption is claimed.
