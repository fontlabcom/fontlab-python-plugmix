---
this_file: WORK.md
---

## 2026-12-23 — Issue 260, per-glyph location

With the paired App sources, `./test.sh` passed 460 tests and the coverage
gate (98% overall). The existing App tag-history test skipped because the
checkout lacks v1.2.9. Python 3.11 used a temporary uv cache and
`HATCH_BUILD_NO_HOOKS=1` to avoid writing to read-only sibling sources.

The compatibility package now imports App's occurrence helpers. Before
distribution, set its App minimum to the first release containing those
helpers. No release version was assigned here. Live FontLab remains untested.

## Current state

The fly-january branch includes the owner’s Instamix 1.0.18 installer and the
0.2.1 site theme at merge `436f29e`. On that source, the strict docs build
passed and both package runs passed all 459 tests. Of the 24 documentation
tests run, 23 passed. The frontend test expects theme 0.1.1. The 15 Git fixture
tests were unrun.

The housekeeping check verified the v1.1.19 and v1.1.23 GitHub release archives
against their tags and the v1.1.23 PyPI wheel and sdist hashes. The existing
`release.yml` publishes through OIDC. Shell syntax, workflow lint and all 21 App-free pack and coverage tests passed.
See TODO.md for the remaining installed-provider, native, CI and docs checks.
