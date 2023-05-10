# Overview
PClass is the KSB class that holds most relevant information regarding KSB internal stuff, such as absorption, damage reduction, bonus stats, active pet, and more. If you want to use the API most effectively, understanding PClass is essential. 

You can get a player's PClass instance by doing PClass.getPlayer(Player). Doing new PClass(Player) will create a new instance and thus return incorrect data.

## Pets
Pets are the first thing, and are stored in PClass under petInstance (so you can retrieve it through PClass.getPlayer(Player).getPetInstance()). The PetInstance class is always initialized with the PClass, but inside can contain null values. 

### Adding XP
PetInstance extends a class called Levelable, and contains a method called addXP(double). This method returns the Pet Instance you called it from, allowing for a method chain call. If there is no pet equipped, XP will be added to nothing, but also won't throw an error.