Spectrum adds quite a list of additional advancement criteria - meaning requirements that you  can specify in your advancement.json as "player must have done that". You can find the vanilla documentation about advancements and advancement predicates here: https://minecraft.gamepedia.com/wiki/Advancement/JSON_format

## Advancement gotten: "has_advancement"
Triggered when the player receives an advancement. A great way to build complex requirement chains.

### Properties
* "advancement_identifier": The full qualified identifier of the required advancement

### Example
```
"criteria": {
  "has_vegetal": {
    "trigger":"spectrum:has_advancement",
    "conditions": { "advancement_identifier": "spectrum:collect_vegetal" }
  },
  "collected_topaz_shard": {
    "trigger":"spectrum:has_advancement",
    "conditions": { "advancement_identifier": "spectrum:hidden/collect_shards/collect_topaz_shard" }
  },
  "collected_amethyst_shard": {
    "trigger":"spectrum:has_advancement",
    "conditions": { "advancement_identifier": "spectrum:hidden/collect_shards/collect_amethyst_shard" }
  }
}
```

## Hidden block revealed: "had_revelation"
One of Spectrums main features is the revelation system. As the player is progressing through the mod more and more blocks that were previously invisible to the player can now be seen and broken. Like Sparklestone Ore looks like common stone and only drops what stone would do until required progression is reached. If the player gains that progression and Sparklestone reveals it's true form this criterion is triggered with Sparklestone as the identifier.

### Properties
* "revelation_identifier": The block or item identifier of a block. If empty or omitted triggers for any revelation.

### Example
```
"criteria": {
  "revealed_sparklestone": {
    "trigger":"spectrum:had_revelation",
    "conditions": { "revelation_identifier": "spectrum:sparklestone_ore" }
  }
}
```

## Pedestal Crafting: "crafted_with_pedestal"
Spectrums main crafting block is the Pigment pedestal. This predicate is triggered every time a pedestal crafting process finishes. Receiver is the owner of the pedestal, if online.

### Properties
* "items": A list of items that the crafted itemstack is evaluated against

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

### Example
```
"criteria": {
  "created_onyx": {
    "trigger":"spectrum:crafted_with_fusion_shrine",
    "conditions": { "items": [{ "items": [ "spectrum:onyx_shard" ]}] }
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