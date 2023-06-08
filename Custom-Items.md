# Creating Custom Items

KSB in it's default state comes with custom items, but by using the custom-items.yml file, you create and add your own items into the plugin. The numbers in the file don't matter, so the key there could be anything

Here's an example of a random item that utilizes all arguments:
```
material: LEATHER_HELMET
color: WHITE
name: "&6Big Boy Item"
rarity: LEGENDARY
type: HELMET
extraType: DUNGEON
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
  * Note this is either a Bukkit color name or an integer that contains the red, green, and blue bytes in the lowest order 24 bits. (Ex: 0xF27FA5)
* type
  * This is the type the item is considered
  * Options are (by default):
    * ARMOR
    * HELMET
    * CHESTPLATE
    * LEGGINGS
    * BOOTS
    * FISHING_ROD
    * TOOL
    * SHOVEL
    * PICKAXE
    * HOE
    * SWORD
    * FISHING_WEAPON
    * AXE
    * BOW
* extraType
  * This is a string you can fill in however you want, and it goes between the rarity and the item type
  * Most commonly used for dungeon items
  * Ex. LEGENDARY DUNGEON BOW
* enchantGlow
  * This a boolean that represents whether the default (clean) item will have an enchant glow to it or not
* stats
  * These are strings that represent the stats located in the [stats](https://github.com/KojiV/KojiSB-Wiki/wiki/Stats#file-usage) section of this wiki
  * They take doubles, meaning decimals
* abilities
  * These are strings that represent the IDs of an ability in the abilities folder
  * These are as a list of strings, and go are added to the item lore in order of the list
* ID
  * IDs are strings that HAVE to be added to items so they have a form of identification 
  * If there is no ID, no item will be added

# Creating Abilities with YAMLs

In the folder for KSB, you can find multiple files and subfolders, including the abilities folder, which contains ability files made by me that I used to make the items the plugin comes with. Feel free to make your own.

## Arguments

* name
  * The identifier the ability uses
  * When adding abilities to items, use this to add it
* mana
  * Add this to put a mana cost on a weapon (used for set costs)
* cooldown
  * Add this to put a required cooldown before using the ability.
* ability-damage
  * This section is mostly used for the abilities I have implemented
  * send-message
    * Determines whether a message is sent for when the ability is used
    * Only implemented for right-click mana cast events
  * base-damage
    * The base damage for ability damage (to figure out, Google ability damage for Hypixel Skyblock)
  * ability-scaling
    * The scaling for ability damage (to figure out, Google ability damage for Hypixel Skyblock)
* display-name
    * text
      * This is what's shown at the top the ability lore for that ability
    * message
      * This is what's shown on the actionbar or chat message when ability is casted
    * display
      * This is whether the text parameter is shown at the top of the ability lore or not
* header
  * If this is present, the text here applies above the text at the top of the lore
* lore
  * Simple, the actual text of the ability
* variables
  * Each thing here needs to define a default
  * When the name is mentioned in the lore surrounded by %, the lore replaces the key with the default, then using CustomItem class in KSB, you can change the placeholder to what you want

Example:
```
name: 'hyperBeam'
mana: 200
cooldown: 60
display-name: 
  text: '&6Ability: Hyper Beam &e&lRIGHT CLICK'
  message: 'Hyper Beam'
  display: true
header: '&aSuper Special Abilities:'
lore:
  - '&7Create a hyper beam that fires'
  - '&a30 &7blocks in front of you,'
  - '&7damaging anyone caught'
  - '&7between. %damage%'
variables
  # When %damage% is used in lore, instead initially "hey wassup" will show up instead
  damage:
    default: 'hey wassup'
```

