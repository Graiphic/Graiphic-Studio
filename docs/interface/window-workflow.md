# Window Workflow

Graiphic Studio presents one `.frog` program through three coordinated windows.
Each window has a distinct responsibility, but all three edit or inspect the
same in-memory Program Model.

| Window | Primary responsibility | Source ownership |
| --- | --- | --- |
| Front Panel | User-facing widgets, labels, media, layout, and public bindings | Widgets, interface bindings, and document presentation data |
| Block Diagram | Executable dataflow nodes, typed terminals, operations, and connections | `diagram.nodes`, `diagram.edges`, ports, and authored Diagram layout |
| Source | Live inspection of the serialized `.frog` document | The complete source representation |

The screenshots below are existing documentation captures of these workflows; they are not new captures of the current release.

## The Three Windows

### Front Panel

The Front Panel is the authored user interface. It contains controls,
indicators, labels, images, Array containers, and the Interface Map.

![Graiphic Studio Front Panel](../../assets/screenshots/front-panel/front-panel-overview.png)

### Block Diagram

The Block Diagram contains the executable dataflow representation. Widget
terminals, typed operations, comments, images, and connections are authored
here. The Function Navigator supplies operations without changing the Front
Panel layout.

![Graiphic Studio Block Diagram](../../assets/screenshots/block-diagram/function-navigator-numeric.jpg)

### Source

The Source window shows the live `.frog` representation produced by the other
views. Studio draft authoring and public FROG Source have separate envelopes. It is an inspection surface for object identity, types,
bindings, view state, and authored layout.

![Graiphic Studio Source view](../../assets/screenshots/source-view/source-view-live.jpg)

## Switch Without Rearranging

`Ctrl+E` raises the companion Front Panel or Block Diagram. It is a focus and
visibility shortcut only: it does not tile, resize, or reposition either
window. `Ctrl+T` is the explicit command for tiling the Front Panel and Block
Diagram. `Ctrl+Shift+E` opens or raises the Source view.

This distinction protects a user-arranged desktop. A carefully positioned
Front Panel remains unchanged when the user briefly checks the Diagram.

## Menus in Project Explorer

From Studio 0.0.10.864, the Project Explorer, Front Panel and Block Diagram
share the same top-level menu order: **File**, **Edit**, **View**, **Project**,
**Operate**, **Tools**, **Window**, **Help**.

- **File → Save** saves the active project from Project Explorer or the active
  FROG from a document window. **Project → Add to Project** adds files from the
  Explorer or the current document where applicable.
- **View** in Project Explorer still switches between **Items** and **Files**
  and gives access to **Details**. **Operate** greys out **Run** and **Build
  native application…** in Project Explorer. Bring the FROG you intend to run
  or build to the foreground.
- **Tools → Options**, **Help → Find Examples** and **Window → All Windows**
  are available with only a project open.

## Coordinated Changes

The views update from one Program Model rather than from delayed file reloads:

- Placing a Front Panel widget creates or updates its typed Diagram terminal.
- Changing Control/Indicator role updates terminal direction and icon posture.
- Changing a Numeric representation updates terminal type and binding color.
- Encapsulating a widget in an Array replaces the scalar terminal with the
  matching typed Array terminal.
- Deleting the widget terminal or its Front Panel peer removes the same logical
  object from both views.
- Source reflects the resulting `.frog` structure and authored layout.

`Find Terminal` and `Find Control` navigate between paired objects. The target
uses one short, high-contrast fade so the relationship is visible without
leaving persistent decoration.

## Select, open and rename project items

From Studio 0.0.11.021, clicking a name in Project Explorer **Items** or
**Files** selects it. A later click still selects the same row. Use **F2**
or **Rename** in the context menu to edit a name. Double-click a FROG to
open it. Use the chevron or the left and right arrow keys to collapse and
expand folders.

## Focus-Scoped Navigators

Pinned Widget Navigators belong to the Front Panel workspace. They hide when
the Block Diagram receives focus and return at their saved positions when the
Front Panel is raised. Pinned Function Navigators follow the reciprocal rule
for the Block Diagram. Restored windows remain interactive, including widget
and operation drag-and-drop.

Several pinned Navigator windows may coexist. They can be resized; tiles reflow
to the available width and scrollbars appear when the content no longer fits.

## Saved State And Local Preferences

Authored object positions, Front Panel canvas dimensions, view origins, and
document zoom are source-carried reopen state. Native monitor placement is a
recoverable hint. Theme, interface language, navigation font size, and local
SVG glyph folders are user preferences stored outside the `.frog` document.

See [The `.frog` Document Model](../reference/document-model.md) for the exact
boundary.
