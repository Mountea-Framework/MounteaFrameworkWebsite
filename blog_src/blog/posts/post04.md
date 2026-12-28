---
title: The Node That Replaces Call Function
date: 2026-12-12
draft: true
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - K2Node
  - Blueprints
---

# One Node to Call Them All: Why Inventory Functions Look Different in Blueprint

Open any Blueprint, type "inventory" into the action menu, and you get hundreds of functions.

Some read data. Some change state. Some bind delegates. Some only check whether something is allowed.

In stock Unreal they all look the same: a blue node with a title. You have to read the name, guess, and hope.

I didn't want people guessing. So every Mountea function in Blueprint goes through one custom node.

<!-- more -->

---

## The problem: every node looks the same

The Inventory & Equipment System exposes its API through interfaces and statics libraries. That is a lot of functions.

The questions I kept asking myself while building UI were always the same:

- Does this node change anything, or is it safe to call?
- Is it a getter I can use as a pure node?
- Is this the thing that binds an event, or the thing that fires it?

Names help. But names are easy to get wrong, and a tired brain reads what it expects.

---

## The idea: let the function say what it is

Every exposed function carries one **role marker** in its metadata:

| Marker | Meaning |
|---|---|
| `MounteaGetter` | Reads data or builds a payload |
| `MounteaSetter` | Changes state or runs something |
| `MounteaValidate` | Checks validity or permission |
| `MounteaBinding` | Binds or unbinds a delegate |
| `MounteaCommand` | Works with widget commands |
| `MounteaPayloadConstructor` | Builds a payload |
| `MounteaInternal` | Exists, but stays out of the menu |

A custom node, `K2Node_MounteaAdvancedInventoryCallFunction`, reads that marker and builds the node from it.

---

## What the marker changes

### Color and icon

Each role gets its own title color and corner icon:

- **Binding**: dark green
- **Validate**: amber
- **Setter**: purple
- **Getter**: navy

After a while you stop reading titles. You see purple and you know something is about to change.

### Purity

This one I like the most. The role decides whether the node is pure:

- **Getters are always pure.** No exec pins.
- **Setters and Bindings are always impure.** They always get exec pins.

That holds even if the C++ declaration says otherwise. A setter can never end up as a pure node that runs at a surprising time.

### Tooltip and subtitle

The tooltip gets a short paragraph explaining the role. The node subtitle tells you where the function comes from: "Source is" followed by the owning class.

### Search keywords

The node adds keywords to the action menu: the function's own keywords, its display name, its C++ name, and a word set for its role. Type "setter" or "validate" and you get exactly those functions.

---

## How it takes over from the stock node

The node does not add a second entry next to the normal Call Function node. It replaces it.

When the editor builds the action menu, the node:

1. Scans classes that belong to this plugin's modules: function libraries, interfaces and regular classes.
2. Keeps functions that have a role marker, are not `MounteaInternal`, and are not private.
3. Marks each kept function as internal-use for the stock node, so the stock node hides it.
4. Registers one menu entry per function for itself.

The result: one entry per function, always the Mountea version.

---

## Why bother

This is not about pretty colors.

It is about making the API readable at a glance:

- You can see intent without reading the C++.
- Getters can't run side effects at odd times.
- Search finds functions by what they do, not only by their name.

And for me, the rule is simple. Every new exposed function needs a role. If I can't pick one, the function is probably doing too much.

---

## Gotchas

- Only functions from this plugin get the treatment. Your own functions keep the stock node.
- A function without a role marker does not show up through this node at all.
- `MounteaInternal` functions still exist and can be called from C++. They just stay out of the Blueprint menu.

---

If you actually read all of this: thanks.
More updates soon.
