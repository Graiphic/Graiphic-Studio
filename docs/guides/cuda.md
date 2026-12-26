# Run a calculation on NVIDIA CUDA

Use this target for a graph whose operations, numeric representations and shapes are supported by the installed GPU provider. You need the NVIDIA CUDA module, a compatible GPU and a working driver on the computer that runs the program.

## Establish a reference value

Install **NVIDIA CUDA** in [Hub](hub.md). Open the [two-input Add example](../examples/numeric.add.arity_2.md) and run it on the PC. The supplied operands give 3. For a floating-point check use two DBL controls, set them to 1.25 and 2.5, and verify 3.75. Save the document.

## Switch the execution target

1. Open the arrow next to Run. Choose the CUDA entry offered by your installation. Some builds label it **CUDA (experimental)**.
2. Check preparation diagnostics. If the editor requests a module repair, open Hub and repair the module before trying again.
3. Run and compare the result with your PC reference. Change one operand, run again and confirm that the indicator changes. Use Highlight separately to follow the selected branch and wire values.
4. If your project uses sub-FROGs, save the dependencies and repeat after reopening. A changed dependency can require a new preparation.
5. When using [Build](../interface/build.md), test the delivered directory on the intended GPU system. Verify that the program reports missing prerequisites clearly.

## Compare arrays and diagnostics

For an elementwise test use two equally shaped arrays of the same representation. With addition, `[1, 2, 3]` and `[10, 20, 30]` should give `[11, 22, 33]`. Test empty and mismatched shapes against the exact operator's contract. [Numeric Add](../functions/numeric/add.md) and [Tensor Add](../functions/numeric/add/onnx-multidirectional.md) have different shape rules.

| Observation | Next check |
| --- | --- |
| No CUDA target | Confirm the module is installed for this Studio version |
| `CUDA_ERROR_NO_DEVICE` | Check that a compatible GPU is exposed to the current process |
| Preparation rejected | Inspect the first unsupported operation, shape or representation |
| Different floating-point result | Compare the input precision and an explicit absolute or relative tolerance |
| Unexpected elapsed time | Measure preparation, first Run, repeated Run and data transfers separately |

An exported intermediate program or successful build alone cannot prove GPU execution. Record the device, target, result and a repeat Run. A virtual Jetson profile is a separate execution environment.
