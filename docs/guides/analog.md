# Convert a virtual pressure signal

A 4–20 mA transmitter spans 0–10 bar. At 12 mA, the signal is halfway through its 16 mA span. The indicator should read **5 bar**. An analog output commanded to 5 bar should produce **12 mA**.

This walkthrough applies to virtual AI and AO in Studio 0.0.12.362 and later with the corresponding task definitions. The tables record sample-clock time in the virtual provider. They do not measure Windows latency or physical I/O.

[Download the six AI and AO diagrams](../examples/analog-io.md) and select your local task on the diagram before running.

## Define the task

In Hardware Manager 0.1.0.17, select the virtual device and open **Analog I/O** under **I/O resources** in the device overview. Choose input (AI) or output (AO) and give the task a distinct name. Choose the electrical range **4–20 mA**, enable scaling and set the scale endpoints to **0** and **10**, unit **bar**. Choose **Create task** for a new definition or **Save** for an existing one. Reopen the task to verify the settings. Use the input task for the Pi and Nano exercises and the output task for NX.

| Range | Low | High | Unit |
| --- | ---: | ---: | --- |
| Unipolar voltage | 0 | 10 | V |
| Bipolar voltage | −10 | 10 | V |
| Low voltage | 0 | 5 | V |
| Current with live zero | 4 | 20 | mA |
| Current | 0 | 20 | mA |

For this example the forward conversion is `(mA − 4) × 10 / 16`. The inverse is `4 + bar × 16 / 10`. Verify the low and high endpoints as well as the midpoint. With a reversed engineering scale, the trigger still compares the raw electrical signal.

## Wire the measurement

1. Use [Task Reference AI](../functions/hardware/daq/task/ai.md) and choose the matching local task or channel. Keep the task reference and error wires side by side through each step.
2. Place [Scale](../functions/hardware/daq/scale/ai.md), [Timing](../functions/hardware/daq/timing/ai.md) and [Trigger](../functions/hardware/daq/trigger/ai.md) before [Start](../functions/hardware/daq/start/ai.md). A diagram override applies to this session. It leaves the saved task intact.
3. Put [Read AI](../functions/hardware/daq/read/ai.md) in a bounded loop. Display the engineering value, raw signal, validity, completion and time on separate indicators. Only consume points with **valid** true. Waiting for the first crossing can take several steps.
4. Terminate on completion, error or a user stop. In continuous mode, add an explicit point or block limit. Carry the final reference and error to [Stop](../functions/hardware/daq/stop/ai.md) and [Clear](../functions/hardware/daq/clear/ai.md).
5. Choose the PC Run belonging to this project member. Save, run, inspect the indicators, close and reopen. Repeat with the same task and compare the results.

For the NX output, select AO throughout the chain. Start with [Task Reference AO](../functions/hardware/daq/task/ao.md), [Scale](../functions/hardware/daq/scale/ao.md), [Timing](../functions/hardware/daq/timing/ao.md), [Trigger](../functions/hardware/daq/trigger/ao.md) and [Start](../functions/hardware/daq/start/ao.md). Wire 5.0 bar to [Write AO](../functions/hardware/daq/write/ao.md). Finish with [Stop](../functions/hardware/daq/stop/ao.md) and [Clear](../functions/hardware/daq/clear/ao.md). The trigger signal is separate from the command.

## Interpret the clock and trigger

The clock modes are 0 on demand, 1 finite and 2 continuous. Set a rate from 1 to 1,000 Hz and a count from 1 to 4,096 for clocked acquisition. At 250 Hz each virtual step spans 4 ms. A finite count of 64 records 64 valid points, including the first accepted sample.

Trigger modes are 0 immediate, 1 rising threshold, 2 falling threshold, 3 rising digital edge and 4 falling digital edge. A threshold of 12 is in **mA** here. The first observation establishes the baseline. A rising trigger requires a previous value below the threshold and a new value at or above it. Reverse the comparison for a falling trigger.

## Compare the indicators

These results come from saved and reopened virtual PC projects in Studio 0.0.12.362. They use the default virtual signals for each profile.

| Device and mode | First valid point | Last point | Done |
| --- | --- | --- | --- |
| Pi 5 AI, rising at 12 mA, finite | 12 ms · 12 mA · 5 bar | 264 ms · 10.7514 mA · 4.21964 bar | Yes, 64 samples |
| NX AO, falling at 12 mA, finite | 76 ms · 5 bar · 12 mA | 328 ms · 5 bar · 12 mA | Yes, 64 samples |
| Nano AI, digital rising, continuous | 20 ms · 14.4492 mA · 6.53073 bar | 784 ms · 13.2486 mA · 5.78036 bar | No, stopped after two blocks of 96 |

If a previously working Run is refused, check the task direction and the current configuration. A change from 250 to 200 Hz can preserve the task identity while invalidating a prepared selection. Review the new settings before selecting again.
