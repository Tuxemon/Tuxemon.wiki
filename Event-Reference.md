**Contents**
* [Introduction](#introduction)
* [Condition Reference](#condition-reference)
    * [true](#true)
    * [player_at](#player_at)
    * [player_facing](#player_facing)
    * [player_moved](#player_moved)
    * [inventory_contains](#inventory_contains)
    * [combat_started](#combat_started)
    * [button_pressed](#button_pressed)
    * [variable_set](#variable_set)
    * [npc_exists](#npc_exists)
    * [facing_npc](#facing_npc)
    * [party_size](#party_size)
    * [music_playing](#music_playing)
* [Action Reference](#action-reference)

# Introduction

This page is a reference for all the available actions and conditions available in Tuxemon. You can use this reference to create new map events for your own maps. All action and condition parameters are separated with a comma (`,`).

# Condition Reference

Here is a list of currently implemented conditions. New event conditions can be created by creating a new function under the **core.components.event.Event** class:

## true
The `true` condition will always evaluate to *True* (unless the "not" operator is used)

**Parameters**  
`None`

**Examples**  
`is true`  
`not true`


## player_at
Check to see if the player is inside the event's area. This event will check the event object's `X`, `Y`, `Width`, and `Height` properties and checks to see if the player is within those bounds. That includes event areas that are greater than one tile in size. You can optionally include an `x,y` parameter to specify a single tile location.

**Parameters**  
`x`: X tile coordinates that the player is at (optional)  
`y`: Y tile coordinate that the player is at (optional)

**Examples**  
`is player_at`  
`is player_at 4,3`


## player_facing
Check to see if the player is facing: `up`, `down`, `left` or `right`.

**Parameters**  
`direction`: Direction to check for: (`up`, `down`, `left`, `right`)

**Examples**  
`is player_facing up`  
`not player_facing down`


## player_moved
Checks to see if the player has just moved. If the player is standing still, this condition will return `False`.

**Parameters**  
`None`

**Examples**  
`is player_moved`  
`not player_moved`


## inventory_contains
Not yet implemented

**Parameters**  
`item`: The item name to check for.

**Examples**  
`is inventory_contains Potion`


## combat_started
Check to see if combat has currently started.

**Parameters**  
`None`

**Examples**  
`is combat_started`


## button_pressed
Check to see if a particular key has been pressed. E.g. `K_RETURN`.

**Parameters**  
`key`: A pygame key constant such as `K_RETURN`. For a list of all possible keys, refer to the [Pygame Key Page](https://www.pygame.org/docs/ref/key.html)

**Examples**  
`is button_pressed K_RETURN`  
`is button_pressed K_ESCAPE`  
`not button_pressed K_SPACE`


## variable_set
Check to see if `variable_name` has been set to `value`.

**Parameters**  
`variable_name:value`: A key, value pair of the variable to look up and the expected value.

**Examples**  
`is variable_set battle_won:yes`  
`not variable_set current_badges:4`  
`is variable_set talked_to_prof:false`


## npc_exists
Check to see if an NPC exists on the current map with `npc_name`.

**Parameters**  
`npc_name`: The name of the NPC on the current map.

**Examples**  
`not npc_exists Apple`


## facing_npc
Check to see if the player is facing an NPC with the name `npc_name`.

**Parameters**  
`npc_name`: The name of the NPC on the current map.

**Examples**  
`is facing_npc Apple`


## party_size
Perform a check on the player's party size. The `check` parameter can be: `equals`, `less_than`, or `greater_than`.

**Parameters**  
`check`: The check to run against the party size. Can be: `equals`, `less_than`, or `greater_than`.
`party_size`: The size of the party to check against.

**Examples**  
`is party_size less_than,1`  
`not party_size equals,0`  
`is party_size greater_than,4`


## music_playing
Check to see if the specified music file is currently playing.

**Parameters**  
`music_file`: The music file to check.

**Examples**  
`is music_playing 472452_8-Bit-Ambient.ogg`  


## Action Reference

Here is a list of currently supported actions. New event actions can be created by creating a new function under the **core.components.event.Action** class:

## teleport
Teleports the player to a given position on a map. This teleport is immediate and does not have any transition animation.

**Parameters**  
`map_name`: The map file to teleport the player to.  
`x`: The X-tile coordinate to teleport the player to.  
`y`: The Y-tile coordinate to teleport the player to.

**Examples**  
`teleport map1.tmx,3,4`  
`teleport room1.tmx,8,1`


## transition_teleport
Teleports the player to a given position on a map with a screen transition over `x` seconds.

**Parameters**  
`map_name`: The map file to teleport the player to.  
`x`: The X-tile coordinate to teleport the player to.  
`y`: The Y-tile coordinate to teleport the player to.  
`transition_time`: The time in seconds the transition will last.

**Examples**  
`teleport map2.tmx,1,6,1.5`  
`teleport room1.tmx,8,1,4`


## set_variable
Sets an arbitrary variable to a particular value. This action is good for seeing if battles with NPCs have been fought or not. These variables are also saved when the player saves the game.

**Parameters**  
`variable_name:value`: A key, value pair of the `variable_name` to set with `value`.  

**Examples**  
`set_variable battle_won:yes`  
`set_variable talked_to_prof:true`


## play_sound
Plays an audio file located under "sounds/".

**Parameters**  
`filename`: The name of the sound file to play under "sounds/"  

**Examples**  
`play_sound combat/falling_Macro.ogg`  


## play_music
Plays an audio file located under "music/" on a loop.

**Parameters**  
`filename`: The name of the music file to play under "music/"  

**Examples**  
`play_music 472452_8-Bit-Ambient.ogg` 


## player_face
Makes the player face a particular direction. Parameter can be set to: `left`, `right`, `up`, or `down`.

**Parameters**  
`direction`: Direction to make the player face. Can be set to: `left`, `right`, `up`, or `down`.

**Examples**  
`player_face left`  
`player_face up`


## pause_music
Pauses the currently playing music.

**Parameters**  
`None`

**Examples**  

| pause_music | None | 
| fadeout_music | time_seconds | Fades out music over x seconds.
| dialog | text | Opens the dialog box with provided text.
| screen_transition | transition_time | Fades the screen to black over x seconds.
| create_npc | name,tile_pos_x,tile_pos_y,animations,behavior | Creates an NPC and places him on the current map.
| start_battle | npc_id  | Start a battle with an NPC defined in the npc.db database.
| add_monster | monster_name | Add the specified monster to the player's party.
| random_encounter | encounter_id | Randomly start a battle based on the encounter group looked up via the encounter_id. In most circumstances you will pair this action with the "player_at" and "player_moved" conditions.
| play_map_animation | animation_name,duration,loop,pos_x,pos_y | Plays an animation on the map. "pos_x,pos_y" can also be "player" if you want to draw the animation at the player's location. Loop can be either "loop" or "noloop".