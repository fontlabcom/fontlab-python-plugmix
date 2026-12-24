---
this_file: PLAN.md
---

App owns discovery, registration, callbacks and teardown. Plugmix owns the 50 bundles. Faults that users see in reporters, filters and palettes come first. Single checks are in [TODO.md](TODO.md).

## 1. Release and clean installation

Publish with `./publish.sh` and install the released App and Plugmix in a clean FontLab on macOS and Windows. A complete installation shows 39 reporters, five filters, four tools, one palette and one general command in Plugmix Demo. Preserve changed or unknown bundles when old names are replaced.

## 2. Plugins in FontLab

Check startup, menus, toolbar, palettes, drawing and teardown first, because every bundle needs them. Then check the filters and Step and Repeat on a copy of a font, with Undo, Redo and reopening, and the interactive tools. Issue 211 has nine more native checks. Issue 123 stays paused.

## 3. The compatibility package

Decide whether the older `fontlab_plugmix` package and the `fontlabapp.plugmix` shim can go. This needs a search for outside users or a transition period, a tested replacement, and preserved source and credits.

## 4. CI

Run the complete suite with its coverage limits in CI against the public App, Pens and Fly sources. Now it runs only in the local pre-push gate.
