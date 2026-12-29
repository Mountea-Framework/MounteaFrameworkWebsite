---
title: JSON Definitions in the Editor
date: 2026-12-18
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - JSON
  - Editor
---

# Typed JSON Without a Parser: Defining the Shape First

Payloads are everywhere in this system. Item actions carry context. Modals receive a request and return a result. Widgets pass data around without knowing each other.

JSON is a good fit for that. It is flexible and it travels well.

It is also terrible at telling you what is inside.

So before any JSON object gets built, the project describes its shape. That description is a **JSON definition**.

<!-- more -->

---

## What a definition is

Definitions live in the **Global Config**, keyed by name.

A definition has:

- **Fields.** Each field has a name and a real Unreal pin type, the same type picker you use for Blueprint variables. No custom type enum.
- **Includes.** A definition can include other definitions by key and reuse their fields.

Each field also has a **Required** flag.

---

## Includes, done carefully

Includes let you compose shapes. A "Quantity Request" can include "Item Reference" instead of copying its fields.

How they resolve:

- Includes are resolved depth-first. Included fields come before the definition's own fields.
- If the same definition is reached through two paths, its fields count once.
- A circular include is an error.
- A field name that appears twice after resolving is an error when you compile.

---

## The Details panel editor

Definitions get a custom editor in the Details panel.

The header shows a summary: how many includes, how many fields. Hover it for the description.

Inside:

- **Add Field** opens a pin type picker filtered to what JSON can hold: int, int64, float, bool, string, name, text, byte, object, interface, soft object, class, soft class and structs. Single values, arrays and sets. Maps are not supported.
- **Add Include** offers the other definition keys. The tooltip previews the included definition's fields.
- Each field has a name box, a Required checkbox, move up/down buttons, and remove.
- A status icon warns about empty names and flags duplicate field names as errors.

A detail I enjoyed: moving a field swaps the array elements directly. Unreal's own array-move helper crashed for arrays nested inside map values, so the editor sidesteps it.

---

## Who uses this definition?

Deleting a definition that something still depends on is a quiet way to break a project. So there is a **dependency scanner**.

Start it with the **Recalculate Dependencies** button on the Global Config. It looks in two places at once:

- **Blueprints.** It loads every Blueprint and counts `DefinitionKey` pins whose value matches a key. This runs in small time slices so the editor stays responsive.
- **C++.** A background thread searches `.h` and `.cpp` files in the plugin and project `Source` folders for the key in quotes.

A progress notification shows what it is doing, with a Cancel button. Results are saved to `Saved/MounteaInventory/JsonDefinitionDependencies.json`, so they survive an editor restart.

Each definition then gets a **dependencies button**. Its tooltip shows the number of uses and the time of the last scan. Click it for a window that lists Blueprints grouped by folder, and C++ files with use counts. Click a Blueprint to open it.

---

## Deleting safely

When you delete a definition, the editor checks:

- other definitions that include it,
- usages found by the last scan.

If anything turns up, you get a dialog listing up to ten of them and asking whether to delete anyway.

---

## Gotchas

- **Run the scan before deleting.** The delete check uses the last scan's results. No scan means no Blueprint or C++ usages to warn about.
- **The scanner loads every Blueprint.** On a big project, start it when you can wait a bit.
- **Only typed-in keys are found.** A key built at runtime from other strings won't show up.

---

## Next

Definitions are only half the story. The next post covers the Blueprint nodes that turn them into pins.

---

If you actually read all of this: thanks.
More updates soon.
