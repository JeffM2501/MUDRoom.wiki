# Crafting
## Raw Resources
Room has a list of harvest-able resources.
Prospect command uses actor's skill-set to determine what resources the actor can identify.
Harvest command will then remove an amount of resources from the room
Background threads will renew the resources in a room over time as needed and deduct from area resource pools.
As resources are depleted the description of the room will change.

## Actor Resources
Actors can drop resources on death, must pull from area resource pools on creation. Can do resource conversion (vegetation to skins)

## Vendors and Resources
Vendors need the same resources as players for item crafting. Vendors have full supply chain. Sale price for resources to vendors is based on current need and supply. Vendors may use sub-vendors for production. Builds up community network. Player Actors may take part in the Vendor network if they can deliver repeatable orders. NPC Actors can be created by world maintenance threads to harvest resources for community needs if player community is not delivering. NPC actors will always undercut players if used.

## Components
Resources are refined into components and sub-assemblies. May use multiple materials of a class for different effects. Sub Assemblies may be enchanted.

## Assembly
Final item assembly is done buy a craftsman using prepared components and sub assemblies. Final item description and stats are based on quality/types of materials used. 

# Classes
## Level 0
All player actors start at level 0 and are a fixed class. Class is used for basic tutorial. Final stats and skillset is chosen when taking base class at level 1 at the end of the tutorial

## Beast Class
Used by NPC Actors for animal like monster types. Skill-set picks final abilities.

##  Base Classes
Rough class types that allow a player to get an overview of a role but not select a specific focus. Many uncivilized NPC actors use these classes at all levels to represent basic roles.
* [Roustabout](Roustabout) (fighter)
* [Rogue](Rogue) (thief)
* [Acolyte](Acolyte) (preist)
* [Awakened](Awakened) (mage)

## Focus Class
Allows players to focus on specific aspects of the base class, gaining access to specialized skills.

* Roustabout
	* [Soldier](Soldier)
	* [Thug](Thug)
	* [Martial Artist](Martial-Artist)
	* [Vigilante](Vigilante)
* Rogue
	* [Scoundrel](Scoundrel)
	* [Scout](Scout)
	* [Assassin](Assassin)
* Acolyte
	* [Priest](Priest)
	* [Druid](Druid)
	* [Shaman](Shaman)
* Awakened
	* [Mage](Mage)
	* [Enchanter](Enchanter)

## Finesse Classes
* Soldier
	* Cavalier
	* Armsman
	* Knight
* Thug
	* Brute
	* Boxer
	* Bouncer
* Martial Artist
	* Monk
	* Shadow
* Vigilante
	* Paladin
	* Crusader
	* Berserker
* Scoundrel
	* Thief
	* Swashbuckler
	* Bard
* Scout
	* Ranger
	* Spellsword
	* Archer
* Assassin
	* Ninja
	* Spy
* Priest
	* Cleric
	* BattlePriest
* Druid
	* Heliophant
	* Warden
	* Shape Shifter
* Shaman
	* Chieftain
	* Coot (need better name)
* Mage
	* Wizard
	* Summoner
	* Sorcerer
* Enchanter
	* Illusionist
	* Mentalist
	* Necromancer


