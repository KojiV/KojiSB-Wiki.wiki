# Placeholder API
Placehoder API has the ability to access KSB stats and the current pet equipped's name. The prefix is: ksb
* valid placeholders
  * damage
  * strength
  * crit_chance
  * crit_damage
  * attack_speed
  * health
  * max_health
  * defense
  * speed
  * mana
  * max_mana
  * ferocity
  * ability_damage
  * sea_creature_chance
  * magic_find
  * pet_luck
  * true_defense
  * mining_speed
  * mining_fortune
  * foraging_fortune
  * farming_fortune
  * pristine
  * health_regen
  * current_pet
    * returns the pet's display name.
Example: %ksb_crit_chance%

Starting in 1.2.8.1, the following placeholders are available:
* can_see_pets
  * returns the text of "Pets shown!" if the player can see pets, and "Pets hidden!" otherwise.
* base_<insert stat>
  * Same as the PAPI tags for the current stat, but instead return the base stat version of it (won't do anything if it's base_max_health of base_max_mana)