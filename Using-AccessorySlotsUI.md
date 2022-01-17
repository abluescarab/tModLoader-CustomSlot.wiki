**AccessorySlotsUI** allows you to create your own UI for custom accessory slots.

## Creating an AccessorySlotsUI subclass
The first step will be to create a new class that derives from `AccessorySlotsUI`.
```csharp
public class MyModUI : AccessorySlotsUI {
    ...
```
All of the methods of `AccessorySlotsUI` can be overridden to change their functionality. It's recommended that you always call the base method somewhere in your overridden method to ensure that the slots and panel work correctly.

## Variables and properties
### Location
The `Location` enum is a collection of values that determine where the panel is displayed. At the moment, the options are next to the accessories, next to the unique equipment, and in a custom location that allows the panel to be dragged around.

### HorizontalSlotMargin
The `HorizontalSlotMargin` is the margin between the right side of one slot and the left side of the next. The game defines this value as 3 pixels, but it can be changed.

### RowsToSkip
`RowsToSkip` determines how many equipment rows are skipped when drawing the slots. For example, if the slots are on the armor and accessories page, setting `RowsToSkip = 3` will skip the armor rows and place the slots next to the accessories.

### PanelCoordinates
The `PanelCoordinates` is a `Vector2` that determines where the panel is placed when the location is set to custom. This vector can be used to save and load the custom location in a `ModPlayer` class.

### EquipSlot
The `EquipSlot` is the slot that stores the equipped item that will affect player stats.

### SocialSlot
The `SocialSlot` is the slot that stores the cosmetic item that is displayed instead of the equipped item.

### DyeSlot
The `DyeSlot` is the slot that stores the dye used to color the equipped or cosmetic item.

### PanelLocation
The `PanelLocation` is the chosen location to display the panel (next to armor and accessories, uniques, custom).

### Panel
The `Panel` is the `UIPanel` instance that stores and displays the slots and can be moved around if the mod author allow its.

### IsVisible
`IsVisible` determines whether the panel is visible based on its location and the current equipment page.

## Methods
### OnInitialize
The `OnInitialize` method is called when the game is started. The default method initializes all of the panel components. You can update any of the components during this method or override them completely to create something else.

### DrawSelf
The `DrawSelf` method is called when drawing the panel on the screen.

### MoveToCustomPosition
`MoveToCustomPosition` moves the panel to the custom position chosen by the player.

### CalculatePosition
`CalculatePosition` is mostly based on Terraria's source code. It calculates the position of the panel when the player has chosen a built-in location.

### ResetPosition
`ResetPosition` resets the position even when the panel is set to a custom location.