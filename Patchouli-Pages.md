Spectrum "Colorful World" is powered by Patchouli, an extensible guidebook api. Spectrum adds new page types everywhere neccessary. All available new page types provided by Spectrum are listed on this page, available to be used by Modpacks and all addons for Spectrum that want to add content to Spectrums Guidebook or provide their own.

## Anvil Crushing
Renders a single Anvil Crushing Recipe on the page. Also has room for accompanying description text.

![Anvil Crushing Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_anvil_crushing_page.jpg?raw=true)

### Example
```
    {
      "type": "spectrum:anvil_crushing",
      "advancement": "spectrum:hidden/collect_blazing_crystal",
      "recipe": "spectrum:anvil_crushing/fiery_powder_from_blazing_crystal",
      "text": "Crushing $(thing)Blazing Crystal$() with an Anvil yields this burning hot powder."
    },
```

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

## Potion Workshop Brewing / Crafting
Renders a single Potion Workshop Recipe on the page. Depending on the type used, searches for brewing or crafting recipes. Also has room for accompanying description text.

![Enchantment Upgrade Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_potion_workshop.jpg?raw=true)

### Brewing Example
```
{
  "type": "spectrum:potion_workshop_brewing",
  "title": "Absorption",
  "recipe": "spectrum:potion_workshop_brewing/absorption",
  "text": ""
}
```

### Crafting Example
```
{
  "type": "spectrum:potion_workshop_crafting",
  "title": "Lava",
  "recipe": "spectrum:potion_workshop_crafting/lava_bucket",
  "text": "The $(l:magical_blocks/lava_sponge)Lava Sponge$(/l) will not get used up, allowing you to create large amounts of Lava quickly."
}
```

## Spirit Instilling
Renders a single Spirit Instilling Recipe on the page. Also has room for accompanying description text.

![Spirit Instiller Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_spirit_instilling_page.jpg?raw=true)

### Example
```
    {
      "type": "spectrum:spirit_instiller_crafting",
      "title": "Activation Range",
      "recipe": "spectrum:spirit_instiller/spawner/spawner_required_player_range_change",
      "text": "Increases the range you can stand for the spawner to still spawn creatures."
    }
```

## Midnight Dipping
Renders a single Midnight Dipping Recipe on the page. Also has room for accompanying description text.

![Midnight Dipping Recipes](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_midnight_dipping_page.jpg?raw=true)

### Example
```
    {
      "type": "spectrum:midnight_solution_converting",
      "title": "Item Conversion",
      "recipe": "spectrum:midnight_solution_converting/blackstone",
      "text": "Throwing some items into the liquid seems to corrupt them up to a point they turn into something else entirely."
    }
```

## Hint
Features obfuscated text and a button that displays the text "Reveal Hint" and the given cost.
By clicking on the button the text will be revealed, given the player has the required items in the inventory.
Spectrum uses this page in its guidebooks hints category, to allow players to buy some tips if they are stuck in progression.
Do not use any formatting codes in the text part, or else it will look pretty weird when revealing the entry.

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

## Checklist
Automatically generates a checklist based on the advancements the player has.

The `checklist` tag consists of a map of advancement : text. Advancements that the player has are displayed with strikethrough and a checkmark.

![Checklist Page](https://github.com/DaFuqs/Spectrum/blob/1.18/images/wiki/book_checklist_page.jpg?raw=true)

### Example
```
    {
      "type": "spectrum:checklist",
      "title": "Pigments",
      "checklist": {
        "spectrum:hidden/collect_pigment/collect_black_pigment": "$(c_black)Black",
        "spectrum:hidden/collect_pigment/collect_blue_pigment": "$(c_blue)Blue",
        "spectrum:hidden/collect_pigment/collect_brown_pigment": "$(c_brown)Brown",
        "spectrum:hidden/collect_pigment/collect_cyan_pigment": "$(c_cyan)Cyan",
        "spectrum:hidden/collect_pigment/collect_gray_pigment": "$(c_gray)Gray",
        "spectrum:hidden/collect_pigment/collect_green_pigment": "$(c_green)Green",
        "spectrum:hidden/collect_pigment/collect_light_blue_pigment": "$(c_light_blue)Light Blue",
        "spectrum:hidden/collect_pigment/collect_light_gray_pigment": "$(c_light_gray)Light Gray",
        "spectrum:hidden/collect_pigment/collect_lime_pigment": "$(c_lime)Lime",
        "spectrum:hidden/collect_pigment/collect_magenta_pigment": "$(c_magenta)Magenta",
        "spectrum:hidden/collect_pigment/collect_orange_pigment": "$(c_orange)Orange",
        "spectrum:hidden/collect_pigment/collect_pink_pigment": "$(c_pink)Pink",
        "spectrum:hidden/collect_pigment/collect_purple_pigment": "$(c_purple)Purple",
        "spectrum:hidden/collect_pigment/collect_red_pigment": "$(c_red)Red",
        "spectrum:hidden/collect_pigment/collect_white_pigment": "$(c_white)White",
        "spectrum:hidden/collect_pigment/collect_yellow_pigment": "$(c_yellow)Yellow"
      },
      "text": "Maybe these exist?"
    }
```