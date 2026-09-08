The Potion Workshop can not only be used to [brew Potions](https://github.com/DaFuqs/Spectrum/wiki/Custom-Potion-Workshop-Brewing-Recipes), but can also be used as a provider for all kinds of recipes, using the recipe type described on this page. Spectrum utilizes this type of recipe to make crafting of its liquids easier and more efficient, but you can get creative.

![Potion Workshop Crafting](https://github.com/DaFuqs/Spectrum/blob/wiki_resources/images/recipe/potion_workshop_crafting.png?raw=true)

## Properties
| Entry                          | Type                   | Default         | Description                                                                                                                                                                                                                                                             |
|--------------------------------|------------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group                          | string                 | empty           | A string that represents a recipe group. Recipes with a common group will   only trigger a single unlock popup, if multiple are unlocked at once. Add a   localization string   "recipeGroup.spectrum.<<your_group_string>>" so the   toast popup is properly localized |
| required_advancement           | advancement_identifier | empty           | The advancement a player needs to have to be able to see this recipe. Spectrum will automatically show a recipe unlock toast when this advancement has been gotten                                                                   |
| reveal_secret_advancement             | advancement_identifier | empty   | If set, the recipe shows up as a secret in recipe viewers at first, until the player has the set advancement. You can set a hint by adding a lang key `recipe.spectrum.<recipe_type_id>.secret.<recipe_id>.hint`                                                                                                                                                                                                                                      |
| additional_recipe_viewer_results      | itemstack list         | empty   | Items that will be considered an "output" of the recipe for recipe viewers when pressing "R". Has no gameplay relevance, but is a nice QoL thing for your players, if your recipe does something funky.                                                                                                                                                                                                                                       |
| ingredient1                    | ingredient             |                 | Brewing ingredient. For most potions you should use   "minecraft:nether_wart"                                                                                                                                                                                           |
| ingredient2                    | ingredient             |                 | Brewing ingredient                                                                                                                                                                                                                                                      |
| ingredient3                    | ingredient             |                 | Brewing Ingredient. If it is a Potion with negative efect you should use   "minecraft:fermented_spider_eye"                                                                                                                                                             |
| base_ingredient                | ingredient             |                 | The item identifier used in the filling slot. Usually you want to use   "minecraft:bottle" here                                                                                                                                                                         |
| use_up_base_ingredient         | boolean                | true            | If the item in the `"base_item"` slot will get consumed                                                                                                                                                                                                                 |
| required_experience            | int                    | 0               | The amount of experience drained from the first Experience Provider (like   a Knowledge Gem) in the ingredients.                                                                                                                                                        |
| time                           | int                    | 200             | The crafting time in ticks                                                                                                                                                                                                                                              |
| color                          | int                    | 12595288 (pink) | The color the potion should use                                                                                                                                                                                                                                         |
| result                         | item_stack             |                 | Output item stack, supports NBT                                                                                                                                                                                                                                         |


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