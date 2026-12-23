---
this_file: WORK.md
---

## 2026-12-23 — Plugmix 1.1.25 documentation

Reviewed installation, compatibility, developer checks and release notes against
the branch source. Kept installer review, native testing and publication open.

The branch records 461 tests passed, one App tag-history test skipped and the
coverage gate passed at 98% overall. The ordinary runner rejected the unreleased
App checkout. The passing paired-source run used Python 3.11, an isolated uv
cache, `SETUPTOOLS_SCM_PRETEND_VERSION=1.2.44+local` and
`HATCH_BUILD_NO_HOOKS=1`. The earlier bundle cleanup records 458 tests passed,
the same skip and a separate passing Scripts branch-coverage run.

This documentation pass checked source, local Git history, the Instamix minimum
and the trusted publishing workflow. Next are released App testing, root lock
resolution, the full locked docs suite and output parity, the published site
check, release artifact checks and live FontLab verification on macOS and Windows.
