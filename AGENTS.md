---
this_file: AGENTS.md
---

# Plugmix: guide for changes

Plugmix has 50 plugins ("bundles") for FontLab App and, separately, the older package `fontlab_plugmix`.

## Owner priority: functional progress first (2026-11-15)

Future agents must make large, swift advances in working functionality. Prioritize visible user problems and useful, coherent feature increments. This instruction sets the work order and supersedes older requirements to complete exhaustive testing or build test infrastructure before ordinary implementation.

Keep packages coherent and compatible. Check shared APIs, imports and lazy aliases, data formats, dependency direction, object ownership and lifetime, installers, launchers and examples. Update affected providers and consumers together; preserve existing supported behavior and avoid dependency cycles.

During implementation, use the smallest meaningful smoke checks and focused regression tests for the changed behavior and affected package boundaries. Detailed testing, exhaustive coverage, broad performance studies and full acceptance matrices can follow in a later testing pass. Do not let test harnesses, sandbox/supervisor design, repeated unchanged suites, evidence machinery or review paperwork become the main project. Build such infrastructure only when a concrete functional defect or necessary safety constraint requires it.

Record deferred checks and known limits plainly. Do not call untested native, installed or published behavior verified. Keep existing mandatory delivery hooks, preservation rules, licence/privacy obligations, repository exclusions and explicit native/publication holds intact. When one action is held, continue other authorized functional work instead of expanding unrelated infrastructure.

Choose the next substantial useful feature or shared fix and carry its affected providers and consumers together. Timebox supporting investigation; once focused checks establish a usable increment, continue functionality work. Queue detailed testing for a later pass with its concrete remaining checks instead of letting test infrastructure displace product delivery.

## Layout

| Path | Content |
| --- | --- |
| `Extensions/<kind>/` | 50 bundles: 39 reporters, five filters, four tools, one palette, one general command. |
| `Scripts/Plugmix/` | The Show Reporters action. |
| `src/fontlab_plugmix/` | The older compatibility package: 19 reporters, a filter, a palette, a tool and a general command. |
| `tests/`, `test.sh`, `tests/check_coverage.py` | Tests of both runtimes without FontLab, and the coverage limits. |
| `tools/` | Builds and checks the Extensions ZIP. |
| `src_docs/`, `tests_docs/`, `docs/` | Source and tests of the site, and the generated site. Do not edit `docs/` by hand. |

## Rules for plugins

- App owns scaffolding, discovery, registration, settings, the startup hook and teardown under `fontlabapp.plugins`. Plugmix owns the concrete bundles. Fix shared faults in App and carry them through Fly and the bundles. Specify a bundle name or a manifest change before you make it.
- Keep `compute()` of a reporter pure. Reporters never write font data. Filters, tools and palettes edit only through the host writers, with the documented Undo step. Contain exceptions in paint and Qt callbacks.
- In the compatibility package keep geometry and metrics capture in `snapshot.py`, painter access in `backend.py` and startup imports in `boot.py`.
- Use `EditorPainters` and `OwnedMenus` of App for ownership and teardown. Preserve the settings file, its unknown keys and the recovery after a failed teardown.
- Keep the two runtimes and their entry point groups apart. Both use `fontlab-plugmix.json`; never install both in one session.
- App's installer adds the startup hook through Instamix and must keep the existing content of `initScript.py`. The `install.vfpy` here installs the bundles and the Show Reporters action. Prove discovery, registration and an unchanged startup file with your own fixtures before you install for the owner or replace a way to turn on reporters.
- Test all five kinds, double registration, unload and reload, callback failures and teardown when you change shared behaviour.
- Use the PythonQt of FontLab. Do not import another Qt binding into FontLab.
- Keep Apache-2.0 in LICENSE and all credits in NOTICE.
- The compatibility package and the `fontlabapp.plugmix` shim stay until an audit of users, distribution, licences and recovery is complete.
- Do not change runtime dependencies, startup or recovery pins for a site build.

## Checks

Use macOS on Apple silicon, Python 3.11 (arm64), and checkouts of App (1.2.44 or later), Pens and Fly (1.3.0 or later) beside this one:

```sh
UV_PYTHON_PREFERENCE=only-system PLUGMIX_FONTLABAPP_SOURCE="$PWD/../fontlab-fontlabapp" sh test.sh
```

Check that the interpreter is arm64. `PLUGMIX_PENS_SOURCE` and `PLUGMIX_FLY_SOURCE` select other checkouts. Without arguments the script also checks coverage: 80 % combined for each module of the compatibility package, and 80 % of lines and 80 % of branches for each module in Extensions and Scripts. Arguments skip this check. Keep the real App registration, settings, menu and rollback tests.

