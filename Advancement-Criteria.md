Spectrum adds quite a list of additional advancement criteria - meaning requirements that you  can specify in your advancement.json as "player must have done that to unlock this advancement".

You can find documentation about vanilla advancement predicates here: https://minecraft.gamepedia.com/wiki/Advancement/JSON_format

## Advancement gotten: "revelationary:advancement_gotten"
Moved to [Revelationary/Advancement-Criteria](https://github.com/DaFuqs/Revelationary/wiki/Advancement-Criteria)


## Hidden block/item revealed: "revelationary:had_revelation"
Moved to [Revelationary/Advancement-Criteria](https://github.com/DaFuqs/Revelationary/wiki/Advancement-Criteria)

## Broken block: "block_broken"
Triggered when a block is broken by a player.

### Properties
* "block": 
  * "blocks":  A list of block identifiers
  * "tag": A block tag
  * "state": A block state predicate

### Example
```
"criteria": {
  "broken_budding_block_with_resonance": {
    "trigger": "spectrum:block_broken",
    "conditions": {
      "player": {
        "equipment": {
          "mainhand": {
            "enchantments": [
              {
                "enchantment": "spectrum:resonance"
              }
            ]
          }
        }
      },
      "broken_block": {
        "tag": "spectrum:budding_blocks"
      }
    }
  }
}
```

## Pedestal Crafting: "crafted_with_pedestal"
Spectrums main crafting block is the Pigment Pedestal. This criterion is triggered every time a pedestal crafting process finishes. Receiver is the last user of the pedestal.

### Properties
* "items": A list of items that the crafted itemstack is evaluated against
* "gained_experience": The experience rewarded for crafting that recipe

### Example
```
"criteria": {
  "craft": {
    "trigger":"spectrum:crafted_with_pedestal",
    "conditions": { "items": [{ "tag": "spectrum:colored_saplings" }] }
  }
}
```

## Fusion Shrine Crafting: "crafted_with_fusion_shrine"
Analog to "crafted_with_pedestal" this criterion is evaluated when a Fusion Shrine finishes crafting. The receiver is always the last player that interacted with the shrine.

### Properties
* "items": A list of items that the crafted itemstack is evaluated against
* "gained_experience": The experience rewarded for crafting that recipe

### Example
```
"criteria": {
  "created_onyx": {
    "trigger":"spectrum:crafted_with_fusion_shrine",
    "conditions": { "items": [{ "items": [ "spectrum:onyx_shard" ]}] }
  }
}
```

## Spirit Instiller Crafting: "crafted_with_spirit_instiller"
Analog to "crafted_with_pedestal" this criterion is evaluated when a Spirit Instiller finishes crafting. The receiver is always the last player that interacted with the instiller.

### Properties
* "items": A list of items that the crafted itemstack is evaluated against
* "gained_experience": The experience rewarded for crafting that recipe

### Example
```
"criteria": {
  "instilled_budding_onyx": {
    "trigger":"spectrum:crafted_with_spirit_instiller",
    "conditions": { "items": [{ "items": [ "spectrum:budding_onyx" ]}] }
  }
}
```

## Build Multiblock: "completed_multiblock"
Triggered by Spectrums implementation of Patchoulis multiblock system. Triggers when a multiblock structure successfully evaluates the construction of one of Spectrums multiblocks.

### Properties
* "multiblock_identifier": The completed multiblock

### Example
```
"criteria": {
  "built_structure": {
    "trigger": "spectrum:completed_multiblock",
    "conditions": { "multiblock_identifier": "spectrum:pedestal_simple_structure" }
  }
}
```

## Item dropped by using the Treasure Hunter Enchantment: "treasure_hunter_drop"
Triggers when killing an entity with a Treasure Hunter enchanted tool and a Treasure Hunter specific drop happens.

### Properties
* "dropped_item": The item stack dropped via Treasure Hunter

### Example
```
  "criteria": {
    "dropped_any_head": {
      "trigger": "spectrum:treasure_hunter_drop",
      "conditions": {
        "dropped_item": { "items": [ "spectrum:mob_heads" ] }
      }
    }
  }
```

## Convert a block using the Nature's Staff: "natures_staff_conversion"
Triggers when using the natures staff on a block and converting it to another block.

### Properties
* "source_block": The source block converting from
* "source_state": A list of block states to match for the source block
* "target_block":The target block converting to
* "target_state": A list of block states to match for the target block

### Example
```
{
  "criteria": {
    "used_natures_staff_on_dead_bush": {
      "trigger": "spectrum:natures_staff_conversion",
      "conditions": {
        "source_block": "minecraft:dead_bush"
      }
    }
  }
```


## Used the Enchanter to craft an Enchanter Recipe: "enchanter_crafting"
Triggered every time a recipe of type "spectrum:enchanter" is crafted.
These are fixed recipes defigned via json, analogous to the Pigment Pedestal or Fusion Shrine recipes.
Experience is supplied via Knowledge Gem.

### Properties
* "item" (ItemPredicate): The output item of the recipe
* "spent_experience" (IntProvider): An IntProvider able to match the experience used

### Example
```
  "criteria": {
    "crafted_resonance_book": {
      "trigger": "spectrum:enchanter_crafting",
        "conditions": {
        "item": [
            "item": "minecraft:enchanted_book",
            "enchantments": [{ "enchantment": "spectrum:resonance" }]
          }
        ]
      }
    }
  }
```

## Enchanted Item with the Enchanter: "enchanter_enchanting"
Triggered every time the enchanter is used to enchant an Item using Enchanted Books.
This is done by putting Items in the Item Bowls surrounding the Enchanter, putting the Item to enchant in the center. Experience is supplied via Knowledge Gem.

### Properties
* "item" (ItemPredicate): The output item after all enchantments have been applied
* "spent_experience" (IntProvider): An IntProvider able to match the experience used

### Example
```
  "criteria": {
    "enchanted_using_2500_experience": {
      "trigger": "spectrum:enchanter_enchanting",
      "conditions": {
        "spent_experience": {
          "min": 2500
        }
      }
    }
  }
```

## Upgraded an Enchanted Book in the Enchanter: "enchantment_upgraded"
Triggered every time a recipe of type "spectrum:enchantment_upgrade" is crafted.
Note that the target levels can exceed vanilla max level limits, as long as the player has the required progression and it specified that way in the recipe.json.

### Properties
* "enchantment_identifier" (Identifier): The output item after all enchantments have been applied
* "enchantment_level" (IntProvider): An IntProvider able to match the result enchantment level
* "spent_experience" (IntProvider): An IntProvider able to match the experience used

### Example
```
  "criteria": {
    "requirement": {
      "trigger": "spectrum:enchantment_upgraded",
        "conditions": {
          "enchantment_identifier": "minecraft:fortune",
          "enchantment_level": {
            "min": 4
          }
        ]
      }
    }
  }
```

## Used a Inertia enchanted tool to break a Block: "inertia_used"
Triggered every time a player breaks a block using Spectrums Inertia enchantment.
This enchantment is an alternative to Efficiency. Instead giving a flat bonus to block breaking speed it gets faster and faster the more blocks of the same type the player breaks

### Properties
* "state" (StatePredicate): The Block state that was broken
* "amount" (IntProvider): The amount of continous blocks broken of the same type. Includes the now broken block (so always > 0)

### Example
```
  "criteria": {
    "500_blocks_mined_with_inertia": {
      "trigger": "spectrum:inertia_used",
      "conditions": {
        "amount": {
          "min": 500
        }
      }
    }
  }
```

## Brewed a Potion in the Potion Workshop: "potion_workshop_brewing"
Triggered every time a player brews a Potion, Tipped Arrow in the Potion Workshop.
Also triggers when a Potion Pendant is filled with a new new Effect. In that case the list "effects" contains all effects of the resultant Potion Pendant, not only the most current one.

### Properties
* "items": A list of items that the brewed itemstack is evaluated against
* "effects" (effects list like in minecraft:effects_changed): The list of effect identifiers of the potion
* "max_amplifier": The highest amplifier of all effects of the potion
* "max_duration": The longest duration of all effects of the potion
* "effect_count": The total count of effects
* "unique_effect_count": The total count of unique effects

### Example
```
  "criteria": {
    "brewed_potion_with_min_regeneration_three": {
      "trigger": "spectrum:potion_workshop_brewing",
      "conditions": {
        "item": [
          {
            "items": [
              "minecraft:potion"
              "minecraft:splash_potion"
              "minecraft:lingering_potion"
            ]
          }
        ],
        "effects": [
          {
            "effect": "minecraft:regeneration",
            "levels": {
              "min": 3
            }
          }
        ]
      }
    }
  }
```

## Crafted an Item in the Potion Workshop: "potion_workshop_crafting"
Triggered every time a player crafts an item in the Potion Workshop.

### Properties
* "items": A list of items that the crafted itemstack is evaluated against

### Example
```
  "criteria": {
    "crafted_liquid_bucket": {
      "trigger": "spectrum:potion_workshop_crafting",
      "conditions": {
        "item": [
          {
            "items": [
              "spectrum:mud_bucket"
              "spectrum:liquid_crystal_bucket"
            ]
          }
        ]
      }
    }
  }
```

## Filling / draining INK containers: "ink_container_interaction"
Triggered each time the stored energy inside a Pigment Palette/Ink Flask/... has changed. When storing energy, "change_amount" will be positive. When energy is getting used, that value is negative.

### Properties
* "black": The amount of Black energy stored after the change
* "blue": The amount of Blue energy stored after the change
* "brown": The amount of Brown energy stored after the change
* "cyan": The amount of Cyan energy stored after the change
* "gray": The amount of Gray energy stored after the change
* "green": The amount of Green energy stored after the change
* "light_blue": The amount of Light Blue energy stored after the change
* "light_gray": The amount of Light Gray energy stored after the change
* "lime": The amount of Lime energy stored after the change
* "magenta": The amount of Magenta energy stored after the change
* "orange": The amount of Orange energy stored after the change
* "pink": The amount of Pink energy stored after the change
* "purple": The amount of Purple energy stored after the change
* "red": The amount of Red energy stored after the change
* "white": The amount of White energy stored after the change
* "yellow": The amount of Yellow energy stored after the change
* "item" (item stack predicate): The item that was changed
* "change_color" (string): The color that was stored / drained
* "change_range" (Int Provider): The total amount of energy stored / drained in that single transaction. Positive if stored, negative if drained.

### Example
```
  "criteria": {
    "filled_pigment_palette_with_black": {
      "trigger": "spectrum:pigment_palette_change",
      "conditions": {
        "change_color": "black",
        "change_amount": {
          "min": 1
        }
      }
    }
  }
```

## Making a High Jump with the Take-Off Belt equipped: "take_off_belt_jump"
Triggered when the player jumps while having a Take-Off Belt equipped and the High Jump potion effect active

### Properties
* "belt_stack": The take-Off Belt stack
* "charges" (number): The amount of charges that the Take-Off belt was charged up to

### Example
```
  "criteria": {
    "high_jump": {
      "trigger": "spectrum:take_off_belt_jump",
      "conditions": {
        "charges": {
          "min": 6
        }
      }
    }
  }
```

## Player gains / loses Azure Dike charges: "azure_dike_charge_change"
Triggered each time the player gains / loses Azure Dike charges, like them recharging through equipment, or drained via hit

### Properties
* "charges" (number): The amount of Azure Dike charges after the change
* "recharge_rate" (number): The current recharge rate of Azure Dike
* "change" (number): The amount of charges changed. When recharging this will be positive, when hit negative

### Example
```
  "criteria": {
    "five_azure_dike_charge": {
      "trigger": "spectrum:azure_dike_charge_change",
      "charges": {
        "min": 5
      },
    }
  }
```

## Player equips/unequips a Spectrum Trinket: "trinket_change"
Triggered each time the player equips or unequips one of Spectrums trinkets

### Properties
* "items": All equipped trinkets after the change
* "total_count" (number): The amount of all equipped Trinkets
* "spectrum_count" (number): The amount of all equipped Spectrum Trinkets

### Example
```
  "criteria": {
    "equipped_three_trinkets": {
      "trigger": "spectrum:trinket_change",
	  "conditions": {
		"spectrum_count": {
		  "min": 3
	    }
      }
    }
  }
```

## Player kills an Entity while having a Jeopardant equipped: "jeopardant_kill"
Triggered each time the player deals a killing blow to an entity while having a Jeopardant equipped as a Trinket.

### Properties
* "entity": The killed entity
* "killing_blow" (damage source predicate): The damage source predicate of the killing blow. Similar to the same property in "player_killed_entity"
* "lives_left" (number): The amount of lives the player has at the time of kill

### Example
```
  "killed_entity_with_jeopardant_and_half_a_heart": {
    "trigger": "spectrum:jeopardant_kill",
    "conditions": {
      "lives_left": {
        "max": 1
      }
    }
  }
```


## Player uses a Bouncy Idol: "slime_sizing"
Triggered when a player interactively uses a bouncy idol du increase the size of a nearby slime / magma cube.

### Properties
* "size": The new size of the slime (see MC-Wiki for details)

### Example
```
  "created_huge_slime": {
    "trigger": "spectrum:slime_sizing",
    "conditions": {
      "size": {
        "min": 1
      }
    }
  }
```


## Blocks harvested by the Crystal Apothecary: "collect_using_crystal_apothecary"
Triggered when a Crystal Apothecary that was placed by the player harvests a block in the `crystal_apothecary_harvestable` block tag.

### Properties
* "item": A item stack that was dropped as the result of the harvesting

### Example
```
    "collected_using_crystal_apothecary": {
      "trigger":"spectrum:collect_using_crystal_apothecary",
      "conditions": {
        "item": {
          "tag": "spectrum:gemstone_shards"
        }
      }
    }
```


## Creature hatches from a Memory: "memory_manifesting"
Triggered for the player that placed down a memory and a creature emerges from it after enough time has passed.

### Properties
* "manifested_entity" (entity properties): The entity that hatched from the memory

### Example
```
  "criteria": {
    "hatch_any": {
      "trigger":"spectrum:memory_manifesting"
    }
  }
```


## Placing down an Upgrade Block: "upgrade_place"
Triggered after the player placed down an Upgrade Block (speed, yield, efficiency, experience) to enhance one of Spectrums multiblock structures, like the pedestal.
Every upgrade grants the player a bonus to one of that structures properties depending on it's tier, with multiple upgrades of the same type declining in efficiency (100%, 75%, 50%, 25% respecively). The defaults for all modifiers are `1.0`, higher is better.

### Properties
* "count" (Int Provider): The total count of placed upgrades
* "speed_mod" (Float Provider): The resulting speed modifier
* "experience_mod" (Float Provider): The resulting experience modifier
* "efficiency_mod" (Float Provider): The resulting efficiency modifier
* "yield_mod" (Float Provider): The resulting yield modifier

### Example
```
  "criteria": {
    "used_all": {
      "trigger":"spectrum:upgrade_place",
      "conditions": {
	"count": 4
	"block": {
          "tag": "spectrum:pedestals"
	}
      }
    }
  }
```

## Grown a resource on the Crystallarieum: "crystallarieum_growing"
Triggered each time a block on the Crystallarieum advances a step. Triggers for the last player that interacted with the Crystallarieum.

### Properties
* "grown_block" (Block Predicate): The newly grown block
* "used_catalyst" (Item Predicate): The item used as catalyst


### Example
```
  "criteria": {
    "fully_grown_bismuth": {
      "trigger":"spectrum:crystallarieum_growing",
      "conditions": {
	"grown_block": {
          "block": "spectrum:bismuth_cluster"
	}
      }
    }
  }
```

## Smelted an item in the Cinderhearth: "cinderhearth_smelting"
Triggered each time an item is smelted in the Cinderhearth

### Properties
* "input" (Item Predicate): The item that was smelted
* "output" (Item Predicate): The item that was given as output. If there are > 1 outputs this Criterion is triggered once for every output
* "speed_multiplier" (Float Predicate): When Magenta was supplied, the multiplier how much faster the recipe was smelted (default: 1.0. 0.5: twice as fast)
* "yield_multiplier" (Float Predicate): When Blue Ink was supplied, the amount how much output how much times the output was generated in this one cycle
* "experience_multiplier" (Float Predicate): When Purple was supplied, the multiplier how much times XP was generated by smelting (1: default; 2: twice as much)

### Example
Smelting Raw Iron at least twice as fast

```
  "criteria": {
    "smelted_raw_iron_in_cinderhearth": {
      "trigger": "spectrum:cinderhearth_smelting",
      "conditions": {
        "input": {
          "item": "minecraft:raw_iron"
        },
        "yield_multiplier": {
          "min": 2.0
        }
      }
    }
  }
```

###############
###############
###############

## Tapping output of a Titration Barrel: "titration_barrel_tapping"
Triggered each time the player interacts with a Titration Barrel which was sealed, fermented and then opened to extract it's contents.


### Properties
* "items" (Item Predicates): The item that was smelted
* "age_ingame_days" (int): The amount of minecraft days (20 real life minutes) the Barrel was sealed. Note that this time is counted even if the server was not running / the chunk was not loaded
* "ingredient_count" (int): The amount of items that was put into the Barrel before sealing

### Example
Tapping a Titration Barrel and getting Suspicious Brew out of it.

```
  "criteria": {
    "tapped_suspicious_brew": {
      "trigger": "spectrum:titration_barrel_tapping",
      "conditions": {
        "items": [
          {
            "items": [
              "spectrum:suspicious_brew"
            ]
          }
        ]
      }
    }
  }
```


## Successful realing in a Spectrum Fishing Rod: "fishing_rod_hooked"
Triggered each time a player fishes successfully using one of Spectrum's fishing rods. It gives more freedom in it's properties than the default vanilla fishing criterion: You can specify conditions for [Entity Fishing](https://github.com/DaFuqs/Spectrum/wiki/Customizing-Entity-Fishing), as well as the fluid that was fished in (Spectrum's Rods can not only fish in water)

This advancement criterion does *not* trigger for the vanilla fishing rod, or ones from other mods, unless they implement Spectrum's entity fishing mechanics.
This advancement criterion triggers *additionally* to the vanilla fishing criterion. 

### Properties
* "rod" (Item Predicate): The fishing rod
* "bobber" (Entity Predicate): The fishing bobber at the time of reeling in
* "hooked_entity" (Entity Predicate): The entity that was hooked at the time of reeling in (like when hooking another player)
* "fished_entity" (Entity Predicate): The entity that was reeled in via Entity Fishing
* "item" (Item Predicate): The item that was reeled in. Did the player reel in a living entity or hooked a creature this will be empty
* "fluid" (Fluid Predicate): The fluid that was fished in (either via fluid name or fluid tag)

### Example: Fishing in Lava
Triggers when the player successfully uses a Spectrum Fishing rod that can be used in Lava.

```
  "criteria": {
    "fished_in_lava": {
      "trigger": "spectrum:fishing_rod_hooked",
      "conditions": {
        "fluid": {
          "tag": "minecraft:lava"
        }
      }
    }
  }
```

### Example: Reeling in a any creature via Entity Fishing
Triggers when the player reels in a living entity via [Entity Fishing](https://github.com/DaFuqs/Spectrum/wiki/Customizing-Entity-Fishing). Since `fished_entity` is empty here, it will be valid for any entity that is fished.

```
  "criteria": {
    "fished_an_entity": {
      "trigger": "spectrum:fishing_rod_hooked",
      "conditions": {
        "fished_entity": { }
      }
    }
  }
```


## Pressing the button in a dedicated Guidebook page: "confirmation_button_pressed"
Spectrum adds a custom page for Patchouli (Spectrum's Guidebook API) that can be used to request a confirmation from a player.
You can use this page to require interaction with the player, like confirming if they have read a specific entry.

See [Patchouli Confirmation Button Page](https://github.com/DaFuqs/Spectrum/wiki/Patchouli-Pages#confirmation-button)