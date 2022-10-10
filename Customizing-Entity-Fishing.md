Spectrum's Fishing Rods (additionally to being able fish in more than just water) use a Mechanism called Entity Fishing. It does exactly what is written on the tin: When fishing in a liquid there is a chance to lure in an entity!

You can specify additional resonance drops, or edit existing ones, by placing json files in the directory: `<data_pack_or_mod_name>/entity_fishing`

# Properties:
* `fluid` (Fluid Predicate): The fluid that can contain fishable entities (like via fluid id, or fluid tag)
* `chance` (Item ID): The base chance to fish an entity instead of the usual loot. This value is multiplied with the `Big Catch` enchantment's level, should the fishing rod be enchanted
* `entities`: A weighted list of entity ids that can be fished

# Example: Lava
```json
{
  "fluid": {
    "tag": "minecraft:lava"
  },
  "chance": 0.02,
  "entities": [
    {
      "id": "minecraft:magma_cube",
      "weight": 10
    },
    {
      "id": "minecraft:blaze",
      "weight": 1
    }
  ]
}
```