---
tags:
  - tutorial
  - inventory
  - input
  - blueprints
---

# UI Input and the Shared HUD

A player walks up to a lootable corpse. The loot window opens while Inventory is closed. How does the player know when to switch input mode, and what happens when they press **Enter**?

The **Shared HUD** tells the local player when the first interactive screen opens and the last one closes. The **Player Controller or Pawn** decides how to respond. The **wrapper widget** translates key, stick and mouse events into actions and sends them to the appropriate widget.

In the example project, start in `BP_InventoryPlayer` for the Enhanced Input action `IA_OpenCloseInventory`. For keys pressed inside the UI, follow the UMG events in `WBP_V3_Wrapper`. An overlap can open Loot without triggering the inventory action at all.

## Configure interactive screens

Open the **Global UI Config** assigned in [Inventory & Equipment Settings](../Configuration/FirstSteps.md). The V3 example uses `DA_V3_GlobalUI`.

Under **Default Values**, click **Setup Default Interactive Widget States** and save the asset. Check **Wrapper → Interactive Widget States** for these entries.

| Widget state | When to register it |
| --- | --- |
| `Mountea_Inventory.WidgetState.Inventory` | The inventory screen opens. |
| `Mountea_Inventory.WidgetState.Crafting` | The crafting screen opens. |
| `Mountea_Inventory.WidgetState.Modal` | The wrapper displays a root modal, such as Loot. |

The button adds missing registered tags and keeps custom entries. It skips unregistered tags and logs a warning. You can remove a default after setup. Loading the asset leaves your selection intact.

The Shared HUD uses **exact matches**. For example, tracking only `Mountea_Inventory.WidgetState.Inventory.Items` leaves the Inventory state inactive. An empty list leaves the HUD inactive too. Keep always-visible elements such as the wrapper and its header out of the list.

## Bind the local player

Choose one place to handle input mode, usually the local Player Controller. A locally controlled Pawn also works. In multiplayer, use the controller or possessed Pawn for **that local player** as the context.

1. Once the local player is available, call **Get Inventory & Equipment Shared HUD Subsystem**. Keep the result for binding and cleanup.
2. If your project has no wrapper yet, call **Create Wrapper Widget** on the Shared HUD. On success, use **Get Wrapper Widget** and add it to the player's screen. Create it once per local player.
3. Call **Bind On Active Widget State Changed** with the Shared HUD as **Target**. Drag from **Binding** to create a matching event. For example, name it `On Wrapper State Changed`.
4. On a successful bind, pass the node's **Is Active** output to your input mode logic. Route the event's **Is Active** parameter to that same logic. Binding returns the current value without firing the event, even when Loot was already open.
5. On **End Play**, or before a Pawn gives up control, call **Unbind From Active Widget State Changed** with the same HUD and event.

For a mouse-driven game, the **true** branch might use **Set Input Mode Game And UI** and show the cursor. On **false**, restore your game's input mode and cursor settings. If another menu can still be open, check it before returning to gameplay.

