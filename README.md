---
this_file: README.md
---

# fontlab-python-plugmix

Plugmix adds 50 plugins to FontLab 9.1 or later. Inspect glyphs with 39 reporters,
edit outlines with five filters, and measure or select shapes with four tools.
You also get the Step and Repeat palette and the Zoom to Selection command.

Run `python3 tools/build_pack.py` to build
`dist/fontlab-python-plugmix-extensions.zip`. Pass an output directory as the
first argument to change `dist`. The ZIP includes `Extensions`, `Scripts/Plugmix`,
this README, `LICENSE` and `NOTICE`. The wheel ships the compatibility runtime.

## Extensions and action scripts

Run App's `install.vfpy` in FontLab first. It records the App version and uses
Instamix to add the startup hook that discovers bundles. Run it again after
updating App. All 50 bundles require `fontlab-fontlabapp>=1.2.44`.

From a source checkout, open Plugmix's `install.vfpy` in FontLab. It bootstraps
[Instamix](https://github.com/fontlabcom/fontlab-python-instamix) 1.0.21 or later
if needed,
requests `fontlab-fontlabapp>=1.2.44` and `fontlab-fly>=1.3.0`, links the bundles
into `Extensions/<kind>/` and installs `Scripts/Plugmix` under the ID
`com.fontlab.python-plugmix`.

For the ZIP, install Fly 1.3.0 or later and its providers in FontLab's Python
3.11 environment. Copy `Extensions` and `Scripts` into FontLab's user-data folder,
preserving their layout. See [Extensions/README.md](Extensions/README.md)
for the bundle layout and manifest.

After installation, restart FontLab to discover the bundles. Enable reporters
from the Reporters palette or View > Reporters. The optional
`Scripts/Plugmix/Show Reporters.py` action opens the palette. Reporters inspect
the layer shown for each glyph in text without editing it. Enabled choices
persist by stable ID.
Duplicate Anchor Rings accepts `set_handle_size(5)`, `set_handle_size(8)` or
`set_handle_size(12)`. The default is 8.

App and the retained compatibility runtime both use `fontlab-plugmix.json`.
Choose one runtime per FontLab session; do not combine their startup installers.
Cross-runtime preference migration remains unqualified. Plugmix's installer
leaves startup to App and does not install the compatibility package.

## Retained compatibility package

`src/fontlab_plugmix/` remains a separate installable package with 19 reporters,
an undoable Filter, a dockable Palette, a native Tool and a General menu command.
Its code, tests, dependencies and legal attribution are retained.

For this runtime, install the package and `fontlab-fontlabapp>=1.2.44` in FontLab's
Python 3.11 environment and explicitly call `fontlab_plugmix.install()` once per
session. Use native MeVisLab PythonQt inside FontLab, without another Qt binding.
Native per-canvas painters are preferred, with App's `EditorPainters` fallback
on older builds.

The compatibility View menu has 19 `Plugmix: Show …` actions and
`Plugmix: Zoom to Selection`. Glyph has `Plugmix: Delete Small Paths…`. Window
has `Plugmix: Step and Repeat Panel` and `Plugmix: Tool Smart Select`. On macOS,
choices default to `fontlab-plugmix.json` in FontLab’s Data directory.
`fontlab_plugmix.install(config_dir=...)` selects an owned directory for tests.
`fontlab_plugmix.boot.uninstall()` removes owned actions, overlays and panels
while retaining saved choices. Unknown preference keys survive. The compatibility runtime maps
old `nodes_outside_paths` choices to `offcurve_outside_bounds`; this is not a
cross-runtime migration guarantee.

Filter, Tool and General choices default on until explicitly changed. Palettes
start hidden. Saved preferences retain `enabled`, `enabled_filters`,
`enabled_palettes`, `enabled_tools`, `enabled_general` and last-used `params`.

### Compatibility reporters

| Reporter                         | Overlay                                                                                                                                                    |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Duplicate Anchor Rings           | Red/yellow rings for every unordered anchor pair less than one font unit apart; three coincident anchors produce three ring pairs.                         |
| Node Indexes                     | Full contour index beside every on- and off-curve node.                                                                                                    |
| Selected Node Coordinates        | Coordinates beside selected nodes.                                                                                                                         |
| Two Point Distance               | A segment, length and angle for exactly two selected nodes.                                                                                                |
| Off-curve Handles Outside Bounds | Off-curve handles beyond the on-curve bounding rectangle. This uses bounds, unlike mekkablue's ShowNodesOutsidePaths path-containment test.                |
| Center Lines                     | Advance/2, x-height/2 and cap-height/2 lines.                                                                                                              |
| Vertical Metrics                 | Labelled ascender, descender, x-height, cap-height and baseline lines.                                                                                     |
| Angled Handles                   | Rings on off-curve handles outside horizontal, vertical and italic axes.                                                                                   |
| Crosshair                        | Thin, far-reaching guides through selected nodes; no mouse tracking.                                                                                       |
| Tops and Bottoms                 | Rings and y labels at tied highest and lowest on-curve positions.                                                                                          |
| Segment Length                   | Straight and flattened curve lengths where both on-curve ends are selected, or all when nothing is selected; runs of more than two off-curves are skipped. |
| Glyph Focus                      | Translucent shade outside the advance box between descender and ascender.                                                                                  |
| Emphasise Selected Handles       | Accent lines and rings for handles next to selected nodes; native handles remain visible.                                                                  |
| Anchor Cloud                     | Names and positions of the current glyph's anchors.                                                                                                        |
| RSB Line                         | Advance boundary plus RSB and LSB labels from the native ink box.                                                                                          |
| Unitizer                         | Vertical grid behind the glyph at UPM / 18 increments; units per em is a class attribute.                                                                  |
| Nodes Close to Zones             | Rings on on-curves near selected-master zone edges or metric heights.                                                                                      |
| Imprecise Italic Angle           | Straight segments within 2° of the master slant but not exactly on it.                                                                                     |
| Smooth Node Angles               | Handle-angle mismatch and handle-length ratio at smooth nodes.                                                                                             |

Anchor Cloud shows local anchors only. A font-wide cloud still needs reliable
revision-based invalidation. Stroke, text and ring sizes stay constant while
zooming. Center Lines, Vertical Metrics, Crosshair, Tops and Bottoms, RSB Line and
Unitizer request background painting; older builds substitute foreground painting
and log that choice once. Each reporter captures the glyph separately on repaint;
zones and native ink bounds are read only when requested. For a displayed master
override, the ascender, descender, x-height and cap height come from that
master. Zone edges are available only for the current master.

Native drawing maps glyph points through the glyph text-block transform, the
block placement and `canvas.mapToViewportF`. Text-block placement matters away
from the canvas origin. Native compatibility observations are historical;
shortcut and keyboard cursor mapping changes still need an in-app recheck.

### Other compatibility plugins

- Delete Small Paths deletes closed contours below the threshold (default 400
  font units squared) using flattened path area or flattened bounds area. Open
  contours and exact-threshold values stay. It edits selected current-master
  glyphs through one geometry Undo step, skips automatic layers and unsafe
  shared/transformed outlines per glyph, and retains safe glyphs in the selection.
- Step and Repeat duplicates selected contours with count additional copies and
  repeated X/Y offsets through one geometry Undo step. It retains unselected
  contours, leaves copies unselected and refuses shared/transformed outlines,
  layers other than the current master, stale contour counts and zero-offset repeats.
  Count zero or no selection is a no-op. Dock ownership survives temporary
  hiding; the Window toggle provides explicit close if close detection is absent.
- Smart Select selects whole contours touched by a dragged rectangle; Shift
  toggles them. It changes selection only and omits the source plugin's
  double-click containment and native move handling.
- Zoom to Selection fits the selected nodes with a margin. It omits delayed
  viewport adjustment and a shortcut. General font events use stable `fgId`
  identities and share the palette host's refresh timer.

### Write an App reporter through Fly

`compute()` receives immutable Python data and returns marks in font units.
Native reads and writes belong in the host layer. Pure imports do not need FontLab:

```python
from fly.ap.plugins import Mark, Reporter


class Origin(Reporter):
    name = "origin"
    title = "Origin"

    def compute(self, snapshot):
        return [Mark("ring", ((0, 0),), diameter_px=12)]
```

Publish these App classes through the `fontlabapp.plugmix` entry-point group,
or place them in Extensions bundles. Fly returns App's exact `Mark` and
`Reporter` classes. The retained compatibility runtime has a distinct
`fontlab_plugmix.Reporter` base. Register third-party compatibility classes through
`fontlab_plugmix.plugins`. Names must be unique and titles human-readable.
Marks support ring, line, polyline, polygon and text. Polygon fill is RGBA.
Coordinates use font units. Stroke, text and diameter sizes use view pixels. `layer = "background"` requests painting beneath native glyphs on
supported builds. Callbacks contain failures; reporter compute/paint must not
write font data.

## Development checks

Use macOS arm64 Python 3.11 and owned App (>=1.2.44), Pens and Fly (>=1.3.0)
sources. Run the full suite without selectors.

```sh
UV_PYTHON_PREFERENCE=only-system PLUGMIX_FONTLABAPP_SOURCE="$PWD/../fontlab-fontlabapp" sh test.sh
```

The runner-layout test uses the default sibling directories
`fontlab-fontlabapp`, `fontlab-python-pens` and `fontlab-fly`. The wrapper
installs Pens in editable mode and uses Fly’s `src` on `PYTHONPATH`.
`PLUGMIX_FONTLABAPP_SOURCE`, `PLUGMIX_PENS_SOURCE` and `PLUGMIX_FLY_SOURCE`
select the sources for the wrapper. The no-selector run
executes the complete suite, retaining the compatibility package coverage gate
and requiring at least 80% line coverage and 80% branch coverage separately for
every Extensions and Scripts module. Arguments skip the checker; after a selected
run, use the full suite before invoking `python3 tests/check_coverage.py coverage.json`.
The pre-push gate runs the repository's tests and a lint check.

Tests use real App bundle discovery, boot, registry and menus with fake host owners
and temporary preferences. Reporter behavior tests retain the original assertions
from App, with imports redirected to the bundle modules. Registration tests cover
repeated enable, menu disable, unknown preferences and failed-save rollback.
No offline result establishes native rendering, owner installation, published
artifacts or FontLab menu/toolbar insertion.

## Releasing the pack

Push the release tag in `vMAJOR.MINOR.PATCH` form and create its GitHub release with
`gh release create <tag> --verify-tag --notes-file <file>`. The Pack workflow
starts on the tag push. After building the ZIP, its release job waits up to
10 minutes for the GitHub release and attaches the ZIP. If it times out, create
the release and rerun that job. Check assets with
`gh release view <tag> --json assets`.

Dispatch `.github/workflows/release.yml` separately to build the compatibility
wheel and sdist, attach them to the GitHub release and publish them to PyPI
through GitHub trusted publishing.

## Remaining acceptance

The released App and Plugmix versions still need to be tested together in
FontLab. Open checks include Reporters palette and View menu synchronization,
toolbar and Tools > Tool, Window > Panels, startup, teardown, drawing and
Undo/Redo.
Removing the retained compatibility package requires a consumer, distribution,
source-recovery and licence audit.

## Licence and contribution workflow

Apache-2.0; retain `LICENSE` and all Apache-2.0/MIT attribution in `NOTICE`.
Read `AGENTS.md`, `PLAN.md` and `TODO.md` before changes. Qualified source,
ordinary artifacts, native behavior, canonical adoption and publication have
separate acceptance gates.

## Documentation site build

The site is published at [code.fontlab.com/fontlab-python-plugmix](https://code.fontlab.com/fontlab-python-plugmix/).

The locked build uses fly-january 0.4.0 with remote theme assets and the
FontLab menu and footer.
Edit `src_docs/md` and `src_docs/mkdocs.yml`, then rebuild `docs/`.
Use Python 3.13 and uv 0.13.7 in a separate environment. Install the packages
in `src_docs/requirements.txt` with `--require-hashes`. Run `sh src_docs/build.sh` and
`python -m unittest discover -s tests_docs -v` with that environment on PATH.
Every main push builds exact source X, optionally makes a normal docs-only child
Y, and independently verifies immutable lineage, source identity, source epoch
and complete tracked/untracked generated parity.
Source/generated review, actual Actions, owner installation and native acceptance
remain separate. Do not change runtime dependencies, startup or recovery pins for
a site build.

## Practical outline workflows

- [Round Outline to Grid](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/round-outline-to-grid.md) snaps own outline nodes to a grid.
- [Move Outlines](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/move-outlines.md) translates outlines without changing advance widths.
- [Scale Outlines](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/scale-outlines.md) scales outlines about a chosen pivot.
- [Slant Outlines](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/slant-outlines.md) applies geometric shear.
- [Measurement Ruler](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/measurement-ruler.md) measures a dragged span.
- [Node Probe](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/node-probe.md) inspects nearby outline nodes.
- [Contour Picker](https://github.com/fontlabcom/fontlab-python-plugmix/blob/main/src_docs/md/plugins/contour-picker.md) selects a contour by a nearby node.

The four coordinate filters preserve components, anchors, advance widths and
native curve types. Tools do not change geometry. Their pages describe scope,
parameters and interaction limits; native verification remains open.
