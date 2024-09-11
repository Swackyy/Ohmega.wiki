You can create custom accessory types with any Mod or Data Pack, simply by following this file structure:
```
.
└── data/
    └── yourModID/
        └── ohmega/   --- This must be "ohmega"
            └── accessory_types.json
```
Inside of the file, follow this Json structure:
```json
{
  "myAccessoryType": {
    "emptySlotTexture": "item/myEmptySlotFile",
    "color": 16777215
  }
}
```
"emptySlotTexture" is a texture displayed when the slot is empty. Do not add .png on the end of it

With that, the API is now aware of your custom Accessory Type, and you can edit the server config to add a slot of this type