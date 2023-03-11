The Nature's Staff can not only be used to speed up plant growth, but is also able to turn some blocks into others, like Cobblestone to Mossy Cobblestone.

You can specify additional conversions, or edit existing ones, by placing json files in the directory: `<data_pack_or_mod_name>/natures_staff_conversions`

# Properties:
* `input_block` (Block ID): The block that will be converted
* `output_state` (BlockState): The blockstate that the original block will be replaced with
* `unlock_identifier` (Identifier): The identifier of an advancement that has to be gotten before recipe viewer mods will display this conversion. It will still work, just not be displayed!

# Example: Converting Azalea Leaves to Flowering Azalea Leaves
```json
{
  "input_block": "minecraft:azalea_leaves",
  "output_state": "minecraft:azalea_leaves[persistent=true]",
  "unlock_identifier": "spectrum:revive_dead_bush"
}
```