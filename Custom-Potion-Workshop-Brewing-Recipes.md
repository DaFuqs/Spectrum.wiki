The Potion Workshop is Spectrums Way of creating various Potions and Tipped Arrows. Here the Potion Pendant can be filled with Effects, too. The main differences to the vanilla Brewing Stand are:
* Instead of Blaze Rods, crafting requires a Mermaids Gem per crafting cycle
* Brewing is done in a single step
* Players can choose from a wide range of Reagents to increase the properties of their Potions
* Cheaper Creation of Tipped Arrows, more similar to Bedrock Edition efficiency

![Potion Workshop Brewing](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/potion_workshop_brewing.png?raw=true)

## Properties
* `"group"` (string, default empty): A string that represents a recipe group. Recipes with a common group will only trigger a single unlock popup, if multiple are unlocked at once. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized
* `"secret"` (boolean, default false): If true, the recipe will never be listed in recipe listing mods, like REI
* `"required_advancement"` (advancement identifier, default empty): The advancement a player needs to have to be able to craft this recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked and reached the set tier

* `"time"` (int): The brewing time in ticks. Defaults to 200
* `"effect"`: The Potion effect that is brewed
* `"ingredient1"` (item): Item that gets used as potion brewing ingredient. For most potions you should use "minecraft:nether_wart"
* `"ingredient2"` (item): Item that gets used as potion brewing ingredient
* `"ingredient3"` (item): Item that gets used as potion brewing ingredient. If it is a Potion with negative efect you should use "minecraft:fermented_spider_eye"
* `"base_duration_ticks"` (int): The default duration of this effects common potion. This value can be increased / shortened by the player using reagents
* `"potency_modifier"` (float): How hard it should be to get Potions with higher level effects. Use values <1.0 for powerful Potions, like Wither, or >1.0 for weak effects, like Slowness (Vanilla uses Slowness IV as its improved Potion effect). Use 0.0 for Effects that have no increased Effect, like Invisibility or Fire Resistance
* `"color"` (int): The color the potion should use. Default: the color of the main effect
* `"applicable_to_potions"` (boolean): If Potions can be brewed by this recipe
* `"applicable_to_tipped_arrows"` (boolean): If tipped arrows can be created by this recipe
* `"applicable_to_potion_fillables"` (boolean): If Potion Fillables, like Potion Pendants, can be filled by this recipe

## Example
The builtin recipe for Spectrums way of brewing Fire Resistance Potions. It uses the same ingredients like brewing in a Brewing Stand and the same base duration of 3.600 ticks. It can be brewed as soon as the potion workshop is unlocked.

```
{
  "type": "spectrum:potion_workshop_brewing",
  "ingredient1": {
    "item": "minecraft:nether_wart"
  },
  "ingredient2": {
    "item": "minecraft:amethyst_shard"
  },
  "effect": "minecraft:haste",
  "base_duration_ticks": 3600,
  "potency_modifier": 1.0,
  "applicable_to_potions": true,
  "applicable_to_tipped_arrows": true,
  "applicable_to_potion_fillables": true,
  "required_advancement": "spectrum:progression/unlock_potion_workshop"
}
```