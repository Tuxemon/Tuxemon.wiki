The **encounter** directory (located in `resources/db/encounter`) contains details about what monsters can be randomly encountered on a particular set of tiles on a given map. Each JSON file in the **encounter** directory is an encounter group that contains multiple monsters. You can specify the encounter group id in your map files if you want to make an encounter group available as a random battle.

Here is the layout of the encounter data structure with descriptions of each column:

| Name                 | Description                  |
| -------------------- | :----------------------------|
| `stub`                 | The monster encounter group id. You can specify this id as an event in a map file to allow random battles of monsters in this encounter group. |
| `monster_id`         | The id of the monster from the [monster database](monster-table) that can be encountered. |
| `encounter_rate`     | The rate at which you will encounter this monster where the chance of encounter is 1/x. |
| `level_range`        | A hyphen-separated value of levels that the encountered monster will be. E.g. 5-10. |

#### Examples

`resources/db/encounter/1.json`

```json
{
    "stub": 1, 
    "monsters": [
        {
            "monster_id": 1, 
            "encounter_rate": 10, 
            "level_range": [
                1, 
                6
            ]
        },
        {
            "monster_id": 4, 
            "encounter_rate": 10, 
            "level_range": [
                1, 
                6
            ]
        },
        {
            "monster_id": 2, 
            "encounter_rate": 10, 
            "level_range": [
                1, 
                6
            ]
        }
    ]
}
```