For the site use Python 3.13 and uv 0.13.7 with `src_docs/requirements.txt` (`--require-hashes`), then `sh src_docs/build.sh` and `python -m unittest discover -s tests_docs -v`. Every push to `main` builds the site and checks that it matches its source.

## Live tests in FontLab (owner instruction, 2026-11-10)

- Test, verify and edit in the font that is open in FontLab 9, also when the owner might be working on it. If no font is open, open a VFJ from `~/Desktop` first (File > Open, or `fontlab.flPackage(path)` and `flWorkspace.instance().addPackage`). Those files are for agents. Add what the test needs and save when that helps.
- One native run at a time. The workspace has a shared lock for this.
- Do not quit or restart FontLab. Do not close fonts from Python: that has crashed the host.
- Never touch FontLab preferences, Output folders or global update queues.
- Do not open modal dialogs from remote scripts. A client timeout does not stop code in FontLab: give long work its own deadline.
- FontLab 9.2.9835 never frees the strings and `fl*` objects that its getters return to Python (fontlab/fl#8772). In a loop over a whole font read names, Unicode values and layers from `package.fgPackage` and `fgGlyph.layers`. Exception: FontGate cuts the location off a layer name (`Brace:wt=400` becomes `Brace`), so never use its layer names to find such layers: read those names from `flGlyph.layers`. Watch the memory of FontLab during live runs.
- Never call a native constructor (`fgSymbol`, `fgGlyph`, `fgLayer`, `fgShape`, `fgContour`, `fl*`) with arguments that are not proven in the C++ source. A wrong call can crash FontLab and lose unsaved work.
- Report FontLab, FontGate, pyfontgate and Proteus defects only as issues in github.com/fontlab/fl, with a small example and without private data. Do not open pull requests there and never commit to the local C++ sources.

Drawing, menus, toolbar, startup and Undo need a check in FontLab. Tests with a fake host do not prove them.

## Changes and delivery

- Read [PLAN.md](PLAN.md) and [TODO.md](TODO.md) first. Make the smallest complete change. Find all callers, tests, fixtures, exports and documentation that it affects. Use graph impact before you edit a symbol, and check stale, empty or unknown graph results against the source.
- Work in an isolated clone or worktree of a fresh `origin/main`. Never pull, switch, reset or clean the owner's checkout. Preserve the owner's branches, index, edits, tags, archives, sealed records and private data. Do not edit sibling repositories, private source collections or `fontlab-user-folder`.
- One writer per worktree. A different person or agent reviews, read-only. Delegation is allowed (`superpowers:subagent-driven-development`, `codex-delegate`, `claude-delegate`, `cursor-delegate`). Delegates never commit, push or tag.
- Do not change branches, the index, commits or tags, and do not publish, without a current request. For reads use `GIT_OPTIONAL_LOCKS=0 git --no-optional-locks`.
- Before you commit: run the checks above, get an independent review, and run graph change analysis. Stage only the reviewed files. Keep 80 % coverage for each production module that you change. Never weaken a test, a skip or a coverage limit to get a pass.
- Before you push: fetch and merge `origin/main`, keep the valid work of both sides, and run the checks again on the result. Never discard upstream commits, never force-push and never rewrite history.
- Keep the installed pre-push hook active. Never use `--no-verify` or an API ref update to get around it. It needs a clean tree and does not run `tests_docs`. After the push verify the remote SHA and the CI runs of that commit.
- Release with `./release.py`, or with `./publish.py` to wait for PyPI. Every pushed `vX.Y.Z` tag starts `release.yml` (GitHub release, then PyPI). Pack waits for that release and attaches the ZIP. Check the ZIP, wheel and sdist of the release, and PyPI. Release App first when the plugins need a newer App.
- Install only released packages into the FontLab user folder, and record the installed version first so that it can be restored. The owner manages editable installs.
- Remove a branch or file only after you prove that its work is in `main`, that it can be restored, and that no worktree uses it. Deleting an archive needs the owner's confirmation.
- CHANGELOG has verified, finished work. TODO is a flat list of open items. PLAN has the larger remaining work. After a change is in `main`, move the finished items to CHANGELOG and go on with the next TODO item. Record only what you checked: offline tests, stubs, standalone Qt and wheel builds do not prove behaviour in FontLab, an installation or a release.
- `install.vfpy` comes from Instamix and is the same file in every repository that has it. Keep it byte-identical.
- Do not run a formatter over the repository. Some files are generated or pinned by their hash.
- Put temporary files outside the repository. Never publish credentials, private configuration or machine paths. Keep all licence texts and credits.
- Issue 123 stays paused. The FontLab scripts and the zone and master work reserved by decision D31 stay reserved.
