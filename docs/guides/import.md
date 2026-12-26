# Import a LabVIEW VI or an ONNX model

Start with a working copy of the source and one input whose result you already know. Studio analyzes the file before opening a new diagram. **Compatible** means the importer can prepare the conversion. Check the resulting program on your intended execution target before relying on its outputs.

| Source | Install in [Graiphic Hub](hub.md) | Choose in Studio | Keep with the source |
| --- | --- | --- | --- |
| LabVIEW `.vi` | **LabVIEW Importer** | **File → Import → LabVIEW...** | Referenced subVIs, type definitions and classes in their original relative locations |
| ONNX `.onnx` | **ONNX Importer** | **File → Import → ONNX...** | All external weight files and the model’s input preparation instructions |

If the command is missing from **File → Import**, open Hub, select the required importer, review the plan and click **Apply**. Reopen Studio after installation if prompted. The Hub edition’s LabVIEW file picker accepts individual VI files. If you have a project, identify its entry VI and keep its dependencies together.

![Studio File menu with Import open on ONNX, LabVIEW and Snippet PNG](../../assets/screenshots/vm/import-menu.png)

*Windows VM · Studio 0.0.12.227. The File menu lists the two importers alongside Snippet PNG.*

## Import a LabVIEW VI

1. Select the VI and read the **Import LabVIEW** window. Use **Change file...** to select another copy. Wait for the analysis to finish.
2. Read the verdict. If Studio identifies a diagram object, use its name, location and surrounding structure to find it in the source VI. **Technical details** shows the underlying report. Choose **Import summary** to return.
3. Choose the action that matches the verdict below. Use **Save report...** to keep a text copy of the analysis. **Show in folder** locates the saved report.

| Verdict | Next step |
| --- | --- |
| **Compatible** | Choose **Import**. Inspect the Front Panel and Block Diagram before running. |
| **Editing only · Run and Build blocked** | Choose **Import for editing** if you need to inspect the proposed diagram. Execution and Build remain unavailable for this conversion. Keep the report with the saved copy. |
| **Import blocked** | Both import actions can be unavailable. Start with the first named object or unresolved dependency. Restore missing files or adapt an unsupported operation in a separate VI, verify the change in LabVIEW and analyze the revised copy. |
| **Analysis failed** | Check that the selected file is readable and contains an editable diagram. If the file changed during analysis, select the current copy and try again. |

### Compare one known result

![Front Panel of an imported VI showing the complex value 3 minus 4i](../../assets/screenshots/vm/vi-result.png)

*Windows VM · Studio 0.0.12.227. This separate complex-number example preserves both parts of the input. Verify the sign of the imaginary component as well as the real value.*

### Check an event-driven calculator

For a calculator with a numeric keypad, compare the initial display, control labels and button actions. On the Block Diagram follow the [While Loop](../functions/structures/while_loop.md), its shift registers, the [Event Structure](../functions/structures/event_structure.md) and each [Case Structure](../functions/structures/case_structure.md). Verify what happens to the display and the error cluster on each branch.

1. Choose **Run** and press **2**, **+**, **3**, **=**. Expect 5. A program waiting for the next button event can remain active with a stationary display.
2. Use the calculator’s own stop control. Save the converted document under a new `.frog` name, close it, reopen it and run again.
3. Try **7 × 8 =** and then a repeated-key calculation such as **11 + 1 =**. Check the displayed results and make sure the application can still stop.

In the `calculate.vi` check with Studio `0.0.12.333`, these calculations produced 5, 56 and 12. The **CE** branch in that particular VI sent an empty expression for evaluation. Studio reported error 7301 and exited the loop after **Continue**. Check the state selected by the clear button before changing the imported formula. This behavior depends on the source diagram.

To explore an event without a VI, open [Handle an immediate timeout](../examples/structure.event.timeout_zero.md). Its zero timeout allows the example to finish without a button press.

