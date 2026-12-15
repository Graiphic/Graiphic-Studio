# December 15 Studio update

## Create class accessors

In **Create Accessors**, click the field name or type to select a row.
Double-click the same text to toggle that row once. Set **Accessible via
Property Node** and confirm. Studio remembers the last confirmed choice
after a restart.

Open the generated Read and Write members. A field named `Fonctionnel?`
keeps its question mark on the Read indicator and the Write control. The
file name can differ because Windows reserves some characters. Check
**Member FROG file** for the saved path.

## Check feedback timing

Open [Remember the previous measurement](../examples/structures.feedback_node.worked.md)
on a copy. At the first iteration, compare the initializer with the current
sample. With a one-step delay, the previous value is available before the
new sample updates the node. In a flat sequence, a completed frame can
feed a later frame. If an input depends on its own result in the same
activation, choose where to store the previous value explicitly.

## Edit a run-time menu

Choose **Edit → Run-Time Menu…** and select **Custom**. Select an item in
the tree, edit its label in the inspector and check the preview. Keep its
tag stable when changing its caption. Drag a submenu to change its parent.
Save a linked menu under the program folder, for example
`menus/monitor.fmenu`. When moving the program, preserve the relative path.
Reopen the program and exercise the menu in Run.

## Verify a subprogram connector

Use the [Interface Map](../interface/interface-map.md) to check which
control or indicator owns each slot. After changing a pattern or rotating
the connector, reopen the caller and check both ends of each wire. The
connection must reach the visible contact of the intended port.

## Choose the right file format

Studio drafts and canonical Source documents both use `.frog`. Read the
[example profile](studio-draft-examples.md) before generating a document.
The [Studio writer profile](https://github.com/Graiphic/FROG/blob/main/Expression/Studio%20authoring%20document%20profile%20v1.md)
documents the persisted fields. The [example catalogue](../examples/index.md)
lists the intended backend and expected result for each exercise.
