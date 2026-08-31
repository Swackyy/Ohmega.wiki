# Active state

Using the [`AccessoryHelper` (v1.5 mc1.21.11 source)](https://github.com/Swackyy/Ohmega/blob/89af1cc05f911a74c5dfda7795b5d8a0b111ac67/loader/common/src/main/java/com/swacky/ohmega/api/AccessoryHelper.java) class, we can allow an accessory to be "toggled" on and off by any means necessary, usually through the use of a key-bind.

To do this, we must first override the `onUse` function:

(From the example [Angel Ring accessory item (v1.5 mc1.21.11 source)](https://github.com/Swackyy/Ohmega/blob/89af1cc05f911a74c5dfda7795b5d8a0b111ac67/loader/common/src/main/java/com/swacky/ohmega/common/item/AngelRing.java))

```java
// Toggle the accessory being active when the keybind is pressed
@Override
public void onKeybindUse(Player player, ItemStack stack) {
    AccessoryHelper.toggle(player, stack);
}
```

Now, every time the key-bind is pressed, data on the item containing its active state will be toggled, however it will remain active when unequipped, which may not be desired.

This can be fixed by overriding the `onUnequip` method:
```java
// Deactivates when unequipped
@Override
public void onUnequip(LivingEntity entity, ItemStack stack, EquipContext context) {
    AccessoryHelper.setActive(entity, stack, false);
}
```

If you desire to immediately activate the accessory when it is equipped, you do so in a similar way by overriding `onEquip`

## Usages of the active state

You can also change the behaviour of your accessory in any way needed depending on if it is active or not, using the `AccessoryHelper.isActive` function. One common use for this is to apply the enchantment glint onto the item when equipped:

```java
// Makes the accessory have the enchanted glint when equipped
// No super as it may be confusing if active when enchanted, also it is not intended to have any enchantments.
@Override
public boolean isFoil(ItemStack stack) {
    return AccessoryHelper.isActive(stack);
}
```

# Attribute Modifiers

Default attribute modifiers can be applied either when the accessory is equipped, or only when it is active ([see Active state section above](https://github.com/Swackyy/Ohmega/wiki/Advanced-Functionality#active-state)). This is done in defining the item's properties and using data components.

Here is an example of the `Item.Properties` you can use:
```java
new Item.Properties()
    // Apply an attribute only when active
    .component(OhmegaDataComponents.getAccessoryActiveModifiers(), ItemAttributeModifiers.builder()
        .add(Attributes.MAX_HEALTH, new AttributeModifier(
                Ohmega.id(Ohmega.id(Service.ANGEL_RING_KEY).toLanguageKey() + ".effect.health_boost"), 4,
                AttributeModifier.Operation.ADD_VALUE), EquipmentSlotGroup.ANY)
            .build())
    // Apply an attribute when in an accessory slot, or in any vanilla case such as an armour slot
    .attributes(ItemAttributeModifiers.builder().add(
        Attributes.ATTACK_DAMAGE, new AttributeModifier(
                Ohmega.id(Ohmega.id(Service.ANGEL_RING_KEY).toLanguageKey() + ".effect.strength"), 1,
                AttributeModifier.Operation.ADD_VALUE), EquipmentSlotGroup.ANY)
        .build())
    .stacksTo(1);
```

# Events

As of the most recent versions, 20 events can be used to further manipulate the behaviour of accessories, even those from another mod. A simple understanding of your mod-loader's event system is required with these. There should be an event corresponding to each function in the `IAccessory` interface and multiple more utility ones available to use. These events can all be found in the `api/event` directory.