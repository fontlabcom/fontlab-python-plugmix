---
this_file: README.md
---

# fontlab-python-plugmix

Plugmix adds 50 plugins to FontLab 9.1 or later. Inspect glyphs with 39 reporters,
edit outlines with five filters, and measure or select shapes with four tools.
You also get the Step and Repeat palette and the Zoom to Selection command.

[Documentation](https://code.fontlab.com/fontlab-python-plugmix/) · [All plugins](src_docs/md/app-menu-scripts.md) · [Installation](src_docs/md/installation.md)

## Install

You need FontLab App 1.2.44 or later and Fly 1.3.0 or later.

1. Open `install.vfpy` of [FontLab App](https://github.com/fontlabcom/fontlab-fontlabapp) in FontLab. It adds the startup hook that finds the plugins. Run it again after you update App.
1. Open `install.vfpy` of this repository in FontLab. It links the 50 plugins into `Extensions/<kind>/` and installs the script `Scripts/Plugmix`.
1. Restart FontLab.

Both installers use [Instamix](https://github.com/fontlabcom/fontlab-python-instamix)
1.0.21 or later.

**From the ZIP:** download `fontlab-python-plugmix-extensions.zip` from the latest
[release](https://github.com/fontlabcom/fontlab-python-plugmix/releases) that has it.
Install App and Fly first. Copy `Extensions` and `Scripts` into the user-data
folder of FontLab and keep their folders. See [Extensions/README.md](Extensions/README.md)
for the format of a plugin.

## Use

Turn reporters on in the Reporters palette or in View > Reporters. The script
`Scripts/Plugmix/Show Reporters.py` opens the palette. FontLab App remembers your
choices. Reporters show the layer of each glyph in text and never edit it.
Duplicate Anchor Rings accepts `set_handle_size(5)`, `set_handle_size(8)` or
`set_handle_size(12)`. The default is 8.

Tools, filters and Step and Repeat refuse to edit a glyph in text that shows a
read-only layer or location, and say why.

### Outline tools and filters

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

Not tested yet in FontLab: the released packages together, menus and toolbar,
drawing in every mode, Undo and Redo, the light theme and FontLab for Windows.
See [TODO](TODO.md).

## Write an App reporter through Fly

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

## Compatibility package

`src/fontlab_plugmix/` is an older, separate package with 19 reporters, a filter,
a palette, a tool and a menu command. It is on PyPI as `fontlab-python-plugmix`.
You need it only if you use its API. Start it with `fontlab_plugmix.install()`
once in a session. Use either this package or the plugins above in one session,
not both: they share the settings file `fontlab-plugmix.json`, and settings are
not converted between them. Plugmix's installer does not install this package.
See the [compatibility guide](src_docs/md/compatibility-package.md) for its
menus, limits and settings.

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
These tests do not prove drawing, menus or installation in FontLab.

Build the Extensions ZIP with `python3 tools/build_pack.py`. It writes
`dist/fontlab-python-plugmix-extensions.zip`; pass another output folder as the
first argument.

## Release

Run `./release.py` from the branch you intend to release. It commits pending changes,
untracked files included, tags the next version, builds it and pushes the branch and the
tag. Every pushed `vX.Y.Z` tag starts `.github/workflows/release.yml`, which builds from
the tag, attaches the files to the GitHub release and uploads the wheel and the source
archive to PyPI through Trusted Publishing. `./publish.py` does the same, then waits for
the workflow and checks PyPI; it needs an authenticated GitHub CLI.

The Pack workflow starts on the tag. It builds the Extensions ZIP and waits up to
10 minutes for the GitHub release, then attaches the ZIP. If the
release is late, Pack fails; run the failed job again. Check the three files with
`gh release view <tag> --json assets`.

## Documentation site

Edit `src_docs/md` and `src_docs/mkdocs.yml`. Use Python 3.13 and uv 0.13.7 in a
separate environment, install `src_docs/requirements.txt` with `--require-hashes`,
and run `sh src_docs/build.sh` and `python -m unittest discover -s tests_docs -v`
with that environment on PATH. Every push to `main` builds the site again.

## Licence

Apache-2.0. Keep `LICENSE` and all Apache-2.0 and MIT credits in `NOTICE`.
Read `AGENTS.md`, `PLAN.md` and `TODO.md` before you change something.
