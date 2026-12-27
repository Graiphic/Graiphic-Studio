# Create and share a Functions palette

[Lire le mode d’emploi en français](functions-palettes-fr.md)

A personal palette gives you quick access to FROGs on your computer. To give other people the same functions, prepare the palette in a Studio library (`.frlib`) and build a versioned **FROG package** (`.frp`). Recipients with the **Local Libraries** manager can install the package in their own profile and place calls from **Functions**. They can run those calls with your source folder offline.

The example below publishes two functions, **Somme** (addition) and **Difference** (subtraction). The addition calls **Init**, a private helper. <a href="../../assets/examples/projects/Calculs-Studio-384.zip" download>Download the two example packages and their saved caller</a> to follow the recipient steps. The example uses source packages on Windows.

## 1. Start with your palette or a folder

To build the example yourself, save three FROGs together. Give each a connector with two DBL numeric inputs, **x** and **y**, and one DBL numeric output. In **Init.frog**, wire x and y to Add and return the sum. In **Public Addition.frog**, pass x and y to Init and return its result. In **Subtract.frog**, return x minus y. Save and run both public functions with 7 and 5 before building their palette. You can also use your own functions. See [Make a reusable sub-FROG](projects.md#make-a-reusable-sub-frog) for connector setup.

| What you have | Where to start |
| --- | --- |
| A personal Functions palette | Open **Functions** from the Block Diagram. Right-click your personal subpalette and choose **Prepare for distribution…**. Select **Create a new library** or **Use an existing library**, then choose the `.frlib` location. |
| A folder of FROGs | Open your library in Project Explorer. In **Library Properties → Palettes**, choose **From folder…** and select a folder on the same drive as the library. **Include subfolders** searches below it. **Keep folder structure** turns those subfolders into palette folders. Clear the latter to put the selected functions together. |

To make a personal palette first, right-click an empty area at the root of **Functions** and choose **New subpalette…**. Choose **Manual palette** to add FROGs from several locations and set their order, or **Linked to a folder** to follow the FROGs directly in one directory. Adding a file to a linked directory updates your personal palette. To send changes to clients, edit the library and build the next package version.

![The Prepare for distribution dialog lets the author choose a library for a personal subpalette](../../assets/screenshots/functions-palettes/prepare.png)

To explore a finished author project first, <a href="../../assets/examples/projects/Calculs-author-1.0.zip" download>download the editable Calculs library</a>, extract it to a working folder and open **Functions.frlib**. Choose **Library Properties → Palettes → Edit palette…**. Its three FROGs, palette descriptor, SVG and sample license are included. Keep this author copy separate from the example packages used by the recipient.

## 2. Choose what users can call

In **Functions to distribute**, check the entry points to publish. For the example, check **Public Addition.frog** and **Subtract.frog**. Leave **Init.frog** unchecked. Studio includes the called helper as a private member. An unused, unchecked file outside the library can stay out of the package. If a checked function calls another FROG beside it that wasn't included in the initial list, use **Include called FROG files from the same folder as private helpers** and review the result.

![Public Addition and Subtract are checked. Init is unchecked.](../../assets/screenshots/functions-palettes/choose-functions.png)

Confirm the selection. Under **Library Properties → Members**, you can inspect the effective access. Saving the library records membership in the source FROGs. Use a working copy if you are trying this with someone else's example. **Private** controls who can call a member. A **Source** package still includes that member's source.

## 3. Arrange the tiles and preview the result

Give the palette a name, such as **Calculs**. Select a row and use **Rename…**, **Move up**, **Move down** or **Move to…**. Use **Add folder…** to create a level in the palette. These commands organize what users see. To change access to a function, edit its membership under **Members**. **Remove from palette** only removes the tile.

Use **Choose icon…** for a custom tile. When choosing an SVG file, keep it in the palette descriptor's folder or a subfolder. Open **Preview…** and navigate into folders to inspect the names, order and icons. A palette icon can differ from the FROG's diagram icon. Confirm the editor and save the library.

![The Calculs preview shows a yellow addition tile and a purple subtraction tile](../../assets/screenshots/functions-palettes/preview.png)

## 4. Build the package

1. In **Library Properties → General**, set the library version, for example **1.0.0**. Choose **Build package…**. You can also right-click the library in Project Explorer and choose **Build Library Package…**.
2. Enter your **Publisher ID**, the **License expression** that applies to your work, and its **License file**. Choose **Source** for this example and select a new output file such as `Calculs-1.0.0.frp` in an existing folder.
3. In **Review Library Package**, compare **Recipient palette** with **Package contents**. Here the palette should show two public tiles and the package should also contain their private helper. Read **Requirements on the recipient's computer** for any external dependencies.
4. Choose **Build**. In **Library Package Ready**, choose **Try this package**. Studio installs the `.frp` in a temporary profile and opens **Local Libraries** in a second Studio instance. For **Calculs 1.0.0**, look for **Somme** and **Difference**. **Init** stays private. The author's usual catalogue keeps its contents.
5. To share the palette, give the recipient the `.frp` shown in the dialog and any external dependencies identified during review. The recipient can then install it in their own profile as described below.

## 5. Install it and wire a call

Open **Tools** from the Block Diagram. The next step depends on the command you see.

**If you see Graiphic Hub…** — The following clicks were verified offline on Windows 11 with Studio **0.0.12.390** and Hub **0.3.0.42** installed from the release 78 base kit.

1. **Tools → Graiphic Hub...** opens the Hub. This installation has no **Local Libraries...** entry in Tools.
2. **Choose kit…** opens a folder picker, titled **Rechercher un dossier** on the French Windows test machine. Its exact prompt is “Select the folder containing Catalogue.cms and objects”. It expects a distribution kit folder. You cannot select the file `Calculs-1.0.0.frp` here. Choose **Cancel**.
3. **Function libraries** filters the Hub catalogue. The other Block Diagram command, **Tools → Install Local Widget...**, opens an **Open** dialog filtered to **FROG widget packages (*.wfrog)**.

The test stopped before Calculs could be installed. The two tiles and the caller's Run remain unverified on this distribution.

**If you see Local Libraries…** — Choose **Tools → Local Libraries… → Install FROG Package…**. The steps and screenshots below were verified with this package manager.

1. Extract the example ZIP to a working folder. Install **Calculs-1.0.0.frp**. The catalogue should list **Somme** and **Difference** under **Functions / Calculs**. **Init** is used by Somme and has no public tile.
2. For a quick check, open **Consommateur.frog** from the ZIP and choose **Run**. With **x = 7** and **y = 5**, **Calcul A (+)** should read **12** and **Calcul B (−)** should read **2**.
3. To build the caller yourself, create a blank FROG with two **DBL** numeric controls and two **DBL** indicators. On the Block Diagram, right-click and open **Functions → Calculs**. Place one **Somme** and one **Difference**. Wire each control to its corresponding input on **both** calls, then wire each output to its own indicator. That makes six connections.
4. Run with the same two values. Save the caller, close it, reopen it and run again. Both results should be unchanged.

![The Local Libraries catalogue lists Somme and Difference in Calculs 1.0.0](../../assets/screenshots/functions-palettes/installed.png)

![The wired example shows two inputs fanning out to two library calls and one indicator per output](../../assets/screenshots/functions-palettes/wired.png)

![After reopening and running, the front panel reads 12 for addition and 2 for subtraction](../../assets/screenshots/functions-palettes/run.png)

## 6. Publish an update and keep existing callers working

Edit the **same library**. Change its version to **1.1.0**, rename the **Somme** tile to **Addition**, and move it into a folder named **Operations**. Preview the result, save and build with the same publisher ID. Preserve the existing library member and its connector so the export keeps its identity.

On the recipient's computer, install **Calculs-1.1.0.frp** alongside **1.0.0**. Place **Functions → Calculs 1.1.0 → Operations → Addition** in a new diagram. Then reopen the saved 1.0 caller. Its six wires and original version references should remain intact. Keep **1.0.0** installed while those callers depend on it. Installing 1.1 makes the new layout available for new calls.

![The Operations folder in Calculs 1.1.0 contains the renamed Addition tile](../../assets/screenshots/functions-palettes/updated.png)

## If something is missing

| Symptom | What to check |
| --- | --- |
| Prepare for distribution is missing | Open a personal Functions subpalette. Right-clicking empty space at the palette root offers **New subpalette…**. Check your Studio version. The author workflow was verified on Windows Studio **0.0.12.384**. |
| The folder scan finds no FROGs | Check the selected directory, its drive and **Include subfolders**. For a linked personal palette, check that its directory is available. |
| A called FROG cannot be found | Restore the referenced file or correct the call. Review the same-folder helper option and the library's declared dependencies before building. |
| A tile is missing after installation | Check the installed version, its folder, the saved palette and the member's effective access. Compare with **Preview…** on the author's machine. |
| **Try this package** reports that the installed path is too long for Run | The build succeeded. The message shows the path that blocked the trial. Shorten the library's names or subfolders, or restart Studio with a shorter Windows temporary folder for this session and try again. The same **Calculs** package opened with a shorter temporary path. |
| An older diagram no longer resolves a call | Check the exact package version it used. Reinstall that version and its dependencies, then reopen the caller. |

Screenshots are from signed Windows Studio **0.0.12.390**. The author and recipient used separate profiles on one PC, with the original library directory offline during installation. All three Runs returned 12 and 2, including after reopening the saved caller and installing 1.1 alongside 1.0. The downloadable packages and saved caller were created with **0.0.12.384**. [Project and library basics](projects.md) · [Function Navigator](../interface/function-navigator.md) · [Connectors and the Interface Map](../interface/interface-map.md)
