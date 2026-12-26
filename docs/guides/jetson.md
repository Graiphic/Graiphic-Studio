# NVIDIA Jetson Orin

Install the Jetson Orin module with [Hub](hub.md), then open [Hardware Manager](hardware-manager.md). Choose **Orin NX virtual** or **Orin Nano virtual** explicitly. A virtual Orin session is independent of [CUDA on the PC](cuda.md).

![The virtual Orin NX panel in the light theme](../../assets/screenshots/vm/nx.png)

*Windows VM · Hardware Manager 0.1.0.15 · Orin NX.*

[Download 52 wired diagrams](../examples/orin.md) and follow a complete task from opening the reference to closing it.

## Match lines and directions

| Role | Line | Behavior |
| --- | --- | --- |
| Digital input | `dio.in` | Read the current Boolean level or rising-edge delta |
| Digital output | `dio.out` | Write a Boolean and return to low on cleanup |
| Panel button | `panel.button` | Separate simulated input |

Use the simulated signal controls for the selected device. Header drawings provide orientation. An output write does not create an input transition. For board-specific operations consult the [Orin palette](../functions/hardware/jetson_orin.md) and select the profile that owns the resource.

## Repeat the test on Nano

![The Nano task view after scrolling the device list](../../assets/screenshots/vm/nano.png)

*Windows VM · Hardware Manager 0.1.0.15 · Orin Nano.*

Create a separate definition for Nano. In Studio, reselect the input and any output from that device. Run with the first device held still, then switch the Nano input and confirm that the selected task responds. Save, reopen and check the identity again. A name shared with NX does not make the two tasks interchangeable.

## Analog inputs and outputs

On versions with virtual analog DAQ, use **AO** on NX to command 5 bar over 4–20 mA and check for 12 mA. Choose **AI** on Nano to test a digital start trigger and a continuous clock. Follow the [pressure walkthrough](analog.md) for the wiring, trigger rules and expected samples.
