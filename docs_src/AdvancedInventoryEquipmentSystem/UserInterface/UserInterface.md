# User Interface Overview

The local player's Shared HUD owns a wrapper that hosts screens and modal windows. The wrapper tracks which screens are open and routes player input to the appropriate widget.

## Player input

An inventory screen, a crafting screen and a standalone loot window can all need player input. Bind the Player Controller or Pawn to **On Active Widget State Changed** once. The player can then switch input mode when the first interactive screen opens and restore it when the last one closes.

Follow [UI Input and the Shared HUD](UIInput.md) to configure interactive states, wire the Blueprint event and trace a key press through a loot window and its quantity slider.

## Core Widget Interfaces

### Base Widgets

- **`IMounteaAdvancedBaseInventoryWidgetInterface`** - Parent-child relationships
- **`IMounteaInventoryGenericWidgetInterface`** - Widget commands, input and theming
- **`IMounteaInventorySystemWrapperWidgetInterface`** - Shared screen and modal host
- **`UMounteaAdvancedInventoryBaseWidget`** - Base implementation class

### Specialized Interfaces

- **`IMounteaAdvancedInventoryWidgetInterface`** - Main inventory display
- **`IMounteaAdvancedInventoryUIManagerInterface`** - Inventory screen management

## Widget Hierarchy

```text
UMounteaAdvancedInventoryBaseWidget (Base Class)
├── System Wrapper (IMounteaInventorySystemWrapperWidgetInterface)
├── Inventory Widget (IMounteaAdvancedInventoryWidgetInterface)
├── Categories Wrapper (IMounteaAdvancedInventoryCategoriesWrapperWidgetInterface)
│   └── Category Widget (IMounteaAdvancedInventoryCategoryWidgetInterface)
├── Items Container (IMounteaAdvancedInventoryItemSlotsWrapperWidgetInterface)
│   ├── Item Slot (IMounteaAdvancedInventoryItemSlotWidgetInterface)
│   └── Item Widget (IMounteaAdvancedInventoryItemWidgetInterface)
└── Grid System (IMounteaAdvancedInventoryItemsGridWidgetInterface)
```

## Core Implementation

### Base Widget Setup

```cpp
class UMyInventoryWidget : public UMounteaAdvancedInventoryBaseWidget
{
    virtual void ProcessInventoryWidgetCommand_Implementation(const FString& Command, UObject* Payload) override;
    virtual void ApplyTheme_Implementation() override;
    virtual void RefreshWidget_Implementation() override;
};
```

### Command System

```cpp
void ProcessInventoryWidgetCommand_Implementation(const FString& Command, UObject* Payload)
{
    if (Command == "ItemAdded")
    {
        HandleItemAdded(Cast<FInventoryItem>(Payload));
    }
    else if (Command == "CategorySelected")
    {
        HandleCategorySelected(Payload);
    }
}
```

## Widget Commands

Standard UI operations:

- `CreateWrapper` / `RemoveWrapper`
- `OpenInventoryWidget` / `CloseInventoryWidget`
- `ItemAdded` / `ItemRemoved` / `ItemModified`
- `CategorySelected` / `ItemSelected`
- `ShowInventoryNotification`

## Theme Integration

### Applying Themes

```cpp
// Apply theme to any widget
UMounteaInventoryUIStatics::ApplyTheme(MyWidget);

// Get theme configuration
UMounteaAdvancedInventoryThemeConfig* Theme = UMounteaInventoryUIStatics::GetThemeConfig();
```

### Theme Levels & States

- **Levels**: Primary, Secondary, Tertiary
- **States**: Normal, Hovered, Active, Disabled
- **Types**: Text, Background, Default

## Related Systems

- [Inventory UI](InventoryUIComponent.md) - Main interface components
- [Grid System](GridSystem.md) - Spatial item layouts
- [Item Widgets](ItemWidgets.md) - Individual item presentation
- [Item Preview](ItemPreview.md) - 3D visualization
- [Slate Elements](SlateElements.md) - Custom controls
