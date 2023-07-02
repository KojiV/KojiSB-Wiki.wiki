# Knowledge for All 3 Classes

Each class is abstract, meaning all of them require stuff to be defined. You can also add custom events to be called upon when the enchant/ability/pet ability is activated, assuming the event is one of these classes:

* EntityDeathEvent
* EntityDismountEvent
* EntityInteractEvent
* EntityMountEvent
* EntityPortalEnterEvent
* EntityRegainHealthEvent
* EntityShootBowEvent
* EntityTeleportEvent
* FoodLevelChangeEvent
* ProjectileHitEntity
* ProjectileLaunchEvent
* PlayerInteractEvent
* RightClickAbilityCastEvent
* PlaceholderChangeRequest
* PlayerToggleFlightEvent
* PlayerToggleSneakEvent
* PlayerJoinEvent
* PlayerItemHeldEvent
* PetEquipEvent
* PetDequipEvent
* SkyblockDamageEvent
* ManaUseEvent
* EnchantAddEvent
* EnchantRemoveEvent
* ArmorEquipEvent
* FullSetEvent

Any one of these will run if they're present in one of the abilities that one of the items has. The method must also have @EventHandler like normal events, and each have to be registered to their respective places. 

Note that these events will only run when that event hits and that ability/enchant is equipped on the armor/item you are holding. There is no need to do extra checks as these events aren't 100% treated as normal events.

## Example: 
Experience has a method called onDeath(EntityDeathEvent) that looks like this:
```
@EventHandler
public void onDeath(EntityDeathEvent e) {
    // Picks a number between 0 and 100
    int r = (int) random(101);
    
    // Gets the level of the enchant on the used item (see GenericContainer for safer usage)
    int level = PClass.getPlayer(e.getEntity().getKiller()).getEnchantLevelsInHand().get(this);

    // Checks if it qualifies 
    if (r <= 12.5 * level) {
        // Doubles the XP drop
        e.setDroppedExp(e.getDroppedExp() * 2);
    }
}
```

This will only run when the item the player is holding has Experience on their weapon, and has a random chance to increase the EXP drop of an enemy.

## GenericContainer

Generic Container allows you to access which item was called with the event, allowing you to actively change the item and what it would become. Because the EventHandler annotation inherently requires the parameter to be a direct inheritor of Event (and GenericContainer is not such a thing), the annotation called @GenericContainerEvent must be added to the event to properly function. Let me show you an example use of GenericContainer:

```
/**
 * This a safer version of the Experience function example shown above
 */

@GenericContainerEvent
public void onDeath(GenericContainer<EntityDeathEvent> container) {
    EntityDeathEvent e = container.getEvent();
    
    // Picks a number between 0 and 100
    int r = (int) random(101);
    
    // Gets the level of the enchant on the used item
    int level = container.getItem().getEnchantLevel(this);

    // Checks if it qualifies 
    if (r <= 12.5 * level) {
        // Doubles the XP drop
        e.setDroppedExp(e.getDroppedExp() * 2);
    }
}
```

# Enchants

Koji Skyblock overrides the default enchant system, which includes some vanilla enchants and other custom ones, this page will show you how to make and add custom ones. 

## Overview

Enchants each require a permission to use, so make sure to grant the necessary permission.

The Enchant parent class is an abstract class, meaning that some parameters **MUST** be set for the class to compile.

* Abstract Methods
  * isUltimate()
    * Determines whether or not the enchant is ultimate and has a pink nametag.
  * getMaxLevel()
    * Sets what the highest possible level the enchant can naturally be
    * Note that the max will be 5 if it appears in an enchant table and max is above 5
  * getName()
    * Essentially the ID of the enchant
    * Ex: Growth -> Growth, Life Steal -> Life_Steal
  * getDisplayName()
    * The name that is visually shown
  * getTargets()
    * The kind of items the enchant can be attached to
    * Instead of making a new list, you can use Enchant#targets(ItemType...)
    * Available types
      * ARMOR
      * HELMET
      * CHESTPLATE
      * LEGGINGS
      * BOOTS
      * FISHING ROD
      * TOOL
      * SHOVEL
      * PICKAXE
      * HOE
      * SWORD
      * FISHING WEAPON
      * AXE
      * BOW
  * getVar(int) 
    * The number that will displayed in the lore wherever %% is.
  * canAppearInEnchantTable()
    * Self-explanatory, determines if enchant can appear when opening the enchant table
  * getBaseExperienceCost()
    * Only used when present in Enchant Table, and is the cost lvl 1 is at (and is added as lvl 1 for higher levels)
  * getExperienceAddedPerLevel(int)
    * This is the cost added per level for each lvl that is above 1
  * getBookshelfPowerRequirement()
    * This is the amounts of bookshelves needed to enchant the item in the enchant table
  * getConflicts()
    * This is the classes that are conflicts and unable to be added alongside this enchant
* Normal (but still overridable) Methods
  * addStats(int)
    * Returns: Custom class (StatMap) that represents a HashMap<Stats, Double>
    * This method is used to add stats like critical, health, etc. whenever the enchant is applied to an item.
  * getExtraVars(int)
    * Returns: A list of ints that go in the lore
    * These are any extra variables in the lore, located wherever %<index in list>% is
  * sources()
    * These are places that the enchant is listed coming from in the enchant guide
    * Note that enchant table source is auto included
    * Ex: Gold Mine (1 - 5)
* Other usable methods
  * addExtraRequirements(String)
    * Adds extra requirements visually to the enchant guide (actually requiring it is for you to do)
  
## Registering
In your onEnable() method, do koji.skyblock.item.enchants.Enchant#registerEnchants(Enchant...) with your enchant(s) in the parameter

# Abilities
Abilities can be added to weapons and armor, and can implement things with them. Abilities have two classes that can be used, one that uses YAML, one that doesn't.

## Overwrite Ability
Abilities that use the YAML function but still have custom implementation class use koji.skyblock.item.abitity.OverwriteAbility, and can be implemented as so:

YAML Implementation:
```
name: 'example'
display-name: 
  text: '&6Full Set Bonus: Example'
  display: true
lore:
  - '&7This is an example.'
  - '&7That's all there is.'
```

Code Implementation:
```
OverwriteAbility example = new OverwriteAbility(CustomItem.getAbility("example")) {
    @EventHandler
    public void onFullSet(FullSetEvent e) {
        e.getPlayer().sendMessage("Hi, you got a full set of example ability!")
    }
}
```

## Ability
Alternatively, you can implement it by implementing the Ability abstract class, the example ability would be made as so:

```
CustomItem.registerAbility("example", new Ability() {
    @Override
    public String getIdentifier() {
        return "example";
    }

    @Override
    public String getDisplayName() {
        return "Example";
    }

    @Override
    public List<String> getLoreDefault() {
        return Arrays.asList(
            ChatColor.GRAY + "This is an example.",
            ChatColor.GRAY + "That's all there is."
        );
    }

    @Override
    public double getManaCost(Player p) {
        return 0;
    }

    @Override
    public String getFooter() {
        return null;
    }

    @Override
    public File getAbilityFile() {
        return null;
    }

    @Override
    public HashMap<String, String> getPlaceholderDefaults() {
        return null;
    }
});
```

## Registering
In your onEnable() method, do koji.skyblock.item.CustomItem#registerAbility(String, Ability) with the identifier and the ability in the parameter
