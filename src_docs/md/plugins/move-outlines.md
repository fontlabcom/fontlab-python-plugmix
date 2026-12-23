---
this_file: src_docs/md/plugins/move-outlines.md
---

# Move Outlines

Translate drawn outlines while leaving spacing and attachment data in place.
Open this filter from the Glyph menu, enter **X offset** and **Y offset**, and
apply it to selected glyphs. For example, X = 10 and Y = 0 moves the outlines
10 font units right. Check anchors separately if they must follow the drawing.

Bundle: `Extensions/filters/MoveOutlines.fontlabfilter`\
Stable ID: `move_outlines`

| Parameter       | Default      | Pure API allowed values |
| --------------- | ------------ | ----------------------- |
| X offset (`dx`) | 0 font units | Finite number           |
| Y offset (`dy`) | 0 font units | Finite number           |

Positive X moves right; positive Y moves up. Both zero leaves the outlines
unchanged. This is an outline translation, not a sidebearing adjustment command.

App's numeric dialog fields use three decimal places. Fields without an
explicit minimum or maximum use dialog bounds of −1,000,000 or 1,000,000
respectively; the pure parameter API accepts the values listed above.

## Scope and safety

The four coordinate filters use App's coordinate writer. Like the rest of the
pack, they require `fontlab-fontlabapp>=1.2.44`.

A partial native write follows App's existing `PartialWriteError` recovery:
use **Edit > Undo** as directed by the error. It does not automatically roll
back completed writes. Native Undo/Redo recovery remains unverified.

This filter changes every node of the selected glyphs' own outlines in the
current master, including off-curve controls. It does not transform components,
anchors or advance widths, and does not limit the edit to selected nodes.
Node order, node flags, contour closure and native curve types are retained;
curves are not flattened or reconstructed. App owns the guarded writer and
geometry Undo step. Automatic layers and unsafe shared or transformed outlines
are refused per glyph; safe glyphs can still be processed.

Empty outlines and unchanged results are no-ops. Non-finite parameters,
non-finite coordinates and arithmetic overflow are rejected. Native dialog
behavior, Undo/Redo and saved/reopened results remain unverified for the exact
installed App/Plugmix tuple.

See [installation](../installation.md) and the
[Extensions catalogue](../app-menu-scripts.md).
