The Titration Barrel is mainly used to create all kinds of builtin recipes that require fermenting in a way. It's special mechanic is that is runs on real-life, instead of ingame time, making it's recipes time-gated and requiring some patience. The Titration Barrel can fit up to 64 items in total, distributed over up to 5 different stacks. To start the crafting process, it has to be sealed with a single Colored Plank, which is consumed.

![Titration Barrel Fermenting](https://github.com/DaFuqs/Spectrum/blob/1.18.2/images/wiki/titration_barrel_fermenting.png?raw=true)

NOTE: If you plan adding alcoholic beverages (maybe your pack has a mod that adds rice and you want to add Sake), please gate the recipe behind the advancement `"spectrum:milestones/confirmed_drinking_age"`. This hidden advancement only unlocks for people that confirmed they are of legal drinking age within the guidebook.

## Properties
* `"group"` (string, optional): A string that represents a recipe group. Recipes that have a group set will only trigger a single unlocking toast. Add a localization string "recipeGroup.spectrum.<<your_group_string>>" so the toast popup is properly localized.
* `"ingredients"` (list of ingredient): The ingredients that have to be put into the Barrel before sealing it with a Colored Plank
* `"result"` (itemstack + nbt): The output
* `"min_fermentation_time_hours"` (int): The amount of real-life hours this recipe takes to finish. Counted even if the game is not running.
* `"tapping_ingredient"` (optional; item id): An item that is required to get one of the output items of the Barrel, like an empty Bottle
* `"fermentation_data"` (optional): If present, the `result` will get additional NBT set, depending on various properties of the fermentation process. See Fermentation Data below
* `"required_advancement"` (advancement identifier, optional): The advancement a player must have to be able to craft his recipe. Spectrum will automatically show a toast to the player when this advancement has been unlocked

### Fermentation Data
If set, the resulting item stack will get set additional NBT: How long the item was in the Titration Barrel (counted in ingame days) and the Alc % of the 

The % calculation is a logarythmic calculation over time, local downfall and thickness (water content). The `fermentation_speed_mod` is used as a base for this logarythmic calculation. Therefore smaller mods result in high %, while high mods result in low %.

* `"fermentation_speed_mod"`: A modifier that is used to determine how fast the drink ferments.
  * A modifier of <=0 or omitting this value will always result in zero alcohol content (great for non drinkers and minors!)
  * A modifier of 0,2 would result in 20 % for a real-life day, 40 % for a real-life month (in plains with a thickness of 1)
  * A modifier of 1 would result in 5 % for a real-life day, 10 % for a real-life month (in plains with a thickness of 1)
  * A modifier of 4 would result in 2,3 % for a real-life day, 4,5 % for a real-life month (in plains with a thickness of 1)
* `"effects"` (fermentation effects, optional): If set, consuming the output will grant status effect. (See below)


### Fermentation Effects
If set, the resulting item stack will grant Status Effects when consumed, similar to a Potion (if the item *can* be consumed, that is).

* `"id"` (ingredient): The ID of the status effect
* `"base_duration"`: The duration in ticks of the status effect. Get's shorter the thicker the brew (less water in contrast to item count)
* `"potency"`: The potency of the effect (potency 0 ^= level 1 effect). Either a single number, or a Potency Entry (see below)

### Potency Entries
Effect potency can vary based on alc % and thickness. If given a list, the last valid entry in the list will be the final one.

* `"min_alc"` (int, default 0): The min Alc % to use this entry
* `"min_thickness"` (int, default 0): The min thickness required to use this entry
* `"potency"` (int, default 0): The potency to use for the effect

## Example: Kimchi
A simple recipe that takes 3 different vegetables (equal ones would stack) and a time of 4 real-life hours to get 8 Kimchi. 

```
{
  "type": "spectrum:titration_barrel",
  "ingredients": [
    {
      "tag": "c:vegetables",
      "count": 4
    },
    {
      "tag": "c:vegetables",
      "count": 4
    },
    {
      "tag": "c:vegetables",
      "count": 4
    }
  ],
  "min_fermentation_time_hours": 4,
  "result": {
    "item": "spectrum:kimchi",
    "count": 8
  }
}
```

## Example: Brewing Apple Cider
Brewing Apple Cider, making use of the `fermentation_data` entry.

The `fermentation_speed_mod` of `2.0` makes it very low on alcohol, even when fermented for a long time. It takes at least 12 real-life hours and can grant Speed, Strength, but also Nausea when drunk.
To get one out of the Barrel, the player has to click on it with a Glass Bottle.

```
{
  "type": "spectrum:titration_barrel",
  "group": "infused_beverage",
  "ingredients": [
    {
      "item": "minecraft:apple",
      "count": 4
    }
  ],
  "min_fermentation_time_hours": 12,
  "tapping_ingredient": [
    {
      "item": "minecraft:glass_bottle"
    }
  ],
  "fermentation_data": {
    "fermentation_speed_mod": 2.0,
    "effects": [
      {
        "id": "minecraft:speed",
        "base_duration": 1200,
        "potency": [
          {
            "min_alc": 2,
            "potency": 0
          },
          {
            "min_alc": 3,
            "potency": 1
          },
          {
            "min_alc": 4,
            "potency": 2
          },
          {
            "min_alc": 5,
            "potency": 3
          },
          {
            "min_alc": 6,
            "potency": 4
          },
          {
            "min_alc": 7,
            "potency": 5
          }
        ]
      },
      {
        "id": "minecraft:strength",
        "base_duration": 400,
        "potency": [
          {
            "min_alc": 4,
            "min_thickness": 0.75,
            "potency": 0
          },
          {
            "min_alc": 5,
            "min_thickness": 0.75,
            "potency": 1
          },
          {
            "min_alc": 6,
            "min_thickness": 0.75,
            "potency": 2
          },
          {
            "min_alc": 7,
            "min_thickness": 0.75,
            "potency": 3
          }
        ]
      },
      {
        "id": "minecraft:nausea",
        "base_duration": 1800,
        "potency": [
          {
            "min_alc": 6,
            "potency": 0
          },
          {
            "min_thickness": 3,
            "potency": 0
          },
          {
            "min_alc": 7,
            "potency": 1
          },
          {
            "min_thickness": 4,
            "potency": 1
          },
          {
            "min_alc": 8,
            "potency": 2
          }
        ]
      }
    ]
  },
  "result": {
    "item": "spectrum:infused_beverage",
    "nbt": "{Variant: \"apple_cider\", Color: 8543530 }"
  },
  "required_advancement": "spectrum:milestones/confirmed_drinking_age"
}
```