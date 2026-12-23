---
this_file: PLAN.md
---

## Functional work order

Prioritize visible reporter, filter and palette defects. Keep fixes in the shared
App core and carry them through the affected Fly and Extensions consumers.
App owns discovery, registration, native callbacks and teardown. Plugmix owns
the concrete bundles. Keep the compatibility package and its preferences usable.
Check the affected callbacks and package boundaries before the full native pass.

## Installer and provider qualification

For Issues 254, 255, 256 and 271, confirm the independent installer review and
normal hook results for the shipped revisions. Qualify App 1.2.44 or later and
Fly 1.3.0 or later. Check provider versions, installed origins, RECORD files
and installer results. Refresh the root lock and verify dependency resolution.
Confirm with the App owner whether the exact 1.2.31 release still needs PyPI
publication. Preserve modified or unowned bundles during legacy migration.

With D43 admission, use the serialized native lane to exercise the generated
installer on macOS and Windows. Run App's installer first, then Plugmix's.
Confirm that Plugmix Demo lists 39 reporters, five filters, four tools, one
palette and one General plugin. Exercise one filter, its history row and
Undo/Redo. The owner checks persistence across a restart and link removal
on uninstall. Keep native tests for the separate compatibility runtime on
their own run.

## Native plugin behavior

Qualify the 17 native rows on the released, installed provider tuple. Exercise
each GUI entry and its controls in both themes, whole-font history, saved
reopen and typing latency. Include these outstanding checks:

- **Startup and menus.** Verify Extensions discovery, marked hook installation
  and removal, Reporters palette and View > Reporters synchronization, toolbar
  and Tools > Tool registration, and Window > Panels show/close lifetime.
  Verify native reporter drawing modes, callback failure containment and
  teardown. Qualify App-based script activation and rendering separately on
  the recovered tuple.
- **Layers shown in text.** Check named master overrides, changes in
  interpolation location, metrics and refusal of edits on read-only glyphs.
- **Step and Repeat.** The owner runs it from a real Glyph window and checks
  selection, repeat and undo history using the actual active-glyph lookup.
- **Coordinate filters.** Exercise all four dialogs with the coordinated App
  writer. Check current-master scope, unsafe-shape refusal, one Undo/Redo step
  and saved/reopened outlines. Preserve native curve kinds and components.
- **Interactive tools.** Check Measurement Ruler drag, Shift, Escape, secondary
  release, glyph switching and teardown. Check Node Probe's local/component
  labels and 12-pixel hit radius at several zooms. Check Contour Picker's Shift
  toggle and whole-contour selection on open, cubic and quadratic contours.
- **Issue 211.** Run the nine native probes and qualify the four minor fixes on
  the integrated tuple. Issue 123 remains paused.

## Compatibility and cleanup

Before removing the compatibility package or the deprecated `fontlabapp.plugmix`
shim, search for consumers outside the audited workspace or complete a deprecation
period. Qualify the replacement, preserve recoverable source and attribution, and
check for unique or attached owner work before removing obsolete items.

## CI and documentation

Full-suite CI needs owner-approved read access to its App and Pens sources.
Run the repository recipe there with the required Fly source and verify the
bundle, startup and compatibility coverage gates. Keep the installed pre-push
hook and the existing per-module coverage floors.

Qualify the 1.1.25 main and tag CI runs and verify the downloadable Extensions
ZIP, wheel and sdist and PyPI publication. Run the complete locked documentation
suite on merged main and verify generated-output parity in the Documentation
workflow. Private Pages publication stays owner-held.
