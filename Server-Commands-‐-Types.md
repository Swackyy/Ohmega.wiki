This command requires one of the following command subtypes to be specified:
- `list` -> Lists all accessory types known to the server
- `query` -> Retrieve all the data pertaining to a specified accessory type

### List

This sub-command does not accept any arguments

Examples:
- `/ohmega types list`

### Query

Accepts the following arguments:
- `type` (required) -> The accessory type identifier to query

Examples:
`/ohmega types query ohmega:normal`
`/ohmega types query ohmega:utility`