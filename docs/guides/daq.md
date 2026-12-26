# Wire a DAQ task

A reference identifies an open task. The task or channel **selection** identifies a saved definition. A signal wire carries a measurement or command. Keep those three roles distinct.

This guide describes the DAQ palette with independent digital tasks and virtual analog support. If your installation only includes the earlier device test panels, check the Studio and Hardware Manager versions together in [Hub](hub.md).

[Download the digital I/O projects](../examples/digital-io.md) to compare a single reading with repeated acquisition. The [analog examples](../examples/analog-io.md) use the same task lifecycle.

## Pick the instance before wiring

Open **Hardware → DAQ**. Use the selector below the node to choose the instance. Its type determines which adjacent terminals are compatible. Choose the task direction first and inspect the resulting terminals in [Context Help](../interface/context-help.md).

| Direction | Reference | Data operation | Signal |
| --- | --- | --- | --- |
| DI | [Digital input](../functions/hardware/daq/task/di.md) | [Read level](../functions/hardware/daq/read/level.md) or [Read edges](../functions/hardware/daq/read/edges.md) | Boolean or U32 |
| DO | [Digital output](../functions/hardware/daq/task/do.md) | [Write line](../functions/hardware/daq/write/line.md) | Boolean |
| AI | [Analog input](../functions/hardware/daq/task/ai.md) | [Read](../functions/hardware/daq/read/ai.md) | DBL and sample status |
| AO | [Analog output](../functions/hardware/daq/task/ao.md) | [Write](../functions/hardware/daq/write/ao.md) | DBL and sample status |

## Build a digital input

1. In a saved PC project, place **Task Reference** and choose **DI**. Right-click its selection terminal to create a GHM task or channel constant for a fixed choice, or a control to make the choice on the Front Panel.
2. Open the selector. Choose a saved digital input. For an empty station on a version with digital task creation, choose a new virtual device, give it a distinct name, and create its input task. You can also prepare it in [Hardware Manager](hardware-manager.md).
3. Wire task out to task in through [Start](../functions/hardware/daq/start/di.md), **Read**, [Stop](../functions/hardware/daq/stop/di.md) and [Clear](../functions/hardware/daq/clear/di.md). Carry the error cluster in the same order. Create a Boolean indicator on the level output.
4. Save, select the project's PC Run for this member and press **Run**. Verify the level and the final error. Close and reopen the project and check that the same device and task are selected.
5. For repeated reads, keep Start outside the loop. Carry the reference and error across the loop boundary. End on a stop request or an error. Place Stop and Clear after the loop so the task is released on exit.

## Count two edges

Choose **Read edges** and replace the Boolean indicator with a U32 indicator. The output is the number of new rising edges since the preceding edge read. Add each delta to a running total initialized to zero. A level already high at Start counts as zero. Hold each state until at least one read occurs.

| Observed state | Initial high | Low | High | Low | High |
| --- | ---: | ---: | ---: | ---: | ---: |
| Accumulated count | 0 | 0 | 1 | 1 | 2 |

Reading the Boolean level and consuming edge deltas serve different purposes. A pulse between two samples can go unseen. Use an observed low plateau before each rise.

## Add an output

For a standalone DO task, create its reference and link [Start](../functions/hardware/daq/start/do.md), [Write](../functions/hardware/daq/write/line.md), [Stop](../functions/hardware/daq/stop/do.md) and [Clear](../functions/hardware/daq/clear/do.md). Wire a Boolean command. Check the error before interpreting the result. On the virtual device, expect the line to return low at cleanup.

If DI and DO participate in the same paired example, select the same device for both. After changing the instance, repair any incompatible data wire visibly. For a scaled measurement, continue with [Pressure and analog timing](analog.md).
