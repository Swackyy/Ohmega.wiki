This command requires one of the following command subtypes to be specified:
- `add` -> Adds slots to the end of specified entities' accessory inventories
- `clear` -> Clears slots from specified entities' accessory inventories
- `default` -> Defaults the slots to the ones set in the server config for specified entities' accessory inventories
- `get` -> Gets the slot type of a specified entity's accessory inventory
- `inherit` -> Copies accessory slots from one specified entity to others'
- `insert` -> Adds slots after a given index to specified entities' accessory inventories
- `remove` -> Removes a given number of slots from specified entities' accessory inventories
- `set` -> Sets the slot types of specified entities' accessory inventories to another type
- `tracking` -> Checks whether a specified entity's accessory inventory is tracking the default slots
- `untrack` -> Untracks specified entities' accessory inventories from the default slots

### Add

Accepts the following arguments:
- `targets` (required) -> Any living entities, can accept multiple
- `type` (required) -> The accessory type to add
- `amount` (optional) -> Number of slots to add

Examples:
- `/ohmega slots add @s ohmega:normal`
- `/ohmega slots add @a ohmega:utility`
- `/ohmega slots add @e ohmega:special 2`

### Clear

Accepts the following arguments:
- `targets` (optional) -> Any living entities, can accept multiple
- `filter` (optional) -> An accessory type filter
- `max` (optional) -> Maximum number of slots matching the filter to clear

Examples:
- `/ohmega slots clear @s`
- `/ohmega slots clear @a !ohmega:normal`
- `/ohmega slots clear @e * 3`

### Default

Accepts the following arguments:
- `targets` (optional) -> Any living entities, can accept multiple

Examples:
- `/ohmega slots default`
- `/ohmega slots clear @e`

### Get

Accepts the following arguments:
- `target` (required) -> Any living entity, accepts only one
- `index` (required) -> Slot index to query

Examples:
- `/ohmega slots get @s 2`

### Inherit

Accepts the following arguments:
- `other` (required) -> Any living entity to copy slots from, accepts only one
- `targets` (optional) -> Any living entities to copy slots to, can accept multiple
- `min` (optional) -> Minimum slot index to copy
- `max` (optional) -> Maximum slot index to copy

Examples:
- `/ohmega slots inherit @p`
- `/ohmega slots inherit @s @a`
- `/ohmega slots inherit @s @e 2`
- `/ohmega slots inherit @p @a 2 7`

### Insert

Accepts the following arguments:
- `targets` (required) -> Any living entities, can accept multiple
- `index` (required) -> Slot index to insert after
- `type` (required) -> The accessory type to insert
- `amount` (optional) -> Number of slots to insert

Examples:
- `/ohmega slots insert @s 2 ohmega:normal`
- `/ohmega slots insert @e 2 ohmega:utility 7`

### Remove

Accepts the following arguments:
- `targets` (required) -> Any living entities, can accept multiple
- `index` (required) -> Slot index to begin removing from
- `amount` (optional) -> Number of slots to remove
- `filter` (optional) -> An accessory type filter

Examples:
- `/ohmega slots remove @s 2`
- `/ohmega slots remove @e 2 7`
- `/ohmega slots remove @a 2 7 !ohmega:special`

### Set

Accepts the following arguments:
- `targets` (required) -> Any living entities, can accept multiple
- `index` (required) -> Slot index to begin setting from
- `type` (required) -> The accessory type to set the slots to
- `max` (optional) -> The maximum number of slots to set

Examples:
- `/ohmega slots set @s 2 ohmega:normal`
- `/ohmega slots set @e 2 ohmega:utility 7`

### Tracking

Accepts the following arguments:
- `target` (optional) -> Any living entity, accepts only one

Examples:
- `/ohmega slots tracking`
- `/ohmega slots tracking @p`

### Untrack

Accepts the following arguments:
- `targets` (optional) -> Any living entities, can accept multiple

Examples:
- `/ohmega slots untrack`
- `/ohmega slots untrack @e`