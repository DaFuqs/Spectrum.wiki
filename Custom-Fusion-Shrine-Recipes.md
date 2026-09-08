The Fusion Shrine requires a structure and a liquid to craft a list of item stacks into a single output stack.

![Fusion Crafting](https://github.com/DaFuqs/Spectrum/blob/wiki_resources/images/recipe/fusion_shrine.png?raw=true)

## Properties
| Entry                   | Type                         | Default | Description                                                                                                                                                                                                                                                                                                             |
|-------------------------|------------------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group                   | string                       | empty   | A string that represents a recipe group. Recipes with a common group will only trigger a single unlock popup, if multiple are unlocked at once. Add a localization string `recipeGroup.spectrum.<<your_group_string>>` so the toast popup is properly localized                                                 |
| required_advancement    | advancement_identifier       | empty   | The advancement a player needs to have to be able to see this recipe. Spectrum will automatically show a recipe unlock toast when this advancement has been gotten                                                                                                                   |
| reveal_secret_advancement             | advancement_identifier | empty   | If set, the recipe shows up as a secret in recipe viewers at first, until the player has the set advancement. You can set a hint by adding a lang key `recipe.spectrum.<recipe_type_id>.secret.<recipe_id>.hint`                                                                                                                                                                                                                                      |
| additional_recipe_viewer_results      | itemstack list         | empty   | Items that will be considered an "output" of the recipe for recipe viewers when pressing "R". Has no gameplay relevance, but is a nice QoL thing for your players, if your recipe does something funky.                                                                                                                                                                                                                                       |
| ingredients             | ingredient list <= 7 entries |         | The ingredients                                                                                                                                                                                                                                                                                                         |
| time                    | int                          | 200     | Time in ticks this recipe takes to craft                                                                                                                                                                                                                                                                                |
| experience              | float                        | 0       | How much experience should be spawned                                                                                                                                                                                                                                                                                   |
| fluid                   | [fluid ingredient](https://github.com/DaFuqs/Spectrum/wiki/Fluid-Ingredients)             | empty   | The fluid ingredient that has to be in the shrine (omitting it means the shrine has to be empty)                                                                                                                                                                                                                                 |
| world_conditions        | world_condition list         | empty   | See [WorldConditions](#WorldConditions). A list of conditions about the world that have to be met for the crafting to progress.                                                                                                                                                                                                                        |
| start_crafting_effect   | crafting_effect              | nothing | See [WorldEffects](#WorldEffects). The effect playing on the last crafting tick                                                                                                                                                                                                                                                                   |
| during_crafting_effects | crafting_effect list         | empty   | See [WorldEffects](#WorldEffects). The effects playing while crafting. Will be played in order, with each effect playing the same amount of time                                                                                                                                                                     |
| finish_crafting_effect  | crafting_effect              | nothing | See [WorldEffects](#WorldEffects). The effect playing on the last crafting tick                                                                                                                                                                                                                                                                   |
| description             | text component               | empty   | Text you can use for explaining recipe details, like the requirements, or adding flavor. Is shown in recipe viewers                                                                                                                                                                                                                |
| disable_yield_upgrades  | boolean                      | false   | When true, yield upgrades does not affect the output of this recipe. Needed for compacting-style recipes (think: iron ingots to iron blocks and back) to prevent item multiplication. Or recipes that should always have a fixed output of 1, but a max stack size >1 (pedestal upgrades, stackable tools, ...) |
| copy_nbt                | boolean                      | false   | When true, copes the nbt custom name, enchants, ...) of the first item in the recipe |
| result                  | item_stack                   |         | Output item stack, supports NBT                                                                                                                                                                                                                                                                                         |

### WorldConditions
A list of checks running against the world. All conditions have to validate to true for the recipe to start crafting.

- `[] world_conditions`
  - `{}`
    - `(String) type`: `"dimension"`
    - `(Identifier[]) worlds`: A list of dimension names, like `minecraft:overworld`. True if in one of those dimensions
  - `{}`
    - `(String) type`: `"moon_phase"`
    - `(int) moon_phase`: The required moon phase (0-8)
    - `(String) moon_phase`: Takes `"full_moon"` (0) or `"new_moon"` (4)
  - `{}`
    - `(String) type`: `"time_of_day"`
    - `(String) time`: The required time. Possible values: `"day"`, `"noon"`, `"night"`, `"sunrise"`, `"sunset"`, `"midnight"`
  - `{}`
    - `(String) type`: `"weather"`
    - `(String) weather_condition`: The required weather condition. Possible values: `"clear_sky"`, `"rain"` (rain or thunder), `"strict_rain"` (rain without thunder), `"thunder"`, and `"not_thunder"` (clear weather or rain)
  - `{}`
    - `(String) type`: `"command"`
    - `(String) command`: The command that gets executed. True if the command returns > 0

#### Example
```json
"world_conditions": [
  {
    "type": "time_of_day",
    "time": "midnight"
  }
]
```

### WorldEffects
An effect playing around the Fusion Shrine, ranging from particles to sounds, explosions or lightning strikes.
- [All available effects from Spectrum](https://github.com/DaFuqs/Spectrum/blob/1.20.1-main/src/main/java/de/dafuqs/spectrum/registries/SpectrumFusionShrineWorldEffects.java) (Other mods are able to register more).
- Entries starting with `/` will be interpreted and executed as commands

## Example
Fusing an amethyst, citrine and topaz shard into an onyx shard while causing rain to start.
```json
{
  "type": "spectrum:fusion_shrine",
  "time": 480,
  "experience": 2.0,
  "fluid": {
    "fluid": "minecraft:lava"
  },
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
  "result": {
    "item": "spectrum:onyx_shard"
  },
  "required_advancement": "spectrum:collect_all_basic_pigments_besides_brown",
  "world_conditions": [
    {
      "type": "time_of_day",
      "time": "midnight"
    },
    {
      "type": "moon_phase",
      "moon_phase": "new_moon"
    }
  ],
  "start_crafting_effect": "weather_thunder_short",
  "during_crafting_effects": [
    "visual_explosions_on_shrine",
    "nothing",
    "visual_explosions_on_shrine"
  ],
  "finish_crafting_effect": "lightning_on_shrine",
  "description": "spectrum.recipe.fusion_shrine.explanation.onyx_shard"
}
```