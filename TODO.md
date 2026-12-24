---
this_file: TODO.md
---

- [ ] Publish the next version with `./publish.sh`. Check the ZIP, wheel and sdist of the GitHub release, and PyPI. Tag 1.1.26 has no release.
- [ ] Install App, then Plugmix, in a clean FontLab on macOS and Windows. Check versions, import paths and RECORD files, the change from old bundle names to the 50 lowercase ones, your own files, a restart and the uninstall.
- [ ] Check the startup hook: installation, removal and unchanged other content of `initScript.py`.
- [ ] Check discovery and registration in FontLab: Reporters palette and View > Reporters in step, toolbar, Tools > Tool, and opening and closing palettes from Window > Panels.
- [ ] Check Show Reporters and every reporter in FontLab, in all drawing modes and both themes. Include callback errors, teardown and the delay while typing.
- [ ] Repair the reporter, filter and palette faults that these checks find in App, and test each repair through Fly and the affected bundles.
- [ ] Glyphs in text: check named master layers, interpolation locations, metrics and the refusal to edit read-only glyphs.
- [ ] Step and Repeat in a Glyph window: check the active glyph, the copies and Undo.
- [ ] Round Outline to Grid, Move Outlines, Scale Outlines, Slant Outlines and Delete Small Paths: check the dialogs, the scope of the current master, unsafe outlines, one Undo step, Redo and the reopened font.
- [ ] Measurement Ruler: check dragging, Shift, Escape, the other mouse button, a change of glyph and teardown.
- [ ] Node Probe: check labels of own and component nodes and the 12 pixel radius at several zoom levels.
- [ ] Contour Picker: check selection and Shift on open, cubic and quadratic contours. Components must stay unchanged.
- [ ] Run the nine native checks of issue 211 and check its four small repairs together.
- [ ] Test the compatibility package in FontLab in a session of its own, including shortcuts and cursor mapping.
- [ ] Before the compatibility package or the `fontlabapp.plugmix` shim goes away: look for outside users or allow a transition period, and check replacements, recovery, credits and unfinished work of the owner.
- [ ] Run the full suite and the coverage check in CI with the public App, Pens and Fly sources.
