# Run in a browser with WebAssembly

Use **Browser (WebAssembly)** when you want to test a supported program in a browser or create a standalone HTML file. The editor remains the source of the diagram. Keep the saved `.frog` and any project dependencies.

## Make a small comparison

1. Install **WebAssembly** in [Hub](hub.md) and open [Add with two inputs](../examples/numeric.add.arity_2.md). Save a working copy.
2. Run on the PC with the supplied values. Check the result is 3. If you want interactive input, replace the two constants with numeric controls and connect them to the same ports.
3. Open the arrow next to **Run** and choose **Browser (WebAssembly)**. Start Run. Allow the local browser page to open. Compare the output with the PC result.
4. For the interactive copy, set the controls to 12 and 3. Check for 15. Use Stop in Studio to end the hosted session before editing.
5. With Browser selected, choose **Build**, select a fresh `.html` destination and let the export finish. Open that saved file separately. Repeat the check after moving the file to another directory.

![Operate menu showing Build HTML](../../assets/screenshots/vm/build-html.png)

*Windows VM · Studio 0.0.12.227. With the browser target selected, look for Build HTML under Operate. Open the exported page separately to test it.*

## Understand what you tested

| Action | Check |
| --- | --- |
| PC Run | Baseline dataflow, types and expected value |
| Browser Run | Browser admission, startup and interaction with the running session |
| HTML Build | A separately opened output using the saved program and supported browser features |

A PC provider, a native DLL or an external device may be unavailable to a browser. Review the first reported object and its dependencies. Try the small example again before adding the rejected branch. If a browser blocks a file operation, inspect the browser's own file permissions. Do not grant unrelated access.

After editing, export again. A cached compiler step can shorten this process. It does not update an HTML file you previously copied elsewhere.

See also [target selection](targets.md) and [Windows Build](../interface/build.md).
