# Install and update with Graiphic Hub

Use the installer provided for your distribution channel. Open **Graiphic Hub** to see the Studio version offered to this PC, the modules you already have and the changes you can apply. Save your documents and stop active runs before changing the installation.

![The Hub lists required components, compilers, importers and hardware](../../assets/screenshots/vm/hub.png)

*Windows VM · Hub 0.3.0.22 · Studio 0.0.12.227. Versions in the screenshot belong to that installation.*

## Which window should I use?

| What you see | Where to go | What to check |
| --- | --- | --- |
| A new PC with no installed Studio | GS Installer → **Install** | Selected modules and their prerequisites |
| Studio 0.0.12.227 and Hub 0.3.0.22, both current on the old catalogue | Connected GS Installer → **Upgrade**, once available | The existing installation and each required version change |
| An arrow with a number in Studio | **GS Update** | System components and versions |
| A **Plugins** counter in Studio | Graiphic Hub → **Updates** | The **Update to** checkbox under each offered module |

If you see both counters, open one window at a time. Close it before reviewing the other group.

## Why is there an update if Studio is already current?

The number on the arrow counts components with an available update. **GS Update** is a separate application that handles system updates from Studio. **Graiphic Hub** also lets you review installed modules, add or remove options and repair files.

For example, Studio can stay at **0.0.12.390** while Hub changes from **0.3.0.47** to **0.3.0.48**. Check the component names and version numbers in the confirmation window. A single Hub row means only Hub will change.

**Save your work and close all Studio windows and related tools before confirming.** If the update is waiting, check for another open front panel or block diagram. When the update finishes, reopen Hub and check the **Installed** column.

## Read the catalogue

1. Wait for the catalogue check to finish. A blank list during **Checking the catalog…** on older clients is inconclusive. If a previous view is displayed while checking, wait for the refreshed plan before making decisions.
2. Clear Search and reset category and state filters. Compare the installed versions with the offered versions. **Keep** leaves a component in place. A download of zero bytes can also mean the required file is cached.
3. Review the required Studio and Hub components, then select options. Read the dependencies below the list. A compiler or a hardware module can add shared components to the plan.
4. Review the proposed actions, download size and any separate prerequisites. Choose **Apply** and follow the prompts. After completion, reopen Hub and verify the installed versions. Launch Studio and run a small saved example.

**Up to date** is relative to the catalogue and view you opened. A newer development build can exist outside that channel. If you opened a filtered extensions view from a notification, check the separate system notification as well.

## When Hub 0.3.0.22 still says “Up to date”

If **Studio on server** and **Installed** both say **0.0.12.227**, Hub has found the newest Studio in the catalogue it can read. A release that separates **GS Installer**, **Graiphic Hub** and **GS Update** uses a different catalogue. Reopening this version of Hub or selecting **Repair damaged files** will keep you on the original catalogue.

Once your distribution channel offers the new installer, use it for the first upgrade.

1. Save your work, back up your projects and close Studio, Hub and Hardware Manager. Leave the existing installation in place.
2. Connect to your distribution network. Download **GS Installer** from your usual channel and run it from a folder outside any offline kit.
3. Check that the installer recognizes your existing Studio and modules. If it proposes a new installation instead, cancel and check the installer and the Windows account you used.
4. Wait for the catalogue check. Review the selected modules, proposed versions, prerequisites and each requested change before choosing **Upgrade**. Keep the hardware modules you use. Raspberry Pi and Jetson share Hardware Manager.
5. Reopen Hub and compare the **Installed** versions with the plan you accepted. Open Hardware Manager if you use a board. Then open a saved example in Studio and run it.

**If Upgrade stays disabled**, check for a separate **Update to** box under each installed module. Keeping the module selected and accepting a new version are separate choices. For example, when upgrading a fully equipped 0.0.12.227 installation with GS Installer 0.4.0.11, review WebAssembly, Windows application, LabVIEW Importer, ONNX Importer and CUDA individually. Confirm the plan only if you accept every required change. The Raspberry Pi and Jetson modules can keep their versions while Hardware Manager changes.

If your channel still provides only the old installer, keep your current installation and wait for the connected upgrade to become available. After the upgrade, use **GS Update** for system components and **Graiphic Hub** for modules.

## Check an existing installation

![GS Installer showing recorded versions, an activity indicator and a disabled Upgrade button](../../assets/screenshots/vm/installer-local-inventory.png)

*Windows 11 VM · GS Installer 0.4.0.9 checking a PC with Studio 0.0.12.227.*

**Recorded** shows the last local inventory. In this example, the PC has Studio 0.0.12.227, Hub 0.3.0.22 and Hardware Manager 0.1.0.15. The indicator next to **Checking the server catalog…** moves while the installer checks the catalogue and the installed files. During this check the list is read-only and **Upgrade** is unavailable.

Wait for the proposed versions and sizes. If the check fails, keep the current installation, verify access to your distribution channel and try again. A recorded version alone cannot tell you whether an update is available.

## Recognize the first catalogue check

The two views below come from a Windows 11 test VM. They illustrate a new installation. **Use the versions offered to your PC.** The WebAssembly and CUDA builds pictured here belong to the test catalogue.

