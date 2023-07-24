Spectrum's guidebook "Colorful World" is powered by Patchouli, an extensible guidebook API. Spectrum adds new page types where necessary. All available new page types are available to be used by modpacks and all addons for Spectrum that want to add content to Spectrum's guidebook, or their own.

## Displaying a list of items
Displays a list of items, 6 per line in up to 8 rows (less when you use text or a title).

![Collection Page](https://github.com/DaFuqs/Spectrum/blob/1.19-deeper-down/images/wiki/book_collection_page.png?raw=true)

### Example
```json
{
  "type": "spectrum:collection",
  "title": "Fusion Shrine",
  "items": [
	"spectrum:fusion_shrine_basalt",
	"spectrum:fusion_shrine_calcite"
  ],
  "text": "For the process of[...]"
}
```


## Hint
Features obfuscated text, a button that displays the text "Reveal Hint," and the given cost.
By clicking on the button the text will be revealed, given the player has the required items in the inventory.
Spectrum uses this page in its guidebooks hints category, to allow players to buy some tips if they are stuck in progression.
Do not use any formatting codes in the text part, or else it will look pretty weird when revealing the entry.

Cost should always be set to never feel grindy to the player, just acting as a small fee to encourage discovering more by themselves.

![Hint Page](https://github.com/DaFuqs/Spectrum/blob/1.19.4/images/wiki/book_hint_page.jpg?raw=true)

### Example
```json
{
  "type": "spectrum:hint",
  "title": "Attacked by Phantoms?",
  "cost": "minecraft_amethyst_shard#8",
  "text": "A sleeping a day keeps the phantoms away."
}
```


## Displaying Arbitrary Textures
Displays any kind of image you supply it with by snipping out a part of a texture.
For that it needs that texture's location (`resource_path`), the size of that image (`resource_width` & `resource_height`), the starting point (`texture_x` & `texture_y`), as well as it's size (`texture_width` & `texture_height`).
Also takes a `text` property to display text below the image.

![image](https://user-images.githubusercontent.com/26429514/235874515-53191220-df46-45df-a17d-4ec2074f4fe6.png)

### Example
```json
{
  "type": "spectrum:snippet",
  "title": "Milestones",
  "resource_path": "spectrum:textures/gui/advancement_frames.png",
  "resource_width": 256,
  "resource_height": 256,
  "texture_x": 0,
  "texture_y": 0,
  "texture_width": 26,
  "texture_height": 26,
  "text": "Marks the start and [...]"
}
```


## Status Effect
Displays the framed icon of a status effect and some text.

![Status Effect Page](https://github.com/DaFuqs/Spectrum/raw/1.19.4/images/wiki/book_status_effect_page.jpg?raw=true)

### Example
```json
{
  "type": "spectrum:status_effect",
  "status_effect_id": "spectrum:swiftness",
  "text": "$(thing)Increases your attack speed[...]"
},
```



## Checklist
Automatically generates a checklist based on the advancements the player has.

The `checklist` tag consists of a map of advancements to text. Advancements that the player has are displayed with strikethrough and a checkmark.

![Checklist Page](https://github.com/DaFuqs/Spectrum/raw/1.19.4/images/wiki/book_checklist_page.jpg?raw=true)

### Example
```json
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



## Confirmation Button
Displays a page containing a button that triggers an advancement criterion when pressed. Using this page type, you can actively query the player for confirmation, if they read an entry, understood something, or any other reason you would want some direct interaction.

* `checked_advancement`: The advancement that is queried for completion to determine if the button has been pressed already.
* `button_text`: The button's text when pressed/player has the advancement
* `button_text_confirmed`: The button's text when pressed/player has the advancement
* `confirmation`: The name of the checked advancements criterion that will be unlocked pressing the button

![Confirmation Button Page](https://github.com/DaFuqs/Spectrum/raw/1.19.4/images/wiki/book_confirmation_button_page.png?raw=true)

### Example
The book page:

```json
{
  "type": "spectrum:confirmation_button",
  "title": "Important Question",
  "checked_advancement": "spectrum:milestones/confirmed_being_cute",
  "button_text": "I am cute",
  "button_text_confirmed": "Confirmed ✔",
  "confirmation": "confirm_being_cute",
  "text": "Press the button below to confirm you are cute."
}
```

The accompanying advancement `spectrum:milestones/confirmed_being_cute`:

```json
{
  "criteria": {
    "confirmed_being_cute": {
      "trigger":"spectrum:confirmation_button_pressed",
      "conditions": { "confirmation": "confirm_being_cute" }
    }
  }
}
```

## TODO
* `spectrum:collection`
* Status Effect image