# Function reference

Browse **1,393 operations and editor elements** in **19 families**. The reference also covers **106 palette folders**. In Studio, hover over a node and choose **Detailed Help** in Context Help to open its page.

Search by English or French name, connector, catalogue ID or saved alias. The reference includes legacy nodes that Studio can reopen but hides in the palette.

[Hardware Manager](../guides/hardware-manager.md) · [Virtual DAQ](../guides/daq.md) · [Raspberry Pi](../guides/raspberry-pi.md) · [Jetson Orin](../guides/jetson.md) · [Analog signals, scales and triggers](../guides/analog.md) · [CUDA](../guides/cuda.md) · [WebAssembly](../guides/webassembly.md)

## Choose a family

[Tensor palette](tensor/index.md) · [Call Parent Class Method](class/call_parent.md) · [Class Specifier Constant](application_control/class_specifier_constant.md)

Tensor groups bring together entries from Array, Numeric and Collection. Application Control also provides two editor commands. These shortcuts and commands are separate from the operation count.

| Family | Operations and editor elements | Folders |
| --- | --- | --- |
| [Application Control](applicationcontrol/index.md) | 5 | 0 |
| [Array](array/overview.md) | 282 | 4 |
| [Boolean](boolean/index.md) | 16 | 0 |
| [Cluster](cluster/index.md) | 11 | 1 |
| [Collection](collection/index.md) | 25 | 2 |
| [Comparison](comparison/index.md) | 19 | 0 |
| [Connectivity](connectivity/index.md) | 35 | 5 |
| [Dialog and User Interface](dialoguserinterface/index.md) | 19 | 3 |
| [Error](error/index.md) | 27 | 0 |
| [File](file/index.md) | 38 | 5 |
| [Hardware](hardware/index.md) | 181 | 32 |
| [Mathematics](mathematics/index.md) | 449 | 37 |
| [Numeric](numeric/index.md) | 121 | 5 |
| [Path](path/index.md) | 23 | 0 |
| [String](string/index.md) | 60 | 2 |
| [Structures](structures/index.md) | 16 | 3 |
| [Synchronization](synchronization/index.md) | 33 | 6 |
| [Timestamp](timestamp/index.md) | 8 | 0 |
| [Variant](variant/index.md) | 25 | 1 |

## Wiring and types

Connect the **required inputs**. A recommended or optional input may have a documented default. A preview type alone never specifies the unwired value. Use the **OUT** table to find the result you need. Output flags in the connector details do not by themselves require a downstream wire.

Studio determines some types and terminal names from the selected instance, the wiring or the configured fields. For structures, inspect the configured boundaries and tunnels. Constants and terminals expose editor-managed values.

## Examples and execution

The [example library](../examples/index.md) contains **1,189 documents** with direct links from **908 entries**. Each example identifies the document profile and its expected behavior. Check the selected target and provider before running. A graph may be editable even when a target cannot execute it.

## Provenance and notation

Each operation has a connector contract. The page uses the Studio description where available, then the family metadata or the contract description. French descriptions come from Studio. Function icons match the original palette artwork byte for byte.

The type expressions below keep the same notation as the connectors.

| Notation | Meaning |
| --- | --- |
| `T:` | Type constraint resolved during wiring |
| `array<...>` | Array with element type, rank or shape constraints |
| `cluster<...>` | Ordered fields of a cluster |
| `ref<...>` | Typed reference |
| `resolve:...` | Type determined by the selected instance or the graph |
| `unresolved:...` | Additional configuration or type information needed |
| `f64`, `i32`, `bool` | Double, signed 32-bit integer and Boolean |

NI references describe connector conventions. Check Studio's execution limits for each target and type.

[Machine-readable catalogue](catalog.json) · [Detailed Help routes](routes.json)
