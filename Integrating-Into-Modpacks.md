# Things to check when creating a pack
Spectrums progression is a fragile little thing. Because it is so intertwined, there is some stuff to look out for when creating a modpack. Here is a small checklist what to look out for that lists the most essential stuff:
- Make sure the Overworld generates Citrine and Topaz geodes. Adjust the generation heights and frequency in the config. Otherwise players would not be able to progress after just a few hours of play time.
  * The default values are perfectly fine for the vanilla terrain generator
- Make sure all of Spectrums Enchantments are not able to be obtained through other mods (like Dark Enchanting. Most mods should have a blacklist). This will break progression in a big way.
- Make sure the world generates swamp, oceans and plains biomes and finding them is not too hard. Otherwise add suitable alternatives in the mods config.
- Check for recipe conflicts. Since Spectrum uses its own recipe types 99 % of the time you will me mostly fine. The one critical thing are the smelting/blast furnace recipes for Polished Calcite and Polished Basalt blocks.
  * Known Conflicts: Consistency+
- Using fixed weather or a fixed daylight cycle will prevent users from getting some optional, but very useful resources

# Frequent Problems
- If you find that Spectrums Guidebook has all entries unlocked from the start, some mod did bad stuff to Patchouli. ("java.lang.NullPointerException: Cannot read field "entries" because "this.contents" is null"). Try to find out which mod did it by disabling mods with a Patchouli book one by one and open an issue on their issue tracker to get it fixed. There is nothing I can do about it.
  * Previous Offenders: Besmirchment