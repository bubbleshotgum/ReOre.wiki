## Requirements

- **Server**: Paper (built against Paper's Brigadier command lifecycle API and Adventure `Component` API; listed on Modrinth for Bukkit/Paper/Purpur/Spigot across `1.16.x`–`1.21.x` and `26.x`, with `api-version: 1.21`).
- **Permissions / Access**: Command execution requires an in-game player with **Operator (`OP`)** status.
- **Libraries**: `com.zaxxer:HikariCP:5.1.0` and `org.slf4j:slf4j-simple:2.0.13` are declared in `plugin.yml`.
- **Optional Plugin**: **WorldEdit** (`softdepend`) for region selection support in `add` and `remove`.

## Step-by-Step Setup

1. Place the **ReOre** `.jar` into your server's `plugins/` directory.
2. *(Optional)* Install **WorldEdit** if you plan to select regions and add/remove blocks in bulk.
3. Start the server once so ReOre generates `plugins/ReOre/config.yml` and initializes the SQLite database file (`plugins/ReOre/<database>.db`).
4. Customize `config.yml` to your liking and run `/reore reload` in-game.

## Shutdown & Reload Behavior

- When the plugin disables (`onDisable`) or reloads (`/reore reload`), active cooldown timers are canceled and blocks currently on cooldown are restored to their configured resource material before tasks are canceled and the database pool closes.