# Organize a project, library and class

A project keeps related documents together and identifies the program to run. A library defines which members other programs can use. A class carries data and methods, including methods inherited from a parent.

## Open a project and trace a result

1. Download the [Vehicle examples](../examples/class-method.md) and extract them to an empty folder. Keep each variant in its own directory.
2. Open **01-Inherited/Vehicle.frprj**. Use Project Explorer to open **Main.frog**. Run with the input set to 5. The expected result is 30.
3. Find **ElectricCar.Initialize.frog** under **ElectricCar.fclass**. Follow the object wire through [Call Parent Class Method](../functions/class/call_parent.md). The nearest implementation is in Vehicle because Car inherits it.
4. Close this project. In **02-Override**, repeat the same test. Car now implements Initialize, so the result changes to 50. Battery should still read 87.
5. Increase the input to 7, predict each result, then compare with the worked solution. Try **03-Error-ports** to see how an existing error travels through the same chain.

If you see a different answer, check which project and entry document are open. Separate projects can contain identically named members.

## Make a reusable sub-FROG

Start with one operation that has a clear responsibility. Give its inputs and outputs meaningful labels. Use the [Interface Map](../interface/interface-map.md) to bind controls and indicators to the public connector. Check each direction and type. Give the sub-FROG a recognizable [icon](../interface/icon-editor.md).

Before changing an existing connector, identify its callers. After the change, open a caller and inspect the terminals, including the error path. Test a valid input, a boundary value and the failure case. For a method override, preserve the inherited connector and use the object wire to carry the current instance.

## Control library access

Use **Library Properties** on the library file (`.frlib`). The **Members** tab shows the declared scope and effective access. Reserve **Public** for entry points and **Private** for implementation details. For **Community** access, review the **Friends** list. Set a description and a documentation URL under **Documentation**.

After changing a member's scope, use **Save All**, close the project and reopen it. Test the member from an external caller as well as its owner. An earlier Run made before saving can still reflect the previous scope.

## Copy or move a member

In **Save As**, review the destination, qualified name and membership. A project copy, a library member and an independent file have different owners. Decide whether callers should continue to use the original. If the destination is inside a watched directory, check Project Explorer after saving. Some methods depend on their class and cannot become independent files.

When a file is missing, verify the original location and identity before selecting a replacement. A matching filename is insufficient. Preserve any open edits before copying the project folder. Close the original, move a test copy to a different directory and run it there to detect absolute paths or missing dependencies.

## Share a library

To publish functions from a personal palette or a folder of FROGs, follow [Create and share a Functions palette](functions-palettes.md). It covers private helpers, the recipient preview, installation and running a saved caller across two package versions.

Use **Review Library Package** before distributing a `.frp`. Inspect the recipient palette, package contents and external requirements. Include a license and confirm which DLLs the recipient must supply. Test in a separate workspace without the development copy available. Open a public member from the installed palette and compare its output with the original project.

[Diagram review](design.md) · [Run and Highlight](../interface/run-and-highlight.md) · [Build a standalone application](../interface/build.md)
