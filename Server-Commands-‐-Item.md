This command requires one of the following command subtypes to be specified:
- `get` -> Get the item in a certain slot of a specified entity's accessory inventory
- `set` -> Set the item in a certain slot of a specified entity's accessory inventory
- `type` -> Query the effective accessory type of any item

### Get

Accepts the following arguments:
- `target` (required) -> Any living entity, accepts only one
- `index` (required) -> Slot index to query

Examples:
- `/ohmega item get @s 0`
- `/ohmega item get @p 2`

### Set

Accepts the following arguments:
- `targets` (required) -> Any living entities, can accept multiple
- `index` (required) -> Slot index to set in
- `item` (required) -> Item to set as
- `count` (optional) -> Number of items in the set item stack

Examples:
- `/ohmega item set @s 0 ohmega:angel_ring`
- `/ohmega item set @a 2 minecraft:sugar 64`

### Type

Accepts the following arguments:
`item` -> Item to query

Examples:
- `/ohmega item type ohmega:angel_ring`
- `/ohmega item type minecraft:sugar`