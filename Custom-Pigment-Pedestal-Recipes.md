As a modpack maker you are able to add additional recipes for the Pigment Pedestal. Depending on the recipe tier the Pigment Pedestal requires a structure built around it.

## Properties
* "group" (optional): A string that represents a recipe group. Pigment Pedestal recipes that have a group set will only trigger a single unlocking popup, if multiple are unlocked at once. Add a localisation string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* "pattern": A shaped crafting pattern in size up to 3x3. Exactly like in crafting table recipes
* "key": A list of pattern entries mapped to an ingredients (item or tag). Exactly like in crafting table recipes
* "result" (itemstack): Output item stack; 1 ingredient can have >1 items as result, but not less than 1
* "tier" (pedestal tier): The required pedestal tier
* "time" (int): Time in ticks this recipes needs to craft
* "experience" (float): How much experience should be spawned per 1 crushed ingredient
* "cyan" (int): Required amount of Topaz Powder
* "magenta" (int): Required amount of Amethyst Powder
* "yellow" (int): Required amount of Citrine Powder
* "black" (int): Required amount of Onyx Powder
* "white" (int): Required amount of Moonstone Powder
* "required_advancements" (optional): A list of advancements a player must have unlocked to craft his recipe. Will automatically show an unlock toast when advancement has been unlocked.
* "world_conditions" (optional): A list of conditions about the world that have to be met for the crafting to progress
* "start_crafting_effect" (optional): The effect that should play on the last crafting tick
* "during_crafting_effects" (optional): The effect that should play while crafting. If it is a list the effects will be played in order, with each effect playing the same amount of time
* "finish_crafting_effect" (optional): The effect that should play on the last crafting tick
* "description" (optional): A localization string explaining the recipe (like the requirements). Is shown via Roughly Enough Items

## Pedestal Tiers
1. basic: Cyan, Magenta and Yellow variants
1. simple: CMY variant with matching structure
1. advanced: Onyx variant with matching structure
1. complex: Moonstone variant with matching structure

Keep in mind that players that have not unlocked the "advanced" stage of pedestal crafting most likely do not have access to onyx shards, and therefore onyx powder yet. Same with "complex" crafting and moonstone shards.

If you specify "black:2" in a "tier:simple" recipe chances are high, players will not be able to craft this recipe yet.

## Example
The default crafting recipe of the ender dropper

```
{
  "type": "spectrum:pedestal",
  "time": 1200,
  "tier": "simple",
  "cyan": 2,
  "magenta": 4,
  "yellow": 0,
  "white": 0,
  "black": 0,
  "experience": 2.0,
  "pattern": [
    "BSB",
    "BPB",
    "BRB"
  ],
  "key": {
    "P": {
      "item": "spectrum:blue_pigment"
    },
    "S": {
      "item": "spectrum:ender_treasure"
    },
    "B": {
      "item": "minecraft:polished_blackstone"
    },
    "R": {
      "item": "minecraft:redstone"
    }
  },
  "result" : {
    "item": "spectrum:ender_dropper",
    "count": 1
  },
  "required_advancements": ["spectrum:progression/unlock_ender_blocks"]
}
```