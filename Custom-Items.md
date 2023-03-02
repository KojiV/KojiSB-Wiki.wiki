# Creating Custom Items

KSB in it's default state comes with custom items, but by using the custom-items.yml file, you create and add your own items into the plugin.

Here's an example of a random item that utilizes all arguments:
```
material: LEATHER_HELMET
color: WHITE
name: "&6Big Boy Item"
rarity: Legendary
type: Helmet
extraType: Dungeon
stats:
   health: 420
   defense: 69
abilities:
   - holyBlood
enchantGlow: true
allowEnchants: true
id: BIG_BOY_ITEM
```
Note: Gemstone arguments are present in the file but currently do nothing

## Arguments

Here is a list of all available arguments for each item:
* name
   * This is the name of the item, and this string can include color codes
* material
   * The material of an item, with the ID being gotten from [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
* color
   * This only applies to leather armor, and is the color of said armor
   * Note this is either a Bukkit color name or an integer that contains the red, green, and blue bytes in the lowest order 24 bits.

# Creating Abilities with YAMLs

In the folder for KSB, you can find multiple files and subfolders, including the abilities folder, which contains ability files made by me that I used to make the items the plugin comes with.