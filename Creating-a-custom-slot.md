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
        // Add a texture to display when the accessory slot is empty
        CroppedTexture2D emptyTexture = new CroppedTexture2D(
            mod.GetTexture("MyTexture"),
            CustomItemSlot.DefaultColors.EmptyTexture);

        MyNormalSlot = new CustomItemSlot(); // leave blank for a plain inventory space
        MyAccessorySlot = new CustomItemSlot(ItemSlot.Context.EquipAccessory, 0.85f) {
            IsValidItem = item => item.type > 0, // what do you want in the slot?
            EmptyTexture = emptyTexture,
            HoverText = "Accessories" // try to describe what will go into the slot
        };

        // You can set these once or change them in DrawSelf()
        MyNormalSlot.Left.Set(100, 0);
        MyNormalSlot.Top.Set(100, 0);

        MyAccessorySlot.Left.Set(150, 0);
        MyAccessorySlot.Top.Set(100, 0);

        // Don't forget to add them to the UIState!
        Append(MyNormalSlot);
        Append(MyAccessorySlot);

        // If you're going to hook into CustomItemSlot events, put them here, then unload them during MyMod.Unload()
        MyNormalSlot.ItemChanged += ItemChanged;
    }

    private ItemChanged(CustomItemSlot slot, ItemChangedEventArgs e) {
        // It's usually best to "encapsulate" data: that is, let the class that owns it handle it, while calling only
        // public functions
        Main.LocalPlayer.GetModPlayer<MyCustomSlotPlayer>().ItemChanged(slot, e);
    }

    // Unload the class by removing its event handlers
    internal Unload() {
        MyNormalSlot.ItemChanged -= ItemChanged;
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
        // You can only display the UI to the local player -- prevent an error message!
        if(!Main.dedServ) {
            _myUserInterface = new UserInterface();
            SlotUI = new MySlotUI();

            SlotUI.Activate();
            _myUserInterface.SetState(SlotUI);
        }
    }

    public override void Unload() {
        // Ensure that you unload the UI's event handlers here
        SlotUI.Unload();
    }

    // Make sure the UI can draw
    public override void ModifyInterfaceLayers(List<GameInterfaceLayer> layers) {
        // This will draw on the same layer as the inventory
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
## Storing item data in the ModPlayer class
You should always store player-specific data in a `ModPlayer` subclass. One reason is items may be the same for all players on a server if each item is not stored individually for each player. A `ModPlayer` subclass should also control any of the player effects from custom equipment slots.

At the very least, you should override `ModPlayer`'s

* `OnEnterWorld()` - Reset the slots, place any items from save data in the slots, add events, etc.
* `Save()` - Save item data to the save file.
* `Load()` - Load item data from the save file.

Optionally, you can also override `Kill()` to drop items from the slots if desired. This is unnecessary if using `ModAccessorySlot`.

`PlayerData<T>` is a small utility class which can be used to store a value and its corresponding tag for saving and loading. Here is an example `ModPlayer` subclass:
```csharp
public class MyCustomSlotPlayer : ModPlayer {
    private PlayerData<Item> myCustomItem = new PlayerData<Item>("myitemtag", new Item());

    public override void OnEnterWorld(Player player) {
        // When the player enters the world, equip the correct items
        // SetItem() also fires the ItemChanged event by default
        MyMod.SlotUI.MyNormalSlot.SetItem(myCustomItem.Value);
    }

    public override void Kill(double damage, int hitDirection, bool pvp, PlayerDeathReason damageSource) {
        if(player.difficulty == PlayerDifficultyID.Creative || player.difficulty == PlayerDifficultyID.SoftCore) {
            return;
        }

        // Ensure that the player drops items in the slot on death, if desired
        Player.QuickSpawnClonedItem(Player.GetSource_Death(), myCustomItem.Value);

        // Remember that SetItem() fires the ItemChanged event, so if you have set up events then this will
        // update myCustomItem as desired
        MyMod.SlotUI.MyNormalSlot.SetItem(new Item());
    }

    public void ItemChanged(CustomItemSlot slot, ItemChangedEventArgs e) {
        // Here we update myCustomItem when MyNormalSlot fires ItemChanged
        myCustomItem.Value = e.NewItem.Clone();
    }

    // Ensure that the item is saved with the character
    public override TagCompound Save() {
        tag.Add(myCustomItem.Tag, ItemIO.Save(myCustomItem.Value));
    }

    // Ensure that the item loads with the character. This method is called on the character select screen
    public override void Load(TagCompound tag) {
        if(tag.ContainsKey(myCustomItem.Tag)) {
            myCustomItem.Value = ItemIO.Load(tag.GetCompound(myCustomItem.Tag));
        }
    }
}
```