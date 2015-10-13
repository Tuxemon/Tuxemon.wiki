The `resouces/db/monster` directory contains a list of all the Tuxemon monsters available in Tuxemon. It contains the tuxemon's name, types, weight, and stats. 

Here is the layout of the monster data structure with descriptions of each item:


| Name                 | Description                  |
| -------------------- | :----------------------------|
| `id`                 | The id of the monster. This must be unique. |
| `name`               | The name of the monster. |
| `hp_base`            | The amount of starting HP the monster has. |
| `hp_mod`             | A comma separated list of values used to randomly increase the HP stat each level. |
| `attack_base`        | The amount of starting attack power the monster has. |
| `attack_mod`         | A comma separated list of values used to randomly increase the attack stat each level. |
| `defense_base`       | The amount of starting defense the monster has. |
| `defense_mod`        | A comma separated list of values used to randomly increase the defense stat each level. |
| `speed_base`         | The amount of starting speed the monster has. |
| `speed_mod`          | A comma separated list of values used to randomly increase the speed stat each level. |
| `special_attack_base` | The amount of starting special attack the monster has. |
| `special_attack_mod` | A comma separated list of values used to randomly increase the special attack stat each level. |
| `special_defense_base` | The amount of starting special defense the monster has. |
| `special_defense_mod` | A comma separated list of values used to randomly increase the special defense stat each level. |
| `type1`              | The primary type of the monster. E.g. wood, earth, etc. |
| `type2`              | The secondary type of the monster. E.g. wood, earth, etc. |
| `weight`             | The weight in lbs of the monster. Used with certain techniques. |

### Examples
```json
{
    "attack_base": 60, 
    "attack_mod": [
        1.0, 
        1.1, 
        1.2
    ], 
    "defense_base": 7, 
    "defense_mod": [
        1.0, 
        1.1, 
        1.2
    ], 
    "hp_base": 50, 
    "hp_mod": [
        0.9, 
        1.0, 
        1.1
    ], 
    "id": 2, 
    "moveset": [
        {
            "level_learned": 2, 
            "technique_id": 1
        }, 
        {
            "level_learned": 2, 
            "technique_id": 2
        }
    ], 
    "name": "Rockitten", 
    "special_attack_base": 6, 
    "special_attack_mod": [
        1.0, 
        1.1, 
        1.2
    ], 
    "special_defense_base": 10, 
    "special_defense_mod": [
        1.0, 
        1.1, 
        1.2
    ], 
    "speed_base": 7, 
    "speed_mod": [
        1.0, 
        1.1, 
        1.2
    ], 
    "sprites": {
        "battle1": "resources/gfx/sprites/battle/rockitten-front.png", 
        "battle2": "resources/gfx/sprites/battle/rockitten-back.png", 
        "menu1": "resources/gfx/sprites/battle/rockitten-menu01.png", 
        "menu2": "resources/gfx/sprites/battle/rockitten-menu02.png"
    }, 
    "types": [
        "earth"
    ], 
    "weight": 25,
    "exp_give_mod": 3,
    "exp_req_mod": 27
}
```