All commands use the `/reore` root command and must be run in-game by an **OP** player.

## `/reore add [pos]`

Adds a resource node to ReOre's active registry and database.

- **With `pos` (`<x> <y> <z>`)**: Checks the block at the specified coordinates in the player's current world. If its material matches a configured entry in `resources` and is not already registered, it is added to memory and SQLite.
- **Without `pos`**: If WorldEdit is enabled and you have a region selection in your current world, scans the selection for matching un-registered blocks and adds them.

## `/reore remove [pos]`

Removes a resource node from ReOre's active registry and database.

- **With `pos` (`<x> <y> <z>`)**: Removes the block at the given coordinates in the current world if registered. If it was on cooldown, its material is restored first and its cooldown entry is cleared.
- **Without `pos`**: If WorldEdit is enabled and you have a region selection in your current world, removes registered blocks found inside the selection (restoring any blocks currently on cooldown).

## `/reore list [page]`

Displays registered locations from the database ordered by `x, y, z`.

- **Default**: Shows page `1` when `[page]` is omitted.
- **Pagination**: Accepts a positive integer (`>= 1`) and displays up to **10** entries per page (`world x y z`).

## `/reore reload`

Reloads `config.yml`, resets/restores active cooldowns via `cancelTicks(false)`, and reloads configuration, locale messages, database connection (if the database name changed), and registered locations.
4. Configuration.