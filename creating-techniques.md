# Creating Techniques

Techniques can be created by adding a new entry to the [Technique Database](technique-table). This database contains all of the details of each technique available in the game. Here you can specify the technique's type(s), power, and [technique effects](technique-effects). You can create **brand new** technique effects by adding it as a new method to the [core.components.monster.Technique](http://www.tuxemon.org/docs/core.components.monster.html#core.components.monster.Technique) class. You can access the item database by using a SQLite management utility (like [sqliteman](http://sourceforge.net/projects/sqliteman/)) and opening up the `resources/db/monster.db` database. With each new technique, the following data must be specified in the "technique" table:

* **id** - The id of the individual technique.
* **name** - The name of the technique.
* **effect** - A comma-separated list of [effects](technique-effects) that will go off when this move is used. Multiple [effects](technique-effects) can be bound to a single technique.
* **type1** - The primary type of technique. Used for super-effectiveness, etc.
* **type2** - The secondary type of technique. Used for super-effectiveness, etc.
* **power** - Amount of power the technique has. Used in "effect" calculations (such as damage).
* **category** - The kind of technique. Can be either "physical" or "special". Coincides with the monster's attack and special attack stats.
* **animation** - Name of the animation to use when the move is used. 


![Screenshot from 2014-08-27 18:30:38](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/38cb91c915/Screenshot_from_2014-08-27_18_30_38.png)
