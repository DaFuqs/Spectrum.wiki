The Fusion Shrine requires a structure and an optional liquid to craft a list of item stacks into a single output stack.

![Fusion Crafting](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/fusion_shrine.png?raw=true)

## Properties
* "group" (optional): A string that represents a recipe group. Fusion shrine recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* "ingredients": A list of ingredients (item or tag). Max of 7 entries
* "result": Output item stack, supports NBT. If all input stacks have a count > 1 the output count will je adjusted accordingly
* "time" (int): Time in ticks this recipe takes to craft
* "experience" (float): How much experience should be spawned per 1 crushed ingredient
* "fluid" (fluid identifier, optional): The fluid that has to be in the shrine (omitting it means the shrine has to be empty)
* "required_advancement" (optional): The advancement a player must have to be able to craft his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked and the player is able to craft this recipe
* "world_conditions" (optional): A list of conditions about the world that have to be met for the crafting to progress
* "start_crafting_effect" (crafting effect, optional): The effect that should play on the last crafting tick
* "during_crafting_effects" (crafting effect, can be empty): The effect that should play while crafting. If it is a list the effects will be played in order, with each effect playing the same amount of time
* "finish_crafting_effect" (crafting effect, optional): The effect that should play on the last crafting tick
* "description" (optional): A localization string explaining the recipe (like the requirements). Is shown via Roughly Enough Items
* "disable_yield_upgrades" (boolean, optional): When true, yield upgrades does not affect the output of this recipe. Needed for compacting-style recipes (think: iron ingots to iron blocks and back) to prevent item multiplication. Or recipes that should always have a fixed output of 1, but a max stack size >1 (pedestal upgrades, stackable tools, ...). Defaults to false.

## World Conditions
All available conditions are listed here:
https://github.com/DaFuqs/Spectrum/blob/master/src/main/java/de/dafuqs/spectrum/recipe/fusion_shrine/FusionShrineRecipeWorldCondition.java

## Crafting Effects
All available effects are listed here:
https://github.com/DaFuqs/Spectrum/blob/master/src/main/java/de/dafuqs/spectrum/recipe/fusion_shrine/FusionShrineRecipeWorldEffect.java

## Example
Fusing an amethyst, citrine and topaz shard into an onyx shard.

```
{
  "type": "spectrum:fusion_shrine",
  "time": 300,
  "experience": 2.0,
  "fluid": "minecraft:lava",
  "ingredients": [
    {
      "item": "spectrum:topaz_shard"
    },
    {
      "item": "minecraft:amethyst_shard"
    },
    {
      "item": "spectrum:citrine_shard"
    }
  ],
  "result" : {
    "item": "spectrum:onyx_shard"
  },
  "required_advancement": "spectrum:collect_all_basic_pigments_besides_brown",
  "world_conditions": [
    "new_moon",
    "midnight"
  ],
  "start_crafting_effect": "weather_rain",
  "during_crafting_effects": [ "visual_explosions_on_shrine", "nothing", "visual_explosions_on_shrine" ],
  "finish_crafting_effect": "lightning_on_shrine",
  "description": "spectrum.recipe.fusion_shrine.explanation.onyx_shard"
}
```