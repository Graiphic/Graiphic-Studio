# Choose where a program runs

Start with a small, saved PC example. Check the selected target before interpreting a successful Run. For a project, choose the intended Run and member. A diagram that is valid for one provider can still require a different implementation on another.

![Studio Tools menu on the reference Windows virtual machine](../../assets/screenshots/vm/studio-tools.png)

*Windows VM · Studio 0.0.12.227. The available tools and targets depend on the installed modules.*

| I want to | Start here | Evidence to keep |
| --- | --- | --- |
| Edit and debug | [Run and Highlight](../interface/run-and-highlight.md) | Input values, wire path and results |
| Produce a desktop or console program | [Windows Build](../interface/build.md) | Result after closing Studio and moving the output folder |
| Run a web page | [WebAssembly](webassembly.md) | Browser Run and a separately opened HTML export |
| Use an NVIDIA GPU | [CUDA](cuda.md) | Device, shape, representation and numerical comparison |
| Work with input and output tasks | [Virtual DAQ](daq.md) | Task identity, reference chain, samples, errors and cleanup |
| Explore a board | [Raspberry Pi](raspberry-pi.md) or [Jetson](jetson.md) | Profile, module and provider actually used |

## Isolate a failure

First open the diagnostics at the earliest rejected node. Verify its type and required terminals in [Context Help](../interface/context-help.md). Look at the input values before interpreting a default zero or an empty string. A blocked Run can leave an indicator at its default value.

If the same graph succeeds only on the PC, identify the first operation rejected by the other target. If a module is missing, use [Hub](hub.md). If a dependency is rejected, check the project path, the called interface and the selected instance. After a successful change, save and reopen the same program and repeat the original comparison.
