# Design and review a FROG program

Begin with one sentence describing the input, output and stopping condition. Pick a representative case and a boundary case before placing the first node.

## Choose a structure

| Behavior | Design | Check |
| --- | --- | --- |
| One calculation or fixed conversion | Direct dataflow | Inputs reach the result along a visible path |
| One workflow with retries, branches or previous state | State machine | Each state defines a next step, failure path and exit |
| Work that must proceed while the UI receives new commands | Queued Message Handler | Queue ownership, payload, capacity, replies and shutdown are explicit |

A sub-FROG should own a coherent operation with named terminals. Keep shared state visible. For a queued design, capture inputs at the gesture, follow a message through its queue to its receiving case, and check Stop while idle, while busy and with pending work.

## Wire dependencies first

Arrange the main flow from left to right. Place constants near their consumers. Branch a wire only from a shared source. A crossing between separate wires conveys no value. Use a short right-angle crossing if it keeps the main connection direct. Reserve about six units of visible background between neighboring wires, including their outlines.

Wire the error chain through the operations whose order matters. Preserve the first failure and execute common cleanup. With [Build Error Cluster](../functions/error/build_cluster.md), inspect the message in `source` and use the call chain for context when available. Follow with [Display Error](../functions/error/display.md) or [Simple Error Handler](../functions/error/simple_handler.md).

For a timing test, route the first counter into the structure, put the wait in the first frame and take the second reading in the next frame. Carry both readings to the subtraction. A node drawn farther right with no data or structure dependency may execute independently.

## Trace a case through its tunnels

![Two orange DBL inputs feed Add inside the calculator’s Addition case](../../assets/screenshots/vm/calculator-diagram.png)

*Windows VM · Studio 0.0.12.271. Follow the orange wires from Nombre A and Nombre B to the [Add](../functions/numeric/add.md) node. Its result leaves the structure on the right. The green False constant clears the division-by-zero indicator for this case.*

In another case, check which operation replaces Add and where each output gets its value. When a previous warning appears to persist, inspect the Boolean output in every case before investigating the indicator.

## Inspect at 100% zoom

- Keep the main diagram and each sub-FROG within one screen where possible. If the height exceeds 130% of the usable diagram area, reorganize the layout or extract a coherent operation.
- Keep labels clear of terminals, junctions and borders. Put control labels on the left and indicator labels on the right where space permits. Keep a wired loop index visible.
- Align opposite tunnels for a direct, unobstructed crossing. Give feedback its own lane. Respect locked objects and the current selection when arranging.
- Review every case, frame and region. Compare bends, crossings and wire lengths with the saved baseline. After cleanup, a second pass should leave a settled layout unchanged.

## Prove the saved program

For example, connect one [Get Current Time](../functions/timestamp/get_current_time.md) output to a Timestamp indicator and to [Format Date/Time String](../functions/timestamp/format_date_time.md). Use `%Y-%m-%d %H:%M:%S`. Both outputs should represent the same instant. Try a fixed Timestamp first to isolate conversion from clock access. Run twice several seconds apart.

Save, close and reopen the actual entry point with its dependencies. Check the result and an invalid input. For a loop or event handler, check Stop and resource release. For a deployment, repeat on the selected [target](targets.md). Record the Studio version and what actually ran.
