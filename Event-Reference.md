**Contents**
* [Event Reference](#event-reference)
    * [Condition Reference](#condition-reference)
    * [Action Reference](#action-reference)

# Event Reference

## Condition Reference

Here is a list of currently implemented conditions:

| type | parameters | description
|:-----------|:-----------|:-----------|
| true | None | This condition will always evaluate to *True* (unless the "not" operator is used)
| player_at | None | Check to see if the player is inside the condition's area. This includes condition areas that are greater than one tile in size. 
| player_facing | direction | Check to see if the player is facing: "up", "down", "left" or "right".
| player_moved | None | Checks to see if the player has just moved. If the player is standing still, this condition will return False.
| inventory_contains | item | Not yet implemented.
| combat_started | None | Check to see if combat has currently started.
| button_pressed | pygame_key | Check to see if a particular key has been pressed. E.g. "K_RETURN".
| variable_set | variable_name:value | Check to see if *variable_name* has been set to *value*.
| npc_exists | npc_name | Check to see if an NPC exists on the current map with *npc_name*.
| facing_npc | npc_name | Check to see if the player is facing an NPC with the name *npc_name*.
| party_size | check,party_size | Perform a check on the player's party size. The "check" parameter can be: "equals", "less_than", or "greater_than".
| music_playing | music_file | Check to see if the specified music file is currently playing.

## Action Reference

Here is a list of currently supported actions. New event actions can be created by creating a new function under the **core.components.event.Action** class:

| type | parameters | description
|:-----------|:-----------|:-----------|
| teleport | map_name,x,y | Teleports the player to a given position on a map.
| transition_teleport | map_name,x,y,transition_time | Teleports the player to a given position on a map with a screen transition over x seconds.
| set_variable | variable_name:value | Sets an arbitrary variable to a particular value.
| play_sound | filename | Plays an audio file located under "sounds/".
| play_music | filename | Plays an audio file located under "music/" on a loop.
| player_face | direction | Makes the player face a particular direction. Parameter can be set to: "left", "right", "up", or "down".
| pause_music | None | Pauses the currently playing music.
| fadeout_music | time_seconds | Fades out music over x seconds.
| dialog | text | Opens the dialog box with provided text.
| screen_transition | transition_time | Fades the screen to black over x seconds.
| create_npc | name,tile_pos_x,tile_pos_y,animations,behavior | Creates an NPC and places him on the current map.
| start_battle | npc_id  | Start a battle with an NPC defined in the npc.db database.
| add_monster | monster_name | Add the specified monster to the player's party.
| random_encounter | encounter_id | Randomly start a battle based on the encounter group looked up via the encounter_id. In most circumstances you will pair this action with the "player_at" and "player_moved" conditions.
| play_map_animation | animation_name,duration,loop,pos_x,pos_y | Plays an animation on the map. "pos_x,pos_y" can also be "player" if you want to draw the animation at the player's location. Loop can be either "loop" or "noloop".