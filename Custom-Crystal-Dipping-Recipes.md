Liquid Crystal is a magical fluid unlocked early into midgame. It has weak healing properties and applies a tiny burst of regeneration to entities touching it. If however, items are dropped into it, they can be converted into others, as long as there is a recipe specifying that conversion.

![Crystal Dipping](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/crystal_dipping.png?raw=true)

## Properties
| Entry                | Type                   | Default | Description                                                                                                                                                                                                                                                             |
|----------------------|------------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group                | string                 | empty   | A string that represents a recipe group. Recipes with a common group will   only trigger a single unlock popup, if multiple are unlocked at once. Add a   localization string   "recipeGroup.spectrum.<<your_group_string>>" so the   toast popup is properly localized |
| secret               | boolean                | false   | If true, the recipe will never be listed in recipe listing mods, like REI                                                                                                                                                                                               |
| required_advancement | advancement_identifier | empty   | The advancement a player needs to have to be able to see this recipe.   Spectrum will automatically show a toast to the player when this advancement   has been unlocked and reached the set tier                                                                       |
| ingredient           | ingredient             |         | The item dropped into the fluid                                                                                                                                                                                                                                         |
| result               | item_stack             |         | Output item stack, supports NBT                                                                                                                                                                                                                                         |

## Note
Items that are defined as output in a crystal dipping recipe will never be considered a valid ingredient (to prevent lag-inducing loops)

## Example: Converting Stone to Deepslate
Dropping Stone into Liquid Crystal converts it to Deepslate.

```
{
  "type": "spectrum:liquid_crystal_converting",
  "ingredient": {
    "item": "minecraft:stone"
  },
  "result" : {
    "item": "minecraft:deepslate",
    "count": 1
  }
}
```