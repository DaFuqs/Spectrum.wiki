The Particle Spawner is a decorational block that emits highly customizable particles when powered via redstone. Players are able to customize position, velocity, gravity and more.

You can specify additional particle types, or edit existing ones, by placing json files in the directory: `assets/<data_pack_or_mod_name>/particle_spawner_particles`.

## Properties:
* `particle_type` (Particle Identifier): The particle type to spawn
* `gui_texture` (Texture Identifier): The texture that will get displayed in the Particle Spawner gui for this entry
* `unlock_identifier` (Advancement Identifier; optional): The advancement a player needs to have for this entry to show up. Always available, if omitted

## Example: Adding Azure Dike Rune Particles
```json
{
  "particle_type": "spectrum:azure_dike_runes",
  "gui_texture": "spectrum:particle/azure_dike_rune_0",
  "unlock_identifier": "spectrum:midgame/get_azure_dike_charge"
}
```