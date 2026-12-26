# Graiphic Studio

Build a front panel, wire a calculation and see what reaches each indicator. This guide follows the same program from the editor to the browser, a Windows executable or a hardware target.

- [First program](/docs/getting-started.md) — Place two controls, wire them and run the calculation.
- [Find a function](/docs/functions/index.md) — Browse the 19 palette families.
- [Open an example](/docs/examples/index.md) — Choose from 1,189 catalogue entries.

![The completed calculator example with the addition 12 + 3 = 15](../assets/screenshots/vm/studio-run.png)

*Windows VM · Studio 0.0.12.227. The calculator retained the result 15 after Run. [Recreate the calculation](/docs/examples/numeric.add.arity_2.md) with two operands.*

## Work in the editor

| Task | Guide |
| --- | --- |
| Start from a saved example | [Examples](/docs/examples/index.md) · [Tensor calculations](/docs/examples/tensor.md) · [Class methods](/docs/examples/class-method.md) |
| Create a user interface | [Front Panel](/docs/interface/front-panel.md) · [Widgets](/docs/widgets/index.md) · [Properties](/docs/interface/frog-properties.md) |
| Reuse existing work | [Projects, libraries and classes](/docs/guides/projects.md) · [Create and share a Functions palette](/docs/guides/functions-palettes.md) · [Import LabVIEW or ONNX](/docs/guides/import.md) |
| Find and wire a node | [Function Navigator](/docs/interface/function-navigator.md) · [Block Diagram](/docs/interface/block-diagram.md) · [Context Help](/docs/interface/context-help.md) |
| Inspect execution | [Run and Highlight](/docs/interface/run-and-highlight.md) · [Source](/docs/interface/source-view.md) · [Review checklist](/docs/guides/design.md) |
| Look up a type or member | [Type definitions](/docs/interface/type-definitions.md) · [Properties and methods](/docs/reference/object-members/index.md) |

## Install and deploy

Use [Graiphic Hub](/docs/guides/hub.md) to check versions, select modules and repair files. [Compare execution targets](/docs/guides/targets.md) before choosing [Windows Build](/docs/interface/build.md), [WebAssembly](/docs/guides/webassembly.md) or [NVIDIA CUDA](/docs/guides/cuda.md).

## Connect a virtual device

Start with [Hardware Manager](/docs/guides/hardware-manager.md). Choose [Raspberry Pi](/docs/guides/raspberry-pi.md) or [Jetson Orin](/docs/guides/jetson.md). First read a digital input and count two rising edges in [Virtual DAQ](/docs/guides/daq.md). Then [convert a pressure signal](/docs/guides/analog.md) using scaling, a sample clock and a trigger.

## Read the reference

Press **Ctrl+H** and hover over the function you are working with. **Detailed Help** opens its page on matching Studio builds. Search also accepts English and French titles, catalogue IDs, connector names and registered aliases.

The reference describes 1,393 operations and editor elements plus 106 folders. Each entry describes its own type and execution contract. Read the capability section before choosing a target. The newest DAQ and editor features can appear in the reference before they reach your installation.

See [versions and verification](/docs/guides/verification.md) for what was measured, and [the FROG document model](/docs/reference/document-model.md) for how a program is stored.
