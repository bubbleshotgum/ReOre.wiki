WorldEdit is an **optional** dependency (`softdepend: [WorldEdit]`). You can use single-block `/reore add <x> <y> <z>` and `/reore remove <x> <y> <z>` without WorldEdit installed.

## Bulk Adding & Removing

1. Select a region in your current world using WorldEdit.
2. Run `/reore add` (without coordinates) to register all blocks in the selection whose type matches an entry in `resources` and are not already registered.
3. Run `/reore remove` (without coordinates) to unregister matching blocks within the selection.

> **Note**: Only blocks whose material is defined in `config.yml` under `resources` are eligible when adding via a WorldEdit selection. If no selection is present in the current world, ReOre sends the `no-selection` message.