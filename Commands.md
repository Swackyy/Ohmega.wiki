All commands begin with `/ohmega` or `/ohmegac` for client commands. Ohmega itself adds some commands but other mods can also add commands here following either of the prefixes. This page will detail the commands built-in to Ohmega out of the box.

# Server commands (`/ohmega`)

These commands are executed on the server, and all require operator permissions to run

## Clear

This command works exactly the same as the vanilla `/clear` command.

Accepts the following arguments:
- `targets` (optional) -> any living entities, can accept multiple
- `filter` (optional) -> an item filter
- `max` (optional) -> maximum number of items matching the filter to clear

Examples:
- `/ohmega clear`
- `/ohmega clear @a`
- `/ohmega clear @s ohmega:angel_ring`
- `/ohmega clear @e minecraft:sugar 2`

## Item

Requires one of the following command subtypes to be specified:
- `get` -> Get the item in a certain slot of a specified entity's accessory inventory
- `set` -> Set the item in a certain slot of a specified entity's accessory inventory
- `type` -> Query the effective accessory type of any item

### Get

Accepts the following arguments:
- `target` (required) -> any living entity, accepts only one
- `index` (required) -> slot index to query

Examples:
- `/ohmega item get @s 0`
- `/ohmega item get @p 2`

### Set

Accepts the following arguments:
- `targets` (required) -> any living entities, can accept multiple
- `index` (required) -> slot index to set in
- `item` (required) -> item to set as
- `count` (optional) -> number of items in the set item stack

Examples:
- `/ohmega item set @s 0 ohmega:angel_ring`
- `/ohmega item set @a 2 minecraft:sugar 64`

### Type

Accepts the following arguments:
`item` -> item to query

Examples:
- `/ohmega item type ohmega:angel_ring`
- `/ohmega item type minecraft:sugar`

## Items

Queries all of the items in a specified entity's accessory inventory

Accepts the following arguments:
- `target` (optional) -> any living entity, accepts only one
- `includeAir` (optional) -> determines whether empty item stacks should also be printed

Examples:
`/ohmega items`
`/ohmega items @s`
`/ohmega items @p true`

## Slots

Requires one of the following command subtypes to be specified:
- `add` ->
- `clear` ->
- `default` ->
- `add` ->
- `add` ->
- `add` ->

# Client commands (`/ohmegac`)

