Resonance is an enchantment valid for mining tools, which unlocks in the late game tree. When destroying a block with a resonance enchanted tool, all drops of one item type will be converted to a whole other item type.

You can specify additional resonance drops, or edit existing ones, by placing json files in the directory `<data_pack_or_mod_name>/resonance_drops/`.

# Properties:
* `(Ingredient) input`: The item that will be converted
* `(Identifier) output`: The item that will be dropped instead

# Example: Dropping pure coal instead of coal
```json
{
  "input": {
    "item": "minecraft:coal"
  },
  "output": "spectrum:pure_coal"
}
```

## TODO
* `state_tags_to_copy`
* `nbt_to_copy`