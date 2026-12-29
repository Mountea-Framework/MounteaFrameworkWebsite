---
title: Importing and Exporting Items, Recipes and Loadouts
date: 2026-12-21
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - Import
  - Export
---

# From Inventory Manager to Unreal, and Back

Designing fifty items in Unreal's Details panel is nobody's idea of fun. Data design is easier in a tool made for it.

That tool is **Inventory Manager**, a web app for items, recipes and loadouts. The plugin imports what it exports, and exports in the same format.

This post covers how that works, and what it promises.

<!-- more -->

---

## The file formats

| Extension | Contains |
|---|---|
| `.mnteaitem` / `.mnteaitems` | One or many item templates |
| `.mntearecipe` / `.mntearecipes` | One or many recipes |
| `.mntealoadout` / `.mntealoadouts` | One or many loadouts |
| `.mnteainventory` | A whole workspace |

Every one of them is a ZIP:

- **A single file** holds one root JSON (`item.json`, `recipe.json` or `loadout.json`), the items it references, and the taxonomy it needs.
- **A bundle** is a ZIP of single files, each named by its GUID.
- **A workspace** is one flat ZIP with folders for items, recipes and loadouts.

Bundles are validated strictly. GUIDs must match file names, no entity appears twice, and an item bundled twice must be identical in both places.

---

## GUIDs, not names

Every item, recipe and loadout has a GUID. Imports match on it.

- **GUID already in the project?** The existing asset is updated in place.
- **New GUID?** A new asset is created, named after its display name with unsafe characters removed.

Rename an asset, move it to another folder, and reimporting still finds it.

---

## Importing

From the **Content Browser**: drag a file in, or use Import. The factory picks the right importer by extension.

From the **editor tabs**:

- **Template Editor > Import**: pick a file, then pick the target folder. Every file is validated before anything is written.
- **Recipes Editor > Import**: if you have unsaved recipes, you're asked to save first. Then pick the target folder.

Recipe imports check that:

- the crafting station resolves to a registered gameplay tag,
- every ingredient exists, either in the file or already in your project.

Loadout imports check that durability is a 0 to 1 fraction, quantities are whole numbers, random ranges make sense, and no two auto-equip entries target the same slot.

---

## The workspace import

A `.mnteainventory` file brings everything at once. It sorts assets into three folders under the target: `Items`, `Recipes` and `Loadouts`.

Order matters. Items import first, because recipes and loadouts reference them.

- **Items are all-or-nothing.** One bad item stops the import.
- **Recipes and loadouts are best-effort.** A broken one is skipped and logged, and the rest continue. Check the Output Log after a big import.

---

## Exporting

- **Item templates**: Template Editor > Export. The file name defaults to the display name.
- **Recipes**: Recipes Editor > Export. One recipe gives a `.mntearecipe`, several give a `.mntearecipes`. The result item and every ingredient are bundled, and duplicate ingredients are merged.
- **Loadouts**: right-click loadout assets in the Content Browser > **Export Loadout(s)...**

Recipe export checks for a valid GUID, a result item with a positive quantity, a finite crafting time and at least one ingredient.

A detail I enjoyed: every export is written to a temporary file first and then swapped into place. A failed export never leaves a half-written file behind.

---

## Reimporting

Every imported asset remembers its source file. You can see it in the Details panel.

The editor tabs use it. **Reimport All** re-reads the source of every item or recipe in the editor:

- If any of them have unsaved changes, you're warned they will be overwritten.
- A summary shows how many were reimported, skipped and failed.
- Assets without a recorded source are skipped.
- A workspace file works as a source too.

---

## Gotchas

- **Bundled items are not refreshed.** If a recipe file carries an item that already exists in your project, the existing item is reused as-is. Import the item file itself to update it.
- **Loadouts remember their source but have no reimport yet.** Import the file again; GUID matching updates the asset.
- **Not every field from Inventory Manager is used yet.** For example, recipe success chance and loadout behaviour settings are ignored for now.

---

If you actually read all of this: thanks.
More updates soon.
