---
title: Dropdown Pins in Blueprint
date: 2026-12-12
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - K2Node
  - UX
---

# No More Typing Names Into Pins

A `Name` pin accepts anything. That is exactly the problem.

Equipment slots, item categories, widget commands, modal types, JSON definitions: they all used to be text that had to match a config somewhere else. One typo and nothing happens. No error, no warning, just a feature that quietly doesn't work.

So these pins became dropdowns.

<!-- more -->

---

## How a pin becomes a dropdown

The plugin registers one **pin factory**. Every time Blueprint draws a pin, the factory gets a chance to replace its widget.

It only acts on these nodes:

- the Mountea call node (see the previous post),
- JSON - Construct Object From Definition,
- JSON - Break Object By Definition,
- Switch On Modal Type.

Every other pin in your project is left alone.

On the call node, the function's metadata decides which pin gets which dropdown.

---

## The six selectors

| Selector | Options come from | Refreshes |
|---|---|---|
| **Command** | Widget commands in the Global UI Config | When the node is rebuilt |
| **Modal Type** | "none" plus modal types in the Global UI Config | When the node is rebuilt |
| **Modal Row** | "none" plus row names from every modals data table in the Global UI Config | Every time the dropdown opens |
| **JSON Definition** | "none" plus definition keys in the Global Config | Every time the dropdown opens |
| **Inventory Category** | Allowed categories in your inventory settings | Every time the dropdown opens |
| **Equipment Slot** | See below | When the node is rebuilt |

All of them behave the same way:

- The dropdown hides when you connect a wire. A wire wins.
- Changing the value can be undone.
- An empty pin gets the first option as its default.

---

## Equipment slots: context matters

The slot selector is the clever one. It looks for slots in this order:

1. The Blueprint you are editing, if it is an attachment container itself.
2. An attachment container component inside that Blueprint.
3. The allowed slots in the Equipment settings config.

So inside a character Blueprint you see that character's slots, not every slot in the project.

The list can also be filtered by item type. A function marks this with `MounteaAllowedItemType`, or `MounteaAllowedItemType_<PinName>` for one pin only.

---

## Categories: parent and child

Category pins can work in pairs:

- `MounteaInventoryParentCategoryPin` names the parent pin. It lists categories that have subcategories.
- `MounteaInventoryCategoryPin` names the child pin. It lists the subcategories of whatever the parent pin holds.

This pairing works on String pins. Gameplay Tag category pins get a flat list of allowed category tags instead.

---

## The metadata behind it

| Key | Pin it applies to |
|---|---|
| `MounteaCommand` | a pin named `Command` |
| `MounteaEquipmentSlot` | pins named `SlotName`, `SlotId` or `TargetSlotId` |
| `MounteaInventoryCategoryPin` / `MounteaInventoryParentCategoryPin` | the pin named in the value |
| `MounteaJsonDefinition` + `MounteaJsonDefinitionPin` | default pin `DefinitionKey` |
| `MounteaModalType` + `MounteaModalTypePin` | default pin `ModalType` |
| `MounteaModalRow` + `MounteaModalRowPin` | default pin `Key` |

---

## Gotchas

- **Pin names matter.** A command dropdown only appears on a pin called `Command`. Rename the parameter and the dropdown disappears.
- **No search box.** Long lists are a scroll.
- **Stale values stay.** If you rename a category in the config, old nodes still show the old text. Nothing flags it yet, so check after renaming config entries.
- **Some lists only refresh when the node is rebuilt.** If a new command doesn't appear, right-click the node and choose Refresh Node.

---

If you actually read all of this: thanks.
More updates soon.
