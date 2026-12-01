> [!NOTE]
> This tutorial expects you to already have an understanding of how to register items with your target mod-loader

Let us assume we already have an item registered with the identifier `ohmega:angel_ring`. To make it an accessory, the item's class needs to be slightly different from what you have

## Your accessory's class

To make an accessory item class, simply create a normal class, extending from `Item` and fill in the constructor fields as you wish. After this, you will need to implement from the `IAccessory` interface.

As of Ohmega 1.3.0, Accessory Types are now data driven, allowing data-packs to create their own types or change the types of other accessories through simple `.json` files.

There are 3 built-in Accessory Types under the Ohmega Mod ID, being `"ohmega:normal"`, `"ohmega:utility"` and `"ohmega:special"`. You can assign one or multiple Accessory Types to any accessory using the vanilla tag system. Tags are prefixed by "accessory_type_" to avoid common conflicts with other mods. Under a data folder, create this file structure (for mods):
```
.
└── data/
    └── ohmega/   --- This can be another Mod ID, ensure it matches the one that implements the accessory types you want your items to have.
        └── tags/
            └── item/
                ├── accessory_type_normal.json
                ├── accessory_type_utility.json
                └── accessory_type_special.json
```

And in the item tag file of your choosing, add in your accessory items to assign them their accessory types:
```json
{
  "values": [
    "ohmega:angel_ring"
  ]
}
```

> [!WARNING]
> Lacking a tag for the accessory type will result in your item being assigned the dummy `"ohmega:none"` fallback accessory type. This essentially makes your accessory un-equippable through normal means until you assign it a type.

---

Running the game, your items will appear and Ohmega will recognise them as accessories, allowing them to be placed inside of accessory slots matching the type you specified. However, they still lack any functionality. Continue to [here](Basic-Functionality) to achieve this.