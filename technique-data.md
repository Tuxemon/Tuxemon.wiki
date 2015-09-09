The **technique** directory, located under `resources/db/technique`, contains a list of **all** the moves that a Tuxemon monster can use in and outside of combat.

Here is the layout of the data with descriptions of each item:

| Name                 | Description                  |
| -------------------- | :----------------------------|
| `id`                 | The id of the individual technique. |
| `name`               | The name of the technique. |
| `effect`             | A comma-separated list of effects that will go off when this move is used. Multiple effects can be bound to a single technique. |
| `type1`              | The primary type of technique. Used for super-effectiveness, etc. |
| `type2`              | The secondary type of technique. Used for super-effectiveness, etc. |
| `power`              | Amount of power the technique has. Used in "effect" calculations (such as damage). |
| `category`           | The kind of technique. Can be either "physical" or "special". Coincides with the monster's attack and special attack stats. |
| `animation`          | Name of the animation under `resources/animations/technique` to use when the move is used. |
| `sfx`                | The sound effect under `resources/sounds/technique` to play when using the move.

Here is an example of what a technique file might look like:

`resources/db/technique/poison_sting.json`

```json
{
    "animation": "spike",
    "sfx": "bite1.ogg",
    "category": "special",
    "effects": [
        "damage",
        "poison"
    ], 
    "id": 2, 
    "name": "Poison Sting", 
    "power": 40, 
    "types": [
        "Poison"
    ]
}
```