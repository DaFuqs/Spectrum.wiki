As a modpack maker you are able to add additional recipes for the Pigment Pedestal. Depending on the recipe tier, the Pigment Pedestal requires a structure built around it.

## Properties
* "group" (optional): A string that represents a recipe group. Pigment Pedestal recipes that have a group set will only trigger a single unlocking popup, if multiple are unlocked at once. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* "pattern": A shaped crafting pattern in size up to 3x3. Exactly like in vanilla shaped crafting recipes
* "key": A list of pattern entries mapped to an ingredients (item or tag). Exactly like in vanilla shaped crafting recipes
* "result" (itemstack): Output item stack. Exactly like in vanilla recipes
* "tier" (pedestal tier): The required pedestal tier
* "time" (int): Time in ticks this recipe needs to craft
* "experience" (float): How much experience should be spawned per 1 crushed ingredient
* "cyan" (int): Required amount of Topaz Powder
* "magenta" (int): Required amount of Amethyst Powder
* "yellow" (int): Required amount of Citrine Powder
* "black" (int): Required amount of Onyx Powder
* "white" (int): Required amount of Moonstone Powder
* "required_advancements" (string list, optional): A list of advancements a player must have unlocked to craft his recipe. A list of advancements a player must have unlocked to craft his recipe. Spectrum will automatically show a toast to the player when these advancements have all been unlocked and the player can now craft this recipe
* "disable_yield_upgrades" (boolean, optional): When true, yield upgrades does not affect the output of this recipe. Needed for compacting-style recipes (think: iron ingots to iron blocks and back) to prevent item multiplication. Or recipes that should always have a fixed output of 1, but a max stack size >1 (pedestal upgrades, stackable tools, ...). Defaults to false.

## Pedestal Tiers
1. "basic": Cyan, Magenta and Yellow pedestal variants
2. "simple": CMY pedestal variant with matching structure
3. "advanced": Onyx pedestal variant with matching structure
4. "complex": Moonstone pedestal variant with matching structure

Keep in mind that players that have not unlocked the "advanced" stage of pedestal crafting most likely do not have access to onyx shards, and therefore onyx powder yet. Same with "complex" crafting and moonstone shards.

If you specify "black": 2 in a "tier": "simple" recipe, chances are players will not be able to craft this recipe when unlocking it.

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
  "required_advancements": ["spectrum:progression/unlock_ender_blocks"]
}
```