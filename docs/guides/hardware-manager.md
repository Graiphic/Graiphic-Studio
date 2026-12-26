# Hardware Manager

Graiphic Hardware Manager (GHM) maintains the devices and named tasks available to Studio on this computer. Use a virtual device to learn the workflow without wiring equipment.

![A Raspberry Pi test panel in Hardware Manager](../../assets/screenshots/vm/pi.png)

*Windows VM · Hardware Manager 0.1.0.15 · virtual Raspberry Pi. This earlier panel illustrates the device test. The additional analog controls described below require a matching newer manager and Studio.*

## Start with a virtual device

1. In [Hub](hub.md), install the matching hardware module. Choose **Open Hardware Manager** or use Studio's Tools menu.
2. Select a virtual [Pi 5](raspberry-pi.md), [Orin NX or Orin Nano](jetson.md). Use a distinctive alias such as Bench A. Confirm the model and identity suffix if two devices share a name.
3. Select the device and open **Digital input** under **I/O resources**. Use **Set low**, then **Set high**. Confirm that the level changes on the selected device. Finish with **Set low**.
4. To use the input in Studio, choose **Create task…** in the test panel or **New task** in the overview. Choose a digital input, give it a unique name and save. Reopen the device to check the definition.

In Hardware Manager 0.1.0.17 you can save a digital input without creating an output. For an analog task, select the device and choose **Analog I/O** under **I/O resources** in the overview. **New task** opens the digital task wizard.

### If the device list is empty

![Hardware Manager with no devices, an Add device button and a plus next to Simulated devices](../../assets/screenshots/vm/manager-first-start.png)

*Hardware Manager 0.1.0.16 on a Windows 11 test VM with network discovery unavailable.* For an offline exercise, use the **+** beside **Simulated devices**. A zero next to **DAQ tasks** means you still need to save a task before selecting it in a diagram.

An older digital input can still display its level in the test panel after an upgrade. If the task is missing in Studio, open the device in Hardware Manager, create the input task explicitly, save it and select it again in the diagram. An existing input name alone does not define a Studio task.

## Use the definition in Studio

Choose a task or channel of the required direction from the [DAQ selector](daq.md). A **task** identifies the saved configuration. A **channel** selects the line linked to that configuration. The alias helps you find the task. The identity determines which task the program uses.

If a task was deleted and recreated with the same label, select it again explicitly. When moving a project to another PC, create or select the intended local definitions and save the reassigned document. Opening a file does not grant access to equipment.

## Diagnose an unexpected result

| Symptom | Check |
| --- | --- |
| No choices | Confirm the module, active station, virtual profile and task direction. A testable pin may have no saved task. |
| A high input gives zero edges | A high starting level establishes the baseline. Apply a low level and then a rising edge during acquisition. |
| The output panel disagrees with a program | The output test session is independent. Check the program's write result and error output. |
| A saved task is rejected | Compare the device, direction, timing, range and scale. Refresh the selection before a new Run. |

For a current loop and a pressure conversion, continue with [Analog DAQ](analog.md).
