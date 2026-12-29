# Switch on Widget Input Tag

Use **Switch on Widget Input Tag** inside a Widget Blueprint to handle actions such as **Confirm**, **Back** and **Take All**. The wrapper has already mapped the physical input to a Gameplay Tag. Enter and the bottom gamepad face button can therefore run the same Confirm branch.

<p align="center" width="100%" class="preview-container">
  <img class="preview" width="90%" alt="Switch on Widget Input Tag node with its configured action outputs" src="https://raw.githubusercontent.com/Mountea-Framework/MounteaInventoryEquipment/refs/heads/main/DocumentationResources/switchOnInputTag.webp">
</p>

## Connect the node

1. Implement **Mountea Inventory Generic Widget Interface** on your widget, or use a parent that already implements it.
2. Add the **Consume UI Input** event. Connect its execution output to **Switch on Widget Input Tag** and its **Input Tag** to **Selection**.
3. Select the switch. Under **Details → Pin Options → Pin Tags**, enable the actions this widget handles. Each enabled tag creates an execution pin.
4. Connect each pin to the corresponding widget logic. Read **Payload** from the original event for values such as wheel delta or stick movement.

The switch compares the full tag. The **Default** pin starts disabled. Enable **Has Default Pin** in **Pin Options** if the widget needs a fallback for unmatched tags.

## Example from the V3 loot window

Open `WBP_V3_ModalContent_Loot` and follow **Consume UI Input**. These bindings come from `DA_V3_GlobalUI`.

| Input | Selection | Result in Loot |
| --- | --- | --- |
| Enter, E or bottom gamepad face button | `Mountea_Inventory.Input.Global.Confirm` | Take the selected item or choose a quantity for a stack. |
| R | `Mountea_Inventory.Input.Loot.TakeAll` | Request **Take All** when the loot configuration allows it. |
| Escape or right gamepad face button | `Mountea_Inventory.Input.Global.Back` | Cancel the loot window. |

While the quantity slider is open, its modal receives input first. Pressing Escape cancels the slider and returns to Loot. The same key reaches the loot window on the next press.

## Add or change a binding

The node reads distinct **Action Tag** values from the assigned **Global UI Config → Inputs → Action Mappings for UI**. Changing the key for an existing action leaves its Blueprint branch intact.

To add a new action, choose a registered input tag in the mapping, assign its keys and save the config. Refresh the switch node, enable the new entry in **Pin Tags**, connect the case and compile the Blueprint.

!!! tip "The case exists but never runs"
    Set a breakpoint on **Consume UI Input**. Check the incoming tag and which widget received it. A mapping can be blocked by **Blacklisted Widget States**, or a child modal can be receiving the input. [Trace the input through the Shared HUD and wrapper](../UserInterface/UIInput.md#how-a-key-reaches-a-widget).
