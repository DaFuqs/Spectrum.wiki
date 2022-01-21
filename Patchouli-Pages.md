Spectrum "Colorful World" is powered by Patchouli, an extensible guidebook api. Spectrum adds new page types everywhere neccessary. All available new page types provided by Spectrum are listed on this page, available to be used by Modpacks and all addons for Spectrum that want to add content to Spectrums Guidebook or provide their own.

## Pedestal Recipe
Renders a single Pigment Pedestal Recipe on the page. Also has room for accompanying description text.

![Pedestal Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_pedestal_page.jpg?raw=true)

### Example
```
{
  "type": "spectrum:pedestal_crafting",
  "title": "Pedestal Recipe",
  "recipe": "spectrum:pedestal/tier2/ender_hopper",
  "text": "Description Text"
}
```

## Fusion Shrine Recipe
Renders a single Fusion Shrine Recipe on the page. Also has room for accompanying description text.

![Fusion Shrine Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_fusion_shrine_page.jpg?raw=true)

### Example
```
{
  "type": "spectrum:fusion_shrine_crafting",
  "title": "Fusion Recipe",
  "recipe": "spectrum:fusion_shrine/onyx_shard",
  "text": "Description Text"
}
```

## Enchanter Crafting
Renders a single Enchanter Crafting Recipe on the page. Also has room for accompanying description text.

![Enchanter Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_enchanter_recipe.jpg?raw=true)

### Example
```
{
  "type": "spectrum:enchanter_crafting",
  "title": "Enchanter Recipe",
  "recipe": "spectrum:enchanter/vanilla/protection",
  "text": "Description Text"
}
```

## Enchantment Upgrade
Renders a single Enchantment Upgrade Recipe on the page. Also has room for accompanying description text.

![Enchantment Upgrade Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_enchantment_upgrade_recipe.jpg?raw=true)

### Example
```
{
  "type": "spectrum:enchantment_upgrading",
  "title": "Enchantment Upgrading",
  "recipe": "spectrum:enchantment_upgrade/vanilla/protection",
  "text": "Description Text"
}
```

## Hint
Features obfuscated text and a button that displays the text "Reveal Hint" and the given cost.
By clicking on the button the text will be revealed, given the player has the required items in the inventory.
Spectrum uses this page in its guidebooks hints category, to allow players to buy some tips if they are stuck in progression.

Cost should always be set to never feel grindy to the player, just acting as a small fee to encourage discovering more by themselves.

![Hint Page](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_hint_page.jpg?raw=true)

### Example
```
{
  "type": "spectrum:hint",
  "title": "Attacked by Phantoms?",
  "cost": "minecraft_amethyst_shard#8",
  "text": "A sleeping a day keeps the phantoms away."
}
```