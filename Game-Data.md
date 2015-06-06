# Game Data

---------------

Tuxemon uses JSON to store details about monsters, techniques, encounters, etc., allowing you to easily add or modify existing game data. All game data is stored under **resources/db**. These articles describe the structure of the game data.

#### **Monster**
The *monster* folder contains data about individual Tuxemon monsters, their stats, what moves they can learn, what images are associated with them, and where they can be encountered.

* [Monster Database](monster-table)
* [Moveset Table](moveset-table)
* [Sprite Table](sprite-table)

#### **Encounter**
The *encounter* folder contains details about random encounters that you can specify in custom maps. An encounter group includes the monsters you can encounter as well as their level range and encounter rate.

* [Encounter Database](encounter-table)

#### **Technique**
The *technique* folder contains details about individual techniques that Tuxemon monsters can use.

* [Technique Database](technique-table)

#### **NPC**
The npc database contains details about in-game NPCs. They contain data about what monsters an NPC has in their party and what moves those monsters have.

* [NPC Table](npc-table)
* [NPC Monsters Table](npc-monsters)

#### **Item**
The item database contains details about all the items in the game.

* [Item Database](item-table)