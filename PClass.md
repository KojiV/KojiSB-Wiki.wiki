# Overview
PClass is the KSB class that holds most relevant information regarding KSB internal stuff, such as absorption, damage reduction, bonus stats, active pet, and more. If you want to use the API most effectively, understanding PClass is essential. 

You can get a player's PClass instance by doing PClass.getPlayer(Player). Doing new PClass(Player) will create a new instance and thus return incorrect data.

## Pets
Pets are the first thing, and are stored in PClass under petInstance (so you can retrieve it through <PClass instance>.getPetInstance()). 