# Basic Functionality

Simple, working accessories can be created through the use of overriding various methods from the `IAccessory` interface.

[Here is a link to the 1.21 `IAccessory` interface source code, containing useful JavaDocs](https://github.com/Swackyy/Ohmega/blob/forge-1.21/src/main/java/com/swacky/ohmega/api/IAccessory.java)

## Method List

**Here are those methods, with descriptions:**
+ `tick(Player, ItemStack)` -> Called every tick when the accessory is equipped
+ `onEquip(Player, ItemStack)` -> Called upon equipping the accessory
+ `onUnequip(Player, ItemStack)` -> Called upon unequipping the accessory
+ `canEquip(Player,  ItemStack)` -> Called when equipping the accessory, if false, the accessory will not be equipped
+ `canUnequip(Player,  ItemStack)` -> Called when unequipping the accessory, if false, the accessory will not be unequipped
+ `update(Player, ItemStack)` never internally called, yet intended to be a universal way to "update" other accessories
+ `checkCompatibility(IAccessory)` -> denotes if an accessory (this) is compatible with another (parameter), if false, the accessory will not be equipped
+ `onUse(Player, ItemStack)` -> Called when the accessory is right clicked like an armour piece, can achieve the same functionality, too
+ `autoSync(Player)` -> If true, the client will be synced with the server every tick
+  `addDefaultAttributeModifiers(ModifierBuilder)` -> More complicated, see [Add section](Add link) for more information

Each of these can be overridden produce a variety of useful accessories

## `AccessoryHelper` utility class

[Here is a link to the 1.21 `AccessoryHelper` source code, containing useful JavaDocs](https://github.com/Swackyy/Ohmega/blob/forge-1.21/src/main/java/com/swacky/ohmega/api/AccessoryHelper.java)

This utility class can be used to 