---
this_file: TODO.md
---

- [ ] Reproduce reporter, filter and palette defects in App callbacks. Test each fix through Fly and the affected bundles.
- [ ] Check installed App, Fly and provider versions, import paths, RECORD files and installer results.
- [ ] On macOS and Windows, install App first. Check migration to all 50 lowercase bundles, owner file protection, restart persistence with the owner and uninstall.
- [ ] Run all 17 native checks with the installed packages. Test both themes, whole-font history, saved files after reopening and typing latency. Test the compatibility package separately.
- [ ] Check startup hook installation and removal, discovery, Reporters palette and View menu sync, toolbar and Tools menu entries, and panel opening and closing.
- [ ] Check Show Reporters, drawing in every reporter mode, callback failures and teardown in FontLab.
- [ ] Have the owner run Step and Repeat in a Glyph window and check active glyph selection, copies and Undo.
- [ ] Test Round Outline to Grid, Move Outlines, Scale Outlines and Slant Outlines dialogs. Check current-master scope, unsafe outlines, a single history row, Undo/Redo and saved outlines after reopening.
- [ ] Test Measurement Ruler drags, Shift, Escape, secondary release, glyph switches and teardown.
- [ ] Check Node Probe labels on local and component nodes and its 12-pixel radius at several zoom levels.
- [ ] Test Contour Picker selection and Shift toggling on open, cubic and quadratic contours. Check that components stay unchanged.
- [ ] Run the nine Issue 211 native probes and verify the four fixes together.
- [ ] Before retiring the compatibility package or shim, check external users or allow a deprecation period. Verify replacements, recovery, attribution and attached owner work.
- [ ] Run the full suite and coverage checks in CI once App and Pens sources are available there.
- [ ] Run the locked docs suite on main and compare generated pages with the build output.
