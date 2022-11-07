Depending on the recipe tier, the Pigment Pedestal requires a structure built around it. To craft the Pigment Pedestal always requires an active Redstone signal.

![Pigment Pedestal Crafting](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/pigment_pedestal.png?raw=true)

## Properties
* `"group"` (string, default empty): A string that represents a recipe group. Recipes with a common group will only trigger a single unlock popup, if multiple are unlocked at once. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized
* `"secret"` (boolean, default false): If true, the recipe will never be listed in recipe listing mods, like REI
* `"required_advancement"` (advancement identifier, default empty): The advancement a player needs to have to be able to craft this recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked and reached the set tier

* `"pattern"`: A shaped crafting pattern in size up to 3x3. Exactly like in vanilla shaped crafting recipes
* `"key"`: A list of pattern entries mapped to an ingredients (item or tag). Exactly like in vanilla shaped crafting recipes
* `"result"`: Output item stack, supports NBT
* `"tier"` (pedestal tier): The required pedestal tier
* `"time"` (int): Time in ticks this recipe takes to craft
* `"experience"` (float): How much experience should be spawned when crafting is finished
* `"skip_recipe_remainders"` (boolean, optional): If recipe remainders should not be given (like empty buckets by crafting with a water bucket. Defaults to false
* `"cyan"` (int): Required amount of Topaz Powder
* `"magenta"` (int): Required amount of Amethyst Powder
* `"yellow"` (int): Required amount of Citrine Powder
* `"black"` (int): Required amount of Onyx Powder
* `"white"` (int): Required amount of Moonstone Powder
* `"disable_yield_upgrades"` (boolean, optional): When true, yield upgrades does not affect the output of this recipe. Needed for compacting-style recipes (think: iron ingots to iron blocks and back) to prevent item multiplication. Or recipes that should always have a fixed output of 1, but a max stack size >1 (pedestal upgrades, stackable tools, ...). Defaults to false.

## Pedestal Tiers
![Pigment Pedestal GUIs](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/pedestal_guis.png?raw=true)
The four different Pigment Pedestal Tiers can be recognized by their different borders and shown gemstone shards in their GUI

1. "basic": Cyan, Magenta and Yellow pedestal variants
2. "simple": CMY pedestal variant with matching structure
3. "advanced": Onyx pedestal variant with matching structure
4. "complex": Moonstone pedestal variant with matching structure

Keep in mind that players that have not unlocked the "advanced" stage of pedestal crafting most likely do not have access to onyx shards, and therefore onyx powder yet. Same with "complex" crafting and moonstone shards.

If you specify "black": 2 in a "tier": "simple" recipe, chances are players will not be able to craft this recipe when unlocking it.

## Notes
Up to Version 1.4.2 this recipe type used a list of advancements as the field `"required_advancements"` instead of `"required_advancement"`

## Example
The default crafting recipe of the Ender Dropper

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
  "required_advancement": "spectrum:progression/unlock_ender_blocks"
}
```