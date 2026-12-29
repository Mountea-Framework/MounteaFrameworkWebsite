---
tags:
- tutorial
- configuration
- inventory
- equipment
- authoring
---

# First Steps

This page guides you through the initial setup of the Inventory & Equipment system.  
The goal is to get everything connected and working using the default configuration assets that come with the plugin.

No customization yet. Just a clean, correct baseline.

---

## Open Inventory & Equipment Settings

All configuration starts in one place – the Inventory & Equipment Settings page.

!!! info "Designer mindset"
    You are not editing files directly.

    You are choosing *which configurations the system should use*.

Open the settings using the toolbar shortcut. You can find all config files in the plugin folder.

<p align="center" width="100%" class="preview-container">
  <img class="preview" width="49%" src="https://raw.githubusercontent.com/Mountea-Framework/MounteaInventoryEquipment/refs/heads/main/DocumentationResources/configsFilesShortcut.webp">
  <img class="preview" width="49%" src="https://raw.githubusercontent.com/Mountea-Framework/MounteaInventoryEquipment/refs/heads/main/DocumentationResources/configFolder.webp">
</p>

This page acts as a central hub.  
It does not contain all configuration itself – instead, it references the configuration assets used by the system.

---

## Assign Default Configuration Assets

The plugin ships with a complete set of default configuration assets.

Assign the provided default assets to all visible configuration fields.

Once all defaults are assigned, the system is properly wired.

!!! info inline "Start from defaults"
    These assets are designed to work together out of the box.

    Use them before creating any custom variants.

!!! warning inline end "Incomplete setup"
    If any configuration field is left unassigned, parts of the system will not work correctly.

---

## Use the Toolbar Shortcuts

The settings page includes a toolbar with shortcuts to each major configuration asset.

!!! info "Fast iteration"
    These shortcuts exist so designers do not need to browse folders or remember asset paths.

Each toolbar button opens its related configuration asset directly.

---

## Verify Everything Is Connected

Before customizing anything, do a quick sanity check.

!!! info "Baseline check"
    At this stage, you are confirming connections – not tuning values.

Make sure that:

- Configuration assets open without errors
- Inventory UI can be previewed
- Equipment slots are visible

For a quick input check, open your assigned **Global UI Config** and inspect **Wrapper → Interactive Widget States**. The V3 example includes Inventory, Crafting and Modal. If you created your own asset, use **Setup Default Interactive Widget States** to add the built-in entries.

Next, [bind the local player to the Shared HUD](../UserInterface/UIInput.md#bind-the-local-player) so a standalone window can request UI input even when Inventory is closed.

<!--
<div class="card next-steps">
    <h4 class="card-title">First Steps</h4>
    <p class="card-description">Learn how to setup basic configuration</p>
    <a href="../FirstSteps" class="card-link"></a>
</div>
!-->