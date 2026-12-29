---
title: JSON and Property Nodes in the Graph
date: 2026-12-20
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - JSON
  - K2Node
---

# From Definition to Pins: How the JSON Nodes Work

The previous post was about describing a JSON shape. This one is about using it.

Four nodes work with Mountea JSON Objects. Two more read and write properties by name. All of them are custom K2 nodes, and most of the interesting work happens when you hit Compile.

<!-- more -->

---

## Construct Object From Definition

Pick a definition from the dropdown. The node creates one input pin per field, includes and all.

When the Blueprint compiles, the node expands into:

1. Create a JSON object from the definition.
2. Check that it is valid. If not, go to **Failed**.
3. Set each field with a typed setter. If any set fails, go to **Failed**.

Some fields are skipped instead of written:

- optional fields marked "omit if unset" that still hold their default,
- object, class and soft pins that are not connected and have no value.

Int pins start with the field's default value filled in.

---

## Break Object By Definition

The mirror image. Pick a definition and get one output pin per field.

It expands into:

1. Validate the object against the definition. If invalid, go to **Failed**.
2. Read each connected field with a typed getter.
3. Required fields that can't be read go to **Failed**.
4. Optional int fields with a non-zero default fall back to that default when missing.

Every failure inside the expansion is rewired to whatever you connected to **Failed**. You handle errors once.

---

## Lenient preview, strict compile

This is the design choice I am happiest with.

While you edit, the node is forgiving. If an include creates a duplicate field, you still get pins, named `Field_Name_2` and so on, and the node shows a warning tooltip explaining what's wrong.

When you compile, the rules get strict. Duplicates, circular includes and missing definitions become errors. The editor never blocks you mid-thought, but broken data never ships.

Other things to know:

- The definition must be picked from the dropdown. You can't wire a key into it, because the pins are generated from it.
- Changing the definition rebuilds the node. Links to pins that no longer exist are dropped, and links whose type changed are broken.
- Pin tooltips say whether a field is required or optional and which include it came from.

---

## Get and Set Field by Name

For dynamic cases, when there is no definition:

- **JSON - Get Field by Name**
- **JSON - Set Field by Name**

The Value pin is a wildcard. It takes the type of whatever you connect.

Supported types: int, int64, float, bool, string, name, text, byte, object, soft object, class, soft class, nested Mountea JSON objects, any struct (as a nested object), and arrays and sets of those.

Exec pins, other wildcards and maps are refused when you try to connect them. Set has **Then** and **Failed** outputs.

All four JSON nodes live under `Mountea|Inventory & Equipment|JSON`.

---

## Get and Set Property by Name

Two helper nodes read and write a property on any object by its name, using reflection. They live under `Mountea|Inventory & Equipment|Helpers`.

They are powerful, and the node says so itself: it carries a permanent warning to use it with caution.

The reason is in the tooltip. No getter or setter function is called. The value is read or written directly. Any logic the class runs when that value changes is skipped.

Use them for tools and debugging, not for gameplay rules.

---

## Gotchas

- **Unconnected field pins on Break are not read.** That's intended: you only pay for what you use.
- **Renaming a field breaks links** to its pin. Rebuild the node and reconnect.
- **Property by Name bypasses your setters.** Treat it as a scalpel.

---

If you actually read all of this: thanks.
More updates soon.
