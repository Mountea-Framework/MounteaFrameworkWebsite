---
title: Editor Tabs, Menus and Setup Defaults
date: 2026-12-21
authors:
  - DominikMorse
categories:
  - Inventory
tags:
  - Inventory
  - Editor
  - Tools
---

# A Map of Everything the Plugin Adds to the Editor

A plugin can be powerful and still feel lost in the editor. Settings in one place, configs in another, tools nowhere.

I wanted one starting point. This post is the map.

<!-- more -->

---

## The Mountea Framework button

Look at the Play toolbar. The **Mountea Framework** button opens a menu shared by all Mountea plugins. Inside is the **Mountea Advanced Inventory** submenu:

- **Tools**
    - Setup Defaults
    - Mountea Inventory Template Editor
    - Mountea Crafting Recipes Editor
- **Plugin Content**
    - Open Example Level
    - Open Plugin Folder
- **Settings**
    - Mountea Advanced Inventory Settings
    - Mountea Advanced Inventory Editor Settings
- **Configs**: Shared, Inventory, Equipment and Crafting, each with its config and UI config
- **Links**: Discord, documentation, YouTube

The config entries open the asset your project settings point to. If the asset can't be found, you get a message telling you so instead of nothing happening.

The shared menu also links the other Mountea tools: Inventory Manager, Dialoguer, Project Launcher and Unreal Builder.

---

## Setup Defaults

New project, empty settings, nothing works. That used to be the first experience.

**Setup Defaults** fixes it in one click:

1. **Settings.** It fills every empty settings slot with the plugin's default asset: the input mapping and seven config assets. Slots you already set are left alone.
2. **Player.** It finds your GameMode's default pawn. If the pawn is a Blueprint, it adds any missing components: Inventory, Inventory UI, Equipment, Crafting Participant, Crafting Participant UI and Loadout. Then it compiles the Blueprint.
3. **Report.** A window shows what was already there, what was added and what failed.

The settings step also runs quietly every time the editor starts, so a fresh checkout is never missing defaults.

Gotchas:

- A C++ pawn gets a warning and is left alone. Add the components in code.
- The pawn Blueprint is compiled but **not saved**. Save it yourself.
- Components created in C++ parent classes are not detected as present.

---

## Two editor tabs

Both tabs share one layout: a toolbar, a list on the left and a Details view on the right.

The toolbar has **New, Save, Save All**, **Import, Reimport All, Export**, **Close** and **Show Tutorial**.

### Inventory Template Editor

- Templates are grouped by category.
- Select several templates to edit them together.
- Unsaved and modified templates are highlighted.
- Rows have buttons to locate the asset, duplicate it or delete it.
- **New** creates an unsaved draft. The first save asks where to put it.
- Saving checks that the display name and category are set.

Search has a filter menu: match by name, GUID, category or rarity, show dirty or clean templates, and filter by category and rarity from your settings.

### Crafting Recipes Editor

- Recipes are grouped by their result item's category.
- Search matches name, group, station, path and GUID.
- **New** creates a draft that supports undo.
- **Save All** validates every modified recipe before writing anything.
- **Duplicate** gives the copy a new GUID.
- Closing the tab with unsaved recipes asks what to do.

---

## Help that lives in the editor

**Show Tutorial** opens a help overlay inside the tab: page buttons on the left, an embedded browser on the right.

The pages are local HTML files shipped with the plugin. Links inside them can open another help page, an external site, the settings, or a content folder.

A detail I enjoyed: the pages talk to the editor through console messages that start with `MIAE_LINK:`. No JavaScript bridge needed.

---

## Content Browser

- Mountea assets have their own category: **Mountea Inventory & Equipment**.
- Asset types have their own icons and thumbnails, drawn as SVG.
- Each asset type has a factory, so you can create it from the Add menu.

---

## Settings

Two pages under **Project Settings > Mountea Framework**:

- **Mountea Inventory System** for runtime settings,
- **Mountea Inventory System (Editor)** for editor preferences, such as showing button text in the editor toolbars.

---

If you actually read all of this: thanks.
More updates soon.
