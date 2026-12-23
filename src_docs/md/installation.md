---
this_file: src_docs/md/installation.md
---

# Installation and startup

Install the Extensions pack to use all 50 plugins in FontLab 9.1 or later.
Choose the separate compatibility package only if you need the older runtime.

## App Extensions

1. Run App's `install.vfpy` first. Use `fontlab-fontlabapp>=1.2.44`. Instamix adds
   App's marked startup block to `initScript.py` and preserves existing contents.
   Run App's installer again after updating App to refresh the recorded version.
2. From a source checkout, open Plugmix's `install.vfpy` in FontLab to install
   the bundles and the Show Reporters action. It requires Instamix 1.0.21 or later
   and requests `fontlab-fontlabapp>=1.2.44`
   and `fontlab-fly>=1.3.0`. If using the ZIP instead, install Fly 1.3.0 or later
   and its providers
   in FontLab's Python 3.11 environment and copy the `Extensions` and `Scripts`
   folders into the user-data folder reported by `fontlab.flPreferences().dataPathDefault`.
3. Restart FontLab for startup discovery and after changing bundle source.

Open the Reporters palette from Window > Panels, or run the optional
`Scripts/Plugmix/Show Reporters.py` action. Enable reporters in that palette or
View > Reporters; disable them there too. Choices persist by stable ID, and
saved choices are restored at startup. Without saved enabled reporter choices,
reporters remain disabled. The source places tools in the toolbar and Tools >
Tool, and palettes in Window > Panels. Native placement and synchronization
still require verification on the exact installed tuple.

The Show Reporters action calls `fly.ap.plugins.show_reporters()`; it does
not install packages or change the startup file. The retired per-reporter
launchers and Install Plugmix Menu script are no longer used. Duplicate Anchor
Rings retains `set_handle_size(5|8|12)`, with a default of 8. Reporters do not
edit font geometry. Startup, teardown, drawing and writer history remain native
acceptance checks; these instructions do not claim those checks have passed.

## Coordinate-filter App requirement

The four coordinate filters use App's coordinate writer. Like the rest of the
pack, they require `fontlab-fontlabapp>=1.2.44`.

A partial native write follows App's existing `PartialWriteError` recovery:
use **Edit > Undo** as directed by the error. It does not automatically roll
back completed writes. Native Undo/Redo recovery remains unverified.

## Compatibility package

From a source checkout, install the compatibility package and `fontlab-fontlabapp>=1.2.44` in the owner-managed FontLab Python 3.11 arm64 environment. In an isolated ordinary development environment, the package can be installed with `uv pip install .` once the required App distribution is available. Use native MeVisLab PythonQt inside FontLab, without another Qt binding.

Start the retained compatibility runtime explicitly with
`fontlab_plugmix.install()` once per session. Keep App’s startup hook disabled in that session.

## Runtime and preference ownership

Choose one runtime per session. Do not combine their startup installers or assume a preference migration guarantee. Both use the filename `fontlab-plugmix.json`. On macOS, the compatibility
package defaults to FontLab’s Data directory. `install(config_dir=...)` selects an owned test directory. Runtime uninstall removes its owned actions, overlays and panels while retaining saved choices. Unknown preference keys survive; failed preference saves roll back activation. Preserve failed-teardown recovery rather than treating a partial teardown as success.

Filter, Tool and General choices default on until explicitly changed; palettes start hidden. Saved choices retain `enabled`, `enabled_filters`, `enabled_palettes`, `enabled_tools`, `enabled_general` and last-used `params`. The compatibility rename from `nodes_outside_paths` to `offcurve_outside_bounds` is an internal migration only.
