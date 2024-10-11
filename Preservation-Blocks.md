# Dike Gate
Acts as a solid barrier, unless the creature has Azure Dike charges.

# Dream Gate
Acts as a solid barrier, unless the creature has an active soporific potion effect.
In that case, also grants the "enter_dream_gate" criterion for the "lategame/enter_strange_preservation_ruin" advancement.

# Invisible Wall
Simple invisible solid block.
Can be placed/broken in creative by having one in hand.

# Treasure Item Bowl
Hands out a single Aether Graced Nevtar Gloves for each player interacting with it and has the status effect `spectrum:fatal_slumber`.

The player will be flagged for having gotten an item, meaning every player can only interact with the bowl once.

# Preservation Block Detector
A directional block, similar to an Observer.

- When the block at the position it points to changes, compares the new block state to `detected_state` (came syntax as `/setblock`).
- It then executes all commands specified in `commands` (list of strings), until the first one fails.
- After execution, if it has `change_into_state` set, turns into that state, replacing the Preservation Block Detector (even if all executions failed).

# Preservation Roundel
An indestructible Item Roundel. 

Players are able to put items into it or retrieve it by sneaking. It has space for 6 single items (not 6 stacks!). Each item is rendered individually.

While not visible from the visuals, it is played directionally (`facing=north|east|south|west` state property).

Each time a player interacts with it, it compares its inventory with `RequiredItems` (string list of item names) and if all match plays green particles and a sound and optionally notifies the Preservation Controller at position `ControllerOffset` (3 integers specifying the offset as `forward, up, right`) that the right items were put in.

If you aditionally specify `OtherRoundelOffsets` (1+ lists of 3 integers specifying the offset as `forward, up, right`), all roundels at these offsets have to be solved, too.

# Treasure Chest
An indestructible loot chest, which is getting filled with fresh loot for each player that opens it.




# Preservation Controller

+ [triggering a preservation check](https://github.com/DaFuqs/Spectrum/wiki/Advancement-Criteria#exploring-puzzle-structures-spectrumpreservation_check)