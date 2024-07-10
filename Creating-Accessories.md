# Registering an accessory

For this, you will need a `DeferredRegister` for your items to be placed into and registered with.

Create a new line for your item's registry object. A `ModItems` class would most likely look something like this:
```
public class ModItems {
    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, Ohmega.MODID); // <- switch for your mod ID

    public static final RegistryObject<Item> EXAMPLE_ACCESSORY = ITEMS.register("example_accessory", ExampleAccessory::new); // <- We will make this class soon
}
```
This is the way to register a normal item, however to make it an accessory, the class defined (ExampleAccessory) needs to be slightly different.

## Your accessory's class

To make an accessory item class, simply create a normal class, extending from `Item` and fill in the constructor fields as you wish. After this, you will need to implement from the `IAccessory` interface. This will require the overriding of one method: `getType()` which requires a return value of an `AccessoryType`, this type will be your choice but usually depends on how powerful the item will be. There are three "normal" slots, two "utility" and one "special". Normal is intended for stat boosts or effects, utility is meant for additional functionality to the player such as allowing them to fly and special is meant to be the most powerful, hence why there is only one slot dedicated for it.

These, however are all guidelines. Do with the mod as you please, really.

The accessory type defines which slot(s) an accessory can be placed in. Both utility slots and the single special slot can be key-bind activated, but we'll get to that later

---

After sending your item(s) through Forge's mod event bus, your items will appear in game, however they lack functionality at the moment. Continue to the next page to add this functionality to create your desired accessories.