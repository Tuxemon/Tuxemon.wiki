# Databases

---------------

Tuxemon uses SQLite to store details about monsters, techniques, encounters, etc. These articles describe the structure of the tables.

#### **monster.db**
The monster.db database contains data about individual tuxemon monsters, their stats, what moves they can learn, what images are associated with them, and where they can be encountered.

* [Encounter Table](encounter-table)
* [Monster Table](monster-table)
* [Moveset Table](moveset-table)
* [Sprite Table](sprite-table)
* [Technique Table](technique-table)

#### **npc.db**
The npc.db database contains details about in-game NPCs. They contain data about what monsters an NPC has in their party and what moves those monsters have.

* [NPC Table](npc-table)
* [NPC Monsters Table](npc-monsters)

#### **item.db**
The item.db database contains details about all the items in the game.

* [Item Table](item-table)