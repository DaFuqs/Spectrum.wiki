```diff
- WARNING! USE AT YOUR OWN PLAYERS RISK
- This is a highly advanced topic
- Spectrums progression system differs a lot from most other mods

- if not done with caution you will very likely
- tamper with the players enjoyment of the mod, confuse them
- or make the player incapable to progress entirely

+ If you want to adjust Spectrums progression to weave it
+ into the progression of your mod pack do it carefully
+ feel free to contact me if there are any questions
```

# How Spectrums progression works

Spectrums progression is almost entirely data driven via (hidden) advancements.

That gives modpack makers huge control about adjusting all those enchantment locks via data packs.

**Be very careful to not introduce impossible / hard to understand scenarios.**
**The [Debug Command](https://github.com/DaFuqs/Spectrum/wiki/Commands#spectrum_test_progression_sanity) can help you with non-existant advancements / typos**
**but can not detect circular references, for example**


# What can be adjusted

## Modifying Recipe Unlocks

All recipe types have a property "advancement_identifier". By making a data pack that modifies said recipe you can adjust when this recipe will unlock for the player

### Recipe Example "crafting_tablet"

Let us look at the recipe for the Crafting Tablet, a very early game item:

```
{
  [...]
  "result" : {
    "item": "spectrum:crafting_tablet",
    "count": 1
  },
  "required_advancement": "spectrum:progression/unlock_crafting_tablet"
}
```

Note that the required advancement is set to a very specific one that only refers to the crafting tablet alone. This is done because this advancement is used both in this recipe and the Crafting Tablet entry in Spectrums guidebook. Adjusting the value in the recipe.json alone and leaving the guidebooks entry unchanged would mean that - while you will change the criteria the recipe is unlocked - the player will now end up with differing unlock conditions for the Crafting Tablet recipe and its manual entry with the explanation for it. While you could adjust both lets look at the advancement "spectrum:progression/unlock_crafting_tablet" instead...

```
{
  "criteria": {
    "placed_pedestal": {
      "trigger":"spectrum:has_advancement",
      "conditions": { "advancement_identifier": "spectrum:place_pedestal" }
    },
    "collected_shard": {
      "trigger":"spectrum:has_advancement",
      "conditions": { "advancement_identifier": "spectrum:hidden/collect_shards/collect_amethyst_shard" }
    }
  }
}
```

Now that you are able to tinker with easily! If you changed the recipe to use other materials you can add them as critiera here with ease. The use of Spectrums ["has_advancement" trigger](https://github.com/DaFuqs/Spectrum/wiki/Advancement-Criteria#advancement-gotten-has_advancement) makes it really easy to gate stuff behind other advancements: in this case the player will unlock the recipe and guidebook entry when they placed down a Pigment Pedestal and found an Amethyst shard.

# Modifying Revelations

One of Spectrums more interesting progression methods is the Revelation system. Only when players reach a specific point in the progression it they are able to see new blocks and get their corresponding drops. If one of those is triggered, the player will receive a toast message indicating that something new in the world is now visible to them so they can go look for it if they so desire.

Those locks are exposed in the form of advancements. Those advancements are found in the directory "milestones" and will start with the "reveal_".

## Example "reveal_shimmerstone"

```
{
  "criteria": {
    "crafted_using_pedestal": {
      "trigger":"spectrum:has_advancement",
      "conditions": { "advancement_identifier": "spectrum:craft_using_pedestal" }
    }
  }
}
```

This is from one of Spectrums earliest unlockable ores, Sparklestone. The use of the single ["has_advancement" trigger](https://github.com/DaFuqs/Spectrum/wiki/Advancement-Criteria#advancement-gotten-has_advancement) shows, that this advancement will be granted to the player as soon as they unlock the "spectrum:craft_using_pedestal" advancement, which is granted the first time the player uses the Pigment Pedestal to craft any item via [Pedestal Crafting](https://github.com/DaFuqs/Spectrum/wiki/Custom-Pigment-Pedestal-Recipes).

### Modifying Revelations

Much like recipes you can override those advancements to introduce additional locks or change them entirely. You can even depend this revelation on progression in other mods. While the modified example below is perfectly valid it also is an awful example, because no player would ever get those combinations of advancements instead of by accident. If you add more complicated gates you should always hint to them, like via clearly visible advancements or a quest book.

```
{
  "criteria": {
    "crafted_using_pedestal": {
      "trigger":"spectrum:has_advancement",
      "conditions": { "advancement_identifier": "spectrum:craft_using_pedestal" }
    },
    "entered_nether": {
      "trigger":"spectrum:has_advancement",
      "conditions": { "advancement_identifier": "minecraft:nether/root" }
    },
    "gotten_a_tech_reborn_grinder": {
      "trigger":"spectrum:has_advancement",
      "conditions": { "advancement_identifier": "techreborn:grinder" }
    }
  }
}
```

# Various Other Locks

There are some other locks that you as a modpack maker can adjust. You will find them in the "milestones" advancement directory. Here are some examples:

> **spectrum:milestones/unlock_shooting_stars**

When this is unlocked sometimes there will spawn Shooting Stars (a collectible item that itself gates some optional recipes) around the player in the night.

> **spectrum:milestones/unlock_overenchanting_with_enchanter**

When this is unlocked the player will be able to [use the Enchanter](https://github.com/DaFuqs/Spectrum/wiki/Custom-Enchantment-Upgrade-Recipes) to create enchanted books that have higher levels than what is possible with vanilla

> **spectrum:milestones/unlock_fourth_potion_workshop_reagent_slot**

When this is unlocked the player will be able to access a 4th reagent slot in the [Potion Workshop](https://github.com/DaFuqs/Spectrum/wiki/Custom-Potion-Workshop-Recipes) instead of only 3 previously. This will allow the player to create more potent Potions.
