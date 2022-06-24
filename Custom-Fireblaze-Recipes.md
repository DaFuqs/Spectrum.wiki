The Crystallarieum can be best described as a player created, ink-powered artificial Budding Block. In contrast to normal Budding Blocks, this one can only grow Resources on it's top, but it can grow a a wide range of crystal materials (chemically speaking, refined metals are crystals, too!)

![Crystallarieum Growing](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/fireblaze_smelting.png?raw=true)

## Properties
* `"group"` (string, optional): A string that represents a recipe group. Recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* `"ingredient"` (ingredient): The ingredient that has to be thrown on top of the Crystallarieum
* `"experience"` (float): How much experience should be granted for a single smelted item
* `"results"` (list of items + counts + nbts): Output item stacks. Count as floats supports NBT.
* `"required_advancement"` (advancement identifier, optional): The advancement a player must have to be able to craft his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked

## Example: Smelting Native Iron

```
{
  "type": "spectrum:fireblaze",
  "ingredient": {
    "item": "spectrum:native_iron"
  },
  "time": 800,
  "experience": 1.0,
  "results": [
    {
      "item": "minecraft:iron_ingot",
      "count": 2
    },
    {
      "item": "minecraft:iron_nugget",
      "count": 3
    }
  ]
}
```