## Import an ONNX model

1. Keep the model and its original weights together. An external weight path must be relative to the model folder and resolve inside it. If the model refers to `weights/layer.bin`, retain that subfolder. An absolute path or a path containing `..` can block import.
2. Select the model and wait for **Analysis in progress** to finish. In **Import ONNX**, review **IR**, **Opset ai.onnx** and **Operations**. Compare every name, type and shape in **Inputs** and **Outputs** with the model you exported. **Scalar** means a value with no axes. A one-element vector has one axis.
3. Expand **Technical details** to inspect warnings or the first rejected operation. **Copy report** copies the analysis for comparison. Check the report for local paths and model information before sharing it.
4. When **Compatible** appears, click **Import**. If the model or any external weights change before confirmation, choose **Analyze again** and review the new report.
5. Inspect the editable operations and typed wires. Save the `.frog` and keep any generated `.frogdata` files in their relative locations. When moving the program, copy the complete output folder and reopen the saved document from its new location.

### Check a one-operation model

![Import ONNX showing one operation and a scalar INT64 result](../../assets/screenshots/vm/onnx-analysis.png)

*Windows VM · Studio 0.0.12.227. This model has no inputs. Check the declared scalar output, import it and run the diagram.*

![The imported ONNX model returns 17](../../assets/screenshots/vm/onnx-result.png)

*Same Windows VM and version. The scalar result is 17. On a model with inputs, set each input explicitly before comparing outputs.*

### Check shapes before comparing numbers

Use the same sample, element type, axis order and normalization as in the original model. For an image model, confirm batch size, channel order and pixel range. A tensor shaped `[1, 3, 224, 224]` has a different layout from `[1, 224, 224, 3]`. [Transpose](../functions/array/tensor/transpose.md) reorders axes. [Reshape](../functions/array/tensor/reshape.md) preserves flattened element order.

Choose **Run** on the PC. Match outputs by name, compare their shapes, then compare values using the model’s expected precision. Repeat after reopening the saved copy. For a smaller exercise, the [Tensor examples](../examples/tensor.md) include a two-part [Split](../functions/array/tensor/split.md). With input `[1, 2]`, the example wires only the second output to the indicator, which should display `[2]`.

| What the report or diagram shows | What to check |
| --- | --- |
| **Operators outside the supported profile** | Find the named operator, domain and opset in **Technical details**. If possible, export an equivalent supported operation from the original model and compare its predictions before importing again. |
| **Tensor types outside the supported profile** | Check both model inputs and stored weights. Review any [Cast](../functions/array/tensor/cast.md) or quantization step against the source model’s required precision. |
| An intermediate rank was recomputed | Follow the producer and its consumers. Confirm that the inferred shape is consistent with the element count and all downstream outputs. |
| A shape conflict blocks import | Check whether a scalar, an unknown dimension or a zero-length axis was exported. Check which rule applies to zero in [Reshape](../functions/array/tensor/reshape.md) or [Reshape with literal zeros](../functions/array/tensor/reshape-literal-zero.md). Correct the source metadata and analyze again. |
| An older compact graph opens unchanged | Reimport the original ONNX model and its weights to obtain an editable operator graph. Save it separately and compare both outputs. |

For example, the SAM-2 vision encoder checked in Studio `0.0.11.928` declared two intermediate [Conv](../functions/array/tensor/conv.md) results as scalars. The importer could verify shapes `[1, 32, 256, 256]` and `[1, 64, 128, 128]` against the downstream reshapes. It reported two warnings. The check covered the encoder’s three outputs. A different graph can still be blocked if the shapes are ambiguous or a declared input, output or weight conflicts.

## Before deploying

Keep the original file, the conversion report and the saved program together. Record the input values and expected outputs used for comparison. If you change the [execution target](targets.md), repeat the check on that target. A successful PC run establishes the behavior of that particular program and input on the PC.
