---
title: Did I Just Rebuild CommonUI?
date: 2026-12-21
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - CommonUI
  - Input
  - Blueprints
---

# Did I Just Rebuild CommonUI?

Walk up to a lootable corpse, select a stack of five items and press **Enter**. A quantity slider opens.

Press **Escape**. You're back in the loot window.

Press **Escape** again. You're back in the game.

That's a fairly unremarkable interaction. The interesting bit is that **your inventory was closed the entire time**.

So why was I relying on the Inventory UI Component to tell the player when to switch input modes?

<!-- more -->

---

## The corpse that broke my assumption

When Inventory was the only screen I cared about, its **On UI Screen Opened** and **On UI Screen Closed** events were a perfectly reasonable place to show the cursor and change input mode.

Then I added looting. In the V3 example, walking into the corpse's trigger opens a modal through the Shared HUD. The corpse has an inventory. The player has an inventory. Neither of them needs to open the player's inventory screen.

And the quantity slider adds a lovely little complication. Closing it should change **who gets the next key press** while leaving **the player's input mode** alone.

Reading [Epic's CommonUI overview for Unreal Engine 5.6](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-advanced-multiplatform-user-interfaces-with-common-ui-for-unreal-engine?application_version=5.6), I recognised quite a few of the problems I'd just been working through. How much of CommonUI had I rebuilt?

## We already use CommonUI

For a start, our animated switcher extends `UCommonAnimatedSwitcher`. We ask `UCommonInputSubsystem` which input device is active. The development project also uses `UCommonGameViewportClient`.

**The part we rebuilt is input routing.** Both systems have to pick a widget for the next key press. They get there in different ways.

<pre class="mermaid"><code>flowchart TD
    Common["CommonUI"] --> Router["Action Router"]
    Router --> Tree["Active widget tree"]
    Tree --> Binding["Registered action binding"]
    Mountea["Mountea V3"] --> Wrapper["Wrapper receives a UMG event"]
    Wrapper --> Mapping["Filter mappings by widget state"]
    Mapping --> Target["Forward the input tag"]
    classDef common fill:#29334a,stroke:#9faedf,color:#f2fbff
    classDef mountea fill:#123b46,stroke:#52d5e0,color:#f2fbff
    class Common,Router,Tree,Binding common
    class Mountea,Wrapper,Mapping,Target mountea
</code></pre>

In CommonUI, **activatable widgets** form a hierarchy. The [Action Router](https://dev.epicgames.com/documentation/en-us/unreal-engine/commonui-input-technical-guide-for-unreal-engine?application_version=5.6) uses activation and drawing order to decide which tree gets a chance to handle input. A popup can take priority while the screen underneath stays active. Dismiss the popup and the lower screen can receive input again.

In Mountea, you can open `WBP_V3_Wrapper` and follow the wires. When a modal is open, the wrapper sends input to it first. Otherwise, item shortcuts go to the footer and navigation goes to the active screen.

The modal knows about its own child. If Loot has opened a quantity slider, the parent forwards input to the slider and stops there. The wrapper never needs to know what a quantity slider is.

---

## Two presses of Escape, one change of input mode

Here's the entire interaction from the player's point of view.

<pre class="mermaid"><code>%%{init: {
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
    W->>H: Add Modal
    H->>P: Is Active = true
    Note over W,H: Enter opens the slider
    Note over W,H: Escape closes the slider
    Note over H,P: Loot still needs input
    Note over W,H: Escape closes Loot
    W->>H: Remove Modal
    H->>P: Is Active = false
</code></pre>

The Shared HUD keeps a set of widget state tags for each local player. Whenever that set changes, it checks for an exact match against **Interactive Widget States** in the Global UI Config. In V3, Inventory, Crafting and Modal all count.

The player only hears about a change when the answer flips. In `BP_InventoryPlayer`, **Bind On Active Widget State Changed** connects that boolean to the input mode and cursor logic.

Now try the same thing with Inventory already open underneath Loot. **Neither press of Escape changes input mode.** Inventory still needs it.

That's also why I want the final decision in the player's Blueprint. If your game has a pause menu open, closing my inventory shouldn't take its cursor away.

## Where CommonUI does more

That boolean is enough to tell the player that *something* needs input. It can't tell you which of two open windows should get it, or which button had focus before you opened the second one.

CommonUI's [activatable widgets](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonActivatableWidget?application_version=5.6) can specify a desired input configuration and focus target. They can also remember where focus should return. In our loot window, the Blueprint knows which stack was selected and can restore that selection after the rows refresh. Remembering a stack and restoring gamepad focus to a widget are two different jobs.

You can see a similar difference in the footer. CommonUI's [Bound Action Bar](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-common-bound-action-bar-in-unreal-engine?application_version=5.6) can collect button hints from registered bindings. Our footer builds its list from the Scriptable Actions available for the selected item. Both can show a **Drop** prompt. Our starting point is the item and what the player can do with it.

Even the little button icon next to **Drop** involves a choice. CommonUI can pick the artwork from [Controller Data Assets](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?application_version=5.6) for the current platform and gamepad. In V3 we keep the prompt texture with the key in the UI mapping.

---

## The bit I'd borrow next

Open `DA_V3_GlobalUI` and look for **Enter** in **Action Mappings for UI**. You'll find it twice. Both tags start with `Mountea_Inventory.Input.`

| Action tag suffix | With Loot open |
| --- | --- |
| `Global.Confirm` | Reaches the modal. |
| <code style="word-break: normal">InputAction.<wbr>Action01</code> | Blocked by the Modal state. |

That's deliberate. You should be able to confirm a quantity without also triggering an action on the item behind the window.

But take the modal away and both mappings are eligible. The wrapper loops over the matches and calls **Consume UI Input** for each one.

Here's the funny part. **Consume UI Input returns `void`.**

Both mappings even have `bConsume` set to true. The current V3 loop doesn't use it. A widget can receive a key and do absolutely nothing with it, and the wrapper still returns **Handled** to UMG because it found a mapping.

CommonUI gives a binding the option to consume input and stop further processing. That's the idea I'd borrow first. I'd like a widget to be able to say *I used that action*, and for the wrapper to know when to stop. A modal would still need to block shortcuts belonging to the screen behind it.

## Would I rewrite the inventory around CommonUI?

I'd keep the current design for the inventory. You can build a screen in a regular Widget Blueprint, implement the generic widget interface and follow the input routing in one graph.

If I were building a game's entire menu system, with a pause screen, settings, rebinding dialogs and an inventory all sharing gamepad navigation, I'd give CommonUI ownership of those layers. The inventory could sit inside one of them.

For the corpse, I want one very simple guarantee. If I change my mind about taking three items and press Escape, **the loot window is still there**.

If you want to follow the wires yourself, the [UI Input and Shared HUD guide](https://mountea.tools/docs/AdvancedInventoryEquipmentSystem/UserInterface/UIInput/) walks through the V3 Blueprint setup.
