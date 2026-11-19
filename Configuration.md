
ReOre stores its settings in `plugins/ReOre/config.yml`.

## `resources`

Each key under `resources` is a Bukkit `Material` name (for example, `COAL_ORE`, `DIAMOND_ORE`, `ANCIENT_DEBRIS`, or other blocks).

- `cooldown`: Cooldown duration in **milliseconds** (for example, `300000` = `5` minutes, `3600000` = `1` hour).
- `placeholder`: Block material/data string parsed with `Bukkit.createBlockData(...)` used while the block is regenerating (defaults to `minecraft:bedrock` if omitted).

```yaml
resources:
  COAL_ORE:
    cooldown: 300000
    placeholder: minecraft:bedrock
  COPPER_ORE:
    cooldown: 600000
    placeholder: minecraft:bedrock
  DIAMOND_ORE:
    cooldown: 3600000
    placeholder: minecraft:bedrock
  ANCIENT_DEBRIS:
    cooldown: 7200000
    placeholder: minecraft:bedrock