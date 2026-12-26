# Raspberry Pi

Install the Raspberry Pi module in [Hub](hub.md). Use the **Pi 5 virtual** profile for this exercise. Select the device in [Hardware Manager](hardware-manager.md) and open its test panel.

![Virtual Raspberry Pi inputs in the Windows VM](../../assets/screenshots/vm/pi.png)

*Windows VM · Hardware Manager 0.1.0.15. The pin drawing is a simulator view.*

## Read a switch and drive an indicator

1. Identify the virtual input and output separately. On the virtual digital profile, `input` represents GPIO26 and `output` represents GPIO17.
2. In Studio, open the PC project and add a digital input task reference. Choose the saved input. Wire its reference and error through Start, Read, Stop and Clear.
3. Use Boolean Read to see the current level or U32 Read to count rising edges. Supply an indicator of the same type.
4. To drive the virtual lamp, create a digital output reference and a Boolean Write. Feed the Boolean directly or compare the edge count with zero first. Keep each task's reference on its own wire.
5. Apply low, high, low and high during a loop, allowing a read between changes. With a low starting level the sum of the deltas should reach two. Stop and verify idle output.

See [digital timing and cleanup](daq.md) and [the analog pressure example](analog.md). For board-specific functions, use the [Raspberry Pi palette](../functions/hardware/raspberry_pi.md) and [board health example](../examples/raspberry-pi.board-health.md).

## Inspect a virtual board

<a href="../../assets/examples/projects/Pi-Board-Readings.zip" download>Download the seven board examples</a> and extract them together.

Choose the virtual Raspberry Pi 5 profile. Open a file in Studio and inspect the Block Diagram. Follow the wire from the board read to its indicator. Leave the clock or rail selection in place. With the virtual Raspberry Pi WebAssembly profile selected, run once normally and then with Highlight Execution. Compare the values.

| File | Output terminal | Example reading |
| --- | --- | --- |
| `board-alerts.frog` | `raw_flags` | `0` |
| `board-battery.frog` | `battery_v` | `2.92` |
| `board-clock.frog` | `frequency_hz` | `2400000000` |
| `board-info.frog` | `model` | `Raspberry Pi 5 (Virtual)` |
| `board-rail.frog` | `rail_power_w` | `0.4` |
| `board-rtc.frog` | `unix_s` | `1800000000` |
| `board-system.frog` | `ram_available_bytes` | `5368709120` |

These readings were recorded in Studio 0.0.11.288 on the simulated provider. A different profile may return other values. The clock example selects the arm clock. Divide hertz by 1,000,000 to obtain MHz. The power measurement covers only VDD_CORE. The RTC returns Unix seconds. Available RAM is reported in bytes.

Check the board model first. If a read fails, inspect the target and the installed Raspberry Pi module before interpreting a zero as a measurement.

## Before using a physical board

Check the target profile, runtime availability and board-specific port definitions. A successful virtual Run tests the diagram and virtual provider. It does not establish a physical connection or prove that a board has an analog converter. Keep the virtual exercise separate from programs that drive real pins.
