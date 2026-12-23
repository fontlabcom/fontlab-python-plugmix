---
this_file: WORK.md
---

## 2026-12-23 — Issue 260, per-glyph location

Fix round 1 raised both App requirements and all 50 bundle minimums to
1.2.44. The manifests reject 1.2.43 and accept 1.2.44. The ordinary
`./test.sh` dependency resolution rejected the unreleased App checkout.

For paired source testing only, `SETUPTOOLS_SCM_PRETEND_VERSION=1.2.44+local`
labelled SCM builds in an isolated uv cache. With Python 3.11 and
`HATCH_BUILD_NO_HOOKS=1`, `./test.sh` passed 461 tests and the coverage gate
(98% overall). The existing App tag-history test skipped because the
checkout lacks v1.2.9. Released App 1.2.44 and live FontLab remain untested.

## Current state

All 50 bundles have descriptions. Startup tests now run App’s marked hook and check preservation of existing startup code. ./test.sh passed before and after with 458 passes, one missing historical App tag check skipped and 98% coverage. The separate Scripts branch run passed. Native checks remain open.

The fly-january branch includes the owner’s Instamix 1.0.18 installer and the
0.2.1 site theme at merge `436f29e`. On that source, the strict docs build
passed and both package runs passed all 459 tests. Of the 24 documentation
tests run, 23 passed. The frontend test expects theme 0.1.1. The 15 Git fixture
tests were unrun.

The housekeeping check verified the v1.1.19 and v1.1.23 GitHub release archives
against their tags and the v1.1.23 PyPI wheel and sdist hashes. The existing
`release.yml` publishes through OIDC. Shell syntax, workflow lint and all 21 App-free pack and coverage tests passed.
See TODO.md for the remaining installed-provider, native, CI and docs checks.
