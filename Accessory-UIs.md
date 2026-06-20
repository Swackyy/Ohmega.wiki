You can make any UI display an instance of the accessory extension, such as for a custom inventory interface. This functionality is used by Ohmega itself to provide the extension for both the survival and creative inventory menus.

Doing this is split into two parts: the menu and the screen, just like how vanilla handles its interfaces.

## Menus

To make some menu able to show the accessory extension UI and add the slots along with it, you have to make it implement the `IAccessoryMenu` interface. If you are doing this on a class that you cannot modify, you can instead do it with mixins by using interface injection. For this route, you should instead implement the `IMixinAccessoryMenu` interface instead. These interfaces with the "Mixin" prefix can be found for a few other classes in the API, they are the same as their base equivalent but they provide defaulted method bodies that throw an error immediately on invocation, to better inform you that the method has not been overridden, as this will not show up in mixin classes that have the `abstract` qualifier (which is good practice).

This interface requires you to implement `getAccessoryExtension()` and `setAccessoryExtension(AccessoryMenuExtension)`, simply make these a getter and setter respectively for an `AccessoryMenuExtension` field in your target class.

You should call `AccessoryMenus#onConstruct(AbstractContainerMenu, Player)` at the end of your class's constructor, and you should call `onQuickMoveStack(AbstractContainerMenu, Player, int)` in your override of `quickMoveStack`. From here, the custom menu should add the correct slots and work with shift clicking, but the complimentary screen must also go under some changes as listed below.

## Screens

Making a screen able to show the accessory extension UI and implement any other utilities that Ohmega provides is slightly more complicated and requires further steps than for the menu. Firstly your target screen class should implement `IAccessoryScreen` and, similarly again, the getter and setter `getAccessoryExtension()` and `setAccessoryExtension(AccessoryScreenExtension)` methods should be implemented for an `AccessoryScreenExtension` member variable.

You must also implement `getAccessoryExtensionPosition()` and `getAccessoryExtensionToggleButtonPosition(OhmegaConfig.Client.Service.ButtonStyle)`, which will be the positions to place the extension and the extension toggle button for this screen. These will need a return type of `LazyPosition`, [which you can find documentation of here](https://github.com/Swackyy/Ohmega/wiki/General-Utilities#lazysavedvalues).

From here, your screen and menu should both work, however there is an optional extra feature you can add to your screen. If your screen is designed to render an entity (usually the player), similar to the vanilla inventory screens, you can add a button to flip the entity across the y-axis by implementing `IEntityRenderingScreen` and filling in the method body for `getFlipEntityButtonPosition()`.

Certain widgets should be added through the screen extension