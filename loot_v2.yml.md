## Overview
The new configure file consists of two big sections:
- `lootItems`: Defines the items to be dropped
- `dropMap`: Defines the item drop distribution for each level

All ranges are represented by string: `String.format("%d-%d", min, max)`

## lootItems
- `lootItems.{itemName}.item` The item to be dropped. Bukkit's `ItemStack` class.
- `lootItems.{itemName}.amountRange` Amount of the item. This will overwrite the amount in `item`
- `lootItems.{itemName}.damageRange` The damageValue of the item. This will overwrite the damageValue in `item`
- `lootItems.{itemName}.extraEnchants` Extra Enchantments `Map<EnchantmentName, LevelRangePair>`. This will be added to `item`
- `lootItems.{itemName}.commands` List of commands to be executed when an infernalMob is killed. `{player}` will be replaced by killer's name. `List<String>`

## dropMap
`dropMap.level-{level}.{itemName}`: The weight of {itemName} if a Lv.{level} infernalMob is killed.

For example:
``` yaml
dropMap.level-1.itemA: 1.0
dropMap.level-1.itemB: 2.0
dropMap.level-2.itemA: 2.0
dropMap.level-2.itemB: 1.0
```
If a level 1 mob killed, A & B will be dropped with the ratio 1:2  
If a level 2 mob killed, A & B will be dropped with the ratio 2:1
## Difference compared to old config
- Random item name is no longer supported
- Random lore line is no longer supported
- mobType specific item drop is no longer supported
- enchantments cannot be added by chance
## How to update?
1. Close server
2. Backup old config
3. Replace old jar file with new ones
4. Start the server
5. Now the `loot_v2.yml` file should be automatically created.
6. Now you can remove `loot.yml`
## How to check chance?
```
/im checkchance level {level}: What items a Lv.{level} infernalMob will drop?
/im checkchance item {itemName}: If an {itemName} is dropped, which level the infernalMob could be?
```
## In-game edit
You can add an item as looting by issuing `/im addloot <itemName>`. You must hold the item in main hand.  
For the following four special configurations, you have to modify the config file manually:
- random damageValue
- random stack size
- random enchantment level
- customized commands

You can set item drop weight by issuing `/im addloot <level> <itemName> <weight>`.  
This command will set the drop weight of \<itemName\> for Lv.\<level\> infernal mobs to \<weight\>.  
Note that a zero or negative weight will remove the drop form that level.