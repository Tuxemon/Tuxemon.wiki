The **technique** directory contains a list of **all** the moves that a Tuxemon monster can use in and outside of combat.

Here is the layout of the data with descriptions of each item:

* **id** - The id of the individual technique.
* **name** - The name of the technique.
* **effect** - A comma-separated list of effects that will go off when this move is used. Multiple effects can be bound to a single technique.
* **type1** - The primary type of technique. Used for super-effectiveness, etc.
* **type2** - The secondary type of technique. Used for super-effectiveness, etc.
* **power** - Amount of power the technique has. Used in "effect" calculations (such as damage).
* **category** - The kind of technique. Can be either "physical" or "special". Coincides with the monster's attack and special attack stats.
* **animation** - Name of the animation to use when the move is used. 

### Examples

    {
        "animation": "spike",
        "sfx": "blaster1.ogg",
        "category": "physical",
        "effects": [
            "damage"
        ], 
        "id": 1, 
        "name": "Pound", 
        "power": 50, 
        "types": [
            "Normal"
        ]
    }