!!! tip "Migrating from Inventory UI events"
    Keep the [screen events](InventoryUIComponent.md#screen-events-and-player-input) that tell the wrapper to open or close Inventory and Crafting. Move the input mode and cursor changes to the shared handler. Otherwise closing one screen can return control to gameplay while another screen is still open.

## What happens when windows overlap?

The Shared HUD tracks a set of widget state tags. After each change, `OnWidgetStateChanged` checks whether **at least one** tracked tag is in Interactive Widget States. It broadcasts `OnActiveWidgetStateChanged` only when that answer changes.

```mermaid
%%{init: {
    "sequence": {"mirrorActors": false, "width": 108, "actorMargin": 35, "diagramMarginX": 12},
    "themeVariables": {
        "actorTextColor": "#f2fbff", "actorLineColor": "#6a9ca5",
        "signalTextColor": "#e1faff", "signalColor": "#95d4e2",
        "noteBkgColor": "#29334a", "noteBorderColor": "#8497ba", "noteTextColor": "#f2fbff"
    },
    "themeCSS": "rect.actor { fill: #123b46 !important; stroke: #52d5e0 !important; }"
}}%%
sequenceDiagram
    participant W as Wrapper
    participant H as Shared HUD
    participant P as Player
    W->>H: Add Inventory
    H->>P: Is Active = true
    W->>H: Add Modal
    Note over W,H: Open and close the slider
    W->>H: Remove Modal
    Note over H,P: Inventory stays open
    W->>H: Remove Inventory
    H->>P: Is Active = false
```

If the player opens Loot directly from the world, registering **Modal** sends **true**. Dismissing Loot then sends **false**. The quantity slider belongs to its parent modal and needs no separate HUD tag.

### Register a custom screen

In your wrapper, use **Get Widget Tag** on the screen and pass the result to **Add Widget State Tag** on the Shared HUD after the screen opens successfully. Call **Remove Widget State Tag** with the same tag on every close path, including cancellation.

For example, listing Crafting in **Interactive Widget States** makes it eligible. Your wrapper still needs to register the Crafting tag when it displays that screen. Use **Get Widget States** to check what the wrapper actually registered.

- **Get Widget States** includes passive UI. **Has Any Widget States** can be true while the interactive flag is false.
- **Append Widget State Tags** adds several tags at once. **Set Widget States** replaces the whole set. When swapping screens, preserve unrelated tags and apply the final set in one call to avoid briefly switching back to gameplay.
- **Clear Widget State Tags** resets the whole HUD. Reserve it for teardown. Adding a tag twice still creates only one entry.

## How a key reaches a widget

A **widget state** describes what is open. An **input tag** describes what the player wants to do. In **Global UI Config → Inputs → Action Mappings for UI**, a mapping pairs an **Action Tag** with physical **Keys**. Its **Blacklisted Widget States** block that mapping when any listed state is present.

In V3, **Enter** appears in both `Mountea_Inventory.Input.Global.Confirm` and `Mountea_Inventory.Input.InputAction.Action01`. The item shortcut blacklists the Modal state. With Loot open, only Confirm passes the lookup for that key.

```mermaid
flowchart TD
    Key["Press Enter"] --> Lookup["Find UI Input Mappings"]
    States["Modal is active"] --> Lookup
    Lookup -->|Action01| Blocked["Blocked by Modal"]
    Lookup -->|Confirm| Child{"Slider open?"}
    Child -->|Yes| Slider["Confirm quantity"]
    Child -->|No| Loot["Take selected item"]
    classDef action fill:#123b46,stroke:#52d5e0,color:#f2fbff
    classDef skipped fill:#302e38,stroke:#aca6bc,color:#e7e2ee,stroke-dasharray:4 3
    class Slider,Loot action
    class Blocked skipped
```

To follow the graph in `WBP_V3_Wrapper`, start with the event for your device.

| UMG event | Blueprint lookup | Value to forward |
| --- | --- | --- |
| On Key Down | Find UI Input Mappings (Key Event) | Button press |
| On Analog Value Changed | Find UI Input Mappings (Analog Event) | Analog value |
| On Mouse Wheel | Find UI Input Mappings (Mouse Event) | Wheel delta, mapped through `MouseWheelAxis` |

1. Pass the event, **Get Widget States** and **Action Mappings for UI** to the lookup. An empty state container skips blacklist filtering.
2. The plural **Mappings** nodes return every eligible match in descending priority. The singular **Mapping** nodes return one highest-priority match. V3 loops over the plural result.
3. For each match, forward **Action Tag**, **Widget Input Payload** and **Delta Time** to **Consume UI Input** on the wrapper. V3 returns **Handled** for a matching event and **Unhandled** when no mapping matches.
4. The wrapper sends input to the open modal first. A modal with a child forwards input to that child, down to the deepest open window. Without a modal, the wrapper routes item shortcuts to the footer and navigation to the active screen.
5. In the receiving widget, connect **Input Tag** to [Switch on Widget Input Tag](../K2Nodes/K2Node_SwitchOnInputTag.md) and implement the cases the widget supports.

## Test the setup

Open Loot with Inventory closed. Press **Enter** on a stack with multiple items, then press **Escape** once to cancel the slider. Loot should still accept input. Press **Escape** again to close Loot. A breakpoint on the player's bound event should fire exactly twice, once on opening Loot and once on closing it.

If the event fires but a key does nothing, check whether the wrapper receives **On Key Down**, then inspect **Out Mappings** and the receiving widget's switch pins. If the event never fires, compare **Get Widget States** with **Interactive Widget States** for the same local player.
