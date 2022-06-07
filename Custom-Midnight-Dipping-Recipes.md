The Midnight Solution is an aggressive, acid-like, fluid which hurts living entities touching it (and drop their "player only" drops). If however, items are dropped into it, they can be converted into others, as long as there is a recipe specifying that conversion.

![Midnight Dipping](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/midnight_dipping.png?raw=true)

## Properties
* `"ingredient"` (ingredient): The item identifier of the item dropped into the fluid
* `"result"` (ItemStack): Output item stack, supports NBT

## Note
Items that are defined as output in a midnight dipping recipe will never be considered a valid ingredient (to prevent lag-inducing loops)

## Example: Converting Stone to Blackstone
Dropping Stone into Midnight Solution converts it to Blackstone.

```
{
  "type": "spectrum:midnight_solution_converting",
  "ingredient": {
    "item": "minecraft:stone"
  },
  "result" : {
    "item": "minecraft:blackstone",
    "count": 1
  }
}
```