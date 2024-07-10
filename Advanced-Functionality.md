# Active state

Using the [`AccessoryHelper` (1.21)](https://github.com/Swackyy/Ohmega/blob/forge-1.21/src/main/java/com/swacky/ohmega/api/AccessoryHelper.java) class, we can allow an accessory to be "toggled" on and off by any means necessary, usually through the use of a key-bind.

To do this, we must first override the `onUse` function:

((From the example [Angel Ring accessory item (1.21 source)](https://github.com/Swackyy/Ohmega/blob/forge-1.21/src/main/java/com/swacky/ohmega/common/item/AngelRing.java))

```java
// Toggle the accessory being active when the keybind is pressed
@Override
public void onUse(Player player, ItemStack stack) {
    AccessoryHelper.toggle(player, stack);
}
```

Now, every time the key-bind is pressed, data on the item containing its active state will be toggled, however it will remain active when unequipped, which may not be desired.

This can be fixed by overriding the `onUnequip` method:
```java
// Deactivates when unequipped
@Override
public void onUnequip(Player player, ItemStack stack) {
    AccessoryHelper.deactivate(player, stack);
}
```
