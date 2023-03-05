**AccessorySlotsUI** allows you to create your own draggable UI for custom accessory slots.

## First steps
### Creating a DraggableAccessorySlots subclass
The first step will be to create a new class that derives from `DraggableAccessorySlots`.
```csharp
[Autoload(true)]
public class MyAccessorySlots : DraggableAccessorySlots {
    ...
```
**If you do not include `Autoload(true)` or add the slots in another way, the slots will not be visible.**

`DraggableAccessorySlots` contains abstract properties that *must* be overridden.
* `UI` is an instance of `AccessorySlotsUI` that should be drawn on top of. If `UI` is null, the slots will only draw in the default location.
* `UseCustomLocation` determines whether the slots are placed in the default accessories location or a custom location.

For example, if I want to put the slots in a custom location only when a configuration option is true:
```csharp
public class MyAccessorySlots : DraggableAccessorySlots {
    public override AccessorySlotsUI UI => MyModSystem.UI;
    public override UseCustomLocation => ModContent.GetInstance<MyConfig>().CustomAccessoriesLocation;
    ...
```
For other properties and methods, see [ModAccessorySlot](https://github.com/tModLoader/tModLoader/blob/1.4/patches/tModLoader/Terraria/ModLoader/ModAccessorySlot.cs).

### Creating an AccessorySlotsUI subclass
The next step, if desired, will be to create a new class that derives from `AccessorySlotsUI`.
```csharp
public class MyModUI : AccessorySlotsUI {
    ...
```
All of the methods of `AccessorySlotsUI` can be overridden to change their functionality. It's recommended that you always call the base method somewhere in your overridden method to ensure that the slots and panel work correctly. `AccessorySlotsUI` also derives from `UIState` and so has access to all its properties and methods.

## Variables and properties
### HorizontalSlotMargin
The `HorizontalSlotMargin` is the margin between the right side of one slot and the left side of the next. The game defines this value as 3 pixels, but it can be changed.

### PanelCoordinates
The `PanelCoordinates` is a `Vector2` that returns where the panel is placed. The same attributes can be retrieved by using `Panel.Left.Pixels` and `Panel.Top.Pixels`.

### Panel
The `Panel` is the `UIPanel` instance that stores and displays the slots and can be moved around if the mod author allow its.

### IsVisible
`IsVisible` determines whether the panel is visible based on its location and the current equipment page.

## Methods
### OnInitialize
The `OnInitialize` method is called when the game is started. The default method initializes the panel component. You can update the component during this method or override it completely to create something else.

### GetDefaultPosition
The `GetDefaultPosition` method gets the default position where the panel should be placed. This can be used in conjunction with a `ModPlayer` instance to determine where the panel should be placed when it is first created.

### ResetPosition
`ResetPosition` resets the position of the panel to its default. It's recommended to reset the position if the panel disappears from the screen after a resize.