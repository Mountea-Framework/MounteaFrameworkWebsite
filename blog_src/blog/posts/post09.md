---
title: Details Panel and Viewport Customizations
date: 2026-12-20
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - Editor
  - UX
---

# The Small Editor Touches That Save the Most Clicks

You spend half your Unreal life in the Details panel. If a property is a text box where it should be a picker, you pay for it every day.

This post collects the Details panel and viewport customizations in the Inventory & Equipment System. None of them are big. Together they change how the plugin feels.

<!-- more -->

---

## Theme pickers with previews

UI themes in this system are data: palettes, paints, brushes, typography, control styles and group opacity, each stored as a named entry.

Widgets refer to those entries by name. A name typed by hand is a typo waiting to happen, so tagged name properties become a picker.

The picker shows a preview next to each entry:

- a color swatch for palette and paint entries,
- a rounded sample for brushes,
- "Aa" rendered in the actual font for typography,
- a percentage for group opacity.

**None** is always first. When you edit several objects at once, only entries they all share are offered.

It works in the Theme config and the Global UI Config. In the Global UI Config, entries come from the config's base theme.

---

## Must Implement, but deeper

Unreal's `MustImplement` metadata filters a class picker to classes that implement an interface.

That isn't enough here. In this system interfaces often live on **components**, not on the actor. An actor that is a valid pickup because of its pickup component would be filtered out.

So there is `MustImplementDeep`. A class passes if:

- it implements the interface itself, or
- one of its default components does.

Classes that fail are hidden from the picker.

The interesting part is unloaded Blueprints. Checking components means loading the class, and loading every Blueprint to fill one dropdown is a bad idea. So the picker first uses asset registry data to rule out classes that can't match. The rest load in the background in batches of 16, and the picker refreshes as matches arrive. The cache clears whenever a Blueprint compiles.

Right now it is used on the item template's spawn actor, which must be a pickup.

---

## Category icons in the theme

The Theme config gets a **Category Icons** section built from your project's categories and subcategories.

Each row shows:

- a 48 px preview,
- a texture picker,
- a status: "No texture", "Inherits category texture" or "Multiple values".

A subcategory without its own icon falls back to its parent's. Add a category in the settings and the section rebuilds itself.

---

## Where did this asset come from?

Imported item templates, recipes and loadouts remember the file they were imported from.

The Details panel shows that path under **Technical Data** as read-only text, with a folder button. The button opens the containing folder in your file explorer. It is disabled if the file no longer exists.

More on imports in a later post.

---

## Seeing attachment slots in the viewport

Attachment containers define slots: sockets or target components where equipment goes. In the Details panel those are just names.

The component visualizer draws them:

- one wire sphere per slot, the same size on screen at any distance,
- a distinct color per slot,
- a leader line and a label with the slot's display name.

It also draws **red warnings** in place: a missing socket, a missing target component (with the available names), or a fallback to the root component.

It shows when the actor is selected in the level, and always in the Blueprint editor preview. It is a visual check only; there's nothing to click.

---

## Gotchas

- **Theme pickers only work on tagged properties** in the two theme-aware configs.
- **The first time you open a Must Implement Deep picker**, matching Blueprints may appear after a moment while they load.
- **The visualizer hides in camera views**, so it won't clutter a cinematic.

---

If you actually read all of this: thanks.
More updates soon.
