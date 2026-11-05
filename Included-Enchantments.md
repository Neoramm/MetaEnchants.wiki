# Included Enchantments

MetaEnchants comes with twenty-four example enchantments. They are real, working enchantments and a collection of ideas: open their files in `plugins/MetaEnchants/enchants` to see how each one is written.

The files are created the first time the plugin runs, only if the `enchants` folder doesn't exist yet. You can edit their names and descriptions as you wish.

| Id (file) | Name | Rarity | Max level | Works on | What it does |
|---|---|---|---|---|---|
| `seismic-slam` | Seismic Slam | Rare | 3 | Swords, axes and the mace, in the main hand | Chance of launching the enemy into the air and adding extra damage. Cooldown of 3 seconds. |
| `vampirism` | Vampirism | Epic | 5 | Swords and axes, in the main hand | Heals the player a little with every strong hit. |
| `storm` | Storm | Legendary | 2 | Bows and crossbows, in either hand | Arrows can call a lightning bolt (only visual) on the target and add extra damage. Treasure. |
| `wisdom` | Wisdom | Uncommon | 3 | Mining tools, in the main hand | Blocks drop more experience. |
| `frost` | Frost | Rare | 3 | Chestplates | When something hits you, it may get slowed by the cold. |
| `swiftness` | Swiftness | Uncommon | 2 | Boots | Constant speed while wearing the boots. |
| `cushioning` | Cushioning | Common | 4 | Boots | Reduces fall damage by 20% per level. |
| `fragility` | Curse of Fragility | Curse | 1 | Anything with durability | The item loses durability twice as fast. A curse and a treasure. |
| `soulbound` | Soulbound | Legendary | 1 | Anything with durability | The item stays with you when you die, once: the enchantment is used up. Its books look like an echo shard and stack up to 16. |
| `lumberjack` | Lumberjack | Rare | 3 | Axes, in the main hand | Breaking a log fells 10 logs per level of the tree; at level III, the whole tree with its leaves. Applying its book by dragging costs 3 levels per level. |
| `telepathy` | Telepathy | Uncommon | 1 | Mining tools, in the main hand | The drops of mined blocks go straight into the inventory. |
| `smelting` | Smelting | Rare | 1 | Pickaxes, in the main hand | Mined ores drop their smelted ingot. Incompatible with Silk Touch. |
| `nocturnal` | Nocturnal | Uncommon | 1 | Helmets | Night vision while wearing the helmet. |
| `springs` | Springs | Common | 3 | Boots | Jump Boost of the same level as the enchantment, except while sneaking. |
| `vitality` | Vitality | Epic | 3 | Chestplates | One extra heart of maximum health per level. |
| `lacerate` | Lacerate | Rare | 3 | Axes, in the main hand | Chance of making the enemy bleed for a few seconds. Cooldown of 4 seconds. |
| `thunderlord` | Thunderlord | Epic | 3 | Swords, in the main hand | Chance of striking the enemy with lightning that hurts it. The cooldown gets shorter at higher levels. Incompatible with Fire Aspect. |
| `executioner` | Executioner | Rare | 3 | Swords and axes, in the main hand | 10% more damage per level against enemies with 6 health or less. |
| `retribution` | Retribution | Rare | 3 | Chestplates | Chance of returning part of the damage to the attacker. Incompatible with Thorns and Frost. |
| `glacial` | Glacial | Rare | 2 | Bows and crossbows, in either hand | Arrows can slow and freeze the target. Incompatible with Storm. |
| `grappling` | Grappling | Uncommon | 3 | Fishing rods, in either hand | When the hook gets stuck in the ground, it pulls the player towards it. |
| `replenish` | Replenish | Uncommon | 1 | Hoes, in the main hand | Fully grown crops are planted again when broken. |
| `excavator` | Excavator | Legendary | 1 | Pickaxes and shovels, in the main hand | Mines a 3x3 area at once; sneaking mines a single block. Applying its book by dragging costs 10 levels. Treasure. |
| `burden` | Curse of Burden | Curse | 2 | Any armor | Each cursed piece makes the player 5% slower per level; the levels of all pieces add up. A curse and a treasure. |

## What each one teaches

- **`seismic-slam`**: the `attack` event, a chance that depends on the level, `set-damage`, `velocity` and a `cooldown`.
- **`vampirism`**: `heal` on the player (`entity: "{player}"`) and capping a result with `min()`.
- **`storm`**: the `bow-hit` event and the `lightning` action. Its `slots` are `[hand]` because bows are shot with either hand.
- **`wisdom`**: `block-break` and `set-exp`.
- **`frost`**: the `defend` event and `effect` on the attacker.
- **`swiftness`**: the `passive` event with `effect`.
- **`cushioning`**: the `damaged` event with the `cause` condition.
- **`fragility`**: a curse, a treasure and `activation: event-item`, with the `player-item-damage` event.
- **`soulbound`**: an enchantment with no triggers at all, only options: [`soulbound`](Creating-An-Enchantment#soulbound), a [type](Types) with a limit, and a [book](Books) that looks like another item and stacks.
- **`lumberjack`**: a [description per level](Tooltips#a-different-description-for-each-level), the `fell-tree` action, two triggers split by level, and a [`price`](Applying-Enchantments#price).
- **`telepathy`**, **`smelting`** and **`replenish`**: [actions that last](../Actions#actions-that-last) without options (`telekinesis`, `autosmelt`, `replant-crops`) in `passive`. They stop by themselves when the item leaves the hand.
- **`nocturnal`** and **`springs`**: `permanent-effect` in `passive`, with a level that comes from `{level}` and a condition (`sneaking: false`).
- **`vitality`**: the `attribute` action with `add`, and `stack: highest`.
- **`lacerate`**: the `bleed` action with a calculated number of hits.
- **`thunderlord`**: a description per level, the `smite` action and a `cooldown` calculated from `{level}`.
- **`executioner`**: a calculation about the target (`{target.health}`) as a condition.
- **`retribution`**: the `defend` event with `damage` on the attacker (`entity: "{target}"`), and an incompatibility with another MetaEnchants enchantment.
- **`glacial`**: `bow-hit` with `effect` and `freeze` on the target, with times calculated from `{level}`.
- **`grappling`**: the `hook-in-ground` event and `pull-to-location`.
- **`excavator`**: `mine-radius` with `prevent-triggers`, and a `price` without `per-level`.
- **`burden`**: a curse on several armor pieces with `slots: [armor]` and `stack: sum`, and an `attribute` with a negative `multiply`.

## Using them as a base

- To **edit** one: change the file. Numbers and items need a restart; descriptions and triggers only a `/metaenchants reload`. See [Getting Started](Getting-Started#restart-or-reload).
- To **remove** one: delete its file and restart. Items that already have it keep working until the enchantment is gone, then the game ignores it.
- To **make a new one** from an example: copy the file with a new name.
- To **start over** with the originals: delete the `enchants` folder and restart. Careful: this deletes your own changes too.
