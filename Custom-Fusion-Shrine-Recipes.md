The Fusion Shrine requires a structure and an optional liquid to craft a list of item stacks into a single output stack.

![Fusion Crafting](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/fusion_shrine.png?raw=true)

## Properties
| Entry                   | Type                         | Default | Description                                                                                                                                                                                                                                                                                                             |
|-------------------------|------------------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group                   | string                       | empty   | A string that represents a recipe group. Recipes with a common group will   only trigger a single unlock popup, if multiple are unlocked at once. Add a   localization string   "recipeGroup.spectrum.<<your_group_string>>" so the   toast popup is properly localized                                                 |
| secret                  | boolean                      | false   | If true, the recipe will never be listed in recipe listing mods, like REI                                                                                                                                                                                                                                               |
| required_advancement    | advancement_identifier       | empty   | The advancement a player needs to have to be able to see this   recipe.   Spectrum will automatically   show a toast to the player when this advancement   has been unlocked and reached the set tier                                                                                                                   |
| ingredients             | ingredient list <= 7 entries |         | The ingredients                                                                                                                                                                                                                                                                                                         |
| time                    | int                          | 200     | Time in ticks this recipe takes to craft                                                                                                                                                                                                                                                                                |
| experience              | float                        | 0       | How much experience should be spawned                                                                                                                                                                                                                                                                                   |
| fluid                   | fluid_identifier             | empty   | The fluid that has to be in the shrine (omitting it means the shrine has   to be empty)                                                                                                                                                                                                                                 |
| world_conditions        | world_condition list         | empty   | A list of conditions about the world that have to be met for the crafting   to progress. Optional                                                                                                                                                                                                                       |
| start_crafting_effect   | crafting_effect              | nothing | The effect that should play on the last crafting tick                                                                                                                                                                                                                                                                   |
| during_crafting_effects | crafting_effect              | empty   | The effect that should play while crafting. If it is a list the effects   will be played in order, with each effect playing the same amount of time                                                                                                                                                                     |
| finish_crafting_effect  | crafting_effect list         | nothing | The effect that should play on the last crafting tick                                                                                                                                                                                                                                                                   |
| description             | string                       | empty   | A localization string explaining the recipe (like the requirements). Is   shown via Roughly Enough Items                                                                                                                                                                                                                |
| disable_yield_upgrades  | boolean                      | false   | When true, yield upgrades does not affect the output of this recipe.   Needed for compacting-style recipes (think: iron ingots to iron blocks and   back) to prevent item multiplication. Or recipes that should always have a   fixed output of 1, but a max stack size >1 (pedestal upgrades, stackable   tools, ...) |
| result                  | item_stack                   |         | Output item stack, supports NBT                                                                                                                                                                                                                                                                                         |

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