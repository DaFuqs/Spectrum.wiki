The Potion Workshop is Spectrums Way of creating various Potions and Tipped Arrows. Here the Potion Pendant can be filled with Effects, too.


Enchantment Upgrade recipes in the Enchanter differ quite a bit from other recipe types. Specififally that you need just a single recipe.json to specify an upgrade path for all enchantment levels all in one.
As for normal recipes the Enchanter requires a structure with 8 Item Bowls, making the input 9 items, with a tenth item to supply experience (Usually a Knowledge Gem). The bowls have to be filled with a specified amount of a single item and an enchanted book with the enchantment wished to upgrade. The result is always an Enchanted Book with a level equal to the previous level + 1.

![Potion Workshop Brewing](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/potion_workshop_brewing.png?raw=true)

## Properties
* "group" (optional): A string that represents a recipe group. Potion Worksop Recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* "effect": The Potion effect that is brewed
* "required_advancement" (optional): The advancement a player must have to be able to brew his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked and the player is able to craft this recipe

## Example

```
{
  "type": "spectrum:enchantment_upgrade",
  "enchantment": "spectrum:treasure_hunter",
  "levels": [
    {
      "experience": 100,
      "item": "spectrum:light_blue_pigment",
      "item_count": 8
    },
    {
      "experience": 1000,
      "item": "spectrum:light_blue_pigment",
      "item_count": 64
    }
  ],
  "required_advancement": "spectrum:progression/enchantments/treasure_hunter"
}
```