![GS Installer with an activity indicator in the lower left and Install unavailable](../../assets/screenshots/vm/installer-checking.png)

*GS Installer 0.4.0.9 checks the signed catalogue.* On a new PC there is no previous selection to show. The indicator next to **Checking the server catalog…** moves while the check is in progress. Wait for the list and the proposed sizes. Select your modules and review the prerequisites. In GS Installer 0.4.0.11, selecting either hardware module adds one **Hardware Manager** row. Choose **Install**. When verification finishes, choose **Open Studio**.

![Hub after installation with Hardware Manager installed and zero bytes to download](../../assets/screenshots/vm/hub-installed.png)

*Hub 0.3.0.37 with Studio 0.0.12.369 and Hardware Manager 0.1.0.16.* Raspberry Pi and Jetson share one copy of Hardware Manager. This installer version may include its size in the total without a separate row during the initial selection. Reopen Hub and check the **Installed** version. Choose **Open Hardware Manager** to [add a simulated device](hardware-manager.md).

## Check an update from Studio

On versions with update notifications, look above the status bar on the **Front Panel** or **Block Diagram**. Each counter shows how many components have an update in that group. Hover over a button to compare installed and offered versions. The following example was captured in a Windows VM running Studio 0.0.12.356 and Hub 0.3.0.35. Your channel may offer different versions.

### Review system components

![A download arrow marked 2 opens a list of updates for Hub and Hardware Manager](../../assets/screenshots/vm/update-hover.png)

The **download arrow** shows two changes here. Choose it to open **GS Update**. The tooltip closes on press. Review the versions, the transfer size and the reminder to save your work. The Studio version can stay the same while Hub and Hardware Manager change.

![GS Update offers Hub 0.3.0.36 and Hardware Manager 0.1.0.15 while Studio stays on 0.0.12.356](../../assets/screenshots/vm/update-system.png)

Choose **Close** to return without applying the plan. To proceed, save open documents, stop active runs and follow the instructions in **GS Update**.

### Review an extension

![The Plugins counter on the diagram identifies an update for LabVIEW Importer](../../assets/screenshots/vm/update-plugins.png)

Choose **Plugins** to open Hub with **Updates** selected. In the example below, the installed importer has a check mark and **Update to 0.1.0.4** is still unchecked. The footer shows **0 bytes** because this change has yet to be selected.

![The filtered Hub shows the installed importer and a separate checkbox for the offered update](../../assets/screenshots/vm/update-importer.png)

Select the version checkbox and review the download size before choosing **Apply**. Use **Close** to leave the installation unchanged. This VM session ended at review. Closing the window left both update groups available in Studio.

### Why does Hub show zero bytes with an update pending?

![Filtered Hub showing one system update in the title bar and an unchecked LabVIEW Importer update](../../assets/screenshots/vm/hub-system-pending.png)

*Windows 11 test VM · Studio 0.0.12.375 · Hub 0.3.0.37.* Read the top and bottom of the window together. **1 system update in GS Update** refers to a separate update for Hub itself. **Download 0 bytes** refers to the current selection in this window. The importer update is still unchecked. To review the system change first, close Hub and choose the download arrow in Studio. To review the importer first, tick **Update to 0.1.0.4** and check the new total.

### Find both buttons on a small panel

![The calculator result and division indicator remain visible to the left of the two update buttons](../../assets/screenshots/vm/notice-calculator.png)

*Studio 0.0.12.375 in a test VM · Windows scaling 125% · Front Panel zoom 100%.* The calculator is open before Run. The two counters show one system update and one extension update. Look for the pair in the free space beside the white indicator. The panel can move the buttons when you resize, zoom or scroll.

![In the light theme, hovering over the arrow shows the current and offered Hub versions](../../assets/screenshots/vm/notice-hover-light.png)

The arrow in this example offers Hub 0.3.0.37 → 0.3.0.38. Move the pointer away to dismiss the tooltip and read the values underneath. To see the other offer, hover over **Plugins**. If the document is larger than the window at 200% zoom, scroll to see the rest of the controls.

## Choose a module

| Goal | Option | First check |
| --- | --- | --- |
| Run a page or export HTML | [WebAssembly](webassembly.md) | Open an arithmetic example on the PC |
| Create a standalone app | [Windows application](../interface/build.md) | Meet the compiler and SDK requirements shown in Hub |
| Use an NVIDIA GPU | [NVIDIA CUDA](cuda.md) | Check device detection and driver availability |
| Work with a board | [Raspberry Pi](raspberry-pi.md) or [Jetson Orin](jetson.md) | Open [Hardware Manager](hardware-manager.md) |
| Import a VI or model | LabVIEW or ONNX Importer | Read the import report before saving a converted copy |

## Repair or use a kit

Use **Repair damaged files** when an installed component fails verification. If the check cannot reach the channel, verify network access or use **Choose kit…** with an approved kit for your installation. Keep signed packages and their catalogue together. A kit for another Studio base may require a connected installer. Never swap individual DLLs or receipts between versions.

If the installer requests an update of the reader itself, run the current installer for your channel with the existing installation in place. Keep your project backups. Record the displayed versions, the stage where progress stopped and the diagnostic if the plan fails.