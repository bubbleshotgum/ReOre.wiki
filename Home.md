# ReOre

Welcome to the **ReOre** documentation. ReOre is a Paper plugin designed for custom RPG mines, resource arenas, and regenerating block nodes.

## Documentation Pages

- **[Installation](Installation)** — Server requirements, setup steps, and database initialization.
- **[Commands](Commands)** — Full reference for `/reore add`, `/reore remove`, `/reore list`, and `/reore reload`.
- **[Configuration](Configuration)** — Configuring `resources`, `cooldown` values (in milliseconds), `placeholder` block data, `sql`, and `locale`.
- **[WorldEdit Integration](WorldEdit-Integration)** — Bulk-adding and removing blocks from WorldEdit selections.
- **[Localization](Localization)** — Switching between `en` and `ru`, adding custom locales, and how time formatting works.

## How It Works

1. **Registration**: Admins register block coordinates (`/reore add ...`) whose block type matches an entry in `resources`. Locations are saved in SQLite and loaded into memory on startup.
2. **Harvesting**: When an registered block is broken, ReOre cancels the vanilla break event, calculates drops with the player's tool (`block.getDrops(tool, player)`), damages the tool by `1`, awards XP, gives drops (dropping excess items on the ground if inventory is full), sets the block to its `placeholder` material, and records a cooldown timestamp.
3. **Waiting**: Left-clicking a block on cooldown cancels the interaction and displays the remaining time in the player's action bar.
4. **Regeneration**: A scheduled task runs every `10` ticks (`0.5s`) and restores expired blocks in loaded chunks back to their original material.