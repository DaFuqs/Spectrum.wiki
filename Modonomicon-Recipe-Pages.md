Spectrum's guidebook "Colorful World" is powered by Patchouli, an extensible guidebook API.

Spectrum adds new page types where necessary. All available new recipe page types provided by Spectrum are listed on this page, available to be used by modpacks and all addons for Spectrum that want to add content to Spectrum's guidebook, or provide their own.

## Available Page Types

Recipe page types:
 - `spectrum:anvil_crushing`
 - `spectrum:pedestal_crafting`
 - `spectrum:fusion_shrine_crafting`
 - `spectrum:enchanter_crafting`
 - `spectrum:enchanter_upgrading`
 - `spectrum:potion_workshop_brewing`
 - `spectrum:potion_workshop_crafting`
 - `spectrum:spirit_instiller_crafting`
 - `spectrum:liquid_crystal_converting`
 - `spectrum:midnight_solution_converting`
 - `spectrum:dragonrot_converting`
 - `spectrum:mud_converting`
 - `spectrum:crystallarieum_growing`
 - `spectrum:cinderhearth_smelting`
 - `spectrum:titration_barrel_fermenting`
 - `spectrum:primordial_fire_burning`

They all follow the same format:
```json
{
  "type": "spectrum:anvil_crushing",
  "title": "book.spectrum.guidebook.titration_barrel.demo.title",
  "recipe": "spectrum:anvil_crushing/fiery_powder_from_blazing_crystal",
  "text": "book.spectrum.guidebook.titration_barrel.demo.text"
},
```

## Double Pages

Some recipe pages can also display two recipes in one page, namely:
- `spirit_instiller_crafting`
- `titration_barrel_fermenting`

```json
{
  "type": "spectrum:titration_barrel_fermenting",
  "title": "item.spectrum.clotted_cream",
  "recipe_id": "spectrum:titration_barrel/clotted_cream",
  "title2": "item.spectrum.clotted_cream.fluid",
  "recipe_id2": "spectrum:titration_barrel/clotted_cream_fluid",
  "text": "book.spectrum.guidebook.titration_barrel.page4.text"
},
```