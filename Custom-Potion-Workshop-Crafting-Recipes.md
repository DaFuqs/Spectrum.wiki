The Potion Workshop can not only be used to [brew Potions](https://github.com/DaFuqs/Spectrum/wiki/Custom-Potion-Workshop-Brewing-Recipes), but can also be used as a provider for all kinds of recipes, using the recipe type described on this page. Spectrum utilizes this type of recipe to make crafting of its liquids easier and more efficient, but you can get creative.

![Potion Workshop Crafting](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/potion_workshop_crafting.png?raw=true)

## Properties
* `"group"` (string, optional): A string that represents a recipe group. Potion Workshop Recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* `"base_ingredient"` (ingredient): The item identifier used in the filling slot. Usually you want to use "minecraft:bottle" here
* `"use_up_base_ingredient"` (boolean): If the item in the `"base_item"` slot will get consumed
* `"required_experience"` (int): The amount of experience drained from the first Experience Provider (like a Knowledge Gem) in the ingredients.
* `"ingredient1"` (ingredient): First input ingredient
* `"ingredient2"` (ingredient): Second input ingredient
* `"ingredient3"` (ingredient): Third input ingredient
* `"time"` (int): The crafting time in ticks. Defaults to 200
* `"color"` (int): The color the potion should use. Default: pink (12595288)
* `"result"` (ItemStack): Output item stack, supports NBT
* `"required_advancement"` (advancement identifier): The advancement a player must have to be able to craft his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked

## Example: Creating Liquid Crystal
Using Pigments and Sparklestone to create Buckets of Liquid Crystal

```
{
  "type": "spectrum:potion_workshop_crafting",
  "base_ingredient": {
    "item": "minecraft:bucket"
  },
  "use_up_base_ingredient": true,
  "color": 11972050,
  "ingredient1": {
    "item": "spectrum:pink_pigment"
  },
  "ingredient2": {
    "item": "spectrum:yellow_pigment"
  },
  "ingredient3": {
    "item": "spectrum:sparklestone_gem"
  },
  "result" : {
    "item": "spectrum:liquid_crystal_bucket"
  }
}
```

## Example: Creating Lava
The creation of Lava by utilising a Wet Lava Sponge. The Wet Lava Sponge will not get used up.

```
{
  "type": "spectrum:potion_workshop_crafting",
  "base_ingredient": {
    "item": "spectrum:wet_lava_sponge"
  },
  "use_up_base_ingredient": false,
  "color": 13387304,
  "ingredient1": {
    "item": "minecraft:bucket"
  },
  "ingredient2": {
    "item": "minecraft:magma_block"
  },
  "ingredient3": {
    "item": "spectrum:orange_pigment"
  },
  "result" : {
    "item": "minecraft:lava_bucket"
  }
}
```