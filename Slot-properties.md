#### ArmorType
Type: `enum`

Used to determine the armor icon when the slot has an armor context and no empty texture.

#### BackgroundTexture
Type: [CroppedTexture2D](../../blob/main/CroppedTexture2D.cs)

The background texture of the slot, typically a square.

#### Context
Type: `int`

The context of the slot (`ItemSlot.Context`), used to determine default behavior.

#### EmptyTexture
Type: [CroppedTexture2D](../../blob/main/CroppedTexture2D.cs)

A texture to draw inside the background when the slot is empty.

#### ForceToggleButton
Type: `bool`

Whether to force a toggle visibility button even if the context isn't for an equipment slot.

#### HoverText
Type: `string`

The text to display when the mouse is hovered over the empty slot.

#### IsValidItem
Type: `Func<Item, bool>`

A function to determine which items can be placed in the slot.

#### Item
Type: `Item`

The item in the slot.

#### ItemVisible
Type: `bool`

Whether the item is visible on the player (usually determined by the toggle visibility button).

#### Partner
Type: [CustomItemSlot](../../blob/main/UI/CustomItemSlot.cs)

A slot to swap items with when this one is right-clicked.

#### Scale
Type: `float`

The current scale of the slot (0.5 is half-size, 1.0 is full-size, 2.0 is double-size, etc.).