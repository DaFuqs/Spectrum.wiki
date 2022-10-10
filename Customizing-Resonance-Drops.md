Resonance is an Enchantment valid for mining tools, which onlocks in the lategame tree. When destroying a block with a resonance enchanted tool, all drops of one item type will be converted to a whole other item whatsoever.

You can specify additional resonance drops, or edit existing ones, by placing json files in the directory: `<data_pack_or_mod_name>/resonance_drops`

# Properties:
* `input` (Item ID): The item that will be converted
* `output` (Item ID): The item that will be dropped instead

# Example: Dropping Native Coal instead of Coal
```json
{
  "input": "minecraft:coal",
  "output": "spectrum:native_coal"
}
```