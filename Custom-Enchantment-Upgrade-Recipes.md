The Enchanter requires a structure with 8 Item Bowls, making the input 9 items, with a tenth item to supply experience for those recipes (Usually a Knowledge Drop). The output is a single output stack.

The crafting duration is dependent on the amount of items required for each upgrade step.

## Properties
* "group" (optional): A string that represents a recipe group. Fusion shrine recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* "enchantment": The enchantment identifier for this upgrade path
* "levels": An object array specifying the requirements for upgrading the enchantment, starting with level 1=> level 2. Properties
  * "experience": The experience consumed from the Knowledge Drop for this upgrade step
  * "item": The item identifier required in the Item Bowls (no tags allowed)
  * "item_count": The item count required in the Item Bowls
* "experience": How much experience should be spawned per 1 crushed ingredient
* "required_advancement" (optional): The advancement a player must have to be able to craft his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked and the player is able to craft this recipe

## Example
Upgrade path for Enchanted Books with the "Treasure Hunter" enchantment. Note that there are just two level specifications, but those are for level 1=>2 and level 2=>3 respectively.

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