The Midnight Solution is an aggressive, acid-like, fluid which hurts living entities touching it (and drop their "player only" drops). If however, items are dropped into it, they can be converted into others, as long as there is a recipe specifying that conversion.

![Midnight Dipping](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/midnight_dipping.png?raw=true)

## Properties
| Entry                | Type                   | Default | Description                                                                                                                                                                                                                                                             |
|----------------------|------------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group                | string                 | empty   | A string that represents a recipe group. Recipes with a common group will   only trigger a single unlock popup, if multiple are unlocked at once. Add a   localization string   "recipeGroup.spectrum.<<your_group_string>>" so the   toast popup is properly localized |
| secret               | boolean                | false   | If true, the recipe will never be listed in recipe listing mods, like REI                                                                                                                                                                                               |
| required_advancement | advancement_identifier | empty   | The advancement a player needs to have to be able to see this recipe.   Spectrum will automatically show a toast to the player when this advancement   has been unlocked and reached the set tier                                                                       |
| ingredient           | ingredient             |         | The item dropped into the fluid                                                                                                                                                                                                                                         |
| result               | item_stack             |         | Output item stack, supports NBT                                                                                                                                                                                                                                         |

## Note
Items that are defined as output in a midnight dipping recipe will never be considered a valid ingredient (to prevent lag-inducing loops)

## Example: Converting Stone to Blackstone
Dropping Stone into Midnight Solution converts it to Blackstone.

```
{
  "type": "spectrum:midnight_solution_converting",
  "ingredient": {
    "item": "minecraft:stone"
  },
  "result" : {
    "item": "minecraft:blackstone",
    "count": 1
  }
}
```