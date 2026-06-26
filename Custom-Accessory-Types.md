# Data-generation approach
As of the most recent versions of the mod, Ohmega provides a tool to automatically generate accessory type data with simple methods. For this, we are going to assume you already have data-generation set-up for your target mod-loader.

> [!NOTE]
> This data-generation runs on the server data configuration

We simply need to create a class extending the `AccessoryTypeProvider` class:
```java
// Add this provider to your data-generation
public class ExampleAccessoryTypesProvider extends AccessoryTypeProvider {
    // 'output' will be given to you by your mod-loader's data-generation API
    public ExampleAccessoryTypesProvider(PackOutput output) {
        super(output, ExampleMod.MODID);
    }

    // Simply override this method and add your types
    @Override
    public void addTypes() {
        // Do not build the AccessoryType.Builder, Ohmega handles that for you
        add(Identifier.fromNamespaceAndPath(ExampleMod.MODID, "example_type"), new AccessoryType.Builder()
            .emptySlotPath("accessory_slot_example_type") // This will auto-resolve to your Mod-ID, however you can use an Identifier instead
            .priority(0)); // Lower priority index means it will be chosen over accessories with other accessory types that have a higher priority index
    }
}
```

# Hand-written approach
You can create custom accessory types with any Mod or Data Pack, simply by following this file structure:
```
data/
  └── yourModID/
    └── ohmega/   --- This must be "ohmega", not your Mod ID
      └── accessory_types.json
```
Inside of the file, follow this Json structure (Ohmega 1.4.2+ example, see below for details):
```json
{
  "example": {
    "emptySlotTexture": "accessory_slot_example"
  }
}
```

With that, the API is now aware of your custom Accessory Type, and you can edit the server config to add a slot of this type

# All recognised data fields

### Slot attribute modifiers (`"attributeModifiers"`)

A JSON object of `AccessoryModifiers`

>Type: `AccessoryModifiers` object

>Default: `AccessoryModifiers#EMPTY`

### Display Hover Text (`"displayHoverText"`)

If true, will display the translation for the accessory type when hovering over a matching accessory slot and accessory tooltips displaying the type as this one will be shown, else, no text will be shown

>Type: Boolean

>Default: true

### Empty Slot Texture (`"emptySlotTexture"`)

A string in the form of a resource location that will use the data-pack namespace (mod Id) but will default to your namespace if there is not one provided

Because of how Mojang's texture / sprites atlas works internally, the location of the texture will change depending on the Minecraft version.

Before 1.21.4:
```
assets/
  └── modId/
    └── textures/
      └── item/
        └── accessory_slot_example.png
```

1.21.4+:
```
assets/
  └── modId/
    └── textures/
      └── gui/
        └── sprites/
          └── container/
            └── slot/
              └── accessory_slot_example.png
```

Because of this change, Ohmega shifted the specification of this resource in the `accessory_types.json` file to be partially internally resolved. Now, only the end of the path is needed. Before Ohmega 1.4.2:
```json
{
  "example": {
    "emptySlotTexture": "item/accessory_slot_example"
  }
}
```

Ohmega 1.4.2+:
```json
{
  "example": {
    "emptySlotTexture": "accessory_slot_example"
  }
}
```

Although the file's location may need to change due to Minecraft code, the JSON will stay the same in Ohmega 1.4.2+

>Type: String

>Default "ohmega:container/slot/accessory_slot_normal" (1.4.2+)

### Color (`"hoverTextColor"`)

The color of text that will be displayed when hovering over an empty slot of this type

>Type: Integer (decimal) | String (hexadecimal)

>Default: 16777215 (decimal, integer) 0xffffff (hex, string)

### Fallback prevention (`"preventFallback"`)

Allows prevention of this slot type being fell-back to

>Type: Boolean

>Default: false

### Reference prevention (`"preventReference"`)

Allows prevention of this slot type being explicitly referenced in most ways in-game

>Type: Boolean

>Default: false

### Priority Index (`"priority"`)

If an accessory has multiple accessory type tags, the one with the lowest priority index will win, and that one will be used.

Accessory Types can also be directly overridden using the `

E.g. If accessory type `"type1"` has priority index of 10 and `"type2"` has priority index of 3, accessories with both of these types will only use `type2`

>Type: Positive Integer

>Default: 0