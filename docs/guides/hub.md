# Install and update with Graiphic Hub

Use the installer provided for your distribution channel. Open **Graiphic Hub** to see the Studio version offered to this PC, the modules you already have and the changes you can apply. Save your documents and stop active runs before changing the installation.

![The Hub lists required components, compilers, importers and hardware](../../assets/screenshots/vm/hub.png)

*Windows VM · Hub 0.3.0.22 · Studio 0.0.12.227. Versions in the screenshot belong to that installation.*

## Read the catalogue

1. Wait for the catalogue check to finish. A blank list during **Checking the catalog…** on older clients is inconclusive. If a previous view is displayed while checking, wait for the refreshed plan before making decisions.
2. Clear Search and reset category and state filters. Compare the installed versions with the offered versions. **Keep** leaves a component in place. A download of zero bytes can also mean the required file is cached.
3. Review the required Studio and Hub components, then select options. Read the dependencies below the list. A compiler or a hardware module can add shared components to the plan.
4. Review the proposed actions, download size and any separate prerequisites. Choose **Apply** and follow the prompts. After completion, reopen Hub and verify the installed versions. Launch Studio and run a small saved example.

**Up to date** is relative to the catalogue and view you opened. A newer development build can exist outside that channel. If you opened a filtered extensions view from a notification, check the separate system notification as well.

## Recognize the first catalogue check

The two views below come from a Windows 11 test VM. They illustrate a new installation. **Use the versions offered to your PC.** The WebAssembly and CUDA builds pictured here belong to the test catalogue.

![GS Installer with an activity indicator in the lower left and Install unavailable](../../assets/screenshots/vm/installer-checking.png)

*GS Installer 0.4.0.9 checks the signed catalogue.* On a new PC there is no previous selection to show. The indicator next to **Checking the server catalog…** moves while the check is in progress. Wait for the list and the proposed sizes before continuing.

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
