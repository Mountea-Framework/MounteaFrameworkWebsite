---
title: Config-Driven Switch Nodes
date: 2026-12-16
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - K2Node
  - Blueprints
---

# Switch Nodes That Know Your Config

In an earlier post I wrote about losing hours to `CraeteWidget`. A typo in a string, compared against another string, failing silently.

Switch on String has the same problem. You type the cases by hand, and every case is a chance to get it wrong.

So the plugin ships three switch nodes that build their cases from your config.

<!-- more -->

---

## The three switches

| Node | Selection pin | Cases come from |
|---|---|---|
| **Switch On Modal Type** | String, with a dropdown | Modal types in the Global UI Config |
| **Switch on Widget Command** | String | Widget commands in the Global UI Config |
| **Switch on Widget Input Tag** | Gameplay Tag | Action tags in the Global UI Config's UI action mappings |

You find them in the action menu under **Flow Control > Switch**, next to the engine's own switches.

---

## How cases work

Each node has a list of cases in the Details panel. Every case has a checkbox: **visible on the node or not**.

- Cases from the config are added automatically when the node is rebuilt.
- Cases removed from the config are removed from the node.
- Cases you added by hand stay.
- Config cases can't be deleted from the node. Untick them instead.

That checkbox is the key part. A config with 40 widget commands doesn't give you a node with 40 output pins. You show only the ones this graph cares about.

---

## Small details

- **String switches are case-insensitive by default.** There is a toggle if you need exact matching.
- **Input tag cases show the tag's comment as the pin tooltip.** Write good tag comments and the node documents itself.
- **Modal Type gets a dropdown on its selection pin**, so even the input is picked, not typed.
- **Switch On Modal Type and Switch on Widget Command check for duplicate cases** when you compile.

---

## Gotchas

- **New config entries start hidden.** Add a widget command to the config, refresh the node, and... nothing. The case is there, unticked, in the Details panel. Tick it to get the pin.
- **Cases refresh when the node is rebuilt**, not live. Use Refresh Node after editing the config.
- **The input tag switch has no add-pin button.** Its cases always come from the config.

---

## Why not just use an enum?

Because the values belong to the project, not to the plugin.

An enum would freeze the list in C++. Here, your config defines the commands, modal types and input tags, and the nodes follow it. You get enum-like safety without recompiling anything.

---

If you actually read all of this: thanks.
More updates soon.
