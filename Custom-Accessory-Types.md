# Basic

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

# Advanced (all recognised data fields)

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

Because of this change, Ohmega shifted the specification of this resource in the `accessory_types.json` file to be partially internally resolved. Now, only the end of the path is needed.

Before Ohmega 1.4.2:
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

Although the file's location may need to change due to Minecraft code, the Json will stay the same in Ohmega 1.4.2+

>Type: String

>Default "ohmega:container/slot/accessory_slot_normal" (1.4.2+)

### Color (`"hoverTextColor"`)

The color of text that will be displayed when hovering over an empty slot of this type

>Type: Integer | String

> [!INFO]
> Hexadecimal values are supported with strings like "0xff0000" and "ff0000"

>Default: 16777215 (decimal, integer) 0xffffff (hex, string)

### Priority Index (`"priority"`)

If an accessory has multiple accessory type tags, the one with the lowest priority index will win, and that one will be used.

Accessory Types can also be directly overridden using the `

E.g. If accessory type `"type1"` has priority index of 10 and `"type2"` has priority index of 3, accessories with both of these types will only use `type2`

>Type: Positive Integer

>Default: 0

### Display Hover Text (`"displayHoverText"`)

If true, will display the translation for the accessory type when hovering over a matching accessory slot and accessory tooltips displaying the type as this one will be shown, else, no text will be shown

>Type: Boolean

>Default: true