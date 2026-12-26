# Versions and verification

The reference follows the Studio authoring catalogue. Use the version in the status bar and the installed modules in [Hub](hub.md) to identify what you can run.

## Read the screenshots

The following full-resolution PNGs were captured in a Windows virtual machine. They show the named installation. Device views use simulated equipment.

| Application | View | What to look for |
| --- | --- | --- |
| Studio 0.0.12.227 | [Run](https://graiphic.github.io/Graiphic-Studio/assets/screenshots/vm/studio-run.png) | Calculator inputs 12 and 3, result 15 |
| Studio 0.0.12.227 | [Tools](https://graiphic.github.io/Graiphic-Studio/assets/screenshots/vm/studio-tools.png) | Tools available in this installation |
| Studio 0.0.12.227 | [Import](import.md) | Import menu, complex VI result, ONNX analysis and result |
| Studio 0.0.12.227 | [Windows](../interface/build.md) · [WebAssembly](webassembly.md) | Operate menu for the selected target |
| Studio 0.0.12.271 | [Addition case](design.md) | Numeric and Boolean output paths in a reopened calculator |
| Studio 0.0.12.356 and Hub 0.3.0.35 | [Update notifications](hub.md) | System and extension counters, tooltips and review windows before approval |
| Studio 0.0.12.375 | [Compact panel and tooltip](hub.md) | Two update buttons on the calculator in dark and light themes at 125% Windows scaling |
| GS Installer 0.4.0.9 | [Existing installation](hub.md) | Read-only inventory while checking the catalogue on a PC with Studio 0.0.12.227 |
| GS Installer 0.4.0.9 and Hub 0.3.0.37 | [New installation](hub.md) | Catalogue check and installed versions in a test VM with Studio 0.0.12.369 |
| Hardware Manager 0.1.0.16 | [Empty device list](hardware-manager.md) | Starting a simulation with network discovery unavailable |
| Hub 0.3.0.22 | [Catalogue](https://graiphic.github.io/Graiphic-Studio/assets/screenshots/vm/hub.png) | Installed components, dependencies and pending changes |
| Hardware Manager 0.1.0.15 | [Pi](https://graiphic.github.io/Graiphic-Studio/assets/screenshots/vm/pi.png) · [NX](https://graiphic.github.io/Graiphic-Studio/assets/screenshots/vm/nx.png) · [Nano](https://graiphic.github.io/Graiphic-Studio/assets/screenshots/vm/nano.png) | Device selection and test views |

The [pressure example](analog.md) uses newer virtual task definitions and was run from a Windows development installation of Studio 0.0.12.362. The older VM images illustrate the device workflow only.

## Read the example results

The catalogue contains **1,189** downloadable examples. Some require companion files, a device or a provider. The example page tells you what to open, what to change and what to observe.

The [function reference](../functions/index.md) covers 1,393 operations and editor elements. Of these, **1,262** link to a downloadable diagram or project. The other 131 include 41 worked wiring examples, 7 numerical examples and 83 practice exercises. The reports for [seven additional board readings](raspberry-pi.md#inspect-a-virtual-board) cover Run and Highlight on a virtual Pi in Studio 0.0.11.288. The 0.0.12.370 reader translated all seven files. Some operations are specific to an object, an instance or a project.

The [Tensor Lab](../examples/tensor-lab.md) downloads add 191 standalone graphs covering 193 operations. The 0.0.12.369 Frontend translated all 191. For Sequence Empty, select the True branch before checking the output.

On the Windows CPU target, 164 graphs passed both native modes with their saved inputs. The package checker required a document icon, so the test copies included a catalogue icon. For AveragePool the expected value was calculated from the saved input and the complete padded window, before rounding. This result covers the calculation on the test copies.

The native reader rejected non-finite numeric controls before running IsInf, IsNaN, Cast and CastLike. [Tensor Lab](../examples/tensor-lab.md) includes four separate variants with finite values. All four passed both modes. These results cover finite inputs only. The remaining 23 graphs have translation checks only in this version.

For the Studio 0.0.12.369 Frontend, 1,182 of the 1,189 catalogue documents produced an intermediate program. That includes all 1,096 execution examples and 33 interactive examples. Seven documents stop earlier by design.

- The [pointer refusal](../examples/native_call.pointer_refused_scalar5.md) and [late cycle](../examples/structure.sequence.native.stacked_late_cycle.md) illustrate diagnostics.
- The [constrained](../examples/math.optimization.constrained.worked.md) and [global](../examples/math.optimization.global.worked.md) optimization templates need an objective function. The [nonlinear](../examples/math.fitting.nonlinear_curve_fit.worked.md), [constrained nonlinear](../examples/math.fitting.constrained_nonlinear_curve_fit.worked.md) and [interval](../examples/math.fitting.nonlinear_curve_fit_intervals.worked.md) templates need a model. Select the corresponding sub-FROG before attempting Run.

The same Frontend translated all 75 additional diagrams in [Tensor](../examples/tensor.md), [digital I/O](../examples/digital-io.md), [analog I/O](../examples/analog-io.md), [Windows UI](../examples/windows-ui.md) and [Orin wiring](../examples/orin.md). See the [class projects](../examples/class-method.md) separately. On your selected target, use Run to check actual values. A successful translation alone leaves the provider, any device bindings and the numerical result untested.

## Windows checks for 0.0.12.369

The automated checks cover **1,156 documents** in their original modes. Of the 33 interactive examples, another 17 were exercised using local simulations on working copies. That leaves **16** without a run result here. They are the pointer exercise and 15 Raspberry Pi exercises involving device access, information from a board or manual interaction.

| Expected behavior | Documents | Observed result |
| --- | ---: | --- |
| Native execution | 1,063 | The fast and debuggable modes each met 1,622 output expectations. |
| Simulation | 33 | The example runner returned the expected values. |
| Diagnostic | 7 | Both modes reported the expected refusal. |
| Abort | 3 | Both modes stopped as expected. |
| Persistence | 50 | Three native checks and 47 example runner checks passed, including the five templates. |

These tests used the Windows development build and local LLVM. Hardware examples used simulated devices where available. To reproduce a result, check the selected execution target and provider before comparing values.

## Interactive checklist

For the 16 file simulations, the runner set 18 path fields on disposable copies, checked the expected outputs and inspected the resulting files. The [counter](../examples/raspberry-pi.counter-autonomous.md) passed with saved inputs and four combinations of control values. These results cover the calculation and file operations in simulation. They do not establish device behavior or support for those file operations in native Run.

The simulations leave the 33 complete interactive workflows to be checked in Studio or on the target. The file exercises require a disposable folder and the simulation runner listed on each page. The pointer exercise requires an interactive desktop. For the Raspberry Pi examples, start with the virtual profile where supported. Check the target, hardware requirements and input mapping before using a device.

### File operations

- [CSV — write and read a spreadsheet](../examples/file.csv.write-read.md)
- [Read file position and size](../examples/file.readonly.inspection.md)
- [Truncate a new file to two bytes](../examples/file.reserve.write.truncate.md)
- [Copy a measurement file](../examples/file.copy.worked.md)
- [Move a working copy](../examples/file.move.worked.md)
- [Create a folder for measurements](../examples/file.create_folder.worked.md)
- [List TSV files](../examples/file.list_folder.worked.md)
- [Count files recursively](../examples/file.recursive_list.worked.md)
- [Read an XML measurement](../examples/file.read_xml.worked.md)
- [Write an XML measurement](../examples/file.write_xml.worked.md)
- [Read file permissions](../examples/file.get_permissions.worked.md)
- [Allow writes to a copy](../examples/file.set_permissions.worked.md)
- [Read file type and creator](../examples/file.get_type_creator.worked.md)
- [Check volume capacity](../examples/file.volume_info.worked.md)
- [Read three bytes into a buffer](../examples/file.binary_read_preallocated.worked.md)
- [Set sharing for an open file](../examples/file.deny_access.worked.md)

### Pointer feedback

- [Choose a pointer](../examples/dialog.cursor.set_cursor.interactive.md)

### Raspberry Pi

- [Run a standalone counter](../examples/raspberry-pi.counter-autonomous.md)
- [GPIO — Write and read back an output](../examples/raspberry-pi.gpio-read-back.md)
- [GPIO — Count button presses](../examples/raspberry-pi.gpio-edge-counter.md)
- [Stream — Queue one block](../examples/raspberry-pi.stream-queue.md)
- [Connected DAQ — Read stream statistics](../examples/raspberry-pi.daq-connected.md)
- [PC-to-Pi stream — Pause and resume](../examples/raspberry-pi.stream-pc-to-pi.md)
- [I2C — Read three bytes from a register](../examples/raspberry-pi.i2c-register.md)
- [SPI — Transfer three segments](../examples/raspberry-pi.spi-segments.md)
- [UART — Read a delimited frame](../examples/raspberry-pi.uart-frames.md)
- [PWM — Change the duty cycle](../examples/raspberry-pi.pwm-pulse.md)
- [I2C — Read a TMP117 temperature](../examples/raspberry-pi.i2c-temperature.md)
- [Acquisition — Read blocks from an ADS1115](../examples/raspberry-pi.daq-acquisition.md)
- [GPIO diagnostics — Handle an I/O failure](../examples/raspberry-pi.io-diagnostics.md)
- [Board health — Check supply voltage and temperatures](../examples/raspberry-pi.board-health.md)
- [GPIO — Blink an LED three times](../examples/raspberry-pi.led-blink.md)
- [Power and cooling — Check boot flags and fan speed](../examples/raspberry-pi.power-cooling.md)

## Report a different outcome

Keep a copy of the exact entry document and its required dependencies. Record the version, selected target, input values, first diagnostic and observed output. Where possible, try the same file after saving and reopening it. For a hardware task include the profile and direction. Remove private identifiers before sharing a report.

## Native library examples

Keep the example and its dependency in their original folders. For example, put the [signed 64-bit example](../examples/native_call.i64.exact_above_2pow53.md) in `Native/Connectivity/native_call.i64.exact_above_2pow53/main.frog` and the sample library in `Native/lib/frog-example-native-library.dll`. Run with the saved inputs. The result should be **9007199254740993** with error code **0**. Keep the result as an integer to preserve the last digit.

The [missing library example](../examples/native_call.missing_library.md) deliberately requests an unavailable file. Expect a return value of **0**, error status **true** and code **7603**. Leave the shared library in place for the other examples.

## Windows checks for 0.0.12.375

The Windows package validator checked **1,215 files** from the [published examples](https://github.com/Graiphic/Graiphic-Studio/tree/8dee935bbc5e595a7ef86de5743db233efce76c1/assets/examples), including the existing sample library. All nine library examples produced their expected outcomes in both fast and debug modes.

The full native check used local LLVM on the development PC. All **2,149 checks** passed, including 2,126 executions, 14 expected diagnostics, six expected stops and three save and reopen checks. The runs used the saved inputs. Interactive exercises, physical boards and GPU execution need separate checks.
