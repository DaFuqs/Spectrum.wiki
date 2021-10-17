As a modpack maker you are able to add additional recipes for anvil crushing.

## Properties
* "ingredient": A single ingredient (item or tag)
* "result": Output item stack; 1 ingredient can have >1 items as result, but not less than 1
* "crushedItemsPerPointOfDamage": How much anvil damage is needed to crush 1 ingredient item. If the damage exceeds this value, a single anvil fall can convert more than 1 ingredient at once
* "experience": How much experience should be spawned per 1 crushed ingredient
* "particleEffectIdentifier": The particle effect that should play
* "particleCount" (optional): The amount of particles spawned on crushing
* "soundEventIdentifier": The sound event that should play

## Example
Crushing a blaze rod into 4 blaze powder by crushing it with an anvil

```
{
  "type": "spectrum:anvil_crushing",
  "ingredient": {
    "item": "minecraft:blaze_rod"
  },
  "crushedItemsPerPointOfDamage": 2,
  "experience": 0.0,
  "result" : {
    "item": "minecraft:blaze_powder",
    "count": 4
  },
  "particleEffectIdentifier": "cloud",
  "particleCount": 4,
  "soundEventIdentifier": "block.stone.break"
}
```