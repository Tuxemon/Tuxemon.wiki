**Contents**
* [Introduction](#introduction)
* [Creating an event](#creating-an-event)
* [Event Conditions](#event-conditions)
* [Event Actions](#event-actions)

# Introduction
Quests and dialog in-game are created through Tuxemon's event system. All events in the Tuxemon event system are stored as objects in each individual map file using a TMX map editor like the free and open source [Tiled map editor](http://www.mapeditor.org/). This way it is possible to quickly and easily add new events such as dialog, trainer battles, etc. to each map.

There are two components to an event: **conditions** and **actions**. A **condition** is a certain condition or set of conditions such as *"player at location"* that must be true in order to execute an action or group of actions. An **action** is an action such as *"display dialog"* or *"start battle"* that will be executed in the event that all of its conditions are true.

Try loading an existing map under `resources/maps` in [Tiled map editor](http://www.mapeditor.org/) and see how existing events are set up as an example. Looking at existing maps is a great way to get started.

# Creating an event
Events are defined in an **"Object Layer"**. Click on the **"Objects"** tab and click the ![](http://www.tuxemon.org/images/wiki/tutorial/tiled-new-obj.png) icon to create a new Object Layer. Try and create an object layer called "Conditions" and an object layer called "Actions".

![](http://www.tuxemon.org/images/wiki/tutorial/map-tutorial11.png)

# Event Conditions
You can create an event condition by adding an object with a type of "condition" to an object layer using a TMX map editor like [Tiled](http://www.mapeditor.org/).

Here is an example of how you would define a condition using [Tiled](http://www.mapeditor.org/):

![Screenshot from 2014-08-27 17:56:32](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/4331b930b5/Screenshot_from_2014-08-27_17_56_32.png)

These properties are required for every condition:

* **name:** An arbitrary label of the condition. This is not used and is only present for human readability.
* **type:** Must be set to *condition*.
* **id:** The condition group that this condition belongs to. If multiple conditions have the same id, then ALL of those conditions must be true in order to execute an action.
* **action_id:** The action group id to execute if all conditions are true. If all conditions with the same id are *True*, then all of the actions with this *action id* will be executed.
* **condition_type:** The name of the function to execute that will check to see if its conditions are true. (See the table below for available condition types)
* **operator:** Can be set to "is" or "is_not" to evaluate the condition.
* **parameters:** A comma-separated list of parameters needed for the condition function to run.

Here is a list of currently implemented conditions:

| type | parameters | description
|:-----------|:-----------|:-----------|
| true | None | This condition will always evaluate to *True* (unless the "is_not" operator is used)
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


 &nbsp;
 &nbsp;
# Event Actions
Event actions can be defined within a map editor such as [Tiled](http://www.mapeditor.org/). Here is an example of how you would define an action with [Tiled](http://www.mapeditor.org/):

![Tiled Map Editor Action](http://tuxemon.org/docs/_images/map_editor_action01.png)

These properties are required for every action:

* **name:** An arbitrary label of the action. This is not used and is only present for human readability.
* **type:** Must be set to *action*.
* **action_type:** The name of the function that this action will execute. (See the table below for available action types)
* **id:** The action group id this action belongs to. All actions with this id will be executed if all conditions are met.
* **parameters:** Comma-separated parameters for the function that will execute.
* **priority:** The execution order of this action in the action group. Lower numbered priorities will execute first.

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
