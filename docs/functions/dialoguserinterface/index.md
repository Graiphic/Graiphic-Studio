# Dialog and User Interface functions

[All functions](../index.md)

This family contains 19 operations or editor elements and 3 palette folders. Open an entry to review its terminals, types and execution limits.

## Operations and editor elements

| Entry | Purpose |
| --- | --- |
| [Create Cursor From File](../dialog/cursor/create_cursor_from_file.md) | Load a .cur or .ani file with its hotspot. Returns a cursor reference for this Run. |
| [Create User Event](../dialog/events/create_user_event.md) | Creates a new source UserEvent&lt;T&gt; from the complete type of the data specimen. The specimen value is not emitted. Distinct calls create distinct identities even with the same label and schema. Arrays, cluster field identities, Enums and embedded reference metadata remain part of T. Resources are local to this application execution instance; a saved document contains only the declaration. |
| [Current FROG’s Menubar](../dialog/menu/current_frog_menubar.md) | Return the bar of this running FROG instance. |
| [Delete Menu Items](../dialog/menu/delete_menu_items.md) | Delete selected tags or consecutive children by index. With neither selector, remove all children. |
| [Destroy Cursor](../dialog/cursor/destroy_cursor.md) | Restore the panels using this custom cursor and release the cursor reference. |
| [Destroy User Event](../dialog/events/destroy_user_event.md) | Invalidates the user event source for future generation. Already published occurrences retain their exact schema and data until consumed, flushed or abandoned by Unregister. Does not globally flush or unregister consumers. Cleanup executes even with an incoming error and preserves that original error. There is no output user-event reference. |
| [Enable Menu Tracking](../dialog/menu/enable_menu_tracking.md) | Enable interaction by default, or suspend it until re-enabled. |
| [Flush Event Queue](../dialog/events/flush_event_queue.md) | Atomically removes eligible pending notifications while retaining the subscription. Returns the registration and a u32 removal count, never the removed payloads. Stops before a filter event. Time and keep-most-recent protections accumulate; the retained quantity is global across targeted queues. Unwired options differ from explicit zero. Static-queue inclusion requires the actual enclosing Event case and defaults according to that context. Ordinary Queue&lt;T&gt; references are incompatible. |
| [Generate User Event](../dialog/events/generate_user_event.md) | Publishes an immutable semantic snapshot of the supplied T to current subscribers, without recursively executing a consumer. Embedded references retain identity. Priority 0 is high and 1 is normal (default); equal-priority order is stable. Without a current registration, the emission is not retained for future subscribers. Returns the same UserEvent&lt;T&gt;. Invalid, foreign or destroyed references and incompatible data produce errors. |
| [Get Menu Item Info](../dialog/menu/get_menu_item_info.md) | Read the item and its immediate child tags. An empty tag reads the root. |
| [Get Menu Selection](../dialog/menu/get_menu_selection.md) | Wait up to 200 ms by default. A timeout of -1 waits until a selection or Stop. Block menu suspends tracking after delivery. |
| [Get Menu Shortcut Info](../dialog/menu/get_menu_shortcut_info.md) | Find the enabled action and its path for a keyboard shortcut. |
| [Insert Menu Items](../dialog/menu/insert_menu_items.md) | Insert names and optional tags at a zero-based index or before an item. A hyphen creates a separator. |
| [Register For Events](../dialog/events/register_for_events.md) | Creates a dynamic subscription, or updates the supplied registration without creating another queue. Each stable row associates a typed source with a compatible event from the common catalog. A UserEvent&lt;T&gt;, an EventRegistration&lt;S&gt; and the payload T are different values. Wire the resulting registration to the existing Event Structure and choose its Dynamic event case. Sharing the same registration between consumers shares its queue; create independent registrations for broadcast delivery. None, null and unwired inputs follow the documented FROG adapter contract, not a measured NI compatibility claim. |
| [Set Busy](../dialog/cursor/set_busy.md) | Show the wait cursor or the supplied cursor. Disable click? blocks panel controls by default. Stop remains available. Returns the previous cursor. |
| [Set Cursor](../dialog/cursor/set_cursor.md) | Select a Cursor enum item, wire a legacy U16 (0–11) or use a custom Reference&lt;frog.cursor&gt;. Leave target FROG free for the current panel or wire This FROG or another open FROG. Wire previous cursor back to restore it. |
| [Set Menu Item Info](../dialog/menu/set_menu_item_info.md) | Change only wired attributes of the selected user item. Its tag remains stable. |
| [Unregister For Events](../dialog/events/unregister_for_events.md) | Destroys this registration and discards its pending occurrences. Observed controls, user event sources and independent registrations remain intact. Cleanup executes even with an incoming error and preserves that original error. No valid registration is returned. Expired references are diagnosed and affected waits are cancelled explicitly. |
| [Unset Busy](../dialog/cursor/unset_busy.md) | Restore the automatic cursor and enable panel controls, even when error in contains an error. Pass the original error to error out. |

## Palette folders

| Entry | Purpose |
| --- | --- |
| [Cursor](../dialog/cursor.md) | Control the mouse pointer on a running Front Panel. |
| [Events](../dialog/events.md) | Typed event sources and dynamic subscriptions. Event Structure is another access to the existing structure. Independent registrations each receive a copy; sharing a registration shares one queue. Local Studio execution resources are not persisted as live handles. |
| [Menu](../dialog/menu.md) | Browse the Menu palette. |
