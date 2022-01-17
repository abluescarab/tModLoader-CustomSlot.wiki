## Contents
1. [Creating a basic slot](#creating-a-basic-slot)
2. [Adding a UIState](#adding-a-uistate)
3. [Activating the UI](#activating-the-ui)

## Creating a basic slot
A basic inventory slot can be created by creating a new `CustomItemSlot` with no parameters:
```csharp
CustomItemSlot mySlot = new CustomItemSlot();
```
An item slot can also be created with parameters and an initializer:
```csharp
CustomItemSlot mySlot = new CustomItemSlot(ItemSlot.Context.InventoryItem,
                                           1f, CustomItemSlot.ArmorType.Head) {
    ItemVisible = true,
    HoverText = "Item Name",
    IsValidItem = item => item.type > 0
};
```
Check the [[slot properties|Slot properties]] page to see how you can customize the slot's appearance and functionality.

## Adding a UIState
The first step to creating a custom slot is adding a new `UIState`, or you can derive one from [[AccessorySlotsUI|Using AccessorySlotsUI]] if you want custom accessory slots.
```csharp
using Terraria.UI;

public class MySlotUI : UIState {
    public CustomItemSlot MyNormalSlot;
    public CustomItemSlot MyAccessorySlot;

    public bool Visible {
        get => Main.playerInventory; // how do you display your slot?
    }

    public override void OnInitialize() {
        // add a texture to display when the accessory slot is empty
        CroppedTexture2D emptyTexture = new CroppedTexture2D(
            ModContent.GetInstance<MyMod>().GetTexture("MyTexture"),
            CustomItemSlot.DefaultColors.EmptyTexture);

        MyNormalSlot = new CustomItemSlot(); // leave blank for a plain inventory space
        MyAccessorySlot = new CustomItemSlot(ItemSlot.Context.EquipAccessory, 0.85f) {
            IsValidItem = item => item.type > 0, // what do you want in the slot?
            EmptyTexture = emptyTexture,
            HoverText = "Accessories" // try to describe what will go into the slot
        };

        // you can set these once or change them in DrawSelf()
        MyNormalSlot.Left.Set(100, 0);
        MyNormalSlot.Top.Set(100, 0);

        MyAccessorySlot.Left.Set(150, 0);
        MyAccessorySlot.Top.Set(100, 0);

        // don't forget to add them to the UIState!
        Append(MyNormalSlot);
        Append(MyAccessorySlot);
    }
}
```
## Activating the UI
After that, you'll want to activate the UI in your main mod file.
```csharp
using Terraria.UI;

public class MyMod : Mod {
    private UserInterface _myUserInterface;
    public MySlotUI SlotUI;

    public override void Load() {
        // you can only display the ui to the local player -- prevent an error message!
        if(!Main.dedServ) {
            _myUserInterface = new UserInterface();
            SlotUI = new MySlotUI();

            SlotUI.Activate();
            _myUserInterface.SetState(SlotUI);
        }
    }

    // make sure the ui can draw
    public override void ModifyInterfaceLayers(List<GameInterfaceLayer> layers) {
        // this will draw on the same layer as the inventory
        int inventoryLayer = layers.FindIndex(layer => layer.Name.Equals("Vanilla: Inventory"));

        if(inventoryLayer != -1) {
            layers.Insert(
                inventoryLayer,
                new LegacyGameInterfaceLayer("My Mod: My Slot UI", () => {
                    if(SlotUI.Visible) {
                        _myUserInterface.Draw(Main.spriteBatch, new GameTime());
                    }

                    return true;
                },
                InterfaceScaleType.UI));
        }
    }
}
```
Then you can customize your item slot and add any additional functionality.