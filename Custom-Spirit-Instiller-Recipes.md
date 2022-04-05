The Spirit Instiller is a Structure unlocked in Midgame. The structure features two item bowls to put items into and the Spirit Instiller itself, which holds another item. Lore-wise the Spirit Instiller is used to combine the two items in the Item Bowls using the center item on the Spirit Instiller itself.

![Spirit Instiller Crafting](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/spirit_instiller_crafting.png?raw=true)

## Properties
* `"group"` (string, optional): A string that represents a recipe group. Recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* `"ingredient1"` (ingredient): The item identifier used in one of the Item Bowls
* `"ingredient2"` (ingredient): The item identifier used in the other Item Bowl
* `"center_ingredient"` (ingredient): The item identifier used on the Spirit Instiller
* `"time"` (int, optional): The crafting time in ticks. Defaults to 200
* `"experience"` (float): How much experience should be spawned when crafting is finished
* `"result"` (ItemStack): Output item stack, supports NBT
* `"disable_yield_and_efficiency_upgrades"` (boolean, optional): When true, yield and efficiency upgrades do not affect the output of this recipe. Defaults to false.
* `"required_advancement"` (advancement identifier, optional): The advancement a player must have to be able to craft his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked

## Example: Creating the Ominous Sapling
The creation of the Ominous Sapling by combining a common Sapling with a Spectral Shard using Vegetal as binding agent.

```
{
  "type": "spectrum:spirit_instiller",
  "time": 800,
  "experience": 4.0,
  "ingredient1": {
    "tag": "minecraft:saplings"
  },
  "ingredient2": {
    "item": "spectrum:spectral_shard"
  },
  "center_ingredient": {
    "item": "spectrum:vegetal"
  },
  "result" : {
    "item": "spectrum:ominous_sapling"
  },
  "required_advancement": "spectrum:lategame/spectrum_lategame"
}
```