ReOre includes English (`en`) and Russian (`ru`) message keys under `locales` in `config.yml`.

## Changing the Active Language

Set `locale` at the top level of `config.yml`. Locales supported by default are `en` and `ru`. Run `/reore reload` to apply changes.

## Custom Locales & Cooldown Time Formatting

You can add another key under locales (for example, es or de) and copy all message keys (added, already, block-with-coordinates, cooldown, in-list, in-world, no-selection, non, not, now, reloaded, removed, renewable, resources-in-region, success, syntax-error).

When formatting remaining cooldown time in the action bar, ReOre uses localized plural forms for ru (час/часа/часов, минута/минуты/минут, секунда/секунды/секунд) and en (hour(s), minute(s), second(s)), falling back to English unit names for other locale